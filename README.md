# water-dispensing-platform
# here is the UI on my PI platform
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
# CampWater UI — v13.42
# Changes:
# - Poller now also checks /status (no params) as a fallback and accepts APPROVED
#   if the amount matches expected_cents (handles Wompi 'test_*' reference keys).
# - Use MACHINE_ID in UI state (was literal string).
# - Minimal debug logs; no UI/aesthetic changes.

import os, time, threading, queue, subprocess, json, statistics, csv
import requests
import tkinter as tk
from tkinter import messagebox, simpledialog
from PIL import Image, ImageTk
import qrcode
import serial
from pathlib import Path
from datetime import datetime

# =========================
# CONFIG
# =========================
OVERLORD_BASE = os.getenv("OVERLORD_BASE", "https://waterwagonserver.quest")
STATUS_URL    = f"{OVERLORD_BASE}/status"
RESET_URL     = f"{OVERLORD_BASE}/reset"   # optional; best-effort

PRIVATE_KEY  = "prv_test_Z4gaWwCdOrju2ObhoErm2F9SPbOgV1XN"  # Wompi SANDBOX private key
WOMPI_API    = "https://sandbox.wompi.co/v1/payment_links"
REDIRECT_URL = "https://example.com/thanks"  # optional
MACHINE_ID   = "M1"   # unique ID for this kiosk

AMOUNTS_COP = {
    "20 L": (4000, 100),  # 1:40
    "40 L": (8000, 200),  # 3:20
}

TECH_USER = "admin"
TECH_PASS = "agua123"

RELAY_PORT = "/dev/ttyUSB0"
RELAY_ON   = b'\xA0\x01\x01\xA2'
RELAY_OFF  = b'\xA0\x01\x00\xA1'

CALIB_PATH = Path.home() / ".campwater_calib.json"
CALIB_RECENT_SEC = 48 * 3600
HISTORY_MAX = 200
HISTORY_WINDOW = 10
BUFFER_MULT = 1.05
CLAMP_LOW = 0.80
CLAMP_HIGH = 1.50

LOG_DIR   = Path("/home/stephenmiller/campwater/logs")
SALES_DIR = LOG_DIR / "sales"
TX_LOG    = LOG_DIR / "transactions.log"

def _ensure_log_dirs():
    try:
        LOG_DIR.mkdir(parents=True, exist_ok=True)
        SALES_DIR.mkdir(parents=True, exist_ok=True)
    except Exception as e:
        print("⚠️ log dir err:", e)

_ensure_log_dirs()

def _ts_utc():
    return datetime.utcnow().strftime("%Y-%m-%dT%H:%M:%SZ")

def _jsonl(event: str, **fields):
    rec = {"ts": _ts_utc(), "event": event}
    rec.update(fields)
    try:
        with open(TX_LOG, "a", encoding="utf-8") as f:
            f.write(json.dumps(rec, ensure_ascii=False) + "\n")
    except Exception as e:
        print("⚠️ log write err:", e)

def _sale_csv(**row):
    day = datetime.utcnow().strftime("%Y-%m-%d")
    p = SALES_DIR / f"{day}.csv"
    fieldnames = [
        "ts", "sale_id", "product", "amount_cop", "amount_cents",
        "status", "reason", "seconds_target", "seconds_used", "machine_id",
        "wompi_id", "payment_link"
    ]
    row_full = {k: row.get(k) for k in fieldnames}
    row_full["ts"] = row_full.get("ts") or _ts_utc()
    try:
        newfile = not p.exists()
        with open(p, "a", newline="", encoding="utf-8") as f:
            w = csv.DictWriter(f, fieldnames=fieldnames)
            if newfile:
                w.writeheader()
            w.writerow(row_full)
    except Exception as e:
        print("⚠️ sale csv err:", e)

# =========================
# USB RELAY INIT
# =========================
ser = None
try:
    ser = serial.Serial(RELAY_PORT, 9600, timeout=1)
    print("✅ USB relay connected on", RELAY_PORT)
except Exception as e:
    print("⚠️ USB relay not available:", e)

# =========================
# Calibration Manager
# =========================
class CalibrationManager:
    def __init__(self, store_path: Path, default_map: dict):
        self.path = store_path
        self.defaults = {k: v[1] for k, v in default_map.items()}
        self._ensure()

    def _ensure(self):
        if not self.path.exists():
            self._write({"baseline": {}, "baseline_ts": {}, "history": {}})

    def _read(self):
        try:
            with open(self.path, "r") as f:
                return json.load(f)
        except Exception:
            return {"baseline": {}, "baseline_ts": {}, "history": {}}

    def _write(self, data):
        try:
            with open(self.path, "w") as f:
                json.dump(data, f, indent=2)
        except Exception as e:
            print("⚠️ calib write error:", e)

    def set_baseline(self, product: str, seconds: int):
        data = self._read()
        data.setdefault("baseline", {})[product] = int(seconds)
        data.setdefault("baseline_ts", {})[product] = int(time.time())
        self._write(data)

    def get_baseline(self, product: str):
        data = self._read()
        if product in data.get("baseline", {}):
            return int(data["baseline"][product])
        if product == "40 L" and "20 L" in data.get("baseline", {}):
            return int(data["baseline"]["20 L"] * 2)
        if product == "20 L" and "40 L" in data.get("baseline", {}):
            return int(round(data["baseline"]["40 L"] / 2))
        return int(self.defaults.get(product, 60))

    def get_baseline_ts(self, product: str):
        data = self._read()
        ts = data.get("baseline_ts", {}).get(product)
        if ts is None and product == "40 L":
            ts = data.get("baseline_ts", {}).get("20 L")
        if ts is None and product == "20 L":
            ts = data.get("baseline_ts", {}).get("40 L")
        return ts

    def record_fill(self, product: str, seconds_used: int):
        if seconds_used is None:
            return
        s = int(max(1, seconds_used))
        if s < 10 or s > 3600:
            return
        base = self.get_baseline(product) or 60
        if s < int(base * 0.6):
            return
        data = self._read()
        hist = data.setdefault("history", {}).setdefault(product, [])
        hist.append({"s": s, "t": int(time.time())})
        if len(hist) > HISTORY_MAX:
            del hist[0:len(hist)-HISTORY_MAX]
        self._write(data)

    def compute_runtime(self, product: str):
        base = self.get_baseline(product)
        base_ts = self.get_baseline_ts(product)
        now = time.time()
        if base_ts and (now - base_ts) <= CALIB_RECENT_SEC:
            return int(base)

        data = self._read()
        raw_hist = data.get("history", {}).get(product, [])
        if (not raw_hist) and product == "40 L":
            raw_hist = data.get("history", {}).get("20 L", [])
            scaled = [{"s": int(r.get("s", r)), "t": r.get("t", 0)} for r in raw_hist]
            for r in scaled:
                r["s"] = int(r["s"] * 2)
            raw_hist = scaled

        vals = []
        for r in raw_hist[-HISTORY_WINDOW:]:
            v = int(r.get("s", r)) if isinstance(r, dict) else int(r)
            if 10 <= v <= 3600:
                vals.append(v)

        if len(vals) >= HISTORY_WINDOW:
            if len(vals) >= 6:
                vals_sorted = sorted(vals)
                vals = vals_sorted[1:-1]
            avg = statistics.mean(vals)
            target = int(avg * BUFFER_MULT)
        else:
            target = int(base)

        lo = int(base * CLAMP_LOW)
        hi = int(base * CLAMP_HIGH)
        target = max(lo, min(hi, target))
        return int(target)

calib = CalibrationManager(CALIB_PATH, AMOUNTS_COP)

# =========================
# WOMPI HELPERS
# =========================
def create_payment_link(name, amount_cop, sale_id):
    headers = {
        "Authorization": f"Bearer {PRIVATE_KEY}",
        "Content-Type": "application/json",
    }
    payload = {
        "name": name,
        "description": f"{name} – {sale_id}",
        "currency": "COP",
        "amount_in_cents": int(amount_cop) * 100,
        "single_use": True,
        "expires_in_minutes": 5,
        "redirect_url": REDIRECT_URL,
        "collect_shipping": False,
        "customer_data": {"email": "tester@example.com"},
        # Metadata is kept, but Wompi Payment Links webhooks often don't echo it back.
        "metadata": {"sale_id": sale_id, "machine_id": MACHINE_ID},
        "reference": sale_id,
    }
    r = requests.post(WOMPI_API, headers=headers, json=payload, timeout=20)
    r.raise_for_status()
    d = r.json().get("data", {})
    wompi_id = d.get("id")
    link = f"https://checkout.wompi.co/l/{wompi_id}"
    return link, wompi_id

# =========================
# REMOTE STATUS POLLER
# =========================
class StatusPoller(threading.Thread):
    def __init__(self, sale_id: str, expected_cents: int, on_approved, on_declined, on_timeout, on_log):
        super().__init__(daemon=True)
        self.sale_id = sale_id
        self.expected_cents = int(expected_cents)
        self.on_approved = on_approved
        self.on_declined = on_declined
        self.on_timeout = on_timeout
        self.on_log = on_log
        self.stop_flag = False
        self.started_ts = time.time()
        self.saw_none = False  # guard against stale approvals

    def _fetch_json(self, url, params=None, tag=""):
        try:
            r = requests.get(url, params=params, timeout=6)
        except Exception as e:
            self.on_log("poll_error", sale_id=self.sale_id, src=tag, err=str(e))
            return {}
        try:
            return r.json() or {}
        except Exception as e:
            self.on_log("poll_json_error", sale_id=self.sale_id, src=tag, err=str(e))
            return {}

    def _get_status(self):
        # 1) Try keyed lookup
        data = self._fetch_json(STATUS_URL, params={"sale_id": self.sale_id}, tag="keyed")
        status = str(data.get("status") or "").upper()
        if status in ("NONE", "", "PENDING", "CREATED"):
            self.saw_none = True

        # 2) If not meaningful, fall back to server's "latest"
        if status in ("NONE", "", "PENDING", "CREATED"):
            latest = self._fetch_json(STATUS_URL, params=None, tag="latest")
            latest_status = str(latest.get("status") or "").upper()
            # Prefer whichever looks more meaningful
            if latest_status not in ("", "NONE", "PENDING", "CREATED"):
                latest["_src"] = "latest"
                return latest

        data["_src"] = "keyed"
        return data

    def run(self):
        # Best-effort reset (clears stale approvals if server supports it)
        try:
            requests.get(RESET_URL, params={"sale_id": self.sale_id}, timeout=4)
            self.on_log("server_reset_sent", sale_id=self.sale_id)
        except Exception as e:
            self.on_log("server_reset_failed", sale_id=self.sale_id, err=str(e))

        deadline = self.started_ts + 5*60  # 5 minutes
        last_status = None
        while not self.stop_flag and time.time() < deadline:
            data = self._get_status()
            status = str(data.get("status") or "").upper()
            ref    = data.get("ref")
            amt    = data.get("amt")
            if amt is None:
                amt = data.get("amount_in_cents")

            if status != last_status:
                self.on_log("poll_status",
                            sale_id=self.sale_id, status=status, ref=str(ref),
                            amt=str(amt), machine_id=MACHINE_ID, src=data.get("_src",""))
                last_status = status

            if status == "APPROVED" and str(amt) == str(self.expected_cents):
                # We accept if we've seen an earlier NONE/PENDING or after 5s.
                if self.saw_none or (time.time() - self.started_ts >= 5):
                    self.on_log("approved_detected", sale_id=self.sale_id, ref=str(ref), amt=str(amt), src=data.get("_src",""))
                    self.on_approved()
                    return

            if status == "DECLINED":
                self.on_log("declined_detected", sale_id=self.sale_id)
                self.on_declined()
                return

            time.sleep(1.25)

        if not self.stop_flag:
            self.on_log("payment_timeout", sale_id=self.sale_id)
            self.on_timeout()

    def stop(self):
        self.stop_flag = True

# =========================
# UI
# =========================
class App(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title("Water Wagon")
        try:
            self.attributes("-fullscreen", True)
        except Exception:
            pass
        self.configure(bg="white")
        self.update_idletasks()

        # runtime state
        self.machine_id = MACHINE_ID           # fixed: use configured ID
        self.qr_imgtk = None
        self.sale_id = None
        self.selection = None       # (label, amount, default_seconds)
        self.remaining = 0
        self.initial_target = 0
        self.filling_active = False
        self.exit_hold = None
        self.countdown_job = None
        self.poller = None
        self.last_wompi_id = None
        self.last_payment_link = None

        # calibration state
        self.calibrating = False
        self.calib_elapsed = 0
        self.calib_job = None
        self.calib_product = None

        # Technician long-press exit box
        self.exit_box = tk.Label(self, text="⏹️", bg="#ddd", width=6, height=2)
        self.exit_box.place(relx=0.9, rely=0.9)
        self.exit_box.bind("<ButtonPress-1>", self._start_exit_timer)
        self.exit_box.bind("<ButtonRelease-1>", self._cancel_exit_timer)

        self.show_welcome()

    # ---------- helpers ----------
    def _clear_screen(self):
        for w in self.winfo_children():
            if w is not self.exit_box:
                w.destroy()

    def _fmt_mmss(self, secs):
        m, s = divmod(max(0, int(secs)), 60)
        return f"{m:02}:{s:02}"

    def _log(self, event: str, **fields):
        fields.setdefault("sale_id", self.sale_id)
        fields.setdefault("machine_id", self.machine_id)
        _jsonl(event, **fields)

    def _sale_row(self, **fields):
        fields.setdefault("sale_id", self.sale_id)
        fields.setdefault("machine_id", self.machine_id)
        _sale_csv(**fields)

    # ---------- Screens ----------
    def show_welcome(self):
        if self.poller:
            try: self.poller.stop()
            except Exception: pass
            self.poller = None

        self._clear_screen()
        frame = tk.Frame(self, bg="#4FA9DC")
        frame.pack(expand=True, fill="both")
        tk.Label(frame, text="Bienvenido al Water Wagon",
                 font=("Arial", 36, "bold"), bg="#4FA9DC", fg="white").pack(pady=80)
        tk.Button(frame, text="TOCAR PARA INICIAR",
                  font=("Arial", 28, "bold"),
                  bg="white", fg="#4FA9DC",
                  width=20, height=2,
                  command=self.show_products).pack(pady=40)

    def show_products(self):
        self._clear_screen()
        tk.Label(self, text="Seleccione producto",
                 font=("Arial", 30, "bold"), bg="white").pack(pady=40)
        for label, (amount, seconds) in AMOUNTS_COP.items():
            tk.Button(self, text=f"{label} – ${amount:,} COP",
                      font=("Arial", 26), width=25, height=3,
                      command=lambda l=label,a=amount,s=seconds: self.start_checkout(l,a,s)).pack(pady=20)

    def start_checkout(self, label, amount, seconds):
        self.sale_id = f"sale-{int(time.time())}"
        self.selection = (label, amount, seconds)
        self.last_wompi_id = None
        self.last_payment_link = None

        self._log("checkout_started", product=label, amount_cop=amount, amount_cents=int(amount)*100)

        self._clear_screen()
        tk.Label(self, text=f"{label} – ${amount:,} COP",
                 font=("Arial", 28), bg="white").pack(pady=20)

        tk.Button(self, text="Pay with Nequi (Wompi)",
                  font=("Arial", 24), bg="#4FA9DC", fg="white",
                  command=self.pay_nequi).pack(pady=20)

        self.qr_label = tk.Label(self, bg="white")
        self.qr_label.pack(pady=10)

        self.status_label = tk.Label(self, text="",
                                     font=("Arial", 22), bg="white")
        self.status_label.pack(pady=10)

    def pay_nequi(self):
        label, amount, _seconds_fallback = self.selection
        expected_cents = int(amount) * 100

        # best-effort reset on server to avoid stale approvals
        try:
            requests.get(RESET_URL, params={"sale_id": self.sale_id}, timeout=4)
            self._log("server_reset_sent")
        except Exception as e:
            self._log("server_reset_failed", err=str(e))

        try:
            link, wompi_id = create_payment_link(label, amount, self.sale_id)
            self.last_wompi_id = wompi_id
            self.last_payment_link = link
            expires_at = datetime.utcnow().timestamp() + 5*60
            self._log("payment_link_created", wompi_id=wompi_id, link=link, expires_at=int(expires_at))
            self._sale_row(product=label, amount_cop=amount, amount_cents=expected_cents,
                           status="LINK_CREATED", wompi_id=wompi_id, payment_link=link)
        except Exception as e:
            self._log("wompi_error", err=str(e))
            messagebox.showerror("Wompi error", str(e))
            return

        qr = qrcode.make(link).resize((360, 360))
        self.qr_imgtk = ImageTk.PhotoImage(qr)
        self.qr_label.config(image=self.qr_imgtk)
        self.status_label.config(text="Escanee el QR con Nequi…")

        # start status poller
        def on_ok():
            self._log("approved_ui_transition")
            self.after(0, self.show_payment_confirmed)

        def on_no():
            self._sale_row(status="DECLINED", product=label, amount_cop=amount, amount_cents=expected_cents,
                           wompi_id=self.last_wompi_id, payment_link=self.last_payment_link)
            self._log("declined_ui")
            self.after(0, lambda: messagebox.showerror("Pago rechazado", "El pago fue rechazado."))

        def on_to():
            self._sale_row(status="TIMEOUT", product=label, amount_cop=amount, amount_cents=expected_cents,
                           wompi_id=self.last_wompi_id, payment_link=self.last_payment_link)
            self._log("link_timeout_ui")
            self.after(0, lambda: messagebox.showwarning("Tiempo agotado", "El enlace expiró."))

        self.poller = StatusPoller(
            self.sale_id, expected_cents,
            on_approved=on_ok, on_declined=on_no, on_timeout=on_to,
            on_log=lambda ev, **f: self._log(ev, **f)
        )
        self.poller.start()

    def show_payment_confirmed(self):
        if self.poller:
            try: self.poller.stop()
            except Exception: pass
            self.poller = None
        self._clear_screen()
        tk.Label(self, text="✅ Pago Aceptado",
                 font=("Arial", 32, "bold"), fg="green", bg="white").pack(expand=True)
        if self.selection:
            label, amount, _ = self.selection
            self._sale_row(status="APPROVED", product=label, amount_cop=amount, amount_cents=int(amount)*100,
                           wompi_id=self.last_wompi_id, payment_link=self.last_payment_link)
        self.after(1500, self.show_place_bottle)

    def show_place_bottle(self):
        self._clear_screen()
        tk.Label(self, text="Coloque el botellón sobre la reja",
                 font=("Arial", 28, "bold"), bg="white").pack(pady=40)
        tk.Button(self, text="Iniciar Proceso de Llenar",
                  font=("Arial", 24), bg="green", fg="white",
                  width=25, height=2,
                  command=self.start_filling).pack(pady=40)

    def start_filling(self):
        label, _, default_sec = self.selection
        target = calib.compute_runtime(label)
        min_allowed = int(default_sec * 0.60)
        if target < min_allowed:
            target = default_sec

        self.initial_target = int(target)
        self.remaining = int(target)
        self.filling_active = True

        self._log("fill_started", product=label, seconds_target=self.initial_target)
        print(f"[runtime] {label}: target={target}s (default={default_sec})")

        self._clear_screen()
        tk.Label(self, text="💧 Botella llenándose…",
                 font=("Arial", 28, "bold"), bg="white").pack(pady=20)

        self.timer_label = tk.Label(self, text=self._fmt_mmss(self.remaining),
                                    font=("Arial", 26), bg="white")
        self.timer_label.pack(pady=10)

        tk.Label(self, text=f"Objetivo: {self._fmt_mmss(self.initial_target)}",
                 font=("Arial", 18), bg="white", fg="#555").pack(pady=(0, 10))

        btn_bar = tk.Frame(self, bg="white")
        btn_bar.pack(pady=30)

        tk.Button(btn_bar, text="⛔ PARADA DE EMERGENCIA",
                  font=("Arial", 22), bg="red", fg="white",
                  width=25, height=2,
                  command=lambda: self.pause_filling(reason="emergencia")).pack(pady=10)

        tk.Button(btn_bar, text="🔁 Cambiar botellón",
                  font=("Arial", 22), bg="#f0ad4e", fg="white",
                  width=25, height=2,
                  command=lambda: self.pause_filling(reason="cambio")).pack(pady=10)

        tk.Button(btn_bar, text="✅ Terminar",
                  font=("Arial", 22), bg="blue", fg="white",
                  width=25, height=2,
                  command=self.early_finish).pack(pady=10)

        self._valve_on()
        self._tick()

    def pause_filling(self, reason="emergencia"):
        self.filling_active = False
        self._valve_off()
        if self.countdown_job:
            try: self.after_cancel(self.countdown_job)
            except Exception: pass
        self._log("fill_paused", reason=reason, seconds_remaining=int(self.remaining))

        self._clear_screen()
        title = "⏸️ Llenado detenido" if reason == "emergencia" else "⏸️ Pausa para cambiar botellón"
        msg = "¿Seguir llenando?" if reason == "emergencia" else "Coloque el botellón sobre la reja y continúe"
        tk.Label(self, text=title, font=("Arial", 28, "bold"), bg="white").pack(pady=20)
        tk.Label(self, text=msg,   font=("Arial", 22), bg="white", fg="green").pack(pady=10)

        tk.Label(self, text=f"Tiempo restante: {self._fmt_mmss(self.remaining)}",
                 font=("Arial", 22), bg="white").pack(pady=10)

        btn_bar = tk.Frame(self, bg="white"); btn_bar.pack(pady=15)
        tk.Button(btn_bar, text="✅ Seguir",
                  font=("Arial", 24), bg="green", fg="white",
                  width=20, command=self.resume_filling).pack(pady=5)
        tk.Button(btn_bar, text="✅ Terminar",
                  font=("Arial", 24), bg="blue", fg="white",
                  width=20, command=self.early_finish).pack(pady=5)
        tk.Button(btn_bar, text="❌ Cancelar",
                  font=("Arial", 24), bg="red", fg="white",
                  width=20, command=self.show_welcome).pack(pady=5)

    def resume_filling(self):
        if self.remaining <= 0:
            self.show_thankyou()
            return
        self.filling_active = True
        self._log("fill_resumed", seconds_remaining=int(self.remaining))

        self._clear_screen()
        tk.Label(self, text="💧 Botella llenándose…",
                 font=("Arial", 28, "bold"), bg="white").pack(pady=20)
        self.timer_label = tk.Label(self, text=self._fmt_mmss(self.remaining),
                                    font=("Arial", 26), bg="white")
        self.timer_label.pack(pady=10)

        tk.Label(self, text=f"Objetivo: {self._fmt_mmss(self.initial_target)}",
                 font=("Arial", 18), bg="white", fg="#555").pack(pady=(0, 10))

        btn_bar = tk.Frame(self, bg="white")
        btn_bar.pack(pady=30)
        tk.Button(btn_bar, text="⏸️ Parada de emergencia",
                  font=("Arial", 22), bg="red", fg="white",
                  width=25, height=2,
                  command=lambda: self.pause_filling(reason="emergencia")).pack(pady=10)
        tk.Button(btn_bar, text="🔁 Cambiar botellón",
                  font=("Arial", 22), bg="#f0ad4e", fg="white",
                  width=25, height=2,
                  command=lambda: self.pause_filling(reason="cambio")).pack(pady=10)
        tk.Button(btn_bar, text="✅ Terminar",
                  font=("Arial", 22), bg="blue", fg="white",
                  width=25, height=2,
                  command=self.early_finish).pack(pady=10)

        self._valve_on()
        self._tick()

    def _tick(self):
        if self.filling_active and self.remaining > 0:
            self.remaining -= 1
            if hasattr(self, "timer_label"):
                self.timer_label.config(text=self._fmt_mmss(self.remaining))
            self.countdown_job = self.after(1000, self._tick)
        elif self.remaining <= 0:
            try:
                product = self.selection[0]
                calib.record_fill(product, self.initial_target)
            except Exception as e:
                print("⚠️ record_fill (normal) error:", e)
            self._valve_off()
            self._log("fill_completed", seconds_used=int(self.initial_target), reason="countdown_complete")
            if self.selection:
                label, amount, _ = self.selection
                self._sale_row(status="FILLED", product=label, amount_cop=amount,
                               amount_cents=int(amount)*100, seconds_target=int(self.initial_target),
                               seconds_used=int(self.initial_target))
            self.show_thankyou()

    def early_finish(self):
        self.filling_active = False
        if self.countdown_job:
            try: self.after_cancel(self.countdown_job)
            except Exception: pass
        used = max(0, int(self.initial_target - self.remaining))
        try:
            product = self.selection[0]
            calib.record_fill(product, used)
        except Exception as e:
            print("⚠️ record_fill (early) error:", e)
        self._valve_off()
        self._log("fill_completed", seconds_used=int(used), reason="manual_finish")
        if self.selection:
            label, amount, _ = self.selection
            self._sale_row(status="FILLED", product=label, amount_cop=amount,
                           amount_cents=int(amount)*100, seconds_target=int(self.initial_target),
                           seconds_used=int(used))
        self._clear_screen()
        frame = tk.Frame(self, bg="#4FA9DC"); frame.pack(expand=True, fill="both")
        tk.Label(frame, text="✅ Gracias por usar Water Wagon",
                 font=("Arial", 32, "bold"), bg="#4FA9DC", fg="white").pack(expand=True)
        self.after(2000, self.show_welcome)

    def show_thankyou(self):
        self.filling_active = False
        self._valve_off()
        self._clear_screen()
        frame = tk.Frame(self, bg="#4FA9DC")
        frame.pack(expand=True, fill="both")
        tk.Label(frame, text="✅ Gracias por usar Water Wagon",
                 font=("Arial", 32, "bold"), bg="#4FA9DC", fg="white").pack(expand=True)
        self.after(4000, self.show_welcome)

    # ---------- Valve control ----------
    def _valve_on(self):
        if not ser:
            print("(Simulated) Valve ON")
            return
        try:
            ser.write(RELAY_ON)
        except Exception as e:
            print("Relay ON error:", e)

    def _valve_off(self):
        if not ser:
            print("(Simulated) Valve OFF")
            return
        try:
            ser.write(RELAY_OFF)
        except Exception as e:
            print("Relay OFF error:", e)

    # ---------- Restricted access / Technician Menu ----------
    def _start_exit_timer(self, event):
        self.exit_hold = self.after(4000, self._restricted_access)
    def _cancel_exit_timer(self, event):
        if self.exit_hold: self.after_cancel(self.exit_hold)

    def _restricted_access(self):
        user = simpledialog.askstring("Acceso restringido", "Usuario:", parent=self)
        if user is None:
            return
        pwd = simpledialog.askstring("Acceso restringido", "Contraseña:", show="*", parent=self)
        if pwd is None:
            return
        if user == TECH_USER and pwd == TECH_PASS:
            self.show_admin_menu()
        else:
            messagebox.showerror("Error", "Credenciales inválidas")

    def show_admin_menu(self):
        self._clear_screen()
        tk.Label(self, text="⚙️ Menú de Técnico", font=("Arial", 28, "bold"), bg="white").pack(pady=20)

        btns = tk.Frame(self, bg="white"); btns.pack(pady=20)
        tk.Button(btns, text="Calibrar 20 L",
                  font=("Arial", 22), width=25, height=2,
                  command=lambda: self.show_calibration_intro("20 L")).pack(pady=10)
        tk.Button(btns, text="Calibrar 40 L",
                  font=("Arial", 22), width=25, height=2,
                  command=lambda: self.show_calibration_intro("40 L")).pack(pady=10)

        tk.Button(btns, text="Volver al inicio",
                  font=("Arial", 22), width=25, height=2,
                  command=self.show_welcome).pack(pady=10)

        tk.Button(btns, text="Salir del programa",
                  font=("Arial", 22), bg="#444", fg="white",
                  width=25, height=2,
                  command=self._exit_program).pack(pady=10)

    def _exit_program(self):
        self.quit()
        os._exit(0)

    # ---------- Calibration flow ----------
    def show_calibration_intro(self, product: str):
        self._clear_screen()
        tk.Label(self, text=f"Calibración {product}",
                 font=("Arial", 28, "bold"), bg="white").pack(pady=15)
        tk.Label(self, text="Coloque el botellón vacío listo para llenar.\n"
                            "Presione “Iniciar calibración” y pulse “Terminar medición” cuando llegue al nivel correcto.",
                 font=("Arial", 18), bg="white", justify="center").pack(pady=10)

        info = tk.Label(self, text="Tiempo medido: 00:00", font=("Arial", 22), bg="white")
        info.pack(pady=10)

        bar = tk.Frame(self, bg="white"); bar.pack(pady=15)

        def start():
            self.calibrating = True
            self.calib_product = product
            self.calib_elapsed = 0
            info.config(text="Tiempo medido: 00:00")
            self._valve_on()
            self._calib_tick(info)

        def finish():
            if not self.calibrating:
                return
            self.calibrating = False
            if self.calib_job:
                try: self.after_cancel(self.calib_job)
                except Exception: pass
            self._valve_off()
            secs = max(1, int(self.calib_elapsed))
            calib.set_baseline(product, secs)
            messagebox.showinfo("Calibración",
                                f"Baseline para {product} guardada: {self._fmt_mmss(secs)}")
            self.show_admin_menu()

        def cancel():
            self.calibrating = False
            if self.calib_job:
                try: self.after_cancel(self.calib_job)
                except Exception: pass
            self._valve_off()
            self.show_admin_menu()

        tk.Button(bar, text="Iniciar calibración",
                  font=("Arial", 22), bg="green", fg="white",
                  width=20, command=start).pack(pady=5)
        tk.Button(bar, text="Terminar medición",
                  font=("Arial", 22), bg="blue", fg="white",
                  width=20, command=finish).pack(pady=5)
        tk.Button(bar, text="Cancelar",
                  font=("Arial", 22), bg="red", fg="white",
                  width=20, command=cancel).pack(pady=5)

    def _calib_tick(self, info_label: tk.Label):
        if self.calibrating:
            self.calib_elapsed += 1
            info_label.config(text=f"Tiempo medido: {self._fmt_mmss(self.calib_elapsed)}")
            self.calib_job = self.after(1000, lambda: self._calib_tick(info_label))

# =========================
# MAIN
# =========================
def main():
    app = App()
    app.mainloop()

if __name__ == "__main__":
    main()

    # here is the app that goes on my server

    # app.py (server v13)
from flask import Flask, request, jsonify

app = Flask(__name__)

last_event = {}

@app.route("/webhook", methods=["POST"])
def webhook():
    global last_event
    event = request.get_json(silent=True) or {}
    tx = (event.get("data") or {}).get("transaction", {}) or {}
    status = tx.get("status")
    ref    = tx.get("reference")
    amt    = tx.get("amount_in_cents")
    tid    = tx.get("id")

    # Save minimal state for Pi
    last_event = {"status": status, "ref": ref, "amt": amt}

    # Log like the old Pi server did
    print("🔔 Webhook from Wompi:")
    print("   status:", status, "| ref:", ref, "| amount:", amt, "| tx_id:", tid)

    if status == "APPROVED":
        print(f"✅ APPROVED for reference {ref} — trigger valve here")
    elif status == "DECLINED":
        print(f"❌ DECLINED for reference {ref}")
    else:
        print(f"ℹ️ Status {status} for reference {ref}")

    return jsonify({"received": True}), 200

@app.route("/status", methods=["GET"])
def status():
    return jsonify(last_event or {"status": "none"})

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)

    #NGINX current

    stephenmiller@192 ~ % ssh root@174.138.87.131
Welcome to Ubuntu 25.04 (GNU/Linux 6.14.0-34-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Sat Nov  1 22:35:39 UTC 2025

  System load:  0.0                Processes:             117
  Usage of /:   12.3% of 23.10GB   Users logged in:       1
  Memory usage: 30%                IPv4 address for eth0: 174.138.87.131
  Swap usage:   0%                 IPv4 address for eth0: 10.17.0.5

14 updates can be applied immediately.
To see these additional updates run: apt list --upgradable


root@ubuntu-s-1vcpu-1gb-nyc3-01:~# sudo nginx -T | less








}
# configuration file /etc/letsencrypt/options-ssl-nginx.conf:
# This file contains important security parameters. If you modify this file
# manually, Certbot will be unable to automatically provide future security
# updates. Instead, Certbot will print and log an error message with a path to
# the up-to-date file that you will need to refer to when manually updating
# this file. Contents are based on https://ssl-config.mozilla.org

ssl_session_cache shared:le_nginx_SSL:10m;
ssl_session_timeout 1440m;
ssl_session_tickets off;

ssl_protocols TLSv1.2 TLSv1.3;
ssl_prefer_server_ciphers off;

ssl_ciphers "ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384";

(END)

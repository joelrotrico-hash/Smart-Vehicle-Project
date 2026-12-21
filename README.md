# licence_auth.py  -  Fingerprint + driving-licence authentication (single program)
# Board : Raspberry Pi Pico 2W (MicroPython)
# Parts : R302 fingerprint, NEO-M8N GPS (date), 16x2 I2C LCD, green LED, red LED, buzzer
#
# MODE = "ENROLL" : run from Thonny, stores a finger in the R302 (do this once per driver)
# MODE = "RUN"    : save as main.py on the Pico; the ignition LED turns on only for a
#                   registered finger whose licence has not expired
import time, struct, network, ntptime
from machine import Pin, UART, I2C, RTC

MODE = "RUN"                       # "ENROLL" or "RUN"

# ------------------------------------------------------------- settings
# Licence records: fingerprint ID -> details. Edit this table for your drivers.
LICENCES = {
    1: {"name": "Owner",  "licence": "TN59 2020 0001234", "expiry": "2040-12-31"},
    2: {"name": "Friend", "licence": "TN59 2021 0005678", "expiry": "2027-06-30"},
}

WIFI_SSID, WIFI_PASS = "YOUR_HOTSPOT_NAME", "YOUR_HOTSPOT_PASSWORD"   # only used to get the date
TZ_OFFSET_S = 19800                # India +5:30
FALLBACK_DATE = None               # e.g. "2026-12-20" if you have no GPS fix and no Wi-Fi

MAX_FAILS, LOCKOUT_S = 3, 30       # wrong fingers before lock-out

FP_TX, FP_RX = 0, 1                # R302 on UART0
GPS_TX, GPS_RX = 4, 5              # NEO-M8N on UART1
I2C_SDA, I2C_SCL = 8, 9            # LCD on I2C0
LED_GREEN, LED_RED, BUZZER = 15, 14, 13
LCD_ADDR = 0x27                    # try 0x3F if the LCD stays blank

# ------------------------------------------------------------- R302 driver
OK = 0x00


class R30x:
    def __init__(self, uart, address=0xFFFFFFFF, password=0):
        self.u, self.addr, self.password = uart, address, password

    def _readn(self, n, deadline):
        buf = b""
        while len(buf) < n:
            c = self.u.read(n - len(buf))
            if c:
                buf += c
            elif time.ticks_diff(deadline, time.ticks_ms()) < 0:
                return None
            else:
                time.sleep_ms(1)
        return buf

    def _cmd(self, payload, timeout=2000):
        while self.u.any():
            self.u.read()
        pkt = struct.pack(">HIBH", 0xEF01, self.addr, 0x01, len(payload) + 2) + bytes(payload)
        self.u.write(pkt + struct.pack(">H", sum(pkt[6:]) & 0xFFFF))
        deadline = time.ticks_add(time.ticks_ms(), timeout)
        head = self._readn(9, deadline)
        if not head or head[:2] != b"\xef\x01" or head[6] != 0x07:
            return None
        body = self._readn((head[7] << 8) | head[8], deadline)
        return None if body is None else body[:-2]

    def _code(self, payload, timeout=2000):
        r = self._cmd(payload, timeout)
        return r[0] if r else 0xFF

    def verify(self):
        r = self._cmd([0x13] + list(struct.pack(">I", self.password)))
        return bool(r) and r[0] == OK

    def get_image(self):
        return self._code([0x01])

    def img2tz(self, buf):
        return self._code([0x02, buf])

    def search(self, buf=1, start=0, count=200):
        r = self._cmd([0x04, buf] + list(struct.pack(">HH", start, count)), 3000)
        if not r or r[0] != OK:
            return (r[0] if r else 0xFF), -1
        return OK, struct.unpack(">H", r[1:3])[0]

    def reg_model(self):
        return self._code([0x05])

    def store(self, buf, fid):
        return self._code([0x06, buf] + list(struct.pack(">H", fid)))


# ------------------------------------------------------------- LCD driver
class LCD:
    BL, EN, RS = 0x08, 0x04, 0x01

    def __init__(self, i2c, addr):
        self.i2c, self.addr = i2c, addr
        time.sleep_ms(50)
        for _ in range(3):
            self._nib(0x30)
            time.sleep_ms(5)
        self._nib(0x20)
        for c in (0x28, 0x0C, 0x06, 0x01):
            self._byte(c, 0)
            time.sleep_ms(3)

    def _nib(self, n, rs=0):
        d = (n & 0xF0) | rs
        self.i2c.writeto(self.addr, bytes([d | self.EN | self.BL]))
        time.sleep_us(2)
        self.i2c.writeto(self.addr, bytes([d | self.BL]))
        time.sleep_us(60)

    def _byte(self, v, rs):
        self._nib(v & 0xF0, rs)
        self._nib((v << 4) & 0xF0, rs)

    def show(self, a, b=""):
        for row, t in enumerate((a, b)):
            self._byte(0x80 | (0x40 if row else 0), 0)
            for ch in "{:<16}".format(t)[:16]:
                self._byte(ord(ch), self.RS)


# ------------------------------------------------------------- hardware
fp = R30x(UART(0, baudrate=57600, tx=Pin(FP_TX), rx=Pin(FP_RX)))
gps_uart = UART(1, baudrate=9600, tx=Pin(GPS_TX), rx=Pin(GPS_RX), rxbuf=1024)
lcd = LCD(I2C(0, sda=Pin(I2C_SDA), scl=Pin(I2C_SCL), freq=100000), LCD_ADDR)
green, red, buzzer = Pin(LED_GREEN, Pin.OUT), Pin(LED_RED, Pin.OUT), Pin(BUZZER, Pin.OUT)


def beep(ms=150, n=1, gap=100):
    for _ in range(n):
        buzzer.on(); time.sleep_ms(ms); buzzer.off(); time.sleep_ms(gap)


# ------------------------------------------------------------- date (GPS, then Wi-Fi/NTP)
_gps_buf = [b""]
_clock_ok = [False]


def gps_poll():
    """Read NEO-M8N sentences; on a valid fix set the Pico clock to GPS UTC."""
    n = gps_uart.any()
    if n:
        _gps_buf[0] = (_gps_buf[0] + gps_uart.read(n))[-1024:]
    while b"\n" in _gps_buf[0]:
        line, _gps_buf[0] = _gps_buf[0].split(b"\n", 1)
        try:
            f = line.decode().strip().split("*")[0].split(",")
            if f[0][3:6] == "RMC" and f[2] == "A":          # valid fix
                t, d = f[1], f[9]
                RTC().datetime((2000 + int(d[4:6]), int(d[2:4]), int(d[0:2]), 0,
                                int(t[0:2]), int(t[2:4]), int(t[4:6]), 0))
                _clock_ok[0] = True
        except Exception:
            pass


def wifi_time():
    try:
        w = network.WLAN(network.STA_IF)
        w.active(True)
        w.connect(WIFI_SSID, WIFI_PASS)
        t0 = time.ticks_ms()
        while not w.isconnected() and time.ticks_diff(time.ticks_ms(), t0) < 15000:
            time.sleep_ms(200)
        if w.isconnected():
            ntptime.settime()
            _clock_ok[0] = True
    except Exception:
        pass


def today():
    """Local date as YYYY-MM-DD, or None if no trustworthy date is available."""
    if _clock_ok[0]:
        t = time.localtime(time.time() + TZ_OFFSET_S)
        return "%04d-%02d-%02d" % t[:3]
    return FALLBACK_DATE


# ------------------------------------------------------------- authentication
def deny(line2):
    red.on(); beep(300, 2)
    lcd.show("Access denied", line2)
    time.sleep(2)
    red.off()


def authenticate():
    """Return (id, record) for a registered finger with a valid licence."""
    fails = 0
    while True:
        gps_poll()
        lcd.show("Place finger", today() or "Waiting for date")
        if fp.get_image() == OK and fp.img2tz(1) == OK:
            code, fid = fp.search()
            if code == OK:
                rec = LICENCES.get(fid)
                d = today()
                if rec is None:
                    deny("Not in records")
                elif d is None:
                    deny("No date")
                elif rec["expiry"] < d:            # ISO dates compare correctly as text
                    deny("Licence expired")
                else:
                    return fid, rec
            else:
                fails += 1
                deny("Not matched")
                if fails >= MAX_FAILS:
                    red.on(); beep(600)
                    for s in range(LOCKOUT_S, 0, -1):
                        lcd.show("Too many tries", "Wait %2d s" % s)
                        time.sleep(1)
                    red.off(); fails = 0
            while fp.get_image() == OK:            # wait for finger to be lifted
                time.sleep_ms(100)
        time.sleep_ms(150)


def run():
    lcd.show("Smart Vehicle", "Licence check")
    if not fp.verify():
        lcd.show("Fingerprint", "sensor error")
        while True:
            red.toggle(); time.sleep_ms(300)
    lcd.show("Getting date...", "")
    t0 = time.ticks_ms()
    while not _clock_ok[0] and time.ticks_diff(time.ticks_ms(), t0) < 10000:
        gps_poll(); time.sleep_ms(100)             # try GPS for 10 s first
    if not _clock_ok[0]:
        wifi_time()                                # then Wi-Fi / NTP
    fid, rec = authenticate()
    green.on()                                     # ignition enabled (use a relay on a real vehicle)
    beep(100, 2)
    lcd.show("Welcome", rec["name"][:16])
    print("Started by:", rec["name"], rec["licence"], "valid till", rec["expiry"])
    while True:
        time.sleep(1)                              # vehicle running; Implementation 2 plugs in here


# ------------------------------------------------------------- enrolment
def enroll():
    if not fp.verify():
        print("Fingerprint sensor not found - check TX/RX wiring"); return
    fid = int(input("Fingerprint ID (must match the key in LICENCES, 1-199): "))
    print("Place finger...")
    while fp.get_image() != OK: time.sleep_ms(200)
    assert fp.img2tz(1) == OK, "image 1 failed"
    print("Remove finger"); time.sleep(1)
    while fp.get_image() == OK: time.sleep_ms(200)
    print("Place the SAME finger again...")
    while fp.get_image() != OK: time.sleep_ms(200)
    assert fp.img2tz(2) == OK, "image 2 failed"
    assert fp.reg_model() == OK, "fingers did not match, try again"
    assert fp.store(1, fid) == OK, "store failed"
    print("Saved as ID", fid, "- now add this ID to the LICENCES table")


if MODE == "ENROLL":
    enroll()
else:
    run()

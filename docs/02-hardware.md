# 02 — Hardware

> **WIP / DRAFT** — Unvalidated design under review. GPIOs below are a proposed mapping for a generic ESP32 DevKit; confirm against your board silkscreen before wiring. Not build-ready until Step 0.

## Approach

Document the **parts and GPIO wiring**, not a specific all-in-one product. Any ESP32 with free UART + TWAI pins works; the PoC assumes a common **ESP32 DevKit** plus discrete modules.

Optional later: boards that integrate CAN + SD (WeAct CAN485, LILYGO T-CAN485, etc.) — map their silkscreen to the same functions in the pin table below.

## OBD-II Port on Zero Motorcycles

Standard J1962 16-pin connector, **non-standard pin assignments**.

**Location**: Under the seat on 2017+ models (T45 Torx bolts). Older models: above the motor (hard to reach).

### Pinout

| OBD-II Pin | Function | Interface | Notes |
|---|---|---|---|
| 5 | Signal Ground | Both | Common ground |
| 6 | CAN-H | CAN bus | Standard position |
| 8 | MBB Serial RX | UART | Bike receives (connect ESP32 TX here) |
| 9 | MBB Serial TX | UART | Bike transmits (connect ESP32 RX here) |
| 12 | 3.3V power out | Power | **Only wired on 2012-2016; absent on 2017+** |
| 14 | CAN-L | CAN bus | Standard position |
| 16 | Battery 12V | Power | **Not wired on pre-2017; may be present on 2017+** |

**Voltage levels**: Serial is 3.3V TTL — directly ESP32-compatible. Never connect 5V to data lines.

## Components → GPIO map (draft)

**Single source of truth** for PoC wiring and ESPHome YAML. Other docs should link here instead of inventing pins.

### Required for Step 1 (serial + CAN)

| Function | ESP32 GPIO (DevKit draft) | Connects to | Notes |
|---|---|---|---|
| GND | GND | OBD Pin 5, transceiver GND | Common ground |
| MBB UART TX | **GPIO17** | OBD Pin 8 (MBB RX) | ESP → bike, 38400 8N1 |
| MBB UART RX | **GPIO16** | OBD Pin 9 (MBB TX) | Bike → ESP |
| CAN TWAI TX | **GPIO5** | SN65HVD230 **TXD** | Required for TWAI init; use `mode: LISTENONLY` |
| CAN TWAI RX | **GPIO4** | SN65HVD230 **RXD** | |
| CAN transceiver VCC | 3.3V | SN65HVD230 VCC | 3.3V module only |
| CAN-H / CAN-L | — | OBD Pin 6 / 14 via SN65HVD230 CANH/CANL | No extra 120Ω terminator |

### Optional (later steps)

| Function | ESP32 GPIO (draft) | Connects to | Notes |
|---|---|---|---|
| GPS UART TX | GPIO25 | GPS module RX | Often unused if GPS is RX-only |
| GPS UART RX | GPIO26 | GPS module TX | 9600 NMEA |
| Button | GPIO33 | Momentary switch to GND | `INPUT_PULLUP` |
| Status LED | GPIO32 | LED + resistor | Optional |
| SD SPI CLK | GPIO18 | SD module CLK | Step 5+ |
| SD SPI MISO | GPIO19 | SD module MISO | |
| SD SPI MOSI | GPIO23 | SD module MOSI | |
| SD SPI CS | GPIO15 | SD module CS | |

```
OBD-II                          Modules                         ESP32 DevKit
Pin 5  GND  ────────────────────┴───────────────────────────── GND
Pin 8  MBB RX ──────────────────────────────────────────────── GPIO17 (TX)
Pin 9  MBB TX ──────────────────────────────────────────────── GPIO16 (RX)

Pin 6  CAN-H ──┐
               ├── SN65HVD230 ── TXD ───────────────────────── GPIO5
Pin 14 CAN-L ──┘              ── RXD ───────────────────────── GPIO4
                              ── VCC ───────────────────────── 3.3V
                              ── GND ───────────────────────── GND

USB ────────────────────────────────────────────────────────── ESP32 USB (bench power)
```

**Do NOT add a 120-ohm termination resistor** — the bike's CAN bus is already terminated at both ends.

Optional while validating firmware: leave SN65HVD230 **TXD disconnected** so a misconfigured non-listen-only build cannot drive the bus. Prefer YAML `mode: LISTENONLY` once verified (see `04-canbus.md`).

GPIOs are remappable on ESP32; the numbers above are a consistent draft for this project. Avoid GPIO6–11 (flash), and be careful with strapping pins (0, 2, 12, 15) if your board behaves oddly at boot.

## Bill of Materials

### Phase 1 — Bench/Garage PoC (~$18–30)

| Item | Role | Qty | Price | Notes |
|---|---|---|---|---|
| ESP32 DevKit (WROOM-32 or similar) | MCU + WiFi | 1 | $4–8 | Any ESP32 with USB |
| SN65HVD230 breakout | CAN PHY (3.3V) | 1 | $2–3 | Not a 5V-only transceiver |
| OBD-II J1962 male pigtail | Bike connector | 1 | $8–12 | Open-end wires |
| Dupont jumpers F–F | Prototyping | 1 pack | $2–3 | |
| USB cable | Power + flash | 1 | $2–3 | |

### Phase 1 add-ons (as needed by PoC step)

| Item | Role | When | Price |
|---|---|---|---|
| FTDI TTL-232R-3V3 (or any 3.3V USB-TTL) | Step 0 laptop serial | Step 0 | $5–25 |
| SPI micro SD module + card | Offline CSV log | Step 5+ | $5–7 |
| NEO-6M (or similar) GPS (optional) | Ride route logging, GPS automations | Step 3+ | $3–5 |
| 12mm IP67 momentary button | Automations | Step 4+ | $2–3 |

### Phase 2 — Riding-capable (add ~$15–25)

| Item | Role | Qty | Price |
|---|---|---|---|
| Buck converter MP1584EN (12V→5V) | Bike power | 1 | $1.50 |
| SMBJ16A TVS | Load-dump clamp | 1 | $1 |
| 1N4007 or P-ch MOSFET | Reverse polarity | 1 | $0.50 |
| 2A fuse + holder | Protection | 1 | $2–3 |
| IP65 enclosure + PG7 glands | Weatherproofing | 1 set | $6–10 |

### Phase 3 — Production quality (add ~$15–40)

| Item | Role | Notes |
|---|---|---|
| TP4056 + 18650 | Key-off / Mode 3 power | Phase 3+ |
| Shielded OBD pigtail | EMI / durability | Optional |
| Rubber bobbins + conformal coat | Vibration / moisture | Optional |

## Wiring — motorcycle 12V (draft, Phase 2+)

```
12V accessory ──2A fuse──▶ 1N4007 ──▶ SMBJ16A ──▶ MP1584EN ──▶ 5V ──▶ ESP32 Vin
(or OBD Pin 16)            (reverse     (TVS to      (buck
                            polarity)    GND)         converter)
```

Zero's 12V DC-DC typically runs only when keyed on. Always-on needs LiPo backup (Phase 3).

## Optional: integrated boards

If you already own (or later buy) an ESP32 board with onboard CAN + SD, reuse the **function** column of the pin map and fill in that board's GPIOs from its schematic — do not assume the DevKit numbers above.

| Board | Notes |
|---|---|
| WeAct CAN485 | Isolated CAN + SD + wide VIN |
| LILYGO T-CAN485 | Similar all-in-one |
| CAN32 / Macchina / WiCAN | Automotive OBD form factors; still need Zero-specific UART wiring |

## Where to buy (search terms)

| Item | Search terms | Price |
|---|---|---|
| OBD-II J1962 male pigtail | "OBD2 J1962 male plug pigtail cable open end 16 pin" | $2–12 |
| SN65HVD230 module | "SN65HVD230 CAN transceiver module" | $2–7 |
| FTDI 3.3V USB-TTL | "FTDI TTL-232R-3V3" or CP2102/CH340 **3.3V** | $5–25 |
| ESP32 DevKit | "ESP32 DevKit V1" / "ESP32-WROOM-32" | $4–8 |

## Power budget (rough)

| Mode | Current draw | With 3000mAh 18650 |
|---|---|---|
| WiFi active | ~170mA | ~18 hours |
| WiFi + CAN + SD logging | ~200–250mA | ~12–15 hours |
| Light sleep (wake on CAN RX) | ~1–5mA | weeks |
| Deep sleep (timer) | higher on many DevKits | days |

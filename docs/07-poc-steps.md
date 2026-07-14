# 07 — Proof of Concept Steps

> **WIP / DRAFT** — Unvalidated bring-up guide under review. Read `01-architecture.md` (two modes: Home + Riding), `04-canbus.md` (`mode: LISTENONLY`), and the [GPIO map](02-hardware.md#components--gpio-map-draft) in `02-hardware.md`.

## Shopping List (Phase 1 PoC)

| Item | Source | Price | Required For |
|---|---|---|---|
| ESP32 DevKit (WROOM-32 or similar) | Amazon/AliExpress | $4–8 | Step 1+ |
| SN65HVD230 CAN transceiver (3.3V) | AliExpress / Amazon | $2–7 | Step 1+ |
| OBD-II J1962 male pigtail | Amazon/AliExpress | $5–12 | Step 0+ |
| Dupont jumpers F–F | Amazon | $2–3 | Step 1+ |
| FTDI TTL-232R-3V3 (or any 3.3V USB-TTL) | Amazon/Mouser | $5–25 | Step 0 only |
| SPI micro SD module + 8GB card | Amazon | $5–7 | Step 5+ |
| NEO-6M GPS (optional) | Amazon/AliExpress | $3–5 | Step 3+ |
| 12mm IP67 momentary button (optional) | Amazon | ~$2–8 | Step 4+ |
| USB powerbank | — | $0 | Bench power |

**Total Phase 1**: ~$25–50 through Step 6 (GPS/button optional).

---

## Step 0: Verify Serial Communication

**Goal**: Confirm the physical connection and baud rate before involving ESP32.

**Hardware**: 3.3V USB-TTL + OBD-II pigtail + laptop

**Steps**:
1. Wire OBD-II pigtail: Pin 5 → FTDI GND, Pin 9 → FTDI RXD, Pin 8 → FTDI TXD
2. **Tape off any +5V wire on the adapter — never connect it**
3. Plug USB into laptop
4. Verify ~3.3V logic levels with a multimeter if unsure
5. Open serial terminal (PuTTY, minicom, or OpenMBB)
6. Try **38400** baud, 8-N-1, no flow control
7. Wake the MBB: plug in AC charger OR turn key ON with kill switch OFF
8. You should see `ZERO MBB>` prompt (may need to press Enter once)
9. If no response at 38400, try **9600** baud
10. Type `status` + Enter — verify bike status output
11. Type `bms` + Enter — verify cell voltages
12. Type `inputs` + Enter — verify key/kickstand/kill switch
13. **Save all output** — fixtures for later parser work

**If using OpenMBB**: It handles serial setup and can save session logs.

**Success criteria**: `ZERO MBB>` and valid `status` / `bms` / `inputs` responses.

---

## Step 1: ESP32 Serial + CAN Passthrough

**Goal**: ESP32 talks UART + listens to CAN. **CAN must be listen-only.**

**Hardware**: ESP32 DevKit + SN65HVD230 + OBD-II pigtail + USB power

**Wiring** (same as [02-hardware GPIO map](02-hardware.md#components--gpio-map-draft)):

```
OBD-II Pin 5  (GND)    → ESP32 GND
OBD-II Pin 9  (MBB TX) → ESP32 GPIO16 (UART RX)
OBD-II Pin 8  (MBB RX) → ESP32 GPIO17 (UART TX)
OBD-II Pin 6  (CAN-H)  → SN65HVD230 CANH
OBD-II Pin 14 (CAN-L)  → SN65HVD230 CANL
SN65HVD230 TXD         → ESP32 GPIO5
SN65HVD230 RXD         → ESP32 GPIO4
SN65HVD230 VCC         → ESP32 3.3V
SN65HVD230 GND         → ESP32 GND
ESP32 USB              → Laptop (power + logs)
```

**ESPHome config sketch** (`zero-mbb-poc.yaml`) — **DRAFT**:

```yaml
esphome:
  name: zero-mbb
  platform: ESP32
  board: esp32dev

logger:
  baud_rate: 0  # free UART0; logs over WiFi

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

api:
ota:

uart:
  - id: mbb_uart
    tx_pin: GPIO17
    rx_pin: GPIO16
    baud_rate: 38400  # or 9600 from Step 0
    debug:
      direction: BOTH
      dummy_receiver: true
      after:
        delimiter: "\n"
      sequence:
        - lambda: |-
            UARTDebug::log_string(direction, bytes);

canbus:
  - platform: esp32_can
    id: zero_can
    tx_pin: GPIO5
    rx_pin: GPIO4
    can_id: 0
    bit_rate: 500kbps
    mode: LISTENONLY
    on_frame:
      - canbus.id: 0x0240
        then:
          - lambda: |-
              float speed = x[2] * 0.01 + x[3] * 2.56;
              uint8_t soc = x[6];
              ESP_LOGI("CAN", "Speed: %.1f kph, SOC: %d%%", speed, soc);
      - canbus.id: 0x0281
        then:
          - lambda: |-
              uint16_t rpm = x[0] | (x[1] << 8);
              uint8_t motor_temp = x[6];
              ESP_LOGI("CAN", "RPM: %d, Motor temp: %d C", rpm, motor_temp);
      - canbus.id: 0x0388
        then:
          - lambda: |-
              float voltage = x[3] * 0.001 + x[4] * 0.256 + x[5] * 65.535;
              ESP_LOGI("CAN", "Pack voltage: %.3f V", voltage);
```

**Before flashing:**
- [ ] `mode: LISTENONLY` present
- [ ] No canbus send actions
- [ ] Pins match [02-hardware](02-hardware.md#components--gpio-map-draft)

**Steps**:
1. Flash ESPHome config
2. Connect to bike OBD-II
3. Wake MBB (charger or key on)
4. Check logs for UART (`ZERO MBB>`) and CAN decode lines
5. If UART works but CAN does not: recheck CAN-H/L, GND, and whether the bus is active (may need key on)

**Success criteria**: UART + CAN visible in logs; listen-only in effect.

---

## Step 2: First Sensors — SOC + Speed

**Goal**: Values in Home Assistant.

```yaml
sensor:
  - platform: template
    name: "Zero SOC"
    id: zero_soc
    unit_of_measurement: "%"
    device_class: battery
    state_class: measurement

  - platform: template
    name: "Zero Speed"
    id: zero_speed
    unit_of_measurement: "km/h"
    device_class: speed
    state_class: measurement

  - platform: template
    name: "Zero Motor RPM"
    id: zero_rpm
    unit_of_measurement: "RPM"
    state_class: measurement

  - platform: template
    name: "Zero Pack Voltage"
    id: zero_voltage
    unit_of_measurement: "V"
    device_class: voltage
    state_class: measurement

canbus:
  - platform: esp32_can
    id: zero_can
    tx_pin: GPIO5
    rx_pin: GPIO4
    can_id: 0
    bit_rate: 500kbps
    mode: LISTENONLY
    on_frame:
      - canbus.id: 0x0240
        then:
          - lambda: |-
              id(zero_speed).publish_state(x[2] * 0.01 + x[3] * 2.56);
              id(zero_soc).publish_state(x[6]);
      - canbus.id: 0x0281
        then:
          - lambda: |-
              id(zero_rpm).publish_state(x[0] | (x[1] << 8));
      - canbus.id: 0x0388
        then:
          - lambda: |-
              id(zero_voltage).publish_state(x[3] * 0.001 + x[4] * 0.256 + x[5] * 65.535);
```

**Success criteria**: HA sensors match the bike dashboard.

---

## Step 3: Serial Command Parser (+ optional GPS)

**Goal**: Serial-parsed sensors. Optionally, GPS for ride route logging.

Build the custom ESPHome component to poll `status` / `bms` / `inputs`, parse until `MBB>`, publish sensors.

### GPS (optional)

GPS adds self-contained ride route logging to the SD card and enables GPS-based automations (see [08-gps-and-button](08-gps-and-button.md)). Core automations like garage door opening use phone location instead, so GPS is not required. Antenna needs sky view — may be unreliable inside a sealed enclosure.

If wiring the GPS module (pins from [02-hardware](02-hardware.md#components--gpio-map-draft)):

```yaml
uart:
  - id: gps_uart
    tx_pin: GPIO25
    rx_pin: GPIO26
    baud_rate: 9600

gps:
  id: zero_gps
  uart_id: gps_uart
  latitude:
    name: "Zero Latitude"
  longitude:
    name: "Zero Longitude"
  speed:
    name: "Zero GPS Speed"
```

**Success criteria**: Core serial sensors in HA. If GPS wired: position visible in HA.

---

## Step 4: First Automations + Button

**Goal**: Garage / charge automations + physical button.

1. Button: GPIO33 ↔ GND (draft)
2. ESPHome multi-click → HA services
3. Automations: charge complete, forgot to plug in, GPS garage, button toggle
4. End-to-end test

**Success criteria**: Button and notifications work as designed.

---

## Step 5: Offline Capability + AP Fallback

**Goal**: SD card logging for ride data. AP fallback for recovery/debug.

1. Wire SPI SD: CLK/MISO/MOSI/CS → GPIO18/19/23/15
2. Add SD logging (framework choice still open — `09-open-questions.md`)
3. WiFi AP fallback configuration:
   ```yaml
   wifi:
     ssid: !secret wifi_ssid
     password: !secret wifi_password
     ap:
       ssid: "Zero-Telemetry"
       password: !secret ap_password
     reboot_timeout: 0s
   api:
     reboot_timeout: 0s
   web_server:
     port: 80
     version: 3
     local: true
   ```
4. Test: drop home WiFi → AP activates → phone joins AP → web dashboard shows sensor values
5. Ride with no hotspot → CSV on SD

The AP is a recovery/debug tool — the phone loses internet while connected to it, so there is no HA connectivity. Normal riding uses phone hotspot + MQTT (Step 6).

**Success criteria**: Timestamped CSV on SD card. AP web dashboard accessible when STA fails.

---

## Step 6: Riding Mode — Phone Hotspot + MQTT

**Goal**: HA sensor updates while riding via phone hotspot and a cloud MQTT broker.

```yaml
wifi:
  networks:
    - ssid: !secret wifi_ssid
      password: !secret wifi_password
      priority: 2
    - ssid: !secret hotspot_ssid
      password: !secret hotspot_password
      priority: 1
  ap:
    ssid: "Zero-Telemetry"
    password: !secret ap_password
  reboot_timeout: 0s

api:
  encryption:
    key: !secret api_encryption_key
  reboot_timeout: 0s

mqtt:
  broker: !secret mqtt_broker
  port: 8883
  username: !secret mqtt_user
  password: !secret mqtt_password
  topic_prefix: zeromate
```

Both native API and MQTT run simultaneously. At home, HA uses the native API. On the hotspot, MQTT provides the remote path via a cloud broker (both ESP and HA connect outbound — no NAT issues).

**Steps**:
1. Set up a cloud MQTT broker with TLS (see `09-open-questions.md` for broker options)
2. Configure HA's MQTT integration to subscribe to the same broker
3. Flash the dual-protocol config above
4. Enable phone hotspot, verify ESP connects
5. Confirm sensor values update in HA via MQTT while on hotspot

**Success criteria**: Sensors update in HA via MQTT when ESP is on phone hotspot. Native API still works when back on home WiFi.

---

## Step 7+: Production Quality

- Enclosure + glands
- 12V → buck + TVS + fuse (see `02-hardware.md`)
- LiPo for key-off (Mode 3 / theft — Phase 3+)
- Vibration mounts
- Optional analytics stack (`05-data-backend.md`)

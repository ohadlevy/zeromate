# 01 — System Architecture

> **WIP / DRAFT** — Unvalidated design under review. Not build-ready until Step 0 passes. Expect changes after first hardware bring-up.

## Operational Modes

### Mode 1: Home (WiFi)

Primary mode — bike in garage, ESP32 connected to home WiFi.

```
                    OBD-II Port
                   ┌──────────┐
Zero MBB ──UART──▶ │          │ ──WiFi──▶ Home Assistant (ESPHome native API)
Zero CAN ──CAN───▶ │  ESP32   │
                   └──────────┘
```

- ESPHome native API for real-time sensor updates to HA
- Polling intervals: `status` every 30s, `bms` every 5min, CAN bus continuous (listen-only)

### Mode 2: Riding (phone hotspot + MQTT)

ESP32 joins the phone hotspot as a WiFi client. Sensor data reaches HA via MQTT through a cloud broker — both ESP32 and HA connect outbound to the broker, so NAT is not a problem.

```
                   ┌──────────┐                              ┌────────────┐
Zero MBB ──UART──▶ │          │ ──STA──▶ Phone    ──cell──▶  │ Cloud MQTT │ ◀── HA (subscriber)
Zero CAN ──CAN───▶ │  ESP32   │          hotspot             │  broker    │
                   │          │                               └────────────┘
                   │          │ ──SD card (CSV log)  ← always on
                   └──────────┘
```

- Phone runs a hotspot; ESP32 joins as a client (same STA mode as home WiFi, lower priority network)
- ESP32 publishes sensor data via MQTT (TLS, port 8883) to a cloud/remote broker
- HA at home subscribes to the same broker — sensors update in real time
- Phone uses HA companion app over cellular for viewing — no on-device web dashboard needed
- SD card logs regardless of connectivity — source of truth for the ride

**Why MQTT, not native API?** The ESPHome native API (port 6053, custom protobuf-over-TCP) requires HA to initiate the connection *to* the ESP. When the ESP is on a phone hotspot and HA is on the home LAN, HA cannot reach the ESP across NAT. MQTT solves this: both sides connect outbound to a broker.

#### AP fallback (recovery / debug only)

If no configured WiFi network is reachable, ESPHome activates a soft-AP ("Zero-Telemetry") as a last resort. Connecting a phone to this AP provides a local web dashboard (ESPHome `web_server`) for checking sensor values and logs. The phone loses internet while on the AP — there is no HA connectivity. This is purely for recovery and field debugging, not a riding mode.

#### Always (both modes)

- CAN bus provides real-time speed, RPM, power (passive listen-only)
- SD card logs regardless of WiFi mode — source of truth for the ride

### Mode 3: Parked away from home

> **Phase 3+ draft** — needs LiPo / always-on power. Out of scope for early PoC.

- ESP32 enters light sleep between CAN bus checks
- Wake on CAN activity (key-on detection)
- Optional: phone hotspot for remote SOC monitoring via MQTT
- LiPo battery backup keeps ESP32 alive when bike is keyed off

## Key Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Framework | ESPHome (custom external component) | OTA updates, native HA API, web server, YAML config |
| Serial protocol | Custom C++ component (Pylontech pattern) | Text command-response parsing |
| CAN protocol | ESP32 TWAI + SN65HVD230 (or equiv.), **`mode: LISTENONLY`** | Built-in CAN controller; listen-only so we cannot ACK/inject |
| Hardware doc style | Components + fixed GPIO map | Any ESP32 DevKit; optional all-in-one boards map to same functions |
| Primary data bus | ESPHome native API (home LAN) + MQTT via cloud broker (riding) | Native API for local speed; MQTT for remote since native API can't traverse NAT |
| Offline storage | SD card (CSV) | GB-scale, removable, power-loss safe |
| Ride WiFi | Phone hotspot (STA) + MQTT | AP fallback for recovery/debug only |
| Architecture template | Pylontech ESPHome component | Same pattern: text UART command-response |

## ESPHome Component Architecture

```
zero_mbb/
├── __init__.py        # Hub: UART + CAN config, polling intervals
├── zero_mbb.h         # C++ class: ZeroMBB extends PollingComponent + UARTDevice
├── zero_mbb.cpp        # Protocol handler: send commands, parse responses
├── sensor.py          # Numeric sensors (SOC, voltage, temp, speed, RPM, power)
├── text_sensor.py     # Text sensors (mode, warnings, firmware version)
└── binary_sensor.py   # Binary sensors (key on, kickstand, charging, plugged in)
```

> **Draft note:** CAN decode may live in YAML `canbus` / `on_frame` for PoC, or move into the component later. UART state machine must never block CAN publish.

The component will:
1. On `update()` (configurable interval per command): send serial command, set state to "waiting"
2. On `loop()`: accumulate UART bytes into lines, detect `MBB>` prompt, parse response
3. Continuously: receive CAN frames via TWAI (**listen-only**), decode known message IDs, publish sensors
4. Track bike state (parked/riding/charging) to adjust polling behavior

## ESPHome Dual-Protocol Configuration

Both native API and MQTT run simultaneously. At home, HA uses the native API directly. While riding, MQTT provides the remote path. The `reboot_timeout: 0s` settings prevent the ESP from rebooting when no native API client is connected (riding) or when no WiFi is available (AP fallback).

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

## MQTT Topic Structure

When MQTT is enabled (riding / analytics stack) — **draft topic list, subject to change**:

```
zeromate/bike/state              # parked | riding | charging | offline
zeromate/bike/soc                # battery percentage
zeromate/bike/pack_voltage       # pack voltage (V)
zeromate/bike/speed              # km/h (from CAN 0x0240)
zeromate/bike/motor_rpm          # RPM (from CAN 0x0281)
zeromate/bike/power              # watts (from CAN 0x0288)
zeromate/bike/motor_temp         # motor temperature C
zeromate/bike/controller_temp    # controller temperature C
zeromate/bike/battery_temp       # max battery temperature C
zeromate/bike/odometer           # total km
zeromate/bike/range              # estimated range km (from CAN 0x0440)
zeromate/bike/plugged_in         # true/false
zeromate/bike/charging           # true/false
zeromate/bike/cell_min           # lowest cell voltage mV
zeromate/bike/cell_max           # highest cell voltage mV
zeromate/bike/cell_balance       # max-min delta mV
zeromate/bike/isolation          # isolation resistance kOhm
zeromate/bike/ride_mode          # Sport | Eco | Custom
```

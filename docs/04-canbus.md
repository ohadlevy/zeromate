# 04 — CAN Bus

> **WIP / DRAFT** — Community CAN IDs/decoding are unverified on our bike until Step 0/1 golden captures. Treat formulas as starting points.

## CAN Bus Parameters

| Parameter | Value |
|---|---|
| Standard | CAN 2.0A (11-bit IDs), ISO 11898 |
| Speed | **500 kbps** (bike CAN) |
| Protocol | CANopen |
| OBD-II pins | Pin 6 = CAN-H, Pin 14 = CAN-L, Pin 5 = GND |
| ESP32 peripheral | TWAI (Two-Wire Automotive Interface), built-in |
| External hardware | SN65HVD230 transceiver ($2-3) |

## Serial vs CAN Bus Comparison

| Aspect | Serial Console (UART) | CAN Bus |
|---|---|---|
| Hardware cost | $0 (ESP32 UART is free) | $2-3 (SN65HVD230) |
| Data model | Request-response (polling) | Continuous broadcast (streaming) |
| Throughput | ~3.8 KB/s at 38400 baud | ~31-62 KB/s at 500 kbps |
| Update rate | 1-2 commands/sec | 10-100 Hz per signal |
| Latency | High (round-trip + parse) | Low (always broadcasting) |
| While riding | Impractical for real-time | Ideal — passive listener |
| Cell voltages | Yes (all 28 cells) | No (pack voltage only) |
| Event logs | Yes (`eventlogdump`) | No |
| Config/settings | Yes (`set`) | No |
| Speed/power bar | No | Yes (CAN ID 0x0240) |
| Charge time remaining | No | Yes (CAN ID 0x0540) |

**Conclusion**: Use both. Serial for diagnostics + cell data. CAN for real-time ride telemetry.

## Decoded CAN Message IDs

Sources: [Zero-Dashboard](https://github.com/remmie1972/Zero-Dashboard), [RIAEvangelist/zero-motorcycle-canbus](https://github.com/RIAEvangelist/zero-motorcycle-canbus), [CrashCash](https://crashcash.github.io/zero_canbus/)

### Dashboard Messages

| CAN ID | Name | Fields |
|---|---|---|
| 0x0240 | DASH_DRIVE_STATUS | B0: ride mode (bit2=Sport, bit3=Eco, bit4=Custom); B1: power state (0=charging, 15=running); B2-3: speed kph; B4: power bar; B5: torque bar; B6: SOC% |
| 0x02C0 | DASH_ODO_FROM | B0-2: odometer km (updates at standstill only) |
| 0x0340 | TRIP_ERROR | B0-1: Trip1 km; B4-5: motor RPM; B6: error code (44=kill switch, 45=kickstand, 47=charging) |
| 0x03C0 | DASH_ODO_TO | B0-2: odometer (real-time updates) |
| 0x0440 | DASH_STATUS2 | B0-2: Trip2 km; B4-5: range km; B6-7: motor temp |
| 0x0540 | DASH_STATUS3 | B0-1: charge min remaining; B2-3: momentary Wh/km; B4-5: trip Wh/km; B6-7: lifetime Wh/km |
| 0x01C0 | DASH_CLOCK | B2: hours; B3: minutes; B4: seconds |

### Controller Messages (Sevcon)

| CAN ID | Name | Fields |
|---|---|---|
| 0x0281 | CONTROLLER_RPM_THROTTLE | B0-1: motor RPM (uint16 LE); B4-5: throttle (125=closed, 1200=open); B6: motor temp C |
| 0x0381 | CONTROLLER_TEMP | B2: controller temp C |
| 0x0481 | CONTROLLER_VOLT_MOD | B4-7: responds to wheel movement (negative during regen) |
| 0x0501 | CONTROLLER_TARGET_VEL | B1: reaches 255 during regen braking |

### BMS Messages (Pack 0 — main battery)

| CAN ID | Name | Fields |
|---|---|---|
| 0x0188 | BMS_PACK_STATUS | B0: SOC%; B3-4: charge cycles (uint16 LE); B5: cell balance mV |
| 0x0288 | BMS_PACK_CONFIG | B0-1: power watts (uint16); B5: pack Ah capacity |
| 0x0388 | BMS_CELL_VOLTAGE | B3-5: pack voltage V (B3×0.001 + B4×0.256 + B5×65.535) |
| 0x0408 | BMS_PACK_ACTIVE | B1: battery temp C; B3-4: battery amps (int16 LE, signed); B5: current Ah |
| 0x0508 | BMS_PACK_TIME | B0-2: lifetime seconds counter |

**Power Tank (Pack 1)**: Same IDs with +1 offset (0x0189, 0x0289, etc.)

### Charger Messages (Calex)

| CAN ID | Name | Fields |
|---|---|---|
| 0x0192 | CALEX_CHARGE_STATUS | B2-4: charging voltage mV |
| 0x0206 | CALEX_CHARGE_CONTROL | B3-5: charger voltage mV |
| 0x0292 | CALEX_MAX_CHARGE | B0-2: battery cutoff threshold |

### Other

| CAN ID | Description |
|---|---|
| 0x0080 | SYNC — start-of-block signal |
| 0x0701 | CANopen NMT heartbeat (always 0x05) |

## CAN Bus Byte Decoding Examples

**Speed (from 0x0240)**:
```cpp
float speed_kph = data[2] * 0.01 + data[3] * 2.56;
```

**Odometer (from 0x02C0 / 0x03C0)**:
```cpp
float odo_km = data[0] * 0.1 + data[1] * 25.6 + data[2] * 6553.5;
```

**Pack voltage (from 0x0388)**:
```cpp
float voltage = data[3] * 0.001 + data[4] * 0.256 + data[5] * 65.535;
```

**Motor RPM (from 0x0281)**:
```cpp
uint16_t rpm = data[0] | (data[1] << 8);  // little-endian
```

## Safety

- **Passive reading is safe**: proven by multiple community members, and Zero themselves use CAN loggers (CSS Electronics CLX000) on test fleets
- **Do NOT write to the CAN bus** unless you fully understand the protocol
- **Do NOT add a termination resistor** — the bus is already terminated at both ends
- **Require listen-only TWAI** — see below; fail closed in every PoC YAML
- Prefer an **isolated CAN transceiver** for permanent installs if EMI / ground loops become an issue (optional module upgrade; not required for PoC)

### Listen-only is mandatory

Without listen-only, a normal CAN controller **ACKs frames** and can transmit. On an unauthenticated bike bus that is unacceptable.

**ESPHome (required on every canbus block):**

```yaml
mode: LISTENONLY
```

Supported by ESPHome `esp32_can` (`NORMAL` | `LISTENONLY`). In `LISTENONLY`, TWAI does not ACK or transmit; send attempts log a warning. `tx_pin` is still required for driver init even though it must not drive the bus.

**Defense in depth (optional while validating):** leave transceiver TXD disconnected on DevKit builds so a misconfigured firmware cannot inject. Prefer fixing YAML/`mode` rather than relying on this.

**Checklist before connecting to the bike:**

- [ ] YAML contains `mode: LISTENONLY`
- [ ] No automations/lambdas call canbus send APIs
- [ ] Custom component (if any) uses `TWAI_MODE_LISTEN_ONLY` only

## ESP32 TWAI Configuration (ESPHome)

Draft PoC fragment — GPIOs from [02-hardware](02-hardware.md#components--gpio-map-draft):

```yaml
canbus:
  - platform: esp32_can
    id: zero_can
    tx_pin: GPIO5   # required by TWAI init; must not transmit in LISTENONLY
    rx_pin: GPIO4
    can_id: 0
    bit_rate: 500kbps
    mode: LISTENONLY   # REQUIRED — never omit
    on_frame:
      - canbus.id: 0x0240
        then:
          - lambda: |-
              float speed = x[2] * 0.01 + x[3] * 2.56;
              uint8_t soc = x[6];
      - canbus.id: 0x0281
        then:
          - lambda: |-
              uint16_t rpm = x[0] | (x[1] << 8);
              uint8_t motor_temp = x[6];
```

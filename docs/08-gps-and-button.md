# 08 — GPS Location Tracking & Physical Button

> **WIP / DRAFT** — Unvalidated. Pins defer to the [GPIO map](02-hardware.md#components--gpio-map-draft) in `02-hardware.md`. Theft / key-off features need Phase 3 power.

## GPS Location Tracking

> **GPS is optional.** Core automations (garage door, geofencing) use the phone's location via the HA companion app (`person.owner`). The GPS module adds value for self-contained ride route logging on the SD card (no phone dependency) and GPS-based automations when the phone is unavailable. The ceramic patch antenna needs sky view — reception may be unreliable inside a sealed metal enclosure.

### Hardware

| Module | Price | Notes |
|---|---|---|
| **NEO-6M** (u-blox) | $3-5 | Most common, 1Hz update, good enough for motorcycle |
| **NEO-7M** | $5-8 | Faster fix, slightly better accuracy |
| **NEO-M8N** | $8-12 | Best accuracy, multi-GNSS (GPS+GLONASS+Galileo) |
| **BN-220** | $12-15 | Tiny form factor, built-in ceramic antenna, flash memory for config |

All use UART at 9600 baud (default) and output standard NMEA sentences.

**Antenna considerations for motorcycle mounting**:
- The ceramic patch antenna on the module needs **sky view** — mount with antenna facing up
- Under-seat mounting works if seat is plastic/fiberglass (RF transparent), not metal
- For metal seats: run a small external GPS antenna (u.FL connector, ~$3) outside the enclosure
- The BN-220 module is very small (22x20mm) and has a good built-in antenna

### UART / pin allocation

Use the [GPIO map in 02-hardware](02-hardware.md#components--gpio-map-draft). Draft defaults:

| UART / bus | GPIO (DevKit draft) | Use | Baud |
|---|---|---|---|
| UART0 | GPIO1/3 (USB) | Programming + ESPHome logs | 115200 |
| UART1 | GPIO16 RX / GPIO17 TX | MBB serial console | 38400 |
| UART2 | GPIO26 RX / GPIO25 TX | GPS module | 9600 |
| TWAI | GPIO4 RX / GPIO5 TX | CAN via SN65HVD230, listen-only | 500kbps |

Note: ESP32 can remap UARTs via the GPIO matrix. Avoid flash pins (GPIO6–11).

### Wiring

```
GPS Module (NEO-6M)              ESP32
VCC ────────────────────────── 3.3V
GND ────────────────────────── GND
TX  ────────────────────────── GPIO26 (UART2 RX)
RX  ────────────────────────── GPIO25 (UART2 TX)  (optional — only needed for config)
```

Power draw: ~45mA during acquisition, ~30mA tracking. Negligible impact on battery life.

### ESPHome Configuration

ESPHome has a built-in `gps` component:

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
    id: zero_lat
  longitude:
    name: "Zero Longitude"
    id: zero_lon
  altitude:
    name: "Zero Altitude"
  speed:
    name: "Zero GPS Speed"
  course:
    name: "Zero Heading"
  satellites:
    name: "Zero GPS Satellites"
```

### HA Device Tracker

The GPS coordinates create a `device_tracker` entity in HA, enabling:

```yaml
# In HA configuration.yaml or via ESPHome
device_tracker:
  - platform: mqtt  # or via ESPHome native API
    devices:
      zero_motorcycle: "zeromate/bike/location"
```

With ESPHome native API, the GPS sensors auto-create in HA. You can then use template `device_tracker`:

```yaml
template:
  - sensor:
      - name: "Zero Location"
        state: >
          {{ states('sensor.zero_latitude') }}, {{ states('sensor.zero_longitude') }}
```

### Use Cases

| Use Case | Requires GPS module? | Implementation | Notes |
|---|---|---|---|
| **Geofenced garage door** | No — use phone location | HA zone trigger on `person.owner` entering "home" zone | See [06-automations](06-automations.md) automation #9 |
| **Ride route recording** | **Yes** | Log GPS coords to SD card + TimescaleDB | Self-contained routes without phone dependency |
| **Theft alert** | **Yes** (+ Phase 3 power) | Movement detected (GPS speed > 0) when key is off | Push critical notification |
| **Speed-based logging** | **Yes** | Increase CAN/serial polling rate when GPS speed > 5 km/h | Optimize data collection |
| **Parking location** | **Yes** | Last known GPS position when mode changes to Standby | Show on HA map where you parked |
| **Ride distance verification** | **Yes** | Compare GPS-calculated distance vs odometer | Cross-check accuracy |

### Geofenced Garage Door

The **primary approach** uses the phone's location via the HA companion app — see [06-automations](06-automations.md) automation #9 (`person.owner` zone trigger). This requires no GPS module.

If the GPS module is installed, the bike can trigger the garage door independently (no phone needed):

```yaml
automation:
  - alias: "Zero - GPS garage door"
    trigger:
      - platform: numeric_state
        entity_id: sensor.zero_gps_speed
        above: 5  # moving
    condition:
      - condition: template
        value_template: >
          {{ distance(states('sensor.zero_latitude')|float,
                      states('sensor.zero_longitude')|float,
                      state_attr('zone.home', 'latitude'),
                      state_attr('zone.home', 'longitude')) < 0.2 }}
      - condition: state
        entity_id: cover.garage_door
        state: "closed"
    action:
      - service: cover.open_cover
        entity_id: cover.garage_door
```

GPS-based advantages over phone-based:
- Works without phone (forgot it, dead battery, etc.)
- Location comes from the bike itself
- No dependency on companion app GPS accuracy

### Theft Detection

```yaml
automation:
  - alias: "Zero - Theft alert"
    trigger:
      - platform: numeric_state
        entity_id: sensor.zero_gps_speed
        above: 0
    condition:
      - condition: state
        entity_id: binary_sensor.zero_key_on
        state: "off"
    action:
      - service: notify.mobile_app
        data:
          title: "THEFT ALERT"
          message: >
            Zero is moving without key!
            Speed: {{ states('sensor.zero_gps_speed') }} km/h
            Location: {{ states('sensor.zero_latitude') }}, {{ states('sensor.zero_longitude') }}
          data:
            priority: high
            ttl: 0
```

Note: This requires the ESP32 to be powered (LiPo backup — **Phase 3+**) and connected (phone hotspot + MQTT). Without connectivity, the GPS data logs to SD card for later forensics.

---

## Physical Button

### Hardware Options

| Button Type | Price | Mounting | Notes |
|---|---|---|---|
| **Momentary push button (12mm, IP67)** | $2-3 | Drill into enclosure | Most reliable. Stainless steel, waterproof. |
| **Handlebar-mount button** | $5-10 | Clamp to handlebars | Motorcycle-specific, accessible while riding |
| **Capacitive touch (ESP32 built-in)** | $0 | Touch pad on enclosure | No moving parts, but unreliable with gloves |
| **Magnetic reed switch** | $1-2 | Inside enclosure | Trigger with external magnet — no hole needed |

**Recommendation**: A 12mm waterproof stainless steel momentary push button mounted in the enclosure lid. Or a handlebar-mount button with a wire run to the ESP32 for easy access while riding.

Search: "12mm waterproof momentary push button metal IP67" on Amazon (~$8 for a 5-pack).

### Wiring

```
Button              ESP32
One terminal ────── GPIO33 (or any free GPIO)
Other terminal ──── GND

(Internal pull-up enabled in ESPHome config)
```

For handlebar button with long wire run, add a 100nF capacitor across the button terminals for debouncing.

### ESPHome Configuration — Multi-Press Patterns

```yaml
binary_sensor:
  - platform: gpio
    pin:
      number: GPIO33
      mode: INPUT_PULLUP
      inverted: true
    name: "Zero Button"
    id: zero_button
    filters:
      - delayed_on: 20ms   # debounce

    on_press:
      then:
        - logger.log: "Button pressed"

    on_multi_click:
      # Single press: toggle garage door
      - timing:
          - ON for at most 0.5s
          - OFF for at least 0.3s
        then:
          - homeassistant.service:
              service: cover.toggle
              data:
                entity_id: cover.garage_door
          - logger.log: "Single press → garage door toggle"

      # Double press: send current status to phone
      - timing:
          - ON for at most 0.5s
          - OFF for at most 0.3s
          - ON for at most 0.5s
          - OFF for at least 0.3s
        then:
          - homeassistant.service:
              service: notify.mobile_app
              data:
                title: "Zero Status"
                message: !lambda |-
                  char buf[128];
                  snprintf(buf, sizeof(buf), "SOC: %.0f%%, Range: %.0f km, Motor: %.0f°C",
                    id(zero_soc).state, id(zero_range).state, id(zero_motor_temp).state);
                  return std::string(buf);
          - logger.log: "Double press → status notification"

      # Long press (2s): trigger custom HA script
      - timing:
          - ON for at least 2s
        then:
          - homeassistant.service:
              service: script.turn_on
              data:
                entity_id: script.zero_custom_action
          - logger.log: "Long press → custom script"
```

### LED Feedback (optional)

Add a small LED to confirm button actions:

```yaml
output:
  - platform: gpio
    pin: GPIO32
    id: status_led

light:
  - platform: binary
    output: status_led
    id: button_feedback_led
    internal: true
```

Then in button actions:
```yaml
        then:
          - light.turn_on:
              id: button_feedback_led
          - delay: 200ms
          - light.turn_off:
              id: button_feedback_led
          # ... actual action
```

Or use different blink patterns: 1 blink = garage, 2 blinks = status sent, solid = error.

### Button Action Ideas

| Press Pattern | Action | Notes |
|---|---|---|
| **Single press** | Toggle garage door | Most frequently needed |
| **Double press** | Push SOC/status to phone | Quick check without pulling out phone |
| **Long press (2s)** | Trigger departure script | Lights on, climate prep, etc. |
| **Long press (5s)** | Emergency: send location to trusted contacts | Safety feature |
| **Triple press** | Toggle ESP32 WiFi AP mode | For phone dashboard access |

### Alternative: Handlebar Switch Integration

If your Zero has unused switch positions on the handlebar controls, you could tap into those instead:

- The `inputs` serial command reads kill switch and brake switch state
- CAN bus error code 0x2C (44) changes on kill switch transitions
- No extra hardware needed — detect patterns in the existing switches

Example: "flash the kill switch 3 times within 5 seconds" detected via CAN bus as a command sequence.

---

## Updated Hardware BOM

### Added to Phase 1 PoC

| Item | Product | Price |
|---|---|---|
| GPS module | NEO-6M or BN-220 | $3-12 |
| Button | 12mm IP67 momentary push button | $2-3 |
| LED | 3mm LED + 220Ω resistor (optional) | $0.10 |
| | **Additional:** | **$5-15** |

### Updated pin allocation

Do not maintain a second full GPIO table here — see [02-hardware](02-hardware.md#components--gpio-map-draft). Draft extras in this doc: GPIO33 button, GPIO32 LED, GPIO25/26 GPS.

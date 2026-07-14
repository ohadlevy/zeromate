# 12 — Security Considerations

> **WIP / DRAFT** — Threat model under review. Enforce listen-only CAN and secrets hygiene before any bike connect beyond Step 0.

## Threat Model

The ZeroMate device sits at the intersection of several trust boundaries:

```
                    Physical access
                         │
Internet ◄──WiFi/MQTT──▶ ESP32 ◄──UART/CAN──▶ Motorcycle ECUs
   │                       │
   ▼                       ▼
Home Assistant         SD card (data at rest)
```

### Attack Surface Summary

| Surface | Threat | Severity | Mitigation |
|---|---|---|---|
| WiFi AP (fallback) | Unauthorized access to bike data | Medium | Strong password, only activates when STA fails |
| MQTT (cloud broker) | Data interception, injection | High | TLS + authentication; private broker only |
| ESPHome native API | Unauthorized HA commands | Medium | API encryption key |
| OTA updates | Malicious firmware flash | High | OTA password + HTTPS |
| CAN bus (write) | Vehicle control injection | **Critical** | `mode: LISTENONLY`, never transmit |
| Physical device | Theft, tampering | Medium | Hidden mounting, tamper detection |
| SD card | Data exposure if stolen | Low | Consider encryption (not default) |
| Serial console | Bike configuration changes | Medium | Never send `login` or `set` commands |

## CAN Bus Security

### Zero's CAN Bus Has No Authentication

BSides Seattle 2026 security research confirmed: Zero motorcycles have **no CAN message authentication** — no challenge/response, no per-message signing. Anyone with physical OBD-II access can:
- Read all CAN traffic (our use case — safe)
- Inject CAN messages (dangerous — could affect motor controller, BMS, dash)
- Flash firmware via the serial console (with known login credentials)

### Our Mitigations

1. **Listen-only mode (required)**: Every ESPHome config must set:

   ```yaml
   canbus:
     - platform: esp32_can
       # ...
       mode: LISTENONLY
   ```

   This maps to `TWAI_MODE_LISTEN_ONLY` — the peripheral does not ACK or transmit. `tx_pin` remains required for driver init.

   Low-level equivalent if initializing TWAI in a custom component:

   ```cpp
   twai_general_config_t g_config = TWAI_GENERAL_CONFIG_DEFAULT(TX_PIN, RX_PIN, TWAI_MODE_LISTEN_ONLY);
   ```

2. **Never write serial commands that modify state**: The ESPHome component must NEVER issue:
   - `login` (escalates privilege)
   - `set` (modifies configuration)
   - Any command with arguments
   - Only bare read commands: `status`, `bms`, `inputs`, `stats`, `sevcon`, etc.

3. **Code review checkpoint**: Before deploying, verify the component source has no `write_str` calls containing `login`, `set`, or any unknown command, and that YAML never omits `mode: LISTENONLY`.

## WiFi Security

### Home WiFi

- Standard WPA2/WPA3 — same security as any other IoT device on your network
- ESPHome native API uses an **encryption key** (configured in YAML) for all communication
  ```yaml
  api:
    encryption:
      key: !secret api_encryption_key  # 32-byte base64 key
  ```

### WiFi AP (recovery / debug fallback)

The AP only activates when no configured STA network is reachable. It provides a local web dashboard for troubleshooting — the phone loses internet while connected, so this is not a riding mode.

- **Use a strong password** from secrets (not a hardcoded draft string)
  ```yaml
  wifi:
    ap:
      ssid: "Zero-Telemetry"
      password: !secret ap_password  # 12+ chars
  ```
- The AP exposes the web server — anyone connected can see all sensor data
- ESPHome web server has no authentication (it's a local dashboard, not public)
- **Risk**: Someone nearby could connect and see SOC, location, speed
- **Mitigation**: Non-obvious SSID, strong password, AP only activates as a fallback

### Phone Hotspot (riding mode)

- ESP32 connects as a client — standard WPA2 security
- Traffic to MQTT goes over the phone's cellular connection
- Cloud MQTT broker must use TLS (port 8883, not 1883) — this is required, not optional

## MQTT Security

### Cloud MQTT Broker (required for riding mode)

The cloud MQTT broker is the remote connectivity path. Both the ESP and HA connect outbound to it — security of this broker directly affects data confidentiality and integrity.

```yaml
mqtt:
  broker: !secret mqtt_broker
  port: 8883  # TLS required
  username: !secret mqtt_user
  password: !secret mqtt_password
```

- **Always use TLS** (port 8883) — without it, bike data (SOC, location, speed) is sent in plaintext over cellular
- **Use authentication** — anonymous MQTT brokers mean anyone can subscribe to your topics
- **Use a private broker** (self-hosted Mosquitto on a VPS or paid managed service) rather than shared free brokers
- **Topic ACLs**: Restrict your MQTT user to only `zeromate/#` topics

### Shared public brokers (e.g. HiveMQ free)

- **Development curiosity only — do not use for real rides**
- Other users may subscribe to your topics; TLS/auth may be weak or absent

## OTA Update Security

```yaml
ota:
  - platform: esphome
    password: !secret ota_password
```

- Set a strong OTA password — without it, anyone on the same network can flash the ESP32
- Consider disabling OTA entirely for production (re-flash via USB only)
- ESPHome OTA uses a checksum but not cryptographic signing — a sophisticated attacker on your network could push malicious firmware

## Data at Rest (SD Card)

The SD card stores CSV files with:
- GPS coordinates (ride routes, parking locations)
- Battery state, speed, timestamps
- Potentially sensitive if the SD card is stolen

**Mitigations:**
- Under-seat mounting makes physical access harder
- If concerned: encrypt SD card data (adds complexity, not default in ESPHome)
- Periodically wipe old data after upload to TimescaleDB
- Don't store passwords or API keys on the SD card

## Physical Security

- **Mount the device hidden** under the seat, inside the tail section, or in a locked compartment
- **Use tamper-evident fasteners** or epoxy on the enclosure
- **OBD-II port access**: If someone has physical access to the OBD-II port, they already have access to the bike's CAN bus and serial console — the ESP32 doesn't make this worse
- **Theft detection**: GPS + accelerometer (future / Phase 3+ power) can detect movement when key is off

## Secrets Management

Keep all secrets in ESPHome's `secrets.yaml` (not committed to git):

```yaml
# secrets.yaml
wifi_ssid: "YourHomeWiFi"
wifi_password: "..."
hotspot_ssid: "YourPhoneHotspot"
hotspot_password: "..."
ap_password: "StrongAPPassword123"
api_encryption_key: "base64key..."
ota_password: "StrongOTAPassword"
mqtt_broker: "mqtt.example.com"
mqtt_user: "zeromate"
mqtt_password: "..."
```

Add to `.gitignore`:
```
secrets.yaml
```

## Security Checklist Before Deployment

- [ ] ESPHome API encryption key configured
- [ ] OTA password set (or OTA disabled)
- [ ] WiFi AP password is strong (12+ chars)
- [ ] MQTT uses TLS (port 8883) for cloud broker
- [ ] MQTT authentication enabled
- [ ] CAN bus YAML has `mode: LISTENONLY`
- [ ] No `login` or `set` commands in component source code
- [ ] `secrets.yaml` in `.gitignore`
- [ ] SD card doesn't contain API keys or passwords
- [ ] Web server is local-only (no port forwarding)
- [ ] Device physically hidden and secured

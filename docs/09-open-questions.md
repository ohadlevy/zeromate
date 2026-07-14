# 09 — Open Questions & Risks

> **WIP / DRAFT** — Living checklist. Items move here when design decisions are still open or need bike verification.

## Must Verify in Step 0

- [ ] **Baud rate**: 38400 (OpenMBB code, rev41) vs 9600 (zeromanual.com). Try both.
- [ ] **OBD-II Pin 16 (12V)**: Is it wired on a 2017 FXS? Determines if bike can power the ESP32 directly.
- [ ] **CAN bus activity while charging**: Does the CAN bus broadcast when only the charger is plugged in (no key)? Or only when keyed on?
- [ ] **MBB wake behavior**: Does plugging in the charger reliably wake the console? Any delay?
- [ ] **Serial + CAN simultaneous**: Can both interfaces be used at the same time without interference?
- [ ] **GPIO map on your DevKit**: Confirm the draft pins in [02-hardware](02-hardware.md#components--gpio-map-draft) match silkscreen / don't fight strapping pins.

## Design decisions already made (draft — still reviewable)

| Topic | Decision | Where |
|---|---|---|
| Ride connectivity | Phone hotspot (STA) + MQTT via cloud broker; AP fallback for recovery/debug only | `01-architecture.md` |
| CAN | Always `mode: LISTENONLY` in ESPHome | `04-canbus.md`, `12-security.md` |
| Hardware docs | Components + GPIO map (not a specific all-in-one board) | `02-hardware.md` |
| GPS | Optional — core automations use phone location; GPS adds ride route logging | `08-gps-and-button.md` |

## Known Risks

| Risk | Impact | Mitigation |
|---|---|---|
| **eventlogdump opens contactor** | Bike loses power, BMS protective shutdown | Never auto-run. Gate behind manual trigger. Never while riding. |
| **Firmware differences** | Other Gen2 revisions may have different commands/output format | OpenMBB parsers are already tolerant (None instead of crash). Port same approach. |
| **CAN write injection** | Writing to CAN bus could damage bike or cause unsafe behavior | `mode: LISTENONLY` in every YAML; never transmit. |
| **12V spike on load dump** | Motorcycle 12V can spike to 40V+ | TVS diode (SMBJ16A) + fuse. Or just use USB powerbank for PoC. |
| **Water ingress** | Under-seat location still gets moisture | IP65+ enclosure, cable glands, conformal coating on PCB |
| **Vibration** | Motorcycle vibration can loosen connectors | Rubber bobbins, locking connectors, thread-lock on fasteners |
| **Flash wear (ESP32)** | Frequent writes to NVS/flash can wear sectors | Use SD card for logging, not internal flash. RAM buffer + periodic flush. |

## Open Design Questions

- **Login level**: Some `bms` sub-data and all `set` commands require login (community-known password). Do we need login for anything, or is level 0 sufficient for all telemetry?
- **Polling while riding**: Is serial polling safe while riding? The MBB is busy managing CAN bus — does polling slow it down or cause timing issues? CAN bus is a safer choice for ride-time data.
- **WiFi STA roaming**: Home WiFi ↔ hotspot switching can be flaky in ESPHome. Test transitions between the two STA networks. The protocol is settled (MQTT for remote), but the WiFi handoff itself needs validation.
- **SD card + ESPHome**: The `esphome-sd_card_logger_web` component requires ESP-IDF framework (not Arduino). This affects which other components are available. Verify compatibility.
- **Store-and-forward timestamps**: When replaying SD card data to HA after reconnecting, HA records the time of receipt, not the original measurement time. For proper backfill, need MQTT with timestamps to TimescaleDB/InfluxDB — HA recorder cannot backdate.
- **Deep sleep + CAN wake**: ESP32 UART can wake from light sleep but not deep sleep. CAN (TWAI) also cannot wake from deep sleep. For always-on with low power, use light sleep with interrupt on CAN RX pin (board-specific GPIO).
- **Cloud MQTT broker selection**: Self-hosted Mosquitto on a VPS vs managed service (HiveMQ Cloud free tier, EMQX Cloud). Must use TLS (port 8883). Trade-offs: free tiers may have connection limits or uptime SLAs; self-hosted gives full control but requires maintenance. Evaluate before Step 6.

## Things That Might Be Useful Later

- **Zero cloud API** (`https://mongol.brono.com/mongol/api.php`): Undocumented REST endpoint returns SOC, GPS, speed, charging status. Only works for bikes with cellular (Gen3), but worth knowing if you ever upgrade.
  - `get_units`: list bikes on your account
  - `get_last_transmit&unitnumber=XXXXX`: latest telemetry
  - Used by evcc and hanscappelle/zero-motorcycles-integration

- **evcc** (https://github.com/evcc-io/evcc): Open-source smart charging platform. Already supports Zero Motorcycles. Could complement ZeroMate for solar surplus charging control.

- **zero-log-parser** (https://github.com/zero-motorcycle-community/zero-log-parser): Decodes the binary MBB/BMS log files (.bin) that the Zero mobile app saves. 20 event types. Could compare its decoded data against our live CAN/serial readings for validation.

- **Kill switch as input**: The CAN bus error code at 0x0340[6] changes on kill switch transitions (44 = kill switch). Could detect patterns (e.g., flash kill switch 3 times = trigger automation) without needing a separate physical button.

- **Bluetooth of the bike**: The Zero FXS has built-in Bluetooth (BLE to MBB). The ESP32 could potentially connect to it instead of UART, but this is undocumented, probably uses the Zero app's proprietary protocol, and the UART connection is simpler and proven.

- **Power Tank**: If you add a Power Tank (second battery), CAN IDs for Pack 1 use +1 offset (0x0189, 0x0289, 0x0389, 0x0409, 0x0509). The serial `bms` command should show both modules under "Num Modules in System: 2".

- **OBD-II adapter boards**: Macchina A0 (~$50) and WiCAN (~$42) are plug-and-play ESP32 OBD-II boards with built-in CAN transceiver and J1962 connector. Could skip the pigtail + transceiver wiring, but need custom firmware since Zero uses non-standard OBD-II.

- **BLE dashboard (Phase 4+)**: ESP32 acts as a BLE GATT server, broadcasting sensor data that a phone app or Web Bluetooth page can display. Could show data not visible on the stock motorcycle dashboard (cell voltages, isolation resistance, detailed temps). Doesn't affect phone WiFi/cellular. Would require custom C++ in the ESPHome component. Low priority — explore once the core system is running and you know what's missing from the stock dashboard.

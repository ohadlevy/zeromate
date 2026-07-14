# ZeroMate

> **WIP / DRAFT** — Design & research only. Docs are under review and **not validated on hardware**. Do not treat this as finished build instructions. Firmware under `esphome/` is a placeholder.

ESP32-based telemetry device for Gen2 Zero Motorcycles (2013–2019: S, SR, DS, DSR, FX, FXS, FXE).

Connects to the motorcycle's OBD-II diagnostic port via both UART serial and CAN bus to provide:
- Home Assistant integration with automations (garage door, charge alerts, departure readiness)
- Real-time ride telemetry (speed, power, temps) via CAN bus
- Battery health monitoring (28 cell voltages, capacity, isolation resistance) via serial console
- GPS location tracking (geofenced garage door, ride routes; theft detection is Phase 3+ / power-dependent)
- Physical button for triggering automations (single/double/long press)
- Offline data logging to SD card
- While riding: **either** live HA via phone hotspot **or** local phone dashboard via WiFi AP (not both at once — see [architecture](docs/01-architecture.md))
- Optional TeslaMate-style historical analysis (TimescaleDB + Grafana)

## Status

| | |
|---|---|
| Phase | **Design & Research (draft)** |
| Hardware | Not yet verified (Step 0 pending) |
| Firmware | Not implemented (`esphome/components/zero_mbb/` placeholder) |
| Docs | Living drafts — expect corrections after first bike connect |

See `docs/` for architecture, hardware BOM, protocol reference, and PoC steps.

## License

MIT — see [LICENSE](LICENSE).

## Architecture (draft)

```
Zero MBB ──UART (38400)──▶ ESP32 ──WiFi──▶ Home Assistant
Zero CAN ──CAN (500kbps)──▶  │         (listen-only TWAI)
                              ├──SD card (offline log)
                              └── ride WiFi: Path A (hotspot→HA) XOR Path B (AP dashboard)
```

Hardware is documented as **parts + GPIO wiring** (ESP32 DevKit + SN65HVD230, etc.) — see [02-hardware](docs/02-hardware.md).

## Hardware (Phase 1 PoC, draft)

- ESP32 DevKit (or any ESP32)
- OBD-II J1962 male pigtail
- SN65HVD230 CAN transceiver (3.3V)
- USB power for bench work
- Later: SD module, GPS, button — same pin map in `02-hardware.md`

## Prior Art

- [OpenMBB](https://github.com/rodu4835/openmbb) — Python desktop diagnostics tool (protocol reference)
- [Zero-Dashboard](https://github.com/remmie1972/Zero-Dashboard) — ESP32 + CAN bus + TFT display
- [zero_obd](https://github.com/patfreeman/zero_obd) — ESP8266 serial reader with HTTP API
- [zero-motorcycle-community](https://github.com/zero-motorcycle-community) — Community tools and log parsers

## Design Documents

All docs below are **WIP drafts** pending hardware validation.

| Doc | Description |
|-----|-------------|
| [01-architecture](docs/01-architecture.md) | System architecture, data flow, operational modes |
| [02-hardware](docs/02-hardware.md) | BOM, components, GPIO pin map, wiring, power |
| [03-protocol](docs/03-protocol.md) | MBB serial protocol reference |
| [04-canbus](docs/04-canbus.md) | CAN IDs, listen-only TWAI, serial vs CAN |
| [05-data-backend](docs/05-data-backend.md) | HA-only vs TeslaMate-style stack |
| [06-automations](docs/06-automations.md) | HA automations and use cases |
| [07-poc-steps](docs/07-poc-steps.md) | Step-by-step PoC build guide |
| [08-gps-and-button](docs/08-gps-and-button.md) | GPS tracking, physical button |
| [09-open-questions](docs/09-open-questions.md) | Risks, unknowns, Step 0 checklist |
| [10-references](docs/10-references.md) | Community, ESPHome, hardware, prior art links |
| [11-testing](docs/11-testing.md) | Simulators, fixtures, ride test protocol |
| [12-security](docs/12-security.md) | Threat model, CAN safety, WiFi/MQTT/OTA, secrets |

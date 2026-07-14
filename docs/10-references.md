# 10 — References & Links

> **WIP / DRAFT** — Unvalidated design under review. Expect corrections after hardware bring-up.

## Zero Motorcycle Community

| Resource | URL |
|---|---|
| Unofficial Zero Manual (wiki) | https://zeromanual.com |
| MBB Console docs | https://zeromanual.com/wiki/MBB_Console |
| Gen3 MBB Console | https://zeromanual.com/wiki/Gen3/MBB_Console |
| OBD-II Port pinout | https://zeromanual.com/wiki/OBD-II_Port |
| How to build a cable | https://zeromanual.com/wiki/How_to_build_a_cable_to_access_the_MBB |
| 12V Accessory Circuit | https://zeromanual.com/wiki/12V_Accessory_Power_Circuit |
| CAN Bus Diagnostics | https://zeromanual.com/wiki/CAN_Bus_Diagnostics |
| Community GitHub org | https://github.com/zero-motorcycle-community |
| Electric Motorcycle Forum | https://www.electricmotorcycleforum.com/boards/ |
| CAN protocol thread | https://www.electricmotorcycleforum.com/boards/index.php?topic=2345.0 |

## Zero Motorcycle Projects (ESP32/Arduino)

| Project | Description | URL |
|---|---|---|
| **OpenMBB** (local) | Python desktop diagnostics tool — protocol reference | https://github.com/rodu4835/openmbb |
| **Zero-Dashboard** | ESP32 + CAN bus + TFT display | https://github.com/remmie1972/Zero-Dashboard |
| **zero_obd** | ESP8266 serial reader, HTTP JSON API, garage automation | https://github.com/patfreeman/zero_obd |
| **zero-motorcycle-canbus** | CAN message discovery, Arduino sketches | https://github.com/RIAEvangelist/zero-motorcycle-canbus |
| **CrashCash CAN docs** | Decoded CAN message reference | https://crashcash.github.io/zero_canbus/ |
| **CrashCash OBD-II guide** | Bluetooth OBD-II dongle setup | https://crashcash.github.io/obd-II_dongle/index.html |
| **zero-log-parser** | Decode binary MBB/BMS log files | https://github.com/zero-motorcycle-community/zero-log-parser |
| **BatteryRange** | CAN bus via BT dongle, range on map | https://github.com/zero-motorcycle-community/BatteryRange |
| **zerospy2ha** | ZeroSpy Android → HA webhook | https://github.com/patfreeman/zerospy2ha |
| **zero-motorcycles-integration** | HA HACS integration (Gen3 cloud API) | https://github.com/hanscappelle/zero-motorcycles-integration |
| **CH4100 CAN Control** | CAN control of OEM charger | https://github.com/willburk97/CH4100_CANBUS_Control |
| **ZeroBT** | Python Bluetooth MBB library | https://github.com/CrashCash/ZeroBT |

## ESPHome References

| Resource | URL |
|---|---|
| UART Bus component | https://esphome.io/components/uart/ |
| CAN Bus component | https://esphome.io/components/canbus/ |
| GPS component | https://esphome.io/components/gps/ |
| WiFi (AP mode) | https://esphome.io/components/wifi/ |
| Web Server (local mode) | https://esphome.io/components/web_server/ |
| Deep Sleep | https://esphome.io/components/deep_sleep/ |
| External Components guide | https://esphome.io/components/external_components/ |
| Pylontech component (template) | https://github.com/esphome/esphome/tree/dev/esphome/components/pylontech |
| SD card logger (community) | https://github.com/andrewbackway/esphome-sd_card_logger_web |
| SD card component (community) | https://github.com/n-serrette/esphome_sd_card |
| OBIS D0 (text UART reference) | https://github.com/mampfes/esphome_obis_d0 |
| Starter components repo | https://github.com/esphome/starter-components |

## Hardware

| Component | Product/Link |
|---|---|
| WeAct CAN485 board | https://github.com/WeActStudio/WeActStudio.CAN485DevBoardV1_ESP32 |
| SN65HVD230 datasheet | https://www.ti.com/product/SN65HVD230 |
| Adafruit CAN Pal (TJA1051T/3) | https://www.adafruit.com/product/5708 |
| SK Pang CAN FeatherWing | https://www.skpang.co.uk/products/can-bus-featherwing-for-esp32 |
| Macchina A0 (plug-and-play OBD) | https://www.sparkfun.com/macchina-a0-obd-ii-development-module.html |
| WiCAN (ESP32 OBD-II + MQTT) | https://www.tindie.com/products/meatpi/wican-esp32-obd2-wifible-to-can-bus-adapter/ |
| ESP32 TWAI driver docs | https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/twai.html |

## Similar EV Projects

| Project | URL |
|---|---|
| TeslaMate | https://github.com/teslamate-org/teslamate |
| OVMS3 (Open Vehicle Monitoring) | https://github.com/openvehicles/Open-Vehicle-Monitoring-System-3 |
| evcc (smart charging, supports Zero) | https://github.com/evcc-io/evcc |
| EVNotify | https://github.com/EVNotify/EVNotify |
| Ducati CAN Bus (ESP32) | https://github.com/renatobo/DucatiPanigaleCanBus |
| obd2-mqtt (OBD2→MQTT for HA) | https://github.com/adlerre/obd2-mqtt |
| esp-idf-can2mqtt (CAN→MQTT bridge) | https://github.com/nopnop2002/esp-idf-can2mqtt |
| Awesome CAN Bus list | https://github.com/iDoka/awesome-canbus |

## ESP32 CAN Libraries

| Library | URL |
|---|---|
| ESP32-TWAI-CAN (Arduino wrapper) | https://github.com/handmade0octopus/ESP32-TWAI-CAN |
| arduino-CAN (sandeepmistry) | https://github.com/sandeepmistry/arduino-CAN |
| ESP32-TWAI (shining-man) | https://github.com/shining-man/ESP32-TWAI |

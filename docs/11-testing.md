# 11 — Testing Strategy

> **WIP / DRAFT** — Unvalidated design under review. Expect corrections after hardware bring-up.

## Challenge

ESPHome components are hard to unit test — there's no official test framework. The component runs on embedded hardware talking to a real motorcycle. We need strategies to test without the bike present and to validate correctness.

## Testing Layers

### 1. Desktop Parser Tests (before writing any ESP32 code)

Port OpenMBB's Python parsers to C++ but validate them against the same test fixtures first.

**Test fixtures available:**
- `openmbb/tests/fixtures/rev41_level0_console.txt` — real bike output for `status`, `bms`, `stats`, `sevcon`, `set`
- `openmbb/tests/fixtures/rev41_boot_banner.txt` — boot sequence
- `openmbb/tests/fixtures/rev41_postlogin_set.txt` — full settings dump
- `openmbb/src/openmbb/sim.py` — simulated output for `inputs`, `outputs`, `dash`, `chargers`, `runtime`, `eventlogdump`

**Approach:**
1. Extract the raw text blocks from fixtures into standalone `.txt` files
2. Write a desktop C++ test program (not ESP32) that feeds each fixture through the parser
3. Compare parsed output against OpenMBB's Python parser output (run both, diff results)
4. This catches parsing regressions without needing hardware

```bash
# Generate Python reference output
cd openmbb
python -c "
from openmbb.parsers import parse_bms, parse_status, parse_stats
text = open('tests/fixtures/rev41_level0_console.txt').read()
# split by command markers and parse each
"
```

### 2. Serial Simulator (ESP32, no bike)

Use a **second ESP32** (or a USB-TTL adapter + laptop) to simulate the MBB console:

**Option A: Second ESP32 as MBB simulator**
- Flash a simple Arduino sketch that:
  - Listens on UART at 38400 baud
  - When it receives `status\r\n`, responds with the fixture text + `ZERO MBB>`
  - Same for `bms`, `inputs`, etc.
- Connect TX→RX, RX→TX between the two ESP32s
- The ZeroMate ESP32 doesn't know it's not a real bike

**Option B: Laptop serial emulator**
- Python script using `pyserial` that plays back fixture responses
- Connect via USB-TTL adapter to the ESP32's UART pins

```python
import serial
import time

RESPONSES = {
    b"status": open("fixtures/status.txt", "rb").read(),
    b"bms": open("fixtures/bms.txt", "rb").read(),
    b"inputs": open("fixtures/inputs.txt", "rb").read(),
}

ser = serial.Serial("/dev/ttyUSB0", 38400, timeout=1)
while True:
    line = ser.readline().strip()
    if line in RESPONSES:
        ser.write(RESPONSES[line])
        ser.write(b"\r\nZERO MBB> ")
```

**Option C: OpenMBB's built-in simulator**
- OpenMBB has `sim.py` with a `SimPort` class that fakes the serial interface
- Could potentially adapt this to expose a real serial port (via socat or pty) for the ESP32

### 3. CAN Bus Simulation

**Option A: Second ESP32 as CAN transmitter**
- Flash with a sketch that broadcasts the known CAN IDs with test values
- Vary SOC, speed, RPM over time to simulate a ride
- Connect via two SN65HVD230 transceivers with CAN-H/CAN-L wired together

```cpp
// Simulated CAN frame for 0x0240 (speed=45.6 kph, SOC=73%)
uint8_t data[] = {0x04, 0x0F, 0xD0, 0x11, 0x50, 0x60, 0x49, 0x00};
// speed = 0xD0 * 0.01 + 0x11 * 2.56 = 2.08 + 43.52 = 45.6
// SOC = 0x49 = 73
twai_message_t msg = {.identifier = 0x0240, .data_length_code = 8};
memcpy(msg.data, data, 8);
twai_transmit(&msg, pdMS_TO_TICKS(100));
```

**Option B: CAN bus replay from log files**
- Record real CAN traffic with SavvyCAN or `candump`
- Replay with a second ESP32 or USB CAN adapter (CANable)

### 4. Integration Testing with Home Assistant

**Test checklist for each sensor:**
- [ ] Sensor appears in HA with correct name, unit, device_class
- [ ] Value updates when bike state changes
- [ ] Value is correct (cross-check against bike dashboard display)
- [ ] Sensor goes unavailable when ESP32 disconnects
- [ ] Sensor recovers when ESP32 reconnects

**Test checklist for automations:**
- [ ] Garage door automation triggers on correct conditions (key on + kickstand up + in zone)
- [ ] Garage door does NOT trigger on partial conditions (key on but not in zone)
- [ ] Charge notification arrives at correct SOC
- [ ] GPS geofence triggers at correct distance
- [ ] Button press patterns are correctly distinguished (single vs double vs long)
- [ ] Cooldown timers prevent duplicate triggers

**Test checklist for offline/mobile:**
- [ ] WiFi AP activates when home WiFi unavailable
- [ ] Web dashboard loads on phone connected to AP
- [ ] SD card logs data with correct timestamps
- [ ] MQTT reconnects after phone hotspot disconnects/reconnects
- [ ] Data logged to SD while offline is readable after reconnection

### 5. End-to-End Ride Test Protocol

Before relying on the device for automations:

1. **Stationary test** (garage, charger plugged in):
   - All sensors update correctly
   - Charge notifications work
   - Button works
   - GPS has fix

2. **Short ride test** (around the block):
   - CAN data streams (speed, RPM, power)
   - GPS tracks position
   - Serial polling doesn't interfere with riding
   - Phone dashboard works via AP

3. **Full ride test** (commute or longer):
   - Phone hotspot connectivity
   - SD card logging completeness
   - Garage door opens on return
   - Battery/thermal data looks correct
   - No spurious warnings or automation triggers

### 6. Regression Testing

When modifying the component:
- Re-run parser tests against all fixtures
- Simulator test with known values
- Check no sensors became unavailable
- Verify polling intervals haven't changed unintentionally

## Validation Against OpenMBB

Use OpenMBB as ground truth:
1. Connect bike to OpenMBB via FTDI cable, save a session
2. Connect ZeroMate ESP32 simultaneously (or immediately after)
3. Compare: do the same commands return the same values?
4. Specifically compare: SOC, pack voltage, cell voltages, temps, odometer

This catches:
- Parsing errors (wrong field matched)
- Baud rate issues (garbled data)
- Timing issues (incomplete responses)

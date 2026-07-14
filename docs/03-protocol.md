# 03 — MBB Serial Protocol Reference

> **WIP / DRAFT** — Unvalidated design under review. Expect corrections after hardware bring-up.

Extracted from [OpenMBB](https://github.com/rodu4835/openmbb) source code, verified on a 2017 FXS with firmware revision 41.

## Serial Parameters

| Parameter | Value | Source |
|---|---|---|
| Baud rate | **38400** (Gen2 rev41) | `transport.py:24` |
| Data bits | 8 | |
| Parity | None | |
| Stop bits | 1 | |
| Flow control | None | |
| Line endings | CR-LF (`\r\n`) | `transport.py:25` |
| Character set | 7-bit ASCII only | |

**Baud rate note**: Some web sources state 9600 baud. Gen1 (pre-2013) uses 9600. The baud rate may depend on firmware revision. **Test both 38400 and 9600 in Step 0.**

## Console Prompt

```
ZERO MBB>
```

Regex for detection: `(?:^|[\r\n])[ \t]*(?:ZERO )?MBB>[ \t]*$`

The prompt appears at the start of a line after every command response completes.

## Commands — Login Level 0 (no password)

All read-only commands available without login:

| Command | Description | Response Size | Safety |
|---|---|---|---|
| `version` | Board and firmware revision banner | ~200 bytes | Safe |
| `help` | Available commands menu | ~500 bytes | Safe |
| `status` | Bike mode, SOC, temps, faults, warnings | ~2 KB | Safe |
| `stats` | Lifetime statistics, odometer, max temps | ~2 KB | Safe |
| `runtime` | Total run/charge times | ~200 bytes | Safe |
| `bms` | Battery data: SOC, cells, temps, isolation | ~2 KB | Safe |
| `sevcon` | Motor controller: RPM, temps, power, torque | ~1.5 KB | Safe |
| `chargers` | Charger status (720W, 1200W Calex) | ~300 bytes | Safe |
| `inputs` | Raw inputs: key, kill switch, kickstand, brake | ~300 bytes | Safe |
| `outputs` | Output states: DC/DC, LEDs, contactor | ~300 bytes | Safe |
| `dash` | Instrument cluster: clock, odometer, CAN age | ~200 bytes | Safe |
| `bluetooth` | Bluetooth radio status | ~200 bytes | Safe |
| `obd` | OBD protocol info, VIN, DTCs | ~500 bytes | Safe |
| `errorlogdump` | Small error log | ~1 KB | Safe |
| `eventlogdump` | Full event log (~8600 entries) | **~1 MB** | **DANGEROUS** |

## Safety Warnings

**`eventlogdump` is DANGEROUS while connected to the bike:**
- Streams ~1 MB of text at 38400 baud — takes several minutes
- The MBB stops servicing the Sevcon/CAN bus during the dump
- The BMS protectively **opens the drivetrain contactor** (confirmed by OpenMBB author: audible click + flashing dash)
- Only run when stationary, never while riding
- OpenMBB gates this behind an explicit confirmation dialog

**`set` commands require login** and can modify bike parameters. The ESPHome component should NEVER issue `set` or `login` commands.

## Response Format

Responses use a key-value text format:

```
  - Label Name           : Value
```

OpenMBB's `parse_kv()` function (parsers.py:51-67) handles this:
1. Strip leading bullets/dashes/stars
2. Split on first `:`
3. Key = lowercase trimmed left side
4. Value = trimmed right side
5. First occurrence of a key wins

## Key Data Fields by Command

### `status`

```
Mode                   : Charging | Standby | Riding
Motor Temp             : 30C - Normal
Controller Temp        : 21C - Normal
Total SOC              : 100 %
Total Capacity         : 52 AH
Remaining Capacity     : 52 AH
Kickstand Switch       : (appears when kickstand prevents enable)
Number of Faults       : 0
WARNING : <message>    : (zero or more warning lines)
```

### `bms`

```
Pack SOC               : 100%
Fuel Gauge             : 100%
Pack Capacity          : 52 AH
Pack Capacity Remaining: 33 AH
Pack Discharge Current : -5 A
Pack Sum Voltage       : 116.002 V
Bank Voltages          : 4149 4151 4149 ... (28 cells, mV)
Lowest Cell Voltage    : 4148 mV ( Cell 16 )
Highest Cell Voltage   : 4156 mV ( Cell 23 )
Pack Balance           : 8 mV
Isolation Resistance   : 32 KOhms
Pack Temps             : 24C 24C 23C 25C -100C -100C -100C -100C
Num Charge Cycles      : 32
```

Note: `-100C` values are unused sensor placeholders — filter out temps below -50C.

### `inputs`

```
Key on              : Yes | No
Pack voltage        : 106350 mV
3.3V rail           : 3298 mV
5V rail             : 5011 mV
Kill switch         : Stop | Run
Kickstand           : Down | Up
Brake switch        : Off | On
Board temp          : 26 C
Ambient temp        : 19 C
```

### `stats`

```
Firmware Revision    : 41
Odometer             : 14260802 motor rev
                     : 6249 km
                     : 3883 miles
Max Battery Temp     : 59 C
Max Motor Temp       : 87 C
Max Controller Temp  : 36 C
Estimated Range      : 57.13 km (35.48 mi)
Top Speed            : 144 KPH / 90 MPH
Lifetime Watt Hours Per Km : 46.27 WH/km
```

### `sevcon`

```
Motor speed          : 0 RPM
Motor Temp           : 30 C
Controller Temp      : 21 C
Battery Voltage      : 115.312 V
Battery Current      : 0.000 A
Motor Torque         : 0 ft-lbs ( 0 Nm )
Motor Power          : 0 Watts
```

## Parsing Reference

All parser functions are in `openmbb/src/openmbb/parsers.py`:

| Function | Command | Returns |
|---|---|---|
| `parse_bms(text)` | `bms` | `{soc_pct, fuel_pct, pack_v, low_cell_mv, high_cell_mv, balance_mv, capacity_ah, remaining_ah, cycles, pack_max_temp_c, isolation_kohm, bms_fw_rev}` |
| `parse_status(text)` | `status` | `{mode, soc_pct, motor_temp_c, ctrl_temp_c, capacity_ah, remaining_ah, faults, warnings}` |
| `parse_stats(text)` | `stats` | `{fw_rev, odo_km, odo_motor_rev, max_batt_temp_c, max_motor_temp_c, max_ctrl_temp_c, lifetime_wh_km, top_speed_mph, max_motor_rpm}` |
| `parse_kv(text)` | any | `{label_lower: value_string}` |
| `parse_ride_log(text)` | `eventlogdump` | `[{ts, soc, vpack, pack_temp_c, motor_temp_c, motrpm, motamps, odo_km}]` |

These serve as the C++ porting reference for the ESPHome component.

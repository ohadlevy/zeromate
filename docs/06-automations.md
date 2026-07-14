# 06 — Home Assistant Automations

> **WIP / DRAFT** — Unvalidated design under review. Expect corrections after hardware bring-up.

## Tier 1 — Home/Garage (serial + CAN, home WiFi)

### 1. Garage Door Auto-Open on Arrival

```yaml
automation:
  - alias: "Zero - Open garage on arrival"
    trigger:
      - platform: state
        entity_id: binary_sensor.zero_key_on
        to: "on"
    condition:
      - condition: state
        entity_id: binary_sensor.zero_kickstand
        state: "off"  # kickstand UP
      - condition: zone
        entity_id: person.owner
        zone: zone.home
      - condition: state
        entity_id: cover.garage_door
        state: "closed"
    action:
      - service: cover.open_cover
        entity_id: cover.garage_door
    mode: single
```

Alternative trigger: CAN bus error code 0x2C (44 = kill switch off→on transition) for faster detection than serial polling.

### 2. Charge Complete Notification

```yaml
automation:
  - alias: "Zero - Charge complete"
    trigger:
      - platform: state
        entity_id: sensor.zero_mode
        from: "Charging"
        to: "Standby"
    condition:
      - condition: numeric_state
        entity_id: sensor.zero_soc
        above: 95
    action:
      - service: notify.mobile_app
        data:
          title: "Zero Charged"
          message: >
            Battery at {{ states('sensor.zero_soc') }}%.
            Range: {{ states('sensor.zero_range') }} km.
```

### 3. Charge Anomaly Alert

```yaml
automation:
  - alias: "Zero - Charge anomaly"
    trigger:
      - platform: state
        entity_id: sensor.zero_mode
        from: "Charging"
        to: "Standby"
      - platform: numeric_state
        entity_id: sensor.zero_isolation
        below: 50  # kOhm
      - platform: numeric_state
        entity_id: sensor.zero_cell_balance
        above: 20  # mV
      - platform: numeric_state
        entity_id: sensor.zero_battery_temp
        above: 45  # C during charge
    condition:
      - condition: numeric_state
        entity_id: sensor.zero_soc
        below: 90  # stopped charging before target
    action:
      - service: notify.mobile_app
        data:
          title: "Zero - Charge Alert"
          message: >
            Charging stopped at {{ states('sensor.zero_soc') }}%.
            Cell balance: {{ states('sensor.zero_cell_balance') }} mV.
            Isolation: {{ states('sensor.zero_isolation') }} kOhm.
          data:
            priority: high
```

### 4. Departure Readiness Check

```yaml
automation:
  - alias: "Zero - Morning readiness"
    trigger:
      - platform: time
        at: "07:00:00"
    condition:
      - condition: time
        weekday: [mon, tue, wed, thu, fri]
      - condition: numeric_state
        entity_id: sensor.zero_soc
        below: 80
    action:
      - service: notify.mobile_app
        data:
          title: "Zero needs charging"
          message: >
            SOC: {{ states('sensor.zero_soc') }}%.
            Range: {{ states('sensor.zero_range') }} km.
            Plug in for ~{{ ((80 - states('sensor.zero_soc')|int) * 52 / 100 * 116 / 720 * 60) | round(0) }} minutes to reach 80%.
```

### 5. Forgot to Plug In

```yaml
automation:
  - alias: "Zero - Forgot to plug in"
    trigger:
      - platform: state
        entity_id: binary_sensor.zero_key_on
        to: "off"
        for: "00:30:00"  # 30 min after parking
    condition:
      - condition: numeric_state
        entity_id: sensor.zero_soc
        below: 50
      - condition: not
        conditions:
          - condition: state
            entity_id: sensor.zero_mode
            state: "Charging"
    action:
      - service: notify.mobile_app
        data:
          title: "Zero not charging"
          message: "Battery at {{ states('sensor.zero_soc') }}% — forgot to plug in?"
```

### 6. Battery Health Dashboard Card

```yaml
type: entities
title: Zero Motorcycle
entities:
  - entity: sensor.zero_soc
    name: Battery
  - entity: sensor.zero_pack_voltage
    name: Pack Voltage
  - entity: sensor.zero_cell_balance
    name: Cell Balance
  - entity: sensor.zero_battery_temp
    name: Battery Temp
  - entity: sensor.zero_motor_temp
    name: Motor Temp
  - entity: sensor.zero_mode
    name: Mode
  - entity: sensor.zero_range
    name: Est. Range
  - entity: sensor.zero_odometer
    name: Odometer
  - entity: sensor.zero_charge_cycles
    name: Charge Cycles
  - entity: binary_sensor.zero_key_on
    name: Key
  - entity: binary_sensor.zero_kickstand
    name: Kickstand
  - entity: binary_sensor.zero_charging
    name: Charging
```

## Tier 2 — With Phone Hotspot + MQTT

### 7. Remote SOC Check

No automation needed — the sensor is in HA. When the ESP32 connects via phone hotspot and publishes to MQTT, `sensor.zero_soc` updates in real-time. Check via HA companion app from anywhere.

### 8. Ride Tracking (start/end detection)

```yaml
automation:
  - alias: "Zero - Ride started"
    trigger:
      - platform: state
        entity_id: sensor.zero_mode
        to: "Riding"
    action:
      - service: input_datetime.set_datetime
        entity_id: input_datetime.zero_ride_start
        data:
          datetime: "{{ now().isoformat() }}"
      - service: input_number.set_value
        entity_id: input_number.zero_ride_start_odo
        data:
          value: "{{ states('sensor.zero_odometer') }}"

  - alias: "Zero - Ride ended"
    trigger:
      - platform: state
        entity_id: sensor.zero_mode
        from: "Riding"
        for: "00:02:00"
    action:
      - service: notify.mobile_app
        data:
          title: "Ride Complete"
          message: >
            Distance: {{ (states('sensor.zero_odometer')|float - states('input_number.zero_ride_start_odo')|float) | round(1) }} km.
            SOC: {{ states('sensor.zero_soc') }}%.
```

### 9. Geofence Garage (approaching home)

Uses the phone's location via HA companion app. For a GPS-module-based alternative that works without the phone, see [08-gps-and-button](08-gps-and-button.md#geofenced-garage-door).

```yaml
automation:
  - alias: "Zero - Geofence garage open"
    trigger:
      - platform: zone
        entity_id: person.owner
        zone: zone.home
        event: enter
    condition:
      - condition: state
        entity_id: sensor.zero_mode
        state: "Riding"
      - condition: state
        entity_id: cover.garage_door
        state: "closed"
    action:
      - service: cover.open_cover
        entity_id: cover.garage_door
```

## Tier 3 — Advanced

### 10. Temperature Alert While Riding

```yaml
automation:
  - alias: "Zero - Motor temp warning"
    trigger:
      - platform: numeric_state
        entity_id: sensor.zero_motor_temp
        above: 130  # C — approaching limit
    condition:
      - condition: state
        entity_id: sensor.zero_mode
        state: "Riding"
    action:
      - service: notify.mobile_app
        data:
          title: "Motor Temp Warning"
          message: "Motor temp {{ states('sensor.zero_motor_temp') }}°C — reduce speed"
          data:
            priority: high
```

### 11. Maintenance Reminder

```yaml
automation:
  - alias: "Zero - Service reminder"
    trigger:
      - platform: numeric_state
        entity_id: sensor.zero_odometer
        above: 10000  # every 10,000 km (adjust per service interval)
    action:
      - service: notify.mobile_app
        data:
          title: "Zero Service Due"
          message: "Odometer: {{ states('sensor.zero_odometer') }} km — schedule service"
```

## ESPHome Entity List

### Sensors (numeric)

| Entity ID | Unit | Source | Update |
|---|---|---|---|
| `sensor.zero_soc` | % | Serial `status` / CAN 0x0240[6] | 30s / continuous |
| `sensor.zero_pack_voltage` | V | Serial `bms` / CAN 0x0388 | 5min / continuous |
| `sensor.zero_battery_temp` | °C | Serial `bms` | 5min |
| `sensor.zero_motor_temp` | °C | CAN 0x0281[6] | continuous |
| `sensor.zero_controller_temp` | °C | CAN 0x0381[2] | continuous |
| `sensor.zero_motor_rpm` | RPM | CAN 0x0281[0-1] | continuous |
| `sensor.zero_speed` | km/h | CAN 0x0240[2-3] | continuous |
| `sensor.zero_power` | W | CAN 0x0288[0-1] | continuous |
| `sensor.zero_range` | km | CAN 0x0440[4-5] | continuous |
| `sensor.zero_odometer` | km | CAN 0x03C0[0-2] | continuous |
| `sensor.zero_cell_min` | mV | Serial `bms` | 5min |
| `sensor.zero_cell_max` | mV | Serial `bms` | 5min |
| `sensor.zero_cell_balance` | mV | Serial `bms` / CAN 0x0188[5] | 5min / continuous |
| `sensor.zero_isolation` | kOhm | Serial `bms` | 5min |
| `sensor.zero_capacity` | Ah | Serial `bms` | 5min |
| `sensor.zero_charge_cycles` | cycles | Serial `bms` / CAN 0x0188[3-4] | 5min |
| `sensor.zero_efficiency` | Wh/km | CAN 0x0540[2-3] | continuous |
| `sensor.zero_charge_remaining` | min | CAN 0x0540[0-1] | continuous |

### Text Sensors

| Entity ID | Source | Values |
|---|---|---|
| `sensor.zero_mode` | Serial `status` | Charging, Standby, Riding |
| `sensor.zero_ride_mode` | CAN 0x0240[0] | Sport, Eco, Custom |
| `sensor.zero_firmware` | Serial `stats` | e.g., "41" |
| `sensor.zero_warnings` | Serial `status` | Warning messages or "None" |

### Binary Sensors

| Entity ID | Source |
|---|---|
| `binary_sensor.zero_key_on` | Serial `inputs` |
| `binary_sensor.zero_kickstand` | Serial `inputs` (on=down, off=up) |
| `binary_sensor.zero_charging` | Serial `status` (mode == Charging) |
| `binary_sensor.zero_plugged_in` | Serial `status` (charger attached) |
| `binary_sensor.zero_kill_switch` | Serial `inputs` |

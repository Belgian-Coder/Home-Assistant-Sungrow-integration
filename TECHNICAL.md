# Technical Documentation

This document provides in-depth technical details about the architecture, data flow, and implementation of the Home Assistant Sungrow SHx integration.

## Architecture

### Home Assistant Packages Pattern

The integration uses HA's [packages](https://www.home-assistant.io/docs/configuration/packages/) system. Each integration file in `config/integrations/` is loaded as a named package via:

```yaml
# configuration.yaml
homeassistant:
  packages: !include_dir_named integrations
```

Each package file is **self-contained** — it defines its own input helpers (input_boolean, input_number, input_datetime, input_select), template sensors, and automations. This avoids splitting related configuration across multiple files.

### Custom Jinja2 Templates

Reusable logic lives in `config/custom_templates/helpers.jinja` and is imported into templates using:

```jinja
{% from 'helpers.jinja' import safe_time, time_to_min, battery_max_for_schedule %}
```

## Data Flow

```
┌──────────────────────┐
│ Sungrow SHx           │
│ Inverter              │
│ (Modbus TCP :502)     │
└──────────┬───────────┘
           │ Input/Holding Registers
           ▼
┌──────────────────────┐
│ modbus_sungrow.yaml   │ ◄── 172 sensors + 33 automations
│ (Protocol Layer)      │     Read sensors, write control registers
└──────────┬───────────┘
           │ Raw sensor entities
           ▼
┌──────────────────────┐
│ Template Sensors      │ ◄── Binary sensors, calculated values
│ (Derived States)      │     PV generating, battery charging, load power
└──────────┬───────────┘
           │ Processed entities
           ▼
┌──────────────────────────────────────────────────┐
│                 Automation Layer                   │
│                                                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────┐│
│  │ Night Charge  │  │ Peak Shaving  │  │ EV       ││
│  │ (6 auto.)     │  │ (5 auto.)     │  │ Surplus  ││
│  │               │  │               │  │ (6 auto.)││
│  └──────┬───────┘  └───────┬───────┘  └────┬─────┘│
│         │                  │                │      │
│         ▼                  ▼                ▼      │
│  Modbus writes       P1 smart meter    Zaptec API  │
│  (EMS mode,          feedback loop     (current    │
│   forced charge)                        adjustment)│
└──────────────────────────────────────────────────┘
```

## File Details

### modbus_sungrow.yaml (3,633 lines)

**Modbus TCP Connection:**
- Host: `!secret sungrow_modbus_host_ip`
- Port: `!secret sungrow_modbus_port` (502)
- Slave: `!secret sungrow_modbus_slave` (1)

**Sensors (172+ entities):**

| Category | Examples | Register Range |
|----------|----------|----------------|
| PV Generation | MPPT1/2 voltage, current, power, total DC power | 5011–5033 |
| Grid | Grid voltage, current, frequency, import/export power | 5036–5091 |
| Battery | Voltage, current, power, SOC, SOH, temperature | 5183–5191 |
| Energy Totals | Daily/total generation, import, export, consumption | 13002–13040 |
| System Status | Running state, EMS mode, device type, serial number | 4990–5008 |
| Control | Forced charge/discharge, max/min SOC, export limit | 13049–13087 |

**Template Binary Sensors:**
- `binary_sensor.pv_generating` — True when PV power > 0 (with delayed variant)
- `binary_sensor.battery_charging` — True when battery power is negative (charging)
- `binary_sensor.battery_discharging` — True when battery power is positive (discharging)
- `binary_sensor.export_power` — True when exporting to grid

**Automations (33):**
All follow the same bidirectional sync pattern:
1. **UI → Inverter**: When a user changes an input_select or input_number, the automation writes the new value to the corresponding Modbus holding register
2. **Inverter → UI**: When a sensor reading changes, the automation updates the corresponding input helper to keep the UI in sync

Key control automations:
- EMS mode read/write (self-consumption, forced charge, forced discharge)
- Battery forced charge/discharge command
- Max/min SOC configuration
- Export power limit
- Backup mode toggle
- Battery charging/discharging start power

### sg_night_charge.yaml (1,166 lines)

**Input Helpers:**

| Helper | Type | Purpose |
|--------|------|---------|
| `sg_night_charge_enabled` | boolean | Master enable switch |
| `sg_night_charge_p1_enabled` | boolean | Enable P1 phase (21:00) |
| `sg_night_charge_p2_enabled` | boolean | Enable P2 phase (00:00) |
| `sg_night_charge_limit_enabled` | boolean | Enable SOC target limit |
| `sg_night_charge_smart_enabled` | boolean | Enable Solcast smart mode |
| `sg_night_charge_skip_enabled` | boolean | Enable intelligent skip logic |
| `sg_night_charge_p1_start` | datetime | P1 start time |
| `sg_night_charge_p2_start` | datetime | P2 switch time |
| `sg_night_charge_p1_power` | number | P1 charge power setpoint (W) |
| `sg_night_charge_p2_power` | number | P2 charge power setpoint (W) |
| `sg_night_charge_target_soc` | number | Target battery SOC (%) |
| `sg_night_charge_min_soc_0600` | number | Minimum SOC at 06:00 (%) |
| `sg_night_charge_hysteresis` | number | SOC hysteresis band (%) |
| `sg_night_charge_0600_action` | select | Action at 06:00 (self-consume/stop/continue) |

**Template Sensors:**
- `sg_0600_planned_action` — Predicts what will happen at 06:00
- `sg_night_charge_limit_status` — Current limit state (charging/stopped/target reached)
- `sg_morning_soc_estimate` — Projected battery SOC at 06:00 based on charge rate and consumption
- `sg_available_energy_tomorrow` — Tomorrow's total solar forecast (kWh)
- `sg_usable_solar_tomorrow` — Usable portion after subtracting expected consumption
- `sg_night_charge_skip_decision` — Whether to skip tonight's charge (boolean with reason)
- `sg_overnight_consumption_weighted_avg` — Weighted average overnight household consumption (W)

**Automations:**

1. **P1 → P2 → 06:00 Scheduler** — Main state machine with time triggers at P1 start, P2 switch, and 06:00. Sets EMS mode to forced charge, configures power setpoint, and handles end-of-window action.

2. **SOC Thermostat Monitor** — Watches battery_level vs target SOC. Stops charging when SOC reaches `target + hysteresis`, resumes when it drops to `target - hysteresis`. Prevents rapid on/off cycling.

3. **Solcast Forecast Update** — Triggers smart SOC recalculation when the Solcast forecast entity updates.

4. **Smart SOC Calculation** — Computes optimal target SOC using: `target = battery_capacity - usable_solar_tomorrow + overnight_consumption`. Clamps to configured min/max bounds.

5. **Night Charge Cleanup** — Restores self-consumption EMS mode when night charge is disabled mid-run.

6. **Daytime Safety Net** — Prevents accidental forced charge during daytime hours.

### peak_shaving.yaml (~1,800 lines)

**Input Helpers:**

| Helper | Type | Purpose |
|--------|------|---------|
| `peak_shaving_enabled` | boolean | Master enable |
| `peak_shaving_threshold` | number | Grid import limit (W) |
| `peak_shaving_daytime_discharge` | boolean | Enable daytime battery discharge |
| `peak_shaving_daytime_min_soc` | number | Min SOC for daytime discharge (%) |
| `peak_shaving_priority` | select | Battery-first or EV-first reduction |
| `peak_shaving_grid_assist` | boolean | Enable grid-assist mode |
| `peak_shaving_quarter_hour` | boolean | Enable quarter-hour budget mode |

**Template Sensors:**
- `peak_shaving_status` — Current status with attributes: grid_import, threshold, overshoot, battery_power, ev_current, priority, quarter_avg_w, budget_w
- `capacity_tariff_budget` — Remaining budget in current 15-minute window (W)
- `grid_import_quarter_hour_average` — Rolling 15-minute average grid import (W)

**Automations:**

1. **Grid Import Limiter** — 10-second control loop:
   - Reads P1 smart meter (`sensor.ethernet_p1_dongel_pro_power_consumed`)
   - Calculates overshoot: `grid_import - threshold`
   - If overshoot > 0: Reduces power based on priority (battery charge power first, then EV current, or vice versa)
   - If headroom available: Gradually restores power
   - Uses `grid_safe_ev_current()` macro for safe EV current clamping

2. **Daytime Discharge** — Forces battery discharge via Modbus when grid import exceeds threshold during daytime (only when PV is insufficient). Respects minimum SOC.

3. **Daytime Discharge Cleanup** — Stops forced discharge and returns to self-consumption when conditions clear.

4. **Grid-Assist Mode** — When grid is importing and battery is set to self-consumption discharge, forces battery to idle. Saves battery cycles when grid power is cheaper.

5. **Grid-Assist Cleanup** — Restores normal operation when grid-assist is disabled.

### ev_surplus_charging.yaml (841 lines)

**Input Helpers:**

| Helper | Type | Purpose |
|--------|------|---------|
| `ev_surplus_enabled` | boolean | Enable surplus charging |
| `ev_night_charge_enabled` | boolean | Enable scheduled night charging |
| `ev_battery_priority` | boolean | Battery charges first during night |
| `ev_surplus_start_threshold` | number | Surplus to start charging (W) |
| `ev_surplus_stop_threshold` | number | Surplus to stop charging (W) |
| `ev_surplus_margin` | number | Surplus buffer/margin (W) |
| `ev_min_current` | number | Minimum charging current (A) |
| `ev_max_current` | number | Maximum charging current (A) |
| `ev_battery_min_soc` | number | Min battery SOC before allowing EV charge (%) |
| `ev_surplus_start_time` | datetime | Surplus window start |
| `ev_surplus_end_time` | datetime | Surplus window end |
| `ev_night_start_time` | datetime | Night charge window start |
| `ev_night_end_time` | datetime | Night charge window end |

**Template Sensors:**
- `ev_available_surplus_power` — Calculated as: `PV generation - household load + current EV draw` (the EV draw term prevents oscillation by not counting the EV as part of the load)
- `ev_optimal_charging_current` — Converts surplus watts to amps, clamped to min/max range, factoring in grid safety via `grid_safe_ev_current()` macro
- `ev_charging_status` — Current mode: surplus, night, idle
- `binary_sensor.ev_surplus_charging_conditions_met` — All conditions satisfied to start surplus charging
- `binary_sensor.ev_night_charging_active` — Currently in night charging window

**Automations:**

1. **Surplus Charging Monitor** — Watches surplus power sensor. Starts Zaptec charger when surplus exceeds threshold, adjusts current continuously, stops when surplus drops.

2. **Night Charging Monitor** — Activates EV charging during configured night window at configured current.

3. **Night Charging Stop** — Stops charging at end of night window.

4. **Battery Priority Monitor** — During night charging, monitors battery SOC. If battery drops below minimum, pauses EV charging until battery recovers.

5. **Surplus Cleanup** — Stops charger and resets state when surplus mode is disabled.

6. **Night Cleanup** — Stops charger and resets state when night mode is disabled.

### helpers.jinja (5 macros)

```jinja
{% macro safe_time(entity_id) %}
```
Safely reads an `input_datetime` entity, returning a time string or a fallback default. Handles unavailable/unknown states.

```jinja
{% macro time_to_min(time_str) %}
```
Converts a `HH:MM:SS` string to minutes since midnight. Used for time comparisons in automations.

```jinja
{% macro battery_max_for_schedule() %}
```
Returns the maximum battery charge power for the current night charge phase (P1 or P2 setpoint). Used by peak shaving to know the ceiling it can reduce within.

```jinja
{% macro grid_safe_ev_current(desired_current) %}
```
Clamps the desired EV charging current to a grid-safe value. Considers the peak shaving threshold, current grid import, and min/max current bounds. Prevents EV charging from exceeding grid capacity.

```jinja
{% macro in_time_window(start_entity, end_entity) %}
```
Checks if the current time falls within a configurable window defined by two `input_datetime` entities. Correctly handles **midnight crossing** (e.g., 22:00 → 06:00). Requires `{% set _t = now() %}` in the calling template to avoid stale time references.

## Automation Interactions

The integration files are designed to work together through shared entities and macros:

```
                     ┌───────────────────┐
                     │ modbus_sungrow     │
                     │ (register R/W)     │
                     └────┬─────┬────────┘
                          │     ▲
               Reads      │     │  Writes (EMS mode,
               sensors    │     │  forced charge)
                          ▼     │
┌─────────────────┐  ┌─────────────────┐
│ peak_shaving    │─▶│ sg_night_charge  │
│                 │  │                  │
│ Reads:          │  │ Sets:            │
│ battery_max_    │  │ EMS mode         │
│ for_schedule()  │  │ Charge power     │
│ to know ceiling │  │ SOC targets      │
└────────┬────────┘  └─────────────────┘
         │
         │ Clamps via
         │ grid_safe_ev_current()
         ▼
┌─────────────────┐
│ ev_surplus       │
│                  │
│ Reads:           │
│ PV, load from    │
│ modbus sensors   │
│ Controls:        │
│ Zaptec charger   │
└─────────────────┘
```

- **Peak shaving → Night charge**: Peak shaving reads `battery_max_for_schedule()` to determine the current charge power ceiling. It reduces battery charge power within this range to keep grid import under the threshold.
- **Peak shaving → EV charging**: Peak shaving uses `grid_safe_ev_current()` to clamp the EV charging current, ensuring the combined load of battery charging and EV charging doesn't exceed the grid threshold.
- **EV surplus → Modbus sensors**: EV surplus charging reads `sensor.total_dc_power` and `sensor.load_power` directly from the Modbus sensor layer to calculate available surplus.
- **Night charge → Modbus automations**: Night charge writes EMS mode and forced charge commands, which are executed by the bidirectional sync automations in `modbus_sungrow.yaml`.

## External Dependencies

### P1 Dongle Pro (Smart Meter)
- `sensor.ethernet_p1_dongel_pro_power_consumed` — Real-time grid import power (W), used by peak shaving
- `sensor.ethernet_p1_dongel_pro_current_average_demand` — Quarter-hour average demand (W)

### Solcast PV Solar
- `sensor.solcast_pv_forecast_forecast_today` — Today's remaining solar forecast
- `sensor.solcast_pv_forecast_forecast_tomorrow` — Tomorrow's solar forecast (used by smart night charge)

### Zaptec Charging Station
- `sensor.zaptec_charging_station_charger_mode` — Current charger state
- `sensor.zaptec_charging_station_charge_power` — Active charging power (W)
- `number.zaptec_charging_station_charger_max_current` — Writable: Set charging current (A)

### Belgian Capacity Tariff
- `sensor.capacity_tariff_budget` — Remaining budget in current 15-minute window (from a separate HA integration)

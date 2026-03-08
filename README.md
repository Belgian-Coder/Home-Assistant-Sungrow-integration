# Home Assistant Sungrow SHx Integration

A comprehensive Home Assistant integration for **Sungrow SHx hybrid inverters** with battery storage, providing real-time monitoring and advanced energy management automations via Modbus TCP.

Built on top of [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant) by Martin Kaiser, which provides the foundational Modbus register mappings and sensor definitions. This project extends that foundation with automated night charging, peak shaving, EV surplus charging, reusable Jinja2 macros, and a Lovelace dashboard.

## Features

### Inverter Monitoring
- **172+ Modbus TCP sensors** covering PV generation, battery state, grid power, temperatures, MPPT data, EMS mode, and more
- Template binary sensors for derived states (PV generating, battery charging/discharging, export power)
- Configurable scan intervals: 10s for real-time data, 600s for slow-changing values, 86400s for static info
- **33 automations** for bidirectional synchronization between Home Assistant UI controls and inverter Modbus registers

### Night Charge Scheduling
- **Two-phase forced charging** with configurable power levels:
  - **P1** (default 21:00): High-power charge from the grid
  - **P2** (default 00:00): Reduced-power charge
  - **06:00 action**: Switch to self-consumption, stop charging, or continue
- **SOC thermostat** with hysteresis to maintain target battery level without rapid cycling
- **Solcast smart mode**: Automatically calculates the optimal charge target based on tomorrow's solar forecast, overnight household consumption, and battery capacity
- **Intelligent skip logic**: Skips night charging when abundant solar is expected the next day
- Morning SOC estimate sensor to predict battery level at 06:00

### Peak Shaving
- **Real-time grid import limiting** using P1 smart meter feedback (< 1 second response time)
- Configurable grid import threshold (W)
- **Priority selection**: Battery-first or EV-first power reduction
- **Daytime discharge**: Force battery discharge during the day to reduce grid import peaks
- **Grid-assist mode**: Prevent unnecessary battery self-consumption discharge when the grid can supply the load (saves battery cycles)
- **Quarter-hour budget mode**: Designed for Belgian capacity tariffs — tracks 15-minute sliding average to stay within contracted grid capacity

### EV Surplus Charging
- **Solar surplus detection** using inverter PV generation and household load sensors
- Automatic **Zaptec charging station** current adjustment (6–32 A)
- Configurable start/stop thresholds and surplus margin buffer
- **Scheduled night charging** during cheap-rate windows
- **Battery priority coordination**: Protects battery SOC during night EV charging
- Anti-oscillation logic to prevent rapid start/stop cycling

### Dashboard & Templates
- **Lovelace dashboard** (YAML mode) for the night charge system with 11 card sections covering scheduling, setpoints, live status, EV charging, and test triggers
- **5 reusable Jinja2 macros** for time handling, power scheduling, grid-safe EV current calculation, and midnight-crossing time windows

## Dashboard Screenshots

![Dashboard overview](images/dashboard_example.png)

![Dashboard detail](images/dashboard_example_2.png)

## Prerequisites

- **Home Assistant** >= 2024.10
- **Sungrow SHx hybrid inverter** with Modbus TCP enabled on the LAN-2 / EMS port
- **Required integrations:**
  - [Modbus](https://www.home-assistant.io/integrations/modbus/) (built-in)
  - [Solcast PV Solar](https://github.com/oziee/ha-solcast-solar) (HACS — for smart night charge mode)
  - [P1 Dongle Pro](https://www.yoursmarthome.nl/) (Ethernet smart meter dongle — for peak shaving)
  - [Zaptec](https://github.com/custom-components/zaptec) (HACS — optional, for EV surplus charging)

## Installation

1. **Copy the configuration files** into your Home Assistant `config/` directory:

   ```
   config/
   ├── configuration.yaml
   ├── custom_templates/
   │   └── helpers.jinja
   ├── dashboards/
   │   └── sg_night_charge.yaml
   ├── integrations/
   │   ├── modbus_sungrow.yaml
   │   ├── sg_night_charge.yaml
   │   ├── peak_shaving.yaml
   │   └── ev_surplus_charging.yaml
   ├── scripts.yaml
   └── scripts/
       └── export_zaptec_entities.yaml
   ```

2. **Create your secrets file** from the provided example:

   ```bash
   cp config/secrets.yaml.example config/secrets.yaml
   ```

3. **Edit `secrets.yaml`** with your inverter's network details (see next section).

4. **Restart Home Assistant** to load the integration.

## Configuration — Changing the Inverter IP Address

All connection settings are stored in a single file: `config/secrets.yaml`. The integration files reference these values using Home Assistant's `!secret` tag, so **you never need to edit the integration YAML files themselves**.

Open `config/secrets.yaml` and update the following values:

```yaml
sungrow_modbus_host_ip: 192.168.1.100   # Replace with your inverter's LAN-2 / EMS port IP
sungrow_modbus_port: 502                  # Default Modbus TCP port (usually 502)
sungrow_modbus_slave: 1                   # Default Modbus slave address (usually 1)
```

### How to find your inverter's IP address

1. **iSolarCloud app**: Go to your inverter → Device Info → look for the LAN-2 / EMS IP address
2. **Router admin page**: Check your router's connected devices list for the inverter
3. **Network scan**: Use a tool like `nmap` or Angry IP Scanner to find devices on your network with port 502 open

> **Important:** Make sure you use the IP address of the **LAN-2 / EMS port**, not the WiNet dongle or LAN-1 port. Modbus TCP communication runs on the EMS port.

After changing the IP, restart Home Assistant for the new connection settings to take effect.

## Project Structure

```
config/
├── configuration.yaml              # Main HA config — loads packages and dashboard
├── secrets.yaml                     # Your connection credentials (git-ignored)
├── secrets.yaml.example             # Template for secrets.yaml
├── scripts.yaml                     # Script includes
│
├── custom_templates/
│   └── helpers.jinja                # 5 reusable Jinja2 macros
│
├── dashboards/
│   └── sg_night_charge.yaml         # Lovelace dashboard (11 card sections)
│
├── integrations/
│   ├── modbus_sungrow.yaml          # Inverter Modbus TCP (172+ sensors, 33 automations)
│   ├── sg_night_charge.yaml         # Night charge scheduling (6 automations)
│   ├── peak_shaving.yaml           # Peak shaving & grid limiting (5 automations)
│   └── ev_surplus_charging.yaml     # EV surplus & night charging (6 automations)
│
└── scripts/
    └── export_zaptec_entities.yaml  # Utility to list all Zaptec entities
```

## How It Works

### Modbus TCP Communication

The integration connects to your Sungrow SHx inverter over the local network using the Modbus TCP protocol on port 502. It reads **input registers** (read-only sensor data) and **holding registers** (read/write configuration and control values).

- **Real-time sensors** (10s interval): PV power, battery power, grid power, load power, battery SOC
- **Slow sensors** (600s interval): Temperatures, voltages, MPPT data, energy counters
- **Static sensors** (daily): Serial number, device type, firmware version

Template sensors derive higher-level states from raw Modbus data, such as binary sensors for "PV is generating" or "battery is charging", and calculated values like signed battery power and self-consumption rate.

Control is achieved by writing to holding registers — the automations translate UI input changes (input_select, input_number) into Modbus write commands for EMS mode, forced charge/discharge, export limits, and SOC thresholds.

### Night Charging Flow

```
21:00 (P1 Start)           00:00 (P2 Switch)          06:00 (End)
       │                          │                         │
       ▼                          ▼                         ▼
┌──────────────┐           ┌──────────────┐          ┌───────────────┐
│ Forced Charge │           │ Forced Charge │          │ Self-Consume   │
│ High Power    │─────────▶│ Low Power     │────────▶│ or Stop        │
│ (P1 setpoint) │           │ (P2 setpoint) │          │ (configurable) │
└──────────────┘           └──────────────┘          └───────────────┘
       │                          │
       ▼                          ▼
  SOC Thermostat             SOC Thermostat
  monitors target            monitors target
  ± hysteresis               ± hysteresis
```

When **smart mode** is enabled, the system uses Solcast solar forecasts to calculate the optimal SOC target: if tomorrow has abundant sun, it charges less (or skips entirely); if it's cloudy, it charges to a higher SOC.

### Peak Shaving Control Loop

Every 10 seconds, the peak shaving automation:

1. Reads the current grid import power from the P1 smart meter
2. Compares it against the configured threshold
3. If **over threshold**: Reduces battery charge power and/or EV charging current (based on priority setting)
4. If **under threshold**: Gradually restores power to battery/EV
5. In **daytime discharge mode**: Forces battery discharge to offset grid import peaks
6. In **grid-assist mode**: Prevents battery self-consumption discharge when the grid is importing

### EV Surplus Charging

The surplus charging monitor:

1. Calculates available surplus: `PV generation - household load`
2. Accounts for current EV draw to prevent oscillation
3. When surplus exceeds the start threshold: Activates the Zaptec charger
4. Continuously adjusts charging current (6–32 A) to match available surplus
5. When surplus drops below the stop threshold: Deactivates the charger

Night EV charging operates independently during configured time windows, with optional battery priority to prevent draining the home battery for the car.

## Credits

- **[mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant)** by Martin Kaiser — the Modbus sensor definitions, register mappings, and base inverter automations in `modbus_sungrow.yaml` originate from this project
- Night charge scheduling, peak shaving, EV surplus charging, custom Jinja2 macros, and the Lovelace dashboard are original extensions built on top of that foundation

## License

This project is licensed under the [MIT License](LICENSE) — free to use, modify, and distribute.

# Rainwater Tank Level Monitor

Monitor a rainwater tank's water level using a hydrostatic pressure sensor, a Shelly Uni, and Home Assistant. Get real-time depth, volume and percentage, daily inflow and outflow, average daily use and days of water left.

![Status](https://img.shields.io/badge/status-working-brightgreen)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024.10%2B-blue)

> **Updated November 2026 (v2).** If you used the original config, see [Upgrading from v1](#upgrading-from-v1). The old inflow/outflow sensors could count phantom water after restarts and miss slow fills.

## Overview

This project reads water depth from a hydrostatic pressure sensor sitting at the bottom of a rainwater tank. The sensor outputs a 0-10V signal proportional to water column height, which a Shelly Uni reads via its analog input and exposes to Home Assistant over WiFi.

Home Assistant then converts the voltage to depth, volume and percentage full, tracks how much water comes in and goes out each day, and estimates how many days of water you have left.

## Features

- Real-time water level monitoring (depth, volume, percentage)
- Daily inflow (rain catchment) and outflow (usage), with daily history for charts
- 7-day average daily use and **days of water remaining**
- Noise-filtered readings for stable values
- Sensor dropouts show as *unavailable*, never as an empty tank
- WiFi-based, no hub required
- Cheap to build (under AU$100 in parts)

## Hardware Required

| Item | Approx. cost (AUD) | Notes |
|---|---|---|
| Hydrostatic pressure sensor (0-10V output) | $40 | EARU EAMPT-136 or similar, 4-20mA also works |
| Shelly Uni | $25 | Original Uni or Plus Uni |
| 24V DC power supply | $15 | Must power both sensor and Shelly |
| PVC pipe offcut for stilling well | $5 | ~150mm of stormwater PVC |
| Cable, junction box, fittings | $15 | As needed |

### Sensor selection

Match the sensor's range to your tank depth. A 3m sensor suits tanks up to ~2.5m tall. Going much bigger reduces accuracy. Available output options:

- **0-10V** - Used in this guide. Compatible with Shelly Uni's ADC input.
- **0-5V** - Also works with Shelly, just halve the voltage-to-depth multiplier.
- **4-20mA** - Better for long cable runs but requires a current-to-voltage converter or a 4-20mA-compatible controller.

## Wiring

```
24V DC PSU (+) ─┬─ Shelly Uni V+
                └─ Sensor V+ (red/brown)

24V DC PSU (-) ─┬─ Shelly Uni V-
                ├─ Sensor V- (black/blue)
                └─ Shelly Uni ANALOG IN ground

Sensor signal ────── Shelly Uni ANALOG IN (yellow)
```

**Important**: The pressure sensor cable contains a vent capillary that must stay dry. Terminate the cable inside a dry junction box, ideally above the tank's max water level.

## Physical Installation

1. Build a stilling well from a short length of PVC pipe (100-150mm long, drilled with holes around the lower section)
2. Sit the stilling well on the tank floor
3. Lower the sensor into the stilling well
4. Secure the cable at the top of the tank to prevent the sensor from swinging
5. Run the cable to a dry junction box where the vent can breathe
6. Connect the Shelly Uni inside the junction box

The stilling well protects the sensor from sediment and makes maintenance easier. For covered tanks, wave damping isn't needed, so a short well is fine.

## Software Setup

### 1. Configure the Shelly Uni

1. Power the Shelly with 24V DC
2. Connect to its WiFi access point on first boot
3. Configure your home WiFi credentials
4. Note the Shelly's IP address or mDNS name
5. In the Shelly web interface, check the **ADC range** setting (Settings → ADC). For a 0-10V sensor use the **12V** range (the Uni also offers 30V). Your calibration depends on it, so note what you chose.
6. Verify the ADC voltage reading appears on the Shelly's web interface
7. Optional but recommended: set a login password on the Shelly's web interface

### 2. Add to Home Assistant

The Shelly Uni is auto-discovered by the official Shelly integration. Confirm under **Settings > Devices & Services > Shelly** that your device shows up and the ADC sensor is listed (typically `sensor.<your_shelly_name>_adc`).

### 3. Add the tank sensors

The easiest way is the ready-made **package** in this repo: [`packages/rainwater_tank.yaml`](packages/rainwater_tank.yaml).

1. Copy it to `/config/packages/rainwater_tank.yaml`
2. If you don't use packages yet, add this to `configuration.yaml`:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
3. Edit the four values marked `<-- EDIT` (your Shelly ADC entity, metres per volt, litres per metre, capacity)
4. **Developer Tools > YAML > Check Configuration**, then restart Home Assistant

Prefer to paste into `configuration.yaml` directly? Here's the full package. Merge the `sensor:` and `template:` items into your existing sections:

```yaml
# Rainwater tank level monitor — Home Assistant package
# https://github.com/cnbleh/homeassistant-rainwater-tank-monitor
#
# Before you use it, edit the four values marked  <-- EDIT :
#   1. Your Shelly Uni ADC entity (in "Tank ADC Filtered")
#   2. Metres per volt            (in "Tank Water Depth")   see Calibration in the README
#   3. Litres per metre of depth  (in "Tank Volume")
#   4. Tank capacity in litres    (in "Tank Percentage")
#
# Install: put this file in /config/packages/ and add to configuration.yaml:
#   homeassistant:
#     packages: !include_dir_named packages
# then check the configuration and restart Home Assistant.

sensor:
  # Smooths the raw analog reading (5-min moving average, then a 30 s lowpass)
  - platform: filter
    name: "Tank ADC Filtered"
    unique_id: tank_adc_filtered
    entity_id: sensor.shelly_uni_tank_adc # <-- EDIT: your Shelly Uni ADC entity
    filters:
      - filter: time_simple_moving_average
        window_size: "00:05"
        precision: 3
      - filter: lowpass
        time_constant: 30
        precision: 3

template:
  - sensor:
      # Depth = volts x metres-per-volt.
      # Start with the sensor spec (0-10 V over 0-3 m = 0.3), then calibrate:
      # if a full tank reads lower than expected, use  full_depth_m / full_tank_volts
      # (the example tank reads 5.80 V when full at 2.24 m, so 2.24 / 5.80).
      # "availability" makes a sensor dropout show as unavailable, not as an empty tank.
      - name: "Tank Water Depth"
        unique_id: tank_water_depth
        unit_of_measurement: "m"
        state_class: measurement
        device_class: distance
        availability: "{{ has_value('sensor.tank_adc_filtered') }}"
        state: >
          {{ (states('sensor.tank_adc_filtered') | float * 0.3) | round(3) }}
        # <-- EDIT: 0.3 = metres per volt

      # Volume = depth x litres per metre (capacity / overflow height; example: 10000 / 2.24 = 4464)
      - name: "Tank Volume"
        unique_id: tank_volume
        unit_of_measurement: "L"
        state_class: measurement
        device_class: volume_storage
        availability: "{{ has_value('sensor.tank_water_depth') }}"
        state: >
          {{ (states('sensor.tank_water_depth') | float * 4464) | round(0) }}
        # <-- EDIT: 4464 = litres per metre

      - name: "Tank Percentage"
        unique_id: tank_percentage
        unit_of_measurement: "%"
        state_class: measurement
        icon: mdi:water-percent
        availability: "{{ has_value('sensor.tank_volume') }}"
        state: >
          {{ (states('sensor.tank_volume') | float / 10000 * 100) | round(1) }}
        # <-- EDIT: 10000 = tank capacity in litres

      # Days of water left at the 7-day average use (hidden until use is at least 20 L/day)
      - name: "Tank Days Remaining"
        unique_id: tank_days_remaining
        icon: mdi:calendar-clock
        unit_of_measurement: "d"
        state_class: measurement
        availability: >
          {{ has_value('sensor.tank_volume') and states('sensor.tank_average_daily_use') | float(0) >= 20 }}
        state: >
          {{ (states('sensor.tank_volume') | float / states('sensor.tank_average_daily_use') | float) | round(0) }}

      - name: "Tank Net Change Today"
        unique_id: tank_net_change_today
        icon: mdi:plus-minus-variant
        unit_of_measurement: "L"
        state: >
          {{ (states('sensor.tank_inflow_today') | float(0) - states('sensor.tank_outflow_today') | float(0)) | round(0) }}

  # Inflow / outflow since midnight.
  # Follows the volume with a 50 L deadband measured against a *reference level*
  # (not the previous reading), so slow fills and drains still add up, and noise
  # under 50 L is ignored. Changes from/to "unavailable" are skipped, so sensor
  # dropouts and restarts don't count as water. Totals reset at midnight;
  # Home Assistant's statistics keep each day's total for charts.
  - triggers:
      - trigger: state
        entity_id: sensor.tank_volume
        not_to: ["unavailable", "unknown"]
        id: level
      - trigger: time
        at: "00:00:00"
        id: reset
    variables:
      ref: "{{ states('sensor.tank_tracked_level') | float(-1) }}"
      new: "{{ states('sensor.tank_volume') | float(-1) }}"
      step: >
        {% if trigger.id == 'level' and ref >= 0 and new >= 0 and (new - ref) | abs >= 50 %}{{ new - ref }}{% else %}0{% endif %}
    sensor:
      - name: "Tank Tracked Level"
        unique_id: tank_tracked_level
        icon: mdi:water-sync
        unit_of_measurement: "L"
        state: >
          {% if new >= 0 and (ref < 0 or step | float != 0) %}{{ new }}{% else %}{{ ref }}{% endif %}
      - name: "Tank Inflow Today"
        unique_id: tank_inflow_today
        icon: mdi:water-plus
        unit_of_measurement: "L"
        device_class: water
        state_class: total_increasing
        state: >
          {% if trigger.id == 'reset' %}0{% else %}{{ (this.state | float(0) + [step | float, 0] | max) | round(0) }}{% endif %}
      - name: "Tank Outflow Today"
        unique_id: tank_outflow_today
        icon: mdi:water-minus
        unit_of_measurement: "L"
        device_class: water
        state_class: total_increasing
        state: >
          {% if trigger.id == 'reset' %}0{% else %}{{ (this.state | float(0) + [0 - step | float, 0] | max) | round(0) }}{% endif %}

  # Average daily use over the last 7 days, recorded just before midnight
  - triggers:
      - trigger: time
        at: "23:59:30"
    sensor:
      - name: "Tank Average Daily Use"
        unique_id: tank_average_daily_use
        icon: mdi:water-pump
        unit_of_measurement: "L"
        state_class: measurement
        state: >
          {% set d = ((this.attributes.days | default([])) + [states('sensor.tank_outflow_today') | float(0)])[-7:] %}
          {{ (d | sum / d | count) | round(0) }}
        attributes:
          days: >
            {{ ((this.attributes.days | default([])) + [states('sensor.tank_outflow_today') | float(0)])[-7:] }}
```

## Calibration

### Voltage to depth

Start with the sensor's spec. For a 0-10V sensor with a 0-3m range:
```
metres per volt = range_in_metres / 10 = 0.3
```
For a 0-5V sensor use `range_in_metres / 5`.

**Then check it against reality.** The spec isn't always what you get. The ADC, the supply voltage and the sensor itself all add error. On the example tank, the spec (0.3 m/V) made a full tank read only **78%**.

The easiest fix is to calibrate from a **full tank**:
1. After rain, the tank overflows and the reading sits flat at a ceiling for days or weeks. Look at the long-term history of your raw ADC sensor; the full-tank plateau is obvious.
2. `metres per volt = overflow height (m) / plateau voltage`
3. Example: overflow at 2.24 m, plateau at 5.80 V → `2.24 / 5.80` (≈ 0.386 m/V). In the template you can write it as `* 2.24 / 5.80`.

This assumes 0V = empty. To check the low end, dip the tank when it's under half full (measure depth from the floor) and compare with `sensor.tank_water_depth`. If they differ, use a two-point fit: `depth = (volts − v0) × (overflow_height / (plateau_volts − v0))`, where `v0` is the voltage at zero depth.

### Depth to volume

This depends on your tank. For a perfect cylinder:
```
volume (L) = depth (m) * pi * (radius_m)^2 * 1000
```

In practice, most tanks aren't perfectly cylindrical. The easiest approach is to use the manufacturer's stated capacity divided by the inlet/overflow height:
```
litres_per_metre = total_capacity_L / inlet_height_m
```

For the example tank in this project (Bushmans TXD2300, 10,000L at 2.24m): `10000 / 2.24 = 4464 L/m`.

### How stable is it?

On the example tank, with no water moving, the hourly average drifted only ~5mm over a day (temperature effects). Short spikes of 0.15-0.3V happen; the filter removes them. If readings drift with the weather, check the cable's vent tube is dry.

## Sensors Created

| Entity | Description |
|---|---|
| `sensor.tank_adc_filtered` | Smoothed ADC voltage |
| `sensor.tank_water_depth` | Water depth in metres |
| `sensor.tank_volume` | Volume in litres |
| `sensor.tank_percentage` | Tank fill % |
| `sensor.tank_inflow_today` | Water in since midnight (L) |
| `sensor.tank_outflow_today` | Water out since midnight (L) |
| `sensor.tank_net_change_today` | In − out since midnight (L) |
| `sensor.tank_average_daily_use` | Average daily outflow over the last 7 days (L). The daily values are in its `days` attribute |
| `sensor.tank_days_remaining` | Volume ÷ average daily use (days) |
| `sensor.tank_tracked_level` | Internal reference level for the inflow/outflow tracker |

Depth, volume and percentage go **unavailable** (not 0) if the Shelly drops off WiFi, so automations never mistake a dropout for an empty tank.

## Noise Filtering and the Deadband

Analog readings naturally fluctuate. Two layers keep things stable:

1. **ADC smoothing**: 5-minute moving average plus a lowpass filter with 30s time constant
2. **Deadband on inflow/outflow**: changes under **50L** are ignored

### How the tracker works

The tracker keeps a **reference level** (`sensor.tank_tracked_level`). Each time the volume moves **50L or more away from the reference**, that difference is counted as inflow or outflow and the reference moves to the new level.

This matters because the filtered volume changes in small steps (a few litres per update). The v1 config compared each reading with the *previous* reading, so a slow fill or drain could happen entirely in steps under the threshold and never be counted. Measuring against a reference level adds the small steps up until they cross the deadband.

Changes from or to *unavailable* are ignored, so a sensor dropout or a Home Assistant restart doesn't count as thousands of litres of "inflow" when the reading comes back.

### Why a deadband, and what does it cost?

Without a deadband, every tiny fluctuation in the reading gets counted as inflow or outflow. Even after smoothing, a sensor in still water jitters by a few litres constantly. Over a day, this adds up to hundreds of litres of phantom "usage" and "inflow".

The cost is that changes smaller than the deadband are only counted once they add up past it. With the reference-level tracker, nothing is lost over time, it's just counted in 50L chunks, and up to 50L can be "pending" at any moment.

### Tuning the deadband

Watch `sensor.tank_volume` for a day with no activity. On the example tank it wandered about 34L, and 50L gave zero false counts over two quiet days. If yours wanders more, raise the `50` in both places in the tracker; if it's very quiet, you can lower it.

### Limitation: net change only

The tracker sees the net change in the tank. If rain is coming in while you're using water, only the difference is counted. To separate them you'd need a flow meter on the outlet.

## Example Dashboard

```yaml
type: vertical-stack
cards:
  - type: gauge
    entity: sensor.tank_percentage
    name: Tank level
    min: 0
    max: 100
    needle: true
    severity:
      red: 0
      yellow: 15
      green: 30
  - type: entities
    entities:
      - entity: sensor.tank_volume
        name: Volume
      - entity: sensor.tank_days_remaining
        name: Days left
      - entity: sensor.tank_average_daily_use
        name: Avg use / day
  - type: glance
    title: Today
    entities:
      - entity: sensor.tank_inflow_today
        name: In
      - entity: sensor.tank_outflow_today
        name: Out
      - entity: sensor.tank_net_change_today
        name: Net
  - type: statistics-graph
    title: Water in vs out per day
    period: day
    days_to_show: 30
    stat_types:
      - change
    chart_type: bar
    entities:
      - entity: sensor.tank_inflow_today
        name: In
      - entity: sensor.tank_outflow_today
        name: Out
  - type: history-graph
    title: Tank volume, last 7 days
    hours_to_show: 168
    entities:
      - entity: sensor.tank_volume
```

## Automations

All examples ignore changes coming from *unavailable*, so a sensor dropout or a restart can't trigger them. Replace `notify.mobile_app_your_phone` with your own notify service.

Low water alert:

```yaml
- alias: "Tank Low Water Warning"
  triggers:
    - trigger: numeric_state
      entity_id: sensor.tank_percentage
      below: 25
      for:
        minutes: 5
  conditions:
    - condition: template
      value_template: "{{ trigger.from_state is not none and trigger.from_state.state not in ['unavailable', 'unknown'] }}"
  actions:
    - action: notify.mobile_app_your_phone
      data:
        title: "Tank Low"
        message: "Rainwater tank at {{ states('sensor.tank_percentage') }}% (about {{ states('sensor.tank_days_remaining') }} days left)"
```

Tank full notification:

```yaml
- alias: "Tank Full"
  triggers:
    - trigger: numeric_state
      entity_id: sensor.tank_percentage
      above: 95
      for:
        minutes: 5
  conditions:
    - condition: template
      value_template: "{{ trigger.from_state is not none and trigger.from_state.state not in ['unavailable', 'unknown'] }}"
  actions:
    - action: notify.mobile_app_your_phone
      data:
        title: "Tank Full"
        message: "Rainwater tank may be overflowing"
```

Protect the pump: turn irrigation off when the tank is low, back on when it recovers (the gap between 15% and 20% stops it flapping). Replace `switch.irrigation_controller` with your controller's switch:

```yaml
- alias: "Disable irrigation when tank is low"
  triggers:
    - trigger: numeric_state
      entity_id: sensor.tank_percentage
      below: 15
      id: tank_low
    - trigger: numeric_state
      entity_id: sensor.tank_percentage
      above: 20
      id: tank_recovered
  conditions:
    - condition: template
      value_template: "{{ trigger.from_state is not none and trigger.from_state.state not in ['unavailable', 'unknown'] }}"
  actions:
    - choose:
        - conditions:
            - condition: trigger
              id: tank_low
          sequence:
            - action: switch.turn_off
              target:
                entity_id: switch.irrigation_controller
        - conditions:
            - condition: trigger
              id: tank_recovered
          sequence:
            - action: switch.turn_on
              target:
                entity_id: switch.irrigation_controller
  mode: queued
```

## Troubleshooting

### ADC reads 0V

- Your tank is actually empty, so it's reading zero. :)
- Check 24V is reaching the sensor's terminals
- Verify common ground between sensor, Shelly, and PSU negative
- Confirm signal wire is on ANALOG IN, not a digital input
- Test sensor independently by dunking in water and measuring with a multimeter

### Tank never reads 100%, even when overflowing

Your metres-per-volt is too low for your setup. Calibrate from the full-tank plateau (see [Calibration](#calibration)).

### Readings drift with weather

The vent tube in the sensor cable is exposed to moisture. Check the cable termination is dry and consider adding a Gore vent or desiccant breather to the junction box.

### Inflow/outflow counters increase without real water movement

Noise exceeds the deadband. Raise the `50` in the tracker (both places).

### Days remaining shows unavailable

It needs at least one midnight to pass (and some water use) before there's an average. It's only meaningful after about a week.

### Inflow/outflow show unknown after reloading template entities

The tracker sensors pick up again on the next level change; today's totals restart from 0.

### Sensor reads non-zero when tank is empty

The sensor sits in a stilling well a few cm above the tank floor. There's likely some water trapped below the sensor diaphragm. Pump out as much as possible and treat that residual reading as your zero offset (`v0` in the two-point fit above).

## Upgrading from v1

The v1 config had `utility_meter` daily meters on top of `sensor.tank_inflow_rate` / `sensor.tank_outflow_rate`. To upgrade:

1. Remove the old `utility_meter:` entries and the old `Tank Inflow Rate` / `Tank Outflow Rate` trigger sensors.
2. Replace your tank `sensor:` and `template:` config with the v2 package (keep your own calibration numbers).
3. Restart, then delete the old `sensor.tank_inflow_rate`, `sensor.tank_outflow_rate`, `sensor.tank_daily_inflow` and `sensor.tank_daily_outflow` entities (they'll show as unavailable/orphaned).
4. Update dashboards and automations to the new entity names.

## Changelog

- **v2 (Nov 2026)**
  - Inflow/outflow rebuilt around a reference-level deadband (50L): slow fills and drains are counted, and dropouts and restarts no longer create phantom water.
  - Daily totals now come directly from `sensor.tank_inflow_today` / `sensor.tank_outflow_today` (no utility meters).
  - New sensors: net change today, 7-day average daily use, days remaining.
  - Depth, volume and percentage go *unavailable* instead of 0 when the sensor drops out.
  - Volume uses the `volume_storage` device class (fixes a Home Assistant warning).
  - Calibration guide: calibrate from the full-tank plateau; Shelly ADC range note.
  - Ready-to-use package file; automations updated to current syntax with dropout protection; new irrigation interlock example.
- **v1 (May 2026)**: first release.

## Bill of Materials

| Item | Source |
|---|---|
| EARU EAMPT-136 0-10V pressure sensor | AliExpress, eBay |
| Shelly Uni | Shelly direct, Amazon, Bunnings (sometimes) |
| 24V DC PSU | Jaycar, Altronics, eBay |
| Stainless screws (for outdoor mounting) | Bunnings (M4-M6 304 or 316) |
| IP65 junction box | Bunnings, Jaycar |

## Acknowledgements

Big shoutout to **Lars Klint** for the inspiration and a great video that kicked this project off: [Monitoring water tank level with Shelly Uni & pressure sensor](https://www.youtube.com/watch?v=N90C9Xge8Z4). Worth a watch if you're getting into water tank monitoring.

- GitHub: [@lklint](https://github.com/lklint) (more Home Assistant goodies, like his [Shelly Wall Display dashboards](https://github.com/lklint/shelly-wall-display-x2i))
- YouTube: [@LarsKlintTech](https://www.youtube.com/@LarsKlintTech)

## Contributing

Pull requests welcome, especially for:
- Better noise rejection algorithms
- Tank geometry presets for common brands
- Lovelace card examples
- Integration with rainfall sensors for catchment efficiency tracking

# Rainwater Tank Level Monitor

Monitor a rainwater tank's water level using a hydrostatic pressure sensor, a Shelly Uni, and Home Assistant. Get real-time depth, volume, and percentage readings, plus daily inflow and outflow tracking.

![Status](https://img.shields.io/badge/status-working-brightgreen)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024%2B-blue)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

## Overview

This project reads water depth from a hydrostatic pressure sensor sitting at the bottom of a rainwater tank. The sensor outputs a 0-10V signal proportional to water column height, which a Shelly Uni reads via its analog input and exposes to Home Assistant over WiFi.

Home Assistant then converts the voltage to depth, volume, and percentage full, and tracks daily water inflow and outflow.

## Features

- Real-time water level monitoring (depth, volume, percentage)
- Daily inflow tracking (rain catchment)
- Daily outflow tracking (water consumption)
- Noise-filtered readings for stable values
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
5. Verify the ADC voltage reading appears on the Shelly's web interface

### 2. Add to Home Assistant

The Shelly Uni is auto-discovered by the official Shelly integration. Confirm under **Settings > Devices & Services > Shelly** that your device shows up and the ADC sensor is listed (typically `sensor.<your_shelly_name>_adc`).

### 3. Add tank sensors to Home Assistant

Edit your `configuration.yaml` and add the sections below. Replace `sensor.gg_shelly_uni_tank_adc` with your actual Shelly ADC entity ID, and adjust the volume multiplier for your tank's geometry.

```yaml
utility_meter:
  tank_daily_inflow:
    source: sensor.tank_inflow_rate
    cycle: daily
  tank_daily_outflow:
    source: sensor.tank_outflow_rate
    cycle: daily

sensor:
  - platform: filter
    name: "Tank ADC Filtered"
    entity_id: sensor.gg_shelly_uni_tank_adc
    filters:
      - filter: time_simple_moving_average
        window_size: "00:05"
        precision: 3
      - filter: lowpass
        time_constant: 30
        precision: 3

template:
  - sensor:
      - name: "Tank Water Depth"
        unique_id: tank_water_depth
        unit_of_measurement: "m"
        state_class: measurement
        device_class: distance
        state: >
          {% set v = states('sensor.tank_adc_filtered') | float(0) %}
          {{ (v * 0.3) | round(3) }}

      - name: "Tank Volume"
        unique_id: tank_volume
        unit_of_measurement: "L"
        state_class: measurement
        device_class: water
        state: >
          {% set depth = states('sensor.tank_water_depth') | float(0) %}
          {{ (depth * 4464) | round(0) }}

      - name: "Tank Percentage"
        unique_id: tank_percentage
        unit_of_measurement: "%"
        state_class: measurement
        icon: mdi:water-percent
        state: >
          {% set vol = states('sensor.tank_volume') | float(0) %}
          {{ ((vol / 10000) * 100) | round(1) }}

  - trigger:
      - platform: state
        entity_id: sensor.tank_volume
    sensor:
      - name: "Tank Inflow Rate"
        unique_id: tank_inflow_rate
        unit_of_measurement: "L"
        state_class: total_increasing
        device_class: water
        icon: mdi:water-plus
        state: >
          {% set old = trigger.from_state.state | float(0) %}
          {% set new = trigger.to_state.state | float(0) %}
          {% set prev = states('sensor.tank_inflow_rate') | float(0) %}
          {% set delta = new - old %}
          {{ (prev + delta) | round(0) if delta > 30 else prev }}

      - name: "Tank Outflow Rate"
        unique_id: tank_outflow_rate
        unit_of_measurement: "L"
        state_class: total_increasing
        device_class: water
        icon: mdi:water-minus
        state: >
          {% set old = trigger.from_state.state | float(0) %}
          {% set new = trigger.to_state.state | float(0) %}
          {% set prev = states('sensor.tank_outflow_rate') | float(0) %}
          {% set delta = old - new %}
          {{ (prev + delta) | round(0) if delta > 30 else prev }}
```

Run **Developer Tools > YAML > Check Configuration**, then restart Home Assistant.

## Calibration

### Voltage to depth

For a 0-10V sensor with a 0-3m range:
```
depth (m) = voltage * 0.3
```

For other sensor ranges, replace `0.3` with `range_in_metres / 10`. For a 0-5V sensor, replace with `range_in_metres / 5`.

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

Replace the `4464` value in the Tank Volume sensor template with your value.

### Verifying calibration

Once installed, drop a tape measure into the tank and compare the actual water depth against the `sensor.tank_water_depth` value. Adjust the multiplier or add an offset if there's a consistent error.

The pressure sensor sits a few centimetres above the true tank floor (inside the stilling well), so "empty" tank readings will correspond to roughly 0V because the sensor can't measure water below its own diaphragm.

## Sensors Created

| Entity | Description |
|---|---|
| `sensor.tank_adc_filtered` | Smoothed ADC voltage |
| `sensor.tank_water_depth` | Water depth in metres |
| `sensor.tank_volume` | Total volume in litres |
| `sensor.tank_percentage` | Tank fill % |
| `sensor.tank_inflow_rate` | Cumulative inflow |
| `sensor.tank_outflow_rate` | Cumulative outflow |
| `sensor.tank_daily_inflow` | Daily inflow (resets at midnight) |
| `sensor.tank_daily_outflow` | Daily outflow (resets at midnight) |

## Noise Filtering

Analog readings naturally fluctuate. Two layers of filtering keep things stable:

1. **ADC smoothing**: 5-minute moving average plus a lowpass filter with 30s time constant
2. **Deadband on inflow/outflow**: only volume changes greater than 30L are counted

The trade off is a slight lag (a few minutes) in detecting changes, which is fine for a rainwater tank where fill and drain events happen over many minutes.

If you see inflow or outflow accumulating without actual water movement, increase the deadband threshold from `30` to `50` or higher. If genuine small changes aren't being detected, lower it.

### Why a deadband, and what does it cost?

The deadband is a threshold below which volume changes are ignored. The current value is 30 litres.

Without a deadband, every tiny fluctuation in the ADC reading gets counted as either inflow or outflow. Even after smoothing, a sensor sitting in still water will jitter by a few litres up and down constantly. Over a day, this adds up to hundreds or even thousands of litres of phantom "usage" and "inflow", making the daily totals meaningless.

With a deadband, only meaningful changes are recorded. The cost is that small genuine events are missed:

- A 25L event (below threshold): not counted at all
- A 50L event (above threshold): fully counted, all 50L
- Many small events (e.g. 100 toilet flushes at 6L each): none counted, 600L "lost"

In practice, most water usage events are larger than 30L. A shower is 50-80L, garden watering is hundreds of litres, a load of washing is 50-100L. Toilet flushes are smaller but rare in isolation; they usually cluster with other usage. Rainfall events that meaningfully fill the tank are also well above 30L (a few millimetres of rain on a typical roof produces hundreds of litres).

So the deadband undercounts slightly but keeps the daily totals trustworthy. Without it, you'd get bigger numbers but they'd be mostly noise.

### Tuning the deadband

- **Too high** (e.g. 100L): you'll miss real usage and the daily totals will be lower than reality
- **Too low** (e.g. 5L): noise leaks through and the daily totals drift upward even when nothing's happening
- **Just right**: the sweet spot depends on how noisy your ADC is after filtering. Watch `sensor.tank_volume` for a day with no activity. If it bounces by 20L, set the deadband to 25-30L. If it bounces by 50L, set it higher.

### The proper fix

If you want to capture small events accurately, the right approach is to reduce the underlying noise rather than tighten the deadband. Options:

- Better cable shielding between sensor and Shelly
- Cleaner power supply (low-noise linear regulator instead of switching)
- Longer moving average window (e.g. 10 or 15 minutes instead of 5)
- A more sophisticated filter (Kalman, outlier rejection)

For most home setups, the current filter plus a 30L deadband is more than good enough.

## Example Dashboard

Add a card to your Home Assistant dashboard:

```yaml
type: entities
title: Rainwater Tank
entities:
  - entity: sensor.tank_percentage
  - entity: sensor.tank_volume
  - entity: sensor.tank_water_depth
  - entity: sensor.tank_daily_inflow
  - entity: sensor.tank_daily_outflow
```

For a visual gauge, use the Bar Card or Mushroom Cards from HACS.

## Automations

Example: low water alert

```yaml
- alias: "Tank Low Water Warning"
  trigger:
    - platform: numeric_state
      entity_id: sensor.tank_percentage
      below: 25
      for:
        minutes: 5
  action:
    - service: notify.mobile_app_your_phone
      data:
        title: "Tank Low"
        message: "Rainwater tank at {{ states('sensor.tank_percentage') }}%"
```

Example: tank full notification

```yaml
- alias: "Tank Full"
  trigger:
    - platform: numeric_state
      entity_id: sensor.tank_percentage
      above: 95
      for:
        minutes: 5
  action:
    - service: notify.mobile_app_your_phone
      data:
        title: "Tank Full"
        message: "Rainwater tank may be overflowing"
```

## Troubleshooting

### ADC reads 0V

- Your tank is actually empty, so it's reading zero. :)
- Check 24V is reaching the sensor's terminals
- Verify common ground between sensor, Shelly, and PSU negative
- Confirm signal wire is on ANALOG IN, not a digital input
- Test sensor independently by dunking in water and measuring with a multimeter

### Readings drift with weather

The vent tube in the sensor cable is exposed to moisture. Check the cable termination is dry and consider adding a Gore vent or desiccant breather to the junction box.

### Inflow/outflow counters increase without real water movement

ADC noise exceeds the deadband. Increase the threshold in the template sensors (currently `> 30`).

### Sensor reads non-zero when tank is empty

The sensor sits in a stilling well a few cm above the tank floor. There's likely some water trapped below the sensor diaphragm. Pump out as much as possible and treat that residual reading as your zero offset.

## Bill of Materials

| Item | Source |
|---|---|
| EARU EAMPT-136 0-10V pressure sensor | AliExpress, eBay |
| Shelly Uni | Shelly direct, Amazon, Bunnings (sometimes) |
| 24V DC PSU | Jaycar, Altronics, eBay |
| Stainless screws (for outdoor mounting) | Bunnings (M4-M6 304 or 316) |
| IP65 junction box | Bunnings, Jaycar |

## Acknowledgements

Big shoutout to [Lars Klint](https://www.youtube.com/watch?v=N90C9Xge8Z4) for the inspiration and a great video that kicked this project off. Worth a watch if you're getting into water tank monitoring.

## License

MIT

## Contributing

Pull requests welcome, especially for:
- Better noise rejection algorithms
- Tank geometry presets for common brands
- Lovelace card examples
- Integration with rainfall sensors for catchment efficiency tracking

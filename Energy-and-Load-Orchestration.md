# ⚡ Energy & Predictive Load Orchestration (Phase 7)

The **Energy & Predictive Load Orchestrator** integrates time-of-use (TOU) electrical tariff tracking, solar surplus utilization, battery/UPS storage state, and automated tiered load shedding into Home Assistant.

---

## 🏛️ Architectural Overview

```
+--------------------------------------------------------------------------+
|                  Otis AI Companion: Energy Orchestration                 |
+--------------------------------------------------------------------------+
                                     |
         +---------------------------+---------------------------+
         |                                                       |
         v                                                       v
+-----------------------------------+   +------------------------------------+
|     Energy Topology Discovery     |   |       Tiered Load Shedding         |
|-----------------------------------|   |------------------------------------|
| - Live power (Watts/kW) meters    |   | - Tier 1: Deferrable high-draw     |
| - Cumulative energy (kWh) sensors |   |   (EV chargers, pool pumps, water) |
| - Solar inverter generation       |   | - Tier 2: Comfort setbacks         |
| - Battery & UPS storage levels    |   |   (HVAC setback, AV amplifiers)    |
| - External tariff or default TOU  |   | - Atomic restore of prior states   |
+-----------------------------------+   +------------------------------------+
```

---

## 1. Electrical Tariff Awareness (TOU Curves)

Otis AI automatically detects whether you have utility tariff sensors configured in Home Assistant (e.g. `sensor.electricity_tariff`, `sensor.grid_rate_period`, `sensor.utility_meter_tariff`).

If external sensors are not present, Otis AI applies a default **Time-Of-Use (TOU) curve**:
* **Peak Window** (Weekdays 2:00 PM – 7:00 PM / 14:00–19:00): High electrical rates and grid strain.
* **Shoulder Windows** (Weekdays 7:00 AM – 2:00 PM & 7:00 PM – 10:00 PM): Moderate rates.
* **Off-Peak Windows** (Weekdays 10:00 PM – 7:00 AM, Weekends all day): Lowest rates.

### Querying Energy Telemetry

```yaml
action: otis_ai.get_energy_summary
response_variable: energy_summary
```

Returns:
* `tariff`: Current period (`peak`, `shoulder`, `off_peak`), `is_peak` boolean, and hours until change.
* `power_sensors`: All active power sensors with real-time Wattage.
* `solar_sensors`: Photovoltaic inverter generation sensors.
* `battery_sensors`: Home batteries and theater UPS units.
* `sheddable_loads`: List of classified deferrable high-draw appliances with estimated power draw.

---

## 2. Tiered Dynamic Load Shedding

During peak tariff windows or battery depletion events, Otis AI coordinates load shedding across two strict tiers:

### Tier 1: Deferrable High-Draw Appliances
* **Loads**: EV charging stations (e.g. Rivian Wall Charger), pool circulating pumps, booster pumps, water heaters, and hot tubs.
* **Impact**: Zero impact on immediate family comfort; high energy cost savings.
* **Execution**:

```yaml
action: otis_ai.load_shed
data:
  tier: 1
```

### Tier 2: Comfort & Secondary Loads
* **Loads**: Secondary multi-room amplifiers, subwoofers, and HVAC temperature setback (2°F–3°F).
* **Impact**: Minimal comfort trade-off during extreme grid demand or storm backup.
* **Execution**:

```yaml
action: otis_ai.load_shed
data:
  tier: 2
```

### Restoring Shed Loads

When the peak window ends or solar generation resumes, restore all appliances back to their prior operational states:

```yaml
action: otis_ai.restore_shed_loads
data:
  tier: 1
```

---

## 🎛️ Whole-Home Energy Studio

Otis AI automatically generates and provisions an **Energy Studio** dashboard view at `/command-center/energy` and `/otis-ai/energy`, providing:
* Real-time grid import vs. solar surplus gauges.
* Battery/UPS charge percentages with estimated runtime.
* Top consuming circuits and high-draw device badges.
* 1-click **"Engage Load Shedding"** and **"Restore Normal Operations"** controls.


# ⚡ Energy & Predictive Load Orchestration (Phase 7)

The **Energy & Predictive Load Orchestrator** integrates time-of-use (TOU) electrical tariff tracking, solar surplus utilization, battery/UPS storage state, and automated tiered load shedding into Home Assistant.

---

## 🏛️ Architectural Overview

<p align="center">
  <img alt="Predictive Energy & Load Orchestration Architecture" src="https://raw.githubusercontent.com/wiki/OtisPresley/otis-ai-companion/images/energy-orchestration-architecture.png" width="850" />
</p>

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

## 3. Context-Aware Energy Arbitrage & Battery Scheduling (v0.1.24)

Otis AI features a mathematical 24-hour simulation engine that projects solar generation curves, household load demand, and utility Time-Of-Use (TOU) tariffs to construct an optimal battery charge and discharge schedule.

### 🔋 4 Intelligent Arbitrage Strategies

| Mode | Objective | Charging Behavior | Discharging Behavior |
| :--- | :--- | :--- | :--- |
| **`auto`** *(Default)* | Balanced financial optimization & self-sufficiency | Charges from excess solar and off-peak grid | Discharges to cover residential loads during peak hours and evening |
| **`peak_arbitrage`** | Aggressive utility bill minimization | Charges during cheap off-peak ($0.12/kWh) and solar hours | Discharges aggressively during peak tariff windows ($0.38/kWh) to eliminate grid import |
| **`self_consumption`** | Maximizing 100% clean green energy independence | Absorbs all daytime rooftop solar surplus | Discharges smoothly throughout dusk and night until minimum reserve floor |
| **`backup_reserve`** | Storm resilience & outage insurance | Prioritizes rapid charging up to 100% capacity | Strictly halts routine cycling; preserves emergency reserve |

---

### 📐 24-Hour Horizon Mathematical Simulation

The arbitrage scheduler models the complete upcoming 24-hour day across hourly timesteps ($h = 0 \dots 23$):

1. **Solar Insolation Bell Curve**:
   $$\text{Solar}(h) = \max\left(0, \sin\left(\frac{\pi (h - 6)}{13}\right)\right) \times \text{Factor}$$
   Models sunrise at 06:00, peak solar zenith at 12:30, and dusk at 19:00, scaled to the user's expected daily yield (`daily_solar_kwh`).

2. **Empirical Household Load Profile**:
   Models real-world domestic consumption with baseline standby load, morning wake-up ramp (07:00–09:00), and evening cooking/entertainment peak (17:00–21:00).

3. **Cost & Shaving Projections**:
   Calculates unmanaged grid cost vs managed battery cost, outputting:
   * **Projected Daily Savings ($)**: Financial delta between baseline grid import and optimized dispatch.
   * **Peak Shaved Energy (kWh)**: Total energy shifted out of expensive peak utility windows.
   * **Hourly Ending SoC (%)**: Granular battery storage projections ensuring reserve floors (`min_reserve_soc_pct`) are never breached.

---

### 🛠️ Execution & Services

Optimize or recalculate the schedule on demand:

```yaml
action: otis_ai.optimize_battery_schedule
data:
  mode: "peak_arbitrage"
  battery_capacity_kwh: 13.5
  min_reserve_soc_pct: 20.0
  daily_solar_kwh: 28.5
  baseline_load_kw: 1.6
response_variable: result
```

Retrieve the currently active plan and tariff windows:

```yaml
action: otis_ai.get_energy_arbitrage_plan
response_variable: plan
```

---

### 🤖 Assist & Autonomous LLM Function Calling

Otis AI integrates battery arbitrage directly into natural language conversational Assist and local LLM tool calling:
* **Conversational Assist Queries**:
  - *"Optimize battery schedule for peak arbitrage"*
  - *"Set battery arbitrage to self consumption"*
  - *"What is my battery arbitrage plan?"*
  - *"How much energy did battery arbitrage save today?"*
* **Autonomous LLM Structured Tools**:
  - Exposed via `optimize_battery_schedule` and `get_energy_arbitrage_plan` in `DEFAULT_OTIS_TOOLS` for autonomous co-pilot reasoning during weather changes or peak demand warnings.

---

## 🎛️ Whole-Home Energy Studio

Otis AI automatically generates and provisions an **Energy Studio** dashboard view at `/command-center/energy` and `/otis-ai/energy`, providing:
* Real-time grid import vs. solar surplus gauges.
* Battery/UPS charge percentages with estimated runtime.
* Top consuming circuits and high-draw device badges.
* 1-click **"Engage Load Shedding"** and **"Restore Normal Operations"** controls.


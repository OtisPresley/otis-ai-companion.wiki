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

## 4. Smart EV Charging Orchestration & Dynamic Tariffs (v0.1.41)

Phase 7 enriches the energy orchestrator with dynamic wholesale spot pricing, contextual solar forecasting, and smart electric vehicle (EV) charging co-optimization.

### 🚗 Smart EV Charging Optimization
Otis AI automatically discovers connected EVSE equipment (e.g. Rivian Wall Charger, Tesla Wall Connector, Wallbox, Easee, ChargePoint) and vehicle telemetry (battery SoC, charge limits) across Home Assistant.

* **Solar Surplus Absorption**: Prioritizes charging during daytime solar surplus windows, absorbing excess photovoltaic generation directly into the vehicle battery to prevent grid export curtailment.
* **Off-Peak Tariff Synchronization**: Computes the exact energy (kWh) and duration required to meet the driver's morning departure target (e.g. 80% SoC by 07:00 AM) using lowest-cost off-peak grid hours.
* **Peak Window Pausing**: Automatically pauses EV charging during high-cost peak utility windows (e.g. 2:00 PM – 7:00 PM).
* **Cross-Battery Protection**: Coordinates with stationary home batteries to ensure the home battery does not discharge into the EV battery during off-peak hours.

### 📊 Dynamic Spot Pricing & Contextual Solar Forecasting
* **Dynamic Spot Rates**: Automatically ingests hourly spot pricing from Nordpool, Amber Electric, and Tibber sensors, including real-time detection of negative pricing events (where the grid pays you to consume power).
* **Provider Solar Forecasting**: Ingests detailed hourly prediction curves from Forecast.Solar and Solcast sensors with automatic fallback to astronomical insolation curves.

### 🛠️ New Services & Sensors

#### `otis_ai.schedule_ev_charging`
Generate an optimized 24-hour EV charging schedule:
```yaml
action: otis_ai.schedule_ev_charging
data:
  target_soc_pct: 80
  target_departure_time: "07:00"
  battery_capacity_kwh: 77.0
  max_charge_rate_kw: 9.6
  prefer_solar_surplus: true
response_variable: ev_plan
```

#### `otis_ai.execute_energy_arbitrage`
Dispatch active charging controls and battery modes to physical devices:
```yaml
action: otis_ai.execute_energy_arbitrage
data:
  apply_ev_schedule: true
  apply_battery_mode: true
  dry_run: false
```

#### `sensor.otis_energy_arbitrage`
Reports live telemetry including `current_action`, `mode`, `current_soc_pct`, `daily_solar_forecast_kwh`, `projected_savings_usd`, `projected_peak_shave_kwh`, and detailed `ev_charging` status.

---

## 🎛️ Whole-Home Energy Studio

Otis AI automatically generates and provisions an **Energy Studio** dashboard view at `/command-center/energy` and `/otis-ai/energy`, providing:
* Real-time grid import vs. solar surplus gauges.
* Battery/UPS charge percentages with estimated runtime.
* Top consuming circuits and high-draw device badges.
* 1-click **"Engage Load Shedding"** and **"Restore Normal Operations"** controls.


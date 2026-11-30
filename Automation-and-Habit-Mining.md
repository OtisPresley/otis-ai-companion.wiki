# 🔄 Automation Engine & Continuous Habit Mining (Phase 9)

Otis AI Companion replaces hardcoded scripts and trial-and-error automation writing with an autonomous **continuous habit mining** engine, **behavioral baseline modeling**, and a safety-gated **YAML repair** system.

---

## 🧠 Non-Blocking SQLite Habit Mining

Home Assistant's recorder stores every state change in SQLite (`home-assistant_v2.db`). In large smart homes, this database often exceeds 5–15 GB. Reading this database synchronously would freeze Home Assistant's event loop and trigger watchdog crashes.

Otis AI executes high-speed, read-only, index-assisted queries inside an asynchronous executor job (`hass.async_add_executor_job`):
* Queries complete in under **50 milliseconds**.
* Analyzes a rolling 14-day history with a 15-minute TTL caching layer.
* Extracts state transitions across controllable domains (`binary_sensor`, `light`, `switch`, `media_player`, `climate`, `lock`, `cover`, `fan`, `select`).

```yaml
action: otis_ai.mine_habits
data:
  days: 14
  min_occurrences: 3
response_variable: habits
```

---

## ⏱️ Temporal Sequence Clustering (`cluster_sequences_to_routines`)

Once state transitions are collected, the clustering algorithm identifies recurring multi-step user habits:

<p align="center">
  <img alt="Habit Mining and Synthesis Flow" src="https://raw.githubusercontent.com/wiki/OtisPresley/otis-ai-companion/images/habit-mining-pipeline.png" width="850" />
</p>

### Safety & Integrity Gates:
1. **Controllable Actuator Requirement**:
   To prevent frivolous automations, every proposed routine **must** include at least one controllable actuator (`light`, `switch`, `media_player`, `climate`, `cover`, `lock`, `fan`, `select`). Sequences consisting entirely of sensor state changes (e.g., motion sensor A followed by motion sensor B) are rejected.
2. **Opposite-Perimeter Rejection**:
   Sensors on opposing exterior perimeters (e.g., `backyard` motion followed by `frontdoor` lock) are rejected from automatic clustering to avoid false correlations caused by environmental noise (wind, wildlife, delivery trucks).
3. **Spatial Adjacency Verification**:
   The clustering algorithm cross-references the in-memory spatial graph to ensure trigger and action entities are either co-located in the same area or directly connected rooms.

---

## 🛡️ Habit Pattern Deviation Guards

The behavioral modeling engine continuously evaluates live house states against learned routines to identify anomalies before they become security or comfort issues:

### 1. Missed Bedtime Routine Guard
Between 11:00 PM and 5:00 AM, if common area lights remain energized or exterior perimeter doors are left unlocked while bedroom presence indicates residents are asleep:
* Flags a high-priority deviation alert in the Proactive Suggestions Feed.
* Provides a 1-click **"Secure Home for Bedtime"** remediation action.

### 2. Morning Natural Daylight & Shades Guard
In the morning (7:00 AM – 11:00 AM) after sunrise, if motorized window shades remain closed while bedrooms or living areas are occupied:
* Suggests opening daylight shades to reduce artificial lighting loads and harmonize with outdoor circadian rhythms.

```yaml
action: otis_ai.audit_habit_deviations
response_variable: deviations
```

---

## ☀️ Dynamic Circadian Lighting & Seasonal HVAC Curves

Calculates smooth mathematical curves tailored to your home's latitude and live solar elevation:

* **Morning (Dawn $\to$ 9 AM)**: Warm color temperature (2700K–3200K) at moderate brightness (40%–60%) for gentle waking.
* **Midday (10 AM $\to$ 4 PM)**: Cool white daylight (5000K–5700K) at full brightness (80%–100%) to enhance focus and energy.
* **Evening (5 PM $\to$ 9 PM)**: Warm relaxing ambiance (2400K–2700K) with blue light suppression.
* **Night (10 PM $\to$ Dawn)**: Ultra-warm amber nightlight (2000K–2200K) at low intensity (5%–15%).

```yaml
action: otis_ai.get_circadian_curves
response_variable: circadian_curves
```

---

## 🛠️ Scoped Multiline YAML Synthesis & Repair

When proposing upgrades or repairs for existing automations, `automation_manager.py` inspects configurations read-only and synthesizes clean, alias-free YAML blocks (`SafeNoAliasDumper`) ready to paste into **Settings → Automations & Scenes → Edit in YAML**:

### 1. Scoped Target Block Synthesis
Repaired automation blocks are scoped strictly to the target automation without altering unrelated automations or modifying `automations.yaml` on disk.

### 2. Multiline String Normalization
Home Assistant's YAML dumper frequently breaks long strings across indented lines:
```yaml
# Before: Broken multi-line wrapping
state: 'Loading
        ...'

# After: Repaired single string
state: 'Loading...'
```
Otis AI utilizes multiline regular expressions with whitespace collapsing to find and fix wrapped strings automatically.

### 3. Protected Structure Keywords
Lines defining Home Assistant core workflow syntax are strictly protected and never altered:
- `path:` (Blueprint paths)
- `action:` and `service:` (Service invocations)
- `trigger:` and `platform:` (Trigger definitions)
- `condition:` (Evaluation blocks)

### 4. Single-to-Queued Mode Upgrades
Automations with multiple triggers configured in default `mode: single` risk dropping execution if two events occur simultaneously (e.g. two motion sensors tripping within milliseconds). Otis AI identifies multi-trigger automations and upgrades them safely to `mode: queued` with `max: 10`.

---

## ⚡ 1-Click Execution via Proactive Suggestions

All discovered routines, entity typo fixes, and automation repairs appear as interactive cards in the **Proactive Suggestions Feed**:
* Each card shows the exact rationale, affected entities, and a one-click **Apply** button.
* When clicked, Home Assistant invokes `otis_ai.apply_suggestion` (restricted to integration-tracked suggestion IDs).
* For automation and script recommendations, Otis generates clean, alias-free YAML snippets ready to paste in **Settings → Automations & Scenes → Edit in YAML** without modifying raw user YAML files on disk.

---

## 🤖 Assist Co-Pilot Cohesive Multi-Item Orchestration

When Otis Assist Co-Pilot designs scripts to elevate Smart Home Maturity (such as a matrix audio router, multi-zone lighting coordinator, or perimeter lockdown flow):
* **Automatic Existing Automation Inspection**: The agent inspects `Existing Automations` and `Existing Scripts` read-only to identify existing rules that can trigger or call the new script.
* **Multi-YAML Bundling**: Proposes both the coordinator script and any caller/trigger automations together across discrete YAML blocks.
* **Ready-to-Import YAML Presentation**: When confirmed with "yes" or "apply", Otis presents clean, alias-free YAML blocks with direct instructions to paste in **Settings → Automations & Scenes → Edit in YAML**, never mutating raw user YAML files (`configuration.yaml`, `automations.yaml`, `scripts.yaml`, or `/config/blueprints/`).
* **Multi-Turn Conversational Memory**: The Co-Pilot maintains rolling conversation history across turns, keeping conversation threads strictly on task without topic drift or lost context.

---

## 🛟 Autonomous Disaster Recovery & Snapshot Inspection Wizard

When an essential script or automation is accidentally truncated, corrupted, or overwritten during manual editing, Otis Assist Co-Pilot helps administrators inspect local snapshots:

```
User: "I see the problem. Notify Router was overwritten! The majority of it is missing. Can you help me find the latest backup with the full script in it and restore just that one script?"
```

### 1. Local Snapshot Inspection
For administrator sessions, Otis inspects local YAML backup snapshots in `/config`:
* **Local Snapshot Discovery**: Scans local snapshots in `/config` (`scripts.yaml.bak*`, `scripts.yaml_*`, `scripts_backup*.yaml`, `automations.yaml.bak*`, `automations.yaml_*`, `automations_backup*.yaml`) via non-blocking executor I/O without touching Home Assistant Core `.storage` or `/backup` archives.
* **Line-Count & Integrity Verification**: Analyzes line counts and character footprints (e.g., verifying a 726-line full script in snapshot `scripts.yaml.bak` against a 23-line broken stub).
* **Prompt De-Poisoning**: When an item is flagged as overwritten or broken, Otis inspects local snapshots first and replaces corrupted stubs in the conversation prompt context with the verified complete candidate configuration, preventing local and cloud LLMs from regurgitating broken snippets.
* **Ready-to-Import Single-Item YAML**: Presents the verified YAML block so the administrator can paste it directly into **Settings → Automations & Scenes → Edit in YAML** without overwriting other active scripts or requiring a full system restore.

---

## 🎯 Command Center Card & Assist Co-Pilot Automation Parity

A core architectural principle of Otis AI is **complete parity between visual dashboard actions and conversational requests**:
* **Exact Same Vetted YAML Payloads**: Whether a user clicks **"Apply"** on a recommendation card (e.g., Cinema Mode Lighting, Security Multi-Mode Coordinator, Room Occupancy Lighting, Load Shedding, or Mined Habit Routines) or asks Assist Co-Pilot conversationally (*"apply suggestion 1"*, *"create cinema mode lighting automation"*), the exact same vetted Home Assistant YAML triggers, conditions, and actions are synthesized, formatted without YAML anchors (`SafeNoAliasDumper`), and presented as copyable YAML snippets for **Settings → Automations & Scenes → Edit in YAML**.
* **Conversational Discovery & Commands**:
  * *"What suggestions do you have?"* / *"List recommendations"*: Returns an interactive numbered catalog of active recommendations with their titles, descriptions, and IDs.
  * *"Apply suggestion 1"* / *"Apply recommendation cinema_lighting_shade_coordinator"*: Generates the vetted YAML or executes the tracked registry/service action.
  * *"Dismiss recommendation <id/number>"*: Safely hides the recommendation across both the card and Assist feed.
* **Administrator Safeguarding**:
  * Registry-, dashboard-, theme-, rule-, and snapshot-inspecting operations are strictly gated to Home Assistant administrators across services, WebSocket handlers, HTTP views, and Assist Co-Pilot fast-paths.
  * **Balanced / Strict Autonomy**: Assist Co-Pilot displays the complete YAML code block and requests explicit user confirmation (*"Say 'yes' or 'apply' to confirm"*) before modifying system automations.

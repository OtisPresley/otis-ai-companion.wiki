# 👁️ Multi-Modal Vision & Presence Intelligence (Phase 8)

The **Multi-Modal Vision & Presence Intelligence** subsystem combines multi-sensor room occupancy fusion, camera stream deduplication, and visual scene analysis via Gemini Vision into an autonomous perception pipeline.

---

## 🏛️ Perception Pipeline

<p align="center">
  <img alt="Vision & Multi-Sensor Presence Fusion Architecture" src="https://raw.githubusercontent.com/wiki/OtisPresley/otis-ai-companion/images/vision-presence-architecture.png" width="850" />
</p>

---

## 1. Advanced Multimodal Presence Fusion (Phase 8)

Traditional PIR motion sensors turn off when a resident sits still reading, working, or sleeping in bed, while false alarms trigger on robotic vacuums and pets. Otis AI permanently solves both issues by fusing four advanced spatial sensing pillars using Bayesian dynamic confidence weighting and cross-modal validation:

1. **BLE RSSI Trilateration & Beacon Proximity** (Weight: **0.20**):
   - Evaluates RF log-distance path loss propagation: $d = 10^{\frac{\text{RSSI}_0 - \text{RSSI}}{10 \cdot n}}$ (with indoor attenuation exponent $n \in [1.5, 4.5]$).
   - Calculates 2D/3D coordinates $(x, y)$ using multi-anchor linearized least-squares trilateration across ESP32 Bluetooth proxies, Bermuda BLE, or ESPresense nodes.
   - Maps BLE beacon identifiers directly to specific household personas/users (`attributed_user`).
2. **mmWave Micro-Motion & Static Target Sensing** (Weight: **0.35**):
   - Evaluates static target energy vs dynamic moving energy (LD2410, Aqara FP1/FP2, Everything Presence One, Screek).
   - Detects micro-motion presence (breathing, subtle chest displacement) to guarantee uninterrupted presence detection when residents are sitting completely still or asleep (`micro_presence` state).
3. **Thermal Infrared Heat-Signature Discrimination** (Weight: **0.25**):
   - Computes temperature delta against room ambient temperature: $\Delta T = T_{\text{target}} - T_{\text{ambient}}$.
   - Filters targets through human skin surface temperature gating ($29.5^\circ\text{C} - 38.5^\circ\text{C}$).
   - Discriminate and rejects domestic pets (lower fur exterior temperature and surface area) and cold objects / robot vacuums.
4. **Acoustic Footprinting** (Weight: **0.05**):
   - Tracks dynamic ambient noise floors ($L_{\text{floor}}$ in dBA) and activity decibel spikes ($\Delta L \ge 8.0 \text{ dB}$).
   - Incorporates voice activity detection and speech classification with confidence bonuses.
5. **Auxiliary Modalities**:
   - **PIR Infrared Motion Sensors** (Weight: **0.10**): Fast boundary entry/exit detection. Heavily discounted if thermal/mmWave confirm pet or vacuum movement.
   - **Media Playback State** (Weight: **0.05**): Active AV sessions affirm occupancy, automatically discounted if no biological confirmation is detected (abandoned TV rejection).

### Real-Time Presence Telemetry Entity

Otis AI publishes comprehensive presence telemetry directly to Home Assistant Core:
- **Entity**: `sensor.otis_fused_presence`
- **States**: `occupied`, `micro_presence`, `likely`, `vacant`
- **Attributes**:
  - `occupied_count`, `micro_presence_count`, `likely_count`, `vacant_count`
  - `occupied_areas`, `micro_presence_areas`, `likely_areas`
  - `rooms`: Complete breakdown per area including active modalities, probability percentage ($0-100\%$), target coordinates, and attributed user.

### Services:

#### Multimodal Presence Fusion
```yaml
action: otis_ai.fuse_presence
data:
  force_refresh: true  # Bypasses cache for instantaneous re-audit
response_variable: fused_presence
```

#### BLE Target Trilateration
```yaml
action: otis_ai.trilaterate_ble
data:
  beacon_id: "jamie_apple_watch"
  observations:
    - anchor_id: "esp32_proxy_north"
      rssi: -64.0
    - anchor_id: "esp32_proxy_east"
      rssi: -67.0
    - anchor_id: "esp32_proxy_west"
      rssi: -66.0
  ref_rssi: -59.0
  path_loss_exponent: 2.2
response_variable: coordinates
```

Returns:
```json
{
  "x": 3.12,
  "y": 4.05,
  "method": "least_squares_trilateration",
  "anchor_count": 3,
  "beacon_id": "jamie_apple_watch",
  "attributed_user": "Jamie"
}
```

---

## 2. Vendor-Agnostic Camera Stream Architecture & Strategy Selection

Modern IP cameras (e.g. Reolink, UniFi Protect, Amcrest, Tapo, Frigate) register multiple entity streams per physical device. Otis AI provides a 100% vendor-agnostic camera stream architecture configured directly in the Options Flow:

> [!NOTE]
> **📸 Screenshot Placeholder — Modern IP cameras (e.g. Reolink, UniFi Protect, Amcrest, Tapo, Frigate) register**  
> *Replace with an updated v0.4.0 screenshot of this view.*

### Camera Stream Strategies:
1. **Managed Proxy / Gateway Preferred (`managed_proxy`)**:
   - Optimal for installations with go2rtc, WebRTC gateway, UniFi Protect, or Frigate proxies.
   - Leverages lightweight proxy endpoints to conserve camera CPU and bandwidth, with automatic adaptive fallback to high-efficiency sub-streams if the proxy is busy or unavailable.
2. **High-Efficiency Sub-Stream (`high_efficiency`)**:
   - Strictly routes mobile dashboards and wall tablets to low-bandwidth sub-streams (`sub`, `fluent`, `low`).
3. **High-Definition Main Stream (`high_definition`)**:
   - Routes desktop workstations and 4K displays to primary high-resolution streams (`main`, `clear`, `hd`).

### Robot Vacuum Cleaner Map Camera Exclusion:
* Otis AI queries the Entity and Device Registries to associate camera entities with parent device domains.
* Cameras belonging to robot vacuum cleaners (`domain == "vacuum"`, e.g. Dreame, Roborock, Roomba live map feeds) are **automatically filtered out and excluded** from perimeter security logic and camera cards, preventing vacuum maps from being treated as security perimeter feeds.

### Canonical Camera Stream Scoring:
Within each physical camera device, streams are grouped by their canonical key (`get_canonical_camera_key`) and ranked:
* **Score 0 (Highest)**: Clear / Main / High HD streams.
* **Score 1**: Standard clean streams without suffixes.
* **Score 2–4**: Fluent / Sub / Balanced streams.
* **Score 5**: Static snapshot entities.

---

## 3. Local Multimodal LLM Vision & Perimeter Anomaly Detection (Phase 5 Step 1)

Otis AI integrates local, privacy-first multimodal vision reasoning via Ollama and OpenAI-compatible inference servers (`llama3.2-vision`, `llava`, `qwen2.5-vl`, `minicpm`). Camera snapshots are captured directly via Home Assistant Core and analyzed locally at the network edge with zero cloud dependency.

### Capabilities:
- **Zero-Cloud Local Inference**: Frames are encoded and dispatched to local vision models using Ollama native `/api/chat` or OpenAI-compatible `/v1/chat/completions`.
- **Perimeter Object Classification**: Detects and extracts `detected_objects` (`person`, `vehicle`, `package`, `animal`) and identifies spatial zones (`driveway`, `porch`, `front_door`, `backyard`, `gate`).
- **Anomaly Detection & Severity Ranking**: Identifies loitering, perimeter breaches, nighttime prowlers, unattended packages, or open perimeter gates with severity classifications (`normal`, `low`, `medium`, `high`, `critical`).
- **Actionable Remediation**: Proposes actionable mitigations (`turn_on_floodlights`, `notify_security`, `log_delivery`).
- **Perimeter Sentinel Telemetry**: Automatically updates `sensor.otis_perimeter_sentinel` and fires `otis_ai_perimeter_anomaly_detected` bus events on high/critical anomalies.
- **Fail-Safe Telemetry Fallback**: If local LLM vision inference is unavailable, the pipeline gracefully falls back to smart camera binary sensor inspection.

### Single Camera Snapshot Analysis:

```yaml
action: otis_ai.analyze_camera
data:
  camera_entity_id: "camera.driveway"
  prompt: "Examine driveway approach for unauthorized vehicles or loitering persons."
  model: "llama3.2-vision:latest"  # Optional, auto-detects installed vision model
response_variable: analysis_result
```

### Concurrent Perimeter Security Audit:

Audit all exterior cameras (or a specified subset) concurrently across the perimeter:

```yaml
action: otis_ai.audit_perimeter
data:
  camera_entities:
    - camera.driveway
    - camera.front_porch
    - camera.backyard_gate
response_variable: perimeter_audit
```

---

## 4. Multi-Camera Spatial Triangulation & Unified Intruder Track History (Phase 5 Step 2)

When visitors, delivery couriers, or unauthorized intruders traverse property perimeters, physical motion spans multiple camera viewpoints. Otis AI correlates sequential visual detections into a **continuous unified spatial track**:

### Triangulation & Kinematics Engine:
- **Spatial Topology Matching**: Matches visual detections across cameras using physical floorplan coordinates and spatial adjacency graphs (`SpatialGraphManager`).
- **Kinematic Vector Calculation**: Computes speed, distance, and 360° compass heading (N, NE, E, SE, S, SW, W, NW) using Cartesian-to-compass transformations.
- **Predictive Next-Zone Estimation**: Calculates angular directional vectors to predict which adjacent zone or exterior access point the target is moving towards before physical arrival.
- **Threat Level Escalation**: Dynamically ranks threat level (`normal`, `suspicious`, `intruder`, `critical`) based on temporal loitering and detection severity.
- **Real-Time Sensor Telemetry**: Publishes unified track telemetry to `sensor.otis_intruder_tracks` (`clear`, `monitoring`, `tracking`, `breach`).
- **Event Bus Notifications**: Dispatches `otis_ai_intruder_track_created` and `otis_ai_intruder_track_updated` events.

### Querying Unified Intruder Tracks:

```yaml
action: otis_ai.get_intruder_tracks
response_variable: tracks_data
```

Returns real-time track telemetry:
```json
{
  "active_tracks_count": 1,
  "active_tracks": [
    {
      "track_id": "trk_1730751015_driveway",
      "target_type": "person",
      "threat_level": "intruder",
      "current_camera": "camera.front_porch",
      "current_area": "front_porch",
      "predicted_next_area": "front_door",
      "cameras_involved": ["camera.driveway", "camera.front_porch"],
      "velocity": {
        "speed": 1.4,
        "heading_deg": 53.7,
        "heading_dir": "NE"
      },
      "summary": "Person tracked across 2 camera(s) (camera.driveway -> camera.front_porch). Heading NE (53.7°) at 1.4 u/s toward front_door."
    }
  ]
}
```

---

## 5. Gemini Vision Snapshot Analysis

Analyze visual security context using Google's Gemini Vision multimodal models directly from Home Assistant:

```yaml
action: otis_ai.analyze_camera
data:
  camera_entity_id: "camera.front_doorbell"
  prompt: "Is a delivery package or courier visible on the front porch?"
response_variable: analysis_result
```

### Contextual Perimeter Security Alerts

The discovery engine continuously audits exterior access points against darkness and house presence:
* Unattended open garage doors while residents are asleep or away.
* Gates left unlatched past sunset.
* Exterior locks unsecured after bedtime.

---

## 4. Real-Time Fused Presence & Room Elevation (v0.1.20)

Otis AI fuses multiple sensor domains (motion PIR, mmWave radars, media playback, device trackers, and person entities) into unified room-level occupancy states:

### Dynamic Presence Entities
* `binary_sensor.otis_presence_<room_slug>`: Real-time room occupancy state (`on`/`off`) with attributes:
  * `device_class`: `occupancy`
  * `probability`: Numeric probability ($0.0$ to $1.0$)
  * `confidence`: `high` / `moderate` / `low`
  * `status`: `occupied` / `vacant`
  * `active_sensors`: List of active sensors driving the fused state
  * `area_id`: Home Assistant Area identifier
* `binary_sensor.otis_active_occupancy`: Household-level presence sensor (`on` if any room is occupied).

### Dynamic Lovelace Elevation
When rooms are occupied, Otis AI automatically elevates the active room cards to the top of the `/command-center` dashboard in Modern Sections mode. Vacant rooms collapse gracefully (taking 0px vertical height), providing zero-clutter awareness of household activity.

---

## 6. Standalone People, Pets & Guests Identity Training (`v0.2.0`)

Otis AI Companion `v0.2.0` provides a complete, standalone visual identity training and multi-domain recommendation pipeline on the **Vision & Presence** tab:

* **Live Camera Streams & Frigate/NVR Snapshot Previews**:
  * Every `📍 Who is in the <Room>? Verify Identity for Training` card embeds the room's live camera stream alongside up to 4 Frigate/NVR detection snapshots (`image.<room>_person`, `image.<room>_dog`, `image.<room>_cat`, `camera.<room>_snapshots_*`) so you can visually verify who or what triggered room occupancy before clicking a training button.
* **Comprehensive Identity Feedback Buttons**:
  * Tag any registered resident (`👤 <Resident>`), guest (`🎟️ <Guest>`), or household pet (`🐾 <Pet>`), or record negative/anomaly feedback via **`🕵️ Unknown Person`**, **`🦊 Unknown Animal`**, or **`🚫 Not Person/Pet`**.
* **Multi-Domain Recommendations Independent of Audio Follow-Me**:
  * Identity profiles work independently of `person.*` entities and Audio Follow-Me, powering proactive recommendations across Security, Climate, Lighting, and Vision:
    1. **Pet-Immune Presence & Security Guard (`identity_pet_immunity_guard_*`)**: Suppresses false-positive occupancy triggers when only a pet is detected in a room.
    2. **Personalized Resident Comfort (`identity_resident_comfort_*`)**: Pre-conditions room lighting and climate when a trained resident enters their primary room.
    3. **Guest Hospitality Lighting (`identity_guest_hospitality_*`)**: Automates welcoming pathway and guest suite lighting when a guest profile is active.
    4. **Vision False-Positive Filter & Unfamiliar Person Watchdog (`identity_feedback_filter_*`, `identity_unknown_person_watchdog_*`)**: Tunes camera/occupancy sensitivity after false-positive feedback and alerts on unfamiliar person detections.


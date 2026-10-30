# 👁️ Multi-Modal Vision & Presence Intelligence (Phase 8)

The **Multi-Modal Vision & Presence Intelligence** subsystem combines multi-sensor room occupancy fusion, camera stream deduplication, and visual scene analysis via Gemini Vision into an autonomous perception pipeline.

---

## 🏛️ Perception Pipeline

```
+--------------------------------------------------------------------------+
|                  Otis AI Companion: Vision & Presence                    |
+--------------------------------------------------------------------------+
                                     |
         +---------------------------+---------------------------+
         |                                                       |
         v                                                       v
+-----------------------------------+   +------------------------------------+
|    Multi-Sensor Occupancy Fusion  |   |    Vision & Camera Intelligence    |
|-----------------------------------|   |------------------------------------|
| - mmWave micro-radar (weight 0.40)|   | - RTSP Stream Deduplication        |
| - PIR motion sensors (weight 0.25)|   |   (clear vs fluent vs sub)         |
| - Active media playback (0.20)    |   | - Live snapshot capture            |
| - Micro-BLE beacon RSSI (0.15)    |   | - Gemini Vision scene analysis     |
| - Unified room probability (0-1.0)|   | - Perimeter security alerts        |
+-----------------------------------+   +------------------------------------+
```

---

## 1. Multi-Sensor Occupancy Fusion

Traditional PIR motion sensors turn off when a resident sits still reading, working, or watching a movie. Otis AI solves this by fusing four distinct sensor modalities into a continuous room occupancy probability score ($P \in [0.0, 1.0]$):

1. **mmWave Micro-Radar Sensors** (Weight: **0.40**): Detects micro-movements including breathing, heart rate, and subtle posture shifts.
2. **PIR Infrared Motion Sensors** (Weight: **0.25**): Detects macro-movements when entering, exiting, or walking through rooms.
3. **Media Playback State** (Weight: **0.20**): Active playback on TVs, soundbars, or matrix amplifiers keeps room occupancy affirmed even without motion.
4. **Micro-BLE Beacon RSSI Tracking** (Weight: **0.15**): Phone or smartwatch Bluetooth beacon proximity confirms specific resident presence.

### Querying Fused Presence States

```yaml
action: otis_ai.get_presence_states
response_variable: room_presence
```

Returns room-by-room breakdown:
```json
{
  "living_room": {
    "is_occupied": true,
    "probability": 0.85,
    "active_sources": ["mmwave_radar", "media_player.apple_tv"],
    "last_seen_seconds": 12
  }
}
```

---

## 2. Camera Stream Deduplication & Stream Scoring

Modern IP cameras (e.g. Reolink, UniFi Protect, Amcrest) register multiple entity streams per physical device (e.g. `camera.driveway_clear`, `camera.driveway_fluent`, `camera.driveway_sub`, `camera.driveway_snapshot`).

Otis AI groups streams by their canonical camera key (`get_canonical_camera_key`) and scores them automatically (`stream_priority`):
* **Score 0 (Highest)**: Clear / Main / High HD streams (optimal for high-resolution visual analysis and tablet dashboard viewing).
* **Score 1**: Standard clean streams without suffixes.
* **Score 2–4**: Fluent / Sub / Balanced streams (fallback if bandwidth is constrained).
* **Score 5**: Snapshot entities.

---

## 3. Gemini Vision Snapshot Analysis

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


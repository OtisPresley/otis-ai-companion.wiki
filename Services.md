# 🏷️ Services Reference Guide

This page is the definitive technical reference for all **55 services** registered by **Otis AI Companion** in Home Assistant (`services.yaml`).

---

## 📋 Service Summary

### AI Co-Pilot & Suggestion Engine
| Service Name | Description | Response Data |
| :--- | :--- | :--- |
| `otis_ai.chat` | Query the conversational co-pilot with spatial context and LLM failover. | Response text, session ID. |
| `otis_ai.get_capability_map` | Retrieve capability map, maturity score, and proactive suggestions. | Capability dictionary. |
| `otis_ai.get_suggestions` | Retrieve currently pending proactive recommendations. | Array of suggestion items. |
| `otis_ai.apply_suggestion` | Execute recommendation (YAML automation, script, or cleanup). | Execution status. |

### Spatial Topology & Floor Plan Studio
| Service Name | Description | Response Data |
| :--- | :--- | :--- |
| `otis_ai.get_spatial_map` | Retrieve spatial adjacency topology graph of all rooms. | Graph nodes, edges, transitions. |
| `otis_ai.update_spatial_map` | Connect or disconnect two physical rooms in spatial topology. | Updated edge state. |
| `otis_ai.generate_floorplan` | Synthesize interactive vector SVG floor plan. | SVG path, card YAML. |
| `otis_ai.update_floorplan_layout` | Update room bounds, dimensions, and device pin coordinates. | Layout update status. |
| `otis_ai.pin_floorplan_entity` | Pin or reposition entity badge on floor plan by room area or explicit coordinates. | Pin placement status, coordinates. |
| `otis_ai.unpin_floorplan_entity` | Remove entity badge pin from interactive floor plan. | Pin removal status. |

### Dynamic Themes & Dashboard Studio
| Service Name | Description | Response Data |
| :--- | :--- | :--- |
| `otis_ai.generate_theme` | Synthesize and write custom CSS theme into `/config/themes/`. | Theme key, preview colors, CSS. |
| `otis_ai.apply_theme` | Live activate a Home Assistant theme globally or per-profile. | Success status. |
| `otis_ai.list_themes` | List all discovered Otis custom themes with color swatches. | Array of theme profiles. |
| `otis_ai.delete_theme` | Remove custom theme file from `/config/themes/` and reload. | Success status. |
| `otis_ai.create_command_center` | Generate or refresh the non-admin User Command Center dashboard. | Dashboard URL, creation status. |
| `otis_ai.sync_dashboards` | Resynchronize Studios and Room views with live entity registries. | Dashboard sync status. |
| `otis_ai.regenerate_dashboards` | Cleanly rebuild Command Center, all Studios, and Room subviews. | Dashboard regeneration status. |

### Otis Sentinel Watchdog & Self-Healing
| Service Name | Description | Response Data |
| :--- | :--- | :--- |
| `otis_ai.run_sentinel_watchdog` | Run comprehensive system anomaly watchdog audit. | Detected anomalies list. |
| `otis_ai.remediate_anomaly` | Execute 1-click self-healing remediation for detected anomaly. | Remediation status. |
| `otis_ai.get_sentinel_telemetry` | Retrieve live Sentinel anomaly monitoring and remediation history. | Telemetry and health metrics. |
| `otis_ai.ignore_sentinel_alert` | Mute a specific Sentinel alert or category (e.g., battery). | Mutation status. |

### Dynamic Macro Orchestrator
| Service Name | Description | Response Data |
| :--- | :--- | :--- |
| `otis_ai.execute_macro` | Execute multi-step atomic macro with prior state snapshotting. | Execution report, snapshot ID. |
| `otis_ai.rollback_macro` | Roll back most recent macro and restore prior entity states. | Rollback report. |
| `otis_ai.cancel_preconditioning` | Cancel active spatial migration pre-conditioning and roll back states immediately. | Rollback report. |
| `otis_ai.list_macros` | List built-in macro templates and recent execution history. | Macro catalogue and history. |

### Voice Feedback, Audio Routing & Assist Pipeline
| Service Name | Description | Response Data |
| :--- | :--- | :--- |
| `otis_ai.audio_handoff` | Transfer or mirror playing audio between rooms across matrix amplifiers. | Audio routing status. |
| `otis_ai.media_follow_me` | Dynamically follow user audio into newly occupied rooms. | Follow-me status. |
| `otis_ai.release_idle_sources` | Power down idle multi-zone amplifier channels and streamers. | Released zones count. |
| `otis_ai.notify_voice` | Broadcast targeted presence-aware TTS announcement via `notify_router` with audio ducking and whisper mode. | Delivery status. |
| `otis_ai.duck_media` | Temporarily attenuate or pause active media playback in targeted/adjacent rooms for voice clarity. | Ducking session report. |
| `otis_ai.restore_media` | Restore previously ducked or paused media players back to original volume. | Restoration report. |
| `otis_ai.get_voice_assist_status` | Inspect Home Assistant Assist pipelines, voice satellites, wake words, and quiet hours. | Assist pipeline status. |

### Energy & Predictive Load Orchestrator
| Service Name | Description | Response Data |
| :--- | :--- | :--- |
| `otis_ai.get_energy_summary` | Discover power meters, solar surplus, batteries, and TOU tariff period. | Energy topology and telemetry. |
| `otis_ai.load_shed` | Shed Tier 1 (EV, pool) or Tier 2 (climate, AV) electrical loads. | Shedding execution report. |
| `otis_ai.restore_shed_loads` | Restore previously shed appliances and HVAC setpoints. | Restoration report. |

### Multi-Modal Vision & Presence Intelligence
| Service Name | Description | Response Data |
| :--- | :--- | :--- |
| `otis_ai.get_presence_states` | Return fused occupancy probabilities (mmWave + PIR + media + BLE). | Room occupancy probabilities. |
| `otis_ai.analyze_camera` | Capture camera snapshot and analyze visual scene via Local LLM / Ollama or Gemini Vision. | Visual analysis, detected objects, anomaly report. |
| `otis_ai.audit_perimeter` | Run concurrent snapshot anomaly scans across all perimeter cameras. | Multi-camera perimeter scan report. |
| `otis_ai.evaluate_contextual_alerts` | Audit perimeter security context and suspicious occupancy anomalies. | Perimeter alert feed. |

### Self-Supervised Habit Learning & Behavioral Modeling
| Service Name | Description | Response Data |
| :--- | :--- | :--- |
| `otis_ai.mine_habits` | Mine SQLite recorder transitions for recurring routine proposals. | Mined habit routine proposals. |
| `otis_ai.get_circadian_curves` | Compute dynamic solar circadian lighting and seasonal climate curves. | Circadian curves per room. |
| `otis_ai.audit_habit_deviations` | Audit home state against behavioral baselines (e.g. Missed bedtime). | Detected habit deviations. |

### Autonomous Home Commissioning & Multi-Node Federation
| Service Name | Description | Response Data |
| :--- | :--- | :--- |
| `otis_ai.audit_unassigned_entities` | Audit unassigned entities and infer room mappings with confidence scores. | Suggested room mappings. |
| `otis_ai.auto_commission_entities` | 1-click batch assign eligible unassigned entities into their rooms. | Commissioning execution report. |
| `otis_ai.register_federated_node` | Register remote Home Assistant edge node with host, port, and token. | Node registry entry. |
| `otis_ai.remove_federated_node` | Unregister a remote federated node. | Removal status. |
| `otis_ai.sync_federated_nodes` | Synchronize state machines from all registered satellite nodes. | Synchronized node status. |
| `otis_ai.call_remote_service` | Execute a Home Assistant service call on a satellite edge node. | Remote execution status. |
| `otis_ai.forward_remote_command` | Transparently route a service execution to a remote federated entity or namespaced entity ID. | Remote execution status. |
| `otis_ai.broadcast_cluster_message` | Broadcast an alert or persistent notification across all active online federated edge nodes. | Broadcast summary. |
| `otis_ai.get_federation_status` | Retrieve connectivity, latency, entity counts, health score, and version across nodes. | Federation topology status. |

### User Behavioral Rules & Persona Management
| Service Name | Description | Response Data |
| :--- | :--- | :--- |
| `otis_ai.get_user_rules` | Retrieve persisted user behavioral rules, persona guidelines, and onboarding preferences. | Dictionary of user behavioral rules. |
| `otis_ai.set_user_rules` | Save or update persona profile, autonomy policies, quiet hours, and household instructions. | Persisted rules dictionary. |
| `otis_ai.update_person_profile` | Register or update a person or pet profile for presence tracking and recognition training. | Profile update report. |
| `otis_ai.remove_person_profile` | Remove a person or pet profile from identity recognition and tracking. | Removal report. |
| `otis_ai.dismiss_recommendation` | Mute a proactive recommendation so it stays hidden across sessions and reboots. | Dismissal status. |
| `otis_ai.restore_recommendation` | Unhide and restore a previously dismissed recommendation to the active feed. | Restoration status. |
| `otis_ai.reset_dismissed_recommendations` | Reset all dismissed recommendations, restoring them to the Proactive Feed. | Reset report. |

### Local Edge LLM & Telemetry Benchmarking
| Service Name | Description | Response Data |
| :--- | :--- | :--- |
| `otis_ai.test_local_llm` | Test local Ollama or OpenAI-compatible server connectivity, model readiness, and roundtrip ping. | Server status, latency (ms), discovered models. |
| `otis_ai.benchmark_local_llm` | Benchmark local LLM inference throughput (tokens/sec), generation latency, and output tokens. | Throughput (t/s), generation duration, token metrics. |
| `otis_ai.pull_local_llm_model` | Pull and download an LLM model onto the local Ollama instance and set active. | Pull status, active model confirmation. |
| `otis_ai.manage_local_llm_addon` | Query local Ollama endpoint status, host hardware suitability, and model management (`status`, `suitability`, `pull_model`, `set_model`, `delete_model`). | Endpoint operational status, hardware metrics, running models, and Add-on Store deep links. |
| `otis_ai.execute_tool_plan` | Autonomous multi-step function calling execution using local Ollama or vLLM models with tool schema validation and fallback parsing. | Plan execution status, executed tool calls, LLM reasoning trace. |
| `otis_ai.index_document` | Ingest user manuals, setup guides, and markdown notes into the persistent local RAG vector store with automatic semantic chunking. | Document ID, chunk count, category. |
| `otis_ai.query_knowledge_base` | Hybrid semantic vector and lexical keyword search across indexed smart home documentation and event logs. | Ranked knowledge snippets, relevance scores, metadata. |

### Unified Notification Broker (`v0.5.0`)
| Service Name | Description | Response Data |
| :--- | :--- | :--- |
| `otis_ai.notify` | Unified notification broker supporting persistent notifications and mobile push targets with canonical `async_sign_path` image/SVG attachments. | Delivery status per target. |
| `otis_ai.index_entity_history` | Ingest recent state transitions, sentinel anomaly logs, or hardware logs for an entity into searchable RAG context. | Indexing confirmation, chunk count. |
| `otis_ai.clear_knowledge_base` | Prune or wipe knowledge store entries by category, document ID, or full reset. | Deletion count, remaining chunks and documents. |
| `otis_ai.audit_perimeter` | Run concurrent anomaly scans across all perimeter cameras using local multimodal vision. | Scanned camera count, anomaly list, security status. |
| `otis_ai.get_intruder_tracks` | Retrieve active multi-camera intruder tracking state, trajectory waypoints, velocity, and bearing. | Track count, intruder tracks with trajectory details. |
| `otis_ai.sync_entity_telemetry` | Scan live Home Assistant states, device attributes, and area assignments to index fresh entity telemetry into the local vector store for real-time semantic retrieval. | Indexed count, entity IDs, total chunks. |
| `otis_ai.index_device_manual` | Ingest hardware manuals with manufacturer, model, and domain taxonomy tags into the RAG vector store. | Document ID, title, chunk count. |
| `otis_ai.toggle_audio_follow` | Enable, disable, or toggle autonomous spatial audio migration as users move between rooms. | Success status, active audio_follow_enabled state. |
| `otis_ai.announce_visual_alert` | Synthesize and announce proactive conversational voice notification on visual alerts with spatial audio ducking. | Dispatched status, conversational message, target area. |

---

## 1. Service: `otis_ai.chat`

Direct conversation interface with Otis AI, featuring active spatial topology context injection and LLM failover.

### Parameters:
* `text` *(string, required)*: The user sentence or query to evaluate.
* `conversation_id` *(string, optional)*: Session identifier for multi-turn conversational memory.

### YAML Example:
```yaml
action: otis_ai.chat
data:
  text: "What rooms are currently occupied, and are any exterior doors unlocked?"
  conversation_id: "living_room_tablet_session"
```

---

## 2. Service: `otis_ai.get_capability_map`

Generates a complete snapshot of your Home Assistant system: active areas, controllable actuator counts, orphan entities, Smart Home Maturity Score, and proactive recommendations.

### Parameters:
* `force_refresh` *(boolean, optional)*: Bypass the short-lived server cache and re-scan registries (default `false`).
* `include_suggestions` *(boolean, optional)*: Set to `false` for lightweight Studio/Room card loads that skip Sentinel scans, Habit Mining, and HA News (default `true`).

### YAML Example:
```yaml
action: otis_ai.get_capability_map
response_variable: capabilities
```

---

## 3. Service: `otis_ai.get_suggestions`

Queries the proactive intelligence engine for pending recommendations across hygiene, lighting, media, security, habit routines, and autonomous commissioning.

### Parameters:
* `category` *(string, optional)*: Filter by category (`lighting`, `media`, `security`, `energy`, `cleanup`, `habits`, `all`).

### YAML Example:
```yaml
action: otis_ai.get_suggestions
data:
  category: "habits"
response_variable: habit_suggestions
```

---

## 4. Service: `otis_ai.apply_suggestion`

Executes a recommendation by ID. Depending on the suggestion type, this writes a new native automation or script to YAML, patches an existing automation, or cleans up orphaned entity registry records.

### Parameters:
* `suggestion_id` *(string, required)*: The unique ID of the suggestion to apply.

### YAML Example:
```yaml
action: otis_ai.apply_suggestion
data:
  suggestion_id: "habit_routine_binary_sensor_bedroom_motion_1730000000"
```

---

## 5. Service: `otis_ai.get_spatial_map`

Returns the full in-memory topological adjacency graph of your home, including areas, connected neighbors, connection types (`door`, `open`, `hallway`, `stairs`), and path distances.

### YAML Example:
```yaml
action: otis_ai.get_spatial_map
response_variable: spatial_graph
```

---

## 6. Service: `otis_ai.update_spatial_map`

Connects or disconnects two physical rooms in the spatial adjacency topology.

### Parameters:
* `area_1` *(string, required)*: Area ID or name of the first room.
* `area_2` *(string, required)*: Area ID or name of the second room.
* `connection_type` *(string, optional)*: Type of transition (`open`, `door`, `hallway`, `stairs`). Default: `open`.
* `action` *(string, optional)*: Operation to perform (`connect`, `disconnect`). Default: `connect`.

### YAML Example:
```yaml
action: otis_ai.update_spatial_map
data:
  area_1: "kitchen"
  area_2: "patio"
  connection_type: "door"
  action: "connect"
```

---

## 7. Service: `otis_ai.generate_floorplan`

Generates a vector SVG architectural floor plan and matching Lovelace `picture-elements` card YAML.

### Parameters:
* `theme` *(string, optional)*: Visual theme preset (`ha_native`, `cyberpunk`, `midnight`, `emerald`, `sunset`, `light_frost`). Default: `ha_native`.
* `regenerate` *(boolean, optional)*: Force complete recalculation of layout coordinates. Default: `false`.

### YAML Example:
```yaml
action: otis_ai.generate_floorplan
data:
  theme: "ha_native"
  regenerate: true
```

---

## 8. Service: `otis_ai.update_floorplan_layout`

Interactive canvas layout updater: saves room footprint dimensions, boundary coordinates, and device marker pin locations directly from the visual Lovelace editor canvas.

### Parameters:
* `updates` *(list, required)*: Array of layout updates specifying area ID, x, y, width, height, or pin coordinates.

### YAML Example:
```yaml
action: otis_ai.update_floorplan_layout
data:
  updates:
    - area_id: "office"
      x: 120
      y: 200
      width: 280
      height: 220
```

---

## 9. Service: `otis_ai.pin_floorplan_entity`

Pins or repositions an entity badge on the architectural SVG floor plan by room area name/ID or explicit (X, Y) canvas coordinates. If only `area_id` is supplied, Otis automatically calculates room bounding box coordinates and places the pin in the geometric center of the room with an anti-stacking offset.

### Parameters:
* `entity_id` *(string, required)*: The Home Assistant entity ID to pin (e.g., `light.patio_lights`, `switch.fan`).
* `area_id` *(string, optional)*: Area identifier or friendly name where the pin should be placed.
* `x` *(integer, optional)*: Explicit X coordinate on the SVG canvas (0 to 1300).
* `y` *(integer, optional)*: Explicit Y coordinate on the SVG canvas.

### YAML Example:
```yaml
action: otis_ai.pin_floorplan_entity
data:
  entity_id: "light.patio_lights"
  area_id: "backyard"
```

---

## 10. Service: `otis_ai.unpin_floorplan_entity`

Removes an entity badge pin from the interactive floor plan SVG and persistent layout metadata.

### Parameters:
* `entity_id` *(string, required)*: The Home Assistant entity ID to unpin (e.g., `light.patio_lights`).

### YAML Example:
```yaml
action: otis_ai.unpin_floorplan_entity
data:
  entity_id: "light.patio_lights"
```

---

## 11. Service: `otis_ai.generate_theme`

Synthesizes a complete Home Assistant theme file from natural language styling prompts or preset templates.

### Parameters:
* `prompt` *(string, optional)*: Styling description (e.g. "Nordic forest with pine green accents and mist gray background").
* `preset` *(string, optional)*: Preset theme key (`cyberpunk`, `midnight`, `emerald`, `sunset`, `light_frost`).
* `theme_name` *(string, optional)*: Custom name for the generated theme YAML.

### YAML Example:
```yaml
action: otis_ai.generate_theme
data:
  prompt: "Deep space obsidian with neon cyan glow and high contrast inputs"
  theme_name: "deep_space_cyan"
```

---

## 12. Service: `otis_ai.apply_theme`

Activates a theme dynamically in Home Assistant without restarting Core.

### Parameters:
* `theme_name` *(string, required)*: Name of the theme to apply.
* `user_id` *(string, optional)*: Optional Home Assistant user ID to apply theme per-user.

### YAML Example:
```yaml
action: otis_ai.apply_theme
data:
  theme_name: "deep_space_cyan"
```

---

## 13. Service: `otis_ai.list_themes`

Returns a list of all installed Otis themes, including preview swatches, primary/accent colors, and dark mode status.

### YAML Example:
```yaml
action: otis_ai.list_themes
response_variable: themes
```

---

## 14. Service: `otis_ai.delete_theme`

Deletes a custom Otis theme file from `/config/themes/` and reloads Home Assistant frontend themes.

### Parameters:
* `theme_name` *(string, required)*: Theme name to delete.

### YAML Example:
```yaml
action: otis_ai.delete_theme
data:
  theme_name: "deep_space_cyan"
```

---

## 15. Service: `otis_ai.run_sentinel_watchdog`

Executes a full diagnostic audit across HVAC compressors, battery sensors, security perimeter locks, unresponsive BLE proxies, stuck runaway switches/fans, and Zigbee/Z-Wave mesh routing health.

### Parameters:
* `auto_remediate` *(boolean, optional)*: Automatically execute self-healing remediations on safe detected anomalies (e.g. Turn off runaway lights/fans, reload failed integrations, restart BLE proxies, ping dead mesh nodes). Default: `false`.

### YAML Example:
```yaml
action: otis_ai.run_sentinel_watchdog
data:
  auto_remediate: true
response_variable: watchdog_report
```

---

## 16. Service: `otis_ai.remediate_anomaly`

Executes 1-click self-healing remediation for an anomaly flagged by Otis Sentinel (e.g. Auto-securing an unlocked perimeter lock, reloading a failed integration config entry, restarting an unresponsive BLE proxy, turning off runaway lights/fans, or pinging dead mesh nodes).

### Parameters:
* `anomaly_id` *(string, required)*: Unique anomaly identifier.
* `action` *(string, optional)*: Explicit remediation action override (`secure_perimeter_entity`, `adjust_climate_target`, `reload_config_entry`, `turn_off_stuck_actuator`, `restart_ble_proxy`, `heal_mesh_node`, `notify_battery_replacement`, `dismiss`).

### YAML Example:
```yaml
action: otis_ai.remediate_anomaly
data:
  anomaly_id: "sentinel_lock_unsecured_lock_front_door"
```

---

## 17. Service: `otis_ai.get_sentinel_telemetry`

Retrieves health score, active anomalies count, and recent self-healing remediation history.

### YAML Example:
```yaml
action: otis_ai.get_sentinel_telemetry
response_variable: sentinel_telemetry
```

---

## 18. Service: `otis_ai.ignore_sentinel_alert`

Mutes a specific Sentinel alert or category (e.g., `battery`, `offline_node`) so it is hidden from the Proactive Feed. Persisted in `.storage/otis_ai_sentinel_prefs`.

### Parameters:
* `anomaly_id` *(string, optional)*: Specific anomaly ID to mute.
* `category` *(string, optional)*: Category to mute (`battery`, `offline_node`).
* `all_in_category` *(boolean, optional)*: When true, mutes all current and future alerts in that category.

### YAML Example:
```yaml
action: otis_ai.ignore_sentinel_alert
data:
  category: "battery"
  all_in_category: true
```

---

## 19. Service: `otis_ai.create_command_center`

Provisions or refreshes the non-admin **User Command Center Dashboard** (`/command-center`). Generates Studios and Room subviews with `require_admin: false` for family and standard user roles.

### YAML Example:
```yaml
action: otis_ai.create_command_center
```

---

## 20. Service: `otis_ai.sync_dashboards`

Synchronizes Studios (Floor Plan, Media, Security, Climate & Pool, Energy) and Room views across `/command-center` and `/otis-ai` with current Home Assistant entity registries, preserving custom user cards and subviews.

### Parameters:
* `force` / `regenerate` *(boolean, optional)*: Cleanly regenerate all studio and room views to reflect active layout styles without inheriting stale view structures. Default: `false`.
* `force_overwrite` *(boolean, optional)*: Legacy alias for `force`. Default: `false`.

### YAML Example:
```yaml
action: otis_ai.sync_dashboards
data:
  force: true
```

---

## 21. Service: `otis_ai.regenerate_dashboards`

Cleanly rebuilds the Home Command Center (`/command-center`), all 5 Studios (Floor Plan, Media, Security, Climate & Pool, Energy), and all Room subviews matching the user's current aesthetic preferences (Modern Responsive Sections vs. Classic Grid, Sleek Touch Buttons vs. Standard Grid Cards, Agenda Daily List vs. Full Month Grid) and live entity registries. Stale views are discarded while preserving custom user cards and subviews, and `lovelace_updated` bus events are fired for instant frontend reload.

### YAML Example:
```yaml
action: otis_ai.regenerate_dashboards
```

---

## 22. Service: `otis_ai.execute_macro`

Executes a multi-step smart home macro sequence with pre-flight safety validation and prior state snapshotting.

### Parameters:
* `macro_name` *(string, required)*: Built-in macro template (`movie_night`, `goodnight`, `party_mode`, `lockdown`, `welcome_home`, `energy_saver`).
* `target_area` *(string, optional)*: Scoped target area (e.g. `theater`, `master_bedroom`).

### YAML Example:
```yaml
action: otis_ai.execute_macro
data:
  macro_name: "movie_night"
  target_area: "theater"
```

---

## 23. Service: `otis_ai.rollback_macro`

Rolls back the most recently executed macro (or specified macro ID), restoring all altered entities back to their exact prior operational states.

### Parameters:
* `macro_id` *(string, optional)*: Specific macro execution ID to roll back. If omitted, rolls back the most recent macro.

### YAML Example:
```yaml
action: otis_ai.rollback_macro
```

---

## 23b. Service: `otis_ai.cancel_preconditioning`

Cancels any active spatial migration pre-conditioning action (e.g., Theater room pre-cooling or Master Bedroom nighttime lighting/white noise pre-arming) and immediately restores device states back to their pre-migration baseline.

### YAML Example:
```yaml
action: otis_ai.cancel_preconditioning
```

---

## 24. Service: `otis_ai.list_macros`

Returns the catalogue of available macro templates and the execution history stack with timestamps and altered entities count.

### YAML Example:
```yaml
action: otis_ai.list_macros
response_variable: macros
```

---

## 25. Service: `otis_ai.audio_handoff`

Transfers or mirrors playing audio between rooms across multi-zone matrix amplifiers (e.g. Control4) using spatial topology.

### Parameters:
* `source_area` *(string, required)*: Origin area ID or name.
* `target_area` *(string, required)*: Destination area ID or name.
* `mode` *(string, optional)*: Routing mode (`handoff` to transfer and power down source, `follow` / `mirror` to expand multi-room playback). Default: `handoff`.
* `idle_power_guard` *(boolean, optional)*: Automatically power down idle amplifier zones. Default: `true`.

### YAML Example:
```yaml
action: otis_ai.audio_handoff
data:
  source_area: "living_room"
  target_area: "patio"
  mode: "handoff"
```

---

## 26. Service: `otis_ai.media_follow_me`

Evaluates real-time presence sensors and dynamically follows user audio playback into newly occupied rooms.

### Parameters:
* `target_area` *(string, optional)*: Destination area. If omitted, auto-detected from newest presence.

### YAML Example:
```yaml
action: otis_ai.media_follow_me
data:
  target_area: "kitchen"
```

---

## 27. Service: `otis_ai.release_idle_sources`

Audits multi-zone matrix amplifier channels and powers down unmonitored zones where playback has ceased.

### Parameters:
* `idle_threshold_minutes` *(integer, optional)*: Minimum idle duration before zone release. Default: `15`.

### YAML Example:
```yaml
action: otis_ai.release_idle_sources
data:
  idle_threshold_minutes: 10
```

---

## 28. Service: `otis_ai.notify_voice`

Delivers presence-aware voice TTS announcements dynamically routed to occupied rooms via `notify_router`, with spatial audio ducking and quiet hours awareness.

### Parameters:
* `message` *(string, required)*: Spoken text message.
* `area_id` *(string, optional)*: Specific target room. If omitted, auto-routes to occupied rooms or preferred nighttime speaker.
* `person_entity_id` *(string, optional)*: Person entity whose presence determines target room.
* `announce` *(boolean, optional)*: Whether to broadcast audible speech. Default: `true`.
* `duck_media` *(boolean, optional)*: Whether to temporarily duck/attenuate active media playback in the target area during speech. Default: `true`.
* `duck_duration` *(float, optional)*: Custom duration in seconds to keep playback ducked before automatic restoration.
* `whisper_mode` *(boolean, optional)*: Enforce quiet hours volume ceiling and whisper speech mode. Default: `false`.

### YAML Example:
```yaml
action: otis_ai.notify_voice
data:
  message: "Perimeter gate motion detected."
  area_id: "living_room"
  duck_media: true
  duck_duration: 6.0
```

---

## 29. Service: `otis_ai.get_energy_summary`

Discovers electrical power meters, live wattages, solar inverter generation, battery storage levels, and current TOU grid tariff period.

### YAML Example:
```yaml
action: otis_ai.get_energy_summary
response_variable: energy_summary
```

---

## 30. Service: `otis_ai.load_shed`

Drives dynamic load shedding during grid peak hours or battery discharge, deferring Tier 1 (EV chargers, pool pumps, water heaters) or Tier 2 (climate setback, entertainment amplifiers).

### Parameters:
* `tier` *(integer, optional)*: Load tier to shed (`1` = deferrable appliances, `2` = comfort/climate). Default: `1`.

### YAML Example:
```yaml
action: otis_ai.load_shed
data:
  tier: 1
```

---

## 31. Service: `otis_ai.restore_shed_loads`

Restores previously shedded appliances, EV chargers, and thermostat setpoints back to their pre-shed configurations.

### Parameters:
* `tier` *(integer, optional)*: Load tier to restore (`1` or `2`). If omitted, restores all tiers.

### YAML Example:
```yaml
action: otis_ai.restore_shed_loads
data:
  tier: 1
```

---

## 32. Service: `otis_ai.get_presence_states`

Returns fused room occupancy probability states (0.0 to 1.0) synthesized from mmWave micro-radar, PIR motion sensors, media playback, and BLE beacon RSSI.

### YAML Example:
```yaml
action: otis_ai.get_presence_states
response_variable: presence_states
```

---

## 32a. Service: `otis_ai.fuse_presence` (Phase 8)

Executes advanced multimodal room occupancy fusion across BLE trilateration, mmWave micro-motion, thermal imaging, acoustic footprinting, and PIR motion with pet/vacuum rejection.

### Parameters:
* `force_refresh` *(boolean, optional, default: false)*: Bypass the short 3-second cache window to execute an immediate live sensor scan across all areas.

### YAML Example:
```yaml
action: otis_ai.fuse_presence
data:
  force_refresh: true
response_variable: fused_presence
```

---

## 32b. Service: `otis_ai.trilaterate_ble` (Phase 8)

Calculates 2D planar coordinates `(x, y)` of a BLE beacon or mobile device tracker using indoor log-distance RF path loss propagation and multi-anchor receiver RSSI observations.

### Parameters:
* `beacon_id` *(string, optional)*: MAC address or entity ID of the beacon/tracker.
* `observations` *(list of objects, required)*: Anchor observation list, e.g. `[{"anchor_id": "proxy_1", "rssi": -65.0}]`.
* `ref_rssi` *(float, optional, default: -59.0)*: Calibrated RSSI at 1 meter distance in dBm.
* `path_loss_exponent` *(float, optional, default: 2.2)*: Indoor path loss exponent ($n$).

### YAML Example:
```yaml
action: otis_ai.trilaterate_ble
data:
  beacon_id: "watch_jamie"
  observations:
    - anchor_id: "proxy_north"
      rssi: -65.0
    - anchor_id: "proxy_east"
      rssi: -68.0
    - anchor_id: "proxy_west"
      rssi: -68.0
response_variable: target_coordinates
```

---

## 33. Service: `otis_ai.analyze_camera`

Captures a live snapshot from a security camera, executes deduplication across multi-stream camera channels (main/sub/clear/fluent), and evaluates scene context and perimeter anomalies via Local Multimodal LLM (Ollama / OpenAI-compatible vision) or edge sensors.

### Parameters:
* `camera_entity_id` *(string, required)*: Camera entity ID.
* `prompt` *(string, optional)*: Custom visual prompt override.
* `model` *(string, optional)*: Vision model override (e.g. `llama3.2-vision:latest`, `llava`, `qwen2.5-vl`). Auto-detects installed vision models by default.

### YAML Example:
```yaml
action: otis_ai.analyze_camera
data:
  camera_entity_id: "camera.frontdoor"
  prompt: "Is a delivery package or person present on the porch?"
  model: "llama3.2-vision:latest"
response_variable: camera_analysis
```

---

## 34. Service: `otis_ai.audit_perimeter`

Runs concurrent camera snapshot anomaly scans across all perimeter cameras (driveway, porch, gates, yard, patio) using local multimodal vision. Updates `sensor.otis_perimeter_sentinel` and fires `otis_ai_perimeter_anomaly_detected` on high/critical anomalies.

### Parameters:
* `camera_entities` *(list, optional)*: Explicit list of cameras to audit. If omitted, all perimeter cameras are auto-discovered from area and entity metadata.

### YAML Example:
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

## 35. Service: `otis_ai.get_intruder_tracks`

Queries active and historical spatial intruder tracks with multi-camera triangulated waypoints, kinematics, and predicted target zones.

### YAML Example:
```yaml
action: otis_ai.get_intruder_tracks
response_variable: intruder_tracks
```

---

## 36. Service: `otis_ai.evaluate_contextual_alerts`

Audits perimeter access points against occupancy and darkness baselines (e.g., garage doors open while away, exterior gates left ajar after sunset).

### YAML Example:
```yaml
action: otis_ai.evaluate_contextual_alerts
response_variable: perimeter_alerts
```

---

## 35. Service: `otis_ai.mine_habits`

Mines Home Assistant's SQLite recorder database (`home-assistant_v2.db`) in read-only mode to extract recurring trigger-action sequences and generate native routine proposals.

### Parameters:
* `days` *(integer, optional)*: Historical lookback window in days. Default: `14`.
* `min_occurrences` *(integer, optional)*: Minimum recurrence threshold. Default: `3`.

### YAML Example:
```yaml
action: otis_ai.mine_habits
data:
  days: 14
  min_occurrences: 3
response_variable: mined_habits
```

---

## 36. Service: `otis_ai.get_circadian_curves`

Computes adaptive solar circadian lighting curves (color temperature and brightness percentage) and seasonal HVAC curves tailored to your latitude and current sun elevation.

### YAML Example:
```yaml
action: otis_ai.get_circadian_curves
response_variable: circadian_curves
```

---

## 37. Service: `otis_ai.audit_habit_deviations`

Audits active home state against learned behavioral baselines to detect pattern anomalies (e.g. Missed bedtime routine with exterior lights on and unlocked perimeter doors late at night).

### YAML Example:
```yaml
action: otis_ai.audit_habit_deviations
response_variable: habit_deviations
```

---

## 38. Service: `otis_ai.audit_unassigned_entities`

Audits entity and device registries for unassigned rooms, computing heuristic spatial match scores (0.0 to 1.0) and human-readable rationales.

### Parameters:
* `min_confidence` *(float, optional)*: Minimum confidence threshold. Default: `0.85`.

### YAML Example:
```yaml
action: otis_ai.audit_unassigned_entities
data:
  min_confidence: 0.85
response_variable: commissioning_audit
```

---

## 39. Service: `otis_ai.auto_commission_entities`

Executes 1-click autonomous room assignment for all unassigned entities and parent devices meeting the confidence threshold.

### Parameters:
* `min_confidence` *(float, optional)*: Minimum confidence threshold for auto-commissioning. Default: `0.85`.

### YAML Example:
```yaml
action: otis_ai.auto_commission_entities
data:
  min_confidence: 0.85
```

---

## 40. Service: `otis_ai.register_federated_node`

Registers a remote Home Assistant edge instance (e.g. Guest House, Workshop, Camper / Marine node) into the local node federation registry.

### Parameters:
* `node_id` *(string, required)*: Unique slug identifier for the remote node.
* `name` *(string, required)*: Friendly display name.
* `host` *(string, required)*: IP address or hostname.
* `port` *(integer, optional)*: HTTP port. Default: `8123`.
* `token` *(string, optional)*: Long-Lived Access Token for authentication.
* `ssl` *(boolean, optional)*: Use HTTPS. Default: `false`.
* `enabled` *(boolean, optional)*: Enable state synchronization. Default: `true`.

### YAML Example:
```yaml
action: otis_ai.register_federated_node
data:
  node_id: "guest_house"
  name: "Guest House Outbuilding"
  host: "10.0.12.247"
  port: 8123
  token: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  ssl: false
  enabled: true
```

---

## 41. Service: `otis_ai.remove_federated_node`

Deregisters a remote Home Assistant instance from the federation registry and clears its cached state machines.

### Parameters:
* `node_id` *(string, required)*: Identifier of the node to remove.

### YAML Example:
```yaml
action: otis_ai.remove_federated_node
data:
  node_id: "guest_house"
```

---

## 42. Service: `otis_ai.sync_federated_nodes`

Synchronizes state machines from all registered satellite nodes into local namespaced entities (`federated.<node_id>.<entity_id>`) and tracks round-trip network latency.

### Parameters:
* `node_id` *(string, optional)*: Target specific node, or omit to synchronize all active nodes.

### YAML Example:
```yaml
action: otis_ai.sync_federated_nodes
```

---

## 43. Service: `otis_ai.call_remote_service`

Dispatches a service call to be executed on a remote federated Home Assistant edge node.

### Parameters:
* `node_id` *(string, required)*: Target remote node ID.
* `domain` *(string, required)*: Service domain (e.g., `light`, `switch`, `lock`).
* `service` *(string, required)*: Service name (e.g., `turn_on`, `turn_off`, `lock`).
* `service_data` *(dict, optional)*: Payload parameters passed to the remote service call.

### YAML Example:
```yaml
action: otis_ai.call_remote_service
data:
  node_id: "guest_house"
  domain: "light"
  service: "turn_off"
  service_data:
    entity_id: "light.guest_porch"
```

---

## 44. Service: `otis_ai.get_federation_status`

Retrieves live health status, network latency (ms), health score, entity counts, and core version across all registered federated edge nodes.

### YAML Example:
```yaml
action: otis_ai.get_federation_status
response_variable: federation_status
```

---

## 45. Service: `otis_ai.forward_remote_command`

Transparently executes a service on a remote federated entity using either namespaced entity IDs (`federated.<node_id>.<domain>.<obj>`) or explicit node parameters.

### Parameters:
* `entity_id` *(string, required)*: Target entity (e.g. `federated.guest_house.light.bed` or `light.bed`).
* `service` *(string, required)*: Service name to execute (e.g. `turn_on`, `turn_off`, `toggle`).
* `node_id` *(string, optional)*: Explicit node ID (optional if extracted from namespaced entity).
* `service_data` *(dict, optional)*: Key-value parameters passed to remote service.

### YAML Example:
```yaml
action: otis_ai.forward_remote_command
data:
  entity_id: "federated.guest_house.light.bedroom_lamp"
  service: "turn_on"
  service_data:
    brightness: 180
```

---

## 46. Service: `otis_ai.broadcast_cluster_message`

Broadcasts an emergency alert or persistent notification simultaneously across all active online federated edge nodes.

### Parameters:
* `message` *(string, required)*: Content of the message/alert.
* `title` *(string, optional)*: Title of notification (default: `Otis Cluster Notification`).
* `target_nodes` *(list, optional)*: Specific list of node IDs to target (omit to broadcast to all enabled nodes).

### YAML Example:
```yaml
action: otis_ai.broadcast_cluster_message
data:
  title: "Perimeter Alert"
  message: "Front gate open after hours. Check security cameras."
```

---

## 47. Service: `otis_ai.get_user_rules`

Retrieves the currently persisted user behavioral rules, persona guidelines, quiet hours settings, autonomy safeguards, and onboarding completion status from `.storage/otis_ai_rules`.

### Response Data:
Returns a dictionary containing:
* `onboarding_completed` *(boolean)*: Whether initial onboarding wizard was completed.
* `persona` *(string)*: Active persona profile (`concierge`, `butler`, `minimalist`, `custom`).
* `persona_name` *(string)*: Name of the persona assistant (default: `Otis`).
* `tone` *(string)*: Conversational style (`friendly`, `formal`, `concise`, `warm`).
* `response_length` *(string)*: Preferred verbosity (`concise`, `balanced`, `detailed`).
* `autonomy_level` *(string)*: Autonomy policy (`strict`, `balanced`, `high`).
* `require_lock_confirmation` *(boolean)*: Explicit confirmation required for smart door deadbolts.
* `require_security_confirmation` *(boolean)*: Explicit confirmation required for security alarms.
* `quiet_hours_enabled` *(boolean)*: Quiet hours active.
* `quiet_hours_start` *(string)*: Quiet hours start time in HH:MM (e.g. `22:00`).
* `quiet_hours_end` *(string)*: Quiet hours end time in HH:MM (e.g. `07:00`).
* `quiet_hours_volume` *(integer)*: Maximum volume cap percentage (0–100%) during quiet hours.
* `preferred_speaker` *(string)*: Entity ID of preferred nighttime feedback speaker.
* `custom_instructions` *(string)*: Custom plain-text household rules injected into prompts.

### YAML Example:
```yaml
action: otis_ai.get_user_rules
response_variable: user_rules
```

---

## 46. Service: `otis_ai.set_user_rules`

Saves or updates user behavioral rules, persona guidelines, autonomy safeguards, and custom household instructions to persistent storage.

### Parameters:
* `rules` *(object, required)*: Key-value map of behavioral preferences to update. Can include any subset of:
  * `persona` *(string)*: `concierge`, `butler`, `minimalist`, or `custom`.
  * `persona_name` *(string)*: Friendly persona name.
  * `tone` *(string)*: `friendly`, `formal`, `concise`, or `warm`.
  * `response_length` *(string)*: `concise`, `balanced`, or `detailed`.
  * `autonomy_level` *(string)*: `strict`, `balanced`, or `high`.
  * `require_lock_confirmation` *(boolean)*: Require confirmation for lock actuators.
  * `require_security_confirmation` *(boolean)*: Require confirmation for alarm systems.
  * `quiet_hours_enabled` *(boolean)*: Enable quiet hours volume constraints.
  * `quiet_hours_start` *(string)*: Start time (e.g. `"22:00"`).
  * `quiet_hours_end` *(string)*: End time (e.g. `"07:00"`).
  * `quiet_hours_volume` *(integer)*: Maximum volume percent (0–100).
  * `preferred_speaker` *(string)*: Target speaker entity ID.
  * `custom_instructions` *(string)*: Freeform household guidelines.
  * `onboarding_completed` *(boolean)*: Mark onboarding wizard complete.

### YAML Example:
```yaml
action: otis_ai.set_user_rules
data:
  rules:
    persona: "butler"
    persona_name: "Alfred"
    tone: "formal"
    response_length: "concise"
    autonomy_level: "strict"
    require_lock_confirmation: true
    require_security_confirmation: true
    quiet_hours_enabled: true
    quiet_hours_start: "22:30"
    quiet_hours_end: "06:30"
    quiet_hours_volume: 20
    custom_instructions: "Address family members formally. Never turn off exterior floodlights when security is armed."
    onboarding_completed: true
```

---

## 47. Service: `otis_ai.duck_media`

Temporarily attenuates (ducks) volume or pauses active media players in targeted rooms (and spatially adjacent rooms) to provide acoustic clarity during voice interaction or announcements.

### Parameters:
* `areas` *(list/string, optional)*: Specific room(s) to duck. If omitted, ducks all active media players throughout the house.
* `duck_ratio` *(float, optional)*: Fraction of current volume to maintain (e.g. `0.25` = 25% of active volume). Default: `0.25`.
* `duck_level` *(float, optional)*: Hard volume ceiling while ducked (e.g. `0.15`). Default: `0.15`.
* `session_id` *(string, optional)*: Optional custom tracking ID for the ducking session.

### Response Data:
Returns tracking metadata including `session_id`, `ducked_count`, and array of `ducked_players`.

### YAML Example:
```yaml
action: otis_ai.duck_media
data:
  areas:
    - living_room
  duck_ratio: 0.20
  duck_level: 0.12
response_variable: duck_report
```

---

## 48. Service: `otis_ai.restore_media`

Restores previously ducked media players back to their original recorded volume levels and resumes paused streams.

### Parameters:
* `session_id` *(string, optional)*: Specific ducking session ID to restore, or omit/pass `'all'` to restore all active sessions.

### Response Data:
Returns count and list of restored entities.

### YAML Example:
```yaml
action: otis_ai.restore_media
data:
  session_id: "all"
response_variable: restore_report
```

---

## 49. Service: `otis_ai.get_voice_assist_status`

Inspects Home Assistant's native voice stack, returning configured Assist pipelines, preferred pipeline name, voice satellite states, active wake-word models, and quiet hours telemetry.

### Response Data:
Returns:
* `total_pipelines` *(integer)*: Total configured Assist pipelines.
* `preferred_pipeline` *(string)*: Name of the active preferred pipeline.
* `pipelines` *(list)*: Array of pipeline definitions with conversation, STT, and TTS engines.
* `satellites` *(list)*: Discovered `assist_satellite` devices with live states.
* `wake_word_engines` *(list)*: Discovered wake word entities and models.
* `active_ducking_sessions` *(integer)*: Number of currently active audio ducking sessions.
* `quiet_hours_active` *(boolean)*: Whether quiet hours are currently in effect.
* `quiet_hours_volume_cap` *(integer)*: Maximum volume cap percentage.
* `preferred_speaker` *(string)*: Preferred nighttime feedback entity ID.

### YAML Example:
```yaml
action: otis_ai.get_voice_assist_status
response_variable: voice_status
```

---

## 50. Service: `otis_ai.dismiss_recommendation`

Mutes and dismisses a proactive smart home recommendation card so it remains persistently hidden from the Proactive Feed across browser sessions, app restarts, and Home Assistant Core reboots. Dismissed entries are persisted in `.storage/otis_ai_rules`.

### Parameters:
* `recommendation_id` *(string, required)*: The unique ID of the recommendation or suggestion to dismiss.

### YAML Example:
```yaml
action: otis_ai.dismiss_recommendation
data:
  recommendation_id: "reach_level_2_media"
response_variable: dismiss_result
```

---

## 51. Service: `otis_ai.restore_recommendation`

Restores a previously dismissed recommendation back into the active Proactive Feed.

### Parameters:
* `recommendation_id` *(string, required)*: The unique ID of the recommendation to restore.

### YAML Example:
```yaml
action: otis_ai.restore_recommendation
data:
  recommendation_id: "reach_level_2_media"
response_variable: restore_result
```

---

## 52. Service: `otis_ai.reset_dismissed_recommendations`

Clears all dismissed recommendations from backend storage, restoring every hidden suggestion back to the active Proactive Feed.

### YAML Example:
```yaml
action: otis_ai.reset_dismissed_recommendations
response_variable: reset_result
```

---

## 53. Service: `otis_ai.test_local_llm`

Queries a local Ollama or OpenAI-compatible server (vLLM, LocalAI, LM Studio) for connectivity, discovered models, and roundtrip latency.

### Parameters:
* `url` *(string, optional)*: Override URL to test (defaults to configured local LLM URL, e.g. `http://10.0.12.228:11434`).

### YAML Example:
```yaml
action: otis_ai.test_local_llm
data:
  url: "http://10.0.12.228:11434"
response_variable: health_result
```

---

## 54. Service: `otis_ai.benchmark_local_llm`

Executes a standardized smart home reasoning prompt against the local LLM and records throughput in tokens per second, generation latency, and output tokens.

### Parameters:
* `prompt` *(string, optional)*: Custom reasoning prompt to benchmark (defaults to standard smart home telemetry reasoning test).
* `model` *(string, optional)*: Specific model tag to benchmark (defaults to active local LLM model, e.g. `qwen2.5:1.5b`).

### YAML Example:
```yaml
action: otis_ai.benchmark_local_llm
data:
  model: "qwen2.5:1.5b"
response_variable: benchmark_result
```

---

## 55. Service: `otis_ai.pull_local_llm_model`

Pulls and downloads a specified model tag (such as `qwen2.5:3b`, `qwen2.5:7b`, or `deepseek-r1:1.5b`) onto the connected local Ollama instance, validates inference readiness, and sets it as the active local model.

### Parameters:
* `model` *(string, required)*: The model tag to pull (e.g. `qwen2.5:3b`, `qwen2.5:7b`).
* `url` *(string, optional)*: Custom endpoint URL (defaults to configured local LLM URL, e.g. `http://10.0.12.228:11434`).

### YAML Example:
```yaml
action: otis_ai.pull_local_llm_model
data:
  model: "qwen2.5:3b"
```

---

## 55b. Service: `otis_ai.manage_local_llm_addon` (v0.2.7)

Inspects host hardware suitability, checks local Ollama endpoint readiness, and controls model downloads and activations (returning Home Assistant Add-on Store deep links for container lifecycle actions without invoking Supervisor container APIs).

### Parameters:
* `action` *(string, optional, default: status)*: Action to execute. Allowed options:
  - `status`: Return full operational status and loaded memory models (`/api/ps`).
  - `suitability`: Assess host CPU cores, RAM, free storage, and GPU acceleration.
  - `pull_model`: Download a model (e.g. `qwen2.5:3b`) and activate it.
  - `set_model`: Switch active model without redownloading.
  - `delete_model`: Remove a model from persistent storage.
* `model` *(string, optional)*: Model tag targeted for `pull_model`, `set_model`, or `delete_model`.

### YAML Example:
```yaml
action: otis_ai.manage_local_llm_addon
data:
  action: "status"
response_variable: ollama_status
```

---

## 56. Service: `otis_ai.execute_tool_plan` (v0.3.1)

Lets a local LLM (Ollama or OpenAI-compatible vLLM / LocalAI) autonomously plan, execute, and verify smart home actions using standard JSON Schema definitions and strict tool/domain allowlist boundaries. Calls pass the caller's context to enforce Home Assistant permissions.

### Parameters:
* `prompt` *(string, required)*: Natural language instruction for the local LLM to plan and execute tools autonomously.
* `auto_execute` *(boolean, optional, default: true)*: Automatically execute discovered or planned tool calls against Home Assistant.
* `model` *(string, optional)*: Local LLM model override.

### YAML Example (Autonomous Natural Language Execution):
```yaml
action: otis_ai.execute_tool_plan
data:
  prompt: "Audit system health with sentinel, auto-remediate stuck actuators, and pin any unpinned living room lights to the floorplan."
response_variable: plan_result
```

---

## 57. Service: `otis_ai.index_document` (v0.1.22)

Ingests a user manual, setup guide, or troubleshooting document into the local RAG knowledge store. Automatically chunks long text into semantic passages and computes dense vector embeddings using local Ollama (`/api/embed` or `/api/embeddings`), OpenAI (`/v1/embeddings`), or deterministic subword hash fallback vectors.

### Parameters:
* `title` *(string, required)*: Descriptive title of the manual or document.
* `content` *(string, required)*: Text or markdown body of the document to index.
* `category` *(string, optional, default: manual)*: Category for targeted filtering (`manual`, `troubleshooting`, `device_spec`, `note`).
* `document_id` *(string, optional)*: Unique document identifier (e.g. `manual:tp_link_ks205`).
* `metadata` *(object, optional)*: Optional dictionary of metadata attributes (`entity_id`, `area`, `manufacturer`).

### YAML Example:
```yaml
action: otis_ai.index_document
data:
  title: "Inovelli Blue 2-in-1 Dimmer Switch Manual"
  category: "manual"
  document_id: "manual:inovelli_vzm31sn"
  content: |
    To factory reset the Inovelli Blue Series Dimmer:
    Hold the Config/Favorites button and the Up Paddle simultaneously for 20 seconds
    until the LED bar flashes red. Release immediately.
response_variable: index_result
```

---

## 58. Service: `otis_ai.query_knowledge_base` (v0.1.22)

Performs hybrid semantic vector and lexical keyword search across indexed smart home documentation and historical event logs. Returns ranked passages with relevance scores, vector scores, and metadata.

### Parameters:
* `query` *(string, required)*: Search question or keywords (e.g. "How do I factory reset Inovelli switch?").
* `limit` *(integer, optional, default: 3)*: Maximum number of relevant knowledge chunks to return.
* `category` *(string, optional)*: Optional category filter.
* `min_score` *(float, optional, default: 0.12)*: Minimum similarity threshold score.

### YAML Example:
```yaml
action: otis_ai.query_knowledge_base
data:
  query: "How do I factory reset my smart switch?"
  limit: 3
response_variable: search_result
```

---

## 59. Service: `otis_ai.index_entity_history` (v0.1.22)

Ingests recent state transitions, Sentinel watchdog remediation logs, or hardware logs for an entity into searchable RAG context.

### Parameters:
* `entity_id` *(string, required)*: Home Assistant entity identifier (e.g. `switch.patio_heater`).
* `events` *(list, optional)*: Optional explicit list of event objects (`{time, state, description}`).
* `max_events` *(integer, optional, default: 20)*: Maximum number of events to process.

### YAML Example:
```yaml
action: otis_ai.index_entity_history
data:
  entity_id: "switch.patio_heater"
response_variable: history_result
```

---

## 60. Service: `otis_ai.clear_knowledge_base` (v0.1.22)

Prunes or wipes knowledge store entries by category, specific document ID, or full reset.

### Parameters:
* `category` *(string, optional)*: Optional category to clear.
* `document_id` *(string, optional)*: Optional specific document identifier to remove.

### YAML Example:
```yaml
action: otis_ai.clear_knowledge_base
data:
  category: "event_history"
response_variable: clear_result
```

---

## 61. Service: `otis_ai.optimize_battery_schedule` (v0.1.24)

Computes an optimal 24-hour battery charge/discharge schedule across Time-Of-Use (TOU) tariff windows and solar generation profiles. Supports 4 intelligent arbitrage modes (`auto`, `peak_arbitrage`, `self_consumption`, and `backup_reserve`). Returns hourly state-of-charge projections, action recommendations, baseline vs. managed cost analysis, and projected financial savings.

### Parameters:
* `mode` *(string, optional, default: "auto")*: Optimization strategy. Options: `auto`, `peak_arbitrage`, `self_consumption`, `backup_reserve`.
* `battery_entity` *(string, optional)*: Optional entity ID of the home battery state-of-charge sensor (e.g. `sensor.home_battery_soc`). If omitted, discovers automatically or defaults to current SoC.
* `battery_capacity_kwh` *(float, optional, default: 13.5)*: Total usable battery capacity in kilowatt-hours.
* `min_reserve_soc_pct` *(float, optional, default: 20.0)*: Minimum reserve State of Charge percentage floor below which the battery will not discharge.
* `daily_solar_kwh` *(float, optional, default: 25.0)*: Expected total photovoltaic generation in kilowatt-hours for the 24-hour simulation window.
* `baseline_load_kw` *(float, optional, default: 1.8)*: Average household base load in kilowatts.

### YAML Example:
```yaml
action: otis_ai.optimize_battery_schedule
data:
  mode: "peak_arbitrage"
  battery_capacity_kwh: 13.5
  min_reserve_soc_pct: 20.0
  daily_solar_kwh: 28.5
  baseline_load_kw: 1.6
response_variable: schedule_result
```

---

## 62. Service: `otis_ai.get_energy_arbitrage_plan` (v0.1.24)

Retrieves the currently active energy arbitrage plan, active strategy mode, configured TOU utility rates, and live energy device states without forcing a recalculation.

### Parameters:
*None (telemetry query)*

### YAML Example:
```yaml
action: otis_ai.get_energy_arbitrage_plan
response_variable: arbitrage_plan
```

---

## 63. Service: `otis_ai.audit_perimeter` (v0.1.35)

Triggers concurrent anomaly auditing across all perimeter security cameras using local multimodal vision models (`llama3.2-vision`, `llava`, `qwen2.5-vl`).

### Parameters:
* None. Automatically resolves all cameras tagged with exterior or perimeter areas.

### YAML Example:
```yaml
action: otis_ai.audit_perimeter
response_variable: perimeter_audit
```

---

## 64. Service: `otis_ai.get_intruder_tracks` (v0.1.36)

Queries active continuous visual tracks and spatial triangulation history from multi-camera perimeter monitoring.

### Parameters:
* None.

### YAML Example:
```yaml
action: otis_ai.get_intruder_tracks
response_variable: active_tracks
```

---

## 65. Service: `otis_ai.sync_entity_telemetry` (v0.1.37)

Scans live Home Assistant entity states, areas, device classes, and attributes, generating semantic vector embeddings into the local RAG knowledge store under category `entity_telemetry`.

### Parameters:
* `entity_ids` *(string | list, optional)*: Specific entity IDs to index.
* `domains` *(string | list, optional)*: Specific domains to filter (e.g. `climate,sensor,light`).
* `include_attributes` *(boolean, optional, default: true)*: Whether to include key telemetry attributes.

### YAML Example:
```yaml
action: otis_ai.sync_entity_telemetry
data:
  domains: "climate,sensor,switch,lock"
  include_attributes: true
response_variable: telemetry_sync
```

---

## 66. Service: `otis_ai.index_device_manual` (v0.1.37)

Ingests a device user manual, setup sheet, or troubleshooting guide with manufacturer and model taxonomy into the RAG vector store.

### Parameters:
* `title` *(string, required)*: Title of the manual.
* `content` *(string, required)*: Body text or markdown content.
* `manufacturer` *(string, optional)*: Manufacturer name (e.g. `Lutron`, `Shelly`, `Control4`).
* `model` *(string, optional)*: Specific hardware model.
* `domain` *(string, optional)*: Associated platform domain.
* `document_id` *(string, optional)*: Custom document identifier.

### YAML Example:
```yaml
action: otis_ai.index_device_manual
data:
  title: "Lutron Caseta Dimmer Advanced Setup Guide"
  manufacturer: "Lutron"
  model: "PD-6WCL"
  domain: "light"
  content: "Triple tap the on button and hold for 6 seconds to reset Caseta dimmers."
```

---

## 67. Service: `otis_ai.toggle_audio_follow` (v0.1.37)

Enables, disables, or toggles autonomous room-to-room spatial audio migration, updating user behavioral rules and syncing `switch.otis_audio_follow`.

### Parameters:
* `enabled` *(boolean, optional)*: Set explicitly to `true` or `false`. Omit to toggle current state.

### YAML Example:
```yaml
action: otis_ai.toggle_audio_follow
data:
  enabled: false
```

---

## 68. Service: `otis_ai.announce_visual_alert` (v0.1.38)

Synthesizes and broadcasts a proactive voice alert on visual activity or security anomalies, featuring spatial audio ducking, persona tone adaptation, and quiet-hours-aware volume attenuation.

### Parameters:
* `camera_entity_id` *(string, optional)*: Associated camera entity ID.
* `message` *(string, optional)*: Optional explicit message to broadcast instead of persona synthesis.
* `detected_objects` *(list, optional)*: Detected object classes (e.g. `["person", "vehicle"]`).
* `perimeter_zone` *(string, optional)*: Zone name (e.g. `driveway`, `front_porch`).
* `severity` *(string, optional)*: Alert severity (`low`, `medium`, `high`, `critical`).
* `target_area` *(string, optional)*: Target speaker room. Defaults to occupied rooms or preferred speaker.
* `force` *(boolean, optional, default: false)*: Bypass 45-second anti-spam cooldown.

### YAML Example:
```yaml
action: otis_ai.announce_visual_alert
data:
  camera_entity_id: camera.driveway
  perimeter_zone: driveway
  detected_objects:
    - person
  severity: high
  force: true
```

---

## 69. Service: `otis_ai.toggle_voice_announcements` (v0.1.39)

Enables, disables, or toggles proactive spoken voice announcements for security and camera detections (`switch.otis_voice_announcements`).

### Parameters:
* `enabled` *(boolean, optional)*: Explicit boolean state. If omitted, toggles current state.

### YAML Example:
```yaml
action: otis_ai.toggle_voice_announcements
data:
  enabled: false
```

---

## 70. Service: `otis_ai.confirm_person_identity` (v0.1.39)

Trains or verifies person identity to tie Home Assistant users with camera tracks and personalize spatial audio follow-me without false alerts.

### Parameters:
* `person_id` *(string, required)*: The Home Assistant person entity ID (e.g. `person.jamie`).
* `track_id` *(string, optional)*: Associated camera track ID.
* `label` *(string, optional)*: Person's display name.
* `confirmed` *(boolean, optional, default: true)*: Positive (true) or negative (false) verification.

### YAML Example:
```yaml
action: otis_ai.confirm_person_identity
data:
  person_id: person.jamie
  label: Jamie
  confirmed: true
```

---

## 71. Service: `otis_ai.audit_mesh_health` (v0.1.40)

Executes a non-blocking comprehensive health audit across Zigbee (ZHA / Zigbee2MQTT), Z-Wave JS, and Thread/Matter mesh topologies, evaluating Link Quality (LQI), signal strength (RSSI), round-trip time (RTT), and calculating the overall unified Mesh Health Score.

### YAML Example:
```yaml
action: otis_ai.audit_mesh_health
```

---

## 72. Service: `otis_ai.heal_mesh_node` (v0.1.40)

Autonomously repairs and remediates dead, unresponsive, or degraded mesh nodes via protocol-tailored actions (Z-Wave ping/heal_node/rebuild_routes, ZHA reconfigure, Zigbee2MQTT heal requests).

### Parameters:
* `node_id` *(string, required)*: Identifier of the mesh device or node to heal.
* `protocol` *(string, optional)*: Mesh protocol (`zwave_js`, `zha`, `zigbee2mqtt`, `thread`).
* `force_rebuild` *(boolean, optional, default: false)*: Force network-wide route rebuilding.

### YAML Example:
```yaml
action: otis_ai.heal_mesh_node
data:
  node_id: "zwave_js_14"
  protocol: zwave_js
  force_rebuild: false
```

---

## 73. Service: `otis_ai.schedule_ev_charging` (v0.1.41)

Generates an optimized 24-hour EV charging schedule that prioritizes soaking up excess solar production and utilizing low-cost off-peak utility tariffs before a designated departure time.

### Parameters:
* `target_soc_pct` *(integer, optional, default: 80)*: Desired EV battery charge percentage before departure.
* `target_departure_time` *(string, optional, default: "07:00")*: Departure time in `HH:MM` format.
* `battery_capacity_kwh` *(float, optional, default: 77.0)*: EV usable battery capacity in kWh.
* `max_charge_rate_kw` *(float, optional, default: 9.6)*: Maximum charging power in kW.
* `prefer_solar_surplus` *(boolean, optional, default: true)*: Prioritize excess solar production.
* `ev_entity` *(string, optional)*: Specific EV battery SoC sensor entity ID.

### YAML Example:
```yaml
action: otis_ai.schedule_ev_charging
data:
  target_soc_pct: 80
  target_departure_time: "07:00"
  battery_capacity_kwh: 77.0
  prefer_solar_surplus: true
response_variable: ev_plan
```

---

## 74. Service: `otis_ai.execute_energy_arbitrage` (v0.1.41)

Applies active 24-hour schedule recommendations to physical EV chargers (turn on, turn off, or adjust charging amperage) and stationary battery equipment.

### Parameters:
* `apply_ev_schedule` *(boolean, optional, default: true)*: Dispatch commands to discovered EV chargers.
* `apply_battery_mode` *(boolean, optional, default: true)*: Dispatch commands to stationary home battery.
* `dry_run` *(boolean, optional, default: false)*: Simulate control dispatch without calling device services.

### YAML Example:
```yaml
action: otis_ai.execute_energy_arbitrage
data:
  apply_ev_schedule: true
  apply_battery_mode: true
  dry_run: false
```

---

## 75. Service: `otis_ai.orchestrate_multi_agent` (Phase 9)

Route or collaboratively synthesize natural language smart home prompts across specialized agent personas (Executive Butler, Sentinel Security, Energy Architect, Spatial Media, and Automation Engineer).

### Parameters:
* `prompt` *(string, required)*: The user prompt or instruction to orchestrate across specialists.
* `conversation_id` *(string, optional)*: Thread ID for session context continuity.
* `agent_ids` *(list/string, optional)*: Specific agent IDs to target (`executive`, `sentinel`, `energy`, `media_spatial`, `automator`).
* `collaboration_mode` *(string, optional, default: auto)*: Orchestration strategy (`auto`, `single`, `collaborative_synthesis`, `debate`).
* `timeout` *(float, optional, default: 30.0)*: Maximum reasoning timeout across specialists.

### YAML Example:
```yaml
action: otis_ai.orchestrate_multi_agent
data:
  prompt: "We are leaving for vacation: secure perimeter locks, maximize battery storage, and automate energy savings."
  collaboration_mode: "collaborative_synthesis"
response_variable: multi_agent_plan
```

---

## 76. Service: `otis_ai.configure_voice_satellite` (Phase 9)

Configure localized wake-word, room area, specialist persona, and playback speaker for an Assist voice satellite (`assist_satellite.*`).

### Parameters:
* `satellite_id` *(string, required)*: Entity ID of the assist satellite (e.g. `assist_satellite.kitchen_satellite`).
* `area_id` *(string, optional)*: Spatial area where the satellite is located.
* `assigned_agent` *(string, optional, default: executive)*: Specialist persona assigned to queries from this satellite (`executive`, `sentinel`, `energy`, `media_spatial`, `automator`).
* `wake_word` *(string, optional, default: "Hey Otis")*: Localized wake word model name (e.g. "Hey Otis", "Computer", "Jarvis").
* `wake_word_engine` *(string, optional, default: openwakeword)*: Local wake word detection engine (`openwakeword`, `wyoming`, `micro_wake_word`, `porcupine`).
* `preferred_speaker` *(string, optional)*: Media player entity ID to route acoustic vocal responses to.

### YAML Example:
```yaml
action: otis_ai.configure_voice_satellite
data:
  satellite_id: "assist_satellite.kitchen_satellite"
  area_id: "kitchen"
  wake_word: "Computer"
  assigned_agent: "automator"
  preferred_speaker: "media_player.kitchen_speakers"
```

---

## 77. Service: `otis_ai.arbitrate_satellite_audio` (Phase 9)

Acoustically arbitrate multiple concurrent voice satellite wake events using RSSI, SNR, and presence fusion to select the authoritative listener and eliminate duplicate trigger echoes.

### Parameters:
* `candidate_satellites` *(list of objects, required)*: Observations from competing satellites containing `satellite_id`, `rssi`, `snr`, and optional `timestamp`.
* `utterance` *(string, optional)*: Spoken phrase heard by the satellites.

### YAML Example:
```yaml
action: otis_ai.arbitrate_satellite_audio
data:
  candidate_satellites:
    - satellite_id: "assist_satellite.kitchen"
      rssi: -52.0
      snr: 21.0
    - satellite_id: "assist_satellite.living_room"
      rssi: -79.0
      snr: 9.0
  utterance: "Turn on the chandelier"
response_variable: arbitration_result
```

---

## 78. Service: `otis_ai.update_person_profile` (v0.1.52)

Register or update a person or pet profile used for visual re-identification, presence tracking, and recognition training.

### Parameters:
* `name` *(string, required)*: Unique identifier or name of the person or pet (e.g. `Jamie`, `Dexter`).
* `entity_type` *(string, optional)*: Classification type: `resident`, `pet`, `guest`, or `ignored`. Default: `resident`.
* `training_enabled` *(boolean, optional)*: Whether to request or prompt for visual recognition training when camera snapshots are captured. Default: `true`.
* `notes` *(string, optional)*: Contextual notes or descriptive labels (e.g., `Primary resident, works in Study`).

### YAML Example:
```yaml
action: otis_ai.update_person_profile
data:
  name: "Dexter"
  entity_type: "pet"
  training_enabled: true
  notes: "Family dog"
response_variable: profile_result
```

---

## 79. Service: `otis_ai.remove_person_profile` (v0.1.52)

Remove a person or pet profile from identity recognition and tracking.

### Parameters:
* `name` *(string, required)*: Name of the person or pet to remove.

### YAML Example:
```yaml
action: otis_ai.remove_person_profile
data:
  name: "Temporary Visitor"
response_variable: remove_result
```

---

## `otis_ai.copilot_tune_rule` *(Admin)*

Create or update a runtime-tunable Assist Co-Pilot prompt rule in `.storage/otis_ai.copilot_config`.

### Parameters:
* `rule_key` *(string, required)*: Identifier for the prompt rule (e.g. `sun_elevation_grounding`).
* `rule_text` *(string, required)*: Instruction text injected into Co-Pilot system prompts.
* `enabled` *(boolean, optional, default `true`)*: Whether the rule is active.

---

## `otis_ai.copilot_set_alias` *(Admin)*

Bind a natural-language phrase or alias to a canonical Home Assistant `entity_id` in `.storage/otis_ai.copilot_config`.

### Parameters:
* `alias` *(string, required)*: Natural-language phrase (e.g. `"solar elevation"`).
* `entity_id` *(string, required)*: Canonical Home Assistant entity ID.

---

## `otis_ai.copilot_set_condition_template` *(Admin)*

Store or update a reusable Home Assistant condition template in `.storage/otis_ai.copilot_config`.

### Parameters:
* `template_key` *(string, required)*: Identifier for the condition template (e.g. `sun_elevation_below`).
* `template` *(object, required)*: Home Assistant condition dictionary.

---

## `otis_ai.copilot_manage_fact` *(Admin)*

List, add, or remove verified learned facts in `.storage/otis_ai.copilot_memory` (automatically injected into every conversation agent prompt and surfaced as `Applied X learned rule(s)` in the UI reasoning pill).

### Parameters:
* `action` *(string, optional, default `list`)*: `list`, `add`, or `remove`.
* `fact` *(string, optional)*: Learned fact text (required when `action: add`).
* `category` *(string, optional, default `user_correction`)*: Fact category (`user_correction`, `entity_status`, `entity_preference`, `yaml_preference`).
* `fact_id` *(string, optional)*: Fact ID (required when `action: remove`).










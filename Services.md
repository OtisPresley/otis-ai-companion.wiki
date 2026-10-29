# 🏷️ Services Reference Guide

This page is the definitive technical reference for all services registered by **Otis AI Companion** in Home Assistant (`services.yaml`).

---

## 📋 Service Summary

| Service Name | Description | Response Data |
| :--- | :--- | :--- |
| `otis_ai.chat` | Query the conversational smart home co-pilot with spatial context. | Returns assistant response text and session ID. |
| `otis_ai.get_capability_map` | Retrieve the complete system capability map, maturity score, and suggestions. | Returns structured system capability dictionary. |
| `otis_ai.get_suggestions` | Retrieve currently pending proactive recommendations. | Returns array of suggestion items. |
| `otis_ai.apply_suggestion` | Atomically execute a proactive recommendation (e.g., write automation or clean orphans). | Returns execution status. |
| `otis_ai.get_spatial_map` | Retrieve the spatial adjacency topology graph of all rooms and connections. | Returns graph nodes, edges, and transition types. |
| `otis_ai.update_spatial_map` | Connect or disconnect two physical rooms in the spatial topology. | None. |
| `otis_ai.generate_floorplan` | Synthesize an interactive vector SVG floor plan from spatial graph and walkthrough video. | Returns path to generated SVG and card YAML. |
| `otis_ai.generate_theme` | Synthesize and write custom theme definitions into `/config/themes/otis_<theme_name>.yaml` from prompts or presets. | Returns theme key, colors preview, file path, and CSS definition. |
| `otis_ai.apply_theme` | Live activate a Home Assistant theme without restarting. | Returns success status. |
| `otis_ai.list_themes` | List all discovered Otis custom themes with color swatches and style properties. | Returns array of theme profiles. |
| `otis_ai.delete_theme` | Remove a custom theme file from `/config/themes/` and reload frontend themes. | Returns success status. |
| `otis_ai.run_sentinel_watchdog` | Run comprehensive Otis Sentinel telemetry audit across climate, battery, security, and integration nodes. | Returns active anomalies list and count. |
| `otis_ai.remediate_anomaly` | Execute 1-click self-healing remediation for a detected Sentinel anomaly. | Returns execution status and remaining anomalies. |
| `otis_ai.get_sentinel_telemetry` | Retrieve live Sentinel anomaly monitoring status and remediation history. | Returns active anomalies and counts. |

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

### YAML Example:
```yaml
action: otis_ai.get_capability_map
response_variable: otis_capabilities
```

---

## 3. Service: `otis_ai.get_suggestions`

Retrieves all active proactive recommendations discovered by the background engine.

### YAML Example:
```yaml
action: otis_ai.get_suggestions
response_variable: pending_suggestions
```

---

## 4. Service: `otis_ai.apply_suggestion`

Executes a recommendation discovered by Otis AI. This performs atomic file modification (with timestamped pre-flight backup) and triggers dynamic configuration reloads.

### Parameters:
* `suggestion_id` *(string, required)*: The unique ID string of the suggestion (found in the suggestion payload or card feed).

### YAML Example:
```yaml
action: otis_ai.apply_suggestion
data:
  suggestion_id: "habit_morning_coffee_routine"
```

---

## 5. Service: `otis_ai.get_spatial_map`

Returns the active physical room adjacency topology graph, including all room nodes, edge connections, and transition types (`door`, `open`, `hallway`, `stairs`).

### YAML Example:
```yaml
action: otis_ai.get_spatial_map
response_variable: spatial_graph
```

---

## 6. Service: `otis_ai.update_spatial_map`

Creates or removes a physical connection between two rooms in your home.

### Parameters:
* `area_1` *(string, required)*: First room ID or name (e.g. `'foyer'`).
* `area_2` *(string, required)*: Second room ID or name (e.g. `'great_room'`).
* `connected` *(boolean, default: `true`)*: Whether the areas are connected.
* `connection_type` *(select: `door`, `open`, `hallway`, `stairs`, default: `open`)*: Physical transition type.

### YAML Example:
```yaml
action: otis_ai.update_spatial_map
data:
  area_1: "foyer"
  area_2: "study"
  connected: true
  connection_type: "door"
```

---

## 7. Service: `otis_ai.generate_floorplan`

Triggers vector SVG floor plan compilation using your spatial adjacency graph, floor registry, and processed walkthrough video data.

### Parameters:
* `theme` *(select: `cyberpunk`, `blueprint`, `emerald`, default: `cyberpunk`)*: Visual color aesthetic for the floor plan.
* `output_path` *(string, default: `'www/otis_floorplan.svg'`)*: Destination path relative to Home Assistant `/config`.
* `video_path` *(string, optional)*: Path to an uploaded walkthrough video to extract room callouts.

### YAML Example:
```yaml
action: otis_ai.generate_floorplan
data:
  theme: "blueprint"
  output_path: "www/otis_floorplan.svg"
```

---

## 8. Service: `otis_ai.update_floorplan_layout`

Persists repositioned device marker badges and modified room boundary coordinates directly back into the SVG blueprint markup and spatial metadata.

### Parameters:
* `badges` *(list of objects, optional)*: List of badges with `entity_id`, `x`, and `y` coordinates.
* `rooms` *(list of objects, optional)*: List of rooms with `id`, `x`, `y`, `width`, `height`, or polygon `points`.
* `svg_path` *(string, default: `'www/otis_floorplan.svg'`)*: Path to target SVG relative to config.

### YAML Example:
```yaml
action: otis_ai.update_floorplan_layout
data:
  badges:
    - entity_id: "light.foyer_lights"
      x: 520
      y: 460
  rooms:
    - id: "foyer"
      x: 450
      y: 400
      width: 180
      height: 160
      name: "Grand Foyer"
```

---

## 9. Service: `otis_ai.generate_theme`

Generates custom Home Assistant theme definitions directly into `/config/themes/otis_<theme_name>.yaml` from collaborative natural language prompts or master presets, immediately triggering `frontend.reload_themes`.

### Parameters:
* `prompt` *(string, required)*: Natural language styling instruction (e.g. `'Glowing neon cyan and magenta dark mode with 16px rounded cards'`).
* `name` *(string, optional)*: Display name for the theme.
* `base_palette` *(string, optional)*: Master preset baseline (`cyberpunk`, `midnight_slate`, `oled_black`, `sunset_amber`, `emerald_luxury`, `nordic_frost`, `high_contrast`).
* `dark_mode` *(boolean, default: true)*: Whether the theme is dark or light mode.
* `border_radius` *(string, optional)*: Border radius override (e.g. `'16px'`, `'8px'`, `'0px'`).
* `glow_effect` *(boolean, optional)*: Injects neon/luminous box-shadow borders.
* `apply_immediately` *(boolean, default: false)*: Immediately activate across Home Assistant frontend.

### YAML Example:
```yaml
action: otis_ai.generate_theme
data:
  prompt: "Glowing neon cyan with midnight glass cards and 14px rounded corners"
  name: "Cyber Neon Glass"
  base_palette: "cyberpunk"
  apply_immediately: true
```

---

## 9. Service: `otis_ai.apply_theme`

Instantly switches the active Home Assistant frontend theme live without a restart.

### Parameters:
* `name` *(string, required)*: Theme identifier (e.g. `'otis_cyberpunk'`, `'otis_midnight_slate'`).
* `mode` *(select: `dark`, `light`, `auto`, optional)*: Theme display mode.

### YAML Example:
```yaml
action: otis_ai.apply_theme
data:
  name: "otis_midnight_slate"
```

---

## 10. Service: `otis_ai.list_themes`

Returns all custom Otis themes found in `/config/themes/` along with color swatches and style properties.

### YAML Example:
```yaml
action: otis_ai.list_themes
response_variable: otis_themes
```

---

## 11. Service: `otis_ai.delete_theme`

Deletes an Otis theme YAML file from `/config/themes/` and reloads the frontend theme registry.

### YAML Example:
```yaml
action: otis_ai.delete_theme
data:
  name: "otis_old_theme"
```

---

## 12. Service: `otis_ai.run_sentinel_watchdog`

Runs an on-demand Otis Sentinel telemetry scan across climate short-cycling, runaway temperature deltas, battery health depletion, stuck perimeter locks/garages (> 60m), and failed integrations.

### YAML Example:
```yaml
action: otis_ai.run_sentinel_watchdog
response_variable: sentinel_report
```

---

## 13. Service: `otis_ai.remediate_anomaly`

Executes atomic 1-click self-healing remediation for an active Sentinel anomaly (e.g., auto-locking doors, closing garages, reloading failed integration config entries, adjusting runaway thermostat targets).

### Parameters:
* `anomaly_id` *(string, required)*: Identifier of the anomaly to remediate.
* `action` *(string, optional)*: Remediation action override (`secure_perimeter_entity`, `reload_config_entry`, `adjust_climate_target`, `notify_battery_replacement`, `dismiss`).

### YAML Example:
```yaml
action: otis_ai.remediate_anomaly
data:
  anomaly_id: "sentinel_lock_unsecured_lock.front_door"
```

---

## 14. Service: `otis_ai.get_sentinel_telemetry`

Retrieves currently active Sentinel anomalies, severity classifications, and remediation history.

### YAML Example:
```yaml
action: otis_ai.get_sentinel_telemetry
response_variable: sentinel_telemetry
```

---

## 15. Service: `otis_ai.ignore_sentinel_alert`

Mutes a specific Sentinel alert or an entire alert category (e.g., `battery`, `offline_node`) so that it no longer appears in the Proactive Feed. Persisted across Home Assistant restarts in `.storage/otis_ai_sentinel_prefs`.

### Parameters:
* `anomaly_id` *(string, optional)*: Specific anomaly ID to mute.
* `category` *(string, optional)*: Alert category to mute (`battery`, `offline_node`).
* `all_in_category` *(boolean, optional)*: When true, mutes all current and future alerts in that category.

### YAML Example:
```yaml
action: otis_ai.ignore_sentinel_alert
data:
  category: "battery"
  all_in_category: true
```

---

## 16. Service: `otis_ai.create_command_center`

Creates or updates the non-admin **User Command Center Dashboard** (`/command-center`). Designed for family members and standard User role accounts, it connects Studios (Floor Plan, Media, Security, Climate) and Room views with `require_admin: false` and zero exposure to AI assistant or blueprint editor controls.

### YAML Example:
```yaml
action: otis_ai.create_command_center
```

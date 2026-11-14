# 🛡️ Diagnostics, System Health & Maturity Scoring

Otis AI Companion includes an autonomous system diagnostics engine that calculates a comprehensive **Smart Home Maturity Score**, enforces **pre-flight safety gates**, and monitors system health to protect against bootloops and database corruption.

---

## 📊 Smart Home Maturity Score (0–100)

The **Smart Home Maturity Score** measures how well-architected, unified, and resilient your Home Assistant installation is. It evaluates 5 core dimensions, each weighted equally:

> [!NOTE]
> **📸 Screenshot Placeholder — The **Smart Home Maturity Score** measures how well-architected, unified, and re**  
> *Replace with an updated v0.4.0 screenshot of this view.*

| Dimension | Score | Key Metrics Evaluated |
| :--- | :---: | :--- |
| 🗺️ **Spatial Architecture** | **20 / 20** | Areas mapped, zero unassigned devices, floor registry linked, spatial graph. |
| 🧹 **Entity & Log Hygiene** | **18 / 20** | Zero orphaned entities, clean naming, recorder batch commit optimizations. |
| 🔄 **Automation Quality** | **19 / 20** | Queued modes, zero broken entity refs, no template errors, habit routines. |
| 🔒 **Security & Presence** | **19 / 20** | Alarmo perimeter, lock/garage sync, bedtime arming, away detection. |
| 🔊 **Media & Audio Topology** | **18 / 20** | Presence speaker routing, matrix idle guards, cinema coordination. |

### 1-Click Area Auto-Assignment (`auto_assign_areas`)
When unassigned devices or entities are discovered, Otis AI uses entity name tokens and parent device relationships to propose 1-click area assignments, instantly boosting your Spatial Maturity score.

---

## 🧹 Orphan Entity Detection & Safe Cleanup

Over time, adding and removing integrations, blueprints, or testing devices leaves orphaned entity records in Home Assistant's Entity Registry (`core.entity_registry`):

### How Otis AI Identifies True Orphans:
* **Registration Check**: The entity exists in `core.entity_registry`, but its platform or integration is no longer active in Home Assistant.
* **State Check**: The entity reports `restored: true` or has no underlying device state.
* **Safety Protection**:
  > [!IMPORTANT]
  > **Offline Device Protection**  
  > Entities tied to an active, installed integration (`config_entry_id`) are **strictly protected** and never flagged as orphans, even if the physical device is temporarily powered off, sleeping (battery devices), or in setup retry.

### 1-Click Cleanup:
Orphaned entities appear in the Proactive Feed with a single **Clean Up Orphans** button (`action_type: "cleanup_orphans"`), which purges invalid registry entries cleanly without needing manual JSON edits.

> [!NOTE]
> **📸 Screenshot Placeholder — Orphaned entities appear in the Proactive Feed with a single **Clean Up Orphans***  
> *Replace with an updated v0.4.0 screenshot of this view.*

---

## 🛡️ Pre-Flight Health Gates & Safe Upgrades

Before performing updates, modifying YAML files, or running heavy maintenance jobs, Otis AI runs automated safety checks:

### 1. Disk Space Verification
* Checks available free disk space on the primary volume.
* Enforces a minimum **10 GB** threshold. If storage is constrained, upgrade actions and floor plan video uploads are blocked with clear warnings.

### 2. SQLite Database Integrity & Lock Auditing
* Scans `home-assistant_v2.db` for uncommitted table locks, WAL journal backlog, or corrupted index nodes.
* Protects against running operations during heavy database compaction or migrations.

### 3. Backup Provider Detection
* Verifies that pre-upgrade backups are active. Automatically recognizes:
  - Native Home Assistant backup configuration in `.storage/backup`.
  - Cloud and remote backup integrations: `pcloud_backup`, `google_drive_backup`, `samba_backup`, `auto_backup`, `onedrive`.

---

## 🛡️ Otis Sentinel: Continuous Watchdog & Proactive Self-Healing

**Otis Sentinel** (`sentinel_manager.py`) provides continuous telemetry anomaly monitoring, automated self-healing, and proactive notifications across 8 critical domains:

1. **Climate Short-Cycling & Extreme Runaway Deltas**: Detects rapid compressor cycling (< 4m) or extreme divergence (> 25°) between ambient sensor readings and thermostat targets to avoid HVAC compressor damage.
2. **Battery Depletion Watchdog**: Monitors battery percentages, alerting at **Critical** (<= 10%) and **Low** (<= 20%) before key sensors or door locks drop offline unexpectedly, with 1-click persistent reminder notifications (`notify_battery_replacement`).
3. **Security Perimeter Watchdog**: Detects smart locks left unlocked or garage doors left open for > 60 minutes, generating instant 1-click **Secure Perimeter** cards.
4. **Failed Integration Detection**: Automatically audits `config_entries` for `SETUP_ERROR` or `SETUP_RETRY` states and provides 1-click live reloads without Home Assistant restarts.
5. **Unresponsive BLE Proxies & Bluetooth Adapters**: Detects offline or disconnected ESPHome BLE proxies, Shelly Bluetooth gateways, and Bluetooth dongles. Automatically identifies matching hardware restart buttons (`button.<node>_restart`) or config entries and executes 1-click self-healing restart (`restart_ble_proxy`).
6. **Runaway & Stuck Actuators**: Detects runaway lights, bathroom exhaust fans, and non-critical switches left ON continuously for excessive durations (> 90m for fans, > 120m for lights) while strictly excluding critical infrastructure (servers, UPS, refrigerators, PoE switches, network hardware). Offers 1-click `turn_off_stuck_actuator` auto-off remediation.
7. **Zigbee & Z-Wave Mesh Routing Health**: Audits mesh health for dead or unresponsive Zigbee and Z-Wave routing nodes (`is_failed`, `node_status: dead`, offline mains routers) with 1-click self-healing ping/heal actions (`heal_mesh_node`).
8. **Offline Infrastructure Nodes**: Identifies unavailable switches, access points, and media players.

### ⚡ 1-Click Self-Healing Remediation & Automated Healing Pipeline
- **Proactive Feed 1-Click Buttons**: All detected anomalies surface at the top of the **Proactive Feed** in the Companion Card with contextual action buttons:
  - `🔒 Secure Perimeter`: Invokes `lock.lock` or `cover.close_cover`
  - `❄️ Adjust Temperature`: Restores safe delta to runaway climate targets
  - `🔄 Reload Integration`: Re-triggers config entry setup without restarting Core
  - `🔄 Restart Proxy`: Presses ESPHome node restart button or reloads BLE entry
  - `⚡ Turn Off`: Automatically powers down runaway lights/fans left unattended
  - `📡 Ping / Heal Node`: Dispatches Z-Wave ping or Zigbee diagnostic frame
  - `🔔 Notify Reminder`: Creates persistent notification reminders for low batteries
- **Automated Self-Healing (`auto_remediate: true`)**:
  When invoked via automation, script, or voice command, `otis_ai.run_sentinel_watchdog` with `auto_remediate: true` automatically executes safe self-healing remediations during the scan without requiring manual tap confirmation.
- **Conversational Assist & Voice Intents**:
  Residents can use natural voice or text in Assist / Co-Pilot chat:
  - *"Run sentinel watchdog"* / *"Audit system anomalies"*
  - *"Remediate anomalies"* / *"Fix sentinel alerts"* / *"Heal network"* / *"Auto heal system"*

### 4. Supervisor Safe Rollback & Bootloop Watchdog
* When updates are applied, Otis AI monitors Home Assistant startup logs for 5 minutes.
* If a fatal bootloop or critical component crash is detected, the integration can trigger an emergency rollback to the latest pre-flight backup snapshot.

---

## 💻 Local Edge LLM Health & Benchmark Telemetry

Otis AI includes built-in diagnostic and benchmarking tools to evaluate local edge inference performance:

### 1. Endpoint Health Check (`otis_ai.test_local_llm`)
Queries local Ollama or OpenAI-compatible inference servers to verify server status, available models, and roundtrip ping latency:

```yaml
action: otis_ai.test_local_llm
data:
  url: "http://10.0.12.228:11434"
response_variable: health_result
```

Example Telemetry Response:
```json
{
  "status": "online",
  "provider": "ollama",
  "latency_ms": 4.8,
  "url": "http://10.0.12.228:11434",
  "models": ["qwen2.5:1.5b"],
  "active_model": "qwen2.5:1.5b",
  "model_ready": true
}
```

> [!NOTE]
> **📸 Screenshot Placeholder — "model_ready": true**  
> *Replace with an updated v0.4.0 screenshot of this view.*

### 2. Inference Benchmark (`otis_ai.benchmark_local_llm`)
Executes a standardized smart home reasoning prompt against the local model, capturing throughput (tokens/second), generation latency, and output tokens:

```yaml
action: otis_ai.benchmark_local_llm
data:
  model: "qwen2.5:1.5b"
response_variable: benchmark_result
```

Example Benchmark Metrics:
```json
{
  "success": true,
  "model": "qwen2.5:1.5b",
  "provider": "ollama",
  "tokens_per_sec": 33.5,
  "total_duration_s": 1.24,
  "eval_count": 42
}
```

> [!NOTE]
> **📸 Screenshot Placeholder — "eval_count": 42**  
> *Replace with an updated v0.4.0 screenshot of this view.*

---

## 📡 Autonomous Self-Healing Mesh Networking (Phase 6)

Otis AI continuously audits Zigbee (ZHA and Zigbee2MQTT), Z-Wave JS, and Thread/Matter mesh topologies. It parses routing neighbor tables, evaluates Link Quality (LQI) and signal strength (RSSI), detects dead/unresponsive nodes, and calculates an overall **Mesh Health Score (0–100%)**.

### Telemetry Sensor: `sensor.otis_mesh_health`
* **State**: `healthy` (90–100%), `degraded` (60–89%), `critical` (< 60%), or `no_mesh_detected`.
* **Attributes**:
  * `health_score`: Real-time score based on dead nodes (-20 pts) and marginal links (-5 pts).
  * `total_nodes`: Total mesh nodes discovered across all radio stacks.
  * `dead_nodes_count`: Count of dead/unresponsive nodes.
  * `marginal_nodes_count`: Count of nodes with LQI < 50 or RSSI < -80 dBm.
  * `dead_nodes`: List of affected node names/IDs.
  * `protocols`: Detected protocols (`zwave_js`, `zigbee`, `thread`).
  * `recent_healings`: History of recent self-healing actions.

### Autonomous Remediation (`otis_ai.heal_mesh_node`)
When dead or degraded nodes are detected, Otis AI automatically surfaces proactive healing cards in Lovelace with 1-click `📡 Heal Mesh Node` actions to trigger protocol-tailored pings, route repairs, and Z-Wave rebuilds.

---

## 🐙 HA Core Log Monitor & GitHub Device-Flow Issue Reporter (Phase 5)

Otis AI Companion monitors Home Assistant Core logs and memory diagnostic records to distinguish between **self-healing transient network conditions** and **actionable integration bugs**:

### 1. Classification & Diagnostics
* **Self-Healing Notices**: Transient connection drops, handshake 403s, and network retry loops (e.g. `ClientConnectorError`, `TimeoutError`, device reconnection retry). These are tagged as self-healing and suppressed from bug reports.
* **Actionable Integration Bugs**: Unhandled Python exceptions, crash traces (`Traceback`), and component setup failures (`AttributeError`, `TypeError`, `KeyError`, etc.). These are surfaced in the Proactive Feed with a **🚀 Report to GitHub** button.

### 2. Privacy-First Automated Sanitization
Before diagnostics ever leave your Home Assistant server, Otis AI strips:
* Private internal IPv4 addresses (`10.x.x.x`, `192.168.x.x`, `172.16-31.x.x` replaced with `[LOCAL_IP]`)
* MAC addresses (`[LOCAL_MAC]`)
* Access tokens, API keys, and Bearer authentication tokens (`[REDACTED_TOKEN]`)
* User passwords and secrets (`[REDACTED]`)
* Email addresses (`[REDACTED_EMAIL]`)
* Local filesystem usernames (`/home/<user>/...` normalized to `/config/...`)

### 3. GitHub Device Flow Verification Modal
Users authenticate directly through GitHub's standard OAuth Device Flow without managing Personal Access Tokens:
1. User clicks **🚀 Report to GitHub** in the Proactive Feed.
2. An interactive verification modal opens showing the target repository, title, and sanitized markdown report.
3. User clicks **⚡ Continue to GitHub Verification**.
4. A one-time device code (e.g., `WDJB-MJHT`) is displayed with a 1-click **📋 Copy Code** button and direct link to `github.com/login/device`.
5. The card polls Home Assistant's authenticated `/api/otis_ai/issue_reporter` endpoint, which creates the sanitized issue immediately upon GitHub authorization.

### 4. Proactive Feed Issue Status Tracking
All reported bugs are saved to persistent storage (`.storage/otis_ai_tracked_issues`). Otis AI displays a live tracking card in the Proactive Feed:
* Live status badges: `🟢 OPEN` or `🟣 CLOSED` (refreshed automatically from GitHub).
* **🔗 View on GitHub** button opening the issue in a new browser tab.
* **✕ Dismiss Tracking** button to dismiss completed issues from the feed.

### 5. Assist Co-Pilot Live System Log Audit
Administrators can ask Otis directly in the **Assist Co-Pilot** chat (e.g., *"Look at my current HA logs and let me know what items need to be addressed"* or *"Analyze my home assistant logs for any issues that need to be fixed"*). Otis verifies administrator permissions, inspects the live `system_log` buffer via `LogMonitor.async_summarize_logs_for_copilot()`, and returns a sanitized breakdown of integration bugs, errors/warnings, and transient self-healing notices.




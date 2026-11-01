# 🛡️ Diagnostics, System Health & Maturity Scoring

Otis AI Companion includes an autonomous system diagnostics engine that calculates a comprehensive **Smart Home Maturity Score**, enforces **pre-flight safety gates**, and monitors system health to protect against bootloops and database corruption.

---

## 📊 Smart Home Maturity Score (0–100)

The **Smart Home Maturity Score** measures how well-architected, unified, and resilient your Home Assistant installation is. It evaluates 5 core dimensions, each weighted equally:

<!-- IMAGE PLACEHOLDER: [Smart Home Maturity Scorecard display showing circular 94/100 score gauge with drill-down dimension breakdown and recommendations] -->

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

<!-- IMAGE PLACEHOLDER: [Orphan Entity Cleanup suggestion card in the Lovelace card showing discovered stale entities with 'Clean Up Orphans' button] -->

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

## 🛡️ Otis Sentinel: Continuous Watchdog & 1-Click Self-Healing

Starting in **v1.5.9**, **Otis Sentinel** (`sentinel_manager.py`) provides continuous telemetry anomaly monitoring and proactive self-healing across 5 critical domains:

1. **Climate Short-Cycling & Extreme Runaway Deltas**: Detects rapid compressor cycling (< 4m) or extreme divergence (> 25°) between ambient sensor readings and thermostat targets to avoid HVAC compressor damage.
2. **Battery Depletion Watchdog**: Monitors battery percentages, alerting at **Critical** (<= 10%) and **Low** (<= 20%) before key sensors or door locks drop offline unexpectedly.
3. **Security Perimeter Watchdog**: Detects smart locks left unlocked or garage doors left open for > 60 minutes, generating instant 1-click **Secure Perimeter** cards.
4. **Failed Integration Detection**: Automatically audits `config_entries` for `SETUP_ERROR` or `SETUP_RETRY` states and provides 1-click live reloads without Home Assistant restarts.
5. **Offline Infrastructure Nodes**: Identifies unavailable switches, access points, and media players.

### ⚡ 1-Click Self-Healing Remediation
All detected anomalies surface with high priority at the top of the **Proactive Feed** in the Companion Card. Tapping **Apply with 1-Click** executes the corresponding self-healing remediation (e.g. `lock.lock`, `cover.close_cover`, `config_entries.async_reload`, or setting safe climate targets).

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

<!-- IMAGE PLACEHOLDER: [Developer Tools Service call output showing otis_ai.test_local_llm returning online status, 4.8ms latency, and discovered Ollama models] -->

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

<!-- IMAGE PLACEHOLDER: [Developer Tools Service call output showing otis_ai.benchmark_local_llm displaying 33.5 tokens/sec throughput and latency metrics] -->

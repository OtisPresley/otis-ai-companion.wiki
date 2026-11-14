# ⚙️ Integration Configuration & Options Reference

This guide details all configuration settings, Options Flow parameters, AI failover cascades, and runtime heuristics available in **Otis AI Companion**.

---

## 🧭 Accessing the Options Flow

All integration options are managed dynamically via Home Assistant's UI without editing YAML configuration files.

To open the Options Flow:
1. Navigate to **Settings → Devices & Services**.
2. Locate the **Otis AI Companion** card.
3. Click the **Configure** button.

> [!NOTE]
> **📸 Screenshot Placeholder — 3. Click the **Configure** button.**  
> *Replace with an updated v0.4.0 screenshot of this view.*

---

## 🧠 AI Provider & Conversation Cascade

Otis AI integrates directly with Home Assistant's native `assist_pipeline` and `conversation` framework while offering autonomous multi-agent failover:

<p align="center">
  <img alt="AI Model Fallback Pipeline" src="https://raw.githubusercontent.com/wiki/OtisPresley/otis-ai-companion/images/ai-fallback-pipeline.png" width="850" />
</p>

### Automatic Agent Discovery & Streamlined Options Flow (`v0.2.2`):
* **Automatic Cloud & Edge Agent Discovery**: Otis AI automatically discovers, deduplicates, and ranks all installed Home Assistant conversation agents (`google_generative_ai`, `groq`, `open_router`, `openai_conversation`) alongside the native Local Edge AI (Ollama) instance—no manual agent selection in the Options Flow is required.
* **Streamlined Options Flow Parameters**:
  - `reasoning_timeout`: Maximum seconds Otis waits for LLM reasoning before cascading (`10s–300s`).
  - `local_llm_enabled`: Enable Local Edge LLM (`True` by default).
  - `local_llm_url`: Local LLM Server URL (auto-detects `http://local-otis-ollama:11434` when the Supervisor Add-on is active).
  - `local_llm_model`: Active Local LLM Model (e.g., `qwen2.5:3b` or `qwen2.5:1.5b`).
  - `local_max_tokens`: Maximum tokens for local edge model generation (`256–8192 tokens`, default `2048`).
  - `camera_stream_strategy`: Camera stream profile (`managed_proxy`, `high_efficiency`, `high_definition`).
  - `audio_follow_enabled`: Enable automatic room-to-room Audio Follow-Me handoff.

### Context Window Compaction & Groq HTTP 413 Prevention:
When using ultra-fast LLMs with tight request payload limits (such as Groq's 8k–128k context windows or free-tier rate limits), large smart home installations with hundreds of entities can exceed maximum request sizes. Otis AI implements multi-tiered context optimization:
* **Turn-Aware Spatial Injection**: Full spatial topology and entity registries are provided on Turn 1 to establish architectural understanding. On subsequent turns (`turn > 1`), Otis AI strips repetitive static registry dumps and injects a compact continuation prompt, preserving memory while reducing token payload by >80%.
* **Compacted Entity Representations**: Actuators and sensors are grouped by room archetype and domain rather than serialized as raw JSON objects, preventing Groq `HTTP 413 (Payload Too Large)` errors.
* **Dynamic User Rules Injection**: Behavioral rules (persona, tone, verbosity, autonomy gates, and quiet hours) are compiled into a compact, token-efficient system instruction block injected at the beginning of each conversation turn.

### Supported Conversation Providers & Setup:
| Provider | HA Integration Domain | Setup Notes & Endpoints | Free Tier / Cost |
| :--- | :--- | :--- | :--- |
| **Local Edge LLM (Ollama)** | Native in Otis AI | Point to local server (e.g. `http://10.0.12.228:11434`). Automatically discovers and adopts active models (e.g. `qwen2.5:1.5b`). | **100% Free & Offline** (30+ tok/sec) |
| **Google Generative AI** | `google_generative_ai` | Use `gemini-2.5-flash` or `gemini-1.5-flash` in integration settings. | **100% Free** (15 RPM / 1,500 RPD) |
| **Groq Cloud** | `groq` or `openai_conversation` | Add via Groq custom component or OpenAI Conversation (`https://api.groq.com/openai/v1`). Prune heavy toolsets (Frigate / ESPHome) to stay under 8,000 TPM. | **Generous Free Tier** (~250 tok/sec) |
| **OpenRouter** | `open_router` | Select `Free Models Router` (ID: `openrouter/free`) or `Google: Gemma 4 31B (free)`. Leave web search **off**. | **100% Free ($0.00/tok)** |
| **OpenAI Conversation** | `openai_conversation` | Native HA integration for GPT-4o / GPT-4o-mini. | Micro-cost (~$0.15 / M tokens) |
| **xAI (Grok)** | `openai_conversation` | Add via **OpenAI Conversation** in HA; Base URL: `https://api.x.ai/v1`. | Standard API usage |

> [!IMPORTANT]
> **Free Tier Quota Optimization Guidelines**  
> * **Google Generative AI**: Avoid experimental or unbilled preview models (such as `gemini-3.6-flash`), which Google caps at **20 requests per day**. Standard `gemini-2.5-flash` and `gemini-1.5-flash` provide a generous **1,500 requests per day** on the free tier.
> * **Groq 8,000 TPM Free Limit**: Groq enforces an 8,000 Tokens Per Minute limit on its free tier. Uncheck heavy tool exposures (such as Frigate or ESPHome MCP) under *Settings → Devices & Services → Groq* to prevent `HTTP 413 (Payload Too Large)` errors.
> * **OpenRouter**: Set API key Credit Limit to `$0` or `No Limit` (account balance can be $\$0.00$) and keep **Web Search set to "off"** to avoid pay-per-search plugin fees.

> [!NOTE]
> **📸 Screenshot Placeholder — > * **OpenRouter**: Set API key Credit Limit to `$0` or `No Limit` (account bala**  
> *Replace with an updated v0.4.0 screenshot of this view.*

---

## 💻 Local Edge LLM (Tier-1 Zero-Cloud Intelligence)

Otis AI Companion includes a dedicated local inference manager (`local_llm.py`) providing zero-latency, private, offline-first smart home reasoning:

* **Supported Backends**:
  - **Ollama**: Connects natively to `/api/tags` and `/api/generate`.
  - **OpenAI-Compatible**: Connects to `/v1/models` and `/v1/chat/completions` (vLLM, LocalAI, LM Studio, Ollama).
* **Automatic Model Discovery & Auto-Adoption**:
  - During health check pinging, Otis queries the server's registered models list.
  - If the configured model is absent or set to default, Otis **dynamically adopts the active installed model** (e.g. `qwen2.5:1.5b`), logging the discovery and setting `model_ready = true` without manual user intervention.
* **Diagnostics & Benchmarking**:
  - `otis_ai.test_local_llm`: Returns roundtrip ping latency (ms) and installed model catalogs.
  - `otis_ai.benchmark_local_llm`: Measures generation throughput (tokens/sec) and latency against a standardized smart home reasoning prompt.

---

## 📹 Vendor-Agnostic Camera Stream Architecture

Camera streams are managed via 100% vendor-agnostic strategies in the Options Flow:

* **Strategies**:
  - `managed_proxy`: Preferred for systems with streaming proxies (e.g. go2rtc, WebRTC, UniFi, Frigate proxy streams) with automatic fallback to high-efficiency sub-streams.
  - `high_efficiency`: Directs mobile devices and wall panels to low-bandwidth sub-streams (`sub`, `fluent`, `low`).
  - `high_definition`: Directs desktop browsers and high-resolution tablets to main streams (`main`, `clear`, `hd`).
* **Robot Vacuum Map Camera Filtering**:
  - Automatically identifies and filters out robot vacuum cleaner map streams via entity-registry device domain association (`domain == "vacuum"`), preventing vacuum maps from being misclassified as perimeter cameras.

> [!NOTE]
> **📸 Screenshot Placeholder — Automatically identifies and filters out robot vacuum cleaner map streams via en**  
> *Replace with an updated v0.4.0 screenshot of this view.*

> [!NOTE]
> **Groq & xAI Configuration**: Home Assistant does not have dedicated named integrations for Groq or xAI. Because both providers offer 100% OpenAI-compatible API specifications, they are integrated directly into Home Assistant using the native **OpenAI Conversation** integration (or the HACS **Extended OpenAI Conversation** integration) by specifying their respective Base URLs.

---

## 💾 Backup Detection & System Protection

Otis AI actively monitors system backup health to avoid redundant recommendations and protect the instance prior to upgrades:

* **Automatic Detection**:
  - Checks `.storage/backup` for `automatic_backups_configured: true` or active backup `agents`.
  - Scans installed integrations for verified backup providers (`pcloud_backup`, `google_drive_backup`, `samba_backup`, `auto_backup`, `onedrive`).
* **Suppression Rule**: If an active automated backup system is detected, the proactive suggestion for "Configure Nightly Backups" is automatically suppressed to eliminate UI noise.
* **Pre-Flight Health Gate**:
  - Before applying system updates or structural automations, Otis AI verifies that disk free space exceeds **10 GB** and validates that no uncommitted SQLite locks or corrupted database tables exist in `home-assistant_v2.db`.

---

## 🔄 Habit Mining & Discovery Thresholds

The background habit mining engine scans historical binary sensor and state transitions to propose smart routines:

* **Analysis Window**: Time span queried from recorder history (default: `14 days`).
* **Minimum Confidence Threshold**: Minimum recurring pattern frequency before surfacing a proposal in the Proactive Feed (default: `80%`).
* **Actuator Verification**: Enforces that any routine must include at least one controllable actuator (`light`, `switch`, `media_player`, `climate`, `cover`, `lock`, `fan`). Sensor-only sequences (e.g., motion sensor triggering another motion sensor) are rejected.
* **Perimeter Coherence Gate**: Rejects cross-house or opposite-perimeter pairings (e.g., motion at `backyard` triggering an action on `frontdoor`) to ensure proposed automations represent genuine physical habits.

---

## 🏛️ Floor Registry & Area Sync

* **Floor Registry Discovery**: Discovers native Home Assistant floors registered under `core.floor_registry`.
* **Sync HA Floors (`action_type: "sync_ha_floors"`)**: Automatically maps detected areas to their registered floors, ensuring the multi-floor SVG generator and spatial graph reflect your home's physical layout.
* **Area Archetype Normalization**: Uses regex token matching to normalize room slugs (e.g. `amy_s_office` → archetype `office`, `living_room_rear` → archetype `living`) so standard spatial rules apply regardless of naming quirks.

---

## 🧹 Entity Filtering & Hygiene

To maintain a responsive dashboard and prevent registry bloat:

* **Active Entity Gate**: Disabled entities (`disabled_by is not None`), `unknown` entities, and `unavailable` devices are excluded from dashboard templates and proactive recommendations.
* **Orphan Protection**:
  - Entities belonging to installed, active config entries (`config_entry_id`) are protected from orphan pruning, even if temporarily offline or in a setup retry state.
  - Prevents accidental deletion of sleeping Zigbee/Z-Wave devices or battery sensors with long polling intervals.

---

### Runtime Options & Multi-Language Support (v0.4.0)

* **Live Options Reload**: Updating `local_llm_url`, `local_llm_model`, `local_max_tokens`, `reasoning_timeout`, or `audio_follow_enabled` in **Settings → Devices & Services → Otis AI Companion → Configure** applies immediately via `_async_update_listener` without requiring a Home Assistant restart.
* **Optional Gemini API Key**: Configure `gemini_api_key` directly in Options Flow for multimodal camera bounding-box and walkthrough analysis.
* **10-Language UI Translations**: Config Flow and Options Flow strings are localized in `en`, `de`, `es`, `fr`, `it`, `nl`, `pl`, `zh`, `zh-Hans`, and `zh-Hant`.

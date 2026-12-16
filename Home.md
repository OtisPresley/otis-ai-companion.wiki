# 🤖 Otis AI Companion Documentation

<div align="center">
  > [!NOTE]
> **📸 Screenshot Placeholder — 🤖 Otis AI Companion Documentation**  
> *Replace with an updated v0.4.0 screenshot of this view.*
  
  > [!NOTE]
> **📸 Screenshot Placeholder — 🤖 Otis AI Companion Documentation**  
> *Replace with an updated v0.4.0 screenshot of this view.*
  
  > [!NOTE]
> **📸 Screenshot Placeholder — 🤖 Otis AI Companion Documentation**  
> *Replace with an updated v0.4.0 screenshot of this view.*

</div>

Welcome to the comprehensive user guide and reference manual for **Otis AI Companion**—an autonomous smart home co-pilot, spatial intelligence engine, and self-healing system administrator for **Home Assistant**.

This wiki is your complete documentation for:
- 🧠 The **Otis AI Home Assistant Integration** (`custom_components/otis_ai`)
- 🎛️ The custom **Otis Companion Lovelace Card** (`otis-companion-card.js`)
- 🗺️ The **Spatial Adjacency Graph & Vector Floor Plan Engine**
- 🛡️ The **Otis Sentinel Watchdog & Self-Healing Engine**
- ⚡ The **Dynamic Macro Orchestrator & Assist Pipelines**
- 🔊 The **Presence-Aware Audio & Speaker Routing Architecture**
- ⚡ The **Energy & Predictive Load Orchestration Studio**
- 👁️ The **Multi-Modal Vision & Presence Intelligence Subsystem**
- 🔄 The **Habit Mining, Behavioral Modeling & Circadian Curves Engine**
- 🌐 The **Autonomous Commissioning & Multi-Node Federation Hub**
- ⚙️ The **User Behavioral Rules & Persona Customization Engine**

---

## ✨ Core Highlights

- **🧠 Local System Broker & `<50ms` Assist Fast Paths (`v0.5.0`)**: Shared permission-scoped `LocalSystemBroker` grounding & `<broker_call>` tools for local/cloud/orchestrator agents, plus `<50ms` Assist Co-Pilot fast paths (Blueprint Audit, Media Now-Playing, Idle Media Cleanup, live `device_registry` Appliance Status, Direct Area Control).
- **🧺 Device-Centric Appliance Cards, Dashboard Restyler & Unified Canvases (`v0.5.0`)**: Discovery-driven composite `appliance_cards.py` across Room Views and Studios; `automation_architect.py`, `home_blueprint_auditor.py`, and `automation_categorizer.py`; unified `otis_ai.notify` (`notification_broker.py`) with `async_sign_path`; `dashboard_restyler.py` and unified `type: panel` canvases (`room_canvas.py`); and live `Dashboard & Layout` syncing.

Otis AI Companion replaces fragile Jinja2 templates, hardcoded entity mappings, and rigid automations with a local-first, proactive intelligence engine:

* 🗺️ **Zero-Hardcoding Spatial Graph & Canvas Editor (Phases 1 & 4)**: Discovers all areas, devices, and entities dynamically. Maintains a physical topological adjacency graph with Breadth-First Search (BFS) pathfinding between rooms. Full visual canvas editor (`mode: "floorplan_studio"`) with dynamic SVG matrix transforms (`getScreenCTM()`), dual `ResizeObserver`, drag-and-drop pin repositioning, interactive boundary resizing, **architectural door swing orientation arcs, and exterior window symbol synthesis**.
* 🎥 **Multi-Clip Video Walkthrough Pipeline**: Ingests single or multi-clip smartphone walkthrough videos in sequence with continuous audio extraction, Gemini room transition transcription, and unified SVG floor plan compilation.
* 💻 **Local LLM & Native Otis Edge AI Supervisor Add-on (`v0.3.4`)**: Dedicated `LocalLLMManager` plus bundled Home Assistant Supervisor Add-on (`local_otis_ollama` at `http://local-otis-ollama:11434`, storing models in `/share/ollama/models`) and OpenAI-compatible endpoints (vLLM, LocalAI, LM Studio). Features hardware suitability assessment, 1-click Proactive Feed add-on store deep-link, and the **🧠 Local Edge AI (Ollama) & Add-on Control** GUI panel on the Capabilities tab.
* 🏛️ **HACS Default Catalog Compliance & Entity Platform Architecture (`v0.3.4`)**: Full compliance with Home Assistant Core developer standards and HACS Default Catalog inclusion criteria (PR 13059). All 12 telemetry sensors and switches are backed by canonical `sensor`, `binary_sensor`, and `switch` platform entities with official `DeviceInfo` and device registry association, zero unbacked phantom states, zero raw user YAML file mutations, strict storage isolation (`.storage/otis_ai*`), SVG & frontend XSS sanitization, non-blocking executor I/O, dynamic state audits, alias-free YAML generation, complete elimination of hardcoded entity IDs/fallbacks, and event bus secret scrubbing.
* 🛡️ **Autonomous Multi-Provider AI Discovery & Failover Cascade (`v0.3.0`)**: Automatically discovers, deduplicates, and ranks all installed conversation agents with intent-aware tool filtering (`select_relevant_tools`), budgeted context windows for local edge models, quoted target script prioritization, zero duplicate timeout retries, leak-free failure attribution, and instant grounded handlers for Home Assistant Core status, room telemetry, and Otis setup guides.
* 📹 **100% Vendor-Agnostic Camera Stream Architecture**: Completely integration-independent camera management with user-selectable strategies (`managed_proxy` with adaptive sub-stream fallback, `high_efficiency`, and `high_definition`). Generic robot vacuum map camera filtering via entity-registry device domain association (`domain == "vacuum"`).
* 🎨 **Dynamic AI Themes Studio (Phase 2 & v0.3.0)**: Natural language theme generator synthesizing modern CSS variables with instant zero-profile-switching live activation, live STT voice microphone input with animated waveform equalizer, and robust dark/light contrast. Intelligently scoped to active user profiles on subviews with full multi-user sync on the primary Command Center card.
* 🛡️ **Otis Sentinel Watchdog & Self-Healing (Phase 3)**: Continuous background telemetry watchdog monitoring battery depletion, short-cycling climate compressors, unattended garage doors, and failed integrations with 1-click atomic remediation.
* ⚡ **Dynamic Macro Orchestrator & Assist Pipelines (Phase 5)**: Multi-step atomic lifestyle macros (Movie Night, Goodnight, Party Mode, Lockdown) with prior state snapshotting, pre-flight safety gates, and 1-click state rollback.
* 🔊 **Voice Assist, Spatial Ducking & Dynamic Audio Follow-Me (Phase 6 & Roadmap Item 9)**: Continuous wake-word readiness and Assist pipeline coordination, spatial audio ducking across active media players during announcements, whisper / quiet voice mode adhering to user quiet hours volume constraints, and seamless multi-room audio follow-me routing across matrix amplifiers.
* ⚡ **Energy & Predictive Load Orchestrator (Phase 7)**: TOU tariff awareness, solar surplus utilization, battery/UPS storage monitoring, and tiered dynamic load shedding during grid peak hours.
* 👁️ **Multi-Modal Vision & Presence Intelligence (Phase 8)**: Multi-sensor room occupancy fusion combining mmWave radar, PIR, media playback, and micro-BLE beacons; RTSP camera stream deduplication and Gemini Vision anomaly detection.
* 🤖 **Multi-Agent Conversational Orchestration & Voice Satellites (Phase 9)**: Dynamic specialist persona orchestration (Executive Butler, Sentinel Security, Energy Architect, Spatial Media, Automation Engineer) with collaborative multi-agent synthesis, localized wake-words, and presence-fused spatial acoustic arbitration.
* 🌐 **Autonomous Home Commissioning & Multi-Node Federation (Phase 10)**: Zero-config heuristic spatial assignment for unassigned entities and multi-instance Home Assistant edge node synchronization with remote service orchestration.
* ⚙️ **User Behavioral Rules & Interactive Onboarding (Roadmap Item 7 & v0.3.0)**: Persistent persona engine (`rules_manager.py`) governing assistant personality (Concierge, Butler, Minimalist, Custom), conversational tone, response verbosity, autonomy safeguards (explicit deadbolt/alarm confirmations), quiet hours volume limiting, and custom household rules with dynamic prompt injection into Assist and prominent `⚙️ Rules` button in the AI Command Center header.
* 📱 **Modern Sections & Adaptive Dashboard Layout Pipeline (v0.3.0)**: Full pipeline support for user layout preferences across the Home Command Center (`/command-center`), all 5 Studios (Media, Security, Climate & Pool, Energy, Floor Plan), and all Room subviews. Decluttered room subviews eliminate redundant legacy cards while preserving native navigation and frosted glassmorphism cards.
* ⚡ **1-Click Clean Dashboard Regeneration & Conversational Intent**: Cleanly regenerate Command Center, Studios, and Rooms on demand via dedicated service (`otis_ai.regenerate_dashboards`), 1-click `⚡ Regenerate` UI buttons in the Companion Card launchpad and Rules tab, or spoken Assist commands (*"regenerate dashboards"*, *"rebuild command center"*), preserving user-added custom cards and custom subviews without stale view inheritance.
* 🛡️ **HACS-Compliant YAML Synthesis & Private Media Security (`v0.4.5`)**: Synthesizes clean, alias-free ready-to-import YAML snippets (for pasting in **Settings → Automations & Scenes → Edit in YAML**) without modifying raw user YAML files (`configuration.yaml`, `automations.yaml`, `scripts.yaml`, or `/config/blueprints/`). Walkthrough videos and floor plan SVGs are stored privately under `.storage/otis_ai/media` and served exclusively via authenticated `HomeAssistantView` routes (`/api/otis_ai/media/{filename}`).
* 🧑 **Standalone People, Pets & Guests Identity Intelligence (`v0.2.0`)**: Interactive room identity verification cards with live camera streams and Frigate/NVR detection snapshots (`👤 Resident`, `🕵️ Unknown Person`, `🦊 Unknown Animal`, `🚫 Not Person/Pet`), powering standalone multi-domain recommendations for pet-immune presence/security guards, personalized resident room comfort, guest hospitality lighting, and vision false-positive filtering.
* 🧊 **3D Isometric Floor Plan with Raised Glass Walls & Dashboard Sync (`v0.2.0`)**: Interactive 360° azimuth orbit, 30°–75° pitch incline, 0px–60px raised glass walls with full click-through room inspection, and 1-click `💾 Save 3D to Dashboard` rule synchronization.
* ⛅ **Command Center Home View Resilience**: Weather forecast (`weather.home`) and calendar agenda glance strip seamlessly integrated between Studios and Rooms. Automatic direct registry fallback and storage overwrite guards for all room and area subviews.
* 💬 **Grounded Assist AI Co-Pilot with Sub-15ms Local Telemetry Fast-Path (`v0.4.4`)**: Interactive multi-turn chat co-pilot (`otis_ai.chat`) with live entity registry anti-hallucination verification, deterministic `Otis Local Telemetry` fast-paths (<15ms, zero cloud calls) for room/whole-home counts, active/open/unlocked/unavailable/battery checks, room climate, weather, sunrise/sunset, household presence, and inventories, direct device control fast-paths (~80ms), alias-free YAML synthesis, and conversation agent attribution badges.
* 🐙 **HA Core Log Monitor & GitHub Device-Flow Issue Reporter (`v0.3.0`)**: Continuous in-memory log watchdog distinguishing self-healing transient drops from actionable integration bugs, automated multi-layered privacy sanitization (redacting private IPs, tokens, secrets, emails, paths), zero-token GitHub OAuth Device Flow modal verification (`github.com/login/device`), and live issue status tracking cards (`🟢 OPEN` / `🟣 CLOSED`) in the Proactive Feed.
* 🎵 **Agnostic Player-to-Service Platform Mapping & Media Studio (`v0.3.0`)**: Flexible physical input-to-upstream-player mapping with universal candidate player discovery (supporting Music Assistant, Alexa Media Player, VLC Telnet, Yamaha MusicCast Zone 2/3, Plex, Jellyfin, and all Home Assistant media players), in-card Music Assistant library browsing (Playlists, Radio, Artists, Albums), interactive station picker in Add Favorite, and unified frosted glassmorphism across all Command Center views.

> [!NOTE]
> **📸 Screenshot Placeholder — Agnostic Player-to-Service Platform Mapping & Media Studio (`v0.3.0`)**  
> *Replace with an updated v0.4.0 screenshot of this view.*

---

## 🧱 Architectural Overview

Otis AI Companion is architected as an asynchronous, non-blocking pipeline divided into specialized managers:

<p align="center">
  <img alt="Otis AI Architecture" src="https://raw.githubusercontent.com/wiki/OtisPresley/otis-ai-companion/images/system-architecture.png" width="850" />
</p>

---

## 🧭 Subsystem Summary

| Subsystem | Primary Python Module | Key Responsibilities |
| :--- | :--- | :--- |
| **Discovery & Maturity** | `__init__.py` (`DiscoveryEngine`) | Scans registries, calculates 0–100 maturity score, detects orphans, filters disabled/unavailable entities. |
| **Behavioral Rules & Persona** | `rules_manager.py` | Persists persona profiles, autonomy gates, quiet hours volume limiting, and dynamic prompt injection. |
| **Spatial Graph & Floorplan** | `spatial_manager.py`, `floorplan_parser.py` | Maps physical room adjacencies, processes video walkthroughs, renders interactive SVG floor plans. |
| **Themes Studio** | `theme_manager.py` | Natural language theme synthesizer, CSS variable generation, live profile theme application. |
| **Sentinel Watchdog** | `sentinel_manager.py` | Detects climate short-cycling, battery depletion, unsecured perimeter locks, and failing integrations. |
| **Macro Orchestrator** | `macro_manager.py` | Multi-step lifestyle pipelines, atomic state snapshotting, pre-flight safety checks, 1-click rollback. |
| **Audio & Voice Routing** | `audio_manager.py` | Presence-aware audio follow-me, matrix amplifier handoff, idle source release, `notify_router` TTS. |
| **Energy & Load Shedding** | `energy_manager.py` | TOU tariff period calculation, power telemetry, solar surplus tracking, tiered dynamic load shedding. |
| **Vision & Presence Fusion** | `vision_manager.py` | mmWave + PIR + media occupancy fusion, RTSP stream deduplication, Gemini Vision snapshot analysis. |
| **Habit Learning & Circadian** | `habit_manager.py` | Non-blocking SQLite recorder habit mining, bedtime deviation guards, circadian lighting curves. |
| **Autonomous Commissioning & Federation** | `commissioning_manager.py`, `federation_manager.py` | Zero-config spatial heuristics, parent device inheritance, multi-node HA edge sync, remote service RPC. |
| **Local Edge LLM Inference** | `local_llm.py` | Tier-1 zero-cloud Ollama/OpenAI-compatible inference, dynamic model discovery, auto-adoption, and benchmarking. |
| **Dashboard Management** | `dashboard_manager.py` | Generates User Command Center (`/command-center`) and Admin Otis AI (`/otis-ai`) with Studios and Room subviews; supports Modern Responsive Sections, dynamic nav button styles, calendar views, and clean 1-click regeneration. |
| **Frontend Lovelace Card** | `frontend/otis-companion-card.js` | Glassmorphic UI, voice recording visualizer, Markdown live preview, visual floor plan canvas editor. |

---

## 🚀 Quick Navigation

- **Get Started**: Follow the [Installation & Prerequisites](Installation) guide.
- **Configure Providers**: Learn about LLM and system options in [Integration Configuration](Integration-Configuration).
- **Customize Persona & Rules**: Configure household guidelines and quiet hours in [User Rules & Onboarding](User-Behavioral-Rules-and-Onboarding).
- **Create Your Floor Plan**: Record a walkthrough video using the [Spatial Topology & Floor Plan](Spatial-and-Floorplan) guide.
- **Understand Habit Mining**: Explore routine discovery in [Automation & Habit Mining](Automation-and-Habit-Mining).
- **Explore Energy Studio**: Read about TOU tariffs and load shedding in [Energy & Load Orchestration](Energy-and-Load-Orchestration).
- **Multi-Sensor Presence**: Read about occupancy fusion in [Vision & Presence Intelligence](Vision-and-Presence-Intelligence).
- **Auto-Commissioning & Federation**: Setup rooms and satellite nodes in [Autonomous Commissioning & Federation](Autonomous-Commissioning-and-Federation).
- **Master the Card**: Customize themes and visual properties in the [Otis Companion Lovelace Card](Lovelace-Card) guide.
- **Automate with Services**: Integrate Otis into scripts with the complete [Services Reference](Services).
- **What's New in v0.4.0**: 100% HACS Default Catalog compliance, 10-language UI translations, ES module Lovelace card architecture, dynamic area-driven floor plans, editable room labels/sub-labels, custom **🪜 + Stairs** / **⬜ + Box** features, and live walkthrough regeneration progress.

# 🎛️ Otis Companion Lovelace Card

> [!NOTE]
> **📸 Screenshot Placeholder — 🎛️ Otis Companion Lovelace Card**  
> *Replace with an updated v0.4.0 screenshot of this view.*

The **Otis Companion Lovelace Card** (`otis-companion-card.js`) is an interactive dashboard interface featuring consolidated single-pass frosted glassmorphism, instant `sessionStorage` + module-cached Studio/Room loading with background refresh, responsive navigation (`sleek_buttons`, `standard_grid`, `compact_pills`), layout density modes (`modern_sections`, `compact`, `classic`), real-time voice speech streaming, and vector SVG floor plan inspection.

---

## 🎨 Theme Presets & Styling

The card features 6 curated theme presets designed for different dashboard aesthetics:

| Theme Preset | Description | Visual Character |
| :--- | :--- | :--- |
| **`ha_native`** *(Default)* | Follows your active Home Assistant theme. | Seamlessly blends with light/dark system themes without jarring contrast. |
| **`cyberpunk`** | High-contrast dark cyberpunk aesthetic. | Glowing Cyan (`#00f0ff`) and Neon Purple (`#bf00ff`) accents on deep obsidian. |
| **`midnight`** | Deep navy and cobalt glass. | Muted cobalt blue (`#38bdf8`) with rich midnight navy frosted glass blur. |
| **`emerald`** | Matrix cyber forest. | Emerald green (`#10b981`) and cyber mint accents on dark charcoal. |
| **`sunset`** | Twilight amber and coral glow. | Warm amber (`#f59e0b`) and coral pink (`#f43f5e`) gradients. |
| **`light_frost`** | Crisp pearl white frosted glass. | Elegant frosted white glass with high readability for daytime wall tablets. |

<p align="center">
  > [!NOTE]
> **📸 Screenshot Placeholder — | **`light_frost`** | Crisp pearl white frosted glass. | Elegant frosted white g**  
> *Replace with an updated v0.4.0 screenshot of this view.*
  > [!NOTE]
> **📸 Screenshot Placeholder — | **`light_frost`** | Crisp pearl white frosted glass. | Elegant frosted white g**  
> *Replace with an updated v0.4.0 screenshot of this view.*
  > [!NOTE]
> **📸 Screenshot Placeholder — | **`light_frost`** | Crisp pearl white frosted glass. | Elegant frosted white g**  
> *Replace with an updated v0.4.0 screenshot of this view.*
  > [!NOTE]
> **📸 Screenshot Placeholder — | **`light_frost`** | Crisp pearl white frosted glass. | Elegant frosted white g**  
> *Replace with an updated v0.4.0 screenshot of this view.*
  > [!NOTE]
> **📸 Screenshot Placeholder — | **`light_frost`** | Crisp pearl white frosted glass. | Elegant frosted white g**  
> *Replace with an updated v0.4.0 screenshot of this view.*
  > [!NOTE]
> **📸 Screenshot Placeholder — | **`light_frost`** | Crisp pearl white frosted glass. | Elegant frosted white g**  
> *Replace with an updated v0.4.0 screenshot of this view.*
  > [!NOTE]
> **📸 Screenshot Placeholder — | **`light_frost`** | Crisp pearl white frosted glass. | Elegant frosted white g**  
> *Replace with an updated v0.4.0 screenshot of this view.*
</p>

---

## 🖥️ Full-Width Panel Mode Dashboard (`/otis-ai`)

When installed, Otis AI automatically generates a dedicated dashboard configured in **Panel Mode**:

```yaml
# Admin-only Panel Mode Dashboard definition
title: Otis AI
url: otis-ai
icon: mdi:robot-happy
require_admin: true
views:
  - title: Otis AI Companion
    path: companion
    panel: true
    type: panel
    theme_preset: ha_native
    cards:
      - type: custom:otis-companion-card
        theme_preset: ha_native
        max_suggestions: 10
        show_stats: true
        show_suggestions: true
        show_chat: true
```

> [!NOTE]
> In Panel Mode (`panel: true`), the card expands to fill 100% of the screen height and width without standard card margins, giving the interactive floor plan and chat view maximum screen real estate.

---

## 🧭 Interactive Tabs & Navigation

### 🚀 Studio & Room Subviews Launchpad
Located directly above the main tab bar, the card organizes navigation into dedicated visual rows:

* **First-Run Onboarding Banner**:
  * If user behavioral rules have not yet been customized, a prominent callout banner appears across the top of the card:
    > ⚙️ **Welcome to Otis AI Companion!** Customize Otis's persona, tone, quiet hours, and household rules to fit your home. `[ ✨ Set Up Rules ]`
  * Clicking the button opens the 4-tab interactive Onboarding & Rules wizard immediately.

* **Row 1 — Studios & Rules**:
  * 🎵 **Media Studio** (`/otis-ai/media`): Multi-zone matrix amplifier routing, upstream audio streamer bridges, and cinema displays.
  * 🛡️ **Security Center** (`/otis-ai/security`): Alarm panel controls, smart locks, garage doors, live cameras, and presence sensors.
  * 🏠 **Home Command Center** (`/command-center/home`): Dynamic **People & Pets** presence cards (with profile photos), **Studios** launchpad, **Schedule & Glance**, **Active Rooms** (presence-conditional), and **Rooms** grid, ordered by `primary_content_focus`.
  * 🌡️ **Climate & Pool** (`/otis-ai/climate`): HVAC thermostats, ceiling fans, dynamic pool water chemistry (WaterGuru, Sutro, iopool, pH/chlorine/alkalinity/CYA), chlorinator controls, pool equipment/cleaner, dedicated Spa & Hot Tub controls, and sleep comfort.
  * 🗺️ **Floor Plan** (`/otis-ai/floorplan` & `/command-center/floorplan`): Full-page native Lovelace `picture-elements` control surface rendering the architectural blueprint with live interactive light/switch toggles, climate badges, and room navigation labels.
  * 🎨 **Themes**: Opens the Dynamic AI Theme Studio modal for collaborative styling and 1-click theme switching, featuring Web Speech microphone input with live 5-bar animated equalizer.
    * **Command Center Admin View**: Offers full multi-scope selector targeting:
      * **Current User**: Applies the theme to the active user's session and browser profile.
      * **Specific User...**: Select any registered Home Assistant user or person from a dropdown to persist their profile theme in `.storage/otis_ai_user_themes` without altering the current admin's or other family members' themes.
      * **All Users (Global Profile Sync)**: Sets the backend theme and broadcasts the theme across all user profiles simultaneously.
    * **Subviews & Room Pages (`v0.2.10+`)**: Scoped strictly to the logged-in user profile to prevent non-admin dashboard users from inadvertently modifying global or household themes. Supports `compact: true` (segmented `★ Favorites` / `🎚️ Volumes` / `🔗 Link & Route` switcher), `show_header: false`, and `show_back: true` options in `media_studio` mode.
  * ⚙️ **Rules** (`⚙️ Rules`): Launches the 5-tab interactive User Behavioral Rules modal to configure Dashboard & Layout (`Modern Responsive Sections` vs. `Classic Grid`, `Sleek Touch Buttons` vs. `Standard Grid Cards`, `Agenda Daily List` vs. `Full Month Grid`, and `⚡ Regenerate Now`), persona (Concierge, Butler, Minimalist, Custom), tone, response length, autonomy safeguards, quiet hours, and custom household rules.
  * ⚡ **Regenerate** (`⚡ Regenerate`): 1-click dashboard regeneration chip in the launchpad header to cleanly rebuild the Command Center, all Studios, and Room subviews immediately using the latest styles and active entities.
  * 🔄 **Refresh Button**: Available on the main AI Command Center card header for immediate cache-busting, and streamlined away from subview headers to reduce visual clutter.

* **Glance Strip — Weather & Calendar**:
  * Seamlessly positioned between Studios and Rooms on the Command Center home view.
  * ⛅ **Weather Forecast**: Live temperature, weather state badge, humidity, and forecast from `weather.home` (or primary weather entity).
  * 📅 **Calendar Glance**: Live upcoming agenda events from configured calendar entities.

* **Row 2 — Dynamic Rooms**:
  * 📍 **Dynamic Room Subviews** (`/otis-ai/area_<slug>` & `/command-center/area_<slug>`): Arranged on a dedicated row beneath Studios and the glance strip, generated dynamically with contextual room icons for each registered area with active entities, categorized with high-intelligence filters into Lighting, Power & Outlets, Pool & Spa Controls, Media & Audio, Climate & Comfort, Access & Covers, Cameras (deduplicated), and Occupancy & Sensors.
  * **Decluttered Room Subview Headers (v0.2.10)**: Redundant legacy markdown cards (e.g. `📍 {Room Name} - Room controls and live telemetry`) have been removed in favor of the integrated frosted glassmorphism Otis Companion Room View card and Navigation grid card.

> [!TIP]
> **Native Zero-Reload Back Navigation**  
> Because these domain and room subpages utilize Home Assistant's native `subview: true`, they remain hidden from the top dashboard tabs while displaying an automatic `←` back arrow in the header to return to the AI Command Center instantly.

### 1. 🏠 Status & Maturity Tab
* **Smart Home Maturity Progress Bar**: Real-time score (0–100) with drill-down metrics across Spatial, Hygiene, Automations, Security, and Media.
* **System Vital Statistics**: Active areas, controllable actuators, active automations, and orphan alerts.
* **AI Provider Health Chip**: Live connection status to primary and secondary LLM agents.

> [!NOTE]
> **📸 Screenshot Placeholder — AI Provider Health Chip**  
> *Replace with an updated v0.4.0 screenshot of this view.*

### 2. ⚡ Proactive Suggestions Feed
* **Category Filter Pills**: Filter recommendations by `All`, `Habits & Routines`, `Lighting & Auto`, `Media`, `Security`, `Energy`, `Dashboards`, `Cleanup`, or `System`.
* **Priority Sorting**: Sorted dynamically with `Critical` and `High` priority cards pinned to the top.
* **1-Click Execution & "Ignore This" Actions**: Every recommendation card provides a prominent 1-click execute button alongside a sleek **"Ignore this"** action button and a top-right quick-dismiss `✕` control.
* **Persistent Backend Dismissal**: Dismissed suggestions are persisted directly to Home Assistant backend storage (`.storage/otis_ai_rules`), ensuring hidden recommendations remain muted across browser tabs, mobile apps, and Home Assistant Core reboots.
* **Show Ignored & Reset Controls**:
  * An interactive `[ 👁️ Show Ignored (N) ]` toggle and `[ ↺ Reset ]` button appear dynamically in the feed header when any recommendations are dismissed.
  * Toggling "Show Ignored" reveals dismissed suggestions with an `Ignored` badge, subtle muted opacity, and a 1-click `↺ Restore` button.
  * Card Editor and Rules Modal (`⚙️ Rules` -> `Dashboard & Layout`) also provide global toggles and reset controls to manage ignored recommendations.

> [!NOTE]
> **📸 Screenshot Placeholder — Card Editor and Rules Modal (`⚙️ Rules` -> `Dashboard & Layout`) also provide gl**  
> *Replace with an updated v0.4.0 screenshot of this view.*

### 3. 💬 Assist Co-Pilot Chat
* **Direct Web Speech Voice Input**: Tap the microphone button to stream voice directly from your browser.
* **5-Bar Audio Waveform Visualizer**: Real-time animated equalizer bars respond to microphone audio input.
* **Auto-Expanding Input Box**: Textarea expands vertically (up to 140px) as you type. Use `Enter` to send and `Shift + Enter` for new lines.
* **Direct Clipboard Image Pasting (Ctrl+V)**: Paste images or screenshots directly from your operating system clipboard into Assist chat for multimodal visual diagnostics and scene inspection.
* **1-Click Turn Retry (`🔄 Retry`) & Native Text Selection (`v0.2.0`)**: Instantly re-request any assistant turn with a single click, or highlight and copy any text, markdown block, code block, or reasoning step (`user-select: text`).
* **Bottom-Scroll Start & Conversation Agent Attribution (`v0.2.0`)**: Chat history starts scrolled to the bottom so the most recent results appear immediately, and the reasoning trace pill (`🧠 Thought for X.Xs (N steps) • ☁️/⚡ <Agent>`) displays the exact conversation agent that handled the request.
* **Zero-Jump Reasoning Trace Accordion & Scroll Anchoring (v0.2.11)**: Expanding or collapsing the purple "Thought for" trace performs in-place DOM transitions without destroying or re-rendering the shadow DOM tree. Scroll positions are anchored to prevent jarring jumps to the top when inspecting reasoning steps in chat history.
* **Storage-Backed Automation & Blueprint Management**: Interactive `🚀 Deploy & Enable Automation` and `🚀 Deploy & Update Blueprint` action cards generated in chat let you inspect alias-free YAML and deploy integration-managed configurations into `.storage/otis_ai.managed_configs` without touching raw user YAML files.
* **Live Markdown Preview**: A responsive live preview pane (`.chat-live-preview`) renders headings, lists, bold text, and code blocks before you send your message.
* **Multi-Turn Memory**: Maintains conversation context across multiple turns for interactive wizards.

> [!NOTE]
> **📸 Screenshot Placeholder — Multi-Turn Memory**  
> *Replace with an updated v0.4.0 screenshot of this view.*

### 4. 🗺️ Interactive SVG Floor Plan
* **2D Blueprint vs Multi-Floor 3D Isometric View (v0.1.19)**:
  - Toggle between **`📐 2D`** (orthogonal architectural blueprint) and **`🧊 3D`** (axonometric multi-floor isometric projection) directly from the floorplan toolbar.
  - In 3D Isometric mode, the Upper Level floats suspended ($+320\text{px}$) directly above the Ground Floor footprint, complete with 3D slab depth facets, translucent corner structural guide pillars, and an isometric staircase link.
  - Device pins and entity badges dynamically project to their 3D isometric room coordinates using screen CTM matrix transforms.
* **Multi-Floor Zone Pills**: Toggle between `All Floors`, `Ground & Outdoor`, `Upper Level`, and `Outdoor Only` with automatic camera viewBox reframing.
* **Zero-Drift Dynamic Pin Matrix Transforms**: Uses native SVG CTM (`getScreenCTM()`) matrix calculations with dual `ResizeObserver` tracking both the container element and the SVG viewport, ensuring device pins remain pixel-locked to their architectural coordinates across arbitrary window resizing, tablet rotation, and scaling.
* **Native `ha-state-icon` Rendering**: Pins render using Home Assistant's native icon components with live state reflection, color gradients, and domain-specific styling.
* **Interactive Device Badges**: Click any light or switch badge in the floor plan to toggle the physical entity immediately.
* **Pin Inspector Modal & Drag-and-Drop Repositioning**: Admins can drag pins across the canvas or click them to open the Pin Inspector for coordinate nudging or removal.
* **Room Inspection Drawers & Live Presence (v0.1.20)**: Click room boundaries to inspect devices, environmental metrics, and live occupancy status (`🟢 Active (N%)` vs `⚪ Vacant`) dynamically driven by fused room presence.
* **Contextual Presence Elevation**: Active rooms automatically surface to the top of the `/command-center` dashboard, showing quick tiles for lighting, climate, and media control.
* **Walkthrough Modal**: Drag-and-drop video upload to re-transcribe or re-generate floor plans, with automatic progress bar resumption when returning to the Floor Plan tab.
* **Modular ES Module Frontend (v0.4.0)**: The Lovelace card is split into clean native ES modules under `frontend/` (`otis-companion-card.js`, `card-styles.js`, `floorplan-3d.js`, `card-modals.js`, `card-tabs.js`) with `?v=<version>` cache-busting imports.
* **Floor Plan Edit Mode Controls (v0.4.0)**: Includes **🪜 + Stairs**, **⬜ + Box**, editable Room Label & Sub-Labels in the Room Inspector, and top-layer draggable architectural features.

> [!NOTE]
> **📸 Screenshot Placeholder — Walkthrough Modal**  
> *Replace with an updated v0.4.0 screenshot of this view.*

### 5. 🏗️ Capabilities & System Architecture Tab
* **Active Integration Subsystems**: Real-time health, latency, and status monitoring across Local/Cloud LLMs, RAG Vector Search, Sentinel Watchdog, Multi-Room Audio Routing, and Energy Orchestration.
* **Context-Aware Energy Arbitrage & Battery Scheduling Widget (v0.1.24)**:
  - **Live Battery Telemetry**: Current battery State of Charge (SoC %) pill and dynamic flow direction badge (`⚡ Idle`, `📥 Charging`, `📤 Discharging`).
  - **Strategy Selector**: One-click switching between `Auto`, `Peak Arbitrage`, `Self Consumption`, and `Backup Reserve` strategies.
  - **24-Hour Horizon Hourly Timeline Bar**: Interactive visual timeline strip projecting hourly dispatch actions across the full day:
    - ☀️ **Emerald Green (`#10b981`)**: Solar surplus absorption (`store_solar`).
    - ⚡ **Amber (`#f59e0b`)**: Peak tariff load shaving discharge (`discharge_peak`).
    - 🔌 **Sky Blue (`#38bdf8`)**: Cheap off-peak grid charging (`charge_grid`).
    - 🛡️ **Slate Gray (`#64748b`)**: Reserve capacity retention (`hold_reserve` / `idle`).
  - **Projected Value Metrics**: Projected daily savings ($) and peak-shaved energy (kWh) indicators.
  - **1-Click Optimization**: Instant schedule re-optimization via the **"⚡ Re-Optimize Arbitrage Schedule"** button.

---

## 🎨 Card-Mod CSS Variables

For custom styling via `lovelace-card-mod`, the card exposes CSS custom variables:

```yaml
type: custom:otis-companion-card
card_mod:
  style: |
    ha-card {
      --otis-bg-primary: rgba(15, 23, 42, 0.95);
      --otis-accent-cyan: #00f0ff;
      --otis-accent-purple: #c084fc;
      --otis-glass-blur: 24px;
      --otis-border-radius: 16px;
    }
```

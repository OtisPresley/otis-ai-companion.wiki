# 🔊 Media Architecture & Dynamic Speaker Routing

Otis AI Companion features a presence-aware audio routing engine and a multi-zone matrix audio coordinator that eliminates blasting announcements into empty rooms while providing intelligent power management for multi-room amplifiers.

---

## 🎯 Contextual Presence-Based Speaker Routing

Standard Home Assistant TTS broadcasts announcements across all media players simultaneously or targets hardcoded speaker entities.

Otis AI replaces this with **Dynamic Presence-Based Audio Routing** (`notify_router`):

<p align="center">
  <img alt="Presence-Aware Audio Routing Decision Flow" src="https://raw.githubusercontent.com/wiki/OtisPresley/otis-ai-companion/images/media-routing-flow.png" width="850" />
</p>

> [!NOTE]
> **📸 Screenshot Placeholder — Otis AI replaces this with **Dynamic Presence-Based Audio Routing** (`notify_rou**  
> *Replace with an updated v0.4.0 screenshot of this view.*

### Key Engineering Enhancements:
1. **Defensive Boolean Handling**:
   Prevents Jinja2 template errors by enforcing explicit defaults for audio flags (e.g. `{{ notify_router | default(true) }}`).
2. **VLC Telnet Stream Synchronization**:
   When communicating with hardware players utilizing `vlc_telnet` or streaming endpoints, Otis AI enforces an active playback-wait gate:
   - Polls the player state until audio has completely finished playing (`idle` or `paused`).
   - Prevents abrupt cutoff of notification audio and avoids overlapping concurrent audio alerts.

---

## 🎛️ Multi-Zone Matrix Audio Architecture & Hardware Presets

Otis AI features a vendor-agnostic, capability-driven multi-zone matrix amplifier engine (`matrix_presets.py`). It dynamically discovers matrix hardware without hardcoded single-vendor biases, supporting standard Home Assistant `media_player` platforms.

> [!NOTE]
> **📸 Screenshot Placeholder — Otis AI features a vendor-agnostic, capability-driven multi-zone matrix amplifie**  
> *Replace with an updated v0.4.0 screenshot of this view.*

### Supported First-Class Matrix Amplifier Presets:
| Preset Key | Hardware / Vendor Profile | Supported Integrations / Platforms | Typical Channels & Features |
| :--- | :--- | :--- | :--- |
| **`universal`** | Universal Multi-Zone Matrix | `generic`, `universal`, standards-based | Any multi-zone cluster sharing `source_list` or matrix entity patterns |
| **`russound`** | Russound MCA / RIO / RNET / MBX | `russound_rio`, `russound_rnet`, `russound` | MCA-C3, MCA-C5, MCA-66, MCA-88, MBX streamer controllers |
| **`monoprice`** | Monoprice 6-Zone / Dayton Audio | `monoprice`, `daytonaudio`, `dax66` | MPR-6ZHMA 6-Zone Whole-Home Audio & DAX66 6x6 matrix controllers |
| **`snapone_episode`** | Snap One / Episode / Triad | `snapone`, `episode`, `binary`, `triad` | Episode Response DSP Matrix Amplifiers & Triad AMS audio systems |
| **`control4`** | Control4 Multi-Zone Matrix | `control4`, `control4_mediaplayer` | Control4 4-Zone, 8-Zone, and 16-Zone Matrix Amplifiers |
| **`htd`** | HTD Whole-Home Audio (Lync / MC-66) | `htd`, `htd_mc`, `htd_lync` | HTD Lync 6/12, Mid-Level MC-66 & MCA-66 controllers |
| **`audiocontrol`** | AudioControl Director / Anthem | `audiocontrol`, `anthemav`, `savant` | AudioControl Director DSP Network Amplifiers & Anthem multi-room systems |

### 1. Matrix Topology Discovery
Otis AI's `_discover_media_topology()` automatically indexes:
* All physical amplifier zone outputs across active rooms (e.g., Patio, Kitchen, Great Room, Study).
* Shared input audio sources (e.g., `Stream 1`, `Media Player`, `AirPlay`, `Turntable`, `TV Audio`).
* Upstream streaming bridge devices (Music Assistant / MASS, Apple AirPlay, Wiim, Bluesound, Chromecast, Plex).
* Cinema and TV display zones (Sony Bravia, Apple TV, Nvidia Shield, Roku, Fire TV, and AVR receivers).

### 2. Intelligent Multi-Room Follow-Me Handoff
Allows continuous audio flow as residents walk between rooms:
* **Handoff Mode** (`otis_ai.audio_handoff`): Routes active playback and volume to the newly occupied room, powering off the departed room.
* **Follow Mode** (`otis_ai.audio_handoff` with `mode: "follow"`): Broadcasts audio to the newly occupied room while keeping the originating room active for whole-home party or entertaining mode.

### 3. Proactive Idle Power Guard
Multi-zone matrix amplifiers draw significant idle power when zones remain unmuted or active without an audio signal:
* Monitors zone output states and stream playback flags.
* When playback stops for a configurable timeout (e.g., 10 minutes), Otis AI powers down the amplifier zone to conserve energy and reduce heat in AV racks.

### 4. Cinema & Media Room Coordination
Automatically discovers Cinema and TV display zones, proposing integrated scene coordination:
* **Playback Active**: Automatically dims ambient room lighting to 15%, lowers motorized shades, and routes audio to surround-sound receivers.
* **Playback Paused**: Ramps lighting smoothly to 50% for intermission.
* **Playback Stopped**: Restores standard room lighting and engages the matrix idle power guard.

---

## 🎶 Music Assistant, Matrix Input-to-Player Mapping & Per-User Media Studio

Otis AI integrates seamlessly with **Music Assistant (MASS)**, Alexa bridges, VLC/MPD streamers, and multi-zone matrix amplifiers through its **Media Studio & Source-to-Zone Router**:

* **Matrix Input-to-Player Mapping (`media_input_mappings`)**:
  - Maps physical matrix amplifier inputs (e.g., `Bridge`, `Gym Bridge`, `Server`, `Home Assistant`) to upstream streaming `media_player.*` entities in **⚙️ Rules & Settings -> Voice & Media** or directly in the **🎵 Media Studio** (`⚙️ Input Mappings`).
  - Automatically falls back to heuristic discovery (`resolve_effective_input_mappings`) when explicit mappings are not configured, and passes configured mappings to `custom:control4-mediaplayer-card` on generated Media Studio dashboards.
* **Non-Admin Per-User Favorites & Default Zones (`/api/otis_ai/media_studio` & `.storage/otis_ai_media_favorites`)**:
  - Authenticated `HomeAssistantView` endpoint (`/api/otis_ai/media_studio`) identifies the active resident via `request["hass_user"].id`.
  - Standard (non-admin) Home Assistant users can save, play, and delete their own personal radio stations, playlists, and voice/media commands, as well as set their personal default speaker zone, without requiring Home Assistant Administrator privileges.
  - Administrators can additionally publish **🏠 Shared Household Favorites** visible to all users and update system-wide input-to-player mappings.
* **1-Click Source-to-Zone Playback**:
  - Clicking any favorite in the **🎵 Media Studio** automatically powers on the selected speaker zone, selects the mapped matrix input source on the amplifier, and dispatches playback (`media_player.play_media` or `music_assistant.play_media`) to the mapped streaming player.

---

## 🦆 Spatial Audio Ducking & Automatic Restoration

Playing loud background music can completely drown out voice notifications or interfere with Assist microphone recognition. Otis AI features **Spatial Audio Ducking** (`otis_ai.duck_media` & `otis_ai.restore_media`):

### How Spatial Ducking Operates:
1. **Targeted & Adjacent Acoustic Attenuation**:
   - When a voice notification or assist pipeline interaction begins, Otis inspects all active media players in the destination room.
   - If the home's Spatial Adjacency Graph is loaded, Otis automatically expands ducking to include **adjacent connected rooms** (e.g. ducking both the Kitchen and open Great Room) to eliminate acoustic spillover.
2. **Graceful Volume Ramping & Fallback**:
   - Players with volume control are attenuated down to a fractional ceiling (default: 25% of current volume or a hard floor of 0.15).
   - Media players lacking direct volume control (e.g. basic streaming endpoints) are automatically paused.
3. **Pre-Duck Volume Memory**:
   - Every ducked player's prior volume and playback state are saved in a tracked session (`_ducked_sessions`).
4. **Automatic Timed Restoration**:
   - Upon completion of the speech notification (calculated automatically from word count, or via `duck_duration`), Otis automatically invokes `async_unduck_media` to restore every player to its exact prior volume and resume paused streams.

```yaml
# Example: Manually ducking media for an urgent announcement
action: otis_ai.duck_media
data:
  areas:
    - living_room
  duck_ratio: 0.20
  duck_level: 0.12
```

---

## 🌙 Whisper Voice & Quiet Hours Mode

To prevent blaring voice alerts during sleep hours, Otis AI connects its voice feedback routing directly with the **User Behavioral Rules Manager** (`rules_manager.py`):

* **Automatic Quiet Hours Evaluation**:
  - Whenever `otis_ai.notify_voice` is called, Otis checks whether current local time falls within configured quiet hours (e.g. `22:00` to `07:00`).
* **Volume Ceiling Capping**:
  - Audio output is capped strictly at `quiet_hours_volume` (e.g. 20%–25%), preventing jarring loud bursts.
* **Preferred Nighttime Speaker**:
  - If no specific destination area is provided during quiet hours, speech automatically diverts to the user's `preferred_speaker` (e.g. `media_player.master_bedroom_speaker`).
* **Whisper Mode Flag**:
  - Sets `whisper_mode: true` in `script.notify_router` payloads and commands downstream synthesizers to modulate speech pacing.

```yaml
# Example: Sending a quiet night notification
action: otis_ai.notify_voice
data:
  message: "All perimeter doors are locked and security is armed."
  whisper_mode: true
```

---

## 🏃 Autonomous Spatial Audio Migration & Follow-Me Hand-Off (Phase 4 Step 3)

Otis AI bridges spatial presence transitions and the multi-zone audio architecture:

* **Autonomous Follow-Me Routing**:
  - Whenever `sensor.otis_spatial_migration` reports room-to-room transition intent with confidence >= 0.70, `AudioHandoffManager` checks if media is actively playing in the departure room.
  - If media is active, Otis smoothly transfers or mirrors playback to the destination area (`mode: follow`), maintaining source stream selection and volume.
  - If no media is playing, the migration cleanly bypasses audio routing with zero overhead.
* **Quiet Hours Volume Guard**:
  - If migration takes place during quiet hours (evaluated via `rules_manager.py`), target zone volume is automatically clamped to the configured quiet threshold (e.g. `<= 20%`).
* **Departed Zone Auto-Handoff on Arrival**:
  - As soon as occupancy in the target area is confirmed by room mmWave/motion sensors, Otis finalizes the handoff by powering off the departed room's audio zone, ensuring zero phantom amplifier draw.
* **Watchdog & Cancellation Rollback**:
  - If the user aborts migration or the 10-minute occupancy watchdog expires, target zone audio is immediately powered down, restoring pre-migration silence.

---

## 🎙️ Assist Pipeline Coordination & Wake-Word Readiness

Otis AI bridges Home Assistant's native voice stack (`assist_pipeline`, `assist_satellite`, and `wake_word`):

* **Telemetry Service (`otis_ai.get_voice_assist_status`)**:
  - Reports configured pipelines, active preferred pipeline, STT and TTS engines, and whether local intents are preferred.
  - Monitors all `assist_satellite` devices (e.g. ESP32-S3 voice satellites, Atom Echo) for live states (`idle`, `listening`, `processing`, `responding`).
  - Discovers active wake-word models (`openwakeword`, `wyoming`, `porcupine`, `micro_wake_word`).
* **Natural Conversational Co-Pilot Intention**:
  - Ask Otis in the Chat tab: *"What is the voice assist status?"*, *"Duck background music"*, or *"Restore music volume"*, and Otis will execute audio ducking and status reporting instantly.

---

## 🎵 Agnostic Player-to-Service Platform Mapping & Unified Media Studio (v0.2.6)

Otis AI Companion provides an upgraded whole-home **Media Studio** (`mode: "media_studio"`) that maps physical matrix amplifier inputs to upstream streaming players and external services dynamically:

* **Zero-Hardcoding Platform & Service Discovery**: Dynamically queries Home Assistant's entity registry to resolve the underlying platform (`music_assistant` / `mass`, `alexa_media`, `vlc_telnet`, `plex`, `jellyfin`, `cast`, `yamaha_musiccast`) and available services.
* **Music Assistant Direct In-Card Browsing**: For players backed by Music Assistant (such as `media_player.theater_yamaha_zone_2`), the card displays native capability pills (`🎵 Playlists`, `📻 Radio`, `🎤 Artists`, `💿 Albums`) allowing users to browse their Music Assistant library and trigger playback directly without leaving the dashboard or navigating to the external Music Assistant panel.
* **Agnostic Dispatch Protocol**: Dispatches commands using the appropriate native service (`music_assistant.play_media` for MASS, `media_player.play_media` with `media_content_type: "custom"` for Alexa voice/TTS commands, and standard `media_player.play_media` for VLC, Cast, Plex, and receivers).
* **Matrix Input-to-Player Mapping**: Physical inputs on multi-zone amplifiers (e.g. `Bridge`, `Gym Bridge`, `Server`, `Stream 1`, `TV Audio`) are mapped to upstream media players (Music Assistant, VLC Telnet, Alexa Media, Plex, or receiver zones like `Theater Yamaha Zone 2` / `Zone 3`).
* **Universal Candidate Player Discovery**: In both Rules and Media Studio dropdowns, all available `media_player` entities across Home Assistant are accessible candidates, regardless of whether they are off, idle, or multi-zone receiver outputs.
* **Streamlined Unified Media View**: Removed redundant legacy grids ("Room Speaker & Amplifier Zones", "Upstream Audio Streamers & Bridges", "Audio Source & Speaker Routing Controls") in favor of the all-in-one frosted glassmorphism Media Studio & Source-to-Zone Router card and Cinema & Room Displays.
* **Per-User & Household Favorites with Interactive Music Assistant Picker (v0.2.8)**:
  - Supports bookmarking stations, playlists, albums, and voice commands per user (`.storage/otis_ai.favorites`), as well as shared household favorites visible to all family profiles.
  - When creating a favorite via **+ Add Favorite**, clicking **📂 Choose from Music Assistant** opens an intuitive in-form library browser across Playlists, Radio Stations, Artists, and Albums. Clicking any library item instantly populates the label, command URI, and media type directly into the form.
  - Deletion of personal and shared favorites is backed by an authenticated JSON API endpoint (`/api/otis_ai/media_studio` with `action: "remove_favorite"`), providing instant deletion feedback with zero page refreshes.
* **Direct Input Mappings Configuration (v0.2.9)**:
  - Administrators can click **⚙️ Input Mappings** directly on the Media Studio & Source-to-Zone Router card to view and configure physical matrix amplifier input assignments, unjoin/mute inputs, and default zones with instant persistent synchronization.




# 🔊 Media Architecture & Dynamic Speaker Routing

Otis AI Companion features a presence-aware audio routing engine and a multi-zone matrix audio coordinator that eliminates blasting announcements into empty rooms while providing intelligent power management for multi-room amplifiers.

---

## 🎯 Contextual Presence-Based Speaker Routing

Standard Home Assistant TTS broadcasts announcements across all media players simultaneously or targets hardcoded speaker entities.

Otis AI replaces this with **Dynamic Presence-Based Audio Routing** (`notify_router`):

<p align="center">
  <img alt="Presence-Aware Audio Routing Decision Flow" src="https://raw.githubusercontent.com/wiki/OtisPresley/otis-ai-companion/images/media-routing-flow.png" width="850" />
</p>

<!-- IMAGE PLACEHOLDER: [Presence-based audio routing panel in the Lovelace card showing active target speakers mapped to currently occupied rooms] -->

### Key Engineering Enhancements:
1. **Defensive Boolean Handling**:
   Prevents Jinja2 template errors by enforcing explicit defaults for audio flags (e.g. `{{ notify_router | default(true) }}`).
2. **VLC Telnet Stream Synchronization**:
   When communicating with hardware players utilizing `vlc_telnet` or streaming endpoints, Otis AI enforces an active playback-wait gate:
   - Polls the player state until audio has completely finished playing (`idle` or `paused`).
   - Prevents abrupt cutoff of notification audio and avoids overlapping concurrent audio alerts.

---

## 🎛️ Multi-Zone Matrix Audio & Control4 Topology

For homes equipped with multi-zone matrix audio systems (such as Control4 8-Zone / 16-Zone amplifiers or Dayton/Monoprice matrix units):

### 1. Matrix Topology Discovery
Otis AI's `_discover_media_topology()` automatically indexes:
* All physical amplifier zone outputs (e.g. `matrix_amp_1_kitchen`, `matrix_amp_1_patio`, `matrix_amp_1_study`).
* Shared audio sources (`Bridge`, `Gym Bridge`, `Home Assistant`, `Server`).
* Upstream streaming devices (Apple AirPlay, Spotify Connect, Wiim, Bluesound).

### 2. Proactive Idle Power Guard
Multi-zone matrix amplifiers draw significant idle power when zones remain unmuted or active without an audio signal:
* Monitors zone output states and stream playback flags.
* When playback stops for a configurable timeout (e.g., 10 minutes), Otis AI powers down the amplifier zone to conserve energy and reduce heat in AV racks.

### 3. Cinema & Media Room Coordination
Automatically discovers Cinema and TV display zones, proposing integrated scene coordination:
* **Playback Active**: Automatically dims ambient room lighting to 15%, lowers motorized shades, and routes audio to surround-sound receivers.
* **Playback Paused**: Ramps lighting smoothly to 50% for intermission.
* **Playback Stopped**: Restores standard room lighting and engages the matrix idle power guard.

---

## 🎶 Music Assistant & Media Ecosystem Integration

Otis AI integrates seamlessly with **Music Assistant (MASS)** and native media players:
* Detects paired Music Assistant player providers.
* Advises on grouping strategies to avoid multicast network saturation.
* Automatically syncs input sources and volume normalization across grouped zones.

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

## 🎙️ Assist Pipeline Coordination & Wake-Word Readiness

Otis AI bridges Home Assistant's native voice stack (`assist_pipeline`, `assist_satellite`, and `wake_word`):

* **Telemetry Service (`otis_ai.get_voice_assist_status`)**:
  - Reports configured pipelines, active preferred pipeline, STT and TTS engines, and whether local intents are preferred.
  - Monitors all `assist_satellite` devices (e.g. ESP32-S3 voice satellites, Atom Echo) for live states (`idle`, `listening`, `processing`, `responding`).
  - Discovers active wake-word models (`openwakeword`, `wyoming`, `porcupine`, `micro_wake_word`).
* **Natural Conversational Co-Pilot Intention**:
  - Ask Otis in the Chat tab: *"What is the voice assist status?"*, *"Duck background music"*, or *"Restore music volume"*, and Otis will execute audio ducking and status reporting instantly.

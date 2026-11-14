# 🛠️ Troubleshooting & Diagnostic Workflows

This guide covers common issues, debugging procedures, and diagnostic steps for **Otis AI Companion**.

---

## 🔍 Common Issues & Solutions

### 1. Video Walkthrough Upload Fails or Transcribes No Rooms
* **Symptom**: The upload finishes, but no room transitions are detected, or you see `FFmpeg failed to extract audio`.
* **Fix**:
  - Ensure the video contains an active audio track where room names are spoken out loud.
  - Verify that FFmpeg is available on your host system:
    ```bash
    which ffmpeg
    ```
  - Ensure the video file format is standard `.mp4`, `.mov`, or `.webm` (maximum upload size is 3 GB, streamed to disk in chunks).
  - Check that `/config/.storage/otis_ai/media` has write permissions for the Home Assistant process and that you are signed into an authenticated Home Assistant session (`hass.fetchWithAuth`).

---

### 2. Lovelace Card Shows Blank or Cached Older Version
* **Symptom**: After updating Otis AI, the dashboard displays an older card layout or a `Custom element doesn't exist: otis-companion-card` warning.
* **Fix**:
  - Force reload your browser cache using `Ctrl + F5` (Windows/Linux) or `Cmd + Shift + R` (Mac).
  - Clear the Home Assistant mobile app frontend cache via **App Settings → Debugging → Reset frontend cache**.
  - Verify that the card resource is loaded at `/otis_ai_card/otis-companion-card.js`.

---

### 3. Voice Input Microphone Button Does Not Respond
* **Symptom**: Clicking the microphone icon does nothing or displays an error.
* **Fix**:
  - The **Web Speech API** requires a secure context (**HTTPS** or `localhost`). If accessing Home Assistant over unencrypted `http://`, browsers block microphone access.
  - Ensure your browser has granted microphone permission to your Home Assistant URL in browser site settings.

---

### 4. Audio Announcements Not Playing in Occupied Rooms
* **Symptom**: Text-to-speech calls via `notify_router` do not trigger speakers.
* **Fix**:
  - Verify that the target area contains at least one active, unmuted `media_player` entity.
  - Verify that room presence sensors (motion or mmWave) are reporting `on` state in Developer Tools → States.
  - Ensure your `vlc_telnet` or streaming players have finished previous audio queues.

---

### 5. SQLite Habit Mining Slow or Timing Out
* **Symptom**: System logs report database queries taking longer than 200ms.
* **Fix**:
  - Home Assistant's SQLite database may need defragmentation. Run an auto-purge or repack:
    ```yaml
    action: recorder.purge
    data:
      repack: true
      keep_days: 7
    ```
  - Ensure `commit_interval` in `configuration.yaml` is set to `30` or higher to batch disk writes:
    ```yaml
    recorder:
      commit_interval: 30
    ```

---

### 6. Groq or OpenAI Returns HTTP 413 "Payload Too Large"
* **Symptom**: Assist Co-Pilot returns an error: *"Primary AI agent returned provider error: HTTP 413 (Payload Too Large)"*.
* **Fix**:
  - Update Otis AI Companion to v1.11.10 or newer. Otis AI automatically compacts entity representations and strips static topology on subsequent turns (`turn > 1`).
  - Configure a secondary fallback agent (such as Google Generative AI / Gemini) in the Options Flow. Otis AI will automatically and transparently fail over in <200ms when payload or rate limit errors occur.
  - In Home Assistant **Settings → Voice Assistants → Assist**, ensure conversation agent exposure is restricted to actionable entities rather than passing all background diagnostic entities.

---

### 7. User Behavioral Rules & Onboarding Modal Re-Triggering
* **Symptom**: The first-run onboarding banner (`Welcome to Otis AI Companion!`) continues to appear or you want to change persona rules.
* **Fix**:
  - Click the **`⚙️ Rules`** chip in the Studio Launchpad (Row 1) at any time.
  - Review your persona, tone, response length, and autonomy settings, then click **Save Guidelines**. This sets `onboarding_completed: true` in `.storage/otis_ai_rules` and dismisses the first-run callout banner.
  - You can also invoke `otis_ai.set_user_rules` directly with `data: { rules: { onboarding_completed: true } }`.

---

### 8. Command Center Weather & Calendar Glance Strip Missing or Empty
* **Symptom**: Weather or calendar strip does not show data on the Command Center home view.
* **Fix**:
  - Verify that a valid weather entity exists (e.g. `weather.home` from NWS, Open-Meteo, or AccuWeather). Otis AI defaults to `weather.home` and falls back to any available entity in the `weather` domain.
  - Ensure calendar integration (e.g. Google Calendar, CalDAV, Local Calendar) has at least one active entity in the `calendar` domain with read access.
  - Run the `otis_ai.sync_dashboards` service with `data: { force_overwrite: false }` to refresh dashboard cards against active registries without overwriting custom dashboard edits.

---

### 9. Floor Plan Device Pins Misaligned on Wall Tablets or Rotated Screens
* **Symptom**: Pins appear shifted or detached from their rooms after rotating a tablet or resizing a browser window.
* **Fix**:
  - Otis AI Companion v1.11.13 uses native SVG `getScreenCTM().inverse()` matrix transforms with a dual `ResizeObserver`. Hard refresh your browser cache (`Ctrl + F5` or `Cmd + Shift + R`) to ensure the latest card script (`otis-companion-card.js`) is running.
  - If a pin was manually nudged to incorrect coordinates, click **✏️ Edit Floor Plan** in the card toolbar, tap the pin to open the **Pin Inspector Modal**, and adjust its X/Y coordinates or click **Remove Pin** and re-add it from **➕ Add Entity**.

---

### 10. "All available AI services are currently experiencing high demand or downtime"
* **Symptom**: Assist Co-Pilot returns this notice after you submit a prompt.
* **Root Causes & Solutions**:
  1. **Google Gemini Free Tier 20 Requests/Day Cap**: If Home Assistant's `google_generative_ai` integration is set to an experimental or preview model like `gemini-3.6-flash`, Google AI Studio caps unbilled projects at 20 requests per day. Go to **Settings → Devices & Services → Google Generative AI → Configure** and switch the model to **`gemini-2.5-flash`** or **`gemini-1.5-flash`** (1,500 requests per day).
  2. **Groq HTTP 413 (8,000 TPM Free Limit)**: If Groq has Assist tools or integrations (like Frigate or ESPHome MCP) exposed across hundreds of entities, the request payload will exceed Groq's 8,000 TPM ceiling. Go to **Settings → Devices & Services → Groq → Text Generation** and uncheck heavy tool exposures.
  3. **Local Ollama Model Auto-Detection**: Ensure Local LLM is enabled in Otis AI Companion options. Otis AI will automatically discover and adopt your running local model (e.g. `qwen2.5:1.5b`) with zero cloud limits.

> [!NOTE]
> **📸 Screenshot Placeholder — 3. **Local Ollama Model Auto-Detection**: Ensure Local LLM is enabled in Otis AI**  
> *Replace with an updated v0.4.0 screenshot of this view.*

---

### 11. Local Edge LLM (Ollama / vLLM) Offline or Model Not Ready
* **Symptom**: Otis AI skips local inference and routes directly to cloud providers.
* **Fix**:
  - Test the Ollama endpoint from the Home Assistant host CLI:
    ```bash
    curl -s http://<ollama-ip>:11434/api/tags
    ```
  - Verify that at least one model is downloaded and listed in `models` (e.g. `qwen2.5:1.5b` or `qwen2.5:3b`).
  - Otis AI automatically binds to the first active model if the configured model tag does not match.
  - Run the diagnostic service in Home Assistant under **Developer Tools → Actions**:
    ```yaml
    action: otis_ai.test_local_llm
    data:
      url: "http://<ollama-ip>:11434"
    ```

> [!NOTE]
> **📸 Screenshot Placeholder — url: "http://<ollama-ip>:11434"**  
> *Replace with an updated v0.4.0 screenshot of this view.*

---

## 📋 Enabling Debug Logging

To capture detailed trace logs for Otis AI Companion, add the following to your `/config/configuration.yaml`:

```yaml
logger:
  default: info
  logs:
    custom_components.otis_ai: debug
```

> [!NOTE]
> **📸 Screenshot Placeholder — custom_components.otis_ai: debug**  
> *Replace with an updated v0.4.0 screenshot of this view.*

Reload logging or restart Home Assistant. You can view the live output in **Settings → System → Logs**.

# ⚙️ User Behavioral Rules, Persona & Interactive Onboarding

Otis AI Companion features a persistent, centralized **User Behavioral Rules & Persona Engine** (`custom_components/otis_ai/rules_manager.py`). This subsystem bridges conversational AI with domestic living, ensuring your smart home co-pilot matches your preferred conversational style, respects household routines, enforces critical safety safeguards, and honors quiet hours.

---

## 🧭 Why Behavioral Rules Matter

Traditional LLM integrations in Home Assistant suffer from two fundamental problems:
1. **Generic, Verbose Responses**: By default, generic AI assistants produce lengthy, conversational paragraphs when a simple *"Turned off the porch light"* or telegraphic confirmation is desired.
2. **Unsafe Autonomy**: Allowing an AI to toggle security alarms or unlock front door deadbolts without explicit confirmation introduces significant risk of accidental access or unauthorized commands.

Otis AI's Behavioral Rules engine solves both problems by providing **persistent, user-defined guidelines** stored in Home Assistant's `.storage` registry (`otis_ai_rules`). These rules are dynamically injected into every multi-turn conversation and Assist pipeline turn.

---

## 🎭 Persona Profiles & Conversational Tone

Otis AI offers curated persona profiles tailored to different household atmospheres:

| Persona Profile | Character & Demeanor | Ideal Household Use Case |
| :--- | :--- | :--- |
| **`concierge`** *(Default)* | Warm, proactive, and insightful. Suggests thoughtful automation tips and contextual observations. | Family homes, shared households, and users who enjoy proactive smart home assistance. |
| **`butler`** | Impeccably polite, discreet, and formal. Dedicated to perfection, privacy, and flawless home management. | Executive homes, formal residences, or users desiring classic British-butler decorum. |
| **`minimalist`** | Ultra-concise and technical. Delivers telegraphic, direct answers with zero filler words or conversational pleasantries. | Power users, fast voice interactions, wall tablets, and dashboard notifications. |
| **`custom`** | Fully tailored assistant personality driven entirely by custom user guidelines and instructions. | Specialized household requirements, unique character prompts, or non-English personas. |

### Tone & Response Verbosity Settings:
* **Tone**: Choose between `friendly`, `formal`, `concise`, or `warm`.
* **Response Length**:
  * `concise`: Single-sentence or telegraphic acknowledgments.
  * `balanced`: Natural conversational replies with brief status context.
  * `detailed`: Exhaustive explanations including entity states, power consumption, or spatial reasoning.

---

## 🛡️ Autonomy Safeguards & Safety Gates

Otis AI balances convenience with home security by enforcing tiered autonomy policies:

<p align="center">
  <img alt="User Behavioral Rules & Tiered Autonomy Architecture" src="https://raw.githubusercontent.com/wiki/OtisPresley/otis-ai-companion/images/user-rules-autonomy-architecture.png" width="850" />
</p>

### Safety Flags & Autonomy Controls:
* **`autonomy_level`** (`string`, default: `balanced`):
  * `high`: Executes state changes, locks, and routines proactively without redundant confirmations.
  * `balanced`: Proactively controls lighting, media, and climate, but enforces explicit confirmation before altering deadbolts or security panels.
  * `strict`: Requires explicit confirmation before executing any device changes or automation deployments.
* **`require_lock_confirmation`** (`bool`, default: `true`): Requires explicit confirmation before unlocking or locking smart door locks.
* **`require_security_confirmation`** (`bool`, default: `true`): Requires explicit user authorization before arming or disarming security alarm systems (e.g., Alarmo).
* **`reasoning_timeout`** (`int`, default: `60`, range: `10`–`300` seconds): Maximum reasoning duration before transparently cascading through fallback agents or local edge LLMs. Dynamically updates Home Assistant config entry options upon save.
* **`voice_announcements_enabled`** (`bool`, default: `true`): Master switch for proactive spoken audio announcements across speakers for perimeter and security alerts. Mirrored to `switch.otis_voice_announcements`.
* **`voice_filter_passersby`** (`bool`, default: `true`): Suppresses spoken announcements for passersby who do not linger or enter perimeter zones.
* **`presence_room_cards`** (`bool`, default: `true`): Toggles dynamic room presence & occupancy cards in the Command Center dashboard.

### Immediate Effect & Subsystem Propagation:
When user rules are saved (via the Lovelace Rules modal or `otis_ai.set_user_rules`), changes take effect immediately across all subsystems without restarting Home Assistant:
1. `MacroManager`: Pre-flight safety checks (`inspect_safety`) dynamically re-evaluate autonomy policies and confirmation requirements.
2. `MultiAgentOrchestrator`: Specialist sub-agent prompts immediately reflect persona, tone, quiet hours, and household guidelines.
3. `AudioHandoffManager` & `VisionPresenceManager`: Spoken volume limits, passerby filtering, and speaker preferences update in real time.
4. `DashboardManager`: Command Center, Studios, and Room cards are re-synthesized immediately and broadcast via `lovelace_updated`.

---

## 🌙 Quiet Hours & Volume Limiting

To prevent jarring late-night audio alerts or blaring announcements:

* **Quiet Hours Window**: Set start and end times (e.g. `22:00` to `07:00`).
* **Volume Capping**: Enforces a strict maximum volume ceiling (e.g. `25%`) across all TTS notifications, `notify_router` broadcasts, and voice responses dispatched during quiet hours.
* **Preferred Speaker**: Optional dedicated media player entity to target for nighttime voice feedback.

---

## 📝 Custom Household Rules & System Prompt Injection

Users can define freeform household instructions in plain English. These instructions are stored persistently and injected into LLM conversation prompts at runtime.

### Real-World Examples:
```text
- Never turn off Amy's office lights between 08:00 and 17:00 on weekdays.
- In the Living Room, always prefer dimming the warm LED strips over ceiling downlights.
- When goodnight mode runs, verify that the garage doors are shut before locking the entry door.
- Remind us that Tuesday night is trash day when we say goodnight.
```

### Dynamic Prompt Injection:
When processing queries in `otis_ai.chat` or Assist pipelines, Otis dynamically compiles a compact, token-efficient system instruction block:

```text
### User Persona & Behavioral Instructions:
- Persona: Concierge (A warm, proactive, helpful smart home concierge who offers insightful automation tips and thoughtful recommendations.)
- Tone & Style: Friendly tone, balanced responses.
- Autonomy Policy: BALANCED. Require confirmation before changing door deadbolts or security alarm arm/disarm.
- Quiet Hours: 22:00 to 07:00 (Cap spoken notification volume at 25%).
- Custom Household Rules & Notes:
Never turn off Amy's office lights between 08:00 and 17:00 on weekdays.
```

---

## 🎛️ Interactive Onboarding Modal & Lovelace Card UI

The Otis Companion Lovelace Card (`custom:otis-companion-card`) provides a dedicated 4-tab interactive configuration wizard:

<p align="center">
  <img alt="Interactive Onboarding & Rules Configuration Architecture" src="https://raw.githubusercontent.com/wiki/OtisPresley/otis-ai-companion/images/user-rules-onboarding-modal-flow.png" width="850" />
</p>

### Accessing Rules & Onboarding:
1. **First-Run Onboarding Banner**: If behavioral rules have not yet been customized, a prominent callout banner appears at the top of the Lovelace card:
   > ⚙️ **Welcome to Otis AI Companion!**  
   > Customize Otis's persona, tone, quiet hours, and household rules to fit your home.  
   > `[ ✨ Set Up Rules ]`
2. **Studio Launchpad Chip**: Click the **`⚙️ Rules`** chip in Row 1 of the launchpad at any time.

### The 5 Configuration Tabs:
1. **📱 Dashboard & Layout**:
   - Choose dashboard layout style: `Modern Responsive Sections` (HA Sections layout - single column on mobile, 2 columns on tablets, 3 columns on desktop) vs `Classic Grid`.
   - Select navigation button style: `Sleek Touch Buttons` (balanced 2-column buttons with contextual icons) vs `Standard Grid Cards`.
   - Select calendar display format: `Agenda Daily List` (clean, mobile-friendly schedule list) vs `Month Grid`.
   - Set primary content focus: `Balanced`, `Quick Navigation First`, or `Schedule & Weather First`.
   - **⚡ Regenerate Now**: Direct 1-click action button inside the tab to cleanly rebuild Command Center, all Studios, and Room subviews immediately matching the selected styles without waiting for a full restart.
2. **🎭 Persona & Tone**:
   - Choose persona preset (`Concierge`, `Butler`, `Minimalist`, `Custom`).
   - Customize assistant persona name (default: `Otis`).
   - Select conversational tone (`Friendly`, `Formal`, `Concise`, `Warm`).
3. **🛡️ Autonomy & Safety**:
   - Choose autonomy policy (`Strict`, `Balanced`, `High`).
   - Toggle deadbolt unlock/lock confirmation requirement.
   - Toggle security alarm arm/disarm confirmation requirement.
4. **🔊 Voice & Quiet Hours**:
   - Enable/disable quiet hours.
   - Set start and end times (`HH:MM`).
   - Adjust maximum night volume slider (0–100%).
   - Select preferred nighttime speaker entity.
5. **📝 Custom Instructions**:
   - Multi-line textarea for custom household rules, resident quirks, nicknames, and room instructions.

Clicking **Save Preferences** immediately persists settings to `.storage/otis_ai_rules`, automatically triggers `otis_ai.regenerate_dashboards` (`force_regenerate=True`) and broadcasts `lovelace_updated` bus events to rebuild the Command Center and Studios to match your chosen aesthetic instantly, and marks onboarding as completed.

---

## 🏷️ Services Reference

The Behavioral Rules engine provides two dedicated Home Assistant services:

### 1. `otis_ai.get_user_rules`
Retrieve the currently saved user behavioral rules, persona guidelines, and onboarding state.

#### Service Call (Developer Tools / Automation):
```yaml
action: otis_ai.get_user_rules
response_variable: rules
```

#### Example Response:
```json
{
  "onboarding_completed": true,
  "persona": "concierge",
  "persona_name": "Otis",
  "tone": "friendly",
  "response_length": "balanced",
  "autonomy_level": "balanced",
  "require_lock_confirmation": true,
  "require_security_confirmation": true,
  "quiet_hours_enabled": true,
  "quiet_hours_start": "22:00",
  "quiet_hours_end": "07:00",
  "quiet_hours_volume": 25,
  "preferred_speaker": "media_player.master_bedroom_speaker",
  "custom_instructions": "Never turn off Amy's office lights during work hours.",
  "dashboard_layout": "modern_sections",
  "navigation_style": "sleek_buttons",
  "calendar_view": "listDay",
  "primary_content_focus": "balanced"
}
```

---

### 2. `otis_ai.set_user_rules`
Save or update user behavioral rules, persona guidelines, and onboarding preferences programmatically.

#### Service Call:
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
    quiet_hours_start: "23:00"
    quiet_hours_end": "06:30"
    quiet_hours_volume": 20
    custom_instructions: "Address the user as Sir or Ma'am. Maintain quiet between 11 PM and 6:30 AM."
```

---

### 3. `otis_ai.update_person_profile`
Register or update a person or pet profile used for visual re-identification, presence tracking, and recognition training.

#### Service Call:
```yaml
action: otis_ai.update_person_profile
data:
  name: "Dexter"
  entity_type: "pet"
  training_enabled: true
  notes: "Family dog, golden retriever"
```

---

### 4. `otis_ai.remove_person_profile`
Remove a person or pet profile from identity recognition and tracking.

#### Service Call:
```yaml
action: otis_ai.remove_person_profile
data:
  name: "Guest Alex"
```



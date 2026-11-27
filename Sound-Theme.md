# Sound Theme — Tactile Forge Audio v2 (NoxForge 21.0.1)

NoxForge 21.0.1 introduces **Tactile Forge Audio v2** — a custom DSP-synthesized Freedesktop system sound suite providing crisp, restrained auditory feedback without harsh chimes or clipping.

---

## 1. Acoustic Philosophy & Engineering Standards

* **Short Tactile Transients**: Mechanical and state-change events last 45ms–180ms with warm high-frequency roll-off above 8 kHz to prevent fatigue on headphones and laptop speakers.
* **Broadcast-Grade Loudness Normalization**:

| Metric | Target Specification | Purpose |
| :--- | :--- | :--- |
| **Standard Event Loudness** | **-23 dBFS RMS** (± 0.5 dB) | Consistent EBU R128 conversational loudness |
| **Alarm / Alert Loudness** | **-20 dBFS RMS** | Gentle +3 dB prominence for urgent prompts |
| **True Peak Ceiling** | **-3 dBFS Peak** | Zero clipping across all DACs and PipeWire sinks |
| **Audio Format** | **Ogg / Vorbis (`.oga`)** | Native PipeWire, PulseAudio, and Freedesktop sound theme support |

---

## 2. Tactile Forge Audio v2 Inventory (27 WAV Sources / 32 Events)

All **27 distinct DSP WAV masters** (`source/*.wav`) are deterministically encoded into **32 Freedesktop `.oga` events** in `/usr/share/sounds/NoxForge/stereo/` (with `# @noxforge-version: 21.0.1` metadata in `index.theme`):

* **Session & Power**: `desktop-login`, `desktop-logout`, `service-login`, `service-logout`, `power-plug`, `power-unplug`, `battery-low`, `battery-caution`
* **Dialogs & Prompts**: `dialog-information`, `dialog-warning`, `dialog-error`, `dialog-question`, `outcome-success`, `outcome-failure`
* **Messages & Calls**: `message-new-instant`, `message-new-email`, `phone-incoming-call`, `bell`, `bell-window-system`
* **Tactile UI & Hardware**: `audio-volume-change`, `button-pressed`, `button-toggle-on`, `button-toggle-off`, `window-close`, `trash-empty`, `device-added`, `device-removed`, `completion-sucess`, `completion-fail`, `completion-partial`, `completion-rotation`, `screen-capture`

---

## 3. Activation

```bash
# Synchronize automatically as part of NoxForge:
noxforge-ctl sync
```
Or manually in **System Settings** → **Colors & Themes** → **System Sounds** → select **NoxForge**.

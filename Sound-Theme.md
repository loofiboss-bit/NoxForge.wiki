# Sound Theme

NoxForge includes a custom, acoustically engineered system sound suite designed to provide immediate auditory feedback without jarring chimes, loud bells, or harsh dings.

---

## 1. Acoustic Philosophy & Soundscape

Modern desktop notifications often suffer from inconsistent volume spikes, piercing frequencies, and repetitive fatigue. The NoxForge audio soundscape follows strict acoustic design principles:

* **Short Acoustic Signatures**: Transient events (clicks, closes, connections) last between 45ms and 180ms, providing tactile confirmation without lingering reverb.
* **Warm Frequency Envelope**: High frequencies above 8 kHz are gently rolled off to eliminate harsh "ticking" or "clipping" artifacts through laptop speakers and high-end headphones.
* **Semantic Tonal Identity**: Sounds share harmonically related carrier frequencies, reinforcing the desktop's cohesive identity.

---

## 2. Audio Engineering Standards

All audio files in the theme are generated deterministically and mastered to broadcast-grade loudness criteria:

| Metric | Target Specification | Purpose |
| :--- | :--- | :--- |
| **Standard Event Loudness** | **-23 dBFS RMS** (± 0.5 dB) | Standardized EBU R128 conversational volume level |
| **Alarm / Alert Loudness** | **-20 dBFS RMS** | 3 dB above ambient level to ensure prompt user awareness |
| **True Peak Ceiling** | **-3 dBFS Peak** | Guarantees zero clipping distortion across all DACs and sound cards |
| **Audio Container / Codec** | **Ogg / Vorbis** (Q6+) | Open standard format fully supported by PipeWire, PulseAudio, and ALSA |

---

## 3. Shipped Event Inventory

The theme includes 10 distinct semantic audio events placed in `/usr/share/sounds/NoxForge/`:

| Sound Event | File Name | Acoustic Character |
| :--- | :--- | :--- |
| **Login** | `desktop-login.ogg` | Upward harmonic progression confirming system readiness |
| **Logout** | `desktop-logout.ogg` | Soft settling cadence signaling session closure |
| **Information** | `dialog-information.ogg` | Neutral two-tone chime |
| **Warning** | `dialog-warning.ogg` | Mid-frequency cautionary interval |
| **Error / Critical** | `dialog-error.ogg` | Firm, low-damped alert prompt |
| **Terminal Bell** | `bell-terminal.ogg` | Subdued 60ms non-piercing blip |
| **Window Close** | `window-close.ogg` | Tactile damped transient |
| **Trash Empty** | `trash-empty.ogg` | Compact physical rustle |
| **Device Connect** | `device-added.ogg` | Rising double-tap |
| **Device Disconnect**| `device-removed.ogg` | Falling double-tap |

---

## 4. Activation in KDE System Settings

To enable the sound theme:

1. Open **System Settings** → **Colors & Themes** → **System Sounds**.
2. Set **Sound Theme** to **NoxForge**.
3. Adjust the master notification volume slider as desired.
4. Click **Apply**.

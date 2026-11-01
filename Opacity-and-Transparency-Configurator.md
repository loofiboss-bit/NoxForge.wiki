# Opacity & Transparency Configurator (`noxforge-opacity`)

`noxforge-opacity` is the official configuration suite for customizing surface transparency and frosted glass effects across NoxForge Plasma Desktop Themes and Aurorae window decorations on **KDE Plasma 6**.

In **v19.0.0**, opacity and transparency tuning is also fully integrated into the **Unified Control Suite** via `noxforge-ctl opacity` and Tab 2 (Transparency & Depth) of the 5-tab **NoxForge Control Center** GUI.

---

## 1. Overview & Visual Design

NoxForge is engineered with an OLED-first aesthetic, featuring deep graphite (`#0D1419`) and pure obsidian (`#000000`) surfaces with high factory opacity (94%–98%) to eliminate distracting visual noise and text bleed-through.

For users who prefer translucent surfaces with visible desktop wallpaper bleed-through paired with KDE's **KWin Blur** effect, `noxforge-opacity` allows dialing in precision transparency levels safely, reversibly, and without requiring root privileges.

<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/noxforge-opacity-gui.png" width="900" alt="NoxForge Depth & Opacity Configurator Qt 6 Interface" />
  <p><em>The NoxForge Opacity Configurator featuring 60fps real-time desktop preview, simulated frosted glass blur, preset cards, and precision sliders.</em></p>
</div>

---

## 2. Presets & Recommended Values

The engine includes five carefully balanced presets designed to maintain contrast compliance while providing distinct visual aesthetics:

| Preset | Panel | Dialogs & Menus | Widgets & Popups | Tooltips | Titlebars (Active / Inactive) | Description |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`solid`** | 98% | 99% | 98% | 100% | 100% / 90% | Pitch-black, OLED pure solid; minimum light bleed |
| **`original`** | 94% | 94% | 92% | 96% | 100% / 90% | Factory default NoxForge Everyday Precision |
| **`frost`** *(rec.)* | **78%** | **78%** | **76%** | **88%** | **85% / 75%** | **Recommended sweet spot**; beautiful frosted glass with KWin Blur |
| **`glass`** | 60% | 62% | 60% | 80% | 75% / 65% | Deep translucent glass; distinct wallpaper bleed |
| **`ultra`** | 40% | 45% | 40% | 70% | 60% / 50% | High transparency aesthetic; requires dark/contrasting wallpaper |

---

## 3. Interactive Graphical Interface (Control Center & GUI)

The graphical configurator provides a fluid desktop experience embedded within Tab 2 of the **NoxForge Control Center** (`noxforge-ctl gui` or `noxforge-ctl gui --tab opacity`) and standalone as `tools/opacity_gui.py`:

### Key Features
* **Live 60fps Desktop Preview**: Renders an interactive canvas simulating active panels, application launcher menus, taskbar entries, clock applet, and a Dolphin window preview.
* **Active Wallpaper Sampling**: Automatically extracts and samples the active Plasma desktop wallpaper from `~/.config/plasma-org.kde.plasma.desktop-appletsrc` (handling percent-encoded URLs and relative paths).
* **Simulated Frosted Glass Blur**: Uses high-performance image filtering to simulate KWin's compositor blur in real-time as you adjust sliders.
* **Dual Palette Targeting**: Target either **Graphite**, **Obsidian OLED**, or **Both (Synchronized)**.
* **Titlebar Transparency Integration**: Option to simultaneously adjust Aurorae window decoration frames (`--aurorae`).
* **Non-Blocking Background Worker**: Applies changes asynchronously in a dedicated worker thread with cooperative lifecycle management, keeping the UI silky smooth.
* **High-DPI Scaling Protection**: Built with `QScrollArea` and guaranteed slider hitboxes, preventing layout compression across fractional display scales (125%, 150%, 175%, 200%).

### Launching the GUI
```bash
# Launch unified Control Center directly on the Transparency & Depth tab:
noxforge-ctl gui --tab opacity

# Or launch standalone Opacity Configurator:
noxforge-opacity --gui
```

*(Note: On headless or lightweight environments without PySide6/Qt, the tool gracefully falls back to `kdialog`, `zenity`, or CLI mode).*

---

## 4. Command-Line Interface (CLI Reference)

You can manage opacity using either `noxforge-ctl opacity` or the direct `noxforge-opacity` CLI utility:

```text
usage: noxforge-opacity [-h] [--preset PRESET] [--level LEVEL] [--opacity OPACITY]
                       [--aurorae] [--target {standard,obsidian,both}]
                       [--status] [--json] [--dry-run] [--reset]
                       [--no-reload] [--gui]
```

### Common Workflows

#### 1. Apply Recommended Frosted Glass Preset
```bash
# Via unified CLI:
noxforge-ctl opacity --preset frost

# Or via dedicated tool:
noxforge-opacity --preset frost
```

#### 2. Apply Custom Opacity Level
```bash
# Percentage notation (e.g. 75% opacity / 25% transparency):
noxforge-ctl opacity --level 75
```

#### 3. Apply to Both Panels and Window Titlebars
```bash
noxforge-ctl opacity --preset frost --aurorae
```

#### 4. Target a Specific Palette
```bash
# Apply only to Obsidian OLED theme:
noxforge-opacity --preset glass --target obsidian

# Apply only to Graphite theme:
noxforge-opacity --preset frost --target standard
```

#### 5. Inspect Current Opacity Status
```bash
# Human-readable status report:
noxforge-opacity --status

# Machine-readable JSON output:
noxforge-opacity --status --json
```

#### 6. Dry Run (Preview Changes Without Writing)
```bash
noxforge-opacity --preset glass --dry-run
```

#### 7. Reset to Factory Defaults
```bash
noxforge-ctl opacity --reset
```

---

## 5. System Safety & Packaging Protection

When NoxForge is installed through Fedora RPM (`dnf`), Arch packages (`pacman`), or system-wide in `/usr/share/`:

1. **Zero System File Mutation**: `noxforge-opacity` **never** attempts to write to `/usr/share/` or modify root files. This ensures your package manager verification (`rpm -V noxforge` or `pacman -Qk noxforge`) always passes with zero errors.
2. **User-Local Override Architecture**:
   - The configurator reads source SVGs from system or base paths.
   - It modifies opacity attributes in memory.
   - It writes the customized SVG assets into your user data directory:
     `$XDG_DATA_HOME/plasma/desktoptheme/io.github.loofiboss.noxforge.desktop/`
     (typically `~/.local/share/plasma/desktoptheme/io.github.loofiboss.noxforge.desktop/`).
3. **KDE XDG Precedence**: KDE Plasma natively prioritizes `$XDG_DATA_HOME` over `$XDG_DATA_DIRS`. Plasma seamlessly loads your customized user SVGs without any system configuration hacking.
4. **Doctor Schema 12 Coherence & Self-Healing**: The diagnostic tool `noxforge-doctor` inspects this directory and identifies user opacity customizations as:
   `[info: duplicate-customized]`
   This keeps the overall installation edition status as **`ok`** rather than flagging a conflict. Additionally, Doctor Schema 12 automatically self-heals by pruning orphaned or hollow user override directories that contain no actual customized assets.

---

## 6. Cache Invalidation & Safe Plasma Refresh

Whenever opacity settings are modified:

1. **SVG Cache Purge**: Automatically removes rendered Plasma binary theme caches:
   - `~/.cache/plasma_theme_*.kcache`
   - `~/.cache/plasma-svgelements-*`
2. **Safe D-Bus Notification**: In v19.0.0, the tool sends clean D-Bus refresh signals to KWin and Plasma Shell while avoiding deprecated methods that could cause SIGSEGV on Plasma 6.8+ / Qt 6.11.
3. If `--no-reload` is passed, disk caches and reload signals are skipped (useful for batch scripts).

---

## 7. Optimizing KWin Desktop Effects for Transparency

To achieve optimal aesthetics with transparent panels and dialogs:

1. Open **System Settings** → **Workspace Behavior** (or **Window Management**) → **Desktop Effects**.
2. Ensure **Blur** is checked and enabled.
3. Click the settings gear icon next to **Blur**:
   - Set **Blur strength** to medium or high (4–7).
   - Set **Noise strength** to low or subtle (0–2).
4. Ensure **Background contrast** is enabled for enhanced text separation over bright wallpapers.


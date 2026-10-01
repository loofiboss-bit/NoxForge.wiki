# NoxForge Control Center & Unified CLI (`noxforge-ctl`)

`noxforge-ctl` and the **NoxForge Control Center** provide a unified orchestration suite for switching palettes, customizing accent highlights, tuning transparency, managing diurnal schedules, and verifying system health across **KDE Plasma 6**.

---

## 1. Overview & Capabilities

Starting with **v14.0.0**, NoxForge includes both a full-featured command-line utility (`noxforge-ctl`) and an interactive graphical interface (**NoxForge Control Center** / `noxforge-ctl gui` / application launcher).

```text
NoxForge Orchestration Architecture
├── noxforge-ctl (Unified CLI Engine)
│   ├── switch     ── Rapid Profile Switching (Graphite ↔ Obsidian)
│   ├── accent     ── Forge Accent Matrix Selection (Lime, Cyan, Violet, Amber, System)
│   ├── status     ── Desktop Surface & Palette Inspection
│   ├── opacity    ── Panel, Popup & Titlebar Transparency Tuning
│   ├── schedule   ── Automated Day/Night Diurnal Transitions (Systemd Timer)
│   ├── doctor     ── System Integrity & Component Discovery Audit
│   └── gui        ── Interactive 3-Tab Control Center Application
└── NoxForge Control Center (PySide6 / Qt 6 GUI)
    ├── Tab 1: Profiles & Accents (Visual Switches, Badges, One-Click Apply)
    ├── Tab 2: Opacity & Glass (Live Wallpaper Blur Simulation, Preset Cards, Sliders)
    └── Tab 3: Diagnostics & Automation (Sync Status, One-Click Repair, Diurnal Toggle)
```

Key capabilities:
* **Single-Command Profile Switching**: Instantly switch between the default layered **Graphite** palette (`#0D1419`) and the pure **Obsidian OLED** true-black palette (`#000000`) across all desktop surfaces.
* **Forge Accent Matrix**: Select between curated Forge accents (`lime`, `cyan`, `violet`, `amber`, or `system`), instantly tinting Qt 6 controls and desktop markers.
* **Integrated Transparency & Frosted Glass**: Adjust panel, dialog, tooltip, and Aurorae window decoration opacity via presets (`frost`, `glass`, `solid`, etc.) or fine-grained sliders.
* **Diurnal Day/Night Automation**: Optional systemd user timer to automatically transition between Graphite during daylight hours and Obsidian at night.
* **Read-Only Diagnostics & Auto-Sync**: Integrated with `noxforge-doctor` Schema 7 to detect misaligned components and offer one-click non-destructive configuration repair.

---

## 2. Command-Line Interface Reference (`noxforge-ctl`)

### Synopsis

```bash
noxforge-ctl {switch,accent,status,opacity,doctor,schedule,gui} [options]
```

### Subcommands & Workflows

#### 1. `switch` — Profile Switching
Switch between Graphite and Obsidian profiles across all desktop surfaces (Color Scheme, Plasma Style, Aurorae Window Decorations, TabBox Task Switcher, Splash Screen, Lock Screen, and GTK Theme):

```bash
# Switch to Obsidian OLED (true pitch-black canvas #000000)
noxforge-ctl switch obsidian

# Switch to Standard Graphite (deep layered slate #0D1419)
noxforge-ctl switch graphite

# Preview configuration changes without modifying files (dry run)
noxforge-ctl switch obsidian --dry-run

# Output structured JSON for scripts, bar applets, and status monitors
noxforge-ctl switch obsidian --json
```

#### 2. `accent` — Accent Matrix Selection
Select the active Forge accent highlight from Token Schema 10:

```bash
# Active Forge Lime (#A3FF47 - default focus & tactical signal)
noxforge-ctl accent lime

# Technical Cyan (#22D3EE - information & telemetry)
noxforge-ctl accent cyan

# Restrained Violet (#A78BFA - identity counterpoint)
noxforge-ctl accent violet

# Forge Amber (#FBBF24 - warmth & caution)
noxforge-ctl accent amber

# Align with system-configured KDE accent color
noxforge-ctl accent system
```

#### 3. `status` — Desktop Inspection
Inspect the currently active profile, selected accent color, color scheme, Plasma style, Aurorae decoration, and TabBox switcher:

```bash
noxforge-ctl status
```

Example output:
```text
NoxForge Desktop Status:
  Profile:       obsidian (synchronized)
  Accent:        lime (#A3FF47)
  Color Scheme:  NoxForgeObsidian
  Plasma Style:  io.github.loofiboss.noxforge.obsidian.desktop
  Window Decos:  io.github.loofiboss.noxforge.obsidian.desktop
  TabBox:        io.github.loofiboss.noxforge.obsidian.desktop
  Lock Screen:   io.github.loofiboss.noxforge.obsidian.desktop
  Schedule:      disabled (manual control)
```

#### 4. `opacity` — Transparency Tuning
Forward commands directly to the transparency engine (`noxforge-opacity`):

```bash
# Apply recommended frosted glass preset (78% opacity with KWin blur)
noxforge-ctl opacity --preset frost

# Set custom opacity percentage
noxforge-ctl opacity --level 80

# Apply frosted glass to both panels and Aurorae titlebars
noxforge-ctl opacity --preset frost --aurorae

# Reset to factory default opacity
noxforge-ctl opacity --reset
```

#### 5. `schedule` — Diurnal Day/Night Automation
Configure an automated systemd user timer to transition between Graphite by day and Obsidian by night:

```bash
# Enable automated diurnal switching
noxforge-ctl schedule --enable

# Disable schedule and return to manual control
noxforge-ctl schedule --disable

# Inspect current timer schedule and status
noxforge-ctl schedule --status
```

#### 6. `doctor` — Diagnostic Health Check
Run full diagnostic checks to ensure all theme assets, plugins, and configs are aligned:

```bash
noxforge-ctl doctor
```

#### 7. `gui` — Launch Control Center
Launch the interactive graphical interface:

```bash
noxforge-ctl gui
```

---

## 3. Graphical Interface: NoxForge Control Center

The **NoxForge Control Center** is a modern Qt 6 / PySide6 application built specifically for Wayland. Launch it from the KDE Application Launcher under **Settings > NoxForge Control Center**, or by running `noxforge-ctl gui` in the terminal.

The interface is organized into three dedicated tabs:

### Tab 1: Profiles & Accents
* **Interactive Profile Selector**: High-contrast cards for switching between **Graphite** and **Obsidian** palettes with instant visual preview.
* **Forge Accent Matrix**: Color badges representing **Lime** (`#A3FF47`), **Cyan** (`#22D3EE`), **Violet** (`#A78BFA`), **Amber** (`#FBBF24`), and **System**. Clicking any badge immediately previews and applies the accent without restarting Plasma.
* **Instant Application**: Updates `$XDG_CONFIG_HOME/kdeglobals`, `$XDG_CONFIG_HOME/plasmarc`, `$XDG_CONFIG_HOME/kwinrc`, and sends clean D-Bus refresh signals to KWin and Plasma Shell.

### Tab 2: Opacity & Glass
* **One-Click Presets**:
  * **Solid** (`0.98`): Pure OLED solid; minimum light bleed.
  * **Original** (`0.94`): Factory default everyday precision.
  * **Frost** (`0.78`): **Recommended** balanced frosted glass with KWin Blur.
  * **Glass** (`0.60`): Translucent glass with distinct wallpaper bleed.
  * **Ultra** (`0.40`): High-transparency aesthetic.
* **Fine-Grained Granular Sliders**: Independent percentage adjustments for Panels, Dialogs, Widgets, Tooltips, and Titlebars.
* **Live Frosted Glass Simulation**: Renders a live desktop preview canvas sampling the current wallpaper from Plasma config with real-time blur filtering at 60fps.

### Tab 3: Diagnostics & Automation
* **Synchronization Monitor**: Clear visual status indicator reporting whether desktop surfaces are currently `synchronized`, `desynchronized`, or `customized`.
* **One-Click "Align Configuration"**: Instantly repairs mixed or desynchronized surfaces (equivalent to `noxforge-doctor --apply-sync`).
* **Day/Night Automation Switch**: Graphical toggle to activate or deactivate the systemd user timer for automatic day/night profile cycling.

---

## 4. Architectural Safety & Standards

* **Non-Destructive Execution**: All changes are made strictly inside `$XDG_CONFIG_HOME` and `$XDG_DATA_HOME`. System packages (`/usr/share/`, `/usr/bin/`, `/usr/lib64/`) and root filesystems are never altered, ensuring `rpm -V noxforge` and `pacman -Qk noxforge` remain pristine.
* **Graceful Fallbacks**: On minimal or headless systems without PySide6 (`python3-pyside6`) installed, `noxforge-ctl` operates completely through its command-line subcommands without raising GUI dependency errors.
* **Wayland & High-DPI Native**: Built with fractional scaling protection (100% to 200%), guaranteed touch/click hitboxes, and smooth zero-flicker transitions.

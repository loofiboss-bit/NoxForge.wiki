# NoxForge Control Center v5 & Unified CLI (`noxforge-ctl`)

`noxforge-ctl` and **NoxForge Control Center v5** provide a unified orchestration suite for switching palettes, customizing accent highlights, configuring Kinetic Iconography, tuning transparency, managing diurnal schedules, deploying Ecosystem v3 themes, and verifying system health across **KDE Plasma 6.8+**.

---

## 1. Overview & Capabilities

In **v20.0.0**, NoxForge includes an expanded command-line orchestration engine (`noxforge-ctl`) and a 5-tab interactive graphical interface (**NoxForge Control Center v5 Studio** / `noxforge-ctl gui` / application launcher).

```text
NoxForge Orchestration Architecture
├── noxforge-ctl (Unified CLI Engine)
│   ├── switch     ── Rapid Profile Switching (Graphite ↔ Obsidian)
│   ├── sync       ── Full Desktop Layer Synchronization (Plasma, GTK, Icons, Sounds)
│   ├── accent     ── Forge Accent Matrix & WCAG AA Custom Hex (#RRGGBB)
│   ├── icons      ── Kinetic Icon Studio (Custom Accent Tint & 16/22/auto Optical Mode)
│   ├── status     ── Desktop Surface & Palette Inspection
│   ├── opacity    ── Panel, Popup & Titlebar Transparency Tuning
│   ├── schedule   ── Automated Day/Night Diurnal Transitions (Configurable Times)
│   ├── ecosystem  ── Ecosystem v3 Theme Deployment (18 Apps incl. Yazi, Lazygit, Zellij, Tmux)
│   ├── flatpak    ── Read-Only Flatpak GTK/Qt/Icon Override Management
│   ├── doctor     ── System Integrity & Schema 13 Diagnostic Audit
│   └── gui        ── Interactive 5-Tab Control Center v5 Studio
└── NoxForge Control Center v5 (PySide6 / Qt 6 GUI)
    ├── Tab 1: Profile & Accent (Visual Switches, Custom Hex, Kinetic Icon Studio, Live Sync)
    ├── Tab 2: Transparency & Depth (Live Wallpaper Blur Simulation, Preset Cards, Sliders)
    ├── Tab 3: Accessibility & Motion (Reduced Motion, Plasma 6.8 Union/KWin CSD, Contrast Calculator)
    ├── Tab 4: System Health & Doctor (Doctor Schema 13 Audit, One-Click Repair, Copy Report)
    └── Tab 5: Ecosystem & Apps (18-App Ecosystem v3 Synchronization & Flatpak Overrides)
```

Key capabilities:
* **Single-Command Profile Switching**: Instantly switch between the default layered **Graphite** palette (`#0D1419`) and the pure **Obsidian OLED** true-black palette (`#000000`) across all desktop surfaces.
* **Forge Accent Matrix & Custom Hex**: Select between curated Forge accents (`lime`, `cyan`, `violet`, `amber`, `system`) or any custom hex code (`custom '#HEX'`) with mathematical relative luminance WCAG AA (4.5:1) validation and automatic GTK 3/4 synchronization.
* **Kinetic Icon Studio (`icons`)**: Customize icon accent tinting and optical icon density (`16`, `22`, `auto`) and preview live animated 16-frame sprites and Battery/Wi-Fi/Volume multi-level ladders inside Control Center v5.
* **Desktop Layer Synchronization**: The `sync` command aligns all desktop layers (Look-and-Feel, color scheme, Plasma style, widget style, window decorations, icons, cursors, sounds, and GTK 3/4 themes) in one step.
* **Developer Ecosystem v3 Integration**: Audit and deploy themes to 18 developer tools (`noxforge-ctl ecosystem apply [all|app]`) including **Yazi**, **Lazygit**, **Zellij**, **Tmux**, Ghostty, Alacritty, Kitty, Foot, btop, Neovim, Helix, Zed, Starship, Obsidian, Rofi, VS Code, Discord, and Firefox.
* **Integrated Transparency & Frosted Glass**: Adjust panel, dialog, tooltip, and Aurorae window decoration opacity via presets (`frost`, `glass`, `solid`, etc.) or fine-grained sliders.
* **Configurable Diurnal Automation**: Systemd user timer with custom transition boundaries (`--day-time` and `--night-time`) to automatically transition between Graphite during daylight hours and Obsidian at night.
* **Read-Only Diagnostics & Auto-Sync**: Integrated with `noxforge-doctor` Schema 13 (`iconLevelMatrix`, `animations`, `unionStyleStatus`, `waylandCompositor`) to detect misaligned components, audit QML variants, check reduced-motion policies, and offer one-click non-destructive configuration repair.

---

## 2. Command-Line Interface Reference (`noxforge-ctl`)

### Synopsis

```bash
noxforge-ctl {switch,sync,accent,icons,status,opacity,doctor,schedule,ecosystem,flatpak,union,kwin-csd,motion,wallpaper,export,import,preset,completion,gui} [options]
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

#### 2. `sync` — Complete Desktop Synchronization
Synchronize the full NoxForge suite across all desktop layers (Look-and-Feel, color scheme, Plasma desktop style, widget style, window decorations, icons, cursors, sounds, and GTK 3/4 themes) and apply live to running Plasma session:

```bash
# Synchronize active profile across all desktop components
noxforge-ctl sync

# Synchronize explicitly to Obsidian OLED
noxforge-ctl sync --profile obsidian

# Dry-run preview with JSON output
noxforge-ctl sync --dry-run --json
```

#### 3. `accent` — Accent Matrix & Custom Hex Selection
Select the active Forge accent highlight from Token Schema 16, or pass a custom hex color. Custom accents enforce mathematical relative luminance and require minimum 4.5:1 WCAG AA contrast against both graphite (`#141E25`) and obsidian (`#000000`) surfaces. Also automatically synchronizes user GTK 3 and GTK 4 accent overrides (`~/.config/gtk-3.0/gtk.css` and `gtk-4.0/gtk.css`):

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

# Custom hex code (WCAG AA 4.5:1 enforced)
noxforge-ctl accent custom '#22D3EE'
noxforge-ctl accent '#A78BFA'
```

#### 4. `status` — Desktop Inspection
Inspect the currently active profile, selected accent color, color scheme, Plasma style, Aurorae decoration, TabBox switcher, lock screen, and schedule timer:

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

#### 5. `opacity` — Transparency Tuning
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

#### 6. `schedule` — Diurnal Day/Night Automation
Configure an automated systemd user timer to transition between Graphite by day and Obsidian by night, with configurable transition times:

```bash
# Enable automated diurnal switching with default times (07:00 / 20:00)
noxforge-ctl schedule --enable

# Enable with custom diurnal boundaries
noxforge-ctl schedule --enable --day-time 06:30 --night-time 21:00

# Disable schedule and return to manual control
noxforge-ctl schedule --disable

# Inspect current timer schedule and status
noxforge-ctl schedule --status
```

#### 7. `ecosystem` — Developer Tools & Application Parity
Audit detection status and deploy NoxForge theme configurations to third-party developer tools and applications without touching root directories:

```bash
# Inspect detection and theme installation status across all supported tools
noxforge-ctl ecosystem status

# Deploy themes to all detected developer tools
noxforge-ctl ecosystem apply all

# Deploy themes to specific tools (e.g. Ghostty, Zed, btop, Fastfetch)
noxforge-ctl ecosystem apply ghostty zed btop fastfetch

# Dry-run preview without copying files
noxforge-ctl ecosystem apply all --dry-run --json
```

Supported ecosystem applications:
* **Terminals**: Ghostty, Alacritty, Kitty, Foot
* **Editors & IDEs**: Zed, Neovim (Lua), Helix (TOML), VS Code / Cursor
* **Shell & Monitoring**: Starship prompt, Fastfetch preset, btop system monitor
* **Browsers & Communication**: Firefox (`userChrome.css`), Discord / Vesktop

#### 8. `doctor` — Diagnostic Health Check
Run full read-only diagnostic checks to ensure all theme assets, plugins, and configs are aligned:

```bash
noxforge-ctl doctor
```

#### 9. `gui` — Launch Control Center
Launch the interactive graphical interface:

```bash
noxforge-ctl gui
```

---

## 3. Graphical Interface: NoxForge Control Center

The **NoxForge Control Center** is a modern Qt 6 / PySide6 application built specifically for Wayland. Launch it from the KDE Application Launcher under **Settings > NoxForge Control Center**, or by running `noxforge-ctl gui` in the terminal.

The interface is organized into five dedicated tabs:

### Tab 1: Profile & Accent Hub
* **Interactive Profile Selector**: High-contrast cards for switching between **Graphite** and **Obsidian** palettes with instant visual preview.
* **Forge Accent Matrix**: Color badges representing **Lime** (`#A3FF47`), **Cyan** (`#22D3EE`), **Violet** (`#A78BFA`), **Amber** (`#FBBF24`), and **System**.
* **Custom Accent Field**: Enter any custom hexadecimal color with instant mathematical relative luminance validation. If contrast against graphite (`#141E25`) or obsidian (`#000000`) is below 4.5:1, the GUI displays a clear WCAG warning before applying.
* **Instant Application & Live Sync**: Updates `$XDG_CONFIG_HOME/kdeglobals`, `$XDG_CONFIG_HOME/plasmarc`, `$XDG_CONFIG_HOME/kwinrc`, GTK 3/4 CSS overrides, and sends clean D-Bus refresh signals.

### Tab 2: Transparency & Depth Configurator
* **One-Click Presets**:
  * **Solid** (`0.98`): Pure OLED solid; minimum light bleed.
  * **Original / Subtle** (`0.94`): Factory default everyday precision.
  * **Frost** (`0.78`): **Recommended** balanced frosted glass with KWin Blur.
  * **Glass** (`0.60`): Translucent glass with distinct wallpaper bleed.
  * **Ultra / Vapor** (`0.40`): High-transparency aesthetic.
* **Granular Sliders**: Independent percentage adjustments for Panels, Dialogs, Widgets, Tooltips, and Titlebars.
* **Live Frosted Glass Simulation**: Renders a live desktop preview canvas sampling the current wallpaper from Plasma config with real-time blur filtering at 60fps.

### Tab 3: Accessibility & Motion
* **Reduced Motion Simulation & Policy**: Shows current system animation factor (`AnimationDurationFactor`) and `NOXFORGE_REDUCED_MOTION` status.
* **Live Contrast Calculator**: Real-time mathematical contrast ratio calculator testing custom colors against `#141E25` (graphite canvas) and `#000000` (obsidian canvas).
* **Kinetic Error Shake Test**: Interactive trigger testing the 220ms damped spring horizontal error-shake (+/-8px -> +/-4px -> 0px) and verifying its clean static edge-flash fallback when reduced motion is enabled.

### Tab 4: System Health & Doctor
* **Integrated Diagnostics**: Embedded `noxforge-doctor` Schema 13 report with one-click refresh.
* **Synchronization Monitor**: Visual status indicator reporting whether desktop surfaces are currently `synchronized`, `desynchronized`, or `customized`.
* **One-Click "Align Configuration"**: Instantly repairs mixed or desynchronized surfaces (equivalent to `noxforge-doctor --apply-sync`).
* **Copy Diagnostic Report**: Copies full JSON or human-readable diagnostic report for issue tracking.

### Tab 5: Ecosystem & Apps
* **Application Detection Grid**: Discovers installed developer tools (Alacritty, Kitty, Ghostty, Foot, btop, Neovim, Helix, Zed, Starship, Fastfetch, VS Code, Discord, Firefox).
* **One-Click Theme Deployment**: Deploy matching Graphite or Obsidian theme configurations to individual applications or all detected tools at once.
* **Safety Isolation**: Never writes to system files or overwrites existing configurations without explicit user action.

---

## 4. Architectural Safety & Standards

* **Non-Destructive Execution**: All changes are made strictly inside `$XDG_CONFIG_HOME` and `$XDG_DATA_HOME`. System packages (`/usr/share/`, `/usr/bin/`, `/usr/lib64/`) and root filesystems are never altered, ensuring `rpm -V noxforge` and `pacman -Qk noxforge` remain pristine.
* **Graceful Fallbacks**: On minimal or headless systems without PySide6 (`python3-pyside6`) installed, `noxforge-ctl` operates completely through its command-line subcommands without raising GUI dependency errors.
* **Wayland & High-DPI Native**: Built with fractional scaling protection (100% to 200%), guaranteed touch/click hitboxes, and smooth zero-flicker transitions.
* **Man Page Reference**: Full documentation is accessible via `man noxforge-ctl`.

# NoxForge Control Center v7 & Unified CLI (`noxforge-ctl`)

`noxforge-ctl` and **NoxForge Control Center v7** provide a unified, live-reloading orchestration suite for switching palettes, configuring the 6-accent Forge Matrix (or extracting accents directly from wallpapers), saving named presets, tuning transparency, managing diurnal schedules, deploying Ecosystem v4 themes across 25 applications, and verifying system health on **KDE Plasma 6.8+**.

---


V22 adds native window decoration controls, panel widget status and safe fixes for Doctor findings. The panel widget is included in complete-system packages and can be added manually in Plasma's widget picker.

```bash
noxforge-ctl decoration --json
noxforge-ctl applet --status --json
noxforge-ctl repair --dry-run
```

Review the proposed changes before running `noxforge-ctl repair`. The Health tab in Control Center also offers **Preview Repair** and **1-Click Safe Repair**.

## 1. Overview & Capabilities

In **v22.0.0**, NoxForge pairs the **Live Control Core** (`noxforge-ctl`) with an asynchronous, native-styled Qt 6 graphical studio (**NoxForge Control Center v7** / `noxforge-ctl gui`):

```text
NoxForge Orchestration Architecture (v22.0.0)
├── noxforge-ctl (Unified CLI & Live Control Core)
│   ├── switch     ── Rapid Profile Switching (Graphite ↔ Obsidian) + Live Hot-Reload
│   ├── apply      ── Full Initial Setup (Global Theme, Styles, Icons, Aurorae, Wallpaper)
│   ├── sync       ── Full Desktop Layer Synchronization (Plasma, GTK, Icons, Cursors, Sounds)
│   ├── accent     ── 6-Accent Matrix, Custom WCAG-AA Hex & Wallpaper Accent Extractor
│   ├── preset     ── Named Configuration Presets (save / list / apply / delete)
│   ├── fastfetch  ── Fastfetch Kinetic Studio v2 (main / cyber / minimal)
│   ├── icons      ── Duotone & Kinetic Icon Studio (Accent Tint, 16–64px Optical, Sheets)
│   ├── status     ── Desktop Surface & Palette Inspection
│   ├── opacity    ── Panel, Popup & Aurorae Titlebar Transparency Tuning
│   ├── schedule   ── Automated Day/Night Diurnal Transitions (Configurable Times)
│   ├── ecosystem  ── Ecosystem v4 Theme Deployment (25 Apps, Reversible .noxforge.bak)
│   ├── flatpak    ── Read-Only Flatpak GTK 3/4, Theme, Icon & Cursor Overrides
│   ├── union      ── KDE Plasma 6.8 Union CSS Engine (16-Module Suite)
│   ├── kwin-csd   ── Reversible KWin 6.8 Wayland CSD Window Rule Sync
│   ├── motion     ── System-Wide Reduced Motion & Kinetic Physics Policy
│   ├── wallpaper  ── Wallpaper Variant Selection & Accent-Tinted Active Rendering
│   ├── export/import ── Portable JSON Preset Export & Import
│   ├── doctor     ── System Integrity & Honest Schema 15 Diagnostic Audit
│   └── gui        ── Async Control Center v7 Studio (Native QStyle Dogfooding)
└── NoxForge Control Center v7 (PySide6 / Qt 6 GUI)
    ├── Tab 1: Profile & Accent (6 Accents, Custom Hex, Wallpaper Extractor, Presets, Icon Studio)
    ├── Tab 2: Transparency & Depth (Live 60fps Wallpaper Blur Simulation, Presets, Sliders)
    ├── Tab 3: Accessibility & Motion (Reduced Motion, Plasma 6.8 Union/KWin CSD, Contrast Calc)
    ├── Tab 4: System Health & Doctor (Doctor Schema 15 Audit, One-Click Repair, Copy Report)
    └── Tab 5: Ecosystem & Apps (25-App Ecosystem v4 Synchronization & Flatpak Overrides)
```

Key capabilities:
* **Live Hot-Reload (`reload_running_apps`)**: Profile, accent, and preset switches immediately propagate across active sessions—sending D-Bus notifications to `KGlobalSettings` and `KWin`, updating `gsettings` and GTK 3/4 CSS, signaling Kitty/Foot/Ghostty via `SIGUSR1`, refreshing `tmux`, and updating active Neovim RPC instances (skip with `--no-reload`).
* **6-Accent Forge Matrix + Wallpaper Extractor**: Choose from 6 WCAG-AA curated accents (`lime`, `cyan`, `violet`, `amber`, `crimson`, `ice`), `system`, any WCAG-AA custom hex (`#RRGGBB`), or extract an accent automatically from your active wallpaper (`--from-wallpaper [--sync-wallpaper]`).
* **Named Presets (`preset`)**: Snapshot, list, re-apply, or delete named combinations of palette, accent, opacity, and motion state.
* **Fastfetch Kinetic Studio v2 (`fastfetch`)**: Switch cleanly between `main`, `cyber`, and `minimal` telemetry layouts paired with ANSI Forge logos.
* **Async Control Center v7**: Runs all CLI operations off the UI thread via `CommandWorker(QThread)`, dogfoods the native `NoxForge` Qt 6 style plugin, and adapts live to Obsidian `#000000` surfaces.
* **Developer Ecosystem v4 Integration**: Audit, deploy, and reversibly restore themes across **25 applications** including `bat`, `delta`, `fzf`, `eza`, `wofi`, Fastfetch Kinetic Studio v2, Yazi, Lazygit, Zellij, Tmux, Ghostty, Alacritty, Kitty, Foot, btop, Neovim, Helix, Zed, Starship, Obsidian, Rofi, VS Code/Cursor, Discord/Vesktop/Equibop, Firefox/Zen/LibreWolf, and Plasma System Monitor.
* **Honest Diagnostics & Auto-Sync**: Integrated with `noxforge-doctor` **Schema 15** (`qtStyleLoadable`, `kwinBlurStatus`, `gtkImportIntegrity`, `flatpakIconAccess`, `dayNightTimerStatus`, 18 QML targets).

---

## 2. Command-Line Interface Reference (`noxforge-ctl`)

### Synopsis

```bash
noxforge-ctl {switch,apply,setup,sync,accent,preset,fastfetch,status,flatpak,motion,wallpaper,export,import,opacity,doctor,schedule,ecosystem,gui,union,kwin-csd,icons,completion} [options]
```

### Subcommands & Workflows

#### 1. `switch` & `apply` — Profile Switching & Full Setup
Switch between Graphite (`#0D1419`) and Obsidian OLED (`#000000`) across all desktop surfaces (Color Scheme, Plasma Style, Aurorae v2 Decorations, TabBox Switcher, Splash Screen, Lock Screen, and GTK 3/4):

```bash
# Switch to Obsidian OLED (true pitch-black canvas #000000) with live hot-reload
noxforge-ctl switch obsidian

# Switch to Standard Graphite (deep layered slate #0D1419)
noxforge-ctl switch graphite

# Apply full initial NoxForge setup (Global Theme, styles, icons, Aurorae, wallpaper)
noxforge-ctl apply

# Preview changes without modifying files (dry run)
noxforge-ctl switch obsidian --dry-run --json
```

#### 2. `sync` — Complete Desktop Synchronization
Synchronize the full NoxForge suite across all desktop layers (Look-and-Feel, color scheme, Plasma style, widget style, Aurorae v2, Duotone icons, Wayland cursors, Tactile Forge Audio v2, and GTK 3/4 themes):

```bash
# Synchronize active profile across all desktop components
noxforge-ctl sync

# Synchronize explicitly to Obsidian OLED
noxforge-ctl sync --profile obsidian

# Dry-run preview with JSON output
noxforge-ctl sync --dry-run --json
```

#### 3. `accent` — 6-Accent Matrix, Custom Hex & Wallpaper Extractor
Select from the 6 Token Schema 18 curated accents, extract a WCAG-AA safe accent from a wallpaper image, or pass a custom hex color (enforcing >= 4.5:1 contrast against both `#141E25` Graphite and `#000000` Obsidian). Automatically updates `kdeglobals`, Aurorae v2 user-local accent rail, GTK 3/4 CSS overrides, and live apps:

```bash
# 6 WCAG-AA Curated Forge Accents
noxforge-ctl accent lime       # Electric Lime (#A3FF47 - default)
noxforge-ctl accent cyan       # Forge Cyan (#22D3EE)
noxforge-ctl accent violet     # Cyber Violet (#A78BFA)
noxforge-ctl accent amber      # Molten Amber (#FBBF24)
noxforge-ctl accent crimson    # Forge Crimson (#FF8FA3)
noxforge-ctl accent ice        # Titanium Ice (#93C5FD)

# Align with system-configured KDE accent color
noxforge-ctl accent system

# Custom hex code (WCAG AA 4.5:1 enforced)
noxforge-ctl accent custom '#22D3EE'
noxforge-ctl accent '#93C5FD'

# Extract a WCAG-AA accent directly from the active wallpaper (or a custom path)
noxforge-ctl accent --from-wallpaper
noxforge-ctl accent --from-wallpaper /path/to/wallpaper.png --sync-wallpaper
```

#### 4. `preset` — Named Configuration Presets
Save and recall complete named NoxForge setups (palette, accent, opacity, and motion preferences):

```bash
# Save the current configuration as a named preset
noxforge-ctl preset save oled-crimson

# List all saved presets
noxforge-ctl preset list

# Apply a saved preset with live hot-reload
noxforge-ctl preset apply oled-crimson

# Delete a saved preset
noxforge-ctl preset delete oled-crimson
```

#### 5. `fastfetch` — Fastfetch Kinetic Studio v2
Manage Fastfetch Kinetic Studio v2 layouts and ANSI branding:

```bash
# Switch between main, cyber, or minimal telemetry presets
noxforge-ctl fastfetch --preset main
noxforge-ctl fastfetch --preset cyber
noxforge-ctl fastfetch --preset minimal

# Inspect currently active preset
noxforge-ctl fastfetch --status
```

#### 6. `status` — Desktop Inspection
Inspect the currently active profile, selected accent color, color scheme, Plasma style, Aurorae v2 decoration, TabBox switcher, lock screen, and schedule timer:

```bash
noxforge-ctl status
```

#### 7. `opacity` — Transparency Tuning
Forward commands directly to the transparency engine (`noxforge-opacity`):

```bash
# Apply recommended frosted glass preset (78% opacity with KWin blur)
noxforge-ctl opacity --preset frost

# Set custom opacity percentage
noxforge-ctl opacity --level 80

# Apply frosted glass to both panels and Aurorae v2 titlebars
noxforge-ctl opacity --preset frost --aurorae

# Reset to factory default opacity
noxforge-ctl opacity --reset
```

#### 8. `schedule` — Diurnal Day/Night Automation
Configure an automated systemd user timer to transition between Graphite by day and Obsidian by night:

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

#### 9. `ecosystem` & `flatpak` — Ecosystem v4 (25 Apps) & Sandbox Access
Audit detection status and reversibly deploy NoxForge themes across 25 third-party applications, and configure read-only Flatpak overrides (covering `themes`, `icons`, `cursors`, `gtk-3.0`, and `gtk-4.0`):

```bash
# Inspect detection and theme status across all 25 apps
noxforge-ctl ecosystem status

# Deploy themes to all detected applications (backs up originals as .noxforge.bak)
noxforge-ctl ecosystem apply all

# Deploy themes to specific tools
noxforge-ctl ecosystem apply bat delta fzf eza wofi fastfetch neovim

# Restore original user configs from .noxforge.bak backups
noxforge-ctl ecosystem restore all

# Enable read-only Flatpak access to themes, icons, cursors, and GTK 3/4 configs
noxforge-ctl flatpak --enable
```

#### 10. `doctor` & `gui` — Diagnostics & Control Center v7
```bash
# Run full read-only Schema 15 diagnostic audit
noxforge-ctl doctor

# Launch NoxForge Control Center v7 Studio
noxforge-ctl gui
```

---

## 3. Graphical Interface: NoxForge Control Center v7

**NoxForge Control Center v7** is a native Qt 6 / PySide6 desktop studio engineered for Wayland. Launch it from **Application Launcher > Settings > NoxForge Control Center**, or via `noxforge-ctl gui`.

In v22.0.0, Control Center v7 executes all mutations asynchronously via `CommandWorker(QThread)` (zero UI stalls), dogfoods `libnoxforge6.so` when available, and mirrors the active Graphite or Obsidian (`#000000`) canvas automatically.

### Tab 1: Profile & Accent Hub
* **Interactive Profile Selector**: Switch between **Graphite** (`#0D1419`) and **Obsidian OLED** (`#000000`) with instant hot-reload.
* **6-Accent Forge Matrix**: Select **Electric Lime** (`#A3FF47`), **Forge Cyan** (`#22D3EE`), **Cyber Violet** (`#A78BFA`), **Molten Amber** (`#FBBF24`), **Forge Crimson** (`#FF8FA3`), **Titanium Ice** (`#93C5FD`), or **System**.
* **Custom Hex & Wallpaper Extractor**: Enter any custom hex with instant WCAG-AA (4.5:1) validation, or click to sample a safe accent directly from your current wallpaper.
* **Named Presets & Duotone/Kinetic Icon Studio**: Save/load presets and inspect live 16-frame animated spinners and optical icon densities (`16–64px`).

### Tab 2: Transparency & Depth Configurator
* **One-Click Presets**: **Solid** (`0.98`), **Original** (`0.94`), **Frost** (`0.78`, recommended with KWin Blur), **Glass** (`0.60`), and **Ultra** (`0.40`).
* **Granular Sliders & Live 60fps Preview**: Independent sliders for Panels, Dialogs, Widgets, Tooltips, and Aurorae v2 Titlebars backed by live desktop wallpaper blur simulation.

### Tab 3: Accessibility & Motion
* **Reduced Motion Policy & Union/CSD Controls**: Manage `AnimationDurationFactor`, `NOXFORGE_REDUCED_MOTION`, Plasma 6.8 `plasma-union` 16-module CSS, and KWin 6.8 CSD window rules.
* **Live Contrast Calculator & Error-Shake Tester**: Verify WCAG ratios against `#141E25` and `#000000`, and preview the 220ms spring shake vs. static edge-flash fallback.

### Tab 4: System Health & Doctor (Schema 15)
* **Honest Diagnostics**: Embedded `noxforge-doctor` Schema 15 output covering `qtStyleLoadable`, `kwinBlurStatus`, `gtkImportIntegrity`, `flatpakIconAccess`, `dayNightTimerStatus`, and 18 QML targets.
* **One-Click "Align Configuration" & Report Copy**: Non-destructively aligns desynchronized surfaces (`noxforge-doctor --apply-sync`) or copies the full JSON report.

### Tab 5: Ecosystem & Apps (25 Apps)
* **25-App Detection Grid**: Shows detection, installation, and `.noxforge.bak` backup status for every Ecosystem v4 tool alongside Fastfetch Kinetic Studio v2 presets and one-click Flatpak override management.

---

## 4. Architectural Safety & Standards

* **Non-Destructive Execution**: All runtime mutations stay strictly inside `$XDG_CONFIG_HOME` and `$XDG_DATA_HOME`. System packages (`/usr/share/`, `/usr/bin/`, `/usr/lib64/`) are never modified, preserving clean `rpm -V noxforge` and `pacman -Qk noxforge` checks.
* **Graceful Fallbacks**: On headless or minimal environments without `python3-pyside6`, all `noxforge-ctl` CLI commands work completely without GUI dependencies.
* **Wayland & High-DPI Native**: Built with fractional scaling guardrails (100%–200%) and clean zero-flicker hot-reload signals.
* **Man Page Reference**: Full CLI reference available via `man noxforge-ctl`.

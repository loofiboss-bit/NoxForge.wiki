# Opacity & Transparency Configurator (`noxforge-opacity`)

`noxforge-opacity` configures surface transparency and frosted glass effects across NoxForge Plasma Desktop Themes and **Aurorae v2** window decorations on **KDE Plasma 6.8+**.

In **v21.0.0**, opacity tuning is fully integrated into the **Live Control Core** (`noxforge-ctl opacity`), Named Presets (`noxforge-ctl preset`), and **Tab 2 (Transparency & Depth)** of **NoxForge Control Center v6**.

---

## 1. Overview & Visual Design

NoxForge ships with OLED-first high factory opacity (`94%–98%`) across Graphite (`#0D1419`) and Obsidian (`#000000`) surfaces to maximize contrast and eliminate visual clutter.

When you want frosted glass panels, popups, or Aurorae v2 titlebars paired with KDE's **KWin Blur** effect, `noxforge-opacity` applies precision transparency safely, reversibly, and without root privileges.

<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/noxforge-opacity-gui.png" width="900" alt="NoxForge Depth & Opacity Configurator Qt 6 Interface" />
  <p><em>Real-time 60fps desktop preview with simulated frosted glass blur, preset cards, and independent sliders.</em></p>
</div>

---

## 2. Presets & Recommended Values

| Preset | Panel | Dialogs & Menus | Widgets & Popups | Tooltips | Titlebars (Active / Inactive) | Description |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`solid`** | 98% | 99% | 98% | 100% | 100% / 90% | Pure OLED solid; minimal light bleed |
| **`original`** | 94% | 94% | 92% | 96% | 100% / 90% | Factory default NoxForge everyday precision |
| **`frost`** *(rec.)* | **78%** | **78%** | **76%** | **88%** | **85% / 75%** | **Recommended** balanced frosted glass with KWin Blur |
| **`glass`** | 60% | 62% | 60% | 80% | 75% / 65% | Translucent glass; distinct wallpaper bleed |
| **`ultra`** | 40% | 45% | 40% | 70% | 60% / 50% | High transparency; pair with dark wallpapers |

---

## 3. Interactive Graphical Interface (Control Center v6 & Standalone)

Accessible inside **Tab 2 of Control Center v6** (`noxforge-ctl gui --tab opacity`) or standalone via `noxforge-opacity --gui`:

* **Live 60fps Desktop Preview**: Renders panels, launcher menus, taskbar, clock, and window frames against your active Plasma wallpaper with live blur simulation.
* **Dual Palette Targeting**: Target **Graphite**, **Obsidian OLED**, or **Both**.
* **Aurorae v2 Titlebar Integration**: Optionally adjust Aurorae v2 window frame opacity (`--aurorae`) while preserving stepped ambient shadows and flush maximized frames.
* **Async Background Execution**: Runs changes off the UI thread so sliders and previews remain silky smooth across fractional scales (`100%–200%`).

```bash
# Launch Control Center v6 directly on the Transparency & Depth tab:
noxforge-ctl gui --tab opacity

# Or launch standalone Opacity Configurator:
noxforge-opacity --gui
```

---

## 4. Command-Line Reference

```text
usage: noxforge-opacity [-h] [--preset PRESET] [--level LEVEL] [--opacity OPACITY]
                       [--aurorae] [--target {standard,obsidian,both}]
                       [--status] [--json] [--dry-run] [--reset]
                       [--no-reload] [--gui]
```

### Common Workflows
```bash
# Apply recommended frosted glass preset (78% opacity)
noxforge-ctl opacity --preset frost

# Apply custom opacity percentage (e.g. 75%)
noxforge-ctl opacity --level 75

# Apply frosted glass to both Plasma panels and Aurorae v2 titlebars
noxforge-ctl opacity --preset frost --aurorae

# Target only Obsidian OLED or only Graphite
noxforge-opacity --preset glass --target obsidian
noxforge-opacity --preset frost --target standard

# Inspect current opacity status (text or JSON)
noxforge-opacity --status
noxforge-opacity --status --json

# Dry-run preview without writing
noxforge-opacity --preset glass --dry-run

# Reset to factory defaults
noxforge-ctl opacity --reset
```

---

## 5. System Safety & Doctor Schema 14 Coherence

When installed via Fedora RPM (`dnf`) or Arch (`pacman`):
1. **Zero System File Mutation**: Never writes to `/usr/share/`, keeping `rpm -V noxforge` and `pacman -Qk noxforge` 100% clean.
2. **User-Local Override Architecture**: Writes customized `.svgz` assets cleanly into `~/.local/share/plasma/desktoptheme/io.github.loofiboss.noxforge*.desktop/`, which KDE prioritizes via XDG precedence.
3. **Doctor Schema 14 Recognition**: `noxforge-doctor` identifies user opacity customizations as `[info: duplicate-customized]` (keeping edition status `ok`) and audits KWin blur availability under `kwinBlurStatus`.

---

## 6. Cache Invalidation & Safe Plasma 6.8 Refresh

Whenever opacity changes are applied:
1. Purges Plasma's binary SVG caches (`~/.cache/plasma_theme_*.kcache`, `~/.cache/plasma-svgelements-*`).
2. Sends safe Plasma 6.8+ / Qt 6.11 D-Bus refresh signals to KWin and Plasma Shell (pass `--no-reload` in batch scripts to skip).

---

## 7. Optimizing KWin Blur for Frosted Glass

1. Open **System Settings** → **Window Management** → **Desktop Effects**.
2. Enable **Blur** (verified automatically by `noxforge-doctor` `kwinBlurStatus`).
3. Recommended settings: **Blur strength** `4–7`, **Noise strength** `0–2`, with **Background contrast** enabled.

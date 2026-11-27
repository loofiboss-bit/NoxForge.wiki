# Look-and-Feel, Plasma Style & Union CSS (NoxForge 21.0.2)

The shell visual experience of NoxForge is driven by three tightly coordinated pillars: the **Global Theme (Look-and-Feel)**, the **Plasma Style (Desktop Theme)**, and the **10-Module Plasma 6.8 Union CSS Engine** (`plasma-union`).

In **v21.0.2**, NoxForge expands single-source QML authority (`qml/shared/`, Schema 2) to **18 generated variant files** across Standard Graphite and True Obsidian OLED — adding native **OSD** (`Osd.qml`, `OsdItem.qml`) and **SystemDialog** (`SystemDialog.qml`) surfaces — overhauls 6 Plasma widget SVG sheets with deterministic cross-platform `.svgz` output, and deepens Plasma 6.8 Union CSS to 10 modular stylesheets.

---

## 1. Look-and-Feel Packages (18 Single-Source QML Variants)

NoxForge ships two coordinated Look-and-Feel packages:
* `io.github.loofiboss.noxforge.desktop` (**Graphite** `#0D1419`)
* `io.github.loofiboss.noxforge.obsidian.desktop` (**Obsidian OLED** `#000000`)

All **18** QML files across Graphite and Obsidian (LockScreen, SDDM, TabBox `main` + `Switcher`, Splash, Logout, `osd/Osd.qml`, `osd/OsdItem.qml`, and `systemdialog/SystemDialog.qml`) are deterministically generated from 9 canonical templates in `qml/shared/` and audited by `noxforge-doctor` Schema 14 (`qmlVariantDrift`).

### On-Screen Display (OSD) — *New in v21.0.2*
Generated from `qml/shared/osd/Osd.qml` and `qml/shared/osd/OsdItem.qml`:
* **Forge Geometry**: Renders volume, brightness, keyboard backlight, and microphone mute feedback on a `surfaceOverlay` pill with a crisp 1px `edgeHighlight` perimeter and signature Forge Notch accent cue.
* **Precision Progress Rail**: High-contrast dynamic accent fill bar paired with crisp numeric readouts and accessible `Accessible.role` / `Accessible.name` labels.
* **Reduced Motion Safe**: Respects `MotionPolicy.qml` for instant zero-lag appearance when system animations are disabled.

### System & Polkit Dialogs (`SystemDialog.qml`) — *New in v21.0.2*
Generated from `qml/shared/systemdialog/SystemDialog.qml`:
* **Unified Authentication & Permission Cards**: Brings Plasma 6 system dialogs (Polkit privilege elevation, device prompts, confirmation sheets) into full Graphite/Obsidian token parity with sunken inputs, 2px active accent focus rings, and keyboard-accessible action buttons.

### Native Plasma 6 / Wayland Lock Screen
Generated from `qml/shared/lockscreen/LockScreen.qml`:
* **OLED & Graphite Canvases**: Pure `#000000` pitch-black OLED surface or deep `#0D1419` Graphite slate.
* **Centered Time & Date Typography**: Fixed horizontal numeric metrics prevent layout jitter as seconds/minutes update.
* **Kinetic Password Input & Focus Ring**: High-contrast active accent focus ring, accessible `Show/Hide Password` toggle (5-second auto-hide), and `allowEmptyPassword=false` security default.
* **Kinetic Error-Shake & Static Edge-Flash**: 220ms damped horizontal spring error-shake on auth failure, cleanly replaced by a 220ms static edge-flash in `ColorScheme-NegativeText` under reduced motion.
* **Guarded LoofiFaceID Factor**: Checks `typeof faceAuthenticator !== "undefined"` and falls back silently to password entry when absent.
* **MPRIS Media & Live Status Badges**: Compact media controls, vector network/battery badges, and continuous-path `NoxForgeLockup.svg` / `NoxForgeMark.svg` branding.

### Splash Screen & Logout Overlay
* **Splash (`qml/shared/splash/Splash.qml`)**: Continuous-path Forge Identity mark, tracked `NOXFORGE` wordmark, and 3px pill progress rail obeying `MotionPolicy.qml`.
* **Logout (`qml/shared/logout/Logout.qml`)**: Centered `surfaceOverlay` card (8px radius) keeping destructive actions visually restrained until hovered or focused.

---

## 2. Plasma Style (Desktop Theme)

The Plasma Style skins panels, widgets, system tray, notifications, popups, and application launchers across **43 semantic widget families**.

| Blur Enabled (Normal) | Blur Disabled (Fallback / Low-Spec) |
| :---: | :---: |
| ![Launcher with Blur](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/launcher.png) | ![Launcher without Blur](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/launcher-no-blur.png) |

### v21.0.2 Plasma Widget SVG Overhaul
Six core widget sheets were redesigned with crisp Duotone-aligned vector geometry and compressed with NoxForge's deterministic cross-platform pure-Python `.svgz` encoder:
* `widgets/notes.svgz` — Sticky note surfaces in Graphite, Obsidian, and tactical accent tints.
* `widgets/clock.svgz` — Analog clock dial, minute ticks, and precision Forge hands.
* `widgets/calendar.svgz` — Event markers and today highlight indicators.
* `widgets/analog_meter.svgz` — Technical gauge dial and needle geometry for system telemetry widgets.
* `widgets/glowbar.svgz` — Clean edge reveal bar for auto-hiding panels (filter-free).
* `widgets/checkmarks.svgz` — Precision checkbox and radio check glyphs.

### Blur-Independent Legibility & KF6Svg-Safe Styling
* Every panel, dialog, and popup uses calibrated tonal Graphite or Obsidian fills with zero SVG Gaussian blur or glow filters.
* Custom surface, border, and hover classes live in dedicated `<style id="noxforge-plasma-style">` blocks separate from `<style id="current-color-scheme">` so Plasma 6.8's `KF6Svg` stylesheet injection never drops custom perimeter highlights or hover states.
* Whether KWin Blur is enabled or disabled (e.g., VMs or low-power laptops), all surfaces retain full WCAG AAA/AA text legibility.

---

## 3. Plasma 6.8 Union Style Engine (10-Module CSS Suite)

NoxForge v21.0.2 ships a complete **10-module CSS architecture** for KDE Plasma 6.8's `plasma-union` styling engine in both `noxforge` and `noxforge-obsidian` variants:
* Modular stylesheets covering color tokens, buttons & controls, text inputs, menus & popups, list/tree views, tabs, scrollbars, dialogs, sliders, and focus rings—bound dynamically to `KColorScheme` (`kcolorschemeBinding: true`).
* Managed non-destructively via:
  ```bash
  noxforge-ctl union --status
  noxforge-ctl union --enable
  ```

---

## 4. Transparency & Opacity Customization

NoxForge ships with high factory opacity (`94%–98%`) for crisp contrast on OLED and dark monitors. Dial in frosted glass translucency anytime via Control Center v6 or CLI:

```bash
# Recommended frosted glass (78% opacity with KWin Blur):
noxforge-ctl opacity --preset frost

# Include Aurorae v2 window titlebars:
noxforge-ctl opacity --preset frost --aurorae

# Or launch Control Center v6 directly:
noxforge-ctl gui
```

See the [Opacity & Transparency Configurator Manual](Opacity-and-Transparency-Configurator) for full details.

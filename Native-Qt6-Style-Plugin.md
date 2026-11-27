# Native Qt 6 Style Plugin (`libnoxforge6.so`) — NoxForge 21.0.2

The complete-system edition of NoxForge includes a native C++20 Qt 6 widget style plugin (`libnoxforge6.so`) that brings full Graphite, Obsidian OLED, and 6-Accent Forge Matrix fidelity to native Qt Widgets applications (Dolphin, Kate, KWrite, System Settings, KMail, and NoxForge Control Center v6).

---

## 1. Architecture & v21.0.2 Engineering Upgrades

* **`QCommonStyle` Implementation**: Clean C++20 subclass of `QCommonStyle` using strictly public Qt 6 APIs (`Qt6Core`, `Qt6Gui`, `Qt6Widgets`) — zero private Qt headers, ensuring binary stability across Qt 6.7–6.11+.
* **Event-Driven Palette & Accent Cache (v21.0.2)**: Replaced legacy 1000ms timer polling with an event-driven **`QFileSystemWatcher`** (monitoring `kdeglobals` and `~/.config/noxforge/accent.conf`) combined with **`QEvent::ApplicationPaletteChange`** invalidation. Result: instant runtime palette/accent updates across open apps with **zero periodic polling wakeups**.
* **6-Accent Matrix + `QPalette::Accent` Harmonization**: Supports all 6 Token Schema 17 presets (`lime`, `cyan`, `violet`, `amber`, `crimson`, `ice`), Qt 6.6+ `QPalette::Accent`, and WCAG-AA custom hexes. Dynamically harmonizes `activeSurfaceSelected` and `activeAccentSoft` so selected rows never suffer green-tint bleed on non-lime accents.
* **Expanded Native Widget Coverage (v21.0.2)**: Added Forge-crafted rendering for **`CC_Dial`**, **`CC_MdiControls`**, **`CC_TitleBar`**, **`CC_Slider` tick marks**, **`CC_SpinBox` steppers**, **`QDockWidget`** titlebars & crisp 1px structural dock dividers (`PM_DockWidgetSeparatorExtent = 1`, `PM_SplitterWidth = 4`), **`QRubberBand`** selection overlays, and **`QToolBar`** handles & separators.
* **Dynamic `QMenu` Geometry**: Computes DPI-aware `QFontMetrics` bounding boxes so menu labels and shortcut accelerators never clip or truncate under Wayland fractional scaling (`100%–200%`).
* **Dogfooded in Control Center v6**: NoxForge Control Center v6 renders natively through `libnoxforge6.so` when installed.

---

## 2. Dynamic Palette & 6-Accent Resolution

The plugin resolves Graphite (`NoxForgePalette::Standard`) vs. Obsidian OLED (`NoxForgePalette::Obsidian`) from the active `QPalette` and resolves the active accent across cascading tiers:

1. `NOXFORGE_ACCENT_HEX` / `NOXFORGE_ACCENT` environment variables (`lime`, `cyan`, `violet`, `amber`, `crimson`, `ice`, or `#RRGGBB`).
2. User accent config in `~/.config/noxforge/accent.conf` (watched live by `QFileSystemWatcher`).
3. KDE configuration in `kdeglobals [General] AccentColor` (watched live by `QFileSystemWatcher`).
4. Qt 6 `QPalette::Accent` and `QPalette::Highlight` roles (refreshed on `ApplicationPaletteChange`).

All focus rings, selection rails, active tabs, toggle switches, dials, sliders, and progress bars update immediately without restarting applications.

---

## 3. The `NoxForgeMotion` Event Filter (Zero Idle Wakeups)

Smooth interactive transitions are driven by `NoxForgeMotion`:
* **Active-Only `QBasicTimer`**: Starts only while a widget hover, press, or indeterminate busy progress bar is actively animating; tears down immediately on completion or widget hide/destroy — **zero idle timer wakeups** for laptop battery life.
* **System Policy & Reduced Motion**: Honors `SH_Widget_Animation_Duration`, `QStyleHints::useHoverEffects()`, and reduced-motion settings (collapsing all transition durations to `0 ms`).

---

## 4. Control Metrics & Interaction States

| Control Element | Dimension / Radius | Idle Appearance | Interactive Response |
| :--- | :--- | :--- | :--- |
| **Push Button** | Height: 32px (std), 40px (large)<br>Radius: 4px | `surfaceRaised`<br>Border: 1px `outlineMuted` | **Hover** (120ms): `surfaceHover`<br>**Pressed** (90ms): `surfaceSunken`<br>**Focus**: 2px active accent ring |
| **Line Edit / SpinBox** | Height: 32px<br>Radius: 4px | `surfaceSunken`<br>Border: 1px `outlineMuted` | **Focus**: 2px active accent ring + refined stepper arrows |
| **Checkbox / Radio** | Size: 18×18px<br>Radius: 4px / Circle | `surfaceSunken`<br>Border: 1px `outlineMuted` | **Checked**: Active accent indicator mark |
| **Toggle Switch** | Height: 20px, Width: 38px | Sunken track, neutral pill | **Active** (120ms): Active accent fill with high-contrast pill |
| **Slider & Dial** | 4px groove / crisp ticks & radial arc | `surfaceSunken` track | Active accent filled span, tick alignment & focused handle |
| **Scrollbar** | Width: 8px compact | Sunken track | 4px pill thumb; smooth hover expansion |
| **Menu / Popup** | Dynamic layout; Radius: 8px | `surfaceOverlay`<br>1px `edgeHighlight` | Selected item: dynamic `activeSurfaceSelected` + 3px accent rail |
| **Dock / MDI / Toolbar** | 4px grid alignment | `surface` / `surfaceRaised` | Precision grip handles, titlebar buttons & rubber-band selection |
| **Progress Bar** | Height: 6px | Sunken groove | Active accent or Cyan (`#22D3EE`) fill; 900ms indeterminate sweep |

---

## 5. Verification, Loadability & Sanitizer Gate

`libnoxforge6.so` is verified at build time and live runtime:
* **75 Offscreen CTest Cases**: Validates widget painting (including dials, sliders, spinboxes, docks, MDI, toolbars, rubberbands), palette switching, 6-accent tinting, `QFileSystemWatcher` refresh, and fractional `QMenu` geometry.
* **4 ASan / UBSan Sanitizer Probes**: Clean builds and execution under AddressSanitizer and UndefinedBehaviorSanitizer with zero leaks or UB.
* **Honest Doctor Verification (Schema 14)**: `noxforge-doctor --json` includes `qtStyleLoadable` to verify the installed `libnoxforge6.so` is genuinely discoverable and loadable on the host Qt 6 runtime.
* **336-Test Release Gate**: Runs alongside **257 Python tests** (`pytest`) and **22 `validate.py` checks** on every CI and release build.

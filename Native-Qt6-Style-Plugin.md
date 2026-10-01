# Native Qt 6 Style Plugin (NoxForge 14.0.0)

The complete-system edition of NoxForge includes a high-performance, native C++ Qt 6 style plugin (`libnoxforge6.so`).

It translates the NoxForge design language into native Qt Widgets (such as Dolphin, Kate, KWrite, System Settings, and KMail), ensuring Qt applications look and behave identically to the Plasma Quick shell.

---

## 1. Architecture & Design Principles

* **`QCommonStyle` Implementation**: Derived cleanly from Qt's standard `QCommonStyle` using modern C++20.
* **Dynamic Palette & Accent Engine**: In Version 14, the plugin dynamically switches between **Graphite** (`NoxForgePalette::Standard`) and **Obsidian OLED** (`NoxForgePalette::Obsidian`) palettes and adapts to the Forge Accent Matrix (`lime`, `cyan`, `violet`, `amber`) at runtime without requiring desktop or application restarts.
* **Dynamic QMenu Geometry**: Intelligent action item margins, paddings, and font metrics prevent text clipping or label truncation across diverse font sizes, DPI settings, and fractional scaling factors (100% to 200%).
* **Pure Public Qt APIs**: The plugin uses strictly public Qt 6 APIs (`Qt6Core`, `Qt6Gui`, `Qt6Widgets`). It completely eschews private Qt headers, guaranteeing binary stability and forward compatibility across Qt 6.7, 6.8, 6.9, 6.10, and 6.11+ updates.
* **Deterministic Metrics**: Every margin, padding, border radius, and icon size is aligned to the 4px base grid defined in `design/tokens.json`.

---

## 2. Dynamic Palette & Accent Architecture

The plugin implements dual palette authority directly in C++:

```cpp
namespace NoxForgePalette {
    namespace Standard {
        // Graphite base: #0D1419 canvas, #141E25 surface, #1B2831 raised controls
    }
    namespace Obsidian {
        // True black base: #000000 canvas, #0A0F13 surface, #121B21 raised controls
    }
}
```

### Dynamic Accent Matrix Adaptation
In v14, the style engine queries the active accent highlight in three cascading tiers:
1. `NOXFORGE_ACCENT` environment variable (`lime`, `cyan`, `violet`, `amber`).
2. KDE configuration in `kdeglobals [General] AccentColor`.
3. Standard `QPalette::Highlight` color roles.

All widgets—including focus rings, selection rails, active tab indicators, and progress bars—immediately conform to the resolved accent with verified WCAG contrast.

---

## 3. Dynamic QMenu & Layout Precision

A common failure mode of custom desktop styles on fractional scales (e.g. 125%, 150%, 175%) is clipped action labels or compressed submenus in `QMenu` and `QMenuBar`.

NoxForge v14 introduces dynamic geometry layout calculations in `NoxForgeStyle`:
* **Font Metric Awareness**: Computes exact text bounding boxes using `QFontMetrics` and DPI-adjusted font points.
* **Fractional Padding Guardrails**: Maintains guaranteed horizontal and vertical padding for check indicators, action icons, label text, and keyboard shortcut accelerators.
* **Zero Truncation**: Eliminates text ellipsis truncation in menus across all Wayland fractional scaling factors.

---

## 4. Dynamic Toggle Switches

* **High-Contrast Track & Indicator**: Toggle switches render with a defined sunken track and a distinct high-contrast indicator pill.
* **Instant State Feedback**: Transitions smoothly within 120ms (`productiveMs`) when toggled, adopting the active Forge accent highlight when enabled.

---

## 5. The `NoxForgeMotion` Event Filter

Smooth visual feedback is powered by an internal event filter (`NoxForgeMotion`) engineered for minimal energy consumption.

### Zero Idle Wakeups
* **Active-Only `QBasicTimer`**: A single shared timer runs only when a transition (hover, press, or indeterminate busy indicator) is actively animating.
* **Immediate Idle Teardown**: As soon as animations finish, or if widgets are hidden, disabled, or destroyed, the timer stops immediately. The plugin triggers **zero timer wakeups when idle**, preserving battery life on laptops.

### Animation Tokens & Scales
* **Duration Inheritance**: Resolves animation durations from KDE's configured short animation setting via `SH_Widget_Animation_Duration`.
* **Reduced Motion & Accessibility**: If the user enables "Reduced Motion" or disables desktop animations, all transition durations collapse immediately to `0 ms`, switching states instantaneously.
* **Respects System Hints**: Conforms to `QStyleHints::useHoverEffects()`.

---

## 6. Control Metrics & Interaction States

| Control Element | Dimension / Radius | Idle Appearance | Interactive Response |
| :--- | :--- | :--- | :--- |
| **Push Button** | Height: 32px (std), 36px (large)<br>Radius: 4px | `surfaceRaised`<br>Border: 1px `outlineMuted` | **Hover** (120ms): `surfaceHover`<br>**Pressed** (90ms): `surfaceSunken`<br>**Focus**: 2px active accent ring |
| **Line Edit / Input** | Height: 32px<br>Radius: 4px | `surfaceSunken`<br>Border: 1px `outlineMuted` | **Focus**: 2px active accent focus ring inside bounds |
| **Checkbox / Radio** | Size: 18×18px<br>Radius: 4px (check) / Circle (radio) | `surfaceSunken`<br>Border: 1px `outlineMuted` | **Checked**: Active accent indicator mark |
| **Toggle Switch** | Height: 20px, Width: 38px | Sunken track, neutral pill | **Active**: Active accent fill with high-contrast pill |
| **Scrollbar** | Width: 8px compact | Sunken track | 4px pill thumb; expands slightly on hover |
| **Menu / Popup** | Dynamic layout; Radius: 8px | `surfaceOverlay`<br>1px `edgeHighlight` | Selected item: neutral `#223429` with 3px accent rail |
| **Progress Bar** | Height: 6px | Sunken groove | Cyan (`#22D3EE`) fill; 900ms smooth indeterminate cycle |

---

## 7. Verification & Testing Standards

The Qt 6 style plugin is validated against extensive test matrices:
* **72 Offscreen CTest Cases**: Tests widget painting, state changes, palette inheritance, and geometry under headless virtual framebuffers.
* **Sanitizer Coverage**: Code passes compilation and runtime testing under AddressSanitizer (ASan) and UndefinedBehaviorSanitizer (UBSan) with zero leaks or memory violations.

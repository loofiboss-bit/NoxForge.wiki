# Native Qt 6 Style Plugin

The complete-system edition of NoxForge includes a high-performance, native C++ Qt 6 style plugin (`libnoxforge6.so`).

It translates the NoxForge design language into native Qt Widgets (such as Dolphin, Kate, KWrite, System Settings, and KMail), ensuring Qt applications look and behave identically to the Plasma Quick shell.

---

## 1. Architecture & Design Principles

* **`QCommonStyle` Implementation**: Derived cleanly from Qt's standard `QCommonStyle` using modern C++20.
* **Pure Public Qt APIs**: The plugin uses strictly public Qt 6 APIs (`Qt6Core`, `Qt6Gui`, `Qt6Widgets`). It completely eschews private Qt headers, guaranteeing binary stability and forward compatibility across Qt 6.7, 6.8, 6.9, 6.10, and 6.11 updates.
* **Deterministic Metrics**: Every margin, padding, border radius, and icon size is aligned to the 4px base grid defined in `design/tokens.json`.

---

## 2. The `NoxForgeMotion` Event Filter

Smooth visual feedback is powered by an internal event filter (`NoxForgeMotion`) engineered for minimal energy consumption.

### Zero Idle Wakeups
* **Active-Only `QBasicTimer`**: A single shared timer runs only when a transition (hover, press, or indeterminate busy indicator) is actively animating.
* **Immediate Idle Teardown**: As soon as animations finish, or if widgets are hidden, disabled, or destroyed, the timer stops immediately. The plugin triggers **zero timer wakeups when idle**, preserving battery life on laptops.

### Animation Tokens & Scales
* **Duration Inheritance**: Resolves animation durations from KDE's configured short animation setting via `SH_Widget_Animation_Duration`.
* **Reduced Motion & Accessibility**: If the user enables "Reduced Motion" or disables desktop animations, all transition durations collapse immediately to `0 ms`, switching states instantaneously.
* **Respects System Hints**: Conforms to `QStyleHints::useHoverEffects()`.

---

## 3. Control Metrics & Interaction States

| Control Element | Dimension / Radius | Idle Appearance | Interactive Response |
| :--- | :--- | :--- | :--- |
| **Push Button** | Height: 32px (std), 36px (large)<br>Radius: 4px | `surfaceRaised` (`#1B2831`)<br>Border: 1px `outlineMuted` | **Hover** (120ms): `surfaceHover` (`#283942`)<br>**Pressed** (90ms): `surfaceSunken` (`#10191F`)<br>**Focus**: 2px `#A3FF47` ring |
| **Line Edit / Input** | Height: 32px<br>Radius: 4px | `surfaceSunken` (`#10191F`)<br>Border: 1px `outlineMuted` | **Focus**: 2px `#A3FF47` focus ring inside bounds |
| **Checkbox / Radio** | Size: 18×18px<br>Radius: 4px (check) / Circle (radio) | `surfaceSunken`<br>Border: 1px `outlineMuted` | **Checked**: `#A3FF47` indicator mark |
| **Scrollbar** | Width: 8px compact | Sunken track | 4px pill thumb; expands slightly on hover |
| **Menu / Popup** | Radius: 8px | `surfaceOverlay` (`#22323B`)<br>1px `edgeHighlight` | Selected item: neutral `#223429` with 3px lime rail |
| **Progress Bar** | Height: 6px | Sunken groove | Cyan (`#22D3EE`) fill; 900ms smooth indeterminate cycle |

---

## 4. Verification & Testing Standards

The Qt 6 style plugin is validated against extensive test matrices:
* **72 Offscreen CTest Cases**: Tests widget painting, state changes, palette inheritance, and geometry under headless virtual framebuffers.
* **Sanitizer Coverage**: Code passes compilation and runtime testing under AddressSanitizer (ASan) and UndefinedBehaviorSanitizer (UBSan) with zero leaks or memory violations.

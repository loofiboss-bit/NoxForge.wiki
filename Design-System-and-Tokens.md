# Design System & Tokens

The **NoxForge Design System** defines the authoritative rules, tokens, and metrics governing every component across the desktop. It is codified in `design/tokens.json` and mechanically enforced across C++, QML, SVG, and CSS.

---

## 1. Design Character: Ecosystem & App Parity

The system balances industrial restraint with tactical precision:
* **Tonal Hierarchy**: Elevation and layering are communicated through controlled grayscale lightness values rather than stacked border outlines or heavy shadows.
* **Disciplined Accent**: Electric lime (`#A3FF47`) acts exclusively as a high-priority signal: keyboard focus, the single primary action in a dialog, and active selection markers. It is never used as an ambient fill or decorative background.
* **The Forge Notch**: A signature 4px 45° chamfered detail applied to top-left corners of active, focused, or branded surfaces.
* **Compositor Independence**: All UI elements remain fully legible and high-contrast even when compositor effects (such as background blur) are disabled.
* **Cross-Application Authority**: Version 12 carries the same token contract into GTK 3/4, KSyntaxHighlighting, VS Code/Cursor, and the Big Four Wayland terminal configurations.

The V12 token source uses schema 8. Syntax roles cover keywords, functions,
strings, types, numbers, comments, operators, and variables for both Graphite
and Obsidian palettes.

---

## 2. Surface Hierarchy Tokens

NoxForge organizes all visual elements into five foundational layers:

| Layer | Token | Hex Value | RGB | Role / Usage |
| :--- | :--- | :--- | :--- | :--- |
| **Canvas** | `background` | `#0D1419` | `13, 20, 25` | Deepest root level; desktop workspace background |
| **Sunken** | `surfaceSunken` | `#10191F` | `16, 25, 31` | Recessed containers, text input fields, table data wells |
| **Surface** | `surface` | `#141E25` | `20, 30, 37` | Application windows, panels, stable containers |
| **Raised** | `surfaceRaised` | `#1B2831` | `27, 40, 49` | Interactive buttons, cards, unselected tabs |
| **Overlay** | `surfaceOverlay` | `#22323B` | `34, 50, 59` | Context menus, dropdown popups, Alt+Tab switchers |

### Auxiliary Surface Tokens
* **`surfaceHover`** (`#283942`): Subtle lightening for interactive hover feedback.
* **`surfaceSelected`** (`#223429`): Neutral olive-tinted surface for selected list rows.
* **`edgeHighlight`** (`#4B606A`): 1px perimeter border on active windows and popups.
* **`outlineMuted`** (`#354852`): 1px perimeter border on inactive surfaces and dividers.

---

## 3. Accent Budget & Semantic Colors

| Token | Hex Value | Role | Usage Constraints |
| :--- | :--- | :--- | :--- |
| **`accent`** | `#A3FF47` | Electric Lime | Focus rings, active rails, max 1 primary button per group |
| **`accentPressed`**| `#82D936` | Darker Lime | Active button pressed state (90ms) |
| **`accentSoft`** | `#243528` | Deep Olive | Low-contrast background behind lime glyphs |
| **`detailCyan`** | `#22D3EE` | Technical Cyan | Indeterminate busy spinners and informational pips |
| **`detailViolet`**| `#A78BFA` | Restrained Violet| Rare identity accent counterpoint |
| **`negative`** | `#FF6B7A` | Semantic Red | Destructive buttons (on hover/press), error prompts |
| **`neutral`** | `#FBBF24` | Warning Amber | Non-critical alerts and caution states |

---

## 4. Contrast Contract & WCAG Compliance

All semantic pairs are calculated from locked sRGB coordinates, meeting or exceeding WCAG guidelines:

| Semantic Pair | Foreground / Background | Contrast Ratio | Minimum Standard | Compliance Status |
| :--- | :--- | :---: | :---: | :---: |
| `primary-on-canvas` | `textPrimary` / `background` | **16.16 : 1** | 7.0 : 1 | **WCAG AAA** Pass |
| `primary-on-sunken` | `textPrimary` / `surfaceSunken` | **15.65 : 1** | 7.0 : 1 | **WCAG AAA** Pass |
| `primary-on-surface`| `textPrimary` / `surface` | **14.76 : 1** | 7.0 : 1 | **WCAG AAA** Pass |
| `primary-on-control`| `textPrimary` / `surfaceRaised` | **13.49 : 1** | 7.0 : 1 | **WCAG AAA** Pass |
| `primary-on-overlay`| `textPrimary` / `surfaceOverlay`| **12.16 : 1** | 7.0 : 1 | **WCAG AAA** Pass |
| `secondary-on-canvas`| `textSecondary` / `background`| **8.76 : 1** | 4.5 : 1 | **WCAG AAA** Pass |
| `disabled-on-control`| `textDisabled` / `surfaceRaised`| **3.93 : 1** | 3.0 : 1 | **WCAG AA** Pass |
| `primary-action` | `accentInk` / `accent` | **15.07 : 1** | 7.0 : 1 | **WCAG AAA** Pass |

---

## 5. Geometry & Layout Tokens

* **Base Grid**: 4 px. All paddings, margins, and gaps are multiples of 4px.
* **Corner Radii**:
  * Compact elements (checkboxes, tags): `4 px`
  * Standard controls (buttons, inputs): `4 px`
  * Application containers & windows: `6 px`
  * Overlays, context menus, session cards: `8 px`
* **Stroke Weights**:
  * Perimeter border: `1 px`
  * Active focus ring: `2 px` inside control bounds
* **Forge Notch**: 4 px diagonal chamfer at the top-left corner.
* **Control Heights**: Standard buttons `32 px`; Prominent dialog actions `36 px`.

---

## 6. Kinetic Motion Contract

Motion in NoxForge feels machined: instant response, controlled linear acceleration, and a soft landing. Elastic springs, overshoot, and pulsing glow are forbidden.

| Motion Token | Duration | Scope of Use |
| :--- | :---: | :--- |
| **`instantMs`** | `0 ms` | Immediate state changes, focus rings, reduced-motion mode |
| **`pressMs`** | `90 ms` | Button press / click settlement |
| **`productiveMs`**| `120 ms` | Hover state changes, toggle switches |
| **`selectionMs`** | `140 ms` | Tab switching, Alt+Tab window selection |
| **`containerMs`** | `180 ms` | Context menu open/close, dropdown reveal |
| **`expressiveMs`**| `260 ms` | Splash screen entry choreography |
| **`busyCycleMs`** | `900 ms` | Indeterminate progress rotation |

*Accessibility Rule*: When the desktop setting for **Reduced Motion** is enabled, all transitions instantly collapse to `0 ms`, eliminating motion discomfort for sensitive users.

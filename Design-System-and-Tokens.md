# Design System & Tokens (Schema 9)

The **NoxForge Design System** defines the authoritative rules, tokens, and metrics governing every component across the desktop. It is codified in `design/tokens.json` (Tokens Schema 9) and mechanically enforced across C++, QML, SVG, CSS, and editor formats.

---

## 1. Design Character: Dual-Stack Parity

The system balances industrial restraint with tactical precision:
* **Dual Palette Foundations**: Offers two locked palette targets: **Standard Graphite** (`#0D1419` base) for deep layered contrast, and **True Obsidian OLED** (`#000000` base) where individual OLED pixels turn off completely.
* **Disciplined Accent**: Electric lime (`#A3FF47`) acts exclusively as a high-priority signal: keyboard focus, the single primary action in a dialog, and active selection markers. It is never used as an ambient fill or decorative background.
* **The Forge Notch**: A signature 4px 45° chamfered detail applied to top-left corners of active, focused, or branded surfaces.
* **Compositor Independence**: All UI elements maintain strict WCAG AAA legibility even when compositor effects (such as background blur) are disabled.
* **Cross-Application Authority**: Schema 9 governs KDE Plasma, Qt 6, GTK 3/4, KSyntaxHighlighting, VS Code/Cursor, Neovim (Lua), Helix (TOML), and Wayland terminals (Ghostty, Alacritty, Kitty, Foot).

---

## 2. Surface Hierarchy Tokens (Graphite vs Obsidian)

| Layer | Token | Standard Graphite (Hex / RGB) | Obsidian OLED (Hex / RGB) | Role / Usage |
| :--- | :--- | :--- | :--- | :--- |
| **Canvas** | `background` | `#0D1419` (`13, 20, 25`) | `#000000` (`0, 0, 0`) | Deepest root level; desktop workspace background |
| **Sunken** | `surfaceSunken` | `#10191F` (`16, 25, 31`) | `#05080A` (`5, 8, 10`) | Recessed containers, text input fields, table data wells |
| **Surface** | `surface` | `#141E25` (`20, 30, 37`) | `#0A0F13` (`10, 15, 19`) | Application windows, panels, stable containers |
| **Raised** | `surfaceRaised` | `#1B2831` (`27, 40, 49`) | `#121B21` (`18, 27, 33`) | Interactive buttons, cards, unselected tabs |
| **Overlay** | `surfaceOverlay`| `#22323B` (`34, 50, 59`) | `#1A252C` (`26, 37, 44`) | Context menus, dropdown popups, Alt+Tab switchers |
| **Hover** | `surfaceHover` | `#283942` (`40, 57, 66`) | `#202E38` (`32, 46, 56`) | Interactive hover feedback |
| **Selected** | `surfaceSelected`| `#223429` (`34, 52, 41`) | `#192D1E` (`25, 45, 30`) | Neutral olive surface for selected list rows |

### Universal Boundary Tokens (Shared across palettes)
* **`edgeHighlight`** (`#4B606A`): 1px perimeter keyline on active windows, popups, and dialogs.
* **`outlineMuted`** (`#354852`): 1px perimeter border on inactive surfaces and structural dividers.
* **`borderStrong`** (`#455A64`): Outer boundary definition for raised controls.

---

## 3. Opacity & Transparency Tokens

Codified in `tokens.json` to configure `noxforge-opacity` presets:

| Opacity Preset | Panel Value | Dialogs & Menus | Widgets & Popups | Tooltips | Recommended Use |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`solid`** | `0.98` | `0.99` | `0.98` | `1.00` | Pure OLED solid; minimal light bleed |
| **`original`** | `0.94` | `0.94` | `0.92` | `0.96` | Standard factory default |
| **`frost`** *(rec.)* | `0.78` | `0.78` | `0.76` | `0.88` | **Recommended** balanced frosted glass with KWin Blur |
| **`glass`** | `0.60` | `0.62` | `0.60` | `0.80` | Translucent glass; distinct wallpaper bleed |
| **`ultra`** | `0.40` | `0.45` | `0.40` | `0.70` | High transparency aesthetic |

---

## 4. Accent Budget & Semantic Colors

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

## 5. Contrast Contract & WCAG Compliance

All semantic pairs are calculated from locked sRGB coordinates, meeting or exceeding WCAG guidelines:

| Semantic Pair | Foreground / Background | Contrast Ratio | Minimum Standard | Compliance Status |
| :--- | :--- | :---: | :---: | :---: |
| `primary-on-canvas` | `textPrimary` / `background` | **16.16 : 1** (Standard) / **21.0 : 1** (Obsidian) | 7.0 : 1 | **WCAG AAA** Pass |
| `primary-on-sunken` | `textPrimary` / `surfaceSunken` | **15.65 : 1** | 7.0 : 1 | **WCAG AAA** Pass |
| `primary-on-surface`| `textPrimary` / `surface` | **14.76 : 1** | 7.0 : 1 | **WCAG AAA** Pass |
| `primary-on-control`| `textPrimary` / `surfaceRaised` | **13.49 : 1** | 7.0 : 1 | **WCAG AAA** Pass |
| `primary-on-overlay`| `textPrimary` / `surfaceOverlay`| **12.16 : 1** | 7.0 : 1 | **WCAG AAA** Pass |
| `secondary-on-canvas`| `textSecondary` / `background`| **8.76 : 1** | 4.5 : 1 | **WCAG AAA** Pass |
| `disabled-on-control`| `textDisabled` / `surfaceRaised`| **3.93 : 1** | 3.0 : 1 | **WCAG AA** Pass |
| `primary-action` | `accentInk` / `accent` | **15.07 : 1** | 7.0 : 1 | **WCAG AAA** Pass |

---

## 6. Geometry & Layout Tokens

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

## 7. Kinetic Motion Contract

Motion in NoxForge feels machined: instant response, controlled linear acceleration, and a soft landing. Elastic springs, overshoot, and pulsing glow are forbidden.

| Motion Token | Duration | Scope of Use |
| :--- | :---: | :--- |
| **`instantMs`** | `0 ms` | Immediate state changes, focus rings, reduced-motion mode |
| **`pressMs`** | `90 ms` | Button press / click settlement |
| **`productiveMs`**| `120 ms` | Hover state changes, toggle switches |
| **`selectionMs`** | `140 ms` | Tab switching, Alt+Tab window selection |
| **`containerMs`** | `180 ms` | Context menu open/close, dropdown reveal |
| **`expressiveMs`**| `260 ms` | Splash screen entry choreography |

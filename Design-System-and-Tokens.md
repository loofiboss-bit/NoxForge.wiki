# Design System & Tokens (Schema 16)

The **NoxForge Design System** defines the authoritative rules, tokens, and metrics governing every component across the desktop. It is codified in `design/tokens.json` (Tokens Schema 16) and mechanically enforced across C++, QML, SVG, CSS, and editor formats.

---

## 1. Design Character: Dual-Stack Parity & Accent Matrix

The system balances industrial restraint with tactical precision:
* **Dual Palette Foundations**: Offers two locked palette targets: **Standard Graphite** (`#0D1419` base) for deep layered contrast, and **True Obsidian OLED** (`#000000` base) where individual OLED pixels turn off completely.
* **The Forge Accent Matrix (Schema 16)**: Four curated tactical accents (`lime`, `cyan`, `violet`, `amber`), custom WCAG AA accents, and dynamic system accent mapping, including per-accent `surfaceSelected` and `surfaceSelectedObsidian` tokens to eliminate green-tint clashes across cyan, violet, amber, and custom accents.
* **The Forge Notch**: A signature 4px 45° chamfered detail applied to top-left corners of active, focused, or branded surfaces.
* **Compositor Independence**: All UI elements maintain strict WCAG AAA/AA legibility even when compositor effects (such as background blur) are disabled.
* **Dynamic Qt 6 Sizing & Tinting**: Native Qt 6 style dynamically harmonizes selection backgrounds (`activeSurfaceSelected`) and soft highlights (`activeAccentSoft`) from the active accent color in real time.
* **Cross-Application Authority**: Governs KDE Plasma 6.8 (`plasma-union`), Qt 6, Kinetic Iconography (`iconLevelMatrix`), GTK 3/4, KSyntaxHighlighting, VS Code/Cursor, Zed Editor, Neovim (Lua), Helix (TOML), Yazi, Lazygit, Zellij, Tmux, btop, Starship, Obsidian, Rofi, and Wayland terminals (Ghostty, Alacritty, Kitty, Foot).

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
| **Selected** | `surfaceSelected`| Dynamically accent-tinted (see Schema 16 Matrix below) | Selected list rows & highlighted items |

### Universal Boundary Tokens (Shared across palettes)
* **`edgeHighlight`** (`#4B606A`): 1px perimeter keyline on active windows, popups, and dialogs.
* **`outlineMuted`** (`#354852`): 1px perimeter border on inactive surfaces and structural dividers.
* **`borderStrong`** (`#455A64`): Outer boundary definition for raised controls.

---

## 3. The Forge Accent Matrix (Schema 16)

Token Schema 16 specifies the Accent Matrix across four curated palettes plus custom hex colors, defining dedicated selection surface fills for both graphite and obsidian canvases:

| Accent Key | Name | Primary Accent (`accent`) | Pressed (`accentPressed`) | Soft Surface (`accentSoft`) | Selection Surface (Graphite) | Selection Surface (Obsidian) | Primary Role |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`lime`** *(default)* | Electric Lime | `#A3FF47` | `#82D936` | `#243528` | `#223429` | `#192D1E` | High-priority tactical focus, active tabs & rails |
| **`cyan`** | Forge Cyan | `#22D3EE` | `#06B6D4` | `#163842` | `#15313B` | `#0E242C` | Technical telemetry, indeterminate progress, links |
| **`violet`** | Cyber Violet | `#A78BFA` | `#8B5CF6` | `#2E2447` | `#26203D` | `#1B152E` | Restrained aesthetic counterpoint, special tags |
| **`amber`** | Molten Amber | `#FBBF24` | `#F59E0B` | `#3E3019` | `#332918` | `#261D0E` | Warm tactical alerts, build warnings, attention |
| **`custom`** | Custom Accent | User Hex (`#RRGGBB`) | Dynamically calculated | Contrast ratio >= 4.5:1 on graphite and obsidian enforced | User-defined accent |

Dynamic adaptation:
* The native Qt 6 style plugin checks the `NOXFORGE_ACCENT` environment variable, `kdeglobals [General] AccentColor`, or `QPalette::Highlight` to automatically select the matching matrix entry at runtime.
* Setting `noxforge-ctl accent [lime|cyan|violet|amber|system|custom]` instantly switches the accent across all supported components and synchronizes GTK 3/4 CSS overrides (`~/.config/gtk-3.0/gtk.css` and `gtk-4.0/gtk.css`).

---

## 4. Opacity & Transparency Tokens

Codified in `tokens.json` to configure `noxforge-opacity` and Control Center presets:

| Opacity Preset | Panel Value | Dialogs & Menus | Widgets & Popups | Tooltips | Recommended Use |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`solid`** | `0.98` | `0.99` | `0.98` | `1.00` | Pure OLED solid; minimal light bleed |
| **`original`** | `0.94` | `0.94` | `0.92` | `0.96` | Standard factory default |
| **`frost`** *(rec.)* | `0.78` | `0.78` | `0.76` | `0.88` | **Recommended** balanced frosted glass with KWin Blur |
| **`glass`** | `0.60` | `0.62` | `0.60` | `0.80` | Translucent glass; distinct wallpaper bleed |
| **`ultra`** | `0.40` | `0.45` | `0.40` | `0.70` | High transparency aesthetic |

---

## 5. Contrast Contract & WCAG Compliance

All semantic pairs are calculated from locked sRGB coordinates, meeting or exceeding WCAG guidelines across both Graphite and Obsidian surfaces:

| Semantic Pair | Foreground / Background | Contrast Ratio | Minimum Standard | Compliance Status |
| :--- | :--- | :---: | :---: | :---: |
| `primary-on-canvas` | `textPrimary` / `background` | **16.16 : 1** (Graphite) / **21.0 : 1** (Obsidian) | 7.0 : 1 | **WCAG AAA** Pass |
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
* **Dynamic QMenu Layout**: Dynamic horizontal and vertical action metrics prevent text truncation across fractional display scales (100% to 200%).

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
| **`expressiveMs`**| `260 ms` | Splash screen & lock screen entry choreography |

### Reduced Motion & Accessibility Policies
* **System Policy Adherence**: All single-source and generated QML components respect system animation suppression (`Kirigami.Units.longDuration <= 0`, `AnimationDurationFactor <= 0`, or `NOXFORGE_REDUCED_MOTION=1`).
* **Static Edge-Flash Fallback**: When reduced motion is requested, the 220ms damped horizontal spring error-shake (`errorShakeAnim`, +/-8px -> +/-4px -> 0px) on Lock Screen and SDDM authentication failure is cleanly replaced by a 220ms static edge-flash error indicator rendered in `ColorScheme-NegativeText`.
* **Screen Reader Accessibility**: Authentication input fields, action buttons, and status banners include semantic `Accessible.role`, `Accessible.name`, and `Accessible.description` tags.

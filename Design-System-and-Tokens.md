# Design System & Tokens (Schema 18)

The **NoxForge Design System** defines the authoritative rules, tokens, and metrics governing every component across the desktop. It is codified in `design/tokens.json` (**Tokens Schema 18**) and mechanically enforced across C++, QML, SVG, CSS, and 25 application formats.

---

## 1. Design Character: Dual-Stack Parity & 6-Accent Matrix

The system balances industrial restraint with tactical precision:
* **Dual Palette Foundations**: Two locked palette targets — **Standard Graphite** (`#0D1419` base) for deep layered contrast, and **True Obsidian OLED** (`#000000` base) where OLED pixels turn off completely.
* **The 6-Accent Forge Matrix (Schema 18)**: Six WCAG-AA verified tactical accents (`lime`, `cyan`, `violet`, `amber`, `crimson`, `ice`), custom WCAG-AA hex accents, wallpaper-extracted accents (`--from-wallpaper`), and dynamic `QPalette::Accent` mapping—each with dedicated `surfaceSelected` and `surfaceSelectedObsidian` fills to prevent color-tint clashes.
* **The Forge Notch**: A signature 4px 45° chamfered detail applied purposefully to top-left corners of active, focused, or branded surfaces.
* **Compositor Independence**: Every UI surface maintains strict WCAG AAA/AA legibility even when KWin blur or desktop compositing effects are disabled.
* **Event-Driven Qt 6 Tinting**: The native Qt 6 style plugin (`libnoxforge6.so`) harmonizes `activeSurfaceSelected` and `activeAccentSoft` immediately via `QFileSystemWatcher` and `ApplicationPaletteChange` events with zero polling wakeups.
* **Cross-Application Authority (Ecosystem v4)**: Governs KDE Plasma 6.8 (`plasma-union` 16-module CSS), Qt 6, Duotone Surface Iconography (`16–64px`), Aurorae v2, differentiated GTK 3.0 & Libadwaita GTK 4.0, KSyntaxHighlighting, and 25 developer tools (`bat`, `delta`, `fzf`, `eza`, `wofi`, Fastfetch Kinetic Studio v2, VS Code/Cursor, Zed, Neovim, Helix, Yazi, Lazygit, Zellij, Tmux, btop, Starship, Obsidian, Rofi, Firefox/Zen/LibreWolf, Discord/Vesktop/Equibop, Plasma System Monitor, and Wayland terminals).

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
| **Selected** | `surfaceSelected`| Dynamically accent-tinted (see Schema 18 Matrix below) | Dynamically accent-tinted | Selected list rows & highlighted items |

### Universal Boundary Tokens (Shared Across Palettes)
* **`edgeHighlight`** (`#4B606A`): 1px perimeter keyline on active windows, popups, and dialogs.
* **`outlineMuted`** (`#354852`): 1px perimeter border on inactive surfaces and structural dividers.
* **`borderStrong`** (`#455A64`): Outer boundary definition for raised controls.

---

## 3. The 6-Accent Forge Matrix (Schema 18)

Token Schema 18 retains the **six** WCAG-AA verified presets plus custom/wallpaper-extracted accents, each defining matched pressed, soft, and selection surface fills for both Graphite and Obsidian canvases:

| Accent Key | Name | Primary (`accent`) | Pressed (`accentPressed`) | Soft (`accentSoft`) | Muted (`accentMuted`) | Selected (Graphite) | Selected (Obsidian) | Primary Role |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`lime`** *(default)* | Electric Lime | `#A3FF47` | `#82D936` | `#243528` | `#71994F` | `#223429` | `#192D1E` | Tactical focus, active tabs & rails |
| **`cyan`** | Forge Cyan | `#22D3EE` | `#06B6D4` | `#163842` | `#0E7490` | `#15313B` | `#0E242C` | Technical telemetry, busy progress, links |
| **`violet`** | Cyber Violet | `#A78BFA` | `#8B5CF6` | `#2E2447` | `#6D28D9` | `#26203D` | `#1B152E` | Restrained aesthetic counterpoint |
| **`amber`** | Molten Amber | `#FBBF24` | `#F59E0B` | `#3E3019` | `#B45309` | `#332918` | `#261D0E` | Warm alerts, cautionary cues |
| **`crimson`** | Forge Crimson | `#FF8FA3` | `#FB758B` | `#3D1E26` | `#BE3E58` | `#331B22` | `#241016` | High-contrast precision rose/crimson |
| **`ice`** | Titanium Ice | `#93C5FD` | `#60A5FA` | `#1B2E47` | `#3B82F6` | `#18283D` | `#101C2C` | Cool metallic frost highlight |
| **`custom`** | Custom / Wallpaper | User Hex (`#RRGGBB`) | Derived | Derived | Derived | >= 4.5:1 WCAG AA enforced | >= 4.5:1 WCAG AA enforced | Custom or `--from-wallpaper` extracted |

Dynamic adaptation:
* `libnoxforge6.so` resolves the active accent via `NOXFORGE_ACCENT`, `~/.config/noxforge/accent.conf`, `kdeglobals [General] AccentColor`, or `QPalette::Accent` / `QPalette::Highlight`, refreshing immediately via `QFileSystemWatcher`.
* Running `noxforge-ctl accent [lime|cyan|violet|amber|crimson|ice|system|custom|--from-wallpaper]` updates Plasma, Aurorae v2 user accent rail, Libadwaita GTK 4 / GTK 3 CSS overrides, and live apps simultaneously.

---

## 4. Schema 18 Visual & Asset Contracts (v22.0.0)

Token Schema 18 adds `kdecoration3`, `unionV2` and `plasmoid` contracts to `design/tokens.json` and retains existing asset and visual contracts.
* **`duotoneIconography`**: Optical sizes `[16, 22, 32, 48, 64]`, surface fill opacity `0.88`, inner bevel opacity `0.18`, `curatedAppsCount: 4` (`preserveThirdPartyAppIcons: true`, preserving original upstream icons for third-party & external KDE apps across 430 scalable + 896 optical icons).
* **`auroraeV2`**: `shadowEnabled: true`, stepped filter-free ambient shadow padding (`top: 8`, `bottom: 16`, `left: 12`, `right: 12`), solid active & inactive flush maximized frames (`maximizedFlat: true`), KF6Svg-safe custom styles, `dynamicAccentRail: true`.
* **`wallpaperV2`**: `colorDepth: "PNG24"` (zero `PNG8` gradient banding), `dynamicDayNight: true` (`images_dark/`), `accentAdaptive: true`, 7 resolutions (`1920x1080`, `2560x1440`, `2560x1600`, `3440x1440`, `3840x2160`, `3840x2400`, `5120x1440`).
* **`ecosystemV4`**: Expands first-class token-generated themes with `bat`, `delta`, `fzf`, `eza`, `wofi`, and `fastfetch` Kinetic Studio v2 (25 total apps).

---

## 5. Opacity & Transparency Tokens

Codified in `tokens.json` to configure `noxforge-opacity` and Control Center v7 presets:

| Opacity Preset | Panel Value | Dialogs & Menus | Widgets & Popups | Tooltips | Recommended Use |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`solid`** | `0.98` | `0.99` | `0.98` | `1.00` | Pure OLED solid; minimal light bleed |
| **`original`** | `0.94` | `0.94` | `0.92` | `0.96` | Standard factory default |
| **`frost`** *(rec.)* | `0.78` | `0.78` | `0.76` | `0.88` | **Recommended** balanced frosted glass with KWin Blur |
| **`glass`** | `0.60` | `0.62` | `0.60` | `0.80` | Translucent glass; distinct wallpaper bleed |
| **`ultra`** | `0.40` | `0.45` | `0.40` | `0.70` | High transparency aesthetic |

---

## 6. Contrast Contract & WCAG Compliance

All semantic pairs are validated mathematically from sRGB coordinates during `scripts/validate.py` and `pytest`:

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

## 7. Geometry, Layout & Kinetic Motion Contract

* **Base Grid**: 4 px (`compactSpacing: 4`, `standardSpacing: 8`).
* **Corner Radii**: Compact `4 px`, Standard controls `4 px`, Containers/Windows `6 px`, Overlays/Menus/Session Cards `8 px`.
* **Stroke Weights**: Perimeter border `1 px`; Active focus ring `2 px` inside bounds; **Forge Notch** `4 px` diagonal chamfer.
* **Control Heights**: Standard controls `32 px`; Large controls `40 px`.

| Motion Token | Duration | Scope of Use |
| :--- | :---: | :--- |
| **`instantMs`** | `0 ms` | Immediate state changes, focus rings, reduced-motion mode |
| **`pressMs`** | `90 ms` | Button press / click settlement |
| **`productiveMs`**| `120 ms` | Hover state changes, toggle switches |
| **`selectionMs`** | `140 ms` | Tab switching, Alt+Tab window selection |
| **`containerMs`** | `180 ms` | Context menu open/close, OSD / SystemDialog reveal |
| **`expressiveMs`**| `260 ms` | Splash screen & lock screen entry choreography |

### Reduced Motion & Accessibility Policies
* All 18 generated QML variants (`qml/shared/`) respect system animation suppression (`Kirigami.Units.longDuration <= 0`, `AnimationDurationFactor <= 0`, or `NOXFORGE_REDUCED_MOTION=1`).
* Under reduced motion, the 220ms damped spring horizontal error-shake (`[-8, 8, -5, 5, -2, 0]`) converts cleanly to a 220ms static edge-flash indicator rendered in `ColorScheme-NegativeText`.
* Auth inputs, OSD readouts, SystemDialog actions, and banners carry semantic `Accessible.role`, `Accessible.name`, and `Accessible.description` metadata.

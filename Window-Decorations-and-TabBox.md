# Window Decorations & Task Switcher (NoxForge 22.0.0)

Window management aesthetics and ergonomics in NoxForge 22.0.0 use **native KDecoration3** by default in Fedora and Arch system packages. The Store and portable editions use **Aurorae v2**. Both editions provide the **KWin TabBox** task switcher.

The native plugin identifier is `io.github.loofiboss.noxforge`. It supports Graphite and Obsidian, one-pixel floating-window accents, and an opt-in accent rail. The Forge Notch appears on active floating windows. Maximized windows use flush edges. The horizontal TabBox uses symmetric, pixel-aligned cards with reduced space beneath the caption.

```bash
noxforge-ctl decoration --json
noxforge-ctl decoration --mode kdecoration --border-size tiny
noxforge-ctl decoration --mode aurorae
```

Use the matching settings in Control Center v7, or run `noxforge-ctl decoration --help` for native opacity, shadow and accent options.

![Aurorae v2 Decoration and TabBox](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/aurorae-tabbox.png)

---

## 1. Aurorae v2 Window Decoration

NoxForge ships two coordinated Aurorae v2 themes:
* `io.github.loofiboss.noxforge.desktop` (Graphite)
* `io.github.loofiboss.noxforge.obsidian.desktop` (True Obsidian OLED)

### Aurorae v2 Architecture & Metrics
* **Filter-Free Seamless Gradient Ambient Shadows (`Shadow=true`)**: Uses deterministic filter-free `<linearGradient>` / `<radialGradient>` ambient shadows aligned pixel-for-pixel across all 36 9-patch cells (`PaddingTop=8`, `PaddingBottom=16`, `PaddingLeft=12`, `PaddingRight=12`) with zero SVG `<filter>`/`feGaussianBlur` blur artifacts, giving windows clear depth over dark wallpapers and overlapping tiles.
* **Solid Flush Maximized Frames (`decoration-maximized-*` & `decoration-maximized-inactive-*`)**: Dedicated active and inactive maximized frame geometry with `TitleEdgeTopMaximized=0`, `TitleEdgeBottomMaximized=0`, `TitleEdgeLeftMaximized=0`, `TitleEdgeRightMaximized=0` removes shadow padding when maximized so edges sit solid and flush against display borders.
* **KF6Svg-Safe Custom Styles & Plasma 6 `metadata.json`**: Splits custom surface, border, hover, and button CSS classes into dedicated `<style id="noxforge-decoration-style">` / `<style id="noxforge-button-style">` blocks separate from `<style id="current-color-scheme">` so `KF6Svg` runtime palette injection never strips titlebar surfaces or perimeter borders. Includes modern Plasma 6 `metadata.json` alongside legacy `metadata.desktop`, with platform-independent pure-Python RFC 1952 `.svgz` streams.
* **Live User-Local Accent Rail Sync**: Running `noxforge-ctl accent <color>` automatically synchronizes the active top-left Forge Notch accent rail inside user-local Aurorae overrides (`~/.local/share/aurorae/themes/`) without modifying `/usr/share/`.
* **Compact 26px Titlebars, Sleek 2px Floating Bezel & Top-Left Forge Notch**: Floating windows use a sleek `2px` side/bottom bezel (`BorderLeft/Right/Bottom=2`, matching `2px` outer bottom corners) with `1px` `edgeHighlight` (`#4B606A`) perimeter definition, `hint-stretch-borders` for uniform top borders, and the active Forge Notch accent chamfer anchored cleanly in fixed `decoration-topleft`; inactive windows recede to `outlineMuted` (`#2F414B`) and `surfaceSunken`.

### Titlebar Controls & Opacity Tuning
* Unified 1.7px rounded vector buttons (Minimize, Maximize/Restore, Close, Menu) with 120ms hover feedback; Close highlights in semantic red (`#FF6B7A`) only on hover/press.
* Titlebar transparency adjusts seamlessly across all **36** active, inactive, maximized, and maximized-inactive frame elements via `noxforge-ctl opacity --preset frost --aurorae`.

---

## 2. KWin TabBox (Task Switcher) Single-Source Parity

Both TabBox packages are deterministically generated from `qml/shared/tabbox/{main,Switcher}.qml` (zero raw hex literals):
* `io.github.loofiboss.noxforge.desktop` (Graphite)
* `io.github.loofiboss.noxforge.obsidian.desktop` (Obsidian OLED `#000000`)

### Design & Motion Principles
* **Text & Icon Focus**: Displays KWin's authoritative window caption, application icon, and minimized indicators under Tokens Schema 18 and `MotionPolicy.qml`.
* **Fluid Alt+Tab Cycling**: Bidirectional `tabBox.currentIndex` sync, mouse wheel/touchpad `WheelHandler`, keyboard arrows, and RTL support.
* **6-Accent Dynamic Highlight**: Active cards elevate cleanly (`scale: 1.03`) with an accent indicator bar matching the active Forge accent (`lime`, `cyan`, `violet`, `amber`, `crimson`, `ice`, or custom).
* **Reduced Motion Compliance**: Transitions collapse immediately to `0ms` when `AnimationDurationFactor <= 0` or `NOXFORGE_REDUCED_MOTION=1`.

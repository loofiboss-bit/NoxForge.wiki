# Window Decorations & Task Switcher (NoxForge 20.0.0)

Window management aesthetics and ergonomics in NoxForge are governed by the **Aurorae Window Decoration** and the **KWin TabBox (Task Switcher)**.

![Aurorae Decoration and TabBox](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/aurorae-tabbox.png)

---

## 1. Aurorae Window Decoration

NoxForge provides two dedicated Aurorae window decoration packages:
* `io.github.loofiboss.noxforge.desktop` (Graphite)
* `io.github.loofiboss.noxforge.obsidian.desktop` (True Obsidian OLED)

The decoration balances ultra-compact vertical density with clear visual hierarchy between active and inactive windows.

### Physical Metrics & Layout
* **Titlebar Height**: 26px compact profile to maximize vertical screen real estate for application content.
* **Border Geometry & Precision Layout**: Employs a solid, razor-sharp 6px border. Synthetic shadows are disabled and padding is explicitly zeroed, eliminating awkward thick black borders on modern KWin Wayland sessions.
* **Active Indicator**: A distinct 12×2px electric-lime (`#A3FF47`) rail positioned at the top-left of the active titlebar, paired with the Forge Notch chamfer.
* **1px Perimeter Outline**:
  * **Active Windows**: Rendered with a crisp 1px perimeter border using `edgeHighlight` (`#4B606A`).
  * **Inactive Windows**: Border transitions to `outlineMuted` (`#354852`), while titlebar background shifts to `surfaceSunken` (`#10191F` in Graphite, `#05080A` in Obsidian).
  * *Why this matters*: Dark application windows against dark desktop backgrounds can easily blur together without an edge boundary. This 1px border guarantees window boundary definition under all lighting conditions.

### Titlebar Controls & Button States
The window button set covers Minimize, Maximize/Restore, and Close:
* **Geometry**: Unified 1.7px rounded vector stroke geometry across all button states.
* **Hover & Press Feedback**: Transitions smoothly within 120ms (`productiveMs`).
* **Close Button Discipline**: The Close button remains neutral white/gray during idle state; it lights up in semantic red (`negative` `#FF6B7A`) only when hovered or pressed.

### Titlebar Opacity Tuning
Window titlebar transparency can be adjusted in lockstep with desktop panels using the Control Center or `noxforge-opacity`:
```bash
# Apply frosted glass to both panels and titlebars:
noxforge-ctl opacity --preset frost --aurorae
```

---

## 2. KWin TabBox (Task Switcher) Single-Source Parity

Both TabBox packages are generated deterministically from canonical single sources (`qml/shared/tabbox/main.qml` and `qml/shared/tabbox/Switcher.qml`) under Schema 2:
* `io.github.loofiboss.noxforge.desktop` (Graphite)
* `io.github.loofiboss.noxforge.obsidian.desktop` (Obsidian OLED)

### Design & Motion Principles
* **Pure OLED Parity**: The Obsidian switcher (`io.github.loofiboss.noxforge.obsidian.desktop`) renders against a true pitch-black `#000000` translucent background with strict Token Schema 16 and MotionPolicy enforcement.
* **Text & Icon Focus**: Uses KWin's authoritative caption, application icon, and minimized status roles, avoiding blurry live thumbnail previews that consume unnecessary memory and compositor cycles.
* **Fluid Alt+Tab Cycling**: Bidirectional index synchronization with `Connections` signal handling (`tabBox.currentIndex`), smooth mouse wheel and touchpad scrolling via `WheelHandler`, and keyboard arrow navigation with full RTL support.
* **Tactile Elevation & Dynamic Accent**: Active cards feature tactile elevation (`scale: 1.03`), icon scale bounce (`scale: 1.08`), and an expanding accent indicator bar dynamically colored by the active Forge accent (Lime, Cyan, Violet, Amber, or custom).
* **Hover Feedback**: Interactive mouse hover highlights (`tokens.surfaceHover` and `tokens.edgeHighlight`).
* **Reduced Motion Compliance**: Transitions collapse instantaneously to `0ms` when system animation factor is zero (`AnimationDurationFactor <= 0` or `NOXFORGE_REDUCED_MOTION=1`), suppressing spring elevation and bounces.
* **Automated Selection**: Running `noxforge-ctl switch obsidian` or `noxforge-ctl switch graphite` automatically activates the corresponding TabBox switcher.

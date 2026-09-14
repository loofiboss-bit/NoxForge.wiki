# Window Decorations & Task Switcher

Window management aesthetics and ergonomics in NoxForge are governed by the **Aurorae Window Decoration** and the **KWin TabBox (Task Switcher)**.

![Aurorae Decoration and TabBox](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/aurorae-tabbox.png)

---

## 1. Aurorae Window Decoration

The NoxForge Aurorae theme balances ultra-compact vertical density with clear visual hierarchy between active and inactive windows.

### Physical Metrics & Layout
* **Titlebar Height**: 26px compact profile to maximize vertical screen real estate for application content.
* **Active Indicator**: A distinct 12×2px electric-lime (`#A3FF47`) rail positioned at the top-left of the active titlebar, paired with the Forge Notch chamfer.
* **1px Perimeter Outline**:
  * **Active Windows**: Rendered with a crisp 1px perimeter border using `edgeHighlight` (`#4B606A`).
  * **Inactive Windows**: Border transitions to `outlineMuted` (`#354852`), while titlebar background shifts to `surfaceSunken` (`#10191F`).
  * *Why this matters*: Dark application windows against dark desktop backgrounds can easily blur together without an edge boundary. This 1px border guarantees window boundary definition under all lighting conditions.
* **Ambient Drop Shadows**: Soft, diffused elevation metrics provide separation without high-contrast colored glow or compositor lag.

### Titlebar Controls & Button States
The window button set covers Minimize, Maximize/Restore, and Close:
* **Geometry**: Unified 1.7px rounded vector stroke geometry across all button states.
* **Hover & Press Feedback**: Transitions smoothly within 120ms (`productiveMs`).
* **Close Button Discipline**: The Close button remains neutral white/gray during idle state; it lights up in semantic red (`negative` `#FF6B7A`) only when hovered or pressed.

---

## 2. KWin TabBox (Task Switcher)

The NoxForge Alt+Tab task switcher provides instantaneous, flicker-free window cycling.

### Design Principles
* **Text & Icon Focus**: Uses KWin's authoritative caption, application icon, and minimized status roles. It intentionally avoids fragile or blurry live thumbnail previews that consume unnecessary memory and compositor cycles.
* **Centered Indicator Pill**: The currently selected window card is highlighted with a centered pill indicator featuring rounded ends and a restrained lime boundary.
* **Dynamic Expansion**: Cards automatically adjust their dimensions to accommodate longer application titles without awkward truncation.
* **Keyboard-First Response**: State transitions resolve in 140ms (`selectionMs`), allowing power users to navigate rapidly without waiting for animations to finish.

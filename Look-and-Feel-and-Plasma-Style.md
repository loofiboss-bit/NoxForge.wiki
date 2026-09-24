# Look-and-Feel & Plasma Style

The shell visual experience of NoxForge is driven by two tightly coupled components: the **Global Theme (Look-and-Feel)** and the **Plasma Style (Desktop Theme)**.

Version 13 provides full dual-stack parity, shipping dedicated packages for both **Standard Graphite** and **True Obsidian OLED**.

---

## 1. Look-and-Feel Packages

NoxForge ships two coordinated Look-and-Feel packages:
* `io.github.loofiboss.noxforge.desktop` (Graphite)
* `io.github.loofiboss.noxforge.obsidian.desktop` (Obsidian OLED)

| Standard Graphite Look-and-Feel | True Obsidian OLED Look-and-Feel |
| :---: | :---: |
| ![Global Theme Fullscreen Preview](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/global-theme-fullscreen.png) | ![Global Theme Obsidian Fullscreen Preview](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/global-theme-obsidian-fullscreen.png) |

### Splash Screen
The splash screen choreographs the desktop entry sequence:
* **Geometry**: Features the central continuous-path **Forge Identity (N/F)** mark in monochrome vector geometry, accompanied by the tracked `NOXFORGE` wordmark.
* **Progress Rail**: Displays a refined 3px rounded pill progress indicator enclosed in a subtle 1px track border (`outlineMuted`).
* **Motion Choreography**: Follows the `MotionPolicy.qml` rules, scaling durations according to KDE's animation speed setting and dropping to 0ms when reduced motion is requested.

### Logout & Session Overlay
The logout interface consolidates shutdown, reboot, logout, and sleep actions:
* **Layout**: Centered session card utilizing the `surfaceOverlay` layer with an 8px corner radius.
* **Restraint**: Destructive actions (Shutdown/Reboot) remain neutral in idle state; warning and destructive hues appear only during hover or keyboard focus.

---

## 2. Plasma Style (Desktop Theme)

The Plasma Style controls the visual representation of panels, widgets, system tray, notifications, and application launchers.

| Blur Enabled (Normal) | Blur Disabled (Fallback / Low-Spec) |
| :---: | :---: |
| ![Launcher with Blur](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/launcher.png) | ![Launcher without Blur](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/launcher-no-blur.png) |

### 43 Semantic Widget Families
The theme explicitly skins 43 widget families without relying on generic Breeze fallbacks:
* **Panels & Toolbars**: Compact margins with spacing configured in 4px increments.
* **Popups & Dialogs**: Single keyline outer border (`edgeHighlight` `#4B606A`), a subtle top highlight, and deterministic vector drop shadows.
* **Task Manager & Pagers**: Active tasks feature an electric-lime (`#A3FF47`) 3px rail anchored directly against the panel edge, avoiding ambiguous highlighted blocks.
* **System Tray Applets**: Clean, unclipped monochrome iconography with standardized 16px/22px bounding boxes.

### Blur-Independent Legibility
A cornerstone of the NoxForge engineering discipline is **compositor independence**:
* Every background, popup, and panel uses opaque and semi-opaque tonal graphite or obsidian fills.
* If Wayland compositor blur is disabled (or running on lower-powered hardware/virtual machines), all text and interactive elements maintain 100% legibility and contrast compliance, as illustrated in the comparison above.
* Colored glow and fuzzy drop-shadow filters are strictly prohibited in the SVG source code.

---

## 3. Transparency & Opacity Customization

While NoxForge ships with high default opacity (94%–98%) to guarantee contrast on OLED and dark displays, users can freely customize transparency levels using the **NoxForge Opacity Configurator** (`noxforge-opacity`).

```bash
# Dial in recommended frosted glass (78% opacity):
noxforge-opacity --preset frost

# Launch the real-time 60fps GUI:
noxforge-opacity --gui
```

See the full [Opacity & Transparency Configurator Manual](Opacity-and-Transparency-Configurator) for presets, slider controls, and cache invalidation details.

---

## 4. The Forge Notch in the Shell

The signature **Forge Notch** (a 4px 45° chamfered corner) appears purposefully across the shell:
* Embedded at the top-left of active window titlebars.
* Subtle structural cue on active taskbar buttons.
* Reinforces focus states without requiring loud, high-saturation fills.

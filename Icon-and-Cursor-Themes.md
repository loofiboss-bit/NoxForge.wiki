# Icon & Cursor Themes (NoxForge 20.0.0)

NoxForge includes original, fully custom vector icon and animated cursor suites designed for Wayland high-DPI precision.

![Dolphin File Manager and Icon Suite](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/dolphin.png)

---

## 1. Kinetic Icon Suite (`NoxForge`)

The NoxForge icon theme features a disciplined technical look with balanced radii, restrained lime accents, and high legibility across dark backgrounds.

### Icon Inventory & Optical Density
* **404 Scalable Vector Icons**: Master SVGs covering standard FreeDesktop categories:
  * `actions` (navigation, file operations, media controls)
  * `applets` (volume, battery, network, bluetooth, klipper, plasmavault)
  * `categories` (multimedia, system, utilities, preferences)
  * `devices` (drives, displays, keyboards, cameras, phones)
  * `places` (home, desktop, documents, downloads, music, trash)
  * `status` (security, battery levels, network strength, errors)
* **684 Dedicated 16px & 22px Optical Masters** (`342` `16x16` + `342` `22x22`): Rather than mathematically scaling down large icons (which causes sub-pixel blurring and mushy strokes), dense UI contexts like panel system trays and Dolphin toolbars use hand-crafted optical variants (`2px` and `1.5px` strokes) designed pixel-by-pixel for their grid size.
* **16-Frame Sprite Animations**: Native sprite SVGs (`process-working.svg`, `process-syncing.svg`) in `animations/22`.
* **16 Plasma Desktop Theme Icon Sheets**: 8 dedicated multi-level sheets each for Graphite and Obsidian (`battery`, `audio`, `network`, `emblem`, `system-tray`, etc.).

### Dynamic Palette Integration (FreeDesktop `current-color-scheme`)
In NoxForge 20.0.0, SVG assets implement the modern FreeDesktop `<style id="current-color-scheme">` specification and Plasma `ColorScheme` CSS classes, paired with CLI/Studio tinting (`noxforge-ctl icons --accent "#HEX" --optical 16|22|auto`).

### Multi-Level Status Engine (10% / 20% / 25% Ladders)
* **Geometric Wi-Fi & Signal Tiers**: Deterministic 20%/25% SVG ladders for signal strength (`0`, `25`, `50`, `75`, `100`), plus dedicated states for `acquiring`, `locked`, `hotspot`, and `disconnected`.
* **Comprehensive Battery, Brightness & Audio Suites**: 10%-step battery charging/discharging ladders (`battery-000` through `battery-100`), display brightness ladders, microphone sensitivity ladders, and volume mute/low/medium/high/overdrive states.
* **Dual-Ring Radar Busy Indicator**: High-precision dual-ring orbital spinner for asynchronous and ongoing background jobs.

### Accent Budget & Safety
* **≤ 8% Accent Area**: Electric lime (`#A3FF47`) or active accent token is restricted to 8% or less of an icon's visible surface area. It acts as an active status pip or functional indicator, never as an overwhelming flood.
* **Inheritance & Third-Party Applications**: The index theme defines an explicit overlay inheritance chain:
  ```ini
  Inherits=breeze-dark,breeze,hicolor
  ```
  Third-party applications (such as Firefox, LibreOffice, Steam, or VS Code) retain their authentic application branding without missing icons or broken fallbacks.
* **Zero Symlinks**: To ensure sandboxed Flatpak and containerized applications can read icons reliably, all aliases are emitted as standalone physical files.

---

## 2. Cursor Suite (`NoxForge-Cursors`)

The cursor suite provides crisp, razor-sharp pointers with zero blur across standard and fractional display scales.

### Sizes & High-DPI Scaling
The cursor theme compiles full Xcursor chunks across three canonical sizes:
* **24 px**: Standard 100% display scaling.
* **32 px**: 125% – 150% fractional display scaling.
* **48 px**: 200% high-DPI scaling (4K / Retina).

### Geometry & Hotspots
* **1.75px Normalized Stroke**: A high-contrast outer keyline ensures the cursor remains visible over pitch-black terminals as well as bright white document windows.
* **Canvas Interior**: The cursor body is filled with the canonical dark canvas tone (`#0D1419`), with an electric lime tip marker at the exact interaction coordinate.
* **Verified Canonical Hotspots**: Every hotspot coordinate (arrow tip, crosshair center, text I-beam baseline, resize anchor) is mathematically locked and verified against the artwork contract.

### Animated Busy & Progress States
* **12 Frames at 80 ms**: The `wait` (spinning watch) and `progress` (arrow + spinner) cursors use a 12-frame smooth rotation sequence running at 80ms per frame.
* **CPU Efficiency**: The animations use pre-rendered Xcursor frame chunks handled directly by the Wayland compositor, consuming zero runtime CPU or background cycles.

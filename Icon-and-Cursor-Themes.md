# Icon & Cursor Themes (NoxForge 18.0.0)

NoxForge includes original, fully custom vector icon and animated cursor suites designed for Wayland high-DPI precision.

![Dolphin File Manager and Icon Suite](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/dolphin.png)

---

## 1. Icon Suite (`NoxForge`)

The NoxForge icon theme features a disciplined technical look with balanced radii, restrained lime accents, and high legibility across dark backgrounds.

### Icon Inventory & Optical Density
* **201 Scalable Vector Icons**: Master SVGs covering standard FreeDesktop categories:
  * `actions` (navigation, file operations, media controls)
  * `applets` (volume, battery, network, bluetooth, klipper, plasmavault)
  * `categories` (multimedia, system, utilities, preferences)
  * `devices` (drives, displays, keyboards, cameras, phones)
  * `places` (home, desktop, documents, downloads, music, trash)
  * `status` (security, battery levels, network strength, errors)
* **288 Dedicated 16px & 22px Optical Masters**: Rather than mathematically scaling down large icons (which causes sub-pixel blurring and mushy strokes), dense UI contexts like panel system trays and Dolphin toolbars use hand-crafted optical variants designed pixel-by-pixel for their grid size.

### Dynamic Palette Integration (FreeDesktop `current-color-scheme`)
In NoxForge 18.0.0, SVG assets implement the modern FreeDesktop `<style id="current-color-scheme">` specification. Monochromatic and symbolic action icons dynamically adapt their fill and stroke colors directly from the active Plasma palette without requiring duplicated raster sheets or hardcoded themes.

### Precision Status Sets
* **Geometric Wi-Fi Tiers**: Distinct arc-geometry icons for 0%, 25%, 50%, 75%, and 100% signal strengths, plus dedicated states for `acquiring` (pulsing geometry), `locked` (secured network badge), `hotspot`, and `disconnected` (with high-visibility cut-out notch).
* **Comprehensive Battery Suite**: Stepped battery icons spanning `battery-000` through `battery-100` in 10-step increments, complete with charging lightning bolts, low-power warning states, and critical battery alert markers.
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

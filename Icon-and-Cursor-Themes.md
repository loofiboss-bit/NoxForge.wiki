# Icon & Cursor Themes (NoxForge 22.0.0)

NoxForge 22.0.0 ships **Duotone Surface Iconography** and **5-size 4× AA Xcursors + Plasma 6 Wayland scalable SVG cursors** engineered for fractional scaling and high-DPI clarity.

![Duotone Iconography and Scalable Cursors](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/dolphin.png)

---

## 1. Duotone Surface Icon Suite (`NoxForge`)

The NoxForge icon theme pairs crisp monoline glyphs at small toolbar sizes with tactile Duotone Surface plates, inner bevels, and chamfered Forge Notches at larger desktop sizes.

### Icon Inventory & Multi-Scale Optical Density
* **430 Scalable Vector Icons**: Master SVGs across FreeDesktop system categories:
  * `apps` (**4 NoxForge-owned application icons** — Control Center & Opacity Configurator — intentionally preserving authentic original upstream icons for all third-party and external KDE apps via `Inherits=breeze-dark,breeze,hicolor`)
  * `mimetypes` (**30 distinct mimetype icons** — Rust, Python, C++, CMake, JSON, XML, RPM, Flatpak, archives, media)
  * `places` (**28 places & semantic folders**, including 6 accent folders: `folder-lime`, `folder-cyan`, `folder-violet`, `folder-amber`, `folder-crimson`, `folder-ice`)
  * `actions`, `animations`, `applets`, `categories`, `devices`, `emblems`, `preferences`, and `status`
* **896 Optical Variants (`16x16`, `22x22`, `32x32`, `48x48`, `64x64`)**:
  * **`16x16` & `22x22`**: Crisp monoline optical masters (`1.9px` / `1.75px` strokes) optimized for dense system trays, menus, and Dolphin toolbars.
  * **`32x32`, `48x48` & `64x64`**: Full **Duotone Surface** masters (`1.7px` stroke, surface plate fill, subtle inner bevel, and Forge Notch accent) for file manager icon grids and application launchers.
* **16-Frame Sprite Animations**: Native sprite SVGs (`process-working.svg`, `process-syncing.svg`) across `16x16`, `22x22`, and `scalable/animations/` with `prefers-reduced-motion` gating.
* **16 Plasma Desktop Theme Icon Sheets**: 8 multi-level sheets each for Graphite and Obsidian (`audio`, `battery`, `kdeconnect`, `media`, `network`, `notification`, `osd`, `system`).

### Dynamic Palette Integration & Multi-Level Status Engine
* Embedded `<style id="current-color-scheme">` and Plasma `ColorScheme` CSS classes adapt natively to active color schemes and `noxforge-ctl icons --accent "#HEX"`.
* Deterministic **10% battery** (`battery-000`..`100`, charging, power profiles), **20%/25% Wi-Fi & mobile**, brightness, keyboard backlight, microphone, and volume (including mute & overdrive) ladders.
* **Inheritance & Zero Symlinks**: `Inherits=breeze-dark,breeze,hicolor` preserves authentic third-party app fallbacks, and all icon aliases are emitted as standalone physical files (zero symlinks) for Flatpak sandbox reliability.

---

## 2. Cursor Suite (`NoxForge-Cursors`)

NoxForge 22.0.0 delivers both crisp multi-size bitmap Xcursors and native Plasma 6 Wayland vector cursors (`368` verified cursor artifacts, zero symlinks).

### Sizes & High-DPI Wayland Scaling
* **5-Size 4× Supersampled Xcursors (`cursors/`)**: 96 physical Xcursor files compiled across **`24`, `32`, `36`, `48`, and `64` px** (covering 100%, 125%, 150%, 200%, and 250%+ fractional scales cleanly) with a `1 px` dark contrast halo so pointers stay sharp on both bright white documents and pitch-black OLED terminals.
* **Plasma 6 Wayland Scalable Cursors (`cursors_scalable/`)**: 96 cursor directories (`<name>/<name>.svg` + `metadata.json` with exact hotspot coordinates) enabling razor-sharp vector rendering at any fractional Wayland scale factor in KWin 6.8+.

### Animated Busy & Progress States
* **12 Frames at 80 ms** across all 5 Xcursor sizes (`60` frames per animated cursor for `wait`, `progress`, `watch`, `half-busy`, `left_ptr_watch`), rendered natively by KWin with zero background CPU overhead.

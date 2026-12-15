# Wallpapers & Visual Artwork (NoxForge 22.0.0)

All NoxForge 22.0.0 wallpapers are original vector-authored works deterministically rendered into **46 true PNG24 artifacts** — completely eliminating `PNG8` dark-gradient banding across modern high-gamut and OLED panels.

---

## 1. Shipped Wallpaper Collection (True PNG24)

| Variant | Ratios & Features | Primary Use Case | Visual Preview |
| :--- | :---: | :--- | :---: |
| **NoxForge Forge** | 16:9, **16:10**, 21:9, **32:9** + **`images_dark/`** | Flagship desktop background with Plasma 6 dynamic day/night switching | ![NoxForge Forge](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/wallpaper-forge.png) |
| **NoxForge Quiet** | 16:9, **16:10**, 21:9, **32:9** | Minimal contrast; recommended for **Plasma Login Manager** and distraction-free work | ![NoxForge Quiet](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/wallpaper-quiet.png) |
| **NoxForge Ultrawide** | 21:9, **32:9** | Dedicated panoramic composition for curved and super-ultrawide monitors | ![NoxForge Ultrawide](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/wallpaper-ultrawide.png) |
| **NoxForge Obsidian** | 16:9, **16:10**, 21:9, **32:9** | True OLED pitch-black `#000000` foundation with enriched subtle contour depth | ![NoxForge Obsidian](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/wallpaper-obsidian.png) |
| **NoxForge Obsidian Ultrawide** | 21:9, **32:9** | Dedicated panoramic OLED composition for ultrawide monitors | ![NoxForge Obsidian Ultrawide](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/wallpaper-obsidian-ultrawide.png) |

---

## 2. Resolution & Aspect-Ratio Coverage (V21)

Every wallpaper package is rendered natively in **true 24-bit RGB (`PNG24`)** across 7 canonical resolutions:
* **16:9**: `1920x1080` (Full HD), `2560x1440` (QHD), `3840x2160` (4K UHD)
* **16:10** *(new in v21)*: `2560x1600`, `3840x2400` (laptops & creator monitors)
* **21:9**: `3440x1440` (Ultrawide QHD)
* **32:9** *(new in v21)*: `5120x1440` (Super-Ultrawide DQHD)

### Dynamic Day/Night & Accent-Adaptive Wallpapers
* **Plasma 6 `images_dark/`**: `wallpapers/NoxForge/contents/images_dark/` pairs Graphite daylight surfaces with Obsidian OLED nighttime surfaces automatically in KDE Plasma 6.
* **Wallpaper Accent Extractor & Sync**:
  ```bash
  # Extract a WCAG-AA accent directly from any wallpaper:
  noxforge-ctl accent --from-wallpaper /path/to/wallpaper.png

  # Tint your NoxForge wallpaper accent geometry to match your active Forge accent:
  noxforge-ctl accent crimson --sync-wallpaper
  ```

---

## 3. The Forge Identity Mark

<div align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/store-icon.png" width="160" alt="NoxForge Store Icon" />
</div>

* **Continuous Monoline Geometry**: Single continuous vector stroke fusing an angular **N** into **F**, paired with an outlined `NOXFORGE` vector wordmark with zero external font dependencies.
* **Optical Sizing**: Reviewed across 16, 24, 48, 128, and 512 px in `docs/evidence/v21/artwork/`.

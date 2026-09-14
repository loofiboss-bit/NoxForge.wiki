# Visual Gallery & Asset Provenance

This gallery showcases high-resolution captures of NoxForge across core desktop workflows, alongside cryptographic and provenance records.

---

## 1. Desktop Shell & Workspace

![NoxForge Isolated Desktop](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/desktop.png)
*Captured at 2560×1440 (1.0 scale). Features active developer workflow with floating Dolphin, Konsole running fastfetch telemetry, signature Forge Notch, and Electric Lime panel indicators.*

---

## 2. Dual Palettes: Graphite & Obsidian OLED

![Dual Palettes: Graphite and Obsidian](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/02_dual_palettes_obsidian.png)
*Side-by-side comparison illustrating NoxForge Dark (Graphite `#0D1419`) alongside NoxForge Obsidian (`#000000` true OLED black), highlighting consistent 10:1 text contrast and restrained Electric Lime state accents.*

---

## 3. Application Windows & File Management

### Dolphin & Vector Icon Theme
![Dolphin and Icon Suite](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/dolphin.png)
*Dolphin file manager demonstrating the `NoxForge` icon theme across places, folders, and actions. Note the crisp 16px and 22px optical variants in the location bar and navigation sidebar.*

### System Settings & Native Qt 6 Controls
![System Settings and Qt Controls](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/system-settings.png)
*KDE System Settings rendered via the native `libnoxforge6.so` Qt 6 style. Demonstrates 4px corner radii, sunken text input wells, and electric lime focus rings.*

---

## 4. Shell Interactions & Overlays

### Application Launcher (Kickoff)
| Blur Compositing Active | Compositor Blur Disabled |
| :---: | :---: |
| ![Launcher with Blur](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/launcher.png) | ![Launcher without Blur](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/launcher-no-blur.png) |

*The application launcher maintains strict contrast and optical legibility regardless of whether Wayland compositor blur is enabled or disabled.*

### Aurorae Window Decorations & Alt+Tab Switcher
![Aurorae Titlebars and KWin TabBox](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/aurorae-tabbox.png)
*Demonstrating the 26px compact titlebar, 12×2px active lime rail, crisp 1px perimeter outlines, soft ambient window shadows, and the centered active pill on KWin TabBox.*

---

## 5. Login & Authentication Surfaces

### SDDM Login Interface
![SDDM Theme QML Preview](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/sddm-preview.png)
*Real QML surface capture featuring the centered login card, user monogram avatar, and clean 64px display clock.*

---

## 6. Official Wallpapers

| Variant | Resolution / Ratio | Preview |
| :--- | :---: | :---: |
| **NoxForge Forge** | 16:9 (up to 4K) | ![NoxForge Forge](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/wallpaper-forge.png) |
| **NoxForge Quiet** | 16:9 (up to 4K) | ![NoxForge Quiet](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/wallpaper-quiet.png) |
| **NoxForge Ultrawide** | 21:9 (3440×1440) | ![NoxForge Ultrawide](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/wallpaper-ultrawide.png) |

---

## 7. Store & Marketing Suite

| Asset | Resolution / Ratio | Preview |
| :--- | :---: | :---: |
| **Store Hero Banner** | 1280×640 (2:1) | ![Store Hero Banner](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/store_hero_banner.png) |
| **KDE Store Thumbnail (S1)** | 480×380 | ![KDE Store Thumbnail](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/s1_store_thumbnail.png) |
| **Product Logo / Avatar** | 400×400 (1:1) | ![Product Logo](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/store-icon.png) |

---

## 8. Capture Provenance & Privacy Policy

All media assets in NoxForge adhere to strict provenance policies documented in `media/manifest.json`:

* **Isolated Environment**: Live desktop screenshots are captured inside headless Wayland containers running under a synthetic disposable test user (`uid 2000`). No personal files, host home directories, or private data are ever mounted or recorded.
* **No Artificial Filters**: Screenshots represent authentic renders straight from the KWin Wayland compositor.
* **Vector Authenticity**: All icons, marks, and wallpapers are rendered directly from open vector geometry committed to the source repository.

# Visual Gallery & Asset Provenance

This gallery showcases high-resolution captures of NoxForge across core desktop workflows, alongside cryptographic and provenance records.

---

## 1. Desktop Shell & Workspace

![NoxForge Hero Desktop Showcase](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/01_hero_desktop_showcase.png)
*Captured at 2560×1440 (1.0 scale). Features active developer workflow with floating Dolphin, Konsole running fastfetch telemetry, signature Forge Notch, and Electric Lime panel indicators.*

---

## 2. Dual Palettes: Graphite & Obsidian OLED

![Dual Palettes: Graphite and Obsidian](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/02_dual_palettes_obsidian.png)
*Side-by-side comparison illustrating NoxForge Dark (Graphite `#0D1419`) alongside NoxForge Obsidian (`#000000` true OLED black), highlighting consistent 10:1 text contrast and restrained Electric Lime state accents.*

---

## 3. Unified Control Suite & Opacity Configurator

![NoxForge Opacity Configurator GUI](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/noxforge-opacity-gui.png)
*The Qt 6 graphical interface for NoxForge configuration. NoxForge 20.0.0 expands this into Control Center v5 Studio (`noxforge-ctl gui` / `control_center.py`) featuring Profile & Accent Matrix selection (`lime`, `cyan`, `violet`, `amber`, and WCAG AA custom hexes), the **Kinetic Icon Studio** (live animated sprites, Battery/Wi-Fi/Volume slider, `16px`/`22px`/`scalable` optical toggle), Transparency & Depth with live 60fps desktop preview and simulated frosted glass blur, Accessibility & Motion controls, System Health & Doctor diagnostics (Schema 13), Ecosystem v3 app theming, and automated Day/Night diurnal scheduling.*

---

## 4. Application Windows & File Management

### Dolphin & Vector Icon Theme
![Dolphin and Icon Suite](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/dolphin.png)
*Dolphin file manager demonstrating the `NoxForge` icon theme across places, folders, and actions. Note the crisp 16px and 22px optical variants in the location bar and navigation sidebar.*

### System Settings & Native Qt 6 Controls
![System Settings and Qt Controls](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/system-settings.png)
*KDE System Settings rendered via the runtime-adaptive `libnoxforge6.so` Qt 6 style. Demonstrates 4px corner radii, sunken text input wells, dynamic QMenu sizing, and Forge Accent focus rings.*

---

## 5. Shell Interactions & Overlays

### Application Launcher (Kickoff)
| Blur Compositing Active | Compositor Blur Disabled |
| :---: | :---: |
| ![Launcher with Blur](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/launcher.png) | ![Launcher without Blur](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/launcher-no-blur.png) |

*The application launcher maintains strict contrast and optical legibility regardless of whether Wayland compositor blur is enabled or disabled.*

### Aurorae Window Decorations & Dual KWin TabBox Switchers
![Aurorae Titlebars and KWin TabBox](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/aurorae-tabbox.png)
*Demonstrating the 26px compact titlebar, solid 6px border geometry, 12×2px active lime rail, crisp 1px perimeter outlines, soft ambient window shadows, and the centered active pill on KWin TabBox (available in both Graphite and Obsidian parity switchers).*

---

## 6. Login (SDDM) & Native Plasma 6 Lock Screens

| Standard Graphite Surface | True Obsidian OLED Surface |
| :---: | :---: |
| ![SDDM Theme Preview](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/sddm-preview.png) | ![SDDM Obsidian Preview](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/sddm-obsidian-preview.png) |

*Real QML surface captures featuring the centered login card, user monogram avatar, clean 64px display clock, and v17 native Wayland single-source lock screens (`qml/shared/lockscreen/LockScreen.qml`) with password reveal toggle, guarded LoofiFaceID integration, and reduced-motion edge-flash fallbacks.*

---

## 7. Official Wallpapers

| Variant | Resolution / Ratio | Preview |
| :--- | :---: | :---: |
| **NoxForge Forge** | 16:9 (up to 4K) | ![NoxForge Forge](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/wallpaper-forge.png) |
| **NoxForge Quiet** | 16:9 (up to 4K) | ![NoxForge Quiet](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/wallpaper-quiet.png) |
| **NoxForge Ultrawide** | 21:9 (3440×1440) | ![NoxForge Ultrawide](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/wallpaper-ultrawide.png) |
| **NoxForge Obsidian** | 16:9 (up to 4K) | ![NoxForge Obsidian](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/wallpaper-obsidian.png) |
| **NoxForge Obsidian Ultrawide** | 21:9 (3440×1440) | ![NoxForge Obsidian Ultrawide](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/wallpaper-obsidian-ultrawide.png) |

---

## 8. Store & Marketing Suite

| Asset | Resolution / Ratio | Preview |
| :--- | :---: | :---: |
| **Store Hero Banner** | 1280×640 (2:1) | ![Store Hero Banner](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/store_hero_banner.png) |
| **KDE Store Thumbnail (S1)** | 480×380 | ![KDE Store Thumbnail](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/s1_store_thumbnail.png) |
| **Product Logo / Avatar** | 400×400 (1:1) | ![Product Logo](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/store-icon.png) |

---

## 9. Capture Provenance & Privacy Policy

All media assets in NoxForge adhere to strict provenance policies documented in `media/manifest.json`:

* **Isolated Environment**: Live desktop screenshots are captured inside headless Wayland containers running under a synthetic disposable test user (`uid 2000`). No personal files, host home directories, or private data are ever mounted or recorded.
* **No Artificial Filters**: Screenshots represent authentic renders straight from the KWin Wayland compositor.
* **Vector Authenticity**: All icons, marks, and wallpapers are rendered directly from open vector geometry committed to the source repository.

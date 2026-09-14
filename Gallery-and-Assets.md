# Visual Gallery & Asset Provenance

This gallery showcases high-resolution captures of NoxForge across core desktop workflows, alongside cryptographic and provenance records.

---

## 1. Desktop Shell & Workspace

![NoxForge Isolated Desktop](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/desktop.png)
*Captured from an isolated Wayland container at 2560×1440 (1.0 scale). Features the single bottom panel, compact system tray, and flagship **NoxForge Forge** wallpaper.*

---

## 2. Application Windows & File Management

### Dolphin & Vector Icon Theme
![Dolphin and Icon Suite](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/dolphin.png)
*Dolphin file manager demonstrating the `NoxForge` icon theme across places, folders, and actions. Note the crisp 16px and 22px optical variants in the location bar and navigation sidebar.*

### System Settings & Native Qt 6 Controls
![System Settings and Qt Controls](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/system-settings.png)
*KDE System Settings rendered via the native `libnoxforge6.so` Qt 6 style. Demonstrates 4px corner radii, sunken text input wells, and electric lime focus rings.*

---

## 3. Shell Interactions & Overlays

### Application Launcher (Kickoff)
| Blur Compositing Active | Compositor Blur Disabled |
| :---: | :---: |
| ![Launcher with Blur](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/launcher.png) | ![Launcher without Blur](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/launcher-no-blur.png) |

*The application launcher maintains strict contrast and optical legibility regardless of whether Wayland compositor blur is enabled or disabled.*

### Aurorae Window Decorations & Alt+Tab Switcher
![Aurorae Titlebars and KWin TabBox](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/aurorae-tabbox.png)
*Demonstrating the 26px compact titlebar, 12×2px active lime rail, crisp 1px perimeter outlines, soft ambient window shadows, and the centered active pill on KWin TabBox.*

---

## 4. Login & Authentication Surfaces

### SDDM Login Interface
![SDDM Theme QML Preview](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/sddm-preview.png)
*Real QML surface capture featuring the centered login card, user monogram avatar, and clean 64px display clock.*

---

## 5. Official Wallpapers

| Variant | Resolution / Ratio | Preview |
| :--- | :---: | :---: |
| **NoxForge Forge** | 16:9 (up to 4K) | ![NoxForge Forge](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/wallpaper-forge.png) |
| **NoxForge Quiet** | 16:9 (up to 4K) | ![NoxForge Quiet](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/wallpaper-quiet.png) |
| **NoxForge Ultrawide** | 21:9 (3440×1440) | ![NoxForge Ultrawide](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/wallpaper-ultrawide.png) |

---

## 6. Capture Provenance & Privacy Policy

All media assets in NoxForge adhere to strict provenance policies documented in `media/manifest.json`:

* **Isolated Environment**: Live desktop screenshots are captured inside headless Wayland containers running under a synthetic disposable test user (`uid 2000`). No personal files, host home directories, or private data are ever mounted or recorded.
* **No Artificial Filters**: Screenshots represent authentic renders straight from the KWin Wayland compositor.
* **Vector Authenticity**: All icons, marks, and wallpapers are rendered directly from open vector geometry committed to the source repository.

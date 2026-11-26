# Installing NoxForge 21.0.0 via KDE Store (Modular Components)

NoxForge 21.0.0 is published on the [NoxForge KDE Store product page](https://store.kde.org/p/2367662/) for users who prefer modular, component-by-component installation directly from KDE Plasma's built-in "Get New..." dialogs.

---

## 1. The KDE Store Architecture & Boundaries

* **Independent Modular Packages**: Desktop components (Color Schemes, Aurorae v2 Decorations, Duotone Icons, Wayland Scalable Cursors, Plasma Styles, PNG24 Wallpapers, Tactile Forge Audio v2, GTK 3/4, syntax, editor, and terminal assets) are distributed as distinct archives. The Global Theme listing is the coordinator package; all 12 exact v21.0.0 modular archives are published in the [v21.0.0 GitHub Release](https://github.com/loofiboss-bit/NoxForge/releases/tag/v21.0.0).
* **Dual Palette Offerings**: Both **NoxForge** (Graphite `#0D1419`) and **NoxForge Obsidian** (True OLED Black `#000000`) ship as dedicated Global Theme archives (`noxforge-21.0.0-global-theme.tar.xz` and `noxforge-21.0.0-global-theme-obsidian.tar.xz`).
* **Not a Single-Click System Overhaul**: Installing a Global Theme from KDE Store installs Look-and-Feel metadata, Splash, Lock Screen, OSD, and SystemDialog QML, but **cannot install native C++ shared libraries** (`libnoxforge6.so`) or configure system display managers (PLM / SDDM).
* **Application Controls**: Store and Portable editions configure Qt application controls to use KDE's standard **Breeze** style.

If you want the event-driven native Qt 6 style plugin (`libnoxforge6.so`), `noxforge-ctl`, Control Center v6, and `noxforge-doctor` Schema 14, use the [Fedora COPR Complete Edition](Installation-Fedora) or [Arch Linux Guide](Installation-Arch).

Always verify downloaded archives against the release `SHA256SUMS` file.

---

## 2. Installing Components via System Settings

Search and install each component in its matching section of **System Settings**:

| Component Area | System Settings Path | Search Keyword | What It Installs |
| :--- | :--- | :--- | :--- |
| **Global Theme** | *Colors & Themes* → *Global Theme* → *Get New...* | `NoxForge` or `NoxForge Obsidian` | Coordinator metadata, Splash, Lock Screen, OSD & SystemDialog QML |
| **Plasma Style** | *Colors & Themes* → *Plasma Style* → *Get New...* | `NoxForge` or `NoxForge Obsidian` | Panels, 43 widget families, overhauled SVG sheets, popups |
| **Color Scheme** | *Colors & Themes* → *Colors* → *Get New...* | `NoxForge Dark` or `NoxForge Obsidian` | `NoxForgeDark.colors` & `NoxForgeObsidian.colors` |
| **Window Decoration** | *Colors & Themes* → *Window Decorations* → *Get New...* | `NoxForge` or `NoxForge Obsidian` | Aurorae v2 titlebar, ambient shadows, flush maximized frames |
| **Task Switcher** | *Window Management* → *Task Switcher* → *Get New...* | `NoxForge` or `NoxForge Obsidian` | Graphite & Obsidian KWin TabBox layouts |
| **Icons** | *Colors & Themes* → *Icons* → *Get New...* | `NoxForge` | Duotone Surface icons (`482` scalable + `1,052` optical `16–64px`) |
| **Cursors** | *Colors & Themes* → *Cursors* → *Get New...* | `NoxForge-Cursors` | `96` 5-size 4× AA Xcursors + `96` scalable Wayland cursors |
| **System Sounds** | *Colors & Themes* → *System Sounds* | `NoxForge` | Tactile Forge Audio v2 (`32` events) |
| **Wallpapers** | Right-click Desktop → *Configure Wallpaper* | `NoxForge` | `46` true PNG24 wallpapers (`16:9`, `16:10`, `21:9`, `32:9`, `images_dark/`) |

---

## 3. Recommended Activation Order

1. Install and apply the **Color Scheme** (`NoxForge Dark` or `NoxForge Obsidian`).
2. Install and apply the matching **Plasma Style** (`NoxForge` or `NoxForge Obsidian`).
3. Install and apply the matching **Window Decoration** (`NoxForge` or `NoxForge Obsidian`).
4. Install and apply the matching **Task Switcher** (`NoxForge` or `NoxForge Obsidian`).
5. Install and apply **Icons** (`NoxForge`), **Cursors** (`NoxForge-Cursors`), and optionally **System Sounds** (`NoxForge`).
6. Keep **Application Style** set to **Breeze**.
7. Set your preferred NoxForge wallpaper and lock screen.

---

## 4. Troubleshooting Store Packages

* **Missing Sub-Components**: If installing only the Global Theme leaves icons or decorations on Breeze, install each individual component archive from the [v21.0.0 GitHub Release](https://github.com/loofiboss-bit/NoxForge/releases/tag/v21.0.0) using its matching System Settings page.
* **Stale Previews**: Close and reopen System Settings (or run `kbuildsycoca6 --noincremental`) so KNewStuff refreshes cached metadata.
* **Tuning Opacity**: Download `tools/noxforge-opacity` or `tools/noxforge-ctl` from the repository and run `python3 noxforge-ctl opacity --preset frost` to adjust transparency cleanly in `~/.local/share/`.

# Installing NoxForge 19.0.0 via KDE Store (Modular Components)

NoxForge 19.0.0 is published through the [NoxForge KDE Store product](https://store.kde.org/p/2367662/) for users who prefer modular, component-by-component installation directly from KDE Plasma's built-in "Get New..." dialogs.

---

## 1. The KDE Store Architecture & Boundaries

It is essential to understand the technical boundary of the KDE Store:

* **Independent Modular Packages**: Desktop components (Color Schemes, Aurorae Decorations, Icons, Cursors, Plasma Styles, Wallpapers, GTK, syntax, editor, and terminal assets) are distributed as distinct archives. The Global Theme listing is the coordinator package; the exact V19.0.0 component archives are linked from the [GitHub release](https://github.com/loofiboss-bit/NoxForge/releases/tag/v19.0.0).
* **Dual Palette Offerings**: Both **NoxForge** (Graphite) and **NoxForge Obsidian** (True OLED Black) are available as dedicated Global Theme and Plasma Style listings.
* **Not a Single-Click System Overhaul**: Installing the "Global Theme" from the KDE Store installs the Look-and-Feel definition (including splash and lock screens) and attempts to download dependent components, but **cannot install native C++ shared libraries** (`libnoxforge6.so`) or configure system login managers (PLM / SDDM).
* **Application Controls**: The KDE Store edition configures Qt application styling to use the standard **Breeze** widget engine.

If you require the unified dynamic Qt 6 application style plugin and system doctor, use the [Fedora Complete Edition](Installation-Fedora) or [Arch Linux Guide](Installation-Arch).

Verify any downloaded archive against the release `SHA256SUMS` file.

---

## 2. Installing Components via System Settings

You can search and install each NoxForge element through its respective section in **System Settings**:

| Component Area | System Settings Path | Search Keyword | What it Installs |
| :--- | :--- | :--- | :--- |
| **Global Theme** | *Colors & Themes* → *Global Theme* → *Get New...* | `NoxForge` or `NoxForge Obsidian` | Layout definitions, splash screen, native lock screen QML |
| **Plasma Style** | *Colors & Themes* → *Plasma Style* → *Get New...* | `NoxForge` or `NoxForge Obsidian` | Panel backgrounds, widgets, launcher styling, popups |
| **Color Scheme** | *Colors & Themes* → *Colors* → *Get New...* | `NoxForge Dark` or `NoxForge Obsidian` | System color palettes (`NoxForgeDark.colors`, `NoxForgeObsidian.colors`) |
| **Window Decoration** | *Colors & Themes* → *Window Decorations* → *Get New...* | `NoxForge` or `NoxForge Obsidian` | Aurorae window titlebar, buttons, 6px border geometry |
| **Task Switcher** | *Window Management* → *Task Switcher* → *Get New...* | `NoxForge` or `NoxForge Obsidian` | TabBox window switcher layouts |
| **Icons** | *Colors & Themes* → *Icons* → *Get New...* | `NoxForge` | Scalable vector icons and 16/22px optical variants |
| **Cursors** | *Colors & Themes* → *Cursors* → *Get New...* | `NoxForge-Cursors` | 24, 32, 48px Xcursor animated pointer suite |
| **Wallpapers** | Right-click Desktop → *Configure Wallpaper* → *Add Image* | `NoxForge` | 16:9 Forge, Quiet, Obsidian, and 21:9 Ultrawides |

---

## 3. Recommended Activation Order

When assembling the theme from individual Store packages:

1. Install and apply the **Color Scheme** (`NoxForge Dark` or `NoxForge Obsidian`).
2. Install and apply the matching **Plasma Style** (`NoxForge` or `NoxForge Obsidian`).
3. Install and apply the matching **Window Decoration** (`NoxForge` or `NoxForge Obsidian`).
4. Install and apply the matching **Task Switcher** (`NoxForge` or `NoxForge Obsidian`).
5. Install and apply the **Icons** (`NoxForge`) and **Cursors** (`NoxForge-Cursors`).
6. Ensure **Application Style** remains set to **Breeze**.
7. Set your chosen desktop wallpaper and lock screen.

---

## 4. Troubleshooting Store Packages

* **Missing Sub-Components**: If installing the Global Theme alone leaves icons or decorations looking default, open the individual component pages in System Settings and install the missing piece manually using the table above.
* **Stale Previews**: After installing a new package, close and re-open System Settings so KNewStuff updates its cached metadata list.
* **Tuning Opacity**: If you want transparency on Store-installed Plasma Styles, you can download `tools/noxforge-opacity` or `tools/noxforge-ctl` from the repository and run `python3 noxforge-ctl opacity --preset frost`; it will safely modify your user-installed Plasma Style.

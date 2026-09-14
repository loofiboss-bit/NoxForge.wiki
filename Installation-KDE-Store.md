# Installing NoxForge 12.0.0 via KDE Store (Modular Components)

NoxForge 12.0.0 is published through the [NoxForge KDE Store product](https://store.kde.org/p/2367662/) for users who prefer modular, component-by-component installation directly from KDE Plasma's built-in "Get New..." dialogs.

---

## 1. The KDE Store Architecture & Boundaries

It is essential to understand the technical boundary of the KDE Store:

* **Independent Modular Packages**: Desktop components (Color Scheme, Aurorae Decoration, Icons, Cursors, Plasma Style, Wallpapers, GTK, syntax, editor, and terminal assets) are distributed as distinct archives. The Global Theme listing is the coordinator package; the exact V12 component archives are linked from the [GitHub release](https://github.com/loofiboss-bit/NoxForge/releases/tag/v12.0.0).
* **Not a Single-Click System Overhaul**: Installing the "Global Theme" from the KDE Store installs the Look-and-Feel definition and attempts to download dependent components, but **cannot install native C++ shared libraries** (`libnoxforge6.so`) or configure system login managers (PLM / SDDM).
* **Application Controls**: The KDE Store edition configures Qt application styling to use the standard **Breeze** widget engine.

If you require the unified native Qt 6 application style plugin and system doctor, use the [Fedora Complete Edition](Installation-Fedora) or [Arch Linux Guide](Installation-Arch).

The Store listing currently exposes the V12 Global Theme archive and its V12
changelog. Verify any downloaded archive against the release `SHA256SUMS` file.

---

## 2. Installing Components via System Settings

You can search and install each NoxForge element through its respective section in **System Settings**:

| Component Area | System Settings Path | Search Keyword | What it Installs |
| :--- | :--- | :--- | :--- |
| **Global Theme** | *Colors & Themes* → *Global Theme* → *Get New...* | `NoxForge` | Layout definitions, splash screen, lock screen QML |
| **Plasma Style** | *Colors & Themes* → *Plasma Style* → *Get New...* | `NoxForge` | Panel backgrounds, widgets, launcher styling, popups |
| **Color Scheme** | *Colors & Themes* → *Colors* → *Get New...* | `NoxForge Dark` | System color palette (`NoxForgeDark.colors`) |
| **Window Decoration** | *Colors & Themes* → *Window Decorations* → *Get New...* | `NoxForge` | Aurorae window titlebar, buttons, 1px perimeter outline |
| **Icons** | *Colors & Themes* → *Icons* → *Get New...* | `NoxForge` | Scalable vector icons and 16/22px optical variants |
| **Cursors** | *Colors & Themes* → *Cursors* → *Get New...* | `NoxForge-Cursors` | 24, 32, 48px Xcursor animated pointer suite |
| **Wallpaper** | Right-click Desktop → *Configure Wallpaper* → *Add Image* | `NoxForge` | 16:9 Forge, Quiet, and 21:9 Ultrawide wallpapers |

---

## 3. Recommended Activation Order

When assembling the theme from individual Store packages:

1. Install and apply the **Color Scheme** (`NoxForge Dark`).
2. Install and apply the **Plasma Style** (`NoxForge`).
3. Install and apply the **Window Decoration** (`NoxForge`).
4. Install and apply the **Icons** (`NoxForge`) and **Cursors** (`NoxForge-Cursors`).
5. Ensure **Application Style** remains set to **Breeze**.
6. Set your chosen desktop wallpaper.

---

## 4. Troubleshooting Store Packages

* **Missing Sub-Components**: If installing the Global Theme alone leaves icons or decorations looking default, open the individual component pages in System Settings and install the missing piece manually using the table above.
* **Stale Previews**: After installing a new package, close and re-open System Settings so KNewStuff updates its cached metadata list.

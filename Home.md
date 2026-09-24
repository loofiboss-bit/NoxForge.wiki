# Welcome to the NoxForge Wiki

![NoxForge Hero Desktop Showcase](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/01_hero_desktop_showcase.png)

**NoxForge True Obsidian OLED Parity & Dual-Stack Architecture (13.0.2)** is an original, MIT-licensed visual system engineered specifically for **Fedora 44 KDE** and **Arch Linux** running **Plasma/KWin 6.7+** and **Qt 6.11 on Wayland**.

It combines quiet graphite surfaces, pure obsidian OLED foundations, exact electric-lime state markers, restrained technical detail, and a compact **Forge Notch** to produce an uncompromising, calm desktop experience without decorative clutter, bloat, or excessive eye strain.

Version 13 introduces the dedicated **Obsidian OLED** suite across all shell surfaces, runtime-adaptive Qt 6 styling, the **NoxForge Opacity & Transparency Configurator** (`noxforge-opacity`) with real-time 60fps desktop preview, and full editor parity for Neovim and Helix alongside GTK 3/4, VS Code, and Wayland terminals.

The canonical release is [NoxForge 13.0.2](https://github.com/loofiboss-bit/NoxForge/releases/tag/v13.0.2), with the Fedora complete package published through [COPR](https://copr.fedorainfracloud.org/coprs/loofitheboss/noxforge/) and the modular Global Themes available from the [KDE Store product](https://store.kde.org/p/2367662/).

---

## Key Characteristics

* **Dual-Stack Palette Parity**: Choose between **NoxForge Dark** (layered graphite canvas `#0D1419`) and **NoxForge Obsidian** (pure OLED black `#000000`) across Global Themes, Plasma Styles, Aurorae decorations, wallpapers, SDDM, and syntax themes.
* **Non-Destructive Packaging**: Package installation never modifies your active KDE configuration, never overwrites panel layouts, never alters display manager services, and never restarts the desktop shell.
* **Surface Opacity & Frosted Glass**: Adjust panel, popup, and window decoration translucency with the included `noxforge-opacity` Qt 6 GUI and CLI configurator without breaking package checksums.
* **Dynamic Runtime-Adaptive Qt 6 Style**: The C++ application style plugin (`libnoxforge6.so`) automatically adapts between Graphite and OLED black at runtime to match your active color palette.
* **Disciplined Accent Budget**: Electric lime (`#A3FF47`) is strictly reserved for keyboard focus, primary actions, and active state indicators—never for decorative backgrounds or ambient glow.
* **4px Forge Notch**: A distinctive 4px clipped corner motif applied consistently across active titlebars, tabs, notification frames, and branding elements.
* **Read-Only Diagnostics (Schema 6)**: The built-in `noxforge-doctor` tool provides instant diagnostic discovery, palette synchronization verification, and actionable non-destructive remediation plans without writing files or escalating privileges.

---

## Visual Showcase

| Dual Palettes: Graphite & Obsidian | Opacity & Transparency Configurator |
| :---: | :---: |
| [![Dual Palettes](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/02_dual_palettes_obsidian.png)](Gallery-and-Assets#2-dual-palettes-graphite--obsidian-oled) | [![Opacity Configurator](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/noxforge-opacity-gui.png)](Opacity-and-Transparency-Configurator) |
| *Graphite (`#0D1419`) vs True OLED Black (`#000000`)* | *Real-time 60fps desktop preview with KWin Blur simulation* |
| **Window Craft & Aurorae Decoration** | **Application Launcher & Shell** |
| [![Window Craft](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/03_window_craft_aurorae.png)](Window-Decorations-and-TabBox) | [![Plasma Shell](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/05_launcher_and_plasma_shell.png)](Look-and-Feel-and-Plasma-Style) |
| *26px compact titlebars, 1px keyline, and lime active notch* | *Blur-independent legibility and crisp vector applets* |

---

## Choose Your Installation Path

NoxForge supports multiple installation boundaries depending on your administrative requirements and distribution:

| Edition / Journey | Target Audience | What is Included | Boundary & Scope | Guide |
| :--- | :--- | :--- | :--- | :--- |
| **Fedora 44 Complete** | Fedora 44 users | RPM packages from COPR, adaptive Qt 6 style plugin (`libnoxforge6.so`), `noxforge-opacity` GUI & CLI, system doctor, all shell components, PLM wallpaper asset | Root installation via DNF; scriptlet-free; never modifies active KDE configs | [Fedora Guide](Installation-Fedora) |
| **Arch Linux** | Arch Linux users | `PKGBUILD` source build, adaptive Qt 6 style plugin, `noxforge-opacity`, system doctor, all shell components, SDDM themes | Pacman-managed package; requires makepkg; no active settings mutation | [Arch Guide](Installation-Arch) |
| **Portable User-Local** | Any modern Plasma 6.7+ | Complete user-local bundle installed below `~/.local/share/`, `noxforge-opacity` user utility, portable doctor | Zero root privileges required; uses standard Breeze widget style; 100% reversible | [Portable Guide](Installation-Portable) |
| **KDE Store / Modular** | Granular customization | Global Theme listings (Standard & Obsidian) plus standalone component archives for Colors, Icons, Aurorae, Plasma Styles, Wallpapers, GTK, editors, and terminals | Individual installation via KDE System Settings or GitHub release archives; no native C++ plugin | [Store Guide](Installation-KDE-Store) |

---

## Component Matrix

All visual assets in NoxForge are original works authored from vector source geometry and synthesized audio masters.

| Component | Identifier / Package Name | Installed System Path |
| :--- | :--- | :--- |
| **Global Theme (Graphite)** | `io.github.loofiboss.noxforge.desktop` | `/usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge.desktop/` |
| **Global Theme (Obsidian)** | `io.github.loofiboss.noxforge.obsidian.desktop` | `/usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge.obsidian.desktop/` |
| **Plasma Style (Graphite)** | `io.github.loofiboss.noxforge.desktop` | `/usr/share/plasma/desktoptheme/io.github.loofiboss.noxforge.desktop/` |
| **Plasma Style (Obsidian)** | `io.github.loofiboss.noxforge.obsidian.desktop` | `/usr/share/plasma/desktoptheme/io.github.loofiboss.noxforge.obsidian.desktop/` |
| **Color Schemes** | `NoxForgeDark`, `NoxForgeObsidian` | `/usr/share/color-schemes/NoxForge{Dark,Obsidian}.colors` |
| **Konsole Profiles** | `NoxForge`, `NoxForgeObsidian` | `/usr/share/konsole/NoxForge{,Obsidian}.colorscheme` |
| **Window Decoration** | Graphite & Obsidian Aurorae | `/usr/share/aurorae/themes/io.github.loofiboss.noxforge{,.obsidian}.desktop/` |
| **Task Switcher** | `io.github.loofiboss.noxforge.desktop` | `/usr/share/kwin/tabbox/io.github.loofiboss.noxforge.desktop/` |
| **Icon Theme** | `NoxForge` (193 scalable, 212 optical) | `/usr/share/icons/NoxForge/` |
| **Cursor Theme** | `NoxForge-Cursors` (24, 32, 48px) | `/usr/share/icons/NoxForge-Cursors/` |
| **Sound Theme** | `NoxForge` (10 normalized events) | `/usr/share/sounds/NoxForge/` |
| **Wallpapers** | Forge, Quiet, Ultrawide, Obsidian, Obsidian Ultrawide | `/usr/share/wallpapers/NoxForge{,-Quiet,-Ultrawide,-Obsidian,-Obsidian-Ultrawide}/` |
| **Qt 6 Style Plugin** | `libnoxforge6.so` (Runtime-Adaptive) | `/usr/lib64/qt6/plugins/styles/libnoxforge6.so` |
| **Display Managers** | PLM Wallpaper asset & SDDM Themes | `/usr/share/wallpapers/NoxForge-Quiet/` & `/usr/share/sddm/themes/NoxForge{,Obsidian}/` |
| **Opacity Configurator** | `noxforge-opacity` (CLI & Qt 6 GUI) | `/usr/bin/noxforge-opacity` |
| **Diagnostic Tool** | `noxforge-doctor` (Schema 6) | `/usr/bin/noxforge-doctor` |
| **GTK Themes** | `NoxForge`, `NoxForgeObsidian` | `/usr/share/themes/NoxForge{,Obsidian}/` |
| **KSyntaxHighlighting** | `NoxForge.theme`, `NoxForgeObsidian.theme` | `/usr/share/org.kde.syntax-highlighting/themes/` |
| **VS Code / Cursor** | `NoxForge Dark`, `NoxForge Obsidian` | `/usr/share/noxforge/editors/vscode/` |
| **Neovim (Lua)** | `noxforge.lua`, `noxforge-obsidian.lua` | `/usr/share/noxforge/editors/neovim/` |
| **Helix (TOML)** | `noxforge.toml`, `noxforge-obsidian.toml` | `/usr/share/noxforge/editors/helix/` |
| **Wayland Terminals** | Ghostty, Alacritty, Kitty, Foot | `/usr/share/noxforge/terminals/` |

---

## System Requirements & Target Environment

* **Display Server**: Wayland (native). X11 is not targeted or validated.
* **Desktop Environment**: KDE Plasma 6.7+ & KWin 6.7+.
* **Toolkit**: Qt 6.11+ (Core, Gui, Widgets, Qml, Quick).
* **Reference Distributions**:
  * Fedora 44 (Workstation / KDE Spin)
  * Arch Linux (current rolling)
* **Accessibility**: Conforms to WCAG AA contrast guidelines across all semantic color pairs (7:1 for primary text, 4.5:1 for secondary text, 3:1 for disabled states).

---

## Wiki Documentation Directory

* **Getting Started**
  * [Quick Start](Quick-Start) — Instant setup commands and verification.
  * [Visual Gallery](Gallery-and-Assets) — Screenshots, wallpaper previews, and capture metadata.
* **Configuration & Tuning**
  * [Opacity & Transparency Configurator](Opacity-and-Transparency-Configurator) — Presets, real-time GUI preview, CLI automation, and KWin Blur integration.
  * [Ecosystem & Application Parity](Ecosystem-and-Application-Themes) — GTK 3/4, Flatpaks, VS Code, Neovim, Helix, Kate, and Wayland terminals.
* **Installation**
  * [Fedora 44 Installation](Installation-Fedora) — COPR repository setup, DNF installation, and Plasma Settings integration.
  * [Arch Linux Installation](Installation-Arch) — Building with PKGBUILD, pacman handling, and verification.
  * [Portable Installation](Installation-Portable) — User-local script installer and standalone operations.
  * [KDE Store Installation](Installation-KDE-Store) — Modular component-by-component setup.
* **Components Deep Dive**
  * [Component Catalog](Components-and-Architecture) — Filesystem layout, `$XDG_DATA_DIRS`, and shadowing rules.
  * [Look-and-Feel & Plasma Style](Look-and-Feel-and-Plasma-Style) — Widget families, SVG structure, and notch styling.
  * [Window Decorations & TabBox](Window-Decorations-and-TabBox) — Aurorae window frames, border geometry, and Alt+Tab switcher.
  * [Color Schemes & Konsole](Color-Schemes-and-Konsole) — NoxForge Dark, Obsidian true-black, and terminal profiles.
  * [Icons & Cursors](Icon-and-Cursor-Themes) — Scalable glyphs, optical variants, and animated cursors.
  * [Sound Theme](Sound-Theme) — Master normalization and Vorbis audio suite.
  * [Wallpapers & Artwork](Wallpapers-and-Artwork) — Vector geometry, aspect ratios, and login assets.
  * [Native Qt 6 Style Plugin](Native-Qt6-Style-Plugin) — Runtime-adaptive C++ `QCommonStyle` plugin and `NoxForgeMotion` event filter.
  * [Display Managers (PLM & SDDM)](Display-Managers-PLM-and-SDDM) — Plasma Login Manager wallpaper and SDDM compatibility themes.
* **Design & Engineering**
  * [Design System & Tokens](Design-System-and-Tokens) — Token specifications, surface hierarchy, and contrast contracts.
  * [NoxForge Doctor Manual](Diagnostics-and-Doctor-Manual) — CLI usage, schema 6 JSON output, and issue resolution.
  * [Troubleshooting & FAQ](Troubleshooting-and-FAQ) — Cache refreshing, display manager quirks, and diagnostics.
  * [Rollback & Uninstallation](Rollback-and-Uninstallation) — Reverting settings and removing packages safely.
  * [Building from Source](Building-from-Source) — CMake / Ninja build instructions and test suite execution.

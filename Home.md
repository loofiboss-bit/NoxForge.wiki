# Welcome to the NoxForge Wiki

![NoxForge Isolated Desktop](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/desktop.png)

**NoxForge Ecosystem & App Parity (12.0.0)** is an original, MIT-licensed visual system engineered specifically for **Fedora 44 KDE** and **Arch Linux** with **Plasma/KWin 6.7+** and **Qt 6.11 on Wayland**.

It combines quiet graphite surfaces, exact electric-lime state markers, restrained technical detail, and a compact **Forge Notch** to produce a focused, calm desktop experience without decorative clutter or excessive contrast.

Version 12 extends the same contract to GTK 3/4 applications, KSyntaxHighlighting,
VS Code/Cursor, and Ghostty, Alacritty, Kitty, and Foot while keeping installation
read-only with respect to active desktop settings.

The canonical release is [NoxForge 12.0.0](https://github.com/loofiboss-bit/NoxForge/releases/tag/v12.0.0),
with the Fedora package published through
[COPR](https://copr.fedorainfracloud.org/coprs/loofitheboss/noxforge/) and the
modular Global Theme available from the
[KDE Store product](https://store.kde.org/p/2367662/).

---

## Key Characteristics

* **Non-Destructive Packaging**: Package installation never modifies your active KDE configuration, never overwrites panel layouts, never alters display manager services, and never restarts the desktop shell.
* **Layered Graphite Depth**: Surface elevation is communicated tonally through layered graphite tones (`#0D1419` canvas up to `#22323B` overlay) rather than stark borders or saturated shadows.
* **Disciplined Accent Budget**: Electric lime (`#A3FF47`) is strictly reserved for keyboard focus, primary actions, and active state indicators—never for decorative backgrounds or ambient glow.
* **4px Forge Notch**: A distinctive 4px clipped corner motif applied consistently across active titlebars, tabs, notification frames, and branding elements.
* **Read-Only Diagnostics**: The included `noxforge-doctor` tool provides instant diagnostic discovery and checksum verification without writing files, touching settings, or asking for elevated privileges.

---

## Visual Overview

| Shell & Launcher | File Management (Dolphin) |
| :---: | :---: |
| ![Plasma Launcher and Panel](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/launcher.png) | ![Dolphin and Icon Set](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/dolphin.png) |
| **System Configuration** | **Window Decoration & Task Switcher** |
| ![System Settings and Qt Controls](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/system-settings.png) | ![Aurorae and KWin TabBox](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/aurorae-tabbox.png) |

---

## Choose Your Installation Path

NoxForge supports multiple installation boundaries depending on your administrative requirements and distribution:

| Edition / Journey | Target Audience | What is Included | Boundary & Scope | Guide |
| :--- | :--- | :--- | :--- | :--- |
| **Fedora 44 Complete** | Fedora 44 users | RPM packages from COPR, native Qt 6 style plugin (`libnoxforge6.so`), system doctor, all shell components, PLM wallpaper asset | Root installation via DNF; scriptlet-free; never modifies active KDE configs | [Fedora Guide](Installation-Fedora) |
| **Arch Linux** | Arch Linux users | `PKGBUILD` source build, native Qt 6 style plugin, system doctor, all shell components, optional SDDM assets | Pacman-managed package; requires makepkg; no active settings mutation | [Arch Guide](Installation-Arch) |
| **Portable User-Local** | Any modern Plasma 6.7+ | Complete user-local bundle installed below `~/.local/share/`, portable doctor | Zero root privileges required; uses standard Breeze widget style; 100% reversible | [Portable Guide](Installation-Portable) |
| **KDE Store / Modular** | Granular customization | Global Theme listing plus standalone component archives for Colors, Icons, Aurorae, Plasma Style, Wallpapers, GTK, syntax, editors, and terminals | Individual installation via KDE System Settings or the exact GitHub release archives; no native C++ plugin | [Store Guide](Installation-KDE-Store) |

---

## Component Matrix

All visual assets in NoxForge are original works authored from vector source geometry and synthesized audio masters.

| Component | Identifier / Package Name | Installed System Path |
| :--- | :--- | :--- |
| **Global Theme** | `io.github.loofiboss.noxforge.desktop` | `/usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge.desktop/` |
| **Plasma Style** | `io.github.loofiboss.noxforge.desktop` | `/usr/share/plasma/desktoptheme/io.github.loofiboss.noxforge.desktop/` |
| **Color Schemes** | `NoxForgeDark`, `NoxForgeObsidian` | `/usr/share/color-schemes/NoxForgeDark.colors` |
| **Konsole Profiles** | `NoxForge`, `NoxForgeObsidian` | `/usr/share/konsole/NoxForge.colorscheme` |
| **Window Decoration** | `io.github.loofiboss.noxforge.desktop` | `/usr/share/aurorae/themes/io.github.loofiboss.noxforge.desktop/` |
| **Task Switcher** | `io.github.loofiboss.noxforge.desktop` | `/usr/share/kwin/tabbox/io.github.loofiboss.noxforge.desktop/` |
| **Icon Theme** | `NoxForge` (193 scalable, 212 optical) | `/usr/share/icons/NoxForge/` |
| **Cursor Theme** | `NoxForge-Cursors` (24, 32, 48px) | `/usr/share/icons/NoxForge-Cursors/` |
| **Sound Theme** | `NoxForge` (10 normalized events) | `/usr/share/sounds/NoxForge/` |
| **Wallpapers** | Forge, Quiet, Ultrawide (21:9) | `/usr/share/wallpapers/NoxForge{,-Quiet,-Ultrawide}/` |
| **Qt 6 Style Plugin** | `libnoxforge6.so` | `/usr/lib64/qt6/plugins/styles/libnoxforge6.so` |
| **Display Managers** | PLM Wallpaper asset & SDDM Theme | `/usr/share/wallpapers/NoxForge-Quiet/` & `/usr/share/sddm/themes/NoxForge/` |
| **Diagnostic Tool** | `noxforge-doctor` | `/usr/bin/noxforge-doctor` |
| **GTK Themes** | `NoxForge`, `NoxForgeObsidian` | `/usr/share/themes/NoxForge{,Obsidian}/` |
| **KSyntaxHighlighting** | `NoxForge.theme`, `NoxForgeObsidian.theme` | `/usr/share/org.kde.syntax-highlighting/themes/` |
| **VS Code / Cursor** | `NoxForge`, `NoxForgeObsidian` | `/usr/share/noxforge/editors/vscode/` |
| **Wayland Terminals** | Ghostty, Alacritty, Kitty, Foot; Graphite and Obsidian | `/usr/share/noxforge/terminals/` |

For detailed component breakdowns and architecture, see [Component Catalog & Architecture](Components-and-Architecture).

---

## System Requirements & Target Environment

* **Display Server**: Wayland (native). X11 is not targeted or validated.
* **Desktop Environment**: KDE Plasma 6.7+ & KWin 6.7+.
* **Toolkit**: Qt 6.11+ (Core, Gui, Widgets, Qml, Quick).
* **Reference Distributions**:
  * Fedora 44 (Workstation / KDE Spin)
  * Arch Linux (current rolling)
* **Accessibility**: Conforms to WCAG AA contrast guidelines across all semantic color pairs (7:1 for primary text, 4.5:1 for secondary text, 3:1 for disabled states).

## Release qualification

The V12 release gate passed 145 Python tests, 72/72 CTest checks, 4/4 sanitizer
probes, package lifecycle checks, archive checksum validation, and the Fedora
RPM/SRPM build. Physical login/PAM, audio, pointer/input, mixed physical
displays, the complete live scale/RTL/motion matrix, live Arch login, and Arch
pacman lifecycle remain pending because they require hardware or a live session.

---

## Wiki Documentation Directory

* **Getting Started**
  * [Quick Start](Quick-Start) — Instant setup commands and verification.
  * [Visual Gallery](Gallery-and-Assets) — Screenshots, wallpaper previews, and capture metadata.
* **Installation**
  * [Fedora 44 Installation](Installation-Fedora) — COPR repository setup, DNF installation, and Plasma Settings integration.
  * [Arch Linux Installation](Installation-Arch) — Building with PKGBUILD, pacman handling, and verification.
  * [Portable Installation](Installation-Portable) — User-local script installer and standalone operations.
  * [KDE Store Installation](Installation-KDE-Store) — Modular component-by-component setup.
* **Components Deep Dive**
  * [Component Catalog](Components-and-Architecture) — Filesystem layout, `$XDG_DATA_DIRS`, and shadowing rules.
  * [Look-and-Feel & Plasma Style](Look-and-Feel-and-Plasma-Style) — Widget families, SVG structure, and notch styling.
  * [Window Decorations & TabBox](Window-Decorations-and-TabBox) — Aurorae window frames, drop shadows, and Alt+Tab switcher.
  * [Color Schemes & Konsole](Color-Schemes-and-Konsole) — NoxForge Dark, Obsidian true-black, and terminal profiles.
  * [Icons & Cursors](Icon-and-Cursor-Themes) — Scalable glyphs, optical variants, and animated cursors.
  * [Sound Theme](Sound-Theme) — Master normalization and Vorbis audio suite.
  * [Wallpapers & Artwork](Wallpapers-and-Artwork) — Vector geometry, aspect ratios, and login assets.
  * [Native Qt 6 Style Plugin](Native-Qt6-Style-Plugin) — C++ `QCommonStyle` plugin and `NoxForgeMotion` event filter.
  * [Display Managers (PLM & SDDM)](Display-Managers-PLM-and-SDDM) — Plasma Login Manager wallpaper and SDDM compatibility theme.
* **Design & Engineering**
  * [Design System & Tokens](Design-System-and-Tokens) — Token specifications, surface hierarchy, and contrast contracts.
  * [NoxForge Doctor Manual](Diagnostics-and-Doctor-Manual) — CLI usage, schema 5 JSON output, and issue resolution.
  * [Troubleshooting & FAQ](Troubleshooting-and-FAQ) — Cache refreshing, display manager quirks, and diagnostics.
  * [Rollback & Uninstallation](Rollback-and-Uninstallation) — Reverting settings and removing packages safely.
  * [Building from Source](Building-from-Source) — CMake / Ninja build instructions and test suite execution.

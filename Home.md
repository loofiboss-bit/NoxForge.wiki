# Welcome to the NoxForge Wiki

![NoxForge Hero Desktop Showcase](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/01_hero_desktop_showcase.png)

**NoxForge Kinetic Iconography, Multi-Level Status Engine & Ecosystem v3 (20.0.0)** is an original, MIT-licensed visual system engineered specifically for **Fedora 44**, **Fedora 45** and **Arch Linux** running **Plasma/KWin 6.8+** and **Qt 6.11 on Wayland**.

It combines quiet graphite surfaces, pure obsidian OLED foundations, exact electric-lime state markers, restrained technical detail, and a compact **Forge Notch** to produce an uncompromising, calm desktop experience without decorative clutter, bloat, or excessive eye strain.

Version 20 introduces the **Kinetic Iconography & Multi-Level Status Engine** featuring deterministic 10%/20%/25% SVG status ladders (`battery`, `wifi`, `signal`, `brightness`, `microphone`, `volume`) bound to KDE Plasma `ColorScheme` CSS classes, **684 optical SVGs** (`342` `16x16` + `342` `22x22`) paired with **404 scalable icons**, **16-frame animated sprites** (`process-working`, `process-syncing`), **8 Plasma Desktop Theme icon sheets** per palette, **Control Center v5 Studio** with interactive Kinetic Icon Studio and `noxforge-ctl icons` / `flatpak` orchestration, an expanded **Plasma 6.8 Union Style Engine** (`plasma-union`), a token-bound **Lock Screen Forge Status Pill**, **Ecosystem v3** (Yazi, Lazygit, Zellij, Tmux), and **Doctor Schema 13** diagnostics.

The canonical release is [NoxForge 20.0.0](https://github.com/loofiboss-bit/NoxForge/releases/tag/v20.0.0), with the Fedora complete package published through [COPR](https://copr.fedorainfracloud.org/coprs/loofitheboss/noxforge/) and the modular Global Themes available from the [KDE Store product](https://store.kde.org/p/2367662/).

---

## Key Characteristics

* **100% Single-Source QML Variants (Schema 2)**: All 6 QML component pairs (Lock Screen, SDDM greeters, TabBox main & Switcher, Splash, and Logout) are deterministically generated from canonical templates in `qml/shared/` producing 12 variant files across Graphite and Obsidian surfaces with zero manual drift, now featuring a token-bound **Forge Status Pill** on the Lock Screen (`reducedMotion`-safe).
* **Plasma 6.8 Union Style Engine & Dynamic Accent Matrix**: Dynamic CSS variable bindings (`@accent_color`) and managed `@import` chaining keep GTK 3/4, Libadwaita, and `union/styles/noxforge*` (with SVG masks and focus glow rings) in real-time visual harmony with Plasma. The native Qt 6 C++ style dynamically harmonizes item selection backgrounds and soft highlights in real time.
* **Unified Control Suite (`noxforge-ctl` & Control Center v5 Studio)**: Instant single-command profile switching (`switch`), accent selection (`accent`), Kinetic Icon Studio & optical/accent customization (`icons`), desktop synchronization (`sync`), transparency tuning (`opacity`), diagnostics (`doctor`), developer ecosystem deployment (`ecosystem`), Flatpak overrides (`flatpak`), motion policies (`motion`), wallpaper switching (`wallpaper`), preset export/import, and configurable Day/Night scheduling (`schedule`).
* **Reversible Ecosystem Engine v3 & Flatpak Parity**: Stateful tracking (`ecosystem-state.json`) with automatic `.noxforge.bak` backups, `noxforge-ctl ecosystem restore`, opt-in Flatpak GTK/Qt/icon override orchestration, and one-command deployment across 18 apps including **Yazi**, **Lazygit**, **Zellij**, **Tmux**, Ghostty, Alacritty, Kitty, Foot, btop, Neovim, Helix, Zed, VS Code/Cursor, Starship, Obsidian, Rofi, Discord/Vesktop, and Firefox.
* **Authentication Security & Kinetic Motion**: Native Plasma 6.8 / Wayland Lock Screen and SDDM greeters feature a live Forge Status Pill, password reveal toggle with 5-second auto-hide timeout, secure `allowEmptyPassword=false` default, 220ms damped horizontal error-shake, static edge-flash fallback under reduced motion, semantic screen reader tags, and guarded experimental LoofiFaceID integration.
* **Kinetic FreeDesktop / KDE Current-Color-Scheme Iconography**: Embedded `<style id="current-color-scheme">` across **404 scalable SVGs** and **684 optical variants** (`16x16` & `22x22`) reacting natively to active Plasma color schemes, 10%/20%/25% multi-level status ladders, 16-frame animated spinners (`process-working`, `process-syncing`), and 16 Plasma Desktop Theme icon sheets (Graphite & Obsidian).
* **Surface Opacity & Frosted Glass**: Adjust panel, popup, and window decoration translucency with live wallpaper blur simulation via the Control Center or `noxforge-opacity`, featuring self-healing against hollow user directories and safe D-Bus refresh.
* **Read-Only Diagnostics & Auto-Sync (Schema 13)**: Built-in `noxforge-doctor` provides non-destructive inspection, edition verification, `iconLevelMatrix` & `animations` multi-level icon checks, GTK 3/4/Libadwaita chain coherence (`gtkChainStatus`), reversible ecosystem state and backup audits (`ecosystemState`), QML variant drift detection across all 12 variants, reduced-motion auditing, custom accent contrast checks, and automated `--apply-sync [graphite|obsidian]` configuration alignment.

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
| **Fedora 44 & 45 Complete** | Fedora 44 & 45 users | RPM packages from COPR, dynamic Qt 6 style plugin (`libnoxforge6.so`), `noxforge-ctl` CLI & Control Center GUI, `noxforge-opacity`, system doctor, all shell components, PLM wallpaper asset | Root installation via DNF; scriptlet-free; never modifies active KDE configs | [Fedora Guide](Installation-Fedora) |
| **Arch Linux** | Arch Linux users | `PKGBUILD` source build, dynamic Qt 6 style plugin, `noxforge-ctl` CLI & Control Center GUI, `noxforge-opacity`, system doctor, all shell components, SDDM themes | Pacman-managed package; requires makepkg; no active settings mutation | [Arch Guide](Installation-Arch) |
| **Portable User-Local** | Any modern Plasma 6.8+ | Complete user-local bundle installed below `~/.local/share/`, `noxforge-ctl` user utility, `noxforge-opacity`, portable doctor | Zero root privileges required; uses standard Breeze widget style; 100% reversible | [Portable Guide](Installation-Portable) |
| **KDE Store / Modular** | Granular customization | Global Theme listings (Standard & Obsidian) plus standalone component archives for Colors, Icons, Aurorae, Plasma Styles, Wallpapers, GTK, editors, and terminals | Individual installation via KDE System Settings or GitHub release archives; no native C++ plugin | [Store Guide](Installation-KDE-Store) |

---

## Component Matrix

All visual assets in NoxForge are original works authored from vector source geometry and synthesized audio masters.

| Component | Identifier / Package Name | Installed System Path |
| :--- | :--- | :--- |
| **Global Theme (Graphite)** | `io.github.loofiboss.noxforge.desktop` | `/usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge.desktop/` |
| **Global Theme (Obsidian)** | `io.github.loofiboss.noxforge.obsidian.desktop` | `/usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge.obsidian.desktop/` |
| **Lock Screen (Graphite)** | `contents/lockscreen/LockScreen.qml` | Look-and-Feel package `contents/lockscreen/` |
| **Lock Screen (Obsidian)** | `contents/lockscreen/LockScreen.qml` | Look-and-Feel Obsidian package `contents/lockscreen/` |
| **Plasma Style (Graphite)** | `io.github.loofiboss.noxforge.desktop` | `/usr/share/plasma/desktoptheme/io.github.loofiboss.noxforge.desktop/` |
| **Plasma Style (Obsidian)** | `io.github.loofiboss.noxforge.obsidian.desktop` | `/usr/share/plasma/desktoptheme/io.github.loofiboss.noxforge.obsidian.desktop/` |
| **Color Schemes** | `NoxForgeDark`, `NoxForgeObsidian` | `/usr/share/color-schemes/NoxForge{Dark,Obsidian}.colors` |
| **Konsole Profiles** | `NoxForge`, `NoxForgeObsidian` | `/usr/share/konsole/NoxForge{,Obsidian}.colorscheme` |
| **Window Decoration** | Graphite & Obsidian Aurorae | `/usr/share/aurorae/themes/io.github.loofiboss.noxforge{,.obsidian}.desktop/` |
| **Task Switcher (Graphite)** | `io.github.loofiboss.noxforge.desktop` | `/usr/share/kwin/tabbox/io.github.loofiboss.noxforge.desktop/` |
| **Task Switcher (Obsidian)** | `io.github.loofiboss.noxforge.obsidian.desktop` | `/usr/share/kwin/tabbox/io.github.loofiboss.noxforge.obsidian.desktop/` |
| **Icon Theme** | `NoxForge` Kinetic (404 scalable, 684 optical, 16-frame sprites) | `/usr/share/icons/NoxForge/` |
| **Cursor Theme** | `NoxForge-Cursors` (24, 32, 48px) | `/usr/share/icons/NoxForge-Cursors/` |
| **Sound Theme** | `NoxForge` (10 normalized events) | `/usr/share/sounds/NoxForge/` |
| **Wallpapers** | Forge, Quiet, Ultrawide, Obsidian, Obsidian Ultrawide | `/usr/share/wallpapers/NoxForge{,-Quiet,-Ultrawide,-Obsidian,-Obsidian-Ultrawide}/` |
| **Qt 6 Style Plugin** | `libnoxforge6.so` & Plasma 6.8 `plasma-union` | `/usr/lib64/qt6/plugins/styles/libnoxforge6.so` |
| **Unified Control Suite** | `noxforge-ctl` CLI & Control Center v5 Studio GUI | `/usr/bin/noxforge-ctl` & `/usr/share/applications/io.github.loofiboss.noxforge.controlcenter.desktop` |
| **Opacity Configurator** | `noxforge-opacity` (CLI & Qt 6 GUI) | `/usr/bin/noxforge-opacity` |
| **Diagnostic Tool** | `noxforge-doctor` (Schema 13 & `--apply-sync`) | `/usr/bin/noxforge-doctor` |
| **Display Managers** | PLM Wallpaper asset & SDDM Themes | `/usr/share/wallpapers/NoxForge-Quiet/` & `/usr/share/sddm/themes/NoxForge{,Obsidian}/` |
| **GTK Themes** | `NoxForge`, `NoxForgeObsidian` | `/usr/share/themes/NoxForge{,Obsidian}/` |
| **KSyntaxHighlighting** | `NoxForge.theme`, `NoxForgeObsidian.theme` | `/usr/share/org.kde.syntax-highlighting/themes/` |
| **Firefox Browser** | `userChrome.css` & WebExtension manifest | `/usr/share/noxforge/browsers/firefox/` |
| **Zed Editor** | `noxforge.json`, `noxforge_obsidian.json` | `/usr/share/noxforge/editors/zed/` |
| **VS Code / Cursor** | `NoxForge Dark`, `NoxForge Obsidian` | `/usr/share/noxforge/editors/vscode/` |
| **Neovim (Lua)** | `noxforge.lua`, `noxforge-obsidian.lua` | `/usr/share/noxforge/editors/neovim/` |
| **Helix (TOML)** | `noxforge.toml`, `noxforge-obsidian.toml` | `/usr/share/noxforge/editors/helix/` |
| **Terminals & Tools** | btop, Starship, Fastfetch, Ghostty, Alacritty, Kitty, Foot | `/usr/share/noxforge/{terminals,tools}/` |
| **Discord / Vesktop** | `noxforge.theme.css`, `noxforge_obsidian.theme.css` | `/usr/share/noxforge/apps/discord/` |

---

## System Requirements & Target Environment

* **Display Server**: Wayland (native). X11 is not targeted or validated.
* **Desktop Environment**: KDE Plasma 6.8+ & KWin 6.8+.
* **Toolkit**: Qt 6.11+ (Core, Gui, Widgets, Qml, Quick).
* **Reference Distributions**:
  * Fedora 44 and Fedora 45 (Workstation / KDE Spin)
  * Arch Linux (current rolling)
* **Accessibility**: Conforms to WCAG AA / AAA contrast guidelines across all semantic color pairs (7:1 for primary text, 4.5:1 for secondary text, 3:1 for disabled states).

---

## Wiki Documentation Directory

* **Getting Started**
  * [Quick Start](Quick-Start) — Instant setup commands, `noxforge-ctl`, and verification.
  * [Visual Gallery](Gallery-and-Assets) — Screenshots, wallpaper previews, and capture metadata.
* **Configuration & Tuning**
  * [Unified Control Suite & CLI](Control-Center-and-Unified-CLI) — Single-command profile switching, accent matrix selection, and 5-tab Control Center GUI.
  * [Opacity & Transparency Configurator](Opacity-and-Transparency-Configurator) — Presets, real-time GUI preview, CLI automation, and KWin Blur integration.
  * [Ecosystem & Application Parity](Ecosystem-and-Application-Themes) — Firefox, Zed, btop, Starship, Fastfetch, Discord, GTK 3/4, VS Code, Neovim, Helix, and Wayland terminals.
* **Installation**
  * [Fedora 44 & 45 Installation](Installation-Fedora) — COPR repository setup, DNF installation, and Plasma Settings integration.
  * [Arch Linux Installation](Installation-Arch) — Building with PKGBUILD, pacman handling, and verification.
  * [Portable Installation](Installation-Portable) — User-local script installer and standalone operations.
  * [KDE Store Installation](Installation-KDE-Store) — Modular component-by-component setup.
* **Components Deep Dive**
  * [Component Catalog](Components-and-Architecture) — Filesystem layout, `$XDG_DATA_DIRS`, and shadowing rules.
  * [Look-and-Feel & Plasma Style](Look-and-Feel-and-Plasma-Style) — Widget families, SVG structure, and Wayland Lock Screens.
  * [Window Decorations & TabBox](Window-Decorations-and-TabBox) — Aurorae window frames, border geometry, and dual Alt+Tab switchers.
  * [Color Schemes & Konsole](Color-Schemes-and-Konsole) — NoxForge Dark, Obsidian true-black, and terminal profiles.
  * [Icons & Cursors](Icon-and-Cursor-Themes) — Scalable glyphs, optical variants, and animated cursors.
  * [Sound Theme](Sound-Theme) — Master normalization and Vorbis audio suite.
  * [Wallpapers & Artwork](Wallpapers-and-Artwork) — Vector geometry, aspect ratios, and login assets.
  * [Native Qt 6 Style Plugin](Native-Qt6-Style-Plugin) — Dynamic C++ `QCommonStyle` plugin, dynamic accents, and QMenu sizing.
  * [Display Managers (PLM & SDDM)](Display-Managers-PLM-and-SDDM) — Plasma Login Manager wallpaper and SDDM compatibility themes.
* **Design & Engineering**
  * [Design System & Tokens](Design-System-and-Tokens) — Token Schema 16, Accent Matrix, surface hierarchy, and contrast contracts.
  * [NoxForge Doctor Manual](Diagnostics-and-Doctor-Manual) — Schema 13 diagnostics, `--apply-sync`, and issue resolution.
  * [Troubleshooting & FAQ](Troubleshooting-and-FAQ) — Cache refreshing, display manager quirks, and diagnostics.
  * [Rollback & Uninstallation](Rollback-and-Uninstallation) — Reverting settings and removing packages safely.
  * [Building from Source](Building-from-Source) — CMake / Ninja build instructions and test suite execution.

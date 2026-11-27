# Welcome to the NoxForge Wiki

![NoxForge Hero Desktop Showcase](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/01_hero_desktop_showcase.png)

**NoxForge 21.0.2 — Duotone Visual Craft, Aurorae v2, Live Control Core & Ecosystem v4** is an original, MIT-licensed visual system engineered specifically for **Fedora 44**, **Fedora 45**, and **Arch Linux** running **Plasma/KWin 6.8+** and **Qt 6.11 on Wayland**.

It combines quiet graphite surfaces (`#0D1419`), true pitch-black Obsidian OLED foundations (`#000000`), a **6-accent WCAG-AA Forge Accent Matrix**, restrained technical detail, and the signature **Forge Notch** chamfer to deliver a calm, machined desktop experience across KDE Plasma, Qt 6, GTK 3/4, terminals, editors, and browsers.

Version 21 introduces **Duotone Surface Iconography** (**430 scalable SVGs** + **896 optical variants** across `16–64px` and 6 accent folder variants), **Wayland scalable cursors** (`96` 5-size 4× AA Xcursors + Plasma 6 `cursors_scalable/`), **Tactile Forge Audio v2** (`27` DSP WAV sources / `32` OGG Vorbis events), **true PNG24 wallpapers** (`16:10`, `32:9`, Plasma 6 `images_dark/` dynamic day/night), **Aurorae v2** (seamless filter-free gradient ambient shadows, sleek 2px floating bezels, flush maximized frames, `metadata.json`, live accent rail sync), canonical **OSD & SystemDialog Look-and-Feel QML** (`18` single-source QML outputs), an **event-driven native Qt 6 style** (`QFileSystemWatcher`, expanded widgets), **10-module Plasma 6.8 Union CSS**, differentiated **GTK 3.0 / Libadwaita GTK 4.0**, **Live Control Core** (`noxforge-ctl` hot-reload, Wallpaper Accent Extractor, Named Presets, Fastfetch Kinetic Studio v2) + async **Control Center v6**, **Ecosystem v4** (`25` apps), and honest **Doctor Schema 14** diagnostics.

The canonical release is [NoxForge 21.0.2](https://github.com/loofiboss-bit/NoxForge/releases/tag/v21.0.2), with complete Fedora RPM packages published through [COPR](https://copr.fedorainfracloud.org/coprs/loofitheboss/noxforge/) and modular Plasma 6 Global Themes available on [KDE Store](https://store.kde.org/p/2367662/).

---

## Key Characteristics

* **Duotone Surface Iconography & Scalable Wayland Cursors**: **430 scalable SVGs** (`4` NoxForge-owned app icons — preserving authentic upstream icons for all third-party & external KDE apps — `30` distinct mimetypes, `28` duotone & 6-accent places) and **896 optical variants** (`16x16`/`22x22` crisp monoline + `32x32`/`48x48`/`64x64` Duotone Surface with inner bevel and Forge Notch), 16-frame animated spinners, 16 Plasma Desktop Theme icon sheets, plus **96 5-size 4× AA Xcursors** (`24..64px`) and Plasma 6 **`cursors_scalable/`** (`368` verified cursor artifacts, zero symlinks).
* **Aurorae v2 & 18 Single-Source QML Variants (Schema 2)**: Aurorae v2 restores filter-free seamless filter-free gradient ambient shadows, sleek 2px floating bezels (`Shadow=true`), solid active & inactive flush maximized frames (`decoration-maximized-*` and `decoration-maximized-inactive-*`), KF6Svg-safe custom styles (`<style id="noxforge-decoration-style">`), Plasma 6 `metadata.json`, and user-local live accent rail syncing. All 9 canonical QML sources (`qml/shared/` — Lock Screen, SDDM, TabBox `main` & `Switcher`, Splash, Logout, `osd/Osd`, `osd/OsdItem`, `systemdialog/SystemDialog`) deterministically generate **18 zero-hex variant files** across Graphite and Obsidian.
* **Event-Driven Native Qt 6 Style, 10-Module Plasma 6.8 Union CSS & Differentiated GTK 3/4**: `libnoxforge6.so` replaces timer polling with member-owned `QFileSystemWatcher` + `ApplicationPaletteChange`, expands native Qt 6 painting (`CC_Dial`, `CC_MdiControls`, `CC_TitleBar`, slider ticks, spinbox states, dock titles, rubberband), ships **10 modular Union CSS sheets** per variant, and differentiates `gtk-3.0/gtk.css` from deep Libadwaita `gtk-4.0/gtk.css`.
* **Live Control Core (`noxforge-ctl`) & Async Control Center v6**: Live app hot-reload (`KGlobalSettings`, `KWin`, `gsettings`, `SIGUSR1` Kitty/Foot/Ghostty, `tmux`, `nvim` RPC), **6 WCAG-AA accents** (`lime`, `cyan`, `violet`, `amber`, `crimson`, `ice`) + **Wallpaper Accent Extractor** (`accent --from-wallpaper [--sync-wallpaper]`), **Named Presets** (`preset save|list|apply|delete`), **Fastfetch Kinetic Studio v2** (`main`/`cyber`/`minimal`), Flatpak `icons`/`cursors` overrides, and non-blocking `CommandWorker(QThread)` Control Center v6 with native QStyle dogfooding and true Obsidian `#000000` UI mode.
* **Ecosystem v4 (25 Apps, Reversible Backups)**: Stateful `.noxforge.bak` deployment and restore across **25 applications** — adding **Bat**, **Delta**, **Fzf**, **Eza**, **Wofi**, **Fastfetch Kinetic Studio v2**, deepened Neovim (`140+` highlight groups), VS Code semantic highlighting, Firefox `userContent*.css` + Zen/LibreWolf detection, and Discord/Vesktop/Equibop.
* **True PNG24 Wallpapers & Tactile Forge Audio v2**: 46 deterministic true PNG24 wallpapers (`16:9`, `16:10`, `21:9`, `32:9`, Plasma 6 `images_dark/` dynamic day/night, zero `PNG8` banding) and 27 distinct DSP WAV sources compiled to 32 OGG Vorbis Freedesktop sound events.
* **Honest Read-Only Diagnostics (Doctor Schema 14)**: `noxforge-doctor` verifies real embedded version headers (zero blind fallbacks), `qtStyleLoadable`, `kwinBlurStatus`, `gtkImportIntegrity`, `flatpakIconAccess`, `dayNightTimerStatus`, `configDrift`, `iconLevelMatrix`, `unionStyleStatus`, `qmlVariantDrift` across all 18 outputs, and automated `--apply-sync [graphite|obsidian]`.

---

## Visual Showcase

| Dual Palettes: Graphite & Obsidian | Control Center v6 & Native Qt 6 Suite |
| :---: | :---: |
| [![Dual Palettes](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/02_dual_palettes_obsidian.png)](Gallery-and-Assets#2-dual-palettes-graphite--obsidian-oled) | [![Control Center v6](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/04_system_completeness_qt6.png)](Control-Center-and-Unified-CLI) |
| *Graphite (`#0D1419`) vs True OLED Black (`#000000`) & 6-Accent Matrix* | *Control Center v6, 6 Accents, Wallpaper Extractor & Doctor Schema 14* |
| **Aurorae v2 Window Craft & TabBox** | **Duotone Iconography & Scalable Cursors** |
| [![Window Craft](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/03_window_craft_aurorae.png)](Window-Decorations-and-TabBox) | [![Iconography](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/06_original_iconography.png)](Icon-and-Cursor-Themes) |
| *Stepped ambient shadows, flush maximized frames & Forge Notch* | *430 scalable + 896 optical Duotone icons & 368 cursor artifacts* |

---

## Choose Your Installation Path

| Edition / Journey | Target Audience | What is Included | Boundary & Scope | Guide |
| :--- | :--- | :--- | :--- | :--- |
| **Fedora 44 & 45 Complete** | Fedora 44 & 45 users | GPG-signed RPM packages from COPR, event-driven Qt 6 style plugin (`libnoxforge6.so`), 10-module Union CSS, `noxforge-ctl` CLI & Control Center v6 GUI, `noxforge-opacity`, Schema 14 doctor, Ecosystem v4 (25 apps), all shell components | Root installation via DNF; scriptlet-free; never mutates active KDE configs | [Fedora Guide](Installation-Fedora) |
| **Arch Linux** | Arch Linux users | `PKGBUILD` source build, native Qt 6 style plugin, `noxforge-ctl` CLI & Control Center v6 GUI, `noxforge-opacity`, Schema 14 doctor, all shell & Ecosystem v4 components, SDDM themes | Pacman-managed package; requires `makepkg`; no active settings mutation | [Arch Guide](Installation-Arch) |
| **Portable User-Local** | Any modern Plasma 6.8+ | Complete user-local bundle below `~/.local/share/`, `noxforge-ctl`, `noxforge-opacity`, portable Schema 14 doctor, Ecosystem v4 (25 apps) | Zero root privileges required; uses Breeze widget style; 100% reversible | [Portable Guide](Installation-Portable) |
| **KDE Store / Modular** | Granular customization | Global Theme listings (Standard & Obsidian) plus standalone component archives from GitHub Releases (`SHA256SUMS`) | Individual installation via KDE System Settings; no native C++ plugin | [Store Guide](Installation-KDE-Store) |

---

## Component Matrix

| Component | Identifier / Package Name | Installed System Path |
| :--- | :--- | :--- |
| **Global Theme (Graphite & Obsidian)** | `io.github.loofiboss.noxforge{,.obsidian}.desktop` | `/usr/share/plasma/look-and-feel/` |
| **Lock Screen, OSD & SystemDialog** | `contents/{lockscreen,osd,systemdialog,splash,logout}/` | Look-and-Feel packages (18 generated QML targets) |
| **Plasma Style (Graphite & Obsidian)** | `io.github.loofiboss.noxforge{,.obsidian}.desktop` | `/usr/share/plasma/desktoptheme/` |
| **Plasma 6.8 Union CSS** | `noxforge`, `noxforge-obsidian` (10 modular CSS sheets each) | `/usr/share/plasma/union/styles/` |
| **Color Schemes & Konsole** | `NoxForgeDark`, `NoxForgeObsidian` | `/usr/share/color-schemes/` & `/usr/share/konsole/` |
| **Window Decoration (Aurorae v2)** | Graphite & Obsidian Aurorae v2 (`Shadow=true`, `metadata.json`) | `/usr/share/aurorae/themes/io.github.loofiboss.noxforge{,.obsidian}.desktop/` |
| **Task Switcher (Graphite & Obsidian)** | `io.github.loofiboss.noxforge{,.obsidian}.desktop` | `/usr/share/kwin/tabbox/` |
| **Icon Theme** | `NoxForge` Duotone (430 scalable, 896 optical `16–64px`, 6 accent folders) | `/usr/share/icons/NoxForge/` |
| **Cursor Theme** | `NoxForge-Cursors` (96 5-size 4× AA Xcursors + `cursors_scalable/`) | `/usr/share/icons/NoxForge-Cursors/` |
| **Sound Theme** | `NoxForge` Tactile Forge Audio v2 (27 WAV / 32 OGA events) | `/usr/share/sounds/NoxForge/` |
| **Wallpapers** | Forge (`+images_dark/`), Quiet, Ultrawide, Obsidian, Obsidian Ultrawide (46 PNG24) | `/usr/share/wallpapers/NoxForge*/` |
| **Qt 6 Style Plugin** | `libnoxforge6.so` (event-driven `QFileSystemWatcher`) | `/usr/lib64/qt6/plugins/styles/libnoxforge6.so` |
| **Unified Control Suite** | `noxforge-ctl` CLI & Control Center v6 GUI | `/usr/bin/noxforge-ctl` & desktop launcher |
| **Opacity Configurator** | `noxforge-opacity` (CLI & Qt 6 GUI) | `/usr/bin/noxforge-opacity` |
| **Diagnostic Tool** | `noxforge-doctor` (Schema 14 & `--apply-sync`) | `/usr/bin/noxforge-doctor` |
| **Display Managers** | PLM Wallpaper (`NoxForge-Quiet`) & SDDM Themes | `/usr/share/sddm/themes/NoxForge{,Obsidian}/` |
| **GTK 3 & Libadwaita GTK 4** | `NoxForge`, `NoxForgeObsidian` (differentiated 3.0 & 4.0) | `/usr/share/themes/NoxForge{,Obsidian}/` |
| **Ecosystem v4 (25 Apps)** | Bat, Delta, Fzf, Eza, Wofi, Fastfetch v2, Neovim (140+), VS Code, Zed, Helix, Yazi, Lazygit, Zellij, Tmux, Ghostty, Alacritty, Kitty, Foot, btop, Starship, Obsidian, Rofi, System Monitor, Firefox (`userChrome` + `userContent`), Discord/Vesktop/Equibop | `/usr/share/noxforge/{apps,browsers,editors,terminals,fastfetch}/` |

---

## System Requirements & Target Environment

* **Display Server**: Wayland (native). X11 is not targeted or validated.
* **Desktop Environment**: KDE Plasma 6.8+ & KWin 6.8+.
* **Toolkit**: Qt 6.11+ (Core, Gui, Widgets, Qml, Quick).
* **Reference Distributions**: Fedora 44 & Fedora 45 KDE Spin, Arch Linux (rolling).
* **Accessibility**: Conforms to WCAG AA / AAA contrast guidelines across all semantic color pairs and all 6 curated accents (`>= 4.5:1` minimum enforced on both Graphite and Obsidian).

---

## Wiki Documentation Directory

* **Getting Started**: [Quick Start](Quick-Start) · [Visual Gallery](Gallery-and-Assets)
* **Configuration & Tuning**: [Unified Control Suite & CLI](Control-Center-and-Unified-CLI) · [Opacity & Transparency Configurator](Opacity-and-Transparency-Configurator) · [Ecosystem & Application Parity](Ecosystem-and-Application-Themes)
* **Installation**: [Fedora 44 & 45](Installation-Fedora) · [Arch Linux](Installation-Arch) · [Portable User-Local](Installation-Portable) · [KDE Store](Installation-KDE-Store)
* **Components Deep Dive**: [Component Catalog](Components-and-Architecture) · [Look-and-Feel & Plasma Style](Look-and-Feel-and-Plasma-Style) · [Window Decorations & TabBox](Window-Decorations-and-TabBox) · [Color Schemes & Konsole](Color-Schemes-and-Konsole) · [Icons & Cursors](Icon-and-Cursor-Themes) · [Sound Theme](Sound-Theme) · [Wallpapers & Artwork](Wallpapers-and-Artwork) · [Native Qt 6 Style Plugin](Native-Qt6-Style-Plugin) · [Display Managers (PLM & SDDM)](Display-Managers-PLM-and-SDDM)
* **Design & Engineering**: [Design System & Tokens (Schema 17)](Design-System-and-Tokens) · [NoxForge Doctor Manual (Schema 14)](Diagnostics-and-Doctor-Manual) · [Troubleshooting & FAQ](Troubleshooting-and-FAQ) · [Rollback & Uninstallation](Rollback-and-Uninstallation) · [Building from Source](Building-from-Source)

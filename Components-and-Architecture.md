# Component Catalog & Architecture (NoxForge 22.0.0)

NoxForge is structured as a modular suite of KDE Plasma 6.8+, Qt 6, and Ecosystem v4 components adhering strictly to XDG and KDE directory standards so they operate seamlessly either as a complete system edition or as modular user-local assets.

---

## 1. System Filesystem Roots vs User Roots

| Component Area | System Path (RPM / Arch) | User Path (Portable / Store) |
| :--- | :--- | :--- |
| **Global Theme (Graphite & Obsidian)** | `/usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge{,.obsidian}.desktop/` | `~/.local/share/plasma/look-and-feel/io.github.loofiboss.noxforge{,.obsidian}.desktop/` |
| **Single-Source QML Surfaces (18 targets)** | LockScreen, Splash, Logout, **OSD (`Osd`/`OsdItem`)**, **SystemDialog**, TabBox, SDDM | LockScreen, Splash, Logout, **OSD**, **SystemDialog**, TabBox |
| **Plasma Style (Graphite & Obsidian)** | `/usr/share/plasma/desktoptheme/io.github.loofiboss.noxforge{,.obsidian}.desktop/` | `~/.local/share/plasma/desktoptheme/io.github.loofiboss.noxforge{,.obsidian}.desktop/` |
| **Plasma 6.8.4 Union CSS (16 modules + RTL)** | `/usr/share/union/styles/noxforge{,-obsidian}{,-rtl}/` | `~/.local/share/union/styles/noxforge{,-obsidian}{,-rtl}/` |
| **Color Schemes & Konsole** | `/usr/share/color-schemes/NoxForge{Dark,Obsidian}.colors`, `/usr/share/konsole/` | `~/.local/share/color-schemes/`, `~/.local/share/konsole/` |
| **Aurorae v2 Decorations** | `/usr/share/aurorae/themes/io.github.loofiboss.noxforge{,.obsidian}.desktop/` | `~/.local/share/aurorae/themes/io.github.loofiboss.noxforge{,.obsidian}.desktop/` |
| **KWin TabBox (Graphite & Obsidian)** | `/usr/share/kwin/tabbox/io.github.loofiboss.noxforge{,.obsidian}.desktop/` | `~/.local/share/kwin/tabbox/io.github.loofiboss.noxforge{,.obsidian}.desktop/` |
| **Duotone Icon Theme (430 + 896)** | `/usr/share/icons/NoxForge/` | `~/.local/share/icons/NoxForge/` |
| **Wayland Scalable Cursors (368 artifacts)** | `/usr/share/icons/NoxForge-Cursors/` | `~/.local/share/icons/NoxForge-Cursors/` |
| **Tactile Forge Audio v2 (32 events)** | `/usr/share/sounds/NoxForge/` | `~/.local/share/sounds/NoxForge/` |
| **True PNG24 Wallpapers (46 artifacts)** | `/usr/share/wallpapers/NoxForge{,-Quiet,-Ultrawide,-Obsidian,-Obsidian-Ultrawide}/` | `~/.local/share/wallpapers/NoxForge{,...}/` |
| **Native Qt 6 Style Plugin** | `/usr/lib64/qt6/plugins/styles/libnoxforge6.so` | *(System edition only)* |
| **Display Managers** | PLM Wallpaper (`NoxForge-Quiet`) + optional SDDM (`NoxForge`, `NoxForgeObsidian`) | *(System edition only)* |
| **Unified Live Control CLI** | `/usr/bin/noxforge-ctl` | `~/.local/share/noxforge/bin/noxforge-ctl` |
| **Control Center v7 GUI** | `/usr/share/applications/io.github.loofiboss.noxforge.controlcenter.desktop` | `~/.local/share/noxforge/bin/control_center.py` |
| **Opacity Configurator** | `/usr/bin/noxforge-opacity` | `~/.local/share/noxforge/bin/noxforge-opacity` |
| **Doctor Diagnostic CLI** | `/usr/bin/noxforge-doctor` (**Schema 15**) | `~/.local/share/noxforge/bin/noxforge-doctor` |
| **Differentiated GTK 3.0 & Libadwaita GTK 4.0** | `/usr/share/themes/NoxForge{,Obsidian}/` | `~/.config/gtk-{3.0,4.0}/gtk.css` |
| **KSyntaxHighlighting** | `/usr/share/org.kde.syntax-highlighting/themes/` | `~/.local/share/org.kde.syntax-highlighting/themes/` |
| **Ecosystem v4 Templates (25 Apps)** | `/usr/share/noxforge/{apps,browsers,editors,terminals,tools}/` | `~/.local/share/noxforge/{apps,browsers,editors,terminals,tools}/` |

---

## 2. Component Precedence & Shadowing Rules

KDE discovers resources using standard XDG ordering:
1. **User Data Root**: `$XDG_DATA_HOME` (`~/.local/share/`) has highest precedence.
2. **System Data Roots**: `$XDG_DATA_DIRS` (`/usr/local/share:/usr/share`).

### Shadowing Discovery in `noxforge-doctor` (Schema 15)
When a component exists in both user and system roots:
* The user directory copy becomes **`effectivePath`**; the system copy is listed in **`shadowedPaths`**.
* Doctor Schema 15 classifies the relationship honestly (without blind `metadata_version` fallbacks):
  * **`duplicate-identical`**: Cryptographically identical payloads (info).
  * **`duplicate-customized`**: Valid user opacity/accent overrides written by `noxforge-opacity` or `noxforge-ctl` with matching version metadata — keeps edition status **`ok`**.
  * **`duplicate-conflict`**: Outdated or divergent user copy shadowing a newer system package — remove with `./scripts/uninstall.sh --user`.
  * **`duplicate-unknown`**: Unreadable comparison target.

---

## 3. Edition Capabilities Matrix

| Capability | Store / Modular | Portable User-Local | Complete System (RPM / Arch) |
| :--- | :---: | :---: | :---: |
| **Graphite & Obsidian Global Themes + Plasma Styles** | Yes | Yes | Yes |
| **18 Single-Source QML Surfaces (incl. OSD & SystemDialog)** | Yes | Yes | Yes |
| **Plasma 6.8.4 Union CSS (16 modules + RTL)** | Use the portable or complete-system edition for Union CSS | Yes | Yes |
| **Native KDecoration3 and panel widget backend** | No | No | Yes |
| **Aurorae v2 (Ambient Shadows, Flush Maximized, Accent Rail)** | Yes | Yes | Yes |
| **Color Schemes, Konsole & 6-Accent Schema 18 Matrix** | Yes | Yes | Yes |
| **Duotone Surface Icons (430 + 896) & Wayland Scalable Cursors** | Yes | Yes | Yes |
| **Tactile Forge Audio v2 (32 Events)** | Optional | Yes | Yes |
| **True PNG24 Wallpapers (16:9, 16:10, 21:9, 32:9, `images_dark/`)** | Yes | Yes | Yes |
| **Application Style Engine** | Breeze | Breeze | Native Qt 6 (`libnoxforge6.so`, event-driven `QFileSystemWatcher`) |
| **Live Control CLI (`noxforge-ctl`: presets, wallpaper extractor, hot-reload)** | In-tree script | Yes (User binary) | Yes (`/usr/bin/noxforge-ctl`) |
| **Control Center v7 GUI (Async `CommandWorker`, Native QStyle)** | No | Yes | Yes (Desktop Launcher) |
| **Opacity Configurator (`noxforge-opacity`)** | In-tree CLI | Yes | Yes (`/usr/bin/noxforge-opacity`) |
| **Honest Doctor CLI (Schema 15 & `--apply-sync`)** | No | Yes | Yes (`/usr/bin/noxforge-doctor`) |
| **Display Manager Assets (PLM Quiet + optional SDDM)** | No | No | Yes |
| **Ecosystem v4 (25 Apps + Flatpak Overrides)** | Yes | Yes | Yes |
| **Privileges Required** | None | None | Root / Sudo (DNF / pacman) |

---

## 4. Packaging Principles & Safety

1. **Zero Symlinks**: Every asset is shipped as a concrete physical file (including all 368 cursor artifacts and 1,534 icon files) to avoid Flatpak and packaging breakage.
2. **Pure Read-Only Diagnostics**: `noxforge-doctor` never writes files or elevates privileges unless `--apply-sync` is explicitly invoked.
3. **Zero System Mutation**: `noxforge-ctl` and `noxforge-opacity` write exclusively inside `$XDG_DATA_HOME` and `$XDG_CONFIG_HOME`, keeping `rpm -V noxforge` and `pacman -Qk noxforge` 100% clean.
4. **No Unprompted Session Disruption**: Installing or removing NoxForge never restarts Plasma/KWin, switches display managers, or overwrites user layouts.

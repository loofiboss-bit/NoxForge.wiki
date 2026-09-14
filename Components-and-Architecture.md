# Component Catalog & Architecture

NoxForge is structured as a modular suite of KDE Plasma 6 and Qt 6 components. Each component strictly adheres to standard XDG and KDE directory specifications, allowing them to function together as a unified global theme or operate independently.

---

## 1. System Filesystem Roots vs User Roots

Depending on whether you install via the system package manager (RPM / Arch) or the user-local portable script, components reside in specific directory trees:

| Component Area | System Path (RPM / Arch) | User Path (Portable / Store) |
| :--- | :--- | :--- |
| **Global Theme** | `/usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge.desktop/` | `~/.local/share/plasma/look-and-feel/io.github.loofiboss.noxforge.desktop/` |
| **Plasma Style** | `/usr/share/plasma/desktoptheme/io.github.loofiboss.noxforge.desktop/` | `~/.local/share/plasma/desktoptheme/io.github.loofiboss.noxforge.desktop/` |
| **Color Schemes** | `/usr/share/color-schemes/NoxForgeDark.colors`<br>`/usr/share/color-schemes/NoxForgeObsidian.colors` | `~/.local/share/color-schemes/NoxForgeDark.colors`<br>`~/.local/share/color-schemes/NoxForgeObsidian.colors` |
| **Konsole Profiles** | `/usr/share/konsole/NoxForge.colorscheme`<br>`/usr/share/konsole/NoxForgeObsidian.colorscheme` | `~/.local/share/konsole/NoxForge.colorscheme`<br>`~/.local/share/konsole/NoxForgeObsidian.colorscheme` |
| **Aurorae Decoration**| `/usr/share/aurorae/themes/io.github.loofiboss.noxforge.desktop/` | `~/.local/share/aurorae/themes/io.github.loofiboss.noxforge.desktop/` |
| **KWin TabBox** | `/usr/share/kwin/tabbox/io.github.loofiboss.noxforge.desktop/` | `~/.local/share/kwin/tabbox/io.github.loofiboss.noxforge.desktop/` |
| **Icon Theme** | `/usr/share/icons/NoxForge/` | `~/.local/share/icons/NoxForge/` |
| **Cursor Theme** | `/usr/share/icons/NoxForge-Cursors/` | `~/.local/share/icons/NoxForge-Cursors/` |
| **Sound Theme** | `/usr/share/sounds/NoxForge/` | `~/.local/share/sounds/NoxForge/` |
| **Wallpapers** | `/usr/share/wallpapers/NoxForge{,-Quiet,-Ultrawide}/` | `~/.local/share/wallpapers/NoxForge{,-Quiet,-Ultrawide}/` |
| **Qt 6 Style Plugin**| `/usr/lib64/qt6/plugins/styles/libnoxforge6.so` | *(Not applicable; system only)* |
| **PLM Wallpaper** | `/usr/share/wallpapers/NoxForge-Quiet/` | *(Not applicable; system only)* |
| **SDDM Theme** | `/usr/share/sddm/themes/NoxForge/` | *(Not applicable; system only)* |
| **Doctor Diagnostic**| `/usr/bin/noxforge-doctor` | `~/.local/share/noxforge/bin/noxforge-doctor` |

---

## 2. Component Precedence & Shadowing Rules

KDE discovers resources according to standard XDG data directory ordering:
1. **User Data Root**: `$XDG_DATA_HOME` (default: `~/.local/share/`) has highest priority.
2. **System Data Roots**: Ordered entries in `$XDG_DATA_DIRS` (default: `/usr/local/share:/usr/share`).

### Shadowing Discovery in noxforge-doctor
If a component exists in both the user's home directory and the system root:
* The user directory copy becomes the **`effectivePath`**.
* The system copy is recorded in **`shadowedPaths`**.
* The doctor computes cryptographic hashes of both copies:
  * If identical: reports `duplicate-identical` (benign warning).
  * If different: reports `duplicate-conflict` (action recommended to prevent version skew).

---

## 3. Edition Capabilities Matrix

| Capability | Store / Modular | Portable User-Local | Complete System (RPM / Arch) |
| :--- | :---: | :---: | :---: |
| **Plasma Style & Look-and-Feel** | Yes | Yes | Yes |
| **Color Schemes & Konsole** | Yes | Yes | Yes |
| **Icons & Animated Cursors** | Yes | Yes | Yes |
| **Normalized Soundscape** | Optional | Yes | Yes |
| **Wallpapers (16:9 & Ultrawide)** | Yes | Yes | Yes |
| **Application Style Engine** | Breeze | Breeze | Native Qt 6 (`libnoxforge6.so`) |
| **Diagnostic Doctor CLI** | No | Yes (User binary) | Yes (System `/usr/bin`) |
| **Display Manager Assets** | No | No | Yes (PLM Wallpaper + SDDM Theme) |
| **Privileges Required** | None | None | Root / Sudo (for DNF/pacman) |

---

## 4. Packaging Principles & Safety

NoxForge enforces three strict engineering rules across all packages:

1. **Zero Symlinks**: All packages reject filesystem symlinks. Every asset is committed as a concrete physical file to ensure maximum compatibility and avoid sandbox breakage.
2. **Pure Read-Only Diagnostics**: The diagnostic doctor inspects running sessions, config files, and library directories in read-only mode. It never mutates configuration or executes privilege escalation.
3. **No Unprompted Session Disruption**: Installing or removing NoxForge will never kill active applications, restart KWin/Plasma, or alter user configuration files.

# Component Catalog & Architecture

NoxForge is structured as a modular suite of KDE Plasma 6, Qt 6, and ecosystem components. Each component strictly adheres to standard XDG and KDE directory specifications, allowing them to function together as a unified desktop environment or operate independently.

---

## 1. System Filesystem Roots vs User Roots

Depending on whether you install via the system package manager (RPM / Arch) or the user-local portable script, components reside in specific directory trees:

| Component Area | System Path (RPM / Arch) | User Path (Portable / Store) |
| :--- | :--- | :--- |
| **Global Theme (Graphite)** | `/usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge.desktop/` | `~/.local/share/plasma/look-and-feel/io.github.loofiboss.noxforge.desktop/` |
| **Global Theme (Obsidian)** | `/usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge.obsidian.desktop/` | `~/.local/share/plasma/look-and-feel/io.github.loofiboss.noxforge.obsidian.desktop/` |
| **Plasma Style (Graphite)** | `/usr/share/plasma/desktoptheme/io.github.loofiboss.noxforge.desktop/` | `~/.local/share/plasma/desktoptheme/io.github.loofiboss.noxforge.desktop/` |
| **Plasma Style (Obsidian)** | `/usr/share/plasma/desktoptheme/io.github.loofiboss.noxforge.obsidian.desktop/` | `~/.local/share/plasma/desktoptheme/io.github.loofiboss.noxforge.obsidian.desktop/` |
| **Color Schemes** | `/usr/share/color-schemes/NoxForge{Dark,Obsidian}.colors` | `~/.local/share/color-schemes/NoxForge{Dark,Obsidian}.colors` |
| **Konsole Profiles** | `/usr/share/konsole/NoxForge{,Obsidian}.colorscheme` | `~/.local/share/konsole/NoxForge{,Obsidian}.colorscheme` |
| **Aurorae Decoration**| `/usr/share/aurorae/themes/io.github.loofiboss.noxforge{,.obsidian}.desktop/` | `~/.local/share/aurorae/themes/io.github.loofiboss.noxforge{,.obsidian}.desktop/` |
| **KWin TabBox** | `/usr/share/kwin/tabbox/io.github.loofiboss.noxforge.desktop/` | `~/.local/share/kwin/tabbox/io.github.loofiboss.noxforge.desktop/` |
| **Icon Theme** | `/usr/share/icons/NoxForge/` | `~/.local/share/icons/NoxForge/` |
| **Cursor Theme** | `/usr/share/icons/NoxForge-Cursors/` | `~/.local/share/icons/NoxForge-Cursors/` |
| **Sound Theme** | `/usr/share/sounds/NoxForge/` | `~/.local/share/sounds/NoxForge/` |
| **Wallpapers** | `/usr/share/wallpapers/NoxForge{,-Quiet,-Ultrawide,-Obsidian,-Obsidian-Ultrawide}/` | `~/.local/share/wallpapers/NoxForge{,...}/` |
| **Qt 6 Style Plugin**| `/usr/lib64/qt6/plugins/styles/libnoxforge6.so` | *(Not applicable; system only)* |
| **Display Managers** | PLM Wallpaper asset & SDDM Themes (`NoxForge`, `NoxForgeObsidian`) | *(Not applicable; system only)* |
| **Opacity Configurator**| `/usr/bin/noxforge-opacity` | `~/.local/share/noxforge/bin/noxforge-opacity` |
| **Doctor Diagnostic**| `/usr/bin/noxforge-doctor` | `~/.local/share/noxforge/bin/noxforge-doctor` |
| **GTK Themes** | `/usr/share/themes/NoxForge{,Obsidian}/` | `~/.local/share/themes/` |
| **KSyntaxHighlighting** | `/usr/share/org.kde.syntax-highlighting/themes/` | `~/.local/share/org.kde.syntax-highlighting/themes/` |
| **Editors & Terminals**| `/usr/share/noxforge/{editors,terminals}/` | `~/.local/share/noxforge/{editors,terminals}/` |

---

## 2. Component Precedence & Shadowing Rules

KDE discovers resources according to standard XDG data directory ordering:
1. **User Data Root**: `$XDG_DATA_HOME` (default: `~/.local/share/`) has highest priority.
2. **System Data Roots**: Ordered entries in `$XDG_DATA_DIRS` (default: `/usr/local/share:/usr/share`).

### Shadowing Discovery in noxforge-doctor (Schema 6)
If a component exists in both the user's home directory and the system root:
* The user directory copy becomes the **`effectivePath`**.
* The system copy is recorded in **`shadowedPaths`**.
* The doctor evaluates the relationship between both copies:
  * **`duplicate-identical`**: Cryptographically identical payloads (benign notice).
  * **`duplicate-customized`**: Valid user modifications (e.g. customized SVG opacity written by `noxforge-opacity` with matching version metadata); classified as **info** and maintains an overall **`ok`** edition status.
  * **`duplicate-conflict`**: Unmatched payload differences indicating conflicting versions or corrupted assets; action recommended.
  * **`duplicate-unknown`**: Inaccessible or unreadable comparison.

---

## 3. Edition Capabilities Matrix

| Capability | Store / Modular | Portable User-Local | Complete System (RPM / Arch) |
| :--- | :---: | :---: | :---: |
| **Graphite Global Theme & Plasma Style** | Yes | Yes | Yes |
| **Obsidian OLED Global Theme & Plasma Style** | Yes | Yes | Yes |
| **Color Schemes & Konsole Profiles** | Yes | Yes | Yes |
| **Icons & Animated Cursors** | Yes | Yes | Yes |
| **Normalized Soundscape** | Optional | Yes | Yes |
| **Wallpapers (5 Selectable Ratios & Themes)**| Yes | Yes | Yes |
| **Application Style Engine** | Breeze | Breeze | Native Runtime-Adaptive Qt 6 (`libnoxforge6.so`) |
| **Opacity Configurator (`noxforge-opacity`)**| In-tree CLI | Yes (User binary & GUI) | Yes (System `/usr/bin` + Desktop Launcher) |
| **Diagnostic Doctor CLI** | No | Yes (User binary) | Yes (System `/usr/bin`) |
| **Display Manager Assets** | No | No | Yes (PLM Wallpaper + 2 SDDM Themes) |
| **GTK & Editor Syntaxes** | Yes | Yes | Yes |
| **Privileges Required** | None | None | Root / Sudo (for DNF/pacman) |

---

## 4. Packaging Principles & Safety

NoxForge enforces strict engineering rules across all packages:

1. **Zero Symlinks**: All packages reject filesystem symlinks. Every asset is committed as a concrete physical file to ensure maximum compatibility and avoid Flatpak sandbox breakage.
2. **Pure Read-Only Diagnostics**: The diagnostic doctor inspects running sessions, config files, and library directories in read-only mode. It never mutates configuration or executes privilege escalation.
3. **Safe Local Customization**: Tools that customize appearance (`noxforge-opacity`) operate purely in `$XDG_DATA_HOME`, preserving package manager verification (`rpm -V`).
4. **No Unprompted Session Disruption**: Installing or removing NoxForge will never kill active applications, restart KWin/Plasma, or alter user configuration files.

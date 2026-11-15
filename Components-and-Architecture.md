# Component Catalog & Architecture (NoxForge 20.0.0)

NoxForge is structured as a modular suite of KDE Plasma 6, Qt 6, and ecosystem components. Each component strictly adheres to standard XDG and KDE directory specifications, allowing them to function together as a unified desktop environment or operate independently.

---

## 1. System Filesystem Roots vs User Roots

Depending on whether you install via the system package manager (RPM / Arch) or the user-local portable script, components reside in specific directory trees:

| Component Area | System Path (RPM / Arch) | User Path (Portable / Store) |
| :--- | :--- | :--- |
| **Global Theme (Graphite)** | `/usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge.desktop/` | `~/.local/share/plasma/look-and-feel/io.github.loofiboss.noxforge.desktop/` |
| **Global Theme (Obsidian)** | `/usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge.obsidian.desktop/` | `~/.local/share/plasma/look-and-feel/io.github.loofiboss.noxforge.obsidian.desktop/` |
| **Lock Screen (Graphite & Obsidian)** | `look-and-feel/.../contents/lockscreen/LockScreen.qml` | `look-and-feel/.../contents/lockscreen/LockScreen.qml` |
| **Plasma Style (Graphite)** | `/usr/share/plasma/desktoptheme/io.github.loofiboss.noxforge.desktop/` | `~/.local/share/plasma/desktoptheme/io.github.loofiboss.noxforge.desktop/` |
| **Plasma Style (Obsidian)** | `/usr/share/plasma/desktoptheme/io.github.loofiboss.noxforge.obsidian.desktop/` | `~/.local/share/plasma/desktoptheme/io.github.loofiboss.noxforge.obsidian.desktop/` |
| **Color Schemes** | `/usr/share/color-schemes/NoxForge{Dark,Obsidian}.colors` | `~/.local/share/color-schemes/NoxForge{Dark,Obsidian}.colors` |
| **Konsole Profiles** | `/usr/share/konsole/NoxForge{,Obsidian}.colorscheme` | `~/.local/share/konsole/NoxForge{,Obsidian}.colorscheme` |
| **Aurorae Decoration**| `/usr/share/aurorae/themes/io.github.loofiboss.noxforge{,.obsidian}.desktop/` | `~/.local/share/aurorae/themes/io.github.loofiboss.noxforge{,.obsidian}.desktop/` |
| **KWin TabBox (Graphite)** | `/usr/share/kwin/tabbox/io.github.loofiboss.noxforge.desktop/` | `~/.local/share/kwin/tabbox/io.github.loofiboss.noxforge.desktop/` |
| **KWin TabBox (Obsidian)** | `/usr/share/kwin/tabbox/io.github.loofiboss.noxforge.obsidian.desktop/` | `~/.local/share/kwin/tabbox/io.github.loofiboss.noxforge.obsidian.desktop/` |
| **Icon Theme** | `/usr/share/icons/NoxForge/` | `~/.local/share/icons/NoxForge/` |
| **Cursor Theme** | `/usr/share/icons/NoxForge-Cursors/` | `~/.local/share/icons/NoxForge-Cursors/` |
| **Sound Theme** | `/usr/share/sounds/NoxForge/` | `~/.local/share/sounds/NoxForge/` |
| **Wallpapers** | `/usr/share/wallpapers/NoxForge{,-Quiet,-Ultrawide,-Obsidian,-Obsidian-Ultrawide}/` | `~/.local/share/wallpapers/NoxForge{,...}/` |
| **Qt 6 Style Plugin**| `/usr/lib64/qt6/plugins/styles/libnoxforge6.so` | *(Not applicable; system only)* |
| **Display Managers** | PLM Wallpaper asset & SDDM Themes (`NoxForge`, `NoxForgeObsidian`) | *(Not applicable; system only)* |
| **Unified Control CLI** | `/usr/bin/noxforge-ctl` | `~/.local/share/noxforge/bin/noxforge-ctl` |
| **Control Center GUI** | `/usr/share/applications/io.github.loofiboss.noxforge.controlcenter.desktop` | `~/.local/share/noxforge/bin/noxforge-controlcenter` |
| **Opacity Configurator**| `/usr/bin/noxforge-opacity` | `~/.local/share/noxforge/bin/noxforge-opacity` |
| **Doctor Diagnostic**| `/usr/bin/noxforge-doctor` (Schema 13) | `~/.local/share/noxforge/bin/noxforge-doctor` |
| **GTK Themes & Dynamic Overrides** | `/usr/share/themes/NoxForge{,Obsidian}/` | `~/.config/gtk-{3.0,4.0}/gtk.css` |
| **KSyntaxHighlighting** | `/usr/share/org.kde.syntax-highlighting/themes/` | `~/.local/share/org.kde.syntax-highlighting/themes/` |
| **Browsers (Firefox)** | `/usr/share/noxforge/browsers/firefox/` | `~/.local/share/noxforge/browsers/firefox/` |
| **Editors (Zed, VSCode, Nvim, Helix)** | `/usr/share/noxforge/editors/{zed,vscode,neovim,helix}/` | `~/.local/share/noxforge/editors/...` |
| **Terminals (btop, Starship, Shells)** | `/usr/share/noxforge/terminals/{btop,starship,...}/` | `~/.local/share/noxforge/terminals/...` |
| **Desktop Apps (Discord)** | `/usr/share/noxforge/apps/discord/` | `~/.local/share/noxforge/apps/discord/` |

---

## 2. Component Precedence & Shadowing Rules

KDE discovers resources according to standard XDG data directory ordering:
1. **User Data Root**: `$XDG_DATA_HOME` (default: `~/.local/share/`) has highest priority.
2. **System Data Roots**: Ordered entries in `$XDG_DATA_DIRS` (default: `/usr/local/share:/usr/share`).

### Shadowing Discovery in noxforge-doctor (Schema 13)
If a component exists in both the user's home directory and the system root:
* The user directory copy becomes the **`effectivePath`**.
* The system copy is recorded in **`shadowedPaths`**.
* The doctor evaluates the relationship between both copies:
  * **`duplicate-identical`**: Cryptographically identical payloads (benign notice).
  * **`duplicate-customized`**: Valid user modifications (e.g. customized SVG opacity written by `noxforge-opacity` or Control Center with matching version metadata); classified as **info** and maintains an overall **`ok`** edition status. Doctor Schema 13 automatically prunes hollow directories.
  * **`duplicate-conflict`**: Unmatched payload differences indicating conflicting versions or corrupted assets; action recommended.
  * **`duplicate-unknown`**: Inaccessible or unreadable comparison.

---

## 3. Edition Capabilities Matrix

| Capability | Store / Modular | Portable User-Local | Complete System (RPM / Arch) |
| :--- | :---: | :---: | :---: |
| **Graphite Global Theme & Plasma Style** | Yes | Yes | Yes |
| **Obsidian OLED Global Theme & Plasma Style** | Yes | Yes | Yes |
| **Single-Source QML Engine (Schema 2)** | Yes | Yes | Yes |
| **Wayland Native Lock Screen (Graphite & Obsidian)** | Yes | Yes | Yes |
| **KWin TabBox Parity (Graphite & Obsidian)** | Yes | Yes | Yes |
| **Color Schemes & Konsole Profiles** | Yes | Yes | Yes |
| **Tokens Schema 16 Accent Matrix & Custom Hex** | Yes | Yes | Yes |
| **FreeDesktop Adaptive SVG Icons & Cursors** | Yes | Yes | Yes |
| **Normalized Soundscape** | Optional | Yes | Yes |
| **Wallpapers (5 Selectable Ratios & Themes)**| Yes | Yes | Yes |
| **Application Style Engine** | Breeze | Breeze | Dynamic Qt 6 (`libnoxforge6.so`) with Accent Harmonization & QMenu Engine |
| **Unified Control CLI (`noxforge-ctl`)** | In-tree script | Yes (User binary) | Yes (System `/usr/bin/noxforge-ctl`) |
| **5-Tab Control Center GUI** | No | Yes (bundled script/launcher) | Yes (Application Launcher & Desktop file) |
| **Opacity Configurator (`noxforge-opacity`)**| In-tree CLI | Yes (User binary & GUI) | Yes (System `/usr/bin` + Desktop Launcher) |
| **Diagnostic Doctor CLI (Schema 13 & `--apply-sync`)** | No | Yes (User binary) | Yes (System `/usr/bin`) |
| **Display Manager Assets** | No | No | Yes (PLM Wallpaper + 2 SDDM Themes) |
| **Ecosystem CLI (`noxforge-ctl ecosystem apply`)** | Yes | Yes | Yes |
| **Ecosystem Bundle (Firefox, Zed, btop, Starship, Discord)** | Yes | Yes | Yes |
| **Privileges Required** | None | None | Root / Sudo (for DNF/pacman) |

---

## 4. Packaging Principles & Safety

NoxForge enforces strict engineering rules across all packages:

1. **Zero Symlinks**: All packages reject filesystem symlinks. Every asset is committed as a concrete physical file to ensure maximum compatibility and avoid Flatpak sandbox breakage.
2. **Pure Read-Only Diagnostics**: The diagnostic doctor inspects running sessions, config files, and library directories in read-only mode. It never mutates configuration or executes privilege escalation.
3. **Safe Local Customization**: Tools that customize appearance (`noxforge-ctl`, `noxforge-opacity`) operate purely in `$XDG_DATA_HOME` and `$XDG_CONFIG_HOME`, preserving package manager verification (`rpm -V`).
4. **No Unprompted Session Disruption**: Installing or removing NoxForge will never kill active applications, restart KWin/Plasma, or alter user configuration files.

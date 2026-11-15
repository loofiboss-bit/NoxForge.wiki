# Portable User-Local Installation (NoxForge 20.0.0)

The **Portable Edition** allows you to install NoxForge completely within your user directory (`$HOME/.local/share/`) without requiring root permissions, `sudo`, or package managers.

It is ideal for users testing NoxForge on non-RPM/Arch distributions (e.g. openSUSE, Debian, generic Wayland setups) or users who prefer strict isolation from system directories.

---

## 1. Architectural Boundaries

To ensure complete reversibility and stability without root:
* **Widget Engine**: Uses KDE's standard **Breeze** application controls. The native C++ Qt plugin (`libnoxforge6.so`) is omitted because third-party Qt style plugins must reside in system library directories to avoid security vulnerabilities.
* **No Login Manager Writes**: Display managers (PLM, SDDM) run as root and are not modified by the portable user installer.
* **Component Ownership Manifest**: The installer records every file placed on the filesystem into a manifest at `$XDG_DATA_HOME/noxforge/manifest.json`. The uninstaller references this manifest to ensure only project-owned files are deleted.
* **No Settings Mutation**: The installer places files in standard XDG search paths but **never changes active KDE configuration** automatically.
* **Full Developer Ecosystem Parity**: Includes third-party developer tool themes (Yazi, Lazygit, Zellij, Tmux, Zed, VS Code, Neovim, Helix, btop, Starship, Fastfetch, Discord, Firefox), `noxforge-ctl`, Kinetic Icon Studio, and the 5-tab Control Center v5 GUI (`control_center.py`).

---

## 2. Installation Steps

### Step 1: Download & Extract
Download the portable archive (`noxforge-20.0.0-portable.tar.xz`) from the [GitHub Releases](https://github.com/loofiboss-bit/NoxForge/releases) page:

```bash
# Extract the portable bundle
tar -xJf noxforge-20.0.0-portable.tar.xz
cd noxforge
```

### Step 2: Perform a Dry-Run
Before writing any files to disk, run the installer in dry-run mode to inspect the destination paths:

```bash
./scripts/install.sh --user --dry-run
```

The script will list the exact target directories inside `~/.local/share/` and verify that prerequisites are satisfied.

### Step 3: Install
```bash
./scripts/install.sh --user
```

This installs:
* Look-and-Feel packages (Standard & Obsidian with native single-source Lock Screens) to `~/.local/share/plasma/look-and-feel/`
* Plasma Styles (Standard & Obsidian) to `~/.local/share/plasma/desktoptheme/`
* Color schemes (`NoxForgeDark`, `NoxForgeObsidian`) to `~/.local/share/color-schemes/`
* Aurorae window decorations to `~/.local/share/aurorae/themes/`
* KWin TabBox switchers (Standard & Obsidian) to `~/.local/share/kwin/tabbox/`
* Icons (404 scalable, 684 optical variants, 16-frame animations) and Cursors to `~/.local/share/icons/`
* Sound theme to `~/.local/share/sounds/`
* Wallpapers (Forge, Quiet, Ultrawide, Obsidian, Obsidian Ultrawide) to `~/.local/share/wallpapers/`
* Developer ecosystem templates (terminals, editors, browsers, apps, fastfetch) to `~/.local/share/noxforge/`
* Portable tools (`noxforge-ctl`, `noxforge-doctor`, `noxforge-opacity`, `control_center.py`) to `~/.local/share/noxforge/bin/`

---

## 3. Running the Portable Diagnostic Tool

Verify that KDE can see all newly installed user-local components:

```bash
"${XDG_DATA_HOME:-$HOME/.local/share}/noxforge/bin/noxforge-doctor"
```

In portable mode, the doctor reports:
```text
NoxForge doctor: ok
Edition: portable (ok)
```
The doctor intentionally marks native Qt style and login manager integrations as `not-applicable` for the portable edition, recognizing the installation as fully complete and healthy within its design boundaries.

---

## 4. Activating Desktop Profiles

You can activate your profile using the portable `noxforge-ctl` binary:

```bash
# Switch to Obsidian OLED
"${XDG_DATA_HOME:-$HOME/.local/share}/noxforge/bin/noxforge-ctl" switch obsidian

# Select Forge Lime accent
"${XDG_DATA_HOME:-$HOME/.local/share}/noxforge/bin/noxforge-ctl" accent lime
```

Or open **System Settings** and activate components manually:
* **Global Theme** → **NoxForge** or **NoxForge Obsidian**
* **Application Style** → **Breeze**
* **Plasma Style** → **NoxForge** or **NoxForge Obsidian**
* **Colors** → **NoxForge Dark** or **NoxForge Obsidian**
* **Window Decorations** → **NoxForge** or **NoxForge Obsidian**
* **Task Switcher** → **NoxForge** or **NoxForge Obsidian**
* **Screen Locking** → **NoxForge** or **NoxForge Obsidian**
* **Icons** → **NoxForge**
* **Cursors** → **NoxForge-Cursors**
* **Wallpaper** → Choose your preferred NoxForge wallpaper

---

## 5. Adjusting Transparency

The portable bundle includes `noxforge-ctl` and `noxforge-opacity`:

```bash
# Apply frosted glass preset:
"${XDG_DATA_HOME:-$HOME/.local/share}/noxforge/bin/noxforge-ctl" opacity --preset frost
```

---

## 6. Clean & Precise Uninstallation

To completely remove all installed portable files without leaving orphaned directories:

```bash
# Preview files to be deleted
./scripts/uninstall.sh --user --dry-run

# Perform deletion
./scripts/uninstall.sh --user
```

The uninstaller parses the recorded manifest and removes strictly the files that were copied during installation, leaving all other user themes and settings completely intact.

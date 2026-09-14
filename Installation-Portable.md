# Portable User-Local Installation (NoxForge 12.0.0)

The **Portable Edition** allows you to install NoxForge completely within your user directory (`$HOME/.local/share/`) without requiring root permissions, `sudo`, or package managers.

It is ideal for users testing NoxForge on non-RPM/Arch distributions (e.g. openSUSE, Debian, generic Wayland setups) or users who prefer strict isolation from system directories.

---

## 1. Architectural Boundaries

To ensure complete reversibility and stability without root:
* **Widget Engine**: Uses KDE's standard **Breeze** application controls. The native C++ Qt plugin (`libnoxforge6.so`) is omitted because third-party Qt style plugins must reside in system library directories to avoid security vulnerabilities.
* **No Login Manager Writes**: Display managers (PLM, SDDM) run as root and are not modified by the portable user installer.
* **Component Ownership Manifest**: The installer records every file placed on the filesystem into a manifest at `$XDG_DATA_HOME/noxforge/manifest.json`. The uninstaller references this manifest to ensure only project-owned files are deleted.
* **No Settings Mutation**: The installer places files in standard XDG search paths but **never changes active KDE configuration** automatically.

---

## 2. Installation Steps

### Step 1: Download & Extract
Download the portable archive (`noxforge-*-portable.tar.xz`) from the [GitHub Releases](https://github.com/loofiboss-bit/NoxForge/releases) page:

```bash
# Extract the portable bundle
tar -xJf noxforge-12.0.0-portable.tar.xz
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
* Look-and-Feel package to `~/.local/share/plasma/look-and-feel/`
* Plasma Style to `~/.local/share/plasma/desktoptheme/`
* Color scheme to `~/.local/share/color-schemes/`
* Aurorae window decoration to `~/.local/share/aurorae/themes/`
* KWin TabBox switcher to `~/.local/share/kwin/tabbox/`
* Icons and Cursors to `~/.local/share/icons/`
* Sound theme to `~/.local/share/sounds/`
* Wallpapers to `~/.local/share/wallpapers/`
* Portable doctor tool to `~/.local/share/noxforge/bin/noxforge-doctor`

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

## 4. Activating in System Settings

Open **System Settings** and activate:
1. **Global Theme** → **NoxForge**
2. **Application Style** → **Breeze**
3. **Plasma Style** → **NoxForge**
4. **Colors** → **NoxForge Dark**
5. **Window Decorations** → **NoxForge**
6. **Icons** → **NoxForge**
7. **Cursors** → **NoxForge-Cursors**
8. **Wallpaper** → **NoxForge Forge** or **NoxForge Quiet**

---

## 5. Clean & Precise Uninstallation

To completely remove all installed portable files without leaving orphaned directories:

```bash
# Preview files to be deleted
./scripts/uninstall.sh --user --dry-run

# Perform deletion
./scripts/uninstall.sh --user
```

The uninstaller parses the recorded manifest and removes strictly the files that were copied during installation, leaving all other user themes and settings completely intact.

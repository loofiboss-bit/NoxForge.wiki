# Portable User-Local Installation (NoxForge 22.0.0)

The **Portable Edition** installs NoxForge completely inside your user directory (`$HOME/.local/share/`) with zero root permissions, `sudo`, or system package changes.

The release targets KDE Plasma 6.8+ on Wayland. The portable edition installs user-local components and uses Breeze application controls and Aurorae v2 window decorations.

---

## 1. Architectural Boundaries

Installation uses these user-local paths and components.

* **Widget Engine**: Uses KDE's standard **Breeze** application controls. The native C++ Qt 6 plugin (`libnoxforge6.so`) is omitted because system Qt style plugins live in root library paths.
* **No Login Manager Writes**: Display managers (PLM, SDDM) run as root and are never touched by the user-local installer.
* **Component Ownership Manifest**: Records every installed file into `${XDG_DATA_HOME:-$HOME/.local/share}/noxforge/.owned-files` so `./scripts/uninstall.sh --user` deletes strictly NoxForge-owned files.
* **No Settings Mutation**: Places files in XDG search paths and **never changes active KDE settings** automatically.
* **Full Tooling & Ecosystem v4**: Bundles `noxforge-ctl` (Live Control Core, 6 accents, Wallpaper Extractor, Named Presets, Fastfetch Kinetic Studio v2), **Control Center v7** (`control_center.py`), `noxforge-opacity`, `noxforge-doctor` (Schema 15), and all **25 Ecosystem v4** app templates.

---

## 2. Installation Steps

### Step 1: Download, Verify & Extract
Download `noxforge-22.0.0-portable.tar.xz` and `SHA256SUMS` from the [v22.0.0 GitHub Release](https://github.com/loofiboss-bit/NoxForge/releases/tag/v22.0.0):

```bash
# Verify SHA-256 digest
sha256sum -c --ignore-missing SHA256SUMS

# Extract the portable bundle
tar -xJf noxforge-22.0.0-portable.tar.xz
cd noxforge
```

### Step 2: Perform a Dry-Run
Inspect exact destination paths before writing any files:
```bash
./scripts/install.sh --user --dry-run
```

### Step 3: Install
```bash
./scripts/install.sh --user
```

This installs into `~/.local/share/`:
* Look-and-Feel packages (Graphite & Obsidian with generated Lock Screen, OSD and SystemDialog variants)
* Plasma Styles (Graphite & Obsidian, 43 widget families, overhauled `.svgz` sheets) + 16-module Plasma 6.8 Union CSS
* Color schemes (`NoxForgeDark`, `NoxForgeObsidian`) & Konsole profiles
* Aurorae v2 window decorations & dual KWin TabBox switchers
* Duotone Surface icons (`430` scalable + `896` optical `16–64px` + 16-frame spinners) & Wayland scalable cursors (`368` artifacts)
* Tactile Forge Audio v2 (`32` sound events)
* True PNG24 wallpapers (`46` artifacts across `16:9`, `16:10`, `21:9`, `32:9`, and `images_dark/`)
* Ecosystem v4 templates (`25` apps) & GTK 3/4 themes
* Portable CLI/GUI binaries (`noxforge-ctl`, `noxforge-doctor`, `noxforge-opacity`, `control_center.py`) in `~/.local/share/noxforge/bin/`

---

## 3. Verifying with Portable Doctor (Schema 15)

```bash
"${XDG_DATA_HOME:-$HOME/.local/share}/noxforge/bin/noxforge-doctor"
```

Expected output:
```text
NoxForge doctor: ok
Edition: portable (ok)
```
In portable mode, the native Qt 6 style plugin and system display manager integrations are intentionally marked `not-applicable`, keeping the edition healthy within its rootless boundary.

---

## 4. Activating Desktop Profiles & Tuning

Use the portable `noxforge-ctl` binary:

```bash
NOXCTL="${XDG_DATA_HOME:-$HOME/.local/share}/noxforge/bin/noxforge-ctl"

# Switch to Obsidian OLED (or graphite) with live hot-reload
"$NOXCTL" switch obsidian

# Select an accent (6 curated accents, custom hex, or --from-wallpaper)
"$NOXCTL" accent lime
"$NOXCTL" accent --from-wallpaper --sync-wallpaper

# Apply frosted glass transparency
"$NOXCTL" opacity --preset frost

# Deploy Ecosystem v4 themes (25 apps) & Flatpak overrides
"$NOXCTL" ecosystem apply all
"$NOXCTL" flatpak --enable

# Launch Control Center v7 GUI
"$NOXCTL" gui
```

Or configure surfaces manually in **System Settings** (keeping **Application Style** on **Breeze**).

---

## 5. Clean & Exact Uninstallation

```bash
# Preview exact files to remove
./scripts/uninstall.sh --user --dry-run

# Execute clean manifest-backed removal
./scripts/uninstall.sh --user
```
The uninstaller removes strictly the files recorded in `${XDG_DATA_HOME:-$HOME/.local/share}/noxforge/.owned-files`, leaving all other user themes and settings untouched.

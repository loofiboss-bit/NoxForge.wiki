# Quick Start Guide for NoxForge 13.0.2

This guide gets you up and running with NoxForge on your system within minutes. Choose the workflow matching your platform and requirements.

---

## 1. Fedora 44 KDE (Complete System Edition)

The complete edition installs all shell components, wallpapers, sound assets, the runtime-adaptive native Qt 6 application style (`libnoxforge6.so`), the `noxforge-opacity` configurator, and the system diagnostic CLI tool.

### Step 1: Enable the COPR Repository & Install
```bash
# Enable the official repository
sudo dnf copr enable loofitheboss/noxforge

# Install package with refreshed repository metadata
sudo dnf install --refresh noxforge
```

### Step 2: Verify Package Integrity & Health
NoxForge packages never run modifying scriptlets during installation. Verify the RPM payload and run the read-only doctor:
```bash
# Verify RPM files match package checksums (zero output indicates 100% integrity)
rpm -V noxforge

# Check component discovery and health
noxforge-doctor
```

Expected output:
```text
NoxForge doctor: ok
Edition: complete-system (ok)
Login surface: plasmalogin (active, available)
```

---

## 2. Arch Linux (PKGBUILD)

The Arch Linux journey compiles the native style and packages all assets using standard `makepkg`.

### Step 1: Download & Build
```bash
# Clone the repository
git clone https://github.com/loofiboss-bit/NoxForge.git
cd NoxForge/packaging/arch

# Build the package in a clean build environment
makepkg --cleanbuild -s

# Install the generated package
sudo pacman -U noxforge-*.pkg.tar.zst
```

### Step 2: Verify Health
```bash
noxforge-doctor
```

---

## 3. Portable User-Local Edition (Any Modern Plasma 6.7+)

The portable edition installs cleanly into your user directory (`~/.local/share/`) without requiring `root` or `sudo` privileges. It uses KDE's standard Breeze control engine and is 100% reversible.

### Step 1: Extract & Test
```bash
# Extract the portable archive
tar -xJf noxforge-13.0.2-portable.tar.xz
cd noxforge

# Perform a dry-run check (verifies files without writing)
./scripts/install.sh --user --dry-run
```

### Step 2: Install & Inspect
```bash
# Perform user-local installation
./scripts/install.sh --user

# Run the portable diagnostic doctor
"${XDG_DATA_HOME:-$HOME/.local/share}/noxforge/bin/noxforge-doctor"
```

---

## 4. Applying NoxForge in KDE System Settings

Package installation intentionally **never applies the theme automatically** or rewrites your desktop settings. To activate NoxForge, open **System Settings**:

### Option A: Standard Graphite Theme (`#0D1419`)
1. **Global Theme**: Select **NoxForge**.
   *(Note: Leave "Desktop and window layout" unchecked to keep your existing panel configurations).*
2. **Application Style** (Qt):
   * Complete Edition (Fedora/Arch): Select **NoxForge**.
   * Portable / Store: Select **Breeze**.
3. **Plasma Style**: Select **NoxForge**.
4. **Color Scheme**: Select **NoxForge Dark**.
5. **Window Decorations**: Select **NoxForge**.
6. **Icons & Cursors**: Select **NoxForge** and **NoxForge-Cursors**.
7. **Wallpaper**: Select **NoxForge Forge** or **NoxForge Quiet**.

### Option B: True Obsidian OLED Theme (`#000000`)
1. **Global Theme**: Select **NoxForge Obsidian**.
2. **Application Style**: Select **NoxForge** (the Qt plugin dynamically adapts to pure black).
3. **Plasma Style**: Select **NoxForge Obsidian**.
4. **Color Scheme**: Select **NoxForge Obsidian**.
5. **Window Decorations**: Select **NoxForge Obsidian**.
6. **Icons & Cursors**: Select **NoxForge** and **NoxForge-Cursors**.
7. **Wallpaper**: Select **NoxForge Obsidian** (or **NoxForge Obsidian Ultrawide**).

---

## 5. Dialing in Transparency & Frosted Glass

If you prefer transparent panels and floating dialogs with KWin Blur instead of opaque surfaces:

```bash
# Apply the recommended frosted glass preset (78% opacity with KWin blur):
noxforge-opacity --preset frost

# Or launch the interactive Qt 6 graphical configurator with live preview:
noxforge-opacity --gui
```

To revert transparency back to standard factory opacity at any time:
```bash
noxforge-opacity --reset
```

---

## 6. Verifying Palette Synchronization

Ensure your active selections across Plasma Style, Color Scheme, Aurorae, and Wallpapers are fully aligned:

```bash
noxforge-doctor
```

If any surface is mismatched, the doctor alerts you with `palette-desynchronization`. To view non-destructive CLI commands to align your desktop to either palette:
```bash
noxforge-doctor --remediation-plan
```

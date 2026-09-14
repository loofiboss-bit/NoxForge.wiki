# Quick Start Guide for NoxForge 12.0.0

This guide gets you up and running with NoxForge on your system within minutes. Choose the workflow matching your platform and requirements.

---

## 1. Fedora 44 KDE (Complete System Edition)

The complete edition installs all shell components, wallpapers, sound assets, the native Qt 6 application style (`libnoxforge6.so`), and the system diagnostic CLI tool.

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
# Verify RPM files match package checksums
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
# Download the release source archive and PKGBUILD from GitHub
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
tar -xJf noxforge-12.0.0-portable.tar.xz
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

## Applying NoxForge in KDE System Settings

Package installation intentionally **never applies the theme automatically** or rewrites your desktop settings. To activate NoxForge:

1. **Global Theme**:
   * Open **System Settings** → **Colors & Themes** → **Global Theme**.
   * Select **NoxForge**.
   * *(Note: Leave "Desktop and window layout" unchecked if you want to keep your existing panel configurations).*
2. **Application Style** (Qt):
   * Open **System Settings** → **Colors & Themes** → **Application Style**.
   * For Complete Edition (Fedora/Arch): Select **NoxForge**.
   * For Portable/Store: Select **Breeze**.
3. **Window Decorations**:
   * Open **System Settings** → **Colors & Themes** → **Window Decorations**.
   * Select **NoxForge**.
4. **Icons & Cursors**:
   * Open **System Settings** → **Colors & Themes** → **Icons** → Select **NoxForge**.
   * Open **System Settings** → **Colors & Themes** → **Cursors** → Select **NoxForge-Cursors**.
5. **Desktop Wallpaper**:
   * Right-click any empty desktop space → **Configure Desktop and Wallpaper**.
   * Select **NoxForge Forge** (atmospheric default) or **NoxForge Quiet** (subdued tone).
6. **Login Screen Wallpaper (Fedora 44 PLM)**:
   * Fedora 44 uses Plasma Login Manager by default. Open **System Settings** → **Colors & Themes** → **Login Screen**.
   * Assign **NoxForge Quiet** as the background image.

---

## Fast Rollback

If you ever wish to return to standard Breeze:

1. In **System Settings**, select the default **Breeze** (or **Breeze Dark**) Global Theme and standard wallpapers.
2. Remove the NoxForge files:
   * **Fedora**: `sudo dnf remove --no-autoremove noxforge`
   * **Arch**: `sudo pacman -R noxforge`
   * **Portable**: `./scripts/uninstall.sh --user`

Neither removal path ever deletes user configuration files or disturbs unrelated dependencies.

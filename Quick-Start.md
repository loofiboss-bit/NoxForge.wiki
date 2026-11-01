# Quick Start Guide for NoxForge 19.0.0

This guide gets you up and running with NoxForge on your system within minutes. Choose the workflow matching your platform and requirements.

---

## 1. Fedora 44 & 45 KDE (Complete System Edition)

The complete edition installs all shell components, wallpapers, sound assets, the dynamic native Qt 6 application style (`libnoxforge6.so`), the **NoxForge Control Center** and `noxforge-ctl` CLI, the `noxforge-opacity` configurator, and the system diagnostic CLI tool.

### Step 1: Enable the COPR Repository & Install
```bash
# Enable the official repository
sudo dnf copr enable loofitheboss/noxforge

# Install package with refreshed repository metadata
sudo dnf install --refresh noxforge
```

### Step 2: Verify Package Integrity & Health
NoxForge packages never run modifying scriptlets during installation. Verify the RPM payload, check desktop status, and run the read-only doctor:
```bash
# Verify RPM files match package checksums (zero output indicates 100% integrity)
rpm -V noxforge

# Check theme component discovery and status
noxforge-ctl status

# Run diagnostic health check
noxforge-ctl doctor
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
noxforge-ctl status
noxforge-ctl doctor
```

---

## 3. Portable User-Local Edition (Any Modern Plasma 6.8+)

The portable edition installs cleanly into your user directory (`~/.local/share/`) without requiring `root` or `sudo` privileges. It uses KDE's standard Breeze control engine and is 100% reversible.

### Step 1: Extract & Test
```bash
# Extract the portable archive
tar -xJf noxforge-19.0.0-portable.tar.xz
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

## 4. Applying NoxForge Desktop Profiles

Package installation intentionally **never applies the theme automatically** or rewrites your desktop settings. Starting with **v19.0.0**, you can activate and align your desktop using the unified CLI, the graphical Control Center, or standard KDE System Settings:

### Option A: Unified Orchestration (Fastest — 1 Command)

Use `noxforge-ctl` to instantly synchronize all desktop surfaces (Color Scheme, Plasma Style, Aurorae, TabBox Switcher, Splash, Lock Screen, and GTK 3/4):

```bash
# Switch to True Obsidian OLED (#000000)
noxforge-ctl switch obsidian

# Or switch to Standard Graphite (#0D1419)
noxforge-ctl switch graphite

# Select your preferred accent highlight (with automatic GTK 3/4 sync):
noxforge-ctl accent lime       # Electric Lime (#A3FF47)
noxforge-ctl accent cyan       # Technical Cyan (#22D3EE)
noxforge-ctl accent violet     # Restrained Violet (#A78BFA)
noxforge-ctl accent amber      # Forge Amber (#FBBF24)
noxforge-ctl accent custom '#22D3EE' # Custom hex (enforces WCAG AA 4.5:1 contrast)

# Deploy themes to developer tools (terminals, editors, shell):
noxforge-ctl ecosystem apply all
```

Alternatively, launch the graphical 5-tab interface from your application launcher or terminal:
```bash
noxforge-ctl gui
```

### Option B: Manual Selection in KDE System Settings

Open **System Settings** to configure surfaces individually:

#### Standard Graphite Theme (`#0D1419`)
1. **Global Theme**: Select **NoxForge**.
   *(Note: Leave "Desktop and window layout" unchecked to keep your existing panel configurations).*
2. **Application Style** (Qt):
   * Complete Edition (Fedora/Arch): Select **NoxForge**.
   * Portable / Store: Select **Breeze**.
3. **Plasma Style**: Select **NoxForge**.
4. **Color Scheme**: Select **NoxForge Dark**.
5. **Window Decorations**: Select **NoxForge**.
6. **Task Switcher (Alt+Tab)**: Select **NoxForge**.
7. **Screen Locking**: Select **NoxForge**.
8. **Icons & Cursors**: Select **NoxForge** and **NoxForge-Cursors**.
9. **Wallpaper**: Select **NoxForge Forge** or **NoxForge Quiet**.

#### True Obsidian OLED Theme (`#000000`)
1. **Global Theme**: Select **NoxForge Obsidian**.
2. **Application Style**: Select **NoxForge** (the Qt plugin dynamically adapts to pure black).
3. **Plasma Style**: Select **NoxForge Obsidian**.
4. **Color Scheme**: Select **NoxForge Obsidian**.
5. **Window Decorations**: Select **NoxForge Obsidian**.
6. **Task Switcher (Alt+Tab)**: Select **NoxForge Obsidian**.
7. **Screen Locking**: Select **NoxForge Obsidian**.
8. **Icons & Cursors**: Select **NoxForge** and **NoxForge-Cursors**.
9. **Wallpaper**: Select **NoxForge Obsidian** (or **NoxForge Obsidian Ultrawide**).

---

## 5. Dialing in Transparency & Frosted Glass

If you prefer transparent panels and floating dialogs with KWin Blur instead of opaque surfaces:

```bash
# Apply recommended frosted glass preset (78% opacity with KWin blur):
noxforge-ctl opacity --preset frost

# Apply to both panels and window titlebars:
noxforge-ctl opacity --preset frost --aurorae

# Or launch the interactive Qt 6 graphical configurator with live preview:
noxforge-ctl gui
```

To revert transparency back to standard factory opacity at any time:
```bash
noxforge-ctl opacity --reset
```

---

## 6. Verifying Palette Synchronization & One-Click Repair

Ensure your active selections across Plasma Style, Color Scheme, Aurorae, TabBox, and Wallpapers are fully aligned:

```bash
noxforge-doctor
```

If any surface is mismatched, the doctor alerts you with `palette-desynchronization`. In **Schema 12**, you can automatically align all active surfaces to either palette with a single non-destructive command:

```bash
# Align all surfaces to Obsidian OLED:
noxforge-doctor --apply-sync obsidian

# Align all surfaces to Standard Graphite:
noxforge-doctor --apply-sync graphite

# Or preview suggested shell commands without executing them:
noxforge-doctor --remediation-plan
```

Doctor Schema 12 also verifies single-source QML variant drift across all 12 targets, reduced-motion policy, custom accent contrast, and developer ecosystem alignment.

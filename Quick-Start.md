# Quick Start Guide for NoxForge 21.0.0

Get up and running with **NoxForge 21.0.0** in minutes. Pick the installation path matching your platform.

---

## 1. Fedora 44 & 45 KDE (Complete System Edition — Recommended)

Installs all shell components, Duotone icons (`482 + 1,052`), Wayland scalable cursors (`368`), Tactile Forge Audio v2 (`32` events), PNG24 wallpapers (`46`), Aurorae v2, event-driven native Qt 6 style (`libnoxforge6.so`), **Live Control Core** (`noxforge-ctl`), **Control Center v6**, `noxforge-opacity`, **Ecosystem v4** (`25` apps), and **Doctor Schema 14**.

### Step 1: Enable COPR & Install
```bash
sudo dnf copr enable loofitheboss/noxforge
sudo dnf install --refresh noxforge
```

### Step 2: Verify Integrity & Health
```bash
# Empty output = 100% RPM digest integrity
rpm -V noxforge

# Check component discovery & Schema 14 diagnostics
noxforge-ctl status
noxforge-ctl doctor
```

Expected output:
```text
NoxForge doctor: ok
Edition: complete-system (ok)
Login surface: plasmalogin (active, available)
```

---

## 2. Arch Linux (`PKGBUILD`)

```bash
git clone https://github.com/loofiboss-bit/NoxForge.git
cd NoxForge/packaging/arch
makepkg --cleanbuild -s
sudo pacman -U noxforge-21.0.0-*.pkg.tar.zst

noxforge-ctl status && noxforge-ctl doctor
```

---

## 3. Portable User-Local Edition (Any Plasma 6.8+ / Wayland)

Zero-root install into `~/.local/share/` (uses Breeze for Qt controls, 100% manifest-reversible):

```bash
tar -xJf noxforge-21.0.0-portable.tar.xz
cd noxforge-21.0.0-portable
./scripts/install.sh --user --dry-run
./scripts/install.sh --user

"${XDG_DATA_HOME:-$HOME/.local/share}/noxforge/bin/noxforge-doctor"
```

---

## 4. Activating NoxForge (Live Hot-Reload)

Installation never mutates your desktop automatically. Activate and synchronize your entire desktop with **v21.0.0's Live Control Core**:

### Option A: One-Command Orchestration (Recommended)
```bash
# Synchronize complete desktop stack (Plasma, Qt 6, Aurorae v2, Icons, Cursors, Audio, GTK 3/4)
noxforge-ctl sync

# Switch between True Obsidian OLED (#000000) and Standard Graphite (#0D1419)
noxforge-ctl switch obsidian
noxforge-ctl switch graphite

# Pick from 6 WCAG-AA curated accents, custom hex, or extract from your wallpaper:
noxforge-ctl accent lime       # Electric Lime (#A3FF47)
noxforge-ctl accent cyan       # Forge Cyan (#22D3EE)
noxforge-ctl accent violet     # Cyber Violet (#A78BFA)
noxforge-ctl accent amber      # Molten Amber (#FBBF24)
noxforge-ctl accent crimson    # Forge Crimson (#FF8FA3)
noxforge-ctl accent ice        # Titanium Ice (#93C5FD)
noxforge-ctl accent custom '#38BDF8'
noxforge-ctl accent --from-wallpaper --sync-wallpaper

# Save a Named Preset for instant recall
noxforge-ctl preset save workstation

# Configure Fastfetch Kinetic Studio v2 (main / cyber / minimal)
noxforge-ctl fastfetch --preset main

# Deploy themes to 25 detected Ecosystem v4 apps & enable Flatpak overrides
noxforge-ctl ecosystem apply all
noxforge-ctl flatpak --enable
```

Or launch **NoxForge Control Center v6** (async PySide6 GUI with native QStyle dogfooding):
```bash
noxforge-ctl gui
```

### Option B: Manual Selection in KDE System Settings

#### Standard Graphite (`#0D1419`)
1. **Global Theme**: **NoxForge** *(leave "Desktop and window layout" unchecked to keep your panels)*.
2. **Application Style**: **NoxForge** *(Complete Edition)* or **Breeze** *(Portable / Store)*.
3. **Plasma Style**, **Window Decorations**, **Task Switcher**, **Screen Locking**: **NoxForge**.
4. **Colors**: **NoxForge Dark**.
5. **Icons**, **Cursors**, **System Sounds**: **NoxForge**, **NoxForge-Cursors**, **NoxForge**.
6. **Wallpaper**: **NoxForge Forge** or **NoxForge Quiet**.

#### True Obsidian OLED (`#000000`)
Select **NoxForge Obsidian** for Global Theme, Plasma Style, Color Scheme, Window Decorations, Task Switcher, Screen Locking, and Wallpaper; keep **Application Style** on **NoxForge** (it adapts to `#000000` automatically), **Icons** on **NoxForge**, and **Cursors** on **NoxForge-Cursors**.

---

## 5. Dialing in Transparency & Frosted Glass

```bash
# Recommended frosted glass (78% opacity with KWin Blur):
noxforge-ctl opacity --preset frost

# Include Aurorae v2 window titlebars:
noxforge-ctl opacity --preset frost --aurorae

# Revert to factory opacity anytime:
noxforge-ctl opacity --reset
```

---

## 6. Verifying Health & One-Click Sync Repair

```bash
noxforge-doctor
```

If any surfaces are mixed between Graphite and Obsidian (`palette-desynchronization`), align them cleanly with Doctor Schema 14:

```bash
noxforge-doctor --apply-sync obsidian
# Or Standard Graphite:
noxforge-doctor --apply-sync graphite
# Preview without modifying:
noxforge-doctor --remediation-plan
```

Doctor Schema 14 also verifies `qtStyleLoadable`, `kwinBlurStatus`, `gtkImportIntegrity`, `flatpakIconAccess`, `dayNightTimerStatus`, all **18** QML variant targets, reduced-motion policy, and all **25** Ecosystem v4 tools.

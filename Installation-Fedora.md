# Installing NoxForge 22.0.0 on Fedora 44 & Fedora 45 KDE

NoxForge 22.0.0 provides a first-class, complete-system edition for **Fedora 44 and Fedora 45 KDE** distributed via the maintained [Fedora COPR repository](https://copr.fedorainfracloud.org/coprs/loofitheboss/noxforge/).

The signed RPM package includes native KDecoration3 decorations and the opt-in panel widget. It also installs the event-driven native Qt 6 application style (`libnoxforge6.so`), 16-module Plasma 6.8 `plasma-union` CSS, **Duotone Surface Iconography** (`430` scalable + `896` optical icons across `16–64px` + 16-frame animated spinners), **368** scalable Wayland + 5-size 4× AA cursor artifacts, **Tactile Forge Audio v2** (`32` sound events), **46** true PNG24 wallpapers (`16:9`, `16:10`, `21:9`, `32:9`, `images_dark/`), **Aurorae v2** window decorations, **18** single-source QML surfaces (incl. OSD & SystemDialog), differentiated GTK 3.0 & Libadwaita GTK 4.0 themes, **Live Control Core** (`noxforge-ctl`), **Control Center v7** GUI, `noxforge-opacity`, **Ecosystem v4** (`25` apps + Fastfetch Kinetic Studio v2), man pages, and **Doctor Schema 15** (`noxforge-doctor`).

Matching source, portable, modular Store, RPM, SRPM, qualification, and `SHA256SUMS` artifacts are published in the [v22.0.0 GitHub Release](https://github.com/loofiboss-bit/NoxForge/releases/tag/v22.0.0).

---

## 1. Installation via Fedora COPR

```bash
# Enable the official Fedora COPR repository
sudo dnf copr enable loofitheboss/noxforge

# Install (or upgrade) NoxForge with refreshed metadata
sudo dnf install --refresh noxforge
```

### Checking Package Installation

Confirm the signed package version and verify cryptographic file integrity:

```bash
# Display package version and build details
rpm -q --info noxforge

# Verify file integrity against RPM digests (empty output = 100% verified)
rpm -V noxforge

# Inspect theme discovery and desktop status
noxforge-ctl status
```

The v22.0.0 package identities are `noxforge-22.0.0-1.fc44` and `noxforge-22.0.0-1.fc45`.

*(If you previously installed an older user-local portable copy in `~/.local/share/`, clear any shadowed files first with `./scripts/uninstall.sh --user` so Plasma loads the v22.0.0 system RPM cleanly.)*

---

## 2. Package Design & Safety Boundaries

The Fedora RPM package strictly follows non-destructive packaging discipline:
* **Scriptlet-Free Design**: Contains no `%post`, `%postun`, `%pre`, or `%preun` scriptlets that restart services, switch display managers, mutate `$HOME`, or rewrite layouts.
* **Strict Filesystem Boundaries**: All payload files live cleanly under `/usr/share/`, `/usr/bin/`, and `/usr/lib64/` — zero files in `/etc/` or user home directories.
* **Panel Layout Preservation**: When applying the Global Theme in System Settings, leave **"Desktop and window layout"** unchecked to keep your custom panels and widgets intact.

---

## 3. Applying NoxForge on Fedora 44 & 45

### Method A: Live Control Core CLI & Control Center v7 (Recommended)

Apply your entire visual profile across all desktop layers with live hot-reload:

```bash
# Synchronize complete desktop stack (Plasma, Qt 6, Aurorae v2, Icons, Cursors, Audio, GTK 3/4)
noxforge-ctl sync

# Switch between True Obsidian OLED (#000000) and Standard Graphite (#0D1419)
noxforge-ctl switch obsidian
noxforge-ctl switch graphite

# Choose from 6 WCAG-AA accents, custom hex, or extract directly from your wallpaper
noxforge-ctl accent lime       # or cyan, violet, amber, crimson, ice
noxforge-ctl accent --from-wallpaper --sync-wallpaper

# Save a named preset for instant recall
noxforge-ctl preset save daily-forge

# Deploy Ecosystem v4 themes (25 apps) & configure Flatpak sandbox access
noxforge-ctl ecosystem apply all
noxforge-ctl flatpak --enable
```

Or launch **NoxForge Control Center v7** from **Application Launcher > Settings > NoxForge Control Center**, or via:
```bash
noxforge-ctl gui
```

### Method B: Step-by-Step Activation in Plasma System Settings

#### Graphite Experience (`#0D1419`)
```text
System Settings
├── Colors & Themes
│   ├── Global Theme ───────── Select "NoxForge"
│   ├── Application Style ──── Select "NoxForge" (native Qt 6 plugin)
│   ├── Plasma Style ───────── Select "NoxForge"
│   ├── Colors ─────────────── Select "NoxForge Dark"
│   ├── Window Decorations ─── Select "NoxForge" (Aurorae v2)
│   ├── Icons ──────────────── Select "NoxForge" (Duotone Surface)
│   ├── Cursors ────────────── Select "NoxForge-Cursors"
│   └── System Sounds ──────── Select "NoxForge" (Tactile Forge Audio v2)
├── Window Management
│   └── Task Switcher ──────── Select "NoxForge"
├── Screen Locking ─────────── Select "NoxForge"
└── Wallpaper
    └── Desktop Background ─── Select "NoxForge Forge" or "NoxForge Quiet"
```

#### True Obsidian OLED Experience (`#000000`)
```text
System Settings
├── Colors & Themes
│   ├── Global Theme ───────── Select "NoxForge Obsidian"
│   ├── Application Style ──── Select "NoxForge" (auto-adapts to #000000)
│   ├── Plasma Style ───────── Select "NoxForge Obsidian"
│   ├── Colors ─────────────── Select "NoxForge Obsidian"
│   ├── Window Decorations ─── Select "NoxForge Obsidian" (Aurorae v2)
│   ├── Icons ──────────────── Select "NoxForge"
│   ├── Cursors ────────────── Select "NoxForge-Cursors"
│   └── System Sounds ──────── Select "NoxForge"
├── Window Management
│   └── Task Switcher ──────── Select "NoxForge Obsidian"
├── Screen Locking ─────────── Select "NoxForge Obsidian"
└── Wallpaper
    └── Desktop Background ─── Select "NoxForge Obsidian"
```

---

## 4. Fine-Tuning Transparency & Frosted Glass

```bash
# Apply recommended frosted glass (78% opacity with KWin Blur):
noxforge-ctl opacity --preset frost

# Include Aurorae v2 window titlebars:
noxforge-ctl opacity --preset frost --aurorae

# Or use Control Center v7 live preview:
noxforge-ctl gui --tab opacity
```
*(All opacity overrides write cleanly into `~/.local/share/plasma/desktoptheme/`, keeping `rpm -V noxforge` spotless.)*

---

## 5. Fedora 44 & Fedora 45 Login Screen (PLM & SDDM)

Fedora 44 and Fedora 45 default to **Plasma Login Manager (PLM)**:
* **NoxForge Integration**: Select the true-PNG24 **NoxForge Quiet** wallpaper in **System Settings → Colors & Themes → Login Screen** (`/usr/share/wallpapers/NoxForge-Quiet/contents/images/1920x1080.png` or `2560x1440.png`, or **NoxForge Obsidian** for OLED displays).
* **Optional SDDM Compatibility**: On upgraded systems still running SDDM, select `NoxForge` or `NoxForgeObsidian` under **Login Screen (SDDM)**.

---

## 6. Verifying Health with Doctor Schema 15

```bash
noxforge-ctl doctor
```

Expected output:
```text
NoxForge doctor: ok
Edition: complete-system (ok)
Login surface: plasmalogin (active, available)
Palette synchronization: synchronized
Package: 22.0.0-1.fc45
Expected version: 22.0.0
```

Align any desynchronized surfaces non-destructively:
```bash
noxforge-doctor --apply-sync obsidian
# Or inspect suggested commands first:
noxforge-doctor --remediation-plan
```

# Installing NoxForge 20.0.0 on Fedora 44 & Fedora 45 KDE

NoxForge 20.0.0 provides a first-class, complete-system edition for **Fedora 44 and Fedora 45 KDE** distributed via the maintained [Fedora COPR project](https://copr.fedorainfracloud.org/coprs/loofitheboss/noxforge/).

The RPM package provides the dynamic Qt 6 application style (`libnoxforge6.so`), Plasma 6.8 `plasma-union` styles, Kinetic Iconography (404 scalable + 684 optical + 16-frame sprites), all desktop theme components (Graphite & Obsidian variants), `noxforge-ctl` CLI, **NoxForge Control Center v5 Studio** GUI (5-tab suite), `noxforge-opacity` configurator, GTK 3/4 themes, syntax and terminal integrations, wallpapers, sounds, Ecosystem v3 developer tool templates (Yazi, Lazygit, Zellij, Tmux, etc.), fastfetch branding, man pages (`noxforge-ctl.1`, `noxforge-doctor.1`, `noxforge-opacity.1`), and the system diagnostic CLI `noxforge-doctor` (Schema 13).

The matching source, portable, component, RPM, SRPM, qualification, and checksum
artifacts are published in the [V20.0.0 GitHub release](https://github.com/loofiboss-bit/NoxForge/releases/tag/v20.0.0).

---

## 1. Installation via Fedora COPR

The recommended installation method uses the maintained repository `loofitheboss/noxforge`:

```bash
# Enable the official Fedora COPR repository
sudo dnf copr enable loofitheboss/noxforge

# Install the package with refreshed metadata
sudo dnf install --refresh noxforge
```

### Checking Package Installation

Confirm the package is installed and verify that none of the installed files have been modified or corrupted:

```bash
# Display package version and build details
rpm -q --info noxforge

# Verify file integrity against package digests (clean output = 100% verified)
rpm -V noxforge

# Inspect theme discovery and desktop status
noxforge-ctl status
```

The V20.0.0 package identities are `noxforge-20.0.0-1.fc44` and `noxforge-20.0.0-1.fc45`.

---

## 2. Package Design & Safety Boundaries

The Fedora RPM package strictly adheres to non-destructive system engineering guidelines:

* **Scriptlet-Free Design**: The RPM contains no `%post`, `%postun`, `%pre`, or `%preun` scripts that restart services, switch display managers, modify your personal `$HOME` configuration files, or rewrite existing desktop layouts.
* **Strict Filesystem Boundaries**: All components reside strictly in standard system directories (`/usr/share/`, `/usr/bin/`, `/usr/lib64/`). No files are dropped in `/etc/` or user home folders.
* **Preservation of Panels**: When activating the Global Theme, KDE will prompt whether to apply the theme's layout. If you have customized panels or docks, simply leave "Desktop and window layout" **unchecked**.

---

## 3. Applying NoxForge on Fedora 44 & 45

### Method A: Unified CLI / Control Center GUI (Recommended)

In v17, you can apply your complete visual profile across all surfaces in one command:

```bash
# Apply True Obsidian OLED across all desktop surfaces:
noxforge-ctl switch obsidian

# Or apply Standard Graphite:
noxforge-ctl switch graphite

# Select active Forge accent (non-destructively synchronizes GTK 3/4):
noxforge-ctl accent lime

# Deploy developer ecosystem themes (terminals, editors, shell):
noxforge-ctl ecosystem apply all
```

Or open the graphical 5-tab interface from **Application Launcher > Settings > NoxForge Control Center**, or by running:
```bash
noxforge-ctl gui
```

### Method B: Step-by-Step Activation in Plasma System Settings

Open **System Settings** to configure individual components:

#### Graphite Experience (`#0D1419`)
```text
System Settings
├── Colors & Themes
│   ├── Global Theme ───────── Select "NoxForge"
│   ├── Application Style ──── Select "NoxForge" (Qt 6 native widget style)
│   ├── Plasma Style ───────── Select "NoxForge"
│   ├── Colors ─────────────── Select "NoxForge Dark"
│   ├── Window Decorations ─── Select "NoxForge"
│   ├── Icons ──────────────── Select "NoxForge"
│   ├── Cursors ────────────── Select "NoxForge-Cursors"
│   └── System Sounds ──────── Select "NoxForge"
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
│   ├── Application Style ──── Select "NoxForge" (dynamically adapts to pure black)
│   ├── Plasma Style ───────── Select "NoxForge Obsidian"
│   ├── Colors ─────────────── Select "NoxForge Obsidian"
│   ├── Window Decorations ─── Select "NoxForge Obsidian"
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

The RPM package installs `noxforge-ctl` and `noxforge-opacity` directly into `/usr/bin/`:

* Launch the Control Center GUI (Opacity & Glass tab):
  ```bash
  noxforge-ctl gui
  ```
* Or apply the recommended frosted glass preset via CLI:
  ```bash
  noxforge-ctl opacity --preset frost
  ```
*(All opacity changes write safely to user-local directories below `~/.local/share/plasma/desktoptheme/`, preserving the clean state of `rpm -V noxforge`).*

---

## 5. Fedora 44 & Fedora 45 Login Screen (PLM & SDDM)

Fedora 44 and Fedora 45 use **Plasma Login Manager (PLM)** by default.

### Plasma Login Manager (PLM)
* **Architecture**: PLM does not load third-party custom QML greeter themes for security and system stability reasons.
* **NoxForge Integration**: NoxForge provides the official **NoxForge Quiet** wallpaper asset specifically balanced for login screens.
* **How to Configure**:
  1. Open **System Settings** → **Colors & Themes** → **Login Screen (SDDM or Plasma Login)**.
  2. Click **Background** / **Select Image**.
  3. Choose the installed wallpaper located at:
     `/usr/share/wallpapers/NoxForge-Quiet/contents/images/1920x1080.png` (or 2560x1440).
  4. Click **Apply**.

### SDDM Compatibility Themes
If your Fedora installation was upgraded from an earlier release that continues to use SDDM:
* Standard and Obsidian SDDM themes are installed at `/usr/share/sddm/themes/NoxForge/` and `/usr/share/sddm/themes/NoxForgeObsidian/`.
* They can be selected directly under **System Settings** → **Login Screen (SDDM)**.

---

## 6. Verifying Installation Health & One-Click Repair

Run the system doctor to check all component registrations, palette synchronization, and active configurations:

```bash
noxforge-ctl doctor
```

Expected output:
```text
NoxForge doctor: ok
Edition: complete-system (ok)
Login surface: plasmalogin (active, available)
Palette synchronization: synchronized
Package: 20.0.0-1.fc44
Expected version: 20.0.0
```

To automatically align any desynchronized surfaces:
```bash
noxforge-doctor --apply-sync obsidian
# Or preview suggested actions without modifying files:
noxforge-doctor --remediation-plan
```

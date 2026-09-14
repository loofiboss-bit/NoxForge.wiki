# Installing NoxForge 12.0.0 on Fedora 44 KDE

NoxForge 12.0.0 provides a first-class, complete-system edition for **Fedora 44 KDE** distributed via the maintained [Fedora COPR project](https://copr.fedorainfracloud.org/coprs/loofitheboss/noxforge/).

The RPM package provides the native Qt 6 application style (`libnoxforge6.so`), all desktop theme components, GTK 3/4 themes, syntax and terminal integrations, wallpapers, sounds, and the system diagnostic CLI `noxforge-doctor`.

The matching source, portable, component, RPM, SRPM, qualification, and checksum
artifacts are published in the [V12 GitHub release](https://github.com/loofiboss-bit/NoxForge/releases/tag/v12.0.0).

---

## 1. Installation via Fedora COPR

The recommended installation method uses the maintained repository `loofitheboss/noxforge`.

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

# Verify file integrity against package digests
rpm -V noxforge
```

The V12 package identity is `noxforge-12.0.0-1.fc44`.

A clean `rpm -V` returns zero output, confirming all installed files match their cryptographic checksums.

---

## 2. Package Design & Safety Boundaries

The Fedora RPM package strictly adheres to non-destructive system engineering guidelines:

* **Scriptlet-Free Design**: The RPM contains no `%post`, `%postun`, `%pre`, or `%preun` scripts that restart services, switch display managers, modify your personal `$HOME` configuration files, or rewrite existing desktop layouts.
* **Strict Filesystem Boundaries**: All components reside strictly in standard system directories (`/usr/share/` and `/usr/lib64/`). No files are dropped in `/etc/` or user home folders.
* **Preservation of Panels**: When activating the Global Theme, KDE will prompt whether to apply the theme's layout. If you have customized panels or docks, simply leave "Desktop and window layout" **unchecked**.

---

## 3. Step-by-Step Activation in Plasma System Settings

After package installation completes, open **System Settings** to enable the individual components:

```text
System Settings
├── Colors & Themes
│   ├── Global Theme ───────── Select "NoxForge"
│   ├── Application Style ──── Select "NoxForge" (Qt 6 native widget style)
│   ├── Plasma Style ───────── Select "NoxForge"
│   ├── Colors ─────────────── Select "NoxForge Dark" (or "NoxForge Obsidian")
│   ├── Window Decorations ─── Select "NoxForge"
│   ├── Icons ──────────────── Select "NoxForge"
│   ├── Cursors ────────────── Select "NoxForge-Cursors"
│   └── System Sounds ──────── Select "NoxForge"
└── Wallpaper
    └── Desktop Background ─── Select "NoxForge Forge" or "NoxForge Quiet"
```

---

## 4. Fedora 44 Login Screen (PLM & SDDM)

Fedora 44 uses **Plasma Login Manager (PLM)** by default.

### Plasma Login Manager (PLM)
* **Architecture**: PLM does not load third-party custom QML greeter themes for security and system stability reasons.
* **NoxForge Integration**: NoxForge provides the official **NoxForge Quiet** wallpaper asset specifically balanced for login screens.
* **How to Configure**:
  1. Open **System Settings** → **Colors & Themes** → **Login Screen (SDDM or Plasma Login)**.
  2. Click **Background** / **Select Image**.
  3. Choose the installed wallpaper located at:
     `/usr/share/wallpapers/NoxForge-Quiet/contents/images/1920x1080.png` (or 2560x1440).
  4. Click **Apply**.

### SDDM Compatibility Theme
If your Fedora installation was upgraded from an earlier release that continues to use SDDM:
* The SDDM theme is installed at `/usr/share/sddm/themes/NoxForge/`.
* It can be selected directly under **System Settings** → **Login Screen (SDDM)**.
* *Note: Having the SDDM theme installed on a system running PLM does not cause conflicts; the doctor recognizes it as an available compatibility asset.*

---

## 5. Verifying Installation Health

Run the system doctor to check all component registrations and active configurations:

```bash
noxforge-doctor
```

For automated scripts or machine-readable audits, use:

```bash
noxforge-doctor --json
```

---

## 6. Upgrading, Downgrading & Removal

All updates and lifecycle changes are handled cleanly through DNF:

### Upgrading
```bash
sudo dnf upgrade --refresh noxforge
```

### Downgrading
```bash
sudo dnf downgrade --refresh noxforge
```

### Clean Removal
Before uninstalling the package, switch to a default theme (such as Breeze) in System Settings. Then remove the package:

```bash
sudo dnf remove --no-autoremove noxforge
```

> [!TIP]
> Always use `--no-autoremove` when removing desktop components in Fedora to ensure DNF does not accidentally remove shared KDE packages that were pulled in as dependencies.

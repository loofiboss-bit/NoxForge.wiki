# Installing NoxForge 17.0.0 on Arch Linux

NoxForge targets modern **Arch Linux** installations running **KDE Plasma 6.7+**, **KWin 6.7+**, and **Qt 6.11** under **Wayland**.

The repository includes an updated `PKGBUILD` in `packaging/arch/` to build a clean native Arch package using standard `makepkg`.

---

## 1. Prerequisites

Ensure base development tools and Qt 6 / KDE dependencies are installed:

```bash
sudo pacman -S --needed base-devel git cmake ninja qt6-base qt6-declarative kf6-kcoreaddons kf6-kconfig python python-pyside6
```

---

## 2. Building with makepkg

### Option A: Building from the Git Repository
```bash
# Clone the repository
git clone https://github.com/loofiboss-bit/NoxForge.git
cd NoxForge/packaging/arch

# Build the package in a clean local environment
makepkg --cleanbuild -s
```

### Option B: Building from Official Release Archives
For reproducible production packaging, download the release source archive and build with checksum validation:

```bash
# Set temporary source destination
export SRCDEST="$(mktemp -d)"

# Download the exact release source archive and SHA256SUMS from GitHub Releases
wget https://github.com/loofiboss-bit/NoxForge/releases/download/v17.0.0/noxforge-17.0.0-source.tar.xz -P "$SRCDEST/"
wget https://github.com/loofiboss-bit/NoxForge/releases/download/v17.0.0/SHA256SUMS -P "$SRCDEST/"

# Verify SHA-256 checksum
(cd "$SRCDEST" && sha256sum -c --ignore-missing SHA256SUMS)

# Run makepkg inside the PKGBUILD directory
makepkg --verifysource --cleanbuild
```

---

## 3. Installing the Package

Install the generated `.pkg.tar.zst` archive using `pacman`:

```bash
sudo pacman -U noxforge-*.pkg.tar.zst
```

The package manager tracks all installed files, placing the dynamic Qt 6 style at `/usr/lib/qt6/plugins/styles/libnoxforge6.so`, binaries at `/usr/bin/` (`noxforge-ctl`, `noxforge-doctor`, `noxforge-opacity`), Control Center GUI at `/usr/share/noxforge/control_center.py`, and shared desktop assets at `/usr/share/`.

---

## 4. Diagnostics & Orchestration

After installation, inspect desktop status or activate your preferred profile in one command:

```bash
# Check installed status
noxforge-ctl status

# Switch to Obsidian OLED
noxforge-ctl switch obsidian

# Run doctor diagnostic check
noxforge-ctl doctor
```

Expected output confirms the complete-system edition:
```text
NoxForge doctor: ok
Edition: complete-system (ok)
Palette synchronization: synchronized
```

---

## 5. Display Manager on Arch Linux

On Arch Linux, SDDM is the standard display manager for KDE Plasma environments. NoxForge provides both standard and Obsidian SDDM themes:

* Standard SDDM theme: `/usr/share/sddm/themes/NoxForge/`
* Obsidian SDDM theme: `/usr/share/sddm/themes/NoxForgeObsidian/`

To activate an SDDM theme:
1. Open **System Settings** → **Colors & Themes** → **Login Screen (SDDM)**.
2. Select **NoxForge** (or **NoxForge Obsidian**) and click **Apply**.
3. Alternatively, create `/etc/sddm.conf.d/theme.conf` with:
   ```ini
   [Theme]
   Current=NoxForgeObsidian
   ```

Package installation never touches `/etc/sddm.conf` or enables services automatically.

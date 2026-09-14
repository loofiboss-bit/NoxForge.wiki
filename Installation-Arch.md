# Installing NoxForge 12.0.0 on Arch Linux

NoxForge targets modern **Arch Linux** installations running **KDE Plasma 6.7+**, **KWin 6.7+**, and **Qt 6.11** under **Wayland**.

The repository includes a standard `PKGBUILD` in `packaging/arch/` to build a clean native Arch package using `makepkg`.

---

## 1. Prerequisites

Ensure base development tools and Qt 6 / KDE dependencies are installed:

```bash
sudo pacman -S --needed base-devel git cmake ninja qt6-base qt6-declarative kf6-kcoreaddons kf6-kconfig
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
For reproducible production packaging, you can download the release source archive and build with checksum validation:

```bash
# Set temporary source destination
export SRCDEST="$(mktemp -d)"

# Download the exact release source archive and SHA256SUMS from GitHub Releases
wget https://github.com/loofiboss-bit/NoxForge/releases/download/v12.0.0/noxforge-12.0.0-source.tar.xz -P "$SRCDEST/"
wget https://github.com/loofiboss-bit/NoxForge/releases/download/v12.0.0/SHA256SUMS -P "$SRCDEST/"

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

The package manager tracks all installed files, placing the native Qt 6 style at `/usr/lib/qt6/plugins/styles/libnoxforge6.so` and shared desktop assets at `/usr/share/`.

---

## 4. Diagnostics & Verification

After installation, run `noxforge-doctor` to ensure all components are discovered correctly:

```bash
noxforge-doctor
```

Expected output confirms the complete-system edition:
```text
NoxForge doctor: ok
Edition: complete-system (ok)
```

---

## 5. Display Manager on Arch Linux

On Arch Linux, SDDM is the standard display manager for KDE Plasma environments:

* The NoxForge SDDM theme is installed to `/usr/share/sddm/themes/NoxForge/`.
* To activate the SDDM theme:
  1. Open **System Settings** → **Colors & Themes** → **Login Screen (SDDM)**.
  2. Select **NoxForge** and click **Apply**.
  3. Alternatively, create `/etc/sddm.conf.d/theme.conf` with:
     ```ini
     [Theme]
     Current=NoxForge
     ```

Package installation never touches `/etc/sddm.conf` or enables services automatically.

The V12 release is source- and package-qualified for the documented Arch build
path. Live Arch login and pacman lifecycle qualification remain pending and are
not implied by the automated Fedora release gate.

---

## 6. Removal & Rollback

1. In **System Settings**, select the default **Breeze** theme and standard wallpaper.
2. Remove the package via `pacman`:
   ```bash
   sudo pacman -R noxforge
   ```
All package-owned files will be cleanly removed without modifying any user configuration files in `~/.config`.

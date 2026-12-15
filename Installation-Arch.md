# Installing NoxForge 22.0.0 on Arch Linux

NoxForge targets modern **Arch Linux** installations running **KDE Plasma 6.8+**, **KWin 6.8+**, and **Qt 6.11/6.12** under **Wayland**.

The repository includes an updated `PKGBUILD` and `.SRCINFO` in `packaging/arch/` (pinned to the exact v22.0.0 `SHA256SUMS` source archive digest) to build a clean native Arch package using `makepkg`.

---

## 1. Prerequisites

Ensure base development tools and Qt 6 / KDE dependencies are installed:

```bash
sudo pacman -S --needed base-devel git
```

---

## 2. Building with `makepkg`

### Option A: Building from the Git Repository
```bash
# Clone the repository
git clone --branch v22.0.0 --depth 1 https://github.com/loofiboss-bit/NoxForge.git
cd NoxForge/packaging/arch

# Build the package in a clean local environment
makepkg --cleanbuild -s
```

### Option B: Building from Official Release Archives (SHA-256 Verified)
From the tagged checkout’s `packaging/arch` directory, download the release source archive and verify it against `SHA256SUMS`:

```bash
# Set temporary source destination
export SRCDEST="$(mktemp -d)"

# Download the exact v22.0.0 source archive and SHA256SUMS from GitHub Releases
wget https://github.com/loofiboss-bit/NoxForge/releases/download/v22.0.0/noxforge-22.0.0-source.tar.xz -P "$SRCDEST/"
wget https://github.com/loofiboss-bit/NoxForge/releases/download/v22.0.0/SHA256SUMS -P "$SRCDEST/"

# Verify SHA-256 checksum
(cd "$SRCDEST" && sha256sum -c --ignore-missing SHA256SUMS)

# Run makepkg inside the PKGBUILD directory
makepkg --verifysource --cleanbuild
makepkg --cleanbuild -s
```

---

## 3. Installing the Package

Install the generated `.pkg.tar.zst` archive using `pacman`:

```bash
sudo pacman -U noxforge-22.0.0-*.pkg.tar.zst
```

`pacman` tracks all installed files cleanly: the event-driven Qt 6 style plugin at `/usr/lib/qt6/plugins/styles/libnoxforge6.so`, CLI tools at `/usr/bin/` (`noxforge-ctl`, `noxforge-doctor`, `noxforge-opacity`), Control Center v7 at `/usr/share/noxforge/control_center.py`, and shared desktop/Ecosystem v4 assets under `/usr/share/`.

---

## 4. Diagnostics & Orchestration

After installation, inspect status, activate your preferred palette/accent, or configure Flatpak overrides in one step:

```bash
# Check installed status
noxforge-ctl status

# Switch to Obsidian OLED (or graphite) with live hot-reload
noxforge-ctl switch obsidian

# Select an accent (6 curated accents, custom hex, or --from-wallpaper)
noxforge-ctl accent lime

# Deploy Ecosystem v4 themes (25 apps) & Flatpak overrides
noxforge-ctl ecosystem apply all
noxforge-ctl flatpak --enable

# Run honest Doctor Schema 15 check
noxforge-ctl doctor
```

Expected output confirms the complete-system edition:
```text
NoxForge doctor: ok
Edition: complete-system (ok)
Palette synchronization: synchronized
```

---

## 5. Display Manager on Arch Linux (SDDM)

On Arch Linux, SDDM is the standard display manager for KDE Plasma. NoxForge ships both Graphite and Obsidian SDDM themes:
* Standard SDDM theme: `/usr/share/sddm/themes/NoxForge/`
* Obsidian SDDM theme: `/usr/share/sddm/themes/NoxForgeObsidian/`

To activate:
1. Open **System Settings** → **Colors & Themes** → **Login Screen (SDDM)**.
2. Select **NoxForge** or **NoxForge Obsidian** and click **Apply**.
3. Alternatively, create `/etc/sddm.conf.d/10-noxforge.conf`:
   ```ini
   [Theme]
   Current=NoxForgeObsidian
   ```

Package installation never modifies `/etc/sddm.conf` or enables services automatically.

*(Note: Arch live login and full `pacman` lifecycle testing on physical Arch hardware remain pending outside the Fedora 44/45 CI qualification gate.)*

Arch container build and package lifecycle checks are recorded in the [release qualification record](https://github.com/loofiboss-bit/NoxForge/releases/download/v22.0.0/qualification.json). Physical login and rollback qualification remain pending.

# Building NoxForge 22.0.0 from Source & Developer Reference

This guide covers building NoxForge from source, compiling the single-source QML schemas, running the release gate (Python tests, CTest, sanitizers and repository validators), verifying cross-platform `.svgz` determinism, and assembling release packages.

---

## 1. System Requirements & Toolchain

To build the native Qt 6 style plugin and package all components, ensure the following dependencies are present:

* **C++ Compiler**: GCC 13+ or Clang 17+ with C++20 support.
* **Build System**: CMake 3.24+ and Ninja.
* **Qt 6 Libraries**: Qt 6.11/6.12 for the target system (`Core`, `Gui`, `Widgets`, `Qml`, `Quick`).
* **Python Runtime**: Python 3.11+ (with `pytest`, `Pillow`, and `PySide6` for GUI tests).
* **KDE Development Headers**: `kf6-kcoreaddons-devel`, `kf6-kconfig-devel` (or distribution equivalents).

### Installing Build Dependencies

#### Fedora 44 & Fedora 45
```bash
sudo dnf install -y gcc-c++ cmake ninja-build \
  qt6-qtbase-devel qt6-qtdeclarative-devel \
  extra-cmake-modules kdecoration-devel kf6-kcoreaddons-devel kf6-kirigami \
  python3 python3-pytest python3-pillow python3-pyside6
```

#### Arch Linux
```bash
sudo pacman -S --needed base-devel cmake ninja \
  qt6-base qt6-declarative \
  extra-cmake-modules kdecoration kcoreaddons kirigami \
  python python-pytest python-pillow python-pyside6
```

---

## 2. Compiling the Native Style Plugin & Single-Source QML

```bash
# Clone the repository
git clone --branch v22.0.0 --depth 1 https://github.com/loofiboss-bit/NoxForge.git
cd NoxForge

# Configure build with Ninja
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DNOXFORGE_BUILD_KDECORATION=ON

# Compile all targets
cmake --build build
```

The compiled event-driven Qt 6 style plugin is emitted at:
`build/plugins/styles/libnoxforge6.so`

### Single-Source QML Generation (Schema 2 — 18 Targets)
In NoxForge 22.0.0, **18** QML variant targets across Graphite and Obsidian (LockScreen, SDDM, TabBox `main` + `Switcher`, Splash, Logout, `osd/Osd.qml`, `osd/OsdItem.qml`, `systemdialog/SystemDialog.qml`) are compiled from 9 canonical sources in `qml/shared/`:
```bash
python3 scripts/generate_design_system.py
```

### Deterministic Asset Generation (Pure-Python `.svgz`)
All visual assets (Duotone icons, Aurorae v2 frames, Plasma widget SVGs, scalable Wayland cursors, PNG24 wallpapers) are generated deterministically via `scripts/generate_visual_assets.py`. To guarantee bit-identical `.svgz` bytes across Ubuntu (`zlib`) and Fedora (`zlib-ng`), `canonical_gzip()` uses a pure-Python deterministic RFC 1951/1952 Fixed-Huffman LZ77 encoder.

---

## 3. Validation and tests

NoxForge enforces strict mechanical verification across all assets and binaries:

### 1. Repository validation
Validates design token parity (**Tokens Schema 18**), 18-target QML variant drift against `qml/shared/` (Schema 2), cross-platform `.svgz` determinism, PNG24 wallpaper bit depth, JSON/XML schemas, and asset counts:
```bash
python3 scripts/validate.py
```

### 2. Offscreen CTest suite
Runs offscreen tests evaluating widget painting (`CC_Dial`, `CC_MdiControls`, `CC_TitleBar`, `CC_Slider` ticks, `CC_SpinBox`, docks, rubberband, toolbars), `QFileSystemWatcher` accent cache refresh, 6-accent tinting (`activeSurfaceSelected`), and dynamic `QMenu` geometry:
```bash
QT_QPA_PLATFORM=offscreen ctest --test-dir build --output-on-failure
```

### 3. Python contract and regression tests
Run the Python tests for visual contracts, command-line tools, Doctor and packaging.
```bash
# Run the repository Python suite
python3 scripts/run_python_tests.py

# Target rolling release contracts
pytest tests/test_release_contract.py
```

### 4. Release Phase Gate Check
Verifies baseline diffs, RPM/SRPM size budgets, checksum convergence, and release integrity:
```bash
python3 scripts/release-check.py --skip-rpm
```

---

## 4. Testing the Unified Control Suite & Tools

Verify the Live Control Core CLI, Control Center v7 GUI, and opacity tools in-tree:

```bash
# Inspect CLI subcommands & status
python3 tools/noxforge-ctl --help
python3 tools/noxforge-ctl status

# Dry-run profile switch & 6-accent / wallpaper extraction
python3 tools/noxforge-ctl switch obsidian --dry-run
python3 tools/noxforge-ctl accent crimson --dry-run
python3 tools/noxforge-ctl accent ice --dry-run
python3 tools/noxforge-ctl accent --from-wallpaper --dry-run

# Test Named Presets & Fastfetch Kinetic Studio v2
python3 tools/noxforge-ctl preset list
python3 tools/noxforge-ctl fastfetch --status

# Test 25-app Ecosystem v4 status
python3 tools/noxforge-ctl ecosystem status

# Launch Control Center v7 GUI
python3 tools/control_center.py

# Test Opacity CLI utility
tools/noxforge-opacity --status
tools/noxforge-opacity --preset frost --dry-run
```

---

## 5. Staged Local Installation & Inspection

Test installing to a temporary staging root without affecting your active desktop:

```bash
# Install to local staging folder
DESTDIR="$PWD/stage" cmake --install build

# Inspect the staged filesystem using Doctor Schema 15
python3 tools/noxforge-doctor --root "$PWD/stage" --json

# Test repair dry-run on staged files
python3 tools/noxforge-doctor --root "$PWD/stage" --apply-sync graphite --dry-run
```

---

## 6. Building Release Bundles

Generate the complete set of v22.0.0 release packages (portable bundle, 12 modular KDE Store archives, and source tarball):

```bash
# Build portable archive (noxforge-22.0.0-portable.tar.xz)
./packaging/portable/build-portable.sh

# Build KDE Store modular component packages
python3 scripts/build_store_packages.py
```

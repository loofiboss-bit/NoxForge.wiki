# Building NoxForge 14.0.0 from Source & Developer Reference

This guide covers building NoxForge from source, running the test suites, verifying contracts, and assembling release packages.

---

## 1. System Requirements & Toolchain

To build the native Qt 6 style plugin and package all components, ensure the following dependencies are present:

* **C++ Compiler**: GCC 13+ or Clang 17+ with C++20 support.
* **Build System**: CMake 3.24+ and Ninja.
* **Qt 6 Libraries**: Qt 6.7+ (`Core`, `Gui`, `Widgets`, `Qml`, `Quick`).
* **Python Runtime**: Python 3.11+ (with `pytest` and `PySide6` for GUI tests).
* **KDE Development Headers**: `kf6-kcoreaddons-devel`, `kf6-kconfig-devel` (or distribution equivalents).

### Installing Build Dependencies

#### Fedora 44
```bash
sudo dnf install -y gcc-c++ cmake ninja-build \
  qt6-qtbase-devel qt6-qtdeclarative-devel \
  kf6-kcoreaddons-devel kf6-kconfig-devel \
  python3 python3-pytest python3-pyside6
```

#### Arch Linux
```bash
sudo pacman -S --needed base-devel cmake ninja \
  qt6-base qt6-declarative \
  kf6-kcoreaddons kf6-kconfig \
  python python-pytest python-pyside6
```

---

## 2. Compiling the Native Style Plugin

```bash
# Clone the repository
git clone https://github.com/loofiboss-bit/NoxForge.git
cd NoxForge

# Configure build with Ninja
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release

# Compile all targets
cmake --build build
```

The compiled runtime-adaptive Qt 6 style plugin will be emitted at:
`build/plugins/styles/libnoxforge6.so`

---

## 3. Running Validation & Test Suites

NoxForge enforces strict mechanical verification across all assets:

### 1. Master Repository Validation
Validates design token parity (Schema 10), XML/JSON schema consistency, lock screen QML contracts, and asset presence:
```bash
python3 scripts/validate.py
```

### 2. Offscreen CTest Suite
Executes headless offscreen test cases evaluating widget painting, state switches, dynamic QMenu sizing, and geometry:
```bash
ctest --test-dir build --output-on-failure
```

### 3. Contract Tests (Pytest)
Executes comprehensive regression and contract verification including v14 contracts:
```bash
# Run full suite
pytest tests/

# Target v14-specific contracts
pytest tests/test_v14_contracts.py
```

### 4. Release Phase Gate Check
Verifies baseline diffs and release integrity:
```bash
python3 scripts/release-check.py --skip-rpm
```

---

## 4. Testing the Unified Control Suite & Tools

Verify both the new unified CLI, Control Center GUI, and opacity tools in-tree:

```bash
# Test Unified Control CLI in-tree:
python3 tools/noxforge-ctl --status
python3 tools/noxforge-ctl --help

# Test dry-run profile switch:
python3 tools/noxforge-ctl switch obsidian --dry-run

# Test accent matrix adjustment:
python3 tools/noxforge-ctl accent cyan --dry-run

# Launch the unified 3-tab Qt 6 Control Center:
python3 tools/control_center.py

# Test Opacity CLI utility:
tools/noxforge-opacity --status
tools/noxforge-opacity --preset frost --dry-run

# Run legacy standalone opacity GUI:
python3 tools/opacity_gui.py
```

---

## 5. Staged Local Installation & Inspection

You can test installing to a temporary staging root without affecting your active desktop:

```bash
# Install to local staging folder
DESTDIR="$PWD/stage" cmake --install build

# Inspect the staged filesystem using the doctor (Schema 7)
python3 tools/noxforge-doctor --root "$PWD/stage" --json

# Test repair dry-run on staged files:
python3 tools/noxforge-doctor --root "$PWD/stage" --apply-sync graphite --dry-run
```

---

## 6. Building Release Bundles

To generate the complete set of release packages (portable bundle, store packages, and source tarball):

```bash
# Build portable archive (noxforge-14.0.0-portable.tar.xz):
./packaging/portable/build-portable.sh

# Build store modular component packages:
python3 scripts/build_store_packages.py
```

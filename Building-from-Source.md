# Building NoxForge 12.0.0 from Source & Developer Reference

This guide covers building NoxForge from source, running the test suites, and assembling release packages.

---

## 1. System Requirements & Toolchain

To build the native Qt 6 style plugin and package all components, ensure the following dependencies are present:

* **C++ Compiler**: GCC 13+ or Clang 17+ with C++20 support.
* **Build System**: CMake 3.24+ and Ninja.
* **Qt 6 Libraries**: Qt 6.7+ (`Core`, `Gui`, `Widgets`, `Qml`, `Quick`).
* **Python Runtime**: Python 3.11+ (with `pytest` for contract testing).
* **KDE Development Headers**: `kf6-kcoreaddons-devel`, `kf6-kconfig-devel` (or distribution equivalents).

### Installing Build Dependencies

#### Fedora 44
```bash
sudo dnf install -y gcc-c++ cmake ninja-build \
  qt6-qtbase-devel qt6-qtdeclarative-devel \
  kf6-kcoreaddons-devel kf6-kconfig-devel \
  python3 python3-pytest
```

#### Arch Linux
```bash
sudo pacman -S --needed base-devel cmake ninja \
  qt6-base qt6-declarative \
  kf6-kcoreaddons kf6-kconfig \
  python python-pytest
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

The compiled Qt 6 style plugin will be emitted at:
`build/src/style/libnoxforge6.so`

---

## 3. Running Validation & Test Suites

NoxForge enforces strict mechanical verification across all assets:

### 1. Master Repository Validation
Validates design token parity, XML/JSON schema consistency, and asset presence:
```bash
python3 scripts/validate.py
```

### 2. Offscreen CTest Suite
Executes 72 headless offscreen test cases evaluating widget painting, state switches, and geometry:
```bash
ctest --test-dir build --output-on-failure
```

### 3. Contract Tests (Pytest)
```bash
pytest tests/
```

### 4. Release Phase Gate Check
Verifies baseline diffs and release integrity:
```bash
python3 scripts/release-check.py --skip-rpm
```

---

## 4. Staged Local Installation & Inspection

You can test installing to a temporary staging root without affecting your active desktop:

```bash
# Install to local staging folder
DESTDIR="$PWD/stage" cmake --install build

# Inspect the staged filesystem using the doctor
python3 tools/noxforge-doctor --root "$PWD/stage" --json
```

---

## 5. Building Release Bundles

The repository provides automated scripts for creating distribution archives:

```bash
# Build portable archive and source bundles
python3 scripts/build.py --mode all --skip-tests

# Generate individual KDE Store KPackage archives
python3 scripts/build_store_packages.py
```

Generated distribution archives will be placed in the `dist/` directory, complete with cryptographic hashes recorded in `SHA256SUMS`. The published V12
artifact set is available from the [GitHub release](https://github.com/loofiboss-bit/NoxForge/releases/tag/v12.0.0).

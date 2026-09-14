# NoxForge 12.0.0 Doctor Manual

`noxforge-doctor` is the built-in diagnostic and health inspection CLI tool for NoxForge. It validates component discovery, file integrity, edition coherence, and active desktop configuration.

---

## 1. Design & Security Principles

* **Pure Read-Only Operations**: The doctor **never writes files, never modifies settings, never clears caches, never restarts processes, and never requests root/sudo privileges**.
* **Zero Host Contamination**: It can inspect your live running desktop or an isolated offline build tree via `--root`.
* **Standardized JSON Schema 5**: Provides rich, machine-readable JSON for automated continuous integration, provisioning scripts, ecosystem checks, and system health checks.

---

## 2. Command-Line Reference

```text
usage: noxforge-doctor [-h] [--root ROOT] [--json]

Inspect NoxForge without changing settings or files.

options:
  -h, --help   show this help message and exit
  --root ROOT  inspect an absolute staged or system root (default: /)
  --json       emit machine-readable JSON
```

### Invocations
```bash
# System installation (Fedora / Arch)
noxforge-doctor

# Portable user-local installation
"${XDG_DATA_HOME:-$HOME/.local/share}/noxforge/bin/noxforge-doctor"

# Emit JSON for automation or scripting
noxforge-doctor --json

# Audit a staged build directory or chroot root
noxforge-doctor --root /tmp/noxforge-stage --json
```

---

## 3. Interpreting Doctor Output

### Standard Text Report
Running `noxforge-doctor` on a healthy complete-system installation produces:

```text
NoxForge doctor: ok
Edition: complete-system (ok)
Login surface: plasmalogin (active, available)
Package: 12.0.0-1.fc44
Expected version: 12.0.0
  global-theme: found (10.1.0)
    effective: /usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge.desktop/metadata.json
  plasma-style: found (10.1.0)
    effective: /usr/share/plasma/desktoptheme/io.github.loofiboss.noxforge.desktop/metadata.json
  color-scheme: found
    effective: /usr/share/color-schemes/NoxForgeDark.colors
  aurorae: found (10.1.0)
    effective: /usr/share/aurorae/themes/io.github.loofiboss.noxforge.desktop/metadata.desktop
  icons: found
    effective: /usr/share/icons/NoxForge/index.theme
  cursors: found
    effective: /usr/share/icons/NoxForge-Cursors/index.theme
  sounds: found
    effective: /usr/share/sounds/NoxForge/index.theme
  wallpaper: found (10.1.0)
    effective: /usr/share/wallpapers/NoxForge/metadata.json
  kwin-switcher: found (10.1.0)
    effective: /usr/share/kwin/tabbox/io.github.loofiboss.noxforge.desktop/metadata.json
  qt-style: found
    discovered: /usr/lib64/qt6/plugins/styles/libnoxforge6.so
  gtk-themes: found
  syntax-themes: found
  vscode-themes: found
  terminal-themes: found
Active settings (read-only):
  aurorae: __aurorae__svg__io.github.loofiboss.noxforge.desktop
  colorScheme: NoxForgeDark
  cursorTheme: NoxForge-Cursors
  icons: NoxForge
  kwinSwitcher: io.github.loofiboss.noxforge.desktop
  plasmaStyle: io.github.loofiboss.noxforge.desktop
  qtStyle: NoxForge
Session: wayland, KDE=true, Wayland=present, scale-source=KScreen/KWin runtime
Next action: Installed edition is valid. Select NoxForge explicitly in System Settings if desired.
```

---

## 4. Diagnostic Issue Codes & Resolution

The doctor's `issues` array categorizes findings by code and severity:

| Issue Code | Severity | Root Cause | Recommended Action |
| :--- | :---: | :--- | :--- |
| **`missing-required`** | **Error** | A mandatory component for the detected edition is missing from disk. | Reinstall the package via DNF/pacman or rerun the portable installer. |
| **`duplicate-conflict`**| **Error** | Identical component name exists in both user and system paths, but file contents differ. | Delete the outdated copy using the corresponding uninstaller. |
| **`mixed-versions`** | **Error** | Components from differing NoxForge releases are installed simultaneously. | Update all components to the same release milestone. |
| **`duplicate-identical`**| **Warning** | Exact duplicate payload exists in both user and system paths. | Harmless, but one copy can be cleanly removed to save disk space. |
| **`metadata-unknown`** | **Info** | Component format (e.g. standard FreeDesktop cursor or sound index) does not include KDE JSON version metadata. | Normal; no action needed. |

---

## 5. Exit Codes & Automation

* **Exit Code `0`**: System is healthy (`ok`). All components required for the edition are discovered and valid.
* **Exit Code `1`**: Action required (`error`). One or more critical issues (such as `missing-required`, `duplicate-conflict`, or `mixed-versions`) were detected.

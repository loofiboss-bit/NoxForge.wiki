# NoxForge 13.0.2 Doctor Manual

`noxforge-doctor` is the built-in diagnostic and health inspection CLI tool for NoxForge. It validates component discovery, file integrity, edition coherence, active desktop configuration, and palette synchronization.

---

## 1. Design & Security Principles

* **Pure Read-Only Operations**: The doctor **never writes files, never modifies settings, never clears caches, never restarts processes, and never requests root/sudo privileges**.
* **Zero Host Contamination**: It can inspect your live running desktop or an isolated offline build tree via `--root`.
* **Standardized JSON Schema 6**: Provides rich, machine-readable JSON for automated continuous integration, provisioning scripts, ecosystem audits, and system health checks.
* **Palette Synchronization Tracking**: Verifies whether active desktop surfaces (Color Scheme, Plasma Style, Aurorae, Splash, and Wallpapers) match either the Standard Graphite or Obsidian OLED profile.
* **Customization Awareness**: Distinguishes user opacity overrides created by `noxforge-opacity` (`[info: duplicate-customized]`) from conflicting package versions, keeping edition status healthy.

---

## 2. Command-Line Reference

```text
usage: noxforge-doctor [-h] [--root ROOT] [--json] [--remediation-plan]

Inspect NoxForge without changing settings or files.

options:
  -h, --help            show this help message and exit
  --root ROOT           inspect an absolute staged or system root (default: /)
  --json                emit machine-readable JSON
  --remediation-plan    print non-destructive suggested shell remediation commands
```

### Invocations
```bash
# System installation (Fedora / Arch)
noxforge-doctor

# Portable user-local installation
"${XDG_DATA_HOME:-$HOME/.local/share}/noxforge/bin/noxforge-doctor"

# Emit JSON for automation or scripting
noxforge-doctor --json

# Emit non-destructive remediation suggestions
noxforge-doctor --remediation-plan

# Audit a staged build directory or chroot root
noxforge-doctor --root /tmp/noxforge-stage --json
```

---

## 3. Interpreting Doctor Output (Schema 6)

### Standard Text Report
Running `noxforge-doctor` on a healthy complete-system installation produces:

```text
NoxForge doctor: ok
Edition: complete-system (ok)
Login surface: plasmalogin (active, available)
Palette synchronization: synchronized (standard)
Package: 13.0.2-1.fc44
Expected version: 13.0.2
  global-theme: found (13.0.2)
    effective: /usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge.desktop/metadata.json
  global-theme-obsidian: found (13.0.2)
    effective: /usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge.obsidian.desktop/metadata.json
  plasma-style: found (13.0.2)
    effective: /usr/share/plasma/desktoptheme/io.github.loofiboss.noxforge.desktop/metadata.json
  plasma-style-obsidian: found (13.0.2)
    effective: /usr/share/plasma/desktoptheme/io.github.loofiboss.noxforge.obsidian.desktop/metadata.json
  color-scheme: found
    effective: /usr/share/color-schemes/NoxForgeDark.colors
  color-scheme-obsidian: found
    effective: /usr/share/color-schemes/NoxForgeObsidian.colors
  aurorae: found (13.0.2)
    effective: /usr/share/aurorae/themes/io.github.loofiboss.noxforge.desktop/metadata.desktop
  aurorae-obsidian: found (13.0.2)
    effective: /usr/share/aurorae/themes/io.github.loofiboss.noxforge.obsidian.desktop/metadata.desktop
  icons: found
    effective: /usr/share/icons/NoxForge/index.theme
  cursors: found
    effective: /usr/share/icons/NoxForge-Cursors/index.theme
  sounds: found
    effective: /usr/share/sounds/NoxForge/index.theme
  wallpaper: found (13.0.2)
    effective: /usr/share/wallpapers/NoxForge/metadata.json
  kwin-switcher: found (13.0.2)
    effective: /usr/share/kwin/tabbox/io.github.loofiboss.noxforge.desktop/metadata.json
  qt-style: found
    discovered: /usr/lib64/qt6/plugins/styles/libnoxforge6.so
  sddm: found (13.0.2)
  sddm-obsidian: found (13.0.2)
  opacity-configurator: found (13.0.2)
    effective: /usr/bin/noxforge-opacity
  gtk-themes: found
  syntax-themes: found
  vscode-themes: found
  neovim-themes: found
  helix-themes: found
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
| **`duplicate-conflict`** | **Warning** | Differing component payload found in user directory shadowing system installation. | Run uninstaller script `./scripts/uninstall.sh --user` to clear conflicting user copies. |
| **`duplicate-customized`**| **Info** | User-customized opacity SVG found in `$XDG_DATA_HOME` generated by `noxforge-opacity`. | No action needed; edition status remains `ok`. To revert, run `noxforge-opacity --reset`. |
| **`palette-desynchronization`**| **Warning** | Active desktop surfaces mix Graphite and Obsidian selections. | Run `noxforge-doctor --remediation-plan` to view CLI commands for aligning surfaces to either palette. |
| **`duplicate-identical`**| **Info** | Identical payload present in both user and system data directories. | Informational only; user copy cleanly shadows system copy. |
| **`mixed-versions`** | **Warning** | Installed components carry disparate release version tags. | Upgrade all components to version 13.0.2 to ensure token consistency. |

---

## 5. Non-Destructive Remediation Plan

When invoked with `--remediation-plan`, the doctor prints actionable shell commands tailored to the detected issues. It **never executes these commands automatically**:

```bash
noxforge-doctor --remediation-plan
```

Example remediation output for palette desynchronization:
```text
Suggested remediation plan (review before executing):
  # To align active desktop to Standard Graphite palette:
  kwriteconfig6 --file kdeglobals --group General --key ColorScheme NoxForgeDark
  kwriteconfig6 --file plasmarc --group Theme --key name io.github.loofiboss.noxforge.desktop

  # Or to align active desktop to True Obsidian OLED palette:
  kwriteconfig6 --file kdeglobals --group General --key ColorScheme NoxForgeObsidian
  kwriteconfig6 --file plasmarc --group Theme --key name io.github.loofiboss.noxforge.obsidian.desktop
```

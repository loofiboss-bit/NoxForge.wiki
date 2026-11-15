# NoxForge 20.0.0 Doctor Manual (Schema 13)

`noxforge-doctor` is the built-in diagnostic and health inspection CLI tool for NoxForge. It validates component discovery, file integrity, edition coherence, active desktop configuration, palette synchronization, Kinetic multi-level icon matrices and animated sprites, QML variant drift, reduced motion compliance, custom accent contrast, and developer ecosystem alignment.

---

## 1. Design & Security Principles

* **Pure Read-Only Operations**: The doctor **never writes files, never modifies settings, never clears caches, never restarts processes, and never requests root/sudo privileges** (unless `--apply-sync` is explicitly invoked by the user to align user-level KDE configs).
* **Zero Host Contamination**: It can inspect your live running desktop or an isolated offline build tree via `--root`.
* **Standardized JSON Schema 13**: Provides rich, machine-readable JSON for automated continuous integration, provisioning scripts, ecosystem audits, and system health checks. Top-level objects include `edition`, `loginSurface`, `paletteSynchronization`, `iconLevelMatrix`, `animations`, `unionStyleStatus`, `waylandCompositor`, `qmlVariantDrift`, `reducedMotion`, `customAccentContrast`, `faceAuthApi`, `ecosystem`, `versionCoherence`, `criticalIcons`, and `iconAdaptation`.
* **QML Variant Drift Detection**: Audits all 12 generated QML variant files (Lock Screen, SDDM, TabBox main & Switcher, Splash, Logout) against canonical templates in `qml/shared/` under Schema 2.
* **Palette Synchronization Tracking**: Verifies whether active desktop surfaces (Color Scheme, Plasma Style, Aurorae, TabBox, Splash, Lock Screen, and Wallpapers) match either the Standard Graphite or Obsidian OLED profile.
* **Automated Non-Destructive Alignment**: Introduces `--apply-sync [graphite|obsidian]` to automatically align desynchronized desktop surfaces without modifying root or package files.
* **Customization Awareness**: Distinguishes user opacity overrides created by `noxforge-opacity` or Control Center (`[info: duplicate-customized]`) from conflicting package versions, keeping edition status healthy.

---

## 2. Command-Line Reference

```text
usage: noxforge-doctor [-h] [--root ROOT] [--json] [--remediation-plan]
                       [--apply-sync {graphite,obsidian}]

Inspect NoxForge without changing settings or files.

options:
  -h, --help            show this help message and exit
  --root ROOT           inspect an absolute staged or system root (default: /)
  --json                emit machine-readable JSON
  --remediation-plan    print non-destructive suggested shell remediation commands
  --apply-sync {graphite,obsidian}
                        non-destructively align active desktop configuration to the designated palette
```

### Invocations
```bash
# System installation (Fedora / Arch)
noxforge-doctor

# Or via unified CLI
noxforge-ctl doctor

# Portable user-local installation
"${XDG_DATA_HOME:-$HOME/.local/share}/noxforge/bin/noxforge-doctor"

# Emit Schema 13 JSON for automation or scripting
noxforge-doctor --json

# Align desktop surfaces to Obsidian OLED
noxforge-doctor --apply-sync obsidian

# Align desktop surfaces to Standard Graphite
noxforge-doctor --apply-sync graphite

# Emit non-destructive remediation suggestions
noxforge-doctor --remediation-plan

# Audit a staged build directory or chroot root
noxforge-doctor --root /tmp/noxforge-stage --json
```

---

## 3. Interpreting Doctor Output (Schema 13)

### Standard Text Report
Running `noxforge-doctor` on a healthy complete-system installation produces:

```text
NoxForge doctor: ok
Edition: complete-system (ok)
Login surface: plasmalogin (active, available)
Palette synchronization: synchronized (standard)
Package: 20.0.0-1.fc44
Expected version: 20.0.0
  global-theme: found (20.0.0)
    effective: /usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge.desktop/metadata.json
  global-theme-obsidian: found (20.0.0)
    effective: /usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge.obsidian.desktop/metadata.json
  lockscreen: found
    effective: /usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge.desktop/contents/lockscreen/LockScreen.qml
  lockscreen-obsidian: found
    effective: /usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge.obsidian.desktop/contents/lockscreen/LockScreen.qml
  plasma-style: found (20.0.0)
    effective: /usr/share/plasma/desktoptheme/io.github.loofiboss.noxforge.desktop/metadata.json
  plasma-style-obsidian: found (20.0.0)
    effective: /usr/share/plasma/desktoptheme/io.github.loofiboss.noxforge.obsidian.desktop/metadata.json
  color-scheme: found
    effective: /usr/share/color-schemes/NoxForgeDark.colors
  color-scheme-obsidian: found
    effective: /usr/share/color-schemes/NoxForgeObsidian.colors
  aurorae: found (20.0.0)
    effective: /usr/share/aurorae/themes/io.github.loofiboss.noxforge.desktop/metadata.desktop
  aurorae-obsidian: found (20.0.0)
    effective: /usr/share/aurorae/themes/io.github.loofiboss.noxforge.obsidian.desktop/metadata.desktop
  icons: found
    effective: /usr/share/icons/NoxForge/index.theme
  cursors: found
    effective: /usr/share/icons/NoxForge-Cursors/index.theme
  sounds: found
    effective: /usr/share/sounds/NoxForge/index.theme
  wallpaper: found (20.0.0)
    effective: /usr/share/wallpapers/NoxForge/metadata.json
  kwin-switcher: found (20.0.0)
    effective: /usr/share/kwin/tabbox/io.github.loofiboss.noxforge.desktop/metadata.json
  kwin-switcher-obsidian: found (20.0.0)
    effective: /usr/share/kwin/tabbox/io.github.loofiboss.noxforge.obsidian.desktop/metadata.json
  qt-style: found
    discovered: /usr/lib64/qt6/plugins/styles/libnoxforge6.so
  sddm: found (20.0.0)
  sddm-obsidian: found (20.0.0)
  control-suite: found (20.0.0)
    effective: /usr/bin/noxforge-ctl
  opacity-configurator: found (20.0.0)
    effective: /usr/bin/noxforge-opacity
  gtk-themes: found
  syntax-themes: found
  browser-firefox: found
  editor-zed: found
  editor-zed-obsidian: found
  vscode-themes: found
  neovim-themes: found
  helix-themes: found
  terminal-btop: found
  terminal-btop-obsidian: found
  shell-starship: found
  tools-fastfetch: found
Active settings (read-only):
  aurorae: __aurorae__svg__io.github.loofiboss.noxforge.desktop
  colorScheme: NoxForgeDark
  cursorTheme: NoxForge-Cursors
  icons: NoxForge
  kwinSwitcher: io.github.loofiboss.noxforge.desktop
  plasmaStyle: io.github.loofiboss.noxforge.desktop
  qtStyle: NoxForge
Diagnostics (Schema 13):
  qmlVariantDrift: synchronized (12 targets verified)
  reducedMotion: respect-system (durationFactor=1.0)
  customAccentContrast: not-applicable (preset lime active)
  faceAuthApi: sddm=absent, kscreenlocker=absent (clean password fallback)
  ecosystem: 13 tools inspected
Session: wayland, KDE=true, Wayland=present, scale-source=KScreen/KWin runtime
Next action: Installed edition is valid. Select NoxForge explicitly in System Settings or via `noxforge-ctl switch` if desired.
```

---

## 4. Diagnostic Issue Codes & Resolution

The doctor's `issues` array categorizes findings by code and severity:

| Issue Code | Severity | Root Cause | Recommended Action |
| :--- | :---: | :--- | :--- |
| **`missing-required`** | **Error** | A mandatory component for the detected edition is missing from disk. | Reinstall the package via DNF/pacman or rerun the portable installer. |
| **`mixed-versions`** | **Error** | Installed component versions disagree with each other or the installed VERSION marker. | Upgrade all components to version 20.0.0 to ensure token consistency. |
| **`version-incoherence`** | **Warning** | Divergent legacy copies detected across component roots. | Remove shadowed older copies or align installation directories. |
| **`qml-variant-drift`** | **Warning** | Generated QML variant differs from canonical shared template in `qml/shared/`. | Regenerate variants (`scripts/generate_design_system.py`) or reinstall package. |
| **`custom-accent-low-contrast`**| **Warning**| Active custom accent fails WCAG AA (4.5:1) minimum contrast against dark surfaces. | Select a brighter accent hex using `noxforge-ctl accent custom '#HEX'`. |
| **`duplicate-conflict`** | **Warning** | Differing component payload found in user directory shadowing system installation. | Run uninstaller script `./scripts/uninstall.sh --user` to clear conflicting user copies. |
| **`duplicate-customized`**| **Info** | User-customized opacity SVG found in `$XDG_DATA_HOME` generated by `noxforge-opacity`. | No action needed; edition status remains `ok`. To revert, run `noxforge-ctl opacity --reset`. |
| **`palette-desynchronization`**| **Warning** | Active desktop surfaces mix Graphite and Obsidian selections. | Run `noxforge-doctor --apply-sync [graphite\|obsidian]` or `noxforge-ctl switch [graphite\|obsidian]`. |
| **`duplicate-identical`**| **Info** | Identical payload present in both user and system data directories. | Informational only; user copy cleanly shadows system copy. |

---

## 5. Non-Destructive Alignment & Remediation

In Schema 13, resolving misaligned palettes can be performed in one non-destructive command:

```bash
# Automatically align all desktop surfaces to Obsidian OLED:
noxforge-doctor --apply-sync obsidian

# Or align all surfaces to Standard Graphite:
noxforge-doctor --apply-sync graphite
```

Alternatively, print suggested shell commands without executing them:
```bash
noxforge-doctor --remediation-plan
```

Example remediation plan output:
```text
Suggested remediation plan (review before executing):
  # To align active desktop to Standard Graphite palette:
  kwriteconfig6 --file kdeglobals --group General --key ColorScheme NoxForgeDark
  kwriteconfig6 --file plasmarc --group Theme --key name io.github.loofiboss.noxforge.desktop
  kwriteconfig6 --file kwinrc --group org.kde.kdecoration2 --key theme __aurorae__svg__io.github.loofiboss.noxforge.desktop
  kwriteconfig6 --file kwinrc --group TabBox --key LayoutName io.github.loofiboss.noxforge.desktop

  # Or to align active desktop to True Obsidian OLED palette:
  kwriteconfig6 --file kdeglobals --group General --key ColorScheme NoxForgeObsidian
  kwriteconfig6 --file plasmarc --group Theme --key name io.github.loofiboss.noxforge.obsidian.desktop
  kwriteconfig6 --file kwinrc --group org.kde.kdecoration2 --key theme __aurorae__svg__io.github.loofiboss.noxforge.obsidian.desktop
  kwriteconfig6 --file kwinrc --group TabBox --key LayoutName io.github.loofiboss.noxforge.obsidian.desktop
```

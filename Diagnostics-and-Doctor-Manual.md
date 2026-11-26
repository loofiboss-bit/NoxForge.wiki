# NoxForge 21.0.0 Doctor Manual (Schema 14)

`noxforge-doctor` is the built-in diagnostic and health inspection CLI for NoxForge. In **v21.0.0 (Schema 14)**, it eliminates silent fallbacks and adds honest live-runtime checks for Qt 6 style loadability, KWin blur state, GTK CSS import integrity, Flatpak icon/cursor sandbox overrides, diurnal timer status, all **18** single-source QML variants, and **25** Ecosystem v4 applications.

---

## 1. Design & Security Principles

* **Pure Read-Only Operations**: The doctor **never writes files, modifies settings, clears caches, restarts processes, or requests root privileges** unless `--apply-sync` is explicitly invoked to align user-level KDE configs.
* **Honest Reporting (Schema 14)**: Removes blind `metadata_version` fallbacks—version numbers are reported strictly from verified on-disk component metadata, and plugin loadability (`qtStyleLoadable`) verifies that `libnoxforge6.so` is genuinely discoverable and loadable.
* **Zero Host Contamination**: Inspects either your live Wayland session or an offline staged/chroot root via `--root`.
* **Standardized JSON Schema 14**: Machine-readable JSON output for CI, packaging verification, and Control Center v6. Key top-level sections include:
  * Core & Edition: `status`, `schemaVersion` (`14`), `edition`, `expectedVersion`, `packageVersion`, `versionCoherence`, `noxforgeCoreStatus`, `loginSurface`, `paletteSynchronization`.
  * **New in Schema 14**: `qtStyleLoadable`, `kwinBlurStatus`, `gtkImportIntegrity`, `flatpakIconAccess` (`themes`, `icons`, `cursors`, `gtk`), `dayNightTimerStatus`.
  * Assets & Runtime: `qmlVariantDrift` (**18 targets**), `iconLevelMatrix`, `criticalIcons`, `iconAdaptation`, `unionStyleStatus`, `gtkChainStatus`, `waylandCompositor`, `reducedMotion`, `customAccentContrast`, `faceAuthApi`, `ecosystem`, `ecosystemState`.
* **Customization Awareness**: Distinguishes valid user opacity overrides written by `noxforge-opacity` / Control Center v6 (`[info: duplicate-customized]`) from version conflicts, keeping edition status `ok`.

---

## 2. Command-Line Reference

```text
usage: noxforge-doctor [-h] [--root ROOT] [--json] [--remediation-plan]
                       [--apply-sync {graphite,obsidian}]

Inspect NoxForge without changing settings or files.

options:
  -h, --help            show this help message and exit
  --root ROOT           inspect an absolute staged or system root (default: /)
  --json                emit machine-readable JSON (Schema 14)
  --remediation-plan    print non-destructive suggested shell remediation commands
  --apply-sync {graphite,obsidian}
                        non-destructively align active desktop configuration to the designated palette
```

### Common Invocations
```bash
# System installation (Fedora / Arch)
noxforge-doctor

# Via unified CLI
noxforge-ctl doctor

# Portable user-local installation
"${XDG_DATA_HOME:-$HOME/.local/share}/noxforge/bin/noxforge-doctor"

# Emit Schema 14 JSON for automation or issue reports
noxforge-doctor --json

# Align desktop surfaces to Obsidian OLED or Standard Graphite
noxforge-doctor --apply-sync obsidian
noxforge-doctor --apply-sync graphite

# Print suggested commands without executing them
noxforge-doctor --remediation-plan

# Audit a staged build directory or chroot root
noxforge-doctor --root /tmp/noxforge-stage --json
```

---

## 3. Interpreting Doctor Output (Schema 14)

### Standard Text Report
Running `noxforge-doctor` on a healthy complete-system installation produces:

```text
NoxForge doctor: ok
Edition: complete-system (ok)
Login surface: plasmalogin (active, available)
Palette synchronization: synchronized (standard)
Package: 21.0.0-1.fc45
Expected version: 21.0.0
  global-theme: found (21.0.0)
    effective: /usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge.desktop/metadata.json
  global-theme-obsidian: found (21.0.0)
    effective: /usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge.obsidian.desktop/metadata.json
  lockscreen: found
    effective: /usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge.desktop/contents/lockscreen/LockScreen.qml
  lockscreen-obsidian: found
    effective: /usr/share/plasma/look-and-feel/io.github.loofiboss.noxforge.obsidian.desktop/contents/lockscreen/LockScreen.qml
  plasma-style: found (21.0.0)
    effective: /usr/share/plasma/desktoptheme/io.github.loofiboss.noxforge.desktop/metadata.json
  plasma-style-obsidian: found (21.0.0)
    effective: /usr/share/plasma/desktoptheme/io.github.loofiboss.noxforge.obsidian.desktop/metadata.json
  color-scheme: found
    effective: /usr/share/color-schemes/NoxForgeDark.colors
  color-scheme-obsidian: found
    effective: /usr/share/color-schemes/NoxForgeObsidian.colors
  aurorae: found (21.0.0)
    effective: /usr/share/aurorae/themes/io.github.loofiboss.noxforge.desktop/metadata.json
  aurorae-obsidian: found (21.0.0)
    effective: /usr/share/aurorae/themes/io.github.loofiboss.noxforge.obsidian.desktop/metadata.json
  icons: found
    effective: /usr/share/icons/NoxForge/index.theme
  cursors: found
    effective: /usr/share/icons/NoxForge-Cursors/index.theme
  sounds: found
    effective: /usr/share/sounds/NoxForge/index.theme
  wallpaper: found (21.0.0)
    effective: /usr/share/wallpapers/NoxForge/metadata.json
  kwin-switcher: found (21.0.0)
    effective: /usr/share/kwin/tabbox/io.github.loofiboss.noxforge.desktop/metadata.json
  kwin-switcher-obsidian: found (21.0.0)
    effective: /usr/share/kwin/tabbox/io.github.loofiboss.noxforge.obsidian.desktop/metadata.json
  qt-style: found
    discovered: /usr/lib64/qt6/plugins/styles/libnoxforge6.so
  sddm: found (21.0.0)
  sddm-obsidian: found (21.0.0)
  control-suite: found (21.0.0)
    effective: /usr/bin/noxforge-ctl
  opacity-configurator: found (21.0.0)
    effective: /usr/bin/noxforge-opacity
Diagnostics (Schema 14):
  qmlVariantDrift: ok (18 targets verified)
  qtStyleLoadable: ok (loadable=true)
  kwinBlurStatus: ok (blurEnabled=true)
  gtkImportIntegrity: ok (checked=2, brokenImports=0)
  flatpakIconAccess: ok (themes=true, icons=true, cursors=true, gtk=true)
  dayNightTimerStatus: inactive (manual control)
  reducedMotion: respect-system (durationFactor=1.0)
  customAccentContrast: not-applicable (preset lime active)
  faceAuthApi: sddm=absent, kscreenlocker=absent (clean password fallback)
  ecosystem: 25 tools supported
Session: wayland, KDE=true, Wayland=present, scale-source=KScreen/KWin runtime
Next action: Installed edition is valid. Select NoxForge explicitly in System Settings or via `noxforge-ctl switch` if desired.
```

---

## 4. Schema 14 Honest Runtime Checks

| Check Field | What It Verifies | Healthy Value |
| :--- | :--- | :--- |
| **`qtStyleLoadable`** | Confirms `libnoxforge6.so` exists in Qt 6 plugin paths and can be loaded cleanly without ABI mismatch. | `status: "ok"`, `loadable: true` |
| **`kwinBlurStatus`** | Inspects KWin compositor blur plugin state and configured strength/noise parameters. | `status: "ok"`, `blurEnabled: true` |
| **`gtkImportIntegrity`** | Parses `~/.config/gtk-3.0/gtk.css` and `~/.config/gtk-4.0/gtk.css` to ensure `@import` targets exist on disk with zero dangling references. | `status: "ok"`, `brokenImports: []` |
| **`flatpakIconAccess`** | Audits user Flatpak overrides for read-only access to `themes`, `icons`, `cursors`, and `gtk-3.0`/`gtk-4.0`. | `themes/icons/cursors/gtk: true` |
| **`dayNightTimerStatus`** | Inspects `noxforge-schedule.service` / `noxforge-schedule.timer` presence and systemd user active state. | `active` or `inactive` |
| **`qmlVariantDrift`** | Compares all **18** generated QML variants (LockScreen, SDDM, TabBox, Splash, Logout, OSD, SystemDialog × Graphite/Obsidian) against `qml/shared/`. | `checked: 18`, `drift: []` |

---

## 5. Diagnostic Issue Codes & Resolution

| Issue Code | Severity | Root Cause | Recommended Action |
| :--- | :---: | :--- | :--- |
| **`missing-required`** | **Error** | A mandatory component for the detected edition is missing from disk. | Reinstall via `dnf` / `pacman` or rerun `./scripts/install.sh --user`. |
| **`mixed-versions`** | **Error** | Installed component versions disagree with each other or the installed VERSION marker. | Upgrade all components to `21.0.0` (clear stale user overrides with `./scripts/uninstall.sh --user`). |
| **`version-incoherence`** | **Warning** | Divergent copies detected across component roots. | Remove shadowed user copies or align installation directories. |
| **`qml-variant-drift`** | **Warning** | One of the 18 generated QML variants differs from `qml/shared/`. | Regenerate (`python3 scripts/compile_qml_variants.py`) or reinstall package. |
| **`custom-accent-low-contrast`** | **Warning** | Active custom accent fails WCAG AA (4.5:1) contrast on Graphite or Obsidian. | Choose a higher-contrast hex via `noxforge-ctl accent custom '#HEX'`. |
| **`broken-gtk-import`** | **Warning** | `@import` inside `~/.config/gtk-3.0/gtk.css` or `gtk-4.0/gtk.css` points to a missing file. | Run `noxforge-ctl sync` to rewrite clean GTK imports. |
| **`duplicate-conflict`** | **Warning** | Differing component payload in `~/.local/share/` shadows `/usr/share/`. | Run `./scripts/uninstall.sh --user` so Plasma loads the system v21 package. |
| **`duplicate-customized`** | **Info** | User opacity override in `$XDG_DATA_HOME` created by `noxforge-opacity`. | Informational; edition stays `ok`. Revert anytime with `noxforge-ctl opacity --reset`. |
| **`palette-desynchronization`** | **Warning** | Active desktop surfaces mix Graphite and Obsidian selections. | Run `noxforge-doctor --apply-sync [graphite\|obsidian]` or `noxforge-ctl switch`. |
| **`duplicate-identical`** | **Info** | Identical payload present in both user and system roots. | Benign; user copy cleanly matches system copy. |

---

## 6. Non-Destructive Alignment & Remediation

Resolve misaligned surfaces in one command without touching system files:

```bash
# Automatically align all desktop surfaces to Obsidian OLED:
noxforge-doctor --apply-sync obsidian

# Or align all surfaces to Standard Graphite:
noxforge-doctor --apply-sync graphite

# Preview suggested shell commands without executing them:
noxforge-doctor --remediation-plan
```

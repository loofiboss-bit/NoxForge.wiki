# Troubleshooting & Frequently Asked Questions

This section addresses common scenarios, system behaviors, and resolutions when working with NoxForge.

---

## Frequently Asked Questions

### 1. Why didn't the theme apply automatically after installing the package?
**Answer**: This is a core safety feature. Linux package managers (like DNF or pacman) run as root and should never modify a user's personal desktop environment or home directory without consent. Installing NoxForge places the component files into standard KDE directories. You can activate them instantly in **System Settings** or with one CLI command:
```bash
noxforge-ctl switch graphite   # or obsidian
```

---

### 2. How do I switch between Graphite and Obsidian, or change accent colors across all apps?
**Answer**: 
NoxForge 19.0.0 provides the Unified Control Suite for atomic switching:
* **Switch Profile**:
  ```bash
  noxforge-ctl switch obsidian   # switches Global Theme, Aurorae, TabBox, Color Scheme, Wallpaper, Lock Screen
  ```
* **Switch Accent**:
  ```bash
  noxforge-ctl accent cyan       # updates kdeglobals, libnoxforge6, terminal themes, and GTK 3/4 CSS
  # Or custom hex:
  noxforge-ctl accent custom --hex "#38BDF8"
  ```
* **Interactive GUI**:
  Launch the 5-tab Qt 6 Control Center:
  ```bash
  noxforge-ctl gui
  ```

---

### 3. My transparency changes via `noxforge-ctl opacity` aren't visible or look unblurred
**Answer**:
1. **Compositor Blur Disabled**: Transparency requires KDE's Blur effect to produce frosted glass.
   * Open **System Settings** → **Window Management** (or **Workspace Behavior**) → **Desktop Effects**.
   * Ensure **Blur** is checked and active.
2. **Stale SVG Cache**: If Plasma fails to reload SVG pixmaps immediately:
   ```bash
   rm -f ~/.cache/plasma_theme_*.kcache ~/.cache/plasma-svgelements-*
   # Refresh Plasma shell
   qdbus org.kde.plasmashell /PlasmaShell org.kde.PlasmaShell.refreshTheme 2>/dev/null || true
   ```
3. **Reset**: To restore factory opacity at any time:
   ```bash
   noxforge-ctl opacity --reset
   # Or legacy tool:
   noxforge-opacity --reset
   ```

---

### 4. How do I resolve `palette-desynchronization` reported by `noxforge-doctor`?
**Answer**:
* **Cause**: You have mixed selections between the standard Graphite palette and the Obsidian OLED palette (e.g. using `NoxForgeDark` color scheme with `io.github.loofiboss.noxforge.obsidian.desktop` Plasma Style or TabBox).
* **Resolution (Doctor Schema 12 Automatic Repair)**:
  Run the doctor with `--apply-sync`:
  ```bash
  # Converge all surfaces to Graphite:
  noxforge-doctor --apply-sync graphite

  # Or converge all surfaces to Obsidian:
  noxforge-doctor --apply-sync obsidian
  ```
  You can also preview the actions first:
  ```bash
  noxforge-doctor --apply-sync obsidian --dry-run
  ```
* **Alternative CLI switch**:
  ```bash
  noxforge-ctl switch obsidian
  ```

---

### 5. `noxforge-doctor` reports `[info: duplicate-customized]` — is my system broken?
**Answer**:
* **No, your system is completely healthy!**
* When you run `noxforge-ctl opacity` (or `noxforge-opacity`), it writes customized theme SVGs to your user directory (`~/.local/share/plasma/desktoptheme/`) so that system files in `/usr/share/` remain pristine and pass package verification (`rpm -V`).
* Doctor Schema 12 recognizes these customized user SVGs, labels them `duplicate-customized` (informational), and keeps your overall edition status as **`ok`**. It also self-heals any orphaned empty override directories.

---

### 6. How does Day/Night scheduling work, and how do I configure or disable it?
**Answer**:
* NoxForge 19.0.0 includes an automated diurnal schedule managed via a user systemd timer (`noxforge-schedule.timer`).
* **Enable / Configure**:
  ```bash
  # Enable with custom day/night settings:
  noxforge-ctl schedule --enable --day-palette graphite --day-accent lime --day-time 07:00 \
                         --night-palette obsidian --night-accent cyan --night-time 19:00
  ```
* **Check Status**:
  ```bash
  noxforge-ctl schedule --status
  ```
* **Disable Schedule**:
  ```bash
  noxforge-ctl schedule --disable
  ```
  This immediately stops and masks the user systemd timer and removes `~/.config/noxforge/schedule.json`.

---

### 7. System Settings does not refresh or show newly installed components
**Answer**: KDE Plasma maintains an internal cache (`ksycoca6`) for themes, icons, and service desktop files.
* Close and re-open **System Settings**.
* If components still do not appear, refresh the cache in terminal:
  ```bash
  kbuildsycoca6 --noincremental
  ```
* In rare cases, logging out of your session and logging back in will force KWin and Plasma to re-index all `$XDG_DATA_DIRS`.

---

### 8. My login screen didn't change after installing on Fedora 44 and Fedora 45
**Answer**: Fedora 44 and Fedora 45 uses **Plasma Login Manager (PLM)** by default. Upstream PLM does not support third-party custom QML greeters and NoxForge does not modify root configuration files automatically.
* To apply the NoxForge login aesthetic:
  1. Open **System Settings** → **Colors & Themes** → **Login Screen**.
  2. Select the installed **NoxForge Quiet** wallpaper at:
     `/usr/share/wallpapers/NoxForge-Quiet/contents/images/1920x1080.png` (or **NoxForge Obsidian**).
  3. Click **Apply**.
* Note: The **Lock Screen** (`kscreenlocker`) *does* fully support NoxForge native QML lock screens in Plasma 6 / Wayland! When you apply the Global Theme or run `noxforge-ctl switch`, the lock screen is applied automatically.

---

### 9. `noxforge-doctor` reports a "mixed" edition state
**Answer**: If your report contains:
```text
Edition: mixed (action-required)
Issue: widgetStyle=NoxForge is active but native plugin is not discovered.
```
* **Cause**: You configured KDE's Application Style to `NoxForge`, but you are running a portable or Store installation that does not include the root C++ plugin (`libnoxforge6.so`).
* **Resolution**:
  * Either open **System Settings** → **Application Style** and select **Breeze**;
  * Or install the **Complete System Edition** via DNF or pacman.

---

### 10. What should I do if the doctor reports `duplicate-conflict`?
**Answer**:
* **Cause**: You have an older version of NoxForge installed in your user directory (`~/.local/share/`) and a newer version installed in the system directory (`/usr/share/`). Because user paths take priority, Plasma is loading the outdated user copy.
* **Resolution**:
  Run the uninstaller to clear the user directory:
  ```bash
  ./scripts/uninstall.sh --user
  ```
  Once removed, Plasma will cleanly load the system version from `/usr/share/`.

---

### 11. How do I enable NoxForge themes in Flatpak applications?
**Answer**:
By default, sandboxed Flatpaks cannot access host theme directories. Run:
```bash
flatpak override --user --filesystem=xdg-data/themes:ro
```
This grants Flatpak applications read-only access to `/usr/share/themes/` and `~/.local/share/themes/`.

---

### 12. Does NoxForge support X11?
**Answer**: NoxForge is built and tested specifically for **Wayland**. While static files (such as colors, icons, and Aurorae window frames) may render under X11, modern features—including fractional scaling, cursor hotspot precision, kinetic lock screens, and fluid motion transitions—are targeted exclusively for Wayland compositors.

---

### 13. Why didn't NoxForge change my panel or widget layout?
**Answer**: NoxForge preserves your customized workflow. Applying the Global Theme will not overwrite, reorder, or delete your panels or widgets unless you explicitly check the option **"Desktop and window layout"** in the Global Theme dialog.

---

### 14. How do I verify that installed files haven't been tampered with?
* On **Fedora**: Run `rpm -V noxforge`. Zero output indicates full cryptographic integrity.
* On **Arch**: Run `pacman -Qk noxforge`.
* On any edition: Run `noxforge-doctor --json` (validates against Doctor Schema 12 specifications).

---

### 15. Why was my custom accent rejected with `custom-accent-low-contrast`?
**Answer**: NoxForge enforces strict WCAG AA accessibility standards. Any custom accent submitted via `noxforge-ctl accent custom --hex "<HEX>"` must have at least a **4.5:1** contrast ratio against the dark background (`#0D1419`). If contrast is below 4.5:1, the CLI and GUI reject the color and suggest a higher-luminance alternative.

---

### 16. Why does the lock screen flash red instead of shaking on failed authentication?
**Answer**: In NoxForge 19.0.0, the single-source QML engine respects system accessibility settings. When **Reduced Motion** is enabled in KDE System Settings (or Tab 3 of Control Center), the 220ms spatial shake animation is automatically replaced by an accessible, static high-visibility perimeter edge-flash (`#FF6B7A`).

---

### 17. Can I unlock the screen or SDDM with an empty password?
**Answer**: By default, NoxForge 19.0.0 sets `allowEmptyPassword = false` across both SDDM and the Lock Screen to prevent unintended unlocks. If you require passwordless login, this parameter can be explicitly adjusted in `qml/shared/lockscreen/LockScreen.qml` or via configuration.

---

### 18. How does LoofiFaceID integration work on the Lock Screen and SDDM?
**Answer**: NoxForge 19.0.0 includes guarded, zero-overhead LoofiFaceID facial recognition integration (`/usr/libexec/loofi-face-auth-helper` or `/run/loofi-face-auth.sock`). If the service is present, the camera indicator glows and unlocks without password entry. If absent, the subsystem is cleanly inert with zero timeouts or performance penalties.

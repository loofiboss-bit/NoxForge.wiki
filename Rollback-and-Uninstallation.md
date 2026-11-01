# Rollback & Clean Uninstallation (NoxForge 19.0.0)

NoxForge is engineered to be 100% reversible. Because installation never alters existing configuration files destructively, rolling back or removing the theme is safe and straightforward.

---

## 1. Safe Rollback Protocol (Recommended)

> [!IMPORTANT]
> Always restore a standard theme (such as Breeze) in **System Settings** before deleting package files. Removing active theme assets from disk while your session is running may cause Plasma to fall back abruptly to unstyled widgets.

### Step 1: Disable Day/Night Schedule (If Enabled)
If you activated the automated diurnal schedule via `noxforge-ctl schedule`:
```bash
noxforge-ctl schedule --disable
```
This stops and disables the user systemd timer (`noxforge-schedule.timer`) and removes `~/.config/noxforge/schedule.json`.

### Step 2: Reset Opacity Overrides (If Used)
If you customized transparency levels using `noxforge-ctl opacity` or `noxforge-opacity`, reset them to clean up user-local SVG overrides before removing packages:

```bash
noxforge-ctl opacity --reset
# Or legacy tool:
noxforge-opacity --reset
```
*(Alternatively, delete `~/.local/share/plasma/desktoptheme/io.github.loofiboss.noxforge*.desktop/`).*

### Step 3: Revert Desktop Settings
Open **System Settings** and re-select standard KDE defaults:
1. **Global Theme** → Select **Breeze** or **Breeze Dark**.
2. **Application Style** → Select **Breeze**.
3. **Window Decorations** → Select **Breeze**.
4. **Task Switcher (TabBox)** → Select **Breeze**.
5. **Icons** → Select **Breeze Dark** (or **Breeze**).
6. **Cursors** → Select **Breeze**.
7. **Screen Locking** → Select **Breeze**.
8. **Wallpaper** → Choose your preferred default background.
9. **Login Screen** → Reset to default wallpaper.

---

## 2. Removing Package Files

Once your desktop session is pointing back to default assets, execute the appropriate removal command for your edition:

### Fedora 44 and Fedora 45 (RPM / DNF)
```bash
sudo dnf remove --no-autoremove noxforge
```
*Notice: We explicitly use `--no-autoremove` so DNF removes only the files owned by the `noxforge` package and does not prune shared KDE system dependencies.*

### Arch Linux (Pacman)
```bash
sudo pacman -R noxforge
```

### Portable Edition (User-Local)
Navigate to your extracted portable folder and run:
```bash
# Preview what will be deleted
./scripts/uninstall.sh --user --dry-run

# Execute clean removal
./scripts/uninstall.sh --user
```
The uninstaller reads `$XDG_DATA_HOME/noxforge/manifest.json` and cleanly deletes all installed NoxForge files and directories from `~/.local/share/` without touching your other personal themes or icons.

---

## 3. Configuration Verification

NoxForge operates strictly cleanly:
* Once `noxforge-ctl schedule --disable` has been executed, there are no orphaned background daemons or timers.
* Your core KDE configuration files (`~/.config/kdeglobals`, `~/.config/plasmarc`, etc.) revert safely to the selected standard theme.
* Run `noxforge-doctor` (Doctor Schema 12) to verify clean removal:
```bash
noxforge-doctor --json
```

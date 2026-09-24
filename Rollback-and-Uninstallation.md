# Rollback & Clean Uninstallation

NoxForge is engineered to be 100% reversible. Because installation never alters existing configuration files, rolling back or removing the theme is safe and straightforward.

---

## 1. Safe Rollback Protocol (Recommended)

> [!IMPORTANT]
> Always restore a standard theme (such as Breeze) in **System Settings** before deleting package files. Removing active theme assets from disk while your session is running may cause Plasma to fall back abruptly to unstyled widgets.

### Step 1: Reset Opacity Overrides (If Used)
If you customized transparency levels using `noxforge-opacity`, reset them to clean up user-local SVG overrides before removing packages:

```bash
noxforge-opacity --reset
```
*(Alternatively, delete `~/.local/share/plasma/desktoptheme/io.github.loofiboss.noxforge*.desktop/`).*

### Step 2: Revert Desktop Settings
Open **System Settings** and re-select standard KDE defaults:
1. **Global Theme** → Select **Breeze** or **Breeze Dark**.
2. **Application Style** → Select **Breeze**.
3. **Window Decorations** → Select **Breeze**.
4. **Icons** → Select **Breeze Dark** (or **Breeze**).
5. **Cursors** → Select **Breeze**.
6. **Wallpaper** → Choose your preferred default background.
7. **Login Screen** → Reset to default wallpaper.

---

## 2. Removing Package Files

Once your desktop session is pointing back to default assets, execute the appropriate removal command for your edition:

### Fedora 44 (RPM / DNF)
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

Because NoxForge never injects hidden scripts into your user profile:
* Your KDE configuration files (`~/.config/kdeglobals`, `~/.config/plasmarc`, etc.) remain clean.
* There are no orphaned daemon services, cron jobs, or persistent background tasks left behind.

# Rollback & Clean Uninstallation (NoxForge 22.0.0)

NoxForge is engineered to be 100% reversible. Installation never mutates user or system configs destructively, and Ecosystem v4 changes are backed up automatically as `.noxforge.bak`.

---

## 1. Safe Rollback Protocol (Recommended)

> [!IMPORTANT]
> Restore a standard theme (such as **Breeze** or **Breeze Dark**) in **System Settings** before uninstalling package files so your active Plasma session transitions cleanly.

### Step 1: Restore Ecosystem v4 Configs & Disable Day/Night Schedule (If Used)
```bash
# Restore original user configs from .noxforge.bak backups (if ecosystem apply was used)
noxforge-ctl ecosystem restore all

# Remove Flatpak overrides (if enabled)
noxforge-ctl flatpak --disable

# Stop & disable the diurnal systemd user timer (if enabled)
noxforge-ctl schedule --disable
```

### Step 2: Reset Opacity & Accent Overrides (If Used)
```bash
noxforge-ctl opacity --reset
```
*(Removes user-local SVG overrides under `~/.local/share/plasma/desktoptheme/io.github.loofiboss.noxforge*.desktop/` and Aurorae user-local accent rail overrides).*

### Step 3: Revert Desktop Settings
Open **System Settings** and re-select standard KDE defaults:
1. **Global Theme** → **Breeze** or **Breeze Dark**
2. **Application Style**, **Window Decorations**, **Task Switcher**, **Cursors**, **Screen Locking** → **Breeze**
3. **Icons** → **Breeze Dark** (or **Breeze**)
4. **System Sounds** → **Ocean** (or default)
5. **Wallpaper** & **Login Screen** → Your preferred default wallpaper

---

## 2. Removing Package Files

### Fedora 44 & Fedora 45 (RPM / DNF)
```bash
sudo dnf remove --no-autoremove noxforge
```
*Using `--no-autoremove` ensures DNF removes only `noxforge` and never prunes shared KDE packages.*

### Arch Linux (Pacman)
```bash
sudo pacman -R noxforge
```

### Portable Edition (User-Local)
```bash
# Preview files to delete
./scripts/uninstall.sh --user --dry-run

# Execute exact manifest-backed removal
./scripts/uninstall.sh --user
```
The uninstaller parses `${XDG_DATA_HOME:-$HOME/.local/share}/noxforge/.owned-files` and deletes strictly the files placed during installation without touching unrelated user themes.

---

## 3. Verification

* After `noxforge-ctl schedule --disable`, zero background timers or daemons remain active.
* Core KDE configs (`~/.config/kdeglobals`, `~/.config/plasmarc`, `~/.config/kwinrc`) point cleanly back to Breeze.
* You can confirm clean package removal with `rpm -q noxforge` / `pacman -Q noxforge`, or inspect a fresh state with `noxforge-doctor --json` (Schema 15) prior to removal.

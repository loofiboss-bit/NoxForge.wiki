# Troubleshooting & Frequently Asked Questions

This section addresses common scenarios, system behaviors, and resolutions when working with NoxForge.

---

## Frequently Asked Questions

### 1. Why didn't the theme apply automatically after installing the package?
**Answer**: This is a core safety feature. Linux package managers (like DNF or pacman) run as root and should never modify a user's personal desktop environment or home directory without consent. Installing NoxForge simply places the component files into standard KDE directories. You activate them in **System Settings** when you are ready.

---

### 2. System Settings does not refresh or show newly installed components
**Answer**: KDE Plasma maintains an internal cache (`ksycoca6`) for themes, icons, and service desktop files.
* Close and re-open **System Settings**.
* If components still do not appear, refresh the cache in terminal:
  ```bash
  kbuildsycoca6 --noincremental
  ```
* In rare cases, logging out of your session and logging back in will force KWin and Plasma to re-index all `$XDG_DATA_DIRS`.

---

### 3. My login screen didn't change after installing on Fedora 44
**Answer**: Fedora 44 uses **Plasma Login Manager (PLM)** by default. Upstream PLM does not support third-party custom QML greeters and NoxForge does not modify root configuration files automatically.
* To apply the NoxForge login aesthetic:
  1. Open **System Settings** → **Colors & Themes** → **Login Screen**.
  2. Select the installed **NoxForge Quiet** wallpaper at:
     `/usr/share/wallpapers/NoxForge-Quiet/contents/images/1920x1080.png`
  3. Click **Apply**.

---

### 4. `noxforge-doctor` reports a "mixed" edition state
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

### 5. What should I do if the doctor reports `duplicate-conflict`?
**Answer**:
* **Cause**: You have an older version of NoxForge installed in your user directory (`~/.local/share/`) and a newer version installed in the system directory (`/usr/share/`). Because user paths take priority, Plasma is loading the outdated user copy.
* **Resolution**:
  Run the portable uninstaller to clear the user directory:
  ```bash
  ./scripts/uninstall.sh --user
  ```
  Once removed, Plasma will cleanly load the system version from `/usr/share/`.

---

### 6. Does NoxForge support X11?
**Answer**: NoxForge is built and tested specifically for **Wayland**. While static files (such as colors, icons, and Aurorae window frames) may render under X11, modern features—including fractional scaling, cursor hotspot precision, and fluid motion transitions—are targeted exclusively for Wayland compositors.

---

### 7. Why didn't NoxForge change my panel or widget layout?
**Answer**: NoxForge preserves your customized workflow. Applying the Global Theme will not overwrite, reorder, or delete your panels or widgets unless you explicitly check the option **"Desktop and window layout"** in the Global Theme dialog.

---

### 8. How do I verify that installed files haven't been tampered with?
* On **Fedora**: Run `rpm -V noxforge`. Zero output indicates full cryptographic integrity.
* On **Arch**: Run `pacman -Qk noxforge`.
* On any edition: Run `noxforge-doctor --json`.

# Troubleshooting & Frequently Asked Questions (NoxForge 21.0.1)

Common questions, runtime behaviors, and quick resolutions when using **NoxForge 21.0.1**.

---

## Frequently Asked Questions

### 1. Why didn't the theme apply automatically after installing the package?
**Answer**: By design. System package managers (`dnf`, `pacman`) run as root and must never rewrite a user's `$HOME` desktop settings without explicit consent. After installing, activate NoxForge in **System Settings** or in one command with live hot-reload:
```bash
noxforge-ctl sync
# Or switch directly between palettes:
noxforge-ctl switch graphite   # or obsidian
```

---

### 2. How do I switch palettes, change among the 6 accents, or extract an accent from my wallpaper?
**Answer**: NoxForge 21.0.1's **Live Control Core** updates Plasma, `libnoxforge6.so`, Aurorae v2 rails, GTK 3/4, Kitty/Foot/Ghostty, tmux, and Neovim live:
```bash
# Switch palette (Graphite ↔ Obsidian OLED):
noxforge-ctl switch obsidian

# Switch among 6 WCAG-AA accents (lime, cyan, violet, amber, crimson, ice):
noxforge-ctl accent crimson
noxforge-ctl accent ice

# Extract a WCAG-AA safe accent directly from your active wallpaper:
noxforge-ctl accent --from-wallpaper --sync-wallpaper

# Or pass a custom hex (WCAG AA 4.5:1 enforced):
noxforge-ctl accent custom '#38BDF8'

# Save & reuse Named Presets:
noxforge-ctl preset save my-setup
noxforge-ctl preset apply my-setup

# Or launch Control Center v6 GUI:
noxforge-ctl gui
```

---

### 3. My transparency changes via `noxforge-ctl opacity` aren't visible or look unblurred
**Answer**:
1. **Check KWin Blur**: Run `noxforge-doctor --json` and inspect `kwinBlurStatus`, or open **System Settings → Window Management → Desktop Effects** and ensure **Blur** is enabled.
2. **Purge Stale SVG & Icon Caches** (`noxforge-ctl sync` and `noxforge-ctl opacity` do this automatically in `v21.0.1`, including after RPM upgrades):
   ```bash
   rm -f ~/.cache/plasma_theme_*.kcache ~/.cache/plasma-svgelements-* ~/.cache/ksvg-elements ~/.cache/icon-cache.kcache
   qdbus-qt6 org.kde.KWin /KWin reconfigure
   ```
3. **Reset to Factory Opacity**:
   ```bash
   noxforge-ctl opacity --reset
   ```

---

### 4. How do I resolve `palette-desynchronization` reported by `noxforge-doctor`?
**Answer**:
* **Cause**: Active KDE settings mix Graphite (`NoxForgeDark`) and Obsidian (`NoxForgeObsidian`) components.
* **Fix (Doctor Schema 14 Automatic Repair)**:
  ```bash
  noxforge-doctor --apply-sync obsidian
  # Or Graphite:
  noxforge-doctor --apply-sync graphite
  ```
  Preview first with `--dry-run`, or run `noxforge-ctl switch obsidian`.

---

### 5. `noxforge-doctor` reports `[info: duplicate-customized]` — is my install broken?
**Answer**: **No — your installation is completely healthy.** When you customize transparency (`noxforge-ctl opacity`) or live Aurorae accent rails, NoxForge writes overrides into `~/.local/share/` so system files in `/usr/share/` remain untouched and pass `rpm -V noxforge`. Doctor Schema 14 recognizes valid overrides as informational (`duplicate-customized`) and keeps edition status **`ok`**.

---

### 6. How does Day/Night scheduling work?
**Answer**: Managed via a systemd user timer (`noxforge-schedule.timer`) and verified by Doctor Schema 14's `dayNightTimerStatus`:
```bash
# Enable with custom day/night transitions:
noxforge-ctl schedule --enable --day-time 07:00 --night-time 20:00

# Check status:
noxforge-ctl schedule --status

# Disable & clean up timer:
noxforge-ctl schedule --disable
```

---

### 7. System Settings does not show newly installed components
**Answer**: Refresh KDE's service/theme metadata cache:
```bash
kbuildsycoca6 --noincremental
```
Then reopen **System Settings** (or log out/in if Plasma has not yet re-indexed newly installed XDG directories).

---

### 8. My login screen didn't change after installing on Fedora 44 / 45
**Answer**: Fedora 44 and Fedora 45 default to **Plasma Login Manager (PLM)**, which uses wallpaper integration rather than third-party QML greeters.
1. Open **System Settings → Colors & Themes → Login Screen**.
2. Select **NoxForge Quiet** (`/usr/share/wallpapers/NoxForge-Quiet/contents/images/1920x1080.png` or `2560x1440.png`) or **NoxForge Obsidian**.
3. Click **Apply**.
*(Note: The **Lock Screen** (`kscreenlocker`) DOES use NoxForge's native Plasma 6 QML Lock Screen automatically when you apply the Global Theme or run `noxforge-ctl switch`.)*

---

### 9. `noxforge-doctor` reports a `mixed` edition or `qtStyleLoadable` issue
**Answer**:
* **Cause**: KDE's Application Style is set to `NoxForge`, but you are using a Portable or KDE Store install (which intentionally omits `libnoxforge6.so`).
* **Resolution**: Either set **Application Style** to **Breeze**, or install the **Complete System Edition** via Fedora COPR (`sudo dnf install noxforge`) or Arch `PKGBUILD`.

---

### 10. What should I do if `noxforge-doctor` reports `duplicate-conflict` after upgrading from v20 to v21?
**Answer**: An older user-local copy in `~/.local/share/` is shadowing the newly installed v21.0.1 system package in `/usr/share/`. Clear the user-local shadow cleanly:
```bash
./scripts/uninstall.sh --user
noxforge-ctl sync
noxforge-doctor
```

---

### 11. How do I enable NoxForge themes, Duotone icons & cursors in Flatpak apps?
**Answer**: Run the one-command Flatpak helper (which grants read-only access to `themes`, `icons`, `cursors`, `gtk-3.0`, and `gtk-4.0` and is verified by Doctor Schema 14's `flatpakIconAccess`):
```bash
noxforge-ctl flatpak --enable
```

---

### 12. Does NoxForge support X11 or Plasma 6.0?
**Answer**: No. NoxForge targets **KDE Plasma 6.8+ / KWin 6.8+ / Qt 6.11+ on Wayland**. No X11 or Plasma 6.0 support is claimed.

---

### 13. Why didn't NoxForge change my panel or widget layout?
**Answer**: NoxForge preserves your customized desktop workflow. Applying the Global Theme never alters panels or widgets unless you explicitly check **"Desktop and window layout"**.

---

### 14. How do I verify installed files haven't been tampered with?
* **Fedora**: `rpm -V noxforge` (empty output = 100% verified).
* **Arch**: `pacman -Qk noxforge`.
* **Any Edition**: `noxforge-doctor --json` (Doctor Schema 14 — honest metadata checks with zero blind fallbacks, plus `gtkImportIntegrity` and `qtStyleLoadable`).

---

### 15. Why was my custom accent rejected with `custom-accent-low-contrast`?
**Answer**: NoxForge enforces WCAG AA (**>= 4.5:1** contrast ratio) against both Graphite (`#141E25`) and Obsidian (`#000000`) surfaces. Choose a higher-luminance hex or run `noxforge-ctl accent --from-wallpaper` to auto-compute a compliant tone.

---

### 16. Why does the lock screen flash red instead of shaking on failed auth?
**Answer**: All **18** single-source QML variants obey system **Reduced Motion** settings (`AnimationDurationFactor <= 0` or `NOXFORGE_REDUCED_MOTION=1`), automatically replacing the 220ms horizontal spring shake with a static high-visibility perimeter edge-flash (`#FF6B7A`).

---

### 17. Can I unlock the screen or SDDM with an empty password?
**Answer**: No by default (`allowEmptyPassword = false` across both Lock Screen and SDDM for safety). Adjust explicitly in `qml/shared/lockscreen/LockScreen.qml` if a passwordless kiosk setup is required.

---

### 18. How does LoofiFaceID integration work?
**Answer**: NoxForge includes zero-overhead guarded hooks for LoofiFaceID (`/usr/libexec/loofi-face-auth-helper` / `/run/loofi-face-auth.sock`). When present, face authentication activates cleanly; when absent, the hook stays completely inert with instant password fallback.

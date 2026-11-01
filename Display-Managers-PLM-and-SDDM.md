# Display Managers (PLM & SDDM)

Linux desktop environments are currently experiencing a transition in display managers. NoxForge handles both **Plasma Login Manager (PLM)** on Fedora 44 and Fedora 45 and standard **SDDM** on Arch Linux with explicit architectural boundaries.

---

## 1. Fedora 44 & 45: Plasma Login Manager (PLM)

Fedora 44 and Fedora 45 use **Plasma Login Manager (PLM)** as their default display manager, replacing SDDM.

### Architecture & Security Model
* **No Arbitrary 3rd-Party QML Greeters**: PLM runs in an isolated system security context. For security and architectural stability, upstream KDE and Fedora do not allow external packages to inject unverified QML code into the login greeter.
* **Wallpaper-First Integration**: NoxForge provides the official **NoxForge Quiet** wallpaper asset (`/usr/share/wallpapers/NoxForge-Quiet/contents/images/1920x1080.png`). This wallpaper was designed specifically to align with PLM’s login controls and typography. Users on OLED screens can also select **NoxForge Obsidian**.
* **Non-Destructive Defaults**: NoxForge never modifies `/etc/plasmalogin.conf` during package installation. Users select the background through KDE System Settings.

### How noxforge-doctor Inspects PLM
The diagnostic tool reads PLM configuration deterministically following system precedence:
1. Vendor defaults in `/usr/lib/plasmalogin.conf`
2. Host configuration in `/etc/plasmalogin.conf`
3. Lexicographically sorted drop-in overrides in `/etc/plasmalogin.conf.d/*.conf`

The doctor outputs:
```json
"loginSurface": {
  "manager": "plasmalogin",
  "serviceState": "active",
  "integration": "wallpaper",
  "asset": "/usr/share/wallpapers/NoxForge-Quiet",
  "available": true,
  "selected": true,
  "status": "ok"
}
```

---

## 2. SDDM Compatibility Themes

For systems upgraded from previous Fedora releases and **Arch Linux** installations utilizing SDDM, NoxForge includes two dedicated SDDM themes:
* `NoxForge` (`/usr/share/sddm/themes/NoxForge/`)
* `NoxForgeObsidian` (`/usr/share/sddm/themes/NoxForgeObsidian/`)

| Standard Graphite SDDM Theme | True Obsidian OLED SDDM Theme |
| :---: | :---: |
| ![SDDM Standard Preview](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/sddm-preview.png) | ![SDDM Obsidian Preview](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/sddm-obsidian-preview.png) |

### Modernized SDDM Features (v17 Single-Source Authority)
* **Single-Source QML Generation**: Generated deterministically from canonical template `qml/shared/sddm/Main.qml` with automated headers under Schema 2.
* **Security & Credential Policies**: Enforces `allowEmptyPassword=false` by default to prevent accidental unlock cycles on headless or unconfigured credentials.
* **Password Visibility Toggle**: Features an accessible `Show/Hide Password` toggle with a 5-second automatic hide timeout.
* **Kinetic Error Feedback & Reduced Motion**: 220ms damped horizontal error-shake on authentication failure, replaced cleanly by a 220ms static edge-flash (`ColorScheme-NegativeText`) when reduced motion is enabled.
* **Screen Reader Accessibility**: Semantic `Accessible.role`, `Accessible.name`, and `Accessible.description` tags on password input, login buttons, and error banners.
* **Guarded LoofiFaceID Factor**: Non-invasive face-authentication hooks checking `typeof sddm.registerFaceAuthenticationUi === "function"`; cleanly falls back to password when APIs or hardware are absent.
* **Centered Precision Card**: The login card is geometrically centered across all monitor resolutions, from 1080p laptops to 4K ultrawides.
* **User Monogram & Avatar**: Displays a rounded avatar container with smooth monogram initials fallback when a face image is absent.
* **Display Clock**: Features clean, light-weight 64px numeric typography (`displayClock`) with zero layout jitter.
* **Kirigami Platform Units**: Built using KDE's lightweight Kirigami units, keeping cold first-frame startup time under 15ms.

### Activating SDDM Theme (Arch / Upgraded Fedora)
1. Open **System Settings** → **Colors & Themes** → **Login Screen (SDDM)**.
2. Select **NoxForge** or **NoxForge Obsidian** and click **Apply**.
3. Or write to `/etc/sddm.conf.d/10-noxforge.conf`:
   ```ini
   [Theme]
   Current=NoxForgeObsidian
   ```

---

## 3. Boundary Rules & Safety

* **No Service Switching**: Installing the NoxForge package will never attempt to run `systemctl enable sddm` or disable `plasmalogin`.
* **Safe Coexistence**: Having both the PLM wallpaper asset and the SDDM theme files installed simultaneously is completely normal. The doctor recognizes both and identifies whichever display manager is currently running as the active target.

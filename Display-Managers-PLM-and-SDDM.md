# Display Managers (PLM & SDDM) — NoxForge 22.0.0

NoxForge handles both **Plasma Login Manager (PLM)** on Fedora 44 & Fedora 45 and **SDDM** on Arch Linux / upgraded Fedora systems with strict, non-destructive architectural boundaries.

---

## 1. Fedora 44 & 45: Plasma Login Manager (PLM)

Fedora 44 and Fedora 45 use **Plasma Login Manager (PLM)** as their default display manager, replacing SDDM.

### Architecture & Security Model
* **No Arbitrary 3rd-Party QML Greeters**: PLM runs in an isolated security context; upstream KDE and Fedora intentionally prevent third-party packages from injecting unverified QML greeters.
* **True PNG24 Wallpaper-First Integration**: NoxForge provides the official **NoxForge Quiet** PNG24 wallpaper (`/usr/share/wallpapers/NoxForge-Quiet/contents/images/1920x1080.png`, plus `2560x1440`, `2560x1600`, `3840x2160`, `3840x2400`, and `images_dark/`), engineered to frame PLM's login controls with zero gradient banding. OLED users can also select **NoxForge Obsidian**.
* **Non-Destructive Defaults**: Installing NoxForge never modifies `/etc/plasmalogin.conf` or switches display manager units. Users configure the login wallpaper explicitly in System Settings.

### How `noxforge-doctor` (Schema 15) Inspects PLM
`noxforge-doctor` reads PLM configuration deterministically in standard vendor/host precedence order:
1. Vendor defaults in `/usr/lib/plasmalogin.conf`
2. Host configuration in `/etc/plasmalogin.conf`
3. Lexicographically sorted drop-in overrides in `/etc/plasmalogin.conf.d/*.conf`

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

For **Arch Linux** and systems continuing to use SDDM, the complete-system edition installs two optional compatibility themes:
* `NoxForge` (`/usr/share/sddm/themes/NoxForge/`)
* `NoxForgeObsidian` (`/usr/share/sddm/themes/NoxForgeObsidian/`)

| Standard Graphite SDDM Theme | True Obsidian OLED SDDM Theme |
| :---: | :---: |
| ![SDDM Standard Preview](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/sddm-preview.png) | ![SDDM Obsidian Preview](https://raw.githubusercontent.com/wiki/loofiboss-bit/NoxForge/images/sddm-obsidian-preview.png) |

### Single-Source SDDM Features (Schema 2)
* **Single-Source QML Authority**: Generated deterministically from `qml/shared/sddm/Main.qml` (part of NoxForge 22.0.0's 18-target QML generation contract).
* **Security Defaults & Visibility Toggle**: Enforces `allowEmptyPassword=false` by default and includes an accessible `Show/Hide Password` toggle with a 5-second auto-hide timeout.
* **Kinetic Error Feedback & Reduced Motion**: 220ms damped horizontal error-shake on auth failure, replaced cleanly by a 220ms static edge-flash (`ColorScheme-NegativeText`) under reduced motion.
* **Screen Reader Accessibility**: Semantic `Accessible.role`, `Accessible.name`, and `Accessible.description` metadata on inputs, login controls, and error banners.
* **Guarded LoofiFaceID Factor**: Checks `typeof sddm.registerFaceAuthenticationUi === "function"` and cleanly falls back to password entry when absent.
* **Precision Layout**: Geometrically centered login card, rounded user avatar with monogram fallback, 64px fixed-metric display clock, and fast Kirigami startup.

### Activating SDDM Theme (Arch / Upgraded Fedora)
1. Open **System Settings** → **Colors & Themes** → **Login Screen (SDDM)**.
2. Select **NoxForge** or **NoxForge Obsidian** and click **Apply**.
3. Or configure `/etc/sddm.conf.d/10-noxforge.conf`:
   ```ini
   [Theme]
   Current=NoxForgeObsidian
   ```

---

## 3. Boundary Rules & Safety

* **No Service Switching**: Installing or removing NoxForge never runs `systemctl enable sddm` or disables `plasmalogin`.
* **Safe Coexistence**: Having both PLM wallpaper assets and optional SDDM theme files installed simultaneously is normal; `noxforge-doctor` detects whichever display manager is active.


## Experimental face authentication

The themes can show an optional LoofiFaceID control only with matching version-pinned SDDM or KScreenLocker builds. Fedora and Arch packages leave the existing password path and login configuration in place. Physical login, unlock and biometric qualification remain pending. See the [integration notes](https://github.com/loofiboss-bit/NoxForge/blob/v22.0.0/docs/EXPERIMENTAL_FACE_AUTH.md).

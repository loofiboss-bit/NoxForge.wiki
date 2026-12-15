# Installing NoxForge 22.0.0 from KDE Store

Open the [NoxForge KDE Store listing](https://store.kde.org/p/2367662/) or find NoxForge in **System Settings → Colors & Themes → Global Theme → Get New…**. Product `2367662` is listed under **Global Themes (Plasma 6)**. The [OCS catalog entry](https://api.kde-look.org/ocs/v1/content/data/2367662) shows the version and download metadata advertised to Plasma.

## Choose a Global Theme

- **NoxForge (Graphite)** uses `noxforge-22.0.0-global-theme.tar.xz`.
- **NoxForge Obsidian** uses `noxforge-22.0.0-global-theme-obsidian.tar.xz`.

The Global Theme sets palette defaults and provides the splash and lock screen. Install the matching companion components separately for the full look. Store packages use Breeze application controls and Aurorae v2 window decorations. For the native Qt style, native KDecoration3 engine and opt-in panel widget, use the [Fedora edition](Installation-Fedora) or [Arch edition](Installation-Arch).

## Install companion components

Download the matching archives and `SHA256SUMS` from the [exact GitHub release](https://github.com/loofiboss-bit/NoxForge/releases/tag/v22.0.0). Run this command in the download directory to check the files you chose:

```bash
sha256sum --check --ignore-missing SHA256SUMS
```

Use the relevant System Settings package manager or install the archive for the matching component as described below.

| Component | Archive suffix after `noxforge-22.0.0-` | Apply in KDE |
| --- | --- | --- |
| Plasma Style | `plasma-style.tar.xz` or `plasma-style-obsidian.tar.xz` | Colors & Themes → Plasma Style |
| Color Schemes | `colors.tar.xz` | Colors & Themes → Colors |
| Aurorae Window Decorations | `aurorae.tar.xz` or `aurorae-obsidian.tar.xz` | Colors & Themes → Window Decorations |
| Task Switcher | `kwin-switcher.tar.xz` | Window Management → Task Switcher |
| Icon Theme | `icons.tar.xz` | Colors & Themes → Icons |
| Cursor Theme | `cursors.tar.xz` | Colors & Themes → Cursors |
| Sound Theme | `sounds.tar.xz` | Colors & Themes → System Sounds |
| Wallpapers | `wallpapers.tar.xz` | Right-click the desktop → Configure Desktop and Wallpaper |

Some settings pages do not offer direct installation from a file. For an all-in-one user-local installation of these components, follow the [portable guide](Installation-Portable). Applying settings or a desktop layout requires an explicit selection.

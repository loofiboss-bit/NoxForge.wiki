# Quick Start for NoxForge 22.0.0

Pick an edition from the table. All editions leave the active desktop settings unchanged during installation.

| Edition | Install from | Includes |
| --- | --- | --- |
| Fedora KDE 44/45 | [COPR install guide](Installation-Fedora) | Native Qt style, KDecoration3, opt-in panel widget and Control Center |
| Arch Linux | [Arch build guide](Installation-Arch) | The complete system edition built with `makepkg` |
| Portable | [Portable install guide](Installation-Portable) | User-local shell components, Breeze controls, Aurorae v2 and Control Center |
| KDE Store | [Store and component guide](Installation-KDE-Store) | Graphite and Obsidian Global Theme files with individually installed components |

## Fedora

```bash
sudo dnf copr enable loofitheboss/noxforge
sudo dnf install --refresh noxforge
rpm -q noxforge
rpm -V noxforge
noxforge-doctor --json
```

The package from `rpm -q` should start with `noxforge-22.0.0-1.fc44` or `noxforge-22.0.0-1.fc45`. For an existing installation, run `sudo dnf upgrade --refresh noxforge` and verify the version again.

## Apply a palette

On a complete system, run `noxforge-ctl gui` to open Control Center v7, or run `noxforge-ctl apply graphite` or `noxforge-ctl apply obsidian`. On other editions, use the matching sections of **System Settings → Colors & Themes**. The KDE Store guide explains which components to install separately.

Before switching edition or removing the package, select your usual desktop theme in System Settings and follow the [rollback guide](Rollback-and-Uninstallation).

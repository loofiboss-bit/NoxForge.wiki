# Ecosystem & Application Parity

NoxForge extends beyond the KDE Plasma desktop shell to deliver a seamless visual experience across editors, terminals, and third-party UI toolkits.

Every integration is provided in both **Standard Graphite** and **True Obsidian OLED** palettes, maintaining strict token parity, WCAG AAA text contrast, and the signature Electric Lime (`#A3FF47`) state accents.

---

## 1. GTK 3 & GTK 4 Application Styling

NoxForge ships native GTK 3 and GTK 4 themes:
* `NoxForge` (Standard Graphite canvas `#0D1419`)
* `NoxForgeObsidian` (True OLED Black canvas `#000000`)

### Installation Paths
* **System (RPM / Arch)**: `/usr/share/themes/NoxForge/` and `/usr/share/themes/NoxForgeObsidian/`
* **User-Local (Portable)**: `~/.local/share/themes/`

### Activation
In KDE Plasma:
1. Open **System Settings** → **Colors & Themes** → **Application Style**.
2. Click **Configure GNOME/GTK Application Style...**
3. Select **NoxForge** (or **NoxForgeObsidian**) for both GTK2 and GTK3 themes.
4. Click **Apply**.

Alternatively via CLI:
```bash
gsettings set org.gnome.desktop.interface gtk-theme "NoxForge"
```

### Flatpak Application Access
Sandboxed Flatpak applications do not have unrestricted filesystem access to host theme paths by default. To allow Flatpaks to discover NoxForge themes:
```bash
flatpak override --user --filesystem=xdg-data/themes:ro
```
`noxforge-doctor` automatically checks for this override in its ecosystem audit.

---

## 2. Code Editors & IDEs

### Neovim (Lua)
Official Neovim themes are located in `editors/neovim/` (or `/usr/share/noxforge/editors/neovim/`):
* `noxforge.lua`
* `noxforge-obsidian.lua`

#### Quick Setup
Symlink or copy the Lua theme to your Neovim colors directory:
```bash
mkdir -p ~/.config/nvim/colors
cp /usr/share/noxforge/editors/neovim/colors/noxforge*.lua ~/.config/nvim/colors/
```
In your `init.lua`:
```lua
vim.cmd("colorscheme noxforge")
-- Or for pure OLED black:
-- vim.cmd("colorscheme noxforge-obsidian")
```

### Helix (TOML)
Official Helix themes are located in `editors/helix/`:
* `noxforge.toml`
* `noxforge-obsidian.toml`

#### Quick Setup
```bash
mkdir -p ~/.config/helix/themes
cp /usr/share/noxforge/editors/helix/themes/noxforge*.toml ~/.config/helix/themes/
```
In your `~/.config/helix/config.toml`:
```toml
theme = "noxforge"
# Or: theme = "noxforge-obsidian"
```

### VS Code & Cursor
Themes are located in `editors/vscode/`:
* `NoxForge Dark`
* `NoxForge Obsidian`

#### Quick Setup
Install into your VS Code / Cursor extensions folder:
```bash
cp -r /usr/share/noxforge/editors/vscode ~/.vscode/extensions/noxforge-theme
# For Cursor:
# cp -r /usr/share/noxforge/editors/vscode ~/.cursor/extensions/noxforge-theme
```
Select via **Command Palette** (`Ctrl+Shift+P`) → **Preferences: Color Theme** → **NoxForge Dark** or **NoxForge Obsidian**.

### Kate & KWrite (KSyntaxHighlighting)
NoxForge installs native syntax highlighting definitions directly into KDE's syntax framework:
* `/usr/share/org.kde.syntax-highlighting/themes/NoxForge.theme`
* `/usr/share/org.kde.syntax-highlighting/themes/NoxForgeObsidian.theme`

To activate:
1. Open **Kate** or **KWrite**.
2. Go to **Settings** → **Configure Kate/KWrite...** → **Color Themes**.
3. Select **NoxForge** or **NoxForge Obsidian**.

---

## 3. Wayland Terminal Configurations

NoxForge provides handcrafted color configurations for the modern Wayland terminal emulators:

| Terminal | Configuration Path | Palette Variants |
| :--- | :--- | :--- |
| **Ghostty** | `~/.config/ghostty/config` | `theme = noxforge` or `noxforge-obsidian` |
| **Alacritty** | `~/.config/alacritty/alacritty.toml` | Imports `noxforge.toml` or `noxforge-obsidian.toml` |
| **Kitty** | `~/.config/kitty/kitty.conf` | `include noxforge.conf` or `include noxforge-obsidian.conf` |
| **Foot** | `~/.config/foot/foot.ini` | `include = /usr/share/noxforge/terminals/foot/noxforge.ini` |

All terminal configurations enforce identical 16-color ANSI mapping and cursor styling, ensuring consistency whether switching between terminal emulators or using terminal multiplexers (tmux, zellij).

---

## 4. Palette Synchronization & Doctor Diagnostics

With support for both Graphite and Obsidian palettes across multiple layers (Plasma Style, Color Scheme, Aurorae, Wallpapers, GTK, Editors, and Terminals), maintaining synchronization is critical to prevent mismatched surfaces.

`noxforge-doctor` Schema 6 includes an authoritative `paletteSynchronization` audit:

```bash
noxforge-doctor
```

If surfaces are mixed (e.g. NoxForge Dark color scheme with Obsidian Plasma Style):
```text
Issues:
  - [warning: palette-desynchronization] Active palette surfaces are mixed:
      colorScheme: NoxForgeDark (standard)
      plasmaStyle: io.github.loofiboss.noxforge.obsidian.desktop (obsidian)
```

To see exact, non-destructive CLI commands to align your environment to either palette:
```bash
noxforge-doctor --remediation-plan
```

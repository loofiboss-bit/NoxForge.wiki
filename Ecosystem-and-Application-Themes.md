# Ecosystem & Application Parity (NoxForge 20.0.0)

NoxForge extends beyond the KDE Plasma desktop shell to deliver a seamless visual experience across editors, terminals, browsers, and desktop applications.

Every integration is provided in both **Standard Graphite** and **True Obsidian OLED** palettes, generated deterministically from single-source design tokens (`scripts/generate_design_system.py`), maintaining strict token parity, WCAG AAA text contrast, and the signature Electric Lime (`#A3FF47`) state accents.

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

### Dynamic GTK 3/4 Accent Synchronization
Setting the accent color with `noxforge-ctl accent [lime|cyan|violet|amber|system|custom]` automatically and non-destructively synchronizes the user's GTK 3 and GTK 4 CSS overrides in `~/.config/gtk-3.0/gtk.css` and `~/.config/gtk-4.0/gtk.css`, keeping GNOME and GTK applications in perfect visual harmony with KDE Plasma.

### Flatpak Application Access
Sandboxed Flatpak applications do not have unrestricted filesystem access to host theme paths by default. To allow Flatpaks to discover NoxForge themes and Kinetic icons:
```bash
noxforge-ctl flatpak --enable
```
Or manually:
```bash
flatpak override --user --filesystem=xdg-data/themes:ro --filesystem=xdg-data/icons:ro
```
`noxforge-doctor` automatically checks for this override in its ecosystem audit.

---

## 2. Code Editors & IDEs

### Zed Editor
Official Zed themes are located in `editors/zed/themes/` (or `/usr/share/noxforge/editors/zed/`):
* `noxforge.json` (Graphite)
* `noxforge_obsidian.json` (Obsidian OLED)

#### Quick Setup
Copy the theme JSON to Zed's theme directory:
```bash
mkdir -p ~/.config/zed/themes
cp /usr/share/noxforge/editors/zed/themes/*.json ~/.config/zed/themes/
```
In your `~/.config/zed/settings.json`:
```json
{
  "theme": "NoxForge"
  // Or for pure OLED black: "theme": "NoxForge Obsidian"
}
```

### Neovim (Lua)
Official Neovim themes are located in `editors/neovim/`:
* `noxforge.lua`
* `noxforge-obsidian.lua`

#### Quick Setup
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

## 3. Terminals, Monitors & Shell Utilities

### btop System Monitor
Themes for the `btop` process monitor are located in `terminals/btop/themes/`:
* `noxforge.theme` (Graphite)
* `noxforge_obsidian.theme` (Obsidian OLED)

#### Quick Setup
```bash
mkdir -p ~/.config/btop/themes
cp /usr/share/noxforge/terminals/btop/themes/*.theme ~/.config/btop/themes/
```
In `~/.config/btop/btop.conf`:
```ini
color_theme = "noxforge"
# Or: color_theme = "noxforge_obsidian"
```

### Starship Prompt
Starship prompt theme providing clean, high-contrast prompt segments with Electric Lime active branch indicators:
```bash
mkdir -p ~/.config
cp /usr/share/noxforge/terminals/starship/starship.toml ~/.config/starship.toml
```

### Fastfetch System Information
NoxForge includes a custom Fastfetch configuration featuring the Forge branding:
```bash
# Run directly:
fastfetch -c /usr/share/noxforge/tools/fastfetch/noxforge.jsonc

# Or set as default config:
mkdir -p ~/.config/fastfetch
cp /usr/share/noxforge/tools/fastfetch/noxforge.jsonc ~/.config/fastfetch/config.jsonc
```

### Wayland Terminal Emulators
NoxForge provides handcrafted color configurations for modern Wayland terminals:

| Terminal | Configuration Path | Palette Variants |
| :--- | :--- | :--- |
| **Ghostty** | `~/.config/ghostty/config` | `theme = noxforge` or `noxforge-obsidian` |
| **Alacritty** | `~/.config/alacritty/alacritty.toml` | Imports `noxforge.toml` or `noxforge-obsidian.toml` |
| **Kitty** | `~/.config/kitty/kitty.conf` | `include noxforge.conf` or `include noxforge-obsidian.conf` |
| **Foot** | `~/.config/foot/foot.ini` | `include = /usr/share/noxforge/terminals/foot/noxforge.ini` |

---

## 4. Web Browsers & Desktop Applications

### Firefox & LibreWolf (`userChrome.css`)
NoxForge ships custom CSS styling for Firefox (`browsers/firefox/`):
* Darkened tabs, URL bar, and navigation toolbar aligning with `#0D1419` and `#000000`.
* Electric Lime active tab indicator rail.

#### Quick Setup
1. In Firefox, navigate to `about:config` and set:
   `toolkit.legacyUserProfileCustomizations.stylesheets = true`
2. Open your Firefox profile directory (`about:support` → **Profile Directory**).
3. Copy `userChrome.css`:
   ```bash
   mkdir -p ~/.mozilla/firefox/<profile-id>/chrome
   cp /usr/share/noxforge/browsers/firefox/userChrome.css ~/.mozilla/firefox/<profile-id>/chrome/
   ```

### Discord & Vesktop
Custom CSS themes for Discord clients (Vesktop, Vencord, BetterDiscord) are located in `apps/discord/`:
* `noxforge.theme.css` (Graphite)
* `noxforge_obsidian.theme.css` (Obsidian OLED)

#### Quick Setup (Vesktop / Vencord)
Copy the CSS theme into your Vesktop themes folder:
```bash
mkdir -p ~/.config/vesktop/themes
cp /usr/share/noxforge/apps/discord/*.css ~/.config/vesktop/themes/
```
In Vesktop Settings → **Themes**, toggle on **NoxForge** or **NoxForge Obsidian**.

---

## 5. Automated Ecosystem Deployment (`noxforge-ctl ecosystem`)

Use the `noxforge-ctl ecosystem` command or **Tab 5 ("Ecosystem & Apps")** in Control Center v5 to automatically detect installed tools (Ecosystem v3 adds **Yazi**, **Lazygit**, **Zellij**, and **Tmux** across 18 supported apps) and non-destructively deploy or restore themes with automatic `.noxforge.bak` backups:

```bash
# Check detection and theme deployment status across all tools:
noxforge-ctl ecosystem status

# Deploy themes to all detected ecosystem applications in one step:
noxforge-ctl ecosystem apply all

# Deploy themes only to specific applications (including Ecosystem v3 apps):
noxforge-ctl ecosystem apply yazi lazygit zellij tmux zed ghostty btop

# Restore original configs:
noxforge-ctl ecosystem restore all

# Preview actions without copying files:
noxforge-ctl ecosystem apply all --dry-run --json
```

Or open the **NoxForge Control Center v5** (`noxforge-ctl gui`), navigate to **Tab 5 (Ecosystem & Apps)**, and click **Apply Themes to Ecosystem**.

---

## 6. Instant Palette Synchronization

To align all desktop surfaces instantly across both palettes:

```bash
# Switch entire desktop to Obsidian OLED
noxforge-ctl switch obsidian

# Switch entire desktop to Standard Graphite
noxforge-ctl switch graphite

# Synchronize all desktop layers and active GTK themes:
noxforge-ctl sync

# Repair any desynchronized surfaces via doctor (Schema 13):
noxforge-doctor --apply-sync obsidian
```

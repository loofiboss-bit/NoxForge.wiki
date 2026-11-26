# Ecosystem & Application Parity — Ecosystem v4 (NoxForge 21.0.0)

NoxForge extends beyond the KDE Plasma 6.8 shell to deliver deterministic visual parity across **25 applications** — covering GTK 3/4 Libadwaita, code editors, Wayland terminals, multiplexers, shell prompts, CLI utilities, launchers, browsers, and desktop apps.

Every integration ships in both **Standard Graphite** (`#0D1419`) and **True Obsidian OLED** (`#000000`) palettes generated from `design/tokens.json` (Tokens Schema 17), deployed non-destructively with automatic `.noxforge.bak` rollback backups via `noxforge-ctl ecosystem`.

---

## 1. Differentiated GTK 3.0 & Libadwaita GTK 4.0 Styling

NoxForge v21.0.0 ships differentiated **GTK 3.0** and deep **Libadwaita GTK 4.0** themes (`NoxForge` and `NoxForgeObsidian`):
* **GTK 3.0**: Full widget CSS styling for classic GTK3 applications (borders, sunken inputs, Forge Notch focus rings, selection surfaces).
* **Libadwaita GTK 4.0**: Deep Libadwaita semantic variables (`@window_bg_color`, `@view_bg_color`, `@headerbar_bg_color`, `@card_bg_color`, `@popover_bg_color`, `@accent_bg_color`, `@accent_fg_color`, `@accent_color`) so modern GNOME/Libadwaita apps match Plasma seamlessly on both Graphite and True Obsidian `#000000`.

### Installation Paths
* **System (RPM / Arch)**: `/usr/share/themes/NoxForge/` and `/usr/share/themes/NoxForgeObsidian/`
* **User-Local (Portable)**: `~/.local/share/themes/`

### Dynamic Accent & Live Reload
Running `noxforge-ctl accent [lime|cyan|violet|amber|crimson|ice|system|custom|--from-wallpaper]` or `noxforge-ctl sync` updates `~/.config/gtk-3.0/gtk.css` and `~/.config/gtk-4.0/gtk.css` and updates `gsettings` automatically. `noxforge-doctor` Schema 14 validates every `@import` path via `gtkImportIntegrity`.

### Flatpak Sandbox Overrides (Themes, Icons, Cursors & GTK 3/4)
Sandboxed Flatpaks need explicit read-only overrides to pick up NoxForge GTK themes, Duotone icons, Wayland cursors, and user accent CSS:

```bash
# Configure all Flatpak overrides in one command:
noxforge-ctl flatpak --enable
```

`noxforge-doctor` Schema 14 audits `themes`, `icons`, `cursors`, and `gtk` overrides under `flatpakIconAccess`.

---

## 2. Ecosystem v4 Complete Catalog (25 Applications)

| Category | Application (`noxforge-ctl ecosystem` ID) | What NoxForge v21.0.0 Ships |
| :--- | :--- | :--- |
| **Editors & IDEs** | **Neovim** (`neovim`) | Deepened Lua colorschemes (`140+` groups: Treesitter, LSP diagnostics, Telescope, Gitsigns, nvim-cmp, WhichKey, IndentBlankline) + live RPC reload |
| | **VS Code / Cursor** (`vscode`) | Full workbench, terminal & `semanticHighlighting` color theme extension (`NoxForge Dark` & `NoxForge Obsidian`) |
| | **Zed Editor** (`zed`) | `noxforge.json` & `noxforge_obsidian.json` JSON themes |
| | **Helix Editor** (`helix`) | `noxforge.toml` & `noxforge-obsidian.toml` syntax & UI themes |
| | **Kate / KWrite** *(native)* | `KSyntaxHighlighting` definitions (`NoxForge.theme`, `NoxForgeObsidian.theme`) |
| **Terminals** | **Ghostty** (`ghostty`) | Graphite & Obsidian palette configs + live `SIGUSR1` reload |
| | **Kitty** (`kitty`) | Graphite & Obsidian `.conf` themes + live `SIGUSR1` reload |
| | **Foot** (`foot`) | Graphite & Obsidian `.ini` themes + live `SIGUSR1` reload |
| | **Alacritty** (`alacritty`) | Graphite & Obsidian `.toml` imports |
| | **Konsole** *(native)* | `NoxForge.colorscheme` & `NoxForgeObsidian.colorscheme` |
| **Multiplexers & TUIs** | **tmux** (`tmux`) | Forge statusline & pane borders + live reload |
| | **Zellij** (`zellij`) | KDL terminal palette themes |
| | **Yazi** (`yazi`) | Graphite & Obsidian `theme.toml` with Forge accent cues |
| | **Lazygit** (`lazygit`) | Forge border & diff status `config.yml` palette |
| | **btop++** (`btop`) | `noxforge.theme` & `noxforge_obsidian.theme` |
| **Shell & CLI Utilities** *(New in v4!)* | **bat** (`bat`) | Sublime/TextMate `.tmTheme` syntax highlighting (Graphite & Obsidian) |
| | **git-delta** (`delta`) | Precision syntax-highlighted diff theme (`noxforge.gitconfig`) |
| | **fzf** (`fzf`) | `FZF_DEFAULT_OPTS` exports for POSIX shells (bash/zsh) and Fish |
| | **eza** (`eza`) | Semantic file-type directory listing palette (`theme.yml`) |
| | **Starship** (`starship`) | `starship.toml` (Graphite) & **`starship-obsidian.toml`** (OLED black) |
| | **Fastfetch Kinetic Studio v2** (`fastfetch`) | 3 presets (`main`, `cyber`, `minimal`) + custom ANSI Forge logos |
| **Launchers** | **Wofi** (`wofi`) *(New in v4!)* | Wayland-native GTK CSS launcher theme with Forge Notch selection |
| | **Rofi** (`rofi`) | Precision `.rasi` dark theme with Forge Notch geometry |
| **Browsers & Desktop Apps** | **Firefox / Zen / LibreWolf** (`firefox`) | `userChrome.css` **+ `userContent.css`** (Graphite & Obsidian) across profiles |
| | **Discord / Vesktop / Vencord / Equibop** (`discord`) | Graphite & Obsidian CSS overlays across native & Flatpak clients |
| | **Obsidian** (`obsidian`) | Graphite & Obsidian OLED CSS snippets |
| | **Plasma System Monitor** (`systemmonitor`) | Plasma 6.8 telemetry page with GPU VRAM % & CPU/RAM sensors |

---

## 3. Fastfetch Kinetic Studio v2

NoxForge v21.0.0 introduces **Fastfetch Kinetic Studio v2** with three curated presets (`main`, `cyber`, and `minimal`) and custom ANSI Forge logos:

```bash
# Apply a preset directly:
noxforge-ctl fastfetch --preset main
noxforge-ctl fastfetch --preset cyber
noxforge-ctl fastfetch --preset minimal

# Inspect active preset:
noxforge-ctl fastfetch --status
```

---

## 4. Highlights of New Ecosystem v4 CLI & Browser Integrations

### `bat`, `git-delta`, `fzf`, `eza`, and `wofi`
All five new CLI/Wayland tools are deployed cleanly with `noxforge-ctl ecosystem apply bat delta fzf eza wofi`:
* **`bat`**: Installs `NoxForge.tmTheme` / `NoxForgeObsidian.tmTheme` into `~/.config/bat/themes/` and configures `bat`'s theme config.
* **`git-delta`**: Generates `~/.config/noxforge/delta/noxforge.gitconfig` with crisp Forge diff markers (`#A3FF47` additions, `#FF6B7A` removals, `#22D3EE` hunk headers).
* **`fzf`**: Writes shell-ready `FZF_DEFAULT_OPTS` snippets for Bash/Zsh and Fish.
* **`eza`**: Deploys semantic file-type color rules to `~/.config/eza/theme.yml`.
* **`wofi`**: Installs a Wayland-native GTK CSS theme (`~/.config/wofi/style.css`) with Forge Notch selection rails.

### Firefox, Zen Browser & LibreWolf (`userChrome.css` + `userContent.css`)
In v21.0.0, browser styling extends beyond Firefox to **Zen Browser** and **LibreWolf**, adding **`userContent.css`** (styling internal pages like `about:home`, `about:newtab`, `about:preferences`, and scrollbars) alongside `userChrome.css` in both Graphite and Obsidian palettes.

1. Set `toolkit.legacyUserProfileCustomizations.stylesheets = true` in `about:config`.
2. Deploy automatically across detected profiles:
   ```bash
   noxforge-ctl ecosystem apply firefox
   ```

### Discord, Vesktop, Vencord & Equibop
Automatically detects native and Flatpak installations of Vesktop, Vencord, and Equibop and installs matching `noxforge.theme.css` and `noxforge_obsidian.theme.css` files:
```bash
noxforge-ctl ecosystem apply discord
```

---

## 5. Automated Reversible Deployment (`noxforge-ctl ecosystem`)

Manage all 25 apps from the CLI or **Tab 5 (Ecosystem & Apps)** of **NoxForge Control Center v6**. Every write creates a `.noxforge.bak` backup and records state in `~/.local/share/noxforge/ecosystem-state.json` so restoration is always lossless:

```bash
# Inspect detection, installed state, and backup availability across all 25 apps
noxforge-ctl ecosystem status

# Deploy themes to all detected apps in one step
noxforge-ctl ecosystem apply all

# Deploy themes to specific tools
noxforge-ctl ecosystem apply bat delta fzf eza wofi fastfetch neovim vscode

# Restore original user configurations from .noxforge.bak backups
noxforge-ctl ecosystem restore all

# Dry-run preview in JSON
noxforge-ctl ecosystem apply all --dry-run --json
```

---

## 6. Instant Palette Synchronization & Live Hot-Reload

```bash
# Switch entire desktop + live apps to Obsidian OLED
noxforge-ctl switch obsidian

# Switch entire desktop + live apps to Standard Graphite
noxforge-ctl switch graphite

# Synchronize all desktop layers, GTK 3/4, and Flatpak overrides
noxforge-ctl sync && noxforge-ctl flatpak --enable

# Repair any desynchronized surfaces via Doctor Schema 14
noxforge-doctor --apply-sync obsidian
```

# Color Schemes & Terminal Profiles (NoxForge 22.0.0)

NoxForge provides two complete color schemes for KDE applications and corresponding terminal profiles for **Konsole** (plus Ghostty, Kitty, Alacritty, and Foot), engineered to eliminate glare and eye strain while maintaining strict WCAG AAA text contrast.

---

## 1. The Color Schemes

### NoxForge Dark (Flagship Graphite)
Deep layered graphite surfaces engineered for long developer and workstation sessions:
* **Background / Canvas**: `#0D1419` (`rgb(13, 20, 25)`) — Deep workspace background.
* **Sunken / Inputs**: `#10191F` (`rgb(16, 25, 31)`) — Recessed views, text fields, tables.
* **Surface / Windows**: `#141E25` (`rgb(20, 30, 37)`) — Standard application windows and stable containers.
* **Raised / Controls**: `#1B2831` (`rgb(27, 40, 49)`) — Interactive buttons and raised elements.
* **Overlay / Menus**: `#22323B` (`rgb(34, 50, 59)`) — Context menus, dropdowns, OSDs, and switchers.
* **Hover State**: `#283942` (`rgb(40, 57, 66)`).
* **Selected Row / Item**: Dynamic per-accent `surfaceSelected` token (`#223429` Lime, `#15313B` Cyan, `#26203D` Violet, `#332918` Amber, `#331B22` Crimson, `#18283D` Ice, or computed for custom/wallpaper accents) — preventing neon glare and tint clashes.

### NoxForge Obsidian (True OLED Black)
Engineered specifically for OLED displays and zero-glare dark setups:
* **Background / Canvas**: `#000000` (`rgb(0, 0, 0)`) — True pitch-black; individual OLED pixels switch off completely.
* **Sunken / Inputs**: `#05080A` (`rgb(5, 8, 10)`).
* **Surface / Windows**: `#0A0F13` (`rgb(10, 15, 19)`).
* **Raised / Controls**: `#121B21` (`rgb(18, 27, 33)`).
* **Overlay / Menus**: `#1A252C` (`rgb(26, 37, 44)`).
* **Hover State**: `#202E38` (`rgb(32, 46, 56)`).
* **Selected Row / Item**: Dynamic per-accent `surfaceSelectedObsidian` token (`#192D1E` Lime, `#0E242C` Cyan, `#1B152E` Violet, `#261D0E` Amber, `#241016` Crimson, `#101C2C` Ice, or dynamically derived).

---

## 2. Text & 6-Accent Matrix Tokens (Tokens Schema 18)

NoxForge 22.0.0 uses **Tokens Schema 18**, expanding the Forge Accent Matrix to **6 curated WCAG-AA accents** (`lime`, `cyan`, `violet`, `amber`, `crimson`, `ice`), each paired with dedicated Graphite and Obsidian selection surfaces:

| Token | Hex Value | RGB | Role | Contrast / Selection Pair |
| :--- | :--- | :--- | :--- | :--- |
| `textPrimary` | `#E8F0F2` | `232, 240, 242` | Primary reading text and labels | **16.16 : 1** Graphite / **21.0 : 1** Obsidian (WCAG AAA) |
| `textSecondary`| `#A6B4B9` | `166, 180, 185` | Supporting descriptions and metadata | **8.76 : 1** (WCAG AAA) |
| `textDisabled` | `#748289` | `116, 130, 137` | Inactive / disabled elements | **3.93 : 1** (WCAG AA-Disabled) |
| `accent` (**Lime**) | `#A3FF47` | `163, 255, 71` | Default tactical focus & active rails | Selected: `#223429` (Graphite) / `#192D1E` (Obsidian) |
| `accent` (**Cyan**) | `#22D3EE` | `34, 211, 238` | Telemetry, busy progress, links | Selected: `#15313B` (Graphite) / `#0E242C` (Obsidian) |
| `accent` (**Violet**)| `#A78BFA` | `167, 139, 250` | Restrained aesthetic counterpoint | Selected: `#26203D` (Graphite) / `#1B152E` (Obsidian) |
| `accent` (**Amber**) | `#FBBF24` | `251, 191, 36` | Warm alerts, cautionary markers | Selected: `#332918` (Graphite) / `#261D0E` (Obsidian) |
| `accent` (**Crimson**) | `#FF8FA3` | `255, 143, 163` | High-contrast precision rose/crimson | Selected: `#331B22` (Graphite) / `#241016` (Obsidian) |
| `accent` (**Ice**) | `#93C5FD` | `147, 197, 253` | Cool titanium frost highlight | Selected: `#18283D` (Graphite) / `#101C2C` (Obsidian) |
| `negative` | `#FF6B7A` | `255, 107, 122` | Errors and destructive confirmations | **5.67 : 1** |

### Custom Hex & Wallpaper Accent Extraction
In addition to the 6 curated accents, NoxForge 22.0.0 supports:
* **Custom WCAG-AA Hex**: `noxforge-ctl accent custom '#38BDF8'` (minimum **4.5:1** contrast against both Graphite and Obsidian enforced).
* **Wallpaper Accent Extractor**: `noxforge-ctl accent --from-wallpaper [--sync-wallpaper]` samples your active (or specified) wallpaper and extracts a WCAG-AA safe accent automatically.

---

## 3. Konsole Color Profiles

NoxForge ships two dedicated `.colorscheme` files for Konsole:
* `NoxForge.colorscheme` (Graphite `#0D1419`)
* `NoxForgeObsidian.colorscheme` (Obsidian OLED `#000000`)

### ANSI 16-Color Palette Mapping

| ANSI Index | Logical Name | Hex Value | RGB | Usage |
| :---: | :--- | :--- | :--- | :--- |
| **0** | Black (Muted Text) | `#A6B4B9` | `166, 180, 185` | Comments, timestamps |
| **1** | Red | `#FF6B7A` | `255, 107, 122` | Errors, deletions, diff removals |
| **2** | Green | `#A3FF47` | `163, 255, 71` | Success, git additions, active branch |
| **3** | Yellow | `#FBBF24` | `251, 191, 36` | Warnings, command options |
| **4** | Blue | `#22D3EE` | `34, 211, 238` | Directories, informational tags |
| **5** | Magenta | `#A78BFA` | `167, 139, 250` | Special files, symlinks |
| **6** | Cyan | `#22D3EE` | `34, 211, 238` | Pointers, secondary telemetry |
| **7** | White | `#E8F0F2` | `232, 240, 242` | Default terminal text |

### Activating in Konsole
1. Open **Konsole** → **Settings** → **Manage Profiles...**
2. Select your active profile → **Edit** → **Appearance**.
3. Choose **NoxForge** or **NoxForge Obsidian** and click **Apply**.

---

## 4. Rapid CLI Palette & Accent Switching (Live Hot-Reload)

```bash
# Switch to Obsidian OLED with live hot-reload
noxforge-ctl switch obsidian

# Select any of the 6 curated Forge accents
noxforge-ctl accent crimson
noxforge-ctl accent ice

# Extract a WCAG-AA safe accent from the active wallpaper
noxforge-ctl accent --from-wallpaper --sync-wallpaper

# Or apply a custom WCAG-AA hex
noxforge-ctl accent custom '#38BDF8'
```

For all 25 ecosystem integrations (`bat`, `delta`, `fzf`, `eza`, `wofi`, Fastfetch Kinetic Studio v2, Ghostty, Kitty, Foot, Alacritty, Neovim, VS Code, Zed, Helix, Firefox/Zen/LibreWolf, Discord/Vesktop/Equibop, GTK 3/4), see the [Ecosystem & Application Parity Guide](Ecosystem-and-Application-Themes).

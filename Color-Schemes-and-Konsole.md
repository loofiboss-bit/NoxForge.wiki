# Color Schemes & Terminal Profiles (NoxForge 20.0.0)

NoxForge provides two complete color schemes for KDE applications and corresponding terminal color profiles for **Konsole**, designed to eliminate glare and eye strain.

---

## 1. The Color Schemes

### NoxForge Dark (Flagship Graphite)
The default desktop color scheme provides deep graphite surfaces that eliminate eye strain during long working sessions:
* **Background / Canvas**: `#0D1419` (`rgb(13, 20, 25)`) — Deep workspace background.
* **Sunken / Inputs**: `#10191F` (`rgb(16, 25, 31)`) — Recessed views, text fields, tables.
* **Surface / Windows**: `#141E25` (`rgb(20, 30, 37)`) — Standard application windows and stable containers.
* **Raised / Controls**: `#1B2831` (`rgb(27, 40, 49)`) — Interactive buttons and raised elements.
* **Overlay / Menus**: `#22323B` (`rgb(34, 50, 59)`) — Context menus, dropdowns, and switchers.
* **Hover State**: `#283942` (`rgb(40, 57, 66)`).
* **Selected Row / Item**: Dynamic per-accent surface token (`#223429` for Lime, `#15313B` for Cyan, `#26203D` for Violet, `#332918` for Amber, or dynamically tinted for custom accents) — avoiding harsh neon fills and preventing color clashes.

### NoxForge Obsidian (True OLED Black)
Engineered specifically for OLED displays and extreme dark-mode enthusiasts:
* **Background / Canvas**: `#000000` (`rgb(0, 0, 0)`) — True pitch-black, individual OLED pixels turn off completely.
* **Sunken / Inputs**: `#05080A` (`rgb(5, 8, 10)`).
* **Surface / Windows**: `#0A0F13` (`rgb(10, 15, 19)`).
* **Raised / Controls**: `#121B21` (`rgb(18, 27, 33)`).
* **Overlay / Menus**: `#1A252C` (`rgb(26, 37, 44)`).
* **Hover State**: `#202E38` (`rgb(32, 46, 56)`).
* **Selected Row / Item**: Dynamic per-accent surface token (`#192D1E` for Lime, `#0E242C` for Cyan, `#1B152E` for Violet, `#261D0E` for Amber, or dynamically tinted for custom accents).
* Maintains the identical 16:1 text contrast and restrained state markers.

---

## 2. Text & Accent Tokens (Token Schema 16)

NoxForge 20.0.0 uses **Tokens Schema 16**, introducing dedicated `surfaceSelected` and `surfaceSelectedObsidian` tokens for every accent palette, ensuring tree views, list selections, and menu highlights harmonize naturally without green-tint bleed on cool or warm accents:

| Token | Hex Value | RGB | Role | Contrast vs Background |
| :--- | :--- | :--- | :--- | :---: |
| `textPrimary` | `#E8F0F2` | `232, 240, 242` | Primary reading text and labels | **16.16 : 1** (WCAG AAA) |
| `textSecondary`| `#A6B4B9` | `166, 180, 185` | Supporting descriptions and metadata | **8.76 : 1** (WCAG AAA) |
| `textDisabled` | `#748289` | `116, 130, 137` | Inactive / disabled elements | **3.93 : 1** (WCAG AA-Disabled) |
| `accent` (Lime) | `#A3FF47` | `163, 255, 71` | Primary focus rings, active rails | **15.07 : 1** (against accentInk) |
| `surfaceSelected` (Lime) | `#223429` / `#192D1E` | `34, 52, 41` / `25, 45, 30` | Selected list items & row highlight | Subtle muted green tint |
| `accent` (Cyan) | `#22D3EE` | `34, 211, 238` | Telemetry, busy progress indicators | **8.62 : 1** |
| `surfaceSelected` (Cyan) | `#15313B` / `#0E242C` | `21, 49, 59` / `14, 36, 44` | Selected list items & row highlight | Coordinated slate cyan tint |
| `accent` (Violet)| `#A78BFA` | `167, 139, 250` | Restrained aesthetic counterpoint | **7.40 : 1** |
| `surfaceSelected` (Violet) | `#26203D` / `#1B152E` | `38, 32, 61` / `27, 21, 46` | Selected list items & row highlight | Coordinated deep amethyst tint |
| `accent` (Amber) | `#FBBF24` | `251, 191, 36` | Warm alerts, cautionary markers | **11.20 : 1** |
| `surfaceSelected` (Amber) | `#332918` / `#261D0E` | `51, 41, 24` / `38, 29, 14` | Selected list items & row highlight | Coordinated deep amber tint |
| `negative` | `#FF6B7A` | `255, 107, 122` | Errors and destructive confirmations | **5.67 : 1** |

### Custom Accent Tokens
In addition to the 4 canonical presets, NoxForge 20.0.0 supports arbitrary user-defined hex accents via `noxforge-ctl accent custom --hex "<HEX>"`. Custom accents are strictly validated against WCAG AA standards (minimum **4.5:1** contrast ratio against `#0D1419`) and compute corresponding `surfaceSelected` tinting automatically.

---

## 3. Konsole Color Profiles

NoxForge ships two dedicated `.colorscheme` files for KDE's Konsole terminal emulator:
* `NoxForge.colorscheme` (Graphite background)
* `NoxForgeObsidian.colorscheme` (OLED black background)

### ANSI 16-Color Palette Mapping

| ANSI Index | Logical Name | Hex Value | RGB | Preview / Usage |
| :---: | :--- | :--- | :--- | :--- |
| **0** | Black (Muted Text) | `#A6B4B9` | `166, 180, 185` | Comments, timestamps |
| **1** | Red | `#FF6B7A` | `255, 107, 122` | Errors, deletions, diff removals |
| **2** | Green | `#A3FF47` | `163, 255, 71` | Success, git additions, active branch |
| **3** | Yellow | `#FBBF24` | `251, 191, 36` | Warnings, command options |
| **4** | Blue | `#22D3EE` | `34, 211, 238` | Directories, informational tags |
| **5** | Magenta | `#A78BFA` | `167, 139, 250` | Special files, symlinks |
| **6** | Cyan | `#38BDF8` | `56, 189, 248` | Pointers, secondary variables |
| **7** | White | `#E8F0F2` | `232, 240, 242` | Default terminal text |

### Activating in Konsole
1. Open **Konsole**.
2. Click **Settings** → **Manage Profiles...**
3. Select your active profile and click **Edit**.
4. Navigate to the **Appearance** tab.
5. In the **Color Scheme & Font** list, select **NoxForge** (or **NoxForge Obsidian**).
6. Click **Apply**.

---

## 4. Rapid CLI Palette & Accent Switching

In v20.0.0, use `noxforge-ctl` to switch color palettes and accents across your entire desktop in seconds (which automatically writes GTK 3/4 CSS overrides and broadcasts KDE plasma color settings):

```bash
# Switch to Obsidian OLED
noxforge-ctl switch obsidian

# Select Forge Cyan accent
noxforge-ctl accent cyan

# Or apply a custom WCAG AA compliant accent hex
noxforge-ctl accent custom --hex "#38BDF8"
```

For setup guides covering Firefox, Zed, btop, Starship, Fastfetch, Discord, GTK 3/4, VS Code, Cursor, Neovim, and Helix, see the dedicated [Ecosystem & Application Parity Guide](Ecosystem-and-Application-Themes).

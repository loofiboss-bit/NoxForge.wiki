# Color Schemes & Terminal Profiles (NoxForge 14.0.0)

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
* **Selected Row / Item**: `#223429` (`rgb(34, 52, 41)`) — Restrained olive-tinted neutral surface, avoiding harsh neon fills.

### NoxForge Obsidian (True OLED Black)
Engineered specifically for OLED displays and extreme dark-mode enthusiasts:
* **Background / Canvas**: `#000000` (`rgb(0, 0, 0)`) — True pitch-black, individual OLED pixels turn off completely.
* **Sunken / Inputs**: `#05080A` (`rgb(5, 8, 10)`).
* **Surface / Windows**: `#0A0F13` (`rgb(10, 15, 19)`).
* **Raised / Controls**: `#121B21` (`rgb(18, 27, 33)`).
* **Overlay / Menus**: `#1A252C` (`rgb(26, 37, 44)`).
* **Hover State**: `#202E38` (`rgb(32, 46, 56)`).
* **Selected Row / Item**: `#192D1E` (`rgb(25, 45, 30)`).
* Maintains the identical 16:1 text contrast and restrained Electric Lime state markers.

---

## 2. Text & Accent Tokens (Token Schema 10)

| Token | Hex Value | RGB | Role | Contrast vs Background |
| :--- | :--- | :--- | :--- | :---: |
| `textPrimary` | `#E8F0F2` | `232, 240, 242` | Primary reading text and labels | **16.16 : 1** (WCAG AAA) |
| `textSecondary`| `#A6B4B9` | `166, 180, 185` | Supporting descriptions and metadata | **8.76 : 1** (WCAG AAA) |
| `textDisabled` | `#748289` | `116, 130, 137` | Inactive / disabled elements | **3.93 : 1** (WCAG AA-Disabled) |
| `accent` (Lime) | `#A3FF47` | `163, 255, 71` | Primary focus rings, active rails | **15.07 : 1** (against accentInk) |
| `accent` (Cyan) | `#22D3EE` | `34, 211, 238` | Telemetry, busy progress indicators | **8.62 : 1** |
| `accent` (Violet)| `#A78BFA` | `167, 139, 250` | Restrained aesthetic counterpoint | **7.40 : 1** |
| `accent` (Amber) | `#FBBF24` | `251, 191, 36` | Warm alerts, cautionary markers | **11.20 : 1** |
| `negative` | `#FF6B7A` | `255, 107, 122` | Errors and destructive confirmations | **5.67 : 1** |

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

In v14.0.0, use `noxforge-ctl` to switch color palettes and accents across your entire desktop in seconds:

```bash
# Switch to Obsidian OLED
noxforge-ctl switch obsidian

# Select Forge Cyan accent
noxforge-ctl accent cyan
```

For setup guides covering Firefox, Zed, btop, Starship, Fastfetch, Discord, GTK 3/4, VS Code, Cursor, Neovim, and Helix, see the dedicated [Ecosystem & Application Parity Guide](Ecosystem-and-Application-Themes).

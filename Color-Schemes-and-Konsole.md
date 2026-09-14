# Color Schemes & Terminal Profiles (NoxForge 12.0.0)

NoxForge provides two complete color schemes for KDE applications and corresponding terminal color profiles for **Konsole**.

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

### NoxForge Obsidian (True Black Companion)
Designed for OLED displays and users who prefer pure blacks:
* Drops the canvas and sunken foundations to pure `#000000` / `#080C0E`.
* Maintains identical contrast contracts for text and electric-lime state markers.

---

## 2. Text & Accent Tokens

| Token | Hex Value | RGB | Role | Contrast vs Background |
| :--- | :--- | :--- | :--- | :---: |
| `textPrimary` | `#E8F0F2` | `232, 240, 242` | Primary reading text and labels | **16.16 : 1** (WCAG AAA) |
| `textSecondary`| `#A6B4B9` | `166, 180, 185` | Supporting descriptions and metadata | **8.76 : 1** (WCAG AAA) |
| `textDisabled` | `#748289` | `116, 130, 137` | Inactive / disabled elements | **3.93 : 1** (WCAG AA-Disabled) |
| `accent` | `#A3FF47` | `163, 255, 71` | Active markers, focus rings, single primary action | **15.07 : 1** (against accentInk) |
| `accentPressed`| `#82D936` | `130, 217, 54` | Pressed state for primary actions | **10.60 : 1** |
| `detailCyan` | `#22D3EE` | `34, 211, 238` | Information and busy progress indicators | **8.62 : 1** |
| `detailViolet`| `#A78BFA` | `167, 139, 250` | Rare identity counterpoint | **7.40 : 1** |
| `negative` | `#FF6B7A` | `255, 107, 122` | Errors and destructive confirmations | **5.67 : 1** |
| `neutral` | `#FBBF24` | `251, 191, 36` | Warnings and cautionary states | **11.20 : 1** |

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

## 4. Wayland Terminal Parity

V12 also ships deterministic Graphite and Obsidian configurations for Ghostty,
Alacritty, Kitty, and Foot. They are included in the portable and complete
archives under `noxforge/terminals/` and are diagnosed by doctor schema 5.
Use the files for the terminal you already run; NoxForge does not install or
switch terminal applications automatically.

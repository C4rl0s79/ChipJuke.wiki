# Compact Layout & Folder Browser (EN)

> [🇵🇱 Wersja polska](Uklad-kompaktowy-i-foldery-PL) · [🏠 Home](Home)

Starting in **v1.2.0**, ChipJuke provides two switchable layouts under **`F10` → Layout**:
- **Classic** — traditional FastTracker 2 layout with a right-hand playlist & info sidebar.
- **Compact (2-row scopes)** — optimized for widescreen displays, high-channel-count chips (such as 24-channel PlayStation 1 SPU), and fast folder-based browsing.

---

## Compact Layout Structure

1. **Top bar** (sized to guarantee at least **8 visible playlist rows**):
   - **Left — Transport**: enlarged track title (`1.35×`), larger `Prev / Play / Pause / Stop / Next / Open` buttons, thicker `8 px` seek bar, and volume slider.
   - **Right — Playlist & Folders** in a 3-column layout:
     - `[Playlist controls]` | `[Folders — 1/3 width]` | `[Track list — 2/3 width]`
2. **Middle — Full-width Pattern view**:
   - **2-row channel oscilloscope strip** (odd channels on top, even channels on bottom — all 24 PS1 voices fit on screen at once).
   - **Auto-expanding columns** — when a tune has fewer channels than the window width, columns expand automatically to fill 100% of the viewport.
3. **Bottom bar**:
   - **2-column `INFO GD3` panel** (Title, Game, System, Author, Format | Length, Loop, Chips, VGM By, Notes).
   - **Master oscilloscope** + stereo L/R VU meters.

---

## Quick Folder Browser

The folder panel beside the playlist lets you browse your music library and play whole albums with a single click:

### Header buttons
- **`^`** — go to parent folder.
- **`:`** — go to drives & recent folders view.
- **`+`** — load current folder into the playlist (according to the *Folder click* setting).
- **`...`** — configure **Library root folder** (`quickFoldersRoot`, saved in `settings.json`).

### Clicking items in the folder list
- **Folder containing music files** (even if it also contains `.m3u`, `.mo3`, or subfolders):
  - **Single click** immediately loads its deduplicated tracks into the playlist and **starts playing** — without entering the folder.
  - If it also has subfolders, a **`>`** button on the right lets you manually enter it.
- **Container folder** (only subfolders, no music files directly inside, e.g. `D:\Music\PS1\`):
  - Single click **opens** the folder to show its subfolders.
  - The **`+`** button on the right loads all of its subfolders.
- **`[M3U]` (`.m3u`, `.m3u8`) and `[MO3]` (`.mo3`) files**:
  - Listed as track-group items right inside the folder panel.
  - Clicking one creates or selects a **separate playlist** named after the file (deduplicated) and starts playback.

### Folder click mode (`F10` → `Folder click`)
- **`replace active`** *(default)* — clicking a folder replaces the active playlist with its deduplicated tracks and starts playing.
- **`separate playlists`** — clicking a folder / `[+]` creates or updates separate playlists for each subfolder and `.m3u` / `.m3u8` / `.mo3` file (without duplicates).

> **Note:** Manual M3U import (`Import M3U` / `Ctrl+I`) appends deduplicated tracks directly to the **active playlist** without creating extra tabs.

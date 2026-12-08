# Controls, Shortcuts & Command Line (EN)

> [🇵🇱 Wersja polska](Sterowanie-i-skroty-PL) · [🏠 Home](Home)

Every keyboard shortcut and gamepad button can be remapped in **Settings (`F10`) → Bindings**.

---

## 🎮 Gamepad (Xbox layout)

SDL automatically maps most controllers to the Xbox layout. Gamepad input is processed only while the ChipJuke window has focus.

| Control | Action |
|---|---|
| **D-pad / Left stick** | Navigate (with auto-repeat) |
| **A / B** | Confirm / Back |
| **X** | Solo (pattern) · remove entry (playlist) · add this folder (file browser) |
| **Y** | Entry menu · mark entry (file browser) |
| **Start** | Play / Pause |
| **LB / RB** | Previous / next panel |
| **LT / RT** or **L3 / R3** | Previous / next track |
| **Right stick up / down** | Page up / Page down |
| **Select (Back / View)** | Cycle oscilloscope strip height (small / large / hidden) |

---

## ⌨️ Keyboard

| Key | Action |
|---|---|
| **Space** | Play / Pause |
| **Esc** | Stop · close notice/dialog · go back |
| **P / N** | Previous / next track |
| **Tab / Shift+Tab** | Next / previous panel (Transport, Pattern, Playlist, Info) |
| **← / →** (Transport) | Seek −5 s / +5 s |
| **`+` / `-`** | Shorter / longer pattern row (1/120 s … 1/10 s) |
| **M** or **Enter**, **S** (Pattern) | Mute / Solo selected channel |
| **1…9, 0** / **Shift+1…0** | Mute / Solo channels 1–10 |
| **U / C / R** (Pattern) | Unmute all / clear solo / reset both |
| **↑ / ↓**, **Enter**, **Delete** (Playlist) | Select, play, remove entry |
| **Ctrl+↑ / Ctrl+↓** (Playlist) | Move entry up / down |
| **← / →** (Playlist) | Switch active playlist |
| **Ctrl+O / Ctrl+Shift+O** | Add files / add folder |
| **Ctrl+I / Ctrl+E** | Import / export M3U |
| **F2 / F3** | UI language (EN/PL) / GD3 tag language (EN/JP) |
| **F4** | Cycle oscilloscope strip height (small / large / hidden) |
| **F6 / F7** | Repeat (Off / All / One) / Shuffle |
| **F8 / F9 / Shift+Delete** | New / rename / delete playlist |
| **F10 / F12** | Settings / diagnostics overlay |

---

## 🖱️ Mouse

- **Click seek bar** — jump to position.
- **Drag volume bar** — adjust volume smoothly.
- **Mouse wheel** — smooth sub-pixel scrolling for the playlist and folder panel.
- **Shift + wheel** (Pattern) — horizontal scrolling of channel columns.
- **Double-click** playlist entry — play track.
- **Right-click** playlist entry — context menu (play, remove, move, download cloud placeholder).
- **Drag & Drop** — drop files or folders onto the window to add them to the active playlist.

---

## 💻 Command Line (CLI)

```powershell
ChipJuke.exe [options] [file.vgm | file.psf | file.spc | ... | folder ...]
```

Passed files/folders are added to the active playlist and played. Without arguments, the last session is restored (paused).

| Option | Meaning |
|---|---|
| `--pl` | Start with the Polish UI |
| `--settings-dir=<folder>` | Store `settings.json`, `playlists.json`, and `library-cache.json` in this folder |
| `--allow-network-paths` | Allow UNC `\\server\share\...` paths (blocked by default) |
| `--no-autoplay` | Load without starting playback |
| `--null-audio` | Disable audio output (tests / CI) |
| `--diag` | Start with the diagnostics overlay (`F12`) |
| `--row-ticks=N` | Pattern row length in 44 100 Hz ticks (e.g., `735` = 1/60 s, `2205` = 1/20 s) |
| `--scopes-large` / `--scopes-hidden` | Initial oscilloscope strip height |

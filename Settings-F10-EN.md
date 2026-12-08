# Settings (F10) & Configuration (EN)

> [🇵🇱 Wersja polska](Ustawienia-F10-PL) · [🏠 Home](Home)

Press **`F10`** to open Settings. Adjust values with **← / →**, mouse click, or mouse wheel.

---

## Complete Settings Reference (`F10`)

| # | Setting | Values / Description |
|---|---|---|
| 1 | **Audio device** | System default or a specific WASAPI output (`Enter` refreshes the device list). Automatically falls back to default if the chosen device disconnects. |
| 2 | **Loop count** | `0` (infinite `∞`) or `1–99` (default `2`). |
| 3 | **Fade out** | Fade-out duration at loop end: `0.00 s – 30.00 s` in `0.25 s` steps (default `1.00 s`). |
| 4 | **Non-loop end** | Behavior for tracks without a loop: `stop` (default) or `fade out`. |
| 5 | **Volume** | `0% – 100%` in `5%` steps (default `80%`). |
| 6 | **Language** | `English` / `Polski` (shortcut: `F2`). |
| 7 | **GD3 tags** | `EN` / `JP (日本語)` (shortcut: `F3`). |
| 8 | **Pattern row length** | `1/120 s` … `1/10 s` (default `1/20 s`, shortcuts `+` / `-`). |
| 9 | **Network paths (UNC)** | `blocked` (default) / `allowed`. Enabling requires explicit confirmation (see security section below). |
| 10 | **Button hints** | `hidden` (default) / `always` — bottom gamepad button hint bar. |
| 11 | **Key & pad bindings** | Opens the full keyboard and gamepad remapping editor. |
| 12 | **Layout** | `Classic` / `Compact (2-row scopes)`. |
| 13 | **Font: Transport** | `Auto` or `50% – 200%` in `5%` steps — independent font scale for Transport. |
| 14 | **Font: Playlist** | `Auto` or `50% – 200%` in `5%` steps — independent font scale for Playlist & Folders (Compact top bar automatically grows to keep ≥ 8 visible rows). |
| 15 | **Font: Pattern** | `Auto` or `50% – 200%` in `5%` steps — independent font scale for Pattern & channel headers. |
| 16 | **Font: Info** | `Auto` or `50% – 200%` in `5%` steps — independent font scale for `INFO GD3`. |
| 17 | **Library root folder** | Starting directory for the folder browser (up to 512 chars; empty resets to drives & recent folders). |
| 18 | **Folder click** | `replace active` / `separate playlists` — how clicking folders and `.m3u`/`.m3u8`/`.mo3` groups populates playlists. |

> **Multi-DPI displays (100% / 125% / 150% / 200%):** All font scales (`Auto` and per-panel overrides) scale consistently with each monitor's Windows DPI setting.

---

## Where Configuration Files Live

**`settings.json`**, **`playlists.json`**, and **`library-cache.json`** are stored:
1. **Next to `ChipJuke.exe`** (portable mode) whenever that folder is writable.
2. Otherwise (e.g., under `C:\Program Files`) — in **`%APPDATA%\ChipJuke`**.
3. You can override the folder with `--settings-dir=<folder>`.

Corrupted `settings.json` or `playlists.json` files are **never silently overwritten** — a `.bad` backup is preserved and ChipJuke shows an actionable notice.

---

## Network Paths (UNC) Security

UNC paths (`\\server\share\...`) are **blocked by default** because opening a Windows SMB path can automatically send your Windows NTLM credentials to a remote host:
- UNC paths are rejected in playlists, M3U imports, session restore, and drag & drop unless explicitly enabled in `F10` or via `--allow-network-paths`.
- Mapped network drives (`DRIVE_REMOTE`) and symlinks/junctions pointing to network shares are blocked in the file browser and folder panel without ever contacting the remote server.
- URLs (`http://`, `file://`, ...) and Windows device namespaces (`\\.\`, `\\?\`) are always rejected.

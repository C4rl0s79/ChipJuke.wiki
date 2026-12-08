# Building from Source, Architecture & Licensing (EN)

> [🇵🇱 Wersja polska](Budowanie-i-architektura-PL) · [🏠 Home](Home)

---

## Building from Source (Windows x64)

### Requirements
- **Visual Studio 2022+** or **Visual Studio Build Tools** (`MSVC x64`, `CMake`, `Ninja`)
- **Git** (with submodules)
- **[vcpkg](https://github.com/microsoft/vcpkg)** with `VCPKG_ROOT` set

### Build & Test
```powershell
git clone --recurse-submodules https://github.com/C4rl0s79/ChipJuke
cd ChipJuke

# Configure + Release build + full test suite (vgmplay_tests)
powershell -NoProfile -ExecutionPolicy Bypass -File tools\dev-build.ps1

# Clean build + tests + deterministic portable ZIP + SHA256SUMS.txt
powershell -NoProfile -ExecutionPolicy Bypass -File tools\package.ps1
```

- vcpkg dependencies are pinned via `vcpkg.json` (`builtin-baseline`) using triplet **`x64-windows-static`** and static CRT (`/MT`), producing a single portable `ChipJuke.exe` with zero third-party DLLs.
- Single source of truth for versioning: `project(vgmplay VERSION ...)` and `VGMPLAY_VERSION_SUFFIX` in `CMakeLists.txt` (verified against `vcpkg.json`).
- Pushing a `v*` tag on `main` triggers `.github/workflows/release.yml`, which builds, tests, packages `ChipJuke-<version>-win64.zip` + `SHA256SUMS.txt`, and drafts a GitHub Release.

---

## Architecture Overview

The codebase is organized into clean C++20 static libraries (`/W4`, zero warnings):

| Module | Directory | Responsibility |
|---|---|---|
| `format` | `src/format/` | Pre-validation & header parsers for VGM/VGZ, S98, DRO, GYM, SID, xSF/PSF, GME, tracker modules, and `supportedExtensions()`. |
| `loader` | `src/loader/` | Safe disk loading (size limits, gzip decompression, safe PSF `_lib` resolution, cloud/UNC protection). |
| `engine` | `src/engine/` | Audio thread and decoders (`VgmDecoder`, `GmeDecoder`, `SidDecoder`, `MptDecoder`, `PsfDecoder`), mute/solo, seeking, per-channel scopes. |
| `chipstate` | `src/chipstate/` | Offline tracker pattern builder (`Pattern`): decodes notes, instruments, volumes, effects, and `===` across supported chips & formats. |
| `audio_out` | `src/audio_out/` | WASAPI output via `miniaudio` with lock-free PCM ring buffer and automatic device fallback. |
| `library` | `src/library/` | Background directory scanner `ScanJob` (Win32 `FindFirstFileExW` with `\\?\` extended paths) and `MetaCache`. |
| `playlist` | `src/playlist/` | Multi-playlist model, JSON persistence, M3U/M3U8 import/export with path-safety enforcement. |
| `settings` | `src/settings/` | Atomic persistence & validation for `settings.json`, session state, UI and library preferences. |
| `input` | `src/input/` | SDL3 keyboard & gamepad input abstraction with full remapping. |
| `ui` | `src/ui/` | Dear ImGui 1.93 UI (Classic & Compact layouts, scopes, pattern view, quick folder browser, gamepad file browser, `F10` settings, EN/PL i18n). |
| `app` | `src/app/` | `AppController`, `IoWorker` (off-UI-thread disk I/O), SDL3/Direct3D 11 loop, and `ChipJuke.exe`. |

---

## Testing & Fuzzing

- **500+ unit and integration tests** (`doctest`, `vgmplay_tests`) covering parsers, decoders, oscilloscopes, UI layout, session restore, playlists, folder scanning, and path security.
- **11+ libFuzzer targets** (VGM header, command stream, GD3, gzip, decoder, pattern, settings, playlists, M3U, cache, GME, PSF) with regression corpora — see [`docs/testing/fuzzing.md`](https://github.com/C4rl0s79/ChipJuke/blob/main/docs/testing/fuzzing.md).

---

## Third-Party Components & Licensing

ChipJuke is free software under **`GPL-2.0-only`** ([`LICENSE`](https://github.com/C4rl0s79/ChipJuke/blob/main/LICENSE)).

| Library | Version / Source | License | Role |
|---|---|---|---|
| **libvgm** | submodule `external/libvgm` | mixed (see [`libvgm-audit.md`](https://github.com/C4rl0s79/ChipJuke/blob/main/docs/licensing/libvgm-audit.md)) | Sound chip emulation, VGM/VGZ/S98/DRO/GYM |
| **Game_Music_Emu (`libgme`)** | submodule `0.6.6` | LGPL-2.1+ (+ `emu2413` MIT) | NSF, NSFE, SPC, GBS, HES, AY, KSS, SAP |
| **libsidplayfp** & **libresidfp** | submodules `3.1.2` / `1.3.0` | GPL-2.0-or-later | Commodore 64 & SID chip emulation |
| **libupse** | submodule `@ 0cc4884` | GPL-2.0 | PlayStation 1 (R3000A + P.E.Op.S. SPU) for PSF/MINIPSF |
| **libopenmpt** | vcpkg `0.8.7` | BSD-3-Clause | Tracker modules (MOD, XM, S3M, IT, MPTM, MO3, …) |
| **mpg123 / libogg / libvorbis** | vcpkg `1.33.7` / `1.3.6` / `1.3.7` | LGPL-2.1 / BSD-3-Clause | MP3/OGG sample decoding in MO3 files |
| **SDL3** | vcpkg `3.4.20` | zlib | Windowing, events, gamepad support, native dialogs |
| **Dear ImGui** | vcpkg `1.93.0` | MIT | UI rendering (Direct3D 11 + SDL3) |
| **miniaudio** | vcpkg `0.11.26` | MIT-0 / Public Domain | WASAPI audio output |
| **zlib / nlohmann/json** | vcpkg `1.3.2` / `3.12.0` | zlib / MIT | gzip decompression / JSON settings & playlists |
| **BIZ UDGothic Regular** | embedded resource | SIL OFL 1.1 | Font with full Latin/Polish & Japanese glyph coverage |

Full third-party notices: [`THIRD_PARTY_NOTICES.md`](https://github.com/C4rl0s79/ChipJuke/blob/main/THIRD_PARTY_NOTICES.md).

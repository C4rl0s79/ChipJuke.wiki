# Supported Formats & Sound Chips (EN)

> [🇵🇱 Wersja polska](Obslugiwane-formaty-PL) · [🏠 Home](Home)

ChipJuke plays console, retro computer, and tracker music while decoding real notes and rendering per-channel oscilloscopes.

## Format Overview

| Category | Extensions | Emulation Engine | Note Decoding | Per-Channel Scopes |
|---|---|---|---|---|
| **VGM / VGZ** | `.vgm`, `.vgz`, `.vgm.gz` | `libvgm` | Yes (PSG / FM / PCM chips) | Yes |
| **S98 / DRO / GYM** | `.s98`, `.dro`, `.gym` (+ `.gz`) | `libvgm` | Yes (FM / OPL / PSG) | Yes |
| **PlayStation 1** | `.psf`, `.minipsf` (+ `.gz`) + `.psflib` | `libupse` (R3000A + P.E.Op.S. SPU) | Yes (24 SPU voices: note, volume, `===`) | Yes (24 channels, 44.1 kHz) |
| **Commodore 64 SID** | `.sid`, `.psid`, `.rsid` (+ `.gz`) | `libsidplayfp` + `libresidfp` | Yes (up to 3 SID chips × 4 ch: 3 voices + Digi) | Yes |
| **Console / Computer (`libgme`)** | `.nsf`, `.nsfe`, `.spc`, `.gbs`, `.hes`, `.ay`, `.kss`, `.sap` (+ `.gz`) | `Game_Music_Emu` | Yes (all 8 formats) | Yes |
| **Tracker Modules** | `.mod`, `.xm`, `.s3m`, `.it`, `.mptm`, `.mo3`, `.med`, `.stm`, `.mtm`, `.669`, `.ult`, `.far`, `.okt`, `.ptm`, `.psm`, `.umx` & ~25 more (+ `.gz`) | `libopenmpt` (+ `mpg123`, `libogg`, `libvorbis`) | Yes (notes, instruments, volume, effects, `===`) | Yes |

Multi-track files (`NSF`, `NSFE`, `GBS`, `HES`, `AY`, `KSS`, `SAP`, multi-tune `SID`, and multi-subsong modules) are **automatically expanded** into individual playlist entries (`path#track` in M3U/JSON).

---

## Sound Chips with Note Decoding

| Family | Chips |
|---|---|
| **PSG / Square / Wavetable** | SN76489, AY8910 (+ ZX Spectrum Beeper), Game Boy DMG, HuC6280 (PC Engine), Atari POKEY, NES APU + FDS + VRC6 + Namco 163 + Sunsoft 5B + MMC5, Konami SCC (K051649) |
| **Yamaha FM** | YM2612 (incl. DAC), YM2151, YM2203, YM2608 (OPNA), YM2610/B (OPNB), YM2413 / VRC7, YM3812, YM3526, Y8950 (incl. ADPCM), YMF262 |
| **PCM / ADPCM** | SNES S-DSP (SPC700), Sony SPU (PS1, 24 voices), SegaPCM, QSound, OKIM6295, OKIM6258, C140, K054539, K053260, GA20, YM2608/YM2610 ADPCM & rhythm |

- All other chips supported by `libvgm` play normally (their pattern columns display `...`).
- For PCM chips (SNES S-DSP, PS1 SPU, SegaPCM, etc.), displayed notes represent **relative sample pitch**.

---

## Special Notes

### PlayStation 1 (`.minipsf` & `.psflib`)
- `.minipsf` files reference shared `.psflib` libraries via `_lib`, `_lib2`, ... tags.
- ChipJuke resolves `_lib` safely inside the track's directory (blocking path traversal `..` and dependency cycles).
- `.psflib` files are skipped during folder scans so they do not appear as standalone tracks on playlists.

### Yamaha OPL4 (`YMF278B` / Moonsound)
- Built-in ROM instruments require **`yrw801.rom`** (not bundled).
- Place your own copy of `yrw801.rom` next to `ChipJuke.exe` or next to the track. Without it, the Info panel displays a warning and ROM instruments are silent.

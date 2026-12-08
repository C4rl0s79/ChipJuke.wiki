# Obsługiwane formaty i układy dźwiękowe (PL)

> [🇬🇧 English version](Supported-Formats-EN) · [🏠 Strona główna](Home)

ChipJuke odtwarza muzykę z konsol, komputerów retro i trackerów, dekodując nuty i rysując oscyloskopy dla poszczególnych kanałów.

## Zestawienie formatów

| Kategoria | Rozszerzenia | Silnik emulacji | Dekodowanie nut | Oscyloskopy per kanał |
|---|---|---|---|---|
| **VGM / VGZ** | `.vgm`, `.vgz`, `.vgm.gz` | `libvgm` | Tak (wiele układów PSG/FM/PCM) | Tak |
| **S98 / DRO / GYM** | `.s98`, `.dro`, `.gym` (+ `.gz`) | `libvgm` | Tak (FM / OPL / PSG) | Tak |
| **PlayStation 1** | `.psf`, `.minipsf` (+ `.gz`) + `.psflib` | `libupse` (R3000A + P.E.Op.S. SPU) | Tak (24 głosy SPU: nuta, głośność, `===`) | Tak (24 kanały, 44.1 kHz) |
| **Commodore 64 SID** | `.sid`, `.psid`, `.rsid` (+ `.gz`) | `libsidplayfp` + `libresidfp` | Tak (do 3 układów SID × 4 kanały: 3 głosy + Digi) | Tak |
| **Konsole / komputery (`libgme`)** | `.nsf`, `.nsfe`, `.spc`, `.gbs`, `.hes`, `.ay`, `.kss`, `.sap` (+ `.gz`) | `Game_Music_Emu` | Tak (wszystkie 8 formatów) | Tak |
| **Moduły trackerowe** | `.mod`, `.xm`, `.s3m`, `.it`, `.mptm`, `.mo3`, `.med`, `.stm`, `.mtm`, `.669`, `.ult`, `.far`, `.okt`, `.ptm`, `.psm`, `.umx` i ~25 innych (+ `.gz`) | `libopenmpt` (+ `mpg123`, `libogg`, `libvorbis`) | Tak (nuty, instrumenty, głośność, efekty, `===`) | Tak |

Wszystkie pliki wielościeżkowe (np. `NSF`, `NSFE`, `GBS`, `HES`, `AY`, `KSS`, `SAP`, wieloutworowe `SID` i moduły z wieloma podutworami) są **automatycznie rozwijane** na osobne pozycje w playliście (`ścieżka#numer` w M3U/JSON).

---

## Układy dźwiękowe z dekodowaniem nut (VGM / S98 / DRO / GYM)

| Rodzina | Układy |
|---|---|
| **PSG / fala prostokątna / wavetable** | SN76489, AY8910 (+ ZX Spectrum Beeper), Game Boy DMG, HuC6280 (PC Engine), Atari POKEY, NES APU + FDS + VRC6 + Namco 163 + Sunsoft 5B + MMC5, Konami SCC (K051649) |
| **Yamaha FM** | YM2612 (w tym DAC), YM2151, YM2203, YM2608 (OPNA), YM2610/B (OPNB), YM2413 / VRC7, YM3812, YM3526, Y8950 (w tym ADPCM), YMF262 |
| **PCM / ADPCM** | SNES S-DSP (SPC700), Sony SPU (PS1, 24 głosy), SegaPCM, QSound, OKIM6295, OKIM6258, C140, K054539, K053260, GA20, YM2608/YM2610 ADPCM i rytm |

- Pozostałe układy wspierane przez `libvgm` odtwarzają się normalnie (ich kolumny we wzorcu wyświetlają `...`).
- Dla układów PCM (np. SNES S-DSP, PS1 SPU, SegaPCM) wyświetlana nuta odpowiada **względnej wysokości próbki** (ta sama próbka przy tej samej częstotliwości daje tę samą nutę).

---

## Uwagi specjalne

### PlayStation 1 (`.minipsf` i `.psflib`)
- Pliki `.minipsf` korzystają ze wspólnych bibliotek `.psflib` (tagi `_lib`, `_lib2`, ...).
- ChipJuke bezpiecznie rozwiązuje ścieżki `_lib` wyłącznie w obrębie katalogu utworu (z ochroną przed wyjściem poza katalog, `..` oraz cyklami).
- Pliki `.psflib` są automatycznie pomijane podczas skanowania folderów jako biblioteki pomocnicze (nie trafiają na playlistę jako osobne utwory).

### Yamaha OPL4 (`YMF278B` / Moonsound)
- Wbudowane instrumenty ROM układu OPL4 wymagają pliku **`yrw801.rom`** (nie jest dołączony do ChipJuke ze względów prawnych).
- Umieść własną kopię `yrw801.rom` obok `ChipJuke.exe` albo w tym samym folderze co odtwarzany utwór. Bez tego pliku panel `INFO GD3` pokaże ostrzeżenie, a instrumenty ROM będą niesłyszalne.

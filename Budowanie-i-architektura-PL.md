# Budowanie ze źródeł, architektura i licencje (PL)

> [🇬🇧 English version](Building-and-Architecture-EN) · [🏠 Strona główna](Home)

---

## Budowanie ze źródeł (Windows x64)

### Wymagania
- **Visual Studio 2022+** lub **Visual Studio Build Tools** (komponent `MSVC x64`, `CMake`, `Ninja`)
- **Git** (z obsługą submodułów)
- **[vcpkg](https://github.com/microsoft/vcpkg)** ze zmienną środowiskową `VCPKG_ROOT`

### Kompilacja i testy
```powershell
git clone --recurse-submodules https://github.com/C4rl0s79/ChipJuke
cd ChipJuke

# Konfiguracja + kompilacja Release + pełny zestaw testów (vgmplay_tests)
powershell -NoProfile -ExecutionPolicy Bypass -File tools\dev-build.ps1

# Czysty build + testy + deterministyczna paczka ZIP + SHA256SUMS.txt
powershell -NoProfile -ExecutionPolicy Bypass -File tools\package.ps1
```

- Zależności z vcpkg są przypięte przez `vcpkg.json` (`builtin-baseline`) w trybie manifestu z tripletem **`x64-windows-static`** i statycznym CRT (`/MT`), co daje jeden przenośny plik `ChipJuke.exe` bez zewnętrznych DLL.
- Źródło prawdy dla wersji to `project(vgmplay VERSION ...)` oraz `VGMPLAY_VERSION_SUFFIX` w `CMakeLists.txt` (zgodne z `vcpkg.json`).
- Wypchnięcie tagu `v*` na `main` automatycznie uruchamia workflow GitHub Actions (`.github/workflows/release.yml`), który buduje, testuje, pakuje `ChipJuke-<wersja>-win64.zip` + `SHA256SUMS.txt` i tworzy draft wydania.

---

## Architektura projektu

Kod podzielony jest na odizolowane biblioteki statyczne C++20 (`/W4`, bez ostrzeżeń):

| Moduł | Katalog | Odpowiedzialność |
|---|---|---|
| `format` | `src/format/` | Walidacja i parsery nagłówków VGM/VGZ, S98, DRO, GYM, SID, xSF/PSF, GME, modułów oraz lista `supportedExtensions()`. |
| `loader` | `src/loader/` | Bezpieczne ładowanie plików z dysku (limity rozmiaru, dekompresja gzip, bezpieczne rozwiązywanie `_lib` w PSF, ochrona przed chmurą/UNC). |
| `engine` | `src/engine/` | Wątek audio i dekodery (`VgmDecoder`, `GmeDecoder`, `SidDecoder`, `MptDecoder`, `PsfDecoder`), mute/solo, seek, renderowanie oscyloskopów per kanał. |
| `chipstate` | `src/chipstate/` | Offline'owe budowanie wzorca trackera (`Pattern`): dekodowanie nut, instrumentów, głośności, efektów i `===` dla wszystkich wspieranych układów i formatów. |
| `audio_out` | `src/audio_out/` | Wyjście WASAPI przez `miniaudio` z pierścieniem PCM i automatycznym fallbackiem urządzenia. |
| `library` | `src/library/` | Asynchroniczny skaner katalogów `ScanJob` (Win32 `FindFirstFileExW` ze ścieżkami rozszerzonymi `\\?\`) oraz `MetaCache`. |
| `playlist` | `src/playlist/` | Model wielu playlist, serializacja JSON, import/eksport M3U/M3U8 z ochroną ścieżek. |
| `settings` | `src/settings/` | Atomowy zapis i walidacja `settings.json`, pamięć sesji i ustawień UI/biblioteki. |
| `input` | `src/input/` | Abstrakcja wejścia klawiatury i gamepada SDL3 z pełnym remapowaniem. |
| `ui` | `src/ui/` | Interfejs Dear ImGui 1.93 (układ klasyczny i kompaktowy, oscyloskopy, wzorzec, panel folderów, przeglądarka plików, dialogi `F10`, i18n PL/EN). |
| `app` | `src/app/` | `AppController`, `IoWorker` (operacje dyskowe poza wątkiem UI), pętla SDL3/Direct3D 11 i `ChipJuke.exe`. |

---

## Testy i fuzzing

- **500+ testów jednostkowych i integracyjnych** (`doctest`, cel `vgmplay_tests`) obejmujących parsery, dekodery, oscyloskopy, układ UI, sesję, playlisty, skaner i bezpieczeństwo ścieżek.
- **11+ celów libFuzzer** (nagłówek VGM, strumień komend, GD3, gzip, dekoder, wzorzec, ustawienia, playlisty, M3U, cache, GME, PSF) z korpusami regresji — szczegóły w [`docs/testing/fuzzing.md`](https://github.com/C4rl0s79/ChipJuke/blob/main/docs/testing/fuzzing.md).

---

## Składniki zewnętrzne i licencje

ChipJuke jest wolnym oprogramowaniem na licencji **`GPL-2.0-only`** ([`LICENSE`](https://github.com/C4rl0s79/ChipJuke/blob/main/LICENSE)).

| Biblioteka | Wersja / źródło | Licencja | Rola |
|---|---|---|---|
| **libvgm** | submoduł `external/libvgm` | mieszana (zob. [`libvgm-audit.md`](https://github.com/C4rl0s79/ChipJuke/blob/main/docs/licensing/libvgm-audit.md)) | Emulacja układów dźwiękowych, VGM/VGZ/S98/DRO/GYM |
| **Game_Music_Emu (`libgme`)** | submoduł `0.6.6` | LGPL-2.1+ (+ `emu2413` MIT) | NSF, NSFE, SPC, GBS, HES, AY, KSS, SAP |
| **libsidplayfp** & **libresidfp** | submoduły `3.1.2` / `1.3.0` | GPL-2.0-or-later | Emulacja Commodore 64 i układów SID |
| **libupse** | submoduł `@ 0cc4884` | GPL-2.0 | Emulacja PlayStation 1 (R3000A + P.E.Op.S. SPU) dla PSF/MINIPSF |
| **libopenmpt** | vcpkg `0.8.7` | BSD-3-Clause | Moduły trackerowe (MOD, XM, S3M, IT, MPTM, MO3, …) |
| **mpg123 / libogg / libvorbis** | vcpkg `1.33.7` / `1.3.6` / `1.3.7` | LGPL-2.1 / BSD-3-Clause | Dekodowanie próbek MP3/OGG w plikach MO3 |
| **SDL3** | vcpkg `3.4.20` | zlib | Okno, zdarzenia, obsługa gamepada, dialogi systemowe |
| **Dear ImGui** | vcpkg `1.93.0` | MIT | Renderowanie UI (Direct3D 11 + SDL3) |
| **miniaudio** | vcpkg `0.11.26` | MIT-0 / Public Domain | Wyjście audio WASAPI |
| **zlib / nlohmann/json** | vcpkg `1.3.2` / `3.12.0` | zlib / MIT | Dekompresja gzip / konfiguracja i playlisty JSON |
| **BIZ UDGothic Regular** | osadzony zasób | SIL OFL 1.1 | Czcionka z pełnym wsparciem znaków PL i JP |

Pełne zestawienie i noty prawne: [`THIRD_PARTY_NOTICES.md`](https://github.com/C4rl0s79/ChipJuke/blob/main/THIRD_PARTY_NOTICES.md).

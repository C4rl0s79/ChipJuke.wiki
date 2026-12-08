<p align="center">
  <img src="https://raw.githubusercontent.com/C4rl0s79/ChipJuke/main/docs/images/banner.png" alt="ChipJuke — tracker-style chiptune & VGM jukebox for Windows" width="100%">
</p>

# ChipJuke Wiki (v1.2.0)

**Polski** | [English](#english)

**ChipJuke** to przenośny (jeden plik `.exe`), trackerowy odtwarzacz muzyki chiptune, konsolowej, komputerowej i modułów dla Windows (x64, `GPL-2.0-only`). Wyświetla **prawdziwe nuty odczytane z rejestrów układów dźwiękowych**, osobny **oscyloskop dla każdego kanału**, mierniki VU, mute/solo oraz pełną obsługę **pada (gamepada)** i **panelu folderów**.

### 🇵🇱 Dokumentacja (Polski)
- **[Obsługiwane formaty i układy](Obslugiwane-formaty-PL)** — VGM/VGZ, S98/DRO/GYM, C64 SID, PlayStation 1 PSF/MINIPSF, 8 formatów `libgme` (NSF/SPC/GBS/HES/AY/KSS/SAP) oraz ~40 formatów trackerowych (`libopenmpt`, w tym MO3)
- **[Sterowanie, skróty i CLI](Sterowanie-i-skroty-PL)** — gamepad (Xbox), klawiatura, mysz, opcje wiersza poleceń
- **[Układ kompaktowy i panel folderów](Uklad-kompaktowy-i-foldery-PL)** — 2-rzędowe oscyloskopy, folder główny biblioteki, 1-klik ładowanie i granie, `.m3u`/`.m3u8`/`.mo3`, osobne playlisty i deduplikacja
- **[Ustawienia (F10) i konfiguracja](Ustawienia-F10-PL)** — opis wszystkich opcji w `F10`, osobne czcionki dla paneli, tryb portable vs `%APPDATA%`, ścieżki sieciowe UNC
- **[Budowanie, architektura i licencje](Budowanie-i-architektura-PL)** — kompilacja ze źródeł (MSVC + vcpkg), moduły, testy/fuzzing, biblioteki zewnętrzne i `GPL-2.0-only`

---

<a id="english"></a>
## 🇬🇧 Documentation (English)

**ChipJuke** is a portable single-file tracker-style chiptune, console, computer music, and tracker module player for Windows x64 (`GPL-2.0-only`). It renders **real notes read from sound-chip registers**, a **per-channel oscilloscope** for every voice, ProTracker-style VU meters, mute/solo, full **gamepad support**, and a built-in **quick folder browser**.

- **[Supported Formats & Chips](Supported-Formats-EN)** — VGM/VGZ, S98/DRO/GYM, C64 SID, PlayStation 1 PSF/MINIPSF, 8 `libgme` formats (NSF/SPC/GBS/HES/AY/KSS/SAP), and ~40 tracker module formats (`libopenmpt`, incl. MO3)
- **[Controls, Shortcuts & CLI](Controls-and-Shortcuts-EN)** — gamepad (Xbox layout), keyboard, mouse, command-line options
- **[Compact Layout & Folder Browser](Compact-Layout-and-Folders-EN)** — 2-row scopes, library root folder, one-click load & play, `.m3u`/`.m3u8`/`.mo3`, separate playlists, deduplication
- **[Settings (F10) & Configuration](Settings-F10-EN)** — complete `F10` settings reference, per-panel font sizes, portable mode vs `%APPDATA%`, UNC network path policy
- **[Building, Architecture & Licensing](Building-and-Architecture-EN)** — building from source (MSVC + vcpkg), module overview, tests/fuzzing, third-party libraries, `GPL-2.0-only`

---

### Szybki start / Quick Start
1. Pobierz **`ChipJuke-1.2.0-win64.zip`** ze strony [Releases](https://github.com/C4rl0s79/ChipJuke/releases).
2. Rozpakuj w dowolnym miejscu (np. `D:\Tools\ChipJuke`) — brak instalatora i brak wymaganych DLL.
3. Uruchom `ChipJuke.exe`, upuść pliki lub foldery na okno albo ustaw **Folder główny biblioteki** w `F10` (w układzie kompaktowym).

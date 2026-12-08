# Ustawienia (F10) i konfiguracja (PL)

> [🇬🇧 English version](Settings-F10-EN) · [🏠 Strona główna](Home)

Okno ustawień otwierasz klawiszem **`F10`** (lub przyciskiem **Y** na padzie w odpowiednim kontekście). Wartości zmieniasz strzałkami **← / →**, kliknięciem myszy lub kółkiem myszy.

---

## Lista wszystkich opcji (`F10`)

| # | Opcja | Wartości / opis |
|---|---|---|
| 1 | **Urządzenie audio** | Domyślne systemowe lub konkretne wyjście WASAPI (`Enter` odświeża listę urządzeń). Gdy wybrane urządzenie zniknie, ChipJuke automatycznie przełącza się na domyślne. |
| 2 | **Liczba pętli** | `0` (nieskończoność `∞`) lub `1–99` (domyślnie `2`). |
| 3 | **Wyciszanie** | Czas wyciszenia (fade-out) na końcu pętli: `0.00 s – 30.00 s` co `0.25 s` (domyślnie `1.00 s`). |
| 4 | **Koniec bez pętli** | Zachowanie dla utworów bez zdefiniowanej pętli: `stop` (domyślnie) albo `wycisz`. |
| 5 | **Głośność** | `0% – 100%` co `5%` (domyślnie `80%`). |
| 6 | **Język** | `Polski` / `English` (skrót: `F2`). |
| 7 | **Tagi GD3** | `EN` / `JP (日本語)` (skrót: `F3`). |
| 8 | **Długość wiersza wzorca** | `1/120 s` … `1/10 s` (domyślnie `1/20 s`, skróty `+` / `-`). |
| 9 | **Ścieżki sieciowe (UNC)** | `zablokowane` (domyślnie) / `dozwolone`. Włączenie wymaga jawnego potwierdzenia (patrz sekcja bezpieczeństwa poniżej). |
| 10 | **Podpowiedzi przycisków** | `ukryte` (domyślnie) / `zawsze` — pasek podpowiedzi przycisków pada u dołu ekranu. |
| 11 | **Przypisania klawiszy i pada** | Otwiera pełny edytor mapowania klawiatury i kontrolera. |
| 12 | **Układ okna** | `Klasyczny` / `Kompaktowy (2 rzędy oscyl.)`. |
| 13 | **Czcionka: Odtwarzanie** | `Auto` lub `50% – 200%` co `5%` — niezależny rozmiar czcionki panelu Transport. |
| 14 | **Czcionka: Playlista** | `Auto` lub `50% – 200%` co `5%` — niezależny rozmiar czcionki playlisty i panelu folderów (w układzie kompaktowym wysokość górnego paska dostosowuje się automatycznie, aby zachować ≥ 8 widocznych linii). |
| 15 | **Czcionka: Wzorzec** | `Auto` lub `50% – 200%` co `5%` — niezależny rozmiar czcionki wzorca i nagłówków kanałów. |
| 16 | **Czcionka: Info** | `Auto` lub `50% – 200%` co `5%` — niezależny rozmiar czcionki panelu `INFO GD3`. |
| 17 | **Folder główny biblioteki** | Ścieżka startowa panelu folderów (do 512 znaków; pozostawienie pustego pola przywraca widok dysków i ostatnich folderów). |
| 18 | **Kliknięcie folderu** | `zastąp aktywną` / `osobne playlisty` — sposób ładowania folderów i grup `.m3u`/`.m3u8`/`.mo3`. |

> **Skalowanie DPI (100% / 125% / 150% / 200%):** Wszystkie rozmiary czcionek (w tym `Auto` i ręczne skale per panel) poprawnie skalują się z systemowym DPI każdego monitora.

---

## Gdzie zapisywane są ustawienia?

Pliki **`settings.json`**, **`playlists.json`** oraz **`library-cache.json`** są zapisywane:
1. **Obok `ChipJuke.exe`** (tryb portable), jeśli katalog programu ma uprawnienia do zapisu.
2. W przeciwnym razie (np. w `C:\Program Files`) — w **`%APPDATA%\ChipJuke`**.
3. Możesz też wymusić dowolny katalog parametrem `--settings-dir=<katalog>`.

Uszkodzony plik `settings.json` lub `playlists.json` **nie jest nadpisywany po cichu** — powstaje kopia `.bad`, a program informuje użytkownika komunikatem.

---

## Bezpieczeństwo ścieżek sieciowych (UNC)

Ścieżki sieciowe (`\\serwer\udział\...`) są **domyślnie wyłączone**, ponieważ samo otwarcie udziału SMB w systemie Windows może automatycznie wysłać poświadczenia NTLM użytkownika na zdalny serwer:
- Ścieżki UNC są odrzucane w playlistach, plikach M3U, sesji i podczas przeciągania plików, dopóki nie włączysz opcji w `F10` (lub `--allow-network-paths`).
- W przeglądarce plików i panelu folderów dyski sieciowe (`DRIVE_REMOTE`) oraz dowiązania symboliczne / junctions prowadzące do zasobów sieciowych są blokowane bez otwierania zdalnego udziału.
- Adresy URL (`http://`, `file://`, ...) oraz przestrzeń urządzeń Windows (`\\.\`, `\\?\`) są zawsze odrzucane.

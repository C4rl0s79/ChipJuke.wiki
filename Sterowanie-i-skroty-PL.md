# Sterowanie, skróty i wiersz poleceń (PL)

> [🇬🇧 English version](Controls-and-Shortcuts-EN) · [🏠 Strona główna](Home)

Wszystkie skróty klawiatury i przyciski pada można dowolnie zmienić w **Ustawienia (`F10`) → Przypisania klawiszy i pada**.

---

## 🎮 Gamepad (układ Xbox)

SDL automatycznie mapuje większość kontrolerów na układ Xbox. Pad działa wyłącznie, gdy okno ChipJuke jest aktywne.

| Przycisk | Akcja |
|---|---|
| **D-pad / lewy drążek** | Nawigacja (z automatycznym powtarzaniem) |
| **A / B** | Zatwierdź / Wróć |
| **X** | Solo (wzorzec) · usuń wpis (playlista) · dodaj bieżący folder (przeglądarka plików) |
| **Y** | Menu wpisu · zaznacz wpis (przeglądarka plików) |
| **Start** | Odtwarzaj / Pauza |
| **LB / RB** | Poprzedni / następny panel |
| **LT / RT** lub **L3 / R3** | Poprzedni / następny utwór |
| **Prawy drążek góra / dół** | Przewijanie stronami (Page Up / Page Down) |
| **Select (Back / View)** | Wysokość paska oscyloskopów (mały / duży / ukryty) |

---

## ⌨️ Klawiatura

| Klawisz | Akcja |
|---|---|
| **Spacja** | Odtwarzaj / Pauza |
| **Esc** | Stop · zamknij komunikat / okno · cofnij |
| **P / N** | Poprzedni / następny utwór |
| **Tab / Shift+Tab** | Następny / poprzedni panel (Odtwarzanie, Wzorzec, Playlista, Info) |
| **← / →** (panel Odtwarzanie) | Przewiń −5 s / +5 s |
| **`+` / `-`** | Krótszy / dłuższy wiersz wzorca (1/120 s … 1/10 s) |
| **M** lub **Enter**, **S** (Wzorzec) | Wycisz (Mute) / Solo dla wybranego kanału |
| **1…9, 0** / **Shift+1…0** | Mute / Solo kanałów 1–10 |
| **U / C / R** (Wzorzec) | Włącz wszystkie / wyczyść solo / zresetuj oba |
| **↑ / ↓**, **Enter**, **Del** (Playlista) | Wybierz, odtwórz, usuń wpis |
| **Ctrl+↑ / Ctrl+↓** (Playlista) | Przesuń wpis w górę / w dół |
| **← / →** (Playlista) | Przełącz aktywną playlistę |
| **Ctrl+O / Ctrl+Shift+O** | Dodaj pliki / dodaj folder |
| **Ctrl+I / Ctrl+E** | Importuj / eksportuj M3U |
| **F2 / F3** | Język interfejsu (PL/EN) / język tagów GD3 (EN/JP) |
| **F4** | Wysokość paska oscyloskopów (mały / duży / ukryty) |
| **F6 / F7** | Powtarzanie (Wył. / Wszystkie / Jeden) / Losowanie (Shuffle) |
| **F8 / F9 / Shift+Del** | Nowa playlista / zmień nazwę / usuń playlistę |
| **F10 / F12** | Ustawienia / nakładka diagnostyczna |

---

## 🖱️ Mysz

- **Kliknięcie paska postępu** — przewijanie do wybranego miejsca w utworze.
- **Przeciąganie paska głośności** — płynna regulacja głośności.
- **Kółko myszy** — płynne przewijanie playlisty i panelu folderów (z wygładzaniem podpikselowym).
- **Shift + kółko myszy** (Wzorzec) — poziome przewijanie kolumn kanałów.
- **Podwójne kliknięcie** wpisu na playliście — odtworzenie utworu.
- **Prawy przycisk myszy** na wpisie playlisty — menu kontekstowe (odtwórz, usuń, przesuń, pobierz z chmury).
- **Drag & Drop** — upuszczenie plików lub folderów na okno dodaje je do aktywnej playlisty.

---

## 💻 Wiersz poleceń (CLI)

```powershell
ChipJuke.exe [opcje] [plik.vgm | plik.psf | plik.spc | ... | folder ...]
```

Podane pliki/foldery są dodawane do aktywnej playlisty i odtwarzane. Bez argumentów przywracana jest ostatnia sesja (w pauzie).

| Opcja | Znaczenie |
|---|---|
| `--pl` | Uruchom z polskim interfejsem |
| `--settings-dir=<katalog>` | Przechowuj `settings.json`, `playlists.json` i `library-cache.json` w tym katalogu |
| `--allow-network-paths` | Zezwól na ścieżki sieciowe `\\serwer\udział\...` (domyślnie zablokowane) |
| `--no-autoplay` | Wczytaj bez automatycznego startu odtwarzania |
| `--null-audio` | Brak wyjścia dźwięku (do testów / CI) |
| `--diag` | Uruchom z widoczną nakładką diagnostyczną (`F12`) |
| `--row-ticks=N` | Długość wiersza wzorca w tickach 44 100 Hz (np. `735` = 1/60 s, `2205` = 1/20 s) |
| `--scopes-large` / `--scopes-hidden` | Początkowa wysokość paska oscyloskopów |

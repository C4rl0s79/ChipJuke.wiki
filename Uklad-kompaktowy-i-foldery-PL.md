# Układ kompaktowy i panel folderów (PL)

> [🇬🇧 English version](Compact-Layout-and-Folders-EN) · [🏠 Strona główna](Home)

Od wersji **1.2.0** ChipJuke oferuje dwa przełączalne układy okna w **`F10` → Układ okna**:
- **Klasyczny** — tradycyjny układ w stylu FastTracker 2 (panel boczny z playlistą i informacjami).
- **Kompaktowy (2 rzędy oscyl.)** — zoptymalizowany pod szerokie monitory, wielokanałowe systemy (np. 24-kanałowe PlayStation 1) oraz szybkie przeglądanie biblioteki folderów.

---

## Budowa układu kompaktowego

1. **Górny pasek** (rozszerzony tak, aby mieścić co najmniej **8 wierszy playlisty**):
   - **Lewa część — Odtwarzanie (Transport)**: duży tytuł aktualnego utworu (`1.35×`), powiększone przyciski `Poprz. / Graj / Pauza / Stop / Nast. / Otwórz`, powiększony pasek postępu (`8 px`) i głośność.
   - **Prawa część — Playlista i Foldery** w układzie 3-kolumnowym:
     - `[Sterowanie playlistą]` | `[Foldery — 1/3 szerokości]` | `[Lista utworów — 2/3 szerokości]`
2. **Środkowa część — Wzorzec (Pattern) na pełną szerokość okna**:
   - **2-rzędowy pasek oscyloskopów** (kanały 1, 3, 5… u góry, 2, 4, 6… na dole — dla 24 kanałów PS1 wszystkie mieszczą się jednocześnie!).
   - **Automatyczne rozszerzanie kolumn** — jeśli utwór ma mniej kanałów niż szerokość okna, kolumny automatycznie rozszerzają się, aby wypełnić 100% szerokości.
3. **Dolny pasek**:
   - **2-kolumnowy panel `INFO GD3`** (Tytuł, Gra, System, Autor, Format | Długość, Pętla, Układy, Autor VGM, Uwagi).
   - **Oscyloskop główny (Master)** + stereofoniczne mierniki VU (L/R).

---

## Panel folderów (szybka biblioteka)

Panel folderów w układzie kompaktowym pozwala przeglądać dysk i uruchamiać całe albumy jednym kliknięciem:

### Przyciski w nagłówku panelu folderów
- **`^`** — przejdź do folderu nadrzędnego.
- **`:`** — przejdź do widoku dysków i ostatnio używanych folderów.
- **`+`** — załaduj bieżący folder do playlisty (zgodnie z ustawieniem *Kliknięcie folderu*).
- **`...`** — ustaw **Folder główny biblioteki** (`quickFoldersRoot`, zapisywany w `settings.json`).

### Klikanie elementów w panelu folderów
- **Folder z plikami muzycznymi** (nawet jeśli zawiera też `.m3u`, `.mo3` lub podfoldery):
  - **Jedno kliknięcie** od razu ładuje utwory do playlisty (z pominięciem duplikatów) i **natychmiast zaczyna grać** — bez wchodzenia w głąb folderu!
  - Jeśli folder ma również podfoldery, po prawej stronie wiersza dostępny jest mini-przycisk **`>`**, którym można ręcznie wejść do środka.
- **Czysty folder-kontener** (zawiera tylko podfoldery, brak plików muzycznych bezpośrednio w środku, np. `D:\Muzyka\PS1\`):
  - Kliknięcie **wchodzi do folderu**, pokazując jego podfoldery.
  - Mini-przycisk **`+`** po prawej stronie ładuje całą jego zawartość.
- **Pliki `[M3U]` (`.m3u`, `.m3u8`) oraz `[MO3]` (`.mo3`)**:
  - Wyświetlane w panelu folderów jako osobne grupy utworów.
  - Kliknięcie tworzy lub wybiera **osobną playlistę** o nazwie pliku (bez duplikatów) i uruchamia odtwarzanie.

### Tryb kliknięcia folderu (`F10` → `Kliknięcie folderu`)
- **`zastąp aktywną`** *(domyślny)* — kliknięcie folderu zastępuje zawartość aktywnej playlisty jego utworami (bez duplikatów) i zaczyna odtwarzanie.
- **`osobne playlisty`** — kliknięcie folderu / `[+]` tworzy osobne playlisty dla podfolderów oraz plików `.m3u`, `.m3u8` i `.mo3` (jeśli playlista o tej nazwie już istnieje, jest aktualizowana bez duplikatów).

> **Wskazówka:** Ręczny import M3U (`M3U wej.` / `Ctrl+I`) zawsze dopisuje utwory do **aktywnej playlisty** z pominięciem duplikatów (nie tworzy niepotrzebnych nowych zakładek).

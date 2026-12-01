# JURKO AI — audyt 1 grudnia 2026

**STATUS: NIEUKOŃCZONE.**

Potwierdzono ponownie 11/11 folderów producentów w głównym katalogu Drive. Rejestr GitHub przed importem: 185 wierszy i 185 unikatowych URL; po imporcie 188/188. Make 9983437 przed importem inactive, po imporcie przywrócono inactive, 0 incomplete executions.

Na oficjalnych kartach [Onici](https://www.casalgrandepadana.com/product/onici), [Marmosmart](https://www.casalgrandepadana.com/product/marmosmart) i [Marte](https://www.casalgrandepadana.it/prodotto/marte) znaleziono aktualnie linkowane katalogi. Brak URL w rejestrze, brak dedykowanych folderów przed importem, wyszukiwanie Drive nie wykazało osobnych PDF tych kolekcji. Trzy utworzone foldery sprawdzono przed importem — puste.

| Kolekcja | Strony źródła | Bajty | PDF Drive | Make execution | Znaki odczytu Drive |
|---|---:|---:|---|---|---:|
| Onici 2025 | 44 | 2347278 | [PDF](https://drive.google.com/file/d/1gHTIC7vGE_j5SZD6mmZDr3y8HUMvjHX0/view) | b8c665d90d844a619b4392eecd41b3d1 | 60785 |
| Marmosmart 2025 | 44 | 4760596 | [PDF](https://drive.google.com/file/d/15D5aBfwepsHI7dZfW3v6g8R_Q073HPNr/view) | f1482ad09928497ca90dff1bd1a386ac | 59743 |
| Marte 2026 | 52 | 3216847 | [PDF](https://drive.google.com/file/d/1uWf4b6nq3RtTBtuZLQs0ZooKM_Yyk_bH/view) | ab2dd75eea5142c5b4380aff36db7ddd | 75633 |

Wszystkie trzy wykonania success. Każdy folder po imporcie zawiera dokładnie jeden PDF o oczekiwanej nazwie, rozmiarze i ID. Odczyt tekstu z Drive potwierdził tytuł właściwej kolekcji. Nie usuwano i nie nadpisywano istniejących plików. Próba renderowania okładek źródłowych zakończyła się błędem cache miss. Nie wykonano porównania SHA-256 ani pełnej weryfikacji wizualnej, liczba stron dotyczy źródła.

Rejestry: catalogues.csv commit 3d9ddef92985e5f4ebb9f80b6c16ce9a1a3e04d6; collection_folders.csv commit 3ba55940f7ca9e9042610f3bd5655304ce487d88. Przyrost 3; szacunek 35 PDF Casalgrande Padana i 263 wszystkich marek na podstawie poprzedniego audytu, nie jest to ponowny pełny spis. W rejestrze 33 URL Casalgrande Padana; CEDIR nie ma wpisów w catalogues.csv (nie oznacza to braku PDF na Drive). 

Nadal otwarte: kompletność oficjalnych bibliotek wszystkich 11 producentów, wcześniejsze duplikaty i przypisania Vogue, Century Outdoor, Cotto Petrus Spaccone/Rangers OUT/Galaxy OUT z pending_sources.csv, pełne porównanie hashy. Brak podstaw do uznania niedostępności za trwałe. Nie ogłaszać zakończenia.

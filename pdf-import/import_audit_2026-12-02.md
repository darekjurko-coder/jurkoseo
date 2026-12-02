# JURKO AI — audyt 2 grudnia 2026

**STATUS: NIEUKOŃCZONE.**

Ponownie przeliczono pliki MIME application/pdf w 11 folderach producentów i wszystkich ich bezpośrednich podfolderach; nie znaleziono głębszych podfolderów ani zwróconych tokenów dalszych stron. Liczby są stanem Drive po imporcie z 2 grudnia, nie liczbą unikatowych katalogów ani dowodem kompletności.

| Producent | PDF | Podfoldery | Puste podfoldery |
|---|---:|---:|---:|
| Atlas Concorde | 33 | 29 | 0 |
| Casalgrande Padana | 38 | 36 | 0 |
| CEDIR | 1 | 0 | 0 |
| Century | 19 | 17 | 0 |
| Ceramica Cielo | 13 | 11 | 0 |
| Ceramica Vogue | 13 | 12 | 0 |
| Cercom | 23 | 19 | 0 |
| Cerdomus | 38 | 34 | 0 |
| CIPA Gres | 4 | 0 | 0 |
| CIR | 25 | 23 | 0 |
| Cotto Petrus | 61 | 59 | 3 |
| **Razem** | **268** | **240** | **3** |

Trzy nowe PDF-y pochodzą z sekcji Catalogo oficjalnych kart producenta: [Cemento](https://www.casalgrandepadana.it/prodotto/cemento), [Metropolis](https://www.casalgrandepadana.it/prodotto/metropolis), [Opus](https://www.casalgrandepadana.it/prodotto/opus). Źródła otworzono jako PDF i sprawdzono wizualnie okładki. Brak URL w dotychczasowym rejestrze, brak dedykowanych folderów i osobnych plików o oczekiwanych nazwach w wyszukiwaniu. Nowe foldery były puste przed importem.

| Kolekcja | Strony źródłowe | Bajty | PDF Drive | Make execution | Znaki odczytu Drive |
|---|---:|---:|---|---|---:|
| Cemento 2025 | 9 | 2222833 | [PDF](https://drive.google.com/file/d/1QlAC66QAJQhdja3ruR-q8s4q4KXmhMwq/view) | 0784f71fe0af4b128acd3118ddf59e90 | 8705 |
| Metropolis 2025 | 56 | 3153779 | [PDF](https://drive.google.com/file/d/1ocdTXZHv6mTnIBdcvp7seBATJcJuXm3O/view) | 88bca97ef2df47ad8e3e026e35b72502 | 53178 |
| Opus 2025 | 32 | 3078958 | [PDF](https://drive.google.com/file/d/15vK752ASQyxYdhzSFx6qt8vGrlVFDlKs/view) | b392de5d14f04763b7cb326876322037 | 41214 |

Make 9983437: trzy success, przywrócono inactive, 0 incomplete executions. Każdy folder zawiera jeden PDF o oczekiwanym ID, nazwie, rozmiarze i MIME; odczyt treści potwierdził tytuł kolekcji. Liczby stron i wizualna kontrola okładek dotyczą źródła, nie renderowania plików na Drive. Zapytanie o md5Checksum/sha256Checksum nie zwróciło sum w odpowiedzi konektora, więc zgodność bitowa ze źródłem niepotwierdzona. Nie usuwano ani nie nadpisywano żadnych plików.

Rejestr katalogów: 191 wpisów, 191 unikatowych URL; commit 77cab0e005fe172c5788e205e0121c07539e2df6. Rejestr folderów: 215 wpisów; commit 6d415c61ce096573719086b264dd5b3e620c0b5f.

## Otwarte rozbieżności

- Vogue: CERAMICA_VOGUE_SYSTEM_CATALOGO.pdf w katalogu głównym i System, oba 14247829 bajtów, ID 1hRNPYqcbFiDNRoT3FoKbq8Joq8foU5yr i 1pCpqEKmEGuxR0xJyvT0ii7CHqLp4bS5j.
- Cercom: CERCOM_BOOK_ADOBE.pdf w katalogu głównym i ADOBE, oba 14646949 bajtów, ID 1Njr0mOfj067n7jTq16yASPnzKyG0ME6L i 1cWELyFNTIMHgUB57EuUBI7C1VLT9iwKc.
- Obie pary są prawdopodobnymi wcześniejszymi duplikatami; identyczna nazwa i rozmiar nie są dowodem identyczności bitowej. Nie usuwano ich. Pozostałe pliki mogą mieć duplikaty pod różnymi nazwami.
- Cotto Petrus: rzeczywiście puste foldery Spaccone, Rangers OUT, Galaxy OUT; źródła nadal pending w pending_sources.csv, brak dowodu trwałej niedostępności.
- CEDIR: jeden istniejący plik CEDIR_GENERAL_ARCHIVAL_CATALOGUE.pdf (13831328 bajtów); brak udokumentowanego oficjalnego URL w rejestrze.
- Pozostałe kolekcje Casalgrande Padana do sprawdzenia obejmują m.in. R-Evolution, Beton, Spazio, Limpha, Macro, Le Ville. Nadal wymagana kontrola aktualnych oficjalnych bibliotek wszystkich 11 marek i pełna weryfikacja treści oraz duplikatów.

Nie ogłaszać zakończenia.

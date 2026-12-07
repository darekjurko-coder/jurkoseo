# JURKO AI — audyt 7 grudnia 2026

**STATUS: NIEUKOŃCZONE.**

Ponownie przeliczono PDF wg unikatowego Drive ID w folderach głównych i bezpośrednich podfolderach wszystkich 11 producentów. W wynikach brak głębszych podfolderów oraz tokenów kolejnych stron.

| Producent | PDF | Podfoldery |
|---|---:|---:|
| Atlas Concorde | 33 | 29 |
| Casalgrande Padana | 60 | 57 |
| CEDIR | 1 | 0 |
| Century | 19 | 17 |
| Ceramica Cielo | 13 | 11 |
| Ceramica Vogue | 13 | 12 |
| Cercom | 23 | 19 |
| Cerdomus | 38 | 34 |
| CIPA Gres | 4 | 0 |
| CIR | 25 | 23 |
| Cotto Petrus | 61 | 59 |
| **Razem** | **290** | **261** |

Przyrost +5 PDF. Oficjalne źródła: https://www.casalgrandepadana.it/prodotto/metalwood, https://www.casalgrandepadana.it/prodotto/newood, https://www.casalgrandepadana.it/prodotto/tavolato, https://www.casalgrandepadana.it/prodotto/ulivo, https://www.casalgrandepadana.it/prodotto/steeltech. Sprawdzono okładki i liczbę stron źródłowych. Brak URL/nazw kolekcji w rejestrze i nazw plików w wyszukiwaniu Drive. Utworzono pięć folderów, zweryfikowano ich pustą zawartość przed importem. Użyto aktywnego scenariusza Make 9983437 bez zmiany konfiguracji; pięć wykonań success, 0 incomplete.

| Kolekcja | Strony źródłowe | Bajty | Drive ID | Make execution | Znaki odczytu |
|---|---:|---:|---|---|---:|
| Metalwood | 9 | 2110850 | 1tepct8Z9Nw_2s80VPF7f1Tmyga-d6vjz | 46f9a93e5d694de78945e83c5ceb8a7b | 6842 |
| Newood | 36 | 2595038 | 1XaxzXqWKCQu55ptYt3pxW6ZgJD_l9T5R | 355e0040b5c5471392daf463be6bd012 | 49733 |
| Tavolato | 44 | 5542231 | 1ZT8sbsEfZFh_P1-FYu0DAifj0fb1qYW0 | eedaef848f6246c38b10a47d000ef277 | 56053 |
| Ulivo | 32 | 1443262 | 1MNkUoCVe1y46DWwH6I6COu4frqZ8YlXW | 1c7c9f2e6e964102b5b41e1c04e2cd04 | 31722 |
| Steeltech | 32 | 1199147 | 1k4ewqb-SJkNR8H8LL8ffcy7fBgcWEpTm | 3793b6890bc548198ff6b386f791f51e | 39239 |

Łącznie 153 strony źródłowe. Nazwy, MIME, rozmiary zgodne z Make, parent ID, obecność jednego pliku w każdym nowym folderze i czytelność tekstu potwierdzone. SHA-256 Drive:

- Metalwood: 9f2d71f2f559e9815a7320e1696a549ef59d976320991b17246060a09f1bee98
- Newood: 4690ed2cf067ff7bf411ca72294d4b73c56b35606264e76ead395943f7f6c83a
- Tavolato: ddb9a9928c58f5210aac476b4be9d70ea20d313ba4081ef846a477ef4cc7f74c
- Ulivo: ac1cb5d1ba020cf1d44f765a84429a9a8068c9f8386e18e64d6fdde4a3f9562d
- Steeltech: 415672fdc535bcbd05c351c54027c832163483640200170c1c02b872197cc8ab

Sumy nowych pięciu plików różne od siebie. Bezpośrednie pobranie oryginału Metalwood w środowisku roboczym nadal blokuje DNS, nie wykonano porównania bajtowego z oryginałami. Okładki sprawdzono w źródłach, nie w renderach kopii Drive. Nie przeprowadzono globalnej deduplikacji, nie usuwano ani nie nadpisywano PDF; pozostawiono wcześniej potwierdzone duplikaty Vogue System i Cercom Adobe. Maksymalnie 288 unikatowych PDF.

GitHub: catalogues.csv 213 wpisów (commit cf826a02b91b6f5ef72aa60113ae1b45fd49fdd4); collection_folders.csv 236 wpisów (commit c44e750e4433f824e58959b9f17539770344dfdf).

## Kolejny zakres
Oficjalna lista https://www.casalgrandepadana.it/prodotti nadal podaje 69 kolekcji. Porównać wszystkie kategorie, uwzględnić katalogi wspólne i weryfikować brakujące kolekcje, następnie pozostałe marki. Nadal 3 puste foldery Cotto Petrus (Spaccone, Rangers OUT, Galaxy OUT), nie rozstrzygnięto osobnych katalogów ani pełnej dostępności CEDIR. Nie potwierdzono trwałej niedostępności żadnego brakującego dokumentu. Nie ogłaszać zakończenia.

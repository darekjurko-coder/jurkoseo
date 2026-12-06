# JURKO AI — audyt 6 grudnia 2026

**STATUS: NIEUKOŃCZONE.**

Ponownie przeliczono PDF wg unikatowego Drive ID w folderach głównych i bezpośrednich podfolderach wszystkich 11 producentów. Nie wykryto głębszych podfolderów w tych wynikach; żadna odpowiedź wyszukiwania nie zawierała tokenu kolejnej strony.

| Producent | PDF | Podfoldery |
|---|---:|---:|
| Atlas Concorde | 33 | 29 |
| Casalgrande Padana | 55 | 52 |
| CEDIR | 1 | 0 |
| Century | 19 | 17 |
| Ceramica Cielo | 13 | 11 |
| Ceramica Vogue | 13 | 12 |
| Cercom | 23 | 19 |
| Cerdomus | 38 | 34 |
| CIPA Gres | 4 | 0 |
| CIR | 25 | 23 |
| Cotto Petrus | 61 | 59 |
| **Razem** | **285** | **256** |

Przyrost +3 PDF względem 5 grudnia. Oficjalne źródła: https://www.casalgrandepadana.it/prodotto/granito-2 , https://www.casalgrandepadana.it/prodotto/granito-3 , https://www.casalgrandepadana.it/prodotto/tactile . Sprawdzono okładki i liczbę stron źródłowych. Brak URL w rejestrze i nazw w wyszukiwaniu Drive. Dwa nowe foldery były puste przed importem; LVE Tactile przypisano do istniejącego folderu Tactile jako odrębny katalog. Użyto aktywnego scenariusza Make 9983437, bez zmian konfiguracji; wszystkie trzy wykonania success.

| Kolekcja | Strony źródłowe | Bajty | Drive ID | Make execution | Znaki odczytu |
|---|---:|---:|---|---|---:|
| Granito 2 | 7 | 2447302 | 1qvD9J6LGX8Re3758txfGSys0nGxa2yzB | ae70f803922d461890f0cced3b3a62e5 | 5857 |
| Granito 3 | 7 | 1795302 | 1bjaTwo6Y2UC8a5ACOhpnJk7wq9TlMVDQ | 95c2b3400680414d81aaf49aeea684fb | 5782 |
| LVE Tactile | 44 | 2329862 | 1dW43ZMowriyMd68pVRr-78AFKopDMSDy | 862081a5622441f08e5b09a529b366f1 | 90580 |

Potwierdzono nazwy, MIME, zgodność rozmiarów z Make, parent ID, obecność plików w odpowiednich folderach i odczyt tekstu z prawidłowymi tytułami. SHA-256 Drive:

- Granito 2: e0f287d67d444ce609043f62168f79565421dc327db07bcb6d865f7d21295cc6
- Granito 3: 7a6e09a04decc927db38030b009a58a408580b3a871e0bed9881d804c7081f09
- LVE Tactile: aad95baf55658b1021b558d03991455619acffd83c09ded013140afc4e41cfd0

Nowe sumy są różne od siebie i od poprzedniego Tactile (cb5ba8443904873e132462bec9df68237f6da046e68f6c57210179d959d87963). Nie wykonano porównania bajtowego z oryginałami ani pełnej deduplikacji. Nie usuwano ani nie nadpisywano PDF; pozostawiono wcześniej potwierdzone duplikaty Vogue System i Cercom Adobe. Maksymalnie 283 unikatowe PDF, możliwe dalsze duplikaty. Okładki sprawdzono w źródłach, nie w renderach kopii Drive.

GitHub: catalogues.csv 208 wpisów (commit ef7212ae1423d22a7885f5c0719cbe3dab6b9e22), collection_folders.csv 231 wpisów (commit 6bd5e15ce133671249851e575577fa02757dcf69).

## Kolejny zakres
Oficjalna lista produktów nadal podaje 69 kolekcji. Porównanie folderów z https://www.casalgrandepadana.it/prodotti/effetto/legno wykazuje brak Metalwood, Newood, Tavolato, Ulivo; https://www.casalgrandepadana.it/prodotti/effetto/metallo wykazuje brak Steeltech. Sprawdzić te kolekcje, pozostałe kategorie, katalogi wspólne i kompletność pozostałych marek. Nie rozstrzygnięto osobnych katalogów Cotto Petrus ani pełnej dostępności CEDIR. Nie potwierdzono trwałej niedostępności żadnego brakującego dokumentu. Nie ogłaszać zakończenia.

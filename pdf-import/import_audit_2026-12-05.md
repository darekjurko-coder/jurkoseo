# JURKO AI — audyt 5 grudnia 2026

**STATUS: NIEUKOŃCZONE.**

Ponownie przeliczono PDF wg unikatowego Drive ID w folderach głównych i bezpośrednich podfolderach wszystkich 11 producentów. Listowanie i wyszukiwanie nie sygnalizowały dalszych stron ani obcięcia wyników. Nie jest to osobny audyt głębszych poziomów.

| Producent | PDF | Podfoldery |
|---|---:|---:|
| Atlas Concorde | 33 | 29 |
| Casalgrande Padana | 52 | 50 |
| CEDIR | 1 | 0 |
| Century | 19 | 17 |
| Ceramica Cielo | 13 | 11 |
| Ceramica Vogue | 13 | 12 |
| Cercom | 23 | 19 |
| Cerdomus | 38 | 34 |
| CIPA Gres | 4 | 0 |
| CIR | 25 | 23 |
| Cotto Petrus | 61 | 59 |
| **Razem** | **282** | **254** |

Przyrost +4 względem 4 grudnia. Oficjalna sekcja techniczna https://www.casalgrandepadana.it/prodotti/effetto/tecnico wymienia 7 kolekcji. Trzy już zapisane (Stonetech, Terrazzotech, Timeless) i cztery nowo zaimportowane. Źródła: https://www.casalgrandepadana.it/prodotto/tactile , https://www.casalgrandepadana.it/prodotto/granito-1 , https://www.casalgrandepadana.it/prodotto/granito-evo , https://www.casalgrandepadana.it/prodotto/technic . Sprawdzono okładki PDF u źródła, zgodność tytułów, liczbę stron źródłowych, brak URL w rejestrze, brak folderu i dokładnej nazwy pliku przed importem. Utworzono foldery i sprawdzono ich pusty stan. Użyto aktywnego scenariusza Make 9983437, bez zmian konfiguracji.

| Kolekcja | Strony źródłowe | Bajty | Drive ID | Make execution | Znaki odczytu |
|---|---:|---:|---|---|---:|
| Tactile | 9 | 2305375 | 194YOh1SszuQ0HAku7eXdKbl1LCKiSIpi | c3cc6032b4294b5b9942aa4f194b3ff3 | 9174 |
| Granito 1 | 9 | 3243357 | 1hyXs3WWvSDQb0G2nUc68TN5gNDEFKox- | c61ee367bd3f439884caf656ffa7aa03 | 7937 |
| Granito Evo | 9 | 1900086 | 1Grni-lbe8dwLYe4rCtFrMwU1dI7ebgcE | 8925b036522c422cbabae59b99c7deeb | 7207 |
| Technic | 11 | 2460802 | 1G-uNAj1BPqg4fE94_8ZHjP20HdKe1k9R | e719c746f8e44e5e99371a34a2d2cd8d | 10804 |

Wszystkie cztery wykonania Make zwróciły success. W każdym nowym folderze potwierdzono dokładnie jeden PDF, prawidłowy parent ID, MIME, zgodność rozmiaru z Make i czytelność tekstu rozpoczynającego się od tytułu właściwej kolekcji. Sumy SHA-256 zwrócone przez Drive:

- Tactile: cb5ba8443904873e132462bec9df68237f6da046e68f6c57210179d959d87963
- Granito 1: ecd8043fdde877816efe327413079317617a4f5e6de5015c472fd28d40f0921a
- Granito Evo: b25aac7a56863dd4994ee5c1c7d974cc742f969134d1f99122cf6cc2514df348
- Technic: 40c40eb50639321b2c2c23483ccd95835a654b6176d793650760ad9e707031ac

Sumy różne od siebie. Nie porównano z bajtami źródłowymi ani z pełną biblioteką. Okładki sprawdzono na źródłowych PDF, nie na renderach kopii Drive. Nie nadpisano ani nie usunięto żadnego PDF. Znane wcześniejsze dwa duplikaty Vogue System i Cercom Adobe pozostawiono; maksymalnie 280 unikatowych PDF, możliwe dalsze duplikaty.

GitHub: catalogues.csv 205 wpisów (commit f7f137ff09eb33a3889f5dc210c9715201bc57bc), collection_folders.csv 229 wpisów (commit 29f55631d7981ea63d540baf45dc5ec32e634570).

## Kolejny zakres
Sprawdzić Granito 2 i Granito 3 (linki na oficjalnej karcie Granito 1), ewentualny dodatkowy katalog LVE Tactile, pozostałe kategorie i katalogi wspólne. Oficjalna lista nadal wskazuje 69 kolekcji. Stan Cotto Petrus i CEDIR z audytu 4 grudnia nie został dzisiaj ponownie rozstrzygnięty. Brak dowodu trwałej niedostępności. Konieczna kontrola kompletności wszystkich marek, pełna kontrola sum i przypisań. Nie ogłaszać zakończenia.

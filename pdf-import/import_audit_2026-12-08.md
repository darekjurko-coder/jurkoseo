# JURKO AI — audyt 8 grudnia 2026

**STATUS: NIEUKOŃCZONE.**

Ponownie przeliczono PDF wg unikatowego Drive ID w folderach głównych i bezpośrednich podfolderach wszystkich 11 producentów. Brak głębszych podfolderów i tokenów dalszych stron w zakończonych zapytaniach.

| Producent | PDF | Podfoldery |
|---|---:|---:|
| Atlas Concorde | 33 | 29 |
| Casalgrande Padana | 65 | 62 |
| CEDIR | 1 | 0 |
| Century | 19 | 17 |
| Ceramica Cielo | 13 | 11 |
| Ceramica Vogue | 13 | 12 |
| Cercom | 23 | 19 |
| Cerdomus | 38 | 34 |
| CIPA Gres | 4 | 0 |
| CIR | 25 | 23 |
| Cotto Petrus | 61 | 59 |
| **Razem** | **295** | **266** |

Dodano pięć PDF Casalgrande Padana po sprawdzeniu 60 poprzednich nazw PDF, 57 folderów, rejestru URL i pustej zawartości nowych folderów. Źródła: oficjalna kategoria https://www.casalgrandepadana.it/prodotti/effetto/pietra oraz strony /prodotto/the-city-collection, /prodotto/brickworks, /prodotto/kerblock, /prodotto/lavagna, /prodotto/meteor. Bezpośrednie URL zapisane w catalogues.csv. Okładki źródłowe obejrzano; łącznie 92 strony. Katalog Muretto zapisano pod Brickworks Muretto (oficjalny link z łączonej strony Brickworks Muretto - Petra; nie stanowi dowodu, że obejmuje pełną ofertę Petra Brick). Nie nadpisano i nie usuwano istniejących plików.

| Kolekcja | Strony źródłowe | Bajty | Drive ID | Make execution | Znaki odczytu |
|---|---:|---:|---|---|---:|
| The City Collection | 44 | 3625374 | 1dK4pnwryU8VX_vuFIyWMdyyJo6zF_Vq_ | e72f087aa7b3492da33bc0e8d120c8c2 | 44535 |
| Brickworks Muretto | 7 | 1408037 | 1NttHcJeTRbX5GXXwI3Sz1NgAa8jMki9L | e532db6fe9d547b5b71a1080ec4375d8 | 5484 |
| Kerblock | 7 | 1923542 | 14nExqzDyOg-N9GwcouE2iB4rMGlAOmtx | 6f4e0e5f5cc7472aa97d533a9f06b304 | 5849 |
| Lavagna | 6 | 1360156 | 1TkG3hEQi79hOOUVHoyQqvQlGoHMXID6G | e994848d05534368be6ab139a7f98aa8 | 6231 |
| Meteor | 28 | 2372792 | 1SYdlMhp5hJXzE3ihFytMiBB-cSkHD4E5 | fc24cdf2bbd54038866c647bbf9886dc | 44277 |

SHA-256 zwrócone przez Drive:
- The City Collection: 65428b94d704af56fcecb828bb6b9f5ec641f220c0cbc4ecade50928550a8a02
- Brickworks Muretto: 9ef112b32d5d181143bf48e0645e00bb70fd84d3ce7e476d1659dac123bd1a63
- Kerblock: 02ba7487ecd52052938bac6adf71ca921e3c5979628250729df326c8fbd66bda
- Lavagna: a6855d6d7fca83514f3efe30fbf22482549470a67daed3c17a0f991df5cc91b9
- Meteor: ae393e94bf48753ff29c5efee30f936e5727f84e0a462292f3dd3671a2184ab3

Wszystkie pięć wykonań Make 9983437 success, 0 incomplete; nazwy, parent IDs, MIME, wielkości zgodne z Make, odczyt tekstu i tytuły potwierdzone. Sumy nowych plików różne od siebie; bez porównania bajtowego z oryginałami i globalnej deduplikacji. Pozostawiono dwa wcześniejsze duplikaty Vogue System i Cercom Adobe. Nie sprawdzono renderów kopii Drive. Maksymalnie 293 unikatowe PDF przy założeniu wcześniejszych dwóch duplikatów, rzeczywista liczba może być niższa.

GitHub: catalogues.csv 218 wpisów (commit 1689cc79292590ccb34cd518c380bebe8fc6c162), collection_folders.csv 241 wpisów (commit 06184c8c6f3a9a78634a45db1a85261ca23c3017).

## Dalszy zakres
Oficjalny wykaz 69 kolekcji https://www.casalgrandepadana.it/prodotti. Kategoria pietra 22 kolekcje, pierwsza strona zawiera 18. Do weryfikacji m.in. Ardesia, Basaltina, Chalon, Pietre Etrusche, Titano (wymieniane w katalogu ecopietra), pozostałe kategorie, osobne katalogi Petra Brick oraz wszystkie inne marki. Potwierdzono ponownie trzy puste foldery Cotto Petrus: Spaccone, Rangers OUT, Galaxy OUT. Nie udokumentowano trwałej niedostępności żadnego brakującego katalogu. Nie ogłaszać zakończenia.

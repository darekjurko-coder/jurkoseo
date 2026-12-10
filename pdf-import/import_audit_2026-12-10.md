# JURKO AI — audyt 10 grudnia 2026

**STATUS: NIEUKOŃCZONE.**

Ponownie przeliczono PDF wg unikatowego ID w folderach głównych i bezpośrednich podfolderach 11 producentów. Zapytania w partiach nie zwróciły tokenów kontynuacji ani głębszych podfolderów.

| Producent | PDF | Podfoldery |
|---|---:|---:|
| Atlas Concorde | 33 | 29 |
| Casalgrande Padana | 74 | 71 |
| CEDIR | 1 | 0 |
| Century | 19 | 17 |
| Ceramica Cielo | 13 | 11 |
| Ceramica Vogue | 13 | 12 |
| Cercom | 23 | 19 |
| Cerdomus | 38 | 34 |
| CIPA Gres | 4 | 0 |
| CIR | 25 | 23 |
| Cotto Petrus | 61 | 59 |
| **Razem** | **304** | **275** |

Źródło: https://www.casalgrandepadana.it/furniture — cztery brakujące katalogi dekorów i wyposażenia z oficjalnej sekcji download. Elements jest już w rejestrze. Wyszukiwanie nazw w Drive i rejestrze URL nie wykazało tych czterech katalogów; folder Imagina już istniał i był pusty, utworzono trzy pozostałe. Sprawdzono puste foldery bezpośrednio przed importem. Nie nadpisano ani nie usunięto PDF. Wybrano uwzględnienie również katalogów wyposażenia ceramicznego jako części oficjalnej biblioteki producenta.

| Kolekcja | Strony źródłowe | Bajty | Drive ID | Make execution | Znaki odczytu |
|---|---:|---:|---|---|---:|
| Imagina | 64 | 3317922 | 1vVpuj1D4MTAa1eAC9bqt6sB7mJk0JNOz | 0acb6bccd2994ec8a4614aae836bc827 | 42261 |
| Aquatio | 56 | 7392508 | 119Y0HZ7hdM-Hf2wcB4cNUYiBBH9eqt2N | 5eb7c578e80b44ff80c1c720807018ca | 49441 |
| Convivialis | 84 | 2266138 | 1OxrT0mFzTPgt0IX2eMjJSMoVjqtI6D3r | 90ed4d1e05cb4317ae63ec4785d80c7e | 39660 |
| Ghost | 32 | 3333259 | 1f4oDmL9wPPaoiwvuJPhoCpB9xf492W_R | 946a9a4ba33b4392a814c907198dcb24 | 27434 |

Łącznie 236 stron źródłowych. Wszystkie cztery wykonania scenariusza Make 9983437 zakończone statusem success. Okładki źródłowe sprawdzono wizualnie. Metadane Drive potwierdziły MIME, nazwy, rozmiary zgodne z Make, foldery nadrzędne oraz SHA-256; odczytano tekst i potwierdzono tytuły wszystkich czterech kopii.

SHA-256:
- Imagina: 1c267e6e86aef51f6500f0f542967ffeec8f2bdc98b53f07c2923c638849a1ff
- Aquatio: 0184da110797ac4bb164c4b0a6e222058e246a032226a0d6ab20d0787ae17e05
- Convivialis: 5c766c29a7b1e4a3fbd36b06aa4e90cc428854e0348b4595eb2f31323905c0ad
- Ghost: 7db740390bc1b750eded0e850853cba772e25fc6ec9ed887a45e8dd402c87dcd

Sumy nowych plików różne od siebie; nie wykonano globalnego porównania sum ani porównania bajtowego z oryginałami. Nie renderowano kopii zapisanych na Drive. Zachowano wcześniejsze duplikaty Vogue System i Cercom Adobe.

GitHub: catalogues.csv 227 wpisów (commit fcf71022d4f9e5fdfe6069a571b4abe4008788ae); collection_folders.csv 250 wpisów (commit 25aa0983657385a16408624e80b34e964e1f5c84).

Dalszy zakres: oficjalny wykaz https://www.casalgrandepadana.it/prodotti nadal podaje 69 kolekcji płytek, niezależnie od kategorii wyposażenia. 74 PDF nie dowodzi kompletności. Trzy puste foldery Cotto Petrus nadal istnieją: Spaccone, Rangers OUT, Galaxy OUT. Nie potwierdzono trwałej niedostępności osobnych PDF. Potrzebne porównanie oficjalnych list wszystkich producentów i weryfikacja całej biblioteki. Nie ogłaszać zakończenia.

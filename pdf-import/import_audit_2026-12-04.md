# JURKO AI — audyt 4 grudnia 2026

**STATUS: NIEUKOŃCZONE.**

Ponownie przeliczono PDF w głównych folderach i ich bezpośrednich podfolderach dla wszystkich 11 producentów. Wyniki listowania i wyszukiwania nie wskazywały dalszych stron; liczenie wg unikalnego Drive ID (nie wg sumy pliku). Nie prowadzono dzisiaj odrębnego rekurencyjnego sprawdzenia głębszych poziomów.

| Producent | PDF | Podfoldery |
|---|---:|---:|
| Atlas Concorde | 33 | 29 |
| Casalgrande Padana | 48 | 46 |
| CEDIR | 1 | 0 |
| Century | 19 | 17 |
| Ceramica Cielo | 13 | 11 |
| Ceramica Vogue | 13 | 12 |
| Cercom | 23 | 19 |
| Cerdomus | 38 | 34 |
| CIPA Gres | 4 | 0 |
| CIR | 25 | 23 |
| Cotto Petrus | 61 | 59 |
| **Razem** | **278** | **250** |

Przyrost +4 względem 3 grudnia. Nowe katalogi pochodzą z sekcji Catalogo na oficjalnych kartach producenta: https://www.casalgrandepadana.it/prodotto/nuances, https://www.casalgrandepadana.it/prodotto/unicolore, https://www.casalgrandepadana.it/prodotto/architecture, https://www.casalgrandepadana.it/prodotto/caleidoscopio. Każdy ma 9 stron, okładki sprawdzono wizualnie u źródła. Przed importem sprawdzono rejestr URL, folder główny producenta i wyniki wyszukiwania Drive. Utworzono cztery nowe podfoldery i potwierdzono ich pusty stan; zaimportowano po jednym pliku przez aktywny scenariusz Make 9983437. Nie zmieniano scenariusza.

| Kolekcja | Bajty | Drive ID | Make execution | Znaki odczytu |
|---|---:|---|---|---:|
| Brickworks Nuances | 2100832 | 19PyRfIXY8-seNDPYfNR0Xnf-67qIoJlZ | 03ffe3fa43704ba2ba16bfba22a8da24 | 5965 |
| Unicolore | 2057976 | 12pb82rU3W8YWeyKHtIS2rgOd1FRwdx5o | cf6fc94601004c95add392807aa21c32 | 9036 |
| Architecture | 2003936 | 1KzSaU59UTkZm2ebvWVqzwzNVPJ9If8jj | 248fd0a463cb4e4fb29561daef8646a4 | 7192 |
| Caleidoscopio | 2537092 | 1rj2hrGjxXC0oOAd8DF_r_0TyCJ6ZqnRr | 111545cc2d384153a7cd942f1de8068f | 7533 |

W każdym folderze potwierdzono dokładnie jeden PDF, zgodność nazwy, rozmiaru z Make, MIME, przypisania i czytelność tekstu rozpoczynającego się od tytułu właściwej kolekcji. Sumy SHA-256 zwrócone przez Drive:

- Brickworks Nuances: 4b9119868bb8fadc081ff32ac51795853494b87216e6ebeff897f6511d62b25e
- Unicolore: a47c3a0fd6a1c97f142a90621a50f363c68f669f29aaeb28fca61e1768b8e1a4
- Architecture: 9cbfa0924b343a4f60b51fc4e456ca8babaea8ee927621b71f67d76b951c1648
- Caleidoscopio: 5a58f51621cd7d14f695130e00fbfbb0e1dcf1a5dc3285348e491e51ed5a7db0

Cztery sumy różne od siebie. Nie porównano ich z bajtami źródłowymi ani z pełną biblioteką; okładki sprawdzono na źródłowych PDF, nie na renderach kopii Drive. Nie nadpisano ani nie usunięto żadnego PDF. Znane wcześniejsze dwa duplikaty SHA-256 (Vogue System, Cercom Adobe) pozostawiono; maksymalnie 276 unikatowych PDF, możliwe dalsze duplikaty.

Rejestry: catalogues.csv zwiększono z 197 do 201 wpisów (commit 433939038bdf170d15b14535185cde3caf0acfb4), collection_folders.csv z 221 do 225 (commit 13d7db6b6784703d2d6293326b5290b1704b8e46).

## Cotto Petrus: pokrycie treści bez duplikowania

Ponownie potwierdzono trzy puste foldery: Spaccone, Rangers OUT, Galaxy OUT. Odczyt istniejącego PDF na Drive [General 2025](https://drive.google.com/file/d/1GJecmgMNRIWms661YFudQdOk3Go3t4B4/view) wykazał osobne sekcje Rangers OUT (strony drukowane 126–127) i Spaccone (138–139). Odczyt istniejącego [Galaxy 2026](https://drive.google.com/file/d/1JMBiM-i03NmlIlOIXQa5PYZ_-qTqEpUq/view) wykazał produkt Galaxy Pearly Out 60x60 R11. Nie dowodzi to pełnego pokrycia całej kolekcji Galaxy OUT. Nie kopiowano tych plików do pustych folderów. Katalog Rangers 2025 w folderze Rangers nie zawierał w odczytanym tekście dopasowania Rangers OUT.

Oficjalne strony https://www.cottopetrus.it/rangers-out/sa8ed53d4 i https://www.cottopetrus.it/spaccone/se635446d zwróciły błąd dostępności w narzędziu web. Sekcja https://www.cottopetrus.it/download/s5cb0a778 nadal wskazuje Spaccone i Rangers OUT, ale bez bezpośredniego linku do samodzielnych PDF w dostępnym odczycie. Nie jest to dowód trwałej niedostępności. CEDIR: nadal jeden PDF; nie ustalono oficjalnego źródła.

## Pozostałe działania

Casalgrande Padana: oficjalna lista https://www.casalgrandepadana.it/products wskazuje 69 kolekcji; 46 podfolderów i 48 PDF nie stanowi dowodu kompletności. Nadal potrzebne sprawdzenie wszystkich kart kolekcji, katalogów wspólnych i oficjalnych bibliotek pozostałych marek, pełna kontrola sum i przypisań. Nie ogłaszać zakończenia.

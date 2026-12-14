# JURKO AI — audyt 14 grudnia 2026

**STATUS: NIEUKOŃCZONE**

Przeliczono unikatowe ID PDF w folderach głównych i bezpośrednich podfolderach wszystkich 11 producentów. Nie wykryto głębszych podfolderów w zwróconych wynikach.

| Producent | PDF | Podfoldery |
|---|---:|---:|
| Atlas Concorde | 38 | 34 |
| Casalgrande Padana | 75 | 72 |
| CEDIR | 1 | 0 |
| Century | 19 | 17 |
| Ceramica Cielo | 13 | 11 |
| Ceramica Vogue | 13 | 12 |
| Cercom | 23 | 19 |
| Cerdomus | 38 | 34 |
| CIPA Gres | 5 | 0 |
| CIR | 25 | 23 |
| Cotto Petrus | 61 | 59 |
| **Razem** | **311** | **281** |

## Nowe katalogi
- Brave, November 2016: https://drive.google.com/file/d/10gAz39pawpbw-YOW71tyZTIeTUz9ErNa/view — 11 110 306 B, SHA-256 99a36b10223244e95844e3e99b6ed5499a4aff4182177e0609f8cfe1a2989883, odczyt 118 867 znaków. Folder 1gDhqv4r0Z-t97eloPKxw1EEWOiHOhMJH. Źródło: https://gruppoconcorde-cdn.thron.com/static/NPEP3D_AtlasConcorde_Brave_Catalogue_2016-11_GHNPKS.pdf. Make: 2dfcf4d380814eaa8efad398fa61c8d4.
- Entice, April 2022: https://drive.google.com/file/d/1Ux5T5vH0XPFfijWSrg52v_8uhJRgx2CW/view — 11 013 804 B, SHA-256 437ecb123a7b5eb25fe4c26f5d9d3072a7bce5746619ceba04e724d36616e256, odczyt 98 285 znaków. Folder 1SYQOMBBvfSJBQQdQ_-kcEmKA_9-sZEFS. Źródło: https://gruppoconcorde-cdn.thron.com/static/SXF2WN_AtlasConcorde_Entice_Catalogue_2022-04_OYYF3S.pdf. Make: 35d0cfb4b7a14470b985df48f503a0c7.

Oba wykonania Make zakończyły się statusem success. Metadane Drive potwierdziły MIME, rozmiary, nazwy, foldery nadrzędne i SHA-256. Odczyt tekstu z obu kopii potwierdził daty wydania. Przed zapisem brak pasujących nazw w Drive i rejestrach GitHub. Po zapisie oba rozmiary są unikatowe wśród 38 PDF Atlas Concorde; nie nadpisano i nie usuwano PDF. Indeks wyszukiwarki potwierdził treść oficjalnych katalogów. Bezpośrednie otwarcie obu źródeł i zrzuty okładek nie powiodły się; brak niezależnego porównania bajtowego źródło–Drive i renderowania kopii.

GitHub: catalogues.csv +2 wiersze (033f8e1fc4882b62fae80194f58c1ae8e335caf3), collection_folders.csv +2 wiersze (13fbd1bf309ff16523db43cc3e54f3a436f27296).
Make: 0 niedokończonych wykonań.

## Braki
- Atlas Concorde: Lims — oficjalny rozdział katalogu 2024 znaleziony pod https://gruppoconcorde-cdn.thron.com/static/XNQZGQ_AC_CATALOGO_GENERALE24_LIMS_ZMSUHB.pdf; nie importowano jako pełnego katalogu kolekcji. Marvel Meraviglia, Marvel X, Exence, Etic, Etic Pro i pozostałe kolekcje nadal do sprawdzenia. Oficjalna lista: https://www.atlasconcorde.com/pl/ac-collection.
- Cotto Petrus: trzy puste foldery Spaccone, Rangers OUT, Galaxy OUT nadal istnieją. Oficjalna lista https://www.cottopetrus.it/collezioni/sdfe11632 wymienia wszystkie trzy. Spaccone jest też w katalogu ogólnym 2022, lecz nie ustalono osobnego PDF kolekcji. Nie potwierdzono trwałej niedostępności.
- CEDIR: wyszukiwanie oficjalnych katalogów nie przyniosło nowego źródła; brak dowodu trwałej niedostępności.
- Trzy wcześniej wykryte pary duplikatów nie zostały usunięte. Nie przeprowadzono globalnej deduplikacji, pełnej weryfikacji wizualnej i kompletnego porównania bibliotek producentów. Nie ogłaszać zakończenia.

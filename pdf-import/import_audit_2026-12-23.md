# JURKO AI — audyt 23 grudnia 2026

**STATUS: NIEUKOŃCZONE — nie powiadamiać o zakończeniu.**

## Nowy import
Atlas Concorde Klif, kwiecień 2019. Źródło producenta: https://gruppoconcorde-cdn.thron.com/static/4XE6ON_AtlasConcorde_Klif_QCUPVQ.pdf
Make 9983437, wykonanie db973b423f07487bb1d5bee90598d2ae: success. Drive https://drive.google.com/file/d/1vI9e7N0LXHkwaySYTOmOvHEtHcsYPuRn/view ; folder Klif 143oF392KBnwEKNvmRgdvETvlC_pcmH-x. application/pdf, 8599771 B, SHA256 c3adbc4876ed8785fa9387d0b4a42c9e007e5bc0a2541ad1ccd29b1ae8094aed, MD5 cf9731331cc0abb2d06c243237677974. Odczyt tekstu 80867 znaków, potwierdzono copyright Ceramiche Atlas Concorde S.p.A. 2019 oraz April 2019. Folder zawiera jeden PDF. Przed importem nie znaleziono Klif w nazwach folderów Atlas Concorde ani w rejestrach; wyszukiwanie na Drive nie wskazało katalogu. Brak nadpisania i usunięć; nie wykonano globalnego porównania sum kontrolnych. Web bezpośrednio nie otworzył źródłowego PDF, natomiast Make pobrał go pomyślnie. Alternatywny katalog dystrybutora https://www.italtile.co.za/media/wysiwyg/pdf/AtlasConcorde_Klif_Catalogue_2019-04.pdf został odczytany przez web (53 strony); renderowanie okładki nie powiodło się. Nie potwierdzono identyczności bajtowej kopii i źródła ani pełnego renderowania.

Rejestry GitHub zaktualizowano i odczytano ponownie: catalogues.csv eeb987f34f18f65b87c8039f423bd99d27e1646b; collection_folders.csv 173e4d1f6008f3ca15727d5e50bada21902df237.

## Ponowne przeliczenie na Drive (foldery główne i bezpośrednie podfoldery)
| Producent | PDF | Podfoldery |
|---|---:|---:|
| Atlas Concorde | 48 | 44 |
| Casalgrande Padana | 75 | 72 |
| CEDIR | 2 | 1 |
| Century | 19 | 17 |
| Ceramica Cielo | 13 | 11 |
| Ceramica Vogue | 13 | 12 |
| Cercom | 23 | 19 |
| Cerdomus | 38 | 34 |
| CIPA Gres | 5 | 0 |
| CIR | 25 | 23 |
| Cotto Petrus | 61 | 59 |
| Razem | 322 | 292 |

Wyszukiwanie z filtrem application/pdf, deduplikacja ID w obrębie producenta, odczyt wszystkich stron zwróconych przez API. Pierwszą serię wywołań przerwał limit; drugą dokończono pozostałych sześciu producentów. Trzy bezpośrednie podfoldery Cotto Petrus bez PDF, pozostałe niepuste w zakresie tego sprawdzenia. Oficjalna strona Cotto Petrus nadal wymienia Spaccone i Rangers OUT; Galaxy OUT brak w wykazie. Nie potwierdzono trwałej niedostępności tych plików. CEDIR: ponowne wyszukiwanie wykazało stronę dystrybutora z linkami do katalogów, bez ustalenia nowego osobnego PDF. BIMobject wymienia dalsze archiwalne katalogi Atlas Concorde (Marvel, Marvel Dream, Marvel Edge, Marvel Pro, Marvel Stone) do sprawdzenia. Nie wykonano pełnej weryfikacji kompletności wszystkich oficjalnych katalogów, głębszych podfolderów, globalnej deduplikacji ani kontroli wizualnej wszystkich plików. Make przed importem nie wykazywał niedokończonych wykonań. Nie ogłaszać zakończenia.

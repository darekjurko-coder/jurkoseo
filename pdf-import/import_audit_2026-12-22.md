# JURKO AI — audyt 22 grudnia 2026

**STATUS: NIEUKOŃCZONE — nie powiadamiać o zakończeniu.**

## Nowe importy
- Atlas Concorde Axi, styczeń 2017, copyright Ceramiche Atlas Concorde S.p.A. 2017. Oryginalny katalog producenta na serwerze dystrybutora: https://www.onetile.it/public/catalogs/atlas-concorde-axi.pdf . Make 8523a917e5bc4b96bbc7333fbfa071e5: success. Drive https://drive.google.com/file/d/1RChvG-UkI37_MyWuPWiRaxp8mHOr5JGY/view ; folder Axi 14cFzEpxvQw3ldWeh5k-IrMBg0JFG0zWN. application/pdf, 14074501 B, SHA256 7ed61bca263f181bcc0a19d23e753c9ce0aa481d74a3876fd904728fca7f6f48, MD5 20a87dd8f834e3f64ab57d501252f56b. Odczyt tekstu z Drive 114647 znaków, potwierdzono wydawcę i datę.
- Atlas Concorde Dwell, styczeń 2016, copyright Ceramiche Atlas Concorde S.p.A. 2015. Oryginalny katalog producenta na serwerze Infobuild: https://www.infobuild.it/wp-content/uploads/brochure-dwell-pavimenti.pdf . Web odczytał 57 stron. Make cba2de8a2f4b4bd6a9d25a55ab6eda3f: success. Drive https://drive.google.com/file/d/1Pl0sVbu0PsHEqn7ZRUAR6wJ6ackPbO2N/view ; folder Dwell 1fo7J_1fT6IdVuXF8c4BHujLlFM8--bra. application/pdf, 6430563 B, SHA256 959fc4b3170af8466e5e0cbbf0deb354623686790dcbd5d2ccdd2b6fb4a4dc4e, MD5 96e1db45c0e167dada07dae07f1637fd. Odczyt tekstu z Drive 105458 znaków, potwierdzono wydawcę i datę.

Przed importem potwierdzono brak folderów Axi i Dwell w bibliotece Atlas Concorde oraz brak wpisów w catalogues.csv; wyszukiwanie nazw na Drive nie zwróciło trafień. Utworzono dwa foldery, dodano po jednym pliku; brak nadpisania i usunięć. Nie wykonano pełnego porównania sum kontrolnych z wszystkimi wcześniej zapisanymi katalogami ani ze źródłowymi bajtami. Bezpośrednie otwarcie Axi w web i renderowanie okładki Dwell nie powiodły się; odczyt tekstu obu kopii na Drive udany.

Oba rejestry GitHub zaktualizowano i odczytano ponownie: catalogues.csv c52e9a91386f0bc14f6311933cac1f009bb9fe21; collection_folders.csv bab0a9602b8ae1b75e3eb104c70ce01516ab71a6.

## Stan Drive
| Producent | PDF | Bezpośrednie podfoldery |
|---|---:|---:|
| Atlas Concorde | 47 | 43 |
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
| Razem | 321 | 291 |

Ponowne przeliczenie wykonano dla folderów głównych i ich bezpośrednich podfolderów; nie objęto głębszych poziomów. Po limicie narzędzi dokończono osobno CIR i Cotto Petrus. Cotto Petrus: trzy foldery bez PDF — Spaccone, Rangers OUT, Galaxy OUT. Aktualna oficjalna strona https://www.cottopetrus.it/download/s5cb0a6f6 nadal wymienia Spaccone i Rangers OUT; Galaxy OUT nie występuje w wykazie. Nie potwierdzono trwałej niedostępności ani zawartości ZIP. Make scenariusz importu 9983437 przed importami nie miał niedokończonych wykonań; oba nowe wykonania success.

Pozostaje ustalenie kompletnego zakresu oficjalnych katalogów wszystkich 11 producentów, sprawdzenie CEDIR i brakujących kolekcji Cotto Petrus, globalna kontrola duplikatów, wizualna kontrola PDF i porównanie kopii z oryginałami. Liczba 321 nie oznacza 321 unikatowych katalogów ani kompletności. Nie ogłaszać zakończenia.

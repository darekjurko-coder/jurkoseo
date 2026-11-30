# JURKO AI — audyt 30 listopada 2026

**STATUS: NIEUKOŃCZONE.**

Potwierdzono istnienie folderów wszystkich 11 producentów. Rejestr przed importem: 182 unikatowe URL. Make 9983437: trzy udane wykonania z 29 listopada, zero incomplete executions przed dzisiejszym importem.

Na oficjalnych kartach [Stile](https://www.casalgrandepadana.com/product/stile), [Pietra Baugè](https://www.casalgrandepadana.com/product/pietra-bauge) i [Amazzonia](https://www.casalgrandepadana.com/product/amazzonia) odnaleziono bezpośrednie katalogi PDF. Brak tych URL w rejestrze, brak odpowiednich folderów w katalogu producenta przed importem. Wyszukiwanie Drive nie ujawniło dedykowanych katalogów tych kolekcji, ale nie zastępuje porównania hashy całej biblioteki. Trzy nowe foldery były puste przed importem.

| Katalog | Strony źródła | Bajty | PDF Drive | Wykonanie Make | Znaki odczytu Drive |
|---|---:|---:|---|---|---:|
| Stile | 60 | 3302844 | [PDF](https://drive.google.com/file/d/1uAMpUXT3P1fmYDLQQAB-JioIBe97qOYl/view) | d875fd2d410f474d9e5537fc65d45a0c | 64537 |
| Pietra Baugè | 44 | 3213923 | [PDF](https://drive.google.com/file/d/1o0lubXMJv9r9IozX4S8f9BWLeLHPvkf_/view) | 0b0c42148e5c4d38a72d700d94cd95c3 | 45161 |
| Amazzonia | 44 | 4826713 | [PDF](https://drive.google.com/file/d/1riWpTDsxIuaxx2Fp5ZY8tQDM3vCVu2NU/view) | 4f4cd81259c24f7987c12ddbfe2dab6d | 48683 |

Wszystkie trzy wykonania success; każdy folder po imporcie zawiera dokładnie jeden plik z oczekiwaną nazwą, ID, MIME application/pdf i rozmiarem. Odczyt tekstowy Drive potwierdza treść kolekcji. Renderowanie okładek źródeł nie powiodło się (cache miss). Nie potwierdzono SHA-256 ani zgodności wizualnej wszystkich stron; liczby stron dotyczą źródła. Przywrócono stan inactive scenariusza. Nie nadpisywano ani nie usuwano PDF.

Rejestry: catalogues.csv commit 82bc628a3e8951e6e4e97bdb9bd1df872c9f4369; collection_folders.csv commit 3483a27455d94c9fb2bdcd83882f039dde5dc9be. Przyrost 3; szacunek z wcześniejszego audytu 32 PDF Casalgrande Padana i 260 wszystkich marek, nie jest to ponowny pełny spis. Rejestr 185 URL po dopisaniu trzech nowych.

Cotto Petrus: oficjalna [strona pobierania](https://www.cottopetrus.it/download/s5cb0a778) wymienia Spaccone i Rangers OUT, lecz nie ustalono bezpośrednich URL PDF w tym przebiegu. Galaxy OUT występuje w wykazie kolekcji, brak potwierdzonego osobnego PDF. Nie uznawać ich za trwale niedostępne. Century Outdoor oraz duplikaty/przypisania Vogue pozostają otwarte. Nie ogłaszać zakończenia.

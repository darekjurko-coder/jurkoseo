# JURKO AI — audyt 11 grudnia 2026

**STATUS: NIEUKOŃCZONE.**

Ponownie przeliczono PDF wg unikatowego ID w folderach głównych oraz bezpośrednich podfolderach 11 producentów. Pierwsze zbiorcze zapytanie osiągnęło limit wywołań; pozostałych producentów sprawdzono w mniejszych partiach. Nie jest to rekurencyjna kontrola dowolnej głębokości.

| Producent | PDF | Podfoldery |
|---|---:|---:|
| Atlas Concorde | 33 | 29 |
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
| **Razem** | **306** | **276** |

Dwa nowe oryginalne PDF (132 strony źródłowe). Zweryfikowano okładki na oficjalnych stronach, sprawdzono brak wpisów URL w rejestrze i brak plików o tych nazwach w Drive, utworzono folder Brickworks (pełny katalog obejmuje Nuances, Petra i Muretto, nie jest tym samym wydaniem co zapisane katalogi pojedyncze). CIPA Gres Progetto Industria zapisano bezpośrednio u producenta zgodnie z dotychczasową strukturą. Nie nadpisano istniejących PDF ani nie usuwano plików.

| Katalog | Strony | Bajty | Drive ID | Make execution |
|---|---:|---:|---|---|
| Brickworks (05/2021) | 64 | 5345826 | 1FPfLn0wi_LHs6tnz1adyfyqP6E8YrZAp | e7b4787c1ba540b89d5579796a5cc8a6 |
| Progetto Industria | 68 | 7334744 | 1JiqUPllGl3cEuKCRQBFULDKP3afrrL7a | 035060e95ed9462f804cab68649324fc |

Źródła:
- https://www.casalgrandepadana.it/media/filer_public/a4/5a/a45a114b-fb5c-4e08-a26f-a939df7594bf/brickworks.pdf
- https://www.cipagres.it/img/cms/ULTIMI%20FILE%20CARICATI/PROGETTO_INDUSTRIA.pdf

Oba wykonania Make 9983437: success. Metadane Drive potwierdzają format application/pdf, rozmiary zgodne z Make, nazwy i foldery nadrzędne. Odczyt tekstu kopii na Drive: 57 260 i 272 699 znaków, odpowiednio; treść i końcówki dokumentów zgodne tematycznie ze źródłami. SHA-256 z metadanych Drive:
- Brickworks: 995a1dcefa270e08dd562c3133c08f2d4c7381913fca543a2b02f7e237685808
- Progetto Industria: 121928977dfab2b7403f165d889c20942511aa7e1d5a8a71db5b151b56a63bac

Sumy różne od siebie i od sprawdzonych pięciu wcześniejszych PDF (Muretto, Nuances, Hi-Tech, Outdoor, Colourstyle). Nie wykonano globalnego porównania sum, niezależnego hashowania źródeł ani renderowania kopii z Drive.

GitHub: catalogues.csv +2 wiersze (commit c33e019ef80ca81d8b17d48abbe0687599bd32df); collection_folders.csv +1 wiersz (commit 8631c05c51985f389a9af9d6ee1c840e03244bd4).

Dalsze ustalenia:
- Cotto Petrus: nadal trzy foldery bez PDF w bezpośrednim zakresie: Spaccone, Rangers OUT, Galaxy OUT. Oficjalny https://www.cottopetrus.it/download/s5cb0a778 podaje nazwy Spaccone i Rangers OUT w wykazie minimali, nie jest to dowód istnienia lub braku osobnych katalogów. 
- CEDIR: https://www.cedir.it/ niedostępna w użytym narzędziu; znaleziono archiwalne katalogi producenta na stronie sprzedawcy https://www.edilceramichemaccano.it/cataloghi_online.php, nie importowano ich bez ustalenia oficjalnego pochodzenia. Nie oznacza to trwałej niedostępności.
- CIR: oficjalna lista https://www.cir.it/download/ wskazuje 24 kolekcje i jeden workbook, ale sama zgodność liczby 25 nie dowodzi kompletności ani poprawności wszystkich źródeł.
- Wcześniejsze duplikaty Vogue System i Cercom Adobe pozostawiono bez zmian.
- Brak pełnego porównania bibliotek producentów, kontroli wizualnej wszystkich zapisanych kopii i globalnej deduplikacji. Nie ogłaszać zakończenia.

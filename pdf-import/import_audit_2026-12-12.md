# JURKO AI — audyt 12 grudnia 2026

**STATUS: NIEUKOŃCZONE**

Przeliczono unikatowe ID PDF w folderach głównych i bezpośrednich podfolderach wszystkich 11 producentów. Zapytania grupowe wykonano partiami; po limicie wywołań Cotto Petrus sprawdzono oddzielnie. Brak dalszych stron wyników w zakończonych zapytaniach.

| Producent | PDF | Podfoldery |
|---|---:|---:|
| Atlas Concorde | 34 | 30 |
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
| **Razem** | **307** | **277** |

## Nowy PDF
- Atlas Concorde Marvel T, wrzesień 2025, oryginał z CDN producenta: https://gruppoconcorde-cdn.thron.com/static/QCIXGA_AtlasConcorde_Marvel_T_Catalogue_2025_09_RVT8MN.pdf
- Przed importem sprawdzono brak folderu Marvel T, brak wpisu w catalogues.csv oraz brak wyniku wyszukiwania MARVEL_T na Drive.
- Folder: https://drive.google.com/drive/folders/1Tu_T_Xxiyva--GcJXt04oyH0kFVtZS6o
- PDF: https://drive.google.com/file/d/1vNACcj2LjDe8zibP9Oneaiiy3RaXR1MJ/view
- Make 9983437, wykonanie 9a9c0e4d8e6241f89076ca9810721bf7: success; application/pdf, 13122351 B. Metadane Drive potwierdzają rozmiar, nazwę, MIME, folder nadrzędny oraz SHA-256 8e818e949c84d04696244bae8b12d9ed36e3c0b8576186949b10516184c32a38. Odczyt tekstu kopii: 67228 znaków; końcówka zawiera nazwę Marvel T, numer drukowanej strony 112 i datę September 2025. Sumę porównano z Marvel Epic (inna). Wyszukiwarka indeksuje okładkę i treść źródła, ale bezpośrednie otwarcie PDF w narzędziu web zwraca błąd; nie udało się wykonać zrzutu okładki ani niezależnego hashowania źródła. Nie wykonano globalnego porównania sum. Nie nadpisano istniejących plików.
- Rejestr katalogów: commit 5375107a04eca1195fb5de582a85862fceb46cd7; rejestr folderów: a4baafa3e74511e6ba2fa29d2fbf1659e7b60c8f.

## CIR — doprecyzowanie kompletności
Oficjalna lista https://www.cir.it/download/ zawiera 24 kolekcje i jeden workbook, ale Book City i Book Porta Nuova wskazują ten sam adres https://www.cir.it/wp-content/uploads/MATTONCINI.pdf. Odczyt zapisanej kopii CIR_BOOK_CITY.pdf (https://drive.google.com/file/d/1Gb3KuCCshAzPGKz_Nz5R58Tea5Q7pp9N/view; 27121 znaków tekstu) potwierdził obecność obu kolekcji. Nie kopiowano tego PDF do dodatkowego folderu. Bezpośredni adres źródłowy wyświetlił stronę weryfikacji żądania, więc zgodność bajtowa niepotwierdzona.
Dwa wcześniejsze pliki Boston Brick mają identyczne SHA-256 e8a1a2eb87d11701359bc04011570b7514e0f5da31a4458f672c5b021e189b65 i rozmiar 644273 B:
- https://drive.google.com/file/d/1Zfx47P2AvjnRPLClC_jphz1e9suJoMjE/view (folder główny)
- https://drive.google.com/file/d/1j3DoFu9DVVtku-6bsD1g7puh5bDRw2-u/view (folder Boston Brick).
Nie usuwano żadnego pliku. Łącznie z wcześniejszymi parami Cercom Adobe i Vogue System znane są co najmniej trzy pary duplikatów.

## Pozostałe ustalenia i blokery
- CEDIR: ponownie niedostępna https://www.cedir.it/ w narzędziu web; archiwalne dokumenty z witryn dystrybutorów nie zostały dodane bez potwierdzenia pochodzenia. Nie stwierdzono trwałej niedostępności.
- CIPA Gres: wszystkie trzy główne linie wymienione na https://www.cipagres.it/en/ (Hi-Tech, Outdoor, Progetto Industria) mają PDF na Drive; dodatkowo dwa Colourstyle. Nie dowodzi to pełnej kompletności katalogów pojedynczych kolekcji.
- Cercom: 19 nazw kolekcji na https://www.cercomceramiche.it/download/ odpowiada nazwom folderów, obecne 3 aktualne ogólne katalogi, 1 dodatkowa kopia Adobe. Archiwalne katalogi 2022 i 2023 z domeny producenta widoczne w indeksie wyszukiwarki, ale otwarcie źródła zwróciło błąd/stronę weryfikacji; nie importowano.
- Cotto Petrus: nadal trzy foldery bez PDF: Spaccone, Rangers OUT, Galaxy OUT.
- Atlas Concorde: oficjalna lista https://www.atlasconcorde.com/pl/ac-kolekcja ma więcej kolekcji niż obecna struktura; do sprawdzenia m.in. Marvel Meraviglia, Marvel X, Marvel Gala, Norde, Lims, Brave, Entice, Exence, Etic i Etic Pro.
- Make po imporcie: 0 niedokończonych wykonań.
- Nie wykonano pełnego porównania wszystkich katalogów z oficjalnymi bibliotekami, globalnego porównania sum ani renderowania wszystkich zapisanych kopii. Nie ogłaszać zakończenia.

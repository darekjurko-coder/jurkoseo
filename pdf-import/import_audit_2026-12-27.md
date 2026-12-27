# JURKO AI — audyt 27 grudnia 2026

**STATUS: NIEUKOŃCZONE — bez powiadomienia końcowego.**

Potwierdzono obecność wczorajszych katalogów Marvel Dream i Marvel Stone na Drive i w rejestrze. Axi oraz Dwell również figurują w rejestrze. Make: scenariusz importu na żądanie miał prawidłowe połączenie z Drive i 0 niedokończonych wykonań przed importem.

## Nowy katalog
Atlas Concorde Marvel, wrzesień 2019: kopia katalogu wydawcy z publicznego źródła dystrybutora https://plitka.ua/upload/uf/4ff/AtlasConcorde_Marvel.pdf . Wcześniej brak folderu Marvel i wpisu w rejestrze, a wyszukiwanie katalogów Marvel na Drive nie wykazało osobnego katalogu Marvel 2019. Utworzono folder 1JG2sQX4o4_F2iUYHB0wS7qT8sm1FN7x5. Import Make c1d49d547a474c13926063db6f5bd277 — success. Drive: https://drive.google.com/file/d/1ZXHs6UQQoWS8dfnptRzvI7p3_KbCiJjX/view . Potwierdzono MIME application/pdf, 9540211 B, właściwy folder, MD5 24d16ebc9423b1be6b2a8ad30c59a90a, SHA256 b95fe6103a1d3a0462f786d7c5dc490036c44ba57cbb1dffb9162830c7c7267e oraz 142912 znaków czytelnego tekstu, w tym datę i oznaczenie praw autorskich wydawcy na końcu. Wśród 53 znalezionych plików PDF o nazwach ATLAS_CONCORDE nie było innego pliku o tym samym rozmiarze. Nie nadpisano istniejących plików. Zaktualizowano i odczytano ponownie oba rejestry: catalogues.csv (674a9adc556f7c065ed5da567074f632eb816472), collection_folders.csv (ca97212a0249c0ff6cad9c95180e693cd6aa24f6).

Źródło pomocnicze https://www.bimobject.com/en-us/atlasconcorde potwierdza wpis Marvel Catalogue 2019-09. Alternatywny PDF https://static1.squarespace.com/static/5faac3c7a3023a12a50fe7c5/t/6186d2cb9ee172551ef5ffa5/1721846287064/AtlasConcorde_Marvel-REDUCED.pdf ma 74 strony i zgodną datę; nie importowano go jako dodatkowego katalogu. Bezpośrednie otwarcie źródła plitka.ua oraz screenshot alternatywy nie powiodły się; brak porównania bajtowego z oryginałem producenta i pełnej kontroli wizualnej.

## Kontrola liczebności
Ponowne wyszukiwanie PDF według standardowego prefiksu nazwy na Drive (nie pełne przeliczenie folderów): Atlas Concorde 53, Casalgrande Padana 75, CEDIR 2, Century 19, Ceramica Cielo 13, Ceramica Vogue 13, Cercom 23, Cerdomus 36, CIPA Gres 5, CIR 25, Cotto Petrus 61. Razem 325 nazw z ustalonym prefiksem, bez weryfikacji wszystkich folderów. Poprzedni szacunek 326 + 1 = 327 PDF (Cerdomus poprzednio 38; różnica wymaga kontroli nazw i lokalizacji). Nie jest to liczba unikatowych katalogów.

## Pozostałe braki
- CEDIR: ponowne wyszukiwanie zwróciło https://www.ceramictiles.com/producers/cedir/ oraz znany już Trend Stone. Brak nowego potwierdzonego odrębnego PDF; nie dowodzi trwałej niedostępności.
- Cotto Petrus: https://www.cottopetrus.it/download/s5cb0a6f6 nadal wymienia Spaccone i Rangers OUT; obie kolekcje znajdują się w katalogu ogólnym 2025, odpowiednio str. 138 i 126. Nie potwierdzono osobnych PDF.
- Atlas Concorde: następny kandydat Marvel Gems — publiczne kopie https://www.hlstudija.lv/wp-content/uploads/2021/10/Marvel-gems_AtlasConcorde.pdf i https://plitka.ua/upload/uf/ea9/AtlasConcorde_MarvelGems.pdf ; nie importowano w tym przebiegu, wymagają potwierdzenia pełnej treści, daty i braku duplikatu.
- Nie zakończono pełnej kontroli wszystkich 11 bibliotek, porównania bajtowego z oryginałami i globalnej deduplikacji. Nie ogłaszać zakończenia.

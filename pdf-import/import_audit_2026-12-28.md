# JURKO AI — audyt 28 grudnia 2026

**STATUS: NIEUKOŃCZONE — bez powiadomienia końcowego.**

## Import
- Atlas Concorde Marvel Gems, wydanie sierpień 2016, oryginalny katalog wydawcy z kopii u dystrybutora: https://plitka.ua/upload/uf/ea9/AtlasConcorde_MarvelGems.pdf .
- Przed importem sprawdzono rejestr, folder Atlas Concorde i wyszukiwanie nazw MARVEL_GEMS / Marvel Gems: brak pliku i folderu. Utworzono folder https://drive.google.com/drive/folders/12U519r81vMKCMRiTXqDR8p83qbSwFyyf .
- Make: źródło https://www.trendfliesen.com/media/ce/4e/0b/1764021022/atlasconcorde_marvelgems.pdf (indeksowane jako wydanie sierpień 2022) zwróciło Not Found, wykonanie 832e0d51579a4537afc3367894d5682c. Sprawdzono pusty folder przed ponowieniem. Alternatywne źródło plitka.ua: wykonanie 7169028c7c034991afaa6918a1d5e0f2, success.
- Plik https://drive.google.com/file/d/1NId9j_iGxAS_WQVmesfbgn92shI3kfZU/view , 11 451 390 B, MIME application/pdf, prawidłowy folder. Drive MD5 230b0fc9a09cf06c21d85d3aa4418c37, SHA256 153703a302c81766396eb46d26788c38b82a375a17775044546fd3d030b61ed5. Odczyt 96 765 znaków, tytuł Marvel Gems, dane wydawcy i Copyright 2016, August 2016 na końcu. Spośród 54 znalezionych plików ATLAS_CONCORDE tylko nowy plik ma ten rozmiar. Nie nadpisano istniejących plików. Nie wykonano porównania bajtowego ze źródłem ani pełnej kontroli wizualnej (próby otwarcia PDF i screenshotu nie powiodły się). Nowsze wydanie 2022 pozostaje do sprawdzenia.
- Zaktualizowano i odczytano oba rejestry: catalogues.csv SHA 969e2e1ef22adc997bfa152137ccee155ac5f1d4, collection_folders.csv SHA 294815fb0b7f921ada0d388565b3fea51bf25689.

## Stan
Ponowne wyszukiwanie nazw PDF na Drive (nie pełne przejście hierarchii): Atlas Concorde 54, Casalgrande Padana 75, CEDIR 2, Century 19, Ceramica Cielo 13, Ceramica Vogue 13, Cercom 24, Cerdomus 37, CIPA Gres 5, CIR 27, Cotto Petrus 61. Razem 330 trafień. Wyłączono 2 niezwiązane z CIR pliki Durstone, 1 cennik Cercom i 1 cennik Cerdomus. Pozostałe 326 trafień po tych korektach (54+75+2+19+13+13+23+36+5+25+61). To nie jest pełna liczba katalogów ani unikatowych plików. W folderze Ceniki cerdomus są PDF Listino Price List 2026_Cerdomus.pdf i JURKO - 2026.pdf; może to wyjaśniać poprzednią różnicę między 36 a 38 PDF, ale nie odczytano drugiego pliku. Potwierdzono obecność Axi i Dwell w ich folderach; bez ponownego importu.

## Aktualne źródła i ograniczenia
- Atlas Concorde: https://www.atlasconcorde.com/en/news/general-catalogues-2026 , Axi i Dwell obecne w Drive. Wyszukiwanie potwierdza pełne katalogi tych kolekcji; nie dodano kopii. 
- CEDIR: ponownie znaleziono znany katalog ogólny https://www.clis.it/download/Catalogo_Cedir.pdf ; nie wykazano trwałej niedostępności osobnych katalogów.
- Cotto Petrus: https://www.cottopetrus.it/download/s5cb0a6f6 nadal wymienia Spaccone i Rangers OUT; otwarcie https://www.cottopetrus.it/userfiles/Download/spaccone.zip oraz https://www.cottopetrus.it/userfiles/Download/rangers-out.zip nie powiodło się. Nie potwierdzono, że archiwa zawierają katalogi PDF.
- CIR i Ceramica Cielo: sprawdzono bieżące strony https://www.cir.it/download/ i https://www.ceramicacielo.it/en/download/cataloghi ; nie zakończono porównania całego wykazu z Drive.
- Brak pełnego spisu wszystkich oficjalnych katalogów 11 producentów, kontroli wizualnej, porównania bajtowego i globalnej deduplikacji. Nie ogłaszać zakończenia.

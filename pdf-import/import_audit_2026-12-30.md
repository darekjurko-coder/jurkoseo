# JURKO AI — audyt 30 grudnia 2026

**STATUS: NIEUKOŃCZONE — bez powiadomienia końcowego.**

## Import
Porównano rejestry GitHub oraz folder Atlas Concorde i wyniki wyszukiwania przed importem. Axi oraz Dwell już istnieją. Dodano dwa katalogi z oficjalnego CDN producenta przez istniejący Make 9983437 (aktywny, połączenie OK, 0 niedokończonych wykonań przed importem). Nie nadpisano plików.

- Kone, marzec 2018: https://gruppoconcorde-cdn.thron.com/static/YII6Q1_AtlasConcorde_Kone_Catalogue_2018-03_0ZB2NP.pdf
  Drive https://drive.google.com/file/d/1jXDEXm_JllS9ssV7hodJw26WI_c3GEo2/view ; folder 1ug2gBiIPKmjPta8mQsjboWZv6OAJr4rw; wykonanie Make 6742cfdd9dfc409c91fa12239e97c2af success; 8 472 817 B; application/pdf; MD5 d01afcf8ee3c601cee64319235305b79; SHA256 278b2a3525d8b13e888ad2b756612cf2b1b0713acb9bb6f0dfbd44faa5de42a7; 98 370 znaków odczytanego tekstu, copyright Atlas Concorde 2018.
- 3D Wall Plaster, marzec 2023: https://gruppoconcorde-cdn.thron.com/static/LNKPIQ_AtlasConcorde_3DWallPlasterCatalog_HR_8JEBY9.pdf
  Drive https://drive.google.com/file/d/1hOevzFHnEbVYM0LZkf_63zfYiFs0iEOQ/view ; folder 1Ozy1C2aU-UPFuYO92WLB1YtdlZDwbi1R; wykonanie Make 4ebe345519774264bdbf7384cc07bd6e success; 7 205 401 B; application/pdf; MD5 5cfd30fcb6e9e94f2bc76a7cf67f3360; SHA256 c8e171ad87ced78c0758bc521edb756f81163efb02d67492128e7eed497e8dcf; 39 817 znaków odczytanego tekstu, copyright Atlas Concorde 2023.
- Metadane potwierdzają oba foldery rodzicielskie. Wśród 57 PDF Atlas Concorde tylko nowe pliki mają swoje rozmiary. Nie dowodzi to braku duplikatów między producentami ani innych wydań tej samej treści. Otwarcie obu źródłowych PDF i screenshot w web zwróciły błędy; nie wykonano pełnej kontroli wizualnej i porównania bajtowego ze źródłem.
- Oba rejestry uzupełniono i odczytano ponownie: catalogues.csv SHA b31c6948af9e6c76e422a64504f578c79a6dc21e; collection_folders.csv SHA 362ffdf1b769604c9b24e51413f66eb1b692f0a2.

## Stan Drive
Przeliczono 11 producentów w ich folderach głównych oraz 301 bezpośrednich podfolderach, filtrując po ID rodziców i MIME PDF, bez dalszej rekurencji; brak tokenów dalszych stron. Atlas Concorde 57, Casalgrande Padana 75, CEDIR 2, Century 19, Ceramica Cielo 13, Ceramica Vogue 13, Cercom 23, Cerdomus 38, CIPA Gres 5, CIR 25, Cotto Petrus 61. Razem 331 PDF (+2 względem 29 grudnia). Nie jest to liczba unikatowych katalogów; co najmniej jeden cennik Cerdomus w zakresie.

## Źródła i kolejne braki
- Atlas Concorde: kolejne kandydatury Arty, Aplomb, 3D Wall Design, Aix, Blaze, Trust, Brick Atelier, Dolmen Pro; https://lineaselect.com/en/brand/atlas-concorde i https://www.atlasconcorde.com/en/news/general-catalogues-2026. Nie wszystkie zostały porównane z pełnym rejestrem.
- Century https://www.century-ceramica.it/download/ : na stronie Organizer, Large Sizes, Outdoor i 16 kolekcji. W 19 plikach na Drive jest Large Sizes, lecz brak nazwy Outdoor i Organizer (jest katalog ogólny 2025). Zweryfikować zawartość i wersje, w tym to, czy Organizer to katalog ogólny; nie uznawać zgodności liczby za kompletność.
- CIPA Gres: Drive ma Progetto Industria, Colourstyle 10x10, Hi-Tech 2025, Outdoor 2025 i Colourstyle 2025. Kandydat brakujący Contract 2025: https://www.caemdordini.it/pavimenti/pavimenti-interni/gres-porcellanato-idm1/cipa-gres-idm101/contract-hi-tech-idp43528.html (wynik wyszukiwania podaje 8474,95 KB, otwarcie strony nieudane; nie uzyskano URL PDF). Sprawdzić również Graniti, Granati, Nodots oraz oficjalny Solutions.2 https://www.cipagres.it/img/cms/ULTIMI%20FILE%20CARICATI/CATALOGO_SOLUTIONS-2.pdf pod kątem duplikacji.
- CEDIR: katalog ogólny https://www.clis.it/download/Catalogo_Cedir.pdf oraz Trend Stone odnalezione w wynikach; na Drive już katalog ogólny archiwalny i Trend Stone. Nie potwierdzono nowych odrębnych katalogów ani trwałej niedostępności.
- Cotto Petrus https://www.cottopetrus.it/download/s5cb0a6f6 nadal wymienia Spaccone i Rangers OUT; brak zweryfikowanego osobnego PDF.
- Ceramica Cielo https://www.ceramicacielo.it/en/download/cataloghi ; Cercom https://www.cercomceramiche.it/download/ ; CIR https://www.cir.it/download/ — bieżące wykazy wymagają pełnego porównania z plikami. 
- Ceramica Vogue: dystrybutor https://www.tilesdordini.com/catalogues/ceramica-vogue-idm55.html wymienia nowe wersje System 2027, Bisello Materia 2027, System Decor 2027 i Piscine 2026; sprawdzić źródło producenta oraz wersje na Drive. 
- Casalgrande Padana https://www.archiproducts.com/it/casalgrande-padana/cataloghi i Cerdomus https://www.premium-fliesen.de/hersteller-cerdomus.html (katalog ogólny 2026) — wyniki do porównania z rejestrem.
- Pozostaje pełne porównanie oficjalnych list, kontrola wizualna, globalna deduplikacja oraz dokumentacja niedostępności. Warunek powiadomienia nie został spełniony.

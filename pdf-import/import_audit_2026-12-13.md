# JURKO AI — audyt 13 grudnia 2026

**STATUS: NIEUKOŃCZONE**

Przeliczono unikatowe ID PDF w folderach głównych oraz bezpośrednich podfolderach wszystkich 11 producentów. Zapytania grupowe wykonano partiami. Nie wykryto głębszych podfolderów w zwróconych wynikach. Po drugim imporcie ponownie sprawdzono Atlas Concorde.

| Producent | PDF | Podfoldery |
|---|---:|---:|
| Atlas Concorde | 36 | 32 |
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
| **Razem** | **309** | **279** |

## Nowe oryginalne PDF
- Marvel Gala (2023): https://drive.google.com/file/d/1OIwAJYjlOJZGadtFOAjQcKwinjg-wd2A/view — 24 279 747 B, SHA-256 54698cc03ebf4761c54c2c4fb06afc0bcb5bb78d8a17516de169c887cc3157e8, odczyt 81 545 znaków tekstu. Dokument zawiera datę April 2023; nazwa pliku źródłowego 2023-05. Folder 1QzINPeDMeEC8igXOXWtpk0H4fJkRfZ_j. Źródło: https://gruppoconcorde-cdn.thron.com/static/CCXEWW_AtlasConcorde_MarvelGala_Catalogue_2023-05_T0H9KX.pdf. Make wykonanie c2d92d8ceda24e41aec5a5c1088906ab.
- Norde (2021): https://drive.google.com/file/d/1dthuA5Ou7NthE7BxvVYDWWhFqSNYtZT4/view — 11 849 581 B, SHA-256 e04071fcacce2fe1957bf17fd9d0e88b3fc4fa196bbb0e96dc9db4ac5d217998, odczyt 87 381 znaków tekstu. Dokument zawiera datę March 2021. Folder 1N8DJilGXAM7kzC2qP8ufRA-1uWITlC1F. Źródło: https://gruppoconcorde-cdn.thron.com/delivery/public/document/gruppoconcorde/f2dc85b0-82c6-4a6e-b08b-b61eab7bd96f/u38j94/WEB/AtlasConcorde_Norde_Catalogue_2021-03.pdf. Make wykonanie 6b8ca3c01ddd4d0a82b1c90d62ae739c.

Oba wykonania Make 9983437: success; metadane Drive potwierdzają rozmiar, MIME application/pdf, nazwy, foldery nadrzędne i sumy kontrolne. Przed zapisem brak pasujących nazw katalogów/folderów na Drive i w rejestrze. Po zapisie porównano rozmiary wszystkich 36 plików Atlas Concorde; każdy z nowych plików ma rozmiar odmienny od pozostałych 35, co wyklucza identyczną kopię bajtową w obrębie tego producenta. Nie nadpisano i nie usuwano żadnego PDF. Nie wykonano globalnego porównania sum kontrolnych. Indeks wyszukiwarki potwierdza treść oficjalnych dokumentów, lecz bezpośrednie otwarcie obu źródeł i próba wykonania zrzutów okładek zwróciły błędy. Nie wykonano niezależnego porównania bajtowego ze źródłami ani wizualnego renderowania kopii z Drive.

GitHub: catalogues.csv +2 wiersze (commity 56d77ab5e321d8e6e825eb7df006dc4f144e09cc i a540154c459801a909dca6e70ae944692c63b193); collection_folders.csv +2 wiersze (commity 259caf0f6ee69d3613652404072d95ba15aeb892 i ecf8e133b3c42b350c3b79fa9e356a49783ec004).
Make: zero niedokończonych wykonań.

## Braki
- Cotto Petrus: nadal trzy foldery bez PDF: Spaccone, Rangers OUT, Galaxy OUT.
- Atlas Concorde: Marvel Meraviglia, Marvel X, Lims, Brave, Entice, Exence, Etic, Etic Pro i dalsze kolekcje wymagają sprawdzenia. Oficjalny profil producenta na BIMobject (https://www.bimobject.com/pl/atlasconcorde?location=us) wskazuje nazwy katalogów m.in. Marvel Meraviglia, Marvel X, Lims, Entice i Exence; nie uzyskano w tym przebiegu bezpośrednich URL pełnych katalogów tych kolekcji. Link Marvel X z karty BIMobject dotyczy dokumentu technicznego gresu, nie potwierdzonego pełnego katalogu; nie importowano.
- CEDIR: brak nowego potwierdzenia dostępności; poprzednie błędy dostępu nie dowodzą trwałej niedostępności.
- Trzy pary wcześniej wykrytych duplikatów pozostają bez zmian. Nie przeprowadzono globalnej deduplikacji, kompletnego porównania ze wszystkimi oficjalnymi bibliotekami ani pełnej kontroli wizualnej wszystkich zapisanych PDF. Nie ogłaszać zakończenia.

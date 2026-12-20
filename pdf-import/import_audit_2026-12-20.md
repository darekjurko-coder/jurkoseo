# JURKO AI — audyt 20 grudnia 2026

**STATUS: NIEUKOŃCZONE**

Dodano 2 oryginalne wydawnictwa producentów z publicznych źródeł dystrybutorów, bez nadpisywania. Nie są to pobrania bezpośrednio z serwerów producentów.

- Atlas Concorde Etic Pro, April 2018: https://hintex.com/uploads/Atlas%20Concorde/AtlasConcorde_EticPro_Catalogue_2018-04.pdf ; Make cf2d741a51224358988bf9908885df97 success. Drive https://drive.google.com/file/d/1og7FLvFXU2O_eec-q2QRq1WG5KnlltQC/view ; folder 1nassyaa36suh_QQk-V52YFsWscogIm5Y; application/pdf 9296431 B; SHA256 7a730f7683e97a18d82d17125cb89662a74eebfd440e4c5ca0b0b31ad9eac263; MD5 cc0739637f565853ef6cbd513fad2b46. Odczyt tekstu z Drive 110383 znaków, April 2018 i copyright Ceramiche Atlas Concorde S.p.A. Folder przed importem pusty; po imporcie jeden PDF, jedyny o tym rozmiarze w bibliotece producenta. Bezpośrednie otwarcie źródła w narzędziu web nie powiodło się, Make pobrał plik.
- CEDIR Trend Stone, wrzesień 2011: https://www.ceramichemichelediprima.it/wp-content/uploads/2013/07/Catalogo-Trend-stone1.pdf ; Make 6c23cbfaaae94dbe82682abe09e79a4b success. Drive https://drive.google.com/file/d/1kRzjQZmuXI73LZoKvmzYi6JlI-YtC9Xw/view ; nowy folder Trend Stone 11FfRWMTdhUTw28fIQXTKYrGR0aBf1-ep pod CEDIR; application/pdf 3135711 B; SHA256 22b84971becbf2de48523ca3ed4195524f247926e4447aaeb3389347de74c5f9; MD5 146b403a8d04fbfb3745e0ef8dea9437. Źródło odczytano jako 16-stronicowy PDF, tekst wskazuje CEDIR Ceramiche di Romagna S.p.A., Stampa Settembre 2011. Kopia Drive odczytana (28860 znaków), zgodny tytuł, wydawca, data, dane produktowe i techniczne. Renderowanie pierwszej i ostatniej strony źródła zwróciło błąd. Dotychczasowy katalog ogólny CEDIR zawiera skrócony rozdział Trend Stone oraz stronę dystrybutora, ale nie jest identycznym dokumentem. Nowy katalog to oddzielne wydawnictwo. Brak innych PDF o tym rozmiarze u producenta.

Zaktualizowano i odczytano ponownie catalogues.csv (blob e1cce28c2b8f9a13669bd5f3bc32f8ce2b2f76ba) oraz collection_folders.csv (blob 344bb6b72a696e11d8bee4b6c27ff3088fdf8cb0). Make: 0 niedokończonych wykonań.

## Liczenie PDF w folderach głównych i bezpośrednich podfolderach

| Producent | PDF | Podfoldery |
|---|---:|---:|
| Atlas Concorde | 44 | 40 |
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
| Razem | 318 | 288 |

Filtr MIME PDF, bez kosza; żadna z 11 list PDF nie wskazała dalszej strony. Nie sprawdzono głębszych poziomów. Porównano rozmiary wewnątrz każdej biblioteki i odczytano sumy kontrolne 10 plików o powtarzających się rozmiarach. Potwierdzono trzy grupy identycznych SHA256/MD5:
- Vogue System, System Mix, System Triangoli: 4 pliki, SHA256 66e4ba8e84551cfcebac5a2ef6d8f9ff1862a55c8e6b05407e49e1c3545aea5c (1Lprnn7U8fV613SNj121Qhkn_TKPn3vva, 1pCpqEKmEGuxR0xJyvT0ii7CHqLp4bS5j, 171OK-ikrOFbgYj8e6NFyySxN57TdgNN_, 1hRNPYqcbFiDNRoT3FoKbq8Joq8foU5yr).
- Cercom Adobe: 2 pliki, SHA256 ca1f168455e248c49e57fa469caa763d596e3e3df6862dabf5da561f018ecc79 (1Njr0mOfj067n7jTq16yASPnzKyG0ME6L, 1cWELyFNTIMHgUB57EuUBI7C1VLT9iwKc).
- CIR Boston Brick: 2 pliki, SHA256 e8a1a2eb87d11701359bc04011570b7514e0f5da31a4458f672c5b021e189b65 (1Zfx47P2AvjnRPLClC_jphz1e9suJoMjE, 1j3DoFu9DVVtku-6bsD1g7puh5bDRw2-u).
- Vogue Materia i System Bisello: ten sam rozmiar 1227762 B, różne SHA256 i MD5, nie są identyczne bajtowo.

Łącznie 5 nadmiarowych kopii bajtowych w trzech grupach, nie usuwano istniejących plików, ponieważ część służy przypisaniu tego samego katalogu do różnych kolekcji. Potrzebne porównanie między producentami i ewentualnie głębszymi folderami oraz sprawdzenie duplikatów treści w różnych wydaniach.

Oficjalna strona Cotto Petrus https://www.cottopetrus.it/download/s5cb0a778 nadal wymienia Spaccone i Rangers Out oraz katalog ogólny 2025. Nie ustalono osobnych PDF dla pustych folderów. Dodatkowe archiwalne kolekcje Atlas Concorde (m.in. Etic, Axi, Dwell) wymienia https://pdf.archiexpo.fr/pdf/atlas-concorde-51092.html — wymaga dalszej kontroli zakresu oficjalnych katalogów. CEDIR: brak potwierdzonego działającego źródła producenta; https://www.clis.it/download/Catalogo_Cedir.pdf nie otworzył się w web. Nie jest to dowód trwałej niedostępności. Nie wykonano porównania bajtowego nowych plików ze źródłami producentów ani pełnej weryfikacji wizualnej. Nie potwierdzono kompletności 11 bibliotek. Nie ogłaszać zakończenia.

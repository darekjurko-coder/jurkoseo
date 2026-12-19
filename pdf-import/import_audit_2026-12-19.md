# JURKO AI — audyt 19 grudnia 2026

**STATUS: NIEUKOŃCZONE**

Dodano 1 katalog wydawcy Atlas Concorde Lims, May 2022, z alternatywnego publicznego źródła dystrybutora PCHB (nie bezpośrednio z serwera producenta): https://pchb.pl/amfile/file/download/file/63/product/18311/ . Oficjalny adres odnotowany 18 grudnia: https://gruppoconcorde-cdn.thron.com/static/9SG4UI_AtlasConcorde_Lims_Catalogue_2022-05_I3BYGE.pdf (poprzednio Forbidden). Make execution aefd50d595714a1a96519aade538ef0f success. Drive https://drive.google.com/file/d/1fN4m5UvQsVxYlmUYIO6xlwxqPlBGUyp-/view , folder 1QQ7fQMYiOpUrrnIVmLAxe3tHNv3W6B6M, application/pdf, 14036499 B, MD5 7099a7d46c41cb8185a0f94a29fc1e6a, SHA256 143ba435168f39a9b69176d5253664e82ab417b5a7c3ff3ad03daf8b1cefa2c5 (metadane Drive). Odczyt tekstu z Drive: 113916 znaków, May 2022 na początku, oznaczenie Lims, strony produktowe i techniczne, copyright 2022 Ceramiche Atlas Concorde S.p.A. W stopce części stron pojawia się Entice, na końcu January 2022; odnotować jako rozbieżności wewnątrz pliku. Nie wykonano porównania bajtowego z plikiem na serwerze producenta ani pełnej kontroli wizualnej. Folder Lims przed importem pusty, brak pozycji Lims w rejestrze przed importem; po imporcie tylko nowy PDF Atlas Concorde miał ten rozmiar. Nie nadpisano istniejących plików. Zaktualizowano i odczytano ponownie catalogues.csv (blob 3377b6d26f9a0af9e8edf4c6c1c563b036717a45). Folder Lims był już wpisany do collection_folders.csv; nie dopisywano go drugi raz.

Etic Pro: alternatywna kopia https://atlasconcorde-store.ru/PDF/ETIC%20PRO.pdf; Make execution 479bd50ba3b34b2a8d91193c776039f4 — Internal Server Error podczas pobierania. Folder Etic Pro pozostaje pusty. Inne strony dystrybutorów z opcją katalogu: https://www.e-tilexpress.it/negozio/etic-pro/ oraz https://epicdeco.de/plytki-ceramiczne-i-gresowe/plytki-wloskie/plytki-atlas-concorde/etic-pro — bez ustalonego działającego bezpośredniego URL PDF. BIMobject Lims oznacza produkt jako Archived, Download unavailable: https://www.bimobject.com/en-us/atlasconcorde/product/Lims . CEDIR: znaleziono archiwalne kopie wydawcy na stronach dystrybutorów, np. https://www.clis.it/download/Catalogo_Cedir.pdf oraz https://www.ceramichemichelediprima.it/wp-content/uploads/2013/07/Catalogo-Trend-stone1.pdf ; nie dodano ich bez weryfikacji kompletności i duplikatów. Nie potwierdzono trwałej niedostępności źródła producenta.

## Ponowne liczenie wszystkich 11 bibliotek Drive

| Producent | PDF | Bezpośrednie podfoldery |
|---|---:|---:|
| Atlas Concorde | 43 | 40 |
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
| Razem | 316 | 287 |

Przeliczono PDF w folderach głównych producentów i bezpośrednich podfolderach, filtr MIME application/pdf, bez kosza; żadne zapytanie nie wskazało kolejnej strony wyników. Nie jest to liczba unikatowych katalogów ani dowód kompletności (nie sprawdzono ewentualnych głębszych poziomów). Make: 0 niedokończonych wykonań. Nadal potrzebne pełne porównanie katalogów ze źródłami producentów, globalna kontrola sum kontrolnych/duplikatów, wizualna kontrola PDF i uzupełnienie braków. Nie ogłaszać zakończenia.

# JURKO AI — audyt 9 grudnia 2026

**STATUS: NIEUKOŃCZONE.**

Ponownie przeliczono PDF wg unikatowego Drive ID w folderach głównych i bezpośrednich podfolderach wszystkich 11 producentów. Wyniki zapytań nie zawierały tokenów kontynuacji ani głębszych podfolderów. Po przeliczeniu dodano Titano, potwierdzając jego osobny folder i PDF.

| Producent | PDF | Podfoldery |
|---|---:|---:|
| Atlas Concorde | 33 | 29 |
| Casalgrande Padana | 70 | 67 |
| CEDIR | 1 | 0 |
| Century | 19 | 17 |
| Ceramica Cielo | 13 | 11 |
| Ceramica Vogue | 13 | 12 |
| Cercom | 23 | 19 |
| Cerdomus | 38 | 34 |
| CIPA Gres | 4 | 0 |
| CIR | 25 | 23 |
| Cotto Petrus | 61 | 59 |
| **Razem** | **300** | **271** |

Dodano pięć katalogów Casalgrande Padana (40 stron źródłowych). Sprawdzono nazwy i foldery na Drive oraz rejestr URL w GitHub przed importem; nowe foldery były puste. Nie usuwano ani nie nadpisywano plików. Źródła — bezpośrednie oficjalne adresy PDF w catalogues.csv; Titano potwierdzono dodatkowo na https://www.casalgrandepadana.it/prodotto/titano. Wybrano najnowsze znalezione wydanie dla każdej z pięciu kolekcji, nie przesądzając, czy istnieje późniejsze.

| Kolekcja | Strony źródłowe | Bajty | Drive ID | Make execution | Znaki odczytu |
|---|---:|---:|---|---|---:|
| Ardesia 2023 | 7 | 1871758 | 1sD-MA_Vuu2134J9U3Kr035gVEQ6-9FhE | 4a5f5638926344e38a9de1ab5c225d0f | 6924 |
| Basaltina 2025 | 8 | 1939709 | 1IUXRWLtPq3hj5F8BB2i4pHwWi7c3iX6- | c0841e62dacf4c5db5cec540ffe9d28b | 7546 |
| Chalon 2023 | 9 | 2063023 | 1v7cuogc7PzzTcyzjpIuBHlNfGRQcjnl8 | 21bcdd43bf944ae9a21f63cbb6ac0fa1 | 8189 |
| Pietre Etrusche 2024 | 9 | 1046494 | 1MmPmwxFiPT_UnGZtZXx8IziZN9NH3Pof | 7b53875745a74647a08cc441563311fe | 8298 |
| Titano 2023 | 7 | 1412057 | 1VD8EXPhAEcgaSEJV4pBMgGWJBPpCWLvq | 63cd052701ee4b29b800dd04ffb78093 | 6540 |

SHA-256 z metadanych Drive:
- Ardesia: b41fa2bad4ac3d0affbd7a4726d39ae1656e7869d4b1b08a4a852e250f64e31f
- Basaltina: b34a7e59a6272da4decf5120622e30fdc4327da294729ead5139f1b24a2a6cec
- Chalon: 8f31dbfb461e8a68b66bac0bac154090be64ed9e9f67348ac8f9e0af109d31ef
- Pietre Etrusche: 98dedbbeea80fb7f01c74d2143d57e61754beeb7e52d5108d4d16cd1f92a2162
- Titano: 637dcb43f22e251ceda0f958fcefc9d4840be7b03126e6c8cad0f0850cd3df74

Wszystkie pięć wykonań Make 9983437 success; 0 incomplete. Nazwy, MIME, wielkości, parent IDs, odczyt tekstu i tytuły potwierdzone. Cztery okładki źródłowe sprawdzono wizualnie; screenshot Titano dwukrotnie zwrócił błąd dostępności, choć odczyt PDF i link producenta działały. Nie renderowano kopii zapisanych na Drive ani nie porównano bajtowo z oryginałami. Sumy nowych plików różne od siebie; bez globalnej deduplikacji. Dwa wcześniejsze duplikaty Vogue System i Cercom Adobe pozostawiono; maksymalnie 298 unikatowych PDF przy tym założeniu.

GitHub: catalogues.csv 223 wpisy (commit dc94fa1f275a98e9a9160ff6b609b00bab95598e), collection_folders.csv 246 wpisów (commit ccab5ac82bc16d21bb72c8b7a187c0cd00856e5e).

## Dalszy zakres
70 PDF Casalgrande Padana nie oznacza pokrycia wszystkich 69 pozycji oficjalnego wykazu https://www.casalgrandepadana.it/prodotti; są też katalogi ogólne i dodatkowe wydania. Petra Brick opisano w katalogu Water Visions, który istnieje na Drive; nie potwierdzono osobnego PDF. Ponownie stwierdzono trzy foldery bez PDF Cotto Petrus: Spaccone, Rangers OUT, Galaxy OUT. Nie udokumentowano trwałej niedostępności brakujących katalogów. Potrzebne porównanie oficjalnych list, globalna deduplikacja oraz weryfikacja z oryginałami. Nie ogłaszać zakończenia.

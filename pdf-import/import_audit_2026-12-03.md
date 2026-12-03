# JURKO AI — audyt 3 grudnia 2026

**STATUS: NIEUKOŃCZONE.**

Ponownie przeliczono PDF w folderach głównych i bezpośrednich podfolderach wszystkich 11 producentów. Brak wskazanych dalszych stron i głębszych podfolderów w wynikach.

| Producent | PDF | Podfoldery |
|---|---:|---:|
| Atlas Concorde | 33 | 29 |
| Casalgrande Padana | 44 | 42 |
| CEDIR | 1 | 0 |
| Century | 19 | 17 |
| Ceramica Cielo | 13 | 11 |
| Ceramica Vogue | 13 | 12 |
| Cercom | 23 | 19 |
| Cerdomus | 38 | 34 |
| CIPA Gres | 4 | 0 |
| CIR | 25 | 23 |
| Cotto Petrus | 61 | 59 |
| **Razem** | **274** | **246** |

Przyrost +6 względem 2 grudnia. Trzy pliki już były na Drive na początku kontroli (udane wykonania Make z 3 grudnia), więc nie pobierano ich ponownie. Kolejne trzy pobrano w niniejszym audycie przez aktywny scenariusz Make 9983437, po sprawdzeniu pustego folderu, nazwy pliku i URL w rejestrze. Stan scenariusza pozostawiono bez zmian. Wszystkie sześć katalogów pochodzi z sekcji Catalogo na oficjalnych kartach Casalgrande Padana. Otworzono źródłowe PDF i sprawdzono ich okładki. W każdym docelowym folderze jest dokładnie jeden PDF o oczekiwanej nazwie, rozmiarze i MIME, zgodny z wynikiem Make; odczyt treści Drive potwierdził tytuł kolekcji.

| Kolekcja | Strony źródła | Bajty | Drive ID | Make execution | Znaki odczytu |
|---|---:|---:|---|---|---:|
| R-Evolution | 44 | 1626598 | 1HmzDGwZyMvFbZ353U-4ibeFdv6BAK50j | eec7ae7a36434d84a5211d4b44d88558 | 37587 |
| Beton | 36 | 1825524 | 1dyAxPM05TraJOukzBJUyVjbcvvzLq4kK | eb4af260509149a7bba4a36579ae3955 | 52692 |
| Spazio | 40 | 1568677 | 1Vw-Nlm60B3xHIGkJo0ndOkubdJY5Nxk5 | 88749e50444446459edad0a0b40e5ebf | 36896 |
| Limpha | 44 | 9346953 | 1fgflxoLgvhdTg0nmkXpvGyrfqVvBaRXL | d868057d8427499fad1a78bc842a9318 | 35162 |
| Macro | 44 | 2908568 | 1mWqLlNWkhceF5Wy_UZMTMj4JqI29tvUD | f2a1c3635c9b4fbaaca88612cb5f0d5b | 54697 |
| Le Ville | 48 | 8592942 | 1Ax1LnkdpNhYajA_6_HgM-BYvJnJQLyeZ | ba238d8f50fc42389ef565c88a935b08 | 55893 |

## Sumy SHA-256 zwrócone przez Drive

- R-Evolution: e8de84c3cb594dfe1c869d47c9a2c22ed658cd93de9a341f8de901b793b49232
- Beton: 0c423df433ae95fb9d28e5609cc44c903fddc7899d5a0d9cdbf24c77cfac0bf8
- Spazio: 6f2d5e16b277ad61ac0520edd3ba9eaed92ae6e04ea186045e1313e9419d722d
- Limpha: 70aa8b6e94e0998756499d53cfd8f01a5acd0cfafb6cabe6e8249bc7b392ec6d
- Macro: 7e7f03fef4e7e03d8bf3507ef789d6f543260631a7792e4fb4372d86c2eaabd9
- Le Ville: 6c01014819a3e7c5408f6a3d21f716f826e342e9397cc5ed32091b7a436d9008

Sumy różne dla sześciu plików. Nie porównano ze źródłowymi bajtami (bezpośrednie pobieranie w środowisku roboczym: błąd DNS). Okładki zweryfikowano na stronie producenta, nie przez renderowanie kopii Drive.

## Potwierdzone wcześniejsze duplikaty

- Ceramica Vogue: System, ID 1hRNPYqcbFiDNRoT3FoKbq8Joq8foU5yr i 1pCpqEKmEGuxR0xJyvT0ii7CHqLp4bS5j, identyczny SHA-256 66e4ba8e84551cfcebac5a2ef6d8f9ff1862a55c8e6b05407e49e1c3545aea5c.
- Cercom: Adobe, ID 1Njr0mOfj067n7jTq16yASPnzKyG0ME6L i 1cWELyFNTIMHgUB57EuUBI7C1VLT9iwKc, identyczny SHA-256 ca1f168455e248c49e57fa469caa763d596e3e3df6862dabf5da561f018ecc79.
- Nie usuwano istniejących plików, nie nadpisywano. Co najwyżej 272 unikatowe PDF w obecnej bibliotece; możliwe dalsze duplikaty.

## Otwarte braki

Cotto Petrus: nadal trzy puste foldery Spaccone, Rangers OUT, Galaxy OUT. Oficjalna [strona pobierania](https://www.cottopetrus.it/download/s5cb0a778) wymienia Spaccone i Rangers OUT w selektorze katalogów, lecz bez bezpośrednich URL widocznych w odczycie strony. Galaxy OUT nie występuje w odczytanej wersji selektora. Brak dowodu trwałej niedostępności. CEDIR nadal jeden archiwalny PDF bez potwierdzonego oficjalnego adresu. Konieczna dalsza kontrola oficjalnych bibliotek wszystkich 11 marek i sum kontrolnych.

Rejestry GitHub: catalogues.csv 197 wpisów (dodano 6 brakujących URL, commit 2f6a17731ffe598d1e6f559a37affc75f8d192b8); collection_folders.csv 221 wpisów (commit 47bddda7eb2ab884466d1f2539cc5e14a8a8fa92).

Nie ogłaszać zakończenia.

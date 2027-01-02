# nalegalu — polskie akty prawne i orzecznictwo

Polskie prawo w formacie Markdown — akty prawne z Dziennika Ustaw oraz powiązane orzecznictwo sądowe z bazy [SAOS](https://www.saos.org.pl/). Gotowe do użycia z narzędziami AI (Claude, ChatGPT, Obsidian, Cursor).

Więcej informacji: [nalegalu.org](https://nalegalu.org)

## Aktualizacja danych

<!-- Przy każdej publikacji przyrostowej zaktualizuj datę i sumę aktów ze wszystkich dziedzin w poniższej tabeli. -->
| Opublikowane akty | Ostatnia aktualizacja przyrostowa | Ostatni pełny przebieg |
|---:|:---:|:---:|
| **20 498** | 2027-01-02 | [2026-07-13](#statystyki-pełnego-przebiegu) |

[Szczegóły aktualizacji](#historia-aktualizacji) · [Akty według dziedzin](#dziedziny-prawa)

## Najczęściej cytowane akty prawne

Akty z największą liczbą powiązanych orzeczeń sądowych:

| Akt | Orzeczeń | Orzecznictwo |
|-----|---:|---|
| [Ustawa z dnia 17 listopada 1964 r. - Kodeks postępowania cywilnego.](prawo-cywilne/WDU19640430296/index.md) | 172 670 | [orzecznictwo.md](prawo-cywilne/WDU19640430296/orzecznictwo.md) |
| [Ustawa z dnia 23 kwietnia 1964 r. - Kodeks cywilny.](prawo-cywilne/WDU19640160093/index.md) | 115 421 | [orzecznictwo.md](prawo-cywilne/WDU19640160093/orzecznictwo.md) |
| [Ustawa z dnia 6 czerwca 1997 r. - Kodeks karny.](prawo-karne/WDU19970880553/index.md) | 43 484 | [orzecznictwo.md](prawo-karne/WDU19970880553/orzecznictwo.md) |
| [Ustawa z dnia 6 czerwca 1997 r. - Kodeks postępowania karnego.](prawo-karne/WDU19970890555/index.md) | 40 037 | [orzecznictwo.md](prawo-karne/WDU19970890555/orzecznictwo.md) |
| [Ustawa z dnia 17 grudnia 1998 r. o emeryturach i rentach z Funduszu Ub](inne/WDU19981621118/index.md) | 23 002 | [orzecznictwo.md](inne/WDU19981621118/orzecznictwo.md) |
| [Ustawa z dnia 26 czerwca 1974 r. Kodeks pracy.](prawo-pracy/WDU19740240141/index.md) | 21 756 | [orzecznictwo.md](prawo-pracy/WDU19740240141/orzecznictwo.md) |
| [Ustawa z dnia 13 października 1998 r. o systemie ubezpieczeń społeczny](inne/WDU19981370887/index.md) | 17 658 | [orzecznictwo.md](inne/WDU19981370887/orzecznictwo.md) |
| [Ustawa z dnia 28 lipca 2005 r. o kosztach sądowych w sprawach cywilnyc](inne/WDU20051671398/index.md) | 12 491 | [orzecznictwo.md](inne/WDU20051671398/orzecznictwo.md) |
| [Ustawa z dnia 14 czerwca 1960 r. Kodeks postępowania administracyjnego](prawo-administracyjne/WDU19600300168/index.md) | 9 172 | [orzecznictwo.md](prawo-administracyjne/WDU19600300168/orzecznictwo.md) |
| [Ustawa z dnia 29 sierpnia 1997 r. - Prawo bankowe.](prawo-bankowe/WDU19971400939/index.md) | 9 081 | [orzecznictwo.md](prawo-bankowe/WDU19971400939/orzecznictwo.md) |

## Orzecznictwo

Repozytorium zawiera kompaktowe indeksy orzecznictwa — łącznie **620 890** powiązań między orzeczeniami a aktami prawnymi.

Każdy akt prawny, na który powołują się orzeczenia, posiada plik `orzecznictwo.md` z listą cytujących orzeczeń pogrupowanych wg artykułu. Dla największych aktów (np. Kodeks cywilny) orzecznictwo jest podzielone na osobne pliki per artykuł.

Każde orzeczenie zawiera link do pełnego tekstu w serwisie [SAOS](https://www.saos.org.pl/).

## Jak korzystać

Najprostszy sposób: otwórz repozytorium w **Claude Cowork**, **Obsidian** lub **Cursor** — narzędzia te pozwalają AI przeszukiwać i analizować wszystkie pliki jednocześnie. Bez ręcznego kopiowania i wklejania.

**Przykład:** Wskaż folder nalegalu w Claude Cowork i zapytaj:

```
Jakie przesłanki odpowiedzialności deliktowej wynikają z art. 415 k.c.
w świetle najnowszego orzecznictwa SN? Podaj sygnatury z bazy.
```

Claude sam otworzy Kodeks cywilny, znajdzie art. 415, sprawdzi orzecznictwo i przygotuje analizę z konkretnymi sygnaturami.

## Historia aktualizacji

**2 stycznia 2027 r.** Dodano sześć ustaw z 2026 r. po porównaniu ich treści z PDF z ELI. Zbiór zawiera 20 498 aktów. W [wykazie do weryfikacji](WERYFIKACJA-2027-01-01.csv) pozostało 3 256 pozycji.

**1 stycznia 2027 r.** Zaktualizowano [Kodeks pracy](prawo-pracy/WDU19740240141/index.md) i [Kodeks postępowania cywilnego](prawo-cywilne/WDU19640430296/index.md) na podstawie tekstów ujednoliconych Sejmu. Dodano 54 akty, dla których ELI podaje tę datę jako dzień wejścia w życie. Dodano również [nowelizację dotyczącą VAT](prawo-podatkowe/WDU20260001745/index.md) z 6 listopada 2026 r. [Pozycje do sprawdzenia w ELI](WERYFIKACJA-2027-01-01.csv)

**31 grudnia 2026 r. · Aktualizacja częściowa** — nowe akty (159) i dwie zaktualizowane ustawy. Liczba aktów w repozytorium wynosiła po tej partii 20 437.

[Wykaz pozycji do sprawdzenia w ELI](WERYFIKACJA-2026-12-31.csv) obejmuje pominięte pozycje z tej partii i wcześniejsze wersje, w tym 347 aktów ze statusem wskazującym na uchylenie lub wygaśnięcie. Samo odnotowanie zmiany w ELI może dotyczyć wyłącznie metadanych. Przed użyciem sprawdź status aktu i termin wejścia w życie konkretnego przepisu w źródle.

Raporty zbiorcze, statystyki i wyniki testów poniżej dotyczą poprzedniego pełnego przebiegu z 13 lipca 2026 r.

## Dokumentacja

| Przewodnik | Opis |
|------------|------|
| [Jak korzystać z nalegalu](docs/jak-korzystac-z-nalegalu.md) | Kompletny przewodnik — od przeglądania na GitHubie do pracy z AI |
| [Konfiguracja Claude Cowork](docs/konfiguracja-claude-cowork.md) | Krok po kroku: instalacja, ustawienie projektu, instrukcje dla AI |
| [Biblioteka promptów](docs/prompty.md) | Gotowe prompty do analizy przepisów, orzecznictwa, pism procesowych |
| [Przewodnik pracy LLM](docs/przewodnik-llm.md) | Architektura bazy, system scoringu, strategie wyszukiwania |

## Dziedziny prawa

| Dziedzina | Aktów | Opis |
|-----------|------:|------|
| [Ochrona danych osobowych](prawo-ochrony-danych/README.md) | 8 | [Pełna lista aktów →](prawo-ochrony-danych/README.md) (2 z orzecznictwem) |
| [Prawo administracyjne](prawo-administracyjne/README.md) | 64 | [Pełna lista aktów →](prawo-administracyjne/README.md) (14 z orzecznictwem) |
| [Prawo bankowe](prawo-bankowe/README.md) | 28 | [Pełna lista aktów →](prawo-bankowe/README.md) (8 z orzecznictwem) |
| [Prawo budowlane](prawo-budowlane/README.md) | 44 | [Pełna lista aktów →](prawo-budowlane/README.md) (7 z orzecznictwem) |
| [Prawo cywilne](prawo-cywilne/README.md) | 139 | [Pełna lista aktów →](prawo-cywilne/README.md) (59 z orzecznictwem) |
| [Prawo energetyczne](prawo-energetyczne/README.md) | 35 | [Pełna lista aktów →](prawo-energetyczne/README.md) (8 z orzecznictwem) |
| [Prawo handlowe](prawo-handlowe/README.md) | 25 | [Pełna lista aktów →](prawo-handlowe/README.md) (8 z orzecznictwem) |
| [Prawo karne](prawo-karne/README.md) | 160 | [Pełna lista aktów →](prawo-karne/README.md) (53 z orzecznictwem) |
| [Prawo konstytucyjne](prawo-konstytucyjne/README.md) | 2 | [Pełna lista aktów →](prawo-konstytucyjne/README.md) |
| [Prawo morskie](prawo-morskie/README.md) | 7 | [Pełna lista aktów →](prawo-morskie/README.md) (2 z orzecznictwem) |
| [Prawo ochrony środowiska](prawo-ochrony-srodowiska/README.md) | 65 | [Pełna lista aktów →](prawo-ochrony-srodowiska/README.md) (9 z orzecznictwem) |
| [Prawo podatkowe](prawo-podatkowe/README.md) | 203 | [Pełna lista aktów →](prawo-podatkowe/README.md) (32 z orzecznictwem) |
| [Prawo pracy](prawo-pracy/README.md) | 63 | [Pełna lista aktów →](prawo-pracy/README.md) (26 z orzecznictwem) |
| [Prawo telekomunikacyjne](prawo-telekomunikacyjne/README.md) | 6 | [Pełna lista aktów →](prawo-telekomunikacyjne/README.md) (2 z orzecznictwem) |
| [Prawo upadłościowe](prawo-upadlosciowe/README.md) | 15 | [Pełna lista aktów →](prawo-upadlosciowe/README.md) (3 z orzecznictwem) |
| [Prawo zamówień publicznych](prawo-zamowien/README.md) | 17 | [Pełna lista aktów →](prawo-zamowien/README.md) (7 z orzecznictwem) |
| [Inne](inne/README.md) | 19617 | [Pełna lista aktów →](inne/README.md) (1204 z orzecznictwem) |

## Bramka jakości

Każdy akt przed publikacją przechodzi automatyczną kontrolę jakości. Dokumenty z wykrytymi problemami są blokowane do czasu naprawy.

| Kontrola | Opis | Próg |
|----------|------|------|
| CID font | Uszkodzone glify — plik PDF używa wewnętrznych identyfikatorów znaków zamiast tekstu | dowolne wystąpienie `(cid:N)` |
| Null bytes | Bajty zerowe w pliku wyjściowym | dowolne wystąpienie |
| Pusty dokument | Treść zbyt krótka po ekstrakcji | < 50 znaków |
| Struktura artykułów | Utrata treści lub znaczników w strukturze aktu — np. pusty artykuł `Art. N.`, znikające ustępy albo punkty | dowolna niespójność AST ↔ Markdown |
| PostScript CE | Pozostałości kodowania PostScript CE — zniekształcone polskie znaki diakrytyczne | 1 wzorzec |
| Mojibake | UTF-8 odczytane jako Latin-1 — ciągi typu `Ä\u0085`, `Ã³` | 3+ wystąpienia |
| Brak diakrytyków | Tekst prawny bez polskich znaków diakrytycznych (ą, ę, ś, ć...) | < 0.5% liter to diakrytyki (dla tekstów > 500 znaków) |
| Rozstrzelony tekst | Litery rozdzielone spacjami (artefakt OCR, np. `A r t 77`) | dowolna linia z > 30% jednoliterowych słów |
| Śmieci tabelaryczne | Linie z dużą ilością znaków pipe i slash — wynik ekstrakcji grafik i tabel z PDF | 3+ linie z > 25% tych znaków |
| Nagłówek PDF | Nagłówek `©Kancelaria Sejmu` przedostał się do treści | dowolne wystąpienie |
| Znacznik daty | Stopka z datą (np. `05/21/99`) na osobnej linii | dowolne wystąpienie |
| Powtórzenia | Ta sama linia (> 20 znaków) powtarza się wielokrotnie — prawdopodobnie nagłówek/stopka PDF | > 20 powtórzeń |

## Testy pełnego przebiegu z 13 lipca 2026 r.

**PASSED** — 422 tests — 422 passed, 0 failed, 0 errors, 33 skipped

[Raport z 13 lipca 2026 r., godz. 13:24 UTC](TEST_RESULTS.md)

<!-- STATS:START -->
## Statystyki pełnego przebiegu

Dane i wykres obejmują okres do 13 lipca 2026 r. [Bieżąca liczba aktów i daty aktualizacji](#aktualizacja-danych).

![Wzrost bazy aktów](docs/growth.svg)

| | Wartość |
|---|---:|
| Akty opublikowane do 13 lipca 2026 r. | **20 278** |
| Odrzucone (jakość) | 6,118 |
| Artykuły | 201,529 |
| Znaki treści | 596.9M |
| Śr. znaków/akt | 29,436 |
| Śr. artykułów/akt | 9.9 |

**Źródła danych:**

- PDF: 20,089 (99%)
- ELI HTML: 189 (1%)

*Odrzucone: 5 skanów bez OCR, 709 zablokowanych przez bramkę jakości, 6113 inne*

*Od 2026-05-18: +6,957 aktów*

<!-- STATS:END -->

## Zakres i ograniczenia

Repozytorium zawiera obowiązujące akty prawne z Dziennika Ustaw (teksty jednolite) oraz indeksy orzecznictwa sądowego z bazy SAOS. To nie jest oficjalne źródło prawa — jedynym autentycznym źródłem jest Dziennik Ustaw publikowany na isap.sejm.gov.pl.

## Licencja

Treść aktów prawnych jest wyłączona spod ochrony prawa autorskiego na mocy art. 4 ustawy o prawie autorskim i prawach pokrewnych. Struktura i metadane: [CC0 1.0 — Public Domain](LICENSE).

[Aktualizacja danych](#aktualizacja-danych) · [nalegalu](https://github.com/nalegaluorg/nalegalu) · [ISAP](https://isap.sejm.gov.pl) · [SAOS](https://www.saos.org.pl)

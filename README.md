# nalegalu — polskie akty prawne i orzecznictwo

Polskie prawo w formacie Markdown — akty prawne z Dziennika Ustaw oraz powiązane orzecznictwo sądowe z bazy [SAOS](https://www.saos.org.pl/). Gotowe do użycia z narzędziami AI (Claude, ChatGPT, Obsidian, Cursor).

Więcej informacji: [nalegalu.org](https://nalegalu.org)

## Najczęściej cytowane akty prawne

Akty z największą liczbą powiązanych orzeczeń sądowych:

| Akt | Orzeczeń | Orzecznictwo |
|-----|---:|---|
| [Ustawa z dnia 17 listopada 1964 r. - Kodeks postępowania cywilnego.](prawo-cywilne/WDU19640430296/index.md) | 172 670 | [orzecznictwo.md](prawo-cywilne/WDU19640430296/orzecznictwo.md) |
| [Ustawa z dnia 23 kwietnia 1964 r. - Kodeks cywilny.](prawo-cywilne/WDU19640160093/index.md) | 115 421 | [orzecznictwo.md](prawo-cywilne/WDU19640160093/orzecznictwo.md) |
| [Ustawa z dnia 17 grudnia 1998 r. o emeryturach i rentach z Funduszu Ub](inne/WDU19981621118/index.md) | 23 002 | [orzecznictwo.md](inne/WDU19981621118/orzecznictwo.md) |
| [Ustawa z dnia 13 października 1998 r. o systemie ubezpieczeń społeczny](inne/WDU19981370887/index.md) | 17 658 | [orzecznictwo.md](inne/WDU19981370887/orzecznictwo.md) |
| [Ustawa z dnia 28 lipca 2005 r. o kosztach sądowych w sprawach cywilnyc](inne/WDU20051671398/index.md) | 12 491 | [orzecznictwo.md](inne/WDU20051671398/orzecznictwo.md) |
| [Ustawa z dnia 14 czerwca 1960 r. Kodeks postępowania administracyjnego](prawo-administracyjne/WDU19600300168/index.md) | 9 172 | [orzecznictwo.md](prawo-administracyjne/WDU19600300168/orzecznictwo.md) |
| [Ustawa z dnia 29 sierpnia 1997 r. - Prawo bankowe.](prawo-bankowe/WDU19971400939/index.md) | 9 081 | [orzecznictwo.md](prawo-bankowe/WDU19971400939/orzecznictwo.md) |
| [Ustawa z dnia 23 czerwca 1973 r. o opłatach w sprawach karnych.](inne/WDU19730270152/index.md) | 8 560 | [orzecznictwo.md](inne/WDU19730270152/orzecznictwo.md) |
| [Ustawa z dnia 22 maja 2003 r. o ubezpieczeniach obowiązkowych, Ubezpie](inne/WDU20031241152/index.md) | 6 923 | [orzecznictwo.md](inne/WDU20031241152/orzecznictwo.md) |
| [Ustawa z dnia 25 lutego 1964 r. - Kodeks rodzinny i opiekuńczy.](prawo-cywilne/WDU19640090059/index.md) | 5 199 | [orzecznictwo.md](prawo-cywilne/WDU19640090059/orzecznictwo.md) |

## Orzecznictwo

Repozytorium zawiera kompaktowe indeksy orzecznictwa — łącznie **488 453** powiązań między orzeczeniami a aktami prawnymi.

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

## Aktualizacja danych

Dane aktualizują się automatycznie. Najnowszą wersję można pobrać jako [ZIP z zakładki Releases](https://github.com/nalegaluorg/nalegalu-public/releases).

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
| [Ochrona danych osobowych](prawo-ochrony-danych/README.md) | 8 | [Pełna lista aktów →](prawo-ochrony-danych/README.md) |
| [Prawo administracyjne](prawo-administracyjne/README.md) | 69 | [Pełna lista aktów →](prawo-administracyjne/README.md) (15 z orzecznictwem) |
| [Prawo bankowe](prawo-bankowe/README.md) | 30 | [Pełna lista aktów →](prawo-bankowe/README.md) (8 z orzecznictwem) |
| [Prawo budowlane](prawo-budowlane/README.md) | 47 | [Pełna lista aktów →](prawo-budowlane/README.md) (7 z orzecznictwem) |
| [Prawo cywilne](prawo-cywilne/README.md) | 142 | [Pełna lista aktów →](prawo-cywilne/README.md) (59 z orzecznictwem) |
| [Prawo energetyczne](prawo-energetyczne/README.md) | 36 | [Pełna lista aktów →](prawo-energetyczne/README.md) (8 z orzecznictwem) |
| [Prawo handlowe](prawo-handlowe/README.md) | 27 | [Pełna lista aktów →](prawo-handlowe/README.md) (8 z orzecznictwem) |
| [Prawo karne](prawo-karne/README.md) | 167 | [Pełna lista aktów →](prawo-karne/README.md) (5 z orzecznictwem) |
| [Prawo konstytucyjne](prawo-konstytucyjne/README.md) | 6 | [Pełna lista aktów →](prawo-konstytucyjne/README.md) |
| [Prawo morskie](prawo-morskie/README.md) | 7 | [Pełna lista aktów →](prawo-morskie/README.md) |
| [Prawo ochrony środowiska](prawo-ochrony-srodowiska/README.md) | 68 | [Pełna lista aktów →](prawo-ochrony-srodowiska/README.md) |
| [Prawo podatkowe](prawo-podatkowe/README.md) | 217 | [Pełna lista aktów →](prawo-podatkowe/README.md) |
| [Prawo pracy](prawo-pracy/README.md) | 61 | [Pełna lista aktów →](prawo-pracy/README.md) |
| [Prawo telekomunikacyjne](prawo-telekomunikacyjne/README.md) | 6 | [Pełna lista aktów →](prawo-telekomunikacyjne/README.md) |
| [Prawo upadłościowe](prawo-upadlosciowe/README.md) | 15 | [Pełna lista aktów →](prawo-upadlosciowe/README.md) |
| [Prawo zamówień publicznych](prawo-zamowien/README.md) | 19 | [Pełna lista aktów →](prawo-zamowien/README.md) |
| [Inne](inne/README.md) | 29900 | [Pełna lista aktów →](inne/README.md) (1207 z orzecznictwem) |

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

## Testy

**PASSED** — 428 tests — 428 passed, 0 failed, 0 errors, 33 skipped

Ostatni przebieg: 2026-07-13 15:42 UTC. Szczegóły: [TEST_RESULTS.md](TEST_RESULTS.md).

<!-- STATS:START -->
## Statystyki

![Wzrost bazy aktów](docs/growth.svg)

| | Wartość |
|---|---:|
| Opublikowane akty | **30,825** |
| Odrzucone (jakość) | 2,002 |
| Artykuły | 221,276 |
| Znaki treści | 742.4M |
| Śr. znaków/akt | 24,083 |
| Śr. artykułów/akt | 7.2 |

**Źródła danych:**

- PDF: 30,629 (99%)
- ELI HTML: 183 (1%)
- unknown: 13 (0%)

*Odrzucone: 150 skanów bez OCR, 1925 zablokowanych przez bramkę jakości, 1852 inne*

*Od 2026-05-18: +17,504 aktów*

*Ostatnia aktualizacja: 2026-12-20*
<!-- STATS:END -->

## Zakres i ograniczenia

Repozytorium zawiera obowiązujące akty prawne z Dziennika Ustaw (teksty jednolite) oraz indeksy orzecznictwa sądowego z bazy SAOS. To nie jest oficjalne źródło prawa — jedynym autentycznym źródłem jest Dziennik Ustaw publikowany na isap.sejm.gov.pl.

## Licencja

Treść aktów prawnych jest wyłączona spod ochrony prawa autorskiego na mocy art. 4 ustawy o prawie autorskim i prawach pokrewnych. Struktura i metadane: [CC0 1.0 — Public Domain](LICENSE).

*30825 aktów • wygenerowano automatycznie przez [nalegalu](https://github.com/nalegaluorg/nalegalu) • źródło danych: [ISAP](https://isap.sejm.gov.pl) + [SAOS](https://www.saos.org.pl) • aktualizacja: 2026-12-20*

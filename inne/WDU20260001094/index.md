---
title: Rozporządzenie Ministra Finansów i Gospodarki z dnia 6 sierpnia 2026 r. zmieniające rozporządzenie w sprawie ewidencji gruntów i budynków
address: WDU20260001094
eli: DU/2026/1094
publisher: DU
year: 2026
pos: 1094
act_type: Rozporządzenie
status: obowiązujący
domain: null
source: pdf
---

# RZECZYPOSPOLITEJ POLSKIEJ Poz. 11009944 ROZPORZĄDZENIE MINISTRA FINANSÓW I GOSPODARKI z dnia 6 sierpnia 2026 r.

| Pole | Wartość |
|---|---|
| Adres publikacyjny | Dz.U. 2026 poz. 1094 |
| ISAP | WDU20260001094 |
| Typ aktu | Rozporządzenie |
| Status | obowiązujący |
| W mocy | tak |
| Data ogłoszenia | 2026-08-06 |
| Data wydania | 2026-08-13 |
| Wejście w życie | 2026-08-28 |
| Ostatnia zmiana | 2026-10-26 |
| Źródło | [ISAP](https://isap.sejm.gov.pl/isap.nsf/DocDetails.xsp?id=WDU20260001094) · [PDF](https://api.sejm.gov.pl/eli/acts/DU/2026/1094/text.pdf) |

zmieniające rozporządzenie w sprawie ewidencji gruntów i budynków Na podstawie art. 26 ust. 2 ustawy z dnia 17 maja 1989 r. – Prawo geodezyjne i kartograficzne (Dz. U. z 2024 r.
poz. 1151 i 1824 oraz z 2025 r. poz. 1019, 1542 i 1792) zarządza się, co następuje:
§ 1. W rozporządzeniu Ministra Rozwoju, Pracy i Technologii z dnia 27 lipca 2021 r. w sprawie ewidencji gruntów i budynków (Dz. U. z 2024 r. poz. 219 i 1954) wprowadza się następujące zmiany:
1) w § 40 w ust. 11 wyrazy „lub wyciągów w postaci papierowej” zastępuje się wyrazami „oraz zarchiwizowanych plików GML w formacie kompresji ZIP udostępnianych w portalach internetowych, w szczególności w portalu danych w rozumieniu art. 2 pkt 13 ustawy z dnia 11 sierpnia 2021 r. o otwartych danych i ponownym wykorzystywaniu informacji sektora publicznego (Dz. U. z 2023 r. poz. 1524)”;
2) załącznik nr 9 do rozporządzenia otrzymuje brzmienie określone w załączniku nr 1 do niniejszego rozporządzenia;
3) załącznik nr 10 do rozporządzenia otrzymuje brzmienie określone w załączniku nr 2 do niniejszego rozporządzenia.
§ 2. Organ prowadzący rejestr cen nieruchomości dostosuje sposób udostępniania danych z rejestru cen nieruchomości do przepisów rozporządzenia zmienianego w § 1 w brzmieniu nadanym niniejszym rozporządzeniem do dnia 30 września 2026 r.
§ 3. Rozporządzenie wchodzi w życie po upływie 14 dni od dnia ogłoszenia.
Minister Finansów i Gospodarki: wz. M. Jaros Ministra Finansów i Gospodarki z dnia 6 sierpnia 2026 r. (poz.
…) Załącznik nr 1 SPECYFIKACJA SPECYFIKACJA POJĘCIOWEGO POJĘCIOWEGO MODELU MODELU DANYCH DANYCH REJESTRU REJESTRU CEN CEN NIERUCHOMOŚCI NIERUCHOMOŚCI (RCN) (RCN)
1. Model pojęciowy danych rejestru cen nieruchomości
2. Ograniczenia nałożone na atrybuty Klasa RCN_Nieruchomosc Ograniczenie: Nazwa: polePowierzchniNieruchomosciGruntowej Język naturalny: Atrybut pole powierzchni nieruchomości gruntowej jest sumą powierzchni działek będących przedmiotem transakcji.
Nazwa: cenaNieruchomosciBrutto Język naturalny: Cena nieruchomości brutto nie może być wyższa niż cena transakcji brutto, a także mniejsza niż suma cen brutto działek, budynków i lokali wchodzących w skład nieruchomości.
Klasa RCN_Dzialka Ograniczenie: Nazwa: wymagalnoscGeometria Język naturalny: Atrybut wymagany dla wszystkich działek:
1) które posiadają geometrię w bazie danych ewidencji gruntów i budynków,
2) dla których transakcja obejmująca działkę jest wykazywana w RCN po wejściu w życie niniejszego modelu danych RCN.
Klasa RCN_Budynek Ograniczenie: Nazwa: wymagalnoscGeometria Język naturalny: Atrybut wymagany dla wszystkich budynków:
1) które posiadają geometrię w bazie danych ewidencji gruntów i budynków,
2) dla których transakcja obejmująca budynek jest wykazywana w RCN po wejściu w życie niniejszego modelu danych RCN.
Klasa RCN_Lokal Ograniczenie: Nazwa: wymagalnoscGeoreferencja Język naturalny: Atrybut wymagany dla wszystkich lokali:
1) które są zlokalizowane w budynku, który posiada geometrię w bazie danych ewidencji gruntów i budynków,
2) dla których transakcja obejmująca lokal jest wykazywana w RCN po wejściu w życie niniejszego modelu danych RCN.
Dziennik Ustaw – 4 – Załącznik nr Poz. 2 1094 SPECYFIKACJA USŁUG SIECIOWYCH DOTYCZĄCYCH UDOSTĘPNIANIA DANYCH SPECYFIKACJA USŁUG Z REJESTRU SIECIOWYCH CEN DOTYCZĄCYCH NIERUCHOMOŚCI UDOSTĘPNIANIA DANYCH Z REJESTRU CEN NIERUCHOMOŚCI
1. Usługi publikujące dane dotyczące rejestru cen nieruchomości są zgodne ze standardem Web Map Service (WMS) i Web Feature Service (WFS).
2. Usługi publikują dane w podziale na warstwy i obiekty:
1) ziałki,
2) udynki,
3) okale.
3. Warstwy, o których mowa w pkt 2, prezentują lokalizację przestrzenną przedmiotów transakcji z rejestru cen nieruchomości zgodnie z geometrią określoną w schemacie aplikacyjnym w załączniku nr 9 do rozporządzenia Ministra Rozwoju, Pracy i Technologii z dnia 27 lipca 2021 r. w sprawie ewidencji gruntów i budynków (Dz. U. z 2024 r. poz. 219, z późn. zm.) oraz dane opisowe tych obiektów zwracane przez funkcję GetFeatureInfo (GFI).
4. Skala mapy jest rozumiana jako wartość ScaleDenominator stosowana w standardach Open Geospatial Consortium (OGC) i jest wyznaczana przy założeniu znormalizowanego rozmiaru piksela renderowania wynoszącego 0,28 mm, co odpowiada zależności: skala mapy = rozdzielczość mapy (metry na piksel) / 0,00028.
5. Szczegółową charakterystykę publikowanych warstw i stosowanych symboli graficznych określa tabela nr 1.
6. Zasady prezentacji warstw w zależności od skali generowanej mapy określa tabela nr 2.
7. Szczegółową charakterystykę parametrów funkcji GetMap usługi WMS określa tabela nr 3.
8. Podstawowe parametry funkcji GetFeatureInfo usługi WMS określa tabela nr 4, przy czym pozostałe parametry są tożsame z parametrami funkcji GetMap.
9. Zasady ogólne odpowiedzi GetFeatureInfo.
1) Funkcja GetFeatureInfo dla warstw: dzialki, budynki, lokale zwraca odpowiedź w formacie text/xml zgodnie ze schematem aplikacyjnym, z uwzględnieniem modelu określonego w tabelach nr 5–8.
2) Jeżeli identyfikacja wskazuje na więcej niż jeden obiekt, funkcja GetFeatureInfo zwraca wszystkie obiekty w ramach jednej odpowiedzi.
3) Elementy o krotności 0..* w modelu (np. DZI_PRZEZN_WMPZP, DZI_ADRES) w odpowiedzi GetFeatureInfo są przekazywane do postaci pojedynczego elementu (0..1), którego wartość jest listą wartości zakodowaną w postaci tekstowej.
10. Zasady zapisu adresu w odpowiedzi GetFeatureInfo.
1) W odpowiedzi GetFeatureInfo element adres występuje co najwyżej raz (0..1).
2) Jeżeli obiekt posiada więcej niż jeden adres, wszystkie adresy są przekazywane w jednej wartości elementu adres jako lista rozdzielona separatorem pionowym |.
3) Format pojedynczego adresu: – składowe adresu oddziela się średnikami, – składowe zapisuje się w postaci SKRÓT: Wartość, – dopuszcza się pomijanie składowych opcjonalnych, dla których brak wartości.
4) Skróty i znaczenie składowych: – MSC: miejscowość, – UL: ulica, – NR_PORZ: numer porządkowy.
5) Wzorzec zapisu wartości elementu adres (wyrażenie regularne): ^MSC:[^;<>|&"]+(?:;UL:[^;<>|&"]+)?(?:;NR_PORZ:[^;<>|&"]+)?(?:\|MSC:[^;<>|&"]+(?:;UL:[^;<>| &"]+)?(?:;NR_PORZ:[^;<>|&"]+)?)*$
11. Zasady zapisu przeznaczenia w MPZP w odpowiedzi GetFeatureInfo.
1) W odpowiedzi GetFeatureInfo element DZI_PRZEZN_WMPZP występuje co najwyżej raz (0..1).
2) Jeżeli dla działki występuje więcej niż jedno przeznaczenie w MPZP, wartości są przekazywane w jednej wartości elementu DZI_PRZEZN_WMPZP rozdzielone średnikiem.
3) Wzorzec zapisu wartości elementu DZI_PRZEZN_WMPZP: ^[A-Za-z]+(?:;[A-Za-z]+)*$
12. Wspólne dane zwracane dla obiektów DZIALKA, BUDYNEK i LOKAL określa tabela nr 5.
13. Funkcja GetFeatureInfo dla warstwy „dzialki” zwraca obiekt typu DZIALKA z atrybutami określonymi w tabeli nr 6.
14. Funkcja GetFeatureInfo dla warstwy „budynki” zwraca obiekt typu BUDYNEK z atrybutami określonymi w tabeli nr 7.
15. Funkcja GetFeatureInfo dla warstwy „lokale” zwraca obiekt typu LOKAL z atrybutami określonymi w tabeli nr 8.
16. Strukturę odpowiedzi GetFeatureInfo w formacie XML określa poniższy schemat aplikacyjny.
Struktura odpowiedzi GetFeature dla usługi WFS zawiera wszystkie elementy odpowiedzi GetFeatureInfo usługi WMS oraz jest uzupełniona o atrybut GEOMETRIA zawierający geometrię zwracanego obiektu w formacie GML.

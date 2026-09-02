# 8. Znane ograniczenia

Uczciwa lista tego, czego program **nie** potrafi, i dlaczego. Wszystko poniżej
wynika z jednego korzenia.

---

## Korzeń wszystkiego: nie da się odczytać pozycji tekstu wymiaru

`RadiusDimension` nie udostępnia przez API swojego położenia na rysunku:

- `ArcPoint1/2/3` opisują **łuk**, nie tekst — identyczne przy `Distance = 3`
  i `Distance = 88,7`
- brak jakiegokolwiek akcesora bounding boxa
- `GetRelatedObjects()` → 0 obiektów
- `GetDimensionSet()` rzuca wyjątkiem dla samodzielnego wymiaru R

Program ustawia `Distance` i **nie ma jak sprawdzić wyniku**. To nie jest
kwestia niedopracowania — takiej metody po prostu nie ma w API.

### To NIE jest konsekwencja: „`Distance` to nie odległość tekstu"

Przez pewien czas w tej dokumentacji stało, że `Distance` w ogóle nie
przekłada się na odległość tekstu i że nie da się tego skalibrować. **To było
błędne.** Przekłada się wprost — tylko jest w milimetrach **na papierze**, a
program zapisywał tam wartości policzone w modelu, więc wszystko było
przestrzelone o skalę rysunku.

Zmierzone „niewytłumaczalne" wyniki (`Distance = 49` → tekst ~200 mm,
`Distance = 23` → ~100 mm przy skali 1:5) to po prostu mnożnik 5.

Szczegóły: [Fakty o API → Distance jest w mm na PAPIERZE](3-API-Tekli).

Wniosek metodyczny: „tego nie da się ustalić" warto traktować jako hipotezę do
podważenia, a nie wynik. Tutaj kosztowało to kilka dni obchodzenia problemu,
którego nie było.

### Konsekwencja: znak „na zewnątrz" jest stałą w kodzie

`OutwardSign = -1.0` ustalono empirycznie (kilkanaście pomiarów na trzech
rysunkach, zawsze ten sam wynik). Gdyby na jakiejś wersji Tekli konwencja była
odwrotna, wszystkie wymiary poszłyby w złą stronę i trzeba by zmienić jedną
liczbę.

### Konsekwencja: zasięg sprawdzania kolizji jest przeszacowany

`LeaderCheckLengthFactor = 1,5` × rozmiar części. Wynika wprost z tego, że nie
wiemy, gdzie kończy się linia odniesienia. Skutek uboczny: teoretycznie może
odsunąć opis leżący dalej, niż sięga rzeczywisty wymiar. W praktyce
nieszkodliwe — odsunięcie jest prostopadłe i tylko o brakującą różnicę.

---

## Umieszczanie wewnątrz części

Wymiar zostaje w środku, gdy część **nie ma otworów**, krótszy wymiar
płaszczyzny przekracza `InsideMinShortFaceMm` (obecnie **60 mm**) i jest co
najmniej 3× większy od promienia, **oraz droga do środka nie przecina innej
linii wymiarowej**.

To ostatnie sprawdzenie jest właściwym zabezpieczeniem. Progi rozmiarowe są
tylko zgrubnym filtrem — dawniej `InsideMinShortFaceMm` musiał wynosić 120 mm,
ale wyłącznie dlatego, że `Distance` było zapisywane w złych jednostkach i
tekst przelatywał pięciokrotnie za daleko. Po poprawce jednostek próg przestał
być tą linią obrony.

Sprawdzone: blacha 141 × 538 bez otworów trzyma tekst realnie w środku, przy
narożnikach, z krótkimi leaderami. Blacha 66 × 181 (bez otworów, przechodząca
progi) jest odrzucana przez test przecięcia i tekst idzie na zewnątrz — bo
linia odniesienia z górnego narożnika wychodziłaby dolną krawędzią prosto w
wymiar długości.

## Za otwór uznajemy tylko wycięcie okrągłe

`HoleCount = GetBolts() + RoundCutCount`. Wycięcie liczy się jako otwór
**tylko** wtedy, gdy jest to `BOOLEAN_CUT`, a część operacyjna ma profil
okrągły — patrz `IsRoundHoleCut` i [Fakty o API](3-API-Tekli).

> **Historia:** do v1.3 liczyły się **wszystkie** operacje boole'owskie, więc
> blacha ze ściętym narożnikiem albo wcięciem wychodziła jako „ma otwory" i
> tekst leciał na zewnątrz, choć w środku było pusto. Naprawione w **v1.4**,
> sprawdzone na rysunku `[31202]` (blacha `BL5` 100 × 200, dwa ścięcia `BL210`,
> zero śrub) — log pokazuje `wycięcia: 2 (okrągłych: 0)`, a tekst zostaje w
> środku.

**Co zostaje niedoskonałe.** Kryterium jest oparte na *nazwie profilu*, nie na
faktycznej geometrii wycięcia, więc:

- **otwór podłużny (owalny) wycięty blachą** nie policzy się jako otwór —
  profil będzie `BL…`. Tekst może wtedy wylądować na takim otworze. W modelach,
  na których pracowano, otwory podłużne robi się śrubą z tolerancją
  (`GetBolts()`), więc przypadek nie wystąpił.
- **profil o nazwie własnej** zaczynającej się od `D`/`RD`/`RO`/`O` i cyfry
  zostanie fałszywie uznany za okrągły. Nazwa musiałaby być bardzo nietypowa.

Log podaje jedno i drugie (`wycięcia: N (okrągłych: M)`), więc rozjazd widać od
razu — patrz [Diagnostyka](7-Diagnostyka).

---

## Założenia geometryczne

- ~~**Widok nieobrócony.**~~ **Sprawdzone — to nie jest problem.** Tekla podaje
  punkty obiektów rysunkowych **już w układzie współrzędnych widoku**, a cała
  matematyka programu jest 2D (`Z` ignorowane w `CircumCenter`). Obrót widoku
  obraca razem z nim `ArcPoint1/2/3`, więc wynik wychodzi identyczny.
- ~~**Zaokrąglenie wypukłe.**~~ **Obsłużone od v1.5** — `CollectRoundingShapes`
  rozpoznaje wcięcia i odwraca im kierunek. Patrz
  [Algorytm](2-Algorytm#wkl%C4%99s%C5%82e-czy-wypuk%C5%82e).
- **Jedna część na rysunek.** `GetPartFacts` bierze maksimum z części w widoku.
  Na rysunku zestawczym z wieloma częściami wynik będzie mieszanką. W praktyce
  **nie zdążyło zaszkodzić**: sprawdzony rysunek zestawczy `[231517]` (23 obiekty
  modelu, 7 widoków, 20 zestawów wymiarowych) **nie ma ani jednego wymiaru R** —
  promienie opisywane są na rysunkach pojedynczych części. Zanim ktoś będzie to
  naprawiał, warto najpierw znaleźć zestawczy, który faktycznie ma wymiary `R`.
- ~~**Bryła z modelu ≠ obrys w widoku.**~~ **Obsłużone od v1.7** — dla blachy
  leżącej skośnie rozmiar płaszczyzny liczony jest z konturu. Patrz
  [Algorytm](2-Algorytm#2b-dane-cz%C4%99%C5%9Bci-z-modelu).
- **Blacha przycięta ma kontur większy niż bryłę.** `Contour` opisuje blachę
  **przed** operacjami boole'owskimi, `GetSolid()` **po** nich. Dla blachy
  przyciętej kontur zawyża (zmierzone na `[31609]` `BL30`: kontur 295 mm, bryła
  256 mm). Dlatego kontur bierzemy **tylko** dla blach skośnych, gdzie bryła
  jest bezużyteczna — te dwa źródła nie zastępują się wzajemnie.

---

## Sąsiedni widok na arkuszu nie jest przeszkodą

Program zna tylko widok, w którym siedzi wymiar. Bounding boxy pozostałych
widoków (`ViewBase.GetAxisAlignedBoundingBox()`, mm na papierze) **nie są**
brane pod uwagę, więc tekst wypchnięty daleko może teoretycznie wylądować na
sąsiednim widoku.

Objawiło się to raz, na `[31339]`, i miało inną przyczynę — odwrócony kierunek
przy wcięciu, naprawiony w v1.5. Po tej poprawce przypadek nie wystąpił, więc
zabezpieczenie **nie** zostało dodane: nie ma czym go zweryfikować, a nowa
logika przycinania bez przypadku testowego to ryzyko regresji.

Gdyby kiedyś wystąpiło, przeliczanie na arkusz jest już ustalone i sprawdzone:

```
punkt_na_arkuszu = view.Origin + punkt_w_widoku / skala
```

Zweryfikowane na czterech łukach `[31339]` — wszystkie wypadły w bboxie swojego
widoku. Reszta to przycięcie odległości do miejsca, w którym promień wchodzi w
bbox obcego widoku.

---

## Czego program świadomie nie robi

| Nie robi | Dlaczego |
|---|---|
| Nie czyta ekranu, nie analizuje pikseli | Wymaganie: tylko API. Wcześniejsze podejście oparte na obrazie działało, ale zostało usunięte. |
| Nie ma własnego „Cofnij" | **Ctrl+Z** w Tekli. Wcześniejsza blokada przycisku psuła pracę, bo Tekla nie zgłasza zdarzenia przy Ctrl+Z. |
| Nie iteruje, nie sprawdza wyniku | Nie ma czym sprawdzić (patrz wyżej). Wszystko liczone jednym rachunkiem. |
| Nie ma pól konfiguracyjnych w UI | Wymaganie: jedno kliknięcie, bez podawania zmiennych. Regulacja przez stałe w kodzie. |
| Nie zapamiętuje stanu między kliknięciami | Ponowne przesunięcie jest nieszkodliwe — liczy od nowa z tych samych danych. |

---

## Otwarte pytania dla następnej osoby

1. Czy istnieje sposób odczytania pozycji tekstu wymiaru R? Sprawdzone i
   wyczerpane: `ArcPoint*`, bounding boxy, `GetRelatedObjects`,
   `GetDimensionSet`. Może pomogłoby `DrawingObjectSelector` albo `Picker`,
   albo eksport rysunku do DWG i odczyt z niego.
2. Czy da się odtworzyć obrys części w przestrzeni widoku z
   `StraightDimension.StartPoint/EndPoint`? Te punkty leżą **na części** i są
   w tych samych współrzędnych co `ArcPoint*`. Pozwoliłoby to sprawdzać, czy
   punkt jest w obrysie, bez czytania ekranu.
3. Jak zachowuje się to wszystko przy widoku obróconym i przy wcięciu
   wklęsłym?

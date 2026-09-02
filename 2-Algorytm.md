# 2. Jak to działa — algorytm

Ta strona opisuje krok po kroku, co program robi po kliknięciu przycisku.

**Dwie zasady, które warto mieć z tyłu głowy przy czytaniu:**

1. **Tylko dane z API.** Żadnych zrzutów ekranu, żadnej analizy pikseli.
   Wszystko wynika ze współrzędnych obiektów na rysunku i danych części z
   modelu.
2. **Jedno wyliczenie, bez prób.** Program nie przesuwa wymiaru „na próbę",
   nie sprawdza wyniku i nie poprawia. Liczy raz i zapisuje. Dlatego efekt jest
   natychmiastowy — a także dlatego, że sprawdzić i tak nie ma czym
   ([Ograniczenia](8-Ograniczenia)).

---

## Przepływ w skrócie

```
   KLIKNIĘCIE
       │
       ├─ ETAP 1 ─ dociągnij opisy otworów bliżej elementu
       │           (automat Tekli, ciasny zakres 10-60 mm)
       │           → CommitChanges
       │
       ├─ zbierz PRZESZKODY: linie wymiarowe z widoku
       │           (raz, bo nie zmieniają się później)
       │
       ├─ ETAP 2 ─ dla każdego wymiaru R:
       │             a) geometria łuku       → środek, promień, kierunek
       │             b) dane części z modelu → rozmiar, liczba otworów
       │             c) decyzja              → wewnątrz czy na zewnątrz
       │             d) odległość            → ile i w którą stronę
       │           ⇓ wszystkie plany policzone
       │             e) WYRÓWNAJ wymiary idące w tę samą stronę
       │             f) zapisz (Modify)
       │           → CommitChanges
       │
       └─ ETAP 3 ─ odsuń opisy leżące na linii odniesienia wymiaru
                   → CommitChanges
```

Trzy etapy, trzy zapisy. Kolejność nie jest przypadkowa — uzasadnienie przy
każdym z nich.

---

## Etap 1 — dociągnięcie opisów

### Problem

Opisy otworów (`Mark`, np. `1*Ø13`) mają domyślnie `MaximalDistance = 0`, co w
Tekli znaczy **bez limitu**. Szukając wolnego miejsca, Tekla potrafi wyrzucić
opis bardzo daleko od otworu, który opisuje.

### Rozwiązanie

Jedno ustawienie na opis — dalej pozwalamy Tekli wybrać miejsce (sama unika
kolizji), ale w ciasnym zakresie:

```csharp
attrs.PlacingAttributes = new PlacingAttributes(
    false,                                   // IsFixed = false → tryb auto
    new PlacingDistanceAttributes(
        MarkSearchMarginMm    / scale,        // 15 mm na papierze
        MarkMinimalDistanceMm / scale,        // 10 mm
        MarkMaximalDistanceMm / scale),       // 60 mm  ← tu jest sedno
    attrs.PlacingAttributes.PlacingQuarter);
```

> **Dlaczego dzielenie przez `scale`:** te parametry są w jednostkach **modelu**,
> a wartości w kodzie zapisane są w mm **na papierze**. Patrz
> [Jednostki](3-API-Tekli).

### Dlaczego to jest PIERWSZE

Opisy trzeba dociągnąć, zanim liczymy cokolwiek innego. Etap 3 sprawdza, czy
opis nie leży na linii odniesienia wymiaru — gdyby opisy wisiały jeszcze
daleko, liczyłby kolizje dla pozycji, które za chwilę się zmienią.

---

## Przeszkody — zbierane raz

Zanim ruszymy wymiary, czytamy z widoku **linie wymiarowe**. Będą potrzebne w
dwóch miejscach: żeby nie wpuścić tekstu do środka części, jeśli droga tam
przecina inny wymiar, i żeby nie odsunąć opisu prosto na linię wymiarową.

Linie wymiarów prostych nie zmieniają się przy rozstawianiu wymiarów R, więc
jeden odczyt na starcie wystarcza.

### Skąd biorą się współrzędne linii

`StraightDimension.StartPoint/EndPoint` to punkty leżące **na części** — dla
blachy 175 × 168 wychodzą punkty typu `(0, −64)`, `(174.7, −84)`. Sama linia
wymiarowa jest odsunięta od nich **prostopadle** o `Distance` zestawu:

```
     StartPoint o---------------o EndPoint     <- punkty NA CZESCI
                                                  (to zwraca API)
                    |  Distance zestawu
                    v
     o---------------------------o             <- linia wymiarowa
                                                  (to liczymy)
```

Stronę odsunięcia wybieramy tak, żeby linia wypadła **dalej od środka
części** — to zwykła konwencja rysunkowa. Środek przybliżamy średnią
wszystkich punktów pomiarowych.

> ⚠️ Odsunięcie bierzemy z `StraightDimensionSet.Distance`, **nie** z `Distance`
> pojedynczych wymiarów w łańcuchu — tam ta wartość znaczy coś innego (na
> blachy 175 mm dawała 196 mm, bliżej długości mierzonego odcinka niż
> odsunięcia).

---

## Etap 2 — położenie wymiaru R

### 2a. Geometria łuku

`RadiusDimension` daje trzy punkty leżące na łuku: `ArcPoint1/2/3`, w
jednostkach **modelu**. Z nich liczymy środek okręgu wzorem na
**circumcenter**:

```
d  = 2*( ax*(by-cy) + bx*(cy-ay) + cx*(ay-by) )
ux = ( (ax^2+ay^2)(by-cy) + (bx^2+by^2)(cy-ay) + (cx^2+cy^2)(ay-by) ) / d
uy = ( (ax^2+ay^2)(cx-bx) + (bx^2+by^2)(ax-cx) + (cx^2+cy^2)(bx-ax) ) / d
```

Promień to odległość środka od któregokolwiek z punktów.

> **Sprawdzone:** dla wymiaru opisanego na rysunku jako `R20` wychodzi dokładnie
> 20,000. Ta ścieżka jest wiarygodna.

Kierunek **na zewnątrz** to wektor od środka przez łuk:

```
          o  ArcPoint2
         /|
        / |   dir = normalize(ArcPoint2 - srodek)
       /  v
      o  srodek okregu        <- przy wypuklym narozniku lezy
    material                     PO STRONIE MATERIALU
```

Dla wypukłego zaokrąglenia narożnika (typowy przypadek) środek leży po stronie
materiału, więc ten kierunek wychodzi z części. Czysta geometria — nic tu nie
zależy od tego, co widać na ekranie.

### 2b. Dane części z modelu

Rysunkowy `Part` nie ma **żadnych** danych geometrycznych. Trzeba zejść do
modelu:

```
Part (rysunek) -> .ModelIdentifier -> Model.SelectModelObject(id)
               -> Tekla.Structures.Model.Part
                    +- GetSolid()     -> MinimumPoint / MaximumPoint
                    +- GetBolts()     -> sruby (stad opisy "1*O13")
                    +- GetBooleans()  -> wyciecia (filtrowane: tylko okragle)
```

Z trzech wymiarów bryły **odrzucamy najmniejszy** — to grubość blachy i nic nie
mówi o tym, ile jest miejsca na rysunku. Zostają dwa wymiary widocznej
płaszczyzny.

| Bryła z modelu | Grubość (odrzucona) | `FaceShortMm` | `FaceLongMm` |
|---|---|---|---|
| `10 × 65,5 × 180,8` | 10 | 65,5 | 180,8 |
| `174,8 × 10 × 168` | 10 | 168 | 174,8 |
| `141,3 × 20 × 538` | 20 | 141,3 | 538 |

#### ⚠️ Blacha skośna — bryła kłamie

Bounding box jest wyrównany do osi **globalnych**, więc reguła „odrzuć
najmniejszy wymiar" działa tylko dopóki część leży równolegle do tych osi.
Blacha przechylona daje box rozdmuchany w każdym kierunku:

```
   blacha BL15 przechylona o ~43 stopnie

        bounding box wyrownany do osi
     +-----------------------------+
     |            /\               |     bbox:  145 x 260 x 246
     |          /    \             |     "grubosc" = 145  (!!)
     |        /        \           |     FaceShort = 246
     |      /  blacha    \         |
     |    /       15mm     \       |     realnie: 145 x 343
     |  /                    \     |
     +-----------------------------+
```

Dla takiej części rozmiar liczymy z **konturu**, w jego własnej płaszczyźnie:

```
ContourPlate.Contour.ContourPoints
    -> normalna plaszczyzny (iloczyn wektorowy dwoch krawedzi)
    -> jesli normalna NIE jest rownolegla do osi -> czesc jest skosna
    -> obracajace sie suwmiarki po krawedziach obrysu -> najmniejsza szerokosc
```

**Najmniejsza szerokość**, nie bounding box obrysu — bo to ona ogranicza, czy
tekst zmieści się w materiale. Dla wielokąta wypukłego kierunek najmniejszej
szerokości jest zawsze prostopadły do którejś krawędzi, więc wystarczy
sprawdzić krawędzie.

**Tylko dla blach skośnych.** Żadne z dwóch źródeł nie jest lepsze zawsze:

| Źródło | Zaleta | Wada |
|---|---|---|
| `GetSolid()` | jest **po** wycięciach → realny obrys | wyrównana do osi globalnych → bezużyteczna przy przechyleniu |
| `Contour` | zawsze we własnej płaszczyźnie → odporny na przechylenie | opisuje blachę **przed** wycięciami → dla przyciętej zawyża |

Zmierzone na wszystkich **125** blachach w modelu, które mają wymiar `R`:

| | Blach |
|---|---|
| oba sposoby zgodne w granicach 1 mm | 121 |
| skośne — bryła zawyża o ~100 mm (`[11227]`, `[11178]`, `[1.1178]`) | 3 |
| przycięta — kontur zawyża (`[31609]`, 256 → 295) | 1 |
| **zmienia decyzję wewnątrz / na zewnątrz** | **0** |

Warunek na skośność bierze kontur dokładnie tam, gdzie bryła jest bezużyteczna,
i nie rusza pozostałych 122 przypadków. Blacha przycięta nie potrzebuje osobnego
wyjątku — sama wypada z warunku.

### 2c. Wklęsłe czy wypukłe — w którą stronę jest „na zewnątrz"

To decyduje o **znaku** `Distance`, a znak decyduje, po której stronie łuku
Tekla postawi tekst. Dla łuku wypukłego i wklęsłego „poza częścią" to **dwie
przeciwne strony**:

```
      WYPUKLY narozek                 WKLESLE wciecie
      (srodek W MATERIALE)            (srodek W PUSTCE)

           tekst                      #########|#########
             ^                        #########|#########
            /                         ########/
        ___/                          ______/   .srodek
       |   .srodek                                |
       |########                                  v
       |########                                tekst

   srodek->luk WYCHODZI z czesci     srodek->luk WCHODZI w czesc
```

Do v1.4 program zakładał wypukłość zawsze. Skutek na wcięciu: tekst
przelatywał przez całą blachę, a na arkuszu z kilkoma widokami lądował **na
sąsiednim widoku** (zmierzone na `[31339]`).

#### Jak to rozpoznajemy

API **nie mówi**, do którego narożnika należy dany wymiar R —
`RadiusDimension` zna tylko trzy punkty łuku. Trzeba więc zejść do konturu w
modelu:

```
ContourPlate.Contour.ContourPoints
    +- ContourPoint.Chamfer.Type   -> CHAMFER_ROUNDING / _ARC / _ARC_POINT
    +- ContourPoint.Chamfer.X      -> promien zaokraglenia
```

Dla każdego zaokrąglonego wierzchołka:

1. Rzutujemy kontur na jego własną płaszczyznę — odrzucamy oś o najmniejszym
   rozrzucie (to grubość).
2. Wyznaczamy orientację wielokąta **wzorem sznurowkowym** (znak podwojonego
   pola).
3. W wierzchołku bierzemy **iloczyn wektorowy** krawędzi wchodzącej i
   wychodzącej. Znak zgodny z orientacją = **wypukły**, przeciwny = **wklęsły**.

Wynik zapisujemy **pod kluczem promienia** (`ShapeByRadius`, w dziesiątych
milimetra), bo promień to jedyny łącznik między wymiarem na rysunku a
narożnikiem w modelu. Gdy ten sam promień występuje i jako wypukły, i jako
wklęsły — zapisujemy `0` i traktujemy jak wypukły, czyli zachowanie sprzed
v1.5.

#### Co się zmienia dla łuku wklęsłego

| | wypukły | wklęsły |
|---|---|---|
| Kierunek tekstu | środek→łuk | **odwrotnie** |
| Znak `Distance` | ujemny | **dodatni** |
| Wariant „wewnątrz części" | dozwolony | **zabroniony** — przy wcięciu nie ma żadnego „wewnątrz" |

W logu widać to wprost:

```
promień łuku 5mm (łuk WKLĘSŁY - kierunek odwrócony)
```

#### Dowód, że kryterium jest właściwe

Na `[31339]` człowiek ułożył wszystkie cztery wymiary ręcznie, a potem
porównaliśmy jego znaki z wynikiem testu wypukłości:

| Wierzchołek w modelu | Promień | Test | `Distance` ustawiony ręcznie |
|---|---|---|---|
| 1 | 5 | WKLĘSŁY | **+34,75** ✔ |
| 6 | 5 | WKLĘSŁY | **+33,36** ✔ |
| 3 | 20 | WYPUKŁY | **−21,13** ✔ |
| 4 | 20 | WYPUKŁY | **−24,09** ✔ |

**4 na 4.** To także ustaliło semantykę znaku, której nie ma w dokumentacji
Tekli: `Distance` **ujemny** wysyła tekst w kierunku środek→łuk, dodatni w
przeciwnym.

---

### 2c-bis. Decyzja: wewnątrz czy na zewnątrz

Tekst zostaje **wewnątrz** części, gdy spełnione są **wszystkie trzy** warunki:

```csharp
// 1. brak otworow
// 2. jest miejsce w plaszczyznie
bool roomInside = facts.FaceShortMm >= radius * InsideRoomRadiusFactor  // >= 3x promien
               && facts.FaceShortMm >= InsideMinShortFaceMm;            // >= 60 mm
bool insideAllowed = facts.HoleCount == 0 && roomInside;

// 3. droga do srodka nie przecina innego wymiaru
if (insideAllowed && CrossesAnySegment(insideRay, obstacles))
{
    insideAllowed = false;
}
```

**Warunek 1 — brak otworów.** Jakikolwiek otwór oznacza, że w środku jest coś,
co wymiar mógłby zasłonić.

Za otwory liczą się **śruby** (`GetBolts()`) oraz **wycięcia okrągłe**. Nie
każde wycięcie jest otworem: `GetBooleans()` zwraca też ścięcia narożników i
wcięcia, a te niczego w środku nie zajmują. Wycięcie liczy się dopiero wtedy,
gdy jest to `BOOLEAN_CUT`, a jego część operacyjna ma profil okrągły
(`RD`/`RO`/`D`/`O` i cyfra) — szczegóły i dane z modelu w
[Faktach o API](3-API-Tekli).

```
        blacha 100 x 200, dwa sciecia narozników BL210, zero srub
        ______________________
       /                      \        GetBooleans() -> 2
      /   R8                   \       z tego okraglych -> 0
     |          . R8            |      => HoleCount = 0 -> tekst MOZE byc w srodku
     |                          |
      \                        /       do v1.3: HoleCount = 2 -> tekst leciał
       \______________________ /       na zewnatrz bez potrzeby
```

**Warunek 2 — jest miejsce.** Decyduje **krótszy** wymiar płaszczyzny, bo to on
ogranicza, czy tekst się zmieści. Nie największy wymiar bryły: blacha
65,5 × 180,8 bez otworów była przez to wyrzucana na zewnątrz, choć miejsca było
dość.

**Warunek 3 — droga jest wolna.** To najważniejsze sprawdzenie i historycznie
ostatnie dodane. Same warunki rozmiarowe nie wyłapują takiego przypadku:

```
      R13.50                       <- tekst wyladowal TU
         \
   +------\-------------+
   |       \            |          <- blacha 66 x 181, bez otworow,
   +--------\-----------+             przechodzi oba progi rozmiarowe
             \
   |----------X---------|  181     <- ...a linia odniesienia wychodzi
                                      dolna krawedzia PROSTO W WYMIAR
```

Linia odniesienia biegnie z górnego narożnika na skos przez materiał i wychodzi
dolną krawędzią. Test przecięcia odcinków (znaki iloczynów wektorowych) łapie
to niezależnie od tego, jak ustawione są progi rozmiarowe.

### 2d. Odległość od łuku

**Wewnątrz** — ułamek krótszego wymiaru płaszczyzny, żeby tekst nie wyszedł
obrysem po przeciwnej stronie:

```csharp
distanceModel = facts.FaceShortMm * InsideFraction;   // 0,35 x krotszy wymiar
```

**Na zewnątrz** — tuż za tym, dokąd sięga opis elementu:

```csharp
double reachModel = OutermostDimensionReach(arcPoint, dir, corridor, obstacles);

distanceModel = reachModel > 0
    ? reachModel + OutsideClearancePaperMm * scale    // 14 mm na papierze za linia
    : OutsideFallbackPaperMm * scale;                 // gdy nic nie ma w tym kierunku
```

`OutermostDimensionReach` rzutuje końce linii wymiarowych na kierunek „na
zewnątrz" i bierze największą wartość — ale tylko dla linii leżących w
**korytarzu** wokół leadera, bo linie z drugiego końca części nie dotyczą tego
wymiaru:

```
             |  korytarz  |
             |            |
    ---------------------------      <- ta linia SIE LICZY (w korytarzu)
             |     ^      |
   ----------+-----+------+-----     <- ta tez
             |     |      |
       +-----+-----+------+----+
       |     luk o             |     <- rzutujemy od punktu na luku
       +-----------------------+
  ---------------------------------  <- ta NIE (poza korytarzem)
```

> **Dlaczego nie ułamek rozmiaru części:** to, jak daleko trzeba odejść, zależy
> od tego, dokąd sięga opis, a nie od tego, jak duża jest blacha. Ułamek
> rozmiaru (0,10 × 175 mm) dawał 3,5 mm na papierze — tekst siadał na konturze.

> **Uwaga o kierunku pomiaru.** Prześwit jest dodawany **wzdłuż promienia**, a
> promień narożnika biegnie pod 45°, więc prostopadle do linii wymiarowej
> zostaje z niego tylko `cos(45°) ≈ 71%`. Stąd `14 mm`, a nie `8 mm` — patrz
> [Parametry](5-Parametry#dlaczego-14-a-nie-8).

⚠️ **Odległości NIE liczy się od surowych punktów pomiarowych.**
`StraightDimension.StartPoint/EndPoint` leżą **na części**, a sama linia
wymiarowa jest odsunięta o `set.Distance` — `CollectDimensionLines` dodaje to
odsunięcie. Na `[31339]` zestaw nr 1 ma `Distance = 175,25`, więc jego linia
leży **193 mm** od łuku `R5`, choć punkty pomiarowe są znacznie bliżej. Kto by
o tym zapomniał, dostanie tekst wymiaru na łańcuchu wymiarowym.

### 2e. Wyrównanie wymiarów idących w tę samą stronę

Bez tego każdy wymiar ląduje na własnej wysokości i rysunek wygląda niechlujnie:

```
   PRZED                            PO

   R13.50                           R13.50    R13.50   <- ta sama wysokosc
      \           R13.50               \        /
       \           /                    \      /
   +----\---------/---+            +-----\----/-----+
   |     \       /    |            |      \  /      |
   +------------------+            +----------------+
```

Jak to działa:

1. Plany grupowane po **dominującym kierunku** tekstu — góra, dół, lewo, prawo
   (bierzemy większą składową wektora kierunku, `GroupKey`).

   ⚠️ **Remis musi być rozstrzygany jawnie.** Zaokrąglony narożnik blachy daje
   kierunek dokładnie pod **45°**, więc `|DirX|` i `|DirY|` są sobie równe z
   dokładnością do szumu zmiennoprzecinkowego. Do v1.4 decydowało zwykłe
   `Math.Abs(DirY) >= Math.Abs(DirX)`, czyli **przypadek**: ten sam rysunek raz
   dawał dwie grupy po dwa wymiary (wyrównanie działało), a raz cztery grupy po
   jednym (nie działało nic). Od v1.5 remis idzie na stronę **pionu**
   (`DiagonalTieTolerance = 0.999`) — bo łańcuchy wymiarowe biegną nad i pod
   częścią, więc widać wspólną **wysokość**. Człowiek układający `[31339]`
   ręcznie zrobił dokładnie tak samo: pary miały zgodne `Y`, nie `X`.
2. W grupie „góra"/„dół" wyrównujemy współrzędną **Y** tekstów, w grupie
   „lewo"/„prawo" współrzędną **X**.
3. Docelową wartością jest ta **najdalsza** w grupie.

```csharp
double needed = (target - origin) / component;
if (needed > p.DistanceModel)       // NIGDY nie skracamy
{
    p.DistanceModel = needed;
}
```

> **Dlaczego tylko wydłużamy:** każda odległość została policzona tak, żeby
> ominąć przeszkody w swoim kierunku. Skrócenie mogłoby wepchnąć wymiar z
> powrotem na linię wymiarową.

Pozycja tekstu jest przybliżana jako `łuk + kierunek × odległość`. API nie
podaje jej wprost, ale do wyrównania **między sobą** to wystarcza — błąd modelu
jest dla wszystkich wymiarów ten sam, więc się skraca.

Wymiary umieszczone **wewnątrz** części są pomijane: tam nie chodzi o równy
szereg, a o zmieszczenie się w obrysie.

**Przykład z rysunku 66 × 181** (oba wymiary idą do góry):

| | przed wyrównaniem | po |
|---|---|---|
| lewy | zasięg linii 55 mm → `Distance` −19 | −19 |
| prawy | zasięg linii 26 mm → `Distance` −13,1 | **−19** |

Prawy został wydłużony do poziomu lewego. Efekt: oba teksty na tej samej
wysokości.

### 2e-bis. Rozsunięcie wymiarów kolidujących ze sobą

Program długo sprawdzał kolizje z liniami wymiarowymi i z opisami otworów, ale
**nie ze sobą samym**. Na `[31615]` — blasze z pięcioma wymiarami `R` — dwa
teksty wylądowały **4 mm od siebie**.

```csharp
AlignPlans(plans, log);
ResolveTextCollisions(plans, sheetBox, log);   // <- ten etap
```

#### Jak tekst ucieka

Nie w poprzek cudzej linii, a **za jej koniec**:

```
   PRZED                              PO

   luk R20 o----o tekst R20           luk R20 o---------o tekst R20
                 \                                (za koncem linii R30)
    luk R30 o-----X----------o        luk R30 o-----------------o
                  ^                                   tekst R30
            tekst R20 na linii R30
```

Powód jest ilościowy: kierunki `R30` i `R20` różnią się o **14°**, więc odejście
w poprzek kosztuje **38 mm** jazdy, a minięcie końca linii — **18 mm**.

Oba warunki naraz, w postaci zamkniętej, bez iteracji:

| Warunek | Jak liczony |
|---|---|
| odstęp tekstów ≥ `g` | równanie kwadratowe w `t`, większy pierwiastek |
| minięcie końca cudzej linii | rzut rośnie liniowo w `t`, więc wystarczy przekroczyć `L + margines` |

#### Wymiar WEWNĄTRZ części skraca, nie wydłuża

Dla tekstu w obrysie „dalej” znaczy **głębiej w materiał** — na `[21143]`
wypchnięcie dało `Distance` 180 mm w blasze szerokiej **168 mm**, czyli tekst
wychodził drugą stroną. Wewnątrz kolizję rozwiązuje więc **skrócenie** (mniejszy
pierwiastek tego samego równania): tekst wraca do narożnika, który opisuje, gdzie
nie ma łańcuchów wymiarowych do omijania.

#### Trzy zabezpieczenia

1. **Obaj z pary są kandydatami** do ustąpienia — ustępuje tańszy.
2. Rozwiązanie wyprowadzające tekst **za arkusz jest odrzucane**
   (`SheetEdgeMarginPaperMm`).
3. Gdy nic nie przechodzi — **nie ruszaj niczego** i powiedz o tym w logu.

> Lepiej zostawić kolizję niż zrobić coś gorszego. Trzy podejścia bez tych
> zabezpieczeń opisują [Ślepe uliczki](4-Slepe-uliczki), punkt 13 — każde psuło
> rysunek inaczej.

#### Zasięg, zmierzony na całym modelu

| | Rysunków ze 110 |
|---|---|
| zmienia zachowanie | **1** (`[31615]`, 4 mm → 15 mm) |
| odmawia, zostawia stan sprzed zmiany | 3 |
| tekst poza arkuszem | **0** |

---

### 2e-ter. Przycięcie do arkusza — ostatni etap

Odległość na zewnątrz bierze się **wyłącznie** z zasięgu linii wymiarowych i
długo nic jej nie ograniczało:

```csharp
distanceModel = reachModel + OutsideClearancePaperMm * scale;   // i nic wiecej
```

Łańcuch odsunięty daleko wyprowadzał tekst **za kartkę**. Na `[31608]` (blacha
600 × 967 w skali 1:10) linie sięgają **499 mm**, więc tekst leciał za nimi.

Każdy plan jest teraz przycinany do krawędzi arkusza z marginesem 12 mm.
Arkusz jest prostokątem wyrównanym do osi, więc dla każdej z czterech krawędzi
wystarczy jedno równanie liniowe — wzór zamknięty, bez iteracji.

#### ⚠️ Dlaczego to musi być OSTATNI etap

Pierwsza wersja przycinała w `ComputePlan`, czyli **przed wyrównaniem**. A
wyrównanie tylko **wydłuża**, więc bez trudu przekraczało limit:

```
Przyciete do arkusza: 53,1mm -> 48mm
Wyrownano 2 wymiary idace w strone gory do jednej linii
   (Distance = -66,1)   <- ten poszedl DALEJ niz przyciety
```

Kolejność potoku jest więc taka:

```
policz plany -> WYROWNAJ -> ROZSUN KOLIZJE -> PRZYTNIJ DO ARKUSZA -> zapisz
```

Tylko ostatni etap **skraca**, więc żaden wcześniejszy nie może go unieważnić.

> To był **czwarty** raz, gdy zabezpieczenie zostało obejście przez późniejszy
> etap potoku — pozostałe trzy opisują [Ślepe uliczki](4-Slepe-uliczki),
> punkt 13. Reguła: **zabezpieczenie ograniczające odległość należy do końca
> potoku, nie do miejsca, gdzie odległość jest pierwotnie liczona.**

---

### 2f. Zapis

```csharp
double paperDistance = OutwardSign * (inside ? -1 : 1) * distanceModel / scale;

attrs.Placing = new DimensionSetBaseAttributes.DimensionPlacingAttributes(
    DimensionSetBaseAttributes.Placings.Fixed,
    new PlacingDirectionAttributes(true, true),
    new PlacingDistanceAttributes(2.0, Math.Abs(paperDistance)));
rd.Attributes = attrs;
rd.Distance = paperDistance;
rd.Modify();
```

> ### ⚠️ `Distance` jest w mm na PAPIERZE
> Wszystko wyżej policzone jest w jednostkach **modelu**. `Distance` przyjmuje
> milimetry **na papierze**, więc przed zapisem trzeba podzielić przez skalę
> widoku. Pominięcie tego daje błąd równy skali rysunku (na 1:5 pięciokrotny) i
> było przyczyną większości problemów w historii tego projektu — patrz
> [Fakty o API](3-API-Tekli).

Tryb **`Fixed`**, nie `Free` — tylko wtedy nasza wyliczona wartość jest
respektowana. `Free` sam wybiera stronę i jej nie da się narzucić
([Ślepe uliczki](4-Slepe-uliczki)).

`OutwardSign = -1` to znak `Distance` odpowiadający kierunkowi na zewnątrz.
Ustalony empirycznie — API nie pozwala go wyliczyć.

---

## Etap 3 — odsunięcie kolidujących opisów

Wymiar R rysuje linię odniesienia od łuku do tekstu. Opis otworu, który na niej
leży, zasłania wymiar.

### Wykrycie kolizji

Dla każdego wymiaru znamy półprostą (`LeaderRay`). Dla każdego opisu rzutujemy
jego środek na tę półprostą:

```
                   opis o
                        |  lateral (odchylka w bok)
     luk o--------------+--------------->  kierunek leadera
             along  ----+
```

```
needed  = 1/2 * sqrt(szerokosc^2 + wysokosc^2) + MarkClearanceMm
deficit = needed - lateral
```

- `along < 0` → opis jest za łukiem → pomiń
- `along > długość` → opis dalej niż sprawdzany odcinek → pomiń
- `deficit <= 0` → jest dość miejsca → pomiń
- inaczej → trzeba odsunąć

> **Prześwit liczony z przekątnej**, nie z wysokości — linia odniesienia może
> biec pod dowolnym kątem, a wtedy „w poprzek" opisu jest właśnie przekątna.

### Wybór miejsca docelowego

**Nie wystarczy przesunąć prostopadle o `deficit`.** Pierwsza wersja tak robiła
— zawsze w stronę, w którą opis już był odchylony — i nie patrzyła, co jest w
miejscu docelowym. Potrafiła wepchnąć opis **prosto w linię wymiarową**.

Teraz miejsce docelowe jest oceniane względem realnych przeszkód:

| Przeszkoda | Skąd |
|---|---|
| linie wymiarowe | `StraightDimension.StartPoint/EndPoint` + odsunięcie |
| pozostałe opisy | `Mark.GetAxisAlignedBoundingBox()` |
| pozostałe linie odniesienia | `LeaderRay` z etapu 2 |

Kandydaci: **obie** strony prostopadłej × wielokrotności brakującej różnicy
(`1,0`, `1,6`, `2,4`, `3,5`). Wygrywa **najmniejsze** przesunięcie dające
wymagany prześwit od wszystkiego. Jeśli żadne go nie daje — wybierane jest to z
największym prześwitem, a log to zaznacza.

Ocena to arytmetyka na danych **już wczytanych** — zero dodatkowych zapytań do
Tekli, więc etap nadal jest jednym przejściem.

### Dlaczego opisy jako okręgi

Opis jest traktowany jako okrąg o promieniu równym połowie przekątnej jego
obrysu. Upraszcza całą matematykę do odległości punkt–odcinek, a dla małych
bloków tekstu jest wystarczająco dokładne.

### Utrwalenie pozycji

**Przesunięty opis dostaje `IsFixed = true`.** Bez tego Tekla przy najbliższej
okazji przeliczyłaby jego pozycję i przesunięcie by zniknęło.

---

## Wariant awaryjny

Jeśli `ComputePlan` zwróci `null` (zdegenerowany łuk, brak danych z modelu),
wymiar trafia do `PlaceUsingFreeMode` — wbudowanego silnika Tekli
`Placing = Free`. Unika kolizji, ale sam wybiera stronę, więc może wylądować w
środku obrysu. To wariant „lepsze to niż nic", nie ścieżka główna.

Uwaga: `Free` wymaga **dwuetapowego** przełączenia (`Fixed` → commit → `Free`),
inaczej Tekla nie przelicza pozycji. Szczegóły w
[Fakty o API](3-API-Tekli).

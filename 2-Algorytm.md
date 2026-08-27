# 2. Jak to działa — algorytm

Wszystko liczone jest **analitycznie i jednym rachunkiem**. Program nie próbuje
kolejnych pozycji i nie sprawdza wyniku po fakcie (nie ma czym — patrz
[Ograniczenia](8-Ograniczenia)). Efekt jest natychmiastowy.

---

## Etap 1 — dociągnięcie opisów

Opisy otworów (`Mark`, np. `1*Ø13`) mają domyślnie `MaximalDistance = 0`, co
w Tekli znaczy **bez limitu**. Skutek: szukając wolnego miejsca Tekla potrafi
wyrzucić opis bardzo daleko od otworu, który opisuje.

Poprawka to jedno ustawienie na opis:

```csharp
attrs.PlacingAttributes = new PlacingAttributes(
    false,                                  // IsFixed = false → tryb auto
    new PlacingDistanceAttributes(
        MarkSearchMarginMm  / scale,         // 15 mm na papierze
        MarkMinimalDistanceMm / scale,       // 10 mm
        MarkMaximalDistanceMm / scale),      // 60 mm  ← tu jest sedno
    attrs.PlacingAttributes.PlacingQuarter);
```

Tekla dalej sama wybiera miejsce (unika kolizji), ale w zakresie 10–60 mm na
papierze, więc opis zostaje przy swoim otworze.

> Dzielenie przez `scale`: te parametry są w jednostkach **modelu**, a wartości
> w kodzie są wyrażone w mm **na papierze**. Patrz [Jednostki](3-API-Tekli#jednostki).

---

## Etap 2 — położenie wymiaru R

### 2a. Geometria łuku

`RadiusDimension` daje trzy punkty leżące na łuku: `ArcPoint1/2/3` — w
jednostkach **modelu** (uwaga: `Distance` w tej samej klasie jest w mm na
**papierze**, patrz 2d). Z nich liczymy środek okręgu wzorem na
**circumcenter**:

```
d  = 2·( ax·(by−cy) + bx·(cy−ay) + cx·(ay−by) )
ux = ( (ax²+ay²)(by−cy) + (bx²+by²)(cy−ay) + (cx²+cy²)(ay−by) ) / d
uy = ( (ax²+ay²)(cx−bx) + (bx²+by²)(ax−cx) + (cx²+cy²)(bx−ax) ) / d
```

Promień to odległość środka od któregokolwiek z punktów. Sprawdzone na żywym
rysunku: dla wymiaru opisanego jako `R20` wychodzi dokładnie 20,000.

Kierunek **na zewnątrz** to wektor od środka przez łuk:

```
dir = normalize(ArcPoint2 − środek)
```

Dla wypukłego zaokrąglenia narożnika (typowy przypadek) środek okręgu leży
**po stronie materiału**, więc ten kierunek wychodzi z części. To czysta
geometria, niezależna od czegokolwiek na ekranie.

### 2b. Dane części z modelu

Rysunkowy `Part` nie ma **żadnych** danych geometrycznych. Trzeba zejść do
modelu:

```
Part (rysunek) → .ModelIdentifier → Model.SelectModelObject(id)
              → Tekla.Structures.Model.Part
                   ├─ GetSolid()     → MinimumPoint / MaximumPoint
                   ├─ GetBolts()     → śruby (stąd opisy „1*Ø13")
                   └─ GetBooleans()  → wycięcia
```

Z trzech wymiarów bryły **odrzucamy najmniejszy** — to grubość blachy i nic nie
mówi o tym, ile jest miejsca na rysunku. Zostają dwa wymiary widocznej
płaszczyzny: `FaceLongMm` i `FaceShortMm`.

Przykład z rzeczywistego rysunku: bryła `10 × 65,5 × 180,8` →
grubość 10 (odrzucona), płaszczyzna **65,5 × 180,8**.

### 2c. Decyzja: wewnątrz czy na zewnątrz

Tekst zostaje **wewnątrz** części tylko gdy spełnione są **oba** warunki:

```csharp
bool roomInside = facts.FaceShortMm >= radius * InsideRoomRadiusFactor  // ≥ 3× promień
               && facts.FaceShortMm >= InsideMinShortFaceMm;            // ≥ 60 mm
bool insideAllowed = facts.HoleCount == 0 && roomInside;
```

- **`HoleCount == 0`** — jakikolwiek otwór oznacza, że w środku jest coś, co
  wymiar mógłby zasłonić.
- **`FaceShortMm`** — decyduje **krótszy** wymiar płaszczyzny, bo to on
  ogranicza, czy tekst się zmieści. Nie największy wymiar bryły: blacha
  65,5 × 180,8 bez otworów była przez to wyrzucana na zewnątrz, choć miejsca
  było dość.
- **Próg bezwzględny `InsideMinShortFaceMm`** — obecnie **60 mm**. Zgrubny
  filtr; sam z siebie nie wystarcza (patrz niżej).
  [Parametry](5-Parametry)

### Sprawdzenie, czy droga do środka jest wolna

Warunki rozmiarowe nie wyłapują najważniejszego przypadku: na blachy
**66 × 181** bez otworów, przechodzącej wszystkie progi, oba teksty
`R 13.50` lądowały dokładnie **na wymiarze długości „181"**. Linia
odniesienia biegnie z górnego narożnika na skos przez materiał i wychodzi
dolną krawędzią — prosto w wymiar pod blachą.

Dlatego przed wpuszczeniem tekstu do środka sprawdzamy, czy półprosta
prowadząca do wnętrza **nie przecina żadnej linii wymiarowej**:

```csharp
if (CrossesAnySegment(insideRay, obstacles))
{
    insideAllowed = false;   // tekst idzie na zewnątrz
}
```

To zwykłe przecięcie odcinków (znaki iloczynów wektorowych). **To sprawdzenie
jest istotniejsze niż progi rozmiarowe** — działa niezależnie od tego, jak
ustawiony jest `InsideMinShortFaceMm`.

Linie wymiarowe zbierane są **raz, na starcie** (nie zmieniają się przy
rozstawianiu wymiarów R) i ta sama lista służy potem do odsuwania opisów.

### 2d. Ustawienie odległości

**Wewnątrz** — ułamek krótszego wymiaru płaszczyzny, żeby tekst nie wyszedł
obrysem po przeciwnej stronie:

```csharp
distance = -OutwardSign * facts.FaceShortMm * InsideFraction;   // 0,35 × krótszy wymiar
```

**Na zewnątrz** — tuż za tym, dokąd sięga opis elementu. Liczone z
rzeczywistych współrzędnych linii wymiarowych: rzut ich końców na kierunek „na
zewnątrz", w korytarzu wokół leadera, plus stały prześwit na papierze:

```csharp
double reachModel = OutermostDimensionReach(arcPoint, dir, corridor, obstacles);
double outsidePaper = reachModel > 0
    ? reachModel / scale + OutsideClearancePaperMm   // 8 mm na papierze
    : OutsideFallbackPaperMm;                        // gdy nic nie ma w tym kierunku
```

Odległość na zewnątrz **nie jest** ułamkiem rozmiaru części — to, jak daleko
trzeba odejść, zależy od tego, dokąd sięga opis, a nie od tego, jak duża jest
blacha. Ułamek rozmiaru dawał na blachy 175 mm 3,5 mm na papierze i tekst
siadał na konturze.

### ⚠️ Zapis: `Distance` jest w mm na PAPIERZE

Wszystko wyżej policzone jest w jednostkach **modelu**. `Distance` przyjmuje
milimetry **na papierze**, więc przed zapisem trzeba podzielić przez skalę
widoku:

```csharp
double paperDistance = distance / scale;

attrs.Placing = new DimensionSetBaseAttributes.DimensionPlacingAttributes(
    DimensionSetBaseAttributes.Placings.Fixed,
    new PlacingDirectionAttributes(true, true),
    new PlacingDistanceAttributes(2.0, Math.Abs(paperDistance)));
rd.Attributes = attrs;
rd.Distance = paperDistance;
rd.Modify();
```

Pominięcie tego dzielenia daje błąd równy skali rysunku i było przyczyną
większości problemów w historii tego projektu — patrz
[Fakty o API](3-API-Tekli).

`OutwardSign = -1` to znak `Distance` odpowiadający kierunkowi na zewnątrz.
Ustalony empirycznie (API nie pozwala go wyliczyć).

Tryb **`Fixed`**, nie `Free` — tylko wtedy nasza wyliczona wartość jest
respektowana. `Free` sam wybiera stronę i jej nie da się narzucić
(patrz [Ślepe uliczki](4-Slepe-uliczki)).

---

## Etap 3 — odsunięcie kolidujących opisów

Wymiar R rysuje linię odniesienia od łuku do tekstu. Opis otworu, który na niej
leży, zasłania wymiar. Poprawiamy to **analitycznie**, bez szukania.

Dla każdego wymiaru R znamy półprostą (`LeaderRay`): punkt startowy na łuku,
kierunek i długość do sprawdzania. Dla każdego opisu:

```
v       = środek_opisu − początek_promienia
along   = v · dir                    (odległość wzdłuż linii)
lateral = |v − dir·along|             (odchyłka w bok)

needed  = ½·√(szerokość² + wysokość²) + MarkClearanceMm
deficit = needed − lateral
```

- `along < 0` → opis jest za łukiem, nie koliduje → pomiń
- `along > długość` → opis jest dalej niż sprawdzany odcinek → pomiń
- `deficit ≤ 0` → jest dość miejsca → pomiń
- inaczej → trzeba go odsunąć

### Wybór miejsca docelowego

**Nie wystarczy przesunąć prostopadle o `deficit`.** Pierwsza wersja tak
robiła — zawsze w tę stronę, w którą opis już był odchylony — i nie patrzyła,
co jest w miejscu docelowym. Potrafiła wepchnąć opis **prosto w linię
wymiarową**.

Teraz miejsce docelowe jest oceniane względem realnych przeszkód z rysunku:

| Przeszkoda | Skąd |
|---|---|
| linie wymiarowe | `StraightDimension.StartPoint/EndPoint` + odsunięcie |
| pozostałe opisy | `Mark.GetAxisAlignedBoundingBox()` |
| pozostałe linie odniesienia | `LeaderRay` z etapu 2 |

Kandydaci: **obie** strony prostopadłej × wielokrotności brakującej różnicy
(`1,0`, `1,6`, `2,4`, `3,5`). Wygrywa **najmniejsze** przesunięcie, które daje
wymagany prześwit od wszystkiego. Jeśli żadne go nie daje — wybierane jest to z
największym prześwitem, a log to zaznacza.

Ocena to arytmetyka na danych **już wczytanych** z API — zero dodatkowych
zapytań do Tekli, więc etap nadal jest jednym przejściem i działa natychmiast.

```csharp
mark.InsertionPoint = new Point(p.X + bestDx, p.Y + bestDy, p.Z);
```

### Skąd biorą się linie wymiarowe

`StraightDimension.StartPoint/EndPoint` to punkty leżące **na części** (dla
blachy 175 × 168 wychodziły punkty typu `(0,−64)`, `(174.7,−84)`), a sama linia
wymiarowa jest odsunięta od nich **prostopadle** o `Distance` **zestawu**.
Stronę odsunięcia wybieramy tak, żeby linia wypadła dalej od środka części —
środek przybliżamy średnią wszystkich punktów pomiarowych.

⚠️ Odsunięcie bierzemy z `StraightDimensionSet.Distance`, **nie** z
`Distance` pojedynczych wymiarów w łańcuchu — tam ta wartość znaczy coś innego
(na blachy 175 mm dawała 196 mm, bliżej długości mierzonego odcinka).

### Trzy niuanse

1. **Opisy traktowane jako okręgi** o promieniu równym połowie przekątnej
   obrysu. Upraszcza wszystko do odległości punkt–odcinek, a dla małych bloków
   tekstu jest wystarczająco dokładne.
2. **Prześwit liczony z przekątnej**, nie z wysokości — linia odniesienia może
   biec pod dowolnym kątem, a wtedy „w poprzek" opisu jest właśnie przekątna.
3. **Przesunięty opis dostaje `IsFixed = true`.** Bez tego Tekla przy
   najbliższej okazji przeliczyłaby jego pozycję i przesunięcie by zniknęło.

Ponieważ wybieramy najmniejsze wystarczające przesunięcie, opis zostaje przy
swoim otworze. Na rzeczywistym rysunku wychodziły korekty rzędu 9–19 mm.

> **Dlaczego sprawdzany odcinek jest długi** (`LeaderCheckLengthFactor = 1,5`
> × rozmiar części): API nie podaje pozycji tekstu, a tekst ląduje znacznie
> dalej, niż sugeruje `Distance`. Na blachy 175 mm przy `Distance = 17` opis
> stykający się z tekstem wymiaru leżał **~140 mm** wzdłuż promienia. Przy
> ciasnym oszacowaniu program w ogóle nie widział kolizji. Przeszacowanie jest
> tanie — opis leżący dalej zostanie i tak odsunięty tylko o swój `deficit`.

---

## Wariant awaryjny

Jeśli `TryPlaceByGeometry` zwróci `null` (zdegenerowany łuk, brak danych z
modelu), wymiar trafia do `PlaceUsingFreeMode` — wbudowanego silnika Tekli
`Placing = Free`. Unika kolizji, ale sam wybiera stronę, więc może wylądować
w środku obrysu. To wariant „lepsze to niż nic", nie ścieżka główna.

Uwaga: `Free` wymaga **dwuetapowego** przełączenia (`Fixed` → commit → `Free`),
inaczej Tekla nie przelicza pozycji. Szczegóły w
[Fakty o API](3-API-Tekli#placingfree-wymaga-dwuetapowego-przełączenia).

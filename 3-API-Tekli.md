# 3. Fakty o API Tekli

Wszystko na tej stronie zostało **sprawdzone empirycznie** na żywych rysunkach
w Tekla Structures 2025. To nie są domysły z dokumentacji.

---

## Jednostki

To najczęstsze źródło błędów w tym projekcie. Nie ma jednej konwencji:

| Właściwość | Jednostka | Uwagi |
|---|---|---|
| `RadiusDimension.Distance` | **PAPIER** | ⚠️ inaczej niż `ArcPoint*` w tej samej klasie |
| `RadiusDimension.ArcPoint1/2/3` | **model** | ta sama przestrzeń co `Distance` |
| `StraightDimension.StartPoint/EndPoint` | **model** | punkty leżące **na części** |
| `Solid.MinimumPoint/MaximumPoint` | **model** | |
| `Mark.InsertionPoint`, `GetAxisAlignedBoundingBox()` | **model** | |
| `PlacingDistanceAttributes` (Search/Min/Max) | **model** | dla wymiarów i opisów |
| `ViewBase.GetAxisAlignedBoundingBox()` | **papier** | ⚠️ inaczej niż wszystko wyżej |
| `View.Attributes.Scale` | — | np. 5.0 dla 1:5 i dla 5:1 |

**Dowód na rozbieżność:** blacha o długości 538 mm w modelu miała bbox widoku
o szerokości 148 mm przy skali 1:5.

### ⚠️ Najważniejsza pułapka: `Distance` jest w mm na PAPIERZE

`RadiusDimension.Distance` przyjmuje milimetry **na papierze**, mimo że
`ArcPoint1/2/3` w **tej samej klasie** są w jednostkach modelu. Dwie różne
jednostki w jednym obiekcie.

Zapisanie tam wartości policzonej w modelu daje błąd równy skali rysunku —
na 1:5 pięciokrotny. Zmierzone objawy, zanim to wyszło:

| Ustawione `Distance` | Gdzie wylądował tekst | Skala |
|---|---|---|
| 49 | ~200 mm od łuku | 1:5 |
| 23 | ~100 mm od łuku | 1:5 |

Za każdym razem ≈ 5×, czyli dokładnie skala widoku.

**To jedna pomyłka była przyczyną całej serii objawów**, z którymi walczono
kilka dni: „umieszczanie wewnątrz" nigdy nie trafiało w środek części (tekst
przelatywał na drugą stronę), próg 120 mm szerokości istniał tylko po to, żeby
to maskować, a leadery na zewnątrz były pięciokrotnie za długie.

Poprawnie: licz w jednostkach modelu, a przed zapisem podziel przez
`View.Attributes.Scale`.

Praktyczna konsekwencja: jeśli w kodzie chcesz wyrazić „X mm na papierze",
podziel przez `scale` przed wysłaniem do API. Tak działa etap dociągania opisów
(`MarkMinimalDistanceMm / scale`). Rozstawianie wymiarów R **nie używa** mm na
papierze — liczy ułamkami rzeczywistego rozmiaru części, żeby działać tak samo
w każdej skali.

---

## Czego API **nie** daje

### `RadiusDimension` nie zna swojej pozycji

To ograniczenie kształtuje cały projekt.

- `ArcPoint1/2/3` opisują **łuk**, nie tekst. Sprawdzone: identyczne
  współrzędne przy `Distance = 3` i `Distance = 88,7`.
- Nie implementuje żadnego akcesora bounding boxa.
- `GetRelatedObjects()` zwraca 0 obiektów.
- `GetDimensionSet()` rzuca wyjątkiem dla samodzielnego wymiaru R.

**Skutek:** nie da się sprawdzić, gdzie tekst wylądował, ani skalibrować, co
właściwie znaczy `Distance`. Wszystkie liczby w kodzie dotyczące pozycji tekstu
są oszacowaniami wyznaczonymi na rzeczywistych rysunkach.

### `Distance` nie jest odległością tekstu

Przy `Distance = 23` na blachy 66 × 181 tekst odjechał od łuku **~100 mm**.
Przy `Distance = 17` na blachy 175 mm opis stykający się z tekstem leżał
**~140 mm** wzdłuż promienia. Zależność nie jest liniowa w oczywisty sposób i
nie udało się jej ustalić bez odczytu pozycji, którego API nie udostępnia.

### `Tekla.Structures.Drawing.Part` nie ma geometrii

Pełna lista publicznych członków to `Attributes`, `Modify`,
`GetRelatedObjects`, gettery właściwości użytkownika — **nic spatialnego**.
Po wymiary trzeba iść do modelu przez `ModelIdentifier`.

### `StraightDimensionSet.Distance` nie jest w skali `RadiusDimension.Distance`

Na blachy 175 mm łańcuchy wymiarowe raportują `Distance` 25–120. Wstawienie
120 jako `Distance` wymiaru R wyrzuciło tekst **poza arkusz**, podczas gdy
~15–25 ląduje tuż za opisem. Wygląda to na naturalne odniesienie („jak daleko
leżą linie wymiarowe"), ale nim nie jest.

Dodatkowo: `Distance` na **pojedynczym** `StraightDimension` wewnątrz łańcucha
znaczy coś jeszcze innego — bliżej długości mierzonego odcinka niż odsunięcia
linii (na blachy 175 mm wychodziło z niego 196 mm).

---

## Co API daje i jest przydatne

### Geometria łuku

`ArcPoint1/2/3` → circumcenter → środek i promień. Sprawdzone: `R20` daje
promień 20,000. To jedyne w pełni wiarygodne źródło kierunku „na zewnątrz".

### Dane części z modelu

```csharp
var model = new Tekla.Structures.Model.Model();
var mo = model.SelectModelObject(drawingPart.ModelIdentifier);
if (mo is Tekla.Structures.Model.Part mp)
{
    var s = mp.GetSolid();          // MinimumPoint / MaximumPoint
    var bolts = mp.GetBolts();      // ModelObjectEnumerator
    var bools = mp.GetBooleans();   // ModelObjectEnumerator
}
```

Blachy konturowe wracają jako `Tekla.Structures.Model.ContourPlate`
(dziedziczy po `Part`).

⚠️ **`GetBooleans()` zwraca wszystkie operacje boole'owskie**, nie tylko
otwory — ścięty narożnik, wcięcie i dopasowanie też. Trzeba je odsiać samemu:

```csharp
if (mo is Tekla.Structures.Model.BooleanPart bp
    && bp.Type == Tekla.Structures.Model.BooleanPart.BooleanTypeEnum.BOOLEAN_CUT)
{
    string profil = bp.OperativePart?.Profile?.ProfileString;   // np. "RD22" albo "BL210"
}
```

`BooleanTypeEnum` ma trzy wartości: `BOOLEAN_CUT` (wycięcie), `BOOLEAN_ADD`
(dodanie materiału) i `BOOLEAN_WELDPREP` (przygotowanie spoiny). Tylko pierwsza
nas interesuje.

**Jak rozpoznać, że wycięcie to otwór.** Po profilu części operacyjnej. Skan
**wszystkich 5532 operacji boole'owskich** w rzeczywistym modelu dał taki
rozkład prefiksów:

| Prefiks | Liczba różnych profili | Co to | Otwór? |
|---|---|---|---|
| `BL` | 61 | blacha (ścięcia, wcięcia, dopasowania) | **nie** |
| `RD` | 5 | pręt okrągły — `RD18`…`RD60` | **tak** |
| `RO` | 5 | rura — `RO35.7*3.2`, `RO406.4*16` | **tak** |
| `D` | 5 | pręt okrągły — `D22.00`, `D48.30` | **tak** |
| `O` | 1 | rura — `O33.7*3.2` | **tak** |
| `PLT` | 1 | `PLT80` | **nie** |
| `PL` | 1 | `PL3.0` | **nie** |

Stąd wzorzec w `IsRoundHoleCut`: prefiks `RD`/`RO`/`D`/`O`, po którym **od razu
idzie cyfra**. Wymóg cyfry chroni przed trafieniem w nazwę własną profilu
zaczynającą się od tych liter.

> Skan robi się przez `model.GetModelObjectSelector()
> .GetAllObjectsWithType(ModelObject.ModelObjectEnum.BOOLEANPART)`. Uwaga:
> nazwa członka to `BOOLEANPART` — `PART` **nie istnieje** w tym enumie.

### Kontur blachy z fazami — jedyne źródło wypukłości

```csharp
if (modelPart is Tekla.Structures.Model.ContourPlate plate)
{
    foreach (var o in plate.Contour.ContourPoints)
    {
        var cp = (Tekla.Structures.Model.ContourPoint)o;
        var ch = cp.Chamfer;              // moze byc null
        var typ = ch.Type;                // CHAMFER_ROUNDING / _ARC / _ARC_POINT
        double promien = ch.X;            // dla ROUNDING: X == Y == promien
    }
}
```

⚠️ **`Contour` opisuje blachę PRZED operacjami boole'owskimi**, a
`GetSolid()` **PO** nich. Dla blachy przyciętej kontur jest większy od bryły
(`[31609]` `BL30`: kontur 295 mm, bryła 256 mm). Dla blachy przechylonej jest
odwrotnie — bryła jest rozdmuchana, bo jej bounding box wyrównany jest do osi
globalnych (`[11227]` `BL15`: bryła `145 × 260 × 246`, kontur `145 × 343`).
Żadne z tych źródeł nie zastępuje drugiego.

`Chamfer.ChamferTypeEnum` ma osiem wartości: `CHAMFER_NONE`, `CHAMFER_LINE`,
`CHAMFER_ROUNDING`, `CHAMFER_ARC`, `CHAMFER_ARC_POINT`, `CHAMFER_SQUARE`,
`CHAMFER_SQUARE_PARALLEL`, `CHAMFER_LINE_AND_ARC`. Wymiar `R` dają trzy
środkowe.

⚠️ **`RadiusDimension` nie ma żadnego odniesienia do swojego narożnika.** Zna
tylko trzy punkty łuku. Dlatego wypukłość dopasowuje się **po promieniu** — to
jedyny wspólny mianownik między wymiarem na rysunku i wierzchołkiem w modelu.
Patrz [Algorytm](2-Algorytm#2c-wkl%C4%99s%C5%82e-czy-wypuk%C5%82e--w-kt%C3%B3r%C4%85-stron%C4%99-jest-na-zewn%C4%85trz).

### Znak `Distance` — nieudokumentowana semantyka

Ustalone empirycznie, przez porównanie z układem ułożonym ręcznie na `[31339]`:

| `Distance` | Gdzie ląduje tekst |
|---|---|
| **ujemny** | w kierunku **środek okręgu → łuk** |
| **dodatni** | w kierunku **przeciwnym** |

Nie ma tego w dokumentacji Tekli, a jest kluczowe: to znak, nie żaden osobny
atrybut, decyduje o stronie. `PlacingDirectionAttributes(Positive, Negative)`
tego **nie** kontroluje — ustawiane przez program na `(true, true)`, ręczne
umieszczenie miało `(false, true)`, a tekst i tak szedł tam, gdzie kazał znak.

### Widoki na arkuszu i przeliczanie współrzędnych

```csharp
var views = drawing.GetSheet().GetAllViews();     // dziala BEZ otwierania rysunku
var box = view.GetAxisAlignedBoundingBox();       // mm NA PAPIERZE, na arkuszu
var origin = view.Origin;                         // mm NA PAPIERZE
double scale = ((View)view).Attributes.Scale;
```

Punkty obiektów rysunkowych (`ArcPoint*`, `StartPoint`, `InsertionPoint`) są
podane **w układzie współrzędnych WIDOKU**, w jednostkach modelu. Przeliczenie
na arkusz:

```
punkt_na_arkuszu = view.Origin + punkt_w_widoku / skala
```

✔ **Sprawdzone** na czterech łukach `[31339]` — wszystkie wyliczone punkty
wypadły w bboxie swojego widoku.

Dwa wnioski praktyczne:

1. **Obrót widoku nie psuje niczego.** Punkty obracają się razem z widokiem, a
   cała matematyka programu jest 2D. To była na liście ryzyk — nie jest.
2. **Bbox widoku puchnie**, gdy obiekty odjeżdżają. Na `[31339]` widok główny
   miał `112…185` w stanie domyślnym i `82…185` po wypchnięciu wymiarów. Nadaje
   się więc na wskaźnik „czy coś wyszło za ramkę", ale **nie** na stabilny
   rozmiar części (patrz [Ślepe uliczki](4-Slepe-uliczki)).

### Opcje zaawansowane Tekli

```csharp
using Tekla.Structures;

string path = null;
TeklaStructuresSettings.GetAdvancedOption("XS_FIRM", ref path);   // -> true, sciezka
```

Przeciążenia: `String`, `Double`, `Int32`, `Boolean` (przez `ref`).

⚠️ **Przy odczycie LICZBOWYM metoda zwraca `true` i `0` dla dowolnej nazwy** —
także dla takiej, która nie istnieje. Nie da się z niej wyczytać, czy opcja jest
zdefiniowana. Sondując opcje, **zawsze dołóż nazwę celowo absurdalną** jako
kontrolę; inaczej `0` z nieistniejącej opcji wygląda jak prawdziwa wartość.

Opcje tekstowe dają prawdziwy sygnał i są wiarygodne.

⚠️ **Ramki rysunku tą drogą nie ma.** `XS_DRAWING_FRAME_MARGIN_*` zwracają `0`
tak samo jak nazwy wymyślone — patrz [Ślepe uliczki](4-Slepe-uliczki), punkt 18.

### Opisy (`Mark`) mają pełną geometrię — i są przesuwalne

W przeciwieństwie do wymiarów R:

| Członek | Do czego |
|---|---|
| `InsertionPoint` | **get i set** — można przesuwać wprost |
| `GetAxisAlignedBoundingBox()` | realny obrys tekstu (np. 53,2 × 18,5 mm) |
| `GetObjectAlignedBoundingBox()` | obrys w osiach obiektu |
| `Placing`, `Attributes.PlacingAttributes` | tryb auto/fixed + zakresy |

Na tym opiera się cały etap odsuwania opisów.

Ustawienie `InsertionPoint` działa tylko przy `IsFixed = true` — inaczej Tekla
przeliczy pozycję automatem i przesunięcie zniknie.

### Wymiary proste mają punkty

`StraightDimension.StartPoint/EndPoint` to realne współrzędne modelu **na
części** (dla blachy 175 × 168 wychodziły punkty typu `(0,−64)`,
`(174.7,−84)`). Można z nich odtworzyć obrys części w przestrzeni widoku —
program tego dziś nie robi, ale to dostępna droga.

### Zdarzenia UI

`Tekla.Structures.Drawing.UI.Events` udostępnia m.in.:

```
DrawingLoaded              ← wejście na inny rysunek
DrawingEditorOpened
DrawingEditorClosed
SelectionChange
DrawingListSelectionChanged
```

oraz `Tekla.Structures.Model.Events` → `TeklaStructuresExit`, `ModelLoad`.

Szczegóły użycia: [Architektura](1-Architektura#nasłuch-zdarzeń-tekli).

### Listowanie i otwieranie rysunków

```csharp
DrawingHandler.GetDrawings()                        // DrawingEnumerator
DrawingHandler.SetActiveDrawing(drawing, bool, bool)
DrawingHandler.IsAnyDrawingOpen()
DrawingHandler.CloseActiveDrawing(bool)
```

Program tego nie używa (pracuje na aktywnym rysunku), ale przydaje się w
diagnostyce.

---

## `Placing=Free` wymaga dwuetapowego przełączenia

`RadiusDimensionAttributes.Placing` jest **odziedziczone** z
`DimensionSetBaseAttributes` — nie widać go przy refleksji z `DeclaredOnly`,
dlatego długo było przeoczone.

Samo ustawienie `Free` z nowymi parametrami **nie wymusza przeliczenia**, jeśli
wymiar już był w trybie `Free` — Tekla zdaje się cache'ować wynik. Trzeba:

1. przełączyć na `Fixed` z dowolnym `Distance`, `Modify()`, `CommitChanges()`,
2. i **dopiero potem** na `Free` ze świeżymi parametrami, `Modify()`,
   `CommitChanges()`.

W kodzie robi to `PlaceUsingFreeMode` (z krótkimi `Thread.Sleep` — to jedyne
miejsce, gdzie zostały, i tylko w rzadkiej ścieżce awaryjnej).

---

## Jak badać API

Refleksja z PowerShella na zbudowanym wyjściu (`bin\x64\Debug\net48`, gdzie
wszystkie zależności są już obok):

```powershell
$d = [Reflection.Assembly]::LoadFrom('Tekla.Structures.Drawing.dll')
$t = $d.GetType('Tekla.Structures.Drawing.MarkBase')
$t.GetMembers([Reflection.BindingFlags]::Public -bor [Reflection.BindingFlags]::Instance) |
  Sort-Object Name -Unique | ForEach-Object { Write-Host $_.MemberType $_.Name }
```

Dwie pułapki:

- **Nie używaj `DeclaredOnly`** — przeoczysz odziedziczone właściwości (tak
  właśnie przeoczono `Attributes.Placing`).
- `GetTypes()` rzuca `ReflectionTypeLoadException` — łap i użyj
  `$_.Exception.Types | Where-Object { $_ -ne $null }`.

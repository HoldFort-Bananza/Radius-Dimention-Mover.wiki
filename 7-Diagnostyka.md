# 7. Diagnostyka

## Log sesji

Każde uruchomienie zapisuje pełny log do
`logs\session_<data_godzina>.log` obok pliku `.exe`. Okno pokazuje to samo.

Przykładowy log poprawnego przebiegu:

```
Aktywny rysunek: Einzelteil Blech
Znaleziono 2 wymiar(ów) R oraz 5 opis(ów) (Mark).
  Dociągnięto 5 opis(ów) bliżej elementu (zakres 10-60mm na papierze).
  Część: płaszczyzna 168 x 175mm, śruby: 3, wycięcia: 0 (okrągłych: 0), promień łuku 20mm.
  -> tekst NA ZEWNĄTRZ: linie wymiarowe sięgają 79mm, prześwit 14mm na papierze.
  Część: płaszczyzna 168 x 175mm, śruby: 3, wycięcia: 0 (okrągłych: 0), promień łuku 5mm (łuk WKLĘSŁY - kierunek odwrócony).
  -> tekst NA ZEWNĄTRZ: linie wymiarowe sięgają 193mm, prześwit 14mm na papierze.
  Wyrównano 2 wymiar(y) idące w stronę góry do jednej linii.
     (Distance na papierze = -23,8 przy skali 5)
     (Distance na papierze = 46,7 przy skali 5)
  Wykryto 6 lini(i) wymiarowych jako przeszkody.
  Opis odsunięty o 19mm - prześwit 14mm.
  Opis odsunięty o 9mm - prześwit 13mm.
```

### Jak czytać log

| Linia | Co mówi |
|---|---|
| `Część: płaszczyzna A x B, śruby: N, wycięcia: M (okrągłych: K)` | Dane, na których oparta jest decyzja. `A` to **krótszy** wymiar — porównaj z `InsideMinShortFaceMm`. Za otwory liczy się `N + K`, **nie** `N + M`: `M − K` to ścięcia i wcięcia, które w środku niczego nie zajmują. Duże `M` przy `K = 0` to normalna, ścinana blacha. |
| `Droga do środka przecina inny wymiar` | Warunki rozmiarowe dopuszczały środek, ale linia odniesienia weszłaby w wymiar — przekierowano na zewnątrz. |
| `Część leży skośnie w modelu - rozmiar płaszczyzny z konturu: A x B (bryła dawała C x D)` | Bounding box bryły był bezużyteczny (część przechylona), więc rozmiar wzięto z konturu. Rozbieżność `C` vs `A` rzędu 100 mm jest tu normalna. |
| `promień łuku N mm (łuk WKLĘSŁY - kierunek odwrócony)` | Rozpoznano **wcięcie**, nie zaokrąglony narożnik: kierunek i znak `Distance` są odwrócone, a wariant „wewnątrz" wyłączony. Brak tej adnotacji przy widocznym wcięciu = wypukłość nie została rozpoznana, sprawdź `ShapeByRadius`. |
| `-> tekst NA ZEWNĄTRZ: linie wymiarowe sięgają Xmm` | Jak daleko sięga opis elementu w tym kierunku — na tej podstawie liczona jest odległość. `(brak w tym kierunku)` = użyto wartości zapasowej. |
| `Wyrównano N wymiar(y) idące w stronę ...` | Wymiary z tej grupy zostały dociągnięte do najdalszego, żeby leżały w jednej linii. Brak tej linii = nie było grupy z co najmniej dwoma wymiarami w tę samą stronę. |
| `(Distance na papierze = X przy skali S)` | Faktycznie zapisana wartość. `Distance` jest w mm **na papierze** — jeśli wygląda 5× za duża, sprawdź konwersję. |
| `Wykryto N lini(i) wymiarowych jako przeszkody` | Ile linii wymiarowych program bierze pod uwagę, żeby nie wepchnąć tam opisu. **`0` przy rysunku z wymiarami = coś nie działa.** |
| `Przycięto do arkusza: Xmm -> Ymm na papierze (tekst wychodził za kartkę)` | Zadziałał zacisk arkusza. Występuje na rysunkach dużych blach w małej skali, gdzie łańcuchy wymiarowe sięgają setek milimetrów. |
| `Tekst wymiaru odsunięty / przyciągnięty o Xmm - nachodził na inny wymiar R` | Rozsunięto dwa kolidujące wymiary R. „Przyciągnięty” znaczy, że tekst jest **wewnątrz** części i kolizję rozwiązano skróceniem. |
| `Dwa wymiary R nachodzą na siebie (Xmm), ale ... - zostawiono bez zmian` | Program **odmówił**: albo rozsunięcie wyprowadziłoby tekst za arkusz, albo oba teksty są wewnątrz i skrócenie nie daje wymaganego odstępu. Stan zostaje jak przed zmianą — zachowanie zamierzone. |
| `Opis odsunięty o Xmm - prześwit Ymm` | Skorygowano; `Y` to najmniejszy prześwit od czegokolwiek w nowym miejscu. |
| `(nie udało się uzyskać pełnego prześwitu)` | Żaden z kandydatów nie dał wymaganych `MarkClearanceMm`; wybrano najlepszy. Rysunek jest ciasny — sprawdź wzrokowo. |
| `Żaden opis nie kolidował` | Nic nie wymagało korekty. **Jeśli wizualnie nachodzą, sprawdź `LeaderCheckLengthFactor`.** |
| `Wymiar R rozstawiony trybem awaryjnym` | Geometria zawiodła, użyto `Placing=Free`. Zbadaj dlaczego. |
| `Wersja X jest aktualna` | Sprawdzenie aktualizacji przebiegło i nic nowszego nie ma. |
| `Dostępna nowsza wersja: X (masz Y)` | Pokazał się też pasek nad przyciskiem. |
| *(brak którejkolwiek z dwóch linii wyżej)* | Sprawdzenie nie doszło do skutku — brak internetu, timeout albo błąd API. **To nie jest usterka**, program ma działać offline. |
| `[DIAG] Nie udało się odczytać danych części z modelu` | Nie ma połączenia z modelem albo `SelectModelObject` nic nie zwrócił. |

## Podglądanie danych rysunku

Nie ma tego w wydawanym programie — to jednorazowe rusztowanie, które warto
odtworzyć, gdy trzeba zrozumieć, dlaczego decyzja wyszła tak, a nie inaczej.
Wzorzec: klasa `Inspector` + przełącznik w `Program.cs`.

```csharp
// Program.cs — tymczasowo
if (args.Length > 0 && args[0] == "--inspect") { Inspector.Inspect(); return; }
```

```csharp
var dh = new DrawingHandler();
Drawing dwg = dh.GetActiveDrawing();
var model = new Tekla.Structures.Model.Model();

var en = dwg.GetSheet().GetAllObjects();
while (en.MoveNext())
{
    if (!(en.Current is Part dp)) continue;
    var mo = model.SelectModelObject(dp.ModelIdentifier);
    if (!(mo is Tekla.Structures.Model.Part mp)) continue;

    var s = mp.GetSolid();
    Console.WriteLine($"{mp.Name} {mp.Profile.ProfileString}  " +
        $"{s.MaximumPoint.X - s.MinimumPoint.X:0.#} x " +
        $"{s.MaximumPoint.Y - s.MinimumPoint.Y:0.#} x " +
        $"{s.MaximumPoint.Z - s.MinimumPoint.Z:0.#}");

    int bolts = 0; var be = mp.GetBolts(); while (be.MoveNext()) bolts++;
    Console.WriteLine($"   śruby={bolts}");

    // Wycięcia WRAZ Z PROFILEM - bez profilu nie wiadomo, czy to otwór,
    // czy tylko ścięcie narożnika.
    var bo = mp.GetBooleans();
    while (bo.MoveNext())
    {
        if (bo.Current is Tekla.Structures.Model.BooleanPart bp)
            Console.WriteLine($"   cut {bp.Type} {bp.OperativePart?.Profile?.ProfileString}");
    }
}
```

Realny wynik takiego podglądu:

```
=== Einzelteil Blech (mark [31758])
-- drawing Part
   model obj = Tekla.Structures.Model.ContourPlate
   name=Rippe profil=BL10
   bryła 10 x 65.5 x 180.8  -> max=180.8
   -- GetBolts --      razem=0
   -- GetBooleans --   razem=0
```

A tak wygląda blacha ze ścięciami — przypadek, który do v1.3 był mylony z
blachą z otworami:

```
=== Einzelteil Blech (mark [31202])
   name=Blech profil=BL5
   bryła 5 x 100 x 200
   -- GetBolts --      razem=0
   cut BOOLEAN_CUT BL210
   cut BOOLEAN_CUT BL210
```

Właśnie ten odczyt pokazał, że kryterium było złe: porównywano 300 mm z **max**
wymiarem (180,8), a decydować powinien krótszy wymiar płaszczyzny.

### Co warto wypisywać

| Obiekt | Przydatne |
|---|---|
| `Part` (model) | `GetSolid()` min/max, `GetBolts()`, `GetBooleans()`, `Profile.ProfileString` |
| `RadiusDimension` | `ArcPoint1/2/3`, `Distance`, policzony circumcenter i promień |
| `StraightDimensionSet` | `Distance` + `GetObjects()` → `StraightDimension.StartPoint/EndPoint` |
| `Mark` | `InsertionPoint`, `GetAxisAlignedBoundingBox()` |
| `View` | `Attributes.Scale`, `GetAxisAlignedBoundingBox()` (⚠️ w mm na papierze) |

### Listowanie i przełączanie rysunków

Przydaje się, żeby przetestować konkretny przypadek bez klikania w Tekli:

```csharp
var drawings = dh.GetDrawings();          // DrawingEnumerator
while (drawings.MoveNext()) { /* .Name, .Mark, .Title1..3 */ }

dh.SetActiveDrawing(drawing, true);       // true = POKAZ w edytorze
```

⚠️ **Drugi argument nazywa się `showDrawing` i domyślnie trzeba go podać jako
`true`.** Przy `false` rysunek staje się aktywny tylko w API — `GetActiveDrawing()`
zwraca nowy, `IsAnyDrawingOpen()` też — ale **ekran operatora się nie zmienia**.
Łatwo z tego wyciągnąć fałszywy wniosek, że API nie umie otwierać rysunków;
umie. Trzy przeciążenia:

```csharp
bool SetActiveDrawing(Drawing drawing);
bool SetActiveDrawing(Drawing drawing, bool showDrawing);
bool SetActiveDrawing(Drawing drawing, bool showDrawing, bool forceOpen);
```

Sprawdzone na `[31345]`: `SetActiveDrawing(d, true)` zwróciło `True`, a operator
potwierdził, że widzi rysunek na ekranie. Przydają się też
`IsAnyDrawingOpen()`, `CloseActiveDrawing(bool save)` i `SaveActiveDrawing()`.

**Wniosek praktyczny:** cały cykl „wybierz kandydata → otwórz → zmierz" da się
zrobić z kodu, bez proszenia operatora o klikanie. Człowiek jest potrzebny
dopiero do oceny, czy wynik *ładnie wygląda*.

Sam wybór kandydata nie wymaga nawet otwierania — `GetModelObjectIdentifiers`
działa na zamkniętym rysunku (patrz niżej).

## Uruchamianie bez UI

Do szybkiego testu bez klikania (też tymczasowy przełącznik):

```csharp
if (args.Length > 0 && args[0] == "--testrun")
{
    var service = new RadiusDimensionService();
    var result = service.AutoPlaceWithCollisionAvoidance(Console.WriteLine);
    Console.WriteLine($"MovedCount={result.MovedCount}, TotalCount={result.TotalCount}");
    return;
}
```

```bash
cd bin/x64/Debug/net48
./RadiusDimensionMover.exe --testrun
```

**Pamiętaj usunąć rusztowanie przed commitem** — wydawany program ma tylko
`Main()` uruchamiające `MainForm`.

## Weryfikacja wzrokowa

Program nie czyta ekranu i nie powinien, ale **człowiek sprawdzający wynik
musi zobaczyć rysunek**. Jeśli robisz zrzut okna Tekli do weryfikacji, użyj
`PrintWindow` z flagą `PW_RENDERFULLCONTENT = 2` — jest odporny na zasłonięcia
innymi oknami. `Graphics.CopyFromScreen` łapie to, co faktycznie jest na
wierzchu, i potrafi pokazać cudze okno zamiast Tekli.

## Porównanie z układem ułożonym ręcznie

To najskuteczniejsze narzędzie, jakie powstało w tym projekcie, i warto po nie
sięgnąć przy każdej zmianie reguł rozstawiania. Zamiast zgadywać, czego
operator oczekuje — **zmierz to**.

Metoda:

1. Operator cofa rysunek do stanu domyślnego (`Ctrl+Z`).
2. Zrzut stanu do pliku: wszystkie `Distance`, atrybuty `Placing`, geometria
   łuków, pozycje opisów, `Distance` zestawów wymiarowych, bboxy widoków.
3. Operator ustawia wymiary **ręcznie, tak jak mają być**.
4. Drugi zrzut i porównanie.

Z różnicy `Distance` wychodzi **wprost** oczekiwana reguła — znak mówi, po
której stronie łuku ma być tekst, wartość mówi, jak daleko.

⚠️ **Dopasowuj wymiary po współrzędnych łuku, nie po numerze.** Kolejność w
`GetAllObjects()` **nie jest stabilna** między uruchomieniami — sprawdzone,
`R#1` był raz lewym, raz prawym `R5` na tym samym rysunku.

Co to dało na `[31339]`:

| | Ręcznie | Program (v1.6) |
|---|---|---|
| `R5` wklęsłe | **+34,75** / **+33,36** | +46,69 / +46,69 |
| `R20` wypukłe | **−21,13** / **−24,09** | −28,49 / −28,49 |

Znaki zgodne **4 na 4** — to potwierdziło kryterium wypukłości i ustaliło
semantykę znaku `Distance`. Program stawia teksty dalej, bo przechodzi **za**
skrajną linią wymiarową, a operator wsunął je **pod** nią; świadomie zostawione
tak, jak robi program.

---

## Szukanie rysunku do konkretnego przypadku

Idź **od rysunków do części**, nie odwrotnie — pozycja w modelu może w ogóle nie
mieć rysunku (pozycja 17261 nie miała).

```csharp
var drawings = dh.GetDrawings();
while (drawings.MoveNext())
{
    var d = drawings.Current;
    if (!(d is SinglePartDrawing)) continue;

    // NIE wymaga otwierania rysunku - caly przelot to sekundy
    foreach (var id in dh.GetModelObjectIdentifiers(d))
    {
        if (model.SelectModelObject(id) is Tekla.Structures.Model.Part p)
        {
            // ...filtruj po tym, czego szukasz
        }
    }
}
```

Wyniki takiego przelotu po modelu, na którym pracowano (2298 rysunków, 4594
części, 1685 blach konturowych, **696 z zaokrągleniem na konturze**):

| Szukany przypadek | Ile znaleziono | Przykłady |
|---|---|---|
| Blacha ze ścięciem, bez śrub (test filtra otworów) | 12+ | `[31202]`, `[31203]`, `[31204]` |
| **Zaokrąglenie wklęsłe** | 20 | `[31339]`, `[31343]`, `[31345]`, `[31430]`, `[31595]`, `[31634]`, `[31650]`, `[31659]` |
| **Blacha skośna w modelu** (bbox grubszy niż profil) | 8 | `[11227]` (BL15, bbox 145×246×260), `[21145]`, `[11178]` |
| Rysunek zestawczy z kilkoma częściami | 119 | `[231517]` (5 części), `[231.507]` (48 części) |

---

## Typowe objawy

| Objaw | Gdzie szukać |
|---|---|
| Wszystkie wymiary po złej stronie | `OutwardSign` |
| Wymiary za daleko / za blisko | `OutsideClearancePaperMm`, potem `OutsideCorridorFraction` |
| Wymiar w środku, choć nie powinien | `InsideMinShortFaceMm`, `InsideRoomRadiusFactor`, liczba otworów w logu |
| Tekst wymiaru R **na innym wymiarze** | sprawdź `Wykryto N lini(i) wymiarowych` — jeśli `0`, test przecięcia nie ma z czym porównywać |
| Wymiar na zewnątrz, choć mógłby w środku | to samo + w logu `wycięcia: M (okrągłych: K)` — jeśli `K > 0`, a otworów nie widać, wzorzec `RoundProfilePattern` trafił w nieokrągły profil |
| Tekst wcięcia leci **w materiał** | brak adnotacji `łuk WKLĘSŁY` w logu — wypukłość nierozpoznana. Sprawdź, czy część jest `ContourPlate` i czy promień wymiaru zgadza się z `Chamfer.X` narożnika |
| Wymiary **nie** są wyrównane, choć idą w tę samą stronę | `DiagonalTieTolerance` — przy `1.0` grupowanie kierunków pod 45° znów robi się losowe |
| Tekst **dotyka** łańcucha wymiarowego | `OutsideClearancePaperMm`; pamiętaj, że prostopadle zostaje z niego tylko `cos(45°)` |
| Opisy nachodzą na wymiar | `LeaderCheckLengthFactor` (za krótki zasięg), potem `MarkClearanceMm` |
| Opis odsunięty **na linię wymiarową** | sprawdź w logu `Wykryto N lini(i) wymiarowych` — jeśli `0`, nie zebrano przeszkód |
| Opisy odjechały od otworów | `MarkClearanceMm` za duży, `MarkMaximalDistanceMm` |
| Jeden wymiar odjechał i pociągnął za sobą inne | wyrównanie działa na najdalszym w grupie — sprawdź `linie wymiarowe sięgają` dla każdego z nich |
| `GetConnectionStatus()` = false przy działającej Tekli | brak `TSAppConfigPatcherTask` / zły `.exe.config` |
| Przycisk nie reaguje na zmianę rysunku | zdarzenia niezarejestrowane — patrz log przy starcie |
| Powiadomienie o aktualizacji przy aktualnej wersji | rozjazd `<Version>` w `.csproj` z tagiem release |
| Brak powiadomienia, choć nowsza wersja jest | sprawdź log; przy braku obu linii o wersji to problem z siecią, nie z programem |

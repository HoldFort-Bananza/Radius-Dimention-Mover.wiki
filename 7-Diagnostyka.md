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
  -> tekst NA ZEWNĄTRZ: linie wymiarowe sięgają 79mm, prześwit 8mm na papierze.
     (Distance na papierze = -23,8 przy skali 5)
  Część: płaszczyzna 168 x 175mm, śruby: 3, wycięcia: 0 (okrągłych: 0), promień łuku 20mm.
  -> tekst NA ZEWNĄTRZ: linie wymiarowe sięgają 79mm, prześwit 8mm na papierze.
     (Distance na papierze = -23,8 przy skali 5)
  Wykryto 6 lini(i) wymiarowych jako przeszkody.
  Opis odsunięty o 19mm - prześwit 14mm.
  Opis odsunięty o 9mm - prześwit 13mm.
```

### Jak czytać log

| Linia | Co mówi |
|---|---|
| `Część: płaszczyzna A x B, śruby: N, wycięcia: M (okrągłych: K)` | Dane, na których oparta jest decyzja. `A` to **krótszy** wymiar — porównaj z `InsideMinShortFaceMm`. Za otwory liczy się `N + K`, **nie** `N + M`: `M − K` to ścięcia i wcięcia, które w środku niczego nie zajmują. Duże `M` przy `K = 0` to normalna, ścinana blacha. |
| `Droga do środka przecina inny wymiar` | Warunki rozmiarowe dopuszczały środek, ale linia odniesienia weszłaby w wymiar — przekierowano na zewnątrz. |
| `-> tekst NA ZEWNĄTRZ: linie wymiarowe sięgają Xmm` | Jak daleko sięga opis elementu w tym kierunku — na tej podstawie liczona jest odległość. `(brak w tym kierunku)` = użyto wartości zapasowej. |
| `Wyrównano N wymiar(y) idące w stronę ...` | Wymiary z tej grupy zostały dociągnięte do najdalszego, żeby leżały w jednej linii. Brak tej linii = nie było grupy z co najmniej dwoma wymiarami w tę samą stronę. |
| `(Distance na papierze = X przy skali S)` | Faktycznie zapisana wartość. `Distance` jest w mm **na papierze** — jeśli wygląda 5× za duża, sprawdź konwersję. |
| `Wykryto N lini(i) wymiarowych jako przeszkody` | Ile linii wymiarowych program bierze pod uwagę, żeby nie wepchnąć tam opisu. **`0` przy rysunku z wymiarami = coś nie działa.** |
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

dh.SetActiveDrawing(drawing, false, false);
```

Uwaga: zmienia aktywny rysunek u użytkownika — nie rób tego bez uzgodnienia.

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

## Typowe objawy

| Objaw | Gdzie szukać |
|---|---|
| Wszystkie wymiary po złej stronie | `OutwardSign` |
| Wymiary za daleko / za blisko | `OutsideClearancePaperMm`, potem `OutsideCorridorFraction` |
| Wymiar w środku, choć nie powinien | `InsideMinShortFaceMm`, `InsideRoomRadiusFactor`, liczba otworów w logu |
| Tekst wymiaru R **na innym wymiarze** | sprawdź `Wykryto N lini(i) wymiarowych` — jeśli `0`, test przecięcia nie ma z czym porównywać |
| Wymiar na zewnątrz, choć mógłby w środku | to samo + w logu `wycięcia: M (okrągłych: K)` — jeśli `K > 0`, a otworów nie widać, wzorzec `RoundProfilePattern` trafił w nieokrągły profil |
| Opisy nachodzą na wymiar | `LeaderCheckLengthFactor` (za krótki zasięg), potem `MarkClearanceMm` |
| Opis odsunięty **na linię wymiarową** | sprawdź w logu `Wykryto N lini(i) wymiarowych` — jeśli `0`, nie zebrano przeszkód |
| Opisy odjechały od otworów | `MarkClearanceMm` za duży, `MarkMaximalDistanceMm` |
| Jeden wymiar odjechał i pociągnął za sobą inne | wyrównanie działa na najdalszym w grupie — sprawdź `linie wymiarowe sięgają` dla każdego z nich |
| `GetConnectionStatus()` = false przy działającej Tekli | brak `TSAppConfigPatcherTask` / zły `.exe.config` |
| Przycisk nie reaguje na zmianę rysunku | zdarzenia niezarejestrowane — patrz log przy starcie |
| Powiadomienie o aktualizacji przy aktualnej wersji | rozjazd `<Version>` w `.csproj` z tagiem release |
| Brak powiadomienia, choć nowsza wersja jest | sprawdź log; przy braku obu linii o wersji to problem z siecią, nie z programem |

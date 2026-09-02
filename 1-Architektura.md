# 1. Architektura

## Pliki źródłowe

| Plik | Odpowiedzialność |
|---|---|
| `Program.cs` | Punkt wejścia. Nic więcej — uruchamia `MainForm`. |
| `MainForm.cs` | Całe UI (jeden przycisk + status + log), połączenie z Teklą, nasłuch zdarzeń Tekli, zapis logu do pliku. |
| `RadiusDimensionService.cs` | **Cała logika.** Czytanie rysunku, liczenie pozycji, zapis do Tekli. Nie zna UI. |
| `UpdateCheck.cs` | Sprawdzenie przy starcie, czy na GitHubie jest nowsza wersja. Milczy, gdy wszystko aktualne. |
| `RadiusDimensionMover.csproj` | .NET Framework 4.8, x64, WinForms. Pakiety NuGet `Tekla.Structures*` 2025.0.0. |
| `installer/setup.iss` | Inno Setup — instalator. |
| `installer/fetch-dependencies.ps1` | Pobiera biblioteki Tekla Open API z nuget.org **przy instalacji**. |
| `installer/TeklaEULA.txt` | Licencja Trimble/Tekla pokazywana w instalatorze. |

Podział jest prosty i warto go trzymać: **`MainForm` nie liczy geometrii, a
`RadiusDimensionService` nie dotyka UI.** Serwis komunikuje się z UI wyłącznie
przez `Action<string> log` i zwracany `MoveResult`.

## Dlaczego osobny .exe, a nie makro Tekli

Program używa dokładnie tego samego API co makra uruchamiane z wnętrza Tekli
(`DrawingHandler`), ale jest osobnym procesem. Zaleta: normalny cykl
budowania i debugowania w Visual Studio, własne UI, własny log.

Wymaga to pakietu `TSAppConfigPatcherTask` (patrz `.csproj`) — bez niego plik
`.exe.config` nie jest poprawnie generowany i `GetConnectionStatus()` **zawsze
zwraca false**, nawet gdy Tekla działa z otwartym modelem. To architektura
„gacless" w Tekli 2024/2025.

## Przepływ jednego kliknięcia

```
MainForm.RunButton_Click
  |
  +- RadiusDimensionService.AutoPlaceWithCollisionAvoidance(log)
       |
       +- 1. polaczenie + pobranie aktywnego rysunku
       +- 2. jedno przejscie po arkuszu: zbierz RadiusDimension[] i Mark[]
       |
       +- 3. TightenMarks(...)                        <- etap 1
       |      dla kazdego opisu: PlacingAttributes = auto z ciasnym zakresem
       |    CommitChanges()
       |
       +- 4. CollectDimensionLines(view)  -> List<Segment>
       |      linie wymiarowe jako przeszkody, czytane RAZ
       |
       +- 5. dla kazdego wymiaru R:                   <- etap 2, faza liczenia
       |      ComputePlan(...)  ->  PlacementPlan  (nic nie zapisuje)
       |        +- CircumCenter(ArcPoint1,2,3) -> srodek + promien + kierunek
       |        +- GetPartFacts(...)           -> plaszczyzna + liczba otworow
       |        +- decyzja wewnatrz/zewnatrz   (w tym test przeciecia)
       |        +- odleglosc                   (z zasiegu linii wymiarowych)
       |      (jesli null -> PlaceUsingFreeMode jako wariant awaryjny)
       |
       +- 6. AlignPlans(plans)                        <- etap 2, wyrownanie
       |      grupuje po kierunku i dociaga do najdalszego w grupie
       |
       +- 7. dla kazdego planu: ApplyPlan(...) -> Modify() + LeaderRay
       |    CommitChanges()
       |
       +- 8. NudgeMarksOffLeaders(marks, rays, obstacles)   <- etap 3
              rzut opisu na promien leadera; jesli za blisko,
              przesun prostopadle w miejsce realnie wolne
            CommitChanges()
```

**Dlaczego liczenie jest oddzielone od zapisu:** wyrównanie wymiarów wymaga
znajomości **wszystkich** planów naraz. Gdyby każdy wymiar był zapisywany od
razu, nie byłoby czego wyrównywać — stąd `PlacementPlan`, `AlignPlans` i
`ApplyPlan` jako trzy osobne kroki.

**Trzy etapy, każdy to jedno przejście po obiektach i jeden `CommitChanges()`.**
Kolejność nie jest przypadkowa:

- opisy trzeba **najpierw** dociągnąć (inaczej wiszą daleko i etap 3 liczyłby
  kolizje dla nieaktualnych pozycji),
- wymiary R muszą być ustawione **przed** etapem 3, bo dopiero wtedy znamy
  promienie linii odniesienia,
- odsuwanie opisów jest **na końcu**, bo to korekta względem gotowych wymiarów.

## Klasy pomocnicze w serwisie

| Typ | Rola |
|---|---|
| `MoveResult` | Wynik dla UI: ile wymiarów znaleziono, ile ustawiono. |
| `LeaderRay` (prywatna) | Półprosta linii odniesienia: punkt startowy na łuku, kierunek, długość do sprawdzania kolizji. |
| `PartFacts` (prywatna) | Dane części z modelu: `FaceLongMm`, `FaceShortMm`, `BoltCount`, `RoundCutCount`, `TotalCutCount`, `ShapeByRadius`, `Valid`. `HoleCount` = `BoltCount + RoundCutCount` — `TotalCutCount` jest tylko do logu. `ShapeByRadius` mówi, czy zaokrąglenie o danym promieniu jest wypukłe (`+1`), wklęsłe (`-1`) czy sprzeczne (`0`). |

## Stan i UI

Program **nie trzyma żadnego stanu** między kliknięciami — nie ma historii
cofania ani śledzenia „na którym rysunku już przesuwano".

- **Cofanie**: zwykłe **Ctrl+Z** w Tekli.
- **Przycisk jest zawsze aktywny.** Wcześniej blokował się po przesunięciu, ale
  Tekla nie zgłasza zdarzenia przy Ctrl+Z, więc po cofnięciu przycisk zostawał
  szary i nie było jak przesunąć ponownie. Ponowne przesunięcie jest
  nieszkodliwe (wymiary są liczone od nowa z tych samych danych).
- **Podpis pod przyciskiem** pokazuje aktualnie otwarty rysunek. Aktualizuje go
  `RefreshState()` wołane ze zdarzeń Tekli.

## Sprawdzanie aktualizacji

Przy starcie `MainForm` odpala w tle `UpdateCheck.StartInBackground(...)`. Ten
pyta API GitHuba o najnowszy tag release, porównuje z wersją własnego assembly
i **tylko gdy release jest nowszy** woła callback, który pokazuje klikalny pasek
nad przyciskiem.

Trzy zasady, które ta ścieżka musi spełniać:

- **Cisza, gdy aktualne.** Brak internetu, błąd API, nieznana odpowiedź — też
  cisza. Wynik trafia wyłącznie do logu sesji.
- **Nigdy nie blokuje startu.** `Task.Run` + 5-sekundowe limity; UI nie czeka
  na sieć.
- **Nigdy nie wywala programu.** Każdy wyjątek jest tłumiony — to funkcja
  pomocnicza.

⚠️ **Wersja występuje w trzech miejscach, które muszą się zgadzać:**

| Gdzie | Co |
|---|---|
| `RadiusDimensionMover.csproj` | `<Version>1.10.0</Version>` |
| `installer/setup.iss` | `#define MyAppVersion "1.3"` |
| GitHub | tag release `v1.10` |

Rozjazd = błędne powiadomienie o aktualizacji (albo brak powiadomienia, gdy
powinno być).

## Nasłuch zdarzeń Tekli

Wzorzec przejęty z projektu `HFT_Organizer_Mostowy` (`UI/MainForm.cs`,
`RegisterTeklaEvents`):

```csharp
_drawingEvents = new Tekla.Structures.Drawing.UI.Events();
_drawingEvents.DrawingLoaded        += OnTeklaContextChanged;  // wejście na inny rysunek
_drawingEvents.DrawingEditorOpened  += OnTeklaContextChanged;
_drawingEvents.DrawingEditorClosed  += OnTeklaContextChanged;
_drawingEvents.Register();

_modelEvents = new Tekla.Structures.Model.Events();
_modelEvents.TeklaStructuresExit += OnTeklaExited;
_modelEvents.Register();
```

Dwie rzeczy, o których łatwo zapomnieć:

1. **Zdarzenia przychodzą z wątku Tekli** — do UI trzeba wrócić przez
   `BeginInvoke` (`UiInvoke()` w `MainForm`). Bez tego ruszanie kontrolkami
   rzuci wyjątkiem.
2. **Po utracie połączenia trzeba wyrejestrować zdarzenia** — rejestracje
   wskazują na nieistniejący proces i po ponownym starcie Tekli program nigdy
   nie dostanie już żadnego zdarzenia. Dlatego `TryConnectAndWatch()` woła
   `UnregisterTeklaEvents()` i wznawia timer ponawiający próbę.

Timer (`_connectRetryTimer`, 3 s) chodzi **tylko dopóki nie ma połączenia** —
po podłączeniu jest zatrzymywany, żeby nie pingować Tekli bez potrzeby.

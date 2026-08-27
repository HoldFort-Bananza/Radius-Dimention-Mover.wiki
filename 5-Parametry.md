# 5. Parametry

Wszystkie stałe siedzą na górze `RadiusDimensionService.cs`. Nie ma pliku
konfiguracyjnego ani pól w UI — świadomie, bo program ma działać „na jedno
kliknięcie, bez podawania zmiennych".

---

## Rozstawianie wymiarów R

| Stała | Wartość | Co robi |
|---|---|---|
| `OutwardSign` | `-1.0` | Znak `Distance` odpowiadający kierunkowi **na zewnątrz**. |
| `InsideRoomRadiusFactor` | `3.0` | Wewnątrz tylko gdy krótszy wymiar płaszczyzny ≥ 3× promień łuku. |
| `InsideMinShortFaceMm` | `60.0` | Wewnątrz tylko gdy krótszy wymiar płaszczyzny ≥ 60 mm. |
| `InsideFraction` | `0.35` | Głębokość wejścia w część = ułamek **krótszego** wymiaru płaszczyzny. |
| `OutsideClearancePaperMm` | `8.0` | Prześwit **na papierze** za najdalszą linią wymiarową. |
| `OutsideFallbackPaperMm` | `10.0` | Odsunięcie na papierze, gdy w tym kierunku nie ma żadnej linii wymiarowej. |
| `OutsideCorridorFraction` | `0.5` | Połowa szerokości korytarza (× krótszy wymiar płaszczyzny), w którym szukamy linii wymiarowych. |
| `RoundProfilePattern` | `^(RD\|RO\|D\|O)\d` | Które wycięcie liczy się jako **otwór** — po profilu części operacyjnej. |

### `OutwardSign` — kiedy zmienić

Jeśli **wszystkie** wymiary R zaczną lądować po złej stronie (do środka, gdy
powinny na zewnątrz), zmień `-1.0` na `1.0`. Nie ma sensu kombinować inaczej —
konwencja jest globalna.

Wartość ustalona empirycznie: API nie pozwala jej wyliczyć, ale kilkanaście
niezależnych pomiarów na trzech rysunkach dało za każdym razem ten sam wynik.

### `InsideMinShortFaceMm`

Zgrubny filtr „czy blacha jest dość szeroka, żeby tekst miał gdzie usiąść".

| Wartość | Skutek |
|---|---|
| `60.0` (**obecnie**) | Wąskie blachy też mogą dostać tekst w środku. |
| `120.0` | Tylko szerokie blachy. |
| bardzo duża | Praktycznie wyłącza umieszczanie wewnątrz. |

Historycznie musiał wynosić 120 mm, ale **tylko dlatego, że `Distance` było
zapisywane w złych jednostkach** i tekst przelatywał pięciokrotnie za daleko.
Po poprawce jednostek właściwym zabezpieczeniem jest sprawdzenie, czy droga do
środka nie przecina innego wymiaru — patrz [Algorytm](2-Algorytm). Ten próg
jest już tylko dodatkiem.

### `RoundProfilePattern` — co jest otworem

`GetBooleans()` zwraca **każdą** operację boole'owską, więc bez filtra ścięty
narożnik liczyłby się jak otwór i wypychał tekst na zewnątrz bez potrzeby. Za
otwór uznajemy wycięcie (`BOOLEAN_CUT`) częścią o **okrągłym** profilu:

| Profil części operacyjnej | Otwór? |
|---|---|
| `RD22`, `D48.30` (pręt okrągły) | **tak** |
| `RO48.3*3.6`, `O33.7*3.2` (rura) | **tak** |
| `BL210`, `PL3.0`, `PLT80` (blacha) | nie — ścięcie / wcięcie |

Prefiksy pochodzą ze skanu wszystkich 5532 operacji boole'owskich w modelu —
tabela z liczbami w [Faktach o API](3-API-Tekli).

**Kiedy zmienić.** Gdy w Twoim modelu otwory robi się profilem o innej nazwie
(np. własnym profilem parametrycznym) — dopisz prefiks do alternatywy. Cyfra po
prefiksie jest tam celowo: bez niej wzorzec trafiałby w dowolną nazwę własną na
`D` lub `O`.

⚠️ Nie usuwaj wymogu `BOOLEAN_CUT`. `BOOLEAN_ADD` **dodaje** materiał, a
`BOOLEAN_WELDPREP` to przygotowanie spoiny — żadne z nich nie jest otworem.

### `InsideFraction`

Ułamek **krótszego wymiaru płaszczyzny** (w modelu). Na blachy 141 mm
szerokości daje ~49 mm — tekst siedzi w środku przy narożniku.

### `OutsideClearancePaperMm` i spółka

Odległość na zewnątrz **nie jest** ułamkiem rozmiaru części: wynika z tego,
dokąd sięgają linie wymiarowe w danym kierunku (rzut ich końców na kierunek
„na zewnątrz"), plus ten stały prześwit **na papierze**.

Dlaczego na papierze: `Distance` przyjmuje mm na papierze, a czytelność
rysunku też jest kwestią papieru, nie rozmiaru blachy. Wcześniejszy ułamek
rozmiaru części dawał na blachy 175 mm 3,5 mm na papierze — tekst na konturze.

- za mało → tekst blisko łańcuchów wymiarowych
- za dużo → niepotrzebnie długie leadery

`OutsideCorridorFraction` decyduje, które linie wymiarowe „dotyczą" tego
wymiaru. Za wąski korytarz → program nie zauważy łańcucha i tekst wyląduje na
nim; za szeroki → weźmie pod uwagę linie z drugiego końca części i odsunie
tekst za daleko.

## Wyrównywanie wymiarów

**Nie ma tu żadnej stałej do regulacji** — wyrównanie jest bezwarunkowe i
wynika z geometrii. Wymiary idące w tę samą stronę (góra / dół / lewo / prawo)
są dociągane do najdalszego z nich, żeby ich teksty leżały w jednej linii.

Dwie rzeczy, które warto wiedzieć, gdyby wynik zaskoczył:

- **Wyrównanie tylko wydłuża, nigdy nie skraca.** Każda odległość została
  policzona tak, żeby ominąć przeszkody w swoim kierunku; skrócenie mogłoby
  wepchnąć wymiar z powrotem na linię wymiarową.
- **Wymiary umieszczone WEWNĄTRZ części są pomijane.** Tam nie chodzi o równy
  szereg, a o zmieszczenie się w obrysie.

Skutek uboczny: jeśli jeden wymiar w grupie musi odejść daleko (bo w jego
kierunku sięga długi łańcuch wymiarowy), pozostałe z tej grupy pójdą za nim.
To zamierzone — równy szereg jest wart tej ceny. Jeśli w praktyce okaże się, że
nie, sensownym miejscem na zmianę jest `AlignPlans` w
`RadiusDimensionService.cs`.

Szczegóły działania: [Algorytm → 2e](2-Algorytm).

## Odsuwanie opisów od linii odniesienia

| Stała | Wartość | Co robi |
|---|---|---|
| `MarkClearanceMm` | `12.0` | Minimalny prześwit **ponad** połowę przekątnej opisu (mm w modelu). |
| `LeaderCheckLengthFactor` | `1.5` | Długość sprawdzanego odcinka linii odniesienia = `\|Distance\| + 1,5 × rozmiar części`. |

### `MarkClearanceMm`

Jedyna stała do regulacji „jak daleko odsuwać opisy". Przy 12 mm na
rzeczywistym rysunku wyszły korekty 9 mm i 19 mm.

- za mało → opisy dalej stykają się z tekstem wymiaru
- za dużo → opisy odjeżdżają niepotrzebnie od swoich otworów

### `LeaderCheckLengthFactor`

Musi być **hojne**, bo API nie podaje pozycji tekstu wymiaru. Na blachy 175 mm
przy `Distance = 17` opis stykający się z tekstem leżał ~140 mm wzdłuż
promienia — przy ciasnym oszacowaniu program w ogóle nie widział kolizji
(log mówił „żaden opis nie kolidował", a wizualnie nachodziły).

Przeszacowanie jest tanie: opis leżący dalej i tak zostanie odsunięty tylko
prostopadle i tylko o brakującą różnicę.

---

## Dociąganie opisów (etap 1)

| Stała | Wartość | Co robi |
|---|---|---|
| `MarkSearchMarginMm` | `15.0` | `SearchMargin` dla auto-rozstawiania opisów. |
| `MarkMinimalDistanceMm` | `10.0` | Minimalna odległość opisu od tego, co opisuje. |
| `MarkMaximalDistanceMm` | `60.0` | **Maksymalna** — to sedno; domyślne 0 znaczy „bez limitu". |

Te trzy są w mm **na papierze** i dzielone przez `View.Attributes.Scale` przed
wysłaniem do API (patrz [Jednostki](3-API-Tekli#jednostki)).

---

## Wariant awaryjny (`Placing=Free`)

| Stała | Wartość | Co robi |
|---|---|---|
| `SearchMarginMm` | `30.0` | Margines szukania dla silnika Tekli. |
| `MinimalDistanceMm` | `15.0` | Dolna granica zakresu szukania. |
| `MaximalDistanceMm` | `300.0` | Górna granica zakresu szukania. |
| `ResetDistanceMm` | `4.0` | Neutralna wartość przy resecie `Fixed` → `Free`. |

Używane tylko gdy geometrii nie da się policzyć. Zmiana ich nie wpływa na
normalne działanie programu.

---

## UI

| Stała | Wartość | Co robi |
|---|---|---|
| `ConnectRetryIntervalMs` | `3000` | Jak często ponawiać próbę połączenia, **dopóki** nie ma Tekli. Po połączeniu timer jest zatrzymywany. |

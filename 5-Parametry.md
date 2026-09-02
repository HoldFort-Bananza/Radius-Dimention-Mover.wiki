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
| `InsideMinShortFaceMm` | `120.0` | Wewnątrz tylko gdy krótszy wymiar płaszczyzny ≥ 120 mm. |
| `InsideFraction` | `0.35` | Głębokość wejścia w część = ułamek **krótszego** wymiaru płaszczyzny. |
| `OutsideClearancePaperMm` | `14.0` | Prześwit **na papierze** za najdalszą linią wymiarową. |
| `OutsideFallbackPaperMm` | `10.0` | Odsunięcie na papierze, gdy w tym kierunku nie ma żadnej linii wymiarowej. |
| `OutsideCorridorFraction` | `0.5` | Połowa szerokości korytarza (× krótszy wymiar płaszczyzny), w którym szukamy linii wymiarowych. |
| `MinTextGapPaperMm` | `15.0` | Minimalny odstęp **między tekstami** dwóch wymiarów R (mm papieru). |
| `SheetEdgeMarginPaperMm` | `12.0` | Rozsuwanie nigdy nie wyprowadzi tekstu bliżej niż tyle od krawędzi arkusza. |
| `LeaderEndMarginPaperMm` | `8.0` | O tyle tekst musi minąć **koniec** cudzej linii odniesienia. |
| `MinInsideLeaderPaperMm` | `4.0` | Dolna granica długości linii przy skracaniu wymiaru wewnętrznego. |
| `InsideRayMarginPaperMm` | `15.0` | Zapas odcinka testu „droga do środka”, w mm **papieru** × skala. |
| `OutsideSheetMarginPaperMm` | `25.0` | Tekst nigdy nie ląduje bliżej niż tyle od krawędzi **papieru**. |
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
| `60.0` | Wąskie blachy też mogą dostać tekst w środku. |
| `120.0` (**obecnie**) | Tylko szerokie blachy. |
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

#### Skąd wzięło się 120 — i dlaczego wróciło

Ta stała ma mylącą historię: było `120`, na życzenie zeszła do `60`, a od
**v1.6** znów jest `120`. Warto wiedzieć dlaczego, żeby nie obniżyć jej po raz
trzeci bez potrzeby.

Obniżenie do `60` wyszło z założenia, że po naprawieniu jednostek `Distance`
właściwą linią obrony jest **test przecięcia drogi do środka**. Okazało się
niepełne: ten test wyłapuje kolizję z **innym wymiarem**, a nie sytuację, w
której tekst po prostu nie ma gdzie usiąść w wąskiej blasze.

Wartość `120` jest **zmierzona**, nie wybrana:

| Blacha | Krótszy wymiar | Ocena operatora |
|---|---|---|
| `[31202]` 100 × 200 | 100 mm | „ledwo co się mieści" |
| `[31571]` 141 × 538 | 141 mm | w środku wygląda dobrze |

Próg musi więc leżeć **między 100 a 141**. `120` to okrągła wartość, która
odrzuca pierwszą blachę i przepuszcza drugą.

#### Ile rysunków ta zmiana dotyczy

Zmierzone przelotem po całym modelu, bez otwierania rysunków — **1999** rysunków
pojedynczych części, z czego wymiar `R` w ogóle powstaje na **125** (tylko tyle
blach ma zaokrąglenie na konturze).

| | Rysunków | Wpływ progu |
|---|---|---|
| ma otwory | 29 | żaden — otwory i tak wypychają tekst na zewnątrz |
| za wąskie na oba progi | 13 | żaden — zawsze na zewnątrz |
| dość szerokie na oba progi | 55 | żaden — nadal może być w środku |
| **szerokość 60–120 mm** | **28** | **zmiana: było w środku, teraz na zewnątrz** |

Czyli podniesienie progu dotyka **28 z 125** rysunków (22%) — i to dokładnie
tych, o których operator powiedział „ledwo co się mieści". To górna granica:
część z nich test przecięcia drogi do środka wypychał na zewnątrz już wcześniej.

Przykłady zmienionych: `[11179]` (110 mm), `[11286]` (96 mm), `[11353]` (75 mm),
`[31299]` (66 mm).

> **Przy okazji — skala projektu.** Program ma znaczenie dla **125 rysunków**, a
> nie 2298. Warto o tym pamiętać, oceniając, ile pracy wart jest kolejny
> przypadek brzegowy.

### `InsideFraction`

Ułamek **krótszego wymiaru płaszczyzny** (w modelu). Na blachy 141 mm
szerokości daje ~49 mm — tekst siedzi w środku przy narożniku.

### `OutsideSheetMarginPaperMm` — dlaczego aż 25 mm

Bo margines liczy się od krawędzi **papieru**, a musi pokryć dwie rzeczy naraz,
z których **żadnej API nie podaje**:

1. **odsunięcie ramki** rysunku od brzegu papieru — ramki nie da się odczytać,
   patrz [Ślepe uliczki](4-Slepe-uliczki), punkt 18,
2. **rozmiar samego tekstu**, który rozciąga się wokół punktu zaczepienia —
   `RadiusDimension` nie podaje rozmiaru tekstu tak samo, jak nie podaje jego
   położenia.

Przy `12.0` operator zgłosił, że tekst **dotyka górnej ramki**, co przy druku
groziłoby ucięciem: „po to jest granica by się zatrzymać przed nią, nie na niej”.
Przy `25.0` górna krawędź jest czysta (sprawdzone na `[31608]`, A3, skala 1:10).

⚠️ Zacisk działa **równomiernie z czterech stron**. Problem występuje w praktyce
tylko przy **górnej** krawędzi, bo tam trafiają wymiary z grupy wyrównania
„w stronę góry”. Gdyby kiedyś 25 mm okazało się za dużo przy bokach, właściwą
zmianą jest **osobny margines dla góry**, nie obniżenie wspólnej wartości.

### `DiagonalTieTolerance`

`0.999`. Nie dotykaj bez czytania [Algorytmu](2-Algorytm#2e-wyr%C3%B3wnanie-wymiar%C3%B3w-id%C4%85cych-w-t%C4%99-sam%C4%85-stron%C4%99).

Zaokrąglony narożnik daje kierunek dokładnie pod 45°, więc `|DirX|` i `|DirY|`
są równe z dokładnością do szumu. Ta stała rozstrzyga remis **na stronę
pionu**. Wartość `1.0` przywróciłaby losowość grupowania — dokładnie ten błąd,
który naprawiono w v1.5.

### `OutsideClearancePaperMm` i spółka

Odległość na zewnątrz **nie jest** ułamkiem rozmiaru części: wynika z tego,
dokąd sięgają linie wymiarowe w danym kierunku (rzut ich końców na kierunek
„na zewnątrz"), plus ten stały prześwit **na papierze**.

Dlaczego na papierze: `Distance` przyjmuje mm na papierze, a czytelność
rysunku też jest kwestią papieru, nie rozmiaru blachy. Wcześniejszy ułamek
rozmiaru części dawał na blachy 175 mm 3,5 mm na papierze — tekst na konturze.

#### Dlaczego 14, a nie 8

Bo prześwit mierzony jest **wzdłuż promienia** linii odniesienia, a ten dla
zaokrąglonego narożnika biegnie pod **45°**. Prostopadle do linii wymiarowej
zostaje więc tylko:

```
8 mm x cos(45 stopni) = 5,7 mm     <- mniej niz wysokosc tekstu
```

Przy `8` tekst dotykał łańcucha wymiarowego (zgłoszone na `[31202]`, cztery
`R8` stały na `−23,4`). Przy `14` przeszły na `−29,4` i zeszły z linii.

⚠️ Gdybyś kiedyś liczył prześwit **prostopadle** do linii zamiast wzdłuż
promienia, tę wartość trzeba będzie zmniejszyć z powrotem w okolice 8.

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

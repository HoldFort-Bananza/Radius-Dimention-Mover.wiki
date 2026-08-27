# 4. Ślepe uliczki

> ### ⚠️ Zacznij od tego
> Największy koszt w historii tego projektu wziął się nie z żadnego podejścia
> niżej, a z **jednej pomyłki w jednostkach**: `RadiusDimension.Distance` jest
> w mm **na papierze**, a program zapisywał tam wartości policzone w modelu —
> czyli 5× za dużo na rysunku 1:5. Skutki (tekst przelatujący na drugą stronę
> części, sztuczny próg 120 mm, długie leadery) były przez wiele iteracji
> tłumaczone jako „ograniczenie API, którego nie da się obejść".
>
> **Wniosek:** gdy liczba jest konsekwentnie o stały czynnik za duża, sprawdź
> jednostki, zanim uznasz że czegoś nie da się zrobić. Patrz
> [Fakty o API](3-API-Tekli).

**Przeczytaj to przed zmianami w rozstawianiu.** Każde podejście niżej zostało
zaimplementowane i przetestowane na żywych rysunkach. Wszystkie zawiodły, z
konkretnych powodów. Bez tej listy łatwo powtórzyć kilka dni pracy.

---

## 1. `Placing=Free` jako główny mechanizm

**Pomysł:** Tekla ma wbudowany silnik auto-rozstawiania wymiarów
(`Placing = Free`), ten sam co dla łańcuchów wymiarów prostych. Wystarczy go
włączyć.

**Dlaczego nie działa jako ścieżka główna:** `Free` unika kolizji, ale
**stronę/kąt wybiera sam**, „na sztywno" per wymiar, i nie da się tego
narzucić. Skutek: część wymiarów ląduje **wewnątrz obrysu** części.

**Co sprawdzono, żeby to zmienić** (trzy niezależne testy, każdy weryfikowany
zrzutem odpornym na zasłonięcia):

- `PlacingDirectionAttributes(positive: true, negative: true)` — domyślne
- `PlacingDirectionAttributes(true, false)` — tylko dodatni
- `PlacingDirectionAttributes(false, true)` — tylko ujemny
- reset do `Fixed` z **ujemnym** `Distance` przed przełączeniem na `Free`

**Wynik: wszystkie cztery dały bajtowo identyczny rezultat.** `Direction` nie
ma żadnego wpływu na wybraną stronę.

Sprawdzono też, czy istnieje odpowiednik `PlacingQuarter` (jak w `Mark`) —
`DimensionSetBaseAttributes.DimensionPlacingAttributes` przyjmuje tylko
`Placings` / `Direction` / `Distance`. Nie ma czegoś takiego.

**Status:** zostało jako **wariant awaryjny** (`PlaceUsingFreeMode`), gdy
geometrii nie da się policzyć.

---

## 2. Wykrywanie obrysu części po kolorze pikseli

**Pomysł:** zrobić zrzut okna Tekli i znaleźć obrys części jako bounding box
„prawie białych" pikseli, żeby wiedzieć, co jest „w środku".

**Dlaczego nie działa:** linie wymiarowe, strzałki i pomocnicze linie widoku są
rysowane **tym samym prawie-białym kolorem** co krawędzie części. Nie da się
ich odróżnić samą analizą koloru.

**Zmierzone wyniki:**

- zasięg globalny (całe okno): wykryty „obrys" ≈ **2559 × 1397 px** na oknie
  2576 × 1416 — czyli praktycznie cały rysunek. Warunek „poza obrysem" nigdy
  nie był spełniony, nawet przy 290 mm odsunięcia.
- zasięg lokalny (kwadrat wokół wymiaru): nadal nasycał się do niemal całego
  obszaru szukania (np. 839 × 741 px z maks. 840 × 840).

**Status:** porzucone. Kod usunięty.

---

## 3. Środek ciężkości różnicy zrzutów jako pozycja tekstu

**Pomysł:** zrobić zrzut przed i po zmianie `Distance`, policzyć środek
ciężkości zmienionych pikseli — to powinna być nowa pozycja tekstu.

**Dlaczego nie działa:** przy przesunięciu zmieniają się **dwa** miejsca —
stara i nowa pozycja wymiaru. Środek ciężkości wypada **pomiędzy nimi**, więc
nie wskazuje tekstu.

**Objaw:** sprawdzanie zajętości zwracało czyste `0,00` w miejscach, gdzie
tekst wyraźnie leżał na otworze.

**Status:** porzucone. Zastąpione bezpośrednim pomiarem nakładania
(piksel w piksel, `GetOverlapWithExisting`) — który działał lepiej, ale i tak
został usunięty razem z całą wizją (punkt 6).

---

## 4. Umieszczanie tekstu wewnątrz części przez ujemny `Distance`

**Pomysł:** skoro ujemny `Distance` przenosi tekst na drugą stronę, to na dużej
pustej blachy trafi w jej wnętrze.

**Dlaczego wyglądało na kruche:** teksty przelatywały na skos przez część i
lądowały poza obrysem. Zmierzone wtedy:

- blacha 538 × 141 bez otworów: wyszło dobrze — tekst w pustym wnętrzu
- blacha 175 × 168 z otworami: teksty przeleciały przez część, nachodząc na siebie
- blacha 66 × 181 bez otworów, `Distance = 23`: teksty wylądowały **pod** blachą,
  jeden na drugim i na wymiarze długości — ~100 mm od łuku mimo `Distance = 23`

**To NIE była wina pomysłu.** Przyczyną były **jednostki**: `Distance` jest w mm
na papierze, a zapisywano tam wartości z modelu, czyli 5× za dużo przy skali
1:5. Po poprawce jednostek umieszczanie wewnątrz działa poprawnie — na blachy
141 × 538 tekst siedzi realnie w środku, przy narożniku, z krótkim leaderem.

**Status:** działa. Zabezpieczeniem nie jest już próg szerokości (dawne 120 mm
istniało tylko po to, żeby maskować przestrzelenie), tylko sprawdzenie, czy
droga do środka nie przecina innego wymiaru.

---

## 5. `StraightDimensionSet.Distance` jako gotowa odległość dla wymiaru R

**Pomysł:** ustawić tekst wymiaru R za najdalszym łańcuchem wymiarowym —
odczytać `Distance` wszystkich łańcuchów, wziąć maksimum i wstawić je jako
`Distance` wymiaru R.

**Dlaczego nie działa wprost:** te dwie wartości nie są wymienne. Na blachy
175 mm łańcuchy raportują `Distance` 25–120; wstawienie 120 wyrzuciło tekst
poza arkusz. Dodatkowo `Distance` pojedynczego `StraightDimension` wewnątrz
łańcucha znaczy coś jeszcze innego (na tej samej blachy dawało 196 mm, bliżej
długości mierzonego odcinka).

**Co zadziałało zamiast tego:** nie właściwość `Distance`, a **geometria** linii
wymiarowych. `StraightDimension.StartPoint/EndPoint` to realne punkty na
części; linia leży prostopadle od nich, odsunięta o `Distance` zestawu. Z tego
da się policzyć, **dokąd sięga opis** w kierunku „na zewnątrz" (rzut końców na
ten kierunek) i postawić tekst tuż za tym. Tak działa program dziś.

**Status:** właściwość odrzucona, geometria wykorzystana. Patrz
[Algorytm → 2d](2-Algorytm).

---

## 6. Sterowanie pozycją na podstawie obrazu (cała rodzina podejść)

Przez dłuższy czas program: robił zrzuty okna Tekli (`PrintWindow` z
`PW_RENDERFULLCONTENT` — odporny na zasłonięcia, w przeciwieństwie do
`Graphics.CopyFromScreen`), przesuwał wymiar krok po kroku i po każdym kroku
mierzył nakładanie pikseli, wybierając najbliższą wolną pozycję.

**To działało**, ale zostało **usunięte na wyraźne polecenie**: program ma
opierać się wyłącznie na danych z API.

Efekt uboczny usunięcia: zamiast ~16 rund ze zrzutami na wymiar jest jedno
`Modify()`. Program działa natychmiast.

**Jeśli ktoś kiedyś będzie chciał wrócić do wizji**, dwie rzeczy warte
zapamiętania:

- `Graphics.CopyFromScreen` łapie to, co jest **faktycznie** na ekranie, więc
  inne okno na wierzchu psuje pomiar. `PrintWindow` z flagą
  `PW_RENDERFULLCONTENT = 2` jest odporny — potwierdzone kontrolowanym testem z
  celowym zasłonięciem okna.
- Pomarańczowa ramka arkusza to RGB(254,101,0), zielone linie widoku
  RGB(0,159,0). Antyaliasing rozmywa te wartości, więc filtrowanie po kolorze
  z wąskimi progami zawodzi.

---

## 7. Bounding box widoku jako miara rozmiaru części

**Pomysł:** `ViewBase.GetAxisAlignedBoundingBox()` × skala daje rozmiar części
w jednostkach modelu; można z tego liczyć ułamkami odległości.

**Dlaczego nie działa:** bbox widoku obejmuje **wszystko**, co jest w widoku —
w tym wymiary. Kiedy wymiary zostaną wyrzucone daleko, bbox rośnie, więc
**każde kolejne uruchomienie liczy większe odległości niż poprzednie**. Pętla
sprzężenia zwrotnego.

**Zmierzone:** na blachy 175 mm rozmiar odniesienia doszedł do **2600 mm** po
kilku uruchomieniach, a odległości do 636 mm (tekst poza arkuszem).

**Status:** zastąpione rozmiarem bryły z modelu, który jest stały i niezależny
od tego, gdzie leżą wymiary.

---

## 8. Blokada przycisku po przesunięciu

**Pomysł:** po udanym przesunięciu zablokować przycisk, żeby przypadkowe
podwójne kliknięcie nie powtarzało operacji; odblokować przy zmianie rysunku
albo ręcznej korekcie.

**Dlaczego przeszkadzało:** Tekla **nie zgłasza zdarzenia przy Ctrl+Z**. Po
cofnięciu zmian przycisk zostawał szary i nie było jak przesunąć ponownie.

**Status:** usunięte razem z całym śledzeniem stanu per rysunek. Przycisk jest
zawsze aktywny, ponowne przesunięcie jest nieszkodliwe.

---

## 9. Odsuwanie opisu bez sprawdzenia, gdzie ląduje

**Pomysł:** opis leżący na linii odniesienia wymiaru wystarczy przesunąć
prostopadle do niej o brakującą różnicę, w tę stronę, w którą już jest
odchylony.

**Dlaczego nie działa:** to gwarantuje prześwit **tylko od tego jednego
leadera**. Miejsce docelowe nie było w ogóle sprawdzane, więc opis potrafił
wylądować **prosto na linii wymiarowej** — objaw zgłoszony jako „przenosi
prosto w wymiar inny".

**Status:** naprawione, nie porzucone. Miejsce docelowe jest teraz oceniane
względem linii wymiarowych, pozostałych opisów i pozostałych leaderów, a
wybierane jest najmniejsze przesunięcie dające prześwit od wszystkiego.
Szczegóły: [Algorytm → Wybór miejsca docelowego](2-Algorytm).

**Wniosek na przyszłość:** przy każdym automatycznym przesuwaniu czegokolwiek
na rysunku sprawdzaj **miejsce docelowe**, nie tylko to, od czego uciekasz.

---

## 10. Grupowanie wyrównania po dominującej osi, bez rozstrzygania remisu

**Co próbowano:** `bool vertical = Math.Abs(DirY) >= Math.Abs(DirX)`.

**Dlaczego nie działa:** zaokrąglony narożnik daje kierunek dokładnie pod 45°,
więc obie składowe są **równe** z dokładnością do szumu zmiennoprzecinkowego
(rzędu `1e-4`, bo kierunek liczony jest ze środka okręgu). O przypisaniu do
grupy decydował więc przypadek.

**Pomiar:** ten sam rysunek `[31339]`, dwa kolejne uruchomienia:

```
uruchomienie A:  dwie grupy po dwa wymiary  -> "Wyrownano 2 ..." x2
uruchomienie B:  cztery grupy po jednym     -> brak wyrownania
```

**Wniosek:** przy kierunkach pod 45° remis trzeba rozstrzygnąć **jawnie**.
`GroupKey` przeciąga go na stronę pionu (`DiagonalTieTolerance = 0.999`), co jest
też zgodne z tym, jak układa człowiek — ręcznie ustawione pary miały zgodne `Y`,
nie `X`.

---

## 11. Zakładanie, że każdy łuk R jest wypukły

**Co próbowano:** kierunek „na zewnątrz" = środek okręgu → łuk, dla wszystkich
wymiarów `R` bez wyjątku.

**Dlaczego nie działa:** dla **wcięcia** środek okręgu leży w pustce, nie w
materiale, więc ten kierunek wchodzi w część.

**Pomiar na `[31339]`** (blacha `BL20`, dwa wypukłe `R20` i dwa wklęsłe `R5`,
arkusz z drugim widokiem pod głównym):

```
R5 wklesly, kierunek (0,71; -0,71) czyli w blache
Distance = -50,2  ->  tekst na arkuszu (164,2; 107,5)
bbox dolnego widoku: 124...173 x 92...112     <- tekst WEWNATRZ tego bboxa
```

Tekst wylądował na sąsiednim widoku. Nie dlatego, że zabrakło zabezpieczenia od
obcych widoków — dlatego, że w tę stronę **nie było gdzie iść**: między dolną
krawędzią blachy (`124,3`) a górą dolnego widoku (`122,4`) zostają 2 mm.

**Wniosek:** przyczyną był kierunek, nie brak przycinania. Po odwróceniu
kierunku dla wcięć tekst idzie w górę, gdzie miejsce jest. Zabezpieczenia od
obcych widoków **nie** dodano — nie ma czym go zweryfikować, patrz
[Ograniczenia](8-Ograniczenia).

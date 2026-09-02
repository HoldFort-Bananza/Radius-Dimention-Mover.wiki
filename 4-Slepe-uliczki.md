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

---

## 12. Automatyczne wykrywanie kolizji z POLICZONEJ pozycji tekstu

**Co próbowano:** przelot po całym modelu, który sam ocenia, czy tekst nie
wyszedł za arkusz, nie wpadł na obcy widok i czy dwa teksty nie nachodzą.
Wszystko z API, bez oglądania ekranu.

**Dlaczego zawodzi jako sędzia:** pozycja tekstu jest **szacowana**
(`łuk + kierunek × Distance`), bo `RadiusDimension` jej nie udostępnia. Do
**wyrównywania** wymiarów między sobą to wystarcza — błąd jest dla wszystkich
ten sam i się skraca. Do orzekania „nachodzi / nie nachodzi", gdzie liczą się
pojedyncze milimetry, jest za zgrubna.

**Pomiar:** trzy razy w jednej sesji narzędzie pomiarowe skłamało, za każdym
razem inaczej:

| Wpadka | Skutek |
|---|---|
| „czy to własny widok wymiaru" zgadywane po rozmiarze bboxa | **14 fałszywych trafień na 8 rysunkach**; naprawione przez `IsSameDatabaseObject` |
| bbox obcego widoku uznany za „obszar zajęty" | `[11343]` zgłoszony przy zagłębieniu **0,9 mm** w pusty narożnik obwiedni |
| monitor odczytał **stary plik wyników** poprzedniego przelotu | podano zasięg 16% zamiast prawdziwych 2,7% |

**Wniosek:** przelot jest bezcenny do wykrywania **awarii** (15 rysunków nie
dało się otworzyć) i do mierzenia **zasięgu zmiany progu**. Nie nadaje się do
oceny „ładnie / nieładnie" — tu potrzebne jest oko operatora.

⚠️ **Zanim uwierzysz automatowi, zweryfikuj sam automat.** I **usuń stary plik
wyników przed startem** — monitor czekający na „plik istnieje" policzy dane z
poprzedniego przebiegu.

---

## 13. Rozsuwanie kolidujących wymiarów R przez „odsuń dalej"

Trzy podejścia, trzy różne sposoby zepsucia rysunku. Wszystko zmierzone na
`[31615]` — blacha z **pięcioma** wymiarami `R`, gdzie `R30` i `R20` mają
kierunki rozchodzące się pod **14°** (iloczyn skalarny 0,97), czyli praktycznie
jeden korytarz.

### 13a. Odsuń ten, który jest sam w grupie wyrównania

Teksty się rozjechały, ale **linia `R30` zaczęła przechodzić przez tekst `R20`**.

Klucz: **odległość tekstu od linii nie zależy od długości tej linii.** Tekst
`R20` leży 1,1 mm od linii `R30` zawsze. Wydłużenie sprawia tylko, że linia tam
**dochodzi**:

```
   Distance 44,3mm   linia konczy sie 3,7mm PRZED tekstem R20   -> ok
   Distance 70,1mm   linia przechodzi przez tekst R20           -> zle
```

Tekst `R20` rzutuje się na **48 mm** tej linii — stąd granica.

### 13b. Odsuń w poprzek ten, którego tekst leży na cudzej linii

Przy 14° między kierunkami przyrost prześwitu w poprzek to zaledwie
`0,235 mm` na milimetr jazdy. Na 9 mm prześwitu trzeba **38 mm**. Do tego
`AlignPlans` dociągnął partnera z grupy do nowej pozycji — i trzy teksty
wylądowały **5 mm od krawędzi arkusza** (`y = 205` przy arkuszu 210 mm).

### 13c. Wypchnij dalej tekst umieszczony WEWNĄTRZ części

Dla wymiaru wewnętrznego „dalej" znaczy **głębiej w materiał**. Na `[21143]`:

```
Distance 36mm na papierze x skala 5 = 180mm w modelu
szerokosc plaszczyzny blachy        = 168mm
```

Tekst został wysłany 180 mm w głąb blachy szerokiej 168 mm — **wychodził drugą
stroną poza obrys**, obchodząc `InsideFraction`.

### Co ostatecznie działa

Tekst **przeskakuje za koniec** cudzej linii, zamiast odchodzić od niej w
poprzek — tanie właśnie dlatego, że kierunki są prawie równoległe (18 mm zamiast
38 mm). Wymiar **wewnętrzny** rozwiązuje kolizję **skróceniem**, wracając do
narożnika, który opisuje.

Plus trzy zabezpieczenia, których brakowało wszystkim trzem próbom:

1. **obaj z pary są kandydatami**, ustępuje tańszy,
2. rozwiązanie wyprowadzające tekst **za arkusz jest odrzucane**,
3. gdy nic nie przechodzi — **nie ruszaj niczego** i powiedz o tym w logu.

> **Wspólny mianownik wszystkich trzech błędów:** „popraw" znaczyło u mnie
> „przesuń dalej", bez sprawdzenia, czy *dalej* w ogóle istnieje. Arkusz ma
> krawędzie, blacha ma drugą stronę, a linia odniesienia nie znika, gdy się ją
> wydłuża.

---

## 14. Symetryczna para wymiarów WEWNĄTRZ blachy

**Czego nie da się naprawić w ogóle:** dwa identyczne zaokrąglenia na
przeciwległych narożnikach, oba z tekstem wewnątrz.

**Pomiar na `[21143]`** (blacha 168 × 197, dwa `R20`):

```
oba teksty po 11,8mm od swoich narozników, 3,3mm od siebie
```

Oba jadą po przekątnych **ku sobie** i spotykają się w środku blachy. Żeby
uzyskać 15 mm odstępu, jeden musiałby wrócić o 15 mm — czyli mieć długość
`11,8 − 15 = −3,2 mm`. Ujemną. Maksimum osiągalne skróceniem jednego do dolnej
granicy 4 mm to **7,8 mm** odstępu.

**Wniosek:** program **odmawia** i zostawia stan sprzed zmiany, mówiąc o tym w
logu. Prawdziwym rozwiązaniem byłoby wysłanie jednego z nich **na zewnątrz** albo
zróżnicowanie głębokości w parze (np. 0,35 i 0,20 zamiast dwóch po 0,35) — nie
zrobione, bo dotyczy 3 rysunków na 110, a każda zmiana `InsideFraction` rusza
wszystkie.

---

## 15. Odcinek testu „droga do środka" liczony z długości części

**Co próbowano:** sprawdzać, czy droga tekstu do wnętrza części nie przecina
innego wymiaru, na odcinku:

```csharp
Length = FaceShortMm * InsideFraction          // 135 x 0,35 =  47 mm
       + FaceLongMm  * LeaderCheckLengthFactor // 330 x 1,5  = 495 mm
                                               //             = 542 mm
```

**Dlaczego nie działa:** tekst przebywa **47 mm**, a sprawdzany odcinek ma
**542 mm** — jedenaście razy więcej i o 200 mm dłużej niż cała blacha (330 mm).
Taka półprosta wychodzi daleko poza część i trafia na linie wymiarowe, które nie
mają z tym wymiarem nic wspólnego.

Skutek jest **systematyczny**: im dłuższa blacha, tym pewniej tekst zostaje
wyrzucony na zewnątrz bez powodu. Zgłoszone przez operatora na `[1.1178]`
(blacha 135 × 330) słowami „wyrzuciło je poza blachę".

**Skąd się wzięło:** `LeaderCheckLengthFactor` zaprojektowano do **innego
zadania** — sprawdzania, które opisy otworów leżą na linii odniesienia wymiaru
wyrzuconego **na zewnątrz**. Tam leader bywa długi i długi odcinek jest
poprawny. Przeniesiony do testu drogi **do wnętrza**, gdzie droga jest krótka i
znana z góry, przestał mieć sens.

**Zasięg naprawy, zmierzony na modelu: +18 wymiarów wraca do środka blachy.**

⚠️ **Nie używaj tej samej stałej w dwóch zadaniach o innej geometrii.** Nazwa
`LeaderCheckLengthFactor` nie mówi, do którego z nich należy.

---

## 16. Zapas odcinka w jednostkach modelu zamiast papieru

**Co próbowano:** zastąpić powyższe przez `droga tekstu + 30 mm`, gdzie 30 mm w
jednostkach **modelu**.

**Dlaczego nie działa:** zapas ma pokryć **rozmiar tekstu**, a rozmiar tekstu
jest własnością **papieru**. 30 mm modelu to:

| Skala | Na papierze |
|---|---|
| 1:5 | 6 mm |
| 1:10 | **3 mm** |

Mniej niż sam tekst. Test przestał odpalać się zupełnie — **0 odrzuceń na 101
rysunkach**, przy czym przed zmianą odrzucał regularnie.

**Poprawnie:** `InsideRayMarginPaperMm * scale`, czyli 15 mm papieru.

> To była **ta sama pomyłka w jednostkach**, która historycznie kosztowała ten
> projekt najwięcej — popełniona ponownie, w nowej stałej, przy pełnej
> świadomości pierwowzoru. Za każdym razem, gdy dopisujesz stałą wyrażającą
> odległość, zadaj pytanie: **papier czy model?**

---

## 17. Zabezpieczenie ograniczające odległość wpisane w miejsce jej liczenia

**Co próbowano:** przycinać odległość do krawędzi arkusza w `ComputePlan`, czyli
tam, gdzie odległość jest pierwotnie liczona.

**Dlaczego nie działa:** po `ComputePlan` biegną jeszcze **wyrównanie** i
**rozsuwanie kolizji**, a wyrównanie tylko **wydłuża**:

```
Przyciete do arkusza: 53,1mm -> 48mm
Wyrownano 2 wymiary idace w strone gory do jednej linii
   (Distance = -66,1)   <- ten poszedl DALEJ niz przyciety
```

**To był CZWARTY raz w jednej sesji**, gdy zabezpieczenie zostało obejście przez
późniejszy etap potoku:

| Etap | Co obeszło zabezpieczenie |
|---|---|
| Rozsuwanie kolizji, próba 1 | odsunięcie tekstu przeniosło **linię** na drugi tekst |
| Rozsuwanie kolizji, próba 2 | wyrównanie dociągnęło partnera i wyrzuciło teksty **za kartkę** |
| Rozsuwanie kolizji, próba 3 | „dalej" dla wymiaru wewnętrznego znaczyło **głębiej w materiał** |
| Zacisk arkusza, próba 1 | **wyrównanie** wydłużyło plan ponad limit |

**Reguła:** zabezpieczenie ograniczające odległość należy do **końca potoku**,
nie do miejsca, gdzie odległość jest liczona. Kolejność:

```
policz plany -> wyrownaj -> rozsun kolizje -> PRZYTNIJ DO ARKUSZA -> zapisz
```

Tylko ostatni etap skraca, więc żaden wcześniejszy nie może go unieważnić.

---

## 18. Odczytanie RAMKI rysunku (obszaru w obrysie) z API

**Po co:** tekst wymiaru przycięty do krawędzi **papieru** nadal może wejść na
ramkę rysunku, a przy druku zostać ucięty. Właściwym ograniczeniem jest obszar
**wewnątrz ramki**, nie arkusz.

**Cztery drogi, wszystkie zamknięte.** Sprawdzone na `[31608]`, arkusz A3:

| Droga | Wynik |
|---|---|
| `Drawing.GetSheet().GetAxisAlignedBoundingBox()` | `0..420 x 0..297` — dokładnie **papier** A3, nie ramka |
| `Drawing.Layout` (`LayoutAttributes`) | tylko `SheetSize {420 x 297}`, `SizeDefinitionMode`, `AutoSizeOptions`, `ListHiddenObjectsInTemplates`. **Żadnych marginesów** |
| `ContainerView.FrameOrigin` | zwraca `(0; 0; 0)` — mimo nazwy nie opisuje ramki |
| Obiekty na arkuszu | `sheet.GetObjects()` zwraca **wyłącznie dwa `View`**. Zero linii, polilinii, prostokątów |
| `Tekla.Structures.Drawing.Frame` | tylko `{Type, Color, TrueColor}` — obramowanie **adnotacji**, nie arkusza |

**Wniosek:** ramka i tabelka pochodzą z szablonu layoutu (`.lay`) i są
renderowane przy wyświetlaniu oraz druku. **Nie istnieją jako obiekty
rysunkowe**, więc nie ma czego zmierzyć. Margines od krawędzi papieru musi
zostać stałą dobraną wzrokowo — patrz `OutsideSheetMarginPaperMm` w
[Parametrach](5-Parametry).

### ⚠️ Pułapka: `GetAdvancedOption` nie mówi, czy opcja istnieje

Trop podpowiedziany przez dokumentację wygenerowaną przez model językowy:
opcje zaawansowane `XS_DRAWING_FRAME_MARGIN_LEFT/RIGHT/TOP/BOTTOM` miały podać
marginesy ramki. Sprawdzone — **nie podają**, ale ważniejsze jest to, *jak* się
to okazało:

```csharp
double v = 0;
TeklaStructuresSettings.GetAdvancedOption("ZUPELNIE_LOSOWY_NAPIS", ref v);
// zwraca TRUE, v = 0
```

**Przy odczycie liczbowym metoda zwraca `true` i `0` dla DOWOLNEJ nazwy** — nie
odróżnia „opcja nie istnieje" od „opcja ma wartość 0". Cztery nazwy
`XS_DRAWING_FRAME_MARGIN_*` zwróciły `0` dokładnie tak samo, jak nazwy wymyślone
na potrzeby kontroli.

Metoda **działa** dla opcji tekstowych i te dają prawdziwy sygnał:

```
XS_FIRM                        = "z:\000_PMJ\Tekla\HFT_Steel_2025\Firm"
XS_SYSTEM                      = "C:\TeklaStructures\2025.0\environments\germany\..."
XS_DRAWING_PLOT_FILE_DIRECTORY = ".\Plot-Dateien"
```

**Reguła:** przy sondowaniu opcji zaawansowanych **zawsze dołóż nazwę celowo
absurdalną**. Bez niej `0` z nieistniejącej opcji wygląda identycznie jak
prawdziwa wartość — i można na tym zbudować cały błędny wniosek.

> Nazwa metody z tamtej dokumentacji (`TeklaStructuresSettings.GetValue`) też
> nie istnieje; poprawna to `GetAdvancedOption(String, ref T)`.

# Radius Dimension Mover

Aplikacja (.exe) dla **Tekla Structures 2025**. Jedno kliknięcie porządkuje
wszystkie wymiary promieni (`R…`) na otwartym rysunku:

- tekst wymiaru nie wpada w obrys części ani w inne opisy,
- **wcięcia** dostają tekst po właściwej stronie, a nie w materiale,
- wymiary idące w tę samą stronę są wyrównane do jednej linii,
- opisy otworów, które leżałyby na linii odniesienia, są delikatnie odsuwane.

Przy starcie sprawdza też, czy na GitHubie jest nowsza wersja — i mówi o tym
tylko wtedy, gdy faktycznie jest.

Bez okien dialogowych, bez podawania parametrów — jeden przycisk.

---

## Dla kogo jest ta dokumentacja

### Przejmujesz projekt (człowiek albo model)

Przeczytaj w tej kolejności — zajmie 15 minut i oszczędzi kilka dni:

| # | Strona | Dlaczego w tej kolejności |
|---|---|---|
| 1 | [Jak to działa](2-Algorytm) | Sedno: co program liczy i dlaczego tak |
| 2 | [Fakty o API Tekli](3-API-Tekli) | Jednostki i to, czego API **nie** daje |
| 3 | [Ślepe uliczki](4-Slepe-uliczki) | Osiemnaście podejść, które **nie** działają, z pomiarami |

⚠️ **Trzeciej nie pomijaj.** Każde z tych podejść zostało zaimplementowane i
przetestowane na żywych rysunkach. Bez tej listy prawdopodobnie powtórzysz
kilka dni pracy.

### Chcesz coś podregulować

→ [Parametry](5-Parametry) — każda stała, co robi i jak bezpiecznie zmienić.

### Coś działa nie tak

→ [Diagnostyka](7-Diagnostyka) — jak czytać log, tabela objawów i przyczyn.

### Wydajesz nową wersję albo ruszasz kod

→ [Budowanie i wydawanie](6-Budowanie) — kompilacja, instalator, release, a od
v1.10 także praca na gałęziach i pull requestach: **zmiany w rozstawianiu idą
przez gałąź**, drobiazgi prosto na `main`. Tam też pułapka z tagiem `Main`,
który przysłania gałąź `main` na Windowsie.

---

## Cała lista stron

| Strona | Zawartość |
|---|---|
| [1. Architektura](1-Architektura) | Pliki, klasy, przepływ sterowania |
| [2. Jak to działa](2-Algorytm) | Algorytm krok po kroku, ze schematami i przykładami |
| [3. Fakty o API Tekli](3-API-Tekli) | Jednostki, co API daje, a czego **nie** daje |
| [4. Ślepe uliczki](4-Slepe-uliczki) | Co próbowano i dlaczego nie działa |
| [5. Parametry](5-Parametry) | Każda stała: co robi, jak zmienić |
| [6. Budowanie i wydawanie](6-Budowanie) | Kompilacja, instalator, GitHub Release, gałęzie i PR-y |
| [7. Diagnostyka](7-Diagnostyka) | Log, podglądanie danych rysunku, testowanie |
| [8. Znane ograniczenia](8-Ograniczenia) | Czego program nie potrafi i dlaczego |

---

## Jak to działa — w pięciu punktach

1. **Łączy się z Teklą** przez Tekla Open API (`DrawingHandler`), tak samo jak
   makro Tekli — tylko jest osobnym plikiem .exe.
2. **Czyta aktywny rysunek**: wymiary promieni, opisy otworów, linie wymiarowe,
   a przez model także wymiary bryły części i liczbę otworów.
3. **Liczy położenie każdego wymiaru** z geometrii łuku (`ArcPoint1/2/3` →
   środek i promień). Decyduje, czy tekst zmieści się wewnątrz części, czy musi
   iść na zewnątrz, i jak daleko.
4. **Wyrównuje wymiary** idące w tę samą stronę, żeby leżały w jednej linii.
5. **Zapisuje** i na koniec odsuwa opisy, które kolidowałyby z liniami
   odniesienia.

Wszystko analitycznie, jednym przejściem — bez prób i sprawdzania po fakcie.
Szczegóły: [Jak to działa](2-Algorytm).

---

## Najważniejsze, co trzeba wiedzieć

### `RadiusDimension` nie udostępnia swojej pozycji

Nie ma bounding boxa, `ArcPoint1/2/3` opisują sam łuk i nie zmieniają się przy
przesuwaniu tekstu, `GetRelatedObjects()` zwraca pustkę. Program ustawia
`Distance` i **nie ma jak sprawdzić, gdzie tekst faktycznie wylądował**.

Stąd wynikają prawie wszystkie kompromisy w projekcie —
[Znane ograniczenia](8-Ograniczenia).

### Znak `Distance` decyduje o stronie łuku

Nie ma o tym słowa w dokumentacji Tekli. `Distance` **ujemny** wysyła tekst w
kierunku środek okręgu → łuk, dodatni w przeciwnym. Dla zaokrąglonego narożnika
„na zewnątrz" to strona ujemna, dla **wcięcia dokładnie odwrotnie** — bo środek
okręgu wcięcia leży w pustce, nie w materiale.

Program rozpoznaje jedno i drugie z konturu w modelu:
[Algorytm](2-Algorytm#2c-wkl%C4%99s%C5%82e-czy-wypuk%C5%82e--w-kt%C3%B3r%C4%85-stron%C4%99-jest-na-zewn%C4%85trz).

### `Distance` jest w mm na PAPIERZE

Mimo że `ArcPoint1/2/3` w **tej samej klasie** są w jednostkach modelu.
Pomyłka tutaj daje błąd równy skali rysunku (na 1:5 pięciokrotny) i była
przyczyną większości problemów w historii tego projektu:
[Fakty o API](3-API-Tekli).

---

## Repozytorium

- Kod: [github.com/HoldFort-Bananza/Radius-Dimention-Mover](https://github.com/HoldFort-Bananza/Radius-Dimention-Mover)
- Instalator: [Releases](https://github.com/HoldFort-Bananza/Radius-Dimention-Mover/releases) — aktualnie **v1.10**

> Wiki jest osobnym repozytorium git. Aktualizuje się ją **od razu po** commicie
> w kodzie — nie da się tego zrobić w jednym commicie. Patrz
> [Budowanie](6-Budowanie).

# 6. Budowanie i wydawanie

## Wymagania

- **.NET Framework 4.8** SDK (projekt celuje w `net48`, x64)
- **Tekla Structures 2025** zainstalowana lokalnie (do testów, z licencją)
- **Inno Setup 6** — tylko do budowania instalatora
- Internet przy pierwszym budowaniu (NuGet ściąga pakiety `Tekla.Structures*`)

## Budowanie programu

```bash
dotnet build RadiusDimensionMover.csproj -c Debug -p:Platform=x64
```

Wynik: `bin\x64\Debug\net48\RadiusDimensionMover.exe`

Pakiety NuGet (`Tekla.Structures`, `Tekla.Structures.Drawing`, wersja
`2025.0.0`) pobiorą się same. Przy innej wersji Tekli popraw wersję w
`.csproj`.

> **Ostrzeżenia `MSB3277`** o konflikcie wersji
> `System.Runtime.CompilerServices.Unsafe` są normalne i nieszkodliwe —
> występują od początku projektu.

> **`MSB3027 / MSB3021`** („plik jest zablokowany przez
> RadiusDimensionMover") znaczy tylko, że program jest uruchomiony. Zamknij go:
> `taskkill /F /IM RadiusDimensionMover.exe`

### Dlaczego `TSAppConfigPatcherTask`

Ten pakiet musi zostać w `.csproj`. Bez niego plik `.exe.config` nie jest
poprawnie generowany i `DrawingHandler.GetConnectionStatus()` **zawsze zwraca
false**, nawet gdy Tekla działa z otwartym modelem (architektura „gacless" w
Tekli 2024/2025).

## Budowanie instalatora

```bash
cd installer
ISCC.exe setup.iss
```

Wynik: `installer\output\RadiusDimensionMover-Setup-v1.10.exe` (~2,1 MB) —
numer w nazwie bierze się z `MyAppVersion` w `setup.iss`.

Jeśli Inno Setup nie jest w `PATH`, typowa ścieżka po instalacji lokalnej:
`%LOCALAPPDATA%\Programs\Inno Setup 6\ISCC.exe`

> Instalator Inno Setup domyślnie chce podnieść uprawnienia (UAC). Przy
> instalacji nieinteraktywnej użyj `/DIR=` wskazującego katalog użytkownika,
> np. `%LOCALAPPDATA%\Programs\Inno Setup 6`, żeby nie czekać na okno UAC.

### Co robi instalator i dlaczego tak

`setup.iss` pakuje **tylko** własny `.exe`, `.exe.config`, `.pdb` i skrypt
`fetch-dependencies.ps1`. Po instalacji uruchamia ten skrypt, który pobiera
biblioteki Tekla Open API **świeżo z nuget.org**.

Powód jest licencyjny: biblioteki są własnością Trimble/Tekla, a ich EULA
zabrania redystrybucji stronom trzecim. Repozytorium jest publiczne, więc nie
mogą w nim leżeć. Instalator automatyzuje tylko ich legalne pobranie na
komputer użytkownika — dokładnie to, co zrobiłby `dotnet restore`.

Instalator pokazuje EULA Trimble/Tekla (`installer/TeklaEULA.txt`) i wymaga
akceptacji.

## Co jest w repozytorium, a co nie

`.gitignore` celowo dopuszcza **zbudowany plik .exe** (i `.pdb`, `.exe.config`)
w `bin/x64/Debug/net48/`, żeby instalator dał się zbudować bez kompilowania.
Wszystko inne z `bin/` i `obj/` jest ignorowane, podobnie
`installer/output/` — skompilowany instalator trafia do GitHub Releases, nie
do gita.

Od 02.09.2026 ignorowany jest też wzorzec `20??-??-??-??????-*.txt`. To nazwy,
jakie nadaje plikom `/export` w Claude Code, a ten zapisuje **do katalogu
roboczego**, czyli do środka repozytorium. Jedna długa sesja zostawiła tam plik
9586 linii / 604 KB, który git pokazał jako nowe treści, a aplikacja
zaproponowała jako gotowy pull request — czyli jedno kliknięcie od
opublikowania całej rozmowy w publicznym repo. Wzorzec celuje w prefiks z datą
i godziną, więc zwykłych plików `.txt` nie rusza.

## Praca z gitem: gałęzie i pull requesty

Do v1.10 wszystko szło **prosto na `main`** z terminala. Od 02.09.2026 pracujemy
na gałęziach z pull requestem, ale nie dla przeglądu kodu — programista jest
jeden. Powód jest inny: `main` jest jednocześnie **bazą wydania**. Tag na
GitHubie, `<Version>` w `.csproj`, `MyAppVersion` w `setup.iss` i kopia w
`%LOCALAPPDATA%\Programs\` muszą zgadzać się z jednym commitem. Rozgrzebany
eksperyment z rozstawianiem wrzucony na `main` niszczy punkt, z którego da się
odtworzyć działający program.

Podział, żeby nie robić ceremonii z drobiazgów:

| Rodzaj zmiany | Jak |
|---|---|
| geometria rozstawiania, progi, kolejność potoku | **gałąź + PR** — tu psuje się cicho i widać to tylko na rysunku |
| wiki, README, `.gitignore`, podniesienie wersji | prosto na `main` |

Gałąź daje **tani odwrót**: `git switch main` przywraca znany dobry stan do
przebudowania. Nie chroni przed zepsuciem — przed tym chroni zestaw regresyjny
z [Diagnostyki](7-Diagnostyka), przelatywany przed wydaniem.

⚠️ **`bin/x64/Debug/net48/*.exe` jest śledzony celowo** (patrz sekcja wyżej), więc
dwie gałęzie z różnymi buildami wejdą w konflikt na binarce. Po przeskoku między
gałęziami **przebuduj**, nie próbuj tego scalać.

### `gh` nie jest zainstalowany — PR-y przez REST API

Sprawdzone: nie ma go ani w `PATH`, ani w `Program Files`, ani w
`%LOCALAPPDATA%`. PR składa się tym samym sposobem, co release — token z
magazynu poświadczeń gita, opis złożony w Pythonie, wysyłka przez
`--data-binary @plik.json` (wielolinijkowy tekst wprost w `-d` daje `400`):

```bash
GH_TOKEN=$(printf 'protocol=https
host=github.com

' | git credential fill   | sed -n 's/^password=//p')
curl -s -X POST -H "Authorization: Bearer $GH_TOKEN"   -H "Accept: application/vnd.github+json"   --data-binary @pr.json   https://api.github.com/repos/HoldFort-Bananza/Radius-Dimention-Mover/pulls
unset GH_TOKEN
```

`pr.json` to `{"title": ..., "head": "<gałąź>", "base": "main", "body": ...}`.

**Scalenie PR-a przez API blokuje klasyfikator auto mode w Claude Code** —
otwarcie PR-a przechodzi, `PUT .../merge` nie. Merge klika operator na stronie
PR-a i to jest właściwy podział: to on ocenia, czy rozstawienie wygląda dobrze.
GitHub nie ma tu włączonego automatycznego kasowania gałęzi po scaleniu, więc
zostaje przycisk **Delete branch**.

### ⚠️ Tag `Main` przysłania gałąź `main`

W repo istnieje tag **`Main`** (dużą literą) od śmieciowego release'u z 25.08
(patrz [Stare release](#stare-release)) — i gałąź **`main`** małą. Windows nie
rozróżnia wielkości liter w nazwach plików, więc git nie wie, o który ref
pytasz:

```
warning: refname 'main' is ambiguous.
```

Skutki są realne: `git checkout refs/heads/main` wrzuca w **detached HEAD**, a
`git pull` odmawia wtedy działania („You are not currently on a branch"). Obejście
jest jedno słowo:

```bash
git switch main
```

Tagu **nie kasuj bez decyzji** — wisi na nim tamten release. Jeśli dwuznaczność
zacznie przeszkadzać, usuń najpierw sam release (i tak nie działa u nikogo, kto
go pobierze), a potem tag; nie odwrotnie.

## Wydawanie nowej wersji

Każda wersja ma **własny tag i własny release**. Nie podmieniamy pliku pod już
opublikowanym tagiem — kto pobrał `v1.0`, ma dostać dokładnie to, co wtedy było.

Aktualnie: **v1.10** (release id `381356957`), tag na czubku `main`.

### Krok po kroku

⚠️ **Wersję trzeba podnieść w DWÓCH plikach**, a trzecim miejscem jest tag
release. Program porównuje swoją wersję z tagiem, więc rozjazd daje błędne
powiadomienie o aktualizacji.

```bash
# 1. podnieś wersję w OBU miejscach:
#    RadiusDimensionMover.csproj:  <Version>1.7.0</Version>
#    installer/setup.iss:          #define MyAppVersion "1.7"

# 2. zamknij program, zbuduj
taskkill /F /IM RadiusDimensionMover.exe
dotnet build RadiusDimensionMover.csproj -c Debug -p:Platform=x64

# 3. instalator (nazwa pliku bierze się z MyAppVersion)
cd installer && ISCC.exe setup.iss && cd ..

# 4. commit + push - tag MUSI wskazywać na to, co wydajesz
git add -A && git commit -m "Release as v1.7" && git push origin main
```

Potem release przez API. Token bierzemy z magazynu poświadczeń gita —
**nigdy nie wpisujemy go do polecenia ani nie logujemy**.

> Zapis `\n` poniżej to **dwa znaki** — ukośnik i `n` — a nie nowa linia.
> Przy przepisywaniu tego fragmentu przez skrypty łatwo o to potknąć.

> **Dłuższy opis release** (jak ten dla v1.5 czy v1.6) lepiej złożyć w Pythonie i wysłać
> przez `--data-binary @plik.json`. Wstawianie wielolinijkowego tekstu wprost do
> `-d "{...}"` w powłoce kończy się błędem `400` — sprawdzone.

```bash
GH_TOKEN=$(printf 'protocol=https\nhost=github.com\n\n' | git credential fill \
  | grep '^password=' | cut -d= -f2-)
SHA=$(git rev-parse HEAD)
REPO=HoldFort-Bananza/Radius-Dimention-Mover
VER=v1.7

# utwórz release na TYM commicie
curl -X POST -H "Authorization: token $GH_TOKEN" \
  -d "{\"tag_name\":\"$VER\",\"target_commitish\":\"$SHA\",\"name\":\"$VER\",\"body\":\"...\"}" \
  "https://api.github.com/repos/$REPO/releases"

# id nowego release
RID=$(curl -s "https://api.github.com/repos/$REPO/releases/tags/$VER" \
  | grep -m1 '"id":' | grep -oE '[0-9]+')

# wgraj instalator
curl -X POST -H "Authorization: token $GH_TOKEN" \
  -H "Content-Type: application/octet-stream" \
  --data-binary @"installer/output/RadiusDimensionMover-Setup-$VER.exe" \
  "https://uploads.github.com/repos/$REPO/releases/$RID/assets?name=RadiusDimensionMover-Setup-$VER.exe"

unset GH_TOKEN
```

Na koniec sprawdź, że tag faktycznie wskazuje na wydany commit:

```bash
curl -s "https://api.github.com/repos/HoldFort-Bananza/Radius-Dimention-Mover/git/ref/tags/$VER"
git log --oneline -1
```

### ⚠️ Zainstalowana kopia to nie to samo co zbudowana

Skrót z pulpitu i Menu Start celuje w
`%LOCALAPPDATA%\Programs\RadiusDimensionMover\`, a **nie** w katalog
`bin\x64\Debug\net48\`. Przebudowanie projektu ani podmiana pliku w release
**nie aktualizują** zainstalowanej kopii — trzeba albo uruchomić instalator,
albo skopiować pliki:

```bash
cp bin/x64/Debug/net48/RadiusDimensionMover.exe        ~/AppData/Local/Programs/RadiusDimensionMover/
cp bin/x64/Debug/net48/RadiusDimensionMover.exe.config ~/AppData/Local/Programs/RadiusDimensionMover/
```

Biblioteki Tekli są tam już z pierwszej instalacji, więc kopiowanie samego
`.exe` i `.exe.config` wystarcza. To realna pułapka: przez cały czas
testowania program działał z folderu projektu, a skrót na pulpicie uruchamiał
wersję sprzed wielu poprawek.

### Stare release

- `v1.9`, `v1.8`, `v1.7`, `v1.6`, `v1.5`, `v1.4`, `v1.3`, `v1.2`, `v1.1`, `v1.0` — poprzednie wersje, zostawione jako historia.
- `Main` / „First Release" — **śmieciowy**, z 25.08: goły `.exe` bez bibliotek
  Tekli, więc nie zadziała u nikogo, kto go pobierze. Zostawiony świadomie,
  ale nie linkuj do niego.

## Dokumentacja (ta wiki)

Ta dokumentacja to **GitHub Wiki**, czyli osobne repozytorium git:

```bash
git clone https://github.com/HoldFort-Bananza/Radius-Dimention-Mover.wiki.git
```

Strony to zwykłe pliki `.md`, a nazwa pliku jest nazwą strony
(`5-Parametry.md` → strona `5-Parametry`). Linki między stronami podaje się
**bez** rozszerzenia: `[Parametry](5-Parametry)`. `Home.md` to strona startowa,
`_Sidebar.md` to menu widoczne na każdej stronie.

Edycja i publikacja:

```bash
cd Radius-Dimention-Mover.wiki
# ...edytuj pliki .md...
git add -A && git commit -m "..." && git push
```

Push publikuje natychmiast — nie ma budowania jak w GitHub Pages.

⚠️ **Wiki to osobne repo, więc nie da się jej zmienić w tym samym commicie co
kod.** Po zmianie zachowania programu zaktualizuj stronę **od razu po
commicie w kodzie**, w tej samej sesji pracy — dokumentacja rozjechana z kodem
jest gorsza niż jej brak. Najczęściej do ruszenia:

- zmiana progu/stałej → [Parametry](5-Parametry)
- zmiana logiki → [Algorytm](2-Algorytm)
- nowe odkrycie o API → [Fakty o API](3-API-Tekli)
- coś nie zadziałało → [Ślepe uliczki](4-Slepe-uliczki) **z dowodem**

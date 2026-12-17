# smart15: dziennik budowy, krok po kroku

Zaczęty 2026-12-17. Źródło: rozmowy z userem przy kolejnych krokach, dokumentacje czytane w dniu kroku
(lista na końcu) i stan komputera usera sprawdzony poleceniami tylko do odczytu.
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).

Projekt: `/home/tomcze15/smarthome/smart15` (nazwa robocza folderu i repozytorium). Decyzje, z których wynika:
notatki [13](13-budowa-core-koncepcja.md) do [18](18-budowa-core-runda-4-straznik-wzorce.md).
Lista kroków: zadania na karcie „Budowa core” w Plance.

---

## 🎯 Zasady pracy (słowa usera)

- „Projekt, który chcę znać każdy kąt”: jeden krok = jeden plik albo jedna decyzja; najpierw co, po co
  i dlaczego, potem plik; dalej dopiero po zrozumieniu (notatka 18, sekcja 7).
- ✅ #decyzja (2026-12-17) **Cała praca w kontenerze.** User: „i tak rób na kontenerze wszystko, bo moje
  środowisko a wydzielone specjalne to dwie różne kwestie”. Node na komputerze usera (24.6.0) nie jest
  projektowi potrzebny i zostaje bez zmian.
- Rzeczy, które user zna (git, npm), opisywać krótko. Po kroku 1: „z tym gitem to przesadziłeś”.
- ✅ #decyzja (2026-12-18) **Opisy commitów w smart15 tylko po angielsku.** User, po propozycji opisu
  po polsku: „tylko po angielsku commitujemy!”.

## Krok 1 ✅ (2026-12-17): folder i puste repozytorium

- User wykonał sam: `mkdir`, `git init -b main`. Gałąź `main`, bez commitów.
- Stan po kroku: brak zdalnego repozytorium (`origin`); nieśledzony folder `.idea/` (edytor JetBrains).
- User wkleił trzy komendy z GitHuba (`remote add` z adresem HTTPS, `branch -M main`, `push`), jeszcze nie
  wykonane. `push` zadziała dopiero po pierwszym commicie. Repozytorium notatek łączy się przez SSH, a git
  nie ma ustawionego zapamiętywania haseł, więc dla smart15 też adres SSH **[DEDUKCJA]**.
  #do-sprawdzenia: czy repozytorium na GitHubie jest prywatne (stąd tego nie widać).

## Krok 2 ✅ (2026-12-17, 23:59): `compose.yaml`, kontener roboczy z Node 26

Plik `/home/tomcze15/smarthome/smart15/compose.yaml`:

```yaml
services:
  core:
    image: node:26.15.1-trixie-slim
    init: true
    working_dir: /app
    volumes:
      - ./hub/core:/app
    command: sleep infinity
```

| Linia | Dlaczego |
|---|---|
| nazwa `compose.yaml`, w korzeniu | **[FAKT]** Docker podaje `compose.yaml` jako nazwę zalecaną, `docker-compose.yml` działa dla zgodności wstecz. **[OPINIA]** W korzeniu, bo to środowisko pracy nad całym repozytorium; `hub/deploy` zostaje na to, co pojedzie na huba. |
| `26.15.1` | **[FAKT]** Node 26 jest LTS od 2026-10-28, wsparcie do 2029-04-30; najnowsza 26.15.1 (2026-12-17). **[OPINIA]** Dokładna wersja, żeby Node zmieniał się tylko po zmianie tej linii. |
| `trixie` | **[FAKT]** Debian 13, obecne wydanie stabilne. |
| `slim` | **[FAKT]** Obraz skompresowany 90 MB, pełny 452 MB (amd64) i 441 MB (arm64), Alpine 63 i 68 MB. Zespół obrazów Node poleca obraz pełny, o ile nie ma ograniczeń miejsca. **[OPINIA]** Hub ma mało miejsca, a nasze zależności nie wymagają kompilacji. |
| Debian, nie Alpine | **[FAKT]** Oficjalny obraz Node ma tylko dwie rodziny: Debian (wydania 11, 12, 13; pełny i `slim`) oraz Alpine. Alpine używa musl zamiast glibc. Node: Linux z glibc na x64 i arm64 to Tier 1, musl na x64 to Tier 2. |
| wydanie `trixie` | **[FAKT]** Debian 13 to obecne wydanie stabilne, 12 (bookworm) to poprzednie. `26.15.1-slim` i `26.15.1-trixie-slim` to ten sam obraz (te same sumy), czyli trixie jest domyślnym wyborem zespołu obrazu Node. **[OPINIA]** Nazwa wydania wpisana jawnie, żeby było widać, na czym stoimy. |
| `init: true` | **[FAKT]** Zalecenie docker-node: Node nie jest pisany jako pierwszy proces w kontenerze i nie reaguje wtedy poprawnie na sygnały. Docker czeka domyślnie 10 s, zanim zakończy kontener na siłę. |
| `working_dir`, `volumes` | Folder `hub/core` z repozytorium widoczny w kontenerze jako `/app`. |
| `command: sleep infinity` | Kontener tylko żyje, komendy uruchamiamy przez `docker exec`. Do zamiany na uruchomienie programu. |
| brak `user: node` | **[FAKT]** docker-node zaleca użytkownika `node` (to będzie w obrazie na huba). **[FAKT z komputera usera]** SyncBite działa na Docker Desktop bez `user:`, a pliki utworzone w jego kontenerze należą na dysku do usera (uid 1000). #do-sprawdzenia: zachowanie Docker Desktop z `user: node`. |

- **KOREKTA 2026-12-17.** W rozmowie uzasadniłem wybór procesorem arm64 „jak w Raspberry Pi 5”. User: „docelowo
  będzie to działać na ASUS NUC 14 i co teraz?”. Hub docelowy to **ASUS NUC 14 Essential** (zapisane wcześniej
  w `../mini-pc-z-alibaby-sprzedaz-pod-wlasna-marka.md` i w notatce 07), czyli x86-64; Raspberry Pi 5 to tylko
  prototyp. W pliku nic się nie zmienia: **[FAKT]** ten sam znacznik obrazu ma wersję amd64 i arm64 (po 90 MB),
  Docker wybiera sam; Tier 1 obejmuje oba procesory. Komputer usera i NUC mają tę samą architekturę.
- Pytanie usera „dlaczego Debian”: to podstawa obrazu (biblioteki pod Node w kontenerze), nie system huba.
  System instalowany na NUC-u to osobna, otwarta decyzja (notatka 18, sekcja 8). #do-sprawdzenia: obrazy
  Node innych dostawców niż oficjalny nie były porównywane.
- **[FAKT]** Gdy folder po lewej stronie `volumes` nie istnieje, Docker tworzy go sam. Dlatego `hub/core`
  user tworzy przed startem.
- Komputer usera: Docker 28.1.1, Compose v5.5.1, bieżący kontekst `desktop-linux` (ten sam co SyncBite);
  jest też kontekst `default`.

### Wynik kroku 2 (sprawdzone 2026-12-18)

User sam utworzył folder `hub/core` i plik `compose.yaml` (treść zgodna z propozycją co do znaku) i uruchomił
kontener.

- **[FAKT]** `docker exec smart15-core-1 node --version` wypisało `v26.15.1`.
- **[FAKT]** W kontenerze: Debian GNU/Linux 13 (trixie), katalog roboczy `/app`, podpięty folder
  `/home/tomcze15/smarthome/smart15/hub/core`, `init` włączony, polecenie `sleep infinity`.
- **[FAKT]** Kontener działa jako `root` (uid 0), bo linii `user:` nie ma. Folder `/app` widać w kontenerze
  jako własność `root`, na dysku należy do usera (uid 1000).
  #do-sprawdzenia: do kogo na dysku należy plik utworzony z kontenera. Wyjdzie w kroku 4 (pierwszy plik
  tworzony przez npm). W SyncBite na tym samym Docker Desktop takie pliki należą do usera.
- Docker utworzył sieć `smart15_default`. Nazwa projektu Compose to nazwa folderu, stąd `smart15-core-1`.

## Krok 3 ⏳ (propozycja z 2026-12-18): `.gitignore`, pierwszy commit, GitHub

Stan przed krokiem: gałąź `main`, zero commitów, brak `origin`, nieśledzone `.idea/` i `compose.yaml`.
Folder `hub/core` jest pusty, więc git go nie widzi (git zapisuje pliki, nie puste foldery).

Plik `/home/tomcze15/smarthome/smart15/.gitignore`:

```
.idea/
```

- **[FAKT z komputera usera]** Folder `.idea/` tworzy edytor JetBrains. Ma w środku własny `.gitignore`
  (pomija m.in. `workspace.xml` i `shelf/`), czyli JetBrains zakłada, że resztę (`modules.xml`, `smart15.iml`,
  `vcs.xml`) można trzymać w repozytorium.
- **[OPINIA]** Pomijamy cały folder: to ustawienia edytora, nie część produktu, a edytor odtwarza je sam.
  **[FAKT z komputera usera]** Tak samo jest w `geo-location-app` i w SyncBite (linia `.idea/`).
- **[FAKT z komputera usera]** W SyncBite linia `.idea/` jest w `.gitignore`, a mimo to 5 plików z `.idea/`
  jest w repozytorium. `.gitignore` działa tylko na pliki jeszcze nieśledzone. Wniosek: plik `.gitignore`
  ma powstać przed pierwszym `git add`.
- Globalny plik usera `~/.config/git/ignore` ma jedną linię (`**/.claude/settings.local.json`), `.idea` tam nie ma.
- Tylko jedna linia, bo nic innego jeszcze nie powstało. `node_modules/` dojdzie w kroku 4, razem z pierwszym
  `npm install` (zasada: nic na zapas).
- Adres zdalny: `git@github.com:tomcze15/smart15.git`. **[FAKT z komputera usera]** oba pozostałe repozytoria
  usera (`syncbite`, `smarthome-knowledge`) mają adres SSH, w `~/.ssh/config` jest wpis `Host github.com`,
  a zapamiętywanie haseł dla HTTPS nie jest ustawione.
- `git branch -M main` z podpowiedzi GitHuba jest zbędne: gałąź już nazywa się `main`.
- #do-sprawdzenia: czy repozytorium na GitHubie istnieje i jest prywatne. Stąd tego nie widać, sprawdza user.

---

## Źródła

Czytane 2026-12-17.

- Docker: [Compose application model, nazwa pliku](https://docs.docker.com/compose/intro/compose-application-model/) ·
  [Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/) ·
  [docker container run](https://docs.docker.com/reference/cli/docker/container/run/) ·
  [tagi obrazu node](https://hub.docker.com/_/node/tags)
- Node.js: [harmonogram wydań](https://github.com/nodejs/Release/blob/main/schedule.json) ·
  [lista wydań](https://nodejs.org/dist/index.json) ·
  [BUILDING.md, wspierane platformy](https://github.com/nodejs/node/blob/main/BUILDING.md)
- docker-node: [README, warianty obrazu](https://github.com/nodejs/docker-node/blob/main/README.md) ·
  [Best Practices](https://github.com/nodejs/docker-node/blob/main/docs/BestPractices.md)
- [Debian: wydania](https://www.debian.org/releases/)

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
- ✅ #decyzja (2026-12-18) **Podstawy i ustawienia narzędzi robię sam.** User: „takie podstawy itp
  konfiguracja prettier eslinta itp... zrób sam przygotuj wszystko całe środowisko oki?”. **[OPINIA]** Moje odczytanie:
  narzędzia i ich ustawienia robię i melduję krótko; kod produktu (model, adaptery, środek) dalej krok po kroku.
- ✅ #decyzja (2026-12-18) **Opisy commitów w smart15 tylko po angielsku.** User, po propozycji opisu
  po polsku: „tylko po angielsku commitujemy!”.
- ✅ #decyzja (2026-12-20) **Zero komentarzy w kodzie, bez wyjątków.** Zmienia P1c z notatki
  [17](17-budowa-core-runda-3-izolacja-procesy.md): wyjątek z SyncBite („nieoczywiste dlaczego”) **nie obowiązuje**
  w smart15. User: „bez wyjątków. CLEAN ARCHITECTURE, KISS, DRY, YAGNI, SOLID itd one sprawią ze kod będzie
  czytelny i nie trzeba komentarz jak dajesz to znaczy że kod jest słaby!”. Te zasady (Clean Architecture,
  KISS, DRY, YAGNI, SOLID) trafiają do zasad projektu. **[OPINIA]** „Dlaczego” niesie nazwa (stałej, funkcji,
  testu), opis commita albo notatka. **[DOK]** Automat może tego pilnować: reguła ESLint widzi wszystkie
  komentarze (`sourceCode.getAllComments()`, własna reguła w pliku ustawień), a `noInlineConfig` wyłącza
  wyłączanie reguł komentarzem. Jeszcze nie dodane.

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

## Krok 3 ✅ (2026-12-18): `.gitignore`, pierwszy commit, GitHub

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

### Wynik kroku 3 (sprawdzone 2026-12-18)

- **[FAKT]** Commit `178accb chore: add Node 26 dev container` (`.gitignore` i `compose.yaml`), gałąź `main`
  śledzi `origin/main`, adres `git@github.com:tomcze15/smart15.git`.
- User potwierdził: repozytorium na GitHubie jest prywatne (stąd tego nie widać).
- Pytanie usera „czemu `chore:`, co to znaczy?”. Odpowiedź: przedrostek z konwencji Conventional Commits,
  tej samej, której user używa w SyncBite (w ostatnich 300 commitach 122 × `feat`, 84 × `fix`, 53 × `docs`,
  20 × `refactor`, 5 × `chore`). **[FAKT]** Specyfikacja definiuje tylko `feat` i `fix`, resztę dopuszcza;
  `chore` w liście typów: zmiany, które nie ruszają kodu ani testów. User wykonał commit z przedrostkiem,
  więc konwencja zostaje **[DEDUKCJA]**.

## Krok 4: propozycja z 2026-12-18 (zastąpiona, patrz „Kroki 4 do 7”): `hub/core/package.json`

Plik `/home/tomcze15/smarthome/smart15/hub/core/package.json`:

```json
{
  "name": "hub-core",
  "private": true,
  "type": "module"
}
```

| Linia | Dlaczego |
|---|---|
| `"name": "hub-core"` | **[FAKT]** npm: gdy paczki nie publikujemy, `name` i `version` są opcjonalne. **[OPINIA]** Nazwa zostaje, bo npm wpisuje ją do pliku blokady i pokazuje w komunikatach. Bez „smart15”, bo to nazwa robocza i ma stać w jak najmniejszej liczbie miejsc (zasada P1a). |
| brak `version` | **[OPINIA]** Opcjonalne, a wersję programu huba ustalimy przy aktualizacjach (temat 14). |
| `"private": true` | **[FAKT]** npm odmawia wtedy publikacji paczki. |
| `"type": "module"` | **[FAKT]** Node 26: pliki `.ts` mają system modułów ustalany tak samo jak `.js`; żeby używać `import` i `export`, dokumentacja każe dodać `"type": "module"` do najbliższego `package.json`. Bez tego pola Node zgaduje z treści pliku i sam opisuje to jako koszt wydajności. |
| brak `engines` | **[OPINIA]** Wersję Node trzyma już znacznik obrazu w `compose.yaml`; drugi zapis tej samej liczby to duplikat. |
| brak `scripts`, zależności, `imports` | Nic na zapas: TypeScript dojdzie w kroku 5, `#/` w kroku 6. |

- **[FAKT]** W Node 26 uruchamianie TypeScript przez usuwanie typów jest stabilne i włączone domyślnie
  (stabilne od 25.2.0 i 24.12.0). Node nie czyta `tsconfig.json`. Rozszerzenia plików w importach są
  obowiązkowe (`import './plik.ts'`). Pliki `.tsx` nie są obsługiwane.
- **[FAKT z kontenera]** npm w kontenerze: 11.21.3. Menedżer paczek to npm: jest w obrazie, user go zna.
- Plik piszemy ręcznie, bez `npm init`. **[FAKT]** `npm init` zadaje pytania i sam zgaduje wartości pól;
  **[OPINIA]** wyszłyby pola, których nie omawialiśmy.
- **KOREKTA 2026-12-18.** Pisałem, że w kroku 4 będzie pierwszy `npm install` i wtedy dopiszemy
  `node_modules/` do `.gitignore` oraz zobaczymy, do kogo należą pliki tworzone z kontenera. W kroku 4 nie ma
  jeszcze żadnej zależności, więc obie rzeczy przechodzą do kroku 5 (TypeScript).
- Sprawdzenie po utworzeniu: `docker exec smart15-core-1 npm pkg get name private type`.

## Kroki 4 do 7 ✅ (2026-12-18): środowisko narzędzi w `hub/core`, przygotowane przeze mnie

WebStorm utworzył `package.json` ze swojego szablonu (`version`, `description`, `main`, zaślepka `test`,
`repository` z adresem HTTPS, bez `type`). Omówione z userem, potem user przekazał podstawy mnie. Plik
zastąpiony.

| Plik | Co w nim jest i dlaczego |
|---|---|
| `package.json` | `name`, `private`, `type: module` (jak w propozycji kroku 4); `imports` `#/*` → `./src/*` (N2); skrypty `typecheck` (`tsc`), `lint`, `format`, `format:check`, `test` (`node --test`, N3), `check` (wszystko po kolei); narzędzia w `devDependencies` z dokładnymi wersjami. |
| `.npmrc` | `save-exact=true`: każda kolejna paczka zapisze się z dokładną wersją. **[FAKT]** Prettier w instrukcji instalacji każe przypinać dokładną wersję, bo każde wydanie zmienia formatowanie. TypeScript i tak musi stać na 6.0 (N4b). |
| `package-lock.json` | dokładne drzewo 98 paczek, tworzy npm. |
| `tsconfig.json` | zestaw z próby 16.12 (notatka 16, sekcja 4) plus `noUncheckedIndexedAccess`. **[FAKT]** ta opcja dodaje `undefined` do odczytu z tablicy i słownika; nie wchodzi w `strict`. **[OPINIA]** pasuje do zakazu `!`: zamiast zgadywać, kod musi sprawdzić. `strict` wpisane jawnie, choć **[FAKT]** w TypeScript 6.0 jest domyślnie włączone. `types: ["node"]` konieczne, bo **[FAKT]** w 6.0 `types` domyślnie jest puste. |
| `eslint.config.js` | `@eslint/js` recommended dla wszystkiego; dla `.ts` typescript-eslint `strictTypeChecked` (m.in. zakaz `any` i `!`) z informacją o typach; zakaz importów względnych w `src`; granice folderów F1 (notatka 16, sekcja 1) jako lista dozwolonych folderów; foldery `adapters/<nazwa>` i `entries/<nazwa>` odczytywane z dysku przy starcie ESLinta, więc nowy adapter dostaje granice bez dopisywania; wyjątek dla `test`, `it`, `describe`, `suite` z `node:test` w regule o nieobsłużonych obietnicach. Komunikaty po angielsku jak reszta kodu. |
| `.prettierrc` | te same pięć ustawień co w SyncBite (bez wtyczki Tailwind): średniki, pojedyncze cudzysłowy, przecinki na końcu, szerokość 100, wcięcie 2. Wpisane jawnie, także te równe domyślnym. |
| `.gitignore` (korzeń) | dopisane `node_modules/`. |

Wersje (rejestr npm, 2026-12-18): `typescript@6.0.3` (najnowsza 7.1.2, ale **[FAKT]** typescript-eslint 8.76.0
deklaruje `typescript >=4.8.4 <6.1.0`), `eslint@10.17.0`, `@eslint/js@10.0.1`, `typescript-eslint@8.76.0`,
`prettier@3.10.3`, `@types/node@26.6.12`. `npm audit`: 0 podatności.

Dlaczego nie pliki `.ts` na ustawienia: **[FAKT]** ESLint ładuje `eslint.config.ts` na Node tylko z dodatkową
paczką `jiti` albo z flagą opisaną jako niestabilna. Dlatego `eslint.config.js`. Prettier: zwykły JSON jak w SyncBite.

Dlaczego bez `eslint-config-prettier`: **[FAKT]** typescript-eslint: ani ESLint, ani typescript-eslint nie
włączają reguł formatowania w zalecanych zestawach; `eslint-config-prettier` potrzebne dopiero, gdy takie
reguły się pojawią.

Wyniki sprawdzenia (kopia folderu w kontenerze, `/tmp/envcheck`, usunięta po sprawdzeniu):
- Poprawne pliki (`contract`, `domain`, jeden test z importem `#/`): `npm run check` przechodzi w całości,
  test przechodzi. Czyli Node 26 uruchamia TypeScript z importami `#/` i `node --test` sam znajduje `*.test.ts`.
- Pierwsze uruchomienie znalazło problem: każde `test()` z `node:test` zgłaszane jako nieobsłużona obietnica
  (`test()` zwraca obietnicę). Naprawione wyjątkiem z dokumentacji typescript-eslint (przykład dokładnie dla
  `node:test`).
- Pliki łamiące zasady zatrzymane: import z `domain` w adapterze, import względny, `any`, `!`, import z adaptera
  w wejściu (ESLint); import typu bez `type`, odczyt z tablicy bez sprawdzenia, `enum` (tsc).
- **[FAKT]** Pliki utworzone przez npm w kontenerze należą na dysku do usera (uid 1000). Zamyka
  #do-sprawdzenia z kroku 2.
- #pulapka Dopóki w `src` nie ma żadnego pliku, `npm run typecheck` (a więc i `check`) kończy się błędem
  TS18003 „No inputs were found”. To oczekiwane; zniknie z pierwszym plikiem (model lampy).
- #pulapka Granice adapterów i wejść ESLint czyta przy starcie. Edytor, który trzyma ESLinta w tle, po dodaniu
  nowego folderu adaptera może potrzebować ponownego uruchomienia ESLinta. **[DEDUKCJA]**, niesprawdzone w WebStormie.
- Nie sprawdzone: działanie ESLinta i Prettiera w WebStormie usera.
- Commit `007aefb chore: add TypeScript, ESLint and Prettier setup` (7 plików), za zgodą usera, wypchnięty.


## Krok 7a ✅ (2026-12-20, zakończony 2026-12-21): zasady w `CLAUDE.md` i reguła ESLint bez komentarzy

Zgoda usera 20.12 („tak”) na: krok 7a w checkliście, kartę „Agenci i skille w smart15” w Plance, projekt
`CLAUDE.md` i reguły ESLint do akceptacji, bez commita. User 20.12: Fable odpada, za drogi.

- `CLAUDE.md` w katalogu głównym smart15: zasady kodu, budowa `src` z granicami importów, zasady pracy,
  komendy. Zebrane z notatek 14 do 19. Dwie zasady wziąłem z SyncBite bez osobnego omówienia w smart15:
  pełne nazwy bez skrótów i wczesne wyjście zamiast zagnieżdżeń. Do potwierdzenia przez usera.
- `hub/core/eslint.config.js`: własna reguła `project/no-comments` zgłasza każdy komentarz
  (`sourceCode.getAllComments()`), `noInlineConfig: true` wyłącza wyłączanie reguł komentarzem. Kopia pliku
  sprzed zmiany w scratchpadzie sesji.
- Nie sprawdzone: kontener `smart15-core-1` nie działał 20.12 (Docker Desktop wyłączony, na drugim demonie
  kontenera nie ma). Do sprawdzenia po włączeniu: kopia folderu w kontenerze z plikiem z komentarzem
  (ma być zatrzymany), potem `npm run check` w prawdziwym folderze.
- Pliki niezacommitowane, czekają na akceptację.
- 2026-12-21: user zaakceptował całość, z dwiema zasadami z SyncBite: „załóżmy że git bo dużo tego a chcę
  iść dalej”. Sprawdzone po włączeniu Docker Desktop (kontener stał zatrzymany, uruchomiony `docker start`):
  na kopii w kontenerze cztery komentarze zatrzymane, `eslint-disable` zignorowany z ostrzeżeniem, poprawne
  pliki przechodzą; w prawdziwym folderze lint, Prettier i testy przechodzą, typecheck dalej TS18003.
  Commit `3c51241 chore: add project rules and no-comments lint rule`, wypchnięty.
- Pomysł usera 21.12: „zawsze najpierw testy mocki a później fizyczny sprzęt”. Zgodne z decyzją z 27.10
  w notatce [05](05-emulator-urzadzen.md) (emulator Zigbee2MQTT, najpierw laptop, potem sprzęt).
- ✅ #decyzja (2026-12-21) **Makiety przed sprzętem.** User: „chyba spoko 🙂 a reszta ok działaj”.
  Kroki 9 i 10 zmienione: 9 to Mosquitto w Dockerze i emulator Zigbee2MQTT z jedną lampą (stan, jasność),
  10 to adapter lampy sprawdzany na emulatorze. Nowy krok 13: faza sprzętowa (Zigbee2MQTT z prawdziwym radiem
  i lampą na RPi5, porównanie z emulatorem). Każde dziwactwo sprzętu znalezione w fazie 13 dopisujemy do
  emulatora jako przypadek testowy. Planka nie pozwala zmieniać punktów checklisty: nowe brzmienia dopisane
  na końcu, stare 9 i 10 do ręcznego usunięcia.


## Krok 8 🔄 (od 2026-12-21): mały model lampy w `contract`

- ✅ #decyzja (2026-12-21) **Numer urządzenia nadaje hub; części od razu** (jeden włącznik w części `main`).
  Zapis i uzasadnienie: notatka [04](04-model-danych-urzadzen.md), sekcja 4. Pierwsza wersja pytania była dla
  usera niezrozumiała („nic tu nie rozumiem”); druga, jako opcje A i B z przykładem wymiany lampy i tabelami
  w bazie, zadziałała.
- User zapytał, czy tego nie ominęliśmy. Nie: zasada z 27.10, rozmowa o „slocie” 22.11, a 15.12 user wybrał
  kolejność „najpierw budowa core, model danych zaraz po niej”. Obie rzeczy były zapisane jako otwarte.

---

## Plan CI/CD (2026-12-20)

Ustalone w rozmowie 18.12 do 20.12 (user pisał z telefonu). User: „zapisz jako plan”. To plan, nie wykonane kroki.
Wcześniejszy kierunek: notatka [10](10-omowienie-runda-3-proces-dane-kopie.md), sekcja 1 (CI/CD w małej wersji).

- **Budowa raz, produkcja tylko uruchamia.** **[DOK]** Twelve-Factor, zasada V: budowa, wydanie i uruchomienie
  ściśle rozdzielone; każde wydanie ma własny numer i się go nie zmienia. **[DEDUKCJA]** Dla hubów to obowiązek:
  hub u klienta nie może sam pobierać kodu i budować (dostęp do repozytorium, różne wyniki budowy, dom bez huba
  po nieudanej budowie). SyncBite dziś buduje na VPS (`git pull` i `docker compose up --build` w `deploy.sh`);
  przy jednym serwerze to działa i zostaje bez zmian.
- **CI w GitHub Actions.** Bez serwera; pula planu Free na prywatne repozytorium (około 2000 minut zwykłej
  maszyny z Linuksem, notatka 10). Czas jednego sprawdzenia nie zmierzony.
- **Gdy pula nie wystarczy:** własna maszyna dla GitHuba (self-hosted runner), nie Jenkins. **[DOK]** Darmowa
  w GitHub Actions, płaci się za własny serwer; łączy się tylko na zewnątrz (HTTPS, port 443), więc w serwerze
  niczego się nie otwiera. **[OPINIA]** Ten sam plik z krokami, nic do przepisania; na osobnej maszynie, nie
  obok produkcji SyncBite.
- **CD przez pobieranie (pull).** Hub i chmura same pytają magazyn obrazów o nową wersję, pobierają ją
  i podmieniają. **[DEDUKCJA]** Dla hubów jedyna droga: stoją za routerem klienta, GitHub ich nie dosięgnie.
  **[OPINIA]** Dla chmury na VPS to samo, jeden sposób na wszystko; wypychanie przez SSH wymagałoby otwarcia SSH
  dla zmiennych adresów GitHuba (dziś SSH na VPS wpuszcza jeden domowy adres). Wzór już działa u usera: okno
  serwisowe na VPS pobiera obrazy Postgresa, Redisa i cloudflared, podmienia najpierw na dev, potem na
  produkcji, przy błędzie wraca do poprzedniego obrazu.
- **Jenkins osobno, do nauki,** na komputerze usera w Dockerze (0 zł); nie buduje produkcji i nie dostaje
  kluczy. **[OPINIA]** Nie na VPS z SyncBite: budowa zabiera pamięć produkcji, a włamanie do panelu Jenkinsa
  daje maszynę z kluczami SyncBite (w tym Allegro).
- Liczby z 18.12 i 20.12 **[DOK]**:
  - Jenkins: minimum 256 MB pamięci, dla małego zespołu zalecane 4 GB i więcej; wymaga Javy 21 lub nowszej;
    w 2026 roku 12 komunikatów o lukach bezpieczeństwa.
  - OVH VPS-1 (2 rdzenie, 4 GB): 16,32 zł netto miesięcznie; VPS-2 (4 rdzenie, 8 GB): 30,77 zł netto.
  - Google Compute Engine, region Iowa: e2-medium 0,0335 USD za godzinę (około 101 zł netto miesięcznie przy
    pracy bez przerwy), e2-standard-2 0,067 USD (około 203 zł). Darmowe e2-micro: 1 GB pamięci, tylko USA.
    Google Cloud Build: 2500 darmowych minut miesięcznie, potem 0,006 USD za minutę. Kurs NBP z 18.12: 4,1458.
  - #pulapka Flutter na Androida: w piaskownicy `sandbox-app` Gradle ma limit pamięci 8 GB (`-Xmx8G`
    w `android/gradle.properties`). To górny limit, nie zmierzone zużycie. Aplikację na iPhone'a buduje tylko
    komputer z macOS.
- #do-sprawdzenia Mender, RAUC, SWUpdate (aktualizacje urządzeń w domach): nie porównane; razem z systemem
  huba (temat 14).
- #pulapka CI na GitHubie dodać dopiero z pierwszym plikiem w `src`: do tego czasu `npm run typecheck` kończy
  się błędem TS18003 i każde sprawdzenie byłoby czerwone.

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

Czytane 2026-12-18.

- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) ·
  [conventional-commit-types](https://github.com/commitizen/conventional-commit-types/blob/master/index.json)
- Node.js 26: [Modules: Packages, pole type](https://nodejs.org/docs/latest-v26.x/api/packages.html) ·
  [Modules: TypeScript](https://nodejs.org/docs/latest-v26.x/api/typescript.html)
- npm 11: [package.json](https://docs.npmjs.com/cli/v11/configuring-npm/package-json) ·
  [npm init](https://docs.npmjs.com/cli/v11/commands/npm-init)
- ESLint: [Configuration Files, pliki TypeScript](https://eslint.org/docs/latest/use/configure/configuration-files) ·
  typescript-eslint: [Typed linting](https://typescript-eslint.io/getting-started/typed-linting/) ·
  [What about formatting?](https://typescript-eslint.io/users/what-about-formatting/) ·
  [no-floating-promises](https://typescript-eslint.io/rules/no-floating-promises/) ·
  [TypeOrValueSpecifier](https://typescript-eslint.io/packages/type-utils/type-or-value-specifier/)
- Prettier: [Install](https://prettier.io/docs/install) · [Configuration](https://prettier.io/docs/configuration) ·
  [Ignore](https://prettier.io/docs/ignore)
- Node.js 26: [Test runner, domyślne wzorce](https://nodejs.org/docs/latest-v26.x/api/test.html)
- TypeScript: [6.0, zmiany wartości domyślnych](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-6-0.html) ·
  [noUncheckedIndexedAccess](https://www.typescriptlang.org/tsconfig/noUncheckedIndexedAccess.html)

Czytane 2026-12-18 i 2026-12-20.

- [Twelve-Factor App, V. Build, release, run](https://12factor.net/build-release-run)
- Jenkins: [Linux, wymagania sprzętowe](https://www.jenkins.io/doc/book/installing/linux/) ·
  [Java](https://www.jenkins.io/doc/book/platform-information/support-policy-java/) ·
  [komunikaty bezpieczeństwa](https://www.jenkins.io/security/advisories/)
- Google Cloud: [Cloud Build, cennik](https://cloud.google.com/build/pricing) ·
  [maszyny ogólnego przeznaczenia, cennik](https://cloud.google.com/products/compute/pricing/general-purpose) ·
  [dyski, cennik](https://cloud.google.com/compute/disks-image-pricing) ·
  [darmowe produkty](https://cloud.google.com/free/docs/free-cloud-features)
- [OVHcloud VPS, ceny w Polsce](https://www.ovhcloud.com/pl/vps/) ·
  [NBP, kurs USD z 18.12](https://api.nbp.pl/api/exchangerates/rates/a/usd/2026-12-18/)
- GitHub: [rozliczanie Actions](https://docs.github.com/en/billing/concepts/product-billing/github-actions) ·
  [self-hosted runners](https://docs.github.com/en/actions/concepts/runners/self-hosted-runners) ·
  [self-hosted runners, wymagania](https://docs.github.com/en/actions/reference/runners/self-hosted-runners)

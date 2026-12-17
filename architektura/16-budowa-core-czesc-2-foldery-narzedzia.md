# Budowa core, część 2: foldery i narzędzia

Spisane 2026-12-16. Źródło: zatwierdzona kolejność D1 z [15](15-budowa-core-stabilnosc-gwarancja.md),
koncepcja z [13](13-budowa-core-koncepcja.md) i [14](14-budowa-core-omowienie-brama-stabilnosc-furtka.md),
dokumentacje czytane 16.12.2026 (lista na końcu) oraz próba zestawu narzędzi uruchomiona 16.12.2026 na
laptopie (Node 24.6.0), w folderze roboczym poza projektem.
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).

Wersja graficzna: <https://claude.ai/artifact/51mrgzjYE6zqC1F8kBrn3f>, sekcja „Część 2”,
plik `/home/tomcze15/smarthome/reports/budowa-core.html`.

---

## 🎯 Wniosek

- ✅ #decyzja (2026-12-17) **F1, N1, N2, N3 zatwierdzone; L1: lampa na Zigbee.** F2 i N4 user chce omówić,
  ciąg dalszy w [17](17-budowa-core-runda-3-izolacja-procesy.md) (sekcja 7).
- Trzy pułapki znalezione przy sprawdzaniu, wszystkie w sekcji 4: TypeScript 7 jako „latest” na npm,
  `rewriteRelativeImportExtensions` przy importach od korzenia, `n/no-sync` bez informacji o typach.
- W folderze projektu nie powstał żaden plik. Repozytorium nadal nie istnieje.

## 1. Foldery w `core` **[OPINIA]**

| Folder | Co w nim jest | Wolno mu importować z projektu |
|---|---|---|
| `contract/` | kontrakt adaptera: kształty danych, numer wersji, z czasem małe funkcje pomocnicze dla autora adaptera | nikogo |
| `domain/` | środek: model domu, brama poleceń, szyna zdarzeń | `contract`, `shared` |
| `adapters/<nazwa>/` | jeden adapter urządzeń; pierwszy `zigbee2mqtt` | tylko `contract` i własny folder (biblioteki z npm dozwolone) |
| `supervisor/` | nadzorca adapterów: limit czasu, bezpiecznik, restart | `contract`, `shared` |
| `entries/<nazwa>/` | wejścia; pierwsze `local` (REST i WebSocket w domu), później `cloud` | `domain`, `shared` |
| `settings/` | ustawienia czytane przy starcie | `shared` |
| `shared/` | wspólne funkcje bez wiedzy o domu | nikogo |
| `main.ts` | tworzy moduły i łączy je ze sobą | wszystkich; jedyny taki plik |
| później: `storage/`, `watchdog/` | zapis na dysku, wątek-strażnik; pliki danych poza obrazem programu | do ustalenia |

- Środek nie importuje adaptera ani nadzorcy. Dostaje je od `main.ts` jako funkcję zgodną z kontraktem; test
  podaje w to miejsce sztuczny adapter.
- Adapter nie sięga nawet do `shared`, bo ma być pisany tak, jakby autor miał tylko kontrakt (K6). Wspólne
  funkcje dla adapterów trafiają do `contract`, żeby nie łamać zasady „zero duplikowania”.
- Pierwsza wersja; podfoldery w `domain` powstaną w lekcjach.

Nazwy plików: małe litery i myślniki, pełne słowa, jedna rzecz w pliku; `nazwa.types.ts`,
`nazwa.constants.ts`, `nazwa.test.ts` obok pliku, który sprawdza. Import zawsze od korzenia:
`import type { DeviceCommand } from '#/contract/adapter-contract.types.ts';`

## 2. Repozytorium **[OPINIA]**

```
smarthome/        repozytorium (nazwa robocza)
├── hub/
│   ├── core/     program „core”
│   └── deploy/   Docker Compose, ustawienia Mosquitto i Zigbee2MQTT
├── protocol/     format wiadomości: jeden opis dla huba, aplikacji i chmury
├── app/          aplikacja Flutter (później)
└── cloud/        nasza chmura (później)
```

Za jednym: jedna osoba, jeden format wiadomości dla trzech części (decyzja z 15.12), jedno miejsce na naukę
testów i wdrażania. Za osobnymi: różne narzędzia w jednym miejscu, trudniejszy dostęp częściowy dla kogoś
z zewnątrz.

## 3. Narzędzia

| Co | Wybór | Fakty |
|---|---|---|
| Node | linia 26 | Active LTS od 2026-10-28, koniec wsparcia 2029-04-30; linia 24 w fazie utrzymania od 2026-10-20. Najnowsza 26.15.0 (2026-12-07). **[DOK]** |
| Uruchamianie TypeScriptu | Node uruchamia `.ts` sam, typy sprawdza `tsc --noEmit` | Wycinanie typów stabilne od 24.12.0 i 25.2.0; Node ignoruje `tsconfig.json`; w 26.0.0 usunięto flagę przekształcania składni. **[DOK]** |
| Wersja TypeScriptu | 6.0.x, przypięta | npm `latest` = 7.0.2, linia 6 kończy się na 6.0.3; typescript-eslint 8.76.0 deklaruje `>=4.8.4 <6.1.0`. **[DOK]** |
| Importy od korzenia | `#/…` przez `"imports": { "#/*": "./src/*" }` w `package.json` | Node dopuszcza `#/` od 24.14.0 i 25.4.0; TypeScript od 6.0 przy `nodenext` i `bundler`. **[DOK]** |
| Testy | `node --test` | Stabilny od 20.0.0; domyślnie znajduje `*.test.ts`; sztuczny zegar stabilny od 23.1.0; tryb `--watch` stabilny od 26.14.0; pokrycie eksperymentalne; atrapy modułów we wczesnej fazie. **[DOK]** |
| Granice i zwyczaje | ESLint 10 + typescript-eslint 8 | Podstawowa reguła `no-restricted-imports` obsługuje składnię TypeScriptu od ESLint 9.37.0. **[DOK]** |
| Formatowanie | Prettier 3 | jak w SyncBite |
| Ustawienia | zmienne środowiskowe → jeden moduł → sprawdzenie przy starcie (Zod 4) | zasada „config w środowisku”; `--env-file` stabilne od 24.10.0. **[DOK]** |
| Kontener | oficjalny obraz Node, użytkownik `node`, `--init`, `CMD ["node", …]`, `NODE_ENV=production`, limit pamięci | zalecenia docker-node. **[DOK]** |
| Mosquitto w hubie | wejście tylko z hasłem, port nie na sieć domową | `allow_anonymous` domyślnie `false`, gdy zdefiniowano nasłuch. **[DOK]** |

Odłożone: Vitest 5.1.2 (wymaga Vite ≥ 6.4.0 i Node ≥ 22.12.0 **[DOK]**); eslint-plugin-boundaries 7.4.5
i dependency-cruiser 18.9.1 jako osobne narzędzia do granic; klasyczne budowanie do JavaScriptu jako wyjście
awaryjne.

## 4. Próba zestawu narzędzi (2026-12-16, laptop, Node 24.6.0)

Wersje: `typescript@6.0.3`, `eslint@10.17.0`, `typescript-eslint@8.76.0`, `eslint-plugin-n@18.6.0`,
`@types/node@26.6.12`. Mały projekt: `contract`, `domain`, `adapters/zigbee2mqtt`, jeden test.

| Co sprawdzałem | Wynik |
|---|---|
| `tsc --noEmit` z importami `#/….ts` i przepisem z dokumentacji Node (`rewriteRelativeImportExtensions`) | ❌ błąd TS2877: końcówka `.ts` przy imporcie, który nie jest względny |
| to samo z `allowImportingTsExtensions` zamiast `rewriteRelativeImportExtensions` | ✅ |
| `enum` przy `erasableSyntaxOnly` | zgłoszony: TS1294 |
| import typu bez słowa `type` przy `verbatimModuleSyntax` | zgłoszony: TS1484 |
| `node --test` z importami `#/` na Node 24.6.0 | ❌ `ERR_INVALID_MODULE_SPECIFIER` (zgodnie z dokumentacją: za stara wersja) |
| ten sam projekt z przedrostkiem `#root/` | ✅ test w TypeScripcie przeszedł |
| ESLint: import z `domain` do `adapters`, import z adaptera do `domain`, import względny, `any`, `!`, `readFileSync` w adapterze | ✅ 6 z 6 zgłoszonych |
| `n/no-sync` bez informacji o typach | ❌ reguła rzuca błąd; trzeba `parserOptions.projectService: true` |

#pulapka `npm install typescript` da dziś 7.0.2, poza zakresem typescript-eslint.
#pulapka Przepis `tsconfig` z dokumentacji Node nie pasuje do importów od korzenia.
#pulapka Reguły na folder to lista dozwolonych importów zapisana wyrażeniem regularnym na tekście importu;
działa, bo każdy import zaczyna się od `#/` i nazwy folderu.

Ustawienia `tsconfig.json`, które przeszły próbę: `noEmit`, `target: esnext`, `module: nodenext`,
`allowImportingTsExtensions`, `erasableSyntaxOnly`, `verbatimModuleSyntax`, `strict`, `types: ["node"]`.

## 5. Co z tego wynika przy pisaniu kodu

- Nie ma `enum`; zamiast niego obiekt ze stałymi i `as const` (zgodne ze zwyczajem „nazwa bazowa i nazwy
  wyliczane”).
- Import typu ze słowem `type`; bez niego program wywali się przy starcie. **[DOK]**
- W imporcie pełna nazwa pliku z końcówką `.ts`. **[DOK]**
- Bez właściwości w parametrach konstruktora i bez przestrzeni nazw z kodem. **[DOK]**

## 6. Pierwsze urządzenie

- User ma lampę produkcji Tuya. ⏳ Zigbee czy Wi-Fi: nie wiadomo. W piaskownicy była sparowana przez
  Zigbee2MQTT lampa RGB; jeśli to ta sama, pasuje do pierwszej drogi (Zigbee2MQTT → MQTT → `core`).
- **[DO SPRAWDZENIA]** Jeśli lampa jest na Wi-Fi: czy ma oficjalną drogę lokalną. Nie czytane.
- Drugie urządzenie: Shelly **[OPINIA]**. Drugi, inny protokół sprawdzi kontrakt adaptera, a test odporności
  dostanie prawdziwy adapter. Potrzebna lista modeli Shelly i Sonoff (nadal niepodana).

## 7. Decyzje: odpowiedzi usera z 2026-12-17 (runda 3, część 2)

✅ #decyzja (2026-12-17) F1, N1, N2, N3: zatwierdzam. L1: tak, Zigbee (lampa z piaskownicy). F2 i N4: chcę
omówić, ciąg dalszy w [17](17-budowa-core-runda-3-izolacja-procesy.md). Brzmienia kart, na które user odpowiadał:

- **F1.** Foldery jak w sekcji 1; adapter importuje tylko `contract`.
- **F2.** Jedno repozytorium na cały projekt: `hub` (w nim `core` i `deploy`), `protocol`, `app`, `cloud`.
- **N1.** Node 26, pliki TypeScript uruchamia sam Node; bez `enum`, końcówka `.ts` i słowo `type` w importach.
- **N2.** Importy od korzenia jako `#/…`; importy względne blokuje ESLint.
- **N3.** Testy przez `node --test`, plik `*.test.ts` obok kodu.
- **N4.** Reszta zestawu: ESLint (granice i zwyczaje), Prettier, ustawienia z jednego modułu, TypeScript 6.0.
- **L1.** Czy lampa od Tuya jest na Zigbee.

## 8. Czego nie sprawdziłem #do-sprawdzenia

- Uruchomienia importów `#/` na Node 26 (tylko dokumentacja; lokalny Node 24.6.0 jest za stary).
- Czasu startu `core` na docelowym komputerze.
- Którego obrazu Node użyć i jak ustawić limit pamięci.
- Czy w dniu zakładania repozytorium typescript-eslint obsłuży TypeScript 7.
- Zod: tylko wersja (4.6.7 na npm), bez czytania dokumentacji; znany z SyncBite.

---

## Źródła

Wszystkie czytane 2026-12-16.

- Node.js: [harmonogram wersji](https://github.com/nodejs/Release/blob/main/schedule.json) ·
  [Modules: TypeScript](https://nodejs.org/api/typescript.html) ·
  [Subpath imports](https://nodejs.org/api/packages.html#subpath-imports) ·
  [Test runner](https://nodejs.org/api/test.html) · [--env-file](https://nodejs.org/api/cli.html#--env-filefile)
- [TypeScript 6.0: Subpath Imports Starting with #/](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-6-0.html)
- [typescript-eslint: Dependency Versions](https://typescript-eslint.io/users/dependency-versions/) ·
  [no-restricted-imports](https://typescript-eslint.io/rules/no-restricted-imports/)
- [ESLint: no-restricted-imports](https://eslint.org/docs/latest/rules/no-restricted-imports)
- [eslint-plugin-boundaries](https://github.com/javierbrea/eslint-plugin-boundaries) ·
  [dependency-cruiser](https://github.com/sverweij/dependency-cruiser) · [Vitest](https://vitest.dev/guide/)
- [Node.js Docker: Best Practices](https://github.com/nodejs/docker-node/blob/main/docs/BestPractices.md)
- [The Twelve-Factor App: Config](https://12factor.net/config)
- [Mosquitto: mosquitto.conf](https://mosquitto.org/man/mosquitto-conf-5.html)
- npm, wersje pakietów z rejestru: [typescript](https://registry.npmjs.org/-/package/typescript/dist-tags)

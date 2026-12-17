# Budowa core, runda 3: izolacja adapterów w osobnych procesach, strażnik, repozytorium, Zod, TypeScript

Spisane 2026-12-17. Źródło: odpowiedzi usera z 17.12.2026 na karty rundy 3 z notatek
[15](15-budowa-core-stabilnosc-gwarancja.md) i [16](16-budowa-core-czesc-2-foldery-narzedzia.md), dokumentacje
czytane 17.12.2026 (lista na końcu) oraz próby uruchomione 17.12.2026 na laptopie (Node 24.6.0), poza folderem
projektu. Skrypty prób były jednorazowe i nie są zachowane; niżej jest opis metody i wyniki.
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).

Wersja graficzna: <https://claude.ai/artifact/51mrgzjYE6zqC1F8kBrn3f>, sekcja „Runda 3”,
plik `/home/tomcze15/smarthome/reports/budowa-core.html`.

---

## 🎯 Wniosek

- ✅ #decyzja (2026-12-17) **P1c, F1, N1, N2, N3 zatwierdzone; L1: lampa jest na Zigbee** (ta z piaskownicy).
- User przy S1, S2, F2, N4 wybrał „chcę omówić” i zapytał, czy „osobne kontenery/wątki” nie będą lepsze
  („tutaj czuję ból w przyszłości, jak dobrze tego nie przygotujemy”).
- **ZMIANA REKOMENDACJI [OPINIA po próbach]:** każdy adapter od pierwszego dnia w **osobnym procesie**,
  w jednym kontenerze, pod nadzorcą. Osiem prób: procesy 8/8, wątki 5/8 (7/8 po dołożeniu limitu zdarzeń
  i większej puli), wszystko w jednym wątku 0/5. Koszt pamięci procesu i wątku jest taki sam (ok. 20 MB).
- **KOREKTY do notatek 13 i 14:** (1) „osobny proces kosztuje pamięć, koszt bez zysku” było założeniem, nie
  pomiarem; wycofane. (2) „błąd złapany” przez nadzorcę w jednym programie dotyczy tylko wywołań, które robi
  nadzorca; błąd we własnej obsłudze wiadomości adaptera kończy cały program.
- Strażnik: limit 3 s z próby 16.12 dawał fałszywy alarm przy programie zajętym przez 3,5 s (user to
  przewidział). Propozycja: dwa progi (ostrzeżenie, potem koniec), liczby po pomiarze na hubie.
- Testy odporności: user „na 1000% będziemy musieli mieć, bo stabilność tej apki to klucz do sukcesu”.
  Zapisane jako **wymaganie**.
- ✅ 2026-12-17: user odpowiedział na rundę 4. K4c, S1, F2, N4a, N4b zatwierdzone; S2 „chcę omówić”.
  Ciąg dalszy i krytyka prób w [18](18-budowa-core-runda-4-straznik-wzorce.md).

## 1. Odpowiedzi usera z 17.12.2026 (runda 3)

| Punkt | Odpowiedź | Zapis |
|---|---|---|
| S1 wymaganie i test odporności | chcę omówić | testy „na 1000%”; pytanie o mocniejszą izolację → sekcje 2–5; S1 wraca ⏳ |
| S2 wątek-strażnik i kwarantanna | chcę omówić | pytanie o fałszywy alarm przy „zamuleniu” na 3 s → sekcja 6; S2 wraca ⏳ |
| P1c bez komentarzy, także przy kontrakcie | zatwierdzam | ✅ #decyzja (2026-12-17) |
| F1 foldery w `core` | zatwierdzam | ✅ #decyzja (2026-12-17); pytanie o nazwę `main.ts` → sekcja 9 |
| F2 jedno repozytorium | chcę omówić | waha się, Flutter widzi jako osobne repo; pytanie o testy → sekcja 7; F2 wraca ⏳ |
| N1 Node 26, TypeScript bez budowania | zatwierdzam | ✅ #decyzja (2026-12-17) |
| N2 importy `#/` | zatwierdzam | ✅ #decyzja (2026-12-17) |
| N3 `node --test` | zatwierdzam | ✅ #decyzja (2026-12-17); co do Vitest: „zdecyduj” → sekcja 9 |
| N4 reszta zestawu | chcę omówić | pytania: czy Zod, skoro jest TS; dlaczego TS 6, skoro jest 7 → sekcja 8; N4a, N4b ⏳ |
| L1 lampa | tak, Zigbee (ta z piaskownicy) | ✅ (2026-12-17) „lampka jakaś chińska taniocha”, produkcji Tuya |

Uwagi usera poza kartami: drugie urządzenie od Shelly „super”; nazwa `main.ts`: „może jakiś loader,
initializer… ale dobra, to w praniu wyjdzie”.

## 2. Osiem prób, trzy warianty (2026-12-17, laptop, Node 24.6.0) **[FAKT z próby]**

Metoda: zdrowy adapter odpowiada po 5 ms i co 20 ms dostaje polecenie; obok adapter celowo zepsuty. Nadzorca
kończy adapter po 1 s ciszy (bicie serca), po trzech awariach z rzędu kwarantanna. Trzy warianty: wszystko
w jednym wątku, osobny wątek (`worker_threads`, limit sterty 64 MB), osobny proces (`child_process.fork`).

| Co psuje się w adapterze | Jeden wątek (K4 z 16.12) | Wątek na adapter | Proces na adapter |
|---|---|---|---|
| 1. błąd we własnej obsłudze wiadomości | cały program kończy się kodem 1 | pada wątek; zdrowy 5,4 ms | pada proces; zdrowy 5,5 ms |
| 2. odrzucona obietnica bez obsługi | cały program kończy się kodem 1 | pada wątek | pada proces |
| 3. `process.exit` w adapterze | cały program się kończy | kończy się wątek | kończy się proces |
| 4. pętla bez końca | stoi wszystko | wątek zakończony po 1 s ciszy w 1–2 ms | proces zakończony po 1 s ciszy |
| 5. wyciek w zwykłych obiektach | cały program pada (brak pamięci) | pada wątek przy limicie 64 MB | kończy się proces |
| 6. wyciek w buforach | nie próbowane | **nie chroni**: RSS programu 562 MB w 6 s | nadzorca kończy proces przy limicie RSS (200 MB) |
| 7. zalew zdarzeń | nie próbowane | **bez limitu nie chroni**: pętla główna stała do 3,2 s, 2 polecenia przepadły; z limitem 200/s bez wpływu | program główny bez wpływu, adapter w kwarantannie; z limitem bez wpływu |
| 8. zajęta wspólna pula libuv | nie próbowane | **nie chroni**: `fs.stat` w programie głównym mediana 2,3 s; z `UV_THREADPOOL_SIZE=64` bez wpływu | bez wpływu (0,09 ms), każdy proces ma własną pulę |

- W jednym wątku błąd z prób 1–2 da się złapać globalnie i `AsyncLocalStorage` wskazał winny adapter, ale
  dokumentacja Node odradza dalszą pracę po `uncaughtException` **[FAKT]**.
- Pula libuv: domyślnie 4 wątki, jedna na proces, wspólna dla wszystkich pętli zdarzeń; `dns.lookup` i operacje
  na plikach z niej korzystają **[FAKT]**. W próbie pulę zajęło liczenie (`pbkdf2`), nie prawdziwy brak DNS.
- Pliki `.ts` w procesie potomnym działają bez budowania (sprawdzone na 24.6.0).

## 3. Koszt (10 adapterów, każdy z wczytaną biblioteką `mqtt` 5.18.0) **[FAKT z próby]**

| Pomiar | Wątek | Proces |
|---|---|---|
| pamięć na adapter (część wspólna Node liczona raz) | ok. 20 MB | ok. 20–24 MB |
| start jednego adaptera | 80–105 ms | 70–100 ms |
| polecenie tam i z powrotem, sam transport | 0,03–0,04 ms | 0,09–0,16 ms |

RSS jednego procesu to ok. 70 MB, bo `top` dolicza każdemu wspólną część Node. Homebridge podaje dla swoich
osobnych procesów 20–30 MB **[FAKT]**. Na hubie start będzie wolniejszy #do-sprawdzenia.

## 4. Co robią inni (odpowiedź na „Homey i HA tego nie izolują?”)

- **Homey Pro [FAKT]:** aplikacje są w piaskownicy z własnym katalogiem głównym, a usunięcie aplikacji kończy
  jej proces, czyli każda aplikacja to osobny proces. Że awaria jednej nie rusza reszty, to **[DEDUKCJA]**.
- **ioBroker [FAKT]:** adapter to osobny proces. **Homebridge [FAKT]:** opcja „child bridge”.
- **Home Assistant [FAKT]:** integracje w jednym programie; błąd przy starcie integracji łapie i ponawia start
  z rosnącą przerwą do 10 minut; blokujące wywołanie zatrzymuje całość, więc je wykrywa; tryb bezpieczny
  i awaryjny; Matter i Z-Wave w osobnych programach.
- Trzy z czterech izolują procesem.

## 5. Wątek, proces czy kontener **[OPINIA]**

- **Wątek:** nie dla adapterów (trzy dziury z sekcji 2, pamięci nie oszczędza). Zostaje wątek-strażnik
  programu głównego.
- **Proces:** nasze adaptery. Node ma stabilny model uprawnień procesu (pliki, sieć) **[FAKT]**, nie próbowany
  #do-sprawdzenia. Ta sama droga posłuży furtce z K6 (obcy kod), tylko z ostrzejszymi ograniczeniami.
- **Kontener:** programy z własnym radiem (Zigbee2MQTT, później Matter), kiedyś obcy kod. Dla naszych adapterów
  za ciężki: program główny musiałby sterować Dockerem (Docker: sterować demonem powinni tylko zaufani
  użytkownicy **[FAKT]**), do tego osobny obraz i aktualizacja każdego adaptera.
- Kwarantanna robi się prosta: winny jest proces, który zamilkł albo padł (wcześniej #do-sprawdzenia).
- Nie zmienia się: K2, K3, K5, K6, F1 (folder `supervisor`), adapter jako zwykły moduł, testy jednostkowe
  adaptera bez procesu. Koszt: nadzorca to najtrudniejszy moduł (kilkaset linii, 2–3 lekcje **[OPINIA]**),
  własne połączenia w każdym adapterze, między programem głównym a adapterem tylko dane.
- Pierwsza lekcja bez nadzorcy (lampa wprost), nadzorca w następnych.

**K4, proponowane brzmienie:** każdy adapter od pierwszego dnia w osobnym procesie; uruchamia go i pilnuje
nadzorca w `core` (limit czasu, bezpiecznik, bicie serca, limit pamięci, limit zdarzeń, kwarantanna po trzech
awariach z rzędu); jeden kontener i jedno wdrożenie; programu głównego pilnuje wątek-strażnik; kontrakt
z samych danych.

## 6. Strażnik i fałszywy alarm (2026-12-17, laptop) **[FAKT z próby]**

| Sytuacja | Jeden próg 3 s | Dwa progi (ostrzeżenie 1 s, koniec 15 s) |
|---|---|---|
| cały program wstrzymany na 5 s (SIGSTOP), po 3 próby | bez alarmu (strażnik stał razem z programem) | bez alarmu |
| program główny zajęty bez przerwy 3,5 s | **zakończył program** (fałszywy alarm) | ostrzeżenie po 1,25 s, program działał dalej |
| jeden rdzeń dzielony z 8 programami zajmującymi procesor, 10 s | nie próbowane | bez alarmu |

- Propozycja **[OPINIA]**: dwa progi; liczby po pomiarze na hubie #do-sprawdzenia. Punkt odniesienia: HEALTHCHECK
  Dockera domyślnie 30 s odstępu, 30 s na odpowiedź, 3 próby **[FAKT]**.
- Przy procesach pomyłka nadzorcy kosztuje jeden adapter (wraca po ok. 0,1 s na laptopie), nie cały dom.
- Nie sprawdzone: brak pamięci w komputerze, zapis na bardzo wolny dysk #do-sprawdzenia (przy wyborze zapisu).

## 7. Repozytorium **[OPINIA]**

- Pytanie usera: czy mała zmiana w `core` uruchomi wszystkie testy Fluttera. Nie: w GitHub Actions zadanie
  uruchamia się tylko dla zmienionych ścieżek (`paths`) **[FAKT]**. Zmiana w `protocol` uruchamia oba zestawy
  i tak ma być.
- Za jednym repozytorium: jedna zmiana umowy, huba i aplikacji w jednym commicie; sprawdzenie zgodności
  aplikacji z hubem z automatu; AI widzi obie strony API w jednej sesji.
- Za osobnymi: dostęp dla kogoś tylko do części, część publiczna.
- Odwracalne: GitHub opisuje wydzielenie folderu z historią (`git filter-repo`) **[FAKT]**.
- Notatki usera są na GitHubie; kod zakładam tam samo **[DEDUKCJA]**.

## 8. Zod i TypeScript 7

- **Zod [FAKT z próby]** (TypeScript 6.0.3, Zod 4.6.7): `JSON.parse(...) as Typ` z jasnością „jasno” przechodzi
  `tsc`, w biegu daje „jasno10”; brak zmiennej z portem daje `NaN`. Zod odrzuca oba z powodem. Typ ze schematu
  (`z.infer`) i `z.toJSONSchema()` działają. Zod nie ma zależności **[FAKT]**.
- Zasada **[OPINIA]**: Zod tylko w drzwiach (ustawienia, wiadomości z Zigbee2MQTT i urządzeń, żądania
  z aplikacji, wiadomości od procesu adaptera); w środku same typy.
- Inne biblioteki (Valibot 1.6.0, ArkType 3.0.10, TypeBox 0.34.52 + Ajv 8.20.0) nie porównane u źródła.
- **TypeScript [FAKT]:** `latest` w npm to 7.0.2, jest 7.1.1-rc. Ogłoszenie 7.0 (2026-07-08): wersja 7.0 nie
  ma API dla narzędzi, nowe API zapowiadane na 7.1; zespół radzi trzymać narzędzia (typescript-eslint) na 6.0
  obok. typescript-eslint 8.76.0: `typescript >=4.8.4 <6.1.0` (stan 17.12.2026). Dlatego przypinamy 6.0;
  przejście później to jedna linia.

## 9. Krótkie odpowiedzi

- **Vitest czy `node --test`:** zostaje `node --test` **[OPINIA]**: testy uruchamia ten sam Node co program
  (`#/` i `.ts` bez osobnych ustawień), środek dostaje zależności z zewnątrz (atrapy zamiast podmiany modułów),
  mniej paczek. Wracamy, gdy zabraknie konkretnej rzeczy.
- **`main.ts`:** plik, który tworzy moduły i łączy je ze sobą; ładowaniem adapterów zajmuje się nadzorca.
  Nazwa do zmiany w minutę. Szkic na stronie jest ilustracją, nie kodem projektu.

## 10. Decyzje: odpowiedzi usera z 2026-12-17 (runda 4)

✅ #decyzja (2026-12-17) K4c (osobne procesy), S1, F2, N4a, N4b: zatwierdzam. S2: chcę omówić, ciąg dalszy
w [18](18-budowa-core-runda-4-straznik-wzorce.md). Brzmienia kart, na które user odpowiadał:

- **K4c.** Każdy adapter w osobnym procesie pod nadzorcą; jeden kontener i jedno wdrożenie. Zastępuje „jeden
  program” z K4. Warianty na karcie: procesy, wątki, jeden program, omówić.
- **S1.** Wymaganie + osiem prób jako testy odporności przy każdej zmianie kodu.
- **S2.** Strażnik z dwoma progami, liczby po pomiarze; kwarantanna po trzech awariach z rzędu.
- **F2.** Jedno repozytorium, testy tylko dla zmienionego folderu.
- **N4a.** Zod tylko w drzwiach.
- **N4b.** TypeScript przypięty do 6.0 do czasu wsparcia wersji 7 w ESLint; reszta N4 bez zmian.

## 11. Czego nie sprawdziłem #do-sprawdzenia

- Czas startu adaptera i całego `core` na docelowym komputerze.
- Model uprawnień Node dla procesu adaptera.
- Prawdziwy brak internetu przy adapterze chmurowym.
- Brak pamięci w komputerze i zapis na bardzo wolny dysk.
- Próby na Node 26 (robione na 24.6.0).
- Podział na procesy w openHAB.

---

## Źródła

Wszystkie czytane 2026-12-17.

- [Homey Apps SDK: Homey Cloud](https://apps.developer.homey.app/guides/homey-cloud)
- [Home Assistant: Setup failures and exceptions](https://developers.home-assistant.io/docs/integration_setup_failures/)
- Node.js: [Child process](https://nodejs.org/api/child_process.html) ·
  [Permissions](https://nodejs.org/api/permissions.html) ·
  [DNS, uwagi o dns.lookup](https://nodejs.org/api/dns.html#implementation-considerations)
- [libuv: Thread pool work scheduling](https://docs.libuv.org/en/v1.x/threadpool.html)
- [Docker Engine security](https://docs.docker.com/engine/security/)
- GitHub: [Workflow syntax, filtr paths](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) ·
  [Splitting a subfolder out into a new repository](https://docs.github.com/en/get-started/using-git/splitting-a-subfolder-out-into-a-new-repository)
- Zod: [dokumentacja](https://zod.dev/) · [JSON Schema](https://zod.dev/json-schema)
- [TypeScript: Announcing TypeScript 7.0](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)
- [typescript-eslint: Dependency Versions](https://typescript-eslint.io/users/dependency-versions/)
- Wcześniejsze źródła (ioBroker, Homebridge, Home Assistant, Docker HEALTHCHECK, Node worker threads): notatki
  [14](14-budowa-core-omowienie-brama-stabilnosc-furtka.md) i [15](15-budowa-core-stabilnosc-gwarancja.md).

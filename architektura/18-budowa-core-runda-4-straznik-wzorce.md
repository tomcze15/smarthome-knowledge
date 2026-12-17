# Budowa core, runda 4: odpowiedzi usera, strażnik omawiany w rozmowie, wzorce z innych systemów

Spisane 2026-12-17. Źródło: odpowiedzi usera z 17.12.2026 na karty rundy 4 z notatki
[17](17-budowa-core-runda-3-izolacja-procesy.md) i dokumentacje czytane 17.12.2026 (lista na końcu).
Tym razem bez własnych prób: user je skrytykował (sekcja 2).
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).

Strona <https://claude.ai/artifact/51mrgzjYE6zqC1F8kBrn3f>: user poprosił, żeby najpierw omówić strażnika
w rozmowie. Po uzgodnieniu zaktualizowana jednym ruchem (wersja 6): tabela „Runda 4”, zapis uzgodnienia
w części „Strażnik”, kart do kliknięcia już nie ma.

---

## 🎯 Wniosek

- ✅ #decyzja (2026-12-17) **K4c, S1, F2, N4a, N4b zatwierdzone.** Każdy adapter w osobnym procesie pod
  nadzorcą; osiem prób jako testy odporności w projekcie; jedno repozytorium; Zod tylko w drzwiach;
  TypeScript 6.0.
- ✅ #decyzja (2026-12-17) **S2 (strażnik) uzgodniony w rozmowie** (sekcja 4). User: „liczby możesz na razie
  wziąć z Kubernetesa, czemu nie, przecież to na stałe nie jest, potem zmienimy co najwyżej”.
- **Budowa `core` jest uzgodniona w całości.** Nowa zasada pracy usera w sekcji 7; pytanie o Buildroot w sekcji 8.
- User o moich próbach z 17.12: wykonane bez uprzedzenia, wynik podany jako tabela punktów, „nic dla mnie
  z tego nie wynika”, „testy pisane na kolanie”. Zasada na przyszłość w sekcji 2.
- User pyta, jak robią to inni („nie wymyślamy koła na nowo”) i chce limitów „pewnych, sprawdzonych,
  sensownych”. Odpowiedź: to znane wzorce z nazwami i z wartościami domyślnymi (sekcja 3).
- User chce zacząć pisać kod. Strażnik tego nie blokuje: pierwsza lekcja to lampa bez nadzorcy.

## 1. Odpowiedzi usera z 17.12.2026 (runda 4)

| Punkt | Odpowiedź | Zapis |
|---|---|---|
| K4c każdy adapter w osobnym procesie, jeden kontener, jedno wdrożenie | zatwierdzam: osobne procesy | ✅ #decyzja (2026-12-17); zastępuje „jeden program” z K4 |
| S1 wymaganie + osiem prób jako testy odporności | zatwierdzam | ✅ #decyzja (2026-12-17) |
| S2 strażnik z dwoma progami, kwarantanna | chcę omówić; po rozmowie zgoda | ✅ #decyzja (2026-12-17), brzmienie z sekcji 4 |
| F2 jedno repozytorium, testy dla zmienionego folderu | zatwierdzam | ✅ #decyzja (2026-12-17) |
| N4a Zod tylko w drzwiach | zatwierdzam | ✅ #decyzja (2026-12-17) |
| N4b TypeScript 6.0 do czasu wsparcia wersji 7 w ESLint | zatwierdzam („dobrze, to 6 zostaje”) | ✅ #decyzja (2026-12-17) |

## 2. Uwagi usera poza kartami

- **Cel:** „nie chcę mieć takiego gniota jak HA, tylko mieć to profesjonalnie rozwiązane”. Sam nie zna
  rozwiązań, dlatego chce wiedzieć, jak robią to inni.
- **Próby z 17.12:** nie wiedział, że je robię; tabela „0 z 5, 5 z 8, 8 z 8” nic mu nie powiedziała; nie ufa
  jednorazowym skryptom. **Zasada:** żadnych własnych prób bez uprzedzenia i zgody (co sprawdzam, po co, ile to
  kosztuje); najpierw źródła i znane wzorce; wynik opisywać skutkiem, nie punktacją. Dowodem mają być testy
  odporności w projekcie (S1), które user sam uruchomi.
- **Strażnik:** „dalej mi nie siedzi”; pomysł usera: limity jak w API („np. 100 ms na odpowiedź”), ale
  sprawdzone i sensowne. Prosi o schemat działania w rozmowie i pyta, czy to nie za wcześnie i czy późniejsza
  zmiana będzie kłopotem.
- **Proces:** „na chłopski rozum lepiej proces”; ból to wymiana informacji; widzi zaletę na przyszłość
  (aplikacje innych twórców w procesach z uprawnieniami). Martwi go akapit „Co to kosztuje”.
- **Liczby:** „nasz hub będzie punktem odniesienia”.
- **CI/CD:** chciałby własne środowisko testowe, nie jest pewien GitHuba; „palący temat to chyba nie jest”.
- **Node:** testujemy na wersji, na której będzie projekt.
- Niesprawdzone rzeczy z notatki 17 (uprawnienia procesu, brak internetu, brak pamięci, wolny dysk): przyjął
  do wiadomości, wyjdą w testach.

## 3. Jak robią to inni: wzorce i wartości domyślne **[FAKT]**

| Wzorzec | Kto | Co mówi dokumentacja |
|---|---|---|
| Gródź (bulkhead): części odgrodzone, awaria jednej nie zatapia reszty | Azure Architecture Center | nazwa od grodzi w kadłubie statku |
| Osobne procesy dla obcego albo zawodnego kodu | Chromium | procesy odgrodzone od siebie; przeglądarka pilnuje uchwytów procesów, po awarii pokazuje „smutną kartę” i tworzy nowy proces; proces w piaskownicy |
| Rozszerzenia poza programem głównym | VS Code | host rozszerzeń pilnuje, żeby rozszerzenie nie spowalniało startu ani interfejsu |
| Nadzorca z limitem restartów | Erlang/OTP | więcej niż 1 restart w 5 s (domyślnie) → nadzorca kończy dzieci i siebie, sprawa idzie poziom wyżej |
| Sprawdzanie życia i restart | Kubernetes | co 10 s, 1 s na odpowiedź, restart po 3 nieudanych z rzędu |
| Rosnąca przerwa między restartami | Kubernetes | 10 s, 20 s, 40 s… do 5 min; zerowanie po 10 min dobrej pracy |
| Rosnąca przerwa między restartami | Docker | od 100 ms, podwajana, do 1 min; zerowanie po 10 s dobrej pracy |
| Limit startów | systemd | domyślnie 5 startów w 10 s, potem start niedozwolony; przerwa przed restartem domyślnie 100 ms |
| Strażnik (watchdog): program sam melduje, że żyje | systemd `WatchdogSec` | brak meldunku w czasie → program zakończony i (przy `Restart=`) uruchomiony od nowa; meldować co połowę limitu |
| Sprawdzanie zdrowia kontenera | Docker HEALTHCHECK | co 30 s, 30 s na odpowiedź, 3 próby (z notatki 15; tylko oznacza, nie restartuje) |
| Granice odczuwania opóźnienia | Nielsen Norman Group | 0,1 s „od razu”; 1 s bez wybicia z rytmu; 10 s granica uwagi |

Limit czasu i bezpiecznik (circuit breaker) są w notatce [15](15-budowa-core-stabilnosc-gwarancja.md).

## 4. ✅ Schemat strażnika (S2), uzgodniony 2026-12-17

Trzy mechanizmy, dwa szybkie i jeden powolny:

1. **Limit czasu na polecenie** (jak limit czasu klienta HTTP). Brak odpowiedzi w czasie → aplikacja dostaje
   „nie udało się”. Niczego nie restartuje.
2. **Bezpiecznik.** Po kilku błędach z rzędu program główny przestaje pytać ten adapter i od razu odpowiada
   „niedostępne”; co jakiś czas sprawdza. Niczego nie restartuje.
3. **Bicie serca i restart.** Adapter melduje „żyję”. Koniec procesu (system zgłasza od razu) albo długa cisza →
   nadzorca uruchamia adapter od nowa, z rosnącą przerwą. Po kilku nieudanych startach rzadkie próby
   i komunikat w aplikacji; bez wyłączania na stałe, bo w domu nie ma administratora.

- Odpowiedź na „zamuli na 3 s i restart”: chwilowe spowolnienie kończy się najwyżej jednym nieudanym
  poleceniem. Restart jest dopiero po długiej ciszy, a pomyłka kosztuje jeden adapter, nie dom.
- Program główny: podnosi go Docker, gdy się skończy; zawieszony kończy strażnik w środku po długiej ciszy
  (ten sam wzorzec co `WatchdogSec`).
- **Wartości startowe** z Kubernetes (cisza 3 × 10 s; przerwy 10 s, 20 s, 40 s… do 5 min; zerowanie po
  10 min), w ustawieniach, poprawiane po pomiarze na hubie. Limit czasu polecenia osobno dla adaptera
  #do-sprawdzenia (jaki limit ma Zigbee2MQTT).
- **Czy za wcześnie:** zasada teraz, liczby i szczegóły przy pisaniu nadzorcy. **Czy zmiana zaboli:** nie;
  liczby są w ustawieniach, mechanizm w folderze `supervisor`, adapter zna tylko `contract`.
- Przed lekcją o nadzorcy sprawdzić gotowe biblioteki Node do limitu czasu i bezpiecznika #do-sprawdzenia.

## 5. Odpowiedzi na pytania usera

- **Czy wątek może zablokować inny wątek?** Wprost nie, pośrednio tak: wspólna pamięć programu, wspólna
  kolejka do plików i DNS (pula libuv), zalew wiadomości do programu głównego. Błąd w bibliotece natywnej
  kończy cały program ze wszystkimi wątkami. Procesy mają osobną pamięć z nadania systemu; mogą konkurować
  tylko o procesor i pamięć komputera.
- **Wymiana informacji między procesami:** wiadomości z danymi, jak żądanie i odpowiedź w REST, bez
  wspólnych zmiennych. To jest kontrakt „z samych danych” z K4.
- **Uprawnienia dla obcych aplikacji:** pamięć jest odgrodzona bez dodatkowych ustawień; uprawnienia dotyczą
  plików, sieci, uruchamiania programów i limitów zasobów. Tak robi Homey.
- **Co to kosztuje:** pracę przy nadzorcy (raz, w jednym folderze), własne połączenie każdego adaptera
  z Mosquitto, wymianę wyłącznie danych. Nie kosztuje: drugiego kontenera ani osobnych wdrożeń.

## 6. Otwarte, niepilne

- ⏳ Gdzie działa CI/CD (GitHub, własna maszyna, coś innego). Zasada „testy tylko dla zmienionego folderu”
  nie zależy od miejsca. Do ustalenia przed pierwszym automatycznym uruchomieniem testów.

## 7. Zasada pracy od 2026-12-17: „projekt, który chcę znać każdy kąt”

Słowa usera: „Zanim cokolwiek zaczniesz robić… to projekt, który chcę znać każdy kąt, więc robisz tak: opisujesz
wszystko krok po kroku. Np. tworzyć plik docker-compose, okej, i wpisujesz tam wszystkie dane i omawiamy go,
zanim przejdziesz dalej; muszę go zrozumieć: co, po co i dlaczego”.

- Jeden krok = jeden plik albo jedna decyzja.
- Przed krokiem: co powstaje i po co. Potem cała treść pliku i wyjaśnienie linia po linii.
- Następny krok dopiero, gdy poprzedni jest dla usera jasny.
- Kto tworzy plik: user sam albo ja po jego „wpisz to” (tryb nauczyciela z 13.09.2026 zostaje) **[DEDUKCJA]**.
- Proponowana kolejność kroków jest w Plance (karta „Budowa core”); w rozmowie zawsze tylko bieżący krok.
- **Krok 1 (2026-12-17):** przed nim user wrócił do wątpliwości z F2 („każdy projekt ma swoje pliki budowania,
  ignore… może lepiej to rozdzielić?”). Odpowiedź: te pliki są osobne w każdym folderze także w jednym
  repozytorium; różnicę robi wspólna umowa `protocol`. User został przy jednym repozytorium.
  ✅ Nazwa robocza folderu i repozytorium: **`smart15`**, miejsce `/home/tomcze15/smarthome/smart15`.

## 8. ⏳ Pytanie usera: system huba na Buildroot (otwarte, niepilne)

User 17.12: „czy Buildroot to trudne wyzwanie? bo myślałem, żeby na nim oprzeć system”.

- **[FAKT]** Buildroot to narzędzie, które na komputerze programisty buduje cały system Linux dla urządzenia:
  kompilator, jądro, program startowy i system plików. To nie dystrybucja.
- **[FAKT]** Nie daje menedżera pakietów na urządzeniu (rozdział 11.7 podręcznika); zmiana = nowy obraz.
  Wydania co 3 miesiące.
- **[FAKT]** Są gotowe konfiguracje dla zwykłych komputerów x86-64 (`pc_x86_64_efi_defconfig`), czyli dla
  klasy sprzętu docelowego huba (ASUS NUC 14 Essential), oraz dla Raspberry Pi 5 (prototyp); jest pakiet
  `docker-engine`.
- **[FAKT]** Home Assistant OS jest zbudowany na Buildroot: jeden obraz na płytkę, system plików tylko do
  odczytu, Docker, aktualizacje RAUC z dwoma slotami (A/B), osobna partycja na dane. Ich README radzi osobom
  bez doświadczenia z systemami wbudowanymi najpierw się doszkolić.
- **[OPINIA]** Pierwszy uruchamiający się obraz to nie jest trudne. System dla produktu (aktualizacje
  z powrotem do poprzedniej wersji, łatki bezpieczeństwa, sterowniki radia) to osobna specjalizacja i stała praca.
- **[OPINIA]** Kierunek jest dobry i zawodowy, ale nie teraz: nasz kod działa w Dockerze i nie zależy od
  systemu pod spodem. Decyzja należy do tematu 14 (aktualizacje i kopie). Warunek, żeby jej nie zamknąć:
  wszystko w kontenerach, cały stan w jednym katalogu danych.
- #do-sprawdzenia przy temacie 14: porównanie z Yocto i z gotowymi systemami pod kontenery; sterowniki
  konkretnego modelu NUC-a.

---

## Źródła

Wszystkie czytane 2026-12-17.

- Kubernetes: [Pod v1, pola sondy](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/) ·
  [Pod Lifecycle, przerwy między restartami](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- systemd: [systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html) ·
  [systemd-system.conf](https://www.freedesktop.org/software/systemd/man/latest/systemd-system.conf.html) ·
  [systemd.unit](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html) ·
  [sd_watchdog_enabled](https://www.freedesktop.org/software/systemd/man/latest/sd_watchdog_enabled.html)
- [Erlang/OTP: supervisor](https://www.erlang.org/doc/apps/stdlib/supervisor.html)
- [Docker: docker container run, zasady restartu](https://docs.docker.com/reference/cli/docker/container/run/)
- [Chromium: Multi-process Architecture](https://www.chromium.org/developers/design-documents/multi-process-architecture/)
- [VS Code: Extension Host](https://code.visualstudio.com/api/advanced-topics/extension-host)
- [Azure Architecture Center: Bulkhead pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead)
- [Nielsen Norman Group: Response Times, The 3 Important Limits](https://www.nngroup.com/articles/response-times-3-important-limits/)
- Buildroot: [podręcznik](https://buildroot.org/downloads/manual/manual.html) ·
  [lista konfiguracji płytek](https://github.com/buildroot/buildroot/tree/master/configs) ·
  [pakiet docker-engine](https://github.com/buildroot/buildroot/tree/master/package/docker-engine)
- Home Assistant OS: [README](https://github.com/home-assistant/operating-system) ·
  [dokumentacja dla programistów](https://developers.home-assistant.io/docs/operating-system/)

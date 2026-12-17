# Budowa core, runda 2: odpowiedzi usera i gwarancja stabilności

Spisane 2026-12-16. Źródło: odpowiedzi usera z 16.12.2026 na karty rundy 2 z notatki
[14](14-budowa-core-omowienie-brama-stabilnosc-furtka.md), dokumentacje czytane 16.12.2026 (lista na końcu)
oraz dwie próby uruchomione 16.12.2026 na laptopie (Node 24.6.0), poza folderem projektu.
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).

Wersja graficzna: <https://claude.ai/artifact/51mrgzjYE6zqC1F8kBrn3f>, sekcja „Stabilność”,
plik `/home/tomcze15/smarthome/reports/budowa-core.html`.

---

## 🎯 Wniosek

- ✅ #decyzja (2026-12-16) **K3, K4, K6, Z1, P1a i D1 zatwierdzone.** Koncepcja `core` jest zamknięta
  (K1–K6 komplet).
- **P1b odrzucone w części o komentarzach.** User: „jeżeli jest komentarz, to znaczy, że kod nie jest
  czytelny”. Wyjątek dla kontraktu adaptera wycofany (sekcja 2).
- User zatwierdził K4, ale do akapitu o zawieszeniu programu napisał: „user wciśnie zgaś światło, a tu od
  10 minut wywala API Shelly? tak nie może być!!!”. To **wymaganie**, nie uwaga redakcyjna (sekcja 3).
- Awaria urządzenia albo jego API nie opóźnia reszty domu (sprawdzone próbą). Zawieszony program to inny,
  rzadki przypadek; dochodzą **bezpiecznik, wątek-strażnik i kwarantanna**.
- **KOREKTA do notatki 14 i rysunku:** Docker nie podnosi programu, który „nie odpowiada”. Podnosi program,
  który się zakończył (sekcja 5).
- ✅ 2026-12-17: user odpowiedział (sekcja 8). P1c zatwierdzone; S1 i S2 „chcę omówić” z pytaniem o mocniejszą
  izolację. Po próbach rekomendacja zmieniona na osobne procesy: [17](17-budowa-core-runda-3-izolacja-procesy.md).

## 1. Odpowiedzi usera z 16.12.2026 (runda 2)

| Punkt | Odpowiedź | Zapis |
|---|---|---|
| K3 brama poleceń, szyna zdarzeń, bez BullMQ i Kafki | zatwierdzam | ✅ #decyzja (2026-12-16) |
| K4 jeden program, nadzorca, strażnik, kontrakt z samych danych | zatwierdzam, z uwagą o Shelly | ✅ #decyzja (2026-12-16); doprecyzowanie S1, S2 ⏳ |
| K6 adaptery jako foldery, kontrakt jak dla obcego | zatwierdzam | ✅ #decyzja (2026-12-16) |
| Z1 szyna na mechanizmie Node, RxJS w automatyzacjach | zatwierdzam | ✅ #decyzja (2026-12-16) |
| P1a trzy dopisane zasady | zatwierdzam | ✅ #decyzja (2026-12-16) |
| P1b trzy wyjątki od zwyczajów z SyncBite | nie zgadzam się (komentarze) | wyjątek dla komentarzy wycofany; P1c ⏳ |
| D1 kolejność: część 2 → mały model i jedna lampa | tak | ✅ #decyzja (2026-12-16); część 2 w [16](16-budowa-core-czesc-2-foldery-narzedzia.md) |

Uwagi usera poza kartami:

- Tabela „Pięć narzędzi, które łatwo pomylić”: „fajne przedstawienie i wyjaśnienie”. Ten sposób tłumaczenia
  (zestawienie obok siebie) działa.
- Przykład ze stałymi „dalej słabo”: chce, żeby człon `bridge` też stał w jednym miejscu (sekcja 2).
- Pierwsza lampa: ma lampę produkcji Tuya („chyba jakiś no name”); sprzętu ma najwięcej od Shelly i Sonoff.
  ⏳ Nie wiadomo, czy lampa jest na Zigbee, czy na Wi-Fi (karta L1 w [16](16-budowa-core-czesc-2-foldery-narzedzia.md)).
- Kojarzy „apkę dla Node, która startuje Node na start systemu”. To najpewniej PM2 **[DEDUKCJA]**; u nas tę
  rolę ma Docker (sekcja 6).

## 2. Zwyczaje po rundzie 2

- **Komentarze:** zostaje zasada z SyncBite. Opis kontraktu dla twórców z zewnątrz trafi do osobnego dokumentu
  i do przykładowego adaptera, nie do komentarzy. ⏳ P1c potwierdza moje odczytanie: wyjątek „nieoczywiste
  dlaczego” z SyncBite zostaje, typy w `.types.ts` zostają.
- **Jedno źródło prawdy, wersja po uwadze usera** (ilustracja, nie kod projektu; kompiluje się w TypeScripcie 6.0.3):

  ```ts
  const ZIGBEE_BASE = 'zigbee2mqtt';
  const ZIGBEE_BRIDGE = `${ZIGBEE_BASE}/bridge`;

  const ZIGBEE_TOPICS = {
    devices: `${ZIGBEE_BRIDGE}/devices`,
    state: `${ZIGBEE_BRIDGE}/state`,
  } as const;
  ```

  Obiekt nie może w definicji sięgać do własnych pól, dlatego człony bazowe są osobnymi stałymi.
  #pulapka Nazwa bazowa w Zigbee2MQTT to ustawienie `base_topic` (domyślnie `zigbee2mqtt`) **[DOK]**, więc
  w projekcie przyjdzie z ustawień, nie ze stałej.

## 3. Wymaganie stabilności i dwa różne przypadki

**Wymaganie (słowami usera):** awaria jednej integracji nie może sprawić, że domownik czeka na reakcję innego
urządzenia.

| Przypadek | Co to jest | Co widzi domownik | Kto pilnuje |
|---|---|---|---|
| Shelly nie odpowiada, zwraca błędy, zniknęło z sieci | awaria urządzenia albo sieci; program czeka na odpowiedź | urządzenia Shelly „niedostępne”, reszta bez opóźnienia | nadzorca: limit czasu, bezpiecznik |
| błąd w naszym kodzie adaptera zajmuje procesor bez końca | pomyłka programisty | aplikacja przez chwilę nie odpowiada, potem wraca; urządzenia zostają w swoim stanie | wątek-strażnik, kwarantanna |

- Czekanie na sieć nie blokuje Node: w tym czasie program wykonuje inne rzeczy. **[DOK]** Program staje
  dopiero przy kodzie, który liczy bez oddawania sterowania. **[DOK]**
- „Wynosimy adapter do osobnego procesu” to praca programisty i zwykła aktualizacja huba, nie coś, co dzieje
  się u klienta w trakcie awarii. User odczytał to inaczej; zdanie na stronie poprawione.

## 4. Próba 1: zepsuty adapter obok działającego (2026-12-16, laptop, Node 24.6.0)

Symulacja, nie kod projektu (skrypt jednorazowy w folderze roboczym sesji, nie zachowany). Jeden adapter odpowiada po 5 ms. Trzy zepsute:
nigdy nie odpowiada, zawsze odrzuca, rzuca wyjątek od razu. Każde wywołanie przez funkcję z limitem 2 s.
Trzy uruchomienia.

| Pomiar | Sam działający | Gdy trwa 3000 wywołań do zepsutych |
|---|---|---|
| wartość środkowa z 200 wywołań | 5,3 ms | 5,3 ms |
| najdłuższe z 200 | 5,6–6,6 ms | 11,5–18,7 ms |
| wywołania do zepsutych | nie dotyczy | 3000 odmów: 1000 po limicie, 1000 błąd urządzenia, 1000 błąd w kodzie |

**[DEDUKCJA]** Próba pokazuje mechanizm, nie zachowanie prawdziwego adaptera Shelly. Dowodem ma być test
odporności w projekcie (sekcja 7).

## 5. Próba 2 i KOREKTA: kto kończy zawieszony program

- Zasady restartu Dockera działają, gdy kontener **się zakończy** (`always`, `unless-stopped`,
  `on-failure`). **[DOK]**
- `HEALTHCHECK` wykrywa m.in. serwer zapętlony, oznacza kontener jako `unhealthy` i generuje zdarzenie.
  W opisie instrukcji nie ma ponownego uruchomienia. **[DOK]** #pulapka
- **KOREKTA:** w notatce 14 i na rysunku stało, że strażnik (Docker) podnosi program, który „nie odpowiada”.
  To było nieścisłe. Podpis rysunku poprawiony 16.12.
- **Wątek-strażnik:** osobny wątek (`worker_threads`) czyta licznik podbijany przez główną pętlę; przy ciszy
  dłuższej niż limit kończy proces przez `process.kill(process.pid, 'SIGKILL')`. W wątku `process.exit()`
  kończy tylko wątek, a `process.abort()` jest niedostępne. **[DOK]**
- **Wynik próby** (skrypt jednorazowy, nie zachowany; licznik w `SharedArrayBuffer` podbijany co 250 ms,
  strażnik sprawdza co 100 ms, limit 3 s): przy nieskończonej pętli proces zakończony
  po 3004 ms ciszy, kod wyjścia 137. Przy `await` na obietnicy, która nigdy się nie rozstrzyga, strażnik nie
  zareagował (program pracował dalej, zakończył się normalnie po 6 s).
- Docker dodaje przed restartem rosnącą przerwę: 100 ms, potem dwa razy dłużej, do 1 minuty; po 10 s
  poprawnej pracy przerwa wraca do 100 ms. **[DOK]**
- Czas przerwy u klienta = limit ciszy (nasz, propozycja: kilka sekund) + 100 ms + czas startu `core`.
  **[DO SPRAWDZENIA]** czas startu na NUC-u; spodziewane kilkanaście sekund **[DEDUKCJA]**.

## 6. Cztery bezpieczniki

1. **Limit czasu** na każde wywołanie adaptera (było w K4). Node ma `AbortSignal.timeout`. **[DOK]**
2. **Bezpiecznik** (circuit breaker, Fowler): po serii niepowodzeń kolejne wywołania dostają odmowę od razu,
   bez czekania na limit; adapter co jakiś czas próbuje znowu. **[DOK — skrót]** Odpowiada wprost na przykład
   usera: polecenie do Shelly, które nie odpowiada od 10 minut, wraca jako „niedostępne” natychmiast.
3. **Wątek-strażnik** (sekcja 5).
4. **Kwarantanna:** adapter, który zawiesi program kilka razy z rzędu, przy następnym starcie jest wyłączony;
   reszta działa, hub zgłasza to do serwisu. **[OPINIA]**, mój projekt. Pokrewne w Home Assistant: recovery
   mode (minimalny zestaw integracji) i safe mode (bez integracji spoza projektu). **[DOK]**
   **[DO SPRAWDZENIA]** jak rozpoznać winnego: w najprostszej wersji nadzorca zapisuje, do którego adaptera
   wszedł; nie obejmie to kodu adaptera wywołanego poza nadzorcą (własne liczniki czasu, gniazda).

Reguła osobnego procesu **[OPINIA]**: obcy kod i programy z własnym radiem zawsze osobno; nasze lekkie
adaptery w programie; wynosimy adapter, gdy trafi do kwarantanny albo test odporności pokaże, że opóźnia innych.

PM2: menedżer procesów, generuje skrypt startowy i przywraca listę programów po restarcie maszyny. **[DOK]**
Docker zaleca własne zasady restartu i ostrzega przed łączeniem ich z menedżerem procesów na hoście. **[DOK]**
PM2 nie dokładamy.

## 7. Test odporności

1. **Zepsuty sąsiad:** celowo zepsuty adapter (nie odpowiada, błędy, zalew wiadomości) obok zdrowego; polecenie
   do zdrowego urządzenia wraca tak samo szybko jak bez zepsutego. Uruchamiany przy każdej zmianie kodu.
2. **Zawieszenie:** adapter z nieskończoną pętlą; strażnik kończy program w limicie, po kilku powtórkach
   kwarantanna.
3. Reguła `n/no-sync` (eslint-plugin-n) w folderach adapterów: zgłasza metody z końcówką `Sync`. **[DOK]**
   W próbie złapała `readFileSync`; z parserem TypeScriptu wymaga włączonej informacji o typach (wyszło w próbie).
4. Limit pamięci kontenera (zalecenie docker-node). **[DOK]** Że wyciek skończy się restartem, a nie zajęciem
   huba: **[DEDUKCJA]**, **[DO SPRAWDZENIA]** w lekcji.

Czego nadal nie ma: zero sekund przerwy przy błędzie w naszym kodzie (dałby to tylko osobny proces na adapter,
a błąd w samym środku i tak zatrzyma całość); awaria huba i brak prądu to osobny temat.

## 8. Decyzje: odpowiedzi usera z 2026-12-17 (runda 3, część o stabilności i zwyczajach)

S1: chcę omówić. S2: chcę omówić. ✅ #decyzja (2026-12-17) P1c: zatwierdzam. Ciąg dalszy S1 i S2 w
[17](17-budowa-core-runda-3-izolacja-procesy.md). Brzmienia kart, na które user odpowiadał:

- **S1.** Awaria jednego adaptera nie może opóźnić polecenia do innego urządzenia; pilnuje tego test
  odporności przy każdej zmianie kodu.
- **S2.** Zawieszony program kończy wątek-strażnik, Docker go podnosi; adapter, który zawiesza program kilka
  razy z rzędu, trafia do kwarantanny.
- **P1c.** Komentarzy nie piszemy, także przy kontrakcie; zostaje wyjątek z SyncBite (nieoczywiste „dlaczego”);
  opis kontraktu w osobnym dokumencie i przykładowym adapterze; typy w `.types.ts`.

---

## Źródła

Wszystkie czytane 2026-12-16.

- Docker: [Start containers automatically](https://docs.docker.com/engine/containers/start-containers-automatically/) ·
  [Dockerfile reference, HEALTHCHECK](https://docs.docker.com/reference/dockerfile/#healthcheck) ·
  [docker container run](https://docs.docker.com/reference/cli/docker/container/run/)
- Node.js: [Overview of Blocking vs Non-Blocking](https://nodejs.org/en/learn/asynchronous-work/overview-of-blocking-vs-non-blocking) ·
  [Don't Block the Event Loop](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop) ·
  [Worker threads](https://nodejs.org/api/worker_threads.html) ·
  [AbortSignal.timeout](https://nodejs.org/api/globals.html#static-method-abortsignaltimeoutdelay)
- [Martin Fowler: Circuit Breaker](https://martinfowler.com/bliki/CircuitBreaker.html)
- [Home Assistant: General troubleshooting](https://www.home-assistant.io/docs/troubleshooting_general/)
- [PM2: Startup Script](https://pm2.keymetrics.io/docs/usage/startup/)
- [Zigbee2MQTT: MQTT configuration](https://www.zigbee2mqtt.io/guide/configuration/mqtt.html)
- [eslint-plugin-n: no-sync](https://github.com/eslint-community/eslint-plugin-n/blob/master/docs/rules/no-sync.md)
- [Node.js Docker: Best Practices](https://github.com/nodejs/docker-node/blob/main/docs/BestPractices.md)

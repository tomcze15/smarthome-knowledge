# Budowa core, omówienie: brama i zdarzenia, stabilność, furtka dla twórców

Spisane 2026-12-16. Źródło: odpowiedzi usera z 16.12.2026 na karty K1–K6 i P1–P2 z notatki
[13](13-budowa-core-koncepcja.md) oraz dokumentacje czytane 16.12.2026 (lista na końcu).
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).

Wersja graficzna (cztery nowe rysunki, karty rundy 2): <https://claude.ai/artifact/51mrgzjYE6zqC1F8kBrn3f>,
sekcja „Omówienie”, plik `/home/tomcze15/smarthome/reports/budowa-core.html`.

---

## 🎯 Wniosek

- ✅ #decyzja (2026-12-16) K1, K2 i K5 zatwierdzone. Układ z K2 to **architektura heksagonalna
  (porty i adaptery)**, user sam ją tak nazwał.
- **KOREKTA:** folder `/home/tomcze15/smarthome/core` to piaskownica z nauki, nie projekt. Kod projektu
  powstanie od zera (sekcja 1).
- K3, K4 i K6 przeformułowane po pytaniach usera. ✅ 2026-12-16: user odpowiedział na rundę 2 (sekcja 9):
  K3, K4, K6, Z1, P1a, D1 zatwierdzone, P1b odrzucone w części o komentarzach. Ciąg dalszy:
  [15](15-budowa-core-stabilnosc-gwarancja.md) (stabilność) i [16](16-budowa-core-czesc-2-foldery-narzedzia.md) (część 2).
- **KOREKTA 2026-12-17:** ocena „osobny proces na adapter to koszt bez zysku” (sekcja 4) wycofana po pomiarze
  i ośmiu próbach; proponowane nowe brzmienie K4 z osobnymi procesami jest w [17](17-budowa-core-runda-3-izolacja-procesy.md).
- Trzy nowe rzeczy w koncepcji: **szyna zdarzeń** w środku, **nadzorca adapterów**, **kontrakt adaptera
  z samych danych** (żeby adapter dało się wynieść do osobnego procesu i żeby kiedyś mógł go napisać ktoś obcy).

## 1. KOREKTA: `core` na dysku to piaskownica

User, 16.12.2026: „to co sprawdziłeś to jakaś piaskownica, coś testowałem i tyle, to nie jest nawet nic
związanego stricte z projektem, tylko jakby nauka” oraz „my dopiero zaczniemy właśnie teraz to robić dla
projektu razem”.

- Sekcja 3 notatki 13 („Stan kodu”) nie opisuje projektu. Tabela „89 linii → cztery moduły” i trzy uwagi
  do tamtego kodu są wycofane.
- Z uwag zostaje lista kontrolna dla nowego kodu (do części 2): Node z bieżącym wsparciem (22, 24 albo 26),
  lokalny Mosquitto z hasłem i bez portu otwartego na sieć domową, adresy i hasła z ustawień.
- Z piaskownicy zostaje wiedza: droga Zigbee2MQTT → MQTT → własny program → REST to pierwsza droga projektu.

## 2. Nazwy ze wzorca

| Słowo ze wzorca | U nas | Odpowiednik z REST |
|---|---|---|
| aplikacja (środek) | model domu, brama poleceń, szyna zdarzeń | serwisy i typy domenowe |
| port | kontrakt, w TypeScripcie zwykły `interface` | typ funkcji wołanej przez route handler |
| adapter po stronie wejść | wejście domowe, wejście z chmury | route handler |
| adapter po stronie sprzętu | adaptery urządzeń, zapis na dysku | klient obcego API, warstwa bazy |

## 3. K3: polecenie, zdarzenie i kolejka to trzy różne rzeczy

Pytanie usera: czy brama to „jakaś kafka, bullmq”, czy do tego jest MQTT, i czy warto użyć RxJS do zdarzeń
(„otwarcie rolety, cyk, leci event, kto zainteresowany, to odbiera”).

- **Polecenie:** jeden adresat, odpowiedź od razu (przyjęte albo odrzucone). Droga: wejście → brama →
  adapter → urządzenie. Zwykłe wywołanie funkcji.
- **Zdarzenie:** ogłoszenie faktu, wielu słuchaczy, nikt nie odpowiada. Droga: urządzenie → adapter →
  model → szyna zdarzeń → wejścia, zapis, automatyzacje. Intuicja usera opisuje tę połowę. **[DEDUKCJA]**
- Automatyzacja, która chce coś zrobić, wysyła polecenie przez bramę, jak każdy inny.

| Narzędzie | Do czego | Gdzie u nas |
|---|---|---|
| wywołanie funkcji | jeden pyta, jeden odpowiada | brama poleceń |
| szyna zdarzeń w programie (EventEmitter z Node, RxJS) | jeden ogłasza, wielu słucha | zmiany stanu wewnątrz `core` |
| MQTT (Mosquitto) | to samo między osobnymi programami | radio, urządzenia, chmura (K5) |
| kolejka zadań (BullMQ) | długa praca, która ma przetrwać restart; wymaga Redis albo PostgreSQL **[DOK]** | w hubie nie |
| strumień zdarzeń (Kafka) | system rozproszony na grupie serwerów **[DOK]** | w hubie nie |

- Fowler: przy powiadamianiu zdarzeniem nadawca nie czeka na odpowiedź; pułapką jest zdarzenie, które
  naprawdę jest poleceniem; logika płynąca przez same zdarzenia przestaje być widoczna w kodzie.
  **[DOK — skrót]** #pulapka
- ioBroker rozróżnia to znacznikiem `ack`: `false` to prośba, `true` to fakt; pomylenie daje pętlę.
  **[DOK — skrót]**
- Spóźnione polecenie (lampa po 30 s, zamek po minucie) jest gorsze niż odmowa od razu, dlatego nie kolejka.
  **[OPINIA]** Z kolejki przydadzą się dwie małe rzeczy w pamięci programu: polecenia do jednego urządzenia
  po kolei i ponowienie dla urządzenia, które śpi. Dojdą jako wzorzec przy konkretnym problemie (K1).
- **RxJS:** biblioteka do składania zdarzeń w czasie **[DOK — skrót]**. Pasuje do automatyzacji („brak ruchu
  przez 5 minut”). Na start szyna na wbudowanym mechanizmie Node z typami, RxJS dopiero w module
  automatyzacji. **[OPINIA]**
- Dwie pułapki szyny w Node: słuchacze są wołani synchronicznie, po kolei; zdarzenie `error` bez słuchacza
  zamyka proces. **[DOK]** #pulapka Szyna potrzebuje własnego bezpiecznika.

**K3, nowe brzmienie:** polecenia idą przez jedną bramę (zwykłe wywołanie, odpowiedź od razu); zmiany stanu
rozchodzą się jako zdarzenia po szynie wewnątrz programu; kolejek z zewnątrz w hubie nie używamy.

## 4. K4: jeden program, ale z bezpiecznikami

Pytanie usera: czy nie mikroserwisy, żeby np. błędy integracji Shelly nie zablokowały reszty; aplikacja
„musi być stabilna najbardziej jak to możliwe”.

Trzy poziomy ochrony:

1. **Nadzorca adaptera** (w tym samym programie): łapie błąd, pilnuje limitu czasu, podnosi sam adapter,
   oznacza jego urządzenia jako niedostępne.
2. **Strażnik programu:** Docker podnosi cały `core`; stan jest na dysku; Zigbee2MQTT i Mosquitto działają
   dalej, bo są osobnymi programami. **KOREKTA 2026-12-16:** Docker podnosi program, który się zakończył;
   zawieszony program musi najpierw zakończyć wątek-strażnik ([15](15-budowa-core-stabilnosc-gwarancja.md), sekcja 5).
3. **Adapter w osobnym procesie:** później, gdy któryś będzie ciężki, kłopotliwy albo obcy.

| Co się psuje | Nadzorca w tym samym programie | Osobny proces |
|---|---|---|
| błąd w kodzie adaptera | chroni | chroni |
| urządzenie albo obce API nie odpowiada | chroni (limit czasu) | tak samo |
| pętla zajmująca procesor | **nie chroni**, Node wykonuje kod jednym wątkiem **[DOK]** | chroni |
| wyciek pamięci | **nie chroni** | chroni, kosztem pamięci na proces |
| błąd, którego nikt nie złapał | proces trzeba zamknąć i uruchomić od nowa; Node: dalsza praca nie jest bezpieczna, podnosić ma zewnętrzny monitor **[DOK]** | pada tylko ten proces |

Co zrobili inni **[DOK]**:

- **ioBroker:** każdy adapter w osobnym procesie, kontroler podnosi po awarii. Później opcja `compact`:
  adapter w jednym procesie z innymi, bo na małych komputerach wyraźnie oszczędza pamięć.
- **Homebridge** (Node): wtyczki w jednym programie. Później „child bridges”: wtyczka w osobnym procesie,
  podnoszona automatycznie; zwykle 20–30 MB pamięci na proces; bez zmian w kodzie wtyczek.
- **Home Assistant:** integracje w jednym programie; blokujące wywołanie zatrzymuje całość, więc HA takie
  wywołania wykrywa i zgłasza. Serwer Matter i serwer Z-Wave to osobne procesy, integracja łączy się przez
  WebSocket.
- **VS Code:** rozszerzenia uruchamia osobny „extension host”, żeby złe rozszerzenie nie spowalniało edytora.

Wniosek: ioBroker zaczął od „osobno” i dołożył „razem”, Homebridge odwrotnie; oba skończyły z przełącznikiem.
Warunek: adapter rozmawia z resztą wąskim przejściem. **[DEDUKCJA]** Rozwiązanie ioBrokera jest dobre przy
setkach adapterów od różnych autorów; przy trzech albo czterech własnych to koszt bez zysku. **[OPINIA]**
Bierzemy od nich nadzorcę i obowiązek sprzątania przy zatrzymaniu (brak sprzątania to według ich dokumentacji
najczęstszy błąd w adapterach **[DOK]**).

#pulapka Jeden program nie chroni przed pętlą zajmującą procesor i wyciekiem pamięci w adapterze: `core`
stoi do restartu przez strażnika. Urządzenia i radio działają dalej, aplikacja przez chwilę nie odpowiada.
Gdy adapter to pokaże, wynosimy go. **Doprecyzowane 2026-12-16** po uwadze usera („tak nie może być”):
dotyczy tylko błędu w naszym kodzie, nie awarii urządzenia; szczegóły, próby i dodatkowe zabezpieczenia
w [15](15-budowa-core-stabilnosc-gwarancja.md).

**K4, nowe brzmienie:** jeden program na start; każdy adapter pod nadzorcą; całość pod strażnikiem; kontrakt
adaptera z samych danych, więc adapter da się wynieść do osobnego procesu bez zmian w środku.

## 5. K6: furtka dla twórców

User, 16.12.2026: chce, żeby twórcy z zewnątrz mogli kiedyś pisać wtyczki i aplikacje do systemu („coś typu
jak systemy mają apki w ramach ich sklepów”), a gdy zgłoszą się firmy, żeby dało się to łatwo dopisać.

Dwie furtki:

- **Północna:** publiczne API huba (REST i WebSocket), to samo, z którego korzysta nasza aplikacja; każdy
  ma swój klucz i zakres.
- **Południowa:** kontrakt adaptera, ten sam dla naszych adapterów i dla obcych. Obcy kod zawsze w osobnym
  procesie, bo w naszym miałby dostęp do wszystkiego, także do zamków i alarmu klienta. **[OPINIA]**

Jak wpuszczają obcy kod inni **[DOK]**: Homey sprawdza każdą aplikację przed publikacją (do 2 tygodni),
uprawnienia w manifeście, uprawnienie do pełnej kontroli sprawdzane ostrzej. SmartThings: sterowniki Edge
tłumaczące protokół na model funkcji, lokalnie na hubie, z certyfikacją urządzenia. ioBroker: spisy beta
i stable, przegląd kodu. Homebridge: przegląd i znaczek „verified”. Home Assistant: kod protokołu w osobnej
bibliotece, integracja to klej; szkody z cudzych integracji poza zakresem ich zgłoszeń bezpieczeństwa.
Zigbee2MQTT: zewnętrzne konwertery JS domyślnie wyłączone w nowych instalacjach od 2.11.0. openHAB: moduł
ma opis z nazwą i wersją i wystawia tylko to, co jawnie wyeksportuje.

| Od pierwszego dnia (tanie) | Nie teraz |
|---|---|
| kontrakt adaptera w jednym pliku, z numerem wersji | sklep, instalowanie dodatków na działającym hubie |
| w obie strony same dane (da się zapisać jako JSON) | przegląd, podpisy, uprawnienia obcych wtyczek |
| adapter importuje tylko kontrakt; pilnuje narzędzie | portal i dokumentacja dla twórców |
| nasze adaptery używają tego samego kontraktu | zgodność wsteczna kontraktu |
| każdy adapter ma opis: nazwa, wersja, ustawienia | uruchamianie adaptera w osobnym procesie |
| kod protokołu osobno od kleju | |
| publiczne API = API naszej aplikacji | |

**K6, nowe brzmienie:** adaptery piszemy sami jako foldery; kontrakt projektujemy od pierwszego dnia tak,
jakby miał go pisać ktoś obcy (jeden plik, numer wersji, same dane); obcy kod nigdy nie działa w naszym
programie; sklepu i instalowania dodatków teraz nie budujemy.

## 6. Praktyki, które się powtarzają **[OPINIA co do wyboru]**

1. Urządzenie opisane funkcjami, nie marką ani protokołem (Homey, SmartThings, openHAB) → model danych.
2. Prośba i fakt to dwie różne rzeczy (ioBroker, Fowler) → K3.
3. Ciężkie programy radiowe osobno (Home Assistant) → Zigbee2MQTT, później serwer Matter.
4. Kod protokołu osobno od kleju (Home Assistant) → adapter = klej + biblioteka.
5. Sterownik da się uruchomić razem albo osobno (Homebridge, ioBroker) → K4.
6. Obcy kod ma opis, przegląd i izolację (Homey, ioBroker, Homebridge) → K6.
7. Adapter sprząta po sobie, nadzorca go podnosi (ioBroker) → start i stop w kontrakcie.
8. Testy bez sprzętu (porty i adaptery) → testy środka, emulator z [05](05-emulator-urzadzen.md).

## 7. P1: zwyczaje

User pamięta z poprzedniej pracy: nazwa bazowa w jednym miejscu, reszta z niej wyliczana; zero duplikowania;
przed napisaniem metody sprawdzenie, czy już istnieje; testy jednostkowe wszystkiego.

- Dopisane zasady: jedno źródło prawdy dla nazw (tematy MQTT, nazwy zdarzeń, kody błędów); najpierw szukaj,
  potem pisz; testy jednostkowe dla całego środka.
- Wyjątek 1: typy w `*.types.ts`, nie `*.types.d.ts`. `skipLibCheck` wyłącza sprawdzanie plików deklaracji
  **[DOK]**; błąd we własnych typach przeszedłby wtedy niezauważony **[DEDUKCJA]**.
- ~~Wyjątek 2: komentarze tylko przy kontrakcie adaptera i publicznym API (instrukcja dla twórcy z furtki).~~
  **Wycofany 2026-12-16:** user się nie zgodził („jeżeli jest komentarz, to znaczy, że kod nie jest czytelny”).
- Wyjątek 3: importy od korzenia poza Next.js. **[DO SPRAWDZENIA]** w części 2.

## 8. Co dalej **[OPINIA]**

Koncepcję znamy na poziomie mapy. Brakuje trzech kształtów: urządzenie, polecenie, zdarzenie; od nich zależy
kontrakt adaptera.

1. Zamknięcie koncepcji (runda 2).
2. Część 2: foldery i narzędzia.
3. Mały model dla jednej lampy: urządzenie, polecenie, zdarzenie, kontrakt adaptera.
4. Repozytorium, pierwsza lekcja CI, lampa od końca do końca (kod pisze user).
5. Model rośnie z kolejnymi urządzeniami (pełny temat 04).

Druga droga: najpierw pełny model danych. Pełny obraz przed kodem, ale tygodnie bez działającego programu.

## 9. Decyzje: odpowiedzi usera z 2026-12-16 (runda 2)

- ✅ #decyzja (2026-12-16) K3, K4, K6 w nowym brzmieniu (sekcje 3–5): zatwierdzone.
- ✅ #decyzja (2026-12-16) Z1. Szyna zdarzeń na wbudowanym mechanizmie Node; RxJS dopiero w module automatyzacji.
- ✅ #decyzja (2026-12-16) P1a. Trzy dopisane zasady.
- P1b. Trzy wyjątki od zwyczajów z SyncBite: **nie zgadzam się** (komentarze). Dalej w [15](15-budowa-core-stabilnosc-gwarancja.md), karta P1c.
- ✅ #decyzja (2026-12-16) D1. Kolejność z sekcji 8: część 2, potem mały model i jedna lampa.

## 10. Czego nie sprawdziłem #do-sprawdzenia

- Opinii użytkowników o procesach w ioBrokerze (fora); opieram się na zmianach w samych projektach.
- Jak dzielą procesy openHAB i Homey (nadal).
- Shelly i Sonoff przez Mosquitto czy bezpośrednio. Doprecyzowanie: to wybór lokalnego języka urządzenia
  Wi-Fi w naszym adapterze, a nie wybór klienta między Wi-Fi a Zigbee ani chmura producenta.

---

## Źródła

Wszystkie czytane 2026-12-16.

- [Homebridge: Child Bridges](https://github.com/homebridge/homebridge/wiki/Child-Bridges) ·
  [Verified Plugins](https://github.com/homebridge/homebridge/wiki/Verified-Plugins)
- ioBroker: [Controller and adapter](https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/basics/adapter.md) ·
  [js-controller](https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/controller.md) ·
  [io-package.json](https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/iopackage.md) ·
  [Best practices](https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/bestpractices.md) ·
  [repositories](https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/basics/repositories.md)
- Home Assistant: [Matter](https://www.home-assistant.io/integrations/matter/) ·
  [Z-Wave](https://www.home-assistant.io/integrations/zwave_js/) ·
  [Blocking operations](https://developers.home-assistant.io/docs/asyncio_blocking_operations/) ·
  [Development checklist](https://developers.home-assistant.io/docs/creating_component_code_review/) ·
  [Security](https://www.home-assistant.io/security/)
- [VS Code: Extension Host](https://code.visualstudio.com/api/advanced-topics/extension-host)
- Node.js: [uncaughtException](https://nodejs.org/api/process.html#event-uncaughtexception) ·
  [Don't Block the Event Loop](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop) ·
  [Events](https://nodejs.org/api/events.html) · [Worker threads](https://nodejs.org/api/worker_threads.html)
- [Martin Fowler: What do you mean by “Event-Driven”?](https://martinfowler.com/articles/201701-event-driven.html)
- EIP: [Command Message](https://www.enterpriseintegrationpatterns.com/patterns/messaging/CommandMessage.html) ·
  [Event Message](https://www.enterpriseintegrationpatterns.com/patterns/messaging/EventMessage.html)
- [BullMQ](https://docs.bullmq.io/) · [Apache Kafka: Introduction](https://kafka.apache.org/intro) ·
  [RxJS: Introduction](https://rxjs.dev/guide/overview)
- Homey: [App Store guidelines](https://apps.developer.homey.app/app-store/guidelines) ·
  [Permissions](https://apps.developer.homey.app/the-basics/app/permissions)
- [SmartThings: Hub Connected Devices](https://developer.smartthings.com/docs/devices/hub-connected/get-started)
- Zigbee2MQTT: [External converters](https://www.zigbee2mqtt.io/advanced/more/external_converters.html) ·
  [MQTT Topics and Messages](https://www.zigbee2mqtt.io/guide/usage/mqtt_topics_and_messages.html)
- [openHAB: OSGi](https://www.openhab.org/docs/developer/osgi/osgi.html)
- [TypeScript: skipLibCheck](https://www.typescriptlang.org/tsconfig/#skipLibCheck)

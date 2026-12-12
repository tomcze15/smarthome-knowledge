# Research: model danych urządzeń — propozycja i otwarte pytania

Spisane 2026-10-27. Źródło: research internetowy (Claude); notatki źródłowe w `research_notes/Model danych urządzeń smart home/`.
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).
To jest część 5 z 5 (rozdziały 4–5) jednego raportu. Rozdziały odwołują się do siebie numerami (np. „rozdział 2.4”).

---

## 4. Propozycja podejścia dla naszego produktu

Cały rozdział to **[DEDUKCJA]**: wniosek z rozdziałów 1–3, a nie fakt ze źródła. Prototyp powinien od razu dobrze ustalić to, czego później nie da się tanio zmienić: identyfikatory, rozdział stanu, poleceń i zdarzeń, jednostki w danych, wersję kontraktu i miejsce sprawdzania uprawnień. Resztę można dokładać później.

### 4.1 Kształt modelu

```text
Dom ─┬─ Piętro (opcjonalnie) ── Pokój
     ├─ Strefa = nazwany zbiór pokoi (pokój może być w wielu strefach)
     ├─ Etykieta = dowolny zbiór urządzeń / części / automatyzacji
     ├─ Osoba ── Rola + ograniczenia + preferencje (jednostki, język…)
     └─ Źródło (instancja adaptera: Zigbee2MQTT, Matter, Shelly, TTLock, …)
           └─ Urządzenie (fizyczny produkt; ID z huba; pokój)
                 ├─ Łączność (status, przyczyna, ostatnio widziane)
                 ├─ Identyfikatory sprzętowe (IEEE, MAC, Matter UniqueID, serial, ID w chmurze producenta)
                 └─ Część 1..n (klucz stały w urządzeniu; nazwa; pokój może nadpisać)
                       └─ Funkcja (typ ze słownika + wersja + obsługiwane cechy)
                             ├─ Właściwości (stan)  – rola, dostęp, jednostka kanoniczna, rodzaj wartości
                             ├─ Polecenia           – z ID polecenia i wynikiem
                             └─ Zdarzenia           – typ z zamkniętej listy, numer kolejny, czas
Grupa = wirtualne urządzenie: członkowie (części/funkcje) + reguła agregacji + reguła dostępności
```

Szkic komunikatu „opis + stan” dla podwójnego gniazdka z pomiarem mocy. To ilustracja, a nie gotowy format:

```jsonc
{
  "contract": "1.0",
  "device": {
    "id": "dev_7f3c…",                 // nadane przez hub, nigdy się nie zmienia
    "name": "Listwa przy biurku",
    "roomId": "room_salon",
    "source": { "adapter": "zigbee2mqtt", "hardwareIds": { "ieee": "0x00124b…" } },
    "connectivity": { "status": "online", "reason": null, "lastSeen": "2026-10-27T10:15:02Z" },
    "parts": [
      { "key": "outlet-1", "name": "Lampka", "roomId": "room_sypialnia", "category": "outlet",
        "functions": [
          { "type": "onOff", "version": 1,
            "state": { "on": { "value": true, "sampledAt": "…", "confirmed": true } } },
          { "type": "electricalPower", "version": 1,
            "state": { "power": { "value": 12.5, "unit": "W", "kind": "measurement" } } } ] },
      { "key": "outlet-2", "...": "..." }
    ]
  }
}
```

### 4.2 Decyzje i ich uzasadnienie

**1. Tożsamość w trzech warstwach.**

- Hub nadaje `deviceId` przy dodaniu urządzenia.
- Adapter nadaje stały `key` części (np. `outlet-1`, `button-left`).
- Funkcję adresuje para (część, typ funkcji) plus klucz instancji, gdy ta sama wielkość występuje dwa razy (np. `inside` i `probe`).
- Identyfikatory sprzętowe są tylko atrybutami połączenia ze źródłem. Służą do ponownego wykrycia i deduplikacji, nigdy jako odwołanie.
- Automatyzacje, uprawnienia, pokoje, historia i chmura używają wyłącznie ID huba. Nazwy nie wchodzą do żadnego ID.
- Od pierwszej wersji potrzebna jest operacja „wymień sprzęt”: nowy sprzęt trafia do starego rekordu, części są dopasowywane po kluczu, a natywne grupy Zigbee są odtwarzane.

*Dlaczego:* HA zakazuje ID z nazw i adresów, a zmiana `unique_id` gubi ustawienia ([Entity registry](https://contributors.home-assistant.io/core/entities/registry/)). Matter UniqueID zmienia się po resecie fabrycznym ([Google dedup](https://developers.home.google.com/matter/device-deduplication)). SmartThings przy ponownym dodaniu tworzył nowe rekordy. Hubitat Swap i aliasy ioBroker pokazują, że warstwa pośrednia działa ([Hubitat — snippet](https://docs2.hubitat.com/user-interface/settings/swap-apps-device); [aliases.md](https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/aliases.md)).

**2. Urządzenie → część → funkcja.**

- Każde urządzenie ma co najmniej jedną część. Proste urządzenie ma jedną część `main`, którą aplikacja może nie pokazywać.
- Multisensor to jedna część z kilkoma funkcjami. Endpointy Matter składa w to adapter.
- Trzy relacje są osobne: „część” (w urządzeniu), „łączy się przez” (źródło lub mostek) i „to samo co” (opcjonalne powiązanie rekordów z różnych źródeł).

*Dlaczego:* HA potrzebował do 2026, żeby rozdzielić te relacje ([#1414](https://github.com/home-assistant/architecture/discussions/1414)). Google zmienia reprezentację z płaskiej na części ([Multipart](https://developers.home.google.com/apis/android/device/multipart)). Sufiksy w nazwach są niespójne ([privatehomelab](https://privatehomelab.com/zigbee2mqtt-multi-endpoint-devices-entity-naming-explained/)). Matter rozbija multisensor ([Core §9.2](https://leconiot.com/matter/1.2/index.html)).

**3. Zamknięty, wersjonowany słownik funkcji, typy generyczne i rozszerzenia producenta.**

- Własne nazwy funkcji, ale semantyka mapowana możliwie 1:1 na klastry Matter. Matter będzie źródłem i ma najbogatszy publiczny słownik.
- Typ funkcji definiuje właściwości z jednostką kanoniczną i zakresem, polecenia, zdarzenia oraz numer wersji.
- Na funkcje nieznane jest funkcja „generyczna” z właściwościami typu binary, numeric, enum lub text, z metadanymi: jednostka, min, max, krok, lista wartości, dostęp i rola.
- Funkcje producenta trafiają do przestrzeni nazw `vendor.<producent>.<nazwa>`. Zawsze są opisane także typami generycznymi, żeby aplikacja umiała je narysować.
- Urządzenie deklaruje w czasie działania, które cechy funkcji naprawdę obsługuje.

*Dlaczego:* zamknięty słownik daje automatyczne UI i automatyzacje (Homey, HA). Brak obowiązkowej semantyki wymusza późniejsze heurystyki (Jeedom, ioBroker). Rozszerzenia bez rezerwy generycznej znikają z UI (HomeKit, SmartThings) — rozdział 2.5. Z2M generuje listę funkcji per urządzenie ([types.ts](https://raw.githubusercontent.com/Koenkk/zigbee-herdsman-converters/master/src/lib/types.ts)), a Matter ma FeatureMap ([Core §7.13](https://leconiot.com/matter/1.2/index.html)).

**4. Rola, dostęp i rodzaj wartości dla każdej właściwości.**

- Rola: `control`, `measurement`, `config` albo `diagnostic`.
- Dostęp: „odczyt na żądanie”, „raportowane samo” albo „zapis”.
- Dla liczb rodzaj wartości: `measurement`, `total` albo `total_increasing`.
- Ustawienia i diagnostyka są domyślnie pomijane w akcjach na pokój i w głosie.

*Dlaczego:* `entity_category` w HA ([snippet](https://developers.home-assistant.io/blog/2021/10/26/config-entity)), `access` i `category` w Z2M ([Exposes](https://www.zigbee2mqtt.io/guide/usage/exposes.html)), flagi Alexy ([State reporting](https://developer.amazon.com/en-US/docs/alexa/smarthome/state-reporting-for-a-smart-home-skill.html)), `state_class` w HA ([Sensor](https://contributors.home-assistant.io/core/entities/sensor/)).

**5. Stan, polecenia i zdarzenia to trzy osobne strumienie.**

- **Stan:** wartość, czas próbki (`sampledAt`), czas ostatniego raportu i informacja, czy wartość jest potwierdzona, czy zakładana. `null` to nie 0 i nie „niedostępne”. Tam, gdzie urządzenie ma bezwładność (żaluzja, termostat), są osobne właściwości „cel” i „bieżąca”.
- **Polecenie:** osobny komunikat z `commandId`, celem i parametrami, na który przychodzi wynik: przyjęte, wykonane, błąd albo przekroczony czas. Aplikacja pokazuje „w toku”, dopóki stan nie potwierdzi zmiany.
- **Zdarzenie:** typ z zamkniętej listy per funkcja. Dla przycisków proponuję listę wzorowaną na klastrze Switch z Matter (naciśnięcie, długie naciśnięcie, puszczenie, wielokrotne naciśnięcie z liczbą). Zdarzenie ma numer kolejny nadany przez hub i czas. Nigdy nie jest generowane przy odtwarzaniu stanu po restarcie. Aplikacja może pokazywać „ostatnie zdarzenie i kiedy”. Warunki trwające, np. ruch, to właściwość, nie zdarzenie.

*Dlaczego:* rozdział 2.7. Wycofanie action sensors w Z2M, obejścia w Hubitat i SmartThings, model Matter, decyzja zwave-js o niezapisywaniu wartości bezstanowych, `timeOfSample` w Alexie i `ack` w ioBroker.

**6. Jednostki kanoniczne w danych, przeliczanie w aplikacji per osoba.**

- Każdy typ właściwości ma stałą jednostkę w słowniku (°C, W, kWh, %, lx…).
- Adapter przelicza ze źródła: °C × 100 z Matter, logarytmiczny lux z ZCL, `scale` z Tuya.
- Historia, statystyki i progi automatyzacji są zapisywane w jednostkach kanonicznych.
- Aplikacja przelicza do wyświetlenia według profilu osoby (system jednostek i nadpisania). Precyzja wyświetlania to metadana.
- Jednostka wyświetlana na samym urządzeniu (Matter Unit Localization) to ustawienie urządzenia, a nie preferencja osoby.

*Dlaczego:* błędy podwójnej konwersji przy jednostce przy każdej wartości (SmartThings, Homey) oraz uszkodzona historia w openHAB — rozdział 2.4. Google trzyma °C w kontrakcie ([TemperatureSetting](https://developers.home.google.com/cloud-to-cloud/traits/temperaturesetting)). Żadna platforma nie ma preferencji per osoba, więc konwersja musi być w kliencie.

**7. Dostępność na trzech poziomach plus wiek wartości.**

- Hub: czy chmura i aplikacja go widzą i kiedy był ostatni kontakt.
- Źródło lub mostek: czy działa Zigbee2MQTT, API Shelly albo bramka TTLock.
- Urządzenie: online, offline albo nieznany, z przyczyną i czasem ostatniego kontaktu. Progi zależą od zasilania (w Z2M 10 minut dla zasilania sieciowego i 25 godzin dla bateryjnego).
- Wartości: „brak wartości” jest czymś innym niż „brak łączności”. Przy braku łączności pokazujemy ostatnią znaną wartość z jej wiekiem.

*Dlaczego:* BRIDGE_OFFLINE w openHAB ([Things](https://www.openhab.org/docs/concepts/things.html)), wartości z cache przy UNREACHABLE w Alexie ([State reporting](https://developer.amazon.com/en-US/docs/alexa/smarthome/state-reporting-for-a-smart-home-skill.html)), progi Z2M ([Availability](https://www.zigbee2mqtt.io/guide/configuration/device-availability.html)).

**8. Pokoje, strefy, etykiety i grupy jako osobne pojęcia.**

- Urządzenie ma pokój, a część może go nadpisać.
- Piętra grupują pokoje. Strefy to nakładające się zbiory pokoi. Etykiety są dowolne.
- Grupa to wirtualne urządzenie z członkami, regułą agregacji (dowolny, wszyscy, średnia, min, max) i regułą dostępności. Wystawia tylko funkcje o sensownej agregacji.
- Natywna grupa Zigbee to optymalizacja wewnątrz adaptera, a nie pojęcie modelu.

*Dlaczego:* rozdział 2.10. HA dodał piętra i etykiety, bo obszary nadużywano. Strefy Apple, spór o kolor grup Hue, reguły grup w Z2M i HA.

**9. Uprawnienia w API, od pierwszego dnia.**

- Podmiotem jest osoba, nie urządzenie.
- Rola w domu: właściciel, administrator, domownik albo gość.
- Ograniczenia są opisane wymiarami:
  - zakres: dom, pokój, urządzenie albo część;
  - poziom: Podgląd, Sterowanie, Konfiguracja albo Administracja, wzorem View/Operate/Manage/Administer z Matter i ról właściwości z punktu 4;
  - zdalnie albo tylko lokalnie;
  - okno czasowe;
  - osobny dostęp do historii i zdarzeń;
  - kategorie wrażliwe (zamki, kamery, alarm) domyślnie wymagają jawnego przyznania.
- Ta sama polityka jest egzekwowana w API huba i w API chmury i filtruje wszystko: stan, historię, zdarzenia, wyszukiwanie i głos.

*Dlaczego:* rozdział 2.11. Lekcja HA o ukrywaniu w UI i o trudnym dokładaniu uprawnień później. Przełączniki Apple i Google, Guest z harmonogramem, eKey w TTLock. Matter ACL nie zna ludzi.

**10. Wiele źródeł: osobny rekord na źródło, scalanie tylko jawne.**

- Domyślnie każde źródło daje własne urządzenie.
- Gdy identyfikatory sprzętowe dwóch rekordów się pokrywają (np. Shelly przez API i przez Matter), hub *proponuje* powiązanie „to samo urządzenie”. Użytkownik je potwierdza i wybiera źródło główne per funkcja.

*Dlaczego:* HA wycofał automatyczne scalanie ([blog 2026-07-21](https://developers.home-assistant.io/blog/2026/07/21/device-registry-single-config-entry)). Google pokazuje, że deduplikacja po Matter UniqueID jest możliwa, ale wymaga zgodnych ID ([dedup](https://developers.home.google.com/matter/device-deduplication)).

**11. Ewolucja.**

- Każdy komunikat hub ↔ aplikacja ↔ chmura niesie `contract` w postaci major.minor. Minor oznacza wyłącznie dodatki.
- Klient ignoruje nieznane pola, a nieznane wartości enumów i nieznane typy funkcji rysuje generycznie.
- Nie zmieniamy nazw. Zamiast tego: nowa nazwa, alias i deprecjacja z datą (rzędu roku).
- Zmiany definicji urządzeń w adapterach dostają numer wersji i instrukcję migracji.
- Migracja na hubie zawsze poprzedzona automatycznym backupem, bo migracje są jednokierunkowe.

*Dlaczego:* rozdział 2.6. Reguła „tylko rozszerzać” w Matter, major/minor w HA, `thingTypeVersion` w openHAB, skutki Z2M 2.0.

**12. Komunikacja: ten sam model w hubie, aplikacji i chmurze.**

- Cztery rodzaje komunikatów: opis (rzadko), stan (migawka i zmiany), zdarzenia (strumień z numerami) i polecenia (z ID i wynikiem).
- Chmura trzyma ostatni opis i stan z czasami, więc przy niedostępnym hubie aplikacja pokazuje wiek danych.

*Dlaczego:* rozdział 2.16. SYNC/QUERY/EXECUTE w Google, rozdział `bridge/devices` i stanu w Z2M, raporty Alexy.

**13. Nazwy i prezentacja.**

- Nazwa urządzenia i nazwa części to dane użytkownika. Nazwa wyświetlana jest składana z kontekstu.
- UI wynika z typu funkcji i metadanych, bez osobnych plików prezentacji per urządzenie.
- Kategoria lub ikona jest polem urządzenia lub części i nie decyduje o funkcjach.

*Dlaczego:* rozdział 2.15 i antywzorce A2, A6 i A11.

### 4.3 Odrzucone alternatywy

| Alternatywa | Co w niej dobre (i co bierzemy) | Dlaczego nie jako model główny |
|---|---|---|
| **Model danych Matter 1:1 jako model wewnętrzny** | Najbogatszy publiczny słownik, rewizje tylko addytywne, FeatureMap, eventy, poziomy uprawnień, tagi części. Bierzemy semantykę i mechanizmy. | Multisensor rozbity na endpointy ([Core §9.2](https://leconiot.com/matter/1.2/index.html)). Rekonstrukcja drzewa myli nawet implementatorów ([PR #4735](https://github.com/matter-js/matter.js/pull/4735)). Shelly i TTLock nie są w Matter. Funkcje pojawiają się z opóźnieniem, np. energia dopiero w 1.3. Liczby w skali ×100. Nawet Google dodaje własne rozszerzenia ([Home APIs](https://developers.home.google.com/apis/android/data-model)). |
| **Model Zigbee2MQTT** (płaski JSON i sufiksy) | Typy generyczne, `access`, `category`, `unit`. Bierzemy jako rezerwę dla funkcji nieznanych. | Tożsamość funkcji to string, sufiksy są niespójne, zmiany łamiące w 2.0, kliknięcia w stanie ([#24198](https://github.com/Koenkk/zigbee2mqtt/discussions/24198)) |
| **Model „typu urządzenia”**, czyli stały zestaw pól per typ (Hue v1, Domoticz Type/Subtype) | Prostota UI | Hue v1 → v2: około 15 typów zastąpił jeden `device` z usługami ([openHAB 4.1](https://v41.openhab.org/addons/bindings/hue)). Google każe nie wnioskować z typu. |
| **Swobodne drzewo punktów danych z opcjonalnymi rolami** (ioBroker, Jeedom) | Maksymalna elastyczność, aliasy przy wymianie. Bierzemy ideę warstwy pośredniej. | Semantykę trzeba potem zgadywać heurystyką ([type-detector](https://github.com/ioBroker/ioBroker.type-detector/blob/master/DEVICES.md); [Jeedom](https://github.com/jeedom/core/blob/master/docs/en_US/types.md)) |
| **Trzy warstwy z ręcznym linkowaniem widocznym dla użytkownika** (openHAB) | Item niezależny od Thing, Equipment z wielu źródeł, profile. Bierzemy wewnętrzne oddzielenie ID logicznego od sprzętu. | Złożoność krytykowana przez użytkowników ([#145706](https://community.openhab.org/t/thing-channel-item-semantics-is-difficult-to-understand/145706)). Migracje psuły konfigurację linków. |
| **Płaskie atrybuty na urządzeniu i urządzenia-dzieci do wszystkiego** (Hubitat) | Prosty kontrakt capability | Dwa gniazda wymuszają osobne urządzenia. Przycisk jako atrybut wymaga obejść. Swap nie obsługuje dzieci. |
| **Model złożony z samych encji** (wczesny HA) | Automatyzacje na funkcjach | Brak jednego źródła prawdy dla nazwy urządzenia i lata migracji ([HA 2022](https://contributors.home-assistant.io/blog/2022/07/10/entity_naming/)) |
| **Automatyczne scalanie tego samego urządzenia z wielu źródeł** | Jedno urządzenie w UI | Konflikty pól jednowartościowych; HA to wycofał ([2026.8](https://developers.home-assistant.io/blog/2026/07/21/device-registry-single-config-entry)) |
| **Jednostka przy każdej wartości i konwersja w hubie według domu** (SmartThings) | Źródło mówi, co wysyła | Podwójne konwersje, błędne etykiety, brak preferencji per osoba (2.4) |
| **W3C WoT TD jako format wewnętrzny** | Czysty podział properties/actions/events i kompozycja `tm:submodel` | Elastyczność „de facto” blokuje interoperacyjność. Brak danych o adopcji w domowym smart home. TD 2.0 bez gwarancji zgodności. |
| **OCF lub oneM2M SDT** | Jawne interfejsy aktuator/sensor (`oic.if.a`/`oic.if.s`) | Znikoma widoczna adopcja i sprzeczne dane o niej (rozdział 1) |
| **Prezentacja definiowana osobno per capability** (SmartThings) | Pełna kontrola wyglądu | Ciche awarie, cache, opóźnienia (A11) |

### 4.4 Co ustalić od razu, a co może poczekać

**Od razu, bo później kosztuje migrację:**

- ID nadawane przez hub i stałe klucze części;
- rozdział stanu, poleceń i zdarzeń z numerami kolejnymi;
- jednostki kanoniczne w danych i historii;
- pole wersji kontraktu i reguła „klient ignoruje nieznane”;
- role i dostęp per właściwość;
- sprawdzanie uprawnień w API huba i chmury, nawet jeśli na start są tylko role właściciel/domownik/gość;
- operacja „wymień sprzęt”.

**Może poczekać**, bo da się to dodać bez psucia:

- piętra, strefy i etykiety;
- jawne łączenie rekordów z wielu źródeł;
- sceny zapisywane w urządzeniach;
- eksport do Google, Alexy albo jako most Matter;
- drobniejsze ograniczenia uprawnień (harmonogramy, pojedyncze funkcje);
- retencja statystyk.

Podstawa: HA dodał piętra i etykiety w 2024.4 bez łamania ([HA 2024.4](https://www.home-assistant.io/blog/2024/04/03/release-20244/)), a uprawnień nie dołożył do dziś ([#1374](https://github.com/home-assistant/architecture/discussions/1374)).

---

## 5. Otwarte pytania

1. **[DO SPRAWDZENIA]** **Jak wyglądają modele danych Shelly i TTLock w szczegółach?** Notatki potwierdzają komponenty Shelly Gen2 ([Shelly](https://shelly-api-docs.shelly.cloud/gen2/ComponentsAndServices/)). Dla TTLock są tylko nieoficjalne opisy eKey ([33lock](https://help.33lock.com/ekeys-digital-keys)). Zanim słownik funkcji się utrwali, trzeba przejrzeć ich API, zwłaszcza zamki, kody, historię otwarć i bramki.
2. **Czy część `main` ma być zawsze jawna w API, czy tylko przy urządzeniach wieloczęściowych?** SmartThings ma `main` zawsze ([Device Profiles](https://developer.smartthings.com/docs/devices/device-profiles)). Google domyślnie zwraca płasko ([Multipart](https://developers.home.google.com/apis/android/device/multipart)). Wybór wpływa na prostotę aplikacji.
3. **Co, gdy ten sam sprzęt jest widoczny przez dwa źródła** (np. Shelly natywnie i przez Matter)? Trzeba ustalić regułę pierwszeństwa per funkcja i to, czy w ogóle wspierać powiązanie w prototypie (2.12).
4. **Które preferencje są per osoba, a które per dom?** Jednostki na pewno per osoba (2.4). Otwarte zostają język, format czasu, nazwy, ulubione i powiadomienia. Notatki nie opisują żadnej platformy z preferencjami per osoba. Brakuje też reguł zaokrąglania przy konwersji °C↔°F.
5. **Ile historii stanów i zdarzeń trzymać na hubie, a ile w chmurze?** Jak aplikacja „dogania” zdarzenia po przerwie? Mechanizm nadrabiania zaległości w Matter nie został zweryfikowany w specyfikacji.
6. **Jak chmura egzekwuje uprawnienia, gdy hub jest offline**, i jak polityka jest synchronizowana między hubem a chmurą? Notatki pokazują tylko, że reguły muszą działać w obu miejscach. Nie wiadomo nawet, czy Apple egzekwuje harmonogram gościa w hubie, czy w akcesorium.
7. **[DO SPRAWDZENIA]** **Polityka zgodności wersji hub ↔ aplikacja ↔ chmura.** Notatki nie znalazły źródeł o tym, jak robią to inne produkty (minimalna wersja huba dla aplikacji, aplikacja Hue a firmware bridge'a).
8. **Konflikty poleceń**, np. lokalnie z aplikacji i zdalnie z chmury w tej samej chwili. Ten temat nie jest opisany w notatkach.
9. **Wymiana urządzenia a historia:** kontynuować serię pod starym ID czy zaczynać nową? W HA statystyki zostają przypięte do ID na zawsze (2.9).
10. **Sceny w hubie czy w urządzeniach?** Albo scena huba „kompilowana” do natywnej sceny grupy (2.14).
11. **Czy planowany jest eksport do Google, Alexy albo jako most Matter?** To ustala, jak bardzo słownik ma się pokrywać z ich modelami i co zostanie utracone (2.16).
12. **[DO SPRAWDZENIA]** **Czy kompozycja urządzeń w Matter 1.4–1.6 zmieniła się względem 1.2?** Zmianę w opisie Bridged Node znamy tylko z cytatu w PR matter.js ([PR #4735](https://github.com/matter-js/matter.js/pull/4735)), a pełny tekst specyfikacji wymaga rejestracji w CSA.
13. **Jak duży ma być startowy słownik funkcji** i czy nazwy brać wprost z Matter, czy własne z mapowaniem? Bez analizy rzeczywistych urządzeń z Z2M, Shelly i TTLock to decyzja na wyczucie.
14. **Urządzenia Tuya przez Zigbee2MQTT.** Ich funkcje zależą od ręcznych konwerterów i potrafią po cichu wypaść ze wsparcia ([privatehomelab](https://privatehomelab.com/tuya-ts0601-zigbee2mqtt-unsupported-device-custom-converter/)). Jak model ma to pokazać użytkownikowi: funkcja generyczna, „nieobsługiwane”, ostrzeżenie?

---

← [06d-research-antywzorce](06d-research-antywzorce.md)

# Research: model danych urządzeń — W skrócie i przegląd platform

Spisane 2026-10-27. Źródło: research internetowy (Claude); notatki źródłowe w `research_notes/Model danych urządzeń smart home/`.
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).
To jest część 1 z 5 (W skrócie + rozdział 1) jednego raportu. Rozdziały odwołują się do siebie numerami (np. „rozdział 2.4”).

---


**W skrócie.** Nie ma gotowego modelu, który dałoby się przejąć 1:1. Jest za to bardzo spójny obraz tego, co się psuje. Badane systemy dzielą się na trzy grupy: standardy (Matter, Zigbee, Z-Wave), lokalne huby (Home Assistant, openHAB, Homey, Hubitat, ioBroker) i ekosystemy chmurowe (SmartThings, Google, Apple, Amazon, Tuya). Wszystkie opisują urządzenie jako **całość → części → typowane funkcje**. Funkcja ma stan, polecenia i coraz częściej osobne zdarzenia. Obok trzymana jest osobna „etykieta typu”, która służy do ikony i obsługi głosowej (rozdział 1).

Najdroższe migracje ostatnich lat nie wynikały z wyboru „typ urządzenia czy capability”. Wynikały z czterech błędów:

- **identyfikatory zależne od nazw, obszarów albo ponownego parowania**: Home Assistant zmieniał nazewnictwo w [2022](https://contributors.home-assistant.io/blog/2022/07/10/entity_naming/), 2023 i [2026](https://home-assistant.io/blog/2026/08/05/release-20268), a SmartThings przy przejściu na Edge tworzył [nowe rekordy i gubił automatyzacje](https://community.smartthings.com/t/the-end-of-groovy-has-arrived/246280?page=17);
- **zmiany nazw i znaczenia pól bez wersjonowania** ([Zigbee2MQTT 2.0](https://github.com/Koenkk/zigbee2mqtt/discussions/24198));
- **naciśnięcia przycisków zapisywane jako stan** (Zigbee2MQTT, Hubitat, SmartThings);
- **scalanie jednego urządzenia z kilku źródeł w jeden rekord**, które Home Assistant [wycofał w 2026.8](https://developers.home-assistant.io/blog/2026/07/21/device-registry-single-config-entry).

Szczegóły tych błędów są w rozdziale 3. **[DEDUKCJA]** Produkt ma lokalny hub, wiele źródeł urządzeń i wielu domowników. Wniosek dla niego to własny model, niezależny od protokołu, który:

- używa **ID nadawanego przez hub**, oddzielonego od identyfikatora sprzętowego;
- ma urządzenie z jawnymi **częściami**;
- opiera się na **zamkniętym, wersjonowanym słowniku funkcji** z typami generycznymi dla funkcji nieznanych;
- ma **osobne kanały dla stanu, poleceń i zdarzeń**;
- trzyma wartości w **jednostkach kanonicznych**, a aplikacja przelicza je według preferencji konkretnej osoby;
- sprawdza **uprawnienia w API huba i chmury**, a nie tylko ukrywa elementy w interfejsie.

Pełna propozycja jest w rozdziale 4. Matter to najlepsze źródło słownictwa i pomysłów: rewizje klastrów, FeatureMap, poziomy uprawnień View/Operate/Manage/Administer i tagi części. Jako model wewnętrzny 1:1 się jednak nie nadaje. Rozbija multisensor na kilka endpointów, a jego własne implementacje [mylą się przy odtwarzaniu drzewa części](https://github.com/matter-js/matter.js/pull/4735). Najsłabiej zbadane zostały: model danych TTLock, zgodność wersji hub ↔ aplikacja i preferencje per osoba. W żadnym znalezionym źródle jednostek nie ustawia się per użytkownik (rozdział 5).

**Jak czytać.** Oznaczenia:

- **[DOK]**: oficjalna dokumentacja, specyfikacja, kod źródłowy albo wpis opiekuna projektu;
- **[OPINIA]**: zdanie praktyka z forum, issue lub prasy;
- **[DEDUKCJA]**: mój wniosek z cytowanych źródeł.

Dopisek „snippet” w linku oznacza, że badacz znał stronę tylko ze skrótu wyszukiwarki. Takie twierdzenia warto sprawdzić, zanim oprze się na nich decyzję. Daty w linkach to daty publikacji. Strony bez daty czytano 2026-10-27.

Tekst specyfikacji Matter pochodzi z nieoficjalnej kopii wersji 1.2 z października 2023. Aktualna wersja to 1.6.1 z września 2026, więc numery sekcji mogły się zmienić ([Matter 1.2 Core, kopia](https://leconiot.com/matter/1.2/index.html); [matter-smarthome.de: Matter 1.6.1 — snippet](https://matter-smarthome.de/en/development/matter-1-6-1-arrives-on-the-first-platforms/)).

W raporcie dwa słowa mają stałe znaczenie:

- **funkcja** to jednostka możliwości urządzenia (capability, trait, klaster, usługa);
- **część** to fragment urządzenia sterowany niezależnie (gniazdo listwy, klawisz włącznika).

---

## 1. Wszyscy dzielą urządzenie na części i funkcje — różni ich, gdzie leży znaczenie

**[DEDUKCJA]** Każdy badany system ma dwie osie.

- **Klasyfikacja** (kategoria, device type, displayCategory, class) mówi, *czym* urządzenie jest. Służy do ikony, domyślnego UI i gramatyki głosowej.
- **Kontrakt funkcjonalny** (capability, trait, klaster, usługa, DP) mówi, *co* da się odczytać i wysłać.

**[DOK]** Google pisze wprost, że typ urządzenia mówi Asystentowi, jakiej gramatyki użyć, a traity można łączyć z dowolnym typem ([Google: Device types and traits](https://developers.home.google.com/cloud-to-cloud/primer/device-types-and-traits)). Dokumentacja Nest ostrzega też, żeby nie wnioskować o możliwościach z typu, bo typ może się zmieniać wraz z dodawaniem funkcji ([Google SDM traits — snippet](https://developers.home.google.com/device-access/traits)). **[DOK]** W Homey klasa wpływa na zachowanie. Karta „wyłącz światła w strefie” bierze urządzenia, które mają `onoff` **i** klasę `light` ([Homey SDK: Devices](https://apps.developer.homey.app/the-basics/devices)).

**Tabela 1. Pojęcia i relacje.** Wszystkie wiersze to [DOK], chyba że zaznaczono inaczej.

| Platforma | Całość („urządzenie”) | Część | Funkcja i jej elementy | Klasyfikacja | Źródło |
|---|---|---|---|---|---|
| **Matter** | Node, czyli adresowalny zasób, który użytkownik widzi jako całość. Jeden produkt może mieć kilka node'ów. W każdym ekosystemie (fabric) node ma inny Node ID. | Endpoint. EP0 to Root Node z klastrami narzędziowymi. Hierarchię opisuje `Descriptor.PartsList` (wzorzec „tree” albo „full-family”), a rodzeństwo rozróżnia `TagList`. | Klaster zawiera atrybuty (stan), komendy (wywołania) i eventy (dziennik z licznikiem, czasem i priorytetem). | Device type przypięty do endpointu, czyli zestaw wymaganych klastrów. | [Handbook](https://handbook.buildwithmatter.com/how-it-works/data-model/); [Core 1.2 §7, §9](https://leconiot.com/matter/1.2/index.html) |
| **Zigbee (ZCL)** | Węzeł | Endpoint | Klaster z atrybutami i komendami. Nie ma osobnego elementu „event” [DEDUKCJA]. | Typy urządzeń są zdefiniowane poza ZCL. | [ZCL rev 8, 2019](https://csa-iot.org/wp-content/uploads/2022/01/07-5123-08-Zigbee-Cluster-Library-1.pdf) |
| **Zigbee2MQTT** | Jeden obiekt JSON ze stanem na urządzenie | Sufiks w nazwie właściwości (`state_l1`, `state_left`) plus pole `endpoint` | „Expose”: typy generyczne (binary, numeric, enum, text, composite, list) i specyficzne (light, switch, cover, lock, climate). Mają bitmaskę `access` 1/2/4, `category` config/diagnostic i `unit`. | Definicja modelu w konwerterze | [Exposes](https://www.zigbee2mqtt.io/guide/usage/exposes.html); [types.ts](https://raw.githubusercontent.com/Koenkk/zigbee-herdsman-converters/master/src/lib/types.ts) |
| **Z-Wave (zwave-js)** | Node | Root (EP0) plus endpointy Multi Channel, także zagregowane | Command Class z wersją. Adres wartości to `{CC, endpoint, property, propertyKey}`. Metadane zawierają m.in. `unit` i `stateful`. | Klasa generic/specific per endpoint | [ValueID](https://raw.githubusercontent.com/zwave-js/zwave-js/master/docs/api/valueid.md); [Endpoint](https://raw.githubusercontent.com/zwave-js/zwave-js/master/docs/api/endpoint.md) |
| **Home Assistant** | Urządzenie w rejestrze. Od 2026.8 należy do dokładnie jednego config entry. | Child device (od 2026.9) | Encja ma jeden stan i atrybuty. Jej rodzaj wyznacza platforma (light, sensor, event…). | Platforma, `device_class` i `entity_category` | [Device registry](https://contributors.home-assistant.io/core/integrations/device-registry/); [Entity](https://contributors.home-assistant.io/core/entities/entity-class/) |
| **openHAB** | Thing (Bridge dla bramek) | Channel group | Channel (typu state albo trigger) łączy się przez Link z opcjonalnym profilem z Itemem, który ma stan i przyjmuje komendy. | Model semantyczny Location/Equipment/Point plus tagi | [Things](https://www.openhab.org/docs/concepts/things.html); [Items](https://www.openhab.org/docs/concepts/items.html) |
| **Homey** | Urządzenie, czyli instancja drivera aplikacji | Sub-device (Zigbee) albo sub-capability `nazwa.sufiks` | Capability typu boolean, number lub enum, z flagami `getable`/`setable` i stałą jednostką. Systemowych jest 184. | Klasa (76 klas) | [SDK Capabilities](https://apps.developer.homey.app/the-basics/devices/capabilities); [node-homey-lib](https://github.com/athombv/node-homey-lib/tree/master/assets/capability/capabilities) |
| **Hubitat** | Urządzenie z driverem | Child device z driverem „Generic Component” | Capability to kontrakt atrybutów i komend. Stan zmieniają zdarzenia `sendEvent`. | Capabilities, także „markery” Actuator i Sensor | [Driver Overview, 2025-07-20](https://docs2.hubitat.com/developer/driver/overview); [Capability List, 2026-09-29](https://docs2.hubitat.com/en/developer/driver/capability-list) |
| **ioBroker** | Węzeł `device` w drzewie ID. Taka struktura jest zalecana, ale nie wymuszona. | `channel` | `state` z polami `role`, `read`/`write`, `unit`, flagą `ack` i kodem jakości `q` | Role plus heurystyczny type-detector | [objectsschema](https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/objectsschema.md) |
| **SmartThings** | Device oparty na profilu | Component (`main`, …) albo child device | Capability z atrybutami i komendami, `version` i statusem | `categories` plus osobna prezentacja (`vid`) | [Device Profiles](https://developer.smartthings.com/docs/devices/device-profiles); [SDK devices.ts](https://github.com/SmartThingsCommunity/smartthings-core-sdk/blob/main/src/endpoint/devices.ts) |
| **Google Home** | Urządzenie z odpowiedzi SYNC (płaska lista) | `parts` w Home APIs 1.8. Funkcja jest eksperymentalna i trzeba ją włączyć. | Trait ma trzy warstwy: attributes (SYNC), states (QUERY) i commands (EXECUTE). | Device type, czyli gramatyka Asystenta | [SYNC](https://developers.home.google.com/cloud-to-cloud/intents/sync); [Multipart, 2026-10-23](https://developers.home.google.com/apis/android/device/multipart) |
| **Apple HomeKit** | `HMAccessory`, jedno na fizyczne urządzenie | `HMService` z polami `subtype` i `LabelIndex` | `HMCharacteristic` z metadanymi (jednostka, min/max/step). Charakterystyki tworzą pary Current*/Target*. | Kategoria akcesorium | [HMAccessory](https://developer.apple.com/documentation/homekit/hmaccessory); [HMService](https://developer.apple.com/documentation/homekit/hmservice) |
| **Amazon Alexa** | Endpoint: fizyczny, wirtualny albo komponent programowy | Instancje kontrolerów generycznych albo osobne endpointy | Interface z polami `version` i `instance`. Właściwości mają flagi `retrievable` i `proactivelyReported`. Są też dyrektywy i EventSource. | `displayCategories` | [Discovery objects](https://developer.amazon.com/en-US/docs/alexa/device-apis/alexa-discovery-objects.html) |
| **Tuya** | Urządzenie lub produkt | Brak jawnego poziomu, kolejne DP mają kolejne numery [OPINIA: [szablon](https://templates.blakadder.com/moes_WS-EUB2-WR.html)]. Thing model ma `services[]`. | DP/property (typ, zakres, `scale`, jednostka, tryb rw/ro/wr) plus action i event | Kategoria produktu (`dj`, `kg`, `cz`, `ms`…) | [Function Definition, 2024-06-20](https://developer.tuya.com/en/docs/iot/Function-Definition?id=Kb4qgfeeshz58); [Things Data Model, 2024-06-19](https://developer.tuya.com/en/docs/iot/device_model?id=Kbt4gcmizz8f4) |
| **Philips Hue API v2** | `device`, jeden typ dla wszystkiego | Usługi (light, button, motion, temperature…), każda z własnym ID | Usługa ze stanem, np. `button_report` | Brak klasyfikacji urządzenia. Room, zone i grouped_light są osobnymi zasobami. | [openHAB Hue v2](https://www.openhab.org/addons/bindings/hue/doc/readme_v2.html); [aiohue](https://github.com/home-assistant-libs/aiohue/blob/main/aiohue/v2/models/button.py) |
| **Shelly Gen2+** | Urządzenie | Komponent `typ:indeks`, np. `switch:0` | Metody `GetConfig`, `SetConfig` i `GetStatus` oraz osobne powiadomienia o zmianie konfiguracji i stanu | Typ komponentu | [Shelly Gen2 API](https://shelly-api-docs.shelly.cloud/gen2/ComponentsAndServices/) |
| **W3C WoT TD 1.1** | Thing | Brak endpointów. W Thing Model jest `tm:submodel` z `instanceName`. | Properties, actions i events plus schemat danych i `unit` | `@type` z zewnętrznej ontologii, np. SAREF | [TD 1.1, 2023-12-05](https://www.w3.org/TR/wot-thing-description11/) |
| **OCF** | Urządzenie z Device Type | Zasoby i kolekcje | Resource z typem `rt` i interfejsem `if` (`oic.if.a` aktuator, `oic.if.s` sensor) | Device Type, czyli minimalny zestaw typów zasobów | [OCF Core 2.1.2](https://openconnectivity.org/specs/OCF_Core_Specification_v2.1.2.pdf) |
| **oneM2M SDT** [OPINIA] | Urządzenie | Moduły (funkcje) | Dane, akcje, zdarzenia | — | [Orange, Eclipse IoT Days — snippet](https://wiki.eclipse.org/images/b/b3/Orange_OM2M_EclipseIoTDaysGrenoble.pdf) |
| **Gladys** | Device z jednym `room_id` | — | Feature z polami `category`, `type`, `unit`, `read_only` i `has_feedback`, plus osobne `device_param` | 88 kategorii w enumie | [device_feature.js](https://github.com/GladysAssistant/Gladys/blob/master/server/models/device_feature.js) |
| **Jeedom** | Equipment | — | Komendy info i action | Generic types, dodane później | [types.md](https://github.com/jeedom/core/blob/master/docs/en_US/types.md) |
| **Domoticz** | Hardware → device | Units (od 2022.1) | `nValue` i `sValue`, których znaczenie zależy od Type/Subtype | Type/Subtype | [Domoticz wiki, 2026-07-03](https://wiki.domoticz.com/Developing_a_Python_plugin) |

**Gdzie leży znaczenie.** **[DEDUKCJA]** Systemy dzielą się na trzy rodziny.

**Pierwsza rodzina: zamknięty słownik w rdzeniu.** Należą tu klastry Matter i ZCL, Command Classes Z-Wave, capabilities SmartThings, Homey i Hubitat, traity Google, interfejsy Alexa, charakterystyki HomeKit oraz platformy i `device_class` w HA. Integracja musi się dopasować do słownika, a UI generuje się automatycznie.

**Druga rodzina: konwencje i mapowanie po stronie użytkownika.** Należą tu nazwy właściwości w Z2M, opcjonalne role w ioBroker, Itemy i model semantyczny openHAB oraz aliasy ioBroker. Źródło wystawia dowolną strukturę, a normalizacja należy do użytkownika albo do heurystyki.

Ta druga rodzina płaci za to później. **[DOK]** Jeedom musiał dodać „generic types”, bo rdzeń i pluginy (Mobile, Homebridge, Google, Alexa) nie wiedziały, czym jest dane urządzenie ([Jeedom types.md](https://github.com/jeedom/core/blob/master/docs/en_US/types.md)). ioBroker rozpoznaje typy urządzeń heurystycznym type-detectorem ([type-detector](https://github.com/ioBroker/ioBroker.type-detector/blob/master/DEVICES.md)).

**Trzecia rodzina: metajęzyk bez katalogu typów.** Tu należy W3C WoT TD. **[DOK]** Sami autorzy WoT przyznają, że elastyczność TD „de-facto prevents interoperability”, i proponują profile ([WoT Profile, WD 2023-01-18](https://www.w3.org/TR/2023/WD-wot-profile-20230118/)).

Dojrzałe platformy łączą pierwszą i drugą rodzinę. **[DOK]** openHAB 5.0 nadaje domyślne tagi Equipment dla 74% typów Things ([openHAB 5.0, 2025-07-21](https://openhab.org/blog/2025-07-21-openhab-5-0-release.html)). HA ma etykiety i pozwala nadpisać obszar pojedynczej encji ([HA: Areas](https://www.home-assistant.io/docs/organizing/areas/)).

**Każde źródło ma inny „adres” funkcji, a wszyscy dryfują w stronę Matter.** **[DEDUKCJA]** Adresy funkcji wyglądają tak:

- Z2M: string `property`;
- Matter: trójka endpoint + klaster + atrybut;
- Z-Wave: CC + endpoint + property + propertyKey.

Mapowanie między nimi to praca integratora. Żaden standard jej nie wykonuje ([Exposes](https://www.zigbee2mqtt.io/guide/usage/exposes.html); [ValueID](https://raw.githubusercontent.com/zwave-js/zwave-js/master/docs/api/valueid.md)).

Kierunek rynku jest wspólny:

- **[DOK]** Google Home APIs działają „Matter-first”: przy konflikcie typ lub trait Matter wygrywa z odpowiednikiem Cloud-to-cloud ([Home APIs data model, 2026-10-12](https://developers.home.google.com/apis/android/data-model)).
- Alexa od marca 2026 mapuje typy i klastry Matter na swoje interfejsy ([Alexa+: What's new](https://developer.amazon.com/docs/alexaplus/smarthome/whats-new)).
- HomeKit ma pola `matterNodeID` i `matterEndpointID` ([HMAccessory](https://developer.apple.com/documentation/homekit/hmaccessory); [HMService](https://developer.apple.com/documentation/homekit/hmservice)).
- OCF zbudował w 2024 most do Matter ([OCF, 2024-06-05](https://openconnectivity.org/?p=13392)).

**Sprzeczność:** OCF deklaruje „znaczącą adopcję w smart home” ([OCF](https://openconnectivity.org/?p=13392)), a niezależny serwis widzi na liście OCF tylko kilkadziesiąt certyfikowanych produktów ([matter-smarthome.de — snippet](https://matter-smarthome.de/en/development/open-connectivity-foundation-opens-up-to-matter/)). Dla oneM2M SDT znane są wdrożenia z lat 2017–2018 (Qivicon, Orange LiveBox, Telekom Speedport), a nowszych danych nie znaleziono ([Orange — snippet](https://wiki.eclipse.org/images/b/b3/Orange_OM2M_EclipseIoTDaysGrenoble.pdf)). WoT TD 2.0 jest w wersji roboczej z 2025-11-04, bez gwarancji zgodności wstecz ([W3C TD 2.0 FPWD](https://www.w3.org/TR/2025/WD-wot-thing-description-2.0-20251104)). Danych o adopcji TD w domowym smart home nie znaleziono.

---

[06b-research-trudne-przypadki-1](06b-research-trudne-przypadki-1.md) →

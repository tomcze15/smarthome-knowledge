# Research: model danych urządzeń — antywzorce i lekcje praktyków

Spisane 2026-10-27. Źródło: research internetowy (Claude); notatki źródłowe w `research_notes/Model danych urządzeń smart home/`.
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).
To jest część 4 z 5 (rozdział 3) jednego raportu. Rozdziały odwołują się do siebie numerami (np. „rozdział 2.4”).

---

## 3. Antywzorce i lekcje praktyków — co chwalą, co krytykują, co trzeba było odkręcać

### 3.1 Co praktycy chwalą

**Spójna warstwa logiczna (openHAB).** **[OPINIA]** Obrońca warstw openHAB, Rich Koshak, twierdzi, że rozdział Binding → Thing → Channel → Link → Item pozwala obsłużyć setki technologii, a Item zachowuje się tak samo bez względu na urządzenie ([openHAB community #145706, 2023-04-01](https://community.openhab.org/t/thing-channel-item-semantics-is-difficult-to-understand/145706)). Inny doświadczony użytkownik bronił Thing jako świadomej abstrakcji, której Itemy z wersji 1 nie miały ([openHAB community — snippet](https://community.openhab.org/t/i-really-hate-openhab/107061/33)).

**Urządzenie z komponentami i powiadomienia push (Hue, Shelly).** **[DOK]** Producenci, którzy przeprojektowali API, przeszli od zasobów per typ do urządzenia z listą typowanych podzasobów. Hue v2 ma jeden typ `device` z usługami, a Shelly Gen2 komponenty `switch:0`. Oba zachowały ścieżkę zgodności: Hue działa równolegle z v1 i ma pole `id_v1`, a Shelly obsługuje podzbiór endpointów Gen1 ([Hue: New API](https://developers.meethue.com/?p=3403); [openHAB Hue v2](https://www.openhab.org/addons/bindings/hue/doc/readme_v2.html); [Shelly: Gen1 compatibility](https://shelly-api-docs.shelly.cloud/gen2/General/gen1Compatibility)). **[OPINIA]** Deweloper bindingu openHAB podsumował, że w v2 urządzenia „obejmują wszystko” ([openHAB CLIP 2, str. 24](https://community.openhab.org/t/philips-hue-clip-2-api-v2-discussion-thread/142111?page=24)).

**Zdarzenia jako osobny typ.** **[DEDUKCJA]** Z2M (encje event) i openHAB/Hue (kanały trigger) niezależnie porzuciły modelowanie kliknięć jako stanu. To sugeruje szeroki konsensus ([#24198](https://github.com/Koenkk/zigbee2mqtt/discussions/24198); [openHAB Hue v2](https://www.openhab.org/addons/bindings/hue/doc/readme_v2.html)).

**Działanie lokalne Matter.** **[OPINIA]** Część uczestników dyskusji na HN chwali, że Matter działa w pełni lokalnie, bez internetu ([HN #38764040](https://news.ycombinator.com/item?id=38764040)).

### 3.2 Co krytykują

**openHAB: złożoność warstw.** **[OPINIA]** Długoletni użytkownik napisał, że mimo lektury dokumentacji nie rozumie relacji Thing/Channel/Item i konfiguruje metodą prób i błędów ([openHAB community #145706, 2023-03-31](https://community.openhab.org/t/thing-channel-item-semantics-is-difficult-to-understand/145706)). Koszt zależy od bindingu: wykrywane automatycznie (np. Shelly) są proste, a niskopoziomowe (HTTP, MQTT, Modbus) wymagają dużo ręcznej pracy ([openHAB community — snippet](https://community.openhab.org/t/i-am-getting-more-and-more-frustrated-using-openhab-need-some-basic-understandings/162825?page=2)). **[DEDUKCJA]** Wewnętrzna złożoność daje elastyczność, ale gdy przecieka do UI, płaci za nią użytkownik końcowy.

**Matter: wspólny mianownik.** **[OPINIA]**

- Twórca sprzętu narzeka, że trzeba czekać, aż konsorcjum zdefiniuje każdy szczegół dla każdego typu urządzenia ([HN, XII 2023](https://news.ycombinator.com/item?id=38763743)).
- Android Authority nazywa multi-admin zupełnie zawodnym, na przykładzie lamp IKEA znikających po dodaniu do drugiej platformy, i krytykuje brak kodów błędów ([Android Authority, III 2026 — snippet](https://www.androidauthority.com/google-home-ikea-suffering-matter-disaster-3645760/)).
- Stacey Higginbotham zauważa, że rozszerzenia per platforma i tak wymagają osobnej pracy ([Stacey on IoT — snippet](https://staceyoniot.com/?p=10996)).

**Platformy chmurowe.** **[OPINIA]** SmartThings krytykowane jest za ciche awarie prezentacji (2.5), Google za słabe wsparcie multisensorów (2.2), HomeKit za brak mocy i historii w aplikacji Home (2.16).

**Badanie akademickie.** **[OPINIA, badanie akademickie]** Badanie CHI sugeruje, że dla użytkowników końcowych model „agentów” i „strumieni danych” bywa bardziej obiecujący niż model „urządzeń”. To głos spoza praktyki inżynierskiej ([ResearchGate — snippet](https://www.researchgate.net/publication/319642010_Devices_and_Data_and_Agents_Oh_My_How_Smart_Home_Abstractions_Prime_End-User_Mental_Models)).

### 3.3 Decyzje, które trzeba było odkręcać — oś czasu

| Kiedy | Projekt | Zmiana i powód | Koszt dla użytkowników | Źródło |
|---|---|---|---|---|
| 2017 | openHAB 1 → 2 | Model Things/Channels. Bindingi trzeba było przepisać, zalecano czysty start. | Ręczna migracja konfiguracji [DOK snippet] | [openHAB blog 2017 — snippet](https://www.openhab.org/blog/2017-01-22-openhab2.html); [spór o warstwę 1.x — snippet](https://community.openhab.org/t/removal-of-the-oh-1-x-compatibility-layer/67553/39) |
| 2020–2021 | openHAB 2.5 → 3.0 | Nowa wersja platformy | Znikające Things i linki; brak dobrego komunikowania zmian [OPINIA] | [OH3 — snippet](https://community.openhab.org/t/oh3-bindings-things-disapeared/115570); [migracja — snippet](https://community.openhab.org/t/migration-from-2-5-to-3-x-why-so-difficult/125867?page=2) |
| 2021.11 | Home Assistant | Kategorie config/diagnostic | Porządkowanie stron urządzeń | [HA blog — snippet](https://developers.home-assistant.io/blog/2021/10/26/config-entity) |
| 2022 | Home Assistant | Rozdzielenie nazwy urządzenia i encji | Wieloletnie przejście (`has_entity_name` do 2026 wymagane tylko w nowych integracjach) | [HA blog, 2022-07-10](https://contributors.home-assistant.io/blog/2022/07/10/entity_naming/); [Entity class](https://contributors.home-assistant.io/core/entities/entity-class/) |
| 2022–2023 | SmartThings Groovy → Edge | Sterowniki przeniesione z chmury na hub | Ponowne parowanie, nowe rekordy, odtwarzanie automatyzacji; wątek ma ponad 90 stron [OPINIA] | [Samsung blog, 2022-08-17 — snippet](https://developer.samsung.com/smartthings/blog/en/2022/08/17/the-new-era-of-edge-and-matter); [ST Community — snippet](https://community.smartthings.com/t/the-end-of-groovy-has-arrived/246280?page=17) |
| XII 2022 | Apple Home | Nowa architektura w iOS 16.2, wycofana z powodu problemów z udostępnianiem | Urządzenia zawieszone w „aktualizacji”, aktualizacji nie dało się cofnąć [OPINIA] | [Engadget — snippet](https://www.engadget.com/apple-pulls-ios-16-2-homekit-architecture-170237031.html); [AppleInsider, 2023-01-14 — snippet](https://appleinsider.com/articles/23/01/14/apple-prepares-homekit-architecture-rollout-redo-in-ios-163-beta) |
| 2023.8 | Home Assistant (MQTT) | Logika nazw z 2022 objęła MQTT | Długie, zdublowane nazwy; Z2M musiał zmienić payloady [OPINIA] | [HA community PSA — snippet](https://community.home-assistant.io/t/psa-mqtt-name-changes-in-2023-8) |
| 2023 (4.0) | openHAB | Przebudowa jednostek; instrukcje aktualizacji Things | Ręczne poprawki Itemów | [openHAB 4.0, 2023-07-23](https://www.openhab.org/blog/2023-07-23-openhab-4-0-release.html) |
| 2023–2024 | openHAB, binding Hue v2 | Około 15 typów Thing z v1 zastąpił jeden typ `device`; kanały zmieniły nazwy (`_` → `-`) | Poprawki definicji Itemów | [openHAB 4.1 Hue](https://v41.openhab.org/addons/bindings/hue) |
| 2024.4 | Home Assistant | Piętra i etykiety, bo obszary służyły do wszystkiego | Brak kosztu, dodatek | [HA 2024.4](https://www.home-assistant.io/blog/2024/04/03/release-20244/) |
| X 2024 → 2.0 | Zigbee2MQTT | Zmiany nazw i wartości: `illuminance_lux`, `occupancy` → `presence`, `child_lock`, wartości `action`; usunięte action sensors | Utracone encje i zepsute automatyzacje; flagi legacy | [#24198, 2024-10-03](https://github.com/Koenkk/zigbee2mqtt/discussions/24198) |
| 2025 (5.0) | openHAB | Zaostrzona walidacja tagów semantycznych | Ostrzeżenia i ręczne poprawki [OPINIA] | [openHAB 5.0, 2025-07-21](https://openhab.org/blog/2025-07-21-openhab-5-0-release.html); [community — snippet](https://community.openhab.org/t/openhab-5-0-milestone-discussion/162686?page=9) |
| 2025-11-01 | Alexa | Smart Home API v2 wycofane na rzecz v3 | Integracje musiały się przepisać, np. skill Node-RED [OPINIA] | [Alexa: Deprecated](https://developer.amazon.com/en-US/docs/alexa/ask-overviews/deprecated-features.html); [Hardill blog — snippet](https://blog.hardill.me.uk/?p=5866) |
| 2026.6 → 2026.8 | Home Assistant | Nazwa obszaru w nowych `entity_id`, potem wycofanie na rzecz formatu wybieranego przez użytkownika | Dwa style ID w jednej instalacji | [HA core #173125](https://github.com/home-assistant/core/issues/173125); [HA 2026.8](https://home-assistant.io/blog/2026/08/05/release-20268) |
| 2026.8–2026.9 | Home Assistant | Jedno urządzenie = jeden config entry; child devices | Automatyczne dzielenie urządzeń; naprawa automatyzacji po ID urządzenia | [HA dev blog, 2026-07-21](https://developers.home-assistant.io/blog/2026/07/21/device-registry-single-config-entry) |
| 2026 → | SmartThings | `lockCodes` zastąpione przez `lockUsers` i `lockCredentials` | Deweloperzy muszą przepisać logikę; według społeczności po XII 2026 | [ST Community — snippet](https://community.smartthings.com/t/update-for-the-new-smart-lock-code-management-experience-and-beta-opportunity/310803) |
| 2026 | Google Home APIs | Urządzenia wieloczęściowe jako `parts` | Włączane opcjonalnie, żeby nie psuć aplikacji | [Multipart, 2026-10-23](https://developers.home.google.com/apis/android/device/multipart) |

**Sprzeczność wokół HA 2026.6:** zmianę bronili balloob i frenck. Ich zdaniem badania pokazały, że większość użytkowników w ogóle nie używa `entity_id`, a encje z `unique_id` zachowują raz nadane ID. Krytycy wskazywali dłuższe ID, psucie dashboardów przy ponownym dodaniu urządzenia i problemy z transliteracją ([HA core #173125](https://github.com/home-assistant/core/issues/173125)). W 2026.8 HA przyznał, że automatyczne ID z obszaru pasowało tylko części ludzi ([HA 2026.8](https://home-assistant.io/blog/2026/08/05/release-20268)).

### 3.4 Antywzorce z prawdziwymi przykładami

| # | Antywzorzec | Przykłady z prawdziwych projektów | Kontrargument lub niuans |
|---|---|---|---|
| A1 | **Identyfikator z wartości zmiennej** (IP, nazwa, numer nadawany przy starcie) albo nowy rekord przy ponownym parowaniu | Reguły `unique_id` w HA ([Entity registry](https://contributors.home-assistant.io/core/entities/registry/)). Niestabilne numery w moście HA → Matter ([snippet](https://github.com/RiDDiX/home-assistant-matter-hub)). Kolidujące numeracje w Hue v1 ([openHAB CLIP 2](https://community.openhab.org/t/philips-hue-clip-2-api-v2-discussion-thread/142111?page=24)). Nowe rekordy w SmartThings Edge ([snippet](https://community.smartthings.com/t/the-end-of-groovy-has-arrived/246280?page=17)). | — |
| A2 | **Nazwa lub obszar wpleciony w identyfikator** | HA 2022, 2023.8, 2026.6 → 2026.8 ([2022](https://contributors.home-assistant.io/blog/2022/07/10/entity_naming/); [#1022512](https://community.home-assistant.io/t/entity-naming-convention-for-old-and-new-devices/1022512)). W Z2M zmienna `friendly_name` jest częścią tematu MQTT ([Devices & Groups](https://www.zigbee2mqtt.io/guide/configuration/devices-groups.html)). | Według opiekunów HA większość użytkowników nie używa `entity_id` ([#173125](https://github.com/home-assistant/core/issues/173125)) |
| A3 | **Zmiana nazwy, znaczenia lub jednostki pola bez wersji i aliasu** | Z2M 2.0 ([#24198](https://github.com/Koenkk/zigbee2mqtt/discussions/24198)). Nazwy kanałów Hue v2 w openHAB ([4.1](https://v41.openhab.org/addons/bindings/hue)). Homey `getable: false` ([SDK](https://apps.developer.homey.app/the-basics/devices/capabilities)). Parametr Shelly w sekundach albo milisekundach — twierdzenie niepewne, obecne przykłady Gen2 mu przeczą ([forum — snippet](https://shelly-forum.com/thread/17721-difference-in-gen1-api-and-gen2)). | Z2M ogłosił zmiany z wyprzedzeniem i dał flagi legacy |
| A4 | **Zdarzenia modelowane jako stan** | Z2M `sensor.*_action`, Hubitat `isStateChange`, SmartThings `state_change` (2.7) | — |
| A5 | **Konfiguracja, diagnostyka i stan w jednym worku** | HA przed 2021.11 ([snippet](https://home-assistant-guide.com/changelog/home-assistant/home-assistant-core-2021-11/home-assistant-entities-are-about-to-become-neater-and-easier-to-use)). Zdublowane encje w Z2M przed 2.0 ([#24198](https://github.com/Koenkk/zigbee2mqtt/discussions/24198)). Przykład pozytywny: rozdział w Shelly Gen2 ([Shelly](https://shelly-api-docs.shelly.cloud/gen2/ComponentsAndServices/)) | — |
| A6 | **Klasyfikacja po modelu lub typie zamiast po funkcjach** | Tuya `TS0601` ([Z2M](https://zigbee2mqtt.io/advanced/support-new-devices/02_support_new_tuya_devices.html)). Około 15 typów Thing w Hue v1 ([openHAB 4.1](https://v41.openhab.org/addons/bindings/hue)). Fingerprint SmartThings zmieniający klasę urządzenia ([snippet](https://community.smartthings.com/t/the-end-of-groovy-has-arrived/246280?page=17)). Google: nie wnioskuj z typu ([SDM — snippet](https://developers.home.google.com/device-access/traits)) | Typ jest nadal potrzebny do ikony i głosu |
| A7 | **Scalanie wielu źródeł w pola jednowartościowe** | HA przed 2026.8 ([blog](https://developers.home-assistant.io/blog/2026/07/21/device-registry-single-config-entry)) | Google deduplikuje automatycznie po Matter UniqueID ([dedup](https://developers.home.google.com/matter/device-deduplication)) |
| A8 | **Stratne mapowanie na wspólny mianownik** | Przykłady w 2.16 (Matter, HomeKit, Hue, Alexa, Tapo P316M) | Trudno tego uniknąć przy eksporcie, ale nie wolno tracić danych wewnętrznie [DEDUKCJA] |
| A9 | **Niejasna agregacja stanu grupy** | Kolor grup w Hue v2 ([#159928](https://community.openhab.org/t/philips-hue-missing-color-channel-in-groups-thing-api-v2/159928)) | Brak koloru to świadoma decyzja, bo lampy mają różne gamy barw |
| A10 | **Zbyt ogólna klasyfikacja i obszar, który pełni kilka ról** | HA `device_class` i obszary ([#1017](https://github.com/home-assistant/architecture/discussions/1017)) | Społeczność chciała większej elastyczności, a nie sztywnych pięter |
| A11 | **Funkcja sprzężona z ręcznie robioną prezentacją** | SmartThings: ciche awarie, cache ([Device Configurations](https://developer.smartthings.com/docs/devices/configurations-and-presentations/device-configurations); [snippet](https://community.smartthings.com/t/st-edge-custom-capability-not-showing/241291)) | Homey wiąże UI z capability i to działa, dopóki capability jest systemowa |
| A12 | **Prezentacja przeciekająca do danych** | Jednostka wyświetlania w bazie openHAB przed 4.0 ([4.0](https://www.openhab.org/blog/2023-07-23-openhab-4-0-release.html)). Podwójna konwersja °F w Homey ([snippet](https://community.homey.app/t/wrong-temperature-values-showing-in-homey-pro/89936)). `entity_id` z nazw w HA | — |
| A13 | **Opcjonalna semantyka i klasyfikacja doklejana później** | Jeedom generic types ([types.md](https://github.com/jeedom/core/blob/master/docs/en_US/types.md)), ioBroker type-detector ([DEVICES.md](https://github.com/ioBroker/ioBroker.type-detector/blob/master/DEVICES.md)), walidacja tagów w openHAB 5.0 | Swoboda pomaga, gdy źródło jest egzotyczne |
| A14 | **Kontrola dostępu tylko w UI** | Kiosk Mode i Restriction Card w HA ([#1171](https://github.com/orgs/home-assistant/discussions/1171)) | — |
| A15 | **Jedna relacja na wszystko** | `via_device` w HA dla „łączy się przez” i „jest częścią” ([#1414](https://github.com/home-assistant/architecture/discussions/1414)) | — |

**[DEDUKCJA]** A1–A3 łączy jedno: identyfikator lub kontrakt, na którym wiszą automatyzacje, zmieniał się razem z czymś, co z natury jest zmienne (nazwa, obszar, adres, wersja konwertera). Każdy badany projekt zapłacił za to migracją.

---

← [06c-research-trudne-przypadki-2](06c-research-trudne-przypadki-2.md) · [06e-research-propozycja-i-pytania](06e-research-propozycja-i-pytania.md) →

# Research: model danych urządzeń — trudne przypadki 2.1–2.8

Spisane 2026-10-27. Źródło: research internetowy (Claude); notatki źródłowe w `research_notes/Model danych urządzeń smart home/`.
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).
To jest część 2 z 5 (rozdział 2.1–2.8) jednego raportu. Rozdziały odwołują się do siebie numerami (np. „rozdział 2.4”).

---

## 2. Dwanaście trudnych przypadków (i cztery dodatkowe)

Każda podsekcja ma ten sam układ: tabela podejść, opinie praktyków i pułapki. Kolumny „plusy/minusy” w tabelach to **[DEDUKCJA]** z linkowanych źródeł, chyba że w komórce jest link.

### 2.1 Kilka niezależnie sterowanych części — jawna część wygrywa z sufiksem w nazwie

| Podejście | Kto tak robi | Plusy | Minusy |
|---|---|---|---|
| Część wewnątrz jednego urządzenia | Matter (endpointy + TagList), Z-Wave (Multi Channel), SmartThings (components), HomeKit (usługi z `subtype`/`LabelIndex`), Hue v2 (services), Shelly (`switch:0`), Google `parts` od Home APIs 1.8 | Jedno urządzenie w UI, wspólne firmware i łączność | Część potrzebuje własnej nazwy i pokoju, a nie każdy model to daje |
| Osobne urządzenia-dzieci | HA child devices (2026.9), Hubitat parent/child, SmartThings `EDGE_CHILD`, Homey sub-devices | Każde gniazdo ma własny pokój, nazwę i automatyzacje | Trzeba spiąć rodzica z dziećmi: kaskadowe usuwanie, firmware tylko u rodzica |
| Osobne, niepowiązane urządzenia | Google przed Home APIs 1.8: panel z 4 przyciskami to 4 urządzenia | Prostota | Użytkownik nie widzi, że to jeden produkt |
| Sufiks w nazwie albo numer DP | Z2M `state_l1`/`state_left`, Homey `onoff.x`, Tuya dpId 1, 2 | Brak dodatkowego poziomu w modelu | Nazwy są niespójne, a automatyczne UI i reguły nie powstają |

**Matter i Z-Wave.** **[DOK]** Matter przewiduje, że node ma kilka endpointów o tej samej funkcji, np. gniazda listwy ([Matter Handbook](https://handbook.buildwithmatter.com/how-it-works/data-model/)). Rodzeństwo z tym samym typem **musi** mieć rozłączne tagi. Przykład ze specyfikacji: włącznik z dwoma klawiszami to endpointy 11 i 12 typu Generic Switch, oznaczone tagami „lewy/jeden” i „prawy/dwa”. Numerów endpointów nie wolno zmieniać ani używać ponownie, także po restarcie ([Matter 1.2 Core §9.2.1–9.2.2, kopia](https://leconiot.com/matter/1.2/index.html)). **[DOK]** W Z-Wave root ma odzwierciedlać endpoint 1. Dlatego zwave-js ukrywa zdublowane wartości i utrzymuje flagi zgodności dla starszych urządzeń, które część funkcji mają tylko na root ([zwave-js: config file format](https://raw.githubusercontent.com/zwave-js/zwave-js/master/docs/config-files/file-format.md)).

**Home Assistant: child devices.** **[DOK]** Home Assistant dodał child devices dopiero w 2026.9. Urządzenie potomne to logiczna część produktu, np. gniazdo listwy. Rodzic trzyma sieć i firmware. Dziecko nie ma producenta, modelu, firmware ani numeru seryjnego. Dziedziczy obszar rodzica, chyba że dostanie własny, i nie może mieć własnych dzieci. Usunięcie rodzica kaskadowo usuwa dzieci. Akcja na rodzicu obejmuje encje dzieci ([HA: Device registry](https://contributors.home-assistant.io/core/integrations/device-registry/)).

**Dyskusja #1414 przed tą zmianą.** Wcześniej jedynym powiązaniem było `via_device`. Używały go tak ESPHome, Shelly, Reolink i Zigbee2MQTT, przez co mieszały się dwa znaczenia: „przez co się łączę” i „czego jestem częścią”. Głosy w dyskusji:

- **[OPINIA]** trzeba rozróżnić kompozycję (gniazdo nie działa poza listwą) od agregacji (czujniki stacji pogodowej działają samodzielnie);
- **[OPINIA]** po usunięciu prefiksu rodzica grożą kolizje `entity_id`;
- **[OPINIA]** w panelu z ponad 40 wyłącznikami potrzebny jest firmware per wyłącznik;
- **[OPINIA]** proponowano osobną klasę „device parts”.

Przed tą zmianą użytkownicy przypisywali encje kanałów do różnych pokoi. Jeden z nich nazwał to tymczasowym hackiem ([HA architecture #1414, 2026-06-17 → 2026-08-10](https://github.com/home-assistant/architecture/discussions/1414)).

**SmartThings i Google.** **[DOK]** SmartThings zaleca kilka komponentów, gdy ta sama capability występuje na osobnych endpointach. Jedna capability nie może pojawić się dwa razy w komponencie ([SmartThings: Device Profiles](https://developer.smartthings.com/docs/devices/device-profiles)). **[OPINIA]** Przyciski modelowane jako komponenty według zgłoszeń nie działały tak, jak oczekiwano, w edytorze automatyzacji ([ST Community — snippet](https://community.smartthings.com/t/st-edge-custom-capability-not-showing/241291)). **[DOK]** Google zmienia teraz wzorzec. Przed Home APIs 1.8 każdy endpoint Matter był osobnym urządzeniem. Od 1.8, po włączeniu flagi `enableMultipartDevices`, urządzenie jest jednym obiektem z zagnieżdżanymi `parts`, dostępnymi po typie lub po tagach semantycznych Matter. Domyślnie nadal zwracana jest wersja płaska ([Google: Multipart devices, 2026-10-23](https://developers.home.google.com/apis/android/device/multipart)).

**Krytyka sufiksów.** **[OPINIA]** Sufiksy w Zigbee2MQTT pochodzą z konwertera, a nie z rdzenia, i są niespójne. Aqara D1 ma `state_left/center/right`, a inne urządzenia `state_l1/l2/l3`. Akcje przycisków różnią się nawet w jednej rodzinie: QBKG25LM ma `left_single`, a QBKG26LM `single_left`. Historycznie moduł dwukanałowy był widoczny jako trzykanałowy (issue #4363). Autor podsumowuje, że sufiks jest etykietą konwertera, a nie dowodem na osobny kanał sprzętowy ([privatehomelab, 2026-08-07](https://privatehomelab.com/zigbee2mqtt-multi-endpoint-devices-entity-naming-explained/)).

**Ten sam model Matter, różne interpretacje.** **[OPINIA]** Listwa Tapo P316M z 6 gniazdami w SmartThings to jedno urządzenie zmapowane na gniazdo 1, a w Apple Home i HA widać wszystkie 6 ([ST Community — snippet](https://community.smartthings.com/t/driver-for-tp-link-tapo-p316m/310364)). **[OPINIA]** Krytyk opisuje Alexę, która czteroprzyciskowy włącznik pokazywała jako cztery ściemniane światła ([futureadmin — snippet, niezweryfikowane](https://futureadmin.substack.com/p/matter-was-supposed-to-fix-the-smart)).

**[OPINIA, implementatorzy]** matter.js czytał `PartsList` zmostkowanego urządzenia jak drzewo. Przez to endpoint lodówki miał dwóch „rodziców”. Według autora poprawki oficjalny skrypt certyfikacyjny TC-SM-1.2 nie przechodzi przykładu z samej specyfikacji ([matter.js PR #4735, 2026-10-12](https://github.com/matter-js/matter.js/pull/4735)). Inne zgłoszenie: Tasmota pomijała Aggregator w `PartsList` root, przez co w matter.js „znikały” endpointy. Opiekun projektu i zgłaszający różnie interpretowali ten sam paragraf specyfikacji ([matter.js #4405, 2026-09-03](https://github.com/matter-js/matter.js/issues/4405)).

**Alexa.** **[DOK]** Alexa pozwala na wiele nazwanych instancji kontrolerów generycznych. Pilot z 3 przyciskami to 3 instancje `SimpleEventSource`. Brak jednak wskazówki, kiedy użyć osobnych endpointów, a kiedy instancji, a kontrolery generyczne nie działają w grupach urządzeń ([Alexa: Generic controllers](https://developer.amazon.com/en-US/docs/alexa/device-apis/generic-controllers.html); [Discovery objects](https://developer.amazon.com/en-US/docs/alexa/device-apis/alexa-discovery-objects.html)).

**Pułapki [DEDUKCJA].**

1. Tożsamością części nie może być nazwa ani sufiks, tylko stały klucz nadany przy dodaniu urządzenia.
2. Trzy relacje trzeba trzymać osobno: „jest częścią”, „łączy się przez” i „to samo urządzenie z innego źródła”. Home Assistant rozdzielił je dopiero w 2026.
3. Część musi mieć własną nazwę i opcjonalnie własny pokój.
4. Wymiana sprzętu musi obsługiwać części. Hubitat Swap Device ich nie obsługuje ([Hubitat: Swap Device — snippet](https://docs2.hubitat.com/user-interface/settings/swap-apps-device)).

### 2.2 Urządzenie mierzące kilka rzeczy — jedno pudełko, kilka funkcji, ale „czego to temperatura?”

| Podejście | Kto tak robi | Plusy | Minusy |
|---|---|---|---|
| Jedno urządzenie z wieloma funkcjami | HA (czujnik z baterią i dwoma odczytami to 1 urządzenie i 3 encje), SmartThings (`main` z kilkoma capabilities), Z2M (płaska lista exposes) | Proste, zgodne z tym, jak widzi to użytkownik | Ta sama wielkość dwa razy (np. temperatura wewnątrz i na zewnątrz) wymaga klucza instancji |
| Osobny endpoint lub usługa na każdą wielkość | Matter (jeden prosty typ aplikacyjny na endpoint), HomeKit (osobne usługi czujników) | Czysta semantyka | Jedno pudełko daje kilka „rzeczy”, a kontrolery różnie je składają |
| Jeden trait z listą czujników | Google `SensorState` | Jeden obiekt | Według praktyków słabe wsparcie w UI |
| Jedna funkcja z kluczem podwartości | Z-Wave Multilevel Sensor z `propertyKey` | Zwięzłość | Definicje typów czujników zmieniają się z wersjami spec, a zmienne powiadomień da się rozpoznać tylko po nazwie ([ValueID](https://raw.githubusercontent.com/zwave-js/zwave-js/master/docs/api/valueid.md)) |

**[DOK]** W Home Assistant czujnik z baterią i dwoma odczytami to jedno urządzenie z trzema encjami. Termostat z czterema przenośnymi czujnikami pokojowymi to już pięć urządzeń, bo czujnik, który można przenieść, jest osobnym urządzeniem ([HA: Device registry](https://contributors.home-assistant.io/core/integrations/device-registry/)). HA odradza też trzymanie często zmiennych wartości w atrybutach, bo każda zmiana trafia do bazy. Lepiej utworzyć osobny sensor ([HA: Sensor](https://contributors.home-assistant.io/core/entities/sensor/)).

**[DOK]** Matter wymaga osobnych endpointów dla czujnika temperatury i czujnika wilgotności ([Matter 1.2 Core §9.2](https://leconiot.com/matter/1.2/index.html)). **[DEDUKCJA]** Czujnik ruchu z pomiarem temperatury i jasności to więc w Matter trzy endpointy. **[DOK]** W HomeKit każda wielkość to osobna charakterystyka, zwykle w osobnej usłudze czujnika ([Apple: Characteristic types](https://developer.apple.com/documentation/homekit/characteristic-types)). W Z-Wave różne typy pomiarów to różne `propertyKey` w jednej CC, a osobne endpointy pojawiają się, gdy urządzenie ma kilka czujników tego samego typu ([zwave-js: ValueID](https://raw.githubusercontent.com/zwave-js/zwave-js/master/docs/api/valueid.md); [MultiChannel](https://raw.githubusercontent.com/zwave-js/zwave-js/master/docs/api/CCs/MultiChannel.md)).

**[DOK]** Google ma trait `SensorState` z listą `sensorStatesSupported`. Gdy czujnik podaje i opis stanu, i liczbę, Google preferuje liczbę ([Google: SensorState](https://developers.home.google.com/cloud-to-cloud/traits/sensorstate)). **[OPINIA]** Praktyka wygląda gorzej. Użytkownicy czujników eWeLink widzieli w Google Home tylko wilgotność, a producent odpowiadał, że Google nie wspiera czujników wielofunkcyjnych ([eWeLink forum — snippet](https://forum.ewelink.cc/t/missing-temperatures-in-google-home/8999)). Projekt openHAB zauważył, że typ SENSOR nie ma UI, a dawne obejście przez typ termostatu sprawiało, że Google raportował urządzenie jako wyłączone ([openhab-google-assistant PR #172 — snippet](https://github.com/openhab/openhab-google-assistant/pull/172)).

**„Czego to temperatura?”.** **[OPINIA, założyciel HA]** Paulus Schoutsen pisał, że `device_class: temperature` jest zbyt ogólny, bo nie mówi, czy to temperatura pokoju, dyszy drukarki 3D czy procesora. Zaproponował dodatkowe pole o roli encji ([HA architecture #1017, 2023-12-14](https://github.com/home-assistant/architecture/discussions/1017)). **[DOK]** Gladys rozwiązuje to typem `probe`: temperatura z sondy zewnętrznej jest celowo pomijana w średniej pokoju ([Gladys constants.js](https://github.com/GladysAssistant/Gladys/blob/master/server/utils/constants.js)). **[DOK]** Homey pozwala tej samej capability wystąpić dwa razy z sufiksem (`measure_temperature.inside` i `.outside`). Dla takich wariantów karty automatyzacji nie generują się jednak same ([Homey SDK: Capabilities](https://apps.developer.homey.app/the-basics/devices/capabilities)).

**Pułapki [DEDUKCJA].**

1. Multisensor przychodzący z Matter jako kilka endpointów trzeba w adapterze złożyć w jedno urządzenie, inaczej użytkownik zobaczy trzy „urządzenia”.
2. Funkcja pomiarowa potrzebuje nie tylko typu wielkości, ale i informacji, *czego* dotyczy pomiar (pokój, sonda, wnętrze urządzenia). Od tego zależą średnie pokoju i automatyzacje.

### 2.3 Sterowanie vs odczyty vs ustawienia vs diagnostyka — trzy osobne pytania, nie jedno

Każda wartość wymaga odpowiedzi na trzy pytania. Platformy odpowiadają na nie różnie.

| Pytanie | Mechanizmy |
|---|---|
| **Kto zmienia wartość** (użytkownik czy urządzenie) | Z2M: bit 2 w `access` ([Exposes](https://www.zigbee2mqtt.io/guide/usage/exposes.html)). Homey: `setable` ([SDK](https://apps.developer.homey.app/the-basics/devices/capabilities)). Alexa: `nonControllable` ([ModeController](https://developer.amazon.com/en-US/docs/alexa/device-apis/alexa-modecontroller.html)). Tuya: tryb `rw`/`ro`/`wr` ([getDpSchema — snippet](https://developer.tuya.com/en/miniapp/solution-panel/ability/common/sdm/api/getDpSchema.md)). OCF: interfejsy `oic.if.a` i `oic.if.s` ([OCF Core](https://openconnectivity.org/specs/OCF_Core_Specification_v2.1.2.pdf)). WoT: `readOnly`/`writeOnly` ([TD 1.1](https://www.w3.org/TR/wot-thing-description11/)). HA: osobne platformy, czyli `sensor` vs `number`/`select`/`switch` ([HA: Sensor](https://contributors.home-assistant.io/core/entities/sensor/)). |
| **Czy da się odczytać na żądanie, czy urządzenie samo raportuje** | Z2M: bity 1 (publikowane) i 4 (`/get`). Alexa: `retrievable` i `proactivelyReported` ([State reporting](https://developer.amazon.com/en-US/docs/alexa/smarthome/state-reporting-for-a-smart-home-skill.html)). Google: flagi `commandOnly…` i `queryOnly…` ([Modes](https://developers.home.google.com/cloud-to-cloud/traits/modes)). |
| **Do czego służy** (główna funkcja, ustawienie czy diagnostyka) | HA: `entity_category` config/diagnostic. Z2M: `category` (config musi być ustawialny, diagnostic tylko do odczytu). ioBroker: role z `.setting.` i `indicator.maintenance.*` ([stateroles](https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/stateroles.md)). openHAB: kanały `advanced` oraz `system.signal-strength` i `system.low-battery` ([Thing XML](https://www.openhab.org/docs/developer/bindings/thing-xml.html)). Homey: settings, store i „maintenance actions”. HomeKit: `isUserInteractive`, ukryte charakterystyki, StatusFault i StatusLowBattery ([HMService](https://developer.apple.com/documentation/homekit/hmservice); [Characteristic types](https://developer.apple.com/documentation/homekit/characteristic-types)). |

**Konfiguracja całkiem poza funkcjami.** **[DOK]** Część systemów wyprowadza ustawienia urządzenia poza model funkcji:

- openHAB: parametry konfiguracji Thing ([Things](https://www.openhab.org/docs/concepts/things.html));
- Hubitat: `preferences` ([Driver Overview](https://docs2.hubitat.com/developer/driver/overview));
- SmartThings: `preferences` profilu ([Device Profiles](https://developer.smartthings.com/docs/devices/device-profiles));
- Shelly Gen2: `GetConfig`/`SetConfig` oddzielone od `GetStatus`, z osobnymi powiadomieniami o zmianie konfiguracji ([Shelly Gen2](https://shelly-api-docs.shelly.cloud/gen2/ComponentsAndServices/));
- Z-Wave: parametry Configuration CC identyfikowane numerem. Ich znaczenie zna dopiero baza plików konfiguracyjnych kluczowana producentem i produktem ([zwave-js config](https://raw.githubusercontent.com/zwave-js/zwave-js/master/docs/config-files/file-format.md)).

**Google: konfiguracja jako sterowanie.** **[DOK]** Google idzie w przeciwną stronę. Ustawienie typu włącz/wyłącz należy do traitu `Toggles`, a wielowartościowe do `Modes`, czyli tymi samymi traitami co sterowanie ([Google: Traits](https://developers.home.google.com/cloud-to-cloud/traits)).

**Matter: uprawnienia zamiast kategorii.** **[DOK]** Matter rozróżnia role wartości przez poziom uprawnień. Zmiana poziomu wentylatora wymaga Operate, a konfiguracja obrotów poszczególnych poziomów w urządzeniu przemysłowym może wymagać Manage. Matter ma też cechy atrybutów, np. Fixed (stała do zmiany firmware) i Changes Omitted (szybkozmienne, niepublikowane jako zmiany). Klastry diagnostyczne trzyma na endpoincie 0 ([Matter 1.2 Core §7.6–7.7](https://leconiot.com/matter/1.2/index.html); [Handbook](https://handbook.buildwithmatter.com/how-it-works/data-model/)). **[DEDUKCJA]** Matter nie ma jawnej flagi „config/diagnostic” na atrybucie. Rozróżnienie wynika z semantyki klastra.

**Opinie praktyków.** **[DOK]** HA wprowadził kategorie w 2021.11. Encje z kategorią są pomijane przy akcjach na cały obszar, domyślnie ukryte przed Google i Alexą i pomijane w automatycznych dashboardach ([HA dev blog, 2021-10-26 — snippet](https://developers.home-assistant.io/blog/2021/10/26/config-entity)). Powodem były zagracone strony urządzeń, na których ważne encje ginęły alfabetycznie wśród mało istotnych sensorów ([home-assistant-guide.com — snippet](https://home-assistant-guide.com/changelog/home-assistant/home-assistant-core-2021-11/home-assistant-entities-are-about-to-become-neater-and-easier-to-use)). **[OPINIA]** Użytkownik nie może zmienić kategorii w UI, ustawia ją integracja ([HA community — snippet](https://community.home-assistant.io/t/change-entity-category/444668)).

**Sprzeczność:** podejście „jedna encja na cechę” ma koszt. Integracja falownika utworzyła tyle encji, że użytkownik trafił na limit 150 urządzeń mostu HomeKit. Inni odpowiadają, że zbędne encje da się wyłączyć, a dzięki kategoriom do asystentów trafia domyślnie tylko encja główna ([HA community — snippet](https://community.home-assistant.io/t/homekit-150-device-issue/607927)).

**Pułapki [DEDUKCJA].**

1. Urządzenie śpiące (bateryjne) nie odpowie na odczyt na żądanie. Z2M oznacza to `access = 1` ([Exposes](https://www.zigbee2mqtt.io/guide/usage/exposes.html)).
2. Ustawienia i diagnostyka nie powinny łapać się na akcje „wyłącz wszystko w salonie” ani trafiać do głosu.
3. Te same dane w dwóch postaciach (sensor i select) to bałagan, który Z2M 2.0 musiał usuwać ([Z2M #24198](https://github.com/Koenkk/zigbee2mqtt/discussions/24198)).

### 2.4 Jednostki i preferencje użytkowników — nikt nie robi tego per osoba

| Podejście | Kto tak robi | Plusy | Minusy |
|---|---|---|---|
| **(a)** Jedna kanoniczna jednostka w kontrakcie, konwersja w kliencie | Google: wszystkie temperatury w komendach i stanach w °C, a `thermostatTemperatureUnit` to tylko jednostka wyświetlania ([TemperatureSetting](https://developers.home.google.com/cloud-to-cloud/traits/temperaturesetting)). Matter/ZCL: jednostka zapisana w typie, temperatura = °C × 100 ([Core §7.18.2.11](https://leconiot.com/matter/1.2/index.html); [ZCL rev 8](https://csa-iot.org/wp-content/uploads/2022/01/07-5123-08-Zigbee-Cluster-Library-1.pdf)). Homey: °C na capability ([measure_temperature.json](https://github.com/athombv/node-homey-lib/blob/master/assets/capability/capabilities/measure_temperature.json)). | Jedna prawda w danych, historia się nie psuje | Każdy klient musi umieć przeliczać |
| **(b)** Jednostka natywna źródła, konwersja w rdzeniu do preferowanej | HA: `native_unit_of_measurement`, system jednostek i nadpisanie per encja ([HA: Sensor](https://contributors.home-assistant.io/core/entities/sensor/)). openHAB: `QuantityType`, locale i metadana `unit` ([UoM](https://www.openhab.org/docs/concepts/units-of-measurement.html)). | Elastyczne, konwersja w jednym miejscu | Preferencja jest per instancja lub encja, nie per osoba |
| **(c)** Jednostka przy każdej wartości, konwersja według ustawień lokalizacji | SmartThings: `unit` w zdarzeniu, konwersja do `temperatureScale` lokalizacji ([ST Community — snippet](https://community.smartthings.com/t/st-edge-temperature-scale-set-for-the-location/231465)). Tuya: `unit` i `scale` per DP ([Function Definition](https://developer.tuya.com/en/docs/iot/Function-Definition?id=Kb4qgfeeshz58)). HomeKit: metadane `units` ([Characteristic Units](https://developer.apple.com/documentation/homekit/characteristic-units)). | Źródło mówi, co wysyła | Źródło może źle oznaczyć jednostkę i dochodzi do podwójnych konwersji |

**[DEDUKCJA]** Wariant (c) okazał się najbardziej podatny na błędy. Udokumentowane przypadki:

- **[OPINIA]** W SmartThings domyślne handlery setpointów Z-Wave zakładały °C, więc 74°F stawało się 74°C, czyli 165°F ([ST Community — snippet](https://community.smartthings.com/t/st-edge-issues-with-temperature-capabilities-on-z-wave-devices/233883)).
- **[OPINIA]** Switchbot Hub 2 wysyłał wartość w °C z etykietą „F” ([ST Community](https://community.smartthings.com/t/wrong-temperature-in-smartthings-from-switchbot-hub-2/290704)).
- **[OPINIA]** W Homey źródło już przeliczało na °F, a Homey przeliczał drugi raz, więc 77°F wyświetlało się jako 171°F ([Homey community — snippet](https://community.homey.app/t/wrong-temperature-values-showing-in-homey-pro/89936)).

**Sprzeczność wewnątrz SmartThings:** inżynier platformy pisał, że idealnie byłaby jedna jednostka per capability, obsługiwana wyłącznie w warstwie prezentacji. Platforma ma jednak `unit` przy każdej wartości, a pomysł, żeby drivery czytały skalę lokalizacji, odrzucono ([ST Community, 2021 — snippet](https://community.smartthings.com/t/st-edge-temperature-scale-set-for-the-location/231465)).

**Pułapka „jednostka w historii”.** **[DOK]** openHAB ostrzega, że zmiana jednostki Itemu może uszkodzić zapisane dane, bo nie ma automatycznej konwersji ([openHAB UoM](https://www.openhab.org/docs/concepts/units-of-measurement.html)). Wersja 4.0 przebudowała jednostki właśnie dlatego, że zmiana jednostki wyświetlania przeciekała do zapisu w bazie, a część zmian wymagała ręcznej interwencji ([openHAB 4.0, 2023-07-23](https://www.openhab.org/blog/2023-07-23-openhab-4-0-release.html)). **[OPINIA]** Po aktualizacji wilgotność pokazywała się jako „0 one” zamiast procentów ([openHAB community — snippet](https://community.openhab.org/t/humidity-items-units-format-changed-after-oh4-upgrade/147130)). **[DOK]** Podpięcie kanału z wymiarem do Itemu bez wymiaru gubi jednostkę: 5 kW i 5 W dają wtedy tę samą liczbę 5.0 ([openHAB UoM](https://www.openhab.org/docs/concepts/units-of-measurement.html)).

**Gdzie żyje preferencja.** **[DOK]** Preferencja jednostek mieszka w różnych miejscach:

- HA: system jednostek instancji (metryczny/US) i nadpisanie per encja ([HA: Sensor](https://contributors.home-assistant.io/core/entities/sensor/));
- openHAB: locale, przy czym system imperialny dostają tylko USA i Liberia ([UoM](https://www.openhab.org/docs/concepts/units-of-measurement.html));
- SmartThings: lokalizacja (dom);
- Google i Matter: urządzenie. Klaster Matter Unit Localization ma atrybut `TemperatureUnit` dla urządzeń, które same wyświetlają wartości, a jego zapis wymaga uprawnienia Manage ([unit-localization-cluster.xml](https://github.com/project-chip/connectedhomeip/blob/master/src/app/zap-templates/zcl/data-model/chip/unit-localization-cluster.xml)).

**[OPINIA]** W Homey °C/°F zależy od lokalizacji huba i nie ma osobnego przełącznika ([Homey community — snippet](https://community.homey.app/t/use-centigrade-for-temperature-units-in-the-united-states-with-homey-pro/85148)). **[DEDUKCJA]** W żadnym znalezionym źródle preferencja nie jest per użytkownik w ramach jednego domu. Przy wymaganiu „różni domownicy, różne jednostki” konwersja musi więc odbywać się w aplikacji, a nie w zapisanym stanie.

**Inne pułapki.**

- **[DOK]** Matter i ZCL zapisują liczby całkowite ze skalą (°C × 100). Natężenie światła w ZCL to nawet wartość logarytmiczna (10 000 × log10(lux) + 1), więc adapter musi przeliczać ([ZCL rev 8](https://csa-iot.org/wp-content/uploads/2022/01/07-5123-08-Zigbee-Cluster-Library-1.pdf)).
- **[DOK]** Tuya trzyma skalę per DP. Przykład z praktyki: temperatura na DP1 dzielona przez 10 ([Z2M #30427 — snippet](https://github.com/Koenkk/zigbee2mqtt/issues/30427)).
- **[DOK]** Precyzja wyświetlania powinna być metadaną, a nie zaokrągleniem stanu. HA `suggested_display_precision` nie zaokrągla zapisanego stanu ([HA: Sensor](https://contributors.home-assistant.io/core/entities/sensor/)). Homey ma `decimals`.
- **[DOK]** Ograniczenia komend to osobna sprawa. Google przyjmuje setpoint z jednym miejscem po przecinku ([TemperatureSetting](https://developers.home.google.com/cloud-to-cloud/traits/temperaturesetting)).
- **[DOK]** HA traktuje `KWh` i `kWh` jako różne jednostki i każe używać stałych zamiast dowolnych stringów ([HA: Sensor](https://contributors.home-assistant.io/core/entities/sensor/)).
- **Luka:** żadna platforma nie dokumentuje reguł zaokrąglania przy konwersji °C↔°F. Matter tylko zaleca zaokrąglanie przy wyświetlaniu ([Core §7.18.2.11](https://leconiot.com/matter/1.2/index.html)).

**Inne preferencje.** **[DOK]** Lokalizacja nazw też jest częścią modelu. Google tłumaczy nazwy trybów przez listy synonimów per język, z obowiązkową wersją angielską ([Google: Modes](https://developers.home.google.com/cloud-to-cloud/traits/modes)). Alexa robi to przez `capabilityResources` z `locale` ([ModeController](https://developer.amazon.com/en-US/docs/alexa/device-apis/alexa-modecontroller.html)).

### 2.5 Funkcje specyficzne dla producenta — wszędzie kończy się na bazie wiedzy per model

**Standardy.** **[DOK]** Matter ma identyfikatory producenta (MEI). Klastry producenta mieszczą się w zakresie 0xFC00–0xFFFE. Producent może też dodać własne atrybuty i komendy do standardowych klastrów ([Matter 1.2 Core §7.19](https://leconiot.com/matter/1.2/index.html)). Zigbee oznacza komendy producenta bitem i kodem producenta, bez żadnej semantyki ([ZCL rev 8 §2.3.3](https://csa-iot.org/wp-content/uploads/2022/01/07-5123-08-Zigbee-Cluster-Library-1.pdf)). **[DOK]** Tuya chowa cały protokół w jednym klastrze 0xEF00 z „datapointami”. Ten sam numer DP znaczy co innego w różnych urządzeniach. Urządzenia często dzielą jeden model ID, więc Zigbee2MQTT rozpoznaje je po nazwie producenta i mapuje każdy DP ręcznie ([Z2M: Tuya](https://www.zigbee2mqtt.io/advanced/support-new-devices/02_support_new_tuya_devices.html)). **[OPINIA]** Pod tym samym `TS0601` może się kryć silnik zasłon, głowica termostatyczna albo multisensor, a nowy wariant producenta potrafi po cichu wypaść ze wsparcia ([privatehomelab](https://privatehomelab.com/tuya-ts0601-zigbee2mqtt-unsupported-device-custom-converter/)).

**Integratorzy ręcznie łatają luki.** **[DOK, implementacja]** Serwer Matter w HA ma ręcznie zdefiniowane klastry Eve, Inovelli, Neo, Heiman i ThirdReality. Energia z klastra Eve jest odczytywana tylko wtedy, gdy brak standardowego pomiaru ([python-matter-server](https://github.com/home-assistant-libs/python-matter-server/blob/main/matter_server/common/custom_clusters.py)). **[DOK]** Pomiar energii dla dowolnego urządzenia wszedł do Matter dopiero w wersji 1.3 w maju 2024 ([CSA: Matter 1.3 — snippet](https://csa-iot.org/newsroom/matter-1-3-specification-released)).

**Ekosystemy.**

- **[DOK]** SmartThings ma custom capabilities w przestrzeni nazw konta. Wymagają one osobnej prezentacji i są wykluczone z certyfikacji „Works with SmartThings” ([Custom Capabilities](https://developer.smartthings.com/docs/devices/capabilities/custom-capabilities)). **[OPINIA]** Deweloperzy opisują ciche awarie: capability przechodzi walidację, a w aplikacji nic się nie wyświetla. Do tego dochodzi cache prezentacji, który czasem wymaga usunięcia i ponownego dodania urządzenia ([ST Community — snippet](https://community.smartthings.com/t/st-edge-custom-capability-not-showing/241291)). Zmiany docierają do hubów z opóźnieniem, a rada brzmi: odczekać 2 godziny i zrestartować hub ([ST Community](https://community.smartthings.com/t/when-modified-custom-capabilities-are-updated-on-the-hub/245005)).
- **[DOK]** HomeKit pozwala na własne charakterystyki i usługi, ale według HAP-NodeJS Siri z nimi prawdopodobnie nie zadziała ([HAP-NodeJS](https://developers.homebridge.io/HAP-NodeJS/classes/Service.html)). **[OPINIA]** Aplikacja Home ich nie pokazuje, a aplikacja Eve tak ([homebridge-homeconnect #177 — snippet](https://github.com/thoukydides/homebridge-homeconnect/discussions/177)). **[DOK]** Nowość w iOS 27: `HMAccessory.ManufacturerFeature`, czyli systemowo rysowany interfejs dla funkcji zadeklarowanych przez producenta ([Apple](https://developer.apple.com/documentation/homekit/hmaccessory/manufacturerfeature)).
- **[DOK]** Google nie ma własnych traitów. Funkcje spoza schematu mapuje się na `Modes` i `Toggles` z własnymi nazwami ([Google: Traits](https://developers.home.google.com/cloud-to-cloud/traits)). Sam Google rozszerza Matter własnymi rozszerzeniami, np. `ExtendedFanControl` ([Home APIs data model](https://developers.home.google.com/apis/android/data-model)).
- **[DOK]** Alexa ma kontrolery generyczne (Mode, Range, Toggle), które przez `semantics` mapują frazy typu „otwórz/zamknij” na komendy ([Generic controllers](https://developer.amazon.com/en-US/docs/alexa/device-apis/generic-controllers.html)). Od lipca 2026 działa też podgląd „Smart Home AI Toolkit” do własnych capabilities ([What's new](https://developer.amazon.com/docs/alexaplus/smarthome/whats-new)).

**Rozjazd standardu z rzeczywistością w Tuya.** **[DOK]** Tuya sama przyznaje, że standardowy zestaw instrukcji nie jest w pełni zgodny z faktyczną definicją funkcji produktu ([Standard Instruction Set, 2024-09-19](https://developer.tuya.com/en/docs/iot/standarddescription?id=K9i5ql6waswzq)). **[OPINIA]** Integracje firm trzecich czytają tylko funkcje standardowe. Produkt z pustą sekcją standardową nie daje żadnych encji, a obejściem jest przełączenie projektu na tryb „DP Instruction”, który odsłania surowe DP ([KinCony — snippet](https://www.kincony.com/forum/showthread.php?pid=25297); [HA core #116023 — snippet](https://github.com/home-assistant/core/issues/116023)).

**[DEDUKCJA] Wniosek.** Wszędzie powtarza się układ dwupoziomowy: standardowy słownik plus wyjście awaryjne. Wyjście awaryjne działa tylko wtedy, gdy aplikacja potrafi je narysować bez znajomości źródła. Wystarczy typ generyczny z jednostką, zakresem, listą wartości, dostępem i kategorią. Takie są typy generyczne Z2M ([Exposes](https://www.zigbee2mqtt.io/guide/usage/exposes.html)) i API integracji zewnętrznych w Gladys, gdzie UI generuje sam Gladys ([Gladys 4.84 — snippet](https://gladysassistant.com/blog/gladys-4-84-external-integrations/)). Bez tego funkcje producenta znikają, jak w aplikacji Home.

### 2.6 Rozwój modelu bez psucia istniejących urządzeń i aplikacji — rewizje tylko addytywne i odczyt „co naprawdę umiesz”

| Mechanizm | Kto | Co pokazuje praktyka |
|---|---|---|
| Rewizja funkcji, tylko dodawanie, odkrywanie obsługiwanych cech | Matter: `ClusterRevision`, zasada „tylko rozszerzać, nie modyfikować”, `FeatureMap`, `AttributeList`, `AcceptedCommandList` ([Core §7.10, §7.13](https://leconiot.com/matter/1.2/index.html)). ZCL: `ClusterRevision` od ZCL6 i klastry pochodne ([ZCL rev 8](https://csa-iot.org/wp-content/uploads/2022/01/07-5123-08-Zigbee-Cluster-Library-1.pdf)). | Dojrzałe na poziomie klastra, ale kontroler znający starszą wersję ignoruje nowe elementy [DEDUKCJA] |
| Wersja funkcji i cykl życia | SmartThings: `version` oraz status proposed/live/deprecated/dead ([SDK capabilities.ts](https://github.com/SmartThingsCommunity/smartthings-core-sdk/blob/main/src/endpoint/capabilities.ts)). Alexa: `version` interfejsu ([Discovery objects](https://developer.amazon.com/en-US/docs/alexa/device-apis/alexa-discovery-objects.html)). | **[OPINIA]** Pracownik ST: wersjonowanie capabilities „nie jest jeszcze wspierane”, CLI zawsze generuje wersję 1, a przy zmianie łamiącej tworzy się nową capability pod nową nazwą ([ST Community](https://community.smartthings.com/t/how-to-update-a-capabilitys-version/230050)) |
| Bez numerów, tylko deprecjacja | Google: ColorSpectrum i ColorTemperature zastąpione przez ColorSetting, lista trybów zmieniona ze stringa na tablicę ([Traits](https://developers.home.google.com/cloud-to-cloud/traits); [TemperatureSetting](https://developers.home.google.com/cloud-to-cloud/traits/temperaturesetting)) | Nowości oznaczane jako „Experimental” i włączane opcjonalnie ([Multipart](https://developers.home.google.com/apis/android/device/multipart)) |
| Migracje z datą wygaśnięcia | HA: deprecjacja około roku (zmiany z 2026.8 mają wsparcie do 2027.8, integracje zewnętrzne do 2027.10) ([HA blog 2026-07-21](https://developers.home-assistant.io/blog/2026/07/21/device-registry-single-config-entry); [2026-09-15](https://developers.home-assistant.io/blog/2026/09/15/device-entry-config-entries-deprecation)). HA config entries: major/minor, gdzie minor to tylko dodatki, które stary kod może zignorować ([Config entries](https://contributors.home-assistant.io/core/integrations/config-entries/)). openHAB: `thingTypeVersion` z instrukcjami aktualizacji od 4.0 ([Thing XML](https://www.openhab.org/docs/developer/bindings/thing-xml.html)). | Przed openHAB 4.0 zmiana bindingu często wymagała usunięcia i ponownego dodania Thing z linkami ([openHAB 4.0](https://www.openhab.org/blog/2023-07-23-openhab-4-0-release.html)) |
| Wydanie łamiące z flagami „legacy” | Z2M 2.0 z opcją `legacy_action_sensor`. Definicja urządzenia ma `version`, a zmiana patch wymusza ponowne `configure` ([#24198](https://github.com/Koenkk/zigbee2mqtt/discussions/24198); [types.ts](https://raw.githubusercontent.com/Koenkk/zigbee-herdsman-converters/master/src/lib/types.ts)) | Część użytkowników po automatycznej aktualizacji straciła encje ([HA community — snippet](https://community.home-assistant.io/t/zigbee2mqtt-update-concerns/822722)) |

**Co psuje automatyzacje.** **[DOK]** Homey ostrzega, że dodanie `getable: false` do istniejącego drivera psuje automatyzacje użytkowników ([Homey SDK](https://apps.developer.homey.app/the-basics/devices/capabilities)). **[DOK]** Matter sam przyznaje, że rosnąca liczba elementów opcjonalnych może obniżać interoperacyjność ([Core §7.10.2](https://leconiot.com/matter/1.2/index.html)). **[OPINIA]** Kontrolery wdrażają nowe typy z dużym opóźnieniem. Odkurzacze są w Matter od wersji 1.2 (październik 2023), a w 2025 część platform nadal ich nie obsługiwała ([matter-smarthome.de — snippet](https://matter-smarthome.de/en/products/what-the-vacuum-robots-in-ios-18-reveal-about-matter/)). Według Heise wdrożenie nowych funkcji może zająć do roku ([heise.de, XI 2024 — snippet](https://heise.de/-10007862)). **[OPINIA]** Przy SmartThings zdarzało się, że nowa wartość enum była widoczna w UI, ale nieużywalna ([ST Community](https://community.smartthings.com/t/st-edge-custom-presentation-versioning-issues/239847)).

**Funkcje zależne od firmware.** **[DOK]** Ewolucja dzieje się też po stronie urządzeń. Hue zastąpiło pole `last_event` przycisku nowym `button_report`, którego nie ma na starszym firmware, więc biblioteka obsługuje oba warianty ([aiohue: button.py](https://github.com/home-assistant-libs/aiohue/blob/main/aiohue/v2/models/button.py)). Z2M generuje listę funkcji funkcją zależną od urządzenia i opcji, więc konsument musi ją czytać w czasie działania ([types.ts](https://raw.githubusercontent.com/Koenkk/zigbee-herdsman-converters/master/src/lib/types.ts)).

**Migracje są jednokierunkowe.** **[DOK]** W HA wpis konfiguracji z nowszą wersją major nie uruchomi się na starszym kodzie, a cofnięcie wersji wymaga przywrócenia backupu ([Config entries](https://contributors.home-assistant.io/core/integrations/config-entries/)). **[OPINIA]** Bazy historii (recorder) też nie da się cofnąć ([HA community](https://community.home-assistant.io/t/can-i-downgrade-from-2023-4-x/557220)).

**Pułapki [DEDUKCJA].**

1. Klient (aplikacja, chmura) musi tolerować nieznane pola i wartości enumów, bo hub i aplikacja będą miały różne wersje.
2. Model powinien zapisywać, które cechy dane urządzenie faktycznie wspiera, zamiast zakładać pełną funkcję.
3. Zmiana nazwy pola bez aliasu i okresu przejściowego to najprostsza droga do zepsucia automatyzacji.

### 2.7 Stan vs polecenia vs zdarzenia chwilowe — kliknięcie to nie stan

**Trzy reprezentacje zdarzeń chwilowych.** **[DEDUKCJA]** W praktyce działają trzy:

1. **Ostatnie zdarzenie jako stan z czasem.** Tak działa HA event entity, Hue `button_report` i kanały `*-last-updated` w openHAB. Dobrze się synchronizuje i odtwarza po restarcie, ale gubi zdarzenia przy szybkich seriach.
2. **Dziennik zdarzeń z licznikiem.** Tak działają eventy Matter. Pozwala dogonić zaległości, ale wymaga przechowywania.
3. **Pseudo-stan.** Tak działał stary `sensor.*_action` w Z2M, dziś wycofywany. Myli stan z wydarzeniem i nie wyzwala automatyzacji, gdy ta sama wartość się powtórzy.

Źródła dla każdej z trzech reprezentacji są w tabeli poniżej.

| Podejście | Kto | Uwagi |
|---|---|---|
| Osobny typ „zdarzenie” | Matter: eventy z licznikiem, czasem i priorytetem. Klaster Switch ma InitialPress, LongPress, ShortRelease, LongRelease i MultiPressComplete ([Google: Matter primer](https://developers.home.google.com/matter/primer/device-data-model); [SwitchTrait](https://developers.home.google.com/reference/kotlin/com/google/home/matter/standard/SwitchTrait)). HA: encja `event` ([Event entity](https://contributors.home-assistant.io/core/entities/event/)). openHAB: kanały trigger z typami `system.button` i `system.rawbutton` ([Thing XML](https://www.openhab.org/docs/developer/bindings/thing-xml.html)). Alexa: `DoorbellEventSource` i `SimpleEventSource` ([Doorbell](https://developer.amazon.com/en-US/docs/alexa/device-apis/alexa-doorbelleventsource.html)). HomeKit: `InputEvent` ([Apple](https://developer.apple.com/documentation/homekit/hmcharacteristictypeinputevent)). Google: osobny kanał powiadomień z `eventId` ([Notifications](https://developers.home.google.com/cloud-to-cloud/integration/notifications)). Tuya: eventy niecache'owane ([Things Data Model](https://developer.tuya.com/en/docs/iot/device_model?id=Kbt4gcmizz8f4)). Z-Wave: zdarzenie „value notification” dla wartości bezstanowych ([zwave-js Node](https://raw.githubusercontent.com/zwave-js/zwave-js/master/docs/api/node.md)). | Ograniczenia: Alexa przyjmuje kolejne zdarzenie dzwonka najwcześniej po 30 s. Google wymaga zgody użytkownika na powiadomienia. HomeKit nie ma wartości do wyświetlenia. |
| Zdarzenie jako atrybut stanu | Z2M: `action` w obiekcie stanu ([MQTT topics](https://www.zigbee2mqtt.io/guide/usage/mqtt_topics_and_messages.html)). Hubitat: `pushed` = numer przycisku ([Capability List](https://docs2.hubitat.com/en/developer/driver/capability-list)). SmartThings: atrybut `button` | Powtórzenie tej samej wartości „znika”. Potrzebne są obejścia: `isStateChange` w Hubitat ([community — snippet](https://community.hubitat.com/t/mqtt-imported-push-button-doesnt-trigger-pushable-events/165156)) i `state_change: true` w SmartThings, nazwana na forum flagą nieudokumentowaną, ale krytyczną ([ST Community — snippet](https://community.smartthings.com/t/device-event-button-works-only-once/252098)) |
| Przycisk jako stan „tylko zapis” z potwierdzeniem | ioBroker: rola `button` z `read=false`, a adapter potwierdza zdarzenie flagą `ack` ([stateroles](https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/stateroles.md)) | — |

**Szczegóły HA.** **[DOK]** Stan encji `event` to znacznik czasu ostatniego zdarzenia, a typ niesie atrybut `event_type`. Lista typów jest zamknięta, a wywołanie spoza listy kończy się błędem. Standardowe typy przycisków (`PRESS_START`, `PRESS_END`, `LONG_PRESS_START`, `LONG_PRESS_END`, `MULTI_PRESS_ONGOING`, `MULTI_PRESS_END`) mają pozwolić na jedną automatyzację dla wielu integracji. Dzwonek musi obsługiwać typ `RING`, a od HA 2027.4 brak tej obsługi przestanie działać. Dwa zdarzenia w tej samej milisekundzie są rozsuwane o 1 ms. Gdy warunek trwa (np. ruch, który gaśnie po minucie), lepszy jest `binary_sensor`. Dla przełącznika góra/dół zalecana jest jedna encja na kierunek ([HA: Event entity](https://contributors.home-assistant.io/core/entities/event/)).

**Szczegóły zwave-js.** **[DOK]** zwave-js nie zapisuje wartości bezstanowych do bazy wartości. Celowo, żeby odtworzenie stanu z cache nie wyzwalało automatyzacji ([zwave-js Node](https://raw.githubusercontent.com/zwave-js/zwave-js/master/docs/api/node.md)).

**Migracja w Z2M.** **[DOK/OPINIA]** Z2M 2.0 domyślnie wyłączył encje `sensor.*_action` i zalecił wyzwalacze MQTT albo encje `event` ([#24198](https://github.com/Koenkk/zigbee2mqtt/discussions/24198)). Użytkownicy opisywali przejście jako zmianę łamiącą dla wielu automatyzacji. Encje event były w HA jeszcze „eksperymentalne” ([HA community](https://community.home-assistant.io/t/using-the-new-action-events-in-zigbee2mqtt-2-0/821709)).

**Polecenie vs potwierdzony stan.** **[DOK]** Tu też jest kilka szkół:

- openHAB rozdziela komendę i aktualizację stanu jako osobne zdarzenia ([openHAB Concepts](https://www.openhab.org/docs/concepts/)). Domyślnie przewiduje stan po komendzie (`autoupdate`), ale można kazać czekać na potwierdzenie ([Items](https://www.openhab.org/docs/configuration/items.html#profiles)).
- Z2M domyślnie aktualizuje stan optymistycznie, zanim urządzenie potwierdzi. Jeśli komenda się nie uda, stan się nie zmienia ([Devices & Groups](https://www.zigbee2mqtt.io/guide/configuration/devices-groups.html)).
- HA ma `assumed_state` dla urządzeń, które nie raportują stanu. Pokazuje wtedy dwa przyciski zamiast przełącznika ([Entity class](https://contributors.home-assistant.io/core/entities/entity-class/)).
- ioBroker ma flagę `ack` na każdej wartości: według konwencji `ack=false` to polecenie, a `ack=true` to stan potwierdzony ([objectsschema](https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/objectsschema.md); [forum — snippet](https://forum.iobroker.net/topic/9707/state-value/6)).
- HomeKit ma pary Current/Target, np. CurrentPosition i TargetPosition ([Characteristic types](https://developer.apple.com/documentation/homekit/characteristic-types)). ioBroker ma stany SET i ACTUAL ([type-detector](https://github.com/ioBroker/ioBroker.type-detector/blob/master/DEVICES.md)).
- Alexa po komendzie wysyła i odpowiedź, i raport zmiany. Pole `timeOfSample` ma oznaczać chwilę zmiany na urządzeniu, nie wysyłki, a `cause` mówi, co ją wywołało, np. interakcja fizyczna ([State reporting](https://developer.amazon.com/en-US/docs/alexa/smarthome/state-reporting-for-a-smart-home-skill.html)).

**Mylące nazwy.** **[DOK]** W Homey capability `button` to polecenie wysyłane **do** urządzenia, a nie zdarzenie **z** urządzenia ([button.json](https://github.com/athombv/node-homey-lib/blob/master/assets/capability/capabilities/button.json)). **[DEDUKCJA]** Na liście systemowych capabilities Homey nie ma typu „zdarzenie przychodzące”.

**Pułapki [DEDUKCJA].**

1. Odtworzenie stanu po restarcie huba nie może wyzwalać automatyzacji „naciśnięto przycisk”.
2. Aplikacja niezależna od źródła musi wiedzieć, czy wartość jest potwierdzona i kiedy ją zmierzono.
3. Wartość pośrednia (żaluzja w ruchu) wymaga osobnego celu i stanu bieżącego.

### 2.8 Dostępność i nieaktualne dane — „brak wartości” to nie „brak łączności”

**Poziom, na którym trzyma się dostępność.** **[DOK]**

| Poziom | Kto | Szczegóły |
|---|---|---|
| Per funkcja | HA: `available` na każdej encji, `unavailable` vs `unknown` ([Entity class](https://contributors.home-assistant.io/core/entities/entity-class/); [State objects](https://www.home-assistant.io/docs/configuration/state_object/)) | `unknown`: encja osiągalna, ale bez wartości |
| Per urządzenie z przyczyną | openHAB: status Thing ze szczegółami COMMUNICATION_ERROR, BRIDGE_OFFLINE, FIRMWARE_UPDATING, GONE; przy OFFLINE komendy mogą nadal wychodzić ([Things](https://www.openhab.org/docs/concepts/things.html)). Alexa: `EndpointHealth` z polem `reason` ([EndpointHealth](https://developer.amazon.com/en-US/docs/alexa/device-apis/alexa-endpointhealth.html)). Hue: `connected`, `disconnected`, `connectivity_issue`, `unidirectional_incoming` ([aiohue](https://github.com/home-assistant-libs/aiohue/blob/main/aiohue/v2/models/zigbee_connectivity.py)) | openHAB: Item startuje jako `NULL`, a binding ustawia `UNDEF` po utracie łączności ([Items](https://www.openhab.org/docs/configuration/items.html#profiles)) |
| Per urządzenie, osobno od funkcji | SmartThings: `DeviceHealth` z `lastUpdatedDate` ([SDK](https://github.com/SmartThingsCommunity/smartthings-core-sdk/blob/main/src/endpoint/devices.ts)). HomeKit: `isReachable` ([HMAccessory](https://developer.apple.com/documentation/homekit/hmaccessory)). Homey: `setUnavailable()` blokuje capabilities i automatyzacje ([Devices](https://apps.developer.homey.app/the-basics/devices)). Matter: `Reachable` i zdarzenie `ReachableChanged` ([basic-information](https://github.com/project-chip/connectedhomeip/blob/master/src/app/zap-templates/zcl/data-model/chip/basic-information-cluster.xml)) | **[OPINIA]** SmartThings próbował modelować zdrowie jako capability `healthCheck` i od tego odszedł ([ST Community](https://community.smartthings.com/t/healthcheck-in-edge-driver/230592)) |
| Per wartość, kod jakości | ioBroker: `q` (0x02 brak połączenia, wartości zastępcze, błąd czujnika) ([objectsschema](https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/objectsschema.md)) | — |

**Świeżość danych.** **[DOK]** HA ma trzy znaczniki czasu: `last_changed`, `last_updated` i `last_reported`. Ten ostatni aktualizuje się przy każdym raporcie, także bez zmiany wartości. Integracje typu MQTT nie aktualizują go przy tej samej wartości, chyba że włączono wymuszenie ([State objects](https://www.home-assistant.io/docs/configuration/state_object/)). **[DOK]** Gdy urządzenie jest nieosiągalne, a wartości są w cache, Alexa zwraca je z oznaczeniem `UNREACHABLE`. Gdy cache brak, zwraca błąd ([State reporting](https://developer.amazon.com/en-US/docs/alexa/smarthome/state-reporting-for-a-smart-home-skill.html)). **[DOK]** Google: SYNC nie mówi nic o osiągalności, dopiero QUERY zwraca `online` ([SYNC](https://developers.home.google.com/cloud-to-cloud/intents/sync); [QUERY](https://developers.home.google.com/cloud-to-cloud/intents/query)).

**Urządzenia bateryjne.** **[DOK]** Dostępność w Z2M jest domyślnie wyłączona. Urządzenie zasilane z sieci musi się odezwać co 10 minut, inaczej jest pingowane. Urządzenie bateryjne nie da się pingować, więc staje się offline po 25 godzinach ciszy. Liczniki czasu przeżywają restart. Grupa jest dostępna, jeśli dostępny jest choć jeden członek. Pingi obciążają koordynator ([Z2M: Device availability](https://www.zigbee2mqtt.io/guide/configuration/device-availability.html)). **[DOK]** Matter ma dla urządzeń usypianych profil LIT z protokołem Check-In: klient z oczekującymi komendami musi zmieścić się w oknie, w którym urządzenie nasłuchuje ([Nordic: low power](https://nrfconnectdocs.nordicsemi.com/addons/ncs-matter/latest/matter/getting_started/low_power_configuration.html)).

**Opinie praktyków.** **[OPINIA]** W SmartThings o online/offline urządzeń Zigbee i Z-Wave decyduje hub na podstawie ruchu radiowego. Bateryjne urządzenia Tuya bywały oznaczane jako offline, bo nie odpowiadają na ping ([ST Community](https://community.smartthings.com/t/healthcheck-in-edge-driver/230592)). Żarówka była oznaczana jako offline dopiero około 20 minut po odłączeniu zasilania ([ST Community, 2022 — snippet](https://community.smartthings.com/t/smartthings-edge-issue-with-the-device-health-zigbee/241789)). Webhook ze zmianą zdrowia urządzenia bywał niedostarczany ([ST Community](https://community.smartthings.com/t/send-device-health-info-through-webhook-endpoint/254129)).

**Pułapki [DEDUKCJA].**

1. Przy wielu źródłach trzeba osobno modelować trzy rzeczy: niedostępność mostka lub źródła (np. Zigbee2MQTT nie działa), niedostępność urządzenia i brak wartości. openHAB ma na to osobny status BRIDGE_OFFLINE.
2. Dla urządzeń bateryjnych lepsze jest „ostatnia znana wartość + jej wiek” niż pusty stan.
3. Wartość `null` z urządzenia (np. nullable w Matter) to coś innego niż 0 i coś innego niż „niedostępne”.

---

← [06a-research-przeglad-platform](06a-research-przeglad-platform.md) · [06c-research-trudne-przypadki-2](06c-research-trudne-przypadki-2.md) →

# Research: model danych urządzeń — trudne przypadki 2.9–2.16

Spisane 2026-10-27. Źródło: research internetowy (Claude); notatki źródłowe w `research_notes/Model danych urządzeń smart home/`.
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).
To jest część 3 z 5 (rozdział 2.9–2.16) jednego raportu. Rozdziały odwołują się do siebie numerami (np. „rozdział 2.4”).

---

## 2. Trudne przypadki — ciąg dalszy

### 2.9 Tożsamość przy ponownym parowaniu i wymianie — potrzebna warstwa pośrednia

**Trzy warstwy identyfikatorów.** **[DEDUKCJA]** Spotyka się trzy warstwy. Wymiana urządzenia jest łatwa tylko wtedy, gdy automatyzacje wskazują warstwę 2 lub 3 i istnieje operacja „przepnij nowy sprzęt do starego rekordu”.

| Warstwa | Przykłady | Kiedy się zmienia |
|---|---|---|
| 1. Sprzętowa, zależna od protokołu | IEEE w Z2M ([Devices & Groups](https://www.zigbee2mqtt.io/guide/configuration/devices-groups.html)), MAC, Matter `UniqueID`, numer seryjny | Przy wymianie sztuki. Matter `UniqueID` zmienia się także po resecie fabrycznym ([Google: dedup, 2023-04-18](https://developers.home.google.com/matter/device-deduplication)). |
| 2. Rekord platformy | HA `device_id`, rekord Hubitat, `resourceId` w Hue | Przy usunięciu i ponownym dodaniu urządzenia (przykład SmartThings niżej) |
| 3. Logiczna funkcja, do której odwołują się UI i automatyzacje | HA `entity_id`, Item w openHAB, alias w ioBroker | Tylko wtedy, gdy zmieni ją użytkownik |

**Reguły HA.** **[DOK]** `unique_id` nie może się zmieniać. Dopuszczalne źródła to: numer seryjny, MAC z API urządzenia (nigdy z tablicy ARP), identyfikator nadrukowany albo zapisany w firmware, stała lokalizacja, a w ostateczności ID wpisu konfiguracji. Niedopuszczalne są: IP, hostname, URL, nazwa, e-mail i nazwa użytkownika. Zmiana `unique_id` oznacza nową encję i utratę ustawień użytkownika ([HA: Entity registry](https://contributors.home-assistant.io/core/entities/registry/)). **[DOK]** Homey ma podobne reguły: obiekt `data` ustawiony przy parowaniu identyfikuje urządzenie i nie może się zmienić. MAC się nadaje, IP nie ([Homey: Devices](https://apps.developer.homey.app/the-basics/devices)). **[DOK]** openHAB ma „representation property”. Wyniki wykrywania z tą samą wartością co istniejący Thing są ignorowane, także gdy urządzenie znalazły dwa mechanizmy ([Thing XML](https://www.openhab.org/docs/developer/bindings/thing-xml.html)). **[OPINIA, zgłoszenie patentowe Google]** W Matter jedno urządzenie ma inny Node ID w każdym ekosystemie, więc Node ID nie identyfikuje sprzętu ([EP4523400A1](https://patents.google.com/patent/EP4523400)).

**Mechanizmy wymiany.**

- **[DOK]** Hubitat „Swap Device” przepina wszystkie aplikacje ze starego urządzenia na nowe, ale nie obsługuje urządzeń potomnych ([Hubitat — snippet](https://docs2.hubitat.com/user-interface/settings/swap-apps-device)). **[OPINIA]** „Replace” dla Z-Wave potrafi zostawić „ducha” starego węzła ([Hubitat community — snippet](https://community.hubitat.com/t/replace-failed-node-feature/63777)).
- **[DOK]** ioBroker zaleca aliasy właśnie z myślą o wymianie: przy zmianie urządzenia zmienia się ID tylko w aliasie ([aliases.md](https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/aliases.md)).
- **[DOK]** W openHAB Item jest oddzielony od Thing linkiem, więc wystarczy przepiąć linki ([openHAB Concepts](https://www.openhab.org/docs/concepts/)).
- **[OPINIA]** HA nie ma funkcji „wymień urządzenie”. Społeczność radzi odwoływać się w automatyzacjach do encji, a nie do urządzeń, i przy wymianie przenieść stary `entity_id` na nową encję ([HA community](https://community.home-assistant.io/t/add-a-method-of-replacing-devices); [Does device_id matter?](https://community.home-assistant.io/t/does-device-id-matter/194648)). Powstały nawet narzędzia do szukania „zgubionych” encji ([Lost Entity Finder](https://community.home-assistant.io/t/lost-entity-finder/1012591)).

**Sprzeczność (Homey):** pracownik Athom twierdził, że przycisk „repair” przy ponownym parowaniu naprawia też automatyzacje. Użytkownicy po migracji zgłaszali, że nie zawsze działa, i jako obejście opakowywali każde urządzenie w urządzenie-grupę, w której podmienia się członka ([Homey community](https://community.homey.app/t/how-can-i-exchange-a-defect-zwave-device-with-a-new-one/88456.md); [Homey community](https://community.homey.app/t/om-naar-homey-2023-pro-maar-alle-zigbee-devices-offline-help/86124)).

**Koszt złej tożsamości.** **[OPINIA]** Przy migracji SmartThings z Groovy na Edge ręczna ścieżka „usuń i dodaj ponownie” tworzyła nowy rekord urządzenia. Przestawały wtedy działać reguły, automatyzacje i dashboardy ([SharpTools — snippet](https://community.sharptools.io/t/smartthings-groovy-to-edge-drivers-change-and-impact/9162)). **[DOK projektu]** Most HA → Matter musiał ustabilizować numery urządzeń między restartami, bo kontrolery gubiły grupy i rutyny ([home-assistant-matter-hub — snippet](https://github.com/RiDDiX/home-assistant-matter-hub)). **[OPINIA]** W Hue v1 światła i czujniki miały osobne numeracje, więc mogły mieć ten sam numer. Przy przejściu na v2 dawało to duplikaty, a zasoby v2 dostały pole `id_v1` wiążące je ze starym ID ([openHAB CLIP 2, str. 24](https://community.openhab.org/t/philips-hue-clip-2-api-v2-discussion-thread/142111?page=24)). **[OPINIA]** „Pamięć” rejestru HA ma też ciemną stronę: przywracał stare ustawienia encji po usunięciu urządzenia, co dawało niespójne `entity_id` ([HA community, 2026-09](https://community.home-assistant.io/t/new-entity-id-naming-and-sub-devices-should-entiies-use-sub-device-name/1024233)).

**Pułapki [DEDUKCJA].**

1. Żaden identyfikator sprzętowy nie nadaje się na klucz, do którego odwołują się automatyzacje.
2. Ciągłość historii przy wymianie to osobna decyzja. W HA statystyki długoterminowe są na zawsze przypięte do ID ([HA community](https://community.home-assistant.io/t/add-a-method-of-replacing-devices)).
3. Członkostwo w natywnej grupie Zigbee jest zapisane w urządzeniu, więc po wymianie trzeba je odtworzyć ([Z2M: Groups](https://www.zigbee2mqtt.io/guide/usage/groups.html)).

### 2.10 Pokoje, grupy, strefy — oddziel „gdzie jest” od „czym razem sterować”

**Hierarchie przestrzeni.** **[DOK]**

| System | Struktura | Przynależność |
|---|---|---|
| HA | Dom → piętra (grupują obszary, nie urządzenia) → obszar; etykiety niezależne od miejsca | Urządzenie ma obszar, encja może go nadpisać ([HA: Areas](https://www.home-assistant.io/docs/organizing/areas/)) |
| HomeKit | Dom → pokoje → strefy; pokój może być w wielu strefach | Akcesorium w jednym pokoju; ServiceGroups grupują usługi ([HMHome](https://developer.apple.com/documentation/homekit/hmhome); [HMZone](https://developer.apple.com/documentation/homekit/hmzone.md)) |
| Google | Structure → Room → Device; `DeviceGroup` jako kolekcja użytkownika | W Cloud-to-cloud `roomHint` to tylko podpowiedź ([Home APIs](https://developers.home.google.com/apis/android/data-model); [SYNC](https://developers.home.google.com/cloud-to-cloud/intents/sync)) |
| SmartThings / Gladys | Lokalizacja → pokój | Jeden `roomId` / jeden `room_id` ([SDK](https://github.com/SmartThingsCommunity/smartthings-core-sdk/blob/main/src/endpoint/devices.ts); [Gladys](https://github.com/GladysAssistant/Gladys/blob/master/server/models/device.js)) |
| Alexa | Brak pola pokoju w endpoincie | Grupy po stronie Alexy ([Discovery objects](https://developer.amazon.com/en-US/docs/alexa/device-apis/alexa-discovery-objects.html)) |
| openHAB | Location → Equipment → Point, każdy element ma najwyżej jednego rodzica | Jedno Equipment może łączyć funkcje z kilku Things ([Semantic model](https://www.openhab.org/docs/tutorial/model.html)) |
| ioBroker | `enum.rooms` i `enum.functions` | Punkt może należeć do pokoju i funkcji naraz ([enums.md](https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/admin/enums.md)) |
| Hue v2 | Room (dzieci to tylko urządzenia), zone, grouped_light, „super zone” | Pokój steruje się przez powiązane grouped_light ([aiohue room](https://github.com/home-assistant-libs/aiohue/blob/main/aiohue/v2/models/room.py); [openHAB Hue v2](https://www.openhab.org/addons/bindings/hue/doc/readme_v2.html)) |

**Po co HA dodał piętra i etykiety.** **[DOK]** HA dodał piętra i etykiety w wersji 2024.4, bo użytkownicy nadużywali obszarów do grupowania niefizycznego, np. „Dekoracje świąteczne” ([HA 2024.4](https://www.home-assistant.io/blog/2024/04/03/release-20244/)). **[OPINIA]** Ograniczenie „wszystko tylko w jednym obszarze” wraca od lat jako prośba o zmianę ([HA community — snippet](https://community.home-assistant.io/t/areas-should-be-improved/211047)).

**Sprzeczność:** Schoutsen wskazywał, że obszary mieszają niepowiązane role (pokój, usługa całego domu, urządzenia osób, nieużywane, zewnętrze), i proponował sztywną hierarchię dom → piętro → obszar. Większość komentujących chciała zamiast tego swobodnego zagnieżdżania z własnymi typami ([HA architecture #1017, 2023-12-14](https://github.com/home-assistant/architecture/discussions/1017)).

**Grupy jako wirtualne urządzenia.** **[DOK]** Grupy mają własny stan i własne reguły:

- Natywna grupa Zigbee to jeden broadcast. Każde urządzenie samo sprawdza, czy należy do grupy, a członkostwo jest zapisane w urządzeniu. Stan grupy domyślnie brzmi „włączona, dopóki choć jeden członek jest włączony”. Alternatywa to „stan ostatnio zmienionego członka” ([Z2M: Groups](https://www.zigbee2mqtt.io/guide/usage/groups.html)).
- HA ma grupy any/all oraz grupy czujników typu min, max, mean, sum i first_available. Grupa jest niedostępna dopiero wtedy, gdy niedostępni są wszyscy członkowie ([HA: Group](https://www.home-assistant.io/integrations/group/)).
- openHAB ma funkcje agregujące. Średnia raportuje `UNDEF`, gdy członkowie się różnią ([openHAB community](https://community.openhab.org/t/philips-hue-missing-color-channel-in-groups-thing-api-v2/159928)).

**Sprzeczność (Hue v2):** grupy w Hue v2 obsługują tylko włączanie, ściemnianie i sceny, bez koloru. Użytkownik nazwał to krokiem wstecz względem v1. Deweloperzy openHAB odpowiadali, że nie istnieje sensowna agregacja kolorów lamp o różnych gamach barw ([openHAB community #159928, 2024-10-30 / 2025-01-20](https://community.openhab.org/t/philips-hue-missing-color-channel-in-groups-thing-api-v2/159928)).

**Grupy a uprawnienia.** **[DOK]** W Matter grupa jest też jednostką uprawnień: ACL może dać Operate członkom grupy dla klastra On/Off ([Matter Access Control Guide](https://pigweed.googlesource.com/third_party/github/project-chip/connectedhomeip/+/HEAD/docs/guides/access-control-guide.md)).

**Pułapki [DEDUKCJA].**

1. Trzeba rozdzielić grupowanie organizacyjne (pokój, strefa, etykieta) od wirtualnego urządzenia, którym się steruje. To drugie potrzebuje reguły agregacji stanu i reguły dostępności.
2. Grupa powinna wystawiać tylko te funkcje, dla których agregacja ma sens.
3. Część urządzenia (gniazdo listwy, czujnik zewnętrzny termostatu) musi móc być w innym pokoju niż całość.

### 2.11 Granularność uprawnień — rynek konsumencki jest zgrubny, a dobudowanie później jest ryzykowne

| Wymiar | Przykłady |
|---|---|
| Rola w domu | Apple: Resident i Guest ([Apple Support 102386, 2026-03-31](https://support.apple.com/102386)). Google: Admin i Member ([Google Help](https://support.google.com/googlehome/answer/9155535)). SmartThings: członek ma prawie te same prawa co właściciel ([Samsung](https://www.samsung.com/sg/support/mobile-devices/how-to-invite-members-to-a-location-in-samsung-smartthings/)) |
| Przełączniki per osoba | Apple: „Steruj zdalnie” (wyłączony = tylko z domowego Wi-Fi) i „Dodawaj i edytuj”. Google: dostęp do Settings i do Activity, czyli historii kamer, zamków i obecności. Dzieci poniżej 13 lat mają je domyślnie wyłączone. |
| Kategoria urządzeń i harmonogram | Apple Guest: tylko lokalny dostęp do drzwi, zamków i innych akcesoriów bezpieczeństwa, według harmonogramu ([Apple Support 102386](https://support.apple.com/102386)) |
| Strefa i funkcja | Ajax: dostęp per grupa alarmowa. Admin może odebrać tryb nocny, przycisk Panic i podgląd kamer ([Ajax: Group mode](https://ajax.systems/blog/ajax-group-mode/); [Malevich 2.6](https://ajax.systems/blog/how-to-hub-os-malevich-2-6/)) |
| Pojedyncze urządzenie z czasem ważności | TTLock eKey: czasowy, stały, jednorazowy, cykliczny; opcje „Remote Unlock” i „Authorized Administrator” [OPINIA, źródła nieoficjalne] ([33lock](https://help.33lock.com/ekeys-digital-keys); [Idencom](https://idencom.atlassian.net/wiki/x/IIKguw)) |
| Encja, urządzenie, obszar × odczyt, sterowanie, edycja | HA ma to w kodzie, ale nie udostępnia użytkownikom ([HA: Permissions](https://contributors.home-assistant.io/core/internals/permissions/)) |
| Klaster lub endpoint × View/Operate/Manage/Administer | Matter ACL, ale podmiotem jest węzeł lub kontroler, nie człowiek ([Access Control Guide](https://pigweed.googlesource.com/third_party/github/project-chip/connectedhomeip/+/HEAD/docs/guides/access-control-guide.md)) |
| Aplikacje firm trzecich | Google Home APIs: dostęp per dom i per typ urządzenia, a dla typów wrażliwych, np. zamków, per urządzenie ([Permissions API — snippet](https://developers.home.google.com/apis/permissions)) |

**Szczegóły Apple.** **[DOK]** Usunięcie osoby z domu w Home nie musi odebrać jej dostępu, jeśli ma uprawnienia w aplikacji producenta akcesorium ([Apple Support 102386](https://support.apple.com/102386)). API HomeKit udostępnia z kontroli dostępu tylko `isAdministrator` ([HMHomeAccessControl](https://developer.apple.com/documentation/homekit/hmhomeaccesscontrol)).

**Lekcja z HA.** **[OPINIA]** Użytkownicy bez uprawnień administratora widzą i sterują wszystkim. Obejścia w UI (Kiosk Mode, Restriction Card) tylko ukrywają elementy i nie blokują backendu. Przykłady potrzeb z dyskusji: kamery, dzieci sterujące cudzym pokojem ([HA discussions #1171, 2025-09-29 → 2026-08-31](https://github.com/orgs/home-assistant/discussions/1171)). **[DOK/OPINIA]** Na propozycję pełnego RBAC opiekun frenck odpowiedział, że dziś nie mogą przyjąć zmian w uwierzytelnianiu i autoryzacji bez audytu bezpieczeństwa. Komentujący wskazywali wycieki przez wyszukiwarkę, historię, dziennik zdarzeń i asystenta głosowego ([HA architecture #1374, IV 2026](https://github.com/home-assistant/architecture/discussions/1374)).

**Sprzeczność (Google):** strona pomocy Google opisuje tylko role i dwa przełączniki, bez ograniczeń per urządzenie czy pokój ([Google Help](https://support.google.com/googlehome/answer/9155535)). Prasa nazywa jednak tę aktualizację „granularną kontrolą dostępu” ([CE Pro](https://www.cepro.com/news/google-adds-granular-home-access-controls-in-latest-google-home-app-update/619879)). Rolę Member szeroko udostępniono dopiero w wersji 3.33 aplikacji, w połowie 2025 ([Android Authority — snippet](https://www.androidauthority.com/google-home-member-role-rollout-3573124)).

**Pułapki [DEDUKCJA].**

1. Matter ACL nie rozwiązuje uprawnień ludzi. Jeśli hub jest wspólnym kontrolerem, sam musi pilnować uprawnień każdej osoby.
2. Ukrycie w UI nie jest kontrolą dostępu. Filtrowanie musi działać w API, historii, zdarzeniach, wyszukiwaniu i głosie.
3. „Czy wolno zdalnie” to osobny wymiar od „do czego wolno”, podobnie jak „czy wolno oglądać historię”. Te same reguły muszą działać w hubie (lokalnie) i w chmurze (zdalnie).
4. Dołożenie uprawnień do dojrzałego systemu jest drogie, co pokazuje odmowa HA.

### 2.12 Łączenie wielu źródeł w jeden model — adaptery plus typy zapasowe; scalanie tylko jawne

**Adapter per źródło.** **[DOK]** Każda platforma ma warstwę adapterów (integration, binding, driver, adapter, plugin), która mapuje źródło na wspólny słownik. Typy generyczne służą jako rezerwa dla funkcji nieznanych:

- Z2M: binary, numeric, enum, text, composite i list, plus kategorie i dostęp ([Exposes](https://www.zigbee2mqtt.io/guide/usage/exposes.html));
- Homey: custom capability ([SDK](https://apps.developer.homey.app/the-basics/devices/capabilities));
- HA: platformy `switch`, `number`, `select` ([Sensor](https://contributors.home-assistant.io/core/entities/sensor/)).

**[DEDUKCJA]** Frontend HA operuje na platformach i `device_class`, a nie na integracjach, więc aplikacja nie musi znać źródła.

**To samo urządzenie z dwóch źródeł.** Są trzy strategie:

| Strategia | Kto | Doświadczenia |
|---|---|---|
| Automatyczna deduplikacja po identyfikatorze sprzętowym | Google: `matterUniqueId` z identyfikatorami producenta i produktu. Działa tylko dla urządzenia przypisanego do domu i nie działa w aplikacji iOS ([Google dedup, 2023-04-18](https://developers.home.google.com/matter/device-deduplication)). Alexa: `additionalAttributes`, w tym `customIdentifier` = Matter UniqueID ([Discovery objects](https://developer.amazon.com/en-US/docs/alexa/device-apis/alexa-discovery-objects.html)) | Wymaga, żeby oba źródła podawały ten sam ID |
| Osobny rekord na źródło | HA od 2026.8 | Odwrót od wcześniejszego scalania (szczegóły pod tabelą) |
| Logiczne urządzenie składane z funkcji kilku źródeł | openHAB: Equipment z wielu Things ([Semantic model](https://www.openhab.org/docs/tutorial/model.html)). ioBroker: alias wskazujący stan dowolnego adaptera ([aliases.md](https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/dev/aliases.md)) | Pełna kontrola, ale ręczna praca użytkownika |

**[DOK] Dlaczego HA przestał scalać.** Do 2026.8 urządzenia z tym samym MAC z dwóch integracji trafiały do jednego wpisu. Zmianę uzasadniono trzema problemami:

- nie było jednego źródła prawdy, więc sprzeczne nazwy i modele były odrzucane;
- strony urządzeń mieszały encje z niepowiązanych integracji;
- edycja połączeń potrafiła zostawić kilka urządzeń z tymi samymi połączeniami.

Scalone urządzenia są teraz automatycznie dzielone. Obszar, piętro, etykiety i nazwa zostają zachowane, a stare złożone ID działają w trybie tylko do odczytu do 2027.8 ([HA dev blog, 2026-07-21](https://developers.home-assistant.io/blog/2026/07/21/device-registry-single-config-entry)). **[DOK]** Ogłoszenie dla użytkowników przyznaje, że automatyzacje oparte bezpośrednio na ID urządzenia mogą wymagać naprawy ([HA 2026.8, 2026-08-05](https://home-assistant.io/blog/2026/08/05/release-20268)). **[OPINIA]** Wcześniej użytkownicy rozplątywali scalone urządzenia, np. Shelly widziane natywnie i drugą drogą, ręcznie, nawet edytując plik rejestru ([HA community](https://community.home-assistant.io/t/remove-shelly-device/274226)).

**Inne sygnały.**

- **[DOK, snippet]** Mapowanie Matter → Google bywa niejednoznaczne: ten sam klaster trafia do różnych traitów zależnie od typu urządzenia albo włączonej funkcji ([Google: Matter clusters — snippet](https://developers.home.google.com/matter/clusters)).
- **[OPINIA]** Po iOS 18.5 relacja „mostek → urządzenie” zniknęła z API Apple dla mostków Matter ([Apple Developer Forums](https://developer.apple.com/forums/thread/786861)).
- **[DOK]** Gdy źródła mogą wystawiać dowolne struktury bez obowiązkowej semantyki, platforma i tak musi później dobudować klasyfikację. Jeedom dodał generic types, które przycisk „Auto Types” zgaduje m.in. po **nazwie** komendy ([Jeedom types.md](https://github.com/jeedom/core/blob/master/docs/en_US/types.md)).

**Pułapki [DEDUKCJA].**

1. Scalanie bez reguły pierwszeństwa (które źródło jest prawdą dla nazwy, modelu i stanu) prowadzi do niestabilności.
2. Każde źródło ma inny kontrakt tożsamości funkcji, więc mapowanie trzeba robić w adapterze i nie może ono przeciekać do aplikacji.

### 2.13 Dodatkowo: energia i liczniki — semantyka wartości ważniejsza niż jednostka

**HA.** **[DOK]** HA rozróżnia `state_class`: `measurement` (zapisuje min, max i średnią) oraz `total` i `total_increasing` (suma narastająca). Liczniki energii dopuszczają tylko klasy `total*`. `last_reset` zaczyna nowy cykl. Spadek wartości poniżej 10% przy `total_increasing` jest traktowany jako szum ([HA: Sensor](https://contributors.home-assistant.io/core/entities/sensor/)). Statystyki krótkoterminowe (co 5 minut) są kasowane razem ze stanami, domyślnie po 10 dniach. Długoterminowe (godzinowe) nie są kasowane nigdy. Różnica sum między okresami daje zużycie nawet po resecie licznika ([HA: Statistics](https://contributors.home-assistant.io/data/reference/statistics/)).

**Matter.** **[DOK]** Matter rozdziela energię skumulowaną i okresową, w obu kierunkach (pobór i oddawanie). Zapisuje też moment ostatniego zerowania liczników, a `FeatureMap` mówi, które z tych wartości urządzenie wspiera ([Google: ElectricalEnergyMeasurement](https://developers.home.google.com/reference/swift/GoogleHomeTypes/Enums/Matter/ElectricalEnergyMeasurementTrait/Attributes)).

**Homey.** **[DOK]** Moc w Homey ma znak zależny od klasy urządzenia. Reset albo spadek licznika może zepsuć dane. Dla gniazdka użytkownik wybiera, „co jest podłączone”, a Homey szacuje na tej podstawie zużycie ([Homey: Energy](https://apps.developer.homey.app/the-basics/devices/energy)).

**Z praktyki.** **[OPINIA]** Włączniki Matter Inovelli po aktualizacji firmware raportowały moc i energię jako `null` ([Inovelli community](https://community.inovelli.com/t/firmware-bug-null-activepower-and-cumulativeenergyimported/21081)).

**[DEDUKCJA]** Model musi nieść informację, czy wartość jest chwilowa, narastająca czy okresowa, bo od tego zależy agregacja. Rozróżnienie W i kWh nie wystarczy. Retencja w stylu HA (surowe dane krótko, agregaty godzinowe zawsze) pasuje do lokalnego huba z ograniczonym dyskiem.

### 2.14 Dodatkowo: sceny i urządzenia wirtualne

**Sceny po stronie urządzeń.** **[DOK]** Zigbee2MQTT zapisuje scenę w urządzeniu lub grupie pod numerem i odtwarza ją na żądanie. Atrybuty niewymienione w scenie zostają bez zmian ([Z2M: Scenes](https://www.zigbee2mqtt.io/guide/usage/scenes.html)). **[DOK]** W Matter każdy endpoint ma własną tabelę scen, a jeden ekosystem może zająć tylko połowę tej tabeli ([Silicon Labs: Matter Scenes](https://docs.silabs.com/matter/2.9.1/matter-application-development/matter-scenes-quick-start-guide)). **[OPINIA]** Na forum Nordic wyjaśniono, że funkcje oznaczone w Matter jako „provisional” nie podlegają certyfikacji, choć produkt jako całość może być certyfikowany. Przykładem był klaster Scenes ([Nordic DevZone](https://devzone.nordicsemi.com/f/nordic-q-a/93690/matter---what-does-it-mean-that-the-scenes-cluster-is-provisional/395237)). **[DOK, snippet]** HA importuje sceny Hue jako encje tylko do odczytu ([HA: Hue — snippet](https://home-assistant.io/integrations/hue)).

**[DEDUKCJA] Dwie odmiany scen.**

- Scena huba jest przenośna między źródłami, ale odtwarzana kolejnymi komendami.
- Scena w urządzeniu jest szybka i jednoczesna, ale zależy od protokołu, ma limit tabel i wymaga synchronizacji po wymianie urządzenia.

Urządzenia wirtualne (grupy, agregaty) potrzebują tych samych pól co fizyczne (stan, dostępność, jednostki, uprawnienia), plus definicji źródeł i reguły agregacji.

### 2.15 Dodatkowo: nazwy i warstwa prezentacji

**HA: trzy rundy nazewnictwa.** **[DOK]** HA w 2022 rozdzielił nazwę urządzenia od nazwy encji. Wcześniej encje zawierały nazwę urządzenia, więc nie istniało jedno źródło prawdy dla nazwy urządzenia. Model miał też umożliwić hierarchiczne UI: obszar → urządzenie → encja ([HA dev blog, 2022-07-10](https://contributors.home-assistant.io/blog/2022/07/10/entity_naming/)). Od 2026.4 frontend składa nazwę wyświetlaną z kontekstu (encja, urządzenie, obszar, piętro) ([HA dev blog, 2026-05-11](https://contributors.home-assistant.io/blog/2026/05/11/format-entity-name-helper)). Jednocześnie generowanie `entity_id` z nazw i obszarów było źródłem trzech kolejnych zmian (rozdział 3).

**SmartThings: osobna prezentacja.** **[DOK]** Prezentacja jest w SmartThings odrębnym dokumentem. Device Presentation decyduje, co widać. Capability Presentation trzeba skonfigurować dla każdego widoku (dashboard, szczegóły, automatyzacje) ([Device Configurations](https://developer.smartthings.com/docs/devices/configurations-and-presentations/device-configurations)). **[DOK, kontra]** Homey świadomie wiąże systemowe capabilities z gotowym UI i kartami automatyzacji, co dla autorów aplikacji jest zaletą. Koszt pojawia się dopiero przy wariantach i funkcjach producenta ([Homey SDK](https://apps.developer.homey.app/the-basics/devices/capabilities)).

**Matter: nazwy między kontrolerami.** **[OPINIA]** Zmiana nazwy urządzenia w jednej aplikacji nie trafia do Google Home ([Stacey on IoT — snippet](https://staceyoniot.com/?p=11856)). W HA zgłoszono wyścig: hub IKEA zgłaszał nowy endpoint, zanim nadał mu nazwę ([HA core #118120 — snippet](https://github.com/home-assistant/core/issues/118120)).

**[DEDUKCJA]** Nazwa to dana użytkownika, a nie część identyfikatora. Nazwę wyświetlaną najlepiej składać w kliencie z kontekstu. UI powinno wynikać z typu funkcji i jej metadanych, a nie z osobnych plików prezentacji per urządzenie.

### 2.16 Dodatkowo: komunikacja hub ↔ aplikacja ↔ chmura i tłumaczenie na inne ekosystemy

**Opis osobno, stan osobno.** **[DOK]** Ekosystemy rozdzielają „opis urządzenia” od „stanu” i od „poleceń”:

- Google: SYNC opisuje urządzenia i funkcje, QUERY zwraca stan, EXECUTE wykonuje polecenia ([Google: Traits](https://developers.home.google.com/cloud-to-cloud/traits); [SYNC](https://developers.home.google.com/cloud-to-cloud/intents/sync));
- Zigbee2MQTT: opisy w `bridge/devices`, stan w temacie urządzenia, polecenia przez `/set` i `/get` ([MQTT topics](https://www.zigbee2mqtt.io/guide/usage/mqtt_topics_and_messages.html));
- Alexa: Discovery, a osobno raport na żądanie i raport zmiany. Raport zmiany ma przyjść w ciągu 3 s, raport na żądanie w ciągu 8 s. Częsty błąd to kontekst bez niezmienionych właściwości ([State reporting](https://developer.amazon.com/en-US/docs/alexa/smarthome/state-reporting-for-a-smart-home-skill.html)).

**[DOK]** HA ostrzega, gdy encja zmienia swoje możliwości ponad 100 razy na godzinę. Opis ma się zmieniać rzadko ([Entity class](https://contributors.home-assistant.io/core/entities/entity-class/)). **[DOK]** Alexa zabrania trzymania stanu w polu `cookie` ([Discovery objects](https://developer.amazon.com/en-US/docs/alexa/device-apis/alexa-discovery-objects.html)). Google odsyła nieprzezroczyste `customData` (do 512 B) w każdym zapytaniu ([SYNC](https://developers.home.google.com/cloud-to-cloud/intents/sync)). Limity Alexy to 300 endpointów na klienta i 100 capabilities na endpoint ([Alexa: Discovery](https://developer.amazon.com/en-US/docs/alexa/device-apis/alexa-discovery.html)).

**Push zamiast odpytywania.** **[DOK]** Hue v2 i Shelly Gen2 przeszły na powiadomienia push. Hue zaznacza, że REST nie nadaje się do szybkich, ciągłych zmian świateł i do tego służy osobne API ([Hue: New API](https://developers.meethue.com/?p=3403); [Shelly Gen2](https://shelly-api-docs.shelly.cloud/gen2/ComponentsAndServices/)).

**Stratne tłumaczenie na inne ekosystemy.** **[OPINIA]** Przykłady:

- HomeKit i Matter nie przenoszą Adaptive Lighting ([HN — XII 2023](https://news.ycombinator.com/item?id=38763743));
- aplikacja Home nie pokazuje mocy ([homebridge-sense README](https://unpkg.com/homebridge-sense-energy-monitor@3.0.1/README.md));
- most Hue → Matter wystawia tylko część zdarzeń przycisków ([homebridge-hue wiki](https://github.com/ebaauw/homebridge-hue/wiki/Features)), a Philips sam zaleca pełne wsparcie przez bridge ([Philips Hue — snippet](https://www.philips-hue.com/ko-kr/support/article/philips-hue-and-matter-complete-setup-and-support-guide/000012));
- SmartThings eksportował do Alexy tylko główny komponent urządzeń wielokomponentowych ([ST Community — snippet](https://community.smartthings.com/t/the-end-of-groovy-has-arrived/246280?page=17));
- **[DOK]** Google nie zmapuje urządzenia na typ, jeśli brakuje wymaganego traitu ([Google: Supported devices](https://developers.home.google.com/apis/supported-devices)).

**[DEDUKCJA]** Najczęstszą bolączką nie jest wybór „typ czy capability”, tylko utrata informacji przy tłumaczeniu na model uboższy. Model wewnętrzny powinien więc być bogatszy niż każdy model docelowy.

---

← [06b-research-trudne-przypadki-1](06b-research-trudne-przypadki-1.md) · [06d-research-antywzorce](06d-research-antywzorce.md) →

# Audyt architektury: nasz układ na tle 14 marek

Spisane 2026-11-30. Źródło: nasze notatki [01](01-zdalny-dostep-mqtt.md)–[06e](06e-research-propozycja-i-pytania.md),
Planka (tablica „Architektura i decyzje”, stan 30.11.2026), kod `~/smarthome/core` i `~/smarthome/sandbox/sandbox-app`,
strony producentów czytane 30.11.2026 (lista na końcu).
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).

Wersja graficzna (schematy, tabela 24 cech × 15 kolumn, klikalna lista decyzji):
<https://claude.ai/artifact/DRxzw2s8S2Tt3duMpNZE34>. Plik źródłowy strony: `~/smarthome/reports/audyt-architektury.html`.

Dodatkowy znacznik w tej notatce: **[DOK — skrót]** znaczy, że treść znam ze streszczenia wyników wyszukiwarki,
a nie z przeczytanej strony. Przed decyzją zakupową warto otworzyć źródło.

---

## 🎯 Wniosek

Nasz kierunek, czyli **mózg w domu i chmura tylko jako przekaźnik wiadomości**, jest sprawdzony na rynku.
Tak samo działają Philips Hue, IKEA Dirigera, Fibaro, Homey Pro i Hubitat. **[DEDUKCJA]** Najbliżej naszego planu są
Homey Pro (wiele protokołów, most Matter) i Fibaro (uprawnienia dla każdej osoby, sprzedaż przez instalatorów).

Trzy rzeczy wyszły przy okazji:

- 🟢 Sterowanie spoza domu bez opłaty to standard. Opłatę za samo sterowanie znalazłem tylko w Home Assistant.
- 🟢 Start bez konta to rzadkość wśród gotowych produktów, więc możemy się nim wyróżnić.
- 🔴 Nie rozmawialiśmy jeszcze o trzech tematach, które wynikają wprost z „mózgu w domu”: radio Thread,
  aktualizacje huba u klienta, kopie zapasowe. #do-sprawdzenia

**Stan na 2026-12-15 (wieczór) po zamknięciu rundy 4:** 11 decyzji zatwierdzonych, żadna nie czeka,
2 w kolejce (sekcja 6). Ostatnia runda: [12-omowienie-runda-4-role-statystyka-klucz.md](12-omowienie-runda-4-role-statystyka-klucz.md). Omówienie: [08-omowienie-lacznosc-serwis-vpn.md](08-omowienie-lacznosc-serwis-vpn.md),
[09-omowienie-runda-2-serwis-vpn-identyfikatory.md](09-omowienie-runda-2-serwis-vpn-identyfikatory.md)
i [10-omowienie-runda-3-proces-dane-kopie.md](10-omowienie-runda-3-proces-dane-kopie.md). Przepisy do pytań
o serwis: [11-pytania-prawne-dostep-serwisowy.md](11-pytania-prawne-dostep-serwisowy.md).
Kolejność wybrana przez usera 15.12: **najpierw budowa `core`**
([13](13-budowa-core-koncepcja.md), omówienie z 16.12 w [14](14-budowa-core-omowienie-brama-stabilnosc-furtka.md),
stabilność w [15](15-budowa-core-stabilnosc-gwarancja.md), foldery i narzędzia w [16](16-budowa-core-czesc-2-foldery-narzedzia.md),
runda 3 i izolacja adapterów w osobnych procesach w [17](17-budowa-core-runda-3-izolacja-procesy.md),
runda 4 i strażnik w [18](18-budowa-core-runda-4-straznik-wzorce.md)), potem model danych (punkt 4).

## 1. Nasz układ w skrócie

Szczegóły i uzasadnienia są w notatkach 01–05, tu tylko całość w jednym miejscu.

```text
                 INTERNET · nasza chmura
 telefon poza domem ──► serwer wiadomości (MQTT) ◄── serwis firmy (za zgodą klienta)
                              ▲                        konta i pakiety (Supabase)
                              │ hub sam otwiera połączenie
 ─ ─ ─ ─ ─ ─ ─ router klienta: z internetu nie da się wejść ─ ─ ─ ─ ─ ─ ─
                              │
 telefon w domu ◄──mDNS, REST + WebSocket──► HUB
                                              ├─ wejście dla aplikacji: parowanie kluczem, uprawnienia
                                              ├─ nasz model i logika: urządzenie → część → funkcja
                                              └─ adaptery: Zigbee2MQTT · Matter · Shelly · kolejne
                                                     │            │            │
                                                  Zigbee       Matter      Wi-Fi / LAN
```

- W domu telefon rozmawia z hubem bezpośrednio. Bez internetu dom działa dalej.
- Spoza domu wiadomości idą przez nasz serwer. Hub łączy się z nim sam, więc router klienta zostaje zamknięty.
- Konto jest potrzebne dopiero do drogi „spoza domu” (rekomendacja, czeka na decyzję).
- Licencja premium to podpisany token, który hub sprawdza sam.
  Szczegóły: [../licencja-premium-podpisany-token.md](../licencja-premium-podpisany-token.md).

## 2. Stan prac na 30.11.2026

| Element | Stan |
|---|---|
| Hub: Zigbee2MQTT, lokalny Mosquitto, nasz program w Dockerze; lista urządzeń pod `GET /devices` | ✅ działa w prototypie (RPi5) |
| Hub ogłasza się w sieci (mDNS, `_smarthome._tcp`) | ✅ działa w prototypie |
| Aplikacja Flutter: logowanie Supabase, lista hubów w sieci, lista urządzeń | ✅ działa w prototypie. ⚠️ Logowanie stoi przed szukaniem huba |
| Stan na żywo i polecenia (WebSocket, włącz/wyłącz) | ❌ nie zbudowane |
| Parowanie telefonu kluczem, role | ⏳ rekomendacja w [03](03-pierwsze-uruchomienie-i-parowanie.md), czeka na decyzję |
| Model danych | ⏳ zasada wybrana w [04](04-model-danych-urzadzen.md), 10 tematów w kolejce w Plance |
| Serwer wiadomości w chmurze, konta, licencja | ustalone, nie zbudowane |
| Adaptery Matter i Shelly, emulator | ❌ nie zbudowane |
| Uprawnienia, automatyzacje, historia, pulpity | ❌ nie zaprojektowane |
| Most Matter do Apple, Google i Alexy | ❌ pomysł z [../wyjasnienie-polnoc-poludnie.md](../wyjasnienie-polnoc-poludnie.md), bez planu |
| Radio Thread, aktualizacje huba, kopie zapasowe | 🔴 nie omówione |

W Plance w kolumnie „Do decyzji” leży 9 kart, w kolumnie „Ustalone” nie ma żadnej.

## 3. Pięć sposobów budowy systemu

Marki różnią się tym, gdzie stoi mózg, czyli miejsce, które pamięta reguły i podejmuje decyzje. **[DEDUKCJA]**
Podział jest mój, producenci tak się nie nazywają.

| # | Sposób | Kto | Plusy | Minusy |
|---|---|---|---|---|
| 1 | Chmura robi wszystko | Tuya / Smart Life, aplikacja eWeLink, Google i Alexa dla urządzeń spoza Mattera | najtańszy sprzęt, nic nie stoi w domu | bez internetu dom nie słucha; producent może wyłączyć usługę |
| 2 | Chmura rządzi, hub wykonuje część pracy | SmartThings, Aqara, Google i Alexa dla Mattera; osobno Apple Home (logika w domu, konto w iCloud) | szybkie reakcje, wygoda chmury | aplikacja zwykle nie działa bez internetu; konto obowiązkowe |
| **3** | **Mózg w domu, chmura przekazuje wiadomości** | **Philips Hue, IKEA Dirigera, Fibaro, Homey Pro, Hubitat, my** | dom działa bez internetu; tania chmura; treść da się zaszyfrować | sami odpowiadamy za hub u klienta: sprzęt, aktualizacje, kopie |
| 4 | Mózg w domu, zdalnie tunel albo VPN | Home Assistant | zdalnie ten sam panel co w domu | tunel przenosi cały panel; VPN u klienta jest niewygodny |
| 5 | Bez huba, logika w urządzeniach | Shelly, instalacje typu KNX | działa bez huba | brak jednego miejsca na reguły, historię i uprawnienia |

Nasz układ to sposób 3 z domieszką sposobu 5: reguły i uprawnienia w hubie, a to, co musi zadziałać zawsze,
zostaje w urządzeniu (zob. „Trzy poziomy odporności” w [../local-first.md](../local-first.md)).

⚠️ U każdego internetu wymagają: powiadomienia na telefon, sterowanie spoza domu, pogoda, asystenci głosowi
w chmurze i aktualizacje. Homey i Aqara piszą o tym wprost [DOK — Homey Self-Hosted; DOK — skrót: Aqara].

## 4. Co sprawdziłem u marek

Puste miejsce albo [DO SPRAWDZENIA] znaczy, że nie mam źródła z tego audytu.

| Marka | W domu bez internetu | Działa bez konta | Dostęp spoza domu | Abonament | Most Matter |
|---|---|---|---|---|---|
| Home Assistant | tak | tak, konto jest na hubie | tunel Home Assistant Link 7,50 € mies. / 75 € rok albo własny VPN [DOK] | Link: zdalny dostęp, kopie poza domem, Alexa i Google, mowa [DOK] | 🔴 nie: „Home Assistant is not a bridge itself” [DOK] |
| Homey Pro | tak: „always up, even when your internet is down” [DOK] | nie; aktywacja wymaga internetu [DOK dla wersji Self-Hosted] | chmura Homey w cenie [DOK] | kopie w chmurze 10 $ rok; Self-Hosted 4,99 $ mies. albo 149 $ [DOK] | tak, aplikacja Matter Bridge [DOK — skrót] |
| Hubitat | tak | [DO SPRAWDZENIA] | chmura; zdalne zarządzanie hubem 45 $ rok [DOK] | 45 $ / 25 $ / 45 $, pakiet 63 $ rok [DOK] | nie [DOK — skrót, serwis zewnętrzny] |
| Fibaro HC3 | tak, logowanie lokalne [DOK — skrót] | tak [DOK — skrót] | chmura i konto FIBARO ID, włączone domyślnie [DOK — skrót] | [DO SPRAWDZENIA] | [DO SPRAWDZENIA] |
| Philips Hue | tak | dotąd tak; konto ma być obowiązkowe [DOK — skrót] | chmura Hue, wymaga konta [DOK — skrót] | nagrania z kamer | tak [DOK — lista mostów w dokumentacji HA] |
| IKEA Dirigera | tak [DOK — skrót] | w domu tak | „Control Anywhere” [DOK — skrót] | brak | tak [DOK — lista mostów w dokumentacji HA] |
| Apple Home | tak | nie, konto Apple z iCloud [DOK] | iCloud i hub domowy [DOK] | iCloud+ do kamer | nie |
| Aqara (Hub M3) | automatyzacje tak; słońce, lokalizacja, pogoda i powiadomienia wymagają chmury [DOK — skrót] | nie | chmura | nagrania z kamer | tak |
| SmartThings | rutyny na hubie tak [DOK]; aplikacja nie steruje [OPINIA, forum] | nie | chmura | brak | [DO SPRAWDZENIA] |
| Google Home | polecenia do urządzeń Matter idą lokalnie [DOK] | nie [DOK] | chmura → hub w domu → urządzenie [DOK] | Google Home Premium, dwa plany [DOK] | nie |
| Amazon Alexa | mały zestaw poleceń głosem [DOK — skrót] | nie | chmura | Alexa+ | nie |
| Tuya / Smart Life | wybrane urządzenia; sceny na nowszej bramce Zigbee [DOK — skrót] | nie | chmura | dodatki w aplikacji | [DO SPRAWDZENIA] |
| Sonoff / eWeLink | tryb LAN: włącz i wyłącz; sceny tylko z iHost [DOK — skrót] | eWeLink nie; iHost tak [DOK — skrót] | chmura | Advanced 9,9 $, Prime 19,9 $ rok [DOK — skrót] | iHost i program CUBE [DOK — skrót] |
| Shelly | tak, panel WWW i lokalne API [DOK, [../shelly/09-offline-i-chmura.md](../shelly/09-offline-i-chmura.md)] | tak | chmura Shelly, można wyłączyć | Premium 3,99 € mies. / 35,99 € rok [DOK — skrót] | nie dotyczy |

Uprawnienia dla każdej osoby (z researchu 27.10, rozdział 2.11 w [06c](06c-research-trudne-przypadki-2.md),
plus Fibaro z dziś): pokoje i urządzenia ma tylko **Fibaro** [DOK — skrót]; Apple ma gościa z harmonogramem;
Google dwie role i dwa przełączniki; w Home Assistant i SmartThings domownik widzi i steruje wszystkim.

Ceny sprzętu sprawdzone 30.11.2026: Home Assistant Green 199 $ / 179 € [DOK]; Homey Pro 449 $ (w promocji 399 $),
Pro mini 249 $ (219 $) [DOK]; Hue Bridge Pro 149,99 $ [DOK — skrót]; Sonoff iHost 129,90 $ [DOK — skrót].

## 5. Co z tego wynika dla naszych decyzji

| Nasza decyzja albo plan | Co robi rynek | Wniosek [DEDUKCJA] |
|---|---|---|
| Mózg w domu, chmura przekazuje wiadomości | Hue, IKEA, Fibaro, Homey Pro, Hubitat | kierunek sprawdzony |
| Sterowanie spoza domu w pakiecie Basic | opłata tylko w Home Assistant; Hubitat bierze 45 $ za zdalne zarządzanie hubem | potwierdza decyzję z 25.10 |
| Start w domu bez konta | bez konta: HA, Fibaro, Shelly, w domu IKEA; z kontem: Homey, Apple, Google, Aqara, SmartThings, Tuya | wyróżnik wobec Homey’a |
| Kanał wiadomości zamiast tunelu | tunel stosuje Home Assistant; Google opisuje drogę chmura → hub → urządzenie | potwierdza decyzję |
| Uprawnienia dla każdej osoby | Fibaro, częściowo Apple | wyróżnik, ale kosztowny; wbudować w API od początku (06e, punkt 9) |
| Most Matter | mają Homey, Hue, IKEA, Aqara, iHost; nie mają Home Assistant i Hubitat | bez mostu klient z iPhone’em wybierze Homey’a |
| Thread | router Thread w hubie mają Homey, IKEA, Aqara, Apple, Google, Amazon | luka sprzętowa: Nuki i Zemismart MT25B działają po Thread |
| Abonament za dodatki | kamery, kopie w chmurze, dokładniejsza historia i raporty energii, asystent AI, zdalna administracja | lista kandydatów do COMFORT / PRO / VIP |
| Własny rdzeń huba | Homey, Hubitat, Fibaro | zgodne z [../home-assistant-jako-backend-naszego-produktu.md](../home-assistant-jako-backend-naszego-produktu.md) |

### 🔴 KOREKTA 2026-11-30 — „luka sprzętowa” przy Thread to złe określenie

W tabeli wyżej napisałem „luka sprzętowa”. User zwrócił uwagę, że to nie luka: ASUS NUC 14 nie ma ani Zigbee,
ani Thread, więc radia i tak dokładamy i było to wiadome. Poprawnie: **do zaplanowania są dwa radia**, co user
zatwierdził w decyzji 13. Sonoff Dongle Max, który podał jako przykład, to jedno radio: pracuje jako Zigbee albo
jako Thread, a tryb łączony jest oznaczony jako eksperymentalny [DOK — CNX Software, 17.09.2025; szczegóły w
[08](08-omowienie-lacznosc-serwis-vpn.md), sekcja 7].

## 6. Decyzje do zatwierdzenia

**Stan na 2026-12-15 (wieczór): 11 zatwierdzonych, 0 czeka, 2 w kolejce (💬)**, punkt 11 to praca,
nie decyzja. Odpowiedzi usera: 30.11.2026, dwa razy 12.12.2026 i 15.12.2026.
Planka, za zgodą usera z 12.12: karty punktów 3, 5, 6 i 9 są w „Ustalone”; dodane karty dla punktów 1, 2, 12
i 13 oraz dwie nowe w „Do decyzji” (aktualizacje i kopie; proces wdrażania).
Omówienie punktów 5, 6, 7, 8 i 10: [08](08-omowienie-lacznosc-serwis-vpn.md), po odpowiedziach z 12.12
[09](09-omowienie-runda-2-serwis-vpn-identyfikatory.md), po drugiej turze pytań z 12.12
[10](10-omowienie-runda-3-proces-dane-kopie.md), po odpowiedziach z 15.12
[12](12-omowienie-runda-4-role-statystyka-klucz.md). Planka 15.12: karty punktów 8 i 10 w „Ustalone”; nowe karty
„Budowa core: schemat folderów i modułów” oraz „Kto u nas co widzi: role i zakresy dostępu do hubów”.

**Dwie główne**

1. ✅ #decyzja Budujemy system z mózgiem w domu, nasza chmura tylko przekazuje wiadomości.
2. ✅ #decyzja Piszemy własny rdzeń huba; gotowych programów używamy tylko do radia (Zigbee2MQTT, serwer Matter);
   Home Assistanta nie wkładamy do środka. Koszt: każdą markę podłączamy sami.

**Dziewięć kart z Planki**

3. ✅ #decyzja W domu sterowanie bez konta i internetu, konto dopiero do drogi spoza domu.
   Wymaga przestawienia logowania w `sandbox-app`. Uwaga usera: hub trzyma klucz i sam sprawdza, czy płatny pakiet
   jest jeszcze opłacony. To zgodne z [../licencja-premium-podpisany-token.md](../licencja-premium-podpisany-token.md).
4. 💬 Model danych własny, wzorowany na Matterze (urządzenie → część → funkcja). User: to następny etap
   i fundament systemu, trzeba go zdefiniować i zaakceptować. Kolejka 10 tematów jest w Plance.
   User 12.12: bierzemy jako następny temat; urządzenia Shelly i Sonoff już do niego przyszły.
   User 15.12: zaraz po modelu chce omówić budowę `core` (foldery, moduły), przed założeniem repozytorium.
   User 15.12 wieczorem: odwrotnie, **najpierw budowa `core`**, model danych zaraz po niej (13).
5. ✅ #decyzja (2026-12-12) Telefon poza domem łączy się wprost z serwerem wiadomości (opcja A).
   User 30.11: zna REST i nie rozumiał opcji, wyjaśnienie w 08, sekcja 1. User 12.12: zatwierdzam, REST zostaje
   do podstawowych rzeczy. ✅ Doprecyzowanie zatwierdzone 2026-12-15: REST do chmury tylko dla konta, wszystko
   o domu z huba, jednym formatem wiadomości na obu drogach (09, sekcja 1). Pytanie usera „czy to bezpieczny i rozwojowy kierunek” i odpowiedź: 10, sekcja 2.
   ⚠️ **[DEDUKCJA]** #pulapka Uprawnień każdej osoby musi pilnować hub także dla poleceń z zewnątrz,
   a każda osoba potrzebuje własnego kanału. Przy jednym wspólnym kanale stanu domownik z ograniczeniami
   zobaczyłby cały dom. To łączy tę kartę z kartami o uprawnieniach i o szyfrowaniu.
6. ✅ #decyzja (2026-12-12) Serwer wiadomości: Mosquitto, z szyfrowaniem i bez połączeń anonimowych.
   Trzy środowiska w wersji usera: lokalne na localhost, DEV (przedprodukcyjne) na obecnym VPS, produkcja na
   osobnej maszynie przed pierwszym klientem. Fakty w 08, sekcja 2. ⏳ Czeka uzupełnienie: DEV i produkcja
   niczego nie dzielą (09, sekcja 2). User 12.12 chce CI/CD i zaplanowanego procesu wdrażania: 10, sekcja 1.
   User 15.12: „mam jeszcze pytania” bez pytania w tekście; proces planujemy równolegle, jako lekcje;
   repozytorium dla `core` po omówieniu budowy folderów (12, sekcje 4 i 5).
   ✅ User 15.12 wieczorem: zatwierdza uzupełnienie (trzy środowiska niczego nie dzielą, CI/CD w małej wersji).
7. ✅ #decyzja (2026-12-15) Serwis tym samym kanałem co sterowanie, tunel tylko na czas zgłoszenia i za zgodą klienta.
   Zatwierdzona wersja zasady jest w 12, na końcu sekcji 2; odpowiedź usera w 12, sekcja 7.
   User 30.11: tu wyjdzie najwięcej kwestii prawnych (08, sekcja 3). User 12.12: kopie i logi nie mogą czekać na
   zgłoszenie klienta. Nowa wersja zasady (co hub robi sam, a co technik): 09, sekcja 3. Po drugiej turze pytań
   doszły: kilka dróg zgody, trzy koszyki danych ze spisem urządzeń, klucz do kopii (10, sekcja 3) i przepisy
   (11). User 15.12: pomysł ról i zakresów po naszej stronie, pytanie o sens wyłącznika statystyki. Poprawiona
   wersja zasady (o spis urządzeń i statystykę hub pyta raz; role i zakresy): 12.
   User 15.12 wieczorem: zatwierdzam. Role i zakresy zapisane jako kierunek, szczegóły przy panelu serwisowym;
   reguła o programiście nieprzesądzona. W trakcie tworzenia wysyłamy wszystko; przełącznik zgody musi działać
   przed pierwszym hubem u klienta.
8. ✅ #decyzja (2026-12-15, user: „spoko”) Tailscale do naszych maszyn, Headscale user wyłącza. User 30.11: skłania się do rezygnacji z Headscale na rzecz
   firmy, która się w tym specjalizuje (08, sekcja 4). User 12.12: „a Tailscale to nie VPN?”. Poprawione zdanie
   czeka na potwierdzenie: Tailscale to nasz VPN do naszych maszyn, żaden hub klienta nie należy na stałe do
   żadnego VPN (09, sekcja 4). User: „takie ustalenia były od początku”; realnie zostaje pytanie o wyłączenie
   Headscale (10, sekcja 4). W przycisku zostało „mam jeszcze pytania”, w tekście „spoko”; przyjęte „spoko”.
9. ✅ #decyzja Szyfrowanie treści telefon ↔ hub: nie w pierwszej wersji, ale format wiadomości ma na nie pozwalać.
   Wymaganie od usera: na hubach deweloperskich treść ma być widoczna, więc szyfrowanie da się tam wyłączyć.
10. ✅ #decyzja (2026-12-15) To samo urządzenie z dwóch źródeł: jedna droga na model wymuszona w kreatorze
    dodawania, dwa wpisy zostają dwoma wpisami, hub tylko pyta „ukryć ten wpis?”, nie w prototypie.
    User 30.11: nie rozumiał opisu (08, sekcja 5). User 12.12: czy nie da się wyciągnąć wspólnego numeru i jak
    robią to inni. Zestawienie i ta sama rekomendacja z zasadą „jedna droga na model” czekają na potwierdzenie:
    09, sekcja 5. Wyjaśnienie krok po kroku i porównanie z Aqarą: 10, sekcja 5.
11. Format wiadomości i nazwy kanałów: to praca do wykonania po punktach 4 i 5, nie decyzja.

**Trzy nowe z audytu**

12. ✅ #decyzja Most Matter do Apple, Google i Alexy: planujemy, ale po pierwszej wersji. Model danych ma się dać
    przetłumaczyć na Matter. #do-sprawdzenia koszt certyfikacji mostu w CSA.
13. ✅ #decyzja Docelowy hub dostaje drugie radio, osobne dla Thread. W prototypie nie trzeba.
    Zob. korektę nad tą sekcją.
14. 💬 Aktualizacje huba i kopie zapasowe omawiamy przed pierwszym hubem u klienta. Kopie w chmurze sprzedają
    Homey (10 $ rok), Hubitat (25 $ rok) i Home Assistant (w abonamencie), więc to kandydat do płatnego pakietu.
    User nigdy tego nie robił i chce wyjaśnienia od podstaw, także bez decyzji.
    User 12.12: to nie jest must have, po modelu danych. Kierunek dla klucza do kopii: 10, sekcja 3.4.
    User 15.12: „wolę, żebyśmy zawsze mieli klucz”; propozycja „domyślnie u nas, klient może wyłączyć”: 12, sekcja 3.
    User 15.12 wieczorem: **„zawsze u nas, bez wyboru”**. Formalna decyzja w tym temacie; skutki do omówienia: 12, sekcja 7.

## 7. ✅ Poprawione w innej notatce (2026-12-12)

[../wyjasnienie-polnoc-poludnie.md](../wyjasnienie-polnoc-poludnie.md), sekcja 6, mówi, że w Home Assistant
„osobny komponent wystawia encje HA jako Matter do Apple i Google”. Oficjalna dokumentacja mówi odwrotnie:
„Home Assistant is not a bridge itself and it cannot turn existing devices within Home Assistant into Matter
compatible devices” [DOK — home-assistant.io/integrations/matter, 30.11.2026]. Do Apple Home HA wystawia urządzenia
osobną integracją HomeKit, a do Google i Alexy przez płatną chmurę.

✅ Korekta dopisana w tamtej notatce 2026-12-12, po zgodzie usera.

## 8. Czego nie sprawdziłem #do-sprawdzenia

- Fibaro: Zigbee, Matter, Thread, ceny i abonament.
- Hubitat: czy rejestracja huba wymaga konta; Thread.
- SmartThings, Tuya: czy są mostem Matter.
- Role domowników w Homey, Hubitat, Hue, IKEA, Aqara, Alexa, Tuya, Sonoff, Shelly.
- Panel energii u Hubitat, IKEA, Aqara, Google, Alexa, Tuya.
- Czy asystenci głosowi (Siri, Alexa, Asystent Google) działają po polsku.
- ~~Jak inne marki łączą telefon z chmurą w środku. Producenci tego nie opisują.~~
  **KOREKTA 2026-11-30:** część producentów to opisuje. Homey, eWeLink, Shelly i AWS IoT mają to w dokumentacji,
  zob. [08](08-omowienie-lacznosc-serwis-vpn.md), sekcja 1. Nie sprawdziłem pozostałych marek.

---

## Źródła

Przeczytane 30.11.2026:
[Nabu Casa: cennik](https://www.nabucasa.com/pricing/) ·
[HA: zdalny dostęp](https://www.home-assistant.io/docs/configuration/remote/) ·
[HA: Matter](https://www.home-assistant.io/integrations/matter/) ·
[HA Green](https://www.home-assistant.io/green/) ·
[Homey Pro](https://homey.app/en-us/homey-pro/) ·
[Homey Self-Hosted Server](https://homey.app/en-us/homey-self-hosted-server/) ·
[Homey Cloud](https://homey.app/en-us/homey-cloud/) ·
[Hubitat: ceny usług](https://community.hubitat.com/t/introductory-pricing-for-hubitat-services-ending-subscribe-now-and-lock-your-price-for-3-years/152465) ·
[Hubitat C-8 Pro](https://hubitat.com/products/hubitat-elevation-c-8-pro) ·
[Apple: hub domowy](https://support.apple.com/en-us/102557) ·
[Apple: Matter](https://support.apple.com/en-us/102135) ·
[Google: Matter w Google Home](https://support.google.com/googlehome/answer/13127223?hl=en) ·
[Google: Home Premium](https://support.google.com/googlenest/answer/9681538?hl=en) ·
[SmartThings: urządzenia podłączone do huba](https://developer.smartthings.com/docs/devices/hub-connected/get-started)

Ze skrótu wyszukiwarki, 30.11.2026:
[Homey: Matter Bridge](https://homey.app/en-us/news/introducing-the-matter-bridge-app-for-homey-pro/) ·
[mosty Matter, porównanie](https://microcontrollerslab.com/?p=46870) ·
[SmartThings: Local Control](https://blog.smartthings.com/smartthings-updates/smartthings-local-control-faster-more-reliable-device-control-at-home/) ·
[Aqara: Hub M3](https://www.aqara.com/en/news/aqara-unveils-hub-m3-a-multi-protocol-matter-controller-with-edge-capabilities/) ·
[Hue Bridge Pro](https://www.philips-hue.com/en-us/p/hue-bridge-pro/046677582111) ·
[Hue: konta](https://www.philips-hue.com/en-ca/explore-hue/accounts) ·
[IKEA: bez internetu](https://www.ikea.com/gb/en/customer-service/knowledge/articles/e1966329-18eg-4dc2-96b5-d07385111cgg.html) ·
[IKEA: spoza domu](https://www.ikea.com/no/en/customer-service/knowledge/articles/37gc2gd8-c0dd-4g10-8df3-67c787g24454.html) ·
[IKEA: Matter](https://www.ikea.com/us/en/product-guides/ikea-home-smart-system/ikea-matter-compatible-system-pub7ab815e0/) ·
[Tuya: bramka Zigbee](https://developer.tuya.com/en/docs/iot/Zigbee_Wi-Fi_gateway?id=Kbg4vdcz4bbpr) ·
[Tuya: Smart Life](https://www.tuya.com/industry-details/smart-life-app-what-it-is-how-it-works-and-what-it-means-for-smart-home-users) ·
[Sonoff iHost](https://sonoff.tech/en-us/products/sonoff-ihost-smart-home-hub) ·
[eWeLink: sterowanie w LAN](https://help.ewelink.cc/hc/en-us/articles/61863581103513-How-Does-LAN-Control-Work) ·
[eWeLink: plany](https://vip.ewelink.cc/) ·
[eWeLink CUBE](https://ewelink.cc/ewelink-cube/) ·
[Shelly Premium](https://kb.shelly.cloud/knowledge-base/premium-service) ·
[Fibaro: instrukcja HC3](https://manuals.fibaro.com/home-center-3/) ·
[Fibaro: użytkownicy i dostęp](https://manuals.fibaro.com/document/hc3-users-and-access/) ·
[Fibaro: aktualizacja 5.130.64](https://forum.fibaro.com/topic/63342-fibaro-system-update-513064-for-home-center-3/) ·
[Alexa: Thread](https://developer.amazon.com/docs/alexaplus/smarthome/thread-support) ·
[Amazon: Local Voice Control](https://www.amazon.com/gp/help/customer/display.html?nodeId=G8ZWSPSY6BNM5X25) ·
[Google: Matter i Thread](https://home.google.com/intl/en_uk/get-inspired/matter-and-thread/)

Z researchu 27.10.2026 (rozdział 2.11 w 06c):
[Apple: udostępnianie domu](https://support.apple.com/102386) ·
[Google: role](https://support.google.com/googlehome/answer/9155535) ·
[Samsung: członkowie](https://www.samsung.com/sg/support/mobile-devices/how-to-invite-members-to-a-location-in-samsung-smartthings/) ·
[HA: dyskusja o uprawnieniach](https://github.com/orgs/home-assistant/discussions/1171)

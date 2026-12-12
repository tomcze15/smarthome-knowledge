# Omówienie, runda 2: REST i wiadomości, środowiska, serwis, VPN, wspólny numer urządzenia

Spisane 2026-12-12. Źródło: odpowiedzi usera z 12.12.2026 do omówienia z notatki
[08](08-omowienie-lacznosc-serwis-vpn.md), nasze notatki [06c](06c-research-trudne-przypadki-2.md) (rozdział 2.12)
i dokumentacje czytane 12.12.2026 (lista na końcu).
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).

Wersja graficzna (trzy schematy, przyciski odpowiedzi): sekcja „Runda 2” na
<https://claude.ai/artifact/DRxzw2s8S2Tt3duMpNZE34>.

---

## 🎯 Wniosek

User odpowiedział na pięć omówionych decyzji. Dwie zatwierdził, przy trzech zadał pytania.

| Decyzja | Stan na 2026-12-12 |
|---|---|
| 5. Telefon poza domem | ✅ #decyzja opcja A zatwierdzona. Czeka jedno doprecyzowanie (sekcja 1) |
| 6. Serwer wiadomości | ✅ #decyzja Mosquitto i trzy środowiska w wersji usera. Czeka jedno uzupełnienie (sekcja 2) |
| 7. Serwis | 💬 nowa wersja zasady czeka na potwierdzenie (sekcja 3) |
| 8. VPN | 💬 wyjaśnione, poprawione zdanie czeka na potwierdzenie (sekcja 4) |
| 10. Dwa źródła | 💬 sprawdzone u źródeł, rekomendacja bez zmian, czeka na potwierdzenie (sekcja 5) |

Stan całości: 8 decyzji zatwierdzonych, 3 czekają na potwierdzenie, 2 w kolejce (model danych, aktualizacje
i kopie).

**Ciąg dalszy 2026-12-12:** user przy wszystkich pięciu potwierdzeniach zaznaczył „mam jeszcze pytania”, wybrał
model danych jako następny temat i zgodził się na cztery porządki (Planka, commit folderu, korekta, notatka
prawna), które są zrobione. Odpowiedzi na jego pytania:
[10-omowienie-runda-3-proces-dane-kopie.md](10-omowienie-runda-3-proces-dane-kopie.md).

## 1. Decyzja 5: co idzie REST-em, a co stałym połączeniem

**Odpowiedź usera:** zatwierdzam. REST zostaje do podstawowych rzeczy, np. do pobrania ustawień, a reszta połączeń
tak jak u innych firm.

✅ #decyzja Opcja A zatwierdzona 2026-12-12.

**Doprecyzowanie do potwierdzenia [DEDUKCJA]:** o drodze decyduje miejsce, w którym leżą dane.

| Co aplikacja chce | Gdzie to leży | W domu | Poza domem |
|---|---|---|---|
| logowanie, lista hubów, pakiet | nasza chmura | REST do chmury | REST do chmury |
| ustawienia domu: urządzenia, pokoje, reguły, domownicy | hub | REST do huba | pytanie i odpowiedź jako dwie wiadomości |
| polecenie | hub | REST do huba | wiadomość |
| zmiany na żywo | hub | WebSocket do huba | wiadomość |

- Hub nie ma adresu w internecie, więc poza domem nie da się wysłać do niego zapytania REST.
- Kopia ustawień domu w chmurze, podawana REST-em, złamałaby zatwierdzoną decyzję 1.
- MQTT 5 ma wbudowany wzorzec pytanie–odpowiedź: właściwości „Response Topic” i „Correlation Data”
  [DOK — MQTT 5.0, rozdział 4.10]. Mosquitto obsługuje MQTT 5.0 [DOK — mosquitto.org].
- W aplikacji: jeden interfejs huba i dwie implementacje, lokalna (REST + WebSocket) i zdalna (wiadomości).
  To ten sam pomysł, który user opisał przy decyzji 6. Nazwy do ustalenia przy karcie o formacie wiadomości.

## 2. Decyzja 6: trzy środowiska

**Odpowiedź usera:** „i tak, i nie”. Kodowanie na localhost. Potem środowisko przedprodukcyjne, ale dalej DEV:
Mosquitto na obecnym serwerze i testy na aplikacji takiej jak produkcyjna.

✅ #decyzja Mosquitto na start, trzy środowiska:

| Środowisko | Gdzie | Serwer wiadomości | Huby | Aplikacja |
|---|---|---|---|---|
| lokalne | komputer | Mosquitto na localhost | hub na biurku | uruchamiana z kodu |
| DEV (przedprodukcyjne) | obecny VPS | Mosquitto DEV | nasze huby testowe | zbudowana jak produkcyjna, połączona z DEV |
| produkcja | osobna maszyna, przed pierwszym klientem | Mosquitto PROD | huby klientów | ze sklepu |

**Uzupełnienie do potwierdzenia [DEDUKCJA]:** DEV i produkcja nie dzielą niczego: osobny serwer wiadomości, osobna
baza kont, osobne klucze do podpisywania licencji. Powody: hub testowy ma widoczną treść wiadomości (decyzja 9),
licencja podpisana kluczem DEV nie może działać u klienta, błąd na DEV nie dotyka klientów.
Flutter ma do wariantów aplikacji mechanizm „flavors” (własna nazwa, ikona i ustawienia) [DOK — docs.flutter.dev].

## 3. Decyzja 7: co hub robi sam, a co robi technik

**Pytania usera:** co z logami bez zgody klienta i z kopiami? Kopie w każdym płatnym pakiecie robimy sami; klient
nie zgłasza „zróbcie kopię”, tylko „przywróćcie kopię z 17:34” albo robi to w aplikacji. Tunel: klient dzwoni,
technik się łączy.

### 🔴 KOREKTA 2026-12-12 — „po zgłoszeniu klienta” w tabeli z notatki 08 było za szerokie

W 08, sekcja 3, stopień 2 (logi, restart, aktualizacja, kopia) miał w kolumnie „Kiedy” wpis „po zgłoszeniu
klienta”. To ma sens tylko dla czynności, które wykonuje człowiek. Kopie i dane techniczne hub wysyła sam,
na podstawie umowy. Poprawny podział jest niżej.

Propozycja **[DEDUKCJA]**, podział według tego, kto uruchamia czynność:

| Czynność | Kto uruchamia | Zgoda klienta | Co klient widzi |
|---|---|---|---|
| stan zdrowia huba | hub sam, stale | raz, w umowie | ekran „Serwis” |
| kopia zapasowa, każdy płatny pakiet | hub sam, wg harmonogramu | raz, w umowie | lista kopii z datą i godziną |
| logi techniczne (błędy programów, bez zdarzeń z domu) | hub sam | raz, w umowie | wpis w dzienniku |
| przywrócenie kopii | klient w aplikacji albo technik na jego prośbę | sama prośba | wpis w dzienniku |
| pełne logi (ze zdarzeniami z domu) | technik | zgłoszenie albo alarm z huba | wpis: kto, kiedy, po co |
| restart, aktualizacja poza kolejnością | technik | zgłoszenie albo alarm z huba | wpis w dzienniku |
| zdalna konsola | technik | klient zatwierdza w aplikacji, dostęp wygasa sam | powiadomienie i wpis |

- #pulapka Hub od początku pisze **dwa osobne dzienniki**: techniczny i zdarzeń z domu. Rozdzielanie później
  jest trudne, a od tego zależy, co wolno wysyłać automatycznie.
- RODO, motyw 18: przepisy nie obejmują osoby fizycznej w czynnościach czysto domowych, ale obejmują
  administratorów i podmioty przetwarzające, które dostarczają środków do takiego przetwarzania
  [DOK — tekst z serwisu gdpr-info.eu]. Art. 6 ust. 1 wymienia osobno zgodę i wykonanie umowy [DOK].
  Która podstawa pasuje do czego, to pytanie do prawnika.
- Kopie: Home Assistant pisze, że kopia zawiera dane dostępowe do urządzeń i historię domu; od 2025.1 szyfruje
  kopie domyślnie (AES-128), klucz powstaje u użytkownika, a bez klucza kopii nie da się przywrócić [DOK].
  **[DEDUKCJA]** Kopia zaszyfrowana kluczem klienta to mniej pytań prawnych, ale zgubiony klucz oznacza
  bezużyteczną kopię i technik nie przywróci jej bez klienta. Do rozstrzygnięcia w temacie 14.
- „Kopia z 17:34” oznacza kopie robione często. Częstotliwość i zawartość: temat 14.
- Zdalna konsola: zgoda w aplikacji, nie tylko ustnie. Homey for Installers: instalator prosi o dostęp, właściciel
  dostaje powiadomienie i zatwierdza, dostęp jest czasowy i można go cofnąć [DOK — homey.app].
  Fibaro Home Center 3 Lite ma w instrukcji rozdział „Support Access” [DOK — skrót, tylko spis treści].
  **[DEDUKCJA]** Powody: dzwonić może ktoś bez roli właściciela, technik potrzebuje dowodu uprawnienia
  (art. 267 KK, zob. 08), dostęp ma sam wygasać.

**Nowa wersja zasady do potwierdzenia:** serwis nie ma stałego dostępu do domów. Hub sam, na podstawie umowy,
wysyła stan zdrowia i logi techniczne oraz robi kopie w płatnych pakietach. Technik sięga po pełne logi, restart
i przywrócenie kopii tylko przy zgłoszeniu albo alarmie, a klient widzi każdy taki wpis. Zdalną konsolę klient
zatwierdza w aplikacji na określony czas.

### Trzy nowe pytania do prawnika #do-sprawdzenia

Ciąg dalszy listy siedmiu pytań z 08, sekcja 3. Żadnego nie rozstrzygałem.

8. Czy umowa wystarcza jako podstawa automatycznych kopii i logów technicznych, czy potrzebna jest osobna zgoda?
9. Pełne logi opisują też domowników, którzy umowy nie podpisali. Jak ich poinformować i na jakiej podstawie
   technik może te logi czytać?
10. Czy kopia zaszyfrowana kluczem, którego nie mamy, zmienia naszą rolę wobec danych w kopii?

## 4. Decyzja 8: Tailscale to VPN, chodzi o to, kto w nim jest

**Pytanie usera:** „hubów klientów nie podłączamy do żadnego VPN”, a Tailscale to nie VPN?

### 🔴 KOREKTA 2026-12-12 — nieprecyzyjne zdanie w 08, sekcja 4

Zdanie „Hubów klientów nie podłączamy do VPN” czytane obok „Tailscale zostaje” sugerowało, że Tailscale nie jest
VPN-em. Jest. Poprawnie: **w naszym VPN (Tailscale) są tylko nasze maszyny; żaden hub klienta nie należy na stałe
do żadnego VPN.**

- Tailscale: szyfrowane połączenia punkt–punkt na protokole WireGuard, sieć typu mesh [DOK — tailscale.com].
- W VPN: nasze komputery, hub testowy, serwer DEV, serwer wiadomości (do administracji).
- Hub klienta ma jedno połączenie: wychodzące, szyfrowane, do serwera wiadomości.
- **[DEDUKCJA]** Powody: członek VPN ma stałą drogę do pozostałych, czyli stały dostęp firmy do domu (odrzucone
  w decyzji 7); jeden przejęty komputer technika dawałby drogę do wszystkich domów; darmowy plan jest zastrzeżony
  do użytku niekomercyjnego (08).
- Zdalna konsola z decyzji 7 to połączenie do jednego huba na określony czas. Technika do wyboru przy budowie.
  Jedna z możliwości: „ephemeral nodes” Tailscale, czyli urządzenia dołączane osobnym rodzajem klucza, które po
  krótkiej bezczynności same znikają z sieci [DOK — tailscale.com]. **[DO SPRAWDZENIA]** koszt i licencja takiego
  użycia w działalności firmy.

**Zdanie do potwierdzenia:** Tailscale to nasz VPN do naszych maszyn. Headscale nie używamy. Żaden hub klienta
nie należy na stałe do żadnego VPN.

## 5. Decyzja 10: wspólny numer urządzenia i jak robią to inni

**Pytania usera:** czy przez Matter albo API Shelly nie da się wyciągnąć wspólnego ID? Co znaczy akapit z bloga
Home Assistanta? Jak robią to Tuya, Aqara, Sonoff?

### Czy jest wspólny numer

Nie ma jednego numeru wspólnego dla wszystkich dróg. Każda droga przedstawia urządzenie własnym numerem.

| Droga | Czym urządzenie się przedstawia |
|---|---|
| API Shelly | `mac` i `id` zbudowane z modelu i adresu MAC, np. `shellypro4pm-f008d1d8b8b8` [DOK — Shelly.GetDeviceInfo] |
| Matter | VendorID, ProductID i UniqueID z klastra Basic Information; UniqueID zmienia się po przywróceniu ustawień fabrycznych [DOK — Google] ; numer seryjny opcjonalny [DOK — kod HA] |
| Zigbee | adres IEEE radia; po nim rozpoznaje urządzenia Zigbee2MQTT [DOK — zigbee2mqtt.io] |

- **[DO SPRAWDZENIA]** na naszym Shelly Gen4: czy numer seryjny albo UniqueID z Mattera zgadza się z adresem MAC
  z API. Dokumentacja Shelly tego nie podaje. Wynik wpisać do listy sprzętu. #do-sprawdzenia
- #pulapka Numerom nie zawsze można wierzyć. Kod integracji Matter w Home Assistant pomija numery seryjne
  zawierające „test” oraz przypadek, w którym mostek podaje własny numer seryjny dla urządzeń, które mostkuje
  [DOK — `adapter.py`, gałąź `dev`, 12.12.2026].
- Shelly: Matter jest osobnym komponentem urządzenia. `Matter.GetConfig` zwraca `enable`, a `Matter.GetStatus`
  zwraca `num_fabrics`, czyli liczbę sieci Matter, do których urządzenie należy [DOK].
  **[DEDUKCJA]** Adapter Shelly może więc sam sprawdzić, czy urządzenie jest dodane także przez Matter.

### Home Assistant po ludzku

„Config entry” to jedno podłączone źródło, np. integracja Shelly albo integracja Matter.

- Do 2026.7: numery sprzętu (`connections`, `identifiers`) były unikalne w całym systemie. Dwa źródła z tym samym
  adresem MAC dawały jedną kartę urządzenia [DOK]. Integracja Shelly zgłasza adres MAC [DOK — `coordinator.py`].
- Trzy podane powody zmiany [DOK]: brak jednego źródła prawdy dla nazwy i modelu (sprzeczne wartości były
  odrzucane); karta urządzenia mieszała funkcje z kilku integracji; wieloletnie błędy, po których kilka urządzeń
  miało te same `connections`.
- Od 2026.8: karta urządzenia należy do jednego źródła, numery są unikalne tylko w obrębie źródła, a scalone
  wcześniej urządzenia zostały automatycznie rozdzielone [DOK].
- **[DEDUKCJA]** Home Assistant nie rozwiązał scalania, tylko z niego zrezygnował.

### Jak robią to inni

| Kto | Co robi | Źródło |
|---|---|---|
| Home Assistant | od 2026.8 nie scala: jedna karta na jedno źródło | [DOK] |
| Google Home | scala tylko wtedy, gdy chmura producenta poda `matterUniqueId`, `matterOriginalVendorId` i `matterOriginalProductId`; urządzenie musi być przypisane do domu; w aplikacji na iOS deduplikacja nie działa | [DOK] |
| Amazon Alexa | producent podaje Matter UniqueID w `additionalAttributes.customIdentifier`, żeby Alexa rozpoznała duplikat | [DOK] |
| Tuya / Smart Life | Tuya paruje urządzenie jako pierwszy administrator Matter i udostępnia je innym platformom; „Multiple Fabrics”: jedno urządzenie w kilku sieciach Matter | [DOK] |
| Sonoff / eWeLink | zaleca kolejność: najpierw eWeLink, potem kod Matter dla innej platformy | [DOK] |
| Sonoff / eWeLink | użytkownik: po dodaniu przełącznika M5 Matter do innej platformy w eWeLink pojawia się drugi wpis „Matter device” | [OPINIA — forum eWeLink, 21.01.2026] |
| Aqara | urządzenia dwuprotokołowe pracują w jednym trybie, Thread albo Zigbee; zmiana trybu to przywrócenie ustawień fabrycznych i ponowne dodanie | [DOK] |

### Co z tego wynika [DEDUKCJA]

1. Producenci unikają problemu jedną drogą główną. To ta sama zasada, co „jedna droga podłączenia na model”.
2. Scalanie po numerze działa u Google i Amazona, bo wymuszają numer na producencie. My możemy numer tylko
   odczytać i użyć go jako podpowiedzi.
3. Dwie drogi naraz nie zawsze są błędem: klient może dodać Shelly do Apple Home przez Matter, a nasz hub steruje
   nim własnym API. Na naszej liście jest wtedy jeden wpis.
4. Gdy dojdziemy do łączenia, najprostsza wersja to „ukryj drugi wpis”, a nie zlewanie dwóch źródeł w jedno
   urządzenie.

**Rekomendacja do potwierdzenia:** każdy model z listy sprzętu ma jedną ustaloną drogę podłączenia. Gdy urządzenie
mimo to pojawi się dwa razy, zostają dwa wpisy. Hub sam niczego nie scala; jeśli numery się zgadzają, podpowiada,
a decyduje człowiek. Nie w prototypie.

## 6. Co dalej

- Potwierdzenia usera do punktów 5, 6, 7, 8 i 10 oraz wybór następnego tematu: model danych (4) albo
  aktualizacje i kopie (14). Przyciski są na stronie.
- ✅ Zrobione 2026-12-12 za zgodą usera: karty w Plance, commit folderu `architektura/` (01–06e, README), korekta
  w `wyjasnienie-polnoc-poludnie.md`, notatka prawna [11](11-pytania-prawne-dostep-serwisowy.md).

---

## Źródła

Przeczytane 12.12.2026:
[MQTT 5.0, rozdział 4.10](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.html) ·
[Mosquitto: strona projektu](https://mosquitto.org/) ·
[Flutter: flavors](https://docs.flutter.dev/deployment/flavors) ·
[RODO, motyw 18](https://gdpr-info.eu/recitals/no-18/) ·
[RODO, art. 6](https://gdpr-info.eu/art-6-gdpr/) ·
[HA 2025.1: kopie szyfrowane domyślnie](https://www.home-assistant.io/blog/2025/01/03/release-20251/) ·
[HA: zestaw awaryjny z kluczem kopii](https://www.home-assistant.io/more-info/backup-emergency-kit/) ·
[Homey for Installers](https://homey.app/en-ie/news/introducing-homey-for-installers/) ·
[Tailscale: czym jest](https://tailscale.com/kb/1151/what-is-tailscale) ·
[Tailscale: ephemeral nodes](https://tailscale.com/kb/1111/ephemeral-nodes) ·
[HA: jedno urządzenie na jedno źródło](https://developers.home-assistant.io/blog/2026/07/21/device-registry-single-config-entry) ·
[HA: integracja Matter, adapter.py](https://github.com/home-assistant/core/blob/dev/homeassistant/components/matter/adapter.py) ·
[HA: integracja Shelly, coordinator.py](https://github.com/home-assistant/core/blob/dev/homeassistant/components/shelly/coordinator.py) ·
[Google: deduplikacja Matter i chmury](https://developers.home.google.com/matter/device-deduplication) ·
[Alexa: obiekty Discovery](https://developer.amazon.com/en-US/docs/alexa/device-apis/alexa-discovery-objects.html) ·
[Shelly: Shelly.GetDeviceInfo](https://shelly-api-docs.shelly.cloud/gen2/ComponentsAndServices/Shelly) ·
[Shelly: komponent Matter](https://shelly-api-docs.shelly.cloud/gen2/ComponentsAndServices/Matter) ·
[Tuya: architektura Matter](https://developer.tuya.com/en/docs/iot/Matter_technical_framework?id=Kd5alv7fmhgl9) ·
[Tuya: urządzenia Matter w SDK](https://developer.tuya.com/en/docs/app-development/matter_device?id=Kcr4v141qoldx) ·
[SONOFF: parowanie przez Matter](https://help.sonoff.tech/docs/How-to-pair-a-compatible-SONOFF-device-with-Matter) ·
[Forum eWeLink: M5 Matter widoczny dwa razy](https://forum.ewelink.cc/t/the-ewelink-app-shows-the-sonoff-m5-m-matter-over-wifi-twice/207350) ·
[Aqara: Dual Protocol](https://www.aqara.com/us/what-is-dual-protocol/) ·
[Zigbee2MQTT: urządzenia i grupy](https://www.zigbee2mqtt.io/guide/configuration/devices-groups.html)

Ze skrótu wyszukiwarki, 12.12.2026:
[Fibaro Home Center 3 Lite: instrukcja (kopia w serwisie z instrukcjami)](https://manualedistruzioni.it/fibaro/control-system/home-center-3-lite/user-manual/t156)

Nie udało się otworzyć: strona pomocy Homey o Matterze (błąd 403).

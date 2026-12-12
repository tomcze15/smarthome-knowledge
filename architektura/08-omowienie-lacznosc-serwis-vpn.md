# Omówienie decyzji: telefon poza domem, serwer wiadomości, serwis, VPN, dwa źródła

Spisane 2026-11-30. Źródło: odpowiedzi usera do audytu [07](07-audyt-architektury-porownanie-platform.md) z 30.11.2026,
nasze notatki [01](01-zdalny-dostep-mqtt.md), [02](02-tailscale-headscale-serwis.md),
[06c](06c-research-trudne-przypadki-2.md), [06e](06e-research-propozycja-i-pytania.md) i dokumentacje czytane
30.11.2026 (lista na końcu).
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).

Wersja graficzna (schemat opcji A i B, schemat dwóch źródeł, przyciski odpowiedzi): sekcja „Omówienie” na
<https://claude.ai/artifact/DRxzw2s8S2Tt3duMpNZE34>.

---

## 🎯 Wniosek

**Stan na 2026-12-12:** user odpowiedział. Decyzje 5 i 6 zatwierdzone, przy 7, 8 i 10 padły pytania.
Ciąg dalszy i dwie korekty do tej notatki:
[09-omowienie-runda-2-serwis-vpn-identyfikatory.md](09-omowienie-runda-2-serwis-vpn-identyfikatory.md).

User oznaczył 7 decyzji z audytu jako „chcę omówić”. Ta notatka omawia pięć z nich. W dniu spisania (30.11)
żadna nie była zatwierdzona: rekomendacje czekały na odpowiedź usera. Model danych (decyzja 4) oraz aktualizacje i kopie (14)
są osobnymi tematami w kolejce.

| Decyzja | Rekomendacja **[DEDUKCJA]** |
|---|---|
| 5. Telefon poza domem | opcja A: telefon łączy się z serwerem wiadomości, chmura tylko przenosi, uprawnienia sprawdza hub |
| 6. Serwer wiadomości | Mosquitto na start; obecny VPS tylko do testów, przed pierwszym klientem osobna maszyna |
| 7. Serwis | bez stałego dostępu, trzy stopnie; start od stopni 1 i 2; pytania prawne do osobnej notatki |
| 8. VPN | Tailscale dla naszych maszyn, Headscale nie używamy, hubów klientów nie podłączamy do VPN |
| 10. Dwa źródła | dwa wpisy, łączenie po potwierdzeniu; dodatkowo jedna droga podłączenia na model sprzętu |

## 1. Decyzja 5: jak telefon poza domem rozmawia z hubem

**Uwaga usera:** zna REST i nie rozumiał, co znaczy „telefon łączy się wprost z serwerem wiadomości”.

### Wyjaśnienie

- W REST telefon pyta, serwer odpowiada i rozmowa się kończy. Serwer nie może odezwać się pierwszy.
- Dom potrzebuje dwóch kierunków: polecenie do huba oraz zmiana w domu, która sama pokazuje się na telefonie.
- Serwer wiadomości (broker MQTT, np. Mosquitto) to program, z którym klienci trzymają stałe połączenie.
  `subscribe(kanał)` znaczy „chcę dostawać wszystko z tego kanału”, `publish(kanał, treść)` znaczy „podaj to
  wszystkim, którzy kanał obserwują”. Serwer nie rozumie treści, sprawdza tylko, kto się łączy i do czego ma prawo.
- REST nie znika: logowanie, lista hubów, przypisanie huba do konta i pakiet zostają w Supabase.
  Decyzja dotyczy tylko żywego kanału do huba.
- Odpowiedź na polecenie też jest wiadomością, z tym samym numerem polecenia (06e, punkt 5).

### Opcje

| Pytanie | A: wprost do serwera wiadomości | B: przez nasze API |
|---|---|---|
| Co piszemy w chmurze | nic do sterowania; logowanie i reguły dostępu do kanałów | serwer API: polecenia, uprawnienia, rozsyłanie stanu |
| Kto decyduje, czy osobie wolno | hub | API, więc chmura potrzebuje kopii listy uprawnień z huba |
| Czy chmura widzi treść | nie musi; szyfrowanie da się dołożyć (decyzja 9) | tak, szyfrowanie telefon ↔ hub przestaje być możliwe |
| Kod aplikacji | jedna rozmowa z hubem, dwie drogi dostarczenia | dwa zestawy wywołań albo API, które udaje hub |
| Zgodność z decyzją 1 | dosłowna | chmura zaczyna rozumieć i decydować |

### Jak robią to inni [DOK]

Samego REST nie stosuje żadna ze sprawdzonych marek. Każda dokłada stałe połączenie do zdarzeń na żywo.

- **Homey:** jedno API „HTTP + Socket.IO”, używane przez ich własną aplikację mobilną [DOK — api.developer.homey.app].
- **eWeLink:** HTTPS do logowania i listy urządzeń; polecenia i zmiany stanu zalecane przez WebSocket
  [DOK — dokumentacja API eWeLink].
- **Shelly Cloud:** API przez HTTPS z limitem jednego wywołania na sekundę i osobny dział „Real Time Events”
  [DOK — Cloud Control API].
- **AWS IoT Core:** klienci publikują i subskrybują przez MQTT albo MQTT przez WebSocket [DOK]. To wzór opcji A.
- **Home Assistant:** spoza domu ten sam interfejs co w domu, przez szyfrowany tunel [DOK — docs/configuration/remote].

### Rekomendacja [DEDUKCJA]

**Opcja A.** Decyzja 1 (zatwierdzona) mówi, że chmura tylko przekazuje, a B to zmienia. Uprawnienia i tak musi
sprawdzać hub, bo dom działa bez internetu.

🔴 #pulapka Dwa warunki, bez których A jest dziurawe:

1. Każda osoba ma własną parę kanałów do huba (do huba i od huba). Hub wysyła każdej osobie tylko to, co wolno jej
   widzieć. Jeden wspólny kanał stanu pokazałby cały dom domownikowi z ograniczeniami.
2. Hub sprawdza każde polecenie z zewnątrz tak samo jak polecenie z domu. Serwer wiadomości gwarantuje tylko,
   że na kanale danej osoby pisze ta osoba.

Otwarty szczegół techniczny, który nie zmienia decyzji: w aplikacji biblioteka MQTT albo zwykły WebSocket do małego
programu pośredniczącego, który sprawdza token i przekłada wiadomości na MQTT bez czytania treści. Do rozstrzygnięcia
przy karcie „Zaprojektować tematy MQTT i format wiadomości”.

## 2. Decyzja 6: który serwer wiadomości

**Uwaga usera:** warto zatwierdzić technologię; dzięki interfejsom łatwo ją potem wymienić.

**[DEDUKCJA]** User ma rację i tu wymiana jest tania: MQTT to standard, więc hub i aplikacja nie zależą od programu
serwera. Nie przenoszą się tylko sposób logowania i zapis reguł dostępu.

| Cecha | Mosquitto | EMQX |
|---|---|---|
| Licencja | otwarta, EPL / EDL [DOK — mosquitto.org] | od 5.9 Business Source License 1.1; jeden serwer na produkcji za darmo, klaster wymaga płatnej licencji [DOK — blog EMQX, 7.05.2025] |
| Logowanie | plik haseł, wtyczki albo brak logowania; wtyczka Dynamic Security zarządza kontami i rolami przez kanał `$CONTROL/dynamic-security/v1` [DOK] | wbudowane sprawdzanie tokenu JWT, klucze z adresu JWKS, reguły dostępu w polu `acl` tokenu [DOK] |
| Reguły dostępu | `pattern` z `%u` (nazwa użytkownika) i `%c` (identyfikator klienta) [DOK — mosquitto.conf] | w tokenie albo w bazie [DOK] |

- Odpowiedź na #do-sprawdzenia z notatki 01: Mosquitto **nie sprawdza tokenu JWT sam**, potrzebna jest wtyczka albo
  konta zakładane przez Dynamic Security [DOK].
- Supabase podpisuje tokeny kluczem asymetrycznym, a klucz publiczny wystawia pod adresem do pobrania; własne pola
  w tokenie dodaje „Custom Access Token Hook” [DOK]. **[DEDUKCJA]** To wystarcza dla EMQX i dla programu
  pośredniczącego z sekcji 1. Nie testowałem.
- **[DO SPRAWDZENIA]** Gdybyśmy kiedyś wybrali EMQX: czy nasz płatny serwis nie jest „usługą opartą bezpośrednio
  na EMQX” w rozumieniu ich licencji. Ogłoszenie tego nie rozstrzyga.

**Rekomendacja [DEDUKCJA]:** Mosquitto na start. Od pierwszego dnia: szyfrowanie, zero połączeń anonimowych, każdy
hub i każda osoba z własnym kontem ograniczonym wzorcem do własnych kanałów. Obecny VPS (stoi na nim SyncBite) tylko
do testów; przed pierwszym klientem osobna maszyna. Wracamy do tematu, gdy potrzebny będzie drugi serwer dla
niezawodności albo logowanie samym tokenem.

## 3. Decyzja 7: jak serwis dostaje się do huba klienta

**Uwaga usera:** tu wyjdzie najwięcej kwestii prawnych.

🔴 **KOREKTA 2026-12-12:** wpis „po zgłoszeniu klienta” przy stopniu 2 był za szeroki. Kopie i dane techniczne
hub wysyła sam, na podstawie umowy. Poprawny podział: 09, sekcja 3.

Propozycja **[DEDUKCJA]**: trzy stopnie dostępu, każdy do sprawdzenia prawnie osobno.

| Stopień | Co robimy | Co widzimy | Kiedy |
|---|---|---|---|
| 1. Stan zdrowia huba | hub sam zgłasza: działa / nie, wersja, dysk, błędy programów | dane techniczne | stale, gdy hub ma internet |
| 2. Polecenia z zamkniętej listy | „przyślij logi”, „uruchom ponownie program”, „zainstaluj aktualizację”, „zrób kopię” | logi mogą zawierać nazwy urządzeń i zdarzenia z domu | po zgłoszeniu klienta |
| 3. Tunel (zdalna konsola) | technik loguje się na hub | wszystko | tylko po włączeniu przełącznika w aplikacji; sam się wyłącza; każde wejście zapisane |

**Rekomendacja [DEDUKCJA]:** zatwierdzić zasadę z karty, zacząć od stopni 1 i 2, stopień 3 budować dopiero, gdy
prawdziwe zgłoszenia pokażą, że jest potrzebny.

### Pytania do prawnika #do-sprawdzenia

To są pytania, nie odpowiedzi. Żadnego nie rozstrzygałem.

1. RODO: logi huba są danymi osobowymi domowników. Podstawa czytania ich przez serwis: umowa czy zgoda?
   Co z domownikami, którzy umowy nie podpisywali?
2. Kto jest administratorem danych zapisanych na hubie: klient czy my? Czy potrzebna jest umowa powierzenia?
3. Kodeks karny, art. 267 § 2: „kto bez uprawnienia uzyskuje dostęp do całości lub części systemu
   informatycznego” [DOK — tekst z serwisu lexlege.pl, stan na 30.11.2026]. Jak zapisywać zgodę klienta na sesję?
4. Stopień 1: czy stałe wysyłanie danych technicznych wymaga zgody, czy wystarczy informacja?
5. CRA, pełne wymagania od 11.12.2027 ([../jak-kupowac-sprzet-bez-loterii.md](../jak-kupowac-sprzet-bez-loterii.md)):
   jak opisać zdalny dostęp producenta w ocenie ryzyka i czy musi być domyślnie wyłączony?
6. Instalator: czy dostaje dostęp i kto za niego odpowiada?
7. Jak długo i gdzie trzymamy logi pobrane od klienta.

## 4. Decyzja 8: Tailscale czy własny Headscale

**Uwaga usera:** może ze względu na bezpieczeństwo nie warto bawić się w Headscale, tylko skorzystać z firm,
które się w tym specjalizują?

- Headscale opisuje swój cel tak: serwer dla hobbystów i osób stawiających usługi u siebie, do projektów
  i laboratoriów, jedna sieć, „suitable for a personal use, or a small open-source organisation”
  [DOK — README projektu].
- Tailscale, cennik [DOK]: Personal 0 $, do 6 użytkowników, 50 zasobów otagowanych (kolejne 1 $ miesięcznie),
  **zastrzeżony do użytku niekomercyjnego**; Standard 8 $ za użytkownika miesięcznie; Premium 18 $.
  To odpowiada na #do-sprawdzenia z notatki 02: darmowy plan nie jest dla firmy.

🔴 **KOREKTA 2026-12-12:** zdanie „Hubów klientów nie podłączamy do VPN” było nieprecyzyjne, bo Tailscale też
jest VPN-em. Poprawnie: w naszym VPN są tylko nasze maszyny, a żaden hub klienta nie należy na stałe do żadnego
VPN. Wyjaśnienie: 09, sekcja 4.

**Rekomendacja [DEDUKCJA]:** Tailscale zostaje dla naszych maszyn (komputery, VPS, huby testowe). Headscale nie
używamy. Gdy to zacznie być działalność firmy: plan Standard. Hubów klientów nie podłączamy do VPN (decyzja 7).
Do decyzji usera: wyłączenie serwera Headscale w Oracle Cloud, z którego według notatki 02 nikt nie korzysta.

## 5. Decyzja 10: to samo urządzenie widziane dwa razy

**Uwaga usera:** nie rozumiał opisu.

Niektóre urządzenia da się podłączyć do huba dwiema drogami naraz. Przykład: Shelly Gen4 ma Wi-Fi z własnym API,
Zigbee i Matter ([../shelly/11-moduly-dopuszkowe-wybor.md](../shelly/11-moduly-dopuszkowe-wybor.md)). Dodany dwiema
drogami daje hubowi dwa zgłoszenia o tym samym sprzęcie, a w aplikacji dwie „lampy w salonie”.

| Możliwość | Ocena |
|---|---|
| Hub scala sam po numerze sprzętu | Home Assistant wycofał to w 2026.8 (06c, rozdział 2.12) |
| Dwa wpisy, hub proponuje połączenie, użytkownik potwierdza | to mówi karta |
| Dwa wpisy na zawsze | najprostsze, bałagan na liście |

**Rekomendacja [DEDUKCJA]:** zatwierdzić kartę bez zmian. Dodatkowa zasada: lista sprzętu jest zamknięta, więc
dla każdego modelu ustalamy jedną drogę podłączenia. Dwa wpisy pojawią się wtedy tylko przez pomyłkę instalatora.

## 6. Homey jako konkurent

Pytanie usera: czy Homey, skoro ma usługi w cenie sprzętu, jest naszym głównym konkurentem?

Fakty [DOK — homey.app/pl-pl/homey-pro, 30.11.2026]:

- Homey Pro 449 €, w promocji 399 €. Homey Pro mini 279 €, w promocji 249 €.
- W cenie: Advanced Flow, Energy, Dashboards, Insights oraz usługi w chmurze (zdalny dostęp, sklep z aplikacjami,
  integracja z asystentami głosowymi). Kopie w chmurze 10 € rocznie.
- Strona po polsku; zasilacz dobierany do kraju wysyłki.
- [DOK — skrót] Od lipca 2024 r. 80% udziałów w Athom ma LG, z planem wykupu reszty w trzy lata.

Ocena **[DEDUKCJA]**:

1. Pod względem produktu to najbliższy konkurent. Pod względem sprzedaży nie do końca: Homey’a klient kupuje
   i ustawia sam, my sprzedajemy hub z montażem i serwisem.
2. Ceną sprzętu nie wygramy. Nasz zestaw to mini komputer i dwa radia. Ceny ASUS NUC 14 nie sprawdzałem.
3. 🔴 Tego, co Homey daje w cenie (zdalny dostęp, panel energii, historia, zaawansowane reguły), nie sprzedamy
   jako płatnego pakietu. Płatne może być to, czego Homey nie daje: montaż, serwis z czasem reakcji, nadzór nad
   hubem, pomoc człowieka. Zob. [../ocena-szczera-modelu.md](../ocena-szczera-modelu.md), punkt o subskrypcji.
4. W sprzedaży przez instalatorów bliższym sąsiadem jest Fibaro. **[DO SPRAWDZENIA]** systemy przewodowe sprzedawane
   przez instalatorów (Grenton, Ampio, Loxone) nie były w audycie.

## 7. Sonoff Dongle Max to jedno radio

User podał Dongle Max jako przykład radia do huba. [DOK — CNX Software, 17.09.2025; serwis branżowy, nie producent;
strona sonoff.tech odpowiedziała błędem 429]: fabrycznie pracuje jako koordynator Zigbee, obsługuje też tryby
Zigbee Router, Thread RCP i „MultiPAN (Experimental)”. Cena 42,90 $.

**[DEDUKCJA]** Do Zigbee i Thread naraz potrzebne są dwie sztuki. To zgodne z zatwierdzoną decyzją 13.

## 8. Co dalej

- Odpowiedzi usera do punktów 5, 6, 7, 8 i 10 (przyciski na stronie).
- Decyzja 4: model danych jako następny etap, w formie strony z modelem narysowanym na prawdziwych urządzeniach.
- Decyzja 14: wyjaśnienie od podstaw, jak działają aktualizacje huba i kopie zapasowe.
- Osobna notatka prawna do siedmiu pytań z sekcji 3, jeśli user ją zleci.

---

## Źródła

Przeczytane 30.11.2026:
[Homey Pro, strona polska](https://homey.app/pl-pl/homey-pro/) ·
[Homey Web API](https://api.developer.homey.app/) ·
[eWeLink: API](https://coolkit-technologies.github.io/eWeLink-API/#/en/APICenterV2) ·
[Shelly: Cloud Control API](https://shelly-api-docs.shelly.cloud/cloud-control-api/) ·
[AWS IoT Core: protokoły](https://docs.aws.amazon.com/iot/latest/developerguide/protocols.html) ·
[HA: zdalny dostęp](https://www.home-assistant.io/docs/configuration/remote/) ·
[Mosquitto: strona projektu](https://mosquitto.org/) ·
[Mosquitto: metody logowania](https://mosquitto.org/documentation/authentication-methods/) ·
[Mosquitto: Dynamic Security](https://mosquitto.org/documentation/dynamic-security/) ·
[Mosquitto: mosquitto.conf](https://mosquitto.org/man/mosquitto-conf-5.html) ·
[EMQX: JWT](https://docs.emqx.com/en/emqx/latest/access-control/authn/jwt.html) ·
[EMQX: licencja BSL 1.1](https://www.emqx.com/en/blog/adopting-business-source-license-to-accelerate-mqtt-and-ai-innovation) ·
[Supabase: klucze podpisujące](https://supabase.com/docs/guides/auth/signing-keys) ·
[Supabase: Custom Access Token Hook](https://supabase.com/docs/guides/auth/auth-hooks/custom-access-token-hook) ·
[Headscale: README](https://github.com/juanfont/headscale) ·
[Tailscale: cennik](https://tailscale.com/pricing) ·
[Kodeks karny, art. 267](https://lexlege.pl/kk/art-267/) ·
[CNX Software: SONOFF Dongle Max](https://www.cnx-software.com/2025/09/17/sonoff-dongle-max-dongle-m-poe-based-zigbee-thread-gateway-esp32-mg24/)

Ze skrótu wyszukiwarki, 30.11.2026:
[LG: przejęcie Athom](https://www.lg.com/global/newsroom/news/corporate/lg-acquires-athom-to-advance-ai-enabled-intelligent-space-business/)

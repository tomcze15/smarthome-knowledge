# Omówienie, runda 3: CI/CD, zgoda na serwis, trzy koszyki danych, klucz do kopii

Spisane 2026-12-12. Źródło: druga tura odpowiedzi usera z 12.12.2026 (do rundy 2 z notatki
[09](09-omowienie-runda-2-serwis-vpn-identyfikatory.md)), nasze notatki [02](02-tailscale-headscale-serwis.md)
i [04](04-model-danych-urzadzen.md) oraz dokumentacje i przepisy czytane 12.12.2026 (lista na końcu).
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).

Wersja graficzna (trzy schematy, przyciski odpowiedzi): sekcja „Runda 3” na
<https://claude.ai/artifact/DRxzw2s8S2Tt3duMpNZE34>.
Przepisy do pytań o serwis: [11-pytania-prawne-dostep-serwisowy.md](11-pytania-prawne-dostep-serwisowy.md).

---

## 🎯 Wniosek

User przy wszystkich pięciu potwierdzeniach z rundy 2 zaznaczył „mam jeszcze pytania”, wybrał **model danych**
jako następny temat i dał cztery zgody na porządki (A–D).

| Punkt | Pytanie usera | Odpowiedź w jednym zdaniu |
|---|---|---|
| 5 | czy to bezpieczny, rozwojowy i dobry kierunek? | tak; słaby punkt to serwer wiadomości, dopóki wiadomości nie są podpisane |
| 6 | chcę CI/CD i dobrze zaplanowany proces; czy firmy robią inaczej? | trzy środowiska to standard; dokładamy CI/CD w małej wersji od pierwszego dnia |
| 7 | zgoda w aplikacji jest złudna; odcinanie się od danych; kto ma klucz do kopii; czy zobaczę hub na żywo | kilka dróg zgody; trzy koszyki danych; klucz nigdy tylko na hubie; hub widać na żywo |
| 8 | czemu to poruszyłem, skoro było ustalone od początku | karta leżała w „Do decyzji”; realne pytanie to tylko „Headscale zostaje czy nie” |
| 10 | wytłumacz; czy droga Aqary jest najsensowniejsza | robimy to samo co Aqara, ale w kreatorze dodawania, nie w urządzeniu |

Stan decyzji bez zmian: 8 zatwierdzonych, 3 czekają na potwierdzenie, 2 w kolejce.

**Ciąg dalszy 2026-12-15:** user zatwierdził punkty 5 i 10, przy 8 napisał „spoko”, przy 6 i 7 zostały pytania.
Odpowiedzi i 🔴 korekta do sekcji 3.3 (spis urządzeń po zgodzie, nie „zawsze”):
[12-omowienie-runda-4-role-statystyka-klucz.md](12-omowienie-runda-4-role-statystyka-klucz.md).

**Zrobione za zgodą usera 2026-12-12:** A karty w Plance (3, 5, 6, 9 w „Ustalone”, nowe karty dla 1, 2, 12, 13,
14 i dla procesu); B folder `architektura/` w repozytorium (commit 365dee6); C korekta
w [../wyjasnienie-polnoc-poludnie.md](../wyjasnienie-polnoc-poludnie.md); D notatka prawna 11.

## 1. Decyzja 6: środowiska i CI/CD

**Uwaga usera:** nie wiem, czy to dobry kierunek. Chcę CI/CD, jeśli ma sens. To moja pierwsza aplikacja robiona
jak w prawdziwej firmie i chcę mieć dobrze zaplanowany cały proces wdrażania i testowania.

- Trzy środowiska to standard; firmy nazywają je local, staging, production.
- **CI:** po każdym wypchnięciu kodu automat uruchamia testy i buduje program.
  **CD:** po przejściu testów automat wgrywa wersję na DEV; na produkcję dopiero po zatwierdzeniu.
- Zasada: środowiska mają być jak najbardziej podobne, a to, co je różni (adresy, hasła, klucze), leży
  w konfiguracji, nie w kodzie [DOK — 12factor.net, „dev/prod parity” i „config”].
- GitHub Actions: zadanie przypisane do „środowiska” może czekać na zatwierdzenie [DOK].
- Koszt: plan GitHub Free ma dla prywatnych repozytoriów pulę 12 USD miesięcznie; minuta zwykłej maszyny z Linuksem
  to 0,006 USD, czyli 2000 minut; publiczne repozytoria nie zużywają puli [DOK — docs.github.com, 12.12.2026].
- Supabase: osobny projekt testowy i produkcyjny, zmiany w bazie jako pliki migracji testowane i wgrywane przez
  automat [DOK — „Managing Environments”].
- Flutter: automatyczne budowanie i wysyłka do testerów narzędziem fastlane [DOK].

**Trzy rzeczy do wydawania, każda inną drogą [DEDUKCJA]:**

| Co | Na DEV | Do klientów | Czego nie cofniemy szybko |
|---|---|---|---|
| chmura (serwer wiadomości, baza kont) | sama, po scaleniu zmiany | po zatwierdzeniu, w minuty | zmiany w bazie |
| aplikacja | wersja testowa: TestFlight (do 100 testerów wewnętrznych), test wewnętrzny Google Play (do 100) [DOK] | przez sklepy, po ich sprawdzeniu; Google Play pozwala wydawać etapami, na rosnący procent użytkowników [DOK] | klient może mieć starą wersję miesiącami |
| oprogramowanie huba | nasze huby testowe | etapami: nasze huby → kilku klientów → wszyscy | hub stoi u klienta |

- Wzór dla hubów: Home Assistant wydaje stabilną wersję w pierwszą środę miesiąca, po około tygodniu bety
  testowanej przez chętnych [DOK — home-assistant.io/faq/release].
- #pulapka Google Play: konto osobiste założone po 13.11.2023 musi przed publikacją przejść test zamknięty
  z co najmniej 12 testerami przez 14 dni bez przerwy [DOK]. Wpisać w harmonogram przed pierwszym klientem.
- #pulapka Aplikacja i hub u klienta rzadko mają tę samą wersję, więc format wiadomości dostaje numer wersji od
  pierwszego dnia [DEDUKCJA]. Do uwzględnienia przy karcie o formacie wiadomości.
- 🔴 Sprawdzone 2026-12-12: `/home/tomcze15/smarthome/core` **nie jest repozytorium git**; `sandbox-app` jest,
  ale bez zdalnego repozytorium. Bez repozytorium nie ma CI. To krok zerowy.

**Rekomendacja do potwierdzenia:** trzy środowiska zostają i nie dzielą niczego. CI/CD w małej wersji: testy
i budowa po każdym wypchnięciu kodu, DEV wdraża się sam, produkcja po zatwierdzeniu. Aktualizacje hubów etapami.
Pełny plan procesu (gałęzie, rodzaje testów, emulator urządzeń z [05](05-emulator-urzadzen.md), numeracja wersji)
to osobny temat; karta w Plance „Jak wytwarzamy i wdrażamy: środowiska, testy, CI/CD”.

## 2. Decyzja 5: czy to bezpieczny, rozwojowy i dobry kierunek

Odpowiedź: tak. Wszystko poniżej to **[DEDUKCJA]**, moja ocena.

- **Bezpieczny:** w chmurze nie ma listy urządzeń, reguł ani historii, więc włamanie do chmury nie daje obrazu domu.
- ⚠️ **Słaby punkt:** serwer wiadomości. Kto by go przejął, mógłby wysyłać polecenia jako dowolny domownik,
  dopóki wiadomości nie są podpisane kluczem telefonu. To szyfrowanie treści z decyzji 9 (nie w pierwszej wersji,
  format ma na nie pozwalać). #pulapka
- **Rozwojowy:** nowa funkcja domu to zmiana w hubie i aplikacji, bez zmian w chmurze. Panel WWW, most Matter
  i asystent głosowy to kolejni rozmówcy na tym samym kanale.
- **Koszt 1:** aplikacja ma dwie drogi do huba; obie niosą ten sam format wiadomości (zapisane w karcie Planki).
- **Koszt 2:** gdy hub nie ma internetu, poza domem aplikacja pokazuje ostatni znany stan.
- Przez chmurę i tak przejdą: powiadomienia na telefon (serwery Apple i Google), zaproszenie domownika, płatności.
  W powiadomieniu nie może lecieć treść z domu. #do-sprawdzenia przy projekcie powiadomień.

Zdanie do potwierdzenia bez zmian (09, sekcja 1), z dopiskiem „jednym formatem wiadomości na obu drogach”.

## 3. Decyzja 7: zgoda, dane, kopie

### 3.1 „To złudne, technik i tak może wejść. A gdy aplikacja nie działa?”

- User ma rację: kto pisze oprogramowanie huba i wysyła aktualizacje, technicznie może wszystko. Dotyczy to każdego
  producenta. Zasada daje trzy inne rzeczy: nie ma stale otwartych drzwi, wejście nie jest jednym kliknięciem
  jednej osoby, każde wejście zostawia na hubie ślad widoczny dla klienta. Obiecujemy „każde wejście zobaczysz”,
  a nie „nie jesteśmy w stanie wejść”. **[DEDUKCJA]**
- Zgoda nie może zależeć od tej jednej rzeczy, która nie działa. Kilka dróg, jeden przełącznik na hubie **[DEDUKCJA]**:

| Droga zgody | Działa, gdy | Nie działa, gdy |
|---|---|---|
| aplikacja, przez chmurę | aplikacja nie widzi huba w sieci domowej, ale telefon i hub mają internet | aplikacja się nie uruchamia |
| strona konta w przeglądarce | aplikacja nie działa wcale | hub nie ma internetu |
| przycisk na hubie | klient nie ma telefonu albo konta pod ręką | hub nie ma internetu |
| zgoda z góry, w pakiecie z opieką | klient nie chce być pytany | — |

- Hub bez internetu: zdalnie nie wejdzie nikt. Zostaje telefon albo wizyta.
- Inni: Homey wysyła właścicielowi powiadomienie do zatwierdzenia [DOK]; Victron ma na urządzeniu przełącznik
  „Remote Support”, domyślnie wyłączony, po włączeniu urządzenie samo otwiera połączenie do serwisu
  [DOK — skrót, kopia instrukcji Cerbo GX]; Fibaro „Support Access” [DOK — skrót].
- **[DO SPRAWDZENIA]** na NUC-u: czy krótkie naciśnięcie przycisku zasilania da się odczytać w programie.

### 3.2 „Zgoda w umowie: czy łatwo to zmienimy?”

Tak, jeśli zgody są od początku **listą przełączników na hubie** (stan zdrowia, spis urządzeń, statystyka, logi
techniczne, kopie), widoczną w aplikacji. Granica jest prawna: zawęzić można zawsze, rozszerzyć u obecnych klientów
dopiero za ich zgodą. Zgodę trzeba umieć wykazać i musi się dać cofnąć równie łatwo, jak ją dano
[DOK — RODO art. 7]. Polska ustawa dopuszcza zgodę wyrażoną ustawieniami programu albo konfiguracją usługi
[DOK — Prawo komunikacji elektronicznej, art. 399 ust. 2].

### 3.3 „Czy odcinanie się od danych to dobre posunięcie?”

Nie odcinamy się. Trzy koszyki **[DEDUKCJA]**:

| Koszyk | Co w nim jest | Kto i kiedy widzi |
|---|---|---|
| 1. Techniczne | żyje / nie żyje, stan zdrowia, błędy programów, wersje, **spis urządzeń** | my, stale |
| 2. Statystyka bez nazw | ile urządzeń, ile reguł, których funkcji się używa | my, zbiorczo; klient może wyłączyć |
| 3. Życie domu | historia zdarzeń, nazwy pokoi i osób, stany urządzeń | zostaje na hubie; technik przy zgłoszeniu albo alarmie, ze śladem |

- **Spis urządzeń to propozycja usera z 12.12.** W spisie: producent, model, wersja oprogramowania, droga
  podłączenia (Zigbee, Matter, API Shelly), jakość połączenia. Poza spisem: nazwy nadane przez klienta i stany.
- Różnica wobec e-commerce: tam dane opisują sprzedaż firmy, tu rozkład dnia ludzi. Zbieranie pełnych logów na zapas
  łamałoby też zatwierdzoną decyzję 1.
- Dane mają być ograniczone do tego, co niezbędne do celu [DOK — RODO art. 5 ust. 1 lit. c]; ochronę danych wbudowuje
  się w projekt [DOK — art. 25]; osoba z dostępem przetwarza dane tylko na polecenie [DOK — art. 32 ust. 4].
- Pełne logi nie znikają: leżą na hubie przez ustalony czas i technik pobiera je, gdy są potrzebne.

🔴 **Znalezisko z notatki 11:** dostęp do informacji zapisanej w urządzeniu użytkownika wymaga jego zgody, chyba że
jest konieczny do usługi, której sam zażądał [DOK — dyrektywa 2002/58/WE art. 5 ust. 3; PKE art. 399]. Europejska
Rada Ochrony Danych: urządzenie IoT podłączone do sieci publicznej jest takim urządzeniem, a wysyłanie z niego
danych na serwer jest „uzyskaniem dostępu”; dotyczy to każdej informacji, nie tylko danych osobowych
[DOK — wytyczne 2/2023, pkt 10 i 60]. **[DEDUKCJA]** Kopie w płatnym pakiecie i stan zdrowia w pakiecie z opieką
to mocny przypadek „usługi zażądanej”. Spis urządzeń i statystyka służą nam, więc bezpieczniej oprzeć je na zgodzie
w ustawieniach. Do prawnika.

### 3.4 „Kto szyfruje kopię i co, gdy hub się spali?”

#pulapka Klucz **nie może leżeć tylko na hubie**. Reszta do rozstrzygnięcia w temacie 14. Kierunek **[DEDUKCJA]**:

| Wariant | Kto umie odczytać | Spalony hub | Zginął hub, telefon i zestaw awaryjny |
|---|---|---|---|
| klucz tylko na hubie | nikt poza hubem | kopia bezużyteczna | — |
| hub + telefon właściciela + zestaw awaryjny | tylko klient | dom wraca z telefonu | kopia przepada |
| jak wyżej + klucz przechowany u nas, do wyboru | klient i my | dom wraca, także bez klienta | dom wraca |

- Szyfruje hub, zanim cokolwiek wyśle.
- Telefon: schowek systemu na hasła; pakiet `flutter_secure_storage` używa Keychain na iOS i własnego szyfrowania
  na Androidzie [DOK — pub.dev].
- Zestaw awaryjny z kluczem: tak robi Home Assistant [DOK].
- „Przechowajcie mój klucz” to świadomy wybór klienta i kandydat do wyższego pakietu.

### 3.5 „Nie będę widział na żywo, czy hub żyje?”

Będzie widać. To nie ma związku z VPN ani ze zdalną konsolą.

- Hub co ustalony czas daje znak życia („Keep Alive”); gdy serwer nie usłyszy niczego przez półtora takiego okresu,
  zamyka połączenie [DOK — MQTT 5.0, 3.1.2.10].
- Przy łączeniu hub zostawia „ostatnią wolę” („Will Message”); serwer ogłasza ją, gdy połączenie zniknie bez
  pożegnania [DOK — MQTT 5.0, 3.1.2.5].
- Panel serwisowy: lista hubów z kropką żyje / nie żyje i stanem zdrowia. Zdalna konsola to rzadki trzeci stopień.

🔴 **KOREKTA 2026-12-15:** zdanie „spis urządzeń hub wysyła sam” gryzło się ze znaleziskiem z sekcji 3.3.
Poprawiona wersja zasady jest w [12](12-omowienie-runda-4-role-statystyka-klucz.md), sekcja 2.

**Nowa wersja zasady do potwierdzenia:** dane dzielimy na trzy koszyki. Techniczne i spis urządzeń hub wysyła sam.
Statystykę bez nazw klient może wyłączyć. Życie domu zostaje na hubie; technik sięga po nie przy zgłoszeniu albo
alarmie i zostawia ślad. Zgody są listą przełączników na hubie. Na zdalną konsolę klient zgadza się jedną z kilku
dróg: w aplikacji, na stronie konta, przyciskiem na hubie albo z góry, w pakiecie z opieką.

## 4. Decyzja 8: dlaczego to poruszyłem

User: „takie ustalenia były od samego początku”. To prawda: [02](02-tailscale-headscale-serwis.md), sekcja 4,
mówi o hubach klientów „VPN raczej nie” (27.10.2026).

- Karta „Czy na teraz zostajemy przy Tailscale zamiast Headscale?” leżała w Plance w „Do decyzji”, a 30.11 user
  zaznaczył „chcę omówić” z uwagą o rezygnacji z Headscale. Jedyne realne pytanie karty: czy Headscale zostaje.
- Zdanie o hubach klientów dopisałem, żeby zamienić „raczej nie” na „nie”. Wyszło nieprecyzyjnie (korekta w 08).

**Do potwierdzenia:** Tailscale zostaje do naszych maszyn, nieużywany serwer Headscale w Oracle Cloud user wyłącza.
Stan hubów klientów widzimy na żywo przez serwer wiadomości, bez VPN.

## 5. Decyzja 10: jedna droga na model, po ludzku

1. Kreator „Dodaj urządzenie”: klient wybiera model z listy. Lista sprzętu mówi, którą drogą ten model podłączamy,
   i kreator prowadzi tylko nią. Powstaje jeden wpis.
2. Drugi wpis może powstać tylko wtedy, gdy klient doda to samo urządzenie drugi raz inną furtką (np. zeskanuje
   kod Matter z obudowy). Hub dostaje wtedy zgłoszenie z innym numerem.
3. Hub nie zgaduje. Zostają dwa wpisy. Jeśli numery sprzętu się zgadzają, hub pyta: „To chyba to samo. Ukryć?”.
4. Decyduje człowiek. Polecenia idą nadal drogą z listy sprzętu.

- Aqara robi to samo w urządzeniu: jeden tryb naraz, zmiana trybu to ustawienia fabryczne i dodanie od nowa [DOK].
  Może, bo sama produkuje urządzenia. My wymuszamy jedną drogę tam, gdzie mamy władzę: w kreatorze. **[DEDUKCJA]**
- Shelly: Matter działa obok własnego API i da się go wyłączyć poleceniem `Matter.SetConfig` [DOK]. Nie robimy
  tego klientowi po cichu, bo może mieć to urządzenie przez Matter w Apple Home. **[DEDUKCJA]**
- #pulapka Drogę dla modelu wybieramy raz; późniejsza zmiana oznacza dla klientów dodanie urządzenia od nowa albo
  migrację po naszej stronie. Wybieramy drogę, która daje więcej (zob.
  [../wyjasnienie-polnoc-poludnie.md](../wyjasnienie-polnoc-poludnie.md)).
- Dwa wpisy realnie grożą tylko urządzeniom spoza listy sprzętu.
- #do-sprawdzenia przy pierwszej lekcji modelu danych, na Shelly usera: numer z Mattera kontra `mac` z API.

Rekomendacja bez zmian (09, sekcja 5), z dopiskiem „wymuszona w kreatorze dodawania”.

## 6. Co dalej

- Potwierdzenia usera do punktów 5, 6, 7, 8, 10 i trzy nowe pytania: kiedy planujemy proces, czy zakładamy
  repozytorium dla `core`, kierunek dla klucza do kopii. Przyciski są na stronie.
- **Następny temat: model danych (4).** Do narysowania modelu na prawdziwych urządzeniach potrzebna jest lista
  tego, co przyszło do usera (modele Shelly i Sonoff).

---

## Źródła

Przeczytane 12.12.2026:
[Twelve-Factor: dev/prod parity](https://12factor.net/dev-prod-parity) ·
[Twelve-Factor: config](https://12factor.net/config) ·
[GitHub Actions: środowiska wdrożeń](https://docs.github.com/en/actions/concepts/workflows-and-actions/deployment-environments) ·
[GitHub: użycie wliczone w plan](https://docs.github.com/en/billing/reference/product-usage-included) ·
[GitHub Actions: rozliczanie](https://docs.github.com/en/billing/concepts/product-billing/github-actions) ·
[Supabase: Managing Environments](https://supabase.com/docs/guides/deployment/managing-environments) ·
[Flutter: continuous delivery](https://docs.flutter.dev/deployment/cd) ·
[Google Play: ścieżki testów](https://support.google.com/googleplay/android-developer/answer/9845334) ·
[Google Play: wydawanie etapami](https://support.google.com/googleplay/android-developer/answer/6346149) ·
[Google Play: wymóg testów dla nowych kont osobistych](https://support.google.com/googleplay/android-developer/answer/14151465) ·
[Apple: TestFlight](https://developer.apple.com/testflight/) ·
[Home Assistant: jak wychodzą wydania](https://www.home-assistant.io/faq/release/) ·
[MQTT 5.0, rozdziały 3.1.2.5 i 3.1.2.10](https://docs.oasis-open.org/mqtt/mqtt/v5.0/os/mqtt-v5.0-os.html) ·
[RODO art. 5](https://gdpr-info.eu/art-5-gdpr/) · [art. 7](https://gdpr-info.eu/art-7-gdpr/) ·
[art. 25](https://gdpr-info.eu/art-25-gdpr/) · [art. 32](https://gdpr-info.eu/art-32-gdpr/) ·
[Dyrektywa 2002/58/WE, tekst skonsolidowany](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02002L0058-20091219) ·
[Prawo komunikacji elektronicznej, tekst ogłoszony](https://api.sejm.gov.pl/eli/acts/DU/2024/1221/text.html) ·
[EROD, wytyczne 2/2023, wersja 2.0](https://www.edpb.europa.eu/system/files/2024-10/edpb_guidelines_202302_technical_scope_art_53_eprivacydirective_v2_en_0.pdf) ·
[flutter_secure_storage](https://pub.dev/packages/flutter_secure_storage)

Ze skrótu wyszukiwarki, 12.12.2026:
[Victron Cerbo GX: instrukcja (kopia w serwisie z instrukcjami)](https://libble.eu/victron-cebro-gx/online-manual-1005568/?page=0055)

Źródła o Homey, Fibaro, Home Assistant, Aqarze i Shelly: lista w [09](09-omowienie-runda-2-serwis-vpn-identyfikatory.md).

Nie udało się otworzyć: oficjalna strona Victrona o zdalnym wsparciu, instrukcja Fibaro HC3 (błąd 403), strony
Homey i Hubitat o kopiach (błąd 404). Kopie u innych marek zostają do tematu 14.

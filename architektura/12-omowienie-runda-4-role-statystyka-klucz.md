# Omówienie, runda 4: role i zakresy, wyłącznik statystyki, klucz do kopii, budowa core

Spisane 2026-12-15. Źródło: odpowiedzi usera z 15.12.2026 (do rundy 3 z notatki
[10](10-omowienie-runda-3-proces-dane-kopie.md)), nasze notatki
[03](03-pierwsze-uruchomienie-i-parowanie.md) i [11](11-pytania-prawne-dostep-serwisowy.md) oraz dokumentacje
i przepisy czytane 15.12.2026 (lista na końcu).
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).

Wersja graficzna (trzy rysunki, przyciski odpowiedzi): sekcja „Runda 4” na
<https://claude.ai/artifact/DRxzw2s8S2Tt3duMpNZE34>.

---

## 🎯 Wniosek

| Punkt | Odpowiedź usera 15.12 | Co z tego wynika |
|---|---|---|
| 5 | zatwierdzam | ✅ doprecyzowanie zamknięte |
| 10 | zatwierdzam | ✅ #decyzja, karta w „Ustalone” |
| 8 | w tekście „spoko”, w przycisku „mam jeszcze pytania” | przyjęte jako ✅; karta w „Ustalone”; user wyłącza Headscale |
| 6 | mam jeszcze pytania (bez pytania w tekście) | ⏳ dopytane na stronie |
| 7 | trzy uwagi: role i logi, wyłącznik statystyki, klucz | ⏳ nowa wersja zasady do potwierdzenia |
| E | proces planujemy równolegle, jako lekcje | zapisane w karcie o procesie |
| F | repozytorium dla `core`: nie, najpierw budowa folderów | nowy temat „Budowa core” |
| G | „wolę, żebyśmy zawsze mieli klucz” | do tematu 14; moja propozycja w sekcji 3 |

Stan decyzji: **10 zatwierdzonych, 1 czeka (punkt 7), 2 w kolejce (4 i 14)**. Przy punkcie 6 otwarte zostaje
uzupełnienie o CI/CD. Nowe tematy: budowa `core`; role i zakresy dostępu.

User potwierdził też dwie rzeczy z rundy 3: zgoda na zdalną konsolę nie może iść tylko przez aplikację, a po
„życie domu” technik sięga tylko przy zgłoszeniu albo alarmie.

---

## 1. Kto u nas co widzi: role i zakresy

**Uwaga usera:** w IdoSellu klient nie widzi wszystkich logów, a support widzi więcej niż administrator sklepu.
Pomysł: system dostępów do hubów. Technik tylko do swojego regionu, programista wcale, logi kodowe tylko
nieliczni administratorzy. Klient ma swoje logi, my swoje.

Ma sens i uzupełnia trzy koszyki z notatki 10. **Koszyki mówią, co wychodzi z huba. Role mówią, kto u nas
widzi to, co wyszło.**

Propozycja na start **[OPINIA]**, zbudowana z opisu usera:

| Rola | Które huby | Stan i spis urządzeń | Dziennik systemu | Logi kodowe | Życie domu | Zdalna konsola |
|---|---|---|---|---|---|---|
| klient, właściciel | swój | tak | tak | nie | tak | daje zgodę |
| technik | swój region | tak | tak | nie | z powodem i ze śladem | nie |
| administrator systemu | wszystkie | tak | tak | tak | z powodem i ze śladem | po zgodzie klienta |
| programista | żadne | nie | nie | raporty błędów bez nazw | nie | nie |

- Zasada ma nazwę: najmniejsze uprawnienia. „a system should restrict the access privileges of users […] to the minimum
  necessary to accomplish assigned tasks” [DOK — NIST, słownik]. RODO: dane nie mogą być domyślnie dostępne dla nieokreślonej
  liczby osób [DOK — art. 25 ust. 2]; osoba z dostępem przetwarza je tylko na polecenie [DOK — art. 32 ust. 4].
- Programista: do hubów nie ma dostępu, ale dostaje raporty błędów, bo bez nich błędu nie naprawi. Home Assistant:
  „Crash reports are only visible to the Home Assistant Core developers”, i tylko po włączeniu przez użytkownika
  [DOK].
- „Zakres” to grupa hubów. Dziś region, później firma instalatora, która widzi tylko domy swoich klientów.
  **[DEDUKCJA]**
- Po stronie klienta podział już jest w [03](03-pierwsze-uruchomienie-i-parowanie.md), sekcja 5: administrator
  główny, współadministratorzy, pozostali. Dziennik wejść serwisu widzą administratorzy domu. **[DEDUKCJA]**
- Różnica wobec IdoSella: mechanizm ten sam, inne jest to, co leży na najniższej półce. W sklepie sprzedaż firmy,
  w domu rozkład dnia ludzi, także tych bez umowy z nami. Dlatego „życie domu” wymaga powodu i zostawia ślad przy
  każdej roli, także u administratora systemu.
- #pulapka **Nazwy w logach.** Podział działa tylko wtedy, gdy dziennik systemu i logi kodowe zawierają numery
  urządzeń, a nie nazwy pokoi i osób. Jedna linijka z nazwą pokoju robi z logu technicznego „życie domu”.
- Gdzie to zamieszka: konta pracowników i role w bazie kont, osobno od kont klientów. Supabase opisuje wzorzec:
  rola trafia do tokenu przez „Custom Access Token Auth Hook”, a baza sprawdza ją w regułach dostępu do wierszy
  [DOK]. Na serwerze wiadomości: wtyczka Mosquitto „Dynamic Security” ma klientów, grupy i role z dostępem do
  tematów; „supported since Mosquitto 2.0 […] will not be activated by default” [DOK].

| Kiedy | Co | Dlaczego wtedy |
|---|---|---|
| teraz, przy formacie wiadomości | numer huba w nazwie każdego kanału | bez tego nie da się dać dostępu do jednego huba albo grupy; zmiana nazw po starcie jest droga |
| teraz, przy budowie `core` | dwa osobne dzienniki: systemu (bez nazw) i życia domu | rozdzielanie wymieszanych logów po fakcie jest zawodne |
| przy pierwszym koncie pracownika | konta pracowników osobno od kont klientów | uprawnienia serwisu nie mieszają się z uprawnieniami domowników |
| później, przy panelu serwisowym | same role, zakresy i ekran do ich nadawania | na początku wszystkie role to i tak user |

**Rekomendacja:** role i zakresy jako kierunek dla panelu serwisowego. Do zasady 7 jedno zdanie: kto u nas widzi
dane z hubów, zależy od roli i zakresu. Karta w Plance: „Kto u nas co widzi: role i zakresy dostępu do hubów”.

## 2. Statystyka: po co wyłącznik, skoro nic nie ujawnia

**Uwaga usera:** po co dawać klientowi możliwość wyłączenia, skoro to nic nie ujawnia; może niech hub wysyła zawsze.

Wyłącznik jest podstawą prawną, a nie grzecznością. Przepis nie pyta, czy dane coś ujawniają, tylko czy są konieczne
do usługi, której klient zażądał.

- Dostęp do informacji w urządzeniu użytkownika wymaga zgody, chyba że jest konieczny do usługi żądanej przez
  użytkownika [DOK — dyrektywa 2002/58/WE art. 5 ust. 3; PKE art. 399 ust. 1 i 3]. Dotyczy każdej informacji, nie
  tylko danych osobowych [DOK — EROD, wytyczne 2/2023, pkt 10].
- 🔴 Nowe w tej rundzie: „Do uzyskania zgody abonenta lub użytkownika końcowego stosuje się odpowiednio przepisy
  o ochronie danych osobowych” [DOK — PKE art. 400]. Czyli: milczenie i pola zaznaczone z góry nie są zgodą
  [DOK — RODO, motyw 32], a zgodę trzeba móc cofnąć równie łatwo, jak się ją dało [DOK — RODO art. 7 ust. 3].
- Za przechowywanie albo pobieranie informacji niezgodnie z art. 399 ustawa przewiduje karę pieniężną
  [DOK — PKE art. 444 ust. 1 pkt 82]. Wysokości nie sprawdzałem. #do-sprawdzenia
- Zgodę można wyrazić ustawieniami programu [DOK — PKE art. 399 ust. 2]. Stąd przełącznik.

🔴 **KOREKTA 2026-12-15 do notatki 10, sekcja 3.3.** W zasadzie napisałem „techniczne i spis urządzeń hub wysyła
sam”, a w znalezisku obok, że spis bezpieczniej oprzeć na zgodzie. Te zdania się gryzły. Spójna wersja
**[DEDUKCJA]**:

| Czemu informacja służy | Co to jest | Co robi hub |
|---|---|---|
| usłudze, którą klient kupił | stan połączenia (zawsze); stan zdrowia i logi techniczne (pakiet z opieką); kopie (płatne pakiety) | wysyła sam |
| nam, do rozwoju produktu | spis urządzeń, statystyka bez nazw | pyta raz, przy pierwszym uruchomieniu; przełącznik zostaje w ustawieniach |
| to zapis życia domu | historia zdarzeń, nazwy, stany | zostaje na hubie; technik tylko z powodem i ze śladem |

- Wyjątek do prawnika: klient z pakietem z opieką kupił pomoc techniczną, a do niej spis urządzeń jest potrzebny.
  Wtedy spis mocniej broni się jako część usługi. **[DEDUKCJA]**
- Tak robi Home Assistant [DOK]: „Nothing is sent from your installation unless you explicitly opt in”; pytanie
  przy pierwszym uruchomieniu; osobne opcje; „Statistics includes counts only, not names”; „The exact data that is
  sent is also printed to your log so you can always see what was shared”. To ostatnie warto skopiować.
- Nie wiem, jaki odsetek klientów się zgodzi. Nie szukałem takich liczb. #do-sprawdzenia

**Nowa wersja zasady 7 (✅ zatwierdzona przez usera 2026-12-15 wieczorem, sekcja 7):** hub sam wysyła tylko to, co jest potrzebne do usługi, którą klient
kupił. O spis urządzeń i statystykę bez nazw pyta raz, przy pierwszym uruchomieniu, a przełącznik zostaje
w ustawieniach. Życie domu zostaje na hubie; technik sięga po nie przy zgłoszeniu albo alarmie i zostawia ślad.
Na zdalną konsolę klient zgadza się w aplikacji, na stronie konta, przyciskiem na hubie albo z góry, w pakiecie
z opieką. Kto u nas widzi dane z hubów, zależy od roli i zakresu.

## 3. Klucz do kopii: zawsze u nas?

**Odpowiedź usera:** „to musi być taka opcja […] jak klient coś odwali mega, to musimy być profesjonalni i to
odtworzyć”; w przycisku: „wolę, żebyśmy zawsze mieli klucz”.

Co do celu zgoda. Propozycja **[OPINIA]**: ustawienie domyślne, a nie jedyna możliwość. Decyzja w temacie 14.

| Wariant | Klient stracił hub, telefon i zestaw awaryjny | Kto umie przeczytać kopię | Cena |
|---|---|---|---|
| zawsze u nas, bez wyboru | dom wraca | klient i my, zawsze | klient, który tego nie chce, nie ma wyjścia |
| **domyślnie u nas, klient może wyłączyć** | dom wraca, chyba że klient sam wyłączył i był uprzedzony | klient i my; po wyłączeniu tylko klient | jeden przełącznik i jedno ostrzeżenie |
| domyślnie tylko klient, u nas na życzenie (notatka 10) | kopia przepada, jeśli klient wcześniej nie poprosił | tylko klient, chyba że poprosi | część klientów bez ratunku |

- Tak robi Apple [DOK]: ochrona standardowa jest domyślna, „the encryption keys are secured in Apple data centers
  so we can help you with data recovery”. Ochrona zaawansowana jest opcją: „your trusted devices retain sole
  access to the encryption keys”; wtedy „Apple will not have the encryption keys to help you recover it” i przed
  włączeniem trzeba ustawić osobę albo klucz do odzyskiwania.
- Cena trzymania klucza **[DEDUKCJA]**: skoro umiemy przywrócić dom bez klienta, to umiemy przeczytać jego kopię.
  Odpada argument „trzymamy plik, którego nie umiemy otworzyć” (notatka 11, pytanie 10). Zabezpieczenia mają być
  dobrane do ryzyka [DOK — RODO art. 32].
- Trzy zasady, jeśli klucze są u nas **[OPINIA]**: klucze osobno od kopii (inne miejsce, inny dostęp); użycie
  klucza z powodem i ze śladem widocznym dla klienta; tylko administrator systemu.
- Po co wyłącznik: firmy i część klientów prywatnych zapyta, czy umiemy przeczytać ich kopię.

## 4. Decyzja 6: co zostało

- User zaznaczył „mam jeszcze pytania”, ale pytania w tekście nie było. Dopytane na stronie.
- Proces (gałęzie, testy, CI/CD, wydania): **równolegle, jako lekcje**.
- Repozytorium dla `core`: dopiero po omówieniu budowy folderów. Do tego czasu kod huba nie ma historii zmian
  ani testów automatycznych; przy czterech plikach to małe ryzyko. **[OPINIA]**

## 5. Nowy temat: budowa core

**Prośba usera:** „żadnego schematu budowy folderów, architektury itd. nie omówiliśmy i chciałbym to omówić
w sumie za chwilę”.

- Stan 2026-12-15: `/home/tomcze15/smarthome/core/src` ma cztery pliki, razem 89 linii (`index.ts`, `utils.ts`,
  `base-types.d.ts`, `base.constants.ts`); obok `Dockerfile`, `docker-compose.yml`, `mosquitto/`, `avahi/`.
- Proponowana kolejność **[OPINIA]**: model danych → budowa `core` → repozytorium → pierwsza lekcja CI. Powód:
  foldery będą nosić nazwy rzeczy z modelu (urządzenie, kanał, funkcja, moduł dla każdej drogi podłączenia).
- Strona o modelu danych skończy się szkicem „co z tego wynika dla folderów”. Budowa `core` dostanie własną stronę.
- Karta w Plance: „Budowa core: schemat folderów i modułów”.

## 6. Co dalej (stan sprzed odpowiedzi usera; ciąg dalszy w sekcji 7)

- Potwierdzenia usera: punkty 7 i 6 oraz trzy kierunki (role, klucz, kolejność tematów). Przyciski są na stronie.
- **Następny temat: model danych (4).** Wciąż brakuje listy urządzeń Shelly i Sonoff, które przyszły do usera.
  W notatkach i w Plance jej nie ma (sprawdzone 15.12.2026).
- Po stronie usera: wyłączyć nieużywany serwer Headscale w Oracle Cloud.
- Do sprawdzenia na NUC-u: czy krótkie naciśnięcie przycisku zasilania da się odczytać w programie. #do-sprawdzenia

## 7. Ciąg dalszy 2026-12-15 wieczorem: odpowiedzi usera na rundę 4

| Punkt | Odpowiedź usera | Co z tego wynika |
|---|---|---|
| 07 · serwis | zatwierdzam | ✅ #decyzja. Karta w Plance w „Ustalone”. Obowiązuje „nowa wersja zasady 7” z końca sekcji 2. |
| 06 · środowiska i CI/CD | zatwierdzam | ✅ uzupełnienie zamknięte. Proces jako lekcje, równolegle. |
| H · role i zakresy | „zapisz jako kierunek, szczegóły przy panelu serwisowym” | kierunek. Reguła o programiście **nie jest przesądzona** („nie bierz tego tak dosłownie, to jeszcze zdecydujemy”). |
| I · klucz do kopii | „zawsze u nas, bez wyboru” | wybór usera wbrew rekomendacji z sekcji 3. Formalna decyzja w temacie 14. |
| J · kolejność | „najpierw budowa core” | **KOREKTA sekcji 5:** kolejność to budowa `core` → model danych. Ciąg dalszy: [13](13-budowa-core-koncepcja.md). |
| statystyka | „na dzisiaj wszystko będziemy wysyłać, w trakcie tworzenia; potem pomyśli się, co z tym fantem” | Zasada 7 bez zmian, bo dotyczy hubów u klientów. Przełącznik zgody musi działać przed pierwszym hubem u klienta. **[DEDUKCJA]** z sekcji 2. |

Do omówienia w temacie 14 po wyborze „zawsze u nas”:

- zasady z sekcji 3 zostają: klucze osobno od kopii, użycie z powodem i ze śladem, tylko administrator systemu;
- w regulaminie i materiałach nie możemy obiecywać, że kopii nie da się u nas odczytać; **[DEDUKCJA]**
- co dzieje się z kluczem, gdy klient rezygnuje z usługi.

---

## Źródła

Przeczytane 15.12.2026:
[Apple: iCloud data security overview](https://support.apple.com/en-us/102651) ·
[Home Assistant: integracja Analytics](https://www.home-assistant.io/integrations/analytics/) ·
[RODO, motyw 32](https://gdpr-info.eu/recitals/no-32/) ·
[NIST: słownik, „least privilege”](https://csrc.nist.gov/glossary/term/least_privilege) ·
[Mosquitto: Dynamic Security Plugin](https://mosquitto.org/documentation/dynamic-security/) ·
[Supabase: Custom Claims & RBAC](https://supabase.com/docs/guides/database/postgres/custom-claims-and-role-based-access-control-rbac) ·
[Prawo komunikacji elektronicznej, art. 399, 400 i 444](https://api.sejm.gov.pl/eli/acts/DU/2024/1221/text.html)
(tekst pobrany 12.12.2026, artykuły 400 i 444 przeczytane 15.12.2026)

Przepisy czytane 12.12.2026 (dyrektywa 2002/58/WE, wytyczne EROD 2/2023, RODO art. 7, 25 i 32): lista
w [10](10-omowienie-runda-3-proces-dane-kopie.md) i [11](11-pytania-prawne-dostep-serwisowy.md).

To nie jest porada prawna. Zdania oznaczone [DEDUKCJA] w sekcjach 2 i 3 są do rozmowy z prawnikiem.

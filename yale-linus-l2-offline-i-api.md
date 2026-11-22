# Yale Linus L2 — offline, aplikacja Yale i API

Spisane 2026-11-22. Źródła: strona Yale o Matterze (yalehome.co.uk/matter-uk), wpis w bazie
certyfikatów CSA, portal deweloperski Yale/August, publiczna strona startowa przewodnika API
ASSA ABLOY, GitHub. Legenda: [KONWENCJA-NOTATEK.md](KONWENCJA-NOTATEK.md).
Powiązane: [loqed-lokalne-api-bez-internetu.md](loqed-lokalne-api-bez-internetu.md) ·
[home-assistant-jako-backend-naszego-produktu.md](home-assistant-jako-backend-naszego-produktu.md) (matter-server)

---

## 1. Krótko

| Pytanie | Odpowiedź |
|---|---|
| Sterowanie bez internetu | 🟢 **tak, przez Matter po Wi-Fi** |
| Aplikacja Yale Home | 🔴 **raz, przy instalacji** — nie na co dzień |
| Oficjalne API | jest, ale **chmurowe i za NDA** — offline nie pomaga |
| Biblioteki `yalexs` / `yalexs-ble` | 🚫 brak dowodu, że oficjalne — **odpadają** (zasada: tylko oficjalne drogi) |

## 2. Matter — certyfikowany [DOK — CSA]

| | |
|---|---|
| Producent | **Assa Abloy AB Sweden** |
| Certificate ID | `CSA261GMMAT51302-50`, certyfikowany **17.03.2026** |
| Firmware w certyfikacji | **3.1.7** |
| Specyfikacja Matter | **1.2** |
| Transport | Wi-Fi, Bluetooth (Bluetooth do parowania) |
| Typ urządzenia | `0x000A` — Door Lock |

Matter po **Wi-Fi**, bez dodatkowych akcesoriów [DOK — Yale]. Przez Matter dostępne dwie
akcje: **Unlock** i **Open Door** [DOK — Yale].

🟡 **Linus L2 Lite** (styczeń 2026) to inny model — Matter po **Thread**, czyli potrzebny
Thread Border Router w hubie.

## 3. 🔴 Aplikacja Yale jest potrzebna raz [DOK — Yale]

> „All Yale compatible devices **must be set up in the Yale Home app before** the 3rd party
> Matter integration app."

Przebieg: Yale Home → ustawienia zamka → Matter → **Enable Matter** → **Begin connecting** →
**15 minut** na dodanie do naszego huba (kod z aplikacji albo QR spod pokrywy baterii).

Starsze egzemplarze **nie mają Mattera w kodzie QR** — kod generuje aplikacja.
Do Mattera potrzebny firmware z obsługą Mattera — aktualizacja w aplikacji.

### Do sprawdzenia na próbce #do-sprawdzenia

- **czy po usunięciu zamka z konta Yale Home Matter dalej działa** — możliwe, że usunięcie
  resetuje zamek do ustawień fabrycznych i kasuje parowanie
- skąd późniejsze **aktualizacje firmware** — jeśli tylko z aplikacji Yale, konto zostaje na stałe
- czy przez Matter da się zarządzać **kodami do klawiatury Yale** — Yale wymienia tylko dwie akcje,
  więc pewnie nie
- test odcięcia WAN: hub dalej otwiera i zamyka

### Kto zakłada konto Yale [DEDUKCJA]

Decyzja biznesowa, nie techniczna. Albo **klient** instaluje aplikację raz, z naszą instrukcją,
albo **instalator** konfiguruje na koncie klienta. Konto firmowe dla wszystkich klientów
odpada — firma stałaby się właścicielem zamków klientów w chmurze Yale.

## 4. Oficjalne API — chmurowe i za NDA

- portal **developer.august.com** (Yale/August) — dostęp przez **program partnerski**,
  pierwszy krok to kontakt z działem rozwoju biznesu
- przewodnik API ASSA ABLOY: strona startowa jest publiczna, ale sam przewodnik
  **poufny**, tylko dla firm po podpisaniu **NDA z Yale Home**
- z publicznej strony startowej: logowanie **OAuth** do Yale Home, lista zamków i stan,
  bateria, właściciele i goście, kody PIN, historia, webhooki — oraz
  **„Operate locks with bridges"**, czyli zdalne sterowanie wymaga mostka i chmury

➡️ **To API nie działa offline.** Przydałoby się do kodów PIN i historii w chmurze, nie do
sterowania bez internetu. Dalej w dokumentację nie wchodziłem — jest za NDA.

## 5. 🚫 `yalexs` i `yalexs-ble` — odrzucone

Na nich stoją integracje Home Assistanta „Yale" i „Yale Access Bluetooth". Organizacja
GitHub **Yale-Libs**: założona 29.08.2025, **niezweryfikowana**, bez opisu i bez strony Yale.
README `yalexs-ble` wskazuje na repozytorium **bdraco** — dewelopera Home Assistanta.
Wynik wyszukiwania podaje, że autorzy `yalexs` zgłaszają, iż osadzony wcześniej klucz
przestał działać, a marka August wymaga teraz oficjalnego klucza partnera. Nie znalazłem
dowodu, że to kod Yale → **nie bierzemy**, zgodnie z zasadą „tylko oficjalne drogi".

## 6. Yale vs LOQED

| | Yale Linus L2 | LOQED Touch 2S |
|---|---|---|
| Droga offline | **Matter** (certyfikowany) | **lokalne API mostka** (publiczna dokumentacja) |
| Aplikacja producenta | raz, przy instalacji | raz, po klucz API |
| Co dostajemy lokalnie | otwórz, zamknij, stan | otwórz, zamknij, stan, **kto otworzył, bateria, utrata łączności** |
| Kod po naszej stronie | wspólny z innymi urządzeniami Matter | osobna integracja |
| Pełne API | za NDA, chmurowe | publiczne |

## 7. Jedno zdanie

> **Yale Linus L2 sterujesz offline przez certyfikowany Matter, ale aplikację Yale Home trzeba
> raz zainstalować przy konfiguracji — oficjalne API jest chmurowe i za NDA, więc tej
> jednorazowej aplikacji nie obejdzie.**

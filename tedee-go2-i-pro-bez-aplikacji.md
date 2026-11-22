# Tedee GO 2 i Tedee PRO — czy da się bez aplikacji Tedee

Spisane 2026-11-22. Źródła: baza wiedzy Tedee (tedee.com/knowledge-base/tedee-go2-matter),
strona tedee.com/matter, dokumentacja deweloperska docs.tedee.com (Cloud API, Bluetooth API,
Bridge API), SDK Tedee na GitHubie, wypowiedzi pracownika Tedee na community.tedee.com.
Legenda: [KONWENCJA-NOTATEK.md](KONWENCJA-NOTATEK.md).
Powiązane: [yale-linus-l2-offline-i-api.md](yale-linus-l2-offline-i-api.md) ·
[loqed-lokalne-api-bez-internetu.md](loqed-lokalne-api-bez-internetu.md) ·
[gdzie-kupowac-zamki-dystrybutor-ue.md](gdzie-kupowac-zamki-dystrybutor-ue.md) (Tedee = polski producent)

---

## 1. Krótko

| Model | Bez aplikacji Tedee? | Droga |
|---|---|---|
| **GO 2 z naklejką „Matter Setup Code"** (nowe egzemplarze, 2026) | 🟢 **tak, całkowicie** | Matter po Thread |
| **GO / GO 2 bez naklejki** (starsze) | 🟡 aplikacja **raz**, potem można ją usunąć | Matter po Thread |
| **PRO** | 🔴 **nie** — aplikacja raz + internet co najwyżej co ~10 dni | Bridge API albo Bluetooth API |

## 2. 🟢 GO 2 z naklejką — zero aplikacji Tedee [DOK — baza wiedzy Tedee]

> „You may use the Matter Setup Code from the sticker to integrate the lock with your Matter-based
> smart home system **without the Tedee app**."

> „In 2026 new Tedee GO2 smart locks will begin to include a Matter Setup Code sticker on the battery
> compartment. These devices can be **integrated, calibrated, and managed via Matter without the
> need for the Tedee app**." [DOK — tedee.com/matter]

**Warunki i ograniczenia:**
- zamek **nie może być sparowany z kontem Tedee**
- **brak akcesoriów Tedee**: mostek, Keypad PRO, czujnik drzwi — przy nich aplikacja Tedee jest
  potrzebna **przez cały czas używania zamka**
- kodu z naklejki **nie da się zeskanować** — wpisuje się go ręcznie

**Przebieg:** przycisk GO 2 → dioda pulsuje na niebiesko → **3 minuty** na dodanie w kontrolerze
Matter → wpisanie kodu → **kalibracja przyciskiem na zamku**: pozycja zamknięta + klik (dioda
zielona), pozycja otwarta + klik, na koniec podwójny klik (z funkcją pull-spring) albo pojedynczy.
Ponowna kalibracja bez aplikacji: **5 szybkich kliknięć w ciągu 5 sekund**.

## 3. 🟡 GO / GO 2 bez naklejki — aplikacja raz [DOK]

Firmware **≥ 2.1.3493** z aplikacji Tedee, kod Matter generowany w aplikacji, a potem:

> „Afterwards, **you may delete your Tedee account and uninstall the app**, although keeping them
> provides additional benefits."

To lepiej niż u Yale, gdzie nie wiadomo, czy po usunięciu konta Matter dalej działa.

## 4. Wymóg sprzętowy: Thread [DOK]

Matter w GO i GO 2 działa po **Thread**, więc potrzebny **Thread Border Router**. Sterowanie idzie
lokalnie przez sieć Thread. Mostek Tedee **nie jest potrzebny** do Mattera.

**[DEDUKCJA] Dla naszego huba:** radio Thread (pendrive) + usługa OpenThread Border Router obok
matter-servera. **[DO SPRAWDZENIA]** czy jeden pendrive obsłuży naraz Zigbee i Thread.

## 5. 🔴 Tedee PRO — bez Mattera, na zawsze [DOK — pracownik Tedee, community.tedee.com]

> „The Tedee PRO will **not receive update to Matter**" (17.02.2026)
> „Tedee PRO was designed before the Matter standard was even created. This is why the
> **hardware is not Matter compatible**." (10.03.2026)
> „All new locks we release will support Matter." (24.08.2026)

Zostają oficjalne drogi Tedee — wszystkie wymagają **zamka dodanego do konta Tedee** (aplikacja):

| Droga | Lokalnie? | Haczyk |
|---|---|---|
| **Bridge API** (HTTP w LAN-ie) | 🟢 wywołania bez internetu | włącza się w **aplikacji Tedee**; mostek musi mieć internet, żeby **okresowo odświeżać certyfikat** |
| **Bluetooth API** (hub → zamek) | 🟢 bezpośrednio po BLE | hub rejestrowany w chmurze Tedee; **certyfikat ważny 10 dni**, odświeżany z chmury |
| **SDK Android/iOS** (Apache-2.0) | po BLE z telefonu | tylko dla zamka **już dodanego do konta**; iOS w fazie **alpha** |

➡️ PRO działa offline najwyżej **~10 dni** od ostatniego odświeżenia certyfikatu (dla Bluetooth
API udokumentowane; dla mostka okres nie jest podany — **[DEDUKCJA]** pewnie ten sam mechanizm).

## 6. Porównanie zamków

| | Tedee GO 2 (naklejka) | Tedee PRO | Yale Linus L2 | LOQED Touch 2S |
|---|---|---|---|---|
| Aplikacja producenta | 🟢 **nigdy** | 🔴 raz + konto zostaje | 🔴 raz | 🔴 raz (klucz API) |
| Offline bezterminowo | 🟢 | 🔴 ~10 dni | 🟢 | 🟢 (do testu WAN) |
| Droga | Matter / Thread | Bridge lub BLE API | Matter / Wi-Fi | lokalne API mostka |
| Radio w hubie | **Thread** | — / BLE | Wi-Fi | Wi-Fi |
| Producent | 🇵🇱 Tedee | 🇵🇱 Tedee | 🇸🇪 ASSA ABLOY | 🇳🇱 LOQED / Shelly |

## 7. Jedno zdanie

> **Tedee GO 2 z naklejką „Matter Setup Code" to pierwszy zamek, który podłączysz do swojej apki
> całkowicie bez aplikacji producenta — wystarczy radio Thread w hubie; Tedee PRO tego nie umie
> i nie będzie umiał, bo nie ma Mattera.**

# Pierwsze uruchomienie i parowanie — bez internetu, bez QR na obudowie

Spisane 2026-10-27. Źródło: rozmowy 25–26.10.2026.
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).
Powiązane: BRIEF-APKA §7 (parowanie z hubem), [../matter/03-commissioning.md](../matter/03-commissioning.md).

---

## 1. Scenariusz, który ma działać

Klient wyjmuje hub z pudełka, pobiera aplikację, **wyłącza internet** — i nadal ma przejąć
hub i sterować domem. Bez konta, bez naklejki z kodem QR (user nie chce QR na obudowie #decyzja).

## 2. Brak internetu ≠ brak sieci

Router bez internetu nadal łączy urządzenia w domu. Hub musi tylko trafić do sieci domowej:

| Droga | Jak | Ocena |
|---|---|---|
| **Kabel LAN** | hub od razu w sieci; aplikacja znajduje go przez mDNS | 🟢 najprostsza. **[DEDUKCJA]** Philips Hue Bridge, Home Assistant Green i IKEA Dirigera są tylko na kabel |
| **Bluetooth (BLE)** | hub bez admina nadaje „jestem wolny”; aplikacja przekazuje mu hasło Wi-Fi i swój klucz | 🟢 najwygodniejsza bez kabla; tak paruje się Matter. Zasięg ok. 10 m |
| Chwilowa sieć Wi-Fi huba | hub na czas konfiguracji wystawia swoją sieć | ⚠️ niewygodna (telefon krzyczy „brak internetu”, iPhone ucieka z takiej sieci). User niechętny — najwyżej awaryjnie |

## 3. Kto zostaje adminem: zaufanie przy pierwszym użyciu

Pomysł usera #decyzja: **hub bez admina jest w trybie parowania i czeka na właściciela.**
Aplikacja go znajduje; pierwszy telefon, który go przejmie, zostaje adminem.
Tak robią Shelly, Sonoff i wiele kamer.

⚠️ Ryzyko: w bloku ktoś inny zgłosi się pierwszy. Zabezpieczenia (rekomendacja, do decyzji):

- **Okno czasowe** — tryb parowania trwa np. 15 min od włączenia zasilania, jeśli nie ma admina.
  Ponowne włożenie wtyczki otwiera je znowu. Odłączenie prądu dowodzi fizycznego dostępu
  i działa na każdym sprzęcie.
- **Przejęcie widać od razu** — gdyby ktoś był pierwszy, aplikacja właściciela nie znajdzie
  wolnego huba.
- **Reset do ustawień fabrycznych** — kasuje adminów i wraca do trybu parowania.

### Przycisk — tylko nasz, nie włącznik #pulapka

Włącznik działa tak, jak zaprojektował producent sprzętu. **[DOK]** W RPi5 krótkie naciśnięcie
wyłącza system, długie odcina prąd. Gest „przytrzymaj 10 s” na włączniku zachowa się różnie
na różnych hubach. Przycisk do parowania/resetu musi być **osobny, obsługiwany przez nasze
oprogramowanie**.

Reset bez przycisku, np. „5 razy odłącz i podłącz zasilanie” (jak żarówki Philips Hue), jest
możliwy, ale ⚠️ Raspberry na karcie SD źle znosi częste nagłe odcięcie prądu — ryzyko
uszkodzenia karty. Argument za własnym przyciskiem w docelowym hubie.

## 4. Jak hub rozpoznaje „swój” telefon: para kluczy, nie UUID

Sam UUID to tylko identyfikator — kto go podsłucha albo skopiuje, podszyje się pod admina.
Bezpiecznie (zasada jak w SSH: `~/.ssh/id_ed25519_rpi5` → Raspberry zna tylko klucz publiczny):

1. Przy parowaniu telefon tworzy parę kluczy. **Prywatny** nie opuszcza telefonu
   (Android Keystore / iPhone Secure Enclave), **publiczny** idzie do huba.
2. Hub zapisuje klucz publiczny jako admina.
3. Przy każdym połączeniu hub wysyła losowe wyzwanie, telefon je podpisuje, hub sprawdza podpis.
4. W drugą stronę też: telefon przy parowaniu zapamiętuje klucz huba — nikt nie podstawi
   fałszywego huba.

## 5. Role i uprawnienia

Model usera #decyzja:

- **admin główny** + **współadmini** z tymi samymi uprawnieniami (współadmin = kopia zapasowa
  na wypadek zgubionego telefonu),
- **pozostali** z ograniczonymi uprawnieniami: do pojedynczych urządzeń, grup, pokoi.

**Listę uprawnień trzyma hub** — działa offline; chmura dostaje kopię.

**Dodanie domownika offline** (rekomendacja): admin klika „zaproś”, na **ekranie jego telefonu**
pojawia się jednorazowy kod QR, domownik go skanuje. QR na ekranie, nie na naklejce.

Szczegóły uprawnień — do omówienia razem z [04-model-danych-urzadzen.md](04-model-danych-urzadzen.md).

## 6. Gdzie w tym konto Supabase

Konto to dodatek, nie warunek. Gdy pojawi się internet, aplikacja dopina „hub X i jego admin”
do konta (z dowodem podpisanym przez hub). Dopiero wtedy działa sterowanie spoza domu
i odzyskiwanie dostępu przez konto. W domu wszystko działa bez tego.

| Hub | Telefon | Co się dzieje |
|---|---|---|
| internet | internet | parowanie + od razu dopięcie do konta |
| brak | internet (LTE) | parowanie lokalne, telefon dopina hub do konta |
| internet | brak | parowanie lokalne, dopięcie przy następnym zasięgu telefonu |
| brak | brak | parowanie lokalne, wszystko działa w domu, konto później |

⚠️ W `sandbox/sandbox-app` logowanie (AuthGate) jest **przed** wyszukiwaniem hubów —
kłóci się z tym scenariuszem.

## 7. Rekomendacja na MVP i docelowo

- **MVP:** kabel LAN + mDNS + zaufanie przy pierwszym użyciu z oknem czasowym + para kluczy.
  Bez Bluetootha i bez własnej sieci huba.
- **Docelowo:** parowanie przez Bluetooth dla hubów bez kabla. **[DOK]** RPi5 ma Wi-Fi i BLE,
  więc da się to testować na obecnym sprzęcie.
- **Wymagania sprzętowe docelowego huba:** port LAN, Wi-Fi + Bluetooth, własny przycisk,
  dioda statusu (hub bez ekranu musi pokazać „czekam na właściciela” / „mam admina”).

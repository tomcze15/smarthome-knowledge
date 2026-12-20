# Model danych urządzeń — nasz, na szkielecie Mattera

Spisane 2026-10-27. Źródło: rozmowa 27.10.2026. **W trakcie omawiania.**
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).
Powiązane: [../matter/01-podstawy.md](../matter/01-podstawy.md),
[../home-assistant-jako-backend-naszego-produktu.md](../home-assistant-jako-backend-naszego-produktu.md) §5.

---

## 1. Urządzenia przychodzą z wielu źródeł

Zigbee (przez Zigbee2MQTT), Matter, API producentów (Shelly, TTLock, …). Aplikacja i chmura
**nie mogą wiedzieć**, skąd jest urządzenie. Każde źródło ma **adapter**, który tłumaczy jego
dane na nasz model.

```
Źródło (adapter)    Zigbee2MQTT · Matter · Shelly API · TTLock · …
      ↓  każde tłumaczy swoje dane na nasz język
Urządzenie          to, co fizycznie istnieje
      ↓
Kanały              części urządzenia działające osobno (np. lewe i prawe gniazdo)
      ↓
Możliwości          włącz/wyłącz · jasność · kolor · ruch · woda · pozycja rolety · bateria …
      ↓
Organizacja         dom → piętra → pokoje · grupy
      ↓
Uprawnienia         kto co może (admin, domownik, gość)
```

## 2. Nasz model, nie Matter wprost #decyzja

User: „raczej stawiam na nasz”. Ustalenie: **własny model, wzorowany na Matterze.**

### Co bierzemy od Mattera

- **Strukturę:** urządzenie → kanały (*endpoints*) → możliwości (*clusters*) → atrybuty,
  komendy, zdarzenia.
- **Nazwy i zakres możliwości:** `OnOff`, `LevelControl`, `ColorControl`, `OccupancySensing`,
  `WindowCovering`… — nie wymyślamy od zera.
- **Typy urządzeń jako szablony:** np. „ściemniana lampa” = `OnOff` + `LevelControl`.

🟢 **[DOK]** Klastry Mattera wywodzą się z biblioteki klastrów Zigbee (ZCL), więc i Zigbee,
i Matter mapują się na nasz model prawie jeden do jednego.

### Dlaczego nie Matter wprost

- To **model protokołu**, nie aplikacji: jasność 0–254, temperatura w setnych stopnia, kolor
  w jednostkach technicznych. Aplikacja chce procentów i °C — przeliczamy raz, w adapterze.
- **Nie obejmuje wszystkiego:** kody PIN zamków TTLock, historia zużycia z Shelly, funkcje
  specyficzne dla producenta.
- **Nie ma naszych pojęć:** pokoje, uprawnienia, automatyzacje, premium.
- **Uzależnienie:** nowa wersja Mattera zmieniałaby rdzeń; przy własnym modelu — tylko adapter.

## 3. Czym jest „urządzenie” — ustalone z userem

| Pytanie | Odpowiedź usera |
|---|---|
| Czym jest urządzenie? | **byt z możliwościami** — model oparty na możliwościach, nie na typach |
| Czujnik ruch + temperatura + jasność | **jedno urządzenie** z trzema możliwościami |
| Gniazdko podwójne, przełącznik 2-kanałowy | **fizycznie jedno = jedno urządzenie**; obsługa dwóch funkcji „do ogarnięcia później” |

Model oparty na możliwościach: aplikacja nie pyta „czy to żarówka Philips?”, tylko
„czy to umie zmieniać jasność?”. **[DEDUKCJA]** Tak działają Google Home, SmartThings,
Home Assistant.

## 4. Kanały od początku — rekomendacja, czeka na decyzję

Matter rozwiązuje gniazdko podwójne **kanałami**: jedno urządzenie, kanał 1 i kanał 2,
każdy ze swoim `OnOff`. Rekomendacja: **kanały w modelu od razu**, nawet jeśli aplikacja
ich na początku nie pokazuje. Urządzenie jednokanałowe ma po prostu jeden kanał.

Powód: teraz kosztuje to prawie nic, a dodane później zmienia każdą warstwę — łącznie
z uprawnieniami („domownik steruje tylko lewym gniazdem”). #pulapka

### ✅ #decyzja (2026-12-21) Numer z huba i części od razu

Podjęte przy kroku 8 budowy smart15 ([19](19-smart15-dziennik-budowy.md)). User: „no chyba tak przecież
omawialiśmy wszystko”. Wcześniej: zasada z 27.10 (sekcja 3), rekomendacja kanałów (sekcja 4, „czeka na decyzję”)
i rozmowa z 22.11 o „slocie” (rekord urządzenia w hubie; ponowne parowanie pod stary slot: „raczej tak”).

- **Numer urządzenia nadaje hub.** Adres sprzętowy (np. adres Zigbee) to tylko informacja, skąd urządzenie
  przyszło. Automatyzacje, uprawnienia i historia wskazują numer huba, więc wymiana spalonej lampy na nową
  (inny adres) niczego nie psuje. Porównanie usera: klucz główny z bazy, nie e-mail jako klucz.
- **Części od razu.** Każde urządzenie ma co najmniej jedną część; funkcje są przypięte do części. Jeden
  włącznik trafia do części `main`, dwa do `left` i `right`. Aplikacja nie pokazuje `main`. „Kanały” z sekcji 4
  to ta sama rzecz, w researchu 06e nazwana częściami. User sam zauważył, że funkcje to wiersze, nie kolumny
  (setki funkcji).

## 5. Research z 2026-10-27

Pełny research o modelach danych innych platform: [06a](06a-research-przeglad-platform.md) →
[06e](06e-research-propozycja-i-pytania.md) (propozycja modelu i otwarte pytania).

## 6. Do omówienia dalej

- [ ] Przyjąć zasadę: nasz model + szkielet Mattera + kanały od początku
- [ ] Lista możliwości na start i ich jednostki (procenty, °C): gniazdko, lampka, czujnik ruchu,
      czujnik wody, roleta, …
- [ ] Organizacja: dom, piętra, pokoje, grupy
- [ ] Uprawnienia: do urządzeń, kanałów, grup, pokoi (pomysły usera —
      [03](03-pierwsze-uruchomienie-i-parowanie.md) §5)
- [ ] Format wiadomości MQTT oparty na tym modelu (Planka: „Zaprojektować tematy MQTT i format
      wiadomości”)

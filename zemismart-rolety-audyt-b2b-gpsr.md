# Zemismart (rolety) — audyt: współpraca B2B, dystrybutor w UE, GPSR, Matter

Spisane 2026-11-29. Źródła: zemismart.com (regulamin, wysyłka, zwroty, formularz dystrybutora,
karty produktów), oficjalny rejestr Mattera (DCL, `on.dcl.csa-iot.org`), Amazon.de (panel
„Safety and product resources”), hiszpański rejestr handlowy (empresia.es, axesor.es),
kod Zigbee2MQTT. Legenda: [KONWENCJA-NOTATEK.md](KONWENCJA-NOTATEK.md).
Powiązane: [gdzie-kupowac-zamki-dystrybutor-ue.md](gdzie-kupowac-zamki-dystrybutor-ue.md) ·
[kto-odpowiada-za-wadliwa-klamke-prawo.md](kto-odpowiada-za-wadliwa-klamke-prawo.md) ·
[zigbee-standard-vs-lamanie.md](zigbee-standard-vs-lamanie.md) ·
[przyjazni-producenci-zamiast-tuya.md](przyjazni-producenci-zamiast-tuya.md) ·
[matter/01-podstawy.md](matter/01-podstawy.md)

---

## 🎯 Wniosek w trzech zdaniach

1. 🟢 **Rolety Zemismart z Matterem są naprawdę certyfikowane** — pięć silników znalazłem
   w oficjalnym rejestrze CSA, więc nasz hub obsłuży je standardem, bez Tuyi i bez łamania czegokolwiek.
2. 🔴 **Dystrybutora w UE nie mają.** Sprzedaje spółka z Hongkongu, cło i podatki płaci kupujący,
   spory rozstrzyga sąd w Hongkongu. Kupując od nich, **importerem w UE jesteś Ty**.
3. 🔴 **Ich „program dystrybutorski” robi z Ciebie importera**, czyli dokładnie to, czego chcesz uniknąć.

#decyzja — do czasu, aż Zemismart na piśmie wskaże importera w UE, zakładamy, że importerem jesteśmy my.

---

## 1. Kim jest Zemismart — kilka spółek pod jedną marką [DOK]

| Gdzie się pojawia | Nazwa i adres |
|---|---|
| Regulamin sklepu zemismart.com | **ZemiSmart Technology Limited**, Flat/Room 185G, Fhang Wai Industrial Centre, 6 Kin Tai Street, Tuen Mun, **Hongkong** |
| Strona „Location” | ta sama nazwa z dopiskiem „(Huizhou)”: 6th Floor, Building 10, Liandong U Gu, Shuikou, Huicheng District, **Huizhou**, Guangdong |
| Rejestr Mattera (DCL) | **Zemismart Technology Limited**, Vendor ID **5020** |
| Formularz dystrybutora w Google Forms | Huizhou Zemismart Technologies Co., Ltd. |
| Stopka strony, kontakt | `judy@zhi-mei.com` · `judy@zemismart.com` · WhatsApp +86 15018062694 |

⚠️ **[DO SPRAWDZENIA]** Wyszukiwarka podaje, że sklep Zemismart na Alibabie prowadzi
**Huizhou Zhimei Interconnection Technology Co., Ltd.** Pasuje to do domeny `zhi-mei.com` w stopce,
ale sam tego nie potwierdziłem — Alibaba zablokowała odczyt weryfikacją z suwakiem.

➡️ **[DEDUKCJA]** Przy GPSR liczy się, **która spółka jest wpisana jako producent na etykiecie**.
Przy tylu nazwach trzeba o to zapytać wprost.

---

## 2. Współpraca B2B — co faktycznie jest [DOK — zemismart.com]

**Jest formularz „Become a Zemismart Distributor”** — `zemismart.com/pages/distributor-application-form`.
Trzy kroki: zgłoszenie → ocena firmy → start współpracy.

Formularz pyta o: firmę i stanowisko, główną działalność, stronę WWW, kanał sprzedaży
(online / biuro / sklep / hurt / inne), kraj i adres, skąd znasz Zemismart, **plan promocji marki**
i jakie produkty mieliby dla Ciebie robić.

🔴 **Nigdzie nie podają:**
- minimalnego zamówienia
- progów cenowych i rabatów
- warunków płatności
- wyłączności na kraj
- tego, kto w UE odpowiada za towar

Wszystko to ustala się indywidualnie z handlowcem (Judy, kontakt w tabeli wyżej).

**Poza formularzem** jest jeszcze program partnerski (`/pages/make-money`) — to afiliacja, nie hurt —
oraz sklep na Alibabie `zemismart.en.alibaba.com`, którego nie odczytałem (sekcja 1).

---

## 3. 🔴 Dystrybutor w UE i GPSR — sedno pytania

### Co mówi ich regulamin [DOK]

| Punkt | Treść |
|---|---|
| Sprzedawca | ZemiSmart Technology Limited (Hongkong) |
| Ceny | w USD |
| Cło i podatki | „International orders may be subject to customs duties or taxes […]. These charges are the responsibility of the customer.” |
| Prawo i sąd | prawo Hongkongu, **wyłączna** jurysdykcja sądów w Hongkongu |
| Zwroty | 7 dni, **przez magazyn w Chinach** — „regardless of the original shipping location” |

### Czego NIE ma

- 🔴 **Dystrybutora ani importera w UE** — nie znalazłem żadnego: brak strony „gdzie kupić”,
  brak spółki w UE, wyszukiwanie po Polsce, Niemczech i Holandii nic nie dało
- 🔴 **Danych z GPSR na kartach produktów** — na żadnej z 9 sprawdzonych kart rolet nie ma
  producenta ani osoby odpowiedzialnej w UE. GPSR art. 19 wymaga ich w ofercie dla klientów z UE

### Magazyn w Polsce — szara strefa

Przy **MT25B** sklep daje wybór „Ships From: China / USA / **Poland**”. Sprzedawcą dalej jest spółka
z Hongkongu, a nikt w UE nie jest wskazany jako importer.

**[DEDUKCJA]** Towar leżący już w UE nie robi z Ciebie automatycznie importera, ale nikt nie
potwierdza, kto nim jest. Zanim na tym oprzesz decyzję — pisemna odpowiedź Zemismarta
**i** prawnik. Bez tej odpowiedzi traktuj się jak importera.

### Co znalazłem na Amazon.de [DOK — odczyt 29.11.2026]

Oferty z marką „zemismart” (sprawdzone dwie: B0BZSFZRZQ i B0915Q4B74) podają w panelu bezpieczeństwa:

| Pole | Wpis |
|---|---|
| Producent | **Huizhou Duxing Zhineng Keji Youxian Gongsi** (zapisane pinyinem), Zhongkai, Huizhou, e-mail na `163.com` — **inna spółka niż w regulaminie zemismart.com** |
| Osoba odpowiedzialna w UE | **SUCCESS COURIER SL**, Calle de Rio Tormes 13A, oficina 1, Fuenlabrada (Madryt), e-mail na **hotmail.com**, przypisana do sprzedawcy „YoumiAi” |

**SUCCESS COURIER SL w hiszpańskim rejestrze** [DOK — empresia.es, axesor.es]:
- działalność: **księgowość, audyt, doradztwo podatkowe** — nie dystrybucja elektroniki
- założona w 2022, kapitał **3 000 €**, właściciel: Evat Master Limited
- w **styczniu 2023 przeniosła siedzibę** na Rio Tormes 1 — adres na Amazonie jest nieaktualny

➡️ **[DEDUKCJA]** To usługa „osoby odpowiedzialnej” wykupiona przez sprzedawcę z Amazona —
ten sam typ co EUREPSTAR przy klamkach Liliwise. Nie jest dystrybutorem, od którego kupisz towar,
i nie ma związku z kanałem B2B Zemismarta.

### Wniosek dla nas

| Droga zakupu | Twoja rola w UE |
|---|---|
| sklep zemismart.com, wysyłka z Chin | 🔴 **importer** |
| Alibaba | 🔴 **importer** |
| zostajesz ich dystrybutorem | 🔴 **importer** — i to z założenia |
| sklep zemismart.com, wysyłka z magazynu w Polsce | 🟡 niejasne — wymaga pisemnej odpowiedzi |
| polski sklep, który sam jest importerem | 🟢 dystrybutor — **takiego dla Zemismarta nie znalazłem** |

Co znaczy „być importerem” w liczbach i obowiązkach:
[kto-odpowiada-za-wadliwa-klamke-prawo.md](kto-odpowiada-za-wadliwa-klamke-prawo.md).
Pięć pytań do każdego pośrednika: [gdzie-kupowac-zamki-dystrybutor-ue.md](gdzie-kupowac-zamki-dystrybutor-ue.md), sekcja 3.

---

## 4. 🟢 Matter — zweryfikowane w oficjalnym rejestrze

Sprawdzone zapytaniem do rejestru Mattera: `on.dcl.csa-iot.org/dcl/compliance/certified-models/5020/<pid>/1/matter`
zwraca `"value": true` dla każdego modelu poniżej [DOK]. Ceny promocyjne ze sklepu, 29.11.2026.

| Model | Łączność | Zasilanie i rura | Cena | Certyfikat CSA | Magazyn |
|---|---|---|---|---|---|
| **MT25B** | **Thread** | akumulator, opcja panelu solarnego · rura 38 mm · szerokość 0,6–2 m · do 4 kg | $66 (z $110) | `CSA23D28MAT41837-24` (2023), nowsza wersja `CSA25306MAT45656-24` (2025) | Chiny, USA, **Polska** |
| **MT25A** | Thread | 110–240 V · rura 38 mm | $59 | `CSA23A16MAT41528-24` | Chiny |
| **MT15B** | Thread | bateria · rury 17/20/25/28 mm | $65,40 | `CSA23A13MAT41525-24` (w rejestrze jako „MT15”) | Chiny |
| **ZM16A** | Wi-Fi | zasilacz wtyczkowy · rury 17/25/28 mm | $54,40 | `CSA242D7MAT43402-24` | Chiny |
| **ZM25C** | Wi-Fi | „2N” w nazwie, do 10 kg · rura 37/38 mm | $61,38 | `CSA242DEMAT43409-24` | Chiny |

⚠️ **MT16B** jest na ich stronie w kolekcji „Matter certified”, ale **w rejestrze pod tym numerem go nie ma** #do-sprawdzenia

⚠️ **MT25B ma w karcie produktu:** „Remote is Required for setting limit”. Krańcówki ustawia się
**pilotem**, więc instalator musi kupić wersję z pilotem [DOK].

⚠️ **Modele Thread wymagają Thread Border Routera** w naszym hubie —
[matter/01-podstawy.md](matter/01-podstawy.md), sekcja o Border Routerze.

**Ciekawostka z rejestru:** starszy wpis MT25B ma ścieżkę certyfikacji `ctp`, którą dokumentacja
rejestru opisuje jako „Certification Transfer” [DOK]. To przeniesienie certyfikatu z produktu, który
już przeszedł certyfikację u kogoś innego. **[DEDUKCJA]** Przynajmniej ta konstrukcja pochodzi
od innego producenta (OEM).

---

## 5. 🔴 Zigbee u Zemismarta = Tuya 0xEF00

Kod Zigbee2MQTT (`zigbee-herdsman-converters`) [DOK]:

| Model | Odcisk w Zigbee2MQTT |
|---|---|
| ZM25TQ | `tuya.fingerprint("TS0601", ["_TZE200_fzo2pocs", "_TZE284_fzo2pocs"])` |
| ZM25RX-08/30 | `tuya.fingerprint("TS0601", ["_TZE200_7eue9vhc", ...])` |

`TS0601` to urządzenia Tuya z własnym klastrem `0xEF00` — działają przez odgadnięty format danych.
Zgodnie z [zigbee-standard-vs-lamanie.md](zigbee-standard-vs-lamanie.md) **do produktu bierzemy
tylko wersje z Matterem**.

---

## 6. Dokumenty, o które trzeba poprosić

Ogólna ściąga: [certyfikaty-sciaga-co-jest-potrzebne.md](certyfikaty-sciaga-co-jest-potrzebne.md).
Dla silników rolet dochodzi:

- **EN 60335-2-97** — norma bezpieczeństwa **napędów rolet, markiz i żaluzji**, obejmuje też napędy
  bateryjne [DOK — opis zakresu normy]
- **[DO SPRAWDZENIA]** czy wbudowany akumulator (MT25B, MT15B) to dodatkowe obowiązki z
  rozporządzenia bateryjnego 2023/1542 i osobna pozycja w BDO
- **[DO SPRAWDZENIA]** czy europejscy producenci napędów powołują w deklaracjach także dyrektywę maszynową

---

## 7. Co dalej

1. **Pytania do Zemismarta** — mail do Judy, oparty na [mail-do-dostawcy-chinskiego-szablon.md](mail-do-dostawcy-chinskiego-szablon.md), plus:
   - kto jest **importerem albo osobą odpowiedzialną w UE** dla towaru z magazynu w Polsce (nazwa i adres jak na opakowaniu)
   - która spółka jest wpisana jako **producent** na etykiecie MT25B
   - deklaracje UE (RED + RoHS) i raporty **EN 18031** oraz **EN 60335-2-97** dla MT25B i MT25A
   - minimalne zamówienie, progi cen, próbki
2. **Alibaba** — minimalne zamówienie sprawdzić samemu w przeglądarce (u mnie blokada weryfikacją)
3. **Alternatywa** — marki rolet z Matterem, które mają już importera w Polsce #do-sprawdzenia

---

## Źródła

- [Zemismart — formularz dystrybutora](https://www.zemismart.com/pages/distributor-application-form) · [Regulamin](https://www.zemismart.com/pages/terms-conditions) · [Wysyłka](https://www.zemismart.com/pages/shipping-policy) · [Zwroty](https://www.zemismart.com/pages/shipping-amp-returns-26) · [Lokalizacje](https://www.zemismart.com/pages/location-working-hours-27)
- [Zemismart — MT25B](https://www.zemismart.com/products/mt25b) · [MT25A](https://www.zemismart.com/products/mt25a) · [MT15B](https://www.zemismart.com/products/mt15b) · [ZM16A](https://www.zemismart.com/products/zm16a) · [ZM25C](https://www.zemismart.com/products/zm25c) · [Kolekcja „Shipped from EU”](https://www.zemismart.com/collections/shipped-from-eu)
- [Google Forms — Distributor Application Form (Huizhou Zemismart Technologies)](https://docs.google.com/forms/d/e/1FAIpQLSemEjkXLWZIaPgH2QNxDJemc-zjRSVUgQhSRJia02WLUISfHg/viewform)
- [Rejestr Mattera — producenci (DCL)](https://on.dcl.csa-iot.org/dcl/vendorinfo/vendors) · [Modele VID 5020](https://on.dcl.csa-iot.org/dcl/model/models/5020) · [Certyfikat MT25B (2025)](https://on.dcl.csa-iot.org/dcl/compliance/certified-models/5020/64261/1/matter) · [Dokumentacja DCL](https://github.com/zigbee-alliance/distributed-compliance-ledger/blob/master/docs/transactions.md)
- [CSA — Zemismart Matter Roller Motor](https://csa-iot.org/csa_product/zemismart-matter-roller-motor/)
- [Amazon.de — B0BZSFZRZQ](https://www.amazon.de/dp/B0BZSFZRZQ) · [Amazon.de — B0915Q4B74](https://www.amazon.de/dp/B0915Q4B74)
- [Empresia — SUCCESS COURIER SL](https://www.empresia.es/empresa/success-courier/) · [Axesor — wyszukiwarka](https://www.axesor.es/buscar/empresas?q=SUCCESS%20COURIER)
- [Zigbee2MQTT — ZM25TQ](https://www.zigbee2mqtt.io/devices/ZM25TQ.html) · [ZM25RX-08/30](https://www.zigbee2mqtt.io/devices/ZM25RX-08_30.html) · [tuya.ts](https://github.com/Koenkk/zigbee-herdsman-converters/blob/master/src/devices/tuya.ts) · [zemismart.ts](https://github.com/Koenkk/zigbee-herdsman-converters/blob/master/src/devices/zemismart.ts)
- [IEC 60335-2-97 — zakres normy](https://webstore.iec.ch/publication/24575)

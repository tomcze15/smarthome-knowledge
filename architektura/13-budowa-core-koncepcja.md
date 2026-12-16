# Budowa core, część 1: koncepcja architektury

Spisane 2026-12-15. Źródło: pytanie usera z 15.12.2026 („co najpierw: schemat budowy projektu, architektura,
wzorce?”), nasze notatki ([północ i południe](../wyjasnienie-polnoc-poludnie.md),
[HA jako backend](../home-assistant-jako-backend-naszego-produktu.md), [05](05-emulator-urzadzen.md),
[06e](06e-research-propozycja-i-pytania.md), [07](07-audyt-architektury-porownanie-platform.md),
[shelly/08](../shelly/08-plan-integracji-js.md)), kod w `/home/tomcze15/smarthome/core` (tylko przeczytany)
oraz dokumentacje czytane 15.12.2026 (lista na końcu).
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).

Wersja graficzna (cztery rysunki, przyciski odpowiedzi): <https://claude.ai/artifact/51mrgzjYE6zqC1F8kBrn3f>,
plik `/home/tomcze15/smarthome/reports/budowa-core.html`.

---

## 🎯 Wniosek

- **Najpierw koncepcja architektury**, potem foldery i narzędzia, potem repozytorium i kod. Wzorce dobieramy po
  jednym, dopiero gdy pojawi się konkretny problem. **[OPINIA]**, zgodna z przeczuciem usera.
- Koncepcja to rozpisany na moduły rysunek „północ i południe”: **model domu w środku, adaptery urządzeń na
  południu, wejścia na północy**. Środek nie zna ani jednych, ani drugich.
- ✅ 2026-12-16: user odpowiedział (sekcja 8). K1, K2 i K5 zatwierdzone; K3, K4 i K6 omówione
  i przeformułowane w [14](14-budowa-core-omowienie-brama-stabilnosc-furtka.md), a potem zatwierdzone
  w rundzie 2 ([15](15-budowa-core-stabilnosc-gwarancja.md)). Część 2 (foldery i narzędzia) jest
  w [16](16-budowa-core-czesc-2-foldery-narzedzia.md).
- **KOREKTA 2026-12-16:** folder `/home/tomcze15/smarthome/core` to piaskownica z nauki, nie projekt
  (sekcja 3). Kod projektu powstanie od zera. Repozytorium nie powstało.

## 1. Kolejność pracy

| Krok | Co | Stan |
|---|---|---|
| 0 | Wymagania: co `core` musi umieć | ✅ wynikają z zatwierdzonych decyzji (sekcja 2) |
| 1 | Koncepcja: moduły, granice, kto kogo zna | ⏳ ta notatka, czeka na usera |
| 2 | Foldery i narzędzia: drzewo folderów, nazwy, wersja Node, testy, ustawienia, zapis na dysku | następna strona |
| 3 | Repozytorium git, pierwsza lekcja CI, kod (pisze user) | lekcje |
| obok | Wzorce | po jednym, przy konkretnym problemie |

- Folder to adres modułu. Bez listy modułów układalibyśmy puste szuflady. **[OPINIA]**
- Wzorzec jest odpowiedzią na problem. YAGNI: nie budować dziś zdolności, o której tylko zakładamy, że będzie
  potrzebna. **[DOK — skrót]** [Fowler, Yagni](https://martinfowler.com/bliki/Yagni.html)
- Z góry ustalamy tylko to, czego później nie da się tanio zmienić: granice modułów i kierunek zależności.
  Tak samo w [06e](06e-research-propozycja-i-pytania.md), sekcja 4.4.
- User 15.12 wybrał „najpierw budowa core”, czyli przed modelem danych. Szkielet nie zależy od szczegółów
  modelu; dokładne typy i kształt przejścia adapter ↔ środek ustalimy w temacie 04. **[DEDUKCJA]**

## 2. Wymagania z zatwierdzonych decyzji

| Decyzja (numer z [07](07-audyt-architektury-porownanie-platform.md)) | Co wynika dla `core` | Moduł |
|---|---|---|
| 1 · mózg w domu | cały stan i logika w `core`, działa bez internetu | Model, Zapis |
| 2 · własny rdzeń, gotowe programy tylko do radia | z Zigbee2MQTT i serwerem Matter rozmawiamy jak z obcym programem | Adaptery |
| 3 · w domu bez konta | wejście domowe nie pyta chmury o nic | Wejście domowe |
| 5 · poza domem przez serwer wiadomości, jeden format na obu drogach | dwa wejścia, w środku jedna droga | Wejścia |
| 5 · warunek: uprawnień pilnuje hub także dla poleceń z zewnątrz | jedno miejsce, przez które idzie każde polecenie | Brama poleceń |
| 7 · serwis: zgody, dwa dzienniki, stan zdrowia | dziennik systemu (bez nazw) osobno od dziennika życia domu; lista zgód na hubie | Zapis, Usługi |
| 9 · szyfrowanie treści później | format wiadomości z numerem wersji; model bez zmian | Wejścia |
| 10 · jedna droga podłączenia na model | każda droga to osobny adapter | Adaptery |
| 12 · most Matter po pierwszej wersji | trzecie wejście „na północ” kiedyś | Most Matter (później) |
| uwaga usera do 3 · hub sam sprawdza licencję | sprawdzanie podpisanej licencji bez internetu | Usługi |
| 14 · kopie i aktualizacje (w kolejce) | miejsce przewidziane, treść w temacie 14 | Usługi (później) |
| [05](05-emulator-urzadzen.md) · emulator | emulator udaje Zigbee2MQTT, `core` nie widzi różnicy | Adaptery |

## 3. Stan kodu na 2026-12-15 (KOREKTA 2026-12-16: to piaskownica, nie projekt)

> **KOREKTA 2026-12-16.** User: „to co sprawdziłeś to jakaś piaskownica, coś testowałem i tyle, to nie jest
> nawet nic związanego stricte z projektem, tylko jakby nauka”. Tabela i trzy uwagi niżej **nie opisują
> projektu**. Zostają tylko jako lista kontrolna dla nowego kodu: Node z bieżącym wsparciem, Mosquitto
> z hasłem i bez otwartego portu, adresy z ustawień. Szczegóły: [14](14-budowa-core-omowienie-brama-stabilnosc-furtka.md), sekcja 1.

`/home/tomcze15/smarthome/core/src`: cztery pliki, 89 linii. Folder nie jest repozytorium git.

| Co jest dziś | Dokąd trafi |
|---|---|
| połączenie z MQTT, odbiór `zigbee2mqtt/bridge/devices` (`index.ts`) | Adapter Zigbee2MQTT |
| `toDevice`, `toKind`, typ `Z2mDevice` (`utils.ts`, `base-types.d.ts`) | Adapter Zigbee2MQTT |
| typy `Device`, `DeviceKind` | Model |
| zmienna `devices` w pamięci | Model, później także Zapis |
| serwer HTTP i `GET /devices` | Wejście domowe |

Zauważone przy czytaniu, nic nie zmienione:

- `Dockerfile` używa `node:18-alpine`. Node 18 ma status EOL, ostatnia aktualizacja 27.03.2025; wspierane linie
  to 22, 24 i 26. **[DOK]** [Node.js Releases](https://nodejs.org/en/about/previous-releases) #pulapka
- `mosquitto/config/mosquitto.conf` ma `allow_anonymous true`, a port 1883 jest wystawiony na sieć domową.
  Do zamknięcia przed pierwszym hubem u klienta. #pulapka
- `docker-compose.yml` podaje zmienną `MQTT_HOST`, ale kod jej nie czyta: adres jest na stałe
  w `base.constants.ts`.

## 4. Koncepcja

```text
PÓŁNOC      aplikacja w domu     aplikacja poza domem      (Apple, Google, Alexa: później)
                  │ ▲                    │ ▲
┌─ core: jeden program ───────────────────────────────────────────────────┐
│ WEJŚCIA    wejście domowe      wejście z chmury       (most Matter)      │
│            REST + WebSocket    nasz serwer wiadomości                    │   USŁUGI WSPÓLNE
│                  │ polecenie         ▲ zmiana stanu                      │   zapis na dysku:
│ ŚRODEK     brama poleceń ──▶  MODEL DOMU             (automatyzacje)     │     rejestr, stan,
│            uprawnienia,        urządzenia i stan      też przez bramę    │     dwa dzienniki, zgody
│            kontrola, wpis                                                │   tożsamość i licencja
│                  │ polecenie         ▲ stan w naszym języku              │   zdrowie huba
│ ADAPTERY   Zigbee2MQTT         Shelly, Sonoff         (Matter)           │   (kopie: później)
└──────────────────────────────────────────────────────────────────────────┘
                  │ ▲                    │ ▲
POŁUDNIE    Zigbee2MQTT + radio    Shelly, Sonoff (Wi-Fi)   (serwer Matter + radio)
            przez Mosquitto w hubie
```

W nawiasach: przewidziane miejsce, teraz nie budujemy.

Cztery zasady **[OPINIA]**:

1. **Środek nie zna nikogo.** Model nie wie, czym jest MQTT, HTTP ani Zigbee. Da się go sprawdzić testem bez sprzętu.
2. **Adaptery i wejścia znają środek, ale nie siebie nawzajem.**
3. **Każde polecenie idzie przez jedną bramę**: z domu, z chmury, później z automatyzacji. Tam uprawnienia
   i wpis w dzienniku. To warunek usera przy decyzji 5.
4. **Tłumaczymy raz, na brzegu.** Adapter: język urządzenia → nasz. Wejście: nasz → format wiadomości.
   To „Zasada 3” z [północy i południa](../wyjasnienie-polnoc-poludnie.md).

Układ ma nazwę: **porty i adaptery** (architektura heksagonalna). **[DOK — skrót]** Aplikacja ma dać się
sterować przez użytkowników, programy i testy oraz rozwijać w oderwaniu od urządzeń i baz; adapter zamienia
zdarzenie z zewnątrz na zwykłe wywołanie. [Cockburn](https://alistair.cockburn.us/hexagonal-architecture/)

Słowa znane userowi z REST i SyncBite:

| Moduł | Odpowiednik | Rola |
|---|---|---|
| Wejście | obsługa adresu w API (route handler) | przyjmuje, sprawdza kształt, oddaje dalej |
| Brama poleceń | akcja albo serwis | reguły: kto, co mu wolno, czy urządzenie to potrafi |
| Model domu | typy i reguły domeny bez importu bazy i HTTP | czym jest urządzenie i jaki ma stan |
| Adapter | klient obcego API (jak klient IdoSella) | zna dziwactwa jednego dostawcy i je ukrywa |
| Zapis | warstwa bazy | to, co ma przetrwać restart |

Dwie rzeczy łatwe do pomylenia:

- **Mosquitto w hubie nie jest szkieletem `core`.** Służy do rozmowy z programem radia i urządzeniami
  mówiącymi MQTT. Moduły w `core` wołają się funkcjami, bo to jeden program. **[OPINIA]**
- **Adapter to folder w naszym kodzie, nie dodatek do instalowania.** Piszemy je sami, więc mechanizm
  instalowania i izolowania dodatków odpada. **[OPINIA]**

Zgodne z wcześniejszym ustaleniem: „własny model domenowy w naszej warstwie, Zigbee2MQTT i matter-server jako
osobne usługi” ([HA jako backend](../home-assistant-jako-backend-naszego-produktu.md), sekcje 5 i 6).

## 5. Droga jednego polecenia („włącz lampę”, telefon poza domem)

1. Telefon → nasz serwer wiadomości.
2. Wejście z chmury tłumaczy wiadomość na polecenie.
3. Brama poleceń: czy wolno, czy urządzenie to umie, wpis w dzienniku. Odpowiada „przyjąłem” albo „odmawiam”.
4. Adapter Zigbee tłumaczy na język Zigbee2MQTT.
5. Zigbee2MQTT i radio.
6. Lampa się włącza.
7. Zigbee2MQTT publikuje potwierdzenie.
8. Adapter tłumaczy na nasz stan.
9. Model: lampa włączona, stan potwierdzony.
10. Dowiadują się wejścia (aplikacje w domu i poza domem) i zapis (historia).

- Polecenie z aplikacji w domu idzie tak samo; zmieniają się tylko kroki 1 i 2 (REST w sieci domowej).
- Krok 10 ma trzech słuchaczy. Tu pojawi się pierwszy wzorzec (model ogłasza zmianę, kto chce, słucha).
  Wprowadzamy go na lekcji, w której pojawi się drugi słuchacz. **[OPINIA]**
- Emulator wchodzi w miejsce kroku 5 ([05](05-emulator-urzadzen.md)).

## 6. Jak robią inni (czytane 2026-12-15)

| Kto | Środek | Jak dochodzą urządzenia | Procesy |
|---|---|---|---|
| Home Assistant | maszyna stanów, szyna zdarzeń, rejestr akcji; części nie znają się nawzajem | integracje, styk przez encje | jeden program w Pythonie, pętla zdarzeń na jednym wątku **[DOK]** |
| openHAB | widok fizyczny (Things) i funkcjonalny (Items), spięte łączami | Bindings, opisane jako programowe adaptery | **[DO SPRAWDZENIA]** |
| ioBroker | koordynator js-controller, bazy obiektów i stanów | adaptery; nie rozmawiają ze sobą bezpośrednio | każda instancja adaptera to osobny proces **[DOK]** |
| Homey | urządzenie opisane zdolnościami (capabilities) | aplikacja z folderem `drivers`: sterownik (parowanie) i urządzenie (funkcje) | **[DO SPRAWDZENIA]** |
| My (propozycja) | model domu i brama poleceń | adaptery jako foldery | jeden program, programy radia osobno |

- Bierzemy: adapter tłumaczy, środek nie zna sprzętu (wszyscy); jeden program (Home Assistant); adaptery nie
  rozmawiają ze sobą (ioBroker).
- Nie bierzemy: osobnego procesu na adapter. Odporność na awarię sterownika kosztuje pamięć i ruchome części;
  przy kilku własnych adapterach to za dużo. **[OPINIA]**
- Jeden program na start: nawet doświadczeni architekci rzadko trafiają z granicami od razu, a przenoszenie
  funkcji między usługami jest dużo trudniejsze niż w jednej całości. **[DOK — skrót]**
  [Fowler, MonolithFirst](https://martinfowler.com/bliki/MonolithFirst.html)
- Furtka: adapter rozmawia ze środkiem wąskim przejściem, więc da się go kiedyś wynieść do osobnego programu.
  Radio już tak działa (Zigbee2MQTT jest osobnym kontenerem). **[DEDUKCJA]**

## 7. Co teraz, a co później

| Kiedy | Co |
|---|---|
| teraz | moduły i granice, kierunek zależności, jedna brama poleceń, jeden program |
| część 2 | drzewo folderów, nazwy plików, wersja Node, testy, ustawienia zamiast adresów w kodzie, zapis na dysku |
| temat 04 (model danych) | kształt urządzenia, części, funkcji, poleceń i zdarzeń; kształt przejścia adapter ↔ środek |
| lekcje | wzorce: ogłaszanie zmian, ponawianie, kolejka poleceń do urządzenia, które nie odpowiada |
| później | automatyzacje, most Matter, kopie i aktualizacje, szyfrowanie treści |

## 8. Decyzje: odpowiedzi usera z 2026-12-16

| Punkt | Odpowiedź | Stan |
|---|---|---|
| K1. Kolejność pracy: koncepcja → foldery i narzędzia → repozytorium i lekcje; wzorce po jednym | zatwierdzam | ✅ #decyzja (2026-12-16) |
| K2. Układ: model w środku, adaptery na południu, wejścia na północy | zatwierdzam; „to będzie heksagonalna architektura” | ✅ #decyzja (2026-12-16) |
| K3. Jedna brama poleceń | chcę omówić (kolejki, MQTT, RxJS) | ⏳ nowe brzmienie w [14](14-budowa-core-omowienie-brama-stabilnosc-furtka.md), sekcja 3 |
| K4. `core` to jeden program | chcę omówić (mikroserwisy, stabilność) | ⏳ nowe brzmienie w 14, sekcja 4 |
| K5. Mosquitto w hubie tylko do rozmowy z programem radia i urządzeniami | zatwierdzam | ✅ #decyzja (2026-12-16) |
| K6. Adaptery jako foldery, bez mechanizmu dodatków | chcę omówić (furtka dla twórców wtyczek) | ⏳ nowe brzmienie w 14, sekcja 5 |
| P1. Zwyczaje z SyncBite | tak, ale omówmy wyjątki | ⏳ 14, sekcja 7 |
| P2. Co zaraz po tej stronie | najpierw pytania do tej strony | ✅ odpowiedzi w 14; kolejność w 14, sekcja 8 |

## 9. Czego nie sprawdziłem #do-sprawdzenia

- Shelly i Sonoff: przez Mosquitto w hubie czy bezpośrednio. W notatkach są oba warianty
  ([shelly/08](../shelly/08-plan-integracji-js.md), krok 4). Dla koncepcji bez znaczenia, różnica zamyka się
  w adapterze. Do rozstrzygnięcia przy modelu danych i liście modeli, które przyszły do usera.
  Doprecyzowanie 16.12: chodzi o lokalny język urządzenia Wi-Fi w naszym adapterze, nie o wybór klienta.
- Jak dzielą procesy openHAB i Homey.
- Granice modułów to pierwsze przybliżenie; po dwóch albo trzech adapterach coś pewnie przesuniemy. **[OPINIA]**

---

## Źródła

Wszystkie czytane 2026-12-15.

- [Alistair Cockburn: Hexagonal architecture (Ports and Adapters)](https://alistair.cockburn.us/hexagonal-architecture/)
- [Home Assistant: Core architecture](https://developers.home-assistant.io/docs/architecture/core/)
- [openHAB: Concepts](https://www.openhab.org/docs/concepts/)
- [ioBroker: architecture](https://github.com/ioBroker/ioBroker.docs/blob/master/docs/en/basics/architecture.md)
- [Homey Apps SDK: App](https://apps.developer.homey.app/the-basics/app)
- [Homey Apps SDK: Drivers & Devices](https://apps.developer.homey.app/the-basics/devices)
- [Martin Fowler: Yagni](https://martinfowler.com/bliki/Yagni.html)
- [Martin Fowler: MonolithFirst](https://martinfowler.com/bliki/MonolithFirst.html)
- [Node.js: Releases](https://nodejs.org/en/about/previous-releases)

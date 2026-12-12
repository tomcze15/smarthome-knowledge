# Emulator urządzeń — udawane Zigbee do testów bez sprzętu

Spisane 2026-10-27. Źródło: rozmowa 27.10.2026.
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).

---

## 1. Cel

Testować hub bez prawdziwych urządzeń: dodawać „urządzenia”, udawać, że czujnik wykrył ruch
albo wodę, że roleta jedzie do 40%, i sprawdzać grupowanie, pokoje, uprawnienia.
Prawdziwy sprzęt usera: 2 czujniki ruchu, lampka, gniazdko (Zigbee) — za mało na testy skali.

## 2. Poziom: udajemy Zigbee2MQTT #decyzja

| Poziom | Co udajemy | Praca |
|---|---|---|
| Radio Zigbee | prawdziwe urządzenie w eterze | ❌ ogrom, bez sensu |
| **Zigbee2MQTT** | program publikujący w MQTT to samo co Z2M | 🟢 mało — **wybrany** |
| Nasz model domenowy | gotowe „nasze” urządzenia, z pominięciem Z2M | bardzo mało, do testów samej logiki |

Backend huba rozmawia z Zigbee **wyłącznie przez MQTT**. Emulator publikuje:

- `zigbee2mqtt/bridge/devices` — lista urządzeń z ich `exposes`,
- `zigbee2mqtt/<nazwa>` — stan,

i reaguje na `zigbee2mqtt/<nazwa>/set`. Backend nie odróżni go od prawdziwego Z2M.
W docker-compose podmienia się Z2M na emulator.

## 3. Gdzie działa #decyzja

- **Najpierw laptop** — dongle nie jest potrzebny, wystarczy Mosquitto.
- **Potem RPi5** — hub w docelowym środowisku: ten sam Docker, sieć, backend.
  Gdy przyjdą prawdziwe urządzenia, emulator zastępuje prawdziwe Z2M.

## 4. Skąd definicje urządzeń #decyzja

Z repozytorium **`zigbee-herdsman-converters`** (używa go Zigbee2MQTT): dla każdego modelu
są tam pola (`state`, `brightness`, `color`, `occupancy`, `water_leak`, `position`,
`battery`…), ich wartości, zakresy i to, co da się ustawić. Nagrywanie prawdziwych urządzeń
**nie jest potrzebne**.

Nie emulujemy tysięcy modeli — wystarczy ok. 10 reprezentatywnych typów:
gniazdko z pomiarem mocy, żarówka ściemniana, żarówka kolorowa, czujnik ruchu, czujnik otwarcia,
czujnik wody, czujnik temperatury i wilgotności, termostat, roleta, zamek.

## 5. Co daje emulator

- **skala** — 50 urządzeń w 8 pokojach,
- **przypadki brzegowe** — urządzenie offline, słaba bateria, nieznany typ, dziwne dane,
- **praca bez sprzętu**,
- **automatyczne testy** przy każdej zmianie kodu.

⚠️ Emulator nie ma dziwactw prawdziwego sprzętu (rytm raportowania, stan po zaniku prądu).
Ustalenie: **wyjdzie w testach na prawdziwych urządzeniach.**

## 6. Matter — później

**[DEDUKCJA]** Repo `connectedhomeip` ma przykładowe aplikacje (np. lampka, urządzenie ze
wszystkimi klastrami), które działają na Linuksie jak prawdziwe urządzenia Matter.
Dobre do testów adaptera Matter, gdy do niego dojdziemy. #do-sprawdzenia

## 7. Kolejność

Emulator wymaga **modelu danych** — to model mówi, co testujemy.
Najpierw [04-model-danych-urzadzen.md](04-model-danych-urzadzen.md), potem emulator
(**[DEDUKCJA]** podstawowa wersja: rzędu 1–2 dni pracy).

# Zdalny dostęp: hub łączy się z chmurą, nie telefon z hubem

Spisane 2026-10-27. Źródło: rozmowa 25.10.2026, opis działania znanych marek (Hue, Tuya, Shelly).
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).

---

## 1. Problem

Hub stoi w domu klienta za routerem. Z internetu nie da się do niego wejść:

- router nie przepuszcza połączeń przychodzących,
- wielu operatorów nie daje publicznego adresu IP (**CGNAT**), więc nawet przekierowanie portów nie pomoże.

Telefon w LTE nie ma jak „zapukać” do huba.

## 2. Rozwiązanie stosowane wszędzie: połączenie wychodzące #decyzja

```
hub w domu ──(sam otwiera stałe połączenie)──► nasz serwer ◄── aplikacja na telefonie
```

1. Hub po włączeniu sam łączy się z naszym serwerem i trzyma połączenie.
   Połączenia **wychodzące** router przepuszcza zawsze.
2. Aplikacja łączy się z tym samym serwerem.
3. Serwer przekazuje wiadomości między nimi.

**[DEDUKCJA]** Tak działają Philips Hue, Tuya/Smart Life, Shelly Cloud, Aqara, IKEA Dirigera,
Google Nest, Amazon Echo, Ring. Nikt nie każe klientom otwierać portów.

Dwa warianty:

| Wariant | Co płynie | Kiedy |
|---|---|---|
| **Kanał wiadomości** (np. MQTT) | krótkie wiadomości: komendy, stany, zdarzenia | 🎯 **nasz wybór** — mamy własną aplikację |
| Pełny tunel | cały interfejs huba, np. strona WWW (tak robi Home Assistant Cloud) | gdy produktem jest panel WWW huba |

## 3. Dlaczego MQTT #decyzja

User wybrał MQTT do komunikacji hub ↔ serwer. Zaletą nie jest sama szybkość (różnice są małe),
tylko to, co protokół daje za darmo:

- **stałe połączenie** z automatycznym wznawianiem,
- **retained** — broker pamięta ostatni stan, aplikacja widzi go od razu po otwarciu,
- **Last Will** — broker sam ogłasza „hub offline”, gdy połączenie zerwie się bez pożegnania,
- małe zużycie łącza; bezczynne połączenie prawie nic nie kosztuje.

## 4. Kto co robi

| Część | Rola |
|---|---|
| **Supabase** | konta, przypisanie huba do konta i domowników, informacja o premium |
| **Broker MQTT na VPS** | bieżące sterowanie i stany urządzeń |
| **Hub** | lokalne sterowanie zawsze; do chmury wychodzi sam |
| **Tailscale** | wyłącznie dostęp serwisowy firmy — patrz [02](02-tailscale-headscale-serwis.md) |

## 5. Basic też steruje zdalnie #decyzja

Ustalenie z 25.10.2026: **sterowanie spoza domu jest w pakiecie basic**. Premium to funkcje
dodawane później. Konsekwencja: serwer utrzymuje połączenia wszystkich hubów, więc jego koszt
musi się zmieścić w cenie huba. **[DEDUKCJA]** Jest niewielki — jeden niedrogi serwer obsłuży
tysiące bezczynnych połączeń MQTT.

## 6. W domu bez serwera

Gdy telefon jest w domowym Wi-Fi albo pada internet, aplikacja rozmawia z hubem **bezpośrednio**
(mDNS + WebSocket, wg BRIEF-APKA). To przewaga nad Tuya, gdzie bez chmury wiele nie działa.
Szczegóły: [../local-first.md](../local-first.md).

## 7. Otwarte decyzje (Planka → Architektura i decyzje)

### Jak telefon poza domem łączy się z hubem: MQTT czy API?

| Opcja | Plusy | Minusy |
|---|---|---|
| **A. Telefon → broker MQTT przez WebSocket (WSS)**, logowanie tokenem z Supabase | bez własnego serwera pośredniczącego; ten sam mechanizm obsłuży panel WWW | trzeba dobrze ustawić ACL |
| B. Telefon → nasze API → serwer → MQTT → hub | pełna kontrola logiki na serwerze | dodatkowy serwer do napisania |

Rekomendacja: **A**. ⚠️ BRIEF mówi „telefon NIGDY nie gada z MQTT” — to dotyczy **lokalnego**
MQTT z tematami `zigbee2mqtt/...`. W brokerze w chmurze mogą płynąć wyłącznie wiadomości
**naszego modelu domenowego**, nigdy surowe tematy Zigbee. Wtedy zasada
[północ–południe](../wyjasnienie-polnoc-poludnie.md) zostaje zachowana.

🎯 Najlepiej: **ten sam format wiadomości w LAN i w chmurze** — jedna logika w aplikacji,
dwa sposoby dostarczenia.

### Który broker: Mosquitto czy EMQX?

| Opcja | Plusy | Minusy |
|---|---|---|
| **Mosquitto** na VPS | znamy go z `core/`, lekki | logowanie JWT z Supabase tylko przez wtyczkę #do-sprawdzenia |
| **EMQX** na VPS | wbudowane JWT i ACL z tokenu, panel, duża skala | cięższy; licencja zmieniała się w ostatnich latach #do-sprawdzenia |
| Supabase Realtime | zero własnego serwera | słabiej sprawdzony przy tysiącach stałych połączeń |

Rekomendacja: własny broker na obecnym VPS (projekt syncbite — na start OK, potem osobna maszyna),
**na start Mosquitto**. Od pierwszego dnia: TLS, zero anonimowych połączeń, ACL.

## 8. Na później

- **Powiadomienia push** — MQTT działa tylko przy otwartej aplikacji; alarmy przy zamkniętej
  idą przez FCM (Firebase Cloud Messaging, obsługuje też iPhone'y przez APNs).
- **Panel WWW** — osobna aplikacja w React / Next.js (nie Flutter Web), łączy się z tym samym
  brokerem co telefon.
- **Szyfrowanie end-to-end** — serwer przekazuje, ale nie czyta treści; format wiadomości ma
  pozwalać dodać je później.

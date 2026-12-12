# Tailscale, Headscale i dostęp serwisowy do hubów klientów

Spisane 2026-10-27. Źródło: rozmowa 25.10.2026; ceny z przewodników SSD Nodes i Costbench
(stan na sierpień–październik 2026), nie z oficjalnego cennika.
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).

---

## 1. Stan obecny

- Wszystkie urządzenia są w **chmurze Tailscale** (`tail145238.ts.net`): desktop, laptop, iPhone,
  RPi5 (`pi-tomcze15`), VPS syncbite. Plan darmowy, 1 użytkownik.
- Serwer Headscale (`headscale-amd-tomcze15`, Oracle Cloud) stoi, ale **nikt z niego nie korzysta**.
- `ssh rpi5` w `~/.ssh/config` łączy się **po adresie Tailscale** (`pi-tomcze15` → MagicDNS →
  `100.81.14.46`), nie po adresie z routera (`192.168.0.199`).

## 2. Ceny Tailscale (X 2026)

| Plan | Cena | Limit |
|---|---|---|
| Personal | 0 zł | do 6 użytkowników, urządzenia bez limitu, 50 urządzeń otagowanych (kolejne ok. 1 $/mies.) |
| Standard | ok. 8 $ / użytkownik / mies. | dla firm |
| Premium | ok. 18 $ / użytkownik / mies. | |

Plany zmieniono 8.04.2026 (zniknął Personal Plus). #do-sprawdzenia na tailscale.com/pricing
przed decyzją, a także: czy darmowego planu wolno używać w małej firmie.

**Użytkownik ≠ urządzenie.** Użytkownik to osoba z kontem (Google, GitHub…), ma dowolnie
wiele urządzeń. Serwery i huby bez właściciela oznacza się **tagiem** — nie liczą się jako
użytkownicy, ale mają osobny limit.

## 3. Na teraz: zostajemy przy Tailscale #decyzja

- Kosztuje 0 zł i nic nie trzeba utrzymywać.
- 🔴 **Nie dawać nikomu swojego konta.** Zapraszać jako osobnych użytkowników — każdemu
  można dostęp odebrać.
- Headscale zostaje do testów. Przejście później jest łatwe: Headscale używa tych samych
  aplikacji Tailscale.

## 4. Huby klientów — VPN raczej nie

Gdyby każdy hub klienta stał na stałe w Tailscale/Headscale:

- ⚠️ koszt rośnie z każdym hubem (otagowane urządzenia ponad limit),
- przy Headscale wraca pytanie o skalowanie,
- 🔴 firma ma **stały dostęp do domów wszystkich klientów** (RODO, zaufanie),
- bez ACL hub klienta A widzi hub klienta B.

A gdyby **telefony klientów** miały łączyć się przez VPN, każdy klient byłby płatnym
użytkownikiem. Dlatego zdalne sterowanie dla klientów idzie przez MQTT —
[01-zdalny-dostep-mqtt.md](01-zdalny-dostep-mqtt.md).

## 5. Rekomendacja: serwis przez kanał MQTT + tunel na żądanie

| Opcja | Plusy | Minusy |
|---|---|---|
| A. Każdy hub stale w VPN | pełny SSH zawsze | koszt, skala, RODO |
| **B. Kanał MQTT + tunel na żądanie** | logi, diagnostyka, aktualizacje idą tym samym połączeniem co sterowanie; tunel (np. SSH) włączany **za zgodą klienta** na czas zgłoszenia | trzeba zaprojektować komendy serwisowe |

**[DEDUKCJA]** Ok. 95% serwisu załatwia kanał MQTT, który i tak musi istnieć.
Tailscale tylko na hubach testowych i deweloperskich. Klient ma w aplikacji przełącznik
„zezwól serwisowi na zdalny dostęp” + zapis w regulaminie.

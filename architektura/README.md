# Architektura produktu — spis

Ustalenia z rozmów o tym, jak hub, aplikacja i chmura mają ze sobą współpracować.
Spisane 2026-10-27 z rozmów z 25–27.10.2026.
Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md).

Zadania i otwarte decyzje są w **Plance**: projekt „Smart Home”, tablice Aplikacja mobilna, Hub,
Chmura oraz Architektura i decyzje. Notatki mówią **dlaczego**, Planka mówi **co dalej**.

---

| Plik | O czym | Stan |
|---|---|---|
| [01-zdalny-dostep-mqtt.md](01-zdalny-dostep-mqtt.md) | jak telefon steruje domem spoza domu: hub łączy się z chmurą, nie odwrotnie | ✅ kierunek ustalony, szczegóły otwarte |
| [02-tailscale-headscale-serwis.md](02-tailscale-headscale-serwis.md) | ceny Tailscale, kiedy Headscale, jak firma serwisuje huby klientów | ✅ |
| [03-pierwsze-uruchomienie-i-parowanie.md](03-pierwsze-uruchomienie-i-parowanie.md) | pierwsze podłączenie bez internetu i bez QR na obudowie, klucze, role | ⏳ rekomendacja, czeka na decyzję |
| [04-model-danych-urzadzen.md](04-model-danych-urzadzen.md) | czym jest „urządzenie”: nasz model na szkielecie Mattera | ⏳ w trakcie omawiania |
| [05-emulator-urzadzen.md](05-emulator-urzadzen.md) | udawane urządzenia Zigbee do testów bez sprzętu | ✅ kierunek ustalony |
| [07-audyt-architektury-porownanie-platform.md](07-audyt-architektury-porownanie-platform.md) | cały układ na jednym schemacie, 5 sposobów budowy systemu, 14 marek, lista 14 decyzji | 15.12.2026: 11 zatwierdzonych, 0 czeka, 2 w kolejce; teraz budowa core (13), po niej model danych |
| [08-omowienie-lacznosc-serwis-vpn.md](08-omowienie-lacznosc-serwis-vpn.md) | omówienie decyzji 5, 6, 7, 8 i 10: telefon poza domem (A czy B), Mosquitto czy EMQX, trzy stopnie serwisu, Tailscale, dwa źródła; Homey jako konkurent | 12.12.2026: user odpowiedział, ciąg dalszy w 09 |
| [09-omowienie-runda-2-serwis-vpn-identyfikatory.md](09-omowienie-runda-2-serwis-vpn-identyfikatory.md) | runda 2: co REST-em, a co wiadomościami; trzy środowiska; co hub robi sam, a co technik; Tailscale to VPN; wspólny numer urządzenia i jak scalają (albo nie) HA, Google, Alexa, Tuya, Sonoff, Aqara | 12.12.2026: user dopytał, ciąg dalszy w 10 |
| [10-omowienie-runda-3-proces-dane-kopie.md](10-omowienie-runda-3-proces-dane-kopie.md) | runda 3: środowiska i CI/CD; kilka dróg zgody na serwis; trzy koszyki danych ze spisem urządzeń; klucz do kopii; hub widoczny na żywo; jedna droga na model krok po kroku | 15.12.2026: user odpowiedział, ciąg dalszy w 12 |
| [11-pytania-prawne-dostep-serwisowy.md](11-pytania-prawne-dostep-serwisowy.md) | dziesięć pytań do prawnika z przepisami u źródła: RODO, dostęp do urządzenia użytkownika (PKE art. 399), Data Act, CRA, KK art. 267 | do rozmowy z prawnikiem |
| [12-omowienie-runda-4-role-statystyka-klucz.md](12-omowienie-runda-4-role-statystyka-klucz.md) | runda 4: role i zakresy dostępu po naszej stronie; po co wyłącznik statystyki (PKE art. 400); klucz do kopii domyślnie u nas; budowa core jako nowy temat | ✅ 15.12.2026: user odpowiedział (sekcja 7); ciąg dalszy w 13 |
| [13-budowa-core-koncepcja.md](13-budowa-core-koncepcja.md) | budowa core, część 1: kolejność pracy (koncepcja → foldery → repozytorium, wzorce po jednym), moduły (wejścia, brama poleceń, model domu, adaptery), droga jednego polecenia, porównanie z HA, openHAB, ioBroker i Homey | 16.12.2026: user odpowiedział (sekcja 8), K1, K2, K5 ✅; sekcja 3 z KOREKTĄ (piaskownica); ciąg dalszy w 14 |
| [14-budowa-core-omowienie-brama-stabilnosc-furtka.md](14-budowa-core-omowienie-brama-stabilnosc-furtka.md) | budowa core, omówienie: polecenie a zdarzenie a kolejka (brama, szyna zdarzeń, RxJS), stabilność (nadzorca, strażnik, osobny proces; co zmienili ioBroker, Homebridge, HA), furtka dla twórców wtyczek (dwie furtki, kontrakt adaptera), zwyczaje, co dalej | ✅ 16.12.2026: user odpowiedział (sekcja 9), K3, K4, K6, Z1, P1a, D1 zatwierdzone; ciąg dalszy w 15 i 16 |
| [15-budowa-core-stabilnosc-gwarancja.md](15-budowa-core-stabilnosc-gwarancja.md) | budowa core, runda 2: odpowiedzi usera; gwarancja stabilności (awaria urządzenia a zawieszony program, dwie próby z pomiarami, bezpiecznik, wątek-strażnik, kwarantanna, test odporności); korekta o Dockerze | ✅ 17.12.2026: user odpowiedział (P1c zatwierdzone; S1, S2 omówione w 17) |
| [16-budowa-core-czesc-2-foldery-narzedzia.md](16-budowa-core-czesc-2-foldery-narzedzia.md) | budowa core, część 2: foldery i kto kogo importuje, jedno repozytorium, narzędzia (Node 26, TypeScript 6.0 bez budowania, importy `#/`, `node --test`, ESLint), próba zestawu i trzy pułapki, pierwsza lampa | ✅ 17.12.2026: user odpowiedział (F1, N1, N2, N3, L1 zatwierdzone; F2, N4 omówione w 17) |
| [17-budowa-core-runda-3-izolacja-procesy.md](17-budowa-core-runda-3-izolacja-procesy.md) | budowa core, runda 3: odpowiedzi usera; osiem prób (jeden wątek, wątek na adapter, proces na adapter) i koszt; zmiana rekomendacji na osobny proces dla każdego adaptera; strażnik z dwoma progami; repozytorium i testy według folderu; Zod w drzwiach; TypeScript 6 a 7 | ✅ 17.12.2026: user odpowiedział (K4c, S1, F2, N4a, N4b zatwierdzone; S2 omawiane w 18) |
| [18-budowa-core-runda-4-straznik-wzorce.md](18-budowa-core-runda-4-straznik-wzorce.md) | budowa core, runda 4: odpowiedzi usera; krytyka prób robionych bez uprzedzenia; wzorce i wartości domyślne z Kubernetes, systemd, Dockera, Erlanga, Chromium; proponowany schemat strażnika (limit czasu, bezpiecznik, bicie serca i restart); otwarte: miejsce CI/CD | ✅ 17.12.2026: S2 uzgodnione, budowa core zamknięta; zasada pracy „każdy kąt”; ⏳ otwarte, niepilne: system huba (Buildroot), miejsce CI/CD |
| [19-smart15-dziennik-budowy.md](19-smart15-dziennik-budowy.md) | dziennik budowy projektu `smart15` krok po kroku: zasady pracy (każdy kąt, wszystko w kontenerze), krok 1 (folder i git), krok 2 (`compose.yaml` z Node 26: każda linia z uzasadnieniem i źródłem), krok 3 (pierwszy commit), kroki 4 do 7 (TypeScript, ESLint, Prettier), plan CI/CD z 20.12 (GitHub Actions, aktualizacje przez pobieranie, Jenkins do nauki) | 🔄 w toku: krok 8 (model lampy) |

### Research: model danych urządzeń (2026-10-27)

Jeden raport podzielony na 5 części, czytać po kolei. Ok. 230 źródeł, oznaczenia [DOK]/[OPINIA]/[DEDUKCJA].

| Plik | Co zawiera | Stan |
|---|---|---|
| [06a-research-przeglad-platform.md](06a-research-przeglad-platform.md) | W skrócie + tabela 22 platform i standardów (rozdział 1) | ✅ |
| [06b-research-trudne-przypadki-1.md](06b-research-trudne-przypadki-1.md) | części, multisensory, role właściwości, jednostki, funkcje producenta, wersjonowanie, zdarzenia, dostępność (2.1–2.8) | ✅ |
| [06c-research-trudne-przypadki-2.md](06c-research-trudne-przypadki-2.md) | tożsamość, pokoje i grupy, uprawnienia, wiele źródeł, energia, sceny, nazwy, komunikacja (2.9–2.16) | ✅ |
| [06d-research-antywzorce.md](06d-research-antywzorce.md) | co praktycy chwalą i krytykują, oś czasu migracji, antywzorce A1–A15 (rozdział 3) | ✅ |
| [06e-research-propozycja-i-pytania.md](06e-research-propozycja-i-pytania.md) | 🎯 propozycja modelu, odrzucone alternatywy, co ustalić od razu, 14 otwartych pytań (rozdziały 4–5) | ⏳ do omówienia |

Materiały źródłowe researchu (surowe notatki 5 wątków):
[standardy i protokoły](../../research_notes/Model%20danych%20urządzeń%20smart%20home/standardy_i_protokoly.md) ·
[platformy hubowe](../../research_notes/Model%20danych%20urządzeń%20smart%20home/platformy_hubowe.md) ·
[ekosystemy chmurowe](../../research_notes/Model%20danych%20urządzeń%20smart%20home/ekosystemy_chmurowe.md) ·
[opinie praktyków](../../research_notes/Model%20danych%20urządzeń%20smart%20home/opinie_praktykow_i_antywzorce.md) ·
[trudne przypadki](../../research_notes/Model%20danych%20urządzeń%20smart%20home/trudne_przypadki.md)

## Powiązane spoza folderu

- [../local-first.md](../local-first.md) — co działa, gdy pada internet
- [../licencja-premium-podpisany-token.md](../licencja-premium-podpisany-token.md) — premium offline
- [../home-assistant-jako-backend-naszego-produktu.md](../home-assistant-jako-backend-naszego-produktu.md) — własny model domenowy, HA jako wymienialny adapter
- [../wyjasnienie-polnoc-poludnie.md](../wyjasnienie-polnoc-poludnie.md) — dlaczego telefon nie gada z lokalnym MQTT
- [../matter/README.md](../matter/README.md) — Matter od podstaw
- `~/smarthome/sandbox/BRIEF-APKA.md` — brief aplikacji; ⚠️ §7 („NIE logowanie Google”) nie uwzględnia jeszcze ustaleń z tego folderu

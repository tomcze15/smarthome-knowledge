# Pytania prawne: dostęp serwisowy i dane z huba klienta

Spisane 2026-12-12. Źródło: dziesięć pytań z notatek [08](08-omowienie-lacznosc-serwis-vpn.md) (sekcja 3)
i [09](09-omowienie-runda-2-serwis-vpn-identyfikatory.md) (sekcja 3) oraz przepisy czytane u źródła 12.12.2026
(lista na końcu). Legenda: [KONWENCJA-NOTATEK.md](../KONWENCJA-NOTATEK.md). Spis: [README.md](README.md).

🔴 **To nie jest porada prawna.** Przy każdym pytaniu jest przepis przepisany ze źródła **[DOK]**, mój wniosek
**[DEDUKCJA]** i to, o co trzeba zapytać prawnika. Żadnego pytania nie rozstrzygam.

---

## 🎯 Wniosek

- Gra tu pięć aktów, nie jeden. Oprócz RODO i kodeksu karnego są: przepis o dostępie do urządzenia użytkownika
  (dyrektywa o e-prywatności, w Polsce Prawo komunikacji elektronicznej), unijne rozporządzenie o danych (Data Act)
  i rozporządzenie o cyberodporności (CRA).
- 🔴 **Największe znalezisko:** samo wysyłanie danych z huba na nasz serwer jest „uzyskaniem dostępu do informacji
  w urządzeniu użytkownika” i wymaga zgody, chyba że jest konieczne do usługi, której klient zażądał. Dotyczy to
  także danych, które nie są osobowe (sekcja 2).
- Z tego wynika projekt, który opłaca się niezależnie od odpowiedzi prawnika: zgody jako lista przełączników na
  hubie, dwa osobne dzienniki, zapis każdego wejścia technika (sekcja 4).

## 1. Które przepisy tu grają

| Akt | Czego dotyczy u nas | Od kiedy |
|---|---|---|
| RODO (rozporządzenie 2016/679) | dane o domownikach: logi zdarzeń, nazwy, kopie | obowiązuje |
| Dyrektywa 2002/58/WE art. 5 ust. 3; w Polsce Prawo komunikacji elektronicznej (PKE) art. 399 | każde pobranie informacji z huba, także nieosobowej | PKE: ustawa z 12.07.2024, Dz.U. 2024 poz. 1221 |
| Data Act (rozporządzenie 2023/2854) | dane, które wytwarza hub jako „produkt skomunikowany” | stosowany od 12.09.2025 [DOK — art. 50] |
| CRA (rozporządzenie 2024/2847) | bezpieczeństwo huba i naszej chmury, aktualizacje, zdalny dostęp | od 11.12.2027; zgłaszanie podatności (art. 14) od 11.09.2026 [DOK — art. 71] |
| Kodeks karny art. 267 | wejście technika na hub bez uprawnienia | obowiązuje |

## 2. 🔴 Dostęp do informacji w urządzeniu użytkownika

**Dyrektywa 2002/58/WE, art. 5 ust. 3 [DOK]:** „the storing of information, or the gaining of access to information
already stored, in the terminal equipment of a subscriber or user is only allowed on condition that the subscriber
or user concerned has given his or her consent, having been provided with clear and comprehensive information”.
Wyjątek: gdy jest to „strictly necessary in order for the provider of an information society service explicitly
requested by the subscriber or user to provide the service”.

**PKE art. 399 [DOK — tekst z api.sejm.gov.pl]:**

- ust. 1: przechowywanie informacji lub uzyskiwanie dostępu do informacji już przechowywanej w telekomunikacyjnym
  urządzeniu końcowym jest dozwolone, gdy użytkownik został uprzednio poinformowany o celu i o możliwości określenia
  warunków „za pomocą ustawień oprogramowania” lub „konfiguracji usługi”, wyraził zgodę, a dostęp nie powoduje zmian
  konfiguracyjnych w urządzeniu i oprogramowaniu;
- ust. 2: zgodę można wyrazić „za pomocą ustawień oprogramowania zainstalowanego w wykorzystywanym przez niego
  telekomunikacyjnym urządzeniu końcowym lub konfiguracji usługi”;
- ust. 3: warunków nie stosuje się, gdy dostęp jest konieczny do wykonania transmisji albo do „dostarczania usługi
  telekomunikacyjnej lub usługi świadczonej drogą elektroniczną, żądanej przez abonenta lub użytkownika końcowego”;
- ust. 4: instalowanie oprogramowania w urządzeniu użytkownika wymaga uprzedniej informacji o celu i sposobie
  usunięcia oraz zgody przed instalacją.
- Definicja (art. 2): telekomunikacyjne urządzenie końcowe to „urządzenie telekomunikacyjne przeznaczone do
  podłączenia bezpośrednio lub pośrednio do zakończenia sieci” [DOK].

**Europejska Rada Ochrony Danych, wytyczne 2/2023, wersja 2.0 z 7.10.2024 [DOK]:**

- pkt 60: urządzenie IoT podłączone bezpośrednio lub pośrednio do sieci publicznej „would itself be considered
  a terminal equipment”, a przez instrukcję w kodzie urządzenia, żeby wysyłało dane na zdalny serwer, następuje
  „a ‘gaining of access’”; nie ma znaczenia, czy dane płyną na bieżąco, czy są najpierw zbierane lokalnie;
- pkt 33: tak samo jest, gdy podmiot rozprowadza oprogramowanie, które potem samo woła jego serwer;
- pkt 10 (za Trybunałem Sprawiedliwości UE): ochrona dotyczy każdej informacji w urządzeniu, „regardless of whether
  or not it is personal data”;
- pkt 4 i 56: wytyczne **nie** analizują wyjątków; trzeba je ocenić w każdym przypadku osobno.

**[DEDUKCJA]** Hub jest urządzeniem użytkownika, a my piszemy jego oprogramowanie, więc przepis obejmuje wszystko,
co hub nam wysyła: stan zdrowia, spis urządzeń, statystykę, logi, kopie. Pytanie brzmi tylko, co mieści się
w wyjątku „usługa żądana przez użytkownika”, a co wymaga zgody. Zob. pytania 4 i 8.

**[DEDUKCJA]** Ust. 4 dotyczy też aktualizacji: klient powinien przed pierwszą wiedzieć, że hub je instaluje, i się
na to zgodzić. Do tematu 14.

## 3. Dziesięć pytań

### 1. Logi huba a RODO: umowa czy zgoda? Co z domownikami bez umowy?

- [DOK] Dane osobowe to każda informacja o osobie możliwej do zidentyfikowania (art. 4 pkt 1).
- [DOK] Podstawy z art. 6 ust. 1: lit. a zgoda; lit. b przetwarzanie „necessary for the performance of a contract
  to which the data subject is party”; lit. f prawnie uzasadnione interesy administratora, o ile nie przeważają
  interesy osoby, „in particular where the data subject is a child”.
- **[DEDUKCJA]** Umowa (lit. b) obejmuje tylko osobę, która ją zawarła. Dla pozostałych domowników zostaje zgoda
  albo uzasadniony interes, a w domu są dzieci.
- **Do prawnika:** na czym oprzeć czytanie pełnych logów przy zgłoszeniu; czy wystarczy uzasadniony interes
  z zapisem wejścia; jak potraktować dzieci i gości.

### 2. Kto jest administratorem danych na hubie? Czy potrzebna umowa powierzenia?

- [DOK] Administrator „determines the purposes and means of the processing”; podmiot przetwarzający przetwarza
  „on behalf of the controller” (art. 4 pkt 7 i 8).
- [DOK] Motyw 18: RODO nie dotyczy osoby fizycznej w czynnościach czysto domowych, ale dotyczy administratorów
  i podmiotów przetwarzających, którzy dostarczają środków do takiego przetwarzania.
- [DOK] Powierzenie wymaga umowy, w której podmiot przetwarzający działa „only on documented instructions from the
  controller” (art. 28 ust. 3).
- **[DEDUKCJA]** Dopóki dane leżą tylko na hubie, klient korzysta z nich prywatnie. Gdy pobieramy logi albo
  trzymamy kopię, przetwarzamy my. Nie wiem, czy wtedy jesteśmy administratorem (bo sami ustalamy cel: serwis), czy
  podmiotem przetwarzającym dla klienta, który sam jest wyłączony spod RODO.
- **Do prawnika:** nasza rola przy logach, przy kopiach i przy stanie zdrowia; jaka umowa z klientem.

### 3. Kodeks karny art. 267: jak zapisywać zgodę na sesję?

- [DOK — lexlege.pl] § 2: karze podlega, „kto bez uprawnienia uzyskuje dostęp do całości lub części systemu
  informatycznego”. § 1 mówi o dostępie do informacji „dla niego nieprzeznaczonej” przez przełamanie albo ominięcie
  zabezpieczenia. § 5: ściganie następuje „na wniosek pokrzywdzonego”.
- **[DEDUKCJA]** Uprawnienie technika bierze się ze zgody klienta. Dlatego zgoda musi zostawić zapis: kto się
  zgodził, kiedy, na jaki zakres i na jak długo, oraz kto i kiedy z niej skorzystał.
- **Do prawnika:** czy zgoda w aplikacji, na stronie konta i przyciskiem na hubie są równoważne; kto w domu może jej
  udzielić; czy zgoda z góry w umowie („pakiet z opieką”) wystarcza.

### 4. Stan zdrowia huba: zgoda czy informacja?

- [DOK] Art. 5 ust. 3 dyrektywy i art. 399 PKE (sekcja 2): zgoda, chyba że dostęp jest konieczny do usługi żądanej
  przez użytkownika.
- [DOK] Data Act art. 4 ust. 13: posiadacz danych korzysta z łatwo dostępnych danych nieosobowych wyłącznie „on the
  basis of a contract with the user”.
- [DOK] Data Act art. 7 ust. 1: obowiązki rozdziału II nie dotyczą danych z produktów wytworzonych lub
  zaprojektowanych przez mikroprzedsiębiorstwo albo małe przedsiębiorstwo, o ile nie ma ono przedsiębiorstwa
  partnerskiego lub powiązanego, które takim nie jest, i nie działa jako podwykonawca. Mikro: mniej niż 10 osób
  i do 2 mln EUR; małe: mniej niż 50 osób i do 10 mln EUR [DOK — zalecenie 2003/361/WE].
- [DOK] Data Act art. 3 ust. 2: przed zawarciem umowy sprzedawca podaje m.in., jakie dane produkt wytwarza, czy
  w sposób ciągły, gdzie i jak długo są przechowywane oraz jak użytkownik może je pobrać lub usunąć. Ten przepis
  leży w rozdziale II, więc obejmuje go wyłączenie z art. 7.
- **[DEDUKCJA]** Stan zdrowia w pakiecie z opieką wygląda na usługę żądaną. Spis urządzeń i statystyka służą nam,
  więc bezpieczniej oprzeć je na zgodzie w ustawieniach (PKE art. 399 ust. 2 wprost to dopuszcza).
- **Do prawnika:** które kategorie mieszczą się w wyjątku; czy korzystamy z wyłączenia dla małych firm i od kiedy
  przestaniemy; czy mimo wyłączenia opisać dane w umowie tak, jak chce art. 3 ust. 2.

### 5. CRA: zdalny dostęp producenta i ustawienia domyślne

- [DOK] Załącznik I, część I, pkt 2: produkt ma być udostępniany „with a secure by default configuration” (lit. b);
  ma umożliwiać usuwanie podatności aktualizacjami, w tym automatycznymi, włączonymi domyślnie, z łatwym
  wyłączeniem i możliwością odroczenia (lit. c); ma chronić przed nieuprawnionym dostępem i zgłaszać możliwy
  nieuprawniony dostęp (lit. d); ma chronić poufność danych, np. szyfrowaniem (lit. e).
- [DOK] Art. 13 ust. 8: okres wsparcia wynosi co najmniej pięć lat, chyba że produkt ma być używany krócej.
- [DOK] Motyw 12: funkcje chmurowe producenta urządzeń smart home, które pozwalają sterować urządzeniem na
  odległość, wchodzą w zakres rozporządzenia jako „remote data processing”.
- [DOK] Załącznik III, klasa I, wymienia m.in. „Smart home general purpose virtual assistants” oraz „Smart home
  products with security functionalities, including smart door locks, security cameras, baby monitoring systems
  and alarm systems”. Produkty z załącznika III podlegają surowszej ocenie zgodności (art. 7).
- **[DEDUKCJA]** Zdalna konsola domyślnie wyłączona i dziennik wejść pasują do lit. b i d. Nasz serwer wiadomości
  wchodzi w zakres razem z hubem. Nie wiem, czy hub sterujący zamkami ma „główną funkcję” produktu z klasy I.
- **Do prawnika albo doradcy CRA:** klasa huba; jak opisać zdalny dostęp w ocenie ryzyka; pięć lat wsparcia
  a model pakietów.

### 6. Instalator: czy dostaje dostęp i kto za niego odpowiada?

- [DOK] Art. 28 ust. 1: administrator korzysta tylko z podmiotów przetwarzających dających wystarczające gwarancje.
  Art. 32 ust. 4: osoba działająca z upoważnienia i mająca dostęp do danych przetwarza je tylko na polecenie.
- [DOK] Wzór z rynku: Homey for Installers. Instalator prosi o dostęp, właściciel zatwierdza, dostęp jest czasowy
  i można go cofnąć.
- **Do prawnika:** czy instalator jest naszym podwykonawcą, czy działa dla klienta; jaka umowa z instalatorem.

### 7. Jak długo i gdzie trzymamy pobrane logi?

- [DOK] Art. 5 ust. 1 lit. e: dane przechowuje się w formie pozwalającej na identyfikację „for no longer than is
  necessary”. Lit. c: dane „adequate, relevant and limited to what is necessary”.
- [DOK] Art. 13 ust. 2 lit. a: osobę informuje się o okresie przechowywania albo o kryteriach jego ustalania.
- **[DEDUKCJA]** Logi pobrane do zgłoszenia kasujemy po zamknięciu zgłoszenia plus krótki zapas. Okres wpisujemy
  do umowy.
- **Do prawnika:** ile wynosi rozsądny zapas; gdzie fizycznie mogą leżeć logi.

### 8. Automatyczne kopie i logi techniczne: umowa czy osobna zgoda?

- [DOK] RODO art. 6 ust. 1 lit. b oraz wyjątek z art. 5 ust. 3 dyrektywy i art. 399 ust. 3 PKE.
- [DOK] Zgodę trzeba umieć wykazać (RODO art. 7 ust. 1); cofnięcie ma być równie łatwe jak udzielenie (ust. 3).
- **[DEDUKCJA]** Kopia w płatnym pakiecie to usługa, za którą klient płaci, więc najmocniejszy przypadek „usługi
  żądanej”. Logi techniczne są słabszym przypadkiem: pomagają nam naprawiać program.
- **Do prawnika:** czy logi techniczne wolno oprzeć na umowie; czy rozdzielić je od kopii osobnym przełącznikiem.

### 9. Domownicy bez umowy: jak ich poinformować?

- [DOK] Art. 14 dotyczy informacji, gdy dane „have not been obtained from the data subject”.
- [DOK] Motyw 18 (zob. pytanie 2).
- **[DEDUKCJA]** Praktyczna droga: obowiązek poinformowania domowników przenieść w umowie na właściciela,
  a w aplikacji pokazać każdemu domownikowi ekran „co hub zbiera i kto to widzi”.
- **Do prawnika:** czy to wystarcza; co z gośćmi i dziećmi.

### 10. Kopia zaszyfrowana kluczem, którego nie mamy

- [DOK] Motyw 26: dane spseudonimizowane, które można przypisać osobie przy użyciu dodatkowych informacji, nadal są
  danymi osobowymi; o możliwości identyfikacji decydują środki, których użycie jest „reasonably likely”.
- [DOK] Art. 32 ust. 1 lit. a wymienia szyfrowanie jako środek bezpieczeństwa. Art. 34 ust. 3 lit. a: osób nie
  trzeba zawiadamiać o naruszeniu, gdy dane były nieczytelne dla nieuprawnionych, „such as encryption”.
- **[DEDUKCJA]** Zaszyfrowana kopia raczej pozostaje danymi osobowymi, ale nasze ryzyko i obowiązki przy wycieku są
  mniejsze. Gdy klient wybierze „przechowajcie mój klucz”, tracimy tę korzyść i trzeba to nazwać w umowie.
- **Do prawnika:** nasza rola przy kopii bez klucza i z kluczem; zapis w umowie dla obu wariantów.

## 4. Co warto zaprojektować niezależnie od odpowiedzi prawnika [DEDUKCJA]

1. **Zgody jako lista przełączników na hubie**, osobno: stan zdrowia, spis urządzeń, statystyka, logi techniczne,
   kopie, zdalna konsola. Widoczne w aplikacji. To forma, którą PKE art. 399 ust. 2 wymienia wprost.
2. **Dwa osobne dzienniki** od początku: techniczny i zdarzeń z domu.
3. **Dziennik wejść** na hubie: kto, kiedy, po co, na czyją zgodę. Widoczny dla klienta.
4. **Karta danych przed zakupem:** co hub zbiera, co wysyła, gdzie i jak długo to leży, jak to pobrać i usunąć.
   Data Act wymaga jej od większych firm; u nas to także argument sprzedażowy systemu z mózgiem w domu.
5. **Zdalna konsola domyślnie wyłączona**, włączana na określony czas.

## 5. Czego nie sprawdziłem #do-sprawdzenia

- Stanowisk polskiego urzędu ochrony danych (UODO) i UKE do art. 399 PKE.
- Przepisów konsumenckich o aktualizacjach towarów z elementami cyfrowymi (ustawa o prawach konsumenta).
- Wymagań dla urządzeń radiowych (dyrektywa RED i normy EN 18031).
- Czy hub jest „produktem ważnym” klasy I w rozumieniu CRA.
- Czy i jak długo firma usera będzie mikro albo małym przedsiębiorstwem w rozumieniu zalecenia 2003/361/WE.
- Przepisów karnych innych niż art. 267 (np. art. 268a, 269b).

---

## Źródła

Przeczytane 12.12.2026:
[RODO art. 4](https://gdpr-info.eu/art-4-gdpr/) · [art. 5](https://gdpr-info.eu/art-5-gdpr/) ·
[art. 6](https://gdpr-info.eu/art-6-gdpr/) · [art. 7](https://gdpr-info.eu/art-7-gdpr/) ·
[art. 13](https://gdpr-info.eu/art-13-gdpr/) · [art. 14](https://gdpr-info.eu/art-14-gdpr/) ·
[art. 25](https://gdpr-info.eu/art-25-gdpr/) · [art. 28](https://gdpr-info.eu/art-28-gdpr/) ·
[art. 32](https://gdpr-info.eu/art-32-gdpr/) · [art. 34](https://gdpr-info.eu/art-34-gdpr/) ·
[motyw 18](https://gdpr-info.eu/recitals/no-18/) · [motyw 26](https://gdpr-info.eu/recitals/no-26/) ·
[Dyrektywa 2002/58/WE, tekst skonsolidowany (EUR-Lex)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02002L0058-20091219) ·
[Prawo komunikacji elektronicznej, Dz.U. 2024 poz. 1221 (api.sejm.gov.pl)](https://api.sejm.gov.pl/eli/acts/DU/2024/1221/text.html) ·
[EROD, wytyczne 2/2023, wersja 2.0](https://www.edpb.europa.eu/system/files/2024-10/edpb_guidelines_202302_technical_scope_art_53_eprivacydirective_v2_en_0.pdf) ·
[Data Act, rozporządzenie 2023/2854 (EUR-Lex)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32023R2854) ·
[CRA, rozporządzenie 2024/2847 (EUR-Lex)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32024R2847) ·
[Zalecenie 2003/361/WE (EUR-Lex)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32003H0361) ·
[Kodeks karny art. 267 (lexlege.pl)](https://lexlege.pl/kk/art-267/) ·
[Homey for Installers](https://homey.app/en-ie/news/introducing-homey-for-installers/)

Przepisy unijne czytałem po angielsku. Teksty RODO pochodzą z serwisu gdpr-info.eu, nie z EUR-Lex. Tekst PKE to
wersja ogłoszona, bez późniejszych zmian. Przed rozmową z prawnikiem warto sprawdzić brzmienie aktualne.

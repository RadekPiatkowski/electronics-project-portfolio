
# Stanowisko testowe układu komutacyjnego wyłącznika trakcyjnego 3 kV DC

**Zleceniodawca:** Firma  
**Rodzaj projektu:** Elektronika przemysłowa, systemy embedded, automatyka  
**Realizacja:** Projekt wykonany w ramach zatrudnienia.

## Opis projektu

Projekt dedykowanego stanowiska testowego przeznaczonego do badania działania tyrystora w układzie komutacyjnym wyłącznika trakcyjnego stosowanego w pojazdach zasilanych napięciem 3 kV DC.

Celem projektu było opracowanie elektronicznego systemu sterowania umożliwiającego automatyzację wybranych procedur testowych aparatury elektrycznej oraz obsługę elementów wykonawczych pracujących w obwodach sterowania 110 V DC.

System został zrealizowany w oparciu o dedykowane płytki PCB, mikrokontroler AVR oraz komunikację światłowodową zapewniającą separację galwaniczną toru komunikacyjnego pomiędzy operatorem a sterownikiem.

<p align="center">
  <img src="Zmontowany_modul_sterujacy.jpg" width="85%">
</p>

---

## Główne rozwiązania techniczne

- Mikrokontroler z rodziny ATmega1284 odpowiedzialny za realizację sekwencji testowych.
- Sterowanie pośrednie aparaturą wysokonapięciową.
- Komunikacja światłowodowa pomiędzy panelem operatora a sterownikiem.
- Separacja galwaniczna toru komunikacyjnego.
- Dedykowane układy sterujące i wykonawcze.
- Obsługa elementów wykonawczych pracujących w obwodach sterowania 110 V DC.
- Tranzystorowe układy wykonawcze wykorzystujące MOSFET IRF9640.
- Optoizolacja obwodów sterujących.
- Modułowa konstrukcja piętrowa PCB.
- Panel operatora wyposażony w przyciski i sygnalizację LED.
- Automatyzacja wybranych sekwencji testowych.

## Zakres wykonanych prac

- Opracowanie koncepcji elektronicznego systemu sterowania.
- Opracowanie schematów elektronicznych.
- Projektowanie dedykowanych płytek PCB.
- Dobór komponentów elektronicznych.
- Projektowanie układów sterujących i wykonawczych.
- Opracowanie oprogramowania mikrokontrolera.
- Przygotowanie dokumentacji i plików produkcyjnych PCB.
- Montaż elementów elektronicznych.
- Uruchamianie i testowanie prototypowych układów elektronicznych.
- Integracja modułów elektronicznych.

---

## 1. Moduł sterujący

Głównym elementem systemu jest dedykowany sterownik oparty na mikrokontrolerze z rodziny ATmega1284.

Sterownik odpowiada za realizację zaprogramowanych sekwencji testowych, przetwarzanie sygnałów sterujących oraz współpracę z modułem wykonawczym i panelem operatora.

Konstrukcja została podzielona na osobne moduły elektroniczne, umożliwiając rozdzielenie części logicznej od części wykonawczej.

<p align="center">
  <img src="Sterownik_widok_z_gory.jpg" width="49%">
  <img src="Mikrokontroler_ATmega1284.jpg" width="49%">
</p>

<p align="center">
  <i>Zmontowany sterownik oraz zbliżenie mikrokontrolera AVR.</i>
</p>

---

## 2. Projekt płytki PCB sterownika

Na potrzeby projektu opracowano dedykowaną płytkę drukowaną zawierającą mikrokontroler, obwody wejściowe i wyjściowe, układy pomocnicze oraz złącza umożliwiające współpracę z pozostałymi modułami systemu.

Proces projektowania obejmował opracowanie schematu elektronicznego, rozmieszczenie komponentów, prowadzenie ścieżek oraz przygotowanie plików produkcyjnych.

<p align="center">
  <img src="Wizualizacja_PCB_sterownika.png" width="49%">
  <img src="PCB_sterownika.jpg" width="49%">
</p>

<p align="center">
  <i>Wizualizacja projektu PCB oraz fizycznie wyprodukowana płytka drukowana.</i>
</p>

---

## 3. Moduł wykonawczy 110 V DC

Dedykowany moduł wykonawczy przeznaczony jest do sterowania elementami aparatury elektrycznej pracującymi w obwodach sterowania 110 V DC.

W konstrukcji wykorzystano tranzystory MOSFET IRF9640 oraz układy optoizolacji umożliwiające współpracę części sterującej z obwodami wykonawczymi.

Oddzielenie modułu wykonawczego od głównego sterownika pozwoliło na zastosowanie modułowej konstrukcji urządzenia.

<p align="center">
  <img src="Wizualizacja_PCB_110V.png" width="49%">
  <img src="PCB_ukladu_wykonawczego.jpg" width="49%">
</p>

<p align="center">
  <i>Projekt PCB modułu wykonawczego oraz wyprodukowana płytka drukowana.</i>
</p>

---

## 4. Układy tranzystorowe i elementy wykonawcze

W module wykonawczym zastosowano tranzystorowe układy sterujące, współpracujące z obwodami logicznymi mikrokontrolera.

Jednym z zastosowanych elementów jest tranzystor MOSFET IRF9640 z kanałem typu P.

Projekt obejmował dobór komponentów, opracowanie obwodów sterujących tranzystorami oraz ich integrację z pozostałymi elementami systemu.

<p align="center">
  <img src="Tranzystor_IRF9640.jpg" width="49%">
  <img src="Uklady_tranzystorowe.jpg" width="49%">
</p>

<p align="center">
  <i>Zbliżenia elementów elektronicznych zastosowanych w projekcie.</i>
</p>

---

## 5. Panel operatora i komunikacja światłowodowa

Na potrzeby obsługi stanowiska opracowano dedykowaną płytkę PCB panelu operatora.

Panel wyposażono w pięć przycisków sterujących oraz pięć diod LED odpowiedzialnych za sygnalizację stanu pracy.

Komunikacja pomiędzy panelem operatora a głównym sterownikiem realizowana jest za pośrednictwem światłowodu. Rozwiązanie to umożliwia przesyłanie sygnałów sterujących bez bezpośredniego połączenia elektrycznego toru komunikacyjnego.

<p align="center">
  <img src="Wizualizacja_PCB_panelu.png" width="49%">
  <img src="PCB_panelu_operatora.jpg" width="49%">
</p>

<p align="center">
  <i>Wizualizacja PCB panelu operatora oraz fizycznie wyprodukowana płytka.</i>
</p>

---

## 6. Oprogramowanie mikrokontrolera

Na potrzeby stanowiska opracowano dedykowane oprogramowanie mikrokontrolera odpowiedzialne za realizację funkcji sterujących.

Do głównych zadań oprogramowania należą:

- Realizacja zaprogramowanych sekwencji testowych.
- Obsługa sygnałów sterujących.
- Sterowanie modułem wykonawczym.
- Współpraca z panelem operatora.
- Obsługa sygnalizacji stanu pracy.
- Automatyzacja wybranych etapów procesu testowania.

---

## 7. Konstrukcja mechaniczna i integracja elektroniki

Zastosowano modułową konstrukcję piętrową, w której płytki sterujące i wykonawcze zostały zamontowane jedna nad drugą.

Takie rozwiązanie umożliwiło ograniczenie wymiarów zespołu elektronicznego oraz uporządkowanie rozmieszczenia poszczególnych modułów.

Po wykonaniu płytek drukowanych przeprowadzono montaż komponentów, uruchomienie układów elektronicznych oraz ich integrację w ramach stanowiska testowego.

---

## Parametry i rozwiązania konstrukcyjne

| Parametr | Opis |
|---|---|
| Zastosowanie | Testowanie układu komutacyjnego wyłącznika trakcyjnego |
| Napięcie znamionowe aparatury trakcyjnej | 3 kV DC |
| Napięcie obwodów wykonawczych | 110 V DC |
| Mikrokontroler | ATmega1284 |
| Architektura mikrokontrolera | AVR |
| Komunikacja | Światłowodowa |
| Elementy wykonawcze | Tranzystory MOSFET |
| Zastosowany tranzystor | IRF9640 |
| Panel operatora | 5 przycisków i 5 diod LED |
| Konstrukcja PCB | Modułowa, piętrowa |

---

## Wykorzystane technologie i kompetencje

- Projektowanie elektroniki przemysłowej.
- Projektowanie schematów elektronicznych.
- Projektowanie płytek PCB.
- Systemy embedded.
- Mikrokontrolery AVR.
- Programowanie mikrokontrolerów.
- Komunikacja światłowodowa.
- Separacja galwaniczna.
- Tranzystorowe układy wykonawcze.
- Automatyka przemysłowa.
- Aparatura elektryczna stosowana w trakcji kolejowej.
- Montaż i uruchamianie prototypów elektronicznych.
- Diagnostyka układów elektronicznych.

---

## Informacje o projekcie

Projekt wykonany w ramach zatrudnienia.

Repozytorium przedstawia wybrane rozwiązania konstrukcyjne, wizualizacje zaprojektowanych płytek PCB oraz dokumentację fotograficzną wykonanych modułów elektronicznych.

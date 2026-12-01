
# Stanowisko testowe układu komutacyjnego wyłącznika trakcyjnego 3 kV DC

**Zleceniodawca:** Firma – projekt wykonany w ramach zatrudnienia.

Projekt stanowiska testowego przeznaczonego do badania działania tyrystora w układzie komutacyjnym wyłącznika stosowanego w pojazdach trakcyjnych zasilanych napięciem 3 kV DC.

Stanowisko zostało opracowane w celu automatyzacji procesu testowania aparatury elektrycznej.

![Zmontowany moduł sterujący](images/assembled-control-module.webp)

## Główne rozwiązania techniczne

- Mikrokontroler ATmega1284P realizujący sekwencje testowe.
- Sterowanie pośrednie aparaturą wysokonapięciową.
- Komunikacja światłowodowa zapewniająca separację galwaniczną toru komunikacyjnego pomiędzy operatorem a sterownikiem.
- Dedykowane układy sterujące i wykonawcze.
- Obsługa elementów wykonawczych pracujących w obwodach sterowania 110 V DC.
- Tranzystorowe układy wykonawcze wykorzystujące MOSFET IRF9640.
- Modułowa konstrukcja piętrowa PCB.
- Panel operatora z przyciskami i sygnalizacją LED.
- Automatyzacja wybranych sekwencji testowych.

## Zakres wykonanych prac

- Opracowanie schematów elektronicznych.
- Projektowanie dedykowanych płytek PCB.
- Dobór komponentów elektronicznych.
- Projektowanie układów sterowania.
- Opracowanie oprogramowania mikrokontrolera.
- Przygotowanie plików produkcyjnych PCB.
- Montaż, uruchamianie i testowanie prototypowych układów elektronicznych.

---

## 1. Moduł sterujący

Sterownik oparty na mikrokontrolerze ATmega1284P, odpowiedzialny za realizację sekwencji sterowania oraz współpracę z układami wykonawczymi stanowiska.

<p align="center">
  <img src="images/atmega1284-controller.webp" width="49%">
  <img src="images/stacked-pcb-assembly.webp" width="49%">
</p>

## 2. Układ wykonawczy 110 V DC

Dedykowany moduł tranzystorowy przeznaczony do sterowania elementami aparatury elektrycznej pracującymi w obwodach sterowania 110 V DC.

W konstrukcji zastosowano optoizolację oraz tranzystory MOSFET IRF9640.

<p align="center">
  <img src="images/power-stage-pcb.webp" width="49%">
  <img src="images/mosfet-power-stage.webp" width="49%">
</p>

## 3. Projekt PCB sterownika

Projekt dedykowanej płytki drukowanej zawierającej mikrokontroler, obwody wejściowe i wyjściowe oraz interfejs programowania.

<p align="center">
  <img src="images/controller-pcb.webp" width="49%">
  <img src="PCB%20z%20ATmegą.png" width="49%">
</p>

## 4. Projekt PCB układu wykonawczego

Wizualizacja zaprojektowanej płytki układów wykonawczych 110 V DC.

![Wizualizacja PCB układu wykonawczego](<PCB wykonawcze 110V.png>)

## 5. Panel sterowania operatora

Panel umożliwiający obsługę stanowiska oraz uruchamianie sekwencji testowych. Został wyposażony w pięć przycisków sterujących oraz pięć diod LED sygnalizujących stan pracy.

Komunikacja ze sterownikiem odbywa się za pośrednictwem światłowodu.

<p align="center">
  <img src="Pilot%20do%20stanowiska%20laboratyrtjnego%20.jpg" width="49%">
  <img src="Wizualizacja%20PCB%20pilota%20sterującego.png" width="49%">
</p>

---

## Wykorzystane technologie

- Mikrokontrolery AVR
- Systemy embedded
- Projektowanie schematów elektronicznych
- Projektowanie PCB
- Komunikacja światłowodowa
- Separacja galwaniczna
- Tranzystorowe układy wykonawcze
- Elektronika przemysłowa
- Automatyka przemysłowa

---

## Informacje o projekcie

Projekt wykonany w ramach zatrudnienia.
Repozytorium przedstawia wybrane elementy konstrukcji oraz dokumentację fotograficzną zrealizowanego projektu.

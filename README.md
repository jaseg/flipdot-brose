# flipdot-brose

PCB für die Ansteuerung von Brose-Flipdotmodulen.

## Warum dieser Fork?

Dieses Repository ist ein Fork des ursprünglichen Flipdot-Layouts. Wir wollten eine SMD Version. 

## Fertigung und Bestellung

Die Platine ist darauf ausgelegt, bei [JLCPCB](https://jlcpcb.com) fertigen und bestücken zu lassen, mit Bauteilen aus dem [LCSC](https://www.lcsc.com)-Sortiment. Dazu trägt jedes Bauteil im Schaltplan seine LCSC-Bestellnummer (Feld „LCSC“). Die Teileliste weiter unten führt genau diese Nummern.

Für eine Bestellung werden bei JLCPCB hochgeladen:

- die Gerber-Dateien
- die Stückliste `pcb/fab/flipdot-brose-bom.csv`,
- die Platzierungsdatei `pcb/fab/flipdot-brose-all-pos.csv`. Ihre Koordinaten beziehen sich auf den Bohr-/Platzierungs-Ursprung der Platine; die Befestigungslöcher H1 und H2 sind nicht enthalten.

Stückliste und Platzierungsdatei wurden mit KiCad aus dem aktuellen Schaltplan und Layout erzeugt.

Ausnahme: Die Stiftleiste J4 hat keine LCSC-Nummer und muss separat besorgt werden.

## Teileliste

Alle Bauteile mit LCSC-Bestellnummer, in der gleichen Reihenfolge wie `pcb/fab/flipdot-brose-bom.csv`. THT bedeutet durchkontaktiertes Bauteil, alles andere ist SMD.

| Anzahl | Bauteil | Referenzen | LCSC |
| --: | -- | -- | -- |
| 18 | Kondensator 1u, 0603 | C4–C13, C15–C22 | [C15849](https://www.lcsc.com/product-detail/C15849.html) |
| 1 | Kondensator 100u/6V3, 1206 | C14 | [C15008](https://www.lcsc.com/product-detail/C15008.html) |
| 1 | Kondensator 1n, 0603 | C23 | [C1588](https://www.lcsc.com/product-detail/C1588.html) |
| 2 | Kondensator 100n, 0402 | C24, C25 | [C1525](https://www.lcsc.com/product-detail/C1525.html) |
| 2 | Elektrolytkondensator 470u/50V, radial Ø 10 mm, RM 5 mm (THT) | C101, C102 | [C3312](https://www.lcsc.com/product-detail/C3312.html) |
| 2 | Polymer-Elko 470u/16V, radial Ø 6,3 mm, RM 2,5 mm (THT) | C103, C104 | [C51934162](https://www.lcsc.com/product-detail/C51934162.html) |
| 1 | TVS-Diode 1.5KE33A (24 V), DO-27 (THT) | D1 | [C43317314](https://www.lcsc.com/product-detail/C43317314.html) |
| 2 | Schottky-Diode SS34, SMA | D2, D3 | [C8678](https://www.lcsc.com/product-detail/C8678.html) |
| 1 | TVS-Dioden-Array PSM712-LF-T7 für RS-485, SOT-23 | D4 | [C32677](https://www.lcsc.com/product-detail/C32677.html) |
| 2 | Sicherungshalter für 5×20 mm, Littelfuse 520 (THT) | F4, F5 | [C142924](https://www.lcsc.com/product-detail/C142924.html) |
| 1 | IDC-Pfostenverbinder 2×30, RM 2,54 mm, mit Verriegelung (THT) | J1 | [C2881773](https://www.lcsc.com/product-detail/C2881773.html) |
| 1 | JST-XH-Buchse 3-polig, 90° (THT) | J2 | [C163036](https://www.lcsc.com/product-detail/C163036.html) |
| 1 | USB-C-Buchse TYPE-C-31-M-12 | J3 | [C165948](https://www.lcsc.com/product-detail/C165948.html) |
| 1 | Stiftleiste 2×5, RM 2,54 mm (THT) | J4 | keine LCSC-Nummer |
| 1 | Phoenix-Contact-Buchse MC 1,5, 5-polig, RM 3,81 mm (THT) | J5 | [C3579871](https://www.lcsc.com/product-detail/C3579871.html) |
| 1 | N-Kanal-MOSFET AO3400A, SOT-23 | Q1 | [C20917](https://www.lcsc.com/product-detail/C20917.html) |
| 14 | Widerstand 10K, 0603 | R1–R10, R17, R18, R20, R22 | [C25804](https://www.lcsc.com/product-detail/C25804.html) |
| 1 | Widerstand 330, 0603 | R11 | [C23138](https://www.lcsc.com/product-detail/C23138.html) |
| 1 | Widerstand 1k, 0603 | R14 | [C21190](https://www.lcsc.com/product-detail/C21190.html) |
| 3 | Widerstand 0 Ω (Brücke), 0603 | R15, R16, R19 | [C21189](https://www.lcsc.com/product-detail/C21189.html) |
| 1 | Widerstand 3R9, 1 W, 2512 | R21 | [C39356](https://www.lcsc.com/product-detail/C39356.html) |
| 1 | Widerstand 100k, 0603 | R23 | [C25803](https://www.lcsc.com/product-detail/C25803.html) |
| 2 | Widerstand 5.1k, 0402 | R24, R25 | [C25905](https://www.lcsc.com/product-detail/C25905.html) |
| 2 | Taster TS-1187A-B-A-B (BOOT, RESET) | SW1, SW2 | [C318884](https://www.lcsc.com/product-detail/C318884.html) |
| 1 | RS-485-Transceiver SP3485, SOIC-8 | U1 | [C8963](https://www.lcsc.com/product-detail/C8963.html) |
| 1 | Linearregler AMS1117-3.3, SOT-223 | U2 | [C6186](https://www.lcsc.com/product-detail/C6186.html) |
| 1 | ESP32-Modul ESP32-WROOM-32E-N4 | U3 | [C701341](https://www.lcsc.com/product-detail/C701341.html) |
| 1 | Linearregler LM317, TO-252 | U4 | [C3015165](https://www.lcsc.com/product-detail/C3015165.html) |
| 4 | Darlington-Treiber-Array TBD62083A, SOIC-18W | U5, U7, U10, U11 | [C556257](https://www.lcsc.com/product-detail/C556257.html) |
| 6 | Schieberegister 74HC595, SOIC-16 | U6, U8, U9, U12, U14, U16 | [C5947](https://www.lcsc.com/product-detail/C5947.html) |
| 2 | High-Side-Treiber TBD62783A, SOIC-18W | U13, U15 | [C556260](https://www.lcsc.com/product-detail/C556260.html) |
| 1 | USB-Serial-Converter CH340N (WCH), SOIC-8 | U17 | [C2977777](https://www.lcsc.com/product-detail/C2977777.html) |
| 1 | USB-ESD-Schutz USBLC6-2SC6 (ST), SOT-23-6 | U18 | [C7519](https://www.lcsc.com/product-detail/C7519.html) |

Die Sicherungen für die Halter F4 und F5 sind nicht in der BOM. Diese brauchen 2.5A für 5V und 0.5A für die 24V.

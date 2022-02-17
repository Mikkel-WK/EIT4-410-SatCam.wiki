# Indledning

Denne wiki er et forsøg på at dokumentere processen bag udviklingen af et kameramodul til AAU CUBESAT. Dette indebærer blandt andet løbende "aha-oplevelser", implementeringsdetaljer og test og simulering af modulet.

# Milestones for projektet

## Problem og indledning
1. [ ] Lav case for problem
2. [ ] Komprimering Generelt
3. [ ] Komprimering Specifikt :) ???
4. [ ] MIPI
5. [ ] CANBUS
6. [ ] CSP

## Funktionelle krav

## Bestil hardware
1. [x] Bestilling af FPGA (ZynqBerry)
2. [x] Bestilling af Kamera modul (Arducam 21MP IMX230).

## Modtage hardware
1. [ ] FPGA
2. [ ] Kamera

## FPGA opstart
1. [X] Download Vivado IDE og installer
2. [X] Få IDE til at køre og compile et hello world .
3. [X] Programmer FPGA og demonstrer Hello world.
4. [X] Få simulering af VHDL til at virke.
5. [ ] Interface on board ram på dev board.

## µC Opstart
1. [ ] Find IDE til mikrocontroller og muligvis tilhørende toolchain/biblioteker.
2. [ ] Compile et hello world program.

3. [ ] Flash mikrocontroller.

4. [ ] Hvilken slags Housekeeping kan forventes.
5. [ ] CSP implementering i simpel Eksempel


## Interface kamera
1. [ ] Undersøg mulige IP'er eller interfaces.
2. [ ] Få RAW billede data overført til FPGA
3. [ ] Find ud af hvor vi starter med at lave komprimering
4. [ ] Tag et billede og overfør det til et eller andet der kan vise det
5. [ ] Film ????



## Power Budget
1. [ ] Planlægning af nødvendigt strømforbrug for operation.
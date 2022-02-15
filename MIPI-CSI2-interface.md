# Fysisk lag

MIPI CSI2 interface indeholder I2C bus til kontrol af sensor og MIPI interface til billed/video dataoverførsel. 
MIPI interfacet består af differentielle par, som har følgende krav til impedansen:
- 50 Ohm single-ended.
- 100 Ohm differentielt.

Kilde: [Analog AN-1337](https://www.analog.com/media/en/technical-documentation/application-notes/an-1337.pdf)
 
//Stephan

# Protokol og implementation
[PG232 - MIPI CSI-2 Rx product guide fra Xilinx](https://www.xilinx.com/support/documentation/ip_documentation/mipi_csi2_rx_subsystem/v5_1/pg232-mipi-csi2-rx.pdf)

# Arducam Pivarity 21MP
Pin compatibel med Raspberry PI CSI connector (15 pin ZIF/FPC/FFC connector).
Pinout kan findes her: [Raspberry Pi Camera pinout](https://www.arducam.com/raspberry-pi-camera-pinout/)

Specifikationer for modulet kan findes her: [Pivarity IMX230 21MP](https://www.arducam.com/docs/cameras-for-raspberry-pi/pivariety/21mp-imx230-pivariety-motorized-focus-camera-module/#3-hardware)

//Stephan

# VHDL implementation
Her er nogle mulige VHDL implementation af MIPI CSI2.

[CSI2Rx](https://github.com/gatecat/CSI2Rx)

//Stephan

# Åbne spørgsmål
Nogle åbne punkter som kan påvirkes af køb/valg af hardware:
## Breadboard implementation
Fusker vi noget breadboard implementation sammen kan vi risikere at det digitale MIPI interface degradere signalet så meget at vi kan få fx. timingsproblemer pga. fx. reflektioner (dog mente JDN ikke det var et problem). 
(Imo) bør vi presse på for at få enten ZynqBerry'en bestilt hjem og købe en konnektor vi selv lodder på eller også vælge et development board med et interface som er pinkompatibel med kamera.
Ellers skal vi vælge et helt andet kamera med et andet interface. Nick har givet nogle forslag til nogle FPGA løsninger der kunne understøtte det valg:
[Arty](https://digilent.com/shop/arty-a7-artix-7-fpga-development-board/)
- Bruger PMOD interface til kamera, dvs. vi skal have et andet kamera.
[Zynq video board](https://github.com/antmicro/zynq-video-board)
- Et carrier board beregnet til video til Mars FPGA moduler (Mars FPGA er et SO-DIMM board som kræver et carrier board).
[Zybo](https://digilent.com/shop/zybo-z7-zynq-7000-arm-fpga-soc-development-board/)
- Et FPGA development board med MIPI-CSI interface/konnektor (pin kompatibilitet er ikke undersøgt)

//Stephan

## Zynqberry
Zynqberryen er nice fordi den har pinkompatibel interface, som formenligt også sikre impedansen, hvorfor vi undgår ovenstående. Problemet er så at vi skal source resten af de nødvendige komponenter og lodde på (doable) så vi f.eks. også kan få ethernet interface op at køre.

//Stephan
# ZynqBerry
ZynqBerry findes som enten "Raspberry Pi 2" form faktor og "Raspberry Pi Zero" formfaktor. 
Zero formfaktoren er out of stock.
Pi2 formfaktoren findes, men kun med delvist monterede komponenter. 
Den mangler følgende komponenter:
_The TE0726-03-41C74-R is a cost reducted version of the TE0726 but without USB, without Ethernet, without Display and without Camera input, and 128 MByte DDR3L SDRAM, 16 MByte Flash memory for configuration und operation._
Kilde: [Trenz Electronics](https://shop.trenz-electronic.de/en/TE0726-03-41C74-R-ZynqBerry-SoC-Module-with-Xilinx-Zynq-7010-Raspberry-Pi-2-compatible)

For det bottom up løsning som blev tegnet på tavlen hvor vi har:
- FPGA.
- Indbygget µC.
- MIPI-CSI interface til kamera.
- Ethernet til data ud.

Mangler følgende komponenter:
- 15 pin ZIF/FPC/FFC connector [Adafruit](https://www.adafruit.com/product/4728#technical-details)
- Ethernet-USB phy [Mouser](https://www.mouser.dk/ProductDetail/Microchip-Technology/LAN9514-JZX?qs=pA5MXup5wxG3FeSVAAlYgA%3D%3D)
- Ethernet stik - Mangler at finde en der er pinkompatibel

Schematic mm. findes her: [ZynqBerry resource download](https://shop.trenz-electronic.de/en/Download/?path=Trenz_Electronic/Modules_and_Module_Carriers/special/TE0726/REV03/Documents)
# Fysisk lag

MIPI CSI2 interface indeholder I2C bus til kontrol af sensor og MIPI interface til billed/video dataoverførsel. 
MIPI interfacet består af differentielle par, som har følgende krav til impedansen:
- 50 Ohm single-ended.
- 100 Ohm differentielt.

Kilde: [Analog AN-1337](https://www.analog.com/media/en/technical-documentation/application-notes/an-1337.pdf)

# Arducam Pivarity 21MP
Pin compatibel med Raspberry PI CSI connector (15 pin ZIF/FPC/FFC connector).
Pinout kan findes her: [Raspberry Pi Camera pinout](https://www.arducam.com/raspberry-pi-camera-pinout/)

Specifikationer for modulet kan findes her: [Pivarity IMX230 21MP](https://www.arducam.com/docs/cameras-for-raspberry-pi/pivariety/21mp-imx230-pivariety-motorized-focus-camera-module/#3-hardware)

//Stephan
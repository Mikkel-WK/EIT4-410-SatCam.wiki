CAN Space Protokol (CSP) er en protokol designet til brug med Cubesats - både internet mellem submoduler og mellem satellit og jordstation. 
Understøtter flere fysiske lag end blot CAN, men første MAC driver blev udviklet til CAN, deraf navnet.

[Kilde](https://github.com/aausat/libcsp/blob/master/doc/history.md) 

/Stephan

# Overordnet information om CSP
Står forklaret på libcsp's github: [The Protokol Stack](https://github.com/aausat/libcsp/blob/master/doc/protocolstack.md)

Har funktionalitet på alle lag af TCP/IP modellen:

## Lag 1 - driver
Ikke indeholdt i selve libcsp implementationen - dette skal man selv skrive (dog findes der fx CAN, i2C og UART til nogle drivers).

## Lag 2 - MAC ifc
Relativt simpelt lag. Indeholder funktionaliteterne til at RX/TX op til driveren og routing tabel med info om mulige destinationer.

## Lag 3 - 
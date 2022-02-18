CAN Space Protokol (CSP) er en protokol designet til brug med Cubesats - både internet mellem submoduler og mellem satellit og jordstation. 
Understøtter flere fysiske lag end blot CAN, men første MAC driver blev udviklet til CAN, deraf navnet.

Der findes en del info på aausat's github, men der er også på den externe "officielle" libcsp side. Som nu kører version 2.

[AAUSat CSP history](https://github.com/aausat/libcsp/blob/master/doc/history.md)
 
[Libcsp](https://github.com/libcsp/libcsp)

/Stephan

# Overordnet information om CSP
Står forklaret på libcsp's github: [The Protokol Stack](https://github.com/aausat/libcsp/blob/master/doc/protocolstack.md)

Har funktionalitet på alle lag af TCP/IP modellen:

## Lag 1 - driver
Ikke indeholdt i selve libcsp implementationen - dette skal man selv skrive (dog findes der fx CAN, i2C og UART til nogle drivers).

## Lag 2 - MAC ifc
Relativt simpelt lag. Indeholder funktionaliteterne til at RX/TX op til driveren og routing tabel.

## Lag 3 - Network Router
Den vigtigste del af CSP. Kigger på CSP header og port nummer - og sender pakkerne videre til den relevante destination. Routeren forventer at der er en seperat "webserver lignende" processortråd/besked-kø som pakkerne kan offloades til. 
Indeholder ingen routing protokol - alle adresser/porte er besluttet og styret ved compiletime.

## Lag 4 - Transport lag
CSP understøtter to slags transportlag. UDP og RDP. De er ikke helt identiske med dem man kender fra TCP/IP modellen men tæt på.



[The Protokol Stack](https://github.com/aausat/libcsp/blob/master/doc/protocolstack.md)

/Stephan
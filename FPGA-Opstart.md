## Modificering af constraints i Vivado
Et design skal først syntetiseres, hvorefter man har mulighed for at "Open Implemented Design" - enten ved den popup der dukker op, eller ude i "Flow Navigatoren". Her kan constraints modificeres, herunder pin-mappings. Her er det vigtigt at huske at definere den korrekte I/O STD for de forskellige pins (tjek databladet eller schematics for det specifikke board). For en Digilent CMOD A7 er den korrekte indstilling LVCMOS33.  Herefter skal designet implementeres igen ved at trykke på "Run Implementation" ude i Flow Navigatoren.

For en oversigt over hvad Vivado arbejder på, kan det være en fordel at åbne `Window > Design Runs`-vinduet.

## Programmering af board
Hardware Manageren findes ude i bunden af Flow Navigatoren. Her skal man først vælge sit target ved at trykke på "Open Target". I første omgang kan man forsøge at "Auto Connect" og lade Vivado detektere boardet. Hvis dette ikke fungerer, kan man i stedet trykke på "Open New Target", hvor man bliver ført gennem en wizard.
Herefter kan boardet programmeres ved at trykke på "Program Device"-knappen under Open Target i Flow Navigatoren.

## Simulering af VHDL (GHDL og GTKWave)
[GHDL](https://github.com/ghdl/ghdl) kan benyttes til analyse/kompilering/simulering af VHDL-kode. GHDL kan outputte waveforms, som blandt andet kan visualiseres i GTKWave.

Et simpelt heartbeat-eksempel, `heartbeat.vhdl`. *Dette setup uden en testbench er ikke optimalt, da testen kører for evigt, medmindre den manuelt stoppes med CTRL+C*.
```vhdl
library ieee;
use ieee.std_logic_1164.all;

entity heartbeat is
  port ( clk: out std_logic);
end heartbeat;

architecture behaviour of heartbeat
is
  constant clk_period : time := 10 ns;
begin
  -- Clock process definition
  clk_process: process
  begin
    clk <= '0';
    wait for clk_period/2;
    clk <= '1';
    wait for clk_period/2;
  end process;
end behaviour;
```

### GHDL-analyse
Koden analyseres først. Som argument gives alle de VHDL-filer der indgår i projektet. Dette indebærer analyse af korrekt syntaks og genering af en tilsvarende objekt-fil, *.o, for hver VHDL-fil.
```bash
> ghdl -a heartbeat.vhdl
```

### GHDL-elaboration
På Linux linker dette trin resultatet fra forrige trin, og laver en executable. (Dette er ikke testet, men efter sigende kan dette trin springes over på Windows.)
```bash
# ghdl -e <top-unit>
> ghdl -e heartbeat
```

**Kørsel af GHDL**:
Her køres den genererede executable. Hvis der er [report](https://insights.sigasi.com/tech/vhdl-assert-and-report/)-instruktioner i VHDL-testbenchen vil disse outputtes nu. Det er her også muligt at outputte waveform-filer som kan vises i eksempelvis GTKWave.
```bash
# ghdl -r <top-unit> --wave=out.ghw
> ghdl -r heartbeat --wave=out.ghw
```

## Simulering af VHDL (Vivado, første simple forsøg)
Her testes samme heartbeat-eksempel som i GHDL/GTKWave-forsøget. Target-boardet er en Digilent CMOD A7 (Xilinx Artix XC7A35TCPG236-1).

### Start simulering
Ude i "Flow Navigatoren" til venstre, under menuen "Simulation", trykkes der på "Run Simulation".


## Simulering af VHDL (Vivado, andet lidt mere indviklede forsøg)
Her testes en kreds, der tæller fra 0 til 60 og ned til 0 igen og viser den nuværende værdi i bieær på en række LED'er. Target-boardet er en Digilent CMOD A7 (Xilinx Artix XC7A35TCPG236-1).

```vhdl
```

Testbenchen omkring denne kreds er
```vhdl
```

Lav et RTL-projekt (register-transfer level). Lav Block Diagram ude i Flow Navigatoren. Add sources -> lav VHDL-filer, både til top-level entity og en testbench. Højreklik på diagram-området og klik "Add module", og tilføj begge de oprettede moduler. Forbind modulerne. Højreklik på diagrammet i menuen ude til venstre og tryk "Create HDL Wrapper" og "Let Vivado manage wrapper and auto-update". Højreklik på "Simulation" i Flow Navigatoren og gå ind på "Simulation Settings". Her indstilles "Simulation top module name" til den netop oprettede HDL-wrapper. Nu trykkes der på "Run Simulation" i Flow Navigatoren.
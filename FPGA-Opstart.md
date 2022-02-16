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

### Start simulering:
Ude i "Flow Navigatoren" til venstre, under menuen "Simulation", trykkes der på "Run Simulation".


## Simulering af VHDL (Vivado, andet lidt mere indviklede forsøg)
Her testes. Target-boardet er en Digilent CMOD A7 (Xilinx Artix XC7A35TCPG236-1).
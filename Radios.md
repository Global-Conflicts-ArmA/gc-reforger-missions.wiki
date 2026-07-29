### We have made radios more realistic at GC for Arma Reforger.   

Radios no longer have two channels*, where one is automatically assigned to the squad net.   
There are now specific 'short range' radios where the frequency is auto-tuned to the squad frequency.   
This is now a tick box within `SCR_RadioComponent` in the radio prefab.   

_*The AN/PRC-163 is the only radio capable of dual channel operation in the modpack._

Some older radios have a short range, but are not squad net radios, and will be marked as a 'long range' (LR) radio for game purposes.   
Currently the ony 'short range' (SR) radio is the AN/PRC-343 (called H4855 in British units).   

All radios available for use in missions are now in one place, in the `GC-Units > Prefabs > Items > Equipment > Radios` folder.   
Radios have been put into folders by faction encryption so they should be easier to find.

**Using the radios with the correct faction key is no longer technically required, you can use any radio and it will automatically set the key as long as it is spawned in the inventory of a character.**
***

The following are the available radios in the pack:

### American radios
| Radio | Range | LR or SR | Used by
| ---         |     ---      |          --- |        --- |
| AN/PRC-68   | 500m     | LR    | US, TKA |
| AN/PRC-77     | 3500m       | LR      | US, TKA |
| AN/PRC-152A     | 5000m       | LR      | US |
| AN/PRC-119     | 10000m       | LR      | US |
| AN/PRC-163*     | 5000m       | LR      | US |
| AN/PRC-343 PRR    | 500m       | SR      | US |
| UK/PRC-349   | 650m     | LR    | UK |
| UK/PRC-350     | 1300m       | LR      | UK |
| UK/PRC-351     | 3500m       | LR      | UK |
| UK/PRC-320     | 10000m       | LR      | UK |
| UK/PRC-319     | 20000m       | LR      | UK |
| AN/PRC-152     | 5000m       | LR      | UK |
| AN/PRC-163*     | 5000m       | LR      | UK |
| 'Kombat Radio'     | 10000m       | LR      | UK, CDF |
| H4855 PRR     | 500m       | SR      | UK |
| R-147   | 750m     | LR  (PLT)   | USSR |
| R-147P   | 0m     | LR (PLT)  | USSR |
| R-148   | 1500m     | LR  (COY)  | USSR, FIA, CDF, SEP, TKA, IRA |
| R-107M     | 4500m       | LR      | USSR, FIA, SEP, ARG |
| R-187P1     | 4000m       | LR      | USSR, SEP, INS |
| R-168     | 10000m       | LR      | USSR |
| RF-10     | 800m       | LR      | FIA |
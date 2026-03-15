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
| Radio | Range | LR or SR |
| ---         |     ---      |          --- |
| AN/PRC-68   | 500m     | LR    |
| AN/PRC-77     | 3500m       | LR      |
| AN/PRC-152A     | 5000m       | LR      |
| AN/PRC-119     | 10000m       | LR      |
| AN/PRC-163*     | 5000m       | LR      |
| AN/PRC-343 PRR    | 500m       | SR      |

### British Radios
| Radio | Range | LR or SR |
| ---         |     ---      |          --- |
| UK/PRC-349   | 650m     | LR    |
| UK/PRC-350     | 1300m       | LR      |
| UK/PRC-351     | 3500m       | LR      |
| UK/PRC-320     | 10000m       | LR      |
| UK/PRC-319     | 20000m       | LR      |
| AN/PRC-152     | 5000m       | LR      |
| AN/PRC-163*     | 5000m       | LR      |
| 'Kombat Radio'     | 10000m       | LR      |
| H4855 PRR     | 500m       | SR      |

### Russian Radios
| Radio | Range | LR or SR |
| ---         |     ---      |          --- |
| R-148   | 500m     | LR    |
| R-107M     | 4500m       | LR      |
| R-187P1     | 4000m       | LR      |
| R-168     | 10000m       | LR      |

### FIA Radios
| Radio | Range | LR or SR |
| ---         |     ---      |          --- |
| R-148   | 500m     | LR    |
| R-107M     | 4500m       | LR      |
| RF-10     | 800m       | LR      |

### CDF Radios
| Radio | Range | LR or SR |
| ---         |     ---      |          --- |
| R-148   | 500m     | LR    |
| 'Kombat Radio'     | 10000m       | LR      |

### Separatist Radios
| Radio | Range | LR or SR |
| ---         |     ---      |          --- |
| R-148   | 500m     | LR    |
| R-107M     | 4500m       | LR      |
| R-187P1     | 4000m       | LR      |

### Takistan Radios
| Radio | Range | LR or SR |
| ---         |     ---      |          --- |
| R-148   | 500m     | LR    |
| AN/PRC-68   | 500m     | LR    |
| AN/PRC-77     | 3500m       | LR      |

### Others Radios
IRA, Argentina & Insurgent factions also get a R-148, R-107M and R-187P1, respectively.

This page lists some common issues with missions.

## JIP Error

JIP errors happen when clients initially join the server or load into a world, kicking any players that attempt to join.

They have multiple causes, but are often related to wrong entity configuration.

If you can load into a mission as the client, the mission does not have a JIP error.

The "brute force" method to track down JIP errors is to delete parts of your entities and retry until it starts working.

It is possible that [disabling fast validation](https://community.bistudio.com/wiki/Arma_Reforger:Server_Config#fastValidation) in a debug environment can also provide information, but I have not tested it.

List of former causes:
- Some vehicles used to cause JIP errors when placed in the world, likely due to misconfiguration
- Placing entities as child entities of turrets
- With Reforger 1.3, BI introduced an issue that can seemingly randomly cause JIP errors when loading missions without restarting the server

## Replication System Failure

Replication System Failure can be caused by numerous things, including entity misconfiguration.

They do not always happen straight away, usually only kick players once they enter the replication bubble of the related entity - which means getting within a couple kilometers of this.

For this reason, they cannot relilably be detected found simply by a loading the mission in MP, you at least have to go ingame as the client and get within a 2-3 kilometers of possibly misconfigured entities.

List of former causes:
- Having a second RHS_GroupMaterialController on a vehicle despite there already being one

## Replication Stalled

This kick does not usually happen in a local testing environment, but when playing on the server.

It kicks individual (usually not all) players and can e. g. be caused by very brief server freezes (e. g. if a lot of stuff was spawned at once, though framework and vanilla features attempt to somewhat mitigate this).
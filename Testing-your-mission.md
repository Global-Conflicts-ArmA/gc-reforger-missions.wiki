# Description
Before releasing your mission, it's the responsibility of the mission maker to have taken some level of effort to test their mission.<br/>
This page will contain various information on how to achieve this and what to check along the way.

## The Basic
* You **MUST** install the "Arma Reforger Server" tool from Steam. It can be found by searching your library, not the store page.
* There are two different types of servers:
  * **Listening:** A Player-Hosted Server, also known as Listen Server, is a server hosting a local player. Such server is started from within the game/tools and runs within this process.
  * **Dedicated:** A Dedicated Server is a server without any game instance launched; it purely processes game information and network synchronisation.
Typically these are run on a separate computer, but can be hosted from your own by using the Arma Reforger Server tools for the purposes of testing.
- Note: Running a dedicated server will launch as separate process, so it's recommended your computer has **at least 4GB spare of RAM** and an okay CPU not currently on high load.

## Testing my mission
For the most part when it comes to testing, a listening server will do the trick in alot of instances, but you will always be required to do at least one full test on a dedicated server for all intents and purposes.

* **Quick play:**


## Checklist
* **Mission concept:** Have you reviewed your own concept and scrutinised it? (Is this player count appropriate for the scale, complexity, and scope of the mission, does it make logical sense, have I balanced the mission to be realistic but also fun, will the concept stand up to others securitization)
* **End conditions:** Do the missions end conditions function as intended? (If you have several win conditions for a team do they trigger in an appropriate fashion without triggering the mission to end early)
* **Mission events:** Do your missions events functions as intended? (Does each event have the correct instructions, do the instructions have the correct timers, faction keys, condition flags)
* **Loadouts:** Do your clients, AI, and vehicles have the correct loadouts? (Does each loadout have the correct ammo and equipment for the length, type, situation, era, and faction of the mission)
* **Map markers:** Are your markers correct? (Appropriate for the type of unit(s), displays the correct text, is the correct colour, has correct faction keys, are we meant to see it on briefing/Is it meant to delete after brief)
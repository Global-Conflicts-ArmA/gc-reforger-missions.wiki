# Description
Before releasing your mission, it's the responsibility of the mission maker to have taken some level of effort to test their mission.<br/>
This page will contain various information on how to achieve this and what to check along the way.

## The Basics
* You must install the "Arma Reforger Server" tool from Steam if you wish to test on a dedicated server. It can be found by searching your library, not the store page.
* There are two different types of servers:<br/>
A listening server will produce different and/or similar results to a dedicated server visa versa. As a result, a full test **must** be conducted on a dedicated server.
  * **Listening:** A Player-Hosted Server, also known as Listen Server, is a server hosting a local player. Such server is started from within the game/tools and runs within this process.
  * **Dedicated:** A Dedicated Server is a server without any game instance launched; it purely processes game information and network synchronisation.
Typically these are run on a separate computer, but can be hosted from your own by using the Arma Reforger Server tools for the purposes of testing.
  - Note: Running a dedicated server will launch as separate process, so it's recommended your computer has **at least 4GB spare of RAM** and an okay CPU not currently on high load.
### Peer tool setup
**What is peer tool?**<br/>
Peer tool allows you to launch separate instances/processes of the Arma Reforger game, so you can create X amount of clients to join your server to test various stuff if need be.
So if you need yourself and 3 other clients to test something, you'd create three profiles within the peer tool.

**Setup**<br/>
1. In the toolbar at the top of the world editor, go to _Plugins>Settings>PeerTool_.
2. You'll see a field asking for the Reforger executable. Go to your Reforger game directory and select the ArmaReforgerSteamDiag.exe, typically found in`\steamapps\common\Arma Reforger\ArmaReforgerSteamDiag.exe`
3. Click the + button and add a peer profile (For each extra peer you want, click + and add a new profile).
4. Reference and copy this picture up until the Params field
![peertool](https://github.com/user-attachments/assets/fa5f01f6-3e88-4e67-8077-583389d1969b)
5. Copy the following line `-addonsDir "C:\Users\TheLocalPub\Documents\My games\ArmaReforger\addons\,C:\Users\TheLocalPub\Documents\My games\ArmaReforgerWorkbench\addons" -addons "Pubs Missions Pack - GC"`<br/>
You'll see in the above line there are two directory paths, the first one pointing to the Arma Reforger's addon/mod directory followed by the second which points to your workbench project folder. Between each path is a comma ```,``` remember to keep this as it separates the two paths.<br/>
At the end where it says `Pubs Missions Pack - GC`, change this to your project's name.


## Testing my mission
For the most part when it comes to testing, a listening server will do the trick in alot of instances, but you will always be required to do at least one full test on a dedicated server for all intents and purposes.

### Quick play:
This is basically singleplayer and **NOT** a listening server.<br/>
By either pressing F5 or clicking the green arrow on the top toolbar will load you into the Reforger lobby.<br/>
Make sure the “Play from Camera position” in the options (found when clicking the little drop down arrow to the right of the play button) is not checked, because this will bypasses the lobby.<br/>
There’s also an option for Full Screen vs Viewport, or you can press F11 in-game.

### Listening server + Peer tool:
In the Play Mode options, you can also enable “Server Localhost + Peertool”.
This will simulate multiplayer using a listen server (where the server is hosted by a player's game and not dedicated).<br/>
There is no configuration needed for a listening server.

### Dedicated server + Peer tool:
While PeerTool is perfectly fine for the vast majority of Multiplayer testing, listening servers do differ from dedicated servers in the way that dedicated servers do not have a client.
While this is usually not necessary for common mission testing, you should also use the Dedicated Server tool to test things in a dedicated environment, such as mission performance, AI handling, and certain scripts.

To run a dedicated server, go to the top tool bar, plugins>Dedicated server tool and click run in the bottom right (Must be configured first)

**Dedicated server Setup**
1. Go to the top tool bar, plugins>Dedicated server tool.
2. You'll see a field called Config. Click the Set class button and choose `DedicatedServerPluginCLI_Server`
3. In the world field, click the three dots and navigate to your mission's .et world field.
4. Skip mission header field, go to admin password and enter any password you'll remember.
5. You'll see a field below admin password asking for the Reforger server tools executable. Go to your Reforger server tool directory and select the ArmaReforgerServerDiag.exe, typically found in`\steamapps\common\Arma Reforger Server\ArmaReforgerServerDiag.exe`
6. Reference and copy this picture up until the Params field
![dedicatedtool](https://github.com/user-attachments/assets/c4ce4418-09c6-4cdc-b1a3-303188838529)
7. In the peer executable put the Arma Reforger game executable. Go to your Reforger game directory and select the ArmaReforgerSteamDiag.exe, typically found in`\steamapps\common\Arma Reforger\ArmaReforgerSteamDiag.exe`
8. In both params fields Copy the following line `-addonsDir "C:\Users\TheLocalPub\Documents\My games\ArmaReforger\addons\,C:\Users\TheLocalPub\Documents\My games\ArmaReforgerWorkbench\addons" -addons "Pubs Missions Pack - GC"`<br/>
You'll see in the above line there are two directory paths, the first one pointing to the Arma Reforger's addon/mod directory followed by the second which points to your workbench project folder. Between each path is a comma ```,``` remember to keep this as it separates the two paths.<br/>
At the end where it says `Pubs Missions Pack - GC`, change this to your project's name.

## Checklist
* **Mission concept:** Have you reviewed your own concept and scrutinised it? (Is this player count appropriate for the scale, complexity, and scope of the mission, does it make logical sense, have I balanced the mission to be realistic but also fun, will the concept stand up to others securitization)
* **End conditions:** Does the mission end conditions function as intended? (If you have several win conditions for a team do they trigger in an appropriate fashion without triggering the mission to end early)
* **Mission events:** Do your mission events function as intended? (Does each event have the correct instructions, do the instructions have the correct timers, faction keys, condition flags)
* **Loadouts:** Do your clients, AI, and vehicles have the correct loadouts? (Does each loadout have the correct ammo and equipment for the length, type, situation, era, and faction of the mission)
* **Map markers:** Are your markers correct? (Appropriate for the type of unit(s), displays the correct text, is the correct colour, has correct faction keys, are we meant to see it on briefing/Is it meant to delete after brief)
# Description
This page will detail how to turn a regular prop into an interactable item such as a crate to store equipment.

## Create storage box
- The following headers are all guides to setting up each component that needs to be added to the object.
- For this example we will be using the object ```PalletAmmo_01_Soviet```

### ActionsManagerComponent
1. Click the ActionsManagerComponent and click the + symbol next to the Action Contexts field.
2. Open the UserActionContext menu that was created, enter a name for the action in the Context name field such as "Default" 
3. Click Set Class next to "Position" and select ```PointInfo``` - You can adjust the position of where the interaction will appear on the object, how close/far you have to be to interact, and so on.
4. Close the Action Context menu and click the + symbol on the Additional Actions field and search for ```SCR_OpenStorageAction```
5. Click the + symbol on the Parent Context List field and then choose ```default``` from the drop down menu
6. Click set class on the UI info field and choose ```UIInfo```
7. In the name field, enter ```#AR-Inventory_OpenArsenalStorage``` to allow users to open the box by pressing F on it or from the area proximity screen when you open your inventory, or ```#AR-Inventory_OpenStorage``` if you want people to only be able to open it from the area proximity screen.

![guidexample1](https://github.com/user-attachments/assets/d87c7ccd-4080-46a5-bf50-f646fb84154e)


### SCR_SoundDataComponent
1. Next to the Audio Source Configuration field, Click the + symbol twice.
2. In the first SCR_AudioSourceConfiguration, next to the Sound Project field you'll see three dots. Click these and navigate to ```ArmaReforger>Sounds>Props>Military>AmmoBoxes```, then choose the type of box and select the .acp file inside, such as ```Props_AmmoBox_Small_Wooden.acp```
3. In the Sound Event Names field, give your sound an event name, I recommend using ```SOUND_CONTAINER_OPEN``` and ```SOUND_CONTAINER_CLOSE``` for the second SCR_AudioSourceConfiguration you added.
4. In the second SCR_AudioSourceConfiguration, do the same for the above but give the Sound Event name something different to the first SCR_AudioSourceConfiguration

![guidexample2](https://github.com/user-attachments/assets/634fc742-e687-4606-b698-4c7b3e0d4897)
### SCR_UniversalInventoryStorageComponent
1. At the top where all components are, click "SCR_UniversalInventoryStorageComponent".
2. Click the + symbol next to the "Multi Slots" field.
3. Open the new menu, click "set class" and choose "InventoryStorageSlot", give the class a name such as Ammo1.
4. In the new menu that appears, half way down you'll see "Prefab" with a field that says none and three little dots to the right.<br/>
Click these dots and locate the items you want making sure it ends in file format ".et"
For example, if I wanted an RGD5 hand-grenade, I'd click the dots, and go to ArmaReforger>Prefabs>Weapons>Grenades>"Grenade_RGD5", and click okay.
5. To set the quantity of the item, at the bottom of the menu, below the prefab field, you'll find another field called "Num slots", change this to the value you want.

![invexample1](https://github.com/user-attachments/assets/bf30952b-f0e2-4b59-b264-6471842f9bb3)

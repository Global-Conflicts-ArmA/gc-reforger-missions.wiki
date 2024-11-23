# Description
This page will detail how to either add, remove, or edit the inventories of crates, vehicles, and similar.


## Crates/boxes
1. Place a crate that has interactable actions (I.e you can open it's inventory)
2. Click the crate, open the object properties, check it's components at the top right for "SCR_UniversalInventoryStorageComponent".<br/>
If this component is missing, go to the bottom of screen and click "+Add Component", search for "SCR_UniversalInventoryStorageComponent", click this so it adds it.
3. At the top where all components are, click "SCR_UniversalInventoryStorageComponent".
4. Click the + symbole next to the "Multi Slots" field.
5. Open the new menu, click "set class" and choose "InventoryStorageSlot", give the class a name such as Ammo1.
6. In the new menu that appears, half way down you'll see "Prefab" with a field that says none and three little dots to the right.<br/>
Click these dots and locate the items you want making sure it ends in file format ".et"
For example, if I wanted an RGD5 hand-grenade, I'd click the dots, and go to ArmaReforger>Prefabs>Weapons>Grenades>"Grenade_RGD5", and click okay.
7. To set the quantity of the item, at the bottom of the menu, below the prefab field, you'll find another field called "Num slots", change this to the value you want.

* You can change the max weight the box can carry in the "Max weight" field, thus allowing more items to be stored.
* You can remove the virtual arsenal in boxes by unchecking the "Use virtual inventory replication" 

![invexample1](https://github.com/user-attachments/assets/bf30952b-f0e2-4b59-b264-6471842f9bb3)


## Vehicles
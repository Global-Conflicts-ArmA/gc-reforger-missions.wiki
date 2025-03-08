# Description
This page explains how to add a crate with certain contents.

## Limited number of items

### Crate

1. Go to ArmaReforger/Prefabs/Props/Military/AmmoBoxes/{SOME_FACTION}/ and drag in one of these crates.
> [!WARNING]
> It is recommended to not use an arsenal crate in this case, because these have additional functionality that can cause replication issues when disabled incorrectly.
>
> Only use arsenals when you want to give players unlimited access to a selection of items.
2. Go to its object properties, in the top you will see components, some are disabled by default. Enable SCR_SoundDataComponent, RplComponent, ActionsManagerComponent and SCR_UniversalInventoryStorageComponent.
3. Go into the SCR_UniversalInventoryStorageComponent, and click the + symbol next to "Multi Slots".
4. Click "set class" and choose "InventoryStorageSlot", give the entry some name such as item1.
5. In the new menu that appears, half way down you'll see "Prefab" with a field that says none and three little dots to the right. Click these dots and locate the item prefab you want to add. For example, if you wanted an RGD5 hand-grenade, you would select ArmaReforger/Prefabs/Weapons/Grenades/Grenade_RGD5.et.
6. Adjust the quantity of the item by editing the "Num slots" attribute in the bottom of the inventoty slot entry.

![image](https://github.com/user-attachments/assets/ab841d10-6dff-4aaa-b0fe-7aef9843f125)

### Vehicle

Vehicles usually already have the components set up, so you only need to add multi slots to their existing SCR_UniversalInventoryStorageComponent.

## Unlimited number of items

If you want to give players unlimited access to selection of items, or free choice capped only by a shared "supplies" amount, you would use an Arsenal.

Arsenals are found in ArmaReforger/Prefabs/Props/Military/Arsenal/.
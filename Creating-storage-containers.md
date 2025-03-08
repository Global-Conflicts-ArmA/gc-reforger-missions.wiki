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

1. Drag in an arsenal prefab, they are found in ArmaReforger/Prefabs/Props/Military/Arsenal/. You can choose of several box variants which already come preconfigured to only have certain item types.
2. Go into the SCR_ArsenalComponent and set Arsenal Save Type to SAVING_DISABLED. This is because saving loadouts in RL missions can crash the server In there, you can also further adjust which item types can be taken.

Most arsenals will not have supplies by default, which means you can only take free items. There are two approaches to resolve this:

1. To give unlimited access to included items, you can disable the SCR_ResourceComponent.
2. To restrict the amount of items which can be taken, go into the SCR_ResourceComponent, click the + next to Containers and select SCR_ResourceContainer. You can now configure resource rights, current resources, max resources, and even set up things like gradual resource gain if required. Each item has a supply cost (defined elsewhere), taking items will deplete supplies.
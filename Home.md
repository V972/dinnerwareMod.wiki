# Welcome to the Dinnerware wiki

**Eng** | [[Ua](https://github.com/V972/dinnerwareMod/blob/master/docs/README_uk_ua.md)] | [[Ru](https://github.com/V972/dinnerwareMod/blob/master/docs/README_ru_ru.md)]  

<p align="center">
  <img alt="Logo" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/title.png"><br>
  <img alt="Icon" width="400" src="https://github.com/V972/dinnerwareMod/blob/master/src/main/resources/icon.png">
</p>

## Description and Features

The mod adds various dinnerware to the game (just plates for now) as well as tray to efficiently carry them.  
Plates can be placed, food can be put in them and eaten.

You can read more here:
* [Plates](https://github.com/V972/dinnerwareMod/blob/master/)
* [Trays](https://github.com/V972/dinnerwareMod/blob/master/)

Plates can be made out of: 
- vanilla wood types (including nether ones and bamboo);
- iron, gold, diamond and quartz (two types);
- terracotta of all colors (both by dyeing plain one and crafting directly out of colored blocks);
- concrete of all colors;
- a few other materials.

<details><summary>Click to expand</summary>

<p align="center">
  <img alt="All the plates 0.8.2" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/all-the-plates-0.8.2.png">
  <img alt="All the plates cascade" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/all-the-plates-0.8.2_cascade.png">
</p>

</details>

Plates act similar to carpets in regard to placing - can be placed on any block, but break without support.  
**Can be oriented on four cardinal directions and are waterloggable.**  
GUI can be opened by right-clicking on empty one or by shift-right-clicking on any. The plate has three slots: **Main dish**, **Side dish** and **Extra dish**.   
Each slot can hold up to 16 items (can be changed in the config), but it doesn't allow overstacking if certain item's max stack is lower.  

The placed food is rendered on the plate depending on what slots are filled (4 configurations total).

<details><summary>Click to expand</summary>

<p align="center">
  <img alt="Plate GUI" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/plate-gui.png"><br>
  <img alt="Display options" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/slots-and-facing.png">
</p>

</details>

Plates are generally insta-breakable and will drop the food inside (including piston pushing and explosions).  
However, crouch-breaking them will instead "scoop" them up WITH food inside. The food will render on the plate.  

<details><summary>Click to expand</summary>

https://github.com/user-attachments/assets/a0c89c09-796a-4a2c-b504-01a7dcfdc5e1

</details>

**Right-click the plate to eat the food off of it.**  
The food can be eaten in three modes:
- Queue: all the food is eaten in the Main dish slot first, then in Side dish slot, then in Extra dish slot;  
- Round Robin: each new right-click will take the food from the new slot. Clicks with no food eaten still count;  
- Aiming (**default**): the food is eaten depending on where and crosshair is aimed at the time of right-click;  

**Any effects it has will be applied to the player, both beneficial AND harmful.** In theory any custom logic from the mods should also work, provided it's encapsulated in the `finishUsingItem()` method.  
By default, the player can only eat until they're full, but over-eating can be enabled in the config.  

<details><summary>Click to expand</summary>

<p align="center">
  <img alt="Food Effects" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/food-effects.png">
</p>

</details>

**By default, only edible items can be places on the plates.** This too can be disabled in the config, allowing to place anything on any plate.  
See [Customization](#customization) for details.  

<details><summary>Click to expand</summary>

<p align="center">
  <img alt="Stuff on the Plate" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/plates-of-random-stuff.png">
</p>

</details>

Lastly, if enabled in the config, plates can become fragile. Don't walk on them.  

### Recipes

All plates are crafted with the "bowl" recipe out of plate material. JEI is recommended for viewing the recipes.  
"Item-material" (ingots/gems/quartz/etc.) produce 1 plate while "Block-materials" produce 6 plates.  
Additionally, colored plates (like terracotta ones) can be crafted by coloring the base item.  

<details><summary>Click to expand</summary>

<p align="center">
  <img alt="Crafting" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/crafting.png">
</p>

</details>

</details>

## Images

<details><summary>Click to expand</summary>

![Dining Room](https://github.com/V972/dinnerwareMod/blob/master/docs/images/pretty/dining-room.png)  
![Dining Room 2](https://github.com/V972/dinnerwareMod/blob/master/docs/images/pretty/dining-room-2.png)  
![Public Diner](https://github.com/V972/dinnerwareMod/blob/master/docs/images/pretty/public-diner.png)  
![Ominous Plate](https://github.com/V972/dinnerwareMod/blob/master/docs/images/pretty/obsidian_plate_eyes.gif)

</details>

## Resourcepack support

Blocks and items reference vanilla textures so whatever resourcepack you install will be applied to the plates as well.  

<details><summary>Barebones</summary>  

![Barebones](https://github.com/V972/dinnerwareMod/blob/master/docs/images/textures/texture_example_bare_bones.png)

</details>

<details><summary>Ashen 16x</summary>  

![Ashen 16x](https://github.com/V972/dinnerwareMod/blob/master/docs/images/textures/texture_example_ashen.png)

</details>

<details><summary>Default HD 128x</summary>  

![Default HD 128x](https://github.com/V972/dinnerwareMod/blob/master/docs/images/textures/texture_example_default128.png)

</details>


## Customization

### dinnerware:additional_food

By default, only edible items are allowed on plates. This can be disabled to allow any item/block on the plate.  
If you want to add a few items that are edible, but not compatible by default, they should be added to the `dinnerware:additional_food` item tag provided by the mod.  
Note that adding items to this tag does not guarantee they'll be able to be eaten as that still relies on FoodProperties to be present in item.  

`dinnerware/tags/items/additional_food.json`
```json
{
  "values": []
}
```

### dinnerware:fragile_plate_ignored

When Fragile plates option is enabled any entity coliding with plates from the sides or from above will cause them to break.  
However, mod provides a `dinnerware:fragile_plate_ignored` tag, which is en entity type tag. Any entity inside it will not trigger plate breaking. By default it contains `minecraft:item` and `minecraft:fishing_bobber`.


`dinnerware/tags/entity_types/fragile_plate_ignored.json`
```json
{
  "values": [
    "minecraft:item",
    "minecraft:fishing_bobber"
  ]
}
```
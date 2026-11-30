# Plates  

[<< Back to index](https://github.com/V972/dinnerwareMod/wiki)

## General description

Plates are blocks that can hold and display food in them and can be interacted to eat from them or to open their GUI.  

<details><summary>Click to expand</summary>

<p align="center">
  <img alt="All the plates 0.8.2" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/all-the-plates-0.8.2.png">
  <img alt="All the plates cascade" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/all-the-plates-0.8.2_cascade.png">
</p>

</details>

## Behaviour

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
See [Customization](https://github.com/V972/dinnerwareMod/wiki#customization) for details.  

<details><summary>Click to expand</summary>

<p align="center">
  <img alt="Stuff on the Plate" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/plates-of-random-stuff.png">
</p>

</details>

You can also break them with silk touch or by pushing sponges/end rods (configurable tag) into them by piston to get with food inside. Plates can be placed by dispensers and their fullness can be read by comarators.  
Your typical shulker packagers only need to be adjusted slightly to work with plates ;)

<details>
<summary>Click to open</summary>

<p align="center">
  <img alt="Redtone Interactions" width="850" src="https://cdn.modrinth.com/data/TcN3MJnS/images/9709fb36568526fca83371d6393ab2d791ee6676.png">
</p>

</details>

Lastly, if enabled in the config, plates can become fragile. Don't walk on them.  

## Recipes

Plates can be made out of: 
- vanilla wood types (including nether ones and bamboo);
- iron, gold, diamond and quartz (two types);
- terracotta of all colors (both by dyeing plain one and crafting directly out of colored blocks);
- concrete of all colors;
- a few other materials.

All plates are crafted with the "bowl" recipe out of plate material. JEI is recommended for viewing the recipes.  
"Item-material" (ingots/gems/quartz/etc.) produce 1 plate while "Block-materials" produce 6 plates.  
Additionally, colored plates (like terracotta ones) can be crafted by coloring the base item.  

<details><summary>Click to expand</summary>

<p align="center">
  <img alt="Crafting" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/crafting.png"><br>
  <sub>yes, I know the iron plate craft overlaps with the bucket, it's already fixed</sub>
</p>

</details>
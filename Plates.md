# Plates  

[<< Back to index](https://github.com/V972/dinnerwareMod/wiki)

## General description

Plates are blocks that can hold and display food. You can interact with them to eat from them or to open their GUI.  

<details open><summary>View all plates</summary>

<p align="center">
  <img alt="All the plates 0.8.2" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/all-the-plates-0.8.2.png">
  <img alt="All the plates cascade" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/all-the-plates-0.8.2_cascade.png">
</p>

</details>

## Behaviour

### Placement

Plates behave like carpets when placed: they can be placed on any block, but break without support.  
**Plates can be oriented in all four cardinal directions and are waterloggable.**  

If enabled in the config, plates can become fragile. Don't walk on them.  

### GUI and food display

The GUI can be opened by right-clicking on an empty plate or by shift-right-clicking on any plate.  
The plate has three slots: **Main dish**, **Side dish** and **Extra dish**.  
Each slot can hold up to 16 items (by default, configurable), but cannot exceed the item's own maximum stack size.  

The placed food is rendered on the plate depending on which slots are filled (4 configurations total).

<details><summary>View plate GUI and display options</summary>

<p align="center">
  <img alt="Plate GUI" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/plate-gui.png"><br>
  <img alt="Display options" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/slots-and-facing.png">
</p>

</details>

### What can be placed on plates

**By default, only edible items can be placed on the plates.** This restriction can be disabled in the config, allowing you to place anything on any plate. If you only want to add select few item without enabling everythng, you can use `dinnerware:additional_food` tag.   
See [Customization](https://github.com/V972/dinnerwareMod/wiki#customization) for details.  

<details><summary>View examples of non-food items on plates</summary>

<p align="center">
  <img alt="Stuff on the Plate" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/plates-of-random-stuff.png">
</p>

</details>

### Eating from plates

**Right-click the plate to eat the food off of it.**  
The food can be eaten in three modes:
- **Queue:** all the food in the Main dish slot is eaten first, then in the Side dish slot, then in the Extra dish slot;  
- **Round Robin:** each new right-click will take food from the next slot. Clicks with no food eaten still count;  
- **Aiming (default):** the food is eaten depending on where the crosshair is aimed at the time of right-click.  

**Any effects the food has will be applied to the player, both beneficial AND harmful.** In theory, any custom logic from other mods should also work, provided it's encapsulated in the `finishUsingItem()` method.  
By default, the player can only eat until they're full, but overeating can be enabled in the config.  

<details><summary>View food effects</summary>

<p align="center">
  <img alt="Food Effects" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/food-effects.png">
</p>

</details>

### Breaking and picking up plates

Plates are generally insta-breakable and will drop the food inside (including piston pushing and explosions).  
However, crouch-breaking them will instead "scoop" them up WITH food inside (can be turned off). The food will render on the plate.  

<details><summary>View plate pickup demonstration</summary>

https://github.com/user-attachments/assets/a0c89c09-796a-4a2c-b504-01a7dcfdc5e1

</details>

### Redstone and automation

You can also break plates with Silk Touch or by using a piston to push sponges/end rods (configurable tag) into them to pick them up with food inside.  
Plates can be placed by dispensers (compatible with Quark and can be turned off) and their fullness can be read by comparators.  
Your typical shulker packagers only need to be adjusted slightly to work with plates ;)

<details>
<summary>View redstone interactions</summary>

<p align="center">
  <img alt="Redstone Interactions" width="850" src="https://cdn.modrinth.com/data/TcN3MJnS/images/9709fb36568526fca83371d6393ab2d791ee6676.png">
</p>

</details>

## Recipes

Plates can be made out of: 
- vanilla wood types (including Nether ones and bamboo);
- iron, gold, diamond and quartz (two types);
- terracotta of all colors (both by dyeing plain plates and crafting directly out of colored blocks);
- concrete of all colors;
- a few other materials.

All plates are crafted with the "bowl" recipe using the plate material. JEI/EMI is recommended for viewing the recipes.  
"Item-materials" (ingots/gems/quartz/etc.) produce 1 plate, while "Block-materials" produce 6 plates.  

<details><summary>View crafting recipes</summary>

<p align="center">
  <img alt="Crafting" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/crafting.png"><br>
  <sub>yes, I know the iron plate craft overlaps with the bucket, it's already fixed</sub>
</p>

</details>
# Welcome to the Dinnerware wiki

**Eng** | [[Ua](https://github.com/V972/dinnerwareMod/wiki/Home_Ua)] | [[Ru](https://github.com/V972/dinnerwareMod/wiki/Home_Ru)]  

<p align="center">
  <img alt="Logo" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/title.png"><br>
  <img alt="Icon" width="400" src="https://github.com/V972/dinnerwareMod/blob/master/src/main/resources/icon.png">
</p>

## Description and Features

The mod adds various dinnerware to the game (just plates for now) as well as tray to efficiently carry them.  
Plates can be placed, food can be put in them and eaten.

You can read more here:
* [Plates](https://github.com/V972/dinnerwareMod/wiki/Plates)
* [Trays](https://github.com/V972/dinnerwareMod/wiki/Tray)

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
However, mod provides a `dinnerware:fragile_plate_ignored` tag, which is an entity type tag. Any entity inside it will not trigger plate breaking. By default it contains `minecraft:item`, `minecraft:fishing_bobber` and `minecraft:cat`.


`dinnerware/tags/entity_types/fragile_plate_ignored.json`
```json
{
  "values": [
    "minecraft:item",
    "minecraft:fishing_bobber",
    "minecraft:cat"
  ]
}
```
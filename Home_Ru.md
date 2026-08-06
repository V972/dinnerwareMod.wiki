# Добро пожаловать на вики мода Dinnerware

[[Eng](https://github.com/V972/dinnerwareMod/wiki)] | [[Ua](https://github.com/V972/dinnerwareMod/wiki/Home_Ua)] | **Ru**  

<p align="center">
  <img alt="Логотип" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/title.png"><br>
  <img alt="Иконка" width="400" src="https://github.com/V972/dinnerwareMod/blob/master/src/main/resources/icon.png">
</p>


## Описание и фичи

Мод добавляет в игру различную посуду (пока только обыкновенные тарелки), а также поднос для удобной их переноски.
Тарелки можно ставить, на них можно класть еду и есть.

Детально можно ознакомиться тут:
* [Тарелки](https://github.com/V972/dinnerwareMod/wiki/Plates_Ru)
* [Поднос](https://github.com/V972/dinnerwareMod/wiki/Tray_Ru)

## Поддержка ресурспаков

Блоки и предметы в моде используют ванильные текстуры и подстроятся под установленные ресурспаки.  

<details><summary>Barebones</summary>  

![Barebones](https://github.com/V972/dinnerwareMod/blob/master/docs/images/textures/texture_example_bare_bones.png)

</details>

<details><summary>Ashen 16x</summary>  

![Ashen 16x](https://github.com/V972/dinnerwareMod/blob/master/docs/images/textures/texture_example_ashen.png)

</details>

<details><summary>Default HD 128x</summary>  

![Default HD 128x](https://github.com/V972/dinnerwareMod/blob/master/docs/images/textures/texture_example_default128.png)

</details>

## Кастомизация

### dinnerware:additional_food

По умолчанию, только съедобные предметы можно положить на тарелки. Это тоже можно отключить в конфиге, в результате чего на тарелки можно будет класть всё что угодно.  
Если же нужно добавить несколько съедобных предметов, которые почему-то не распознались, то их следует добавить в тег мода `dinnerware:additional_food`.  
Учтите, что выключение настройки и/или добавление в тег не гарантирует, что предмет можно будет съесть, так как это всё ещё опирается на наличие свойства FoodProperties в предмете.

`dinnerware/tags/items/additional_food.json`
```json
{
  "values": []
}
```

### dinnerware:fragile_plate_ignored

Когда включена опция «Хрупкие тарелки», любое столкновение сущностей с тарелками сбоку или сверху приведет к их разрушению.
Однако мод предоставляет тег `dinnerware:fragile_plate_ignored`, который является entity type тегом. Любой тип сущности внутри него не стриггерит разрушение тарелок. По умолчанию он содержит `minecraft:item`, `minecraft:fishing_bobber` и `minecraft:cat`.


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
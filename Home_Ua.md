# Ласкаво просимо вікі мода Dinnerware

[[Eng](https://github.com/V972/dinnerwareMod/wiki)] | **Ua** | [[Ru](https://github.com/V972/dinnerwareMod/wiki/Home_Ru)]

<p align="center">
  <img alt="Логотип" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/title.png"><br>
  <img alt="Иконка" width="400" src="https://github.com/V972/dinnerwareMod/blob/master/src/main/resources/icon.png">
</p>


## Опис та фічі

Мод додає в гру різний посуд (поки що тільки звичайні тарілки), а також тацю для зручного їх перенесення.
Тарілки можна ставити, на них можна класти їжу та їсти.

Детально можна ознайомитись тут:
* [Тарілки](https://github.com/V972/dinnerwareMod/wiki/Plates_Ua)
* [Таця](https://github.com/V972/dinnerwareMod/wiki/Tray_Ua)

## Підтримка ресурспаків

Блоки й предмети в моді використовують ванільні текстури та підлаштовуються під встановлені ресурспаки.  

<details><summary>Barebones</summary>  

![Barebones](../docs/images/textures/texture_example_bare_bones.png)

</details>

<details><summary>Ashen 16x</summary>  

![Ashen 16x](../docs/images/textures/texture_example_ashen.png)

</details>

<details><summary>Default HD 128x</summary>  

![Default HD 128x](../docs/images/textures/texture_example_default128.png)

</details>

## Кастомізація

### dinnerware:additional_food

За умовчанням лише їстівні предмети можна покласти на тарілки. Це теж можна відключити в конфізі, внаслідок чого на тарілки можна буде класти все, що завгодно.  
Якщо ж потрібно додати кілька їстівних предметів, які чомусь не розпізналися, їх слід додати в тег мода `dinnerware:additional_food`.  
Зверніть увагу, що вимкнення налаштування та/або додавання в тег не гарантує, що предмет можна буде з'їсти, оскільки це все ще спирається на наявність властивості FoodProperties у предметі.  

`dinnerware/tags/items/additional_food.json`
```json
{
  "values": []
}
```

### dinnerware:fragile_plate_ignored

Коли увімкнено опцію «Крихкі тарілки», будь-яке зіткнення сутностей з тарілками збоку або зверху призведе до їх руйнування.
Однак мод надає тег `dinnerware:fragile_plate_ignored`, який є entity type тегом. Будь-який тип сутності всередині нього не стригерить руйнування терілок. За замовчуванням він містить `minecraft:item` та `minecraft:fishing_bobber` та `minecraft:cat`.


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
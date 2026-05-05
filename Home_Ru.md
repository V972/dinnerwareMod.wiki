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
* [Plates](https://github.com/V972/dinnerwareMod/blob/master/)
* [Trays](https://github.com/V972/dinnerwareMod/blob/master/)

Тарелки можно сделать из: 
- ванильных видов дерева (включая адские и бамбук);
- железа, золота, алмаза и кварца в двух видах;
- терракоты/керамики всех цветов (как покраской бесцветной тарелки, так и крафтом из цветных блоков напрямую);
- бетона всех цветов;
- пары-тройки других материалов.

<details><summary>Кликни чтобы развернуть</summary>

<p align="center">
  <img alt="Все тарелки в 0.8.2" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/all-the-plates-0.8.2.png">
  <img alt="Все тарелки каскадом" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/all-the-plates-0.8.2_cascade.png">
</p>

</details>

Тарелки ведут себя так же как ковры в плане размещения -- их можно ставить на что угодно, но без блока под ними они выпадают.  
**Могут быть поставлены глядя на все четыре стороны и погружены в воду (waterlogged).**  
Интерфейс открывается либо ПКМ по пустой тарелке либо ПКМ в присяде по любой. У тарелки есть три слота: **Основное блюдо**, **Боковое блюдо (гарнир)** and **Доп. блюдо**.   
Каждый слот вмещает в себя до 16 предметов (по умолчанию, можно поменять в конфиге), но если максимальный стак предмета меньше, то более этого положить не выйдет.

Еда на тарелке отображается в зависимости от количества заполненных слотов и что это за слоты (всего 4 конфигурации).

<details><summary>Кликни чтобы развернуть</summary>

<p align="center">
  <img alt="Интерфейс тарелки" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/plate-gui.png"><br>
  <img alt="Варианты отображения и размещения" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/slots-and-facing.png">
</p>

</details>

Тарелки (обычно) разбиваются моментально (в т.ч. поршнями или взрывами) и еда внутри выпадает.  
При этом, если "разбить" тарелку в присяде, то вместо этого тарелка "подберётся" с едой внутри. Еда в тарелке всё также будет отображаться.  

<details><summary>Кликни чтобы развернуть</summary>

https://github.com/user-attachments/assets/a0c89c09-796a-4a2c-b504-01a7dcfdc5e1

</details>

**Еду в тарелке можно есть нажатием ПКМ по тарелке.**  
Доступно три режима поедания:
- Очередь (`Queue`): сначала съедается вся еда в слоте основного блюда, затем гарнира, затем доп. блюда;
- "С миру по нитке" (`Round Robin`): каждый клик съедает по одной единице еды с каждого слота по очереди. Даже если еда не съелась, то слот переключается;
- Вручную (`Aiming`) (**по умолчанию**): съедается та еда, на которую нацелено перекрестие во время ПКМ;

**Любые эффекты еды применяются к игроку, как положительные, так и отрицательные.** В теории, любая кастомная логика модовых предметов должна работать "из коробки", при условии, что она написана в `finishUsingItem()` методе.  
По умолчанию, игрок может есть только если голоден, но "переедание" можно включить в конфиге.

<details><summary>Кликни чтобы развернуть</summary>

<p align="center">
  <img alt="Эффекты съеденной еды" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/food-effects.png">
</p>

</details>

**По умолчанию, только съедобные предметы можно положить на тарелки.** Это тоже можно отключить в конфиге, в результате чего на тарелки можно будет класть всё что угодно.  
Детали в разделе [Кастомизация](#кастомизация).  

<details><summary>Кликни чтобы развернуть</summary>

<p align="center">
  <img alt="Всякое разное на тарелках" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/plates-of-random-stuff.png">
</p>

</details>

Напоследок, если включить в конфиге соответствующую настройку, то тарелки станут хрупкими. Не ходите по ним.  

### Рецепты крафта

Все тарелки крафтятся рецептом миски, выложенным из материала тарелки. Рекомендуется использовать JEI.  
"Материалы-предметы" (слитки/гемы/кварц/т.д.) производят 1 тарелку, а "материалы-блоки" производят 6 тарелок.  
В добавок, цветные керамические тарелки можно скрафтить, используя бесцветную керамическую тарелку и краситель.  

<details><summary>Кликни чтобы развернуть</summary>

<p align="center">
  <img alt="Крафты" width="850" src="https://github.com/V972/dinnerwareMod/blob/master/docs/images/crafting.png">
</p>

</details>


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

When Fragile plates option is enabled any entity coliding with plates from the sides or from above will cause them to break.  
However, mod provides a `dinnerware:fragile_plate_ignored` tag, which is an entity type tag. Any entity inside it will not trigger plate breaking. By default it contains `minecraft:item` and `minecraft:fishing_bobber`.
Когда включена опция «Хрупкие тарелки», любое столкновение сущностей с тарелками сбоку или сверху приведет к их разрушению.
Однако мод предоставляет тег `dinnerware:fragile_plate_ignored`, который является entity type тегом. Любой тип сущности внутри него не стриггерит разрушение терелок. По умолчанию он содержит `minecraft:item` и `minecraft:fishing_bobber`.


`dinnerware/tags/entity_types/fragile_plate_ignored.json`
```json
{
  "values": [
    "minecraft:item",
    "minecraft:fishing_bobber"
  ]
}
```
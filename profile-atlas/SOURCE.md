# Модель карты ощущений

body.ply — адаптированная базовая сетка HM08 проекта MakeHuman. Рецептура использует геометрию туловища и глаз, объединяет близкие вершины и задаёт материал и отметки в сцене. [Исходная модель](https://github.com/makehumancommunity/makehuman/blob/a8bc2d54ff0ac92e78ff71431b1023eda42bf482/makehuman/data/3dobjs/base.obj) · [Лицензия ассетов CC0](https://github.com/makehumancommunity/makehuman/blob/a8bc2d54ff0ac92e78ff71431b1023eda42bf482/LICENSE.md).

## Интерактивные манекены

`mannequins.glb` содержит две формы HM08 с собственными скелетами и весами кожи. Формы и веса MakeHuman опубликованы под CC0. Для Рецептуры лицевая поверхность заменена гладкой маской, исключены вспомогательные объекты и лицевые кости. Топология кистей и отдельные фаланги сохранены. [Исходники MakeHuman](https://github.com/makehumancommunity/makehuman/tree/a8bc2d54ff0ac92e78ff71431b1023eda42bf482/makehuman/data).

Для повторной сборки положите `base.obj`, `default.mhskel`, `default_weights.mhw`, `caucasian-male-young.target` и `caucasian-female-young.target` одной ревизии в каталог и передайте его и путь к выходному GLB в `web/scripts/profile-mannequins.py`. Требуется Python с NumPy.

`cervical.ply` — отдельная иллюстративная сетка шейного отдела BodyParts3D, © Database Center for Life Science. Изменены ориентация, масштаб и формат. Адаптированная сетка распространяется по той же лицензии CC BY-SA 2.1 Japan. [Оригинал STL](https://commons.wikimedia.org/wiki/File:BodyParts3D_Cervical_vertebrae.stl) · [Лицензия](https://creativecommons.org/licenses/by-sa/2.1/jp/).

## Анатомические слои

BodyParts3D, © The Database Center for Life Science licensed under CC Attribution 4.0 International. [Оригинальные данные](https://dbarchive.biosciencedbc.jp/en/bodyparts3d/download.html) · [Условия использования](https://dbarchive.biosciencedbc.jp/en/bodyparts3d/lic.html).

`anatomy.glb` — адаптация общего взрослого анатомического атласа. Геометрия взята из `isa_BP3D_4.0_obj_99.zip`, принадлежность структур — из `isa_element_parts.txt`. Для Рецептуры отобраны ткани, изменены оси, единицы, материалы и детализация. Подсветка областей накладывается интерфейсом из записей самого пользователя.

Сборка из корня проекта (Python с NumPy и gltfpack 0.22):

```sh
python3 web/scripts/profile-anatomy.py isa_BP3D_4.0_obj_99.zip isa_element_parts.txt /tmp/anatomy-source.glb
gltfpack -i /tmp/anatomy-source.glb -o web/public/profile-atlas/anatomy.glb -cc -si 0.26 -se 0.0007 -kn -kv -vtf
```

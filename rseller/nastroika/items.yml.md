# items.yml

Файл определяет, какие предметы можно продать, по какой цене и сколько очков они дают.

## Параметры сравнения предметов

```yml
settings-check:
  display-name: true
  lore: true
  enchants: true
  model-data: true
  nbt-tags: false # Требует NBTAPI
```

Эти параметры определяют, по каким признакам предмет в инвентаре сравнивается с записью в конфиге. Если, например, `enchants: true`, то зачарованный алмаз не будет считаться тем же предметом, что чистый. Параметр `nbt-tags` требует установленного плагина NBTAPI.

## Структура предмета

```yml
items:
  MATERIAL:
    price: 10
    points: 0.1
    name: "&fНазвание"
```

- `MATERIAL` — идентификатор предмета из [Bukkit Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html): `DIAMOND`, `IRON_INGOT`, `COAL` и т.д.
- `price` — цена за одну единицу предмета в основной валюте
- `points` — очки прокачки за одну единицу предмета
- `name` — опционально, отображаемое название предмета в GUI (поддерживает цветовые коды)

## Пример

```yml
settings-check:
  display-name: true
  lore: true
  enchants: true
  model-data: true
  nbt-tags: false

items:
  COAL:
    price: 10
    points: 0.1
    name: "&fУголь"
  IRON_INGOT:
    price: 50
    points: 0.5
    name: "&7Железный слиток"
  DIAMOND:
    price: 500
    points: 5.0
    name: "&bАлмаз"
```

Предметы можно добавлять вручную или через команду `/rseller items` (GUI-редактор) и `/rseller generate` (массовая генерация по категории).

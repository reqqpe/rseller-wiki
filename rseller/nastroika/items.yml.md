# items.yml

Определяет какие предметы можно продать, по какой цене и сколько очков они дают.

```yml
settings-check:
  display-name: true
  lore: true
  enchants: true
  model-data: true
  nbt-tags: false # требует NBTAPI

items:
  COAL:
    price: 10
    points: 0.1
    name: "&fУголь"
```

**settings-check** — по каким признакам предмет в инвентаре сравнивается с записью в конфиге. Если `enchants: true`, зачарованный алмаз не будет считаться тем же что чистый. `nbt-tags` требует установленного NBTAPI.

**items** — список предметов. Ключ — Material-имя из Bukkit: `DIAMOND`, `IRON_INGOT`, `COAL` и т.д. Полный список: [Bukkit Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).

- `price` — монет за одну единицу
- `points` — очков прокачки за одну единицу
- `name` — опционально, название в GUI (поддерживает цветовые коды)

Предметы можно добавлять вручную, через GUI-редактор `/rseller items`, или генерировать массово командой `/rseller generate`.

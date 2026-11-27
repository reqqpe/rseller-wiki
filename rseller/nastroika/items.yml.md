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

**settings-check** — по каким признакам предмет в инвентаре сравнивается с записью в конфиге. Если `enchants: true`, зачарованный алмаз не будет считаться тем же ч��о чистый. `nbt-tags` требует установленного NBTAPI.

**items** — список предметов. Ключ — Material-имя из Bukkit: `DIAMOND`, `IRON_INGOT`, `COAL` и т.д. Полный список: [Bukkit Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).

- `price` — монет за одну единицу. `0` — предмет принимается, но монет не даёт
- `points` — очков прокачки за одну единицу. `0` — очков не даёт
- `name` — опционально, название в GUI (поддерживает цветовые коды)

Предмет с `price: 0` и `points: 0` всё равно будет принят скупщиком, просто ничего не даст — если это не нужно, просто не добавляй его в конфиг.

Предметы можно добавлять вручную, через GUI-редактор `/rseller items`, или генерировать массово командой `/rseller generate`.

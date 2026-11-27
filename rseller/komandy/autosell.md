# /autosell

Управление авто-скупкой предметов.

**Алиас:** `/autos`

**Пермишены:**
- `rseller.autosell.command` — использование команды (по умолчанию: true)
- `rseller.autosell.command.other` — управление авто-скупкой других игроков (по умолчанию: op)

---

## /autosell item \<id> [игрок]

Переключает авто-скупку конкретного предмета — включает если выключена, выключает если включена.

`id` — Material-имя предмета из `items.yml`, например `DIAMOND`, `COAL`.

Если указан `[игрок]` — переключает для него. Требует `rseller.autosell.command.other`.

```
/autosell item DIAMOND
/autosell item COAL Steve
```

---

## /autosell category \<id> [игрок]

Переключает авто-скупку для всей категории целиком. Если хотя бы один предмет в категории выключен — включает все. Если все включены — выключает все.

`id` — id категории из `config.yml` (секция `autosell.categories`).

Если указан `[игрок]` — переключает для него. Требует `rseller.autosell.command.other`.

```
/autosell category example
/autosell category all Steve
```

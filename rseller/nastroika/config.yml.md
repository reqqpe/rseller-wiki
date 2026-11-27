# config.yml

```yml
sell-command: "mainGUI" # mainGUI, allSellGUI, autoSellGUI

metrics: true
update-check: true

economy:
  type: VAULT # VAULT, COINSENGINE или PLAYERPOINTS
  coinsengine:
    currency-name: money

autosell:
  enable: true
  settings:
    type: pickup # pickup или task
    sell-inventory: false
    task-delay: 5
  type-list: false # false - чёрный список, true - белый список
  worlds-list:
    - spawn
  start_category: example
  categories:
    all:
      name: "Все предметы"
      items:
        - all
    example:
      name: "Ресурсы"
      items:
        - COAL
        - LAPIS_LAZULI
        - IRON_INGOT
        - GOLD_INGOT
        - DIAMOND
        - EMERALD
        - NETHERITE_INGOT

numbers_format:
  placeholders:
    points: "%.2f~"
    points_needed: "%.2f~"
    multiplier_points: "%.2f~"
    multiplier_coins: "%.2f~"
    points_fornextlevel: "%.2f~"
  mainGUI:
    sell_price: "%.2f~"
    sell_points: "%.2f~"
  autoSellGUI:
    sell_price: "%.2f~"
    sell_points: "%.2f~"
  messages:
    points: "%.2f~"
    coins: "%.2f~"

boosters:
  donate:
    coin-multiplier: 2.0
    point-multiplier: 2.0
  booster-coin:
    coin-multiplier: 1.5
  booster-point:
    point-multiplier: 1.5

sounds:
  sell: "ENTITY_EXPERIENCE_ORB_PICKUP"
  sell-volume: 1.0
  sell-pitch: 1.0
  autosell: "ENTITY_EXPERIENCE_ORB_PICKUP"
  autosell-volume: 1.0
  autosell-pitch: 1.2
  no-sell: "BLOCK_NOTE_BLOCK_BASS"
  no-sell-volume: 1.0
  no-sell-pitch: 1.0
```

## Разбор параметров

### sell-command

Какое меню открывается командой `/sell`. Возможные значения: `mainGUI`, `allSellGUI`, `autoSellGUI` — соответствуют файлам GUI в папке плагина.

### economy

`type` — выберите один из: `VAULT`, `COINSENGINE`, `PLAYERPOINTS`.

Для CoinsEngine нужно дополнительно указать `currency-name` — название валюты, которая зарегистрирована в плагине.

### autosell

`enable` — включает или отключает авто-скупку. Изменение этого параметра применяется только после перезагрузки сервера.

`settings.type`:
- `pickup` — предмет продаётся в момент, когда игрок его подбирает
- `task` — инвентарь каждого игрока проверяется с заданным интервалом

`sell-inventory` — работает только при `type: pickup`. Если `true`, при подборе продаётся весь инвентарь, если `false` — только подобранный предмет.

`task-delay` — интервал в секундах для режима `task`.

`type-list` / `worlds-list` — управление тем, в каких мирах работает авто-скупка. При `type-list: false` список является чёрным (авто-скупка работает везде, кроме указанных миров), при `true` — белым.

`start_category` — id категории, которая открывается в GUI авто-скупки по умолчанию.

`categories` — список категорий предметов для GUI авто-скупки. Каждая категория имеет отображаемое `name` и список `items` (Material-имена или ключевое слово `all` для всех предметов).

### numbers_format

Формат отображения чисел в GUI и сообщениях. Используется шаблон в стиле `printf`:
- `%.2f` — два знака после запятой (`20.00`)
- `%.2f~` — два знака, но лишние нули убираются (`20`, `20.1`)

Секции: `placeholders` (плейсхолдеры PlaceholderAPI), `mainGUI`, `autoSellGUI`, `messages`.

### boosters

Бустеры по пермишенам. Ключ — суффикс пермишена `rseller.booster.<key>`. Можно указывать `coin-multiplier`, `point-multiplier` или оба сразу. Если параметр не указан, считается равным `1.0`.

Пример: игрок с пермишеном `rseller.booster.donate` получит ×2 к монетам и очкам.

Важно: если ключ содержит точку (например `donate.vip`), YAML воспримет это как вложенную структуру — так делать не следует.

### sounds

Звуки при событиях. Значения берутся из [Bukkit Sound](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html). Пустая строка (`""`) отключает звук.

- `sell` — успешная продажа через меню
- `autosell` — успешная авто-скупка
- `no-sell` — нечего продавать

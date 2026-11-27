# config.yml

```yml
sell-command: "mainGUI" # mainGUI, allSellGUI, autoSellGUI

metrics: true
update-check: true

economy:
  type: VAULT # VAULT, COINSENGINE или PLAYERPOINTS
  coinsengine:
    currency-name: money

registered-menus: # Название файла без .yml
  - mainGUI

autosell:
  enable: true # Работает только после перезагрузки сервера
  message-settings:
    type: sell # sell — сообщение при каждой продаже, task — сводка раз в N секунд
    send-type: message # message или actionbar
    task-delay: 5 # в секундах, работает только если type: task
  settings:
    type: pickup # pickup — при подборе предмета, task — по таймеру
    sell-inventory: false # true — продаёт весь инвентарь, false — только подобранный (только для pickup)
    task-delay: 5 # в секундах, работает только если type: task
  type-list: false # false — чёрный список миров, true — белый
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
  # %.Nf — N знаков после запятой
  # ~ в конце убирает лишние нули: 20.00 -> 20, 20.10 -> 20.1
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

---

**sell-command** — какое меню открывает `/sell`. Варианты: `mainGUI`, `allSellGUI`, `autoSellGUI`.

**economy.type** — `VAULT`, `COINSENGINE` или `PLAYERPOINTS`. Для CoinsEngine нужно указать `currency-name` — название валюты из плагина.

**registered-menus** — список GUI-файлов, которые плагин загружает. Если добавишь кастомное меню — впиши сюда его название без `.yml`.

**autosell.enable** — включает/выключает авто-скупку. Изменение применяется только после перезапуска сервера.

**autosell.message-settings** — как отправлять сообщение о продаже:
- `type: sell` — сообщение при каждой продаже
- `type: task` — суммарное сообщение раз в `task-delay` секунд
- `send-type` — `message` (в чат) или `actionbar`

**autosell.settings.type** — режим работы авто-скупки:
- `pickup` — срабатывает при подборе предмета
- `task` — проверяет инвентарь каждого игрока каждые `task-delay` секунд

**autosell.settings.sell-inventory** — только для `pickup`. При `true` при подборе продаётся весь инвентарь, при `false` — только подобранный предмет.

**worlds-list / type-list** — список миров. `type-list: false` — чёрный список (работает везде кроме указанных), `true` — белый (только в указанных).

**autosell.categories** — категории предметов в GUI авто-скупки. Ключевое слово `all` в списке `items` добавляет все предметы из `items.yml`.

**numbers_format** — формат чисел в GUI и сообщениях. `%.2f~` выведет `20` вместо `20.00` и `20.5` вместо `20.50`.

**sounds** — звуки на события. Пустая строка `""` отключает звук. Список звуков: [Bukkit Sound](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html).

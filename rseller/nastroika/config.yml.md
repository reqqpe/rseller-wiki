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
  enable: true # Изменение работает только после перезапуска сервера
  message-settings: # Изменение работает только после перезапуска сервера
    type: sell # sell — сообщение при каждой продаже, task — сводка раз в N секунд
    send-type: message # message или actionbar
    task-delay: 5 # в секундах, только если type: task
  settings: # Изменение работает только после перезапуска сервера
    type: pickup # pickup — при подборе предмета, task — по таймеру
    sell-inventory: false # true — весь инвентарь, false — только подобранный (только для pickup)
    task-delay: 5 # в секундах, только если type: task
  type-list: false # false — чёрный список миров, true — белый список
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
  # Формат: %.Nf, где N — знаков после запятой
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

**economy.type** — `VAULT`, `COINSENGINE` или `PLAYERPOINTS`. Для CoinsEngine нужно дополнительно указать `currency-name` — название валюты из плагина.

**registered-menus** — список кастомных GUI-файлов которые плагин загружает при старте. Каждое имя — это название файла без `.yml` из папки `GUI/`. Подробнее про создание и настройку меню — [Работа с меню](rabota-s-menyushkami.md).

**autosell.enable** — включает или выключает всю систему авто-скупки. Параметры `enable`, `message-settings` и `settings.type` применяются только после перезапуска сервера.

**autosell.message-settings** — как отправлять сообщение о продаже:
- `type: sell` — отправляется при каждой продаже, используется `auto-sell` из `messages.yml`
- `type: task` — суммарное сообщение раз в `task-delay` секунд, используется `auto-sell-task` из `messages.yml`
- `send-type: message` — в чат, `send-type: actionbar` — над хотбаром

**autosell.settings.type** — режим работы авто-скупки:
- `pickup` — срабатывает при подборе предмета
- `task` — проверяет инвентарь каждого игрока каждые `task-delay` секунд

**autosell.settings.sell-inventory** — только для `type: pickup`. При `true` при подборе продаётся весь инвентарь, при `false` — только подобранный предмет.

**autosell.type-list / worlds-list** — `type-list: false` — чёрный список (авто-скупка работает везде кроме указанных миров), `type-list: true` — белый (только в указанных).

**autosell.start_category** — id категории которая открывается по умолчанию при первом открытии `autoSellGUI`. Должна совпадать с одним из ключей в `categories`.

**autosell.categories** — категории предметов в GUI авто-скупки. `name` — отображаемое название. В списке `items` можно указывать Material-имена из `items.yml` или ключевое слово `all` — тогда в категорию попадут все предметы.

**numbers_format** — формат отображения чисел. Применяется в `placeholders` (PlaceholderAPI), `mainGUI`, `autoSellGUI` и `messages`. `%.2f~` выведет `20` вместо `20.00` и `20.5` вместо `20.50`.

**sounds** — звуки на события продажи. Пустая строка `""` отключает звук. Список: [Bukkit Sound](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html):
- `sell` — успешная продажа через меню
- `autosell` — успешная авто-скупка
- `no-sell` — нечего продавать

Бустеры по пермишенам находятся в отдельном файле `boosters.yml`.

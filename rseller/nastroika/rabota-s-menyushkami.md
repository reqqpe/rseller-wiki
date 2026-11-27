---
icon: message
---

# Работа с меню

## Структура предмета в GUI

```yml
items:
  my_button:
    material: EMERALD
    slot: 10
    name: "&aКнопка"
    lore:
      - "&7Описание"
    amount: 1
    model-data: -1
    update: false
    item-flags:
      - HIDE_ENCHANTS
    enchants:
      sharpness: 1
    left_click_actions:
      - "[text] &aЛевый клик"
    right_click_actions:
      - "[text] &aПравый клик"
    left_shift_click_actions:
      - "[text] &aShift + ЛКМ"
    right_shift_click_actions:
      - "[text] &aShift + ПКМ"
    click_actions:
      - "[text] &aЛюбой клик"
```

**Параметры:**

`material` — материал предмета. Принимает:
- стандартное имя: `DIAMOND`, `GRAY_STAINED_GLASS_PANE`
- скин головы: `basehead-<base64>`

`slot` — один слот. Если нужно несколько слотов, используй `slots` вместо `slot`:
```yml
slots:
  - 0-8      # диапазон
  - 18
  - 20-22
```

`amount` — количество предметов, от 1 до 63.

`model-data` — custom model data. `-1` или отсутствие параметра — не применяется.

`update: true` — предмет будет обновляться с интервалом из `update_interval` (в тиках). Используется для отображения актуальных плейсхолдеров.

`item-flags` — список флагов. Возможные значения: `HIDE_ENCHANTS`, `HIDE_ATTRIBUTES`, `HIDE_UNBREAKABLE`, `HIDE_DESTROYS`, `HIDE_PLACED_ON`, `HIDE_POTION_EFFECTS`.

`enchants` — зачарования. Ключ — id зачарования (minecraft namespace), значение — уровень:
```yml
enchants:
  sharpness: 1
  unbreaking: 3
```

---

## Требования (requaments)

Перед выполнением действий можно проверить условие. Если оно не выполнено — выполнятся `deny_actions`.

```yml
items:
  my_button:
    slot: 10
    material: EMERALD
    name: "&aКупить"
    click_requaments:
      check_level:
        syntax: "%rseller_level% >= 3"
        type: AUTO
        deny_actions:
          - "[text] &cВам нужен 3 уровень!"
    left_click_actions:
      - "[text] &aПокупка!"
```

Можно задать требования отдельно для конкретного типа клика: `left_click_requaments`, `right_click_requaments`.

Секций с требованиями может быть несколько — все проверяются, при первом провале выполняются `deny_actions` и клик останавливается.

**`syntax`** — выражение вида `левая_часть оператор правая_часть`. Поддерживает плейсхолдеры PlaceholderAPI.

Операторы: `==`, `!=`, `>`, `<`, `>=`, `<=`

**`type`**:
- `AUTO` — автоопределение (числа сравниваются как числа, строки как строки)
- `INTEGER` — принудительно числовое сравнение
- `STRING` — принудительно строковое сравнение

Примеры:
```yml
syntax: "%rseller_level% >= 5"
syntax: "%player_name% == Steve"
syntax: "%rseller_points% > 100"
```

---

## Действия (actions)

Выполняются последовательно сверху вниз.

### `[text] <сообщение>`
Отправляет сообщение игроку. Поддерживает цвета и PlaceholderAPI.
```yml
- "[text] &#54F45FПродажа прошла успешно"
```

### `[close]`
Закрывает текущее меню.
```yml
- "[close]"
```

### `[player] <команда>`
Выполняет команду от имени игрока. Без `/` в начале.
```yml
- "[player] warp shop"
```

### `[console] <команда>`
Выполняет команду от консоли. Поддерживает PlaceholderAPI.
```yml
- "[console] give %player_name% diamond 1"
```

### `[opengui] <id>`
Открывает меню по id. Доступные: `mainGUI`, `autoSellGUI`, `allSellGUI`.
```yml
- "[opengui] autoSellGUI"
```

### `[sound] <звук>;<громкость>;<питч>`
Воспроизводит звук игроку. Громкость и питч опциональны.
```yml
- "[sound] ENTITY_EXPERIENCE_ORB_PICKUP;1.0;1.0"
```
Список звуков: [Bukkit Sound](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)

### `[sell]`
Без аргументов — продаёт предметы из `special-slots` меню. Работает только в `allSellGUI`, где игрок физически кладёт предметы в слоты.
```yml
- "[sell]"
```

### `[sell] <id>;<количество>`
Продаёт конкретный предмет из инвентаря игрока. Работает в любом меню.
```yml
- "[sell] DIAMOND;all"
- "[sell] COAL;64"
```
`all` продаёт всё количество предмета что есть в инвентаре.

### `[next_page]` / `[prev_page]`
Переключение страниц. Только в `autoSellGUI`.
```yml
- "[next_page]"
- "[prev_page]"
```

### `[switch_category] <±N>`
Переключает категорию на N позиций вперёд или назад. Только в `autoSellGUI`.
```yml
- "[switch_category] +1"
- "[switch_category] -1"
```

### `[set_category] <id>`
Устанавливает конкретную категорию по её id из `config.yml`. Только в `autoSellGUI`.
```yml
- "[set_category] example"
```

### `[toggle_autosell_category]`
Переключает авто-скупку для текущей открытой категории целиком. Только в `autoSellGUI`.
```yml
- "[toggle_autosell_category]"
```

### `[toggle_autosell_message]`
Переключает отправку сообщений об авто-скупке для игрока. Только в `autoSellGUI`.
```yml
- "[toggle_autosell_message]"
```

---

## Плейсхолдеры в GUI

Помимо PlaceholderAPI, в GUI-конфигах доступны встроенные плейсхолдеры:

**В `autoSellGUI`:**

| Плейсхолдер | Описание |
| --- | --- |
| `{current_category}` | Название текущей категории |
| `{category_index:-1}` | Название категории на N позиций от текущей |
| `{state_autosell_category}` | Состояние авто-скупки текущей категории |
| `{state_autosell_message}` | Состояние отправки сообщений авто-скупки |

**В предметах авто-скупки (`autosell_item`):**

| Плейсхолдер | Описание |
| --- | --- |
| `{item_name}` | Название предмета |
| `{state_autosell}` | Состояние авто-скупки этого предмета |
| `{sell_price}` | Цена за единицу |
| `{sell_points}` | Очки за единицу |

**В `allSellGUI` (кнопка продажи):**

| Плейсхолдер | Описание |
| --- | --- |
| `{sell_price}` | Итоговая сумма за предметы в слотах |
| `{sell_points}` | Итоговые очки за предметы в слотах |

---

## autosell_item

Секция в `autoSellGUI.yml` — шаблон для предметов авто-скупки, которые заполняют `special-slots`.

```yml
autosell_item:
  name: "&f{item_name}"
  autosell-enchanted: true
  lore:
    - ""
    - "&#54A0F4▶ Статус: &f{state_autosell}"
    - "&#54A0F4* Цена: &a{sell_price}"
    - "&#54A0F4* Очки: &b{sell_points}"
    - ""
    - "&fНажмите чтобы переключить"
```

`autosell-enchanted: true` — предметы с включённой авто-скупкой будут мерцать (enchant glow).

---

## special-slots

Слоты для динамического контента — предметов авто-скупки в `autoSellGUI` или слотов для продажи в `allSellGUI`. Задаются диапазонами или отдельными числами:

```yml
special-slots:
  - 10-16
  - 19-25
  - 28-34
```

Обычные предметы из секции `items` не могут занять эти слоты — будет предупреждение в консоли.

---
icon: message
---

# Работа с меню

Все меню конфигурируются через yaml-файлы в папке `plugins/rSeller/GUI/`.

Меню делятся на две группы:

**Игровые** — видят все игроки:
- `mainGUI` — выбор режима продажи
- `allSellGUI` — универсальный скупщик, кидаешь предметы в слоты
- `autoSellGUI` — управление авто-скупкой

**Технические** — только для администраторов (`rseller.admin`):
- `itemListGUI` — список предметов из `items.yml`
- `itemEditGUI` — редактор конкретного предмета
- `sellLogGUI` — просмотр логов продаж

Подробнее по каждому меню — в подразделах.

---

## Кастомные меню

Помимо встроенных, можно добавить собственные меню. Плагин загружает их через `registered-menus` в `config.yml`:

```yml
registered-menus:
  - mainGUI
  - myCustomMenu
```

Для каждого имени из списка плагин ищет файл `GUI/<name>.yml`. Если файла нет — ошибка в консоли. Кастомное меню поддерживает всю ту же структуру что и встроенные, кроме специфичных акшенов (`[sell]`, `[switch_category]` и т.д.) — в нём работают только универсальные.

После добавления нового меню — обнови `registered-menus` и выполни `/rseller reload guis`.

**Пример готового кастомного меню** (`GUI/myShop.yml`):

```yml
title: "&8Магазин"
size: 27

items:
  sell_diamond:
    material: DIAMOND
    slot: 11
    name: "&bПродать алмазы"
    lore:
      - ""
      - "&7Продаёт все алмазы из инвентаря"
      - "&7Текущая цена: &a%rseller_multiplier_coins%x"
      - ""
    left_click_actions:
      - "[sell] DIAMOND;all"
      - "[text] &#54F45FАлмазы проданы"
    click_requaments:
      has_diamond:
        syntax: "%player_item_in_hand% == DIAMOND"
        type: STRING
        deny_actions:
          - "[text] &cАлмазов нет"

  sell_iron:
    material: IRON_INGOT
    slot: 13
    name: "&7Продать железо"
    lore:
      - ""
      - "&7Продаёт всё железо из инвентаря"
      - ""
    left_click_actions:
      - "[sell] IRON_INGOT;all"

  close:
    material: BARRIER
    slot: 15
    name: "&cЗакрыть"
    left_click_actions:
      - "[close]"

  decorate:
    material: GRAY_STAINED_GLASS_PANE
    name: ""
    slots:
      - 0-10
      - 12-12
      - 14-14
      - 16-26
```

---

## Полный синтаксис файла меню

```yml
title: "&8Название меню"
size: 54
update_interval: 40

special-slots:
  - 0-44

autosell_item:          # только autoSellGUI
  name: "&f{item_name}"
  autosell-enchanted: true
  lore:
    - "{state_autosell}"

log_item:               # только sellLogGUI
  fallback-material: PAPER
  name: "&e{item_id} &7x{amount}"
  lore:
    - "{player}"

items:
  my_item:
    material: EMERALD
    slot: 10
    slots:
      - 0-8
      - 18
    name: "&aНазвание"
    lore:
      - "&7Описание"
    amount: 1
    model-data: -1
    update: false
    item-flags:
      - HIDE_ENCHANTS
    enchants:
      sharpness: 1
    click_actions:
      - "[text] любой клик"
    left_click_actions:
      - "[text] левый клик"
    right_click_actions:
      - "[text] правый клик"
    left_shift_click_actions:
      - "[text] shift + лкм"
    right_shift_click_actions:
      - "[text] shift + пкм"
    click_requaments:
      имя_проверки:
        syntax: "%rseller_level% >= 3"
        type: AUTO
        deny_actions:
          - "[text] &cНедостаточно уровня"
    left_click_requaments:
      имя_проверки:
        syntax: "%rseller_points% > 0"
        type: AUTO
        deny_actions:
          - "[text] &cНет очков"
```

---

## Параметры предмета

**`material`** — материал. Принимает:
- стандартное имя: `DIAMOND`, `GRAY_STAINED_GLASS_PANE`
- скин головы: `basehead-<base64>`

**`slot`** — один слот (0–53 для size 54).

**`slots`** — несколько слотов. Принимает числа и диапазоны:
```yml
slots:
  - 0-8
  - 18
  - 20-22
```

`slot` и `slots` взаимоисключающие — используй что-то одно.

**`amount`** — количество, 1–63.

**`model-data`** — custom model data. `-1` или отсутствие параметра — не применяется.

**`update: true`** — предмет обновляется с интервалом из `update_interval` (тики). Нужно если в `name`/`lore` есть плейсхолдеры которые меняются в реальном времени.

**`item-flags`** — скрывает атрибуты предмета. Доступные значения:
`HIDE_ENCHANTS`, `HIDE_ATTRIBUTES`, `HIDE_UNBREAKABLE`, `HIDE_DESTROYS`, `HIDE_PLACED_ON`, `HIDE_POTION_EFFECTS`

**`enchants`** — зачарования. Ключ — minecraft-id, значение — уровень:
```yml
enchants:
  sharpness: 1
  unbreaking: 3
```

---

## Требования (requaments)

Перед выполнением действий можно проверить условие. Если не выполнено — выполняются `deny_actions`, основные действия не запускаются.

```yml
click_requaments:
  check_level:
    syntax: "%rseller_level% >= 3"
    type: AUTO
    deny_actions:
      - "[text] &cВам нужен 3 уровень!"
```

Версии:
- `click_requaments` — для любого типа клика
- `left_click_requaments` — только для ЛКМ
- `right_click_requaments` — только для ПКМ

Секций можно добавить сколько угодно — все проверяются, при первом провале останавливается.

**`syntax`** — выражение `левая_часть оператор правая_часть`. Поддерживает PlaceholderAPI. Операторы: `==`, `!=`, `>`, `<`, `>=`, `<=`.

**`type`**:
- `AUTO` — числа как числа, строки как строки
- `INTEGER` — принудительно числа
- `STRING` — принудительно строки

---

## Действия (actions)

Выполняются сверху вниз последовательно.

### Универсальные — работают в любом меню

| Акшен | Описание |
| --- | --- |
| `[text] <сообщение>` | Отправить сообщение игроку. Поддерживает цвета и PlaceholderAPI |
| `[close]` | Закрыть меню |
| `[player] <команда>` | Выполнить команду от имени игрока, без `/` |
| `[console] <команда>` | Выполнить команду от консоли |
| `[opengui] <id>` | Открыть меню по id |
| `[sound] <звук>;<громкость>;<питч>` | Воспроизвести звук. Громкость и питч опциональны |
| `[sell] <id>;<количество>` | Продать предмет из инвентаря игрока. `all` — всё что есть |

### Только `allSellGUI`

| Акшен | Описание |
| --- | --- |
| `[sell]` | Продать предметы которые игрок положил в `special-slots` |

### Только `autoSellGUI`

| Акшен | Описание |
| --- | --- |
| `[next_page]` | Следующая страница |
| `[prev_page]` | Предыдущая страница |
| `[switch_category] <±N>` | Переключить категорию на N позиций вперёд или назад |
| `[set_category] <id>` | Установить конкретную категорию |
| `[toggle_autosell_category]` | Переключить авто-скупку для текущей категории целиком |
| `[toggle_autosell_message]` | Переключить отправку сообщений авто-скупки |

### Только `sellLogGUI`

| Акшен | Описание |
| --- | --- |
| `[next_page]` | Следующая страница |
| `[prev_page]` | Предыдущая страница |
| `[toggle_sort]` | Переключить поле сортировки: date → coins → points → amount |
| `[toggle_order]` | Переключить порядок: desc ↔ asc |

### Только `itemListGUI`

| Акшен | Описание |
| --- | --- |
| `[next_page]` | Следующая страница |
| `[prev_page]` | Предыдущая страница |
| `[add_item]` | Добавить предмет из руки в `items.yml` через чат-диалог |

### Только `itemEditGUI`

| Акшен | Описание |
| --- | --- |
| `[price] <±N>` | Изменить цену на N. Например `[price] +10`, `[price] -1` |
| `[points] <±N>` | Изменить очки на N. Например `[points] +0.1` |
| `[price_input]` | Ввести цену вручную через чат |
| `[points_input]` | Ввести очки вручную через чат |
| `[save]` | Сохранить изменения в `items.yml` |
| `[delete]` | Удалить предмет из `items.yml` |
| `[back]` | Вернуться в `itemListGUI` |

---

## special-slots

Слоты для динамического контента. В `autoSellGUI` — предметы авто-скупки, в `allSellGUI` — слоты куда игрок кладёт предметы для продажи, в `itemListGUI` и `sellLogGUI` — слоты для записей.

Обычные предметы из секции `items` занять эти слоты не могут — будет предупреждение в консоли.

```yml
special-slots:
  - 10-16
  - 19-25
  - 28-34
```

---

## Встроенные плейсхолдеры

Помимо PlaceholderAPI, в GUI-конфигах доступны встроенные переменные.

**`autoSellGUI` — в обычных предметах:**

| Плейсхолдер | Описание |
| --- | --- |
| `{current_category}` | Название текущей категории |
| `{category_index:N}` | Название категории на N позиций от текущей. `{category_index:0}` — текущая, `{category_index:+1}` — следующая, `{category_index:-1}` — предыдущая |
| `{state_autosell_category}` | Состояние авто-скупки текущей категории |
| `{state_autosell_message}` | Состояние отправки сообщений авто-скупки |

**`autoSellGUI` — в секции `autosell_item`:**

| Плейсхолдер | Описание |
| --- | --- |
| `{item_name}` | Название предмета |
| `{state_autosell}` | Состояние авто-скупки этого предмета |
| `{sell_price}` | Цена за единицу |
| `{sell_points}` | Очки за единицу |

**`allSellGUI` — в предметах с `update: true`:**

| Плейсхолдер | Описание |
| --- | --- |
| `{sell_price}` | Итоговая сумма за предметы в слотах |
| `{sell_points}` | Итоговые очки за предметы в слотах |

**`sellLogGUI` — в `log_item`:**

| Плейсхолдер | Описание |
| --- | --- |
| `{item_id}` | ID предмета |
| `{amount}` | Количество |
| `{player}` | Ник игрока |
| `{coins}` | Монеты |
| `{points}` | Очки |
| `{source}` | Источник продажи (`GUI`, `AUTOSELL`, `MENU_ACTION`) |
| `{date}` | Дата и время |
| `{level}` | Уровень игрока на момент продажи |
| `{coin_booster}` | Бустер монет на момент продажи |
| `{point_booster}` | Бустер очков на момент продажи |
| `{world}` | Мир |

**`sellLogGUI` — в обычных предметах:**

| Плейсхолдер | Описание |
| --- | --- |
| `{page}` | Текущая страница |
| `{total}` | Всего страниц |
| `{total_entries}` | Всего записей |
| `{filter_from}` | Фильтр «от» |
| `{filter_to}` | Фильтр «до» |
| `{sort_field}` | Текущее поле сортировки |
| `{sort_order}` | Текущий порядок сортировки |

**`itemListGUI` — в обычных предметах:**

| Плейсхолдер | Описание |
| --- | --- |
| `{page}` | Текущая страница |
| `{total_pages}` | Всего страниц |
| `{total_items}` | Всего предметов |

**`itemEditGUI` — в обычных предметах:**

| Плейсхолдер | Описание |
| --- | --- |
| `{item_id}` | ID предмета |
| `{item_name}` | Название предмета |
| `{item_material}` | Материал |
| `{item_price}` | Текущая цена |
| `{item_points}` | Текущие очки |

---

## autosell_item

Секция только в `autoSellGUI.yml`. Шаблон для предметов авто-скупки которые заполняют `special-slots`.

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

`autosell-enchanted: true` — предметы с включённой авто-скупкой будут мерцать.

---

## log_item

Секция только в `sellLogGUI.yml`. Шаблон для одной записи лога.

```yml
log_item:
  fallback-material: PAPER
  name: "&e{item_id} &7x{amount}"
  lore:
    - ""
    - "&#54A0F4* &fИгрок: &e{player}"
    - "&#54A0F4* &fМонет: &a+{coins}"
    - "&#54A0F4* &fОчков: &b+{points}"
    - "&#54A0F4* &fИсточник: &f{source}"
    - "&#54A0F4* &fДата: &f{date}"
```

`fallback-material` — материал если `item_id` не является валидным Bukkit Material.

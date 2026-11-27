---
icon: message
---

# Действия в GUI-кнопках

Действия указываются в YAML-конфигах GUI в поле `actions` (или аналогичном, в зависимости от структуры файла). Каждое действие — строка, начинающаяся с тега в квадратных скобках.

## Список действий

| Действие | Описание | Где доступно |
|---|---|---|
| `[console] <команда>` | Выполнить команду от имени консоли | Все меню |
| `[player] <команда>` | Выполнить команду от имени игрока | Все меню |
| `[text] <текст>` | Отправить текст игроку | Все меню |
| `[opengui] <id>` | Открыть меню по id | Все меню |
| `[close]` | Закрыть текущее меню | Все меню |
| `[sell]` | Продать предметы из слотов GUI | Только mainGUI |
| `[next_page]` | Следующая страница | Только autoSellGUI |
| `[prev_page]` | Предыдущая страница | Только autoSellGUI |
| `[switch_category] +1` | Переключить на следующую категорию | Только autoSellGUI |
| `[switch_category] -1` | Переключить на предыдущую категорию | Только autoSellGUI |
| `[set_category] <id>` | Установить конкретную категорию | Только autoSellGUI |

Для `[opengui]` доступные id: `mainGUI`, `autoSellGUI`, `allSellGUI`. Это внутренняя система плагина, не DeluxeMenus.

## Пример в конфиге GUI

```yml
items:
  close-button:
    slot: 49
    material: BARRIER
    name: "&cЗакрыть"
    actions:
      - "[close]"

  autosell-button:
    slot: 45
    material: HOPPER
    name: "&aАвто-скупка"
    actions:
      - "[opengui] autoSellGUI"

  sell-button:
    slot: 48
    material: EMERALD
    name: "&aПродать"
    actions:
      - "[sell]"
      - "[text] &aПредметы проданы"
```

Несколько действий на одной кнопке выполняются последовательно сверху вниз.

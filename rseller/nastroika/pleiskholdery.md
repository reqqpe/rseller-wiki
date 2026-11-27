---
icon: utility-pole-double
---

# Плейсхолдеры

Требует PlaceholderAPI.

| Плейсхолдер | Описание |
| --- | --- |
| `%rseller_level%` | Уровень игрока |
| `%rseller_points%` | Очки прокачки |
| `%rseller_multiplier_points%` | Итоговый множитель очков |
| `%rseller_multiplier_coins%` | Итоговый множитель монет |
| `%rseller_points_needed%` | Очков нужно для следующего уровня |
| `%rseller_points_fornextlevel%` | Сколько ещё осталось набрать |
| `%rseller_autosell_state%` | Состояние авто-скупки игрока (вкл/выкл) |
| `%rseller_autosell_category_<id>%` | Состояние категории, например `%rseller_autosell_category_example%` |
| `%rseller_autosell_item_<id>%` | Состояние конкретного предмета, например `%rseller_autosell_item_DIAMOND%` |

Текст для состояния вкл/выкл берётся из `autosell-enable` и `autosell-disable` в `messages.yml`.

Формат чисел в плейсхолдерах настраивается в `numbers_format.placeholders` в `config.yml`.

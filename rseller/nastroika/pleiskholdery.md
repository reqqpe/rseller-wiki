---
icon: utility-pole-double
---

# Плейсхолдеры

Требуется установленный PlaceholderAPI.

## Общие

| Плейсхолдер | Описание |
|---|---|
| `%rseller_level%` | Текущий уровень игрока |
| `%rseller_points%` | Количество очков прокачки |
| `%rseller_multiplier_points%` | Итоговый множитель очков (уровень + бустеры) |
| `%rseller_multiplier_coins%` | Итоговый множитель монет (уровень + бустеры) |
| `%rseller_points_needed%` | Сколько очков требуется для следующего уровня |
| `%rseller_points_fornextlevel%` | Сколько ещё осталось набрать до следующего уровня |

## Авто-скупка

| Плейсхолдер | Описание |
|---|---|
| `%rseller_autosell_state%` | Состояние авто-скупки (вкл/выкл) |
| `%rseller_autosell_category_<id>%` | Состояние авто-скупки категории, например `%rseller_autosell_category_ores%` |
| `%rseller_autosell_item_<id>%` | Состояние авто-скупки конкретного предмета, например `%rseller_autosell_item_DIAMOND%` |

В `<id>` подставляется id категории или Material-имя предмета из `items.yml`.

## Формат чисел

Формат отображения плейсхолдеров настраивается в `config.yml` в секции `numbers_format.placeholders` — там можно задать точность и поведение лишних нулей отдельно для каждого значения.

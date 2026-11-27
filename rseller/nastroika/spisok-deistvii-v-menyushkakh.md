---
icon: message
---

# Действия в GUI-кнопках

Указываются в поле `actions` в конфигах GUI. Каждая строка — одно действие, выполняются сверху вниз.

| Действие | Описание | Где работает |
| --- | --- | --- |
| `[console] <команда>` | Команда от консоли | Везде |
| `[player] <команда>` | Команда от игрока | Везде |
| `[text] <текст>` | Отправить текст игроку | Везде |
| `[opengui] <id>` | Открыть меню | Везде |
| `[close]` | Закрыть меню | Везде |
| `[sell]` | Продать предметы из слотов | Только mainGUI |
| `[next_page]` | Следующая страница | Только autoSellGUI |
| `[prev_page]` | Предыдущая страница | Только autoSellGUI |
| `[switch_category] +1` | Следующая категория | Только autoSellGUI |
| `[switch_category] -1` | Предыдущая категория | Только autoSellGUI |
| `[set_category] <id>` | Установить категорию | Только autoSellGUI |

Для `[opengui]` доступные id: `mainGUI`, `autoSellGUI`, `allSellGUI`. Это внутренняя система плагина, не DeluxeMenus.

**Пример:**

```yml
items:
  sell-button:
    slot: 48
    material: EMERALD
    name: "&aПродать"
    actions:
      - "[sell]"
      - "[text] &#54F45FПредметы проданы"

  autosell-button:
    slot: 45
    material: HOPPER
    name: "&aАвто-скупка"
    actions:
      - "[opengui] autoSellGUI"
```

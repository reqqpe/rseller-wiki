# boosters.yml

Бустеры вынесены в отдельный файл. Здесь настраиваются пермишен-бустеры, режим их стакания и применение уровневых множителей.

```yml
boosters:

  levels:
    gui:
      apply: true
    menu_action:
      apply: true
    autosell:
      apply: true

  sell-sources:
    gui:
      stack-mode: true
    menu_action:
      stack-mode: true
    autosell:
      stack-mode: false

  permission-boosters:

    default:
      permission: rseller.booster.default
      coins: 1.0
      points: 1.0
      priority: 1
      source: all

    vip:
      permission: rseller.booster.vip
      coins: 1.5
      points: 1.3
      priority: 2
      source: all

    donate:
      permission: rseller.booster.donate
      coins: 2.0
      points: 1.8
      priority: 3
      source: all
```

**levels** — применять ли уровневые множители из `levels.yml` к каждому типу продажи. Типы: `gui` (кнопка продажи в allSellGUI), `menu_action` (акшен `[sell] id;amount`), `autosell`.

**sell-sources / stack-mode** — режим работы пермишен-бустеров:
- `true` — все активные бустеры складываются по формуле `1 + (b1-1) + (b2-1) + ...`
- `false` — берётся только один бустер с наибольшим `priority`

Пример со stack-mode: у игрока есть `vip` (coins: 1.5) и `donate` (coins: 2.0). При `stack-mode: true` итог будет `1 + (1.5-1) + (2.0-1) = 2.5`. При `stack-mode: false` возьмётся `donate` как более приоритетный — итог `2.0`.

**permission-boosters** — список бустеров:
- `permission` — право, которое активирует бустер
- `coins` / `points` — множители монет и очков
- `priority` — используется при `stack-mode: false`, чем выше число тем приоритетнее
- `source` — к каким типам продажи применяется. `all` — ко всем, либо конкретно: `gui`, `menu_action`, `autosell`

Если у игрока есть бустер с `source: gui` и бустер с `source: all`, при продаже через GUI оба будут учтены.

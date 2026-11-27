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

**levels** — применять ли уровневые множители из `levels.yml` к каждому типу продажи (`gui`, `menu_action`, `autosell`).

**sell-sources / stack-mode** — режим работы пермишен-бустеров:
- `true` — все активные бустеры складываются: `1 + (b1-1) + (b2-1) + ...`
- `false` — берётся только лучший по `priority`

**permission-boosters** — список бустеров. Параметры:
- `permission` — право, которое даёт бустер
- `coins` / `points` — множители
- `priority` — приоритет при `stack-mode: false`, чем выше число тем приоритетнее
- `source` — к каким типам продажи применяется: `all`, `gui`, `menu_action`, `autosell`

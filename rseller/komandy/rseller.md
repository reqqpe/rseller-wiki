# /rseller

Админ-команда плагина.

**Алиасы:** `/sa`, `/ba`, `/buyadmin`, `/selladmin`, `/rs`

**Пермишен:** `rseller.admin` (по умолчанию: op)

---

## /rseller reload

Полная перезагрузка: конфиги, предметы, GUI, экономика.

```
/rseller reload
```

Частичная перезагрузка:

```
/rseller reload config   — config.yml, messages.yml, levels.yml, boosters.yml
/rseller reload items    — items.yml
/rseller reload guis     — все GUI-файлы из папки GUI/
```

---

## /rseller points \<действие> \<кол-во> [игрок]

Управление очками прокачки игрока.

`действие`:
- `add` — добавить очки
- `remove` — отнять очки. Нельзя уйти в минус — если очков меньше чем снимается, команда не выполнится
- `set` — установить конкретное значение

`кол-во` — число, дробные значения поддерживаются (`10.5`). Отрицательные не принимаются.

`[игрок]` — ник онлайн-игрока. Если не указан — применяется к тому кто выполняет команду.

```
/rseller points add 100 Steve
/rseller points remove 50
/rseller points set 0 Steve
```

---

## /rseller items

Открывает GUI-редактор предметов (`itemListGUI`). Позволяет просматривать, редактировать цены и очки, добавлять и удалять предметы прямо в игре без правки `items.yml` вручную.

```
/rseller items
```

---

## /rseller logs

Открывает GUI с логами продаж (`sellLogGUI`). Требует включённого `logging-enabled: true` в `database.yml`.

```
/rseller logs
/rseller logs player:<ник>
/rseller logs player:me
/rseller logs from:<дд.мм.гггг> to:<дд.мм.гггг>
/rseller logs sort:<поле> order:<порядок>
```

Аргументы можно комбинировать в любом порядке:

| Аргумент | Описание |
| --- | --- |
| `player:<ник>` | Фильтр по игроку. `player:me` — текущий игрок |
| `from:<дд.мм.гггг>` | Показать записи начиная с этой даты |
| `to:<дд.мм.гггг>` | Показать записи до этой даты |
| `sort:<поле>` | Сортировка. Варианты: `date`, `coins`, `points`, `amount` |
| `order:<порядок>` | Порядок: `asc` (по возрастанию) или `desc` (по убыванию) |

```
/rseller logs player:Steve from:01.01.2025 to:31.01.2025 sort:coins order:desc
```

---

## /rseller generate

Массовая генерация предметов в `items.yml` по категории. Подробнее — на странице [Генерация предметов](../nastroika/konfig-pedmetov.md).

```
/rseller generate <категория> <minPrice> <maxPrice> [minPoints] [maxPoints] [round] [overwrite:true/false]
```

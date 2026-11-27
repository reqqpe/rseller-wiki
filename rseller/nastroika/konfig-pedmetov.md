---
icon: hammer
---

# Генерация предметов

`/rseller generate` массово добавляет предметы в `items.yml` по заданной категории. Удобно для первоначальной настройки.

```
/rseller generate <категория> <minPrice> <maxPrice> [minPoints] [maxPoints] [round] [overwrite:true/false]
```

**Категории:** `ores`, `ingots`, `gems`, `logs`, `planks`, `food`, `tools`, `weapons`, `armor`, `blocks`, `misc`

**Параметры:**

- `minPrice` / `maxPrice` — диапазон цен. Каждому предмету назначается случайное значение из этого диапазона
- `minPoints` / `maxPoints` — то же для очков. Если не указать, очки будут 0
- `round` — округлить до целых. Без этого флага цены округляются до 2 знаков
- `overwrite:true` — перезаписать предметы которые уже есть в конфиге. По умолчанию существующие не трогает

**Примеры:**

```
/rseller generate ores 10 100
/rseller generate ingots 50 500 1 10 round overwrite:true
/rseller generate food 1 20 0 2
```

После генерации предметы сразу появляются в `items.yml`. При необходимости можно подправить через `/rseller items` или вручную.

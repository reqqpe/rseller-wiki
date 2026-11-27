# levels.yml

Файл описывает систему уровней. Каждый уровень задаёт мультипликаторы наград и порог очков для его получения.

## Параметры уровня

```yml
1:
  coin-multiplier: 1.0
  point-multiplier: 1.0
  required-points: 0.0
```

- `coin-multiplier` — множитель монет при продаже
- `point-multiplier` — множитель очков при продаже
- `required-points` — сколько очков нужно набрать, чтобы получить этот уровень

## Пример

```yml
1:
  coin-multiplier: 1.0
  point-multiplier: 1.0
  required-points: 0.0
2:
  coin-multiplier: 1.1
  point-multiplier: 1.1
  required-points: 100.0
3:
  coin-multiplier: 1.2
  point-multiplier: 1.1
  required-points: 250.0
4:
  coin-multiplier: 1.3
  point-multiplier: 1.2
  required-points: 500.0
```

## Важные моменты

Уровни нумеруются начиная с 1 и должны идти без пропусков. Если между уровнями есть пробел (например, есть 3 и 5, но нет 4), плагин загрузит только уровни до пробела.

Количество уровней не ограничено — можно добавить столько, сколько нужно.

## Взаимодействие с бустерами по пермишенам

Бустер уровня и бустер по пермишену перемножаются. Если у игрока 3-й уровень (`coin-multiplier: 1.2`) и пермишен `rseller.booster.donate` (`coin-multiplier: 2.0`), итоговый множитель монет будет `1.2 × 2.0 = 2.4`.

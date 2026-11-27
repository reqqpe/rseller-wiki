# levels.yml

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

- `coin-multiplier` — множитель монет на этом уровне
- `point-multiplier` — множитель очков на этом уровне
- `required-points` — сколько очков нужно набрать чтобы получить уровень

Уровни нумеруются с 1 и должны идти без пропусков — если пропустить номер, плагин загрузит только уровни до пробела. Количество уровней не ограничено.

Множитель уровня и множитель бустера из `boosters.yml` складываются: `(coinLevel - 1) + (coinBooster - 1) + 1`. То есть уровень ×1.2 и бустер ×2.0 дадут итоговый ×2.2, а не ×2.4.

# database.yml

```yml
type: sqlite # sqlite, mysql, postgres
table_prefix: "rseller_"

hikari:
  max-pool-size: 10
  minimum-idle: 2
  keep-alive: 120000
  idle-timeout: 60000
  connection-timeout: 30000
  max-life-time: 1800000

connection:
  host: localhost
  port: 3306
  database: rseller
  username: "username"
  password: "password"
```

## Типы баз данных

`type` — выберите один из: `sqlite`, `mysql`, `postgres`.

По умолчанию используется `sqlite` — файл базы создаётся в папке плагина, никаких дополнительных настроек не нужно.

Для `mysql` и `postgres` заполните секцию `connection`. Порт по умолчанию — `3306` для MySQL, `5432` для PostgreSQL.

## HikariCP

Секция `hikari` управляет пулом соединений. Если не знаете, зачем это нужно, оставьте значения по умолчанию — они рассчитаны на большинство серверов.

| Параметр | Описание |
|---|---|
| `max-pool-size` | Максимальное число соединений в пуле |
| `minimum-idle` | Минимальное число простаивающих соединений |
| `keep-alive` | Интервал keep-alive запросов (мс) |
| `idle-timeout` | Как долго соединение может простаивать (мс) |
| `connection-timeout` | Таймаут получения соединения из пула (мс) |
| `max-life-time` | Максимальное время жизни соединения (мс) |

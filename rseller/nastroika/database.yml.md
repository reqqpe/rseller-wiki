# database.yml

```yml
type: sqlite # sqlite, mysql, postgres
table_prefix: "rseller_"

logging-enabled: true
log-purge-days: 30
save-cache-timer: 300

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

По умолчанию — `sqlite`, файл базы создаётся в папке плагина. Для `mysql` или `postgres` заполни секцию `connection`. Для PostgreSQL порт обычно `5432`.

**`logging-enabled`** — включает запись логов продаж в базу. При `false` команда `/rseller logs` недоступна.

**`log-purge-days`** — автоматически удалять записи старше N дней. `0` — не удалять.

**`save-cache-timer`** — как часто (в секундах) сохранять данные игроков из кэша в базу.

Секцию `hikari` трогать не нужно если нет конкретной причины.

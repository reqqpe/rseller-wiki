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

По умолчанию — `sqlite`, файл базы создаётся в папке плагина. Для `mysql` или `postgres` заполни секцию `connection`. Для PostgreSQL порт обычно `5432`.

Секцию `hikari` трогать не нужно если нет конкретной причины.

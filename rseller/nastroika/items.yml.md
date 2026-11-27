# items.yml

### Конфигурация предметов (`items.yml`)

Файл `items.yml` используется для настройки предметов, которые могут быть **проданы** через авто-скупку или вручную. Здесь вы указываете цену и количество поинтов, получаемых за каждый предмет.



#### Настройка параметров сравнения предметов

```yml
settings-check:
  display-name: true
  lore: true
  enchants: true
  model-data: true
  nbt-tags: false # Требует плагин nbt-api
```

<kbd>display-name</kbd> - проверять ли название предмета \
<kbd>lore</kbd> - проверять ли описание предмета\
<kbd>enchants</kbd> - проверять ли зачарования\
<kbd>model-data</kbd> - проверять ли модел дату\
<kbd>nbt-tags</kbd> - проверять ли nbt теги из плагина nbt-api

\
**Пример обычного предмета:**

```yml
items:
  COAL:
    price: 10
    points: 0.1
    name: "&fУголь"
```

---
icon: unlock-keyhole
---

# Установка

1. Скачайте jar с [GitHub Releases](https://github.com/reqqpe/rSeller/releases/latest)
2. Положите его в папку `plugins` сервера
3. Запустите сервер — конфиги создадутся автоматически

## Зависимости

**Обязательно:**

- [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)
- Экономический плагин — один из:
  - Vault (вместе с любым экономическим плагином, который его поддерживает)
  - CoinsEngine (ExcellentEconomy)
  - PlayerPoints

**Опционально:**

- NBTAPI — если включена проверка `nbt-tags` в `items.yml`

Без PlaceholderAPI или без работающего экономического плагина rSeller отключится при старте — следите за консолью.

## Настройка после установки

- `config.yml` — выберите тип экономики и настройте авто-скупку
- `items.yml` — добавьте предметы для продажи
- `levels.yml` — уровни и мультипликаторы
- `database.yml` — sqlite по умолчанию, mysql/postgres при необходимости

Подробнее — в разделе «Настройка».

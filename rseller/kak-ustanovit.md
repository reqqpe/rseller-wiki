---
icon: unlock-keyhole
---

# Установка

1. Скачай jar с [GitHub Releases](https://github.com/reqqpe/rSeller/releases/latest)
2. Положи в папку `plugins`
3. Запусти сервер — конфиги создадутся сами

**Обязательные зависимости:**
- [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)
- Экономика — один из: Vault, CoinsEngine (ExcellentEconomy), PlayerPoints

**Опционально:**
- NBTAPI — нужен только если хочешь включить проверку `nbt-tags` в `items.yml`

Если PlaceholderAPI или экономика не найдены — плагин отключится при старте, смотри консоль.

**Что настроить после установки:**
- `config.yml` — экономика, авто-скупка, звуки
- `boosters.yml` — бустеры по пермишенам
- `items.yml` — предметы для продажи. Без настроенных предметов плагин запустится, но продавать будет нечего
- `levels.yml` — уровни и множители
- `database.yml` — по умолчанию sqlite, можно переключить на mysql/postgres

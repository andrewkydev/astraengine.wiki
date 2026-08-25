# AstraEngine Wiki

AstraEngine — Go-фреймворк для мультиплатформенных ботов и community automation. Общая бизнес-логика работает поверх нормализованных событий и контекста, а Telegram, VK и Discord SDK изолированы внутри adapters.

## Навигация

- [[Quick Start]] — первый рабочий бот.
- [[Core Concepts]] — runtime, routing, context и state.
- [[Platform Adapters]] — Telegram, VK и Discord.
- [[Plugins]] — lifecycle, migrations и settings.
- [[Admin Backend]] — optional management backend.

## Текущий статус

Готовы основной runtime, routing/middleware, portable messaging, memory/PostgreSQL storage, plugin lifecycle и расширенный Admin backend. Главные оставшиеся проверки — live smoke всех adapters и Discord management API.

Исходный код: https://github.com/andrewkydev/astraengine

Лицензия: GPLv3.

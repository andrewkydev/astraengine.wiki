# Plugins

Plugin — compile-time модуль приложения с manifest и lifecycle:

- `Init` — подготовка зависимостей;
- `Start` — запуск фоновой работы;
- `Stop` — освобождение ресурсов;
- migrations и validated settings;
- optional permissions, Admin routes/resources/UI и durable operations.

Набор включённых plugins фиксируется на время работы приложения. Регистрация, enable и disable во время активного runtime отклоняются, чтобы lifecycle оставался детерминированным.

Не создавайте plugin abstraction для одной команды. Plugin оправдан, когда модулю нужны собственные lifecycle, migrations, settings или Admin extension points.

Встроенные `auth`, `roles` и `broadcast` — базовые примеры интеграции, а не готовые продуктовые модули.

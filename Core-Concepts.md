# Core Concepts

## Поток события

1. Adapter преобразует update SDK в `event.Event`.
2. `core/app` запускает middleware.
3. `core/router` выбирает event, command, callback, text, regex или fallback handler.
4. Handler работает через `core/context`.
5. Adapter отправляет платформенный ответ.

## Основные API

- `app.Command`, `Callback`, `Text`, `Match`, `On` — регистрация обработчиков.
- `app.Use` и `Group` — middleware и группировка маршрутов.
- `ctx.Send`, `Reply`, `Edit`, `SendPrivate`, `AnswerCallback` — переносимые ответы.
- `event.Event` — нормализованные сообщения, вложения, пользователь, чат и `MessageRef`.
- `state` — рекомендуемый scenes API; `core/fsm` остаётся для совместимости.

Runtime восстанавливается после panic обработчика, логирует результат dispatch, повторно запускает упавшие adapters с bounded backoff и завершает plugins в обратном порядке.

Платформенную функцию не нужно проталкивать в общий интерфейс: используйте typed `From(ctx)` конкретного adapter.

# Core Concepts

English: [[EN-Core-Concepts]]

## Поток события

1. Adapter преобразует update SDK в `event.Event`.
2. `core/app` запускает global и group middleware.
3. `core/router` выбирает typed event, command, callback, text, regex или fallback handler.
4. Handler использует `core/context` для portable-ответа.
5. Adapter переводит `OutgoingMessage` обратно в SDK-вызов.

## Главные границы

- `core/*` не импортирует Telegram, VK или Discord SDK.
- Общая логика работает через `event.Event`, `Context` и `OutgoingMessage`.
- Platform-only функция остаётся в adapter и вызывается через typed `From(ctx)`.
- Plugins — compile-time Go modules, а не загружаемые бинарники.
- Storage отвечает за постоянные данные; cache только ускоряет доступ.
- Admin backend optional и не участвует в обычном routing.

## Public facade

Корневой пакет намеренно маленький:

```go
app := astraengine.New("my-bot")
app.Platform(adapter)
app.Use(middleware)
app.Command("start", handler)
app.Storage(store)
app.Cache(cache)
app.Plugin(plugin)
```

Конкретные adapters, storage implementations и расширенные контракты импортируются только когда нужны.

# Runtime Errors and Logging

English: [[EN-Runtime-Errors-and-Logging]]

`App.Start(ctx)`:

1. отклоняет concurrent start;
2. фиксирует plugin snapshot и загружает settings;
3. применяет configured migrations;
4. запускает plugins;
5. передаёт adapters event subscriptions и command prefixes;
6. запускает adapters параллельно;
7. повторяет упавший adapter с backoff 1–30 секунд;
8. по cancellation останавливает plugins в обратном порядке.

Handler panic преобразуется в typed `internal` error и логируется со stack. Panic внутри platform goroutine общей защитой не покрывается.

## Error codes

`invalid_argument`, `not_found`, `unauthorized`, `forbidden`, `conflict`, `unavailable`, `rate_limited`, `unsupported`, `canceled`, `deadline_exceeded`, `internal`.

Используйте `errors.CodeOf`, `IsCode`, `IsRetryable` и `PublicMessage`. Wrapped cause нельзя возвращать внешнему клиенту.

## Logging

```go
stream := logging.NewStream(256)
logger := logging.New(logging.Config{
	Level: slog.LevelInfo,
	Format: logging.FormatJSON,
	Stream: stream,
})
app.SetLogger(logger)
```

Каждый handler получает event-scoped logger через `ctx.Log()`.

`runtime.Scheduler` выполняет fixed-interval jobs до cancellation. `runtime.WorkerPool` ограничивает concurrency. Ни один из них не восстанавливается после panic job — recovery должен находиться внутри задачи.

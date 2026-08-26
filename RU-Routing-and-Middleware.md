# Routing and Middleware

English: [[EN-Routing-and-Middleware]]

```go
app.Command("start", start)
app.Callback("menu.*", menu)
app.Text("помощь", help)
app.Match(regexp.MustCompile(`(?i)^найти\s+(.+)$`), search)
app.Message(anyMessage)
app.On(event.TypeJoin, welcome)
app.Fallback(unhandled)
```

## Порядок обработки

1. Все `On(ctx.Event.Type)` выполняются в порядке регистрации.
2. Для команды ищется `Command` handler.
3. Callback payload декодируется и сопоставляется с `Callback`.
4. Для текста проверяются `Text`, затем `Match`.
5. Выполняются все `Message` handlers.
6. `Fallback` используется только когда нет ни одного `Message` handler.

Команды нечувствительны к регистру. Ведущий `/` при регистрации не нужен. Префиксы настраиваются один раз до запуска:

```go
app.CommandPrefixes("/", "!")
```

## Callback routes

```go
kb := keyboard.Inline().Row().
	Callback("Профиль", payload.New("menu", "profile", nil)).
	Build()

app.Command("menu", func(ctx *botctx.Context) error {
	return ctx.Send("Выберите действие", &kb)
})

app.Callback("menu.profile", func(ctx *botctx.Context) error {
	if err := ctx.AnswerCallback("Открываю"); err != nil {
		ctx.Log().Warn("callback answer failed", "error", err)
	}
	return ctx.EditText("Профиль")
})
```

Поддерживаются точный route и glob вроде `menu.*`. Точный route всегда имеет приоритет; пересекающиеся glob-шаблоны проверяются в порядке регистрации. Повторная регистрация того же pattern заменяет handler, не меняя его позицию.

## Middleware и groups

```go
app.Use(loggingMiddleware)
private := app.Group(authMiddleware)
private.Command("profile", profile)
```

Первый global middleware является внешним. Group middleware добавляется после global chain. Повторная регистрация одной команды заменяет предыдущий handler.

Для сохраняемой локализации задайте явный порядок middleware:

```go
app.Use(state.SessionMiddleware(store.Sessions(), 24*time.Hour))
app.Use(i18n.Middleware(bundle))
app.Use(fsm.Middleware())
```

Тогда localization сначала увидит locale из session, затем locale платформы и default bundle. См. [[Локализация|RU-Localization]].

# FSM and Scenes

English: [[EN-FSM-and-Scenes]]

Для новых многошаговых диалогов используйте storage-backed scenes из `state`.

```go
store := memory.New()
app.Storage(store)

fsm := state.NewFSM(store.Sessions(), 24*time.Hour)
app.Use(state.SessionMiddleware(store.Sessions(), 24*time.Hour))
app.Use(fsm.Middleware())

scene := state.NewScene("feedback", 24*time.Hour)
scene.Step("message", func(ctx *botctx.Context, session state.Session) error {
	text := ctx.Input()
	if len(text) < 5 {
		return ctx.SendText("Напишите подробнее")
	}
	session.Set("feedback.message", text)
	scene.Next(session)
	return ctx.SendText("Подтвердите: да или нет")
})

scene.Step("confirm", func(ctx *botctx.Context, session state.Session) error {
	if strings.EqualFold(ctx.Input(), "да") {
		if err := fsm.Exit(ctx); err != nil {
			return err
		}
		return ctx.SendText("Сохранено")
	}
	return ctx.SendText("Ответьте да или нет")
})

fsm.Scene(scene)
app.Command("feedback", func(ctx *botctx.Context) error {
	if err := fsm.Enter(ctx, "feedback"); err != nil {
		return err
	}
	return ctx.SendText("Оставьте отзыв")
})
```

## Правила

- Session middleware регистрируется перед FSM middleware.
- Активная scene перехватывает событие до router; `/cancel` обрабатывайте внутри scene flow.
- `scene.Next` переводит к следующему step; после последнего scene завершается.
- `fsm.Exit` удаляет FSM session.
- Ключ state включает platform, chat и user.
- Значения session должны сериализоваться через `encoding/json`.
- Ошибки repository и JSON decoding останавливают handler и не превращаются в пустую session.
- Обновления одного ключа сериализуются внутри процесса. Для нескольких replicas нужен store-level concurrency control.

Регистрируйте `i18n.Middleware` между session и FSM middleware. Тогда scene handlers используют обычный `ctx.T`, а `i18n.SetLocale` записывает выбор языка в ту же подключённую session. См. [[Локализация|RU-Localization]].

`core/fsm` — более низкоуровневый compatibility API с `ctx.State`, `SetState` и `ClearState`. Не смешивайте оба API в одном flow.

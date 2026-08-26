# Context and Messaging

English: [[EN-Context-and-Messaging]]

Handler получает нормализованное событие:

```go
func handler(ctx *botctx.Context) error {
	ctx.Log().Info("message received",
		"platform", ctx.PlatformName(),
		"user_id", ctx.Event.UserID,
		"chat_id", ctx.Event.ChatID,
	)
	return ctx.SendText("Получено: " + ctx.Text())
}
```

Полезные поля: `ID`, `Platform`, `ChatID`, `UserID`, `Username`, `Locale`, `Type`, `Text`, `Command`, `Payload`, `Attachments`, `MessageRef`, `Data`, `Raw`.

После подключения localization middleware `ctx.Locale()` возвращает выбранную locale request, а `ctx.T(key, args)` рендерит сообщение из каталога. См. [[Локализация|RU-Localization]].

## Отправка

```go
ctx.SendText("Текст")
ctx.Send("Текст с кнопками", &kb)
ctx.SendWithAttachments("Файл", nil, file)
ctx.SendMessage(platform.OutgoingMessage{
	Text: "Статус",
	Embeds: []platform.Embed{{Title: "Готово"}},
})
```

Если событие содержит `MessageRef`, обычная отправка автоматически становится reply.

```go
ref, err := ctx.SendTextWithRef("Обновляю...")
if err != nil {
	return err
}
return ctx.EditByRef(ref, "Готово", nil)
```

`Edit`, `EditText` и `EditByRef` переходят к обычной отправке только когда edit явно недоступен. Операционные ошибки adapter — rate limit, auth или network failure — возвращаются без отправки дубликата. Недоступность обозначается через `platform.ErrEditUnavailable`; общую поддержку можно проверить через `ctx.CanEdit()`.

## Личное сообщение

```go
return ctx.SendPrivate(platform.OutgoingMessage{Text: "Только для вас"})
```

`SendPrivate` никогда не откатывается к текущему чату. При отсутствии capability возвращается `platform.ErrPrivateMessagingUnsupported`.

## Callback и общий input

`ctx.AnswerCallback(text)` завершает loading callback. `ctx.Input()` возвращает текст сообщения, а для callback — action, route или raw payload; это удобно в scenes.

Для SDK-specific функции используйте `telegram.From(ctx)`, `vk.From(ctx)` или `discord.From(ctx)`.

Готовая callback-навигация описана в [[Pagination|RU-Pagination]].

# Pagination

English: [[EN-Pagination]]

`navigation.Pager` создаёт кроссплатформенную inline-клавиатуру и может самостоятельно открыть страницу и обработать callback.

```go
pager := navigation.NewPager("inventory", 5, func(ctx *botctx.Context, page int) (string, error) {
	return fmt.Sprintf("Инвентарь: страница %d", page), nil
})

app.Command("inventory", func(ctx *botctx.Context) error {
	return pager.Open(ctx, 1)
})

app.Callback(pager.Pattern(), pager.Handle)
```

## Что делает Pager

- `Open` ограничивает номер диапазоном, вызывает renderer и отправляет страницу.
- `Pattern` возвращает callback pattern `namespace.*`.
- `Handle` закрывает callback loading, проверяет владельца, рендерит страницу и вызывает `ctx.Edit`.
- Если adapter не может выполнить edit, общий Context отправляет новое сообщение.
- Центральная кнопка `current/total` использует `noop`: она только подтверждает callback.

## Keyboard Builder

Все кнопки создаются через общий `keyboard.Builder`, поэтому payload проходит штатное кодирование каждого adapter.

```go
pager.ShowEdges = true
```

`ShowEdges` добавляет first/last рядом с previous/next. На второй и предпоследней странице дублирующие кнопки автоматически скрываются.

## Владение callback

`Open` записывает `Event.UserID` в payload каждой кнопки. `Handle` не меняет сообщение, если callback нажал другой пользователь или owner отсутствует. Поэтому начальную pager-клавиатуру нужно создавать через `Open`, а не собирать payload вручную.

## Платформы

Один и тот же Pager работает через общий `ctx.Edit`:

- Telegram — callback data и edit Bot API;
- VK — JSON payload и message edit;
- Discord — compact `CustomID` и component interaction update/edit.

Payload round-trip `namespace/page/owner` покрыт adapter-тестами для всех трёх платформ. Это synthetic гарантия mapping; поведение настоящего клиента всё равно проверяется live smoke.

## Локализация

Renderer получает текущий `Context`, поэтому текст страницы использует ту же locale request:

```go
pager := navigation.NewPager("inventory", 5, func(ctx *botctx.Context, page int) (string, error) {
	return ctx.T("inventory.page", i18n.Args{"page": page})
})
```

Локализованные подписи собственных кнопок собирайте через `keyboard.Builder`. См. [[Локализация|RU-Localization]].

## Старый stateless API

Для ручного flow остаются совместимыми `Pager{...}.Keyboard()`, `Clamp()` и `ParsePage(...)`. Новый `Open + Handle` предпочтительнее, когда pager сам владеет callback lifecycle.

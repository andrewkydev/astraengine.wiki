# Локализация

English: [[EN-Localization]]

Пакет `i18n` предоставляет immutable-каталоги ICU MessageFormat. Каталоги проверяются и компилируются при запуске: неверная locale, дублирующийся каталог, пустой ключ или ошибочный pattern приводят к ошибке `i18n.New`.

```go
bundle, err := i18n.New("en",
	i18n.Map("en", map[string]string{
		"items": `{count, plural, one {# item} other {# items}}`,
		"role":  `{role, select, admin {Administrator} other {User}}`,
	}),
	i18n.Map("ru", map[string]string{
		"items": `{count, plural, one {# предмет} few {# предмета} many {# предметов} other {# предмета}}`,
		"role":  `{role, select, admin {Администратор} other {Пользователь}}`,
	}),
)
if err != nil {
	panic(err)
}

app.Use(state.SessionMiddleware(store.Sessions(), 24*time.Hour))
app.Use(i18n.Middleware(bundle))
```

Сначала регистрируйте session middleware. Locale выбирается из сохранённой session, затем из `Event.Locale` платформы, затем используется default locale bundle. Региональный тег откатывается к базовому языку, поэтому `ru-RU` может использовать каталог `ru`. Поиск отсутствующего ключа идёт по той же цепочке и в конце возвращает `i18n.ErrMessageNotFound`.

## Перевод в handler

```go
text, err := ctx.T("items", i18n.Args{"count": 5})
if err != nil {
	return err
}
return ctx.SendText(text)
```

`ctx.T` принимает ноль или одну map аргументов и возвращает ошибки форматирования. Поддерживаются ICU `plural`, `select`, параметры и locale-aware значения `number`, `date`, `time`:

```go
"total":   `Итого: {amount, number}`
"created": `Создано: {when, date, short} в {when, time, short}`
```

## JSON-каталоги

`i18n.JSON` читает плоский JSON object из любого `io.Reader`:

```go
catalog, err := i18n.JSON("ru", strings.NewReader(`{
  "hello": "Привет, {name}!"
}`))
bundle, err := i18n.New("ru", catalog)
```

Каждый ключ должен напрямую содержать строку ICU pattern; вложенные JSON objects не поддерживаются.

## Смена языка

```go
if err := i18n.SetLocale(ctx, "ru"); err != nil {
	return err
}
```

`SetLocale` сразу меняет язык текущего request и записывает нормализованный тег, если к Context подключена state session. `SessionMiddleware` сохраняет его после успешного handler. Без session middleware изменение действует только в текущем request.

Для renderer Pager, FSM handler и подписей `keyboard.Builder` отдельная интеграция не нужна: переводите текст тем же `ctx.T`. См. [[Pagination|RU-Pagination]] и [[FSM и Scenes|RU-FSM-and-Scenes]].

## Источники locale платформ

- Telegram messages и callbacks используют `LanguageCode` отправителя.
- Discord commands и component interactions используют locale interaction.
- VK events и обычные Discord messages не содержат locale; используйте сохранённый выбор или default-каталог.

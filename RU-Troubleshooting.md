# Troubleshooting

English: [[EN-Troubleshooting]]

## Команды не обрабатываются

- Регистрируйте routes до `Start`.
- По умолчанию используйте `/`; для `!help` задайте `CommandPrefixes("/", "!")`.
- В Discord включите Message Content Intent для text commands или используйте slash commands.

## Fallback не вызывается

`Fallback` используется только когда нет ни одного `Message` handler. Для catch-all оставьте один `Message` handler.

## `/cancel` не работает внутри scene

Активная `state.FSM` перехватывает событие до router. Обрабатывайте cancel через `ctx.Input()` внутри scene.

## Scene исчезает после рестарта

`storage/memory` ephemeral. Подключите PostgreSQL, вызовите `EnsureSchema` и используйте его Sessions repository.

## Callback бесконечно загружается

Вызовите `ctx.AnswerCallback(...)`. Callback route создавайте через `payload.New(...)`.

## Edit отправил новое сообщение

Это portable fallback только когда adapter возвращает `platform.ErrEditUnavailable`. Операционные ошибки edit возвращаются вызывающему коду и не запускают `Send`. Для platform-specific поведения используйте `ctx.CanEdit()` или native adapter API.

## Private message не отправлен

Нужны `Event.UserID` и `PrivateMessenger`. Метод специально не откатывается к публичному чату.

## `platform is not registered`

`Event.Platform` должен совпадать с `Platform.Name()`, а adapter добавляется до dispatch/start.

## `app is already running`

Один App нельзя запускать конкурентно. Отмените context первого `Start`.

## VK не запускается

При `VK_TOKEN` нужен положительный `VK_GROUP_ID`, Community Long Poll и корректные права token.

## Discord slash commands отсутствуют

Передайте definitions в `discord.Config.Commands`. `GuildID` ускоряет development registration; global commands распространяются не сразу.

## PostgreSQL: `relation does not exist`

`postgres.New` не создаёт schema. Вызовите `EnsureSchema`.

## Adapter постоянно перезапускается

Runtime повторяет запуск с backoff 1–30 секунд. Причина находится в логе `platform stopped, retrying`.

## Нет входящих events

Adapters подписываются только на event types зарегистрированных routes. Добавьте нужный `On`, `Command`, `Callback`, `Message` или `Fallback` до `Start`.

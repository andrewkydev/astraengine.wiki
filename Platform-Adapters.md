# Platform Adapters

## Telegram

Поддерживает long polling/webhooks, команды, callbacks, inline keyboards, replies, edits, private delivery и основные вложения.

## VK

Поддерживает Community Long Poll, команды, callbacks, keyboards, replies, edits, private delivery, вложения и VK-specific community/wall/moderation функции.

## Discord

Поддерживает сообщения, slash commands, subcommands, interactions, defer/respond/edit/followup, ephemeral responses, buttons, embeds, files, replies и DM.

Пока не завершены Discord-specific timeout/kick/ban, управление ролями и channel overwrites. Это следующий практический adapter slice.

## Правило границы

Общая бизнес-логика использует `core/context`. SDK-специфичная логика получает native client через `telegram.From(ctx)`, `vk.From(ctx)` или `discord.From(ctx)`. `Raw` сохраняет исходные SDK-объекты для случаев, которые нельзя честно нормализовать.

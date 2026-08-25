# Admin Backend

Admin — optional backend, не обязательная часть bot runtime.

Реализованы:

- bootstrap v1/v2 и module discovery;
- principals, роли, permissions и RBAC;
- одноразовые web grants, persisted sessions и logout;
- users/chats/plugins/settings;
- logs, audit, SSE и metrics;
- декларативные Admin UI providers;
- Control WebSocket с одноразовыми tickets;
- idempotent durable operations, progress и восстановление результата.

## Безопасность

- Без verifier authentication отключена: такой сервер допустимо слушать только на loopback.
- Static bearer — compatibility/dev режим.
- Browser flow использует одноразовый grant и Admin session; секреты нельзя помещать в URL или логи.
- Plugin state изменяется только при остановленном приложении.

Admin frontend и demo-приложение живут в отдельных репозиториях. Эта Wiki описывает только backend-контракты AstraEngine.

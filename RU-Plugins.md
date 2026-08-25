# Plugins

English: [[EN-Plugins]]

Plugin — compile-time модуль с manifest и lifecycle.

| Phase | Поведение |
| --- | --- |
| Registration | manifest, defaults, schema, migrations и extensions |
| Runtime begin | freeze enabled plugin snapshot |
| Settings | загрузка и validation durable values |
| Migrations | последовательный `Up` enabled plugins |
| `Init(app)` | registration order |
| `Start(ctx)` | registration order |
| `Stop(ctx)` | reverse order |

При ошибке `Init` или `Start` уже подготовленные plugins останавливаются. Registration/enable/disable во время runtime возвращают `plugin.ErrPluginLifecycleActive`.

## Optional contracts

- `ManifestProvider`
- `Configurable` и `SettingsSchemaProvider`
- `Migratable`
- `AdminPermissionProvider`
- `AdminModuleProvider`
- `AdminUIProvider` и `AdminUIOperationProvider`
- `AdminOperationProvider`

```go
app.PluginSettings(plugin.NewFileSettingsStore(".astraengine/settings.json"))
app.PluginMigrations(migrationStore)
```

При стандартном Store можно вызвать `AutoPluginSettingsFromStorage()` и `AutoPluginMigrationsFromStorage()`.

Callbacks миграций `Up` и `Down` должны быть идемпотентными. PostgreSQL-backed session migration store координирует параллельные экземпляры приложения через advisory lock, но процесс всё ещё может остановиться после успешного `Up` и до фиксации applied marker.

Plugins не имеют dependency graph, version negotiation или dynamic loading. Встроенные `auth`, `roles` и `broadcast` — integration baselines, не готовые продуктовые модули.

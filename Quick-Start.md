# Quick Start

## Требования

- Go версии из `go.mod`;
- токен хотя бы одной платформы;
- для VK — положительный ID сообщества.

```bash
go get github.com/andrewkydev/astraengine/v2@v2.0.0
```

## Минимальный Telegram-бот

```go
package main

import (
	"context"
	"os"
	"os/signal"
	"syscall"

	astraengine "github.com/andrewkydev/astraengine/v2"
	botctx "github.com/andrewkydev/astraengine/v2/core/context"
	"github.com/andrewkydev/astraengine/v2/platform/telegram"
)

func main() {
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()

	app := astraengine.New("example")
	app.Platform(telegram.New(telegram.Config{Token: os.Getenv("TELEGRAM_TOKEN")}))
	app.Command("start", func(ctx *botctx.Context) error {
		return ctx.SendText("Hello from AstraEngine")
	})

	if err := app.Start(ctx); err != nil && err != context.Canceled {
		panic(err)
	}
}
```

Токены храните только в environment или локальном `.env`. Для PostgreSQL подключите `storage/postgres`; для тестов достаточно `storage/memory`.

Дальше: [[Core Concepts]] и [[Platform Adapters]].

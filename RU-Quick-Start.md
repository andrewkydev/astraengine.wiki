# Quick Start

English: [[EN-Quick-Start]]

## Требования

- Go 1.26.4 или новее для AstraEngine v2.0.3;
- токен Telegram, VK или Discord;
- для VK — положительный ID сообщества.

```powershell
mkdir hello-astra
cd hello-astra
go mod init hello-astra
go get github.com/andrewkydev/astraengine/v2@latest
```

Создайте `main.go`:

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

	app := astraengine.New("hello-astra")
	app.Platform(telegram.New(telegram.Config{Token: os.Getenv("TELEGRAM_TOKEN")}))
	app.Command("start", func(ctx *botctx.Context) error {
		return ctx.SendText("Hello from AstraEngine")
	})

	if err := app.Start(ctx); err != nil && err != context.Canceled {
		panic(err)
	}
}
```

Запустите:

```powershell
$env:TELEGRAM_TOKEN = "your-token"
go run .
```

Напишите боту `/start`. `App.Start` работает до отмены context и завершает runtime корректно по Ctrl+C.

Токены нельзя хранить в Git. Следующие шаги: [[Routing и Middleware|RU-Routing-and-Middleware]], [[Локализация|RU-Localization]], [[Конфигурация|RU-Configuration]], [[Адаптеры платформ|RU-Platform-Adapters]].

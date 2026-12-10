# go-log-toolkit

JSON logging on [logrus](https://github.com/sirupsen/logrus) where fields travel with the `context.Context`. Add a request or object name once, and the lines logged further down carry it. A [logr](https://github.com/go-logr/logr) adapter lets controller-runtime style code write to the same logger.

Maturity: Experimental ([what that means](https://runetes.dev/#maturity)).

## Install

You need Go 1.22 or later. There are no external binaries.

```sh
go get github.com/runetes/go-log-toolkit@latest
```

There is no tagged release, so this records a pseudo-version of `main`. The package name is `log`.

## Use it

```go
package main

import (
	"context"
	"errors"

	log "github.com/runetes/go-log-toolkit"
	"github.com/sirupsen/logrus"
)

func load(ctx context.Context) {
	log.DefaultLogger.WithContext(ctx).Info("loading")
}

func main() {
	ctx := log.AddLogFieldsToContext(context.Background(),
		logrus.Fields{"request": "42"})
	load(ctx)

	logger := log.NewLogr(log.DefaultLogger).WithName("controller")
	logger = log.ContextualizeLogr(logger, ctx)
	logger.Info("reconciling", "object", "demo")
	logger.V(1).Info("hidden at the default level")
	logger.Error(errors.New("boom"), "reconcile failed")
}
```

It writes this to standard error (your timestamps differ):

```json
{"level":"info","msg":"loading","request":"42","time":"2026-12-10T19:46:28+01:00"}
{"level":"info","msg":"reconciling","name":"controller","object":"demo","request":"42","time":"2026-12-10T19:46:28+01:00"}
{"error":"boom","level":"error","msg":"reconcile failed","name":"controller","request":"42","time":"2026-12-10T19:46:28+01:00"}
```

Calls to `AddLogFieldsToContext` accumulate. A later value replaces an earlier one with the same key, and a field set on the log call (`WithField`) replaces one from the context.

`DefaultLogger` and the loggers from `New()` are ordinary `*logrus.Logger` values. Set their level, output or formatter as usual.

## Main functions

| Function | What it does |
| --- | --- |
| `New` | A new JSON logger with the context hook. |
| `DefaultLogger` | A shared logger made by `New`. |
| `AddLogFieldsToContext` | A context holding the old fields and the new ones. |
| `NewLogr` | Adapt a logrus logger to `logr.Logger`. `V(1)` is debug, `V(2)` and above are trace. |
| `ContextualizeLogr` | Copy the context fields into a `logr.Logger`, whose calls take no context. |

## Known limitations

- **The logr adapter drops `Error()` calls when the logrus level is `warn` or `error`.** Keep the level at `info` or more verbose when you log through logr.
- `WithName` is stored in the `name` field, so a `name` key in your own values overwrites the logger name on that line.
- Context fields reach logrus calls only through `WithContext(ctx)`, and only on loggers from `New()`.
- It is built on logrus, not `log/slog`, and has no `slog` handler.
- There are no test helpers. To check output, call `New()` and use `SetOutput` with a buffer.
- Fields are stored under the string context key `"log"`. Another package using that key replaces them.

## Documentation

- <https://go-log-toolkit.runetes.dev/> (source: [`site/index.html`](site/index.html))
- <https://pkg.go.dev/github.com/runetes/go-log-toolkit>

## Develop

```sh
go test ./...
```

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

MIT, see [LICENSE](LICENSE) and [DISCLAIMER.md](DISCLAIMER.md). A community fork of [adevinta/go-log-toolkit](https://github.com/adevinta/go-log-toolkit), maintained by Runetes.

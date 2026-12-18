# lerd-lumberjack

A [lerd](https://lerd.sh) plugin that adds [Lumberjack](https://github.com/ExeQue/lumberjack) as a
lerd service: errors, logs, performance and health checks for the sites you run in lerd.

## Install

```bash
lerd plugin install https://github.com/ExeQue/lerd-lumberjack
lerd service preset lumberjack
```

Lumberjack then runs on <https://lerd-lumberjack.test>, set up and signed in from lerd's
dashboard. `lerd lumberjack:connect` hooks a site up with its own project and token,
`lerd lumberjack:mcp` connects your AI agents, and Lumberjack's notifications show
as lerd notifications. [DOCS.md](DOCS.md) has the rest.

## What it runs

| Service | Image | Published by |
|---|---|---|
| `lumberjack` | `ghcr.io/exeque/lumberjack:0.17` | [ExeQue/lumberjack](https://github.com/ExeQue/lumberjack) |

It uses lerd's own `postgres`, `redis` and `mailpit` services and pulls no other image.
The plugin's scripts need `python3`.

## License

MIT

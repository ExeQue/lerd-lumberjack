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
`lerd lumberjack:mcp` shows how to connect your AI agents, and Lumberjack's notifications show
as lerd notifications. [DOCS.md](DOCS.md) has the rest.

## What it runs

| Service | Image | Published by |
|---|---|---|
| `lumberjack` | `ghcr.io/exeque/lumberjack:0.17` | [ExeQue/lumberjack](https://github.com/ExeQue/lumberjack) |

It uses lerd's own `postgres`, `redis` and `mailpit` services and pulls no other image.

## What it adds to lerd

| | |
|---|---|
| Service | `lumberjack`, from `services/lumberjack.yaml` |
| Commands | `lerd lumberjack:connect`, `lerd lumberjack:mcp` |
| MCP | the tool `lumberjack_connect` and a skill for AI agents |
| Hook | `service.started`, which sets Lumberjack up when it starts |
| Schedule | every minute, relays Lumberjack's notifications |
| Notifications | yes, once you allow them |

## What it reads and changes

- **The Lumberjack service.** It runs commands in its container with `lerd service exec`: on start,
  to make the administrator, team and MCP token (the notifications schedule finishes this when a first
  start migrates for longer than the hook may run); on `connect`, to make the site's project; every
  minute, to read new notifications. Its database lives on lerd's Postgres as `lerd_lumberjack`.
- **A site's `.env`**, only when you run `lerd lumberjack:connect` (or an agent calls
  `lumberjack_connect`) for that site: it sets `LUMBERJACK_URL`, `LUMBERJACK_TOKEN` and
  `LUMBERJACK_PUBLIC_KEY`, then runs `lerd env`. It reads the `.env` back to show those three values,
  and puts it back as it was if anything fails.
- **lerd**, only through its CLI and its API with the token lerd gives the plugin: `lerd env`,
  `lerd service exec` and the notifications it sends. lerd itself serves the service on its domain and
  draws its icon, from the plugin's `services/` folder.
- **Its data folder**, where it keeps when it last read Lumberjack's notifications.

`lerd lumberjack:mcp` only prints; it changes nothing.

## Network

Nothing leaves your machine. The plugin talks only to lerd's API on `127.0.0.1` and to the
Lumberjack service, at `https://lerd-lumberjack.test` and `http://localhost:8090`. Pulling the image
reaches `ghcr.io` once, through lerd.

## Requirements

lerd 2.1 or later, which brings four changes this plugin relies on:

- [lerd-env/lerd#3121](https://github.com/lerd-env/lerd/pull/3121): service domains pass the WebSocket
  upgrade, so Lumberjack's live updates work on `https://lerd-lumberjack.test`;
- [lerd-env/lerd#3126](https://github.com/lerd-env/lerd/pull/3126): lerd draws a plugin service's own
  icon from `services/<name>.svg`;
- [lerd-env/lerd#3127](https://github.com/lerd-env/lerd/pull/3127): lerd serves a plugin service on the
  domain its preset declares;
- [lerd-env/lerd#3128](https://github.com/lerd-env/lerd/pull/3128): `lerd service exec`, which the
  plugin uses to reach its own service.

The scripts need `python3`.

## License

MIT

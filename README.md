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
The plugin's scripts need `python3`.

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

- **The Lumberjack service.** It runs commands inside the `lerd-lumberjack` container: on start, to
  make the administrator, team and MCP token; on `connect`, to make the site's project; every minute,
  to read new notifications. Its database lives on lerd's Postgres as `lerd_lumberjack`.
- **A site's `.env`**, only when you run `lerd lumberjack:connect` (or an agent calls
  `lumberjack_connect`) for that site: it sets `LUMBERJACK_URL`, `LUMBERJACK_TOKEN` and
  `LUMBERJACK_PUBLIC_KEY`, then runs `lerd env`. It reads the `.env` back to show those three values,
  and puts it back as it was if anything fails.
- **lerd**, through its CLI and its API with the token lerd gives the plugin: the service's domain,
  and the notifications it sends.
- **Its data folder**, where it keeps when it last read Lumberjack's notifications.

`lerd lumberjack:mcp` only prints; it changes nothing.

## Network

Nothing leaves your machine. The plugin talks only to lerd's API on `127.0.0.1` and to the
Lumberjack service, at `https://lerd-lumberjack.test` and `http://localhost:8090`. Pulling the image
reaches `ghcr.io` once, through lerd.

## Workarounds until lerd catches up

lerd 2.0 lacks a few things this plugin needs, so the `service.started` hook works around them. Each
goes away once lerd has it:

- it copies the service's icon into lerd's preset cache, since lerd reads no icon from a plugin;
- it gives the service its domain with `lerd service domain`, since lerd adopts a preset's domain only
  for its own services;
- it adds the WebSocket upgrade to the domain's nginx config and reloads nginx
  ([lerd-env/lerd#3121](https://github.com/lerd-env/lerd/pull/3121));
- it reaches the container with `podman exec`, since lerd has no way to run a command in a service.

## License

MIT

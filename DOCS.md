# Lumberjack

This plugin adds [Lumberjack](https://exeque.github.io/lumberjack/) to lerd as a service. Lumberjack
collects errors, logs and performance data from your sites, runs health checks and sends alerts.

Installing the plugin starts nothing. Add the service from the dashboard's service picker, or:

```bash
lerd service preset lumberjack
```

It runs on lerd's Postgres and Redis, which start with it, and sends its mail to Mailpit.

## Set up for you

Every start makes sure of these, so there is no setup page or first-login tour to go through:

- lerd serves Lumberjack on <https://lerd-lumberjack.test>, WebSockets included. Lumberjack's links
  and lerd's dashboard use that name, so keep it.
- An administrator, `admin@lerd.test` with the password `lerd`, owns the team `lerd`.
- Its icon in lerd's sidebar opens Lumberjack inside lerd's dashboard, already signed in.

## Sending data from a site

Install a Lumberjack library in the site, such as
[`exeque/laravel-lumberjack`](https://exeque.github.io/laravel-lumberjack/) for Laravel. Then, in
the site's folder:

```bash
lerd lumberjack:connect
```

It makes a Lumberjack project named after the site, fills in the site's `.env` and runs `lerd env`:

```dotenv
LUMBERJACK_URL=https://lerd-lumberjack.test
LUMBERJACK_TOKEN=lj_srv_lerd_<site>
LUMBERJACK_PUBLIC_KEY=pk_lerd_<site>
```

In a worktree it uses the site's project, so every branch reports to the same place. Run it again
whenever; the same site always gets the same values. A site whose `LUMBERJACK_URL` points at another
Lumberjack is left alone by `lerd env`; `lerd lumberjack:connect` moves it to this one. If anything
fails, the site's `.env` is left as it was.

The Laravel library sends through its agent, `php artisan lumberjack:agent`, which has to run, and
only while `LUMBERJACK_ENABLED` is not `false`.

AI agents get the same as the `lumberjack_connect` tool on lerd's MCP server, and a skill telling them
how to use it, once you run `lerd mcp:inject`.

## AI agents

```bash
lerd lumberjack:mcp
```

asks which agents you use, among Claude Code, Codex, Cursor and VS Code, and prints for each the
command to run or the snippet for its global settings. It changes no agent's settings itself. The
server is named `lerd-lumberjack`, so a real Lumberjack named `lumberjack` can sit beside it. Its token
reaches every project in this Lumberjack. Restart the agents afterwards.

## Notifications

What reaches the administrator's notification center in Lumberjack, such as alerts and new issues,
also shows as a lerd notification, within a minute. lerd asks you to allow it when the plugin is
installed. The same schedule finishes Lumberjack's setup when its first start migrates for longer than
the start hook may run, so allow it:

```bash
lerd plugin notifications lumberjack on
lerd plugin schedule lumberjack on
```

## Only for this machine

The password, the project tokens and the MCP token are fixed, so lerd can write them without asking
Lumberjack, and anyone who reaches this Lumberjack is signed in. That is fine for a Lumberjack only
your machine reaches. Never copy these values to a real server.

## What it uses

| | |
|---|---|
| Address | <https://lerd-lumberjack.test>, or <http://localhost:8090> |
| Live updates | WebSockets on the same address |
| Database | `lerd_lumberjack` on lerd's Postgres, made on first start |
| Redis | databases 14 and 15 on lerd's Redis |
| Mail | lerd's Mailpit |
| Files | `~/.local/share/lerd/data/lumberjack/` |

Remove the service with `lerd service remove lumberjack`. Add `--purge` to also remove its files;
the database stays on Postgres until you drop it.

It needs lerd 2.1 or later.

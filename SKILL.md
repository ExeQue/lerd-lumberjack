# Lumberjack in lerd

The lerd Lumberjack plugin runs [Lumberjack](https://exeque.github.io/lumberjack/), error tracking,
logs and performance, as the lerd service `lumberjack`, at <https://lerd-lumberjack.test>.

## Send a site's errors and telemetry to it

1. Install the Lumberjack library for the site's framework, such as `exeque/laravel-lumberjack`
   for Laravel, through lerd's composer.
2. Call `lumberjack_connect` with the site, or run `lerd lumberjack:connect` in the site's folder or
   one of its worktrees. It makes a Lumberjack project named after the site, writes
   `LUMBERJACK_URL`, `LUMBERJACK_TOKEN` and `LUMBERJACK_PUBLIC_KEY` into the `.env` and runs
   `lerd env`. Worktrees share their site's project. Running it again changes nothing.
3. The Laravel library sends through its agent (`php artisan lumberjack:agent`), so that worker has
   to run, and `LUMBERJACK_ENABLED` must not be `false`.

Never make projects or tokens any other way: Lumberjack's own MCP cannot, by design.

A site whose `LUMBERJACK_URL` points elsewhere sends to a real Lumberjack. `lumberjack_connect`
moves it to the lerd one, so ask the user before calling it on such a site.

## Read what it collected

The `lerd-lumberjack` MCP server, which the user adds to their agents with what `lerd lumberjack:mcp` prints, reads
issues, traces, logs and health checks in every project. A server named `lumberjack` is a real
Lumberjack, not this one.

## Facts

- Address: <https://lerd-lumberjack.test>; the administrator is `admin@lerd.test` / `lerd`.
- From a site's PHP container: `https://lerd-lumberjack.test`, or `http://lerd-lumberjack:8080`.
- Its database `lerd_lumberjack` lives on lerd's Postgres.

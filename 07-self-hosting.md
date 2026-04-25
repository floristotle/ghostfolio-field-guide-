# 7. Self-hosting notes

Ghostfolio runs on Node.js (NestJS server, Angular frontend) with Postgres and Redis. The canonical deployment is Docker Compose; community wrappers add convenience for specific platforms.

## Docker Compose (canonical)

The Ghostfolio README has the up-to-date `docker-compose.yml`. You'll get three containers: the Ghostfolio app, Postgres, Redis.

**Things to know:**

- Default port is 3333. Put a reverse proxy (Caddy, Nginx, Traefik) in front for TLS.
- The first time you start, Prisma migrations run automatically. Watch the logs.
- An anonymous user is created on first signup; future logins use a "security token" (bearer token) printed once. Don't lose it — there's no password reset for self-hosted instances.

## Home Assistant addon (community)

If you already run Home Assistant, the [`lildude/ha-addon-ghostfolio`](https://github.com/lildude/ha-addon-ghostfolio) addon wraps Ghostfolio for HA. Same software, same database schema, exposed via Home Assistant's ingress proxy.

**Things to know specific to HA addon:**

- Postgres lives in a separate HA addon (e.g. `db21ed7f-postgres-latest`). The Ghostfolio addon connects to it via `DATABASE_URL`.
- Recent Prisma versions require explicit `sslmode=disable` if your Postgres addon doesn't terminate TLS. Symptom: connection errors with mention of `SSL`. Workaround: add `?sslmode=disable` to the connection string in the addon config.
- HA ingress wraps Ghostfolio in nested iframes, which makes browser-automation against Ghostfolio (e.g. via an LLM agent) painful — `read_page` and JavaScript console access don't work cross-origin. Direct REST API calls from outside the HA host work fine if you expose the API.
- The HA addon usually has a tighter memory limit than a bare Docker setup. See "OOM during data gathering" below.

## OOM during data gathering

After a large import (multiple symbols, many years of history), Ghostfolio queues background jobs to fetch historical market data per symbol. On constrained hardware (low-RAM VPS, single-board computers running HA), the Node process can run out of heap and crash.

Symptoms in the logs:
```
FATAL ERROR: Reached heap limit Allocation failed - JavaScript heap out of memory
```
Often accompanied by Prisma transaction rollback timeouts (`P2028`) when the GC pressure delays writes long enough that the surrounding transaction expires.

Mitigations, in order of effort:

1. **Increase Node heap.** Set `NODE_OPTIONS=--max-old-space-size=4096` (or whatever your machine can spare) in the addon environment.
2. **Pause the data-gathering queue.** In Admin → Job Queue, pause the `GATHER_HISTORICAL_MARKET_DATA` job temporarily. Your positions still display correctly; only the historical EUR/USD chart is partial until you resume.
3. **Import in smaller batches.** Instead of dumping ten exchanges at once, import one at a time and let the gathering job finish before the next.
4. **Move to a beefier host.** Postgres and Redis are happier with 4+ GB available.

## Backups

The single source of truth is the Postgres database. Schedule `pg_dump` to a location you trust, and verify restores work. Ghostfolio has no built-in export-everything-as-JSON button; recovering from data loss without a Postgres backup means re-doing your imports from scratch.

## Updates

Ghostfolio publishes new container images frequently. Updates run Prisma migrations on startup, which has occasionally introduced regressions for self-hosters (a Prisma 7.7 update in 2026 forced TLS-mode changes; a Yahoo adapter regression broke imports for a release).

Pattern for safe updates:
1. Take a database backup
2. Update the addon / pull the new image
3. Watch the startup logs for migration success
4. Try a small action (open Activities page, add and delete a test trade)
5. If anything looks off, check the GitHub issues and the addon's troubleshooting docs before debugging blindly

## Performance tuning

Ghostfolio's Redis cache is critical — without it, every page load triggers a flurry of Postgres queries. If pages feel slow, check that Redis is actually up and responding. The cache TTL is configurable via env vars (see Ghostfolio's docs for the current names).

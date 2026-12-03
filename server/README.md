# Analytics Backend

Fastify API and browser tracker. The native self-hosted setup uses PostgreSQL
for application and authentication data, ClickHouse for analytics and replay
events, and Redis for sessions and shared caches.

## Browser tracker and replay

The build produces the [browser tracker](src/analytics-script/) served by the
API. It loads the [site tracking settings](src/api/sites/getTrackingConfig.ts)
and uploads recordings through `POST /api/session-replay/record/:siteId`. For
WoT-CV, the tracker adds [request events](../shared/src/requestCorrelation.ts)
for configured API origins. [Replay ingestion](src/services/replay/sessionReplayIngestService.ts)
stores those events with the recording. The dashboard checks them against the
shared event contract before displaying request details. The authenticated
`GET /api/sites/:siteId/session-replay/correlation-config` endpoint requires
`replay:read` and supplies the Grafana profile. The
[fork README](../README.md#wot-cv-fork) lists the settings and required response headers.

## Dashboard response cache

Dashboard aggregates share a Redis cache across users and backend workers. This
applies to both standard queries and the lite endpoints backed by materialized
views. No ClickHouse schema changes are required.

`DASHBOARD_CACHE_TTL_SECONDS` defaults to `30`, is capped at 30 seconds, and can be
set to `0` to disable caching and request coalescing. Successful JSON responses up
to 256 KiB expire based on when their query started; reading a cached response
does not extend its lifetime. Identical requests arriving while a query is running
share that query, including across workers. Redis failures fall back to the
original handler.

Cached endpoints under `/api/sites/:siteId/`:

- `overview`, `overview/time-series`, `overview-lite`, `overview-bucketed-lite`
- `metric`, `metric-lite`, `page-titles`
- `events/names`, `events/autocapture`, `events/outbound`

Live user counts, sessions, user details, custom SQL, and all other endpoints
remain uncached. Every request still runs access checks, time validation, and
saved-segment expansion before looking up a cached result. Cache keys include the
ClickHouse host/database, resolved Site, endpoint, and complete expanded query,
so different time ranges, filters, timezones, and pagination cannot share results.

For diagnostics, inspect the `X-Rybbit-Cache` response header: `MISS` ran the
handler, `HIT` reused a response, and `COALESCED` shared work with an earlier
request. Send `Cache-Control: no-cache` to bypass both caching and coalescing for
a fresh read. Errors are only shared with requests already waiting for that
query; later requests can retry immediately.

This improves repeat loads and reduces database contention from simultaneous
viewers. The first request for a new selection still pays the underlying query
cost, so measure cold and warm loads separately when evaluating performance.

## Development

### Prerequisites

- Node.js 24 (see the root `.nvmrc`)
- pnpm (the version pinned in the root `package.json`)

### Installation

```bash
# From the repository root
corepack enable
pnpm install --frozen-lockfile
pnpm --filter @rybbit/shared build
```

### Running the Application

Follow [workspace development](../CONTRIBUTE.md#local-development) to prepare
local databases and `server/.env`. Run the following commands from `server/`,
or use `pnpm dev:server` and `pnpm build:server` from the repository root to
build shared code automatically. The local API listens on port 3001.

```bash
# Development mode
pnpm run dev

# Production build
pnpm run build
pnpm start
```

## Tests

Run the [Vitest suite](vitest.config.ts) from `server/`. Tests live under `src/`
in `*.test.ts` files.

```bash
# Run tests once
pnpm run test:run

# Run tests in watch mode
pnpm run test:watch

# Run a single file or filter by test name
pnpm run test:run src/utils.test.ts
pnpm run test:run -t normalizeOrigin
```

For the WoT-CV replay path, see the
[tracker tests](src/analytics-script/sessionReplayCorrelation.test.ts),
[ingest and read-back tests](src/services/replay/requestCorrelationRoundtrip.test.ts)
and [profile endpoint tests](src/api/sessionReplay/getReplayCorrelationConfig.test.ts).

## Database migrations

Local startup expects the PostgreSQL migrations to have run. The server image's
[entrypoint](docker-entrypoint.sh) applies them before starting the API.
Use the [Drizzle configuration](drizzle.config.ts) to confirm the target is your
local database before running these commands from `server/`.

```bash
# Generate migrations
pnpm run db:generate

# Run migrations
pnpm run db:migrate

# Check migrations
pnpm run db:check
```

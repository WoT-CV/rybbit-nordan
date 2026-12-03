# Rybbit Client

The Next.js app is part of the root pnpm workspace alongside `server` and `shared`.
Use the repository's [Node.js version](../.nvmrc) and follow [local development](../CONTRIBUTE.md#local-development)
to start the API and set `NEXT_PUBLIC_BACKEND_URL` in `client/.env.local`.

From the repository root:

```bash
pnpm install --frozen-lockfile
pnpm dev:client
```

Open [http://localhost:3002](http://localhost:3002).

Other root commands:

```bash
pnpm build:client
pnpm --filter client test:run
pnpm --filter client typecheck
pnpm --filter client extract
```

The root development and build commands compile `@rybbit/shared` first. When
running package checks on a fresh checkout, build it with
`pnpm --filter @rybbit/shared build`. CI checks new ESLint errors against the
pinned upstream baseline with `node scripts/lint-minimal-delta.cjs` from the
repository root. See the [test workflow](../.github/workflows/test.yml).

The [Docker image](Dockerfile) uses Next.js standalone output traced from the
workspace root. Pass `NEXT_PUBLIC_BACKEND_URL` at build time.

The [replay request panel](src/components/replay/correlation/ReplayRequestCorrelation.tsx)
displays request events from recorded sessions. It builds Grafana links using the
site's correlation profile from the backend. See the
[WoT-CV integration overview](../README.md#wot-cv-fork).

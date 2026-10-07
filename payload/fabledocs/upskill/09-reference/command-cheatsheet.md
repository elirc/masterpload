# Command Cheatsheet

All commands run from the repo root. **Every command below is _inferred_** — read from [package.json](../../../package.json) and [CLAUDE.md](../../../CLAUDE.md); none were executed while authoring this suite (docs-only pass; see [verification-log.md](verification-log.md)). Node ≥ 24.15.0 (`.nvmrc`; `engines` in packages/payload), pnpm 10.27.0 (`packageManager`).

## Setup & build

| Command | Purpose |
| --- | --- |
| `pnpm install` | Install workspace deps |
| `pnpm run build:core` | Build core packages (skips plugins/storage) — do this first |
| `pnpm run build:all` | Everything |
| `pnpm run build:<pkg>` | One package, e.g. `build:ui`, `build:db-postgres`, `build:richtext-lexical` |
| `pnpm run build:core:force` | Clean + uncached rebuild (cache-poisoning escape hatch) |
| `pnpm clean` / `clean:build` | Remove build artifacts |

## Dev server

| Command | Purpose |
| --- | --- |
| `pnpm run dev` | Dev server on `test/_community/config.ts`, in-memory MongoDB, auto-login `dev@payloadcms.com`/`test` |
| `pnpm run dev <suite>` | Load `test/<suite>/config.ts` (e.g. `pnpm run dev fields`) |
| `pnpm run dev:postgres` | Postgres-backed dev |
| `pnpm docker:start` / `docker:clean` | Local service containers |
| `pnpm run dev:generate-types <suite>` | Regenerate `payload-types.ts` for a suite |
| `pnpm prepare-run-test-against-prod` then `pnpm dev:prod <suite>` | Prod-mode build (required for RSC/bundling changes) |

## Tests

| Command | Purpose |
| --- | --- |
| `pnpm run test` | Everything (int + components + e2e) — long. Status 2026-10-06: the root `test` script calls `pnpm test:components`, but no `test:components` script is defined in root package.json, so expect that step to fail |
| `pnpm run test:int <suite>` | One integration suite on MongoDB (the daily driver) |
| `pnpm run test:int:postgres <suite>` / `:sqlite` | DB matrix |
| `pnpm run test:e2e [:headed\|:debug]` | Playwright |
| `pnpm run test:unit` / `test:types` | Unit / tstyche type tests (`test:components` is listed in CLAUDE.md but is not a root script) |

## Quality & misc

| Command | Purpose |
| --- | --- |
| `pnpm run lint` / `lint:fix` | ESLint across packages |
| `pnpm run build:app:analyze` | Bundle analysis of the dev app |
| `pnpm run translateNewKeys` | Auto-translate new i18n keys (needs `OPENAI_KEY`) |
| `pnpm turbo <task>` | Any turbo task — always via pnpm from root (repo rule) |

## Migrations (user projects; adapter-implemented)

`payload migrate` · `migrate:create` · `migrate:status` · `migrate:down` · `migrate:refresh` · `migrate:fresh` — implementations in [packages/drizzle/src](../../../packages/drizzle/src) (`migrate*.ts`) and core helpers in [packages/payload/src/database/migrations](../../../packages/payload/src/database/migrations). The CLI entry is [packages/payload/bin.js](../../../packages/payload/bin.js), which loads `dist/bin/index.js`; its `src/bin` source is not in this snapshot. **inferred**

## Environment quick-reference

`PAYLOAD_SECRET` (JWT signing) · `DATABASE_URI`/`POSTGRES_URL` (connections) · `PAYLOAD_DATABASE` (dev-harness DB switch) · `PAYLOAD_PUBLIC_DISABLE_AUTO_LOGIN` (dev auto-login) — details in [04-runtime-and-tooling-map.md](../01-codebase-cartography/04-runtime-and-tooling-map.md).

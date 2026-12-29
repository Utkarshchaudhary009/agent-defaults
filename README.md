# agent-defaults

API-first control plane for managing AI agent models, skills, libraries, instructions, and execution profiles.

Built with Bun, Hono, Drizzle ORM, PostgreSQL, and Zod.

## Status

The database schema, SQL migrations, environment validation, Hono app shell, and health endpoint are implemented. Versioned `/v1` CRUD endpoints described in `docs/api.md` and `docs/plan.md` are planned and not yet wired into `src/app.ts`.

## Current implementation

- `src/app.ts` configures Hono with `GET /health` and JSON error handlers returning `{ "error": { "code", "message" } }` for `404` (`NOT_FOUND`) and `500` (`INTERNAL_SERVER_ERROR`).
- `src/config/env.ts` validates `DATABASE_URL`, `HOST`, `PORT`, and `NODE_ENV` with Zod and exits on invalid config without printing secret values.
- `src/db/schema.ts` and `drizzle/*.sql` define tables for `projects`, `profiles`, `profile_versions`, `models`, `libraries`, `skills`, `skill_versions`, `skill_files`, `instructions`, `e2e_tests`, join tables, `audit_logs`, and `schema_meta`. Migrations include immutability triggers, cascade purge, and draft/publish state.
- Tests live next to source files (`src/config/env.test.ts`, `src/db/schema.test.ts`, `src/routes/health.test.ts`) and run with Vitest.

## Requirements

- Bun `>=1.4`
- PostgreSQL (Neon or local Postgres)

## Environment variables

Copy `.env.example` to `.env`:

- `DATABASE_URL` (required)
- `HOST` (optional, default `127.0.0.1`)
- `PORT` (optional, default `3000`)
- `NODE_ENV` (optional, default `development`)

## Local development

```sh
bun install
bun run db:migrate
bun run dev
```

Verify the server responds:

```sh
curl -s http://127.0.0.1:3000/health
```

## Scripts

- `bun run start` starts the server without hot reload.
- `bun run test` runs the Vitest suite.
- `bun run typecheck` runs `tsc --noEmit`.
- `bun run lint` runs `biome check .` (`lint:fix` and `format` fix issues).
- `bun run db:generate` generates Drizzle migrations.
- `bun run db:studio` opens Drizzle Studio.

## License

See [LICENSE](LICENSE).

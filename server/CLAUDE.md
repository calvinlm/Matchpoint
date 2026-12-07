# Matchpoint API (server/)

Express 5 API (CommonJS) for Matchpoint. Deployed on Render as one long-running process. Database is Supabase Postgres, accessed only through Prisma 7 (`@prisma/adapter-pg`). Working rules for the whole repo are in `../CLAUDE.md`; this file adds what is specific to the backend session.

## You are the backend session
- Work inside `server/`. Do not edit `frontend/`. A separate Claude session owns it.
- The API contract lives in `../docs/api.md`. It is the source of truth.
- Changing an endpoint (path, method, request or response shape, status codes, error messages) means updating `../docs/api.md` in the same change, with a dated Change log entry. Say so clearly in your summary so the frontend session can adapt.
- Prefer additive changes. Breaking changes need to be called out explicitly.
- Check "Open questions" in `../docs/api.md` for requests from the frontend session.

## Layout
- `server.js` starts the HTTP server and shuts down cleanly on SIGINT/SIGTERM. `app.js` sets up JSON parsing, CORS, `/health`, the routers and the 404 fallback.
- `src/routes/`: thin HTTP handlers. `auth`, `players`, `teams`, `tournaments` (tournaments, divisions, registrations, summary, match detail, CSV import/export), `brackets` (brackets, seeding, schedule, standings, match control, queue) and `public`. All are mounted under `/api/v1`.
- `src/services/`: all logic. `scheduling`, `scoring`, `seeding`, `matchGeneration`, `standings`, `audit`, `auth`.
- `src/middleware/requireAuth.js`: Bearer JWT check. It has no role checks yet.
- `src/config/`: `auth` (JWT env), `cors` (allowlist parser), `bracketConfigValidation`.
- `src/import/`: CSV import/export and entry codes.
- `prisma/`: schema, migrations, `seed.js` (admin user), `seed-qa.js` (QA Test Open 2026).

## Stack and runtime
- Node 24.x (`.nvmrc` = 24). Run `fnm use 24` before anything else.
- Express 5, Prisma 7, Postgres (Supabase). No Supabase client code. Do not add any.
- Auth: JWT signed with `TD_JWT_SECRET`. Claims are `{ sub, email, role }` and expire after `TD_JWT_EXPIRES` (default `12h`).

## Commands
- Install: `npm ci` (postinstall runs `prisma generate`)
- Dev: `npm run dev`. API on `http://localhost:8080` (`PORT` overrides).
- Start: `npm start`
- Test: `npm test`. Runs Jest, unit + integration, with `NODE_ENV=test`.
  - It needs `.env.test` (copy `.env.test.example`) pointing at a disposable database whose name contains `test`.
  - `tests/setup.js` refuses anything else, because the suite deletes every row.
- Migrations: `npx prisma migrate dev --name <name>` locally, `npx prisma migrate deploy` in production. Never edit a migration that has run anywhere.
- Seeds:
  - `npm run prisma:seed` creates the admin login. It needs `SEED_ADMIN_EMAIL` and `SEED_ADMIN_PASSWORD` (12+ characters).
  - `npm run seed:qa` recreates QA Test Open 2026 at `/td/qa-test-open-2026`.
- After any Node change: delete `node_modules`, then `npm ci`.

## Environment (`server/.env`, never commit)
- `DATABASE_URL`: Supabase session pooler string (port 5432), used at runtime and for migrations.
- `TD_JWT_SECRET` (required; the app throws on start without it), `TD_JWT_EXPIRES` (optional, default `12h`).
- `CORS_ALLOW_ORIGIN`: comma-separated allowlist. Each entry is an exact origin, a pattern with one `*` in the host (`https://matchpoint-*.vercel.app`) or `*`.
  - When unset in development it allows `http://localhost:3000` and `:3100`.
  - When unset elsewhere it allows nothing.
- `NODE_ENV`, `PORT` (default 8080).
- Seed only: `SEED_ADMIN_EMAIL`, `SEED_ADMIN_PASSWORD`, `SEED_ADMIN_ROLE`.

## Conventions
- Logic goes in services, not routes. Throw `Object.assign(new Error(msg), { status })`; routes map `status` to the response.
- **Error bodies** are `{ "error": "message" }`. A few validators return `{ "errors": [...] }`, and CSV import returns a 422 with `{ errors: [{ row, message }] }`. See `../docs/api.md` → Conventions. Don't add new shapes.
- Error messages are for directors, not developers: "Game 1 must be won by 2, e.g. 12–10", never "games[0]". Many existing messages still use field paths; fix them when you touch them.
- **Audit:** every change to matches, scores, seeding or courts writes an audit entry (`recordAuditLog`), inside the same transaction.
- **Transactions:** any check-then-write (court free? match unscored?) happens inside the Prisma transaction.
- **Tests:** new scheduling, scoring or seeding logic needs unit tests. Flows need an integration test through the API (`tests/helpers/api.js`).

## Gotchas
- `GET /health` must stay cheap, unauthenticated and free of database calls (Render health check). It returns `{ "status": "ok" }`.
- **Live state is in the database** (P1-1): `Match.status`, `queueOrder`, `startedAt`, `completedAt` and `Bracket.queuePaused`. Do not add in-memory state. `grep -n "Overrides\|Override(" src` must stay empty.
  - Queue order is `queueOrder ASC NULLS LAST, createdAt ASC` (`compareQueueOrder` in `scheduling.js`).
  - Responses still carry a legacy integer `priority` until P1-3.
- Nothing writes `round`, `groupIndex`, `heldAt`, `pinnedCourtId`, `calledAt` or `manuallyOrderedAt` yet (P1-2 to P1-4). `MatchStatus.CALLED` is never set.
- **Status shown from `winnerId`.** Some read routes work out the status from `winnerId` instead of reading `Match.status`: `GET …/brackets/:id/matches` and the public brackets and table routes. Don't copy that pattern.
- **Seeding regenerates everything.** It deletes and recreates every match and standing in the bracket, scored ones included (B6, fixed in P1-9).
- **Live updates** (SSE, Phase 2) assume a single long-running process. If you add multi-instance logic, use a shared channel such as Postgres LISTEN/NOTIFY.
- **Data access:** never expose tables through Supabase's Data API. All access goes through Prisma.
- **Secrets:** never log secrets or the full `DATABASE_URL`.
- `src/scripts/verify-tournaments.js` expects old auth env vars (`TD_EMAIL`, `TD_AUTH_PASSWORD`). The Jest suite supersedes it.

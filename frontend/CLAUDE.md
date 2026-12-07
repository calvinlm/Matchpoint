# Matchpoint frontend (frontend/)

Next.js app for Matchpoint: the tournament director console and the public player/spectator pages. Deployed on Vercel. It talks to the Express API over HTTP. Working rules for the whole repo are in `../CLAUDE.md`; this file adds what is specific to the frontend session.

## You are the frontend session
- Work inside `frontend/`. Do not edit `server/`. A separate Claude session owns it.
- The API contract lives in `../docs/api.md`. Build against it.
  - If it is missing something you need, or looks wrong, don't work around it silently.
  - Write the request into the "Open questions" section of `../docs/api.md`, with the date and one line of description, and tell the user.
- All API calls go through `src/lib/api/`, so contract changes touch one place.
  - `client.ts`: `apiClient` and `API_BASE_URL`.
  - Per-resource modules: `tournaments`, `brackets`, `matches`, `players`, `teams`, `public`. These hold zod schemas plus the fetch functions.
  - React Query hooks live in `src/hooks/`.

## Stack and runtime
- Node 24.x (`.nvmrc` = 24). Run `fnm use 24` before anything else.
- Next.js 16, **App Router**, React 18, TypeScript, Tailwind 3.
- TanStack Query 5 for server state. zod validates API responses.
- UI: small shadcn-style components in `src/components/ui/` (Radix primitives, `lucide-react` icons, `cn` helper in `src/lib/`). Drag and drop uses `@dnd-kit`.

## Routes
- `/login`: director sign-in.
- `/td/[slug]/…`: director console, behind `AuthGuard`.
  - overview
  - divisions, and `divisions/[divisionId]` with brackets, seeding, the court board and standings
  - queue, players, teams
  - `matches/[matchId]/print`
- `/public/[slug]/…`: no-login pages: players, standings, table (court and queue view), brackets.
  - `?kiosk=1` turns on auto-refresh by polling every 7.5–15 s.

## Commands
- Install: `npm ci`
- Dev: `npm run dev` (port 3000)
- Lint: `npm run lint`
- Types: `npx tsc --noEmit`
- Build: `npm run build`
- Before every commit that changes the frontend: `npm run lint && npx tsc --noEmit`. CI also runs the build.
- There is no frontend test runner yet.

## Environment (`frontend/.env.local`, never commit)
- `NEXT_PUBLIC_API_BASE_URL`: the API origin, no trailing slash and no `/api/v1`.
  - When unset in development it falls back to `http://localhost:8080`.
  - On Vercel it points at the Render service URL.
- Anything prefixed `NEXT_PUBLIC_` is visible to the browser. Never put secrets there.

## Conventions
- **Messages:** every action shows a plain-language result, success or failure, written for directors, not developers (P1-5).
- **Phone width:** pages must work at 390 px.
- **Errors:** the API returns `{ "error": "message" }`, sometimes `{ "errors": [...] }`. `apiClient` turns both into a thrown `Error` with that message. Show it; don't swallow it.
- **Auth:** the JWT is stored in `localStorage` by `src/lib/auth/AuthContext.tsx` and sent as `Authorization: Bearer <token>`. Storage is reviewed in Phase 6; don't change it before then.

## Gotchas
- **Slow first response:** the API runs on Render's free tier and sleeps after 15 minutes idle, so the first request can take a while. Handle slow responses and transient errors with clear loading and retry states.
- **Strict schemas:** the zod schemas are strict, so a response that doesn't match fails even when the request succeeded. Creating a division used to show an error even though it saved (QA-4). When the contract changes, update the schema in the same change.
- **Legacy `priority`:** match summaries still carry a legacy integer `priority`, and the client's schema requires it. P1-3 moves the client to `queueOrder`. The client's match status enum lacks `CALLED`; the server never sends it yet.
- **zod isn't a declared dependency.** It's imported in `src/lib/api/*.ts` but missing from `package.json`; it's only installed as a dev-only transitive dependency. Add it to `dependencies` before relying on it further.
- **CORS:** the API uses an allowlist that can include Vercel preview patterns (`CORS_ALLOW_ORIGIN`). If a preview deployment can't reach the API, check that variable on Render first.
- **Live updates** (SSE) are planned for Phase 2. Design match and queue views so they can switch from polling to a stream without a rewrite.

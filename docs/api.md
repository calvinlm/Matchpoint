# Matchpoint API contract

Source of truth shared by the backend and frontend sessions. The backend session updates this file whenever an endpoint changes. The frontend session reads it and records needs under "Open questions".

Base URL: `NEXT_PUBLIC_API_BASE_URL`. Locally the API listens on `PORT`, default **8080** (`server/server.js:4`); the frontend falls back to `http://localhost:8080` in development (`frontend/src/lib/api/client.ts:23`).
All routes except `/health` live under `/api/v1`.
Format: JSON. Auth: `Authorization: Bearer <JWT>` unless marked **public**.

Documented from the code at main `2c5796f` (P1-1 merged). Line references are to that commit.

## Conventions

**Success**
- `200` with a JSON body for reads and updates, `201` for creates, `204` with an empty body for deletes.
- One exception: `GET /api/v1/tournaments/:slug/export` returns `200` with `text/csv`.

**Errors.** The server does **not** use `{ error: { code, message } }`. There are no error codes. It returns one of three shapes:

| Shape | When |
| --- | --- |
| `{ "error": "message" }` | Almost everything: 401, 404, 409, most 400s, 500 |
| `{ "errors": ["message", …] }` | `400` from the multi-field validators: create/update tournament, create/update division, create/update player |
| `{ "errors": [{ "row": 2, "message": "…" }, …] }` | `422` from CSV import, one entry per bad row (`row` counts the header as row 1) |

Other error behaviour:
- **Unknown route:** `404 { "error": "Route GET /api/v1/foo not found" }` (`server/app.js:48`).
- **No JSON error handler:** there is no Express error middleware. A malformed JSON body, or an error a handler doesn't catch, falls through to Express's default handler and returns an **HTML** page (400 for bad JSON, 500 otherwise).
- **Plain errors become 400:** many bracket/match routes map any thrown `Error` without a `status` to `400` with its raw message (for example `server/src/routes/brackets.js:337`). Validation messages arrive this way, and so can internal ones.
- **Field-path messages:** messages are not yet written for directors. Many name request fields, such as `games[0].team1 must be a non-negative integer` or `updates[2].matchId is required`.

**IDs.** All IDs are **strings**. Every model uses a cuid (`"cm3x…"`) except `User.id`, which is a UUID. Tournaments are addressed by `slug` (string, unique) in paths.

**Timestamps.** ISO 8601 UTC strings with milliseconds, for example `"2026-10-21T14:15:14.000Z"`. That is Prisma `DateTime` serialized by `JSON.stringify`. Nullable date fields are `null` when unset. Dates sent in requests are parsed with `new Date(value)`, so any string that function accepts is allowed.

**Authorization header**
- `requireAuth` (`server/src/middleware/requireAuth.js`) reads `req.headers.authorization` and needs the exact prefix `Bearer ` (case-sensitive, one space).
- The token must verify against `TD_JWT_SECRET` and carry string claims `sub`, `email` and `role`.
- Failures, all `401`:
  - `{ "error": "Unauthorized" }`: header missing, or not a Bearer token
  - `{ "error": "Invalid or expired token" }`: bad signature or expired
  - `{ "error": "Invalid token payload" }`: claims missing or not strings
- **There are no role checks anywhere.** Any valid token (`ADMIN`, `TOURNAMENT_DIRECTOR` or `REFERREE`) can call every authenticated endpoint, for every tournament.

**CORS** (`server/app.js:16`, `server/src/config/cors.js`)
- `CORS_ALLOW_ORIGIN` is a comma-separated allowlist. Entries can be exact origins, patterns with one `*` in the host, or `*`.
- Allowed origins get `Access-Control-Allow-Credentials: true`.
- When unset in `NODE_ENV=development`, it allows `http://localhost:3000` and `http://localhost:3100`.
- `OPTIONS` returns `204` on every path.

**Audit.** Every write records an `AuditLog` row with `actor` = the token's `email`.

**Live state.** Match status, queue order and queue pause are stored in the database (`Match.status`, `Match.queueOrder`, `Bracket.queuePaused`; P1-1, roadmap B1). Nothing is held in memory, so no endpoint below resets on restart.

## Endpoints

48 endpoints: 1 health, 1 auth, 4 players, 4 teams, 17 under `/tournaments` (tournaments.js), 17 under `/tournaments` (brackets.js), 4 public.

Notation:
- `?` marks an optional field.
- "→" gives the success status and body.
- `404 T` means `{ "error": "Tournament with slug \"<slug>\" not found" }`.
- `500` means `{ "error": "Failed to …" }` with a route-specific message.

### GET /health (public)
Render health check (`server/app.js:37`). Doesn't touch the database or check auth.
→ `200 { "status": "ok" }`

### Auth

#### POST /api/v1/auth/login (public)
`server/src/routes/auth.js:6`
- Body: `{ email: string, password: string }`, both required.
- → `200 { "token": "<JWT>" }`
- The token is signed with `TD_JWT_SECRET`, with claims `{ sub: userId, email, role }`.
- It expires after `TD_JWT_EXPIRES`, default `12h`.
- There is no refresh, logout or "me" endpoint.
- Errors:
  - `400 { error: "email and password are required" }`
  - `401 { error: "Invalid credentials" }`
  - `500 { error: "Failed to login" }`

### Tournaments
`server/src/routes/tournaments.js`

#### GET /api/v1/tournaments (auth)
→ `200 { tournaments: TournamentListItem[] }`, newest first. Errors: `500`.

#### POST /api/v1/tournaments (auth)
- Body: `{ name: string, slug: string, plannedCourtCount?: int ≥ 0, startDate?: date, endDate?: date, location?: string }`
- Creates courts labelled `"1"…"N"` when `plannedCourtCount > 0`.
- → `201 Tournament & { courts: Court[] }`
- Errors:
  - `400 { errors: [...] }`. Messages:
    - `name is required`
    - `slug is required`
    - `plannedCourtCount must be a non-negative integer when provided`
    - `startDate must be a valid ISO 8601 date string` (same for `endDate`)
    - `endDate must be on or after startDate when both are provided`
  - `409 { error: "Tournament with slug \"x\" already exists" }`
  - `500`

#### GET /api/v1/tournaments/:slug (**public**, no auth)
`:946`
- → `200 Tournament & { courts: Court[] }`, courts sorted by label.
- Errors: `400 slug is required`, `404 T`, `500`.

#### PATCH /api/v1/tournaments/:slug (auth)
`:977`
- Body: same fields as POST. `name` is **required**; `slug` is optional (renames).
- Behaves like a full replace: `location`, `startDate`, `endDate` and `plannedCourtCount` are set to `null` when omitted. See Open questions.
- Adds any missing courts `"1"…"N"` for the resulting court count. It never removes courts.
- → `200 Tournament & { courts: Court[] }`
- Errors: `400 { errors }`, `404 T`, `409` slug taken, `500`.

#### DELETE /api/v1/tournaments/:slug (auth)
Cascades to divisions, brackets, matches, courts and registrations.
→ `204`. Errors: `404 T`, `500`.

#### GET /api/v1/tournaments/:slug/summary (auth)
`:1125`. TD overview.
- → `200`:
  ```
  {
    slug, tournamentId, name, location, startDate, endDate,
    totalDivisions, totalBrackets, totalCourts, activeCourts,
    activeMatches,     // unscored matches with a court, across the tournament
    queuedMatches,     // = queue.globalQueue.length, or 0
    divisions: [{ id, name, bracketCount, unlockedBrackets, pendingMatches,
                  brackets: [{ id, type, locked, pendingMatches }] }],
    courts: [{ id, label, active }],
    queue: TournamentQueue | null   // null if building the queue failed
  }
  ```
- `pendingMatches` counts matches with no winner, retired ones included.
- Errors: `404 T`, `500`.

#### GET /api/v1/tournaments/:slug/matches/:matchId (auth)
`:1252`. Match detail, used by the print page.
- → `200`:
  ```
  { id, bracketId, bracketType: BracketType, division: { id, name },
    config: BracketConfig, team1: TeamWithPlayers | null, team2: TeamWithPlayers | null,
    score: Score | null, winnerId: string | null }
  ```
- The response has no `status`, `courtId` or times.
- Errors:
  - `404 { error: "Match <id> not found for tournament \"<slug>\"" }`
  - `500`

#### GET /api/v1/tournaments/:slug/export (auth)
- → `200 text/csv; charset=utf-8`, with `Content-Disposition: attachment; filename="<slug>-registrations.csv"`.
- Same columns as import.
- Errors: `404 T`, `500 { error: "Failed to export CSV" }`.

#### POST /api/v1/tournaments/:slug/import (auth)
`:1462`
- Body: `{ csv: string }`, the raw CSV text.
- Required columns: `divisionName, divisionFormat, divisionLevel, divisionAgeGroup, teamName, player1First, player1Last, player1DOB, player2First, player2Last, player2DOB, seedNote`.
- Divisions are matched on name+level+ageGroup+format, and players on first+last+DOB. Teams are always created new.
- Runs in one transaction.
- → `201 { divisionsCreated, playersCreated, teamsCreated, registrationsCreated, entryCodes: [{ divisionId, entryCode }] }`
- Errors:
  - `400 { error: "csv string is required" }`
  - `400 { error: "Missing required CSV columns: …" | "CSV parsing failed: …" }`
  - `422 { errors: [{ row, message }] }`
  - `404 T`
  - `500 { error: "Failed to import CSV" }`

### Divisions and registrations
`server/src/routes/tournaments.js`

#### GET /api/v1/tournaments/:slug/divisions (auth)
→ `200 { divisions: DivisionListItem[] }`, oldest first. Errors: `404 T`, `500`.

#### POST /api/v1/tournaments/:slug/divisions (auth)
`:347`
- Body: `{ name: string, level: Level, ageGroup: AgeGroup, format: string }`, all required. Level, age group and format are uppercased.
- → `201 Division`: the raw row, **without** `bracketCount`/`teamCount` (QA-4).
- Errors:
  - `400 { errors }`. Messages:
    - `name is required`
    - `level must be one of NOV/INT/ADV/OPN`
    - `ageGroup must be one of JUNIOR/A18/A35/A50`
    - `format is required`
  - `404 T`
  - `409 { error: "Division with the same name/level/ageGroup/format already exists" }`
  - `500`

#### GET /api/v1/tournaments/:slug/divisions/:divisionId (auth)
`:439`
- → `200`:
  ```
  DivisionListItem & {
    brackets: [{ id, type, locked, matchCount, createdAt, updatedAt }],
    teams: [{ registrationId, teamId, teamName, entryCode, seedNote }]
  }
  ```
- Errors: `404 { error: "Division <id> not found for tournament \"<slug>\"" }`, `500`.

#### PATCH /api/v1/tournaments/:slug/divisions/:divisionId (auth)
- Body: any of `{ name?, level?, ageGroup?, format? }`.
- → `200 Division`
- Errors:
  - `400 { errors }`
  - `400 { error: "No valid fields provided for update" }`
  - `404`
  - `500`

#### DELETE /api/v1/tournaments/:slug/divisions/:divisionId (auth)
Cascades to brackets, matches and registrations. → `204`. Errors: `404`, `500`.

#### GET /api/v1/tournaments/:slug/divisions/:divisionId/teams (auth)
`server/src/routes/brackets.js:346`
- Query: `bracketId?`. When given, `seed` is filled in from that bracket's seeding.
- → `200 { teams: [{ teamId, teamName, entryCode, seed: int | null, players: [{ id, firstName, lastName, dateOfBirth }] }] }`, sorted by entry code.
- Errors:
  - `404` division
  - `404 { error: "Bracket <id> not found in this division" }`
  - `500`

#### POST /api/v1/tournaments/:slug/divisions/:divisionId/registrations (auth)
`:622`
- Body:
  ```
  { teamId?: string,                       // register an existing team, or
    team?: { name: string, players?: PlayerInput[] },   // create one
    players?: PlayerInput[],               // overrides team.players
    seedNote?: string }
  ```
- If a roster is given, it **replaces** that team's player list. The team is shared across divisions.
- The entry code is generated per division.
- → `201 { id, entryCode, seedNote, teamId, teamName, players: [{ id, firstName, lastName, dateOfBirth, gender }] }`
- Errors:
  - `400 { error: "team.name is required when teamId is not provided" }`
  - `400 players must include firstName and lastName` / `dateOfBirth must be an ISO 8601 string`
  - `404` division / team / player
  - `500`. Registering the same team twice in a division hits a unique constraint and returns a generic `500`.

#### PATCH /api/v1/tournaments/:slug/divisions/:divisionId/registrations/:registrationId (auth)
- Body: `{ seedNote: string | null }`, required. An empty string clears it.
- → `200 { id, entryCode, seedNote, teamId, teamName }`
- Errors:
  - `400 { error: "seedNote is required to update registration" }`
  - `404 { error: "Registration <id> not found for division <id>" }`
  - `500`

#### DELETE /api/v1/tournaments/:slug/divisions/:divisionId/registrations/:registrationId (auth)
- Query: `removeTeam=true` also deletes the team if it has no other registrations.
- → `204`. Errors: `404`, `500`.

### Brackets
`server/src/routes/brackets.js`

#### GET /api/v1/tournaments/:slug/brackets (**public**, no auth)
`:208`
- → `200 Bracket & { division: Division, seedings: BracketSeeding[] }[]`. A bare array, oldest first.
- Errors: `404 T` (only when the tournament has no brackets and doesn't exist), `500`.

#### POST /api/v1/tournaments/:slug/divisions/:divisionId/brackets (auth)
`:49`
- Body: `{ type: BracketType, config: BracketConfig input, locked?: boolean }`. `type` and `config` are required.
- → `201 Bracket`
- Errors:
  - `400 { error: "type is required" }`
  - `400` config validation, for example `config.rounds must be a non-empty array` or `Unsupported bracket type "X"`
  - `404` tournament/division
  - `500`

#### PATCH /api/v1/tournaments/:slug/brackets/:bracketId (auth)
`:102`
- Body: `{ config?, locked?: boolean }`.
- → `200 Bracket`
- Errors:
  - `400` config validation
  - `404 { error: "Bracket <id> not found for tournament \"<slug>\"" }`
  - `409 { error: "Bracket is locked and cannot be modified" }` when changing `config` on a locked bracket
  - `500`

#### DELETE /api/v1/tournaments/:slug/brackets/:bracketId (auth)
Cascades to matches, standings and seedings. → `204`. Errors: `404`, `500`.

#### PATCH /api/v1/tournaments/:slug/brackets/:bracketId/seeding (auth)
`:417`, service `server/src/services/seeding.js`
- Body: `{ entries: [{ teamId: string, seed: positive int }] }`, non-empty, no duplicate seeds.
- Replaces the seeding, then **deletes and regenerates every match and standing in the bracket**, scored ones included (B6).
- → `200 { bracketId, entries: [{ teamId, seed }], generation: { matchesCreated, advancementsCreated } }`
- Errors:
  - `400`, field-path messages:
    - `entries must be a non-empty array of { teamId, seed }`
    - `entries[0].seed must be a positive integer`
    - `Duplicate seed value 2 detected`
  - `400` from generation:
    - `Elimination bracket first round expects 8 seeded teams but received 6`
    - `Round robin configuration can host at most N teams but received M`
  - `404` bracket
  - `404 { error: "All teams must be registered in the bracket division" }`
  - `409 { error: "Bracket is locked and cannot be reseeded" }`
  - `500`

#### GET /api/v1/tournaments/:slug/brackets/:bracketId/standings (auth)
`:478`
- → `200 { bracketId, type, groups: int, groupSize?: int, standings: (StandingRow & { seed, groupIndex, groupKey })[] }`
- Group membership comes from `seed` and `config.groupSize`, not from `Match.groupIndex`.
- Errors: `404`, `500`.

### Matches
`server/src/routes/brackets.js`; logic in `server/src/services/scheduling.js` and `scoring.js`.
- There is **no** endpoint to create a single match or set `status` directly. Matches are created by seeding.
- Status changes only as a side effect:
  - court assignment → `ACTIVE`
  - unassignment → `PENDING`
  - score → `COMPLETED`
  - retire → `RETIRED`
- Nothing writes `CALLED` yet.

#### GET /api/v1/tournaments/:slug/brackets/:bracketId/matches (auth)
`:249`
- → `200 { bracketId, matches: [{ id, team1: TeamRef | null, team2: TeamRef | null, winnerId, score: Score | null, status: "COMPLETED" | "PENDING", createdAt, updatedAt }] }`, in creation order.
- `status` here is **derived from `winnerId`**, not read from `Match.status`, so retired and on-court matches show as `PENDING`.
- Errors: `404`, `500`.

#### GET /api/v1/tournaments/:slug/brackets/:bracketId/schedule (auth)
`:462`
- → `200 BracketSchedule`
- Only lists active courts.
- Excludes completed and `RETIRED` matches.
- Errors: `404`, `500`.

#### PATCH /api/v1/tournaments/:slug/brackets/:bracketId/matches/:matchId/assignment (auth)
`:586`, service `scheduling.js:314`
- Body: `{ courtId?: string | null, startTime?: date | null }`.
  - With a `courtId`: puts the match on that court, sets `status: ACTIVE` and stamps `startedAt`. `startTime` defaults to the existing value or now.
  - With `courtId` null **or omitted**: returns the match to the queue with `status: PENDING` and clears `startTime` and `startedAt`.
- The court-free, pause and conflict checks run inside the transaction.
- → `200 MatchSummary` (`priority: 0`)
- Errors:
  - `400 { error: "startTime must be a valid ISO date string" }`
  - `400 { error: "Court <id> is not active for this tournament" }`
  - `404` bracket / `Match <id> not found for bracket <id>`
  - `409 { error: "Completed matches cannot be reassigned" }`
  - `409 { error: "This bracket's queue is paused" }`, only when sending a queued match to court
  - `409 { error: "Court is already assigned to an active match" }`
  - `409 { error: "Conflict: <team name> is already on court" | "Conflict: a player is already on court" }`
  - `500`

#### PATCH /api/v1/tournaments/:slug/brackets/:bracketId/schedule/reschedule (auth)
`:625`, service `scheduling.js:565`
- Body: `{ updates: [{ matchId: string, startTime?: date | null, courtId?: string }] }`
- An entry with `courtId` goes through the assignment logic above. `courtId: null` is treated as "no change".
- Updates are applied one at a time, **not** in one transaction.
- → `200 { matches: MatchSummary[] }`
- Errors:
  - `400`:
    - `updates must be a non-empty array`
    - `updates[i].matchId is required`
    - `updates[i].startTime must be a valid ISO date string`
    - `updates[i].courtId must be null or a string`
    - `updates[i].priority is no longer supported; reorder the queue instead`
  - `404`
  - `409 { error: "Retired matches cannot be rescheduled" }`
  - any assignment error
  - `500`

#### PATCH /api/v1/tournaments/:slug/brackets/:bracketId/matches/:matchId/score (auth)
`:653`, service `scoring.js:190`
- Body: `{ games: [{ team1: int ≥ 0, team2: int ≥ 0 }] }`
- Validated against the bracket's `bestOf` and `winBy2`. There is no points-to-win check yet (B8).
- In one transaction it:
  - sets the winner, `status: COMPLETED` and `completedAt`
  - clears the court
  - advances teams to linked matches
  - recalculates standings
- → `200 { id, bracketId, divisionId, winnerId, status: "COMPLETED", score: Score }`
- Errors:
  - `400`:
    - `games must be a non-empty array`
    - `games[i].team1 must be a non-negative integer`
    - `games[i] cannot be a tie`
    - `games[i] must be won by at least 2 points`
    - `Score includes games after a winner was already determined`
    - `Number of games (n) cannot exceed best-of limit (b)`
    - `Submitted games do not produce a winner`
  - `404`
  - `409 { error: "Both teams must be assigned before recording a score" }`
  - `409 { error: "Match has already been completed" }`: no score correction yet (B2)
  - `409 { error: "Match <id> already has a different team assigned to slot <n>" }`
  - `500 { error: "Bracket config is missing a valid bestOf setting" | "Bracket config missing for scoring" }`

#### POST /api/v1/tournaments/:slug/brackets/:bracketId/matches/retire (auth)
`:682`
- Body: `{ matchIds: string[] }`, non-empty.
- Sets `status: RETIRED` and clears the court and `startTime`. All in one transaction.
- → `200 { matches: MatchSummary[] }`
- Errors:
  - `400 { error: "matchIds must be a non-empty array" }`
  - `404`
  - `409 { error: "Completed matches cannot be retired" }`
  - `500`

#### POST /api/v1/tournaments/:slug/brackets/:bracketId/matches/swap (auth)
`:710`
- Body: `{ matchAId: string, matchBId: string }`. Swaps the two matches' courts.
- → `200 { matches: [MatchSummary, MatchSummary] }`
- Errors:
  - `400 { error: "matchAId and matchBId are required" | "Cannot swap a match with itself" }`
  - `404 { error: "Both matches must exist in the bracket" }`
  - `409 { error: "Both matches must be assigned to a court to swap" | "Cannot swap retired matches" }`
  - `500`

### Queue
Stored in the database (`Match.queueOrder`, `Bracket.queuePaused`).
- Queue order is `queueOrder ASC NULLS LAST, createdAt ASC, id ASC` (`compareQueueOrder`, `scheduling.js:5`).
- A match is "queued" when it has no winner, no court and is not `RETIRED`.

#### GET /api/v1/tournaments/:slug/queue (auth)
`:326`, service `scheduling.js:1260`
- → `200 TournamentQueue`
- Errors: `404 T`, `400` (any other error message, see Conventions), `500`.

#### PATCH /api/v1/tournaments/:slug/brackets/:bracketId/queue (auth)
`:739`. Pause or resume one bracket's queue.
- Body: `{ paused: boolean }`. The value is coerced with `Boolean()`, so a missing `paused` **resumes**.
- → `200 { bracketId, queuePaused: boolean }`
- Errors: `404`, `500`.

#### PATCH /api/v1/tournaments/:slug/brackets/:bracketId/queue/reorder (auth)
`:767`, service `scheduling.js:1108`
- Body: `{ order: string[] }`, match IDs with no duplicates. Every ID must be a queued match in this bracket.
- The listed matches move to the front in the given order. The rest keep their relative order behind them.
- The whole bracket queue is renumbered `1000, 2000, …` (P1-3 will replace this).
- → `200 { matches: MatchSummary[] }`, only the listed matches, with `priority` = queue length − index.
- Errors:
  - `400 { error: "order must be a non-empty array of match IDs" | "order must not contain duplicate match IDs" }`
  - `404 { error: "All matches in order must exist for the bracket" }`
  - `409 { error: "Retired matches cannot be prioritized" | "Only queued matches can be reprioritized" }`
  - `500`

### Players
`server/src/routes/players.js`. Players are global, not tied to a tournament.

#### GET /api/v1/players (auth)
- Query: `search?` (case-insensitive match on first or last name), `limit?` (default 100, max 100).
- → `200 { players: [{ id, firstName, lastName, gender, dateOfBirth, createdAt, updatedAt, teams: [{ teamId, teamName }] }] }`, sorted by last name then first name.
- Errors: `500`.

#### POST /api/v1/players (auth)
- Body: `{ firstName: string, lastName: string, gender?: string, dateOfBirth?: date }`
- → `201 Player`
- Errors: `400 { errors: ["firstName is required", "lastName is required", "dateOfBirth must be a valid ISO 8601 string"] }`, `500`.

#### PATCH /api/v1/players/:playerId (auth)
- Body: any of the POST fields. `null` clears `gender`; `null` or `""` clears `dateOfBirth`.
- → `200 Player`
- Errors:
  - `400 { errors }`
  - `400 { error: "No valid fields provided for update" }`
  - `404 { error: "Player <id> not found" }`
  - `500`

#### DELETE /api/v1/players/:playerId (auth)
→ `204`. Errors: `404`, `500`.

### Teams
`server/src/routes/teams.js`. Teams are global; they join divisions through registrations.

#### GET /api/v1/teams (auth)
- Query: `search?` (name, case-insensitive), `tournamentSlug?`, `divisionId?`.
- → `200 { teams: TeamDetail[] }`, sorted by name.
- Errors: `500`.

#### POST /api/v1/teams (auth)
- Body: `{ name: string, players?: PlayerInput[] }`
- → `201 TeamDetail`
- Errors:
  - `400 { error: "name is required" }`
  - `400 players must include firstName and lastName`
  - `404 Player <id> not found`
  - `500`

#### PATCH /api/v1/teams/:teamId (auth)
- Body: `{ name?: string, players?: PlayerInput[] }`. When `players` is sent, it replaces the roster.
- → `200 TeamDetail`
- Errors:
  - `400 { error: "name must be a non-empty string" }`
  - `404 { error: "Team <id> not found" }`
  - `500`

#### DELETE /api/v1/teams/:teamId (auth)
Matches that referenced the team keep the row with that team slot set to `null`. → `204`. Errors: `404`, `500`.

### Public pages (public, no auth)
`server/src/routes/public.js`. These are read-only and send `Cache-Control: public, max-age=N, stale-while-revalidate=N`.
- Every one returns `400 { error: "slug is required" }`, `404 T` and `500`.
- Each body starts with `{ slug, tournamentId, tournamentName, updatedAt: <now ISO>, … }`.

#### GET /api/v1/public/:slug/standings (max-age 10)
- → `{ …, divisions: [{ id, name, level, ageGroup, format, brackets: [{ id, type, groups, groupSize?, standings: (StandingRow & { seed, groupIndex, groupKey })[] }] }] }`
- Rows with `rank: null` are left out.

#### GET /api/v1/public/:slug/players (max-age 30)
- → `{ …, divisions: [{ id, name, level, ageGroup, format, teams: [{ teamId, teamName, entryCode, seedNote, players: [{ id, firstName, lastName, dateOfBirth }] }] }] }`
- Exposes players' **dates of birth** publicly (S4, fixed in P1-11).

#### GET /api/v1/public/:slug/table (max-age 7)
`:257`
- → body:
  ```
  { …,
    courts: [{ id, label, active,
               assignment: { id, bracketId, divisionName, bracketType, team1: TeamRef | null,
                             team2: TeamRef | null, startTime } | null }],
    divisions: [{ id, name, brackets: [{ id, type,
                  queue: [{ id, team1: TeamRef | null, team2: TeamRef | null, startTime, createdAt }] }] }] }
  ```
- Lists every court, inactive ones included.
- The public queue is **not** the TD queue:
  - it is ordered by `startTime`, then `createdAt`, ignoring `queueOrder`
  - it includes `RETIRED` matches (it filters only on `winnerId: null`)

#### GET /api/v1/public/:slug/brackets (max-age 30)
- → `{ …, divisions: [{ id, name, brackets: [{ id, type, locked, config, seedings: [{ teamId, teamName, entryCode, seed }], matches: [{ id, team1: TeamRef | null, team2: TeamRef | null, winnerId, score, status: "COMPLETED" | "PENDING" }] }] }] }`
- `status` is derived from `winnerId`.

### Live updates (Phase 2, planned)
Not implemented. There is no SSE endpoint; clients poll (public pages use `?kiosk=1` auto-refresh). The path, event names and payloads will be defined in Phase 2.

## Shared types

```
MatchStatus  = "PENDING" | "CALLED" | "ACTIVE" | "COMPLETED" | "RETIRED"   // prisma enum; CALLED not written yet
BracketType  = "SINGLE_ELIMINATION" | "DOUBLE_ELIMINATION" | "ROUND_ROBIN"  // DOUBLE uses the single-elim generator
Level        = "NOV" | "INT" | "ADV" | "OPN"
AgeGroup     = "JUNIOR" | "A18" | "A35" | "A50"
Role         = "ADMIN" | "TOURNAMENT_DIRECTOR" | "REFERREE"                 // spelled REFERREE in the schema

Match {                       // database model (prisma/schema.prisma:105); no endpoint returns it raw
  id: string
  bracketId: string
  team1Id, team2Id, winnerId, courtId: string | null
  score: Score | null
  startTime: datetime | null
  status: MatchStatus         // default PENDING
  queueOrder: int | null      // lower plays sooner; null sorts last
  round, groupIndex: int | null              // not written yet (P1-2)
  manuallyOrderedAt, heldAt, calledAt: datetime | null   // not written yet
  pinnedCourtId: string | null               // not written yet
  startedAt, completedAt: datetime | null
  createdAt, updatedAt: datetime
}

MatchSummary {                // scheduling.js:182 mapMatchToSummary; returned by schedule, queue and match-control routes
  id, bracketId, divisionId: string
  courtId: string | null
  startTime: datetime | null
  priority: int               // legacy: queue length − index for queued matches, 0 otherwise. P1-3 removes it.
  queueOrder: int | null
  status: MatchStatus
  team1, team2: TeamDetailLite | null
  score: Score | null
  conflicts: Conflict[]       // only against matches on court in the same bracket
}

QueueEntry = MatchSummary     // an item in BracketSchedule.queue / TournamentQueue.queues[].queue
GlobalQueueEntry = MatchSummary & { divisionName: string, bracketType: BracketType, queuePaused: boolean }

BracketSchedule {
  bracketId, divisionId: string
  queuePaused: boolean
  courts: [{ id, label, active, assignment: MatchSummary | null }]   // active courts only
  queue: QueueEntry[]                                                 // queue order
}

TournamentQueue {
  slug, tournamentId, tournamentName: string
  updatedAt: datetime
  queues: [{ bracketId, bracketType, divisionId, divisionName, queuePaused, queue: QueueEntry[] }]   // brackets oldest first
  globalQueue: GlobalQueueEntry[]   // bracket by bracket (oldest first), each in its own queue order; not interleaved
}

Score {                       // Match.score JSON as written by scoring.js
  games: [{ team1: int, team2: int }]
  bestOf: int
  winBy2: boolean
  completedAt: string | null  // ISO
}

Conflict {
  matchId: string             // the match on court that clashes
  type: "TEAM" | "PLAYER"
  sharedTeamIds?: string[]
  sharedPlayerIds?: string[]
  sharedPlayers: PlayerName[]
  opponents: TeamDetailLite[]
  opponentPlayers: PlayerName[]
}

TeamRef        { id, name, entryCode: string | null }
TeamDetailLite { id, name, entryCode: string | null, players: PlayerName[] }
PlayerName     { id, firstName, lastName }
TeamWithPlayers{ id, name, entryCode: string | null, players: [{ id, firstName, lastName, dateOfBirth }] }

PlayerInput = { id: string }                                                     // existing player
            | { firstName: string, lastName: string, gender?: string, dateOfBirth?: date }   // new player

Tournament { id, slug, name, plannedCourtCount: int | null, startDate, endDate: datetime | null, location: string | null, createdAt, updatedAt }
TournamentListItem = Tournament fields + { divisionCount, courtCount }
Court      { id, tournamentId, label: string, active: boolean, createdAt, updatedAt }
Division   { id, name, level: Level, ageGroup: AgeGroup, format: string, tournamentId, createdAt, updatedAt }
DivisionListItem { id, name, level, ageGroup, format, bracketCount, teamCount, createdAt, updatedAt }
Bracket    { id, divisionId, type: BracketType, config: BracketConfig, locked: boolean, queuePaused: boolean, createdAt, updatedAt }
BracketSeeding { bracketId, teamId, seed: int, createdAt, updatedAt }

BracketConfig                 // validated by server/src/config/bracketConfigValidation.js
  common:      { bestOf: int > 0 (default 1), winBy2: boolean (default true) }
  elimination: + { rounds: [{ name: string (default "Round n"), matchCount: int > 0 }], finalsReset: boolean (double only, default false) }
  round robin: + { groups: int > 0 (default 1), groupSize: int > 0 (default 4) }

StandingRow { teamId, teamName, entryCode: string | null, wins, losses, pointsFor, pointsAgainst: int, quotient: number, rank: int | null }

Player     { id, firstName, lastName, gender: string | null, dateOfBirth: datetime | null, createdAt, updatedAt }
TeamDetail {
  id, name, createdAt, updatedAt
  players: [{ id, firstName, lastName, dateOfBirth, gender }]
  registrations: [{ id, divisionId, divisionName, tournamentSlug, entryCode, seedNote }]
}
```

## Change log
- Initial skeleton.
- 2026-12-07: Filled in from server/app.js. All 48 mounted routes documented from main `2c5796f`. Corrected the skeleton:
  - the error format is `{ error: string }` (plus `{ errors: [...] }` for validation), not `{ error: { code, message } }`
  - the local port is 8080, not 4000
  - IDs are strings (cuid)
  - live state is no longer in memory (P1-1)

## Open questions
(Frontend: add needs here, with date and a one-line description.)

Backend, 2026-12-07, found while documenting. Each item is current behaviour, not yet decided:

**Errors**
- **Three error shapes.** `{ error }`, `{ errors: string[] }` and `{ errors: [{ row, message }] }`, plus HTML pages from Express's default handler for bad JSON and uncaught errors (`server/app.js`, no error middleware). Pick one shape before P1-5 (plain-language messages).
- **Internal errors as 400.** Raw messages from unexpected errors are returned as 400 in several routes, for example `server/src/routes/brackets.js:337`, `:453`, `:615`. A database failure can surface as a 400 with a Prisma message.
**Courts**
- **No court endpoints.** Courts are created only from `plannedCourtCount` and can't be deactivated or renamed through the API.

**Auth**
- **No role checks.** Any valid JWT can modify any tournament (`server/src/middleware/requireAuth.js`). This is planned for Phase 4 (S2, S3).
- **Unauthenticated routes outside `/public`.** `GET /tournaments/:slug` (`tournaments.js:946`) and `GET /tournaments/:slug/brackets` (`brackets.js:208`) need no auth. Is that intended, or should they move under `/public`?
- **Public dates of birth.** `GET /public/:slug/players` returns `dateOfBirth` (`public.js:238`). Tracked as S4 / P1-11.

**Match status and queue**
- **Status derived from `winnerId`.** `GET …/brackets/:id/matches` (`brackets.js:310`) and `GET /public/:slug/brackets` (`public.js:571`) don't read `Match.status`, so retired and on-court matches show `PENDING`.
- **Retired matches can return to court.** The assignment route only blocks matches with a winner (`scheduling.js:380`). Assigning a `RETIRED` match makes it `ACTIVE` again.
- **Public table out of step with the TD queue.** It ignores `queueOrder` and includes `RETIRED` matches (`public.js:303`, `:365`).
- **Omitting `courtId` unassigns.** On the assignment route, omitted `courtId` is treated as `null` (`brackets.js:604`), so a body with only `startTime` takes the match off court.
- **Missing `paused` resumes.** `PATCH …/queue` treats a missing `paused` as `false` (`scheduling.js:1085`).
- **Bulk reschedule.** It isn't transactional, and `courtId: null` is ignored rather than unassigning (`scheduling.js:602`).

**Tournaments, divisions and registrations**
- **PATCH tournament acts like PUT.** It requires `name` and nulls omitted optional fields (`tournaments.js:991-1003`). Is that the intended contract?
- **Duplicate registration returns 500.** Registering a team already in the division hits the unique constraint and returns a generic 500 (`tournaments.js:736`, `@@unique([divisionId, teamId])`).
- **Registration roster replaces the team's roster.** A roster sent with an existing `teamId` replaces that team's roster in every division (`tournaments.js:696`).
- **Create division omits counts.** `POST …/divisions` returns no `bracketCount`/`teamCount`. Tracked as QA-4 / P1-6.

**Seeding**
- **Reseeding wipes scored matches.** Reseeding an unlocked bracket deletes scored matches and standings (`matchGeneration.js:181`). Tracked as B6 / P1-9.

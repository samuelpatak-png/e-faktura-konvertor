# AGENTS.md

## Cursor Cloud specific instructions

This is an npm-workspaces monorepo: `backend` (Express + TypeScript + Prisma/SQLite) and
`frontend` (React + Vite + TypeScript). Node 22 and Java 21 are already installed. The startup
update script runs `npm install` and `prisma generate`; everything below is what it does **not**
do automatically.

### Environment file & secrets (already provisioned in the snapshot)
- `backend/.env` is gitignored and is **not** created by the update script. It was created during
  environment setup (copied from `backend/.env.example`) with freshly generated `JWT_SECRET` and
  `CREDENTIAL_ENCRYPTION_KEY` dev values, and it persists in the VM snapshot. If it is ever
  missing, recreate it: `cp backend/.env.example backend/.env` and fill `JWT_SECRET` (48 random
  bytes hex) and `CREDENTIAL_ENCRYPTION_KEY` (exactly 32 bytes = 64 hex chars); the exact
  `node -e` generator commands are in the comments of `backend/.env.example`. The backend refuses
  to boot without both.
- `SAPI_SK_MODE=mock` (default) means no external network calls — safe to run/test as-is. SMTP and
  Sentry are optional and stay inactive while their `.env` vars are blank; the app boots fine
  without them.

### Database
- Dev DB is SQLite at `backend/prisma/dev.db` (gitignored, persists in the snapshot). Migrations
  live in `backend/prisma/migrations/` and are already applied. After changing
  `backend/prisma/schema.prisma`, apply with `npm run --workspace backend prisma:migrate`
  (interactive `migrate dev`) — this is intentionally NOT in the startup script.

### Running the services (dev mode)
- Backend: `npm run dev:backend` → http://localhost:4000 (tsx watch, API under `/api/*`,
  health at `/api/health`). It also starts a background reminder scheduler.
- Frontend: `npm run dev:frontend` → http://localhost:5173. Vite dev-proxies `/api/*` to the
  backend, so both must run for the UI to work; JWT auth lives in an httpOnly cookie.
- A user must create a company profile (Nastavenia) before the "Nová faktúra" route is reachable
  (guarded by `RequireCompanyProfile`).

### Lint / typecheck / test / build
- Standard commands are in the workspace `package.json` files and `.github/workflows/ci.yml`; use
  those as the source of truth. Backend: `lint`, `typecheck`, `test` (vitest, ~375 tests).
  Frontend: `lint` (oxlint — emits warnings, exits 0), `build` (`tsc -b && vite build`).

### KOSIT / Peppol official validation (`npm run --workspace backend validate:fixtures`)
- Needs Java (present) and downloads the pinned KOSIT validator + Peppol BIS 3.0 config into
  `backend/tools/kosit/` (gitignored) on first run via `scripts/setup-kosit.sh` — requires network
  access to GitHub releases. Idempotent; re-runs reuse the cached tools. This validates the
  fixtures in `backend/test/fixtures/` against the official EN16931/Peppol Schematron.

### Known non-issue
- `npm audit` reports high-severity findings via `deepmerge-ts` pulled in transitively by the
  Prisma CLI and by test-only `mailparser` — CLI/test tooling only, not the running app. See the
  README "Známy nevyriešený issue" section.

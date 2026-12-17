# CLAUDE.md — food

**The generic rules are not in this file.** Git workflow, sessions, worktrees,
credentials and documentation rules are in the platform's `CLAUDE.md`, one
directory up, which loads first. This file holds only what is specific to this
app.

## What this application is

**food** is a kitchen database: ingredients, dishes and sauces with their
recipes, kitchen notes, heating notes, a weekly schedule, and later what is in
the kitchen, desserts, a random picker and restaurants. Most of it is a
catalogue of entities with notes; the schedule and the kitchen's contents are
state that changes daily.

| For | Read |
| --- | --- |
| What each feature does, and what the app is for | `docs/features.md` |
| Pages | `docs/frontend.md` |
| Schema | `docs/data-model.md` |
| Routes and the error shape | `docs/api.md` |
| Tests, and which are load-bearing | `docs/testing.md` |
| Deploying and rolling back | `docs/deployment.md` |
| What is next, what is broken | `docs/to-do-next.md`, `docs/open-items.md` |
| Why | `docs/notes/decisions/` |

A feature that changes is updated in `docs/features.md`, not here.

## Who can see it

**Public to read. No accounts, no login, one user's data.** It is a reference
you can open on a phone in a shop without signing in.

**Every write lives under `/edit/...` or `/api/edit/...`**, which Cloudflare
Access protects. There is no auth code in the app, so a route that creates,
updates or deletes outside those prefixes is a public editor. The prefixes are
declared in `deploy/gated-paths`.

## The contract this app owes the platform

1. **A container listening on port 8001**, publishing nothing to the host.
2. **A health path, `/health`** (not `/api/health`), that answers 200 only when
   the app can actually serve. The platform's `apps.yml` declares it and the
   deploy pipeline reads it from there.
3. **`DATABASE_URL` read from the environment.**
4. **A `main` branch that is production**, moving only by pull request.

The platform's `docs/registry.md` and `docs/shared-stack.md` hold the detail,
including the network alias (`food-app`) the tunnel routes to.

## Stack

**FastAPI + PostgreSQL, React + Vite**: the same shape as the media tracker,
deliberately, so its patterns can be copied.

Migrations: Alembic. `deploy/migrations` is the hook the platform's rollback
calls (`current`, `added`, `downgrade`). Its `current` answers `base` when the
database has no `alembic_version` table, which is what lets a first deploy
through. It must stay executable (`100755` in the commit) and LF-terminated.

## Commands

```powershell
.\dev.ps1                                 # Postgres + uvicorn :8001 + Vite :5174
```

```bash
venv/Scripts/python.exe -m pytest -q      # backend tests
venv/Scripts/ruff.exe check .             # backend lint
cd frontend && npm run lint               # oxlint
cd frontend && npm test                   # vitest, colocated with the source
cd frontend && npm run build              # writes frontend_dist/ for uvicorn
```

**Backend runs need no coordination.** Every run creates and drops its own
`food_test_<epoch>_<hex>` database on the shared PostgreSQL, so any number may
go at once. A test that names a fixed database brings the collisions back,
and is a defect. See the platform's `CLAUDE.md`, "Test runs are isolated by
database".

**Ports are box-wide.** uvicorn is 8001 (food's `apps.yml` entry) and Vite is
5174 (`5173 + (port - 8000)`). Both are `strictPort`/abort-on-taken, because
falling back to another port takes a slot another app on this laptop owns.

**After any frontend change run `npm run build`**, or :8001 serves the old
bundle while :5174 serves the new one, and the difference reads as a bug in
whichever one you looked at second.

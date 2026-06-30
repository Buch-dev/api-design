# Docker Postgres Migration — Progress Notes

Migrating the database from **Neon Postgres** (flaky: cold starts, SSL drops over public internet) to a **local Dockerized Postgres** (always-on, reproducible, no SSL needed).

Stack: Drizzle ORM + `pg` driver. The app is decoupled from the DB via `env.DATABASE_URL`, so migrating is mostly infra, not code.

## Status: ✅ MIGRATION COMPLETE & VERIFIED (Steps 0–5 all done)

### Done
- **Step 0** — Docker working in WSL (Docker Desktop + WSL integration). `docker info` reaches the daemon.
- **Step 1** — Created `docker-compose.yml` (postgres:16, named volume `habit_pgdata`, healthcheck).
- **Step 2** — Hit a port clash: host `5432` was already taken by another project's container (`go24-postgres`). 
  - **Decision:** keep `go24-postgres` untouched; remap OUR host port to **5433** (`ports: '5433:5432'`). Container still uses 5432 internally.
- **Step 3** — Updated `.env` `DATABASE_URL` to:
  ```
  postgresql://postgres:postgres@localhost:5433/habit_tracker_db
  ```
  - Dropped Neon's `?channel_binding=require&sslmode=require` (not needed for localhost; would otherwise cause connection errors).
  - Old Neon URL parked as a comment in `.env` for reference.
  - Confirmed `.env` is gitignored; `docker-compose.yml` is committed (safe infra).
- **Step 4** — `npm run db:push` created all 5 tables; `npm run db:seed` loaded demo data.
  - Verified via `psql`: 5 tables (`users`, `habits`, `entries`, `tags`, `habitTags`) + demo user present.
  - Note: used `push` (not `migrate`) because there is no `migrations/` folder — matches existing workflow.

- **Step 5** — ✅ End-to-end app verification PASSED.
  - `npm run dev` started cleanly on port 3000, no DB errors.
  - Register (write path) → `201 "User created"` with UUID + JWT.
  - Login (read path) → `"message":"success"` with token (bcrypt hash verified).
  - Confirms full round-trip: Node app → pg Pool → localhost:5433 → Docker Postgres.
  - Test commands used:
    ```bash
    curl -s -X POST http://localhost:3000/api/auth/register \
      -H 'Content-Type: application/json' \
      -d '{"email":"test@local.dev","username":"tester","password":"supersecret"}'

    curl -s -X POST http://localhost:3000/api/auth/login \
      -H 'Content-Type: application/json' \
      -d '{"email":"test@local.dev","password":"supersecret"}'
    ```

## Daily workflow commands
- `docker compose up -d` — start DB (after reboot/down)
- `docker compose stop` — stop, keep data
- `docker compose down` — remove container+network, keep data (volume survives)
- `docker compose down -v` — remove EVERYTHING incl. data (fresh start)
- `docker compose logs -f db` — tail logs
- `docker compose ps` — check `(healthy)`
- `docker compose exec db psql -U postgres -d habit_tracker_db` — open psql in the container

## Known issues / optional follow-ups (NOT part of this migration)
1. **Seed password bug:** `src/db/seed.ts` (~line 20) stores the demo password as PLAINTEXT `'password'`, but `login` uses bcrypt `comparePassword`. So `demo@app.com` can never log in. Fix: hash it like `register` does (`hashPassword`). Register a fresh user to test instead.
2. **`.env.example`** still shows the old-style URL — consider updating to the local Docker URL for teammates.
3. **No test harness yet:** `vitest.config.ts` references `./tests/setup/globalSetup.ts` which doesn't exist, and `.env.test` is empty. `npm test` will fail for that reason (unrelated to Docker). Separate task.

## Teaching mode reminder
User wants to be INSTRUCTED step-by-step and do the typing themselves — do NOT implement code changes for them. Explain the "why" behind each step.

# Architecture and code map

**Baseline:** reviewed `main` at `d07d633fb6b0b36aea5f9726122efbb9c49d2e72` (2026-12-24 documentation review). This describes actual code at that revision, not the original proposed architecture. Recheck the relevant source after changes.

## 1. Runtime architecture

```text
Browser (Persian / RTL, HTML + CSS + JavaScript)
  | same-origin HTTP, session cookie + CSRF on mutations
  v
FastAPI: src/smartplanner/api.py (create_app factory; /api/v1)
  | Pydantic contracts; owner-scoped repositories
  +--> deterministic scheduler.py (preview + inspect_layout)
  +--> repository.py / schedule_repository.py
  |    fixed_event_repository.py / recurrence_repository.py
  v
database.py -> SQLite (default, sqlite_store.py adapter)
             -> PostgreSQL (retained legacy integration/CI path)
```

Python >=3.12; FastAPI, Pydantic v2, Uvicorn, pwdlib Argon2, Psycopg; dependency versions in [pyproject.toml](../pyproject.toml). The current frontend is plain browser JavaScript served by FastAPI (not React/Next.js). No Django, OR-Tools, external AI integration or separate frontend server is present on the reviewed main branch.

## 2. Where to look

| Concern | Files |
| --- | --- |
| App factory, HTTP routes, middleware, errors, planner admission control | `src/smartplanner/api.py`, `errors.py` |
| Account contracts, password/session primitives, auth throttle | `src/smartplanner/accounts.py` |
| Core task and preference contracts | `src/smartplanner/models.py`, `task_changes.py` |
| Plan inputs, output and validation | `src/smartplanner/planning_models.py`, `scheduler.py` |
| Saved layout, version/history and commands | `src/smartplanner/schedule_models.py`, `schedule_repository.py` |
| Account/task/preferences, storage connection | `src/smartplanner/repository.py`, `database.py`, `sqlite_store.py` |
| Fixed commitments | `src/smartplanner/fixed_event_models.py`, `fixed_event_repository.py` |
| Recurring activity definitions/materialization | `src/smartplanner/recurrence_models.py`, `recurrence.py`, `recurrence_repository.py` |
| Web client | `src/smartplanner/web/index.html`, `app.js`, `app.css`, `planner_time.mjs`, `planner_export.mjs` |
| Schema/migrations | `db/sqlite_schema.sql`, `db/migrations/001_*.sql` through `006_*.sql`, `src/smartplanner/migrate.py` |
| Runtime config, deployment, backup/restore | `src/smartplanner/settings.py`, `backup.py`, `.env.example`, `Dockerfile`, `compose.yaml`, `compose.prod.yaml`, `scripts/` |
| Tests | `tests/test_scheduler.py`, `test_contracts.py`, `test_recurrence.py`, `test_fixed_events.py`, `test_sqlite_api.py`, `test_storage_api.py`, `test_schedule_storage.py`, `test_recurrence_storage.py`, `test_web.py`, `tests/browser/` and JS unit tests |
| CI | `.github/workflows/tests.yml` (native PostgreSQL + SQLite and Playwright Chromium) |

Abbreviated paths in a row refer to the same parent directory as its first complete path.

## 3. Data and invariants

The schema is version 6. Consult the executable schema and migrations, not only old diagrams:

- `users`: UUID, email, password hash, IANA time zone; unique normalized email.
- `user_preferences`: one record per user; chronotype, focus length, breaks, flexibility, workload, deep-work period, local activity start/end, optimistic version.
- `tasks`: owner, creation request/digest, duration, priority, status, earliest start, deadline, split/preferred period, version, timestamps, soft deletion, optional recurrence and occurrence date.
- `sessions`: digest of session token, owner and expiry; no plaintext token.
- `fixed_events`: owner, title, UTC start/end and version.
- `recurring_activities`: owner, frequency/weekdays, start/end local dates, independent generated tasks, active/deleted state and version. Unique owner/series/date prevents duplicate materialization, even after occurrence deletion.
- `schedules`: owner, horizon, time zone, monotonic change version and current history revision.
- `schedule_versions`: JSON snapshot of the validated schedule state with task/preference source versions; currently up to 20 retained revisions.
- `schedule_commands`: durable idempotency receipts keyed by owner and client request ID.
- `schedule_allocations`: prevent assigning one task to multiple saved schedules; overlapping saved horizons for one user are also disallowed.

SQLite uses WAL, foreign keys, busy timeout and explicit `BEGIN IMMEDIATE` transaction semantics; the adapter translates a limited set of PostgreSQL-style queries. Do not assume arbitrary SQL is portable. PostgreSQL retains its numbered migrations, owner locks and integration tests. SQLite migration currently initializes an empty DB to v6, accepts v6, and rejects unsupported existing versions; do not add a schema change without a safe SQLite upgrade strategy, backup compatibility and regression checks. No automatic PostgreSQL-to-SQLite data migration.

All private reads/writes must use the authenticated owner. Use explicit timezone-aware instants; Pydantic normalizes these to UTC. The account time zone is used for local day boundaries/preferences. Preserve DST and midnight behavior. No naive datetime or accidental local/UTC conversion.

## 4. Scheduling and persistence flow

1. Browser retrieves tasks/preferences and creates an explicit `PreviewRequest` with `start_date`, `days` (1 or 7), unique selected task IDs, availability, optional fixed events, and `previous_blocks`.
2. The API reads account-owned tasks/preferences, loads durable fixed events for the local horizon, merges supplied events, and calls `build_preview`. At most two preview calls per application process run concurrently; overload returns `429 planner_busy`.
3. Scheduler reserves fixed/locked time, retains valid previous placements, searches remaining gaps under bounded candidate/block caps, considers deadlines/priorities and preferences, and returns blocks, fixed events, ignored/unscheduled tasks, source versions and warnings. Whole-minute planning, explicit-offset inputs, bounded 100 tasks/100 fixed events/28 availability windows/512 previous or saved blocks are defined by contracts. The search is heuristic, not exhaustive.
4. Preview response has `persisted: false`; it makes no saved schedule. User may choose to persist the exact selected layout using `ScheduleCreate` or `ScheduleReplace`, with `task_versions`, `preference_version`, `client_request_id`, and `expected_version` for replacement.
5. `ScheduleRepository` checks current sources, validates layout using `inspect_layout`, protects locked/started blocks, checks horizon/allocation constraints, and saves snapshot, allocations, version/history and command receipt transactionally.
6. Undo/redo travels validated history with version checks; it does not revert task or preference records or revive deleted tasks. A stale source/version needs explicit reconciliation, not a blind retry or overwrite.

**Important open consistency risk:** current preview merges database fixed events, but the saved state stores fixed-event snapshots; `ScheduleRepository._sources` / `_view` track task/preference versions, not live fixed-event versions. Reproduce save/edit/undo behavior after fixed-event changes before assuming these snapshots always match current durable commitments. See [CURRENT_STATE.md](CURRENT_STATE.md).

## 5. API quick reference

All below use `/api/v1`. Exact HTTP schemas, query parameters, response models and errors are defined by `api.py` and the Pydantic modules; inspect runtime OpenAPI at `/docs`.

| Path | Method(s) | Purpose |
| --- | --- | --- |
| `/health`, `/ready` | GET | Process health / schema readiness |
| `/auth/register`, `/auth/login`, `/auth/logout` | POST | Account and session lifecycle |
| `/auth/session`, `/me` | GET | Session+CSRF / current account |
| `/me/preferences` | GET, PUT | Read and versioned update |
| `/tasks` | GET, POST | List/create tasks |
| `/tasks/{task_id}` | GET, PATCH, DELETE | Read/versioned edit/soft delete |
| `/fixed-events` | GET, POST | List/create persistent commitments |
| `/fixed-events/{event_id}` | GET, PUT, DELETE | Read/replace/delete commitment |
| `/recurring-activities` | GET, POST | List/create recurrence definitions |
| `/recurring-activities/{recurrence_id}` | GET, PUT, DELETE | Read/replace/delete recurrence |
| `/recurring-activities/{recurrence_id}/occurrences` | POST | Materialize 1/7-day task occurrences |
| `/schedules/preview` | POST | Nonpersistent daily/weekly calculation |
| `/schedules` | GET, POST | List/save schedules |
| `/schedules/{schedule_id}` | GET, PUT | View/replace stored version |
| `/schedules/{schedule_id}/history` | GET | History revisions |
| `/schedules/{schedule_id}/undo`, `/redo` (same prefix) | POST | Versioned history travel |

Login returns a session cookie and CSRF token. Send the cookie and `X-CSRF-Token` on authenticated mutations (including preview); the browser app does this. A stale expected version or conflicting request ID returns 409. Unknown or other-owner task returns the same 404. Reuse an existing `client_request_id` for the *same* retry only, never for a different operation. Handle 401, 403, 409, 422, 429 and 503; do not report success until persistence is confirmed. Browser-generated ICS/CSV exports and printing to PDF are currently client-side.

## 6. Local development and verification

From repo root, choose either Docker or Python development. Do not use production credentials or data.

```bash
docker compose up --build
# http://localhost:8000 (UI), /docs (API); docker compose down retains data
```

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[test]'
export DATABASE_URL='sqlite:///data/smartplanner.db'
export APP_ORIGIN='http://localhost:8000'
python -m smartplanner.migrate
uvicorn smartplanner.api:create_app --factory --host 127.0.0.1 --port 8000 --no-access-log
```

PowerShell instructions and production/backup commands: [README.fa.md](../README.fa.md). Configuration defaults are in `.env.example`; actual environment variables are read by `Settings.from_environment`. Production requires exact HTTPS origin and secure cookies. Compose binds host port to loopback; a reverse proxy provides public HTTPS. The production entrypoint requires a migrated DB and runs a single worker. Do not use multiple replicas with one SQLite file.

Suggested verification commands (run the subset relevant to your change; record actual results):

```bash
python scripts/demo_schedule.py
python -m unittest discover -s tests -p test_contracts.py -v
python -m unittest discover -s tests -p test_scheduler.py -v
python -m unittest discover -s tests -p test_recurrence.py -v
python -m unittest -v tests.test_sqlite_api
node --test tests/test_web_time.mjs tests/test_web_export.mjs
npm ci
npx playwright install chromium
npm run test:e2e
```

Use a dedicated disposable PostgreSQL test DB for the full storage suite:
```bash
export SMARTPLANNER_TEST_DATABASE_URL='postgresql://USER:PASSWORD@localhost:5432/smartplanner_test'
export SMARTPLANNER_TEST_DB_FLAVOR=native
python scripts/run_tests.py
```
The runner intentionally refuses missing test DB config and fails native runs with skipped tests. Ordinary unittest discovery may skip PostgreSQL cases; skipped is not passed. GitHub CI also verifies restart persistence and browser scenarios. See [E2E_TEST_REPORT.md](E2E_TEST_REPORT.md) for historical empirical results and their limits.

## 7. Implementation order and module boundaries

For a scheduler/contract change, inspect model + engine + repository persistence + browser consumer together. For DB schema changes, coordinate migrations for both DB paths, backups and tests. For future AI: build a narrow interpretation/provider layer that returns validated domain requests, then reuses existing authorization, preview and save contracts; never let AI call database methods directly. For proposed adaptive learning functionality, keep evaluation rules separately testable and explicitly separate from the scheduling engine until its contract is defined.

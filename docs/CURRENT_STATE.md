# Current state, decisions and handoff

**Documentation audit:** 2026-12-24. Baseline `main` commit `d07d633fb6b0b36aea5f9726122efbb9c49d2e72`. This was a repository/code/docs review, **not a fresh execution of tests or deployment**. Read [AGENTS.md](../AGENTS.md) first; compare this baseline with the actual branch before work.

## What exists on the reviewed main branch

Version 0.8.0, local deterministic MVP (Python/FastAPI/SQLite; retained PostgreSQL support). Persian RTL browser client.

| Feature | State and evidence entry point |
| --- | --- |
| Authentication, sessions, CSRF and user isolation | Implemented: `accounts.py`, `api.py`, repository, storage/API tests |
| Tasks/preferences/fixed events CRUD | Implemented: routes, typed models, storage tests; preferences include activity hours |
| One-day/seven-day planning | Implemented: bounded deterministic scheduler, explicit availability, constraints, warnings and unscheduled output |
| Minimal-disruption replanning | Implemented using matching `previous_blocks`, not a guarantee of globally optimal placement |
| Saved schedules/versioning, lock/edit and Undo/Redo | Implemented: `schedule_repository.py`, UI; check current fixed-event consistency risk below |
| Recurring activities | Implemented: explicit 1/7-day materialization of independent daily/weekly/selected-weekday occurrences |
| Web UI, mobile layout and Persian RTL | Implemented: plain HTML/CSS/JS; prior Chrome viewport checks, not a full real-device/accessibility audit |
| Export | ICS/CSV downloads; print to PDF via browser (no server-side PDF generator) |
| SQLite persistence and online backup/restore | Implemented: SQLite adapter, schema v6, backup tooling, automated SQLite tests; operational restart/restore gates remain |
| Docker and production config | Files exist; production deployment/HTTPS on intended VPS not established by this audit |
| Natural-language AI / provider layer | **Not implemented** on reviewed main; no API key needed to run it |
| Adaptive behavior / deterministic learning evaluation | **Future proposal**, not implemented on reviewed main |
| Account email verification, password recovery, account deletion/retention | Not established; requires decisions and implementation |
| Schedule deletion/archive, changing saved horizon, complex recurrence | Not implemented in current contracts |

No Django migration is present in reviewed main. Do not assume a later external working copy, older branch or earlier proposal has been merged. If work exists elsewhere, inspect it and reconcile deliberately instead of replacing the current application.

## Historical test evidence (do not represent as new results)

- [E2E_TEST_REPORT.md](E2E_TEST_REPORT.md), dated 2026-10-31, records commit `cbb932f27d444e6cad696b0d7303e13b7edca214`: 92 actual passes (81 Python, 7 JavaScript, 4 Playwright), 85 Python cases skipped locally for unavailable PostgreSQL. [GitHub Actions run 41232047864](https://github.com/sepehrebra/smart__planer/actions/runs/41232047864) succeeded for browser and PostgreSQL jobs, as recorded there. This is historical evidence, not proof for every subsequent commit.
- Prior smoke load used five users and 20 requests: one run passed; another observed controlled `429 planner_busy` when preview concurrency exceeded the cap of two. It did not establish CPU/RAM, sustained-load capacity or the 100–200-user business target.
- [BUILD_STATUS.md](BUILD_STATUS.md) contains historical phase-level evidence including storage, recurrence, scheduler, SQLite and PostgreSQL checks. Earlier sections may predate current features.
- E2E report assessed local development ready, internal testing conditional, pilot and public launch not ready. Reassess with new evidence before changing that assessment.

## Prioritized recommended next work

These priorities are a risk-based proposal, not new implementation and not permission to change architecture automatically.

| Priority | Work item | Exit / acceptance evidence |
| --- | --- | --- |
| P0 | Verify live fixed-event consistency during saved preview/save, edit and undo/redo | Reproduce changed/added/deleted durable event after preview; verify refusal or explicit reconciliation of stale/conflicting data, no silent invalid save. Inspect `api.py` and `schedule_repository.py`. Existing open PR #5 may be relevant; inspect its diff before reusing anything. |
| P0 | Real process restart and operational restore | Stop/restart Uvicorn with same SQLite file; verify accounts, tasks, recurrences, schedules, history and idempotent retry; test off-instance backup/restore without overwriting existing DB. |
| P0 | Planner busy, retries and concurrency | Demonstrate understandable `429 planner_busy` UX with bounded retry/recovery, no lost/duplicated changes, stale-tab conflicts and safe recovery from interrupted requests. |
| P0 | Pilot security and deployment | On intended VPS: Docker, exact HTTPS origin, secure cookie, body-size/rate limiting at proxy, backup outside server, restore/restart/rollback, fresh isolation and abuse-control checks. |
| P1 | Pilot usability and representative load | Closed 5–10-person test (or size explicitly chosen by owner), realistic bursts/sustained traffic, CPU/RAM/p95/error rates, mobile device, keyboard-only flows and actual PDF review. Establish objective launch criteria before any broader release. |
| P1 | Complete account/data lifecycle policy | Password recovery and email verification as appropriate, retention/deletion, backup retention, support and receipt cleanup; clarify public-release requirements. |
| P2 | Natural-language AI integration | Provider-neutral, validated structured interpretation, minimal data exposure, budget/timeout/fallback and manual path. Start with bounded preview-only behavior before mutations. |
| P2 | Adaptive learning evaluation design | Define inputs, deterministic rules, reproducibility, limits, recommendations, visibility/override and privacy before implementation. |

Tasks may be reprioritized by the owner. Never treat P2 items as built or use AI integration to bypass the core quality gates.

## Architecture decision log

| Decision | Rationale / consequence |
| --- | --- |
| Deterministic scheduler first | Reproducible, cheap, testable, independent of AI. A bounded heuristic can fail to find an existing arrangement; report limits honestly. |
| Preserve existing placements | Minimize user disruption; retain lock/past block protections and user control. |
| Explicit preview then save | Separate calculation from persistence; use validated exact layouts, source versions and optimistic history. |
| SQLite default (schema v6) with PostgreSQL legacy path | Low-cost single-server deployment; preserve older compatibility/test path for now. No automatic data migration or shared-file multi-replica deployment. SQLite version upgrades need explicit handling. |
| FastAPI + plain web client in reviewed main | Simplicity and current evidence; old proposals mentioning different frameworks are not instructions to rewrite working code. |
| Session-cookie/CSRF + ownership enforced server-side | Preserve secure same-origin flows and owner isolation; no frontend-only protection. |
| AI outside core scheduling | Interpret and validate untrusted natural language; use existing APIs and local logic. No fixed provider chosen. |
| Keep long-term adaptive evaluation separate until designed | Avoid speculative ML or rule engines before evaluation requirements and interfaces are specified. |

## Known historical documents and open branches

- [README.md](../README.md) / [README.fa.md](../README.fa.md): developer/user usage.
- [SmartPlanner_Step_02.md](SmartPlanner_Step_02.md): earlier architecture proposal; stack choices may differ from modern source.
- [SmartPlanner_Step_03.md](SmartPlanner_Step_03.md) through [Step 06](SmartPlanner_Step_06.md): historical contracts, scheduling, history, recurrence.
- [BUILD_STATUS.md](BUILD_STATUS.md): phase/changelog and historical tests; [E2E_TEST_REPORT.md](E2E_TEST_REPORT.md): actual earlier browser test report.
- Open PRs observed at audit: [#5 fixed-event consistency](https://github.com/sepehrebra/smart__planer/pull/5), [#6 saved schedule replan preview](https://github.com/sepehrebra/smart__planer/pull/6), [#7 frontend](https://github.com/sepehrebra/smart__planer/pull/7). They are older, unmerged branches, not necessarily suitable for current main. Review status and diff before acting; this audit did not merge or close them.

## Handoff protocol (maintain on substantial changes)

Keep this file current without appending full conversations. Replace obsolete state summaries, keep material decisions, and add or update the latest handoff with:

- **Date / branch / tested commit:**
- **Goal and delivered behavior:**
- **Files/interfaces/schema changed:**
- **Verification:** command, environment, outcomes, skips and failures.
- **Open issues / release gates:** explicit, owner-visible.
- **Next small actionable step:** acceptance criteria and relevant files.

Latest handoff: 2026-12-24 — created a repository-native onboarding/documentation set based on current main, clarified planned vs actual features and captured risks. Documentation only; no runtime behavior, dependency, DB schema, existing open PR, or deployment changed. No runtime tests executed in this documentation audit.

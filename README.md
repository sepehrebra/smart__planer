# SmartPlanner

**A daily and weekly planner that keeps the parts of your schedule that still work.**

[راهنمای فارسی](README.fa.md) · [Run locally](#run-locally) · [Scheduling logic](src/smartplanner/scheduler.py) · [Browser test report](docs/E2E_TEST_REPORT.md) · [AI & contributor onboarding](AGENTS.md)

[![Tests](https://github.com/sepehrebra/smart__planer/actions/workflows/tests.yml/badge.svg)](https://github.com/sepehrebra/smart__planer/actions/workflows/tests.yml)

SmartPlanner fits tasks around classes, meetings and deadlines. The Persian, right-to-left web app lets you preview a day or a week, see what didn't fit and decide what to save. The scheduler runs locally with Python, FastAPI and SQLite. No API key is required.

## A meeting lands at 11

Tomorrow has four one-hour tasks. A new meeting takes the 11:00 slot. When the planner receives the previous schedule, it keeps three tasks in place and moves one into the free hour before the meeting.

| Activity | Original plan | New preview |
| --- | --- | --- |
| Task 1 | 09:00–10:00 | 09:00–10:00 |
| **Task 2** | **11:00–12:00** | **10:00–11:00** |
| New meeting | — | 11:00–12:00 |
| Task 3 | 18:00–19:00 | 18:00–19:00 |
| Task 4 | 20:00–21:00 | 20:00–21:00 |

This example uses the [scheduler test](tests/test_scheduler.py) `test_new_event_moves_only_the_affected_task` with availability from 09:00 to 22:00 and no breaks. If Task 2 were locked, the planner would report the conflict and leave the choice to you.

## Run locally

With Git and Docker Compose installed, run the following commands.

```bash
git clone https://github.com/sepehrebra/smart__planer.git
cd smart__planer
docker compose up --build
```

Open [the planner](http://localhost:8000) or [the API docs](http://localhost:8000/docs). Create a local account, add a task and a fixed event, then choose **ساخت پیش‌نمایش** to preview your schedule. Saving is a separate step.

Run `docker compose down` to stop the app. The named volume keeps your SQLite database between runs. Adding `-v` removes it.

<details>
<summary>Try the scheduler without Docker or an account</summary>

Use Python 3.12+ from the repository root in an activated virtual environment.

```bash
python -m pip install -e '.[test]'
python scripts/demo_schedule.py
```

The demo runs in memory. It places English at 09:00, university from 10:00 to 14:00 and math from 14:00 to 16:00 in Tehran time. It also explains why the two-hour math session exceeds the preferred 90-minute focus block.

</details>

## How scheduling works

1. **Reserve fixed time.** The engine checks availability, fixed events and locked blocks. Conflicting locks produce an error.
2. **Keep valid placements.** A preview can reuse `previous_blocks`. The web app passes matching tasks from the loaded schedule when the start date and planning horizon stay the same.
3. **Fit remaining work.** The engine considers deadlines and priority, then searches for slots using preferences such as focus length and breaks. It reports any work left over and explains why.

The [engine](src/smartplanner/scheduler.py) uses a deterministic, bounded search. It can miss a feasible arrangement. An unscheduled task means the search found no suitable slot under its limits.

## Working with a saved plan

- Move or lock a block, inspect the history and undo or redo edits. Version checks prevent a stale tab from overwriting newer changes.
- Generate independent tasks from a recurring activity. Completing Saturday's English practice leaves Monday's session untouched.
- Export a saved plan as ICS or CSV, or print it to PDF from the browser.

## Development

After installing the Python dependencies above, run these checks from the repository root. The last command requires Node.js.

```bash
python -m unittest discover -s tests -p test_scheduler.py -v
python -m unittest discover -s tests -p test_contracts.py -v
python -m unittest discover -s tests -p test_recurrence.py -v
node --test tests/test_web_time.mjs tests/test_web_export.mjs
```

| To explore | Start here |
| --- | --- |
| Scheduling inputs and outputs | [Request and preview models](src/smartplanner/planning_models.py) |
| Account, task and schedule endpoints | [FastAPI routes](src/smartplanner/api.py) |
| Persian interface and exports | [Web client](src/smartplanner/web/) |
| Browser workflows | [Playwright scenarios](tests/browser/planner.spec.mjs) |
| Local setup, backups and database tests | [Persian developer guide](README.fa.md) |

**Status · v0.8.0** — Local MVP. Scheduling is rule-based. Natural-language input is outside this version. The [end-to-end report](docs/E2E_TEST_REPORT.md) records the tested workflows and open questions around concurrent previews, recovery and deployment.

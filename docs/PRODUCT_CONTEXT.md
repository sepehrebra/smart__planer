# Product context and requirements

Start at [AGENTS.md](../AGENTS.md). This is the intended product specification, **not an inventory of implemented features**. See [CURRENT_STATE.md](CURRENT_STATE.md) for what the checked-in application actually supports.

## 1. Why Deltora exists

People have tasks, courses, work, deadlines, recurring commitments, limited time and changing energy/preference patterns. Maintaining a useful plan manually is tedious, and regenerating the entire calendar after every small change makes users lose trust. Deltora is an adaptive personal planner intended to turn those inputs into realistic daily/weekly schedules and adjust only what is needed when life changes.

The repository/application currently uses the name SmartPlanner. Deltora is the product/project name used in planning. A brand/package rename is not part of this documentation.

Example: a student has class 10:00–14:00 tomorrow, two hours of math, one hour of English and exercise. A useful plan places tasks around the class, respects deadlines and preferences, and explains any unfitted work. If an 11:00 meeting appears in another schedule, preserve unaffected blocks where valid rather than rebuilding the whole day.

## 2. Intended users and scope

Initial users: individuals managing study, work and personal obligations. Start with a small internal/closed pilot before a public launch. The original engineering target was roughly 100–200 users, 30–60 changes per active user/day (up to approximately 12,000 changes/day); these are planning targets, **not verified capacity**. Keep the product maintainable by one or two developers.

Core product journey:

1. Register/login; choose an IANA time zone and simple planning preferences.
2. Create tasks and fixed commitments, manually first and later through natural-language commands.
3. Choose date, one-day or seven-day horizon and availability; preview a feasible schedule.
4. Inspect placements, conflicts, warnings and unscheduled work. Save deliberately.
5. Move, lock/unlock, resize, change task priority/deadline/duration, mark complete/cancel, delete tasks, or request a lighter day where supported. Replan affected tasks; do not silently overwrite changes.
6. Review history, undo/redo and export (ICS, CSV, PDF/print). Use manual features even if an AI provider is down.

## 3. Scheduling requirements

- Tasks: title, duration, optional earliest start/deadline, priority 1–10, status, splittable flag and preferred period; fixed events and recurring patterns are separate concepts.
- Hard constraints: no overlapping task blocks or collisions with fixed/locked time; respect availability, time windows, deadlines and valid locked/past placements. Infeasible or invalid actions must produce useful feedback instead of a plausible but invalid result.
- Soft objectives: maximize useful scheduled work, favor higher priorities and deadlines, prefer meaningful focus/break lengths and productive hours, fit workload/flexibility, reduce disruption and unnecessary context switching. A preference is not a hard guarantee.
- Local replanning: keep valid previous placements; move only affected blocks when possible. A deterministic bounded heuristic (current approach) is acceptable; it is not proof of mathematical optimality. Consider a different solver only if justified by measured problems.
- Recurrence: support simple daily/weekly/selected-weekday patterns and independent occurrences. More complex recurrence or automatic generation is future scope unless prioritized.
- Account profile: six simple planning preferences (chronotype, focus-block length, breaks, flexibility, workload, deep-work period), plus activity hours and account time zone. Do not impose a complicated psychological model or MBTI.

## 4. AI integration (planned; not in the reviewed baseline)

The long-term product uses AI primarily to translate unstructured user requests into structured tasks, preferences and proposed planning changes. Use a provider abstraction with config-driven provider/model selection; no dependency on a single LLM vendor. External inference only. Prefer inexpensive models, and use more capable models only when warranted; free tiers may change.

Intended flow:
```text
Natural-language request
    -> bounded relevant context (affected dates/tasks/preferences only)
    -> AIProvider / structured output
    -> schema validation + explicit clarification if needed
    -> authenticated domain commands / deterministic scheduler
    -> preview and confirmation for consequential changes
    -> existing versioned persistence
```

LLMs may interpret ambiguous requests, extract tasks, translate vague preferences and explain results. Do not call an LLM for routine drag/edit/complete/delete/priority/lock actions or for the scheduler itself. Never allow model output to invent user IDs, override authorization, violate constraints, directly execute SQL, or commit a change simply because the model suggested it.

Future AI work should include schemas, validation/error handling, provider abstraction, configurable model routing, timeouts, limited retries/fallback, per-user usage limits, token budget/metrics, privacy-aware minimal prompts and manual fallback. Do not claim these currently exist. Evaluate actual provider access, costs and API behavior when implementing rather than assuming permanent free access.

## 5. Adaptive learning direction (later product exploration)

Beyond static schedule preferences, the broader Deltora vision is to adapt from actual behavior. Candidate signals: task completion by time/type, delays, repeated rescheduling and user-provided progress feedback. A future deterministic progress-evaluation component could help users identify where their learning path is weak and adjust recommendations; treat this as a separate domain module/design problem, not an already implemented AI or ML feature.

Before building it, define the learning objective, evidence/input format (e.g. progress reports and observable outcomes), evaluation rules, reproducibility, confidence/limits, user visibility and override, privacy and how recommendations affect scheduling. Do not invent a final scoring algorithm or silently change preferences based on inference. No sophisticated ML, psychological diagnosis or automatic consequential decisions are required for the initial planner.

## 6. Operating, security and UX constraints

- Target: low-cost Linux CPU VPS, originally 2–4 vCPU, 2–4 GB RAM and 30–50 GB SSD; no local GPU. Measure on the real deployment before making capacity claims.
- Modular monolith, simple operations, limited external dependencies. Avoid expensive infrastructure and unnecessary API calls. Keep manual core functionality operational offline from AI providers.
- Protect private planning and learning data: owner-scoped access, secure sessions, minimal logs, server-only secrets, safe prompt/context handling, retention/deletion decisions and backups.
- Preserve mobile responsiveness, Persian RTL, understandable Persian messages, explicit loading/empty/error/unsaved states, keyboard-accessible alternatives to drag-and-drop, and recovery after stale edits or network interruptions.
- Deployment must be reproducible, with HTTPS, health/readiness endpoints, tested backup/restore and rollback. No public release based solely on a successful build or local smoke test.

## 7. Acceptance and scope management

The core planner must allow a user to establish preferences, manage tasks/events, generate and save realistic daily/weekly plans, replan affected tasks, undo safe schedule changes, export and retain data through failures. The intended AI-enabled product additionally supports natural-language requests and optional adaptive behavior without sacrificing determinism or affordability.

Use [CURRENT_STATE.md](CURRENT_STATE.md) to choose work in priority order and [ARCHITECTURE_MAP.md](ARCHITECTURE_MAP.md) for actual interfaces. Release readiness must be established separately from implementation completion. Business pricing, definitive market validation, provider choice, learning evaluation algorithm and post-pilot expansion are decisions to make with evidence rather than assumptions.

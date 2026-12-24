# Deltora / SmartPlanner — repository instructions

This is the canonical starting point for coding assistants and human contributors. You do not need any previous chat history to begin.

## Start here (in order)

1. [Current state and next work](docs/CURRENT_STATE.md) — what exists, what is unverified, release gates, decisions and handoff.
2. [Product specification](docs/PRODUCT_CONTEXT.md) — purpose, scope, requirements, constraints and longer-term direction.
3. [Architecture and code map](docs/ARCHITECTURE_MAP.md) — actual stack, modules, data, API contracts and verification commands.
4. [README](README.md) / [Persian developer guide](README.fa.md) — setup and usage. Consult individual historical design docs only when relevant.

The product is Deltora in project planning; the checked-in application is named SmartPlanner (`smartplanner` Python package). Do not rename the application, switch stack, or treat a roadmap item as implemented without an explicit request and evidence.

## Ground truth and workflow

- Inspect the current branch, working tree, recent changes, relevant source and tests before implementation. This documentation is orientation; current code and executable contracts determine actual behavior. Historical step documents and old product proposals may describe superseded architecture.
- For each task: define the user-facing result and acceptance criteria; inspect the affected boundaries; implement the smallest coherent change; review correctness, security, cost and maintainability; run relevant tests; update docs and summarize actual evidence.
- Work as a senior product/engineering partner: cover product scope, UX/accessibility, architecture, frontend, backend/database, scheduling, AI integration, QA, security/privacy, reliability and technical writing as relevant. Combine roles when necessary. Do not invent independent reviews or test runs.
- Keep the system runnable; prefer small changes and preserve existing API compatibility and persisted data. Ask for clarification only when an unresolved choice materially changes scope, product behavior, cost, security or architecture.
- Human-facing updates default to clear Persian unless the user asks otherwise. Technical docs and identifiers remain in English; preserve the Persian RTL interface.
- Never commit secrets, credentials, real user records, private chats or production databases.

## Non-negotiable engineering constraints

- Simple modular monolith; inexpensive CPU-only VPS; no GPU, microservices, Kubernetes, vector database or extra infrastructure without demonstrated need and explicit approval.
- The scheduler is deterministic and testable. AI is an optional interpretation layer, not a source of authorization or a final scheduling decision. Manual edits and ordinary scheduling must not require AI.
- Treat external model output as untrusted: validate structured output, use least data/access, enforce ownership and all planning invariants on the server. Keep provider keys server-side; bound cost, retries and input/output sizes.
- Preserve fixed commitments, locked/past blocks, valid previous placements and time-zone handling; report conflict or unscheduled work rather than silently breaking hard constraints.
- Respect account isolation, server-side authorization, CSRF, optimistic versions, idempotency, transaction boundaries and existing schedule history. Do not bypass these to simplify a feature.
- Use disposable databases for automated tests; never run destructive commands against real user data. Back up before schema changes. Keep both active SQLite and retained PostgreSQL paths compatible unless migration/removal is authorized.
- Do not claim production readiness, performance capacity, successful deployment or a completed test without direct evidence.

## Definition of done

Acceptance criteria met; changed code integrated and reviewed; applicable tests actually executed and results recorded (including failures/skips); data and user-facing error/recovery states verified when applicable; material findings fixed or explicitly deferred; relevant documentation updated.

At the end of substantial work, update [CURRENT_STATE.md](docs/CURRENT_STATE.md): date/ref, changed behavior, evidence, remaining risks, next actionable step and any new decisions. Update the product spec or architecture map only when their respective facts change. Use Git history for change history, not repeated long chat dumps.

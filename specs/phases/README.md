# MarketLane Campaign Lab — Implementation Plan (phase index)

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the MarketLane Campaign Lab by the final submission on 27 Dec 2026. The build covers:
- verified data import and audit;
- clusters;
- eligibility;
- frozen per-cluster experiments;
- a step-by-step response simulator;
- honest evaluation;
- approved rollout through a durable send pipeline;
- a classroom live path;
- a grounded Q&A assistant;
- a React dashboard;
- evidence for all 24 scenarios.

**Architecture:** One Python codebase (FastAPI API, send worker and Typer CLI) shares deterministic domain services over PostgreSQL 16.
- Postgres is the system of record, the queue and the security boundary (schemas, grants, triggers, constraints).
- LLMs are used only by the read-only assistant and the human-approved copywriter, both built with LangGraph.
- The React app is a tabbed dashboard over the API.

**Tech stack:**
- Python 3.12 (uv), FastAPI, SQLAlchemy 2.0 Core, psycopg 3, Alembic (plain SQL), pydantic-settings, Typer;
- pandas, numpy, scipy, scikit-learn;
- LangGraph and LangChain (`init_chat_model`), sqlglot, argon2-cffi, itsdangerous, cryptography (Fernet), httpx;
- pytest;
- React with Vite and TypeScript, Tailwind, shadcn/ui, TanStack Query, React Router, Recharts, openapi-typescript and openapi-fetch, Vitest with Testing Library;
- Docker Compose (Postgres 16, Mailpit).

**Spec:**
- [../2026-12-19-marketlane-design.md](../2026-12-19-marketlane-design.md): design, the why;
- [../architecture.md](../architecture.md): names, tables, interfaces;
- [../product.md](../product.md): FR-001…FR-042.

Read all three before a phase. The phases use the names that architecture.md defines. If a phase needs a new name, add it to architecture.md in the same commit.

## Global Constraints

Every task's requirements implicitly include these.

- **Runtimes.** Python 3.12 via `uv`; Node 24; PostgreSQL 16.
- **Analytics library versions.** Pin the pack's build versions: pandas 2.2.3, numpy 2.3.5, scipy 1.17.0, scikit-learn 1.8.0.
- **Business time.**
  - Timezone `Asia/Kolkata`.
  - Feature cutoff `2026-01-01T00:00:00+05:30`, exclusive.
  - Every interval is half-open `[start, end)`.
- **Lab experiment.**
  - Scheduled test send time and assignment time: `2026-01-05T10:00:00+05:30`.
  - Purchase window 7 days; refund maturity 14 days; both measured from each assignment's `assigned_at`.
  - Initial lab clock: `2026-01-05T09:00:00+05:30` (P00 call).
- **Modes.** `OFFLINE_SYNTHETIC`, `SIMULATED`, `LIVE_TEST`. Every outcome or send row carries one. Modes are never summed or pooled in statistics.
- **Source data.**
  - The `source` schema is read-only to `ml_app` and invisible to `ml_reader`.
  - Import is refused unless SHA-256 and all 24 table counts (426,210 rows) match.
- **Contact rules.**
  - At most 2 promotions per recipient per channel per rolling 7 days, across campaigns, within mode. SIMULATED also counts OFFLINE_SYNTHETIC seed sends.
  - Quiet hours `22:00 ≤ t < 08:00` IST; a send inside them is rescheduled to the next 08:00.
  - Contact cost ₹0.08 per send attempt, including bounces.
- **Offers.**
  - Discount = `min(gross × pct, cap)`, only when the category matches, gross ≥ ₹500 and the order is placed on or before `valid_until`.
  - Refund ≤ paid; recovered COGS 85%; return handling ₹35.
  - Budget reserves the offer cap per send.
- **Experiment design.**
  - MDE ceiling 0.08, 80% power, Bonferroni α = 0.05/m iterated to a fixed point.
  - Layouts: L3 = A 0.25 / B 0.25 / CONTROL 0.25 / POOL 0.25; L2 = T 0.35 / CONTROL 0.35 / POOL 0.30; L0 = no test (`INSUFFICIENT_SAMPLE`).
  - Arm counts are `floor(n × fraction)`; the remainder goes to POOL.
- **Statistics.**
  - SRM is flagged at chi-square p < 0.001.
  - Primary effect: Newcombe hybrid-score 95% interval; two-proportion z, or Fisher when an expected cell is < 5.
  - Profit effect: percentile bootstrap, 10,000 resamples.
  - Holm correction across the experiment, family α = 0.05.
  - Opt-out harm limit: 2% of delivered.
  - Minimum meaningful lift: `max(0.02, (p0·d + c)/(m − d))`.
- **Sending.**
  - `MAX_SEND_ATTEMPTS=3`, `MAX_MODEL_CALLS_PER_CAMPAIGN=20`, `MAX_DEMO_SPEND_INR=500`.
  - Logical-send key `UNIQUE(campaign_ref, recipient_key, message_id, message_version)`.
- **Versions.** `FS-v1`, `CL-v1`, `RULES-v1`, `SIM-v1`, `WRAP-v1`; prompt files `*_v1.md`.
- **Access.**
  - Roles are `VIEWER`, `ANALYST`, `APPROVER`, read from `runtime.app_users` on every request. Deny by default; the drafter can never approve.
  - Every non-GET request needs `X-Requested-With: marketlane`.
  - Argon2id passwords; 5 failed logins lock the account for 15 minutes; sessions last 8 hours.
- **Secrets and identities.**
  - Secrets exist only in the server `.env`, never in the React build, prompts, logs, evidence or git.
  - No real email address appears in code, fixtures or evidence; aliases look like `PEER-01`.
  - `.test` addresses and `TEST_PUSH_` tokens never reach a provider.
- **IDs.** Readable prefixed IDs (`EXP-001`, `SND-…`, `ASG-…`), via `app.ids`.
- **Data access.** SQLAlchemy Core (no ORM). Migrations are plain SQL files run by Alembic.
- **Live copy.** Exact live-email banner text: `Classroom demonstration — fictional, non-redeemable offer`.

## Review Focus

The spec implies these inputs, but no single feature test would naturally exercise them. Each has a pinned test in the owning task.

1. **IST day boundaries in date questions.** "What did we send on 5 Dec?" must count a send at 23:30 IST on 5 Dec as 5 Dec. A row at 18:45 UTC on 5 Dec is 00:15 IST on 6 Dec and must count as 6 Dec. Pinned in P09 Task 9.1 (`test_events_daily_ist_boundaries`) and Task 9.2 (`test_sends_on_date_uses_ist_day`).
2. **Lab clock moved backwards or jumped past maturity.**
   - Moving backwards is refused.
   - Jumping straight from 5 Jan to 25 Jan must give exactly the same events as stepping 12 → 19 → 25 Jan.
   - Re-releasing adds nothing.

   Pinned in P00 Task 0.3 (`test_clock_rejects_backwards`) and P06 Task 6.4 (`test_jump_equals_stepwise_release`).
3. **Empty or degenerate arms.** Arms with zero buyers, zero sends, or an n of 0 after suppression must produce intervals or a BLOCKED reason, never an exception or NaN in the UI. Pinned in P07 Task 7.1 (`test_zero_event_arms_are_finite`, `test_empty_arm_raises_empty_arm`) and Task 7.3 (`test_empty_arm_blocked_not_crash`).
4. **Unicode and Hindi copy.**
   - NFC/NFD forms and spacing differences must give the same content fingerprint.
   - Devanagari digits in an offer claim (`२५% छूट`) must be caught by the OFFER check.

   Pinned in P03 Task 3.3 (`test_devanagari_digits_are_parsed`) and P04 Task 4.1 (`test_fingerprint_nfc_and_whitespace_invariant`).
5. **Opt-out between claim and provider call.** An opt-out recorded after the worker's claim transaction commits, but before the provider call, must stop the send: SUPPRESSED, and the reservation released. Pinned in P05 Task 5.3 (`test_optout_between_claim_and_provider_call_is_suppressed`).

## Phases, dates and design mapping

The phase numbers differ from the design's section numbers: the design's Section 7 (sending) is split across P05 and P08.

| Phase | File | Design section(s) | Target | Depends on | Scenarios closed |
|---|---|---|---|---|---|
| P00 Foundation | [P00-foundation.md](P00-foundation.md) | §6 (S0), §15 chrome, §16 harness | Sun 20 Dec | — | SC24 (route half) |
| P01 Data import and audit | [P01-data-import-audit.md](P01-data-import-audit.md) | §7 (S1) | Sun 20 Dec | P00 | SC21 (clean half) |
| P02 Features and clusters | [P02-features-clusters.md](P02-features-clusters.md) | §8 (S2) | Mon 21 Dec | P01 | SC01, SC21 |
| P03 Eligibility and policy | [P03-eligibility-policy.md](P03-eligibility-policy.md) | §9 (S3) | Mon 21 Dec | P01 | SC03, SC04, SC14 |
| P04 Messages, copywriter, experiments | [P04-messages-experiments.md](P04-messages-experiments.md) | §10 (S4) | Tue 22 Dec | P02, P03 | SC02, SC08 (plan), SC09 (plan), SC22 (assignment) |
| P05 Dispatch core | [P05-dispatch-core.md](P05-dispatch-core.md) | §13 (S7, sending) | Wed 23 Dec | P04 | SC05, SC06, SC07 (rule), SC13, SC19, SC23 (send) |
| P06 Simulator | [P06-simulator.md](P06-simulator.md) | §11 (S5) | Wed 23 – Thu 24 Dec | P05 | SC07 (fatigue), SC09, SC11, SC12 (events), SC15 |
| P07 Evaluation | [P07-evaluation.md](P07-evaluation.md) | §12 (S6) | Thu 24 Dec | P06 | SC08, SC10, SC11, SC12, SC22 |
| P08 Approval, rollout, live path | [P08-rollout-live.md](P08-rollout-live.md) | §13 (S7, approval and live) | Fri 25 Dec | P07 | SC16, SC17, SC24 (approve) |
| P09 Q&A assistant | [P09-assistant.md](P09-assistant.md) | §14 (S8) | Fri 25 – Sat 26 Dec | P07 (P08 for live views) | SC18, SC20, SC23 (model), SC24 (assistant) |
| P10 Frontend polish | [P10-frontend-polish.md](P10-frontend-polish.md) | §15 (S9) | Sat 26 Dec | P09 | — |
| P11 Evidence, docs, packaging | [P11-evidence-packaging.md](P11-evidence-packaging.md) | §16 (S10) | Sat 26 – Sun 27 Dec | all | all 24 rows final |

```mermaid
flowchart LR
  P00 --> P01 --> P02 --> P04
  P01 --> P03 --> P04 --> P05 --> P06 --> P07 --> P08 --> P10
  P07 --> P09 --> P10 --> P11
  P08 --> P11
```

**Every phase ships its UI slice.** A phase is not done until its screens show its data. P10 only polishes; it adds no first-time screens.

**Day-1 checks** (P00, before writing code that depends on them):
- Jev API access and its request shape on docs.typesafe.ai;
- Tavily terms and free quota;
- Supabase free-tier limits and pausing behaviour;
- a shortlist of real email providers with sender verification.

Record each with today's date in `evidence/tool_checks.md`.

## Cut list (if behind schedule, cut in this order)

Each cut is recorded honestly in `scenario_results.csv` and the report.

1. **FR-042, the Jev vs OpenAI comparison.** Keep `JEV_ENABLED=false`; OpenAI structured output does the routing. Report the comparison as not run.
2. **FR-041, the real email provider.** Mailpit stays the placeholder; live-delivery capability is NOT_IMPLEMENTED.
3. **Charts and polish in P10.** The tables still show every number.
4. **The guarded SQL fallback (P09 Task 9.3).** Vetted tools only; questions outside them get the unknown-data reply.
5. **The copywriter's web search (P04 Task 4.2).** Draft from the profile and the offer only. The TOPICAL vs PLAIN test then becomes a copy-tone test with no references.

**Never cut:**
- eligibility re-check at dispatch;
- the idempotent send key and reservations;
- the frozen plan;
- intention-to-treat analysis with control;
- the profit guardrail;
- role enforcement;
- the live gate;
- the secret and email scan in packaging.

## Conventions

- **Branches.** One per phase (`p00-foundation`, `p01-import-audit`, …), merged to `main` when its Definition of Done holds. Commit once per task, at the task's final step.
- **Commit messages.** Imperative and scoped, e.g. `policy: add FREQUENCY rule with reservations`.
- **Backend tests.** Run with `cd backend && uv run pytest <path>::<test> -v`; the whole suite with `uv run pytest -q`. Slow tests (`@pytest.mark.slow`: SC19 concurrency, full release, bootstrap) run with `-m slow`.
- **Test databases.** The `dbs` fixture (P00 Task 0.2) clones the template database per test. Tests never touch the dev database.
- **Database-touching code.** Domain functions take `conn: Connection` as their first parameter. Architecture.md omits `conn` in its signature summaries; the phase files show it.
- **Frontend tests.** Run with `cd frontend && npm run typecheck && npm test -- --run`. Regenerate the API types with `npm run gen:api` whenever a backend route changes, and commit the generated file.
- **Scenario cases.** Every phase that closes a scenario implements `backend/app/scenarios/cases/scNN.py`. Its harness row must flip from NOT_IMPLEMENTED to PASS (or an honest FAIL) in that phase. Run them with `uv run marketlane scenarios run --only SCNN`.
- **Lifecycle test fixtures.** Fixtures named in tests live in `backend/tests/conftest.py`, each building on the previous one: `built` (FS-v1), `frozen` (CL-v1), `registered`, `approved`, `started`, `started_at_10` (clock at 10:00), `sent_exp` (worker drained), `matured` (clock 19 Jan), `decided` (analysis run) and `approved_rollout`. Add each in the phase that first needs it. Helpers such as `q`, `ist`, `analyst()`, `audit_rows` and `last_audit` live in `tests/helpers.py`.
- **Daily habit.** Run `uv run marketlane scenarios run` at the end of each day and commit `evidence/scenario_results.csv`.
- **Don't commit:** `.env`, `runtime/`, `node_modules/`, `.venv/`, the peer registry, or anything with a real email address.

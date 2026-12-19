# MarketLane Campaign Lab — Implemented architecture

Team: solo build | Code revision: _(fill at submission)_ | Updated: 19 Dec 2026 (target architecture; update to final build before submission)

Rationale for every choice lives in the design doc: [2026-12-19-marketlane-design.md](2026-12-19-marketlane-design.md). This document defines the structure the build follows. The phases in [phases/](phases/README.md) use the names defined here.

---

## 1. Architecture diagram and rationale

```mermaid
flowchart LR
  subgraph Client["Browser (React + Vite + TS)"]
    UI["Staff app: Overview · Clusters · Experiments · Sends · Customers · Ask · Audit"]
    PUB["Public pages: register · confirm · mock product/checkout · unsubscribe"]
  end

  subgraph API["FastAPI backend (Python 3.12)"]
    AUTH["auth + roles + CSRF"]
    MW["trace-id + audit middleware"]
    SVC["domain services:<br/>ingest · audit_queries · features · segmentation<br/>policy · experiments · copywriter · simulator<br/>evaluation · dispatch · live · assistant · costs"]
    WH["webhooks + tracking endpoints"]
  end

  W1["send worker ×N<br/>(same codebase, CLI)"]
  CLI["marketlane CLI<br/>init · import · audit · scenarios · evidence · package"]

  subgraph PG["PostgreSQL 16 (local Docker or Supabase-hosted)"]
    S1[("source<br/>read-only")]
    S2[("clean<br/>views")]
    S3[("runtime")]
    S4[("audit<br/>append-only")]
    S5[("analytics<br/>views")]
  end

  OAI["OpenAI API<br/>(MODEL_PROVIDER via .env)"]
  JEV["Jev decision model<br/>(optional, flag)"]
  TAV["Web search<br/>(Tavily, configurable)"]
  MAIL["Email provider<br/>Mailpit placeholder → real later"]

  UI --> AUTH --> SVC
  PUB --> WH
  MW --- SVC
  SVC --> S1 & S2 & S3 & S4 & S5
  W1 --> S3
  W1 --> MAIL
  MAIL -. callbacks .-> WH
  CLI --> SVC
  SVC -- "assistant · copywriter" --> OAI
  SVC -- "routing · evidence · safety" --> JEV
  SVC -- "copywriter search" --> TAV
```

**Why this shape**
- **One deployable codebase.** The API, the worker and the CLI share the domain services, so the same rules run everywhere. In particular, eligibility is checked identically by the planner and by the worker.
- **PostgreSQL is the system of record and the queue.** Durability, idempotency, reservations and the separation of the read-only source data all come from one engine: constraints, row locks, grants and triggers.
- **LLMs appear only in two places:**
  - the read-only Q&A assistant;
  - the copywriter, whose output a human approves and deterministic checks validate.

  Eligibility, assignment, simulation, statistics, decisions and dispatch are deterministic code.

**Alternatives considered** (details in the design doc): Supabase Auth; Celery/Redis; one-shot k-means; a direct-lift simulator; a Bayesian evaluator; text-to-SQL only.

## 2. Code layout

```
marketlane/
  backend/
    pyproject.toml  uv.lock  alembic.ini  Dockerfile
    data/source/                 bundled copy of the pack: marketlane_campaigns.db, dataset_manifest.json,
                                 MANIFEST.sha256, documents/*.md, scenarios/*.json,
                                 fixtures/experiment_metric_checks.csv (read-only, hash-verified on import)
    migrations/env.py
    migrations/versions/         one Alembic revision per file in migrations/sql/
    migrations/sql/              plain SQL: 0001_schemas_roles · 0002_auth_audit_clock · 0003_source_tables · 0004_clean_views
                                 0005_imports_audit_runs · 0006_features_clusters · 0007_policy · 0008_messages_experiments
                                 0009_dispatch · 0010_simulation_outcomes · 0011_evaluation · 0012_approvals_live · 0013_analytics_views
    app/
      main.py                    create_app(): routers, middleware, exception handlers
      config.py                  Settings (pydantic-settings)
      db.py                      app_engine(), reader_engine(), owner_engine(), tx() context manager, bind(db_name) for tests/harness
      ids.py                     new_id(prefix) · stable_id(prefix, *parts)
      clock.py                   lab clock: get_business_time(), advance_clock(to, actor)
      api/                       routers: auth, overview, clusters, experiments, messages, sends, customers,
                                 inputs, clock, ask, audit, public, webhooks
      auth/                      passwords.py · sessions.py · deps.py (current_user, require_role)
      audit/                     log.py (record_event) · middleware.py (trace ids) · redact.py
      ingest/                    verify.py · load_source.py
      audit_queries/             sql/A01_*.sql … A12_*.sql · runner.py
      features/                  spec.py (FEATURES) · build.py (build_feature_set)
      segmentation/              prepare.py · compare.py · freeze.py · profiles.py · persona.py · prompts/cluster_naming_v1.md
      policy/                    reasons.py · state.py · rules.py · changes.py · quiet_hours.py · offer_claims.py
      experiments/               messages.py · plan.py · power.py · registry.py · assignment.py · srm.py · templates/experiment_plan.md.j2
      copywriter/                graph.py · search.py · safety.py · drafting.py · prompts/{safety,draft}_v1.md
      simulator/                 params/SIM-v1.yaml · params.py · sampling.py · organic.py · funnel.py
                                 money.py · timeline.py · loader.py · release.py · calibrate.py · sensitivity.py
      evaluation/                metrics.py · stats.py · decide.py · run.py · fixtures.py · explain.py · export.py
      dispatch/                  enqueue.py · worker.py · reservations.py · reconciler.py · gate.py
                                 approvals.py · rollout.py · webhooks.py
                                 providers/ base.py · simulator.py · mailpit.py · fault.py
      live/                      registry.py · registration.py · tokens.py · render.py
      assistant/                 graph.py · tools.py · sql_guard.py · prompts/*.md · benchmark/questions.yaml
      llm/                       models.py (get_chat_model) · jev.py (JevClient) · usage.py · budget.py
      costs/                     pricing.yaml · pricing.py · ledger.py · projections.py
      evidence/                  export.py (trace.jsonl, model_usage.csv, tool_cost_ledger.csv, receipts)
      demo.py                    demo reset
      scenarios/                 harness.py · context.py · catalog.py · cases/sc01.py … sc24.py
      cli.py                     Typer app "marketlane"
    tests/                       mirrors app/; conftest.py provides template-DB clones
  frontend/
    src/app/                     router, AuthProvider, TopBar (mode badge, lab clock, role), Tabs
    src/api/                     client generated from /openapi.json
    src/pages/                   Overview, Clusters, ClusterDetail, Experiments, ExperimentDetail, MessageDraft,
                                 Sends, Customers, CustomerDetail, Ask, Audit, Login, ChangeInputs
    src/pages/public/            Register, Confirm, Product, Checkout, Unsubscribe
  evidence/  report/  scripts/  specs/
  docker-compose.yml  .env.example  README.md
```

## 3. Data model and provenance

### 3.1 Schemas and logins

| Schema | Owner | `ml_app` | `ml_reader` | Notes |
|---|---|---|---|---|
| `source` | `ml_owner` | SELECT | — | The pack's 24 tables plus `v_marketing_order_margin`, typed. Loaded once |
| `clean` | `ml_owner` | SELECT | — | Views at the correct grain, all filtered `< cutoff` |
| `runtime` | `ml_owner` | SELECT/INSERT/UPDATE (DELETE only where noted) | — | Everything we create |
| `audit` | `ml_owner` | SELECT/INSERT | — | A trigger rejects UPDATE/DELETE |
| `analytics` | `ml_owner` | SELECT | SELECT | Curated views for the assistant. `ml_reader` has `statement_timeout = 5s` and `default_transaction_read_only = on` |

### 3.2 Source import and clean layer
- `ingest.verify.verify_bundle(path) -> BundleReport` checks:
  - the SHA-256 of `marketlane_campaigns.db` against the `MANIFEST.sha256` line `data/marketlane_campaigns.db`;
  - per-table counts against `dataset_manifest.json` (24 tables, 426,210 rows).
- `ingest.load_source.load(bundle) -> ImportRecord` streams each SQLite table into `source.<table>` using `COPY`:
  - TEXT timestamps → `timestamptz AT TIME ZONE 'Asia/Kolkata'`;
  - money → `numeric(12,2)`;
  - `''` → NULL.
- **Clean views (`0004_clean_views.sql`):**
  - `clean.sessions`: one row per `session_id`, keeping the minimum `session_export_id`;
  - `clean.session_conflicts`;
  - `clean.orders`: order value, line count, `outcome_known`;
  - `clean.order_lines`: with category and brand tier;
  - `clean.support_cases`: with `open_at_cutoff`;
  - `clean.consent_snapshot`, `clean.suppressions`, `clean.deliveries`, `clean.feedback`, `clean.service_outreach`.

### 3.3 Runtime tables

Column lists are abbreviated to the columns that carry constraints or are shared across modules. All timestamps are `timestamptz`. Every table that holds outcomes or sends has `mode text CHECK (mode IN ('OFFLINE_SYNTHETIC','SIMULATED','LIVE_TEST'))`.

| Table | Key columns and constraints | Written by |
|---|---|---|
| `app_users` | `user_id` PK, `email` UNIQUE, `role` CHECK IN (VIEWER, ANALYST, APPROVER), `password_hash`, `failed_logins`, `locked_until` | auth |
| `sessions` | `session_id` PK, `user_id` FK, `expires_at`, `revoked_at` | auth |
| `lab_clock` | single row (`id = 1` CHECK), `business_time`, seeded at `2026-01-05 09:00+05:30`. A trigger rejects moving backwards | clock |
| `source_imports` | `import_id`, `sha256`, `row_counts` jsonb, `imported_at`, `imported_by` | ingest |
| `audit_query_runs` | `run_id`, `query_id`, `sql_sha256`, `row_count`, `output_path`, `run_at` | audit_queries |
| `feature_sets` | `feature_set_id` PK (e.g. `FS-v1`), `cutoff`, `code_version`, `features` jsonb (names, transforms) | features |
| `customer_features` | PK (`feature_set_id`, `customer_id`), `values` jsonb | features |
| `cluster_models` | `cluster_model_id` PK (e.g. `CL-v1`), `feature_set_id`, `algorithm`, `k`, `seed`, `inputs` jsonb, `params` jsonb (scaler, centroids or means), `metrics` jsonb, `frozen_at` | segmentation |
| `method_comparisons` | `comparison_id`, `feature_set_id`, `algorithm`, `k`, `stability_ari`, `min_cluster_size`, `silhouette`, `separation` jsonb, `chosen` | segmentation |
| `cluster_assignments` | PK (`cluster_model_id`, `customer_id`), `cluster_id`, `distance` | segmentation |
| `cluster_profiles` | PK (`cluster_model_id`, `cluster_id`), `size`, `name`, `name_status` CHECK IN (AI_DRAFT, APPROVED), `profile` jsonb, `hypothesis` jsonb, `approved_by` | segmentation |
| `consent_events` | `event_id` PK, `customer_id` NULL, `persona_id` NULL, `channel`, `status` CHECK IN (OPTED_IN, OPTED_OUT, UNKNOWN), `effective_at`, `recorded_at`, `origin` CHECK IN (JUDGE_INPUT, SCENARIO, UNSUBSCRIBE_LINK, PROVIDER_COMPLAINT, SIMULATOR, REGISTRATION), `actor_id`, `reason` | policy.changes, live, simulator |
| `support_case_events` | `event_id`, `customer_id`, `ticket_ref`, `state` CHECK IN (OPEN, RESOLVED), `issue_type`, `effective_at`, … | policy.changes |
| `inventory_events` | `event_id`, `sku`, `available_pieces` ≥ 0, `effective_at`, … | policy.changes |
| `offer_events` | `event_id`, `offer_id`, `status` CHECK IN (ACTIVE, SUSPENDED), `effective_at`, … | policy.changes |
| `eligibility_decisions` | `decision_id`, `subject_type` (CUSTOMER, PERSONA), `subject_id`, `context_type` (EXPERIMENT, ROLLOUT, SEND), `context_id`, `channel`, `checkpoint` CHECK IN (PLANNING, DISPATCH), `evaluated_at`, `eligible`, `reasons` jsonb `[{code, detail, evidence_ids}]`, `ruleset_version`, `policy_doc_ids` | policy.rules |
| `messages` | PK (`message_id`, `version`), `content_fingerprint`, `subject`, `body`, `offer_id`, `channel`, `language`, `style_tags` text[], `featured_skus` text[], `sources` jsonb, `ai_drafted`, `drafted_by`, `validation` jsonb, `locked_at`. A trigger blocks UPDATE once `locked_at` is set | experiments.messages |
| `copy_drafts` | `draft_id`, `cluster_id`, `offer_id`, `search_results` jsonb, `safety` jsonb, `variants` jsonb, `created_by` | copywriter |
| `experiments` | PK (`experiment_id`, `version`), `status` CHECK IN (DRAFT, REGISTERED, APPROVED, RUNNING, MATURE, DECIDED, CANCELLED), `plan` jsonb, `plan_fingerprint`, `seed`, `feature_set_id`, `cluster_model_id`, `sim_version`, `scheduled_send_at`, `drafted_by`, `approved_by` CHECK (≠ `drafted_by`). A trigger freezes `plan` from REGISTERED onwards | experiments.registry |
| `experiment_cells` | PK (`experiment_id`, `version`, `cluster_id`), `layout` CHECK IN (L3, L2, L0), `eligible_n`, `baseline_rate`, `mde`, `min_meaningful_lift`, `ceiling` | experiments.power |
| `experiment_arms` | PK (`experiment_id`, `version`, `cluster_id`, `arm_code`), `arm_code` CHECK IN (A, B, T, CONTROL, POOL), `fraction`, `planned_count`, `message_id`, `message_version` (NULL for CONTROL/POOL), `differs_in`, `held_fixed` | experiments.registry |
| `assignments` | `assignment_id` PK, `experiment_id`, `version`, `customer_id`, `cluster_id`, `arm_code`, `assigned_at`, `hash_key`. UNIQUE (`experiment_id`, `customer_id`). A trigger blocks UPDATE/DELETE | experiments.assignment |
| `srm_checks` | `check_id`, `experiment_id`, `stage` CHECK IN (ASSIGNMENT, DISPATCH), `cluster_id`, `observed` jsonb, `expected` jsonb, `chi2`, `p_value`, `flagged` | experiments.srm |
| `sim_runs` | `sim_run_id`, `experiment_id`, `seed`, `sim_version`, `params_fingerprint` | simulator |
| `customer_events` | `event_id` PK (deterministic), `mode`, `experiment_id`, `assignment_id`, `rollout_id`, `send_id`, `subject_id`, `event_type` CHECK IN (ACCEPTED, DELIVERED, BOUNCED, OPENED, CLICKED, PURCHASED, REFUNDED, UNSUBSCRIBED, MOCK_PURCHASE, COMPLAINED), `business_time`, `recorded_at`, `source` CHECK IN (SIMULATOR, PROVIDER, TRACKING), `sim_run_id`, `details` jsonb (probabilities), `idempotency_key` UNIQUE | simulator, dispatch, live |
| `outcome_orders` | `order_id` PK, `mode`, `assignment_id`, `rollout_id`, `subject_id`, `origin` CHECK IN (ORGANIC, TREATMENT), `placed_at`, `category`, `sku`, `qty`, `gross`, `discount`, `offer_id`, `cogs`, `fulfilment`, `sim_run_id` | simulator, live (mock checkout) |
| `outcome_refunds` | `refund_id` PK, `order_id` UNIQUE FK, `refunded_at`, `amount` CHECK (≤ gross − discount), `cogs_recovered`, `return_handling` | simulator |
| `analysis_runs` | `analysis_id`, `experiment_id`, `as_of`, `interim`, `code_version`, `input_fingerprint`, `prechecks` jsonb, `created_by` | evaluation |
| `analysis_results` | PK (`analysis_id`, `cluster_id`, `arm_code`), counts, `primary_rate`, `effect`, `ci_low`, `ci_high`, `p_raw`, `p_holm`, `profit_per_assigned`, `profit_effect`, `profit_ci_low`, `profit_ci_high`, `optout_rate`, `buyers`, `orders` | evaluation |
| `decisions` | PK (`analysis_id`, `cluster_id`), `decision` CHECK IN (SCALE, CONTINUE_TESTING, INCONCLUSIVE, PAUSE_HARM, BLOCKED), `chosen_arm`, `reason_code`, `explanation`, `arm_blocks` jsonb (arm → reason, e.g. `{"A": "GUARDRAIL_PROFIT"}`) | evaluation |
| `approvals` | `approval_id`, `subject_type` CHECK IN (EXPERIMENT, ROLLOUT), `subject_id`, `approver_id`, `terms` jsonb, `is_demo_fixture` | dispatch.approvals |
| `rollouts` | `rollout_id` PK, `experiment_id`, `cluster_id`, `arm_code`, `message_id`, `message_version`, `mode`, `is_demo_fixture`, `max_recipients`, `budget_inr`, `status` CHECK IN (REQUESTED, APPROVED, RUNNING, COMPLETED, PAUSED, CANCELLED), `approval_id` | dispatch.rollout |
| `logical_sends` | `send_id` PK, `mode`, `campaign_ref`, `kind` CHECK IN (TEST, ROLLOUT, TRANSACTIONAL), `experiment_id`, `rollout_id`, `assignment_id`, `subject_id`, `recipient_key`, `channel`, `message_id`, `message_version`, `scheduled_at`, `state` (see §6), `state_reason`, `claimed_by`, `lease_until`, `attempts`, `provider_message_id`. UNIQUE (`campaign_ref`, `recipient_key`, `message_id`, `message_version`) | dispatch |
| `send_attempts` | `attempt_id` PK, `send_id` FK, `attempt_no`, `started_at`, `finished_at`, `outcome` CHECK IN (ACCEPTED, REJECTED, TIMEOUT, RATE_LIMITED, ERROR), `http_status`, `provider_message_id`, `latency_ms`, `cost_inr`, `error`. UNIQUE (`send_id`, `attempt_no`) | dispatch.worker |
| `recipient_channel_locks` | PK (`recipient_key`, `channel`, `mode`). Lock row only | dispatch.reservations |
| `contact_reservations` | `reservation_id`, `recipient_key`, `channel`, `mode`, `send_id` UNIQUE, `reserved_for`, `state` CHECK IN (ACTIVE, CONSUMED, RELEASED) | dispatch.reservations |
| `budget_ledger` | `entry_id`, `campaign_ref`, `offer_id`, `send_id`, `kind` CHECK IN (RESERVE, CONSUME, RELEASE), `amount_inr` ≥ 0, `at`. UNIQUE (`send_id`, `kind`) | dispatch.reservations, simulator |
| `provider_callbacks` | `callback_id`, `provider`, `provider_event_id`, `send_id`, `event_type`, `raw` jsonb, `signature_ok`, `received_at`, `applied`. UNIQUE (`provider`, `provider_event_id`) | dispatch.webhooks |
| `peers` | `peer_id` PK (`PEER-01`), `email_encrypted` bytea, `email_fingerprint` UNIQUE (HMAC-SHA256), `verified_at` | live.registry |
| `personas` | `persona_id` PK (`LT-0001`), `peer_id` FK, `answers` jsonb, `features` jsonb, `cluster_model_id`, `cluster_id`, `allowlisted` | live.registration |
| `tokens` | `token_id` PK, `kind` CHECK IN (VERIFY, CLICK, CHECKOUT, UNSUBSCRIBE), `subject_id`, `send_id`, `expires_at`, `used_at` | live.tokens |
| `assistant_queries` | `query_id`, `user_id`, `question`, `intent`, `tool`, `params` jsonb, `sql_text`, `row_count`, `answer`, `labels` jsonb, `prompt_version`, `trace_id` | assistant |
| `model_calls` | `call_id`, `purpose`, `provider`, `model`, `input_tokens`, `output_tokens`, `cached_tokens`, `latency_ms`, `status`, `cost_usd`, `cost_inr`, `trace_id` | llm.usage |
| `tool_usage` | `entry_id`, `service`, `unit`, `quantity`, `cost_inr`, `at`, `trace_id` | costs.ledger |

`audit.events`: `event_id` bigserial, `at`, `trace_id`, `actor_id`, `actor_role`, `action`, `target_type`, `target_id`, `outcome` CHECK IN (ALLOWED, BLOCKED, ERROR), `reason`, `details` jsonb (redacted).

### 3.4 Analytics views (assistant-readable)

| View | Grain |
|---|---|
| `analytics.logical_sends` | One logical send |
| `analytics.send_attempts` | One attempt |
| `analytics.customer_outcomes` | One (assignment or rollout, customer). Flags and profit per customer |
| `analytics.exclusions` | One eligibility decision with eligible = false |
| `analytics.experiment_results` | Latest non-interim analysis results plus decisions |
| `analytics.cluster_profiles` | One cluster |
| `analytics.events_daily` | Event counts by business date, mode and type: distinct subjects and raw events as separate columns |
| `analytics.seed_history` | Seed campaigns: unique sends, funnel |

Every view includes `mode`. None exposes `peers`, `tokens`, `sessions`, `app_users.password_hash` or secrets.

## 4. Segmentation and experiment design

**Features and segmentation**
- `features.build.build_feature_set(feature_set_id="FS-v1", cutoff) -> int` writes `customer_features` from `clean` views only.
- `segmentation.compare.compare_methods(feature_set_id, k_range=range(3, 9), algorithms=("kmeans", "gmm", "ward"), resamples=20, seed) -> list[MethodScore]`.
- `segmentation.freeze.freeze_model(feature_set_id, algorithm, k, seed) -> "CL-v1"`. It stores the scaler, the centroids and an ordering of cluster IDs by (median recency, median value).
- `segmentation.persona.assign_persona(features: dict, cluster_model_id) -> str`. The NO_HISTORY rule is applied first.

**Eligibility (`policy`)**
- `policy.rules.evaluate(state: SubjectState, ctx: EvalContext, checkpoint) -> EligibilityResult(eligible, reasons, reschedule_to)` is pure and records every failing reason.
- `policy.rules.check(...)` and `check_bulk(...)` load the state, evaluate it and persist `eligibility_decisions`.
- `policy.state.load_states(...)` overlays change events on the source. `register_facts(name, loader)` lets experiments (holdout, running experiment) and dispatch (contacts, budget) add facts without circular imports.

**Experiment design**
- `experiments.power.choose_layouts(cells: list[CellInput], ceiling=0.08) -> list[CellPlan]` runs the iterative Bonferroni-m loop (design §10). `mde(p0, n_per_arm, alpha, power=0.8)` and `min_meaningful_lift(p0, d, m, c=0.08)` sit alongside.
- `experiments.assignment.assign(experiment_id, version) -> AssignmentSummary`:
  - eligible customers sorted by `sha256(f"{experiment_id}|{seed}|{customer_id}")`;
  - arms take `floor(n × fraction)` each, and POOL takes the remainder;
  - SRM is checked straight after.

```mermaid
stateDiagram-v2
  [*] --> DRAFT
  DRAFT --> REGISTERED: register (plan frozen, fingerprint)
  REGISTERED --> APPROVED: approve (approver ≠ drafter)
  APPROVED --> RUNNING: start (assign, enqueue test sends)
  RUNNING --> MATURE: lab clock ≥ max(maturity end)
  MATURE --> DECIDED: final analysis
  DRAFT --> CANCELLED
  REGISTERED --> CANCELLED
  REGISTERED --> DRAFT: amend → new version
```

## 5. Response simulator

```mermaid
flowchart TB
  A["assignment + FS-v1 profile"] --> O["organic process<br/>λ from own history (shrunk)<br/>category ~ smoothed spend share"]
  A --> T{"arm has message<br/>and send ACCEPTED?"}
  T -- no / CONTROL --> O
  T -- yes --> D{"bounce 5%"}
  D -- bounced --> X["BOUNCED (cost ₹0.08)"]
  D -- delivered --> OP["OPENED p(relevance, language, hour, fatigue)"]
  OP --> CL["CLICKED p(relevance, offer, style×age)"]
  CL --> TP["treatment purchase (campaign category)"]
  D -- delivered, no click --> VT["view-through purchase (small)"]
  D --> U["UNSUBSCRIBED p(fatigue, style) → consent event"]
  O & TP & VT --> M["basket from in-stock SKUs → discount rule → COGS/fulfilment"]
  M --> R["refund? p(category rate × discount factor), +3–12 days"]
```

**Functions**
- `simulator.timeline.simulate(run: SimRun, assignment: Assignment, profile: Profile, message: Message | None, context: SimContext) -> list[SimEvent]`
  - Pure: no database, no clock.
  - `SimContext` has `send_time`, `contacts_7d`, `contacts_30d`, `economics`, `stock`, `offer`.
- `simulator.sampling.u(seed: int, run_id: str, customer_id: str, event_key: str) -> float`: `random.Random(int.from_bytes(sha256(f"{seed}|{run_id}|{customer_id}|{event_key}")[:8], "big")).random()`, identical to the pack's `sampling_primitive.draw`.
- `simulator.release.release_until(business_time) -> ReleaseSummary`: upserts events, orders and refunds with `business_time < clock`. Idempotent through deterministic IDs.
- Parameters come from `simulator/params/SIM-v1.yaml`. The parameter fingerprint is stored in `sim_runs`.

## 6. Statistical and economic evaluation

**Functions in `evaluation.stats` (pure)**
- `newcombe_diff_ci(x1, n1, x0, n0, conf=0.95) -> (lo, hi)`
- `two_prop_z(x1, n1, x0, n0) -> p`
- `fisher_exact_p(x1, n1, x0, n0) -> p`
- `bootstrap_mean_diff(t: Sequence[float], c: Sequence[float], B=10_000, seed) -> (diff, lo, hi)`
- `holm(pvals: dict[key, p], alpha=0.05) -> dict[key, (p_adj, reject)]`

**Analysis**
- `evaluation.metrics.customer_outcomes(experiment_id, as_of) -> list[CustomerOutcome]`. It produces one row per assignment. Kept buyer (campaign category) and profit, including contact costs, are computed per customer.
- `evaluation.decide.decide(cell, arms, effects, prechecks) -> Decision(decision, chosen_arm, reason_code, explanation, arm_blocks)` applies the ordered rules in design §12. The profit guardrail works per arm: a failing arm is blocked, and the cell is BLOCKED only when no other arm qualifies.
- `evaluation.run.run_analysis(experiment_id, as_of, actor) -> analysis_id`. If `as_of` < maturity, the run is interim and stores no decisions.

## 7. Approval, dispatch and callback flow

```mermaid
stateDiagram-v2
  [*] --> QUEUED
  QUEUED --> CLAIMED: worker claim (FOR UPDATE SKIP LOCKED, lease)
  CLAIMED --> SUPPRESSED: DISPATCH re-check fails
  CLAIMED --> ATTEMPTING: reserve contact + budget
  ATTEMPTING --> ACCEPTED: provider accepted
  ATTEMPTING --> UNKNOWN: timeout
  ATTEMPTING --> QUEUED: retryable error (attempt < 3, backoff)
  ATTEMPTING --> PAUSED: 429 beyond limit / spend cap
  ATTEMPTING --> FAILED: attempts exhausted
  UNKNOWN --> ACCEPTED: reconcile finds it
  UNKNOWN --> QUEUED: reconcile confirms not sent
  ACCEPTED --> DELIVERED: callback / simulator
  ACCEPTED --> BOUNCED: callback / simulator
  CLAIMED --> QUEUED: lease expired → reconciler
```

```mermaid
sequenceDiagram
  participant W as Worker
  participant DB as Postgres
  participant G as live gate
  participant P as Provider adapter
  W->>DB: BEGIN; SELECT send FOR UPDATE SKIP LOCKED (QUEUED, scheduled_at ≤ now)
  W->>DB: SELECT lock FROM recipient_channel_locks FOR UPDATE
  W->>DB: policy.rules.evaluate(..., checkpoint=DISPATCH)
  alt not eligible
    W->>DB: state=SUPPRESSED, reasons, audit; COMMIT
  else eligible
    W->>DB: INSERT contact_reservations, budget_ledger(RESERVE); state=ATTEMPTING; COMMIT
    W->>G: live_gate(send) (LIVE_TEST only)
    G-->>W: ok / BLOCKED
    W->>P: send(message, recipient, idempotency_key=send_id)
    P-->>W: accepted(id) / timeout / 429 / error
    W->>DB: INSERT send_attempts; state transition; audit
  end
```

**Interfaces**
- `dispatch.enqueue.enqueue_test_sends(experiment_id) -> int` and `enqueue_rollout(rollout_id) -> int`. Both are idempotent through the UNIQUE key.
- `dispatch.worker.run_worker(worker_id, stop_event)`: loops `claim_next()` → `process(send)`.
- `dispatch.reconciler.reconcile_startup()` and `reconcile_unknown(send_id)`.
- `dispatch.providers.base.EmailProvider`:
  - `send(rendered, recipient, idempotency_key) -> ProviderResult`;
  - `get_status(idempotency_key | provider_message_id) -> ProviderStatus`;
  - `verify_webhook(headers, body) -> bool`;
  - `supported_receipts: set[str]`.
- `dispatch.gate.live_gate(send) -> None | raises BlockedSend`.

**Webhooks.** `POST /webhooks/email/{provider}`:
1. verify the signature;
2. insert into `provider_callbacks` (ON CONFLICT DO NOTHING);
3. apply a forward-only transition;
4. emit `customer_events` with `source=PROVIDER`.

## 8. Live integrations and security

**Registry and personas**
- `runtime.peers` stores the email encrypted with Fernet (`PEER_EMAIL_KEY`) and an HMAC-SHA256 fingerprint (`PEER_FINGERPRINT_KEY`).
- Only `live.registry` decrypts, and only inside a provider call.

**Tokens**
- `live.tokens.issue(kind, subject_id, send_id, ttl) -> str` produces a signed token (itsdangerous, `TOKEN_SECRET`) backed by a `tokens` row.
- `verify(token, kind) -> TokenRecord` is single-use for VERIFY and UNSUBSCRIBE. Repeats are idempotent for CLICK.

**Rendering.** `live.render.render_live(message, persona, send_id) -> RenderedEmail` wraps the message in the classroom banner and adds the signed links. The wrapper is versioned as `WRAP-v1`.

**Security controls**

| Threat | Control |
|---|---|
| Browser-supplied role | Server reads the role from `app_users` per request; `require_role` dependency; deny by default |
| CSRF | SameSite=Strict cookie plus required `X-Requested-With: marketlane` on non-GET |
| Secret leakage | Secrets only in `.env` on the server; redaction in `audit.redact`; packaging scan |
| Synthetic identity to a live provider | `live_gate`: LIVE_TEST mode, a verified and allowlisted persona, no `.test` / `TEST_PUSH_` |
| Duplicate sends | UNIQUE logical-send key; SKIP LOCKED claims; reconcile before retry |
| Over-contact or overspend under concurrency | Recipient lock row plus reservations inside the claim transaction |
| Forged callbacks | Signature verification; UNIQUE provider event ID; forward-only states |
| Prompt injection | Text treated as data; no write tools; `ml_reader` login; deterministic OFFER check; ground check |
| Viewer mutation | `require_role` on every mutating route; the assistant has no write path; audit row on every block |

## 9. Marketing assistant

```mermaid
flowchart LR
  Q["question + user"] --> I{"intent (Jev Choice)"}
  I -- ACTION_REQUEST / INJECTION --> F["fixed refusal + audit"]
  I -- OFF_TOPIC --> F2["scope reply"]
  I -- QUESTION --> R["route (Jev picks tool, LLM fills params, pydantic validates)"]
  R -- tool --> T["vetted SQL as ml_reader"]
  R -- none --> S["LLM SQL → sqlglot guard → ml_reader (5 s)"]
  T & S --> E{"evidence check (Jev Noul)"}
  E -- insufficient --> U["unknown-data answer: known / missing / why"]
  E -- ok --> C["compose (LLM, rows only)"]
  C --> G{"ground check: every number in rows?"}
  G -- no --> C2["regenerate once → else table-only"]
  G -- yes --> A["answer + SQL + source IDs + mode labels + cost"]
```

- **Tools** (`assistant/tools.py`): `sends_on_date`, `response_funnel`, `cluster_results`, `why_excluded`, `pending_or_failed_sends`, `experiment_status`, `customer_profile`, `cost_summary`, `data_limits`.
- **Prompts:** `assistant/prompts/{intent,route,sql,compose}_v1.md`.
- **Model and budget:**
  - `llm.models.get_chat_model(purpose) -> BaseChatModel` reads `MODEL_PROVIDER`/`MODEL_NAME`.
  - `llm.usage.UsageCallback` writes `model_calls`.
  - `llm.budget.check(purpose, user_id)` enforces the call and token caps.
- **Jev:** `llm.jev.JevClient.choice(state, question, options) -> dict[option, prob]` and `.noul(state, statement) -> prob`. `JEV_ENABLED=false` routes both to OpenAI structured output.

**Copywriter graph** (`copywriter/graph.py`): `gather_context → search_trends → filter_safety → draft_variants → policy_check`. The result is stored in `copy_drafts`, and analyst review in the UI locks a `messages` version.

## 10. Deployment, observability and costs

**docker-compose services**

| Service | What it runs | Port |
|---|---|---|
| `db` | `postgres:16` | 5432 |
| `mailpit` | SMTP 1025, UI | 8025 |
| `backend` | `uvicorn app.main:app` | 8000 |
| `worker` | `marketlane worker` (scale with `--scale worker=2` for SC19) | — |
| `frontend` | Vite dev server | 5173 |

**Hosted mode.** Set `DATABASE_URL_*` to the Supabase project. The pooler or direct connection must be checked for role support. Run `marketlane init`. The app and UI can run locally against the hosted database.

**Configuration** (`.env.example`)
- `DATABASE_URL_OWNER`, `DATABASE_URL_APP`, `DATABASE_URL_READER`, `DATABASE_URL_ADMIN` (only for `bootstrap-roles` and test database creation)
- `FEATURE_CUTOFF_EXCLUSIVE`, `BUSINESS_TIMEZONE`, `SEND_MODE`
- `MODEL_PROVIDER`, `MODEL_NAME`, `MODEL_API_KEY`
- `JEV_ENABLED`, `JEV_API_KEY`, `JEV_BASE_URL`
- `SEARCH_PROVIDER`, `SEARCH_API_KEY`
- `EMAIL_PROVIDER` (`mailpit`), `SMTP_HOST`, `SMTP_PORT`
- `LIVE_RECIPIENT_ALLOWLIST`
- `SESSION_SECRET`, `TOKEN_SECRET`, `PEER_EMAIL_KEY`, `PEER_FINGERPRINT_KEY`, `WEBHOOK_SECRET_FAULT`, `WEBHOOK_SECRET_MAILPIT`
- `SEED_ANALYST_PASSWORD`, `SEED_APPROVER_PASSWORD`, `SEED_VIEWER_PASSWORD`
- `MAX_MODEL_CALLS_PER_CAMPAIGN=20`, `MAX_SEND_ATTEMPTS=3`, `MAX_DEMO_SPEND_INR=500`
- `TEAM_NAME`, `PUBLIC_BASE_URL`

**Observability.** `trace_id` is attached to every audit event, model call, send attempt and assistant query. `marketlane evidence export` writes `trace.jsonl`.

**Costs**
- `costs/pricing.yaml` holds dated unit prices (OpenAI model, Jev, Tavily, email provider, Supabase).
- `costs.projections.project()` computes the 30-day benchmark and the 50k-email estimate from measured averages.

## 11. Validation evidence and remaining risks

- **Scenario harness:** `scenarios.harness.run_all() -> list[ScenarioResult]` writes `evidence/scenario_results.csv`. The SC → test mapping is in design §17.
- **Unit and integration tests:** under `backend/tests/`, run by `uv run pytest`.
- **Frontend checks:** a type check plus a smoke test.
- **Remaining risks:** design §20.

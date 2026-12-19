# P05 — Dispatch core

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. Global Constraints and Review Focus in [README.md](README.md) apply to every task.

**Goal:** Build a durable, idempotent send pipeline with Postgres as the queue. It provides:
- logical sends with a unique key;
- leased claims with `SKIP LOCKED`;
- a DISPATCH re-check;
- contact and budget reservations under a recipient lock;
- bounded attempts;
- timeout reconciliation;
- 429 pause;
- crash-safe restart.

It runs through a provider interface, with a stub `SimulatorProvider` and a fault-injection wrapper.

**Architecture:**
- The worker (`marketlane worker`) loops claim → process.
- Each send moves through a state machine (architecture §7) in short transactions.
- The provider call happens *outside* any transaction, after the reservation commit and a final consent re-check.
- The reconciler runs at startup and on a timer before any claim.

**Tech stack:** SQLAlchemy Core, `SELECT … FOR UPDATE SKIP LOCKED`, multiprocessing (for tests), Typer.

**Spec:** design §13 (Section 7: lifecycle, claiming, attempts, timeout, 429, restart, reservations, opt-out), §9 (budget reservation call); architecture §3.3 (`logical_sends` … `budget_ledger`), §7.

**Depends on:** P04 | **Target:** Wed 23 Dec | **Branch:** `p05-dispatch`

**Scenarios:** closes SC05, SC06 (send half), SC07 (rule half), SC13, SC19 and SC23 (send half).

## Scope

**In:**
- migration `0009_dispatch.sql`;
- `dispatch.enqueue`, `worker`, `reservations`, `reconciler` and `gate` (stub: SIMULATED path only; P08 adds LIVE_TEST);
- `providers.base`, `providers.simulator` (accepts; P06 attaches the simulator) and `providers.fault`;
- the frequency and budget fact loaders;
- `registry.start` now enqueues;
- the Sends API and page;
- CLI `worker` and `reconcile`;
- harness cases SC05, SC06, SC07, SC13, SC19 and SC23 (send half).

**Out:** the simulator response (P06), webhooks and Mailpit (P08), rollouts (P08).

## Interfaces

**Consumes:** `check` (P03), `register_facts`, `promotions_in_window`, `messages.get`, `registry.start` (P04), `get_business_time`, `record_event`.

**Produces:**
- **Enqueue (`app.dispatch.enqueue`):**
  - `enqueue_test_sends(conn, ref: ExperimentRef) -> int`: one per A/B/T assignment, none for CONTROL/POOL; idempotent;
  - `enqueue_rollout(conn, rollout_id) -> int`: the signature lives here, the body comes in P08.
- **Send state constants:** `SendState = Literal["QUEUED","CLAIMED","SUPPRESSED","ATTEMPTING","ACCEPTED","DELIVERED","BOUNCED","UNKNOWN","PAUSED","FAILED"]`; `TERMINAL = {"SUPPRESSED","DELIVERED","BOUNCED","FAILED"}`.
- **Worker (`app.dispatch.worker`):**
  - `now_for(conn, mode) -> datetime`: the lab clock for SIMULATED, wall clock for LIVE_TEST;
  - `claim_next(conn, worker_id, lease=timedelta(seconds=60)) -> Send | None`;
  - `process(send: Send, provider: EmailProvider, hooks: WorkerHooks | None = None) -> SendState`. `WorkerHooks.before_provider_call` is a test seam;
  - `run_worker(worker_id: str, stop_event: threading.Event | None = None, once: bool = False) -> int` (count processed).
- **Reservations (`app.dispatch.reservations`):**
  - `reserve(conn, send, worst_case_inr: Decimal) -> None` (lock row, `contact_reservations` ACTIVE, `budget_ledger` RESERVE);
  - `release(conn, send_id, reason) -> None` (contact RELEASED, budget RELEASE of the unconsumed remainder);
  - `consume_contact(conn, send_id)`;
  - `consume_budget(conn, send_id, amount_inr)`;
  - `budget_remaining(conn, offer_id, mode) -> Decimal`.
- **Reconciler (`app.dispatch.reconciler`):** `reconcile_startup(conn, provider) -> ReconcileSummary`; `reconcile_unknown(conn, send_id, provider) -> SendState`.
- **Providers (`app.dispatch.providers.base`):**
  - `EmailProvider` (Protocol), with `name: str`, `supported_receipts: set[str]`, and:
    - `send(rendered: RenderedEmail, recipient: Recipient, idempotency_key: str) -> ProviderResult(outcome: Literal["ACCEPTED","REJECTED","TIMEOUT","RATE_LIMITED","ERROR"], provider_message_id, http_status, retry_after_s, latency_ms, cost_inr)`;
    - `get_status(idempotency_key: str) -> ProviderStatus(found: bool, provider_message_id, state)`;
    - `verify_webhook(headers, body) -> bool`.
  - `RenderedEmail(subject, html, text, headers)`: for SIMULATED it is the plain message, with no wrapper.
- **Fault injection:** `app.dispatch.providers.fault.FaultInjectionProvider(inner, script: list[Fault])`, where `Fault ∈ {TIMEOUT_THEN_ACCEPTED, TIMEOUT_NOT_SENT, RATE_LIMIT(retry_after), ERROR, BOUNCE, DUPLICATE_WEBHOOK}`.
- **Gate:** `app.dispatch.gate.live_gate(conn, send) -> None`, which raises `BlockedSend(reason)`. In P05 it only blocks a non-SIMULATED mode reaching `SimulatorProvider`.
- **Routes:** `GET /api/sends?state=&mode=&experiment_id=&kind=` and `GET /api/sends/{send_id}` (VIEWER+).

## Tasks (TODO)

### Task 5.1: Logical sends and enqueue

**Files:**
- Create: `backend/migrations/sql/0009_dispatch.sql`, `backend/app/dispatch/{__init__,enqueue}.py`
- Modify: `backend/app/experiments/registry.py` (`start` calls `enqueue_test_sends` after SRM)
- Test: `backend/tests/dispatch/test_enqueue.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_one_send_per_treated_assignment(dbs, started):
    n_treated = q(dbs, "SELECT count(*) FROM runtime.assignments WHERE arm_code IN ('A','B','T')")
    assert q(dbs, "SELECT count(*) FROM runtime.logical_sends WHERE kind='TEST'") == n_treated
    assert q(dbs, "SELECT count(*) FROM runtime.logical_sends s JOIN runtime.assignments a USING (assignment_id) WHERE a.arm_code IN ('CONTROL','POOL')") == 0

def test_enqueue_twice_is_noop(dbs, started):
    assert enqueue_test_sends(dbs.app, started) == 0

def test_unique_key_rejects_duplicate(dbs, started): ...  # raw INSERT of same (campaign_ref, recipient_key, message_id, message_version) -> IntegrityError
def test_scheduled_at_and_state(dbs, started): ...        # all QUEUED at 2026-01-05T10:00+05:30, mode SIMULATED, recipient_key = customer_id
```
- [ ] **Step 2: Run** `uv run pytest tests/dispatch/test_enqueue.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** the six tables (architecture §3.3, including UNIQUE constraints and CHECKs) and `enqueue_test_sends`, using `INSERT … SELECT … ON CONFLICT DO NOTHING` with `send_id = stable_id("SND", campaign_ref, recipient_key, message_id, str(version))`.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "dispatch: logical sends with idempotent enqueue"`.

### Task 5.2: Reservations and runtime facts

**Files:**
- Create: `backend/app/dispatch/reservations.py`
- Modify: `backend/app/policy/state.py`. `promotions_in_window` adds runtime sends in states ATTEMPTING, ACCEPTED, DELIVERED, BOUNCED and UNKNOWN, plus ACTIVE `contact_reservations`, in the same mode. Register the `budget_remaining_inr` loader.
- Test: `backend/tests/dispatch/test_reservations.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_frequency_counts_runtime_sends_and_reservations(dbs, started):
    s1, s2 = two_sends_same_customer_other_campaigns(dbs)
    reserve(dbs.app, s1, Decimal("0")); mark_state(dbs, s2, "ACCEPTED")
    r = check(dbs.app, s1.subject_id, ctx_for_new_campaign(dbs, s1.subject_id), "DISPATCH")
    assert "FREQUENCY" in codes(r)

def test_frequency_is_per_mode(dbs): ...                      # LIVE_TEST reservations don't count for SIMULATED
def test_budget_reserve_consume_release(dbs):
    reserve(dbs.app, send(offer=OFF20), Decimal("300")); assert budget_remaining(dbs.app, OFF20, "SIMULATED") == Decimal("99700")
    consume_budget(dbs.app, send_id, Decimal("120")); release(dbs.app, send_id, "WINDOW_CLOSED")
    assert budget_remaining(dbs.app, OFF20, "SIMULATED") == Decimal("99880")
def test_budget_ledger_one_entry_per_kind(dbs): ...            # UNIQUE (send_id, kind)
def test_information_offer_reserves_nothing(dbs): ...
```
- [ ] **Step 2: Run** `uv run pytest tests/dispatch/test_reservations.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** the reservation functions and the budget formula.
  - `reserve` runs `INSERT INTO recipient_channel_locks … ON CONFLICT DO NOTHING`, then `SELECT … FOR UPDATE` on that row, then inserts the reservation and the ledger entry. The caller owns the transaction.
  - Remaining budget = `offer_catalog.budget_limit_inr` (₹100,000) − Σ RESERVE + Σ RELEASE, per offer and mode. CONSUME is informational, because consumption happens inside the reserved amount.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "dispatch: contact and budget reservations under recipient lock"`.

### Task 5.3: Worker claim and process

**Files:**
- Create: `backend/app/dispatch/{worker,gate}.py`, `backend/app/dispatch/providers/{__init__,base,simulator,fault}.py`
- Modify: `cli.py` (`worker [--once] [--id]`)
- Test: `backend/tests/dispatch/test_worker.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_claim_respects_schedule_and_lab_clock(dbs, started):
    assert claim_next(dbs.app, "w1") is None                         # clock 09:00 < scheduled 10:00
    advance_to(dbs, "2026-01-05T10:00"); assert claim_next(dbs.app, "w1").state == "CLAIMED"

def test_sc05_optout_before_claim_suppressed_assignment_kept(dbs, started_at_10):
    cid = first_treated(dbs); opt_out(dbs, cid, at="2026-01-05T09:30")
    run_worker("w1", once=True)
    s = send_for(dbs, cid); assert s.state == "SUPPRESSED" and s.state_reason == "CONSENT"
    assert assignment_for(dbs, cid).arm_code in {"A", "B", "T"}

def test_optout_between_claim_and_provider_call_is_suppressed(dbs, started_at_10):   # Review Focus 5
    hooks = WorkerHooks(before_provider_call=lambda send: opt_out(dbs, send.subject_id, at=lab_now(dbs)))
    spy = SpyProvider(); process(claim_next(dbs.app, "w1"), spy, hooks)
    assert spy.calls == [] and last_send(dbs).state == "SUPPRESSED"
    assert reservation_state(dbs, last_send(dbs).send_id) == "RELEASED"

def test_quiet_hours_reschedules_sc14(dbs): ...                       # scheduled 23:00 → rescheduled to next 08:00, back to QUEUED, reason QUIET_HOURS
def test_retryable_error_then_failed_after_3(dbs): ...                # FaultInjection ERROR×3 → attempts 1..3, state FAILED, reservations released
def test_attempt_rows_record_cost(dbs): ...                           # each attempt cost_inr == Decimal("0.08")
def test_sc13_zero_stock_blocks_at_dispatch(dbs): ...                 # set_stock(SKU00001, 0) after start → SUPPRESSED reason STOCK
```
- [ ] **Step 2: Run** `uv run pytest tests/dispatch/test_worker.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** `claim_next`, `process`, `run_worker` and the providers.
  - **`claim_next`:** one transaction. `SELECT … WHERE state='QUEUED' AND scheduled_at <= now_for(mode) ORDER BY scheduled_at FOR UPDATE SKIP LOCKED LIMIT 1`, then `UPDATE` to CLAIMED with `claimed_by` and `lease_until`.
  - **`process`:**
    1. **Transaction 1:**
       - quiet-hours check (reschedule if inside quiet hours, then return QUEUED);
       - lock the recipient row;
       - `check(..., "DISPATCH")`;
       - if ineligible → SUPPRESSED with reasons and an audit event;
       - else `reserve`, set state ATTEMPTING, `attempts += 1`.
    2. **Then:**
       - call `hooks.before_provider_call`;
       - re-read consent and suppression for the recipient (a fresh `check` limited to CONSENT and SUPPRESSION);
       - if it now fails → SUPPRESSED and `release`;
       - else `live_gate`, then `provider.send(…, idempotency_key=send_id)`.
    3. **Transaction 2:**
       - insert `send_attempts`;
       - ACCEPTED → `consume_contact`;
       - TIMEOUT → UNKNOWN;
       - RATE_LIMITED → QUEUED with `scheduled_at = now + retry_after`, or PAUSED once attempts are used up;
       - ERROR → QUEUED with back-off `2**attempt × 30 s` plus jitter, or FAILED after `MAX_SEND_ATTEMPTS` (release).
  - **`SimulatorProvider`:** ACCEPTED with `provider_message_id = "sim-" + send_id`, cost ₹0.08, `supported_receipts = {"ACCEPTED","DELIVERED","BOUNCED","OPENED","CLICKED"}`.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "dispatch: leased claims, dispatch re-check, final consent check, bounded attempts"`.

### Task 5.4: Reconciler, timeout, 429, spend cap

**Files:**
- Create: `backend/app/dispatch/reconciler.py`
- Modify: `worker.run_worker` (`reconcile_startup` before the first claim; every 30 s), `cli.py` (`reconcile`)
- Test: `backend/tests/dispatch/test_reconciler.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_sc06_timeout_then_reconcile_finds_accepted(dbs, started_at_10):
    p = FaultInjectionProvider(SimulatorProvider(), [Fault.TIMEOUT_THEN_ACCEPTED])
    process(claim_next(dbs.app, "w1"), p); assert last_send(dbs).state == "UNKNOWN"
    reconcile_unknown(dbs.app, last_send(dbs).send_id, p)
    assert last_send(dbs).state == "ACCEPTED" and p.inner.send_calls == 1

def test_timeout_confirmed_not_sent_is_requeued(dbs, started_at_10): ...
def test_expired_lease_goes_to_reconciler_not_retry(dbs, started_at_10): ...   # CLAIMED + lease_until < now → reconcile_startup decides (get_status) before requeue
def test_sc23_429_honours_retry_after_then_pauses(dbs, started_at_10):
    p = FaultInjectionProvider(SimulatorProvider(), [Fault.RATE_LIMIT(120)] * 3)
    for _ in range(3): process(claim_due(dbs), p)
    s = last_send(dbs); assert s.state == "PAUSED" and s.state_reason == "RATE_LIMIT_EXHAUSTED"
    assert attempts(dbs, s.send_id) == 3 and total_cost(dbs, s.send_id) == Decimal("0.24")
def test_demo_spend_cap_pauses_live_sending(dbs): ...                         # Σ live attempt cost ≥ MAX_DEMO_SPEND_INR → PAUSED reason SPEND_CAP
```
- [ ] **Step 2: Run** `uv run pytest tests/dispatch/test_reconciler.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** `reconcile_startup`, `reconcile_unknown` and the spend cap.
  - **`reconcile_startup`:**
    - for each expired-lease CLAIMED or ATTEMPTING send and each UNKNOWN send, calls `get_status(send_id)`;
    - found → ACCEPTED, with an attempt row marked `outcome='ACCEPTED'` and `error='reconciled'`;
    - not found → QUEUED, releasing reservations;
    - CLAIMED sends with no reservation go back to QUEUED directly.
  - **Spend cap:** the check runs in `process` before the provider call when `mode == 'LIVE_TEST'`.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "dispatch: reconcile unknown and expired leases; 429 and spend-cap pause"`.

### Task 5.5: Concurrency and restart (SC19)

**Files:**
- Create: `backend/tests/dispatch/test_concurrency.py`, `backend/app/scenarios/cases/{sc05,sc06,sc07,sc13,sc19,sc23}.py`

- [ ] **Step 1: Write the failing tests** (`@pytest.mark.slow`).
```python
def test_sc19_two_workers_and_restart_one_send_per_recipient(dbs, started_at_10):
    procs = [spawn_worker(dbs.name, "w1"), spawn_worker(dbs.name, "w2")]
    wait_until(lambda: accepted(dbs) >= 100); procs[0].kill()               # crash mid-run
    procs.append(spawn_worker(dbs.name, "w3")); wait_until(lambda: queued(dbs) == 0 and in_flight(dbs) == 0)
    assert q(dbs, "SELECT max(c) FROM (SELECT count(*) c FROM runtime.send_attempts a JOIN runtime.logical_sends s USING (send_id) WHERE a.outcome='ACCEPTED' GROUP BY s.recipient_key, s.campaign_ref) x") == 1
    assert q(dbs, "SELECT count(*) FROM runtime.contact_reservations WHERE state='ACTIVE'") <= 2 * distinct_recipients(dbs)

def test_reservations_never_exceed_budget_under_concurrency(dbs): ...   # budget ₹3,000 at ₹300 cap, 4 workers → ≤ 10 ATTEMPTING/ACCEPTED, rest SUPPRESSED BUDGET
```
- [ ] **Step 2: Run** `uv run pytest -m slow tests/dispatch/test_concurrency.py -v`. Expected: FAIL (cases missing), or PASS if Tasks 5.3–5.4 are already correct. In that case, temporarily break the SKIP LOCKED clause to confirm the test catches it, then restore it.
- [ ] **Step 3: Implement** the six harness cases. Each drives the real worker and asserts the scenario's expected behaviour:
  - SC07: a second campaign to the same customers inside 7 days gives FREQUENCY;
  - SC13: zero stock, an expired offer and an exhausted budget each give a BLOCKED reason.
- [ ] **Step 4: Run** `uv run marketlane scenarios run --only SC05,SC06,SC07,SC13,SC19,SC23`. Expected: 6 PASS rows. SC06 and SC23 note that webhook and model halves come in P08/P09.
- [ ] **Step 5: Commit:** `git commit -m "dispatch: SC19 concurrency proof and scenario cases"`.

### Task 5.6: Sends API and page

**Files:**
- Create: `backend/app/api/sends.py`, `frontend/src/pages/Sends.tsx`, `frontend/src/pages/SendDetail.tsx`
- Test: `backend/tests/api/test_sends_api.py`, `frontend/src/pages/__tests__/Sends.test.tsx`

- [ ] **Step 1: Write the failing tests:**
  - the list filters by state, mode, experiment and kind, and paginates 50 at a time;
  - the detail shows attempts (number, outcome, latency, cost), suppression reasons with evidence, and callbacks (empty until P08);
  - the page shows a state-count summary bar and a mode badge per row.
- [ ] **Step 2: Run** both test commands. Expected: FAIL.
- [ ] **Step 3: Implement** the routes and pages. Run `npm run gen:api`.
- [ ] **Step 4: Run** both test commands. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "sends: list and detail with attempts and reasons"`.

## Definition of Done

- [ ] With EXP-001 started, advancing the clock to 10:00 and running `docker compose up --scale worker=2` drains all test sends. Each treated customer ends ACCEPTED or SUPPRESSED with a reason.
- [ ] SC05, SC06, SC07, SC13, SC19 and SC23 are PASS (send halves).
- [ ] Killing a worker mid-run and restarting produces no duplicate accepted sends (slow test).
- [ ] The Review Focus 5 test passes.
- [ ] The Sends page shows states, attempts, costs and reasons.

## Evidence produced

`runtime.send_attempts` with costs, six scenario PASS rows, and an SC19 log excerpt saved to `evidence/sc19_concurrency.md` by the case.

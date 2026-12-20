# P06 — Response simulator (SIM-v1)

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. Global Constraints and Review Focus in [README.md](README.md) apply to every task.

**Goal:** Produce reproducible simulated customer responses:
- organic purchasing for everyone, control included;
- a step-by-step funnel for delivered messages;
- money and refunds that follow the offer rules;
- release of events only as the lab clock passes them.

Everything is labelled SIMULATED, with its parameters, probabilities and a sensitivity report.

**Architecture:**
- `simulate(...)` is a **pure** function: no database, no clock. It is fed by a loader.
- `release_until` runs as a lab-clock listener. It simulates every assignment of running experiments and rollouts, and upserts events with `business_time < clock` using deterministic IDs.
- Randomness is `u(seed, run_id, customer_id, event_key)`, matching the pack's `sampling_primitive.draw`.

**Tech stack:** Python (pure functions), numpy for calibration only, PyYAML, SQLAlchemy Core.

**Spec:** design §11 (Section 5), §18 calls 6 and 13; architecture §5; product FR-021–FR-023. The pack's `SIMULATOR_SPEC.md` and `documents/03_response_simulator_contract.md` are the contract.

**Depends on:** P05 | **Target:** Wed 23 – Thu 24 Dec | **Branch:** `p06-simulator`

**Scenarios:** SC07 (fatigue half), SC09 (equal probabilities), SC11 (control organic), SC12 (refund timing), SC15 (bounce, no response and unsubscribe are distinct).

## Scope

**In:**
- migration `0010_simulation_outcomes.sql`;
- `simulator.params`, `sampling`, `organic`, `funnel`, `money`, `timeline` and `release`;
- `SimulatorProvider` wired so DELIVERED/BOUNCED come from the simulator;
- budget consume and release from simulated purchases and window close;
- `marketlane sim calibrate` and `sim sensitivity`;
- clock-advance UI wiring;
- harness cases SC09, SC11, SC12 and SC15.

**Out:** analysis (P07), LIVE_TEST events (P08).

## Interfaces

**Consumes:**
- `on_advance` (P00);
- `FS-v1` features (P02);
- `logical_sends`, `send_attempts`, `consume_budget`, `release` (P05);
- `assignments`, `messages.get` (P04);
- `record_consent` (P03);
- `source.product_economics`, `products`, `product_inventory` + `inventory_events`.

**Produces:**
- **Parameters (`app.simulator.params`):** `load(version="SIM-v1") -> SimParams` (each entry `Param(value, source: Literal["SEED_CALIBRATED","SOURCE_HISTORY","ASSUMPTION"], note)`) and `fingerprint(params) -> str`.
- **Sampling (`app.simulator.sampling`):**
  - `u(seed: int, run_id: str, customer_id: str, event_key: str) -> float`, the same derivation as the pack's `draw`;
  - `bernoulli(seed, run_id, customer_id, event_key, p) -> bool`, equal to `u(...) < p`.
- **Types:**
  - `Profile`: the customer's FS-v1 values plus `age_band`, `preferred_language`, `preferred_send_hour` and `value_tier_share`. It has no cluster field.
  - `SimContext(send_time: datetime | None, contacts_7d: int, contacts_30d: int, economics: dict[sku, Econ], stock: dict[sku, int], offer: OfferFact | None, window_start: datetime, window_end: datetime, maturity_end: datetime)`.
  - `SimEvent(event_key, event_type, business_time, details: dict)`, `SimOrder(...)` and `SimRefund(...)`.
- **Simulation:** `app.simulator.timeline.simulate(run: SimRun, assignment: AssignmentLike, profile: Profile, message: Message | None, context: SimContext) -> SimOutput(events, orders, refunds)`.
- **Release (`app.simulator.release`):**
  - `release_until(conn, business_time: datetime) -> ReleaseSummary(events, orders, refunds, budget_released)`;
  - it is registered with `on_advance` and also callable from `marketlane sim release`.
- **Provider:** `SimulatorProvider.send` stays ACCEPTED. DELIVERED and BOUNCED are emitted by release, as `customer_events` with `source=SIMULATOR`, and move `logical_sends` forward.
- **Run ID:** `sim_run_id = stable_id("SIM", experiment_id, str(seed), params_fingerprint)`.

## Tasks (TODO)

### Task 6.1: Parameters and sampling

**Files:**
- Create: `backend/migrations/sql/0010_simulation_outcomes.sql`, `backend/app/simulator/{__init__,params,sampling}.py`, `backend/app/simulator/params/SIM-v1.yaml`
- Test: `backend/tests/simulator/test_params_sampling.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_u_matches_pack_draw():
    from pack_sampling import draw                       # tests/vendor/pack_sampling.py = copy of the pack's sampling_primitive.draw
    for i in range(200):
        args = (73, "SIM-x", f"CU{i:06d}", "open")
        assert bernoulli(*args, 0.3) == draw(*args, 0.3)

def test_every_param_has_source():
    p = load("SIM-v1"); assert all(x.source in {"SEED_CALIBRATED", "SOURCE_HISTORY", "ASSUMPTION"} for x in p.all())

def test_starting_values():
    p = load("SIM-v1")
    assert (p.bounce.value, p.open_base.value, p.click_base.value, p.unsub_base.value) == (0.05, 0.32, 0.20, 0.007)
    assert p.refund_days.value == [3, 12] and p.contact_cost_inr.value == 0.08

def test_fingerprint_changes_with_any_value(): ...
```
- [ ] **Step 2: Run** `uv run pytest tests/simulator/test_params_sampling.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** the tables (`sim_runs`, `customer_events`, `outcome_orders`, `outcome_refunds`, per architecture §3.3), `params`, `sampling` and `SIM-v1.yaml`. The YAML holds every value in design §11's funnel table plus:
  - open delay lognormal median 2 h;
  - click delay 1–30 min;
  - click-to-purchase ≤ 48 h;
  - quantity 1 (0.75) or 2 (0.25);
  - refund ×1.5 for discount-driven purchases.

  Recovered COGS (0.85) and return handling (₹35) come from `product_economics`, not the YAML.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "simulator: SIM-v1 parameters and pack-compatible sampling"`.

### Task 6.2: Organic process and calibration

**Files:**
- Create: `backend/app/simulator/organic.py`, `backend/app/simulator/calibrate.py`
- Modify: `cli.py` (`sim calibrate` writes `evidence/simulator_calibration.md`)
- Test: `backend/tests/simulator/test_organic.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_weekly_any_order_rate_near_13pct(dbs, built):
    rate = expected_weekly_rate(all_profiles(dbs), load("SIM-v1"))
    assert 0.11 <= rate <= 0.15

def test_category_rates_in_observed_band(dbs, built):
    assert all(0.008 <= r <= 0.07 for r in expected_category_rates(all_profiles(dbs), load("SIM-v1")).values())

def test_sparse_customer_small_nonzero(dbs, built):
    lam = daily_hazard(profile_with(orders_all=0), load("SIM-v1")); assert 0 < lam < population_lambda(dbs) / 2

def test_organic_draws_ignore_message():                  # common random numbers
    a = organic_orders(run, asg, prof, ctx_with(offer=None)); b = organic_orders(run, asg, prof, ctx_with(offer=None))
    assert a == b and "msg" not in "".join(k for k in event_keys(a))
```
- [ ] **Step 2: Run** `uv run pytest tests/simulator/test_organic.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** the organic process and calibration.
  - λ = (k + α)/(T + β), where k = the customer's pre-cutoff order count over tenure T days, and α and β are the empirical-Bayes prior fitted so the population mean matches the source rate. The prior strength is tuned so 104-order-less customers get λ > 0.
  - The purchase probability over a window w days is `1 − exp(−λ·w)`.
  - The category is drawn from Dirichlet-smoothed spend shares, with a weak prior from the declared category.
  - Event keys: `organic:{day}:buy`, `organic:{day}:cat`, `organic:{day}:sku`.
  - `calibrate.py` writes the achieved rates next to the targets.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "simulator: organic purchasing calibrated to source rates"`.

### Task 6.3: Funnel, money, refunds, pure timeline

**Files:**
- Create: `backend/app/simulator/{funnel,money,timeline}.py`
- Test: `backend/tests/simulator/test_timeline.py`

- [ ] **Step 1: Write the failing tests** (pure; built from fixtures, no database).
```python
def test_simulate_has_no_cluster_input():
    assert not {"cluster", "cluster_id", "arm", "arm_code"} & set(inspect.signature(simulate).parameters)
    assert "cluster" not in {f.name for f in dataclasses.fields(Profile)}

def test_probabilities_in_unit_interval(): ...            # property test over 500 random profiles/contexts
def test_identical_content_identical_probabilities():     # SC09
    m1, m2 = message(body="x"), message(body="x", message_id="OTHER")
    assert probs(simulate(run, asg, prof, m1, ctx)) == probs(simulate(run, asg, prof, m2, ctx))

def test_control_has_no_message_events_but_can_buy():     # SC11
    out = simulate(run, asg_control, prof_buyer, None, ctx)
    assert not [e for e in out.events if e.event_type in {"DELIVERED", "OPENED", "CLICKED"}] and out.orders

def test_bounce_costs_and_stops_funnel():                  # SC15
    out = simulate_forcing(bounce=True); assert [e.event_type for e in out.events] == ["BOUNCED"]

def test_unsubscribe_is_distinct_event(): ...              # UNSUBSCRIBED event, details.origin == "SIMULATOR"
def test_discount_rule():
    assert discount(gross=Decimal("1000"), pct=20, cap=300, min_basket=500, category_match=True, placed=ist("2026-01-08T12:00"), valid_until=date(2026, 1, 31)) == Decimal("200")
    assert discount(gross=Decimal("2000"), pct=20, cap=300, ...) == Decimal("300")
    assert discount(gross=Decimal("499"), ...) == 0 and discount(..., placed=ist("2026-02-01T09:00")) == 0   # call 13
def test_treated_organic_in_category_gets_discount(): ...  # the SC10 mechanism
def test_refund_after_purchase_within_3_to_12_days_and_le_paid(): ...
def test_no_event_before_send(): ...
def test_fatigue_lowers_open_and_raises_unsub(): ...       # contacts_7d=2 vs 0
```
- [ ] **Step 2: Run** `uv run pytest tests/simulator/test_timeline.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** design §11's funnel table exactly.
  - Each probability is computed once, stored in `details["p"]`, and drawn with a key `msg:{send_id}:{step}`.
  - Relevance = the spend share in the message's category.
  - The TOPICAL multiplier applies only for `age_band ∈ {"18-24","25-34"}`; use the pack's exact `age_band` labels.
  - Baskets come from in-stock SKUs in the category, weighted by historical units.
  - Orders and refunds get deterministic IDs: `stable_id("ORD", sim_run_id, customer_id, event_key)`.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "simulator: pure funnel, money and refund timeline"`.

### Task 6.4: Release on clock advance

**Files:**
- Create: `backend/app/simulator/release.py`, `backend/app/simulator/loader.py` (builds `Profile` and `SimContext` from the database)
- Modify: `app/main.py` and `cli.py` (register the `on_advance(release_until)` listener at startup; `sim release`)
- Test: `backend/tests/simulator/test_release.py`, `backend/app/scenarios/cases/{sc09,sc11,sc12,sc15}.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_release_is_idempotent(dbs, sent_exp):
    advance(dbs, "2026-01-12T10:00"); n1 = counts(dbs); release_until(dbs.app, ist("2026-01-12T10:00")); assert counts(dbs) == n1

def test_jump_equals_stepwise_release(dbs_pair, sent_exp):            # Review Focus 2
    a, b = dbs_pair
    for t in ["2026-01-12T10:00", "2026-01-19T10:00", "2026-01-25T10:00"]: advance(a, t)
    advance(b, "2026-01-25T10:00")
    assert event_set(a) == event_set(b) and order_set(a) == order_set(b) and refund_set(a) == refund_set(b)

def test_visibility_follows_clock(dbs, sent_exp):
    advance(dbs, "2026-01-12T10:00")
    assert q(dbs, "SELECT count(*) FROM runtime.outcome_orders WHERE placed_at >= '2026-01-12 10:00+05:30'") == 0
    assert q(dbs, "SELECT count(*) FROM runtime.outcome_orders") > 0

def test_shuffled_assignment_order_identical(dbs_pair, sent_exp): ...
def test_sends_move_to_delivered_or_bounced(dbs, sent_exp): ...        # no ACCEPTED left after release past send_time + 1h
def test_unsubscribe_writes_consent_event_and_stops_next_send(dbs, sent_exp): ...
def test_discounted_purchase_consumes_budget_and_window_close_releases(dbs, sent_exp): ...
def test_sc12_day10_refund_visible_only_after_day10(dbs, sent_exp): ...
def test_full_release_under_30s(dbs, sent_exp): ...                    # @pytest.mark.slow
```
- [ ] **Step 2: Run** `uv run pytest tests/simulator/test_release.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** `release_until`, the loader and the four cases. For each RUNNING or MATURE experiment's assignments (all arms, POOL included, so rollout and untouched outcomes exist) and each rollout recipient:
  1. **Load** in batches of 500.
  2. **Simulate** with the send time taken from the ACCEPTED attempt, or `None` for no send.
  3. **Write**, keeping only items with `business_time < to`:
     - `INSERT … ON CONFLICT (idempotency_key) DO NOTHING` for events;
     - `ON CONFLICT (order_id) DO NOTHING` for orders and refunds.
  4. **Apply side effects** to newly inserted rows only:
     - consent events for unsubscribes;
     - `consume_budget` for discounts;
     - `release` for windows that closed before `to`;
     - DELIVERED/BOUNCED transitions.
- [ ] **Step 4: Run** `uv run pytest tests/simulator -v && uv run marketlane scenarios run --only SC09,SC11,SC12,SC15`. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "simulator: idempotent clock-driven release; SC09 SC11 SC12 SC15"`.

### Task 6.5: Sensitivity report and clock UI

**Files:**
- Create: `backend/app/simulator/sensitivity.py`, `frontend/src/components/AdvanceClock.tsx`
- Modify: `cli.py` (`sim sensitivity`), `frontend/src/app/TopBar.tsx`, `frontend/src/pages/ExperimentDetail.tsx` (Assign, Send and Mature step counts)
- Test: `backend/tests/simulator/test_sensitivity.py`, `frontend/src/components/__tests__/AdvanceClock.test.tsx`

- [ ] **Step 1: Write the failing tests:**
  - the sensitivity report compares the base seed against seed + 1 and one changed parameter (`click_base` ×1.25). For each, it reports per-arm buyer rates and profit per assigned, and records both runs' fingerprints;
  - AdvanceClock offers presets (5 Jan 10:00, 12 Jan 10:00, 19 Jan 10:00, 26 Jan 10:00) plus a custom time, refuses earlier times client-side, and shows the release summary toast.
- [ ] **Step 2: Run** both test commands. Expected: FAIL.
- [ ] **Step 3: Implement** the sensitivity run (simulates into scratch tables keyed by `sim_run_id`, never the live run) and the UI. Advancing the clock returns the `ReleaseSummary` in the API response.
- [ ] **Step 4: Run** both test commands. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "simulator: sensitivity report; clock advance control"`.

## Definition of Done

- [ ] **Calibration.** `marketlane sim calibrate` shows a weekly any-order rate of 11–15% and per-category rates in the observed band. SIM-v1 is **frozen** (YAML committed; fingerprint recorded in `evidence/simulator_calibration.md`) **before** EXP-001 is registered for the final run.
- [ ] **Clock walk-through in the UI.** Advancing to 12 Jan 10:00 shows purchases; 19 Jan 10:00 shows refunds and maturity; re-advancing changes nothing.
- [ ] **Scenarios.** SC09, SC11, SC12 and SC15 are PASS; the SC07 fatigue test passes.
- [ ] **Review Focus 2.** The jump-equals-stepwise test passes.
- [ ] **Evidence.** `evidence/simulator_sensitivity.md` is committed.

## Evidence produced

`evidence/simulator_calibration.md`, `evidence/simulator_sensitivity.md`, `SIM-v1.yaml` with sources, and four PASS rows.

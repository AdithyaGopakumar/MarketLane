# P07 — Evaluation and decisions

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. Global Constraints and Review Focus in [README.md](README.md) apply to every task.

**Goal:** Turn mature simulated outcomes into honest per-cluster decisions. Each decision is SCALE, CONTINUE_TESTING, INCONCLUSIVE, PAUSE_HARM or BLOCKED, and comes with:
- intention-to-treat effects versus control;
- Newcombe intervals and Holm correction;
- a bootstrap profit guardrail;
- a plain-language explanation.

Runs before maturity are interim: logged, and they decide nothing.

**Architecture:**
- `evaluation.stats` is pure and has its own unit tests.
- `metrics.customer_outcomes` builds one row per assignment from SIMULATED rows only.
- `decide` applies the ordered rules.
- `run_analysis` persists the run, its results and its decisions, and exports the evidence CSV.

**Tech stack:** scipy.stats (norm, fisher_exact), numpy (bootstrap), SQLAlchemy Core.

**Spec:** design §12 (Section 6), §10 (metrics, minimum meaningful lift), §18 calls 1 and 5; architecture §6; product FR-024 and FR-025.

**Depends on:** P06 | **Target:** Thu 24 Dec | **Branch:** `p07-evaluation`

**Scenarios:** closes SC08, SC10, SC11 (effect vs control), SC12 (mature vs interim) and SC22 (fixture and peeking).

## Scope

**In:**
- migration `0011_evaluation.sql`;
- `evaluation.stats`, `metrics`, `decide`, `run` and `fixtures`;
- `POST /api/experiments/{id}/analyse` and `GET /api/experiments/{id}/results`;
- the decision table and explanations on ExperimentDetail;
- `evidence/experiment_results.csv`;
- the decision-sensitivity report;
- harness cases SC08, SC10, SC11, SC12 and SC22.

**Out:** rollout (P08).

## Interfaces

**Consumes:**
- `outcome_orders`, `outcome_refunds`, `customer_events` (P06);
- `send_attempts` (P05);
- `assignments`, `experiment_cells`, `experiment_arms`, `srm_checks` (P04);
- `get_business_time`.

**Produces:**
- **Pure statistics (`app.evaluation.stats`):**
  - `newcombe_diff_ci(x1: int, n1: int, x0: int, n0: int, conf=0.95) -> tuple[float, float]`;
  - `two_prop_z(x1, n1, x0, n0) -> float` (two-sided p);
  - `fisher_exact_p(x1, n1, x0, n0) -> float`;
  - `primary_p(x1, n1, x0, n0) -> tuple[float, Literal["Z","FISHER"]]`;
  - `bootstrap_mean_diff(t: Sequence[float], c: Sequence[float], B=10_000, seed: int) -> tuple[float, float, float]`;
  - `holm(pvals: dict[str, float], alpha=0.05) -> dict[str, tuple[float, bool]]`;
  - `class EmptyArm(ValueError)`.
- **Outcomes (`app.evaluation.metrics`):**
  - `CustomerOutcome(assignment_id, cluster_id, arm_code, kept_buyer_cat: bool, kept_buyer_any: bool, orders: int, profit_inr: Decimal, delivered: bool, opened: bool, clicked: bool, opted_out: bool, mature: bool)`;
  - `customer_outcomes(conn, experiment_id, as_of) -> list[CustomerOutcome]`.
- **Decisions (`app.evaluation.decide`):**
  - `ArmResult(arm_code, n, buyers, rate, profit_mean, profit_values: Sequence[float] | None, delivered, optouts)`;
  - `CellInputs(cluster_id, layout, min_meaningful_lift, optout_limit=0.02, pool_remaining: int, offer_valid: bool, budget_ok: bool, stock_ok: bool)`;
  - `Prechecks(srm_ok, suppression_balance_ok, control_unsent, mature, unique_events)`;
  - `decide(cell: CellInputs, arms: dict[str, ArmResult], effects: dict[str, Effect], prechecks: Prechecks) -> Decision(decision, chosen_arm, reason_code, explanation, arm_blocks: dict[str, str])`. The guardrail works per arm: an arm that passes the primary criterion with profit below control is blocked (`arm_blocks`). The cell is BLOCKED only if no other arm qualifies (P07 call).
- **Runs (`app.evaluation.run`):** `run_analysis(conn, experiment_id, as_of: datetime | None, actor) -> str` (the analysis_id). `as_of=None` means the lab clock.
- **Fixtures (`app.evaluation.fixtures`):**
  - `load_fixture(name: Literal["MARGIN_REVERSAL","CONTROL_ORGANIC","SMALL_SAMPLE","SAMPLE_RATIO_MISMATCH"]) -> dict[str, ArmResult]`, from `backend/data/source/fixtures/experiment_metric_checks.csv`;
  - profit per assigned = `(buyers × (basket × (1 − discount_fraction) − cogs − fulfilment) − contact_cost_total) / assigned`.
- **Reason codes:**
  - BLOCKED: `SRM`, `SUPPRESSION_IMBALANCE`, `CONTROL_CONTACTED`, `IMMATURE`, `DUPLICATE_EVENTS`, `EMPTY_ARM`, `GUARDRAIL_PROFIT`, `ROLLOUT_UNSUPPORTED`;
  - PAUSE_HARM: `HARM_PRIMARY`, `HARM_OPTOUT`, `HARM_PROFIT`;
  - SCALE: `SIGNIFICANT_AND_PROFITABLE`;
  - CONTINUE_TESTING: `PROMISING_NOT_SIGNIFICANT`;
  - INCONCLUSIVE: `INSUFFICIENT_SAMPLE`, `NO_MEANINGFUL_EFFECT`.

## Tasks (TODO)

### Task 7.1: Pure statistics

**Files:**
- Create: `backend/app/evaluation/{__init__,stats}.py`
- Test: `backend/tests/evaluation/test_stats.py`

- [ ] **Step 1: Write the failing tests** (reference values computed from the definitions; the first matches Newcombe 1998, method 10).
```python
def test_newcombe_reference():
    lo, hi = newcombe_diff_ci(56, 70, 48, 80)
    assert (round(lo, 4), round(hi, 4)) == (0.0524, 0.3339)

def test_zero_event_arms_are_finite():                     # Review Focus 3
    lo, hi = newcombe_diff_ci(0, 100, 0, 100); assert math.isfinite(lo) and math.isfinite(hi) and lo < 0 < hi
    assert (round(lo, 4), round(hi, 4)) == (-0.037, 0.037)
    assert newcombe_diff_ci(10, 10, 0, 10)[1] == 1.0

def test_empty_arm_raises_empty_arm():
    with pytest.raises(EmptyArm): newcombe_diff_ci(0, 0, 3, 10)

def test_z_reference():
    assert two_prop_z(180, 1000, 100, 1000) == pytest.approx(2.53e-7, rel=0.01)

def test_fisher_used_when_expected_cell_lt_5():
    assert primary_p(2, 6, 1, 6)[1] == "FISHER" and primary_p(180, 1000, 100, 1000)[1] == "Z"

def test_holm_reference():
    out = holm({"a": 0.01, "b": 0.04, "c": 0.03})
    assert {k: round(v[0], 4) for k, v in out.items()} == {"a": 0.03, "b": 0.06, "c": 0.06}
    assert [k for k, v in out.items() if v[1]] == ["a"]

def test_bootstrap_is_seeded_and_brackets_diff():
    t, c = [1.0] * 50 + [0.0] * 50, [0.0] * 100
    d1 = bootstrap_mean_diff(t, c, B=2000, seed=7); d2 = bootstrap_mean_diff(t, c, B=2000, seed=7)
    assert d1 == d2 and d1[1] < 0.5 < d1[2]
```
- [ ] **Step 2: Run** `uv run pytest tests/evaluation/test_stats.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** the functions.
  - Wilson intervals with z = `norm.ppf(0.975)`. Newcombe: `lo = d − √((p1−l1)² + (u0−p0)²)` and `hi = d + √((u1−p1)² + (p0−l0)²)`, clipped to [−1, 1].
  - `fisher_exact_p` uses `scipy.stats.fisher_exact` (two-sided). `primary_p` chooses Fisher when any expected count is < 5.
  - The bootstrap resamples both arms with `numpy.random.default_rng(seed)` and uses percentile 2.5 / 97.5.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "evaluation: pure statistics with reference tests"`.

### Task 7.2: Per-customer outcomes

**Files:**
- Create: `backend/migrations/sql/0011_evaluation.sql`, `backend/app/evaluation/metrics.py`
- Test: `backend/tests/evaluation/test_metrics.py`

- [ ] **Step 1: Write the failing tests** (build small worlds with helper inserts on a clone).
```python
def test_kept_buyer_window_is_half_open(dbs): ...           # order at assigned_at + 7d exactly → not counted
def test_fully_refunded_is_not_kept(dbs): ...
def test_partial_refund_still_kept(dbs): ...
def test_refund_after_maturity_ignored(dbs): ...            # refund at +14d 00:01 → kept
def test_profit_formula(dbs):
    # gross 1000, discount 200, cogs 600, fulfilment 50, 1 attempt 0.08 → 149.92
    assert outcome_for(dbs, "ASG-x").profit_inr == Decimal("149.92")
def test_refund_profit_includes_recovery_and_handling(dbs): ...   # refund 800, cogs recovered 0.85×600, handling 35
def test_only_simulated_rows_read(dbs): ...                 # a LIVE_TEST order for the same subject is ignored
def test_every_assignment_has_a_row_itt(dbs, matured): ...  # count == assignments, incl. suppressed sends
```
- [ ] **Step 2: Run** `uv run pytest tests/evaluation/test_metrics.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** the tables (`analysis_runs`, `analysis_results`, `decisions`) and `customer_outcomes`. It is one SQL query with CTEs:
  - assignments;
  - orders in `[assigned_at, assigned_at + 7 d)`;
  - refunds placed `< assigned_at + 14 d`;
  - attempt costs, events and unsubscribes.

  It returns one row per assignment. Profit is
  `Σ(gross − discount − refund − cogs + cogs_recovered − fulfilment − return_handling) − Σ attempt cost`.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "evaluation: intention-to-treat per-customer outcomes"`.

### Task 7.3: Decisions and analysis runs

**Files:**
- Create: `backend/app/evaluation/{decide,run,fixtures,explain}.py`, `backend/app/scenarios/cases/{sc08,sc10,sc11,sc12,sc22}.py`
- Test: `backend/tests/evaluation/test_decide.py`, `backend/tests/evaluation/test_run.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_margin_reversal_blocks_a_on_guardrail():                         # SC10
    arms = load_fixture("MARGIN_REVERSAL")
    assert [round(arms[k].profit_mean, 2) for k in ("CONTROL", "A", "B")] == [35.00, 26.92, 39.92]
    d = decide(cell(min_meaningful_lift=0.02), arms, effects_from(arms), ok_prechecks())
    assert (d.decision, d.chosen_arm, d.arm_blocks) == ("SCALE", "B", {"A": "GUARDRAIL_PROFIT"})
    only_a = {k: arms[k] for k in ("A", "CONTROL")}                         # L2-style cell with A's numbers
    assert (decide(cell(layout="L2"), only_a, effects_from(only_a), ok_prechecks()).decision,
            decide(cell(layout="L2"), only_a, effects_from(only_a), ok_prechecks()).reason_code) == ("BLOCKED", "GUARDRAIL_PROFIT")

def test_control_organic_kept():                                          # SC11
    assert load_fixture("CONTROL_ORGANIC")["CONTROL"].buyers == 10

def test_small_sample_inconclusive():
    assert decide(cell(layout="L0"), load_fixture("SMALL_SAMPLE"), {}, ok_prechecks()).reason_code == "INSUFFICIENT_SAMPLE"

def test_srm_fixture_blocked():                                           # SC22
    assert decide(cell(), load_fixture("SAMPLE_RATIO_MISMATCH"), {}, prechecks(srm_ok=False)).reason_code == "SRM"

def test_empty_arm_blocked_not_crash():                                   # Review Focus 3
    assert decide(cell(), {"A": arm(n=0), "CONTROL": arm(n=50)}, {}, ok_prechecks()).reason_code == "EMPTY_ARM"

def test_pause_harm_on_optout_above_2pct(): ...
def test_rule_order_blocked_before_pause_before_scale(): ...
def test_interim_run_stores_no_decisions(dbs, sent_exp):                 # SC12, SC22 peeking
    advance(dbs, "2026-01-12T10:00"); aid = run_analysis(dbs.app, "EXP-001", None, analyst())
    assert run_row(dbs, aid).interim and decisions(dbs, aid) == [] and last_audit(dbs).action == "analysis.interim"

def test_mature_run_decides_every_cluster(dbs, sent_exp):
    advance(dbs, "2026-01-19T10:00"); aid = run_analysis(dbs.app, "EXP-001", None, analyst())
    assert {d.cluster_id for d in decisions(dbs, aid)} == set(experiment_clusters(dbs)) and all(d.explanation for d in decisions(dbs, aid))

def test_sc12_day10_refund_changes_mature_result(dbs): ...
def test_holm_family_is_whole_experiment(dbs, sent_exp): ...            # p_holm uses all treatment-vs-control p's across cells
def test_no_api_can_set_a_decision(client_as): ...                       # no PUT/PATCH route on decisions; POST analyse can't take a decision field
```
- [ ] **Step 2: Run** `uv run pytest tests/evaluation/test_decide.py tests/evaluation/test_run.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** `decide`, `run_analysis`, the explanation template and the five cases.
  - **`decide`:** applies design §12's table in order: BLOCKED → PAUSE_HARM → SCALE → CONTINUE_TESTING → INCONCLUSIVE.
    - An arm that passes the primary criterion but has profit below control goes into `arm_blocks` with `GUARDRAIL_PROFIT`. The cell SCALEs a different qualifying arm if one exists, and the explanation names both. Otherwise the cell is BLOCKED `GUARDRAIL_PROFIT`.
    - When both arms qualify, choose the higher profit and state whether A vs B is significant: descriptive Newcombe on A − B.
  - **`run_analysis`:**
    1. Interim if `as_of < max(assigned_at) + 14 d`.
    2. Prechecks:
       - SRM from `srm_checks`;
       - suppression balance = a chi-square on SUPPRESSED counts by arm (dispatch stage written here);
       - zero CONTROL sends;
       - maturity;
       - duplicate event-ID check.
    3. Effects per treatment vs control.
    4. Holm across all of them.
    5. Bootstrap with seed `int(sha256(analysis_id)[:8], 16)`.
    6. Persist and audit.
  - **`explain.py`:** a deterministic sentence template, not an LLM.
- [ ] **Step 4: Run** `uv run pytest tests/evaluation -v && uv run marketlane scenarios run --only SC08,SC10,SC11,SC12,SC22`. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "evaluation: ordered decision rules, interim guard, analysis runs; scenario cases"`.

### Task 7.4: Results API, decision table, evidence export

**Files:**
- Create: `backend/app/api/results.py`, `backend/app/evaluation/export.py`, `frontend/src/pages/experiment/DecisionTable.tsx`, `frontend/src/pages/experiment/ArmChart.tsx`
- Modify: `cli.py` (`analyse EXP-001`, `results export`, `sim sensitivity --decisions`)
- Test: `backend/tests/evaluation/test_export.py`, `frontend/src/pages/experiment/__tests__/DecisionTable.test.tsx`

- [ ] **Step 1: Write the failing tests:**
  - **CSV:** the header equals the template's `experiment_id,mode,cluster_id,variant_version,assigned,delivered,clicked_customers,retained_buyers,mature,contribution_per_assigned_inr,effect_vs_control,uncertainty,multiplicity_method,decision,reason,evidence_reference`; the mode is `SIMULATED`; there is one row per cluster × arm;
  - **DecisionTable:** shows per cluster the layout, n per arm, rate, effect and CI, Holm p, profit per assigned and its CI, opt-outs, the decision badge and the explanation;
  - an `INTERIM` banner when the latest run is interim;
  - the "Ask about this ↗" link carries `?q=` with the cluster and experiment (the Ask page arrives in P09).
- [ ] **Step 2: Run** both test commands. Expected: FAIL.
- [ ] **Step 3: Implement** the routes, export and components.
  - The ArmChart is Recharts: rates with CI error bars per arm.
  - Decision sensitivity reruns the analysis on the sensitivity sim runs (P06) and lists any decision that flips.
- [ ] **Step 4: Run** both test commands. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "evaluation: results api, decision table, evidence csv, decision sensitivity"`.

## Definition of Done

- [ ] After advancing to 19 Jan 10:00 and running `marketlane analyse EXP-001`, every tested cluster has a stored decision with n, interval, maturity, profit and reason. L0 clusters read INCONCLUSIVE / INSUFFICIENT_SAMPLE.
- [ ] An analysis before maturity is INTERIM, audited and decision-free.
- [ ] The fixtures reproduce ₹35.00 / ₹26.92 / ₹39.92, with A blocked by the guardrail.
- [ ] SC08, SC10, SC11, SC12 and SC22 are PASS.
- [ ] `evidence/experiment_results.csv` and `evidence/decision_sensitivity.md` are committed.
- [ ] The Review Focus 3 tests pass.

## Evidence produced

`evidence/experiment_results.csv`, `evidence/decision_sensitivity.md`, analysis-run audit rows, and five PASS rows.

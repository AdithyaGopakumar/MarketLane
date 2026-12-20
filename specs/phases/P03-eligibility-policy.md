# P03 — Eligibility and policy rules

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. Global Constraints and Review Focus in [README.md](README.md) apply to every task.

**Goal:** Build one rules module, RULES-v1. It decides who may be contacted and what may be sent, with every failing reason and its evidence. It is used in bulk at PLANNING and per recipient at DISPATCH, over the read-only source plus audited runtime change events. Also ship the Customers tab, the service queue and the analyst "Change inputs" panel.

**Architecture:**
- The rules are **pure functions over a `SubjectState` snapshot**.
- Loaders build the snapshots. This phase's loaders cover source data plus change events. Later phases register more facts:
  - P04: holdout and running experiment;
  - P05: runtime contacts and budget.
- Persisting decisions is a separate step.

**Tech stack:** Python dataclasses, SQLAlchemy Core, zoneinfo.

**Spec:** design §9 (Section 3); architecture §3.3 (change-event tables, `eligibility_decisions`); product FR-008–FR-014.

**Depends on:** P01 (runs in parallel with P02) | **Target:** Mon 21 Dec | **Branch:** `p03-policy`

**Scenarios:**
- Closed here: SC03, SC04, SC14.
- Rule halves only: SC13 and SC16. Their end-to-end halves close in P05 and P08.

## Scope

**In:**
- migration `0007_policy.sql`;
- `policy.reasons`, `state`, `rules`, `changes`, `quiet_hours` and `offer_claims`;
- the change-inputs API;
- the service queue;
- the Customers / CustomerDetail pages and the ChangeInputs panel;
- harness cases SC03, SC04 and SC14.

**Out:** the reservation tables (P05) and experiment tables (P04). Their facts plug in through `register_facts`.

## Interfaces

**Consumes:** `clean.*` (P01), `get_business_time`, `record_event`, `require_role`, `stable_id`.

**Produces:**
- **`app.policy.reasons`:**
  - `ReasonCode = Literal["CONSENT","SUPPRESSION","SERVICE_FIRST","QUIET_HOURS","FREQUENCY","OFFER","STOCK","BUDGET","ENDPOINT","HOLDOUT","ACTIVE_EXPERIMENT"]`;
  - `Reason(code: ReasonCode, detail: str, evidence_ids: list[str])`;
  - `EXCLUDE = {CONSENT, SUPPRESSION, SERVICE_FIRST, FREQUENCY, HOLDOUT, ACTIVE_EXPERIMENT}` and `BLOCK = {OFFER, STOCK, BUDGET, ENDPOINT}`; QUIET_HOURS only reschedules.
- **`app.policy.state`:**
  - `SubjectState` is a frozen dataclass:
    - `subject_type, subject_id, recipient_key, channel, mode`;
    - `consent: ConsentFact(status, evidence_id)`;
    - `suppressions: list[Fact]`, `open_cases: list[CaseFact]`;
    - `promotions_7d: int`;
    - `offer: OfferFact | None`, `featured_stock: dict[str, int]`, `category_in_stock: int`;
    - `budget_remaining_inr: Decimal | None`, `worst_case_inr: Decimal`;
    - `endpoint: EndpointFact`;
    - `quiet_start_hour: int = 22`, `quiet_end_hour: int = 8`;
    - `control_arm_of: str | None`, `running_experiment: str | None`.
  - `EvalContext(context_type: Literal["EXPERIMENT","ROLLOUT","SEND"], context_id: str, mode, channel, offer_id: str | None, category: str | None, featured_skus: list[str], at: datetime, send_time: datetime, campaign_ref: str | None, experiment_id: str | None)`.
  - `load_states(conn, subject_ids: list[str], ctx: EvalContext) -> dict[str, SubjectState]`, batched with one query per fact type.
  - `register_facts(name: str, loader: Callable[[Connection, list[str], EvalContext], dict[str, dict]])`. Later phases add loaders for `promotions_7d`, `budget_remaining_inr`, `control_arm_of` and `running_experiment`.
  - `promotions_in_window(conn, recipient_keys, channel, mode, start, end) -> dict[str, int]`. In this phase it counts seed sends from `clean.seed_sends` when `mode == "SIMULATED"`; P05 adds runtime sends and active reservations.
- **`app.policy.rules`:**
  - `evaluate(state: SubjectState, ctx: EvalContext, checkpoint: Literal["PLANNING","DISPATCH"]) -> EligibilityResult(eligible: bool, reasons: list[Reason], reschedule_to: datetime | None)`. It is pure, records every failing reason, and never raises on bad data: missing facts fail closed.
  - `check(conn, subject_id, ctx, checkpoint, only: set[ReasonCode] | None = None) -> EligibilityResult` and `check_bulk(conn, subject_ids, ctx, checkpoint) -> dict[str, EligibilityResult]`. `only` limits evaluation to the named rules; P05's final pre-provider re-check uses `{"CONSENT","SUPPRESSION"}`. Both load, evaluate and persist `eligibility_decisions` with `ruleset_version="RULES-v1"` and `policy_doc_ids`.
- **Quiet hours and offer claims:**
  - `app.policy.quiet_hours.next_allowed(send_time: datetime, start_hour=22, end_hour=8) -> datetime | None` (None if already allowed).
  - `app.policy.offer_claims.parse_claims(text: str) -> list[Claim(kind: Literal["PCT","INR_OFF","MIN_BASKET","FREE_SHIPPING"], value: Decimal, span: str)]`.
  - `app.policy.offer_claims.validate_claims(claims, offer: OfferFact) -> list[Reason]`.
- **`app.policy.changes`:**
  - `record_consent(conn, *, subject_id, channel, status, effective_at, origin, actor, reason) -> str`;
  - `open_case(...)`, `resolve_case(...)`, `set_stock(conn, *, sku, available_pieces, ...)` and `set_offer_status(conn, *, offer_id, status, ...)`.
  - Every one writes an audit event.
- **Routes:**
  - `POST /api/inputs/consent | support-case | stock | offer` (ANALYST);
  - `GET /api/service-queue`, `GET /api/customers?q=` and `GET /api/customers/{id}` (VIEWER+).

## Tasks (TODO)

### Task 3.1: Reasons, change events, effective state

**Files:**
- Create: `backend/migrations/sql/0007_policy.sql`, `backend/app/policy/{__init__,reasons,state,changes}.py`
- Test: `backend/tests/policy/test_state_changes.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_consent_event_overrides_snapshot(dbs):
    record_consent(dbs.app, subject_id="CU000001", channel="EMAIL", status="OPTED_OUT",
                   effective_at=ist("2026-01-05T08:00"), origin="SCENARIO", actor=analyst(), reason="SC03")
    s = load_states(dbs.app, ["CU000001"], ctx(at=ist("2026-01-05T09:00")))["CU000001"]
    assert s.consent.status == "OPTED_OUT" and s.consent.evidence_id.startswith("CNS-")

def test_future_effective_event_is_ignored(dbs): ...      # effective_at after ctx.at → snapshot status
def test_unknown_snapshot_is_not_consent(dbs): ...        # a customer with UNKNOWN EMAIL → consent.status == "UNKNOWN"
def test_all_channel_suppression_applies_to_email(dbs): ...
def test_open_case_facts_include_2024_tickets(dbs): ...   # strict SERVICE_FIRST; ticket opened in 2024 still listed
def test_every_change_is_audited(dbs): ...
```
- [ ] **Step 2: Run** `uv run pytest tests/policy/test_state_changes.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** the change-event tables (architecture §3.3), the `record_*` functions and `load_states`.
  - The latest event with `effective_at ≤ ctx.at` wins over the snapshot.
  - Stock comes from `source.product_inventory` overlaid by `inventory_events`.
  - The offer comes from `source.offer_catalog` overlaid by `offer_events`.
  - Quiet hours come from `customer_preferences.quiet_start_hour` / `quiet_end_hour` (all 22/8 in the data; personas default to 22/8).
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "policy: change events and effective subject state"`.

### Task 3.2: Pure rules and quiet hours

**Files:**
- Create: `backend/app/policy/{rules,quiet_hours}.py`
- Test: `backend/tests/policy/test_rules.py`, `backend/tests/policy/test_quiet_hours.py`

- [ ] **Step 1: Write the failing tests** (pure: build `SubjectState` with `make_state(**overrides)`).
```python
def test_all_failing_reasons_recorded():
    r = evaluate(make_state(consent=C("OPTED_OUT"), open_cases=[case()]), ctx(), "PLANNING")
    assert not r.eligible and {x.code for x in r.reasons} == {"CONSENT", "SERVICE_FIRST"}

@pytest.mark.parametrize("n,ok", [(0, True), (1, True), (2, False)])
def test_frequency_cap(n, ok): assert evaluate(make_state(promotions_7d=n), ctx(), "DISPATCH").eligible is ok

def test_holdout_and_active_experiment():
    assert codes(evaluate(make_state(control_arm_of="EXP-001"), ctx(), "DISPATCH")) == {"HOLDOUT"}
    assert codes(evaluate(make_state(running_experiment="EXP-001"), ctx(experiment_id="EXP-002"), "PLANNING")) == {"ACTIVE_EXPERIMENT"}
    assert evaluate(make_state(running_experiment="EXP-001"), ctx(experiment_id="EXP-002"), "DISPATCH").eligible  # planning only

def test_stock_budget_offer_block():
    assert "STOCK" in codes(evaluate(make_state(featured_stock={"SKU00001": 0}), ctx(featured_skus=["SKU00001"]), "DISPATCH"))
    assert "STOCK" in codes(evaluate(make_state(category_in_stock=4), ctx(featured_skus=[]), "DISPATCH"))
    assert "BUDGET" in codes(evaluate(make_state(budget_remaining_inr=Decimal("299"), worst_case_inr=Decimal("300")), ctx(), "DISPATCH"))
    assert "OFFER" in codes(evaluate(make_state(offer=offer(valid_until=date(2026, 1, 31))), ctx(send_time=ist("2026-02-01T10:00")), "DISPATCH"))

def test_endpoint_rules():
    assert "ENDPOINT" in codes(evaluate(make_state(mode="LIVE_TEST", endpoint=E(address_suffix=".test")), ctx(mode="LIVE_TEST"), "DISPATCH"))
    assert "ENDPOINT" in codes(evaluate(make_state(mode="LIVE_TEST", subject_type="CUSTOMER"), ctx(mode="LIVE_TEST"), "DISPATCH"))

def test_missing_fact_fails_closed():
    assert "CONSENT" in codes(evaluate(make_state(consent=None), ctx(), "DISPATCH"))

@pytest.mark.parametrize("t,expected", [("21:59", None), ("22:00", "next 08:00"), ("23:00", "next 08:00"),
                                        ("07:59", "same 08:00"), ("08:00", None)])
def test_quiet_hours_boundaries(t, expected): ...
```
- [ ] **Step 2: Run** `uv run pytest tests/policy/test_rules.py tests/policy/test_quiet_hours.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** the rules in design §9's table order. `evaluate` returns the union of reasons.
  - **QUIET_HOURS** sets `reschedule_to` and adds a `Reason("QUIET_HOURS", …)` without making the subject ineligible.
  - **OFFER** at evaluation checks:
    - the offer exists;
    - its status is ACTIVE;
    - `valid_from ≤ send_time.date() ≤ valid_until`;
    - the category matches.

    Copy claims are checked at message creation (Task 3.3, wired in P04).
  - **STOCK** requires featured SKUs > 0 and ≥ 5 in-stock SKUs in the category.
  - **BUDGET** requires `remaining ≥ worst_case`; an INFORMATION offer has worst case 0.
  - **Applicability.** OFFER and BUDGET apply only when `ctx.offer_id` is set. STOCK applies only when `ctx.category` or `ctx.featured_skus` is set. An audience count with no offer, like A09, therefore checks contact permission only.
  - **ENDPOINT:**
    - SIMULATED requires `subject_type == "CUSTOMER"`;
    - LIVE_TEST requires a persona with `allowlisted and verified` and an address not ending `.test`, and no `TEST_PUSH_` token.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "policy: RULES-v1 pure evaluation and quiet hours"`.

### Task 3.3: Offer-claim parser

**Files:**
- Create: `backend/app/policy/offer_claims.py`
- Test: `backend/tests/policy/test_offer_claims.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_percent_and_rupee_claims():
    assert kinds(parse_claims("Flat 25% off, save up to ₹300 on orders above Rs. 500")) == [("PCT", 25), ("INR_OFF", 300), ("MIN_BASKET", 500)]

def test_copy_exceeding_offer_is_rejected():
    reasons = validate_claims(parse_claims("Get 25% off today"), offer(pct=10, cap=200, min_basket=500))
    assert [r.code for r in reasons] == ["OFFER"] and "25%" in reasons[0].detail

def test_devanagari_digits_are_parsed():                     # Review Focus 4
    assert kinds(parse_claims("सभी पर २५% छूट")) == [("PCT", 25)]

def test_information_offer_rejects_any_discount_claim():
    assert codes(validate_claims(parse_claims("10% off"), offer(offer_type="INFORMATION", pct=0))) == ["OFFER"]

def test_banned_claims():                                    # "free", "guaranteed", "100%", "lowest price ever"
    assert codes(validate_claims(parse_claims("Guaranteed lowest price ever"), offer(pct=10))) == ["OFFER"]
```
- [ ] **Step 2: Run** `uv run pytest tests/policy/test_offer_claims.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** `parse_claims` and `validate_claims`.
  - **`parse_claims`:**
    - normalise first: NFKC, Devanagari digits `०-९` → `0-9`, collapsed whitespace;
    - then regexes for `N%`, `N per cent`, `₹N` / `Rs. N` / `INR N` off, and `above/over/min ₹N` as the minimum basket;
    - the banned-phrase list lives in the module.
  - **`validate_claims`:**
    - PCT must be ≤ `offer.discount_pct`;
    - INR_OFF must be ≤ `discount_cap_inr`;
    - MIN_BASKET must be ≥ `min_basket_inr`;
    - FREE_SHIPPING needs `shipping_subsidy_inr > 0`.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "policy: offer-claim parser with Devanagari digits"`.

### Task 3.4: Bulk check, persistence, scenario cases

**Files:**
- Modify: `backend/app/policy/rules.py` (`check`, `check_bulk`)
- Create: `backend/app/scenarios/cases/{sc03,sc04,sc14}.py`
- Test: `backend/tests/policy/test_check_bulk.py`, `backend/tests/scenarios/test_sc03_sc04_sc14.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_email_planning_eligibility_matches_audit(dbs):
    res = check_bulk(dbs.app, all_customer_ids(dbs), ctx(channel="EMAIL", at=CUTOFF_DAY, offer_id=None), "PLANNING")
    assert sum(r.eligible for r in res.values()) == 3_619                     # A09, no frequency/budget/experiment facts yet

def test_sc03_cu000001_excluded_with_consent_evidence(dbs):
    apply_sc03(dbs)                                                              # record_consent(..., origin="SCENARIO")
    r = check(dbs.app, "CU000001", ctx(channel="EMAIL"), "PLANNING")
    assert not r.eligible and r.reasons[0].code == "CONSENT" and r.reasons[0].evidence_ids
    assert decision_rows(dbs, "CU000001")[0].ruleset_version == "RULES-v1"

def test_sc04_open_case_routed_to_service_queue(dbs, client_as): ...           # SERVICE_FIRST + row in /api/service-queue (ticket, issue_type, priority, age_days)
def test_check_bulk_5200_under_10s(dbs): ...                                    # performance guard
```
- [ ] **Step 2: Run** `uv run pytest tests/policy/test_check_bulk.py tests/scenarios/test_sc03_sc04_sc14.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** `check` and `check_bulk` (load, then evaluate, then bulk-insert `eligibility_decisions` with `stable_id("ELG", context_id, subject_id, checkpoint, at)`), and the three cases.
  - SC14 schedules a 23:00 send and expects `reschedule_to` the next day at 08:00, with reason QUIET_HOURS.
  - SC03 and SC04 drive `check`.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "policy: persisted bulk checks; SC03 SC04 SC14 cases"`.

### Task 3.5: Customers tab, service queue, Change inputs

**Files:**
- Create: `backend/app/api/{customers,inputs}.py`, `frontend/src/pages/{Customers,CustomerDetail,ChangeInputs}.tsx`, `frontend/src/pages/overview/ServiceQueue.tsx`
- Test: `backend/tests/api/test_inputs_customers.py`, `frontend/src/pages/__tests__/Customers.test.tsx`

- [ ] **Step 1: Write the failing tests.**
  - **Backend:**
    - a viewer POST to `/api/inputs/consent` gets 403 plus an audit row;
    - an analyst POST creates a `consent_events` row with actor and reason, and the next `GET /api/customers/CU000001` shows EMAIL `OPTED_OUT` and the latest decision reasons;
    - `/api/service-queue` returns 711 customers sorted by priority then age.
  - **Frontend:**
    - CustomerDetail lists eligibility decisions with reason codes and evidence IDs;
    - the ChangeInputs panel is visible only to ANALYST;
    - submitting requires a reason.
- [ ] **Step 2: Run** `uv run pytest tests/api/test_inputs_customers.py -v` and `npm test -- --run src/pages/__tests__/Customers.test.tsx`. Expected: FAIL.
- [ ] **Step 3: Implement** the routes (pydantic bodies: `effective_at` defaults to the current lab time) and the pages. The ChangeInputs panel has 4 forms: opt out, open case, set stock, suspend offer. The service queue is a table on Overview. Run `npm run gen:api`.
- [ ] **Step 4: Run** both test commands. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "customers: profile, service queue, audited change inputs"`.

## Definition of Done

- [ ] PLANNING eligibility for EMAIL reproduces the audit's 3,619 count.
- [ ] Every exclusion row has a reason code, detail, evidence IDs, `RULES-v1` and policy document IDs.
- [ ] An analyst can opt CU000001 out, set STK-SKU00001's SKU to zero stock, open a case and suspend an offer in the UI. Each change is audited and reflected by the next check.
- [ ] SC03, SC04 and SC14 are PASS. The SC13 and SC16 rule-level tests pass, and their harness rows stay NOT_IMPLEMENTED until P05/P08.
- [ ] The Review Focus 4 Devanagari test passes.

## Evidence produced

Eligibility decisions in `runtime.eligibility_decisions`, change-event audit rows, and three PASS harness rows.

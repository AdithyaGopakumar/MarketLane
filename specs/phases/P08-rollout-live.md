# P08 — Approval, rollout, webhooks and the live classmate path

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. Global Constraints and Review Focus in [README.md](README.md) apply to every task.

**Goal:**
- An approver signs off on a SCALE rollout, or a labelled DEMO_FIXTURE, that goes only to the cluster's untouched POOL, through the same dispatcher.
- Provider callbacks are verified and deduplicated.
- Classmates can register, confirm, be placed in a cluster and receive a wrapped classroom email (Mailpit placeholder) with signed click, checkout and unsubscribe links.
- A hard live gate stops any synthetic identity.

**Architecture:**
- Approvals freeze their terms.
- Rollouts enqueue `kind=ROLLOUT` logical sends from POOL assignments, or from live personas for LIVE_TEST.
- `live.registry` is the only module that decrypts an email, inside a provider call.
- Tokens are itsdangerous-signed and backed by `runtime.tokens`.
- Webhooks write `provider_callbacks` first, then apply forward-only transitions.

**Tech stack:** itsdangerous, cryptography (Fernet), hmac, smtplib (Mailpit), FastAPI public routes, React public pages.

**Spec:** design §13 (approval, rollout, callbacks, providers, hard gate, live classmate path); architecture §3.3 (`approvals`, `rollouts`, `provider_callbacks`, `peers`, `personas`, `tokens`), §7, §8; product FR-026–FR-033 and FR-041; the pack's `LIVE_DEMO_GUIDE.md`.

**Depends on:** P07 | **Target:** Fri 25 Dec | **Branch:** `p08-rollout-live`

**Scenarios:** closes SC16, SC17 and SC24 (approve half); finishes SC06 (duplicate webhook) and SC15 (acceptance ≠ delivery).

## Scope

**In:**
- migration `0012_approvals_live.sql`;
- `dispatch.approvals`, `rollout`, `webhooks`, `providers.mailpit` and the full `gate`;
- `live.registry`, `registration`, `tokens` and `render`;
- public routes and pages;
- the Approve rollout UI;
- the real-provider decision.

**Out:** analytics views (P09). FR-041's real-provider adapter is optional (cut list #2).

## Interfaces

**Consumes:**
- `decisions` (P07);
- `enqueue_rollout` signature, `process`, `live_gate` stub, `EmailProvider`, `FaultInjectionProvider` (P05);
- `assign_persona`, `features.spec` (P02);
- `record_consent` (P03);
- `messages.get` (P04).

**Produces:**
- **Approvals (`app.dispatch.approvals`):**
  - `approve_experiment(conn, ref, actor)`, which moves P04's approve here so approvals live in one table;
  - `request_rollout(conn, *, experiment_id, cluster_id, arm_code, demo_fixture: bool, mode, max_recipients, budget_inr, actor) -> str` (a rollout_id, `ROL-…`);
  - `approve_rollout(conn, rollout_id, actor) -> str` (an approval_id).
- **Rollouts (`app.dispatch.rollout`):** `enqueue_rollout(conn, rollout_id) -> int` and `rollout_progress(conn, rollout_id) -> RolloutProgress`.
- **Webhooks (`app.dispatch.webhooks`):** `apply_callback(conn, provider: str, headers, body: bytes) -> CallbackResult(applied: bool, duplicate: bool)`.
- **Mailpit (`app.dispatch.providers.mailpit.MailpitProvider`):**
  - SMTP to `SMTP_HOST:SMTP_PORT`;
  - `supported_receipts = {"ACCEPTED"}`;
  - receipts labelled `PLACEHOLDER`;
  - `get_status` looks up Mailpit's API by the `X-ML-Send-Id` header.
- **Gate (`app.dispatch.gate.live_gate(conn, send)`):** the full SC16 rules (below).
- **Peer registry (`app.live.registry`):** `store_peer(conn, email) -> peer_id`, `fingerprint(email) -> str`, and `email_for_send(conn, peer_id) -> str` (call only from inside the provider adapter).
- **Registration (`app.live.registration`):** `register(conn, *, email, consent: bool, persona: PersonaIn) -> persona_id` (sends the VERIFY email), `confirm(conn, token) -> persona_id`, and `persona_features(persona: PersonaIn) -> dict`.
- **Tokens (`app.live.tokens`):** `issue(conn, kind, subject_id, send_id, ttl) -> str` and `verify(conn, token, kind) -> TokenRecord`, which raises `TokenInvalid(reason)`.
- **Rendering (`app.live.render.render_live(message, persona, send_id) -> RenderedEmail`):**
  - wrapper `WRAP-v1`;
  - banner `Classroom demonstration — fictional, non-redeemable offer`;
  - links `/i/{click_token}` and `/u/{unsubscribe_token}`.
- **Public routes:**
  - `POST /api/public/register`, `GET /api/public/confirm/{token}`;
  - `GET /i/{token}` (302 to `/p/{token}`), `GET /api/public/product/{token}`;
  - `POST /api/public/checkout/{token}`;
  - `GET /u/{token}` and `POST /api/public/unsubscribe/{token}`.
- **Staff routes:**
  - `POST /api/rollouts` (ANALYST), `POST /api/rollouts/{id}/approve` (APPROVER), `GET /api/rollouts/{id}`;
  - `POST /webhooks/email/{provider}` (public, signature-verified).

## Tasks (TODO)

### Task 8.1: Approvals and POOL-only rollout

**Files:**
- Create: `backend/migrations/sql/0012_approvals_live.sql`, `backend/app/dispatch/{approvals,rollout}.py`, `backend/app/api/rollouts.py`
- Modify: `backend/app/experiments/registry.py` (`approve` delegates to `approvals.approve_experiment`)
- Test: `backend/tests/dispatch/test_rollout.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_rollout_requires_scale_or_demo_fixture(dbs, decided):
    with pytest.raises(Forbidden, match="NOT_SCALE"): request_rollout(dbs.app, **args(cluster=inconclusive_cluster(dbs), demo_fixture=False))
    rid = request_rollout(dbs.app, **args(cluster=inconclusive_cluster(dbs), demo_fixture=True)); assert rollout(dbs, rid).is_demo_fixture

def test_requester_cannot_approve_and_viewer_403(dbs, client_as, decided): ...   # SC24 approve half: viewer 403 + BLOCKED audit
def test_rollout_targets_pool_only(dbs, approved_rollout):
    enqueue_rollout(dbs.app, approved_rollout)
    arms = q_all(dbs, "SELECT DISTINCT a.arm_code FROM runtime.logical_sends s JOIN runtime.assignments a ON a.experiment_id = s.experiment_id AND a.customer_id = s.subject_id WHERE s.rollout_id=:r", r=approved_rollout)
    assert arms == ["POOL"]
    assert no_overlap_with_test_recipients(dbs, approved_rollout)

def test_rollout_capped_by_max_recipients_and_budget(dbs): ...
def test_terms_frozen_message_fingerprint_checked(dbs): ...        # message changed after approval -> enqueue refuses
def test_rollout_after_offer_expiry_blocked(dbs): ...              # lab clock 1 Feb → sends SUPPRESSED reason OFFER
def test_demo_fixture_flag_on_every_send_and_api(dbs, client_as): ...
```
- [ ] **Step 2: Run** `uv run pytest tests/dispatch/test_rollout.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** the tables (`approvals`, `rollouts`, `peers`, `personas`, `tokens`; `provider_callbacks` already exists from P05), the functions and the routes. Also, in `0012`:
  - add the FK `logical_sends.rollout_id → rollouts`;
  - extend `logical_sends.kind` CHECK to `(TEST, ROLLOUT, TRANSACTIONAL)`.
  - `terms` jsonb freezes the experiment version, cluster, arm, message ID/version/fingerprint, offer, max recipients and budget.
  - For SIMULATED, `enqueue_rollout` selects POOL assignments for the cluster, ordered by hash, limited to `max_recipients`. For LIVE_TEST, it selects verified, allowlisted personas whose `cluster_id` matches.
  - `campaign_ref = rollout_id`, `kind = ROLLOUT`, and `scheduled_at` = the approval's lab time, rounded up to the next allowed hour.
  - Rollout outcomes are released by P06's `release_until` (already covers rollouts) and labelled by `rollout_id`.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "rollout: frozen approvals and POOL-only rollouts with demo-fixture label"`.

### Task 8.2: Webhooks, Mailpit placeholder, fault duplicates

**Files:**
- Create: `backend/app/dispatch/webhooks.py`, `backend/app/dispatch/providers/mailpit.py`, `backend/app/api/webhooks.py`
- Test: `backend/tests/dispatch/test_webhooks.py`, `backend/tests/dispatch/test_mailpit.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_duplicate_callback_is_noop(dbs, accepted_send):                    # SC06
    body = callback(accepted_send, "DELIVERED", event_id="ev-1")
    assert apply_callback(dbs.app, "fault", signed(body), body).applied
    r = apply_callback(dbs.app, "fault", signed(body), body); assert r.duplicate and not r.applied
    assert count_events(dbs, accepted_send, "DELIVERED") == 1

def test_bad_signature_rejected_and_audited(dbs, client): ...               # 401 + BLOCKED audit, raw stored with signature_ok=false
def test_backward_transition_ignored(dbs, delivered_send): ...              # ACCEPTED after DELIVERED → no change
def test_accepted_is_not_delivered(dbs, accepted_send): ...                 # SC15: state ACCEPTED; no DELIVERED event without a receipt
def test_mailpit_send_sets_send_id_header_and_placeholder_label(smtp_spy): ...
```
- [ ] **Step 2: Run** `uv run pytest tests/dispatch/test_webhooks.py tests/dispatch/test_mailpit.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** `apply_callback`, the Mailpit provider and the route.
  - **`apply_callback`:**
    1. verify the signature: HMAC-SHA256 of the body with `WEBHOOK_SECRET_<PROVIDER>` in `X-ML-Signature`, or the real provider's scheme later;
    2. `INSERT provider_callbacks … ON CONFLICT (provider, provider_event_id) DO NOTHING RETURNING`;
    3. only if inserted, apply the transition using the forward order `QUEUED < CLAIMED < ATTEMPTING < ACCEPTED < DELIVERED|BOUNCED`;
    4. emit `customer_events` with `source=PROVIDER`.
  - **Mailpit:** `smtplib.SMTP(host, port).send_message`, with the `X-ML-Send-Id` and `X-ML-Mode` headers.
  - **Settings:** add `WEBHOOK_SECRET_FAULT` and `WEBHOOK_SECRET_MAILPIT` to `.env.example` and architecture §10.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "dispatch: verified idempotent webhooks; Mailpit placeholder provider"`.

### Task 8.3: Peer registry, tokens, registration

**Files:**
- Create: `backend/app/live/{__init__,registry,tokens,registration}.py`, `backend/app/api/public.py`
- Test: `backend/tests/live/test_registry_tokens.py`, `backend/tests/live/test_registration.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_email_encrypted_and_fingerprint_unique(dbs):
    pid = store_peer(dbs.app, "peer.one@example.org")
    row = peer_row(dbs, pid); assert b"peer.one" not in row.email_encrypted and row.peer_id == "PEER-01"
    assert store_peer(dbs.app, "Peer.One@Example.org ") == pid                 # normalised: strip, lower

def test_reader_cannot_select_peers(dbs): ...
def test_verify_token_single_use_and_24h_expiry(dbs): ...
def test_click_token_repeat_is_idempotent(dbs): ...
def test_registration_requires_consent(dbs): ...                               # consent=False → 422, nothing stored
def test_confirm_sets_opted_in_allowlisted_and_places_persona(dbs, frozen):
    pid = register(dbs.app, email="peer.two@example.org", consent=True, persona=persona_in(categories=["Electronics"], spend="1000-2500", frequency="monthly"))
    confirm(dbs.app, last_token(dbs, "VERIFY"))
    p = persona_row(dbs, pid); assert p.allowlisted and p.cluster_id and consent_status(dbs, pid, "EMAIL") == "OPTED_IN"
def test_sparse_persona_goes_to_no_history(dbs, frozen): ...
```
- [ ] **Step 2: Run** `uv run pytest tests/live -v`. Expected: FAIL.
- [ ] **Step 3: Implement** the registry, tokens and registration.
  - **Encryption:** Fernet (`PEER_EMAIL_KEY`). The fingerprint is `hmac.new(PEER_FINGERPRINT_KEY, normalised_email, sha256)`.
  - **Aliases:** sequential `PEER-NN`; persona `LT-NNNN`.
  - **`persona_features`** maps the answers onto FS-v1 feature names with documented constants: frequency → `orders_365`; spend → `avg_order_value`; categories → spend shares; app use → `sessions_90`. Everything else gets the population median.
  - **Verification:**
    - the VERIFY email is a `TRANSACTIONAL` logical send in LIVE_TEST through the same worker;
    - it is exempt from FREQUENCY and HOLDOUT;
    - the gate's TRANSACTIONAL branch requires the registration consent and the address rules, but not `verified_at`;
    - the consent event's origin is `REGISTRATION`.
  - **Allowlisting:** if `LIVE_RECIPIENT_ALLOWLIST` is set, only fingerprints listed there may be allowlisted.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "live: encrypted peer registry, signed tokens, consented registration"`.

### Task 8.4: Live gate, wrapper, tracking, live routing

**Files:**
- Create: `backend/app/live/render.py`, `backend/app/scenarios/cases/{sc16,sc17}.py`
- Modify: `backend/app/dispatch/gate.py` (full rules), `backend/app/dispatch/worker.py` (LIVE_TEST rendering through `render_live`), `backend/app/scenarios/cases/{sc06,sc15,sc24}.py` (complete their halves)
- Test: `backend/tests/live/test_gate_render_tracking.py`

- [ ] **Step 1: Write the failing tests.**
```python
@pytest.mark.parametrize("subject,address", [("CU000001", None), ("LT-0001", "someone@x.test"), ("LT-0002", "TEST_PUSH_abc")])
def test_sc16_blocked_before_provider(dbs, subject, address):
    spy = SpyProvider(); send = live_send(dbs, subject, address)
    process(send, spy); assert spy.calls == [] and last_send(dbs).state == "SUPPRESSED" and last_send(dbs).state_reason == "ENDPOINT"
    assert last_audit(dbs).outcome == "BLOCKED"

def test_sc17_two_personas_one_email_one_send_shared_cap(dbs): ...
def test_wrapper_banner_and_links(dbs):
    r = render_live(msg(), persona(), "SND-x")
    assert "Classroom demonstration — fictional, non-redeemable offer" in r.html and "/i/" in r.html and "/u/" in r.html
    assert msg().body in r.html                                                   # body unchanged
def test_click_then_checkout_events_are_live_test(dbs, client): ...               # CLICKED then MOCK_PURCHASE, mode LIVE_TEST, real recorded_at
def test_unsubscribe_link_stops_later_sends(dbs, client): ...                     # consent event origin UNSUBSCRIBE_LINK; next live send SUPPRESSED CONSENT
def test_live_events_excluded_from_analysis(dbs): ...                             # customer_outcomes ignores LIVE_TEST
```
- [ ] **Step 2: Run** `uv run pytest tests/live/test_gate_render_tracking.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** the gate, the renderer and the cases.
  - **`live_gate` raises `BlockedSend` unless:**
    - the mode is LIVE_TEST;
    - the subject is a persona (`LT-`) with `allowlisted` set, `verified_at` not null and consent OPTED_IN;
    - the decrypted address does not end in `.test` and does not start with `TEST_PUSH_`;
    - the provider is not `SimulatorProvider`.

    Any customer ID (`CU…`) in LIVE_TEST is blocked. In SIMULATED, a non-simulator provider is blocked.
  - **Worker:** catches `BlockedSend` → SUPPRESSED with reason ENDPOINT, an audit event and a released reservation.
  - **`recipient_key`** for LIVE_TEST = the email fingerprint (SC17).
  - **Pages:** the mock product page shows the featured SKU from the message with a "fictional" banner. Checkout records MOCK_PURCHASE and never asks for payment details.
- [ ] **Step 4: Run** `uv run pytest tests/live -v && uv run marketlane scenarios run --only SC06,SC15,SC16,SC17,SC24`. Expected: PASS. SC24's assistant half stays noted until P09.
- [ ] **Step 5: Commit:** `git commit -m "live: hard gate, classroom wrapper, tracking links; SC16 SC17"`.

### Task 8.5: Rollout and public UI

**Files:**
- Create: `frontend/src/pages/experiment/RolloutPanel.tsx`, `frontend/src/pages/public/{Register,Confirm,Product,Checkout,Unsubscribe}.tsx`
- Modify: `frontend/src/app/router.tsx` (public routes outside the AuthProvider gate)
- Test: `frontend/src/pages/__tests__/Rollout.test.tsx`, `frontend/src/pages/public/__tests__/Register.test.tsx`

- [ ] **Step 1: Write the failing tests:**
  - **RolloutPanel:**
    - "Request rollout" is shown to ANALYST, only for SCALE cells or with a DEMO_FIXTURE checkbox that has a warning;
    - "Approve rollout" is shown to APPROVER, but not to the requester;
    - progress shows queued / accepted / suppressed by reason;
    - DEMO_FIXTURE is shown as an amber badge on every rollout row.
  - **Register:** the consent checkbox is required; no persona field asks for real personal data beyond the email; the success screen says to check your inbox.
- [ ] **Step 2: Run** `npm test -- --run src/pages/__tests__/Rollout.test.tsx src/pages/public`. Expected: FAIL.
- [ ] **Step 3: Implement** the pages. Run `npm run gen:api`.
- [ ] **Step 4: Run** `npm run typecheck && npm test -- --run`. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "ui: rollout panel and public classmate pages"`.

### Task 8.6: Real email provider decision (by 25 Dec 18:00)

- [ ] Pick one provider from the day-1 shortlist, or decide to stay on the placeholder. Record the decision and the reason in `evidence/tool_checks.md`.
- [ ] **If adopted:** add `providers/<name>.py` implementing `EmailProvider`, with its webhook signature scheme, keys in `.env.example`, and redacted receipts saved to `evidence/live_integration_receipts/`. Test it with a Mailpit-style spy plus one real send to your own address. Don't commit that address; the receipt is redacted.
- [ ] **If not adopted:** mark FR-041 deferred in product.md, and have the live harness rows state `NOT_IMPLEMENTED: real provider; Mailpit placeholder proves routing only`.
- [ ] Commit.

## Definition of Done

- [ ] **Approved rollout run.** On a SCALE cell (or a DEMO_FIXTURE if none), the approver's rollout sends only to POOL. It is capped and audited, and the progress is visible.
- [ ] **Classmate flow.** A classmate registers, confirms in Mailpit, is placed in a cluster and receives the wrapped email. Clicking and mock checkout log LIVE_TEST events; unsubscribing stops the next send.
- [ ] **Scenarios.** SC16 and SC17 are PASS; SC06, SC15 and SC24 (approve) are completed.
- [ ] **No address leaks.** No email address appears in logs, audit details, evidence or the analytics schema (grep test in P11).

## Evidence produced

`evidence/live_integration_receipts/` (redacted, labelled PLACEHOLDER if Mailpit), rollout audit rows, the real-provider decision, and three PASS rows.

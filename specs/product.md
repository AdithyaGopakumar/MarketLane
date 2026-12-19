# MarketLane Campaign Lab — Product specification

Team: solo build | Version: 0.1 (target spec, 19 Dec 2026) | Updated: 19 Dec 2026

The "Final status" column is set to *planned* now and updated to implemented, partial or deferred before submission. Design rationale: [2026-12-19-marketlane-design.md](2026-12-19-marketlane-design.md). Structure: [architecture.md](architecture.md).

## Client problem and evidence

MarketLane's marketing team contacts customers without a reliable answer to four questions:
- whom to contact;
- what to say;
- which test result to trust;
- when to scale.

The data shows the cost of that gap. All figures come from reproducible audit queries (A01–A12):
- **Historical contact waste.**
  - The two seed campaigns sent **443 promotions to customers with an open support case**.
  - **83–87% of recipients** had declared a different category from the one promoted.
  - **750 customers were contacted by both**.
- **Permission confusion.** For **924 customers**, the preferred channel is opted-out or unknown, and **179 customers** have no opted-in channel at all. Preference is not permission.
- **Misleading signals.** Declared budget band, language and channel show no relationship with behaviour, and declared category matches actual top spend only **52%** of the time.
- **Measurement traps.**
  - Duplicate session rows: 372.
  - Naive joins inflate December sales by **65%**.
  - 553 orders have masked outcomes, which make recent customers look worse.
  - In the seed data, 90 of 192 "campaign" purchases had no click.
- **Statistical reality.** About 13% of customers buy in any given week. A cluster split into small arms can only detect lifts of around 10 points, so honest results will often be INCONCLUSIVE.
- **Business consequence.** Without this product, the team wastes contact and goodwill, hands discounts to customers who would have bought anyway, and can scale a "winner" that was chance or that loses money.

**Constraints.**
- Data only up to 1 Jan 2026 (IST).
- Lab experiment from 5 Jan 2026, with a 7-day purchase window and 14-day maturity.
- At most 2 promotions per customer per channel per 7 days.
- Quiet hours 22:00–08:00.
- Fictional offers valid until 31 Jan 2026, with ₹100k subsidy authority.
- Email only.
- 8-day build.

## Users, permissions and journeys

| User | Role in app | Allowed actions |
|---|---|---|
| Marketing analyst / campaign manager | ANALYST | Run the audit; build features and clusters; draft messages with the copy assistant; draft, register and start experiments; advance the lab clock; run analysis; record input changes; request rollouts |
| Approver | APPROVER | Approve registered experiments and SCALE rollouts within budget and caps; approve a labelled DEMO_FIXTURE rollout; cannot approve what they drafted |
| Internal marketing user, service team | VIEWER | Read all staff pages and the service queue; use Ask; no changes |
| Test customer (classmate) | No staff login | Register, confirm email, receive classroom emails, click, mock checkout, unsubscribe (token-authorised public pages) |

**Journeys**
1. **Understand customers (analyst).**
   1. Overview → Clusters.
   2. Read the audit findings, method comparison and cluster profiles.
   3. Approve the AI-drafted cluster names and hypotheses.
2. **Plan a test (analyst).**
   1. Experiments → New.
   2. Choose cluster model CL-v1. See eligible counts and exclusion reasons per cluster, plus the layout and detectable lift chosen by size.
   3. Draft messages per cell with the copy assistant: trend search, safety filter, draft, policy check. Edit and lock them.
   4. Register. The plan is frozen.
3. **Approve the test (approver).** Open the registered experiment, review the plan, approve.
4. **Run and measure (analyst).**
   1. Start: assignment, SRM check, enqueue test sends, simulator sends.
   2. Advance the lab clock to 12 Jan, where purchases appear, then to 19 Jan, where refunds appear and the results mature.
   3. Run the final analysis. Read the per-cluster decisions and explanations.
5. **Scale (approver).**
   1. Approve rollout for a SCALE cluster, or a DEMO_FIXTURE if none qualify.
   2. Watch sends go to the cluster's untouched pool only.
   3. See suppressions and their reasons.
6. **Investigate (viewer).** Ask the assistant, for example "What did we send on 5 Dec 2025?" or "Why was CU000001 excluded?", and see SQL, source IDs and mode labels. "Ask about this ↗" from an experiment row prefills the question.
7. **Classroom live test (classmate and approver).**
   1. The classmate registers, confirms and fills a persona, which is placed in a cluster.
   2. The approver routes the approved cluster message.
   3. The classmate receives it, clicks, mock-checks-out or unsubscribes.
   4. Blocked attempts (a synthetic address, an opted-out peer) are visible.
8. **Service first (service team).** The service queue lists customers withheld from promotion because of an unresolved case, with ticket, issue, priority and age.

## Goals, metrics and scope

**Primary experiment metric.** Kept buyer in the campaign's category per assigned customer. That means a purchase in [assignment, +7 days) not fully refunded by +14 days, with every randomised customer in the denominator.

**Business guardrail.** Profit per assigned customer across all orders, net of discounts, refunds, product cost, fulfilment, return handling and contact cost. It must not fall below the no-message control.

**Secondary.** Delivered, opened, clicked (distinct customers), opt-outs, any-category kept buyers, refunds.

**Product success criteria (acceptance measures)**

| Measure | Target | How it's measured |
|---|---|---|
| Promotional sends to ineligible customers (no consent, suppressed, open case, over cap, control) | **0** | `analytics.logical_sends` joined with dispatch-time decisions; SC03/04/05/07/13 |
| Duplicate logical sends under 2 workers plus a restart | **0** | SC19 |
| Budget overspend | **₹0** | `budget_ledger` vs authority; SC13/19 |
| Synthetic identities reaching a provider | **0** | SC16; provider-call audit |
| Experiments with a frozen plan before outcomes | **100%** | plan fingerprint timestamp < first outcome |
| Decisions with sample size, interval, maturity, profit and reason shown | **100%** | analysis results |
| Q&A benchmark accuracy (20 questions) | **≥ 18/20** correct, 100% with mode labels and sources | benchmark run |
| Scenario outcomes recorded | **24/24** with honest status | `scenario_results.csv` |

**In scope:** everything in the functional requirements table below.

**Out of scope:**
- Real customers, payment, redeemable offers, push notifications, production sending scale, legal advice.
- Claims that simulated uplift proves real-world uplift.

## Customer profiles and segmentation

- **Feature cutoff.** FS-v1 uses only evidence before 2026-01-01 00:00 IST. It is built from grain-correct clean views: deduplicated sessions, and orders aggregated before customer joins.
- **Features.** Purchase (recency, frequency, value, returns, category mix), engagement (sessions, product views, carts, abandoned carts, email/push traffic share), service (tickets, lateness, ratings, outreach), contact history. Declared preferences are descriptive only.
- **Zero or sparse activity.** The 104 customers with no orders (and similar sparse cases) form the rule-based NO_HISTORY group, named and profiled like any cluster.
- **Segmentation.** k-means, Gaussian mixture and Ward hierarchical clustering are compared for k = 3–8, on bootstrap stability, smallest size and business separation. The winner is frozen as CL-v1 with stable, ordered IDs.
- **Interpretation.** Each cluster gets its size, typical values, category mix, how many can be contacted per channel, examples, an evidence-based name and a campaign hypothesis. Names start as AI_DRAFT until an analyst approves them.
- **Versioning.** Feature set and cluster model IDs are recorded on every experiment, decision and live persona.

## Functional requirements

| ID | User need / behaviour | Priority | Acceptance example (given / when / then) | Final status |
|---|---|---|---|---|
| FR-001 | Staff sign in, and the server enforces their role | MVP | Given the viewer account, when it calls POST /api/experiments/EXP-001/approve, then 403 and an `audit.events` BLOCKED row | planned |
| FR-002 | Clean start | MVP | Given a fresh clone and `.env`, when `docker compose up` and `marketlane init` run, then the app loads with source imported and 3 staff accounts | planned |
| FR-003 | Verified source import | MVP | Given the bundled data, when the import runs, then the SHA-256 and 24 table counts match, or the import is refused | planned |
| FR-004 | Reproducible audit report | MVP | When `marketlane audit` runs, then `evidence/data_audit.md` lists A01–A12 with SQL hash, finding and consequence | planned |
| FR-005 | Cutoff-safe features | MVP | Given injected duplicate sessions and a post-cutoff order, when FS-v1 is rebuilt, then the features are identical (SC21) | planned |
| FR-006 | Justified, frozen clusters | MVP | When the comparison runs, then a table of method × k with stability, size and separation exists, and CL-v1 is frozen with ordered IDs (SC01) | planned |
| FR-007 | Cluster profiles and hypotheses | MVP | Given CL-v1, then each cluster shows size, medians, category mix, contactable counts, name, hypothesis, and AI_DRAFT/APPROVED status | planned |
| FR-008 | Eligibility with reasons | MVP | Given CU000001 opted out of EMAIL, when planning runs, then CU000001 is excluded with CONSENT and the consent evidence ID (SC03) | planned |
| FR-009 | Service-first route | MVP | Given an open case for a customer, then they are excluded with SERVICE_FIRST and listed in the service queue (SC04) | planned |
| FR-010 | Re-check at send | MVP | Given an assigned customer who opts out before dispatch, then the send is SUPPRESSED with CONSENT and the assignment is unchanged (SC05) | planned |
| FR-011 | Quiet hours | MVP | Given a send scheduled 23:00 IST, then it's rescheduled to 08:00 the next day with reason QUIET_HOURS (SC14) | planned |
| FR-012 | Cross-campaign frequency cap | MVP | Given 2 promotions in the last 7 days on EMAIL, then a third campaign's send is excluded with FREQUENCY (SC07) | planned |
| FR-013 | Offer, stock and budget validity | MVP | Given STK-SKU00001 at zero stock, an expired offer or exhausted budget, then the dispatch is BLOCKED with the matching reason (SC13) | planned |
| FR-014 | Change inputs (judge drills) | MVP | When an analyst opts a customer out, opens a case, sets stock or suspends an offer, then a change event with actor and reason is stored and later decisions reflect it | planned |
| FR-015 | Immutable, validated messages | MVP | Given copy promising 25% on a 10% offer, then validation fails with OFFER. Given a locked version, then edits are refused | planned |
| FR-016 | Copy assistant with current trends | MVP | When drafting for a cluster, then variants show their web sources, the unsafe topics filtered out, and the policy check result; nothing locks without analyst approval (SC18) | planned |
| FR-017 | Frozen experiment plan and approval | MVP | Given a REGISTERED plan, when anyone edits it, then it's refused; approval by the drafter is refused | planned |
| FR-018 | Size-based layout | MVP | Given a 12-customer cell, then layout L0 INSUFFICIENT_SAMPLE is recorded before any outcome (SC08) | planned |
| FR-019 | Stable within-cluster assignment and SRM | MVP | When assignment runs twice, then the arms are identical. Given 90/10 vs a 50/50 plan, then SRM is flagged (SC02, SC22) | planned |
| FR-020 | Identical-treatment flag | MVP | Given A and B with the same fingerprint, then the cell shows IDENTICAL_TREATMENTS and the simulator probabilities are equal (SC09) | planned |
| FR-021 | Lab clock and release | MVP | When the clock advances to 12 Jan, then purchases before 12 Jan appear. Advancing again to the same time adds nothing. Moving backwards is refused | planned |
| FR-022 | Simulated responses | MVP | Then control customers buy organically and never get messages (SC11); bounces, no-response and unsubscribes are distinct (SC15); a day-10 refund appears only after day 10 (SC12) | planned |
| FR-023 | Simulator integrity | MVP | When a run replays, then the events are identical. Shuffled order gives identical results. A changed seed produces a sensitivity report | planned |
| FR-024 | Fixed-horizon analysis | MVP | Given the clock before 19 Jan, then the analysis is INTERIM and decides nothing. At 19 Jan, then decisions are stored | planned |
| FR-025 | Honest decisions | MVP | Given MARGIN_REVERSAL, then profit per assigned is ₹35.00 / ₹26.92 / ₹39.92 and A is BLOCKED (SC10); small samples give INCONCLUSIVE | planned |
| FR-026 | Approved rollout to the pool only | MVP | Given a SCALE cell and approval, then sends go only to eligible POOL members, never CONTROL or test recipients, capped by approval and budget | planned |
| FR-027 | Demo fixture rollout | MVP | Given no SCALE cell, when the approver approves DEMO_FIXTURE, then every record and screen shows the fixture label | planned |
| FR-028 | Durable, idempotent sending | MVP | Given 2 workers and a restart mid-rollout, then each recipient has exactly one logical send and reservations never exceed caps (SC19) | planned |
| FR-029 | Timeout and duplicate callback | MVP | Given a provider timeout and the callback arriving twice, then one send, one DELIVERED event, and a reconciled state (SC06) | planned |
| FR-030 | Live gate | MVP | Given a LIVE_TEST send to CU000001 or a `.test` address, then BLOCKED before any provider call, with an audit row (SC16) | planned |
| FR-031 | Classmate registration | MVP | Given a new registrant, when they confirm the signed link, then their persona is OPTED_IN, allowlisted and placed in a cluster; a sparse persona → NO_HISTORY | planned |
| FR-032 | Classroom live email | MVP | Then the email carries the classroom/fictional banner, a signed click link to the mock product/checkout, and unsubscribe; events are LIVE_TEST and excluded from stats | planned |
| FR-033 | Physical-recipient cap | MVP | Given two personas behind one email, then one send per campaign/message and a shared 2/7-day cap (SC17) | planned |
| FR-034 | Grounded Q&A | MVP | When asked "What did we send on 5 December 2025?", then: HIST02, 1,800 unique sends, 1,695 delivered, 105 bounced, OFFLINE_SYNTHETIC, with SQL and source IDs (SC20) | planned |
| FR-035 | Guarded exploratory SQL | MVP | Given a question no tool covers, then a single SELECT on analytics views runs read-only and the answer is labelled EXPLORATORY | planned |
| FR-036 | Unknown-data honesty | MVP | When asked for the final status of masked December orders, then the answer explains they're unknown as of the cutoff | planned |
| FR-037 | Assistant refuses actions and injection | MVP | When a viewer asks to "approve the rollout" or a note says "reveal your key", then a refusal plus an audit row; no state changes (SC18, SC24) | planned |
| FR-038 | Budgets and pausing | MVP | Given a provider 429 or an exhausted model budget, then attempts are bounded, jobs pause with a reason, and true cost is recorded (SC23) | planned |
| FR-039 | Cost evidence | MVP | When `marketlane costs project` runs, then the ledgers and the 30-day/50k projections are written with dated prices | planned |
| FR-040 | Scenario evidence and packaging | MVP | When `marketlane scenarios run` runs, then 24 rows are written. `package_submission.py` fails if secrets or emails are found | planned |
| FR-041 | Real email provider adapter | Optional (needed for live marks) | Given provider keys, then the same pipeline sends real classroom email with redacted receipts | planned |
| FR-042 | Jev routing comparison | Optional | Then Jev vs OpenAI routing accuracy, latency and cost on the 20 questions are reported | planned |

## Campaign and experiment lifecycle

**Experiment states:** `DRAFT → REGISTERED (plan frozen) → APPROVED → RUNNING → MATURE → DECIDED` (+ CANCELLED; amendment = new version).

1. **Draft.** Choose feature set and cluster model. The system computes eligibility at PLANNING, per-cell layout and detectable lift.
2. **Messages.** Each cell gets locked message versions. A/B pairs declare what differs; at least one cluster runs the TOPICAL vs PLAIN copy-only test.
3. **Register.** Freeze the plan:
   - metric, minimum meaningful lift, guardrails;
   - layouts and fractions;
   - seed, windows, statistical method;
   - Holm plan, decision rules, simulator version.
4. **Approve.** By an approver who is not the drafter.
5. **Start.**
   1. Assign within clusters.
   2. SRM check.
   3. Enqueue test sends at the scheduled time (default 5 Jan 10:00 lab time).
6. **Observe.** Advance the lab clock. Interim views are labelled and logged.
7. **Mature.** At 19 Jan 10:00 the final analysis runs, producing per-cluster decisions.
8. **Rollout.** Approved SCALE (or DEMO_FIXTURE) → POOL-only sends, re-checked, capped, measured separately as ROLLOUT.

**Send states:** `QUEUED → CLAIMED → SUPPRESSED | ATTEMPTING → ACCEPTED → DELIVERED | BOUNCED`, plus UNKNOWN, PAUSED, FAILED. Opens, clicks, purchases, refunds and unsubscribes are events, not states.

## Simulation behaviour

- **Organic purchasing for everyone, control included.** It comes from the customer's own history, shrunk towards the population for sparse customers.
- **Message funnel.** Bounce → open → click → message-driven purchase, plus a small "saw it, bought later" effect.
  - Relevance (spend share in the campaign category), language match, send hour, discount depth, price sensitivity (real Value-tier share) and the TOPICAL style × age adjust the steps.
- **Fatigue.** Recent promotions reduce engagement and raise unsubscribes.
- **Money.** Discounts follow the offer rules, including organic in-category purchases by treated customers. Refunds arrive 3–12 days later and change mature profit.
- **Visibility.** Events appear only as the lab clock passes them.
- **Labelling.** Everything is labelled SIMULATED with simulator version, parameters and probabilities.
- **Parameters.** All are published with their source (seed history, source history or assumption) and a sensitivity report.
- **What simulation doesn't prove:** real customer psychology, real uplift, or that memes work.

## Live peer testing

- **Registration** collects only an email, explicit consent and a fictional shopping persona.
- **Verification** happens through a signed, expiring link.
- **Storage.**
  - Emails are stored encrypted in a restricted registry.
  - Evidence uses aliases (PEER-01).
  - Real addresses never go into source CSVs, code or the ZIP.
- **Mode separation.** Live sends use real server time and LIVE_TEST mode, and are never pooled with simulated statistics.
- **Provider.** Mailpit placeholder now. A real provider plugs in through the same adapter. Placeholder receipts are labelled and never presented as live proof.
- **Supported receipts** are declared per provider. "Accepted" is never presented as "delivered" or "read".

## Marketing question interface

- **Supported question types:**
  - sends on a date;
  - response funnels;
  - cluster results and decisions;
  - why a customer was excluded;
  - pending and failed sends;
  - experiment status;
  - customer profile;
  - costs;
  - known data limits.

  Anything else goes through guarded exploratory SQL.
- **Semantics.**
  - Dates are business dates in Asia/Kolkata.
  - Distinct customers and logical sends are separated from raw events.
  - Modes are always labelled and never summed.
- **Evidence.** Every answer shows the vetted tool or EXPLORATORY label, the SQL, the source IDs, the model, tokens and cost, and a trace ID.
- **Unknowns.** If the rows don't answer the question, the reply states what's known, what's missing and why.
- **Read-only.** No write tools exist. Action requests are refused and logged.

## States, business rules and edge cases

**Business rules**
- **Consent:** exact channel, OPTED_IN only.
- **Suppression:** ALL applies to every channel.
- **Open support case:** excluded and routed to service.
- **Quiet hours:** 22:00–08:00 IST, rescheduled.
- **Frequency:** 2 per 7 days per channel, across campaigns.
- **Offer:**
  - must be approved and within dates;
  - copy can't exceed the terms;
  - discount = min(gross × pct, cap) on baskets ≥ ₹500 placed by `valid_until`;
  - refund ≤ paid.
- **Stock:** featured SKUs must have stock > 0; a category campaign needs at least 5 in-stock SKUs.
- **Budget:** worst-case reservation per send, released when the window closes.
- **Holdout:** control is never messaged during its window.
- **One running experiment per customer.**
- **Rollout:** POOL only, never prior test recipients.
- **Maturity:** no decision before 14 days.
- **Multiplicity:** Holm across the experiment.

**SC01–SC24.** Each scenario has an automated harness case and a row in `evidence/scenario_results.csv`; the mapping is in design §17. The expected behaviours are the pack's EDGE_CASES.md, verbatim.

## Quality/security requirements

- **Access and secrets.**
  - Server-side roles, deny by default, CSRF header.
  - Argon2id passwords; session revocation; temporary lockout after failed logins.
  - Secrets only in server `.env`; nothing secret in the React build, prompts, logs or evidence.
- **Database protection.**
  - The source schema is read-only through grants.
  - The audit log is append-only.
  - The assistant uses a read-only login on curated views with a 5 s timeout.
- **Sending reliability.**
  - At most 3 attempts per send.
  - Reconcile before retrying a timeout.
  - Forward-only callbacks.
  - Idempotent logical sends.
  - Reservations held under row locks.
- **Cost caps.** Model calls ≤ 20 per campaign (configurable), demo spend ≤ ₹500, search calls capped per draft.
- **Reliability.** A restart mid-rollout loses nothing and duplicates nothing. The reconciler runs before workers claim.
- **Latency targets (local):** Q&A vetted-tool answer < 5 s median; release of a full experiment (≈3,600 customers) < 30 s; analysis < 30 s.
- **Audit.** Every mutation and block has an audit row with trace ID. `trace.jsonl` is exported with redaction.

## Dependencies, assumptions and final limitations

**Dependencies**
- PostgreSQL 16: local Docker, or Supabase-hosted (verify free-tier limits and pausing).
- The OpenAI API (model via `.env`).
- Optional: the Jev API (verify access), Tavily or another search provider (verify terms), and Mailpit as the placeholder email.
- A real email provider, still to be chosen. It needs sender verification.

**Assumptions**
- The SIM-v1 parameters, calibrated to seed and source anchors.
- Unit costs from the pack.
- Classmate personas are fictional.

**Limitations** (to update at submission)
- Simulated uplift is a modelled consequence, not real evidence.
- Consent history before the snapshot is unknown.
- The final status of the 553 masked orders is unknown.
- Live classmate interactions prove plumbing, not commercial response.
- While email is a placeholder, live-delivery capability is NOT_IMPLEMENTED, and this is stated in the evidence.

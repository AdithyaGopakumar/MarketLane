# P10 — Frontend polish

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. Global Constraints and Review Focus in [README.md](README.md) apply to every task.

**Goal:** Make the dashboard demo-ready:
- Overview summary tiles;
- the Audit tab;
- a complete experiment step bar with charts;
- consistent mode, demo-fixture and interim labelling;
- role-hiding everywhere;
- one end-to-end smoke run.

Every screen already exists from its phase; this phase adds no first-time features.

**Architecture:** Two new read endpoints (`/api/overview` and `/api/audit/events`). Shared label components (`ModeBadge`, `FixtureBadge`, `InterimBanner`, `ReasonChips`) replace ad-hoc markup.

**Tech stack:** React, shadcn/ui, Recharts, TanStack Query, Vitest, Playwright (one smoke test).

**Spec:** design §15 (Section 9; layout B, approved mockups in `../.superpowers/brainstorm/`); product journeys 1–8.

**Depends on:** P09 | **Target:** Sat 26 Dec (morning) | **Branch:** `p10-ui-polish`

**Scenarios:** none new. The UI is how judges see SC03–SC24 live.

## Scope

**In:**
- the Overview tiles and recent experiments;
- the Audit log page;
- shared label components;
- a role-hiding sweep;
- empty, loading and error states;
- an accessibility pass (labels, focus, contrast);
- a Playwright smoke test.

**Out:** new features, theming beyond shadcn defaults, mobile layout (desktop demo only).

## Interfaces

**Consumes:** every API route so far.

**Produces:**
- `GET /api/overview` (VIEWER+) returns `{email_eligible, service_queue, running_experiments, pending_sends, failed_sends, model_spend_inr, send_spend_inr, recent_experiments: [...]}`. Every count carries its `mode`.
- `GET /api/audit/events?actor=&action=&outcome=&trace_id=&since=` (VIEWER+), paginated.
- **Shared components:**
  - `frontend/src/components/labels/{ModeBadge,FixtureBadge,InterimBanner,ReasonChips}.tsx`;
  - `frontend/src/components/states/{Empty,Loading,ErrorPanel}.tsx`.

## Tasks (TODO)

### Task 10.1: Overview tiles

**Files:**
- Create: `backend/app/api/overview.py`, `frontend/src/pages/overview/Tiles.tsx`
- Modify: `frontend/src/pages/Overview.tsx`
- Test: `backend/tests/api/test_overview.py`, `frontend/src/pages/overview/__tests__/Tiles.test.tsx`

- [ ] **Step 1: Write the failing tests.** The overview counts must equal their sources:
  - `email_eligible` = the latest PLANNING EMAIL decisions;
  - `service_queue` = 711 on a fresh database;
  - spend = Σ `model_calls.cost_inr` and Σ `send_attempts.cost_inr`, by mode.

  The tiles render each value with its mode badge, and a recent-experiments table links to the detail pages.
- [ ] **Step 2: Run** both test commands. Expected: FAIL.
- [ ] **Step 3: Implement** the route and the tiles.
- [ ] **Step 4: Run** both test commands. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "ui: overview tiles"`.

### Task 10.2: Audit tab

**Files:**
- Create: `backend/app/api/audit_events.py`, `frontend/src/pages/Audit.tsx`
- Test: `backend/tests/api/test_audit_events.py`, `frontend/src/pages/__tests__/Audit.test.tsx`

- [ ] **Step 1: Write the failing tests:**
  - the filters combine with AND;
  - details are already redacted, so an email never shows;
  - clicking a trace ID filters to that trace;
  - BLOCKED rows are highlighted.
- [ ] **Step 2: Run** both test commands. Expected: FAIL.
- [ ] **Step 3: Implement** the route and the page.
- [ ] **Step 4: Run** both test commands. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "ui: audit log tab with trace filter"`.

### Task 10.3: Shared labels, states, step bar completion

**Files:**
- Create: the shared components listed in Interfaces
- Modify: every page that renders mode, decision or fixture data; `StepBar.tsx` (Decision and Rollout steps with counts)
- Test: `frontend/src/components/__tests__/labels.test.tsx`, plus updates to existing page tests

- [ ] **Step 1: Write the failing tests:**
  - **ModeBadge:** a distinct colour and text per mode;
  - **FixtureBadge:** renders whenever `is_demo_fixture`;
  - **InterimBanner:** renders whenever `interim`;
  - every list page shows the Empty state on `[]` and an ErrorPanel with the trace ID on a 5xx.
- [ ] **Step 2: Run** `npm test -- --run`. Expected: FAIL.
- [ ] **Step 3: Implement** the components and swap them in across the pages.
- [ ] **Step 4: Run** `npm run typecheck && npm test -- --run`. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "ui: shared labels and states; complete step bar"`.

### Task 10.4: Role sweep, accessibility, smoke test

**Files:**
- Create: `frontend/e2e/smoke.spec.ts`, `frontend/playwright.config.ts`
- Test: the role matrix test `frontend/src/app/__tests__/roles.test.tsx`

- [ ] **Step 1: Write the failing tests:**
  - **Role matrix:** for each of VIEWER, ANALYST and APPROVER, render every page with mocked data and assert which action buttons are visible. The matrix follows design §6's role table.
  - **Playwright smoke (against `docker compose up`):**
    1. log in as analyst;
    2. Clusters shows ≥ 3 cards;
    3. EXP-001 shows the decision table;
    4. Ask "What did we send on 5 December 2025?" shows 1,800;
    5. log out;
    6. log in as viewer: no Advance control.
- [ ] **Step 2: Run** `npm test -- --run src/app/__tests__/roles.test.tsx`, then `npx playwright test`. Expected: FAIL.
- [ ] **Step 3: Implement** any missing `RoleGate` wrappers, form labels, focus outlines and button names. Check contrast with the shadcn defaults.
- [ ] **Step 4: Run** both commands. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "ui: role matrix, accessibility pass, e2e smoke"`.

## Definition of Done

- [ ] All 8 product journeys can be clicked through in the browser without the CLI. Clock advance, analysis and rollout all have buttons.
- [ ] No page shows a raw stack trace, NaN or unlabelled mode.
- [ ] The role-matrix test and the Playwright smoke test pass.
- [ ] Screenshots of each tab are saved to `evidence/screens/` for the report.

## Evidence produced

`evidence/screens/*.png`, and the Playwright smoke result.

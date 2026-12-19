# P00 — Foundation

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. Global Constraints and Review Focus in [README.md](README.md) apply to every task.

**Goal:** Lay the base every later phase builds on:
- a clean-start repo: `docker compose up` followed by `marketlane init`;
- Postgres schemas and logins enforced by grants;
- staff login with server-side roles;
- an append-only audit log with trace IDs;
- the lab clock;
- the LLM factory and usage ledger;
- the scenario-harness skeleton;
- the React shell with login, top bar and tabs.

**Architecture:** FastAPI app factory plus Typer CLI in one `backend/` package. Plain-SQL migrations run through Alembic as `ml_owner`. Tests clone a Postgres template database per test.

**Tech stack:** uv, FastAPI, SQLAlchemy Core, psycopg 3, Alembic, pydantic-settings, argon2-cffi, itsdangerous, Typer, langchain (`init_chat_model`), pytest; Vite, React, TypeScript, Tailwind, shadcn/ui, TanStack Query, React Router, openapi-typescript, Vitest.

**Spec:** design §6 (Section 0), §15 (global chrome), §16 (harness); architecture §2, §3.1, §8 (controls), §10.

**Depends on:** nothing | **Target:** Sun 20 Dec (morning) | **Branch:** `p00-foundation`

**Scenarios:** SC24, route half (a viewer calling a mutating route gets 403 plus an audit row). The harness lists all 24 scenarios as NOT_IMPLEMENTED.

## Scope

**In:**
- repo skeleton, `.gitignore` and README;
- docker-compose (db, mailpit, backend, worker placeholder, frontend);
- Settings;
- role bootstrap;
- migrations 0001–0002;
- the `dbs` test fixture;
- IDs and the lab clock;
- the audit log and middleware;
- auth: login/logout/me, lockout, role dependency, CSRF header, deny-by-default check;
- `llm.models`, `llm.usage`, `llm.budget`, `costs/pricing.yaml`;
- the CLI (`init`, `bootstrap-roles`, `seed-users`, `clock advance`, `scenarios run`);
- the harness skeleton;
- the frontend shell;
- the day-1 tool checks.

**Out:** source import (P01), any domain table, Jev (P04), real pages beyond the shell.

## Interfaces

**Produces** (later phases rely on these exact names):
- `app.config.Settings` and `get_settings() -> Settings` (cached).
- **Database access (`app.db`):**
  - `owner_engine()`, `app_engine()`, `reader_engine()`;
  - `tx(engine=None) -> ContextManager[Connection]`, which defaults to the app engine;
  - `bind(database_name: str) -> ContextManager[None]`, which repoints all three engines (used by tests and the harness).
- **IDs (`app.ids`):**
  - `new_id(prefix: str) -> str`, giving `f"{prefix}-{ulid}"`;
  - `stable_id(prefix: str, *parts: str) -> str`, giving `f"{prefix}-{sha256('|'.join(parts))[:16]}"`.
- **Lab clock (`app.clock`):**
  - `get_business_time(conn) -> datetime` (tz-aware, Asia/Kolkata);
  - `advance_clock(conn, to: datetime, actor: User) -> ClockAdvance(from_, to)`;
  - `on_advance(callback: Callable[[Connection, datetime, datetime], None])`, a listener registry that P06 uses for release.
- **Audit:**
  - `app.audit.log.record_event(conn, *, action: str, target_type: str, target_id: str | None, outcome: Literal["ALLOWED","BLOCKED","ERROR"], reason: str | None = None, details: dict | None = None, actor: User | None = None) -> int`;
  - `app.audit.middleware.current_trace_id() -> str`;
  - `app.audit.redact.redact(obj) -> obj`.
- **Auth:**
  - `app.auth.deps.current_user` (FastAPI dependency) `-> User(user_id, email, role)`;
  - `require_role(*roles: Role)`;
  - `public_route` marker;
  - `Role = Literal["VIEWER","ANALYST","APPROVER"]`.
- **Errors (`app.errors`):**
  - `Forbidden(code)`, `NotFound(code)`, `Conflict(code)`, `ClockError(code)`;
  - exception handlers map them to 403 / 404 / 409 / 409 with `{"detail": code}`, and write a BLOCKED or ERROR audit row.
- **LLM and costs:**
  - `app.llm.models.get_chat_model(purpose: str) -> BaseChatModel`;
  - `app.llm.usage.UsageCallback(purpose, user_id=None, campaign_ref=None)`;
  - `app.llm.budget.check(conn, purpose: str, user_id: str | None, campaign_ref: str | None) -> None`, which raises `BudgetExhausted(reason)`;
  - `app.costs.pricing.price(service: str, unit: str) -> PriceEntry(amount, currency, checked_on, url)`.
- **Scenarios:**
  - `app.scenarios.harness.ScenarioResult`, with fields exactly matching `templates/scenario_results.csv`: `scenario_id, title, expected_behaviour, actual_behaviour, status_PASS_FAIL_NOT_IMPLEMENTED, experiment_id, trace_reference, limitations`;
  - `run_all(only: list[str] | None = None) -> list[ScenarioResult]`;
  - a case module contract: `cases/scNN.py` defines `run(ctx: ScenarioContext) -> ScenarioResult`.
- **Frontend:**
  - `src/api/client.ts` exporting `api` (openapi-fetch) with `credentials: "include"` and the `X-Requested-With: marketlane` header on non-GET requests;
  - `useMe()`, `useClock()`;
  - `<RoleGate roles={[...]}>`.

## Tasks (TODO)

### Task 0.1: Repo skeleton, settings, compose, health

**Files:**
- Modify: `.gitignore`, `README.md` (both already exist from the specs commit; add the quick start)
- Create: `docker-compose.yml`, `.env.example`
- Create: `backend/pyproject.toml`, `backend/Dockerfile`, `backend/app/__init__.py`, `backend/app/config.py`, `backend/app/main.py`, `backend/app/api/health.py`
- Test: `backend/tests/test_config.py`, `backend/tests/api/test_health.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_settings_defaults(monkeypatch):
    s = Settings(_env_file=None, database_url_owner="postgresql+psycopg://x", database_url_app="postgresql+psycopg://x",
                 database_url_reader="postgresql+psycopg://x", session_secret="s"*32, token_secret="t"*32)
    assert s.feature_cutoff_exclusive.isoformat() == "2026-01-01T00:00:00+05:30"
    assert s.business_timezone == "Asia/Kolkata"
    assert (s.max_send_attempts, s.max_model_calls_per_campaign, s.max_demo_spend_inr) == (3, 20, 500)
    assert s.model_api_key is None or isinstance(s.model_api_key, SecretStr)

def test_health(client):
    assert client.get("/api/health").json() == {"status": "ok"}
```
- [ ] **Step 2: Run** `uv run pytest tests/test_config.py tests/api/test_health.py -v`. Expected: FAIL (module not found).
- [ ] **Step 3: Implement** `Settings(BaseSettings)` with every variable in architecture §10, plus `DATABASE_URL_ADMIN` (used only by `bootstrap-roles` and tests to create databases). Implement `create_app() -> FastAPI`.
  - Secrets are `SecretStr`.
  - Pin the pack's library versions in `pyproject.toml`.
  - `docker-compose.yml` defines the services in architecture §10: `db` with a healthcheck, `mailpit`, `backend`, and `worker` (command `marketlane worker`; a no-op until P05).
  - The `frontend` service runs the Vite dev server on 5173 and proxies `/api`, `/webhooks`, `/i` and `/u` to the backend.
  - `.gitignore`: `.env`, `.env.*`, `!.env.example`, `.venv/`, `__pycache__/`, `node_modules/`, `runtime/`, `*.log`, `.superpowers/`, `dist/`.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git add -A && git commit -m "foundation: repo skeleton, settings, compose, health"`.

### Task 0.2: Logins, schemas, migrations, test template

**Files:**
- Create: `backend/app/db.py`, `backend/migrations/env.py`, `backend/alembic.ini`
- Create: `backend/migrations/sql/0001_schemas_roles.sql`, `backend/migrations/versions/0001_schemas_roles.py`
- Create: `backend/app/cli.py` (`bootstrap-roles`, `migrate`), `backend/tests/conftest.py`
- Test: `backend/tests/test_grants.py`

- [ ] **Step 1: Write the failing tests** (each uses the `dbs` fixture: `dbs.owner`, `dbs.app` and `dbs.reader` are connections to a fresh clone).
```python
def test_reader_cannot_read_runtime(dbs):
    with pytest.raises(sqlalchemy.exc.ProgrammingError, match="permission denied"):
        dbs.reader.execute(text("SELECT 1 FROM runtime.lab_clock"))

def test_app_cannot_create_in_source(dbs):
    with pytest.raises(sqlalchemy.exc.ProgrammingError, match="permission denied"):
        dbs.app.execute(text("CREATE TABLE source.x (i int)"))

def test_reader_session_is_read_only_with_timeout(dbs):
    assert dbs.reader.execute(text("SHOW statement_timeout")).scalar() == "5s"
    assert dbs.reader.execute(text("SHOW default_transaction_read_only")).scalar() == "on"
```
- [ ] **Step 2: Run** `uv run pytest tests/test_grants.py -v`. Expected: FAIL (fixture `dbs` not found).
- [ ] **Step 3: Implement** the three parts below.
  1. **`marketlane bootstrap-roles`**, run as `DATABASE_URL_ADMIN`, idempotent through `DO $$ … IF NOT EXISTS … $$`:
     - creates `ml_owner` with LOGIN CREATEDB, and `ml_app` and `ml_reader` with LOGIN;
     - sets their passwords from the URLs;
     - runs `ALTER ROLE ml_reader SET statement_timeout='5s'` and `SET default_transaction_read_only=on`.
  2. **`0001_schemas_roles.sql`:**
     - creates schemas `source`, `clean`, `runtime`, `audit` and `analytics`, owned by `ml_owner`;
     - applies the grants in architecture §3.1, plus `ALTER DEFAULT PRIVILEGES` so future tables inherit them.
  3. **`conftest.py`:**
     - session-scoped `template_db`: creates `ml_tpl_<first 8 hex of sha256 over migrations/sql/*>` if absent, by running migrations into it. Editing any SQL file therefore builds a new template, and old `ml_tpl_*` databases are dropped. P01 extends this with the source import and adds the bundle hash to the name;
     - function-scoped `dbs`: `CREATE DATABASE t_<uuid8> TEMPLATE ml_tpl_…`, yields `DbSet(name, owner, app, reader)` inside `app.db.bind(name)`, and drops the database afterwards.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "foundation: schemas, logins, grants, template-db fixture"`.

### Task 0.3: IDs and lab clock

**Files:**
- Create: `backend/app/ids.py`, `backend/app/clock.py`, `backend/migrations/sql/0002_auth_audit_clock.sql` (this task adds `runtime.lab_clock`; Tasks 0.4 and 0.5 append to the same file), `backend/app/api/clock.py`
- Test: `backend/tests/test_ids.py`, `backend/tests/test_clock.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_stable_id_is_deterministic():
    assert stable_id("EVT", "SIM-1", "CU000001", "open") == stable_id("EVT", "SIM-1", "CU000001", "open")
    assert stable_id("EVT", "a").startswith("EVT-") and len(stable_id("EVT", "a")) == 4 + 16

def test_initial_clock(dbs):
    assert get_business_time(dbs.app).isoformat() == "2026-01-05T09:00:00+05:30"

def test_clock_rejects_backwards(dbs, analyst):
    advance_clock(dbs.app, ist("2026-01-12T10:00"), analyst)
    with pytest.raises(ClockError, match="backwards"):
        advance_clock(dbs.app, ist("2026-01-06T10:00"), analyst)
    with pytest.raises(sqlalchemy.exc.DBAPIError):  # trigger also refuses
        dbs.app.execute(text("UPDATE runtime.lab_clock SET business_time = '2026-01-01'"))

def test_advance_calls_listeners_and_audits(dbs, analyst):
    seen = []; on_advance(lambda c, f, t: seen.append((f, t)))
    advance_clock(dbs.app, ist("2026-01-12T10:00"), analyst)
    assert seen == [(ist("2026-01-05T09:00"), ist("2026-01-12T10:00"))]
    assert audit_rows(dbs, action="clock.advance")[0].outcome == "ALLOWED"
```
- [ ] **Step 2: Run** `uv run pytest tests/test_ids.py tests/test_clock.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** `new_id`, `stable_id`, `get_business_time`, `advance_clock`, `on_advance` and the `runtime.lab_clock` table.
  - `lab_clock` is a single row with `id = 1 CHECK`, seeded at `2026-01-05 09:00+05:30`.
  - A `BEFORE UPDATE` trigger raises if `NEW.business_time < OLD.business_time`.
  - Routes: `GET /api/clock` (VIEWER+) and `POST /api/clock/advance {to}` (ANALYST).
  - `ist()` is a test helper in `tests/helpers.py`.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "foundation: ids and monotonic lab clock"`.

### Task 0.4: Audit log, trace IDs, redaction

**Files:**
- Create: `backend/app/audit/{__init__,log,middleware,redact}.py`
- Modify: `0002_auth_audit_clock.sql` (`audit.events` plus the append-only trigger)
- Test: `backend/tests/audit/test_audit.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_audit_events_append_only(dbs):
    eid = record_event(dbs.app, action="x", target_type="t", target_id="1", outcome="ALLOWED")
    with pytest.raises(sqlalchemy.exc.DBAPIError):
        dbs.app.execute(text("UPDATE audit.events SET reason='y' WHERE event_id=:e"), {"e": eid})
    with pytest.raises(sqlalchemy.exc.DBAPIError):
        dbs.app.execute(text("DELETE FROM audit.events"))

def test_redact_masks_emails_and_secret_keys():
    out = redact({"to": "a.b@example.com", "api_key": "sk-123", "note": "mail me at x@y.org", "n": 3})
    assert out == {"to": "[EMAIL]", "api_key": "[REDACTED]", "note": "mail me at [EMAIL]", "n": 3}

def test_trace_id_header_and_event(client, dbs):
    r = client.get("/api/health")
    assert re.fullmatch(r"tr-[0-9a-f]{16}", r.headers["X-Trace-Id"])
```
- [ ] **Step 2: Run** `uv run pytest tests/audit -v`. Expected: FAIL.
- [ ] **Step 3: Implement:**
  - `record_event` stores `redact(details)` and `current_trace_id()`;
  - the middleware sets a contextvar from `X-Trace-Id` (if valid) or a new ID;
  - redaction masks any key matching `(?i)key|secret|password|token|authorization|cookie` and any email-shaped substring.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "foundation: append-only audit log with trace ids"`.

### Task 0.5: Staff login and role enforcement

**Files:**
- Create: `backend/app/auth/{passwords,sessions,deps}.py`, `backend/app/api/auth.py`
- Modify: `0002_auth_audit_clock.sql` (`app_users`, `sessions`), `app/main.py` (CSRF middleware, deny-by-default startup check), `cli.py` (`seed-users`)
- Test: `backend/tests/auth/test_auth.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_login_sets_strict_httponly_cookie(client, seeded_users):
    r = client.post("/api/auth/login", json={"email": "analyst@marketlane.local", "password": "pw-analyst"},
                    headers={"X-Requested-With": "marketlane"})
    c = r.headers["set-cookie"].lower()
    assert r.status_code == 200 and "httponly" in c and "samesite=strict" in c and "max-age=28800" in c

def test_five_failures_lock_for_15_minutes(client, seeded_users): ...
    # 5 bad passwords -> 6th attempt with the right password returns 423 {"detail": "LOCKED"}

def test_viewer_gets_403_and_blocked_audit(client_as, dbs):
    r = client_as("VIEWER").post("/api/clock/advance", json={"to": "2026-01-12T10:00:00+05:30"})
    assert r.status_code == 403
    assert audit_rows(dbs, action="clock.advance")[-1].outcome == "BLOCKED"

def test_mutation_without_csrf_header_rejected(client_as):
    r = client_as("ANALYST", csrf=False).post("/api/clock/advance", json={"to": "2026-01-12T10:00:00+05:30"})
    assert r.status_code == 403 and r.json()["detail"] == "CSRF_HEADER_MISSING"

def test_every_api_route_declares_role_or_public(app):
    assert undeclared_routes(app) == []
```
- [ ] **Step 2: Run** `uv run pytest tests/auth -v`. Expected: FAIL.
- [ ] **Step 3: Implement** the pieces below. The seeded emails are `viewer@`, `analyst@` and `approver@marketlane.local`, with passwords from `SEED_*_PASSWORD`.
  - Argon2id hash and verify.
  - A session row plus a signed cookie `ml_session` (itsdangerous, `SESSION_SECRET`) with an 8-hour expiry; Secure when `PUBLIC_BASE_URL` is https.
  - `current_user` loads the role from `app_users` per request; a revoked or expired session gives 401.
  - `require_role` returns 403, writing a BLOCKED audit row with action `route.<name>`.
  - `undeclared_routes(app)` lists `/api` routes without `require_role` or the `public_route` marker; `create_app` raises on startup if it is non-empty.
  - Routes: `POST /api/auth/login` (public), `POST /api/auth/logout`, `GET /api/auth/me`.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "auth: argon2 login, sessions, roles, csrf, lockout"`.

### Task 0.6: LLM factory, usage ledger, budget, pricing

**Files:**
- Create: `backend/app/llm/{models,usage,budget}.py`, `backend/app/costs/{pricing.yaml,pricing.py}`
- Modify: `0002_auth_audit_clock.sql` (`runtime.model_calls`, `runtime.tool_usage`)
- Test: `backend/tests/llm/test_usage_budget.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_usage_callback_records_tokens_and_cost(dbs):
    model = GenericFakeChatModel(messages=iter([AIMessage("hi", usage_metadata={"input_tokens": 1000, "output_tokens": 200, "total_tokens": 1200})]))
    model.invoke("q", config={"callbacks": [UsageCallback("assistant.compose")]})
    row = dbs.app.execute(text("SELECT * FROM runtime.model_calls")).one()
    assert (row.input_tokens, row.output_tokens, row.status) == (1000, 200, "OK") and row.cost_usd > 0

def test_budget_blocks_21st_call_for_campaign(dbs):
    insert_model_calls(dbs, campaign_ref="EXP-001:v1", n=20)
    with pytest.raises(BudgetExhausted, match="MAX_MODEL_CALLS_PER_CAMPAIGN"):
        check(dbs.app, "copywriter.draft", user_id="U1", campaign_ref="EXP-001:v1")

def test_every_price_is_dated():
    assert all(e.checked_on and e.url for e in load_pricing().values())
```
- [ ] **Step 2: Run** `uv run pytest tests/llm -v`. Expected: FAIL.
- [ ] **Step 3: Implement:**
  - `get_chat_model(purpose)` = `init_chat_model(MODEL_NAME, model_provider=MODEL_PROVIDER, api_key=MODEL_API_KEY)`, attaching `UsageCallback(purpose)`;
  - `UsageCallback.on_llm_end` reads `usage_metadata` and writes `model_calls` with `trace_id`;
  - `costs/pricing.yaml`: entries `{service, unit, amount, currency, checked_on, url}` for the OpenAI model in `.env`, Jev, Tavily, Mailpit (0) and Supabase free tier, with `checked_on: 2026-12-20` after checking each site;
  - budget caps: per campaign (`MAX_MODEL_CALLS_PER_CAMPAIGN`), plus per-user-per-day `assistant_calls_per_day: 200` and `assistant_tokens_per_day: 400000` (calls; configurable).
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "llm: env-configured model factory, usage ledger, budgets, dated pricing"`.

### Task 0.7: CLI init and scenario-harness skeleton

**Files:**
- Create: `backend/app/scenarios/{harness.py,context.py}`, `backend/app/scenarios/cases/__init__.py`, `backend/app/scenarios/catalog.py` (the 24 IDs, titles and expected behaviours, read from `backend/data/source/scenarios/SCnn.json`. Copy the pack's `scenarios/*.json` there in this task; P01's copy script later copies the rest of the bundle)
- Modify: `cli.py` (`init`, `scenarios run`)
- Test: `backend/tests/scenarios/test_harness.py`

- [ ] **Step 1: Write the failing test.**
```python
def test_harness_writes_24_rows_with_template_columns(tmp_path, template_db):
    rows = run_all(out=tmp_path / "scenario_results.csv")
    header = (tmp_path / "scenario_results.csv").read_text().splitlines()[0]
    assert header == "scenario_id,title,expected_behaviour,actual_behaviour,status_PASS_FAIL_NOT_IMPLEMENTED,experiment_id,trace_reference,limitations"
    assert [r.scenario_id for r in rows] == [f"SC{i:02d}" for i in range(1, 25)]
    assert {r.status_PASS_FAIL_NOT_IMPLEMENTED for r in rows} <= {"PASS", "FAIL", "NOT_IMPLEMENTED"}
```
- [ ] **Step 2: Run** `uv run pytest tests/scenarios -v`. Expected: FAIL.
- [ ] **Step 3: Implement** `run_all`, the CLI commands and a stub case.
  - **`run_all`:**
    - for each catalog entry, clones the template database;
    - imports `cases.scNN` if present, else returns NOT_IMPLEMENTED with actual behaviour `"No automated case yet"`;
    - catches exceptions as FAIL with the message;
    - writes the CSV to `evidence/scenario_results.csv` by default.
  - **`marketlane init`** runs `migrate` then `seed-users`; P01 adds `import`. Every step is idempotent.
  - **Stub case `cases/sc24.py`:** PASS when a viewer POST to `/api/clock/advance` returns 403 and writes a BLOCKED audit row. The limitation notes that assistant and approval halves come in P08/P09.
- [ ] **Step 4: Run** `uv run pytest tests/scenarios -v && uv run marketlane scenarios run`. Expected: PASS, and a CSV with 23 NOT_IMPLEMENTED rows plus SC24 PASS (partial).
- [ ] **Step 5: Commit:** `git commit -m "scenarios: harness skeleton with 24 catalogued cases"`.

### Task 0.8: Frontend shell

**Files:**
- Create: `frontend/` (Vite React TS), `frontend/src/app/{router.tsx,AuthProvider.tsx,TopBar.tsx,Tabs.tsx,RoleGate.tsx}`, `frontend/src/api/{client.ts,schema.d.ts}`, `frontend/src/pages/{Login,Overview,Clusters,Experiments,Sends,Customers,Ask,Audit}.tsx` (placeholders)
- Test: `frontend/src/app/__tests__/shell.test.tsx`, `frontend/src/api/__tests__/client.test.ts`

- [ ] **Step 1: Write the failing tests.**
```tsx
test("TopBar shows mode badge, lab clock and role", async () => {
  mockApi({ "/api/auth/me": { role: "ANALYST", email: "analyst@marketlane.local" },
            "/api/clock": { business_time: "2026-01-05T09:00:00+05:30" } });
  render(<App />);
  expect(await screen.findByText("SIMULATED")).toBeInTheDocument();
  expect(screen.getByText(/5 Jan 2026, 09:00 IST/)).toBeInTheDocument();
  expect(screen.getByText("ANALYST")).toBeInTheDocument();
});
test("Advance control hidden for VIEWER", ...);         // RoleGate
test("non-GET requests carry X-Requested-With", ...);   // client.test.ts
test("unauthenticated user is redirected to /login", ...);
```
- [ ] **Step 2: Run** `cd frontend && npm test -- --run`. Expected: FAIL.
- [ ] **Step 3: Implement:**
  - the Vite app with Tailwind and shadcn/ui;
  - `npm run gen:api` runs `openapi-typescript http://localhost:8000/openapi.json -o src/api/schema.d.ts`;
  - `client.ts` uses openapi-fetch with middleware adding the header;
  - `AuthProvider` uses `GET /api/auth/me`;
  - tabs in the order Overview · Clusters · Experiments · Sends · Customers · Ask · Audit (layout B);
  - the mode badge comes from `GET /api/health`, extended with `send_mode`;
  - times are shown in IST as `d MMM yyyy, HH:mm IST`.
- [ ] **Step 4: Run** `npm run typecheck && npm test -- --run`. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "frontend: shell with login, top bar, tabs, role gate"`.

### Task 0.9: Day-1 tool checks (no code)

- [ ] Check Jev access, the request/response shape and the model ID on docs.typesafe.ai.
- [ ] Check Tavily terms and the free quota.
- [ ] Check Supabase free-tier limits, pausing behaviour, and whether the pooler supports custom roles. If it doesn't, the hosted mode uses the direct connection.
- [ ] Shortlist two real email providers, noting sender-verification needs and test-mode limits.
- [ ] Write `evidence/tool_checks.md`: one row per service with the date, URL, finding and consequence. Update `costs/pricing.yaml`.
- [ ] Commit: `git commit -m "evidence: dated day-1 tool checks"`.

## Definition of Done

- [ ] On a fresh clone, `cp .env.example .env` (fill secrets) → `docker compose up -d` → `docker compose exec backend marketlane bootstrap-roles && marketlane init` completes, and rerunning `init` changes nothing.
- [ ] `uv run pytest -q` is green; `npm run typecheck && npm test -- --run` is green.
- [ ] All three staff accounts can log in at http://localhost:5173. The viewer sees no Advance control and gets 403 plus an audit row from the API.
- [ ] `evidence/scenario_results.csv` has 24 rows (SC24 partial PASS, the rest NOT_IMPLEMENTED).
- [ ] No secret is committed: `git grep -nE "sk-|SECRET=|PASSWORD=" -- . ':!*.example'` is empty.
- [ ] `evidence/tool_checks.md` is dated and committed.

## Evidence produced

`evidence/scenario_results.csv` (skeleton), `evidence/tool_checks.md`, audit rows for login and block.

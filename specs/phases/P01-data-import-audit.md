# P01 — Data import and audit

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. Global Constraints and Review Focus in [README.md](README.md) apply to every task.

**Goal:** Import the pack's data into `source` byte-faithfully. Expose grain-correct `clean` views that are cutoff-filtered. Produce a reproducible audit report (A01–A12) that shows the client's problem with numbers.

**Architecture:**
- A bundled copy of the pack lives in `backend/data/source/`. It is hash-verified and then streamed from SQLite into typed Postgres tables with `COPY`.
- The clean views are plain SQL.
- Audit queries are versioned `.sql` files run by a small runner, which writes Markdown and CSV evidence.

**Tech stack:** sqlite3 (stdlib), psycopg 3 `COPY`, SQLAlchemy Core, Typer.

**Spec:** design §7 (Section 1), §4 (audit facts); architecture §3.2.

**Depends on:** P00 | **Target:** Sun 20 Dec | **Branch:** `p01-import-audit`

**Scenarios:** SC21, clean half (injected duplicate sessions and a post-cutoff order leave clean views unchanged). P02 adds the feature half.

## Scope

**In:**
- the bundle copy, verification and import;
- migrations 0003 (source tables), 0004 (clean views) and 0005 (`source_imports`, `audit_query_runs`);
- the template database now includes the imported source;
- audit queries A01–A12 and `marketlane audit`;
- `evidence/data_audit.md`;
- the Overview data-audit panel.

**Out:** features (P02), eligibility (P03).

## Interfaces

**Consumes:** `app.db.tx`, `owner_engine`, `record_event`, `stable_id`, the `dbs` fixture and the CLI app (P00).

**Produces:**
- `app.ingest.verify.verify_bundle(path: Path) -> BundleReport(ok: bool, sha256: str, expected_sha256: str, table_counts: dict[str, int], mismatches: list[str])`.
- `app.ingest.load_source.load(conn, bundle: Path, actor: User | None) -> ImportRecord(import_id, sha256, row_counts, skipped: bool)`. It raises `BundleMismatch` when verification fails, and is a no-op returning `skipped=True` if the same SHA is already imported.
- **Clean views:** `clean.sessions`, `clean.session_conflicts`, `clean.orders`, `clean.order_lines`, `clean.support_cases`, `clean.consent_snapshot`, `clean.suppressions`, `clean.deliveries`, `clean.feedback`, `clean.service_outreach`, `clean.seed_sends` (from `campaign_deliveries` and `response_events`).
  - Columns are documented in the header comment of `0004_clean_views.sql`.
  - Shared columns: `customer_id` and a business-time column, always `timestamptz`.
- `app.audit_queries.runner.run_all(conn, out_dir: Path) -> list[AuditFinding(query_id, question, finding, consequence, sql_sha256, row_count, csv_path)]`.
- `GET /api/audit/findings` (VIEWER+), returning the latest `AuditFinding` list.

## Tasks (TODO)

### Task 1.1: Bundle copy and verification

**Files:**
- Create: `scripts/copy_pack_data.py`. It copies `data/marketlane_campaigns.db`, `data/dataset_manifest.json`, `MANIFEST.sha256`, `documents/*.md` and `scenarios/*.json` into `backend/data/source/`, and `data/preview/experiment_metric_checks.csv` into `backend/data/source/fixtures/`.
- Create: `backend/app/ingest/verify.py`
- Test: `backend/tests/ingest/test_verify.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_bundled_copy_verifies():
    r = verify_bundle(BUNDLE)
    assert r.ok and r.sha256 == r.expected_sha256
    assert len(r.table_counts) == 24 and sum(r.table_counts.values()) == 426_210
    assert r.table_counts["customers"] == 5_200 and r.table_counts["app_sessions"] == 149_218

def test_tampered_db_is_refused(tmp_path):
    bad = copy_bundle(tmp_path); tamper_one_row(bad / "marketlane_campaigns.db")
    r = verify_bundle(bad)
    assert not r.ok and any("sha256" in m for m in r.mismatches)
```
- [ ] **Step 2: Run** `uv run pytest tests/ingest/test_verify.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** `verify_bundle`. It compares the streamed SHA-256 with the `MANIFEST.sha256` line for `data/marketlane_campaigns.db`, and `SELECT count(*)` per table with `dataset_manifest.json["tables"]`.
  - Run `python scripts/copy_pack_data.py --pack ../MarketLane_Campaign_Student_Pack` once and commit the copied files. The `.db` is 52 MB, under GitHub's 100 MB limit.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git add backend/data/source scripts/copy_pack_data.py backend/app/ingest backend/tests/ingest && git commit -m "ingest: bundled source copy with hash and count verification"`.

### Task 1.2: Typed source tables and import

**Files:**
- Create: `scripts/gen_source_ddl.py` (run once; it reads the SQLite schema and writes the DDL with the type map below)
- Create: `backend/migrations/sql/0003_source_tables.sql`, `0005_imports_audit_runs.sql`, `backend/app/ingest/load_source.py`
- Modify: `cli.py` (`import`; `init` now calls it), `tests/conftest.py` (template = migrations + import; name includes the bundle SHA)
- Test: `backend/tests/ingest/test_load_source.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_import_counts_match_manifest(dbs):           # template already imported
    counts = {t: dbs.owner.execute(text(f"SELECT count(*) FROM source.{t}")).scalar() for t in MANIFEST_TABLES}
    assert counts == manifest_counts()

def test_naive_timestamps_read_as_ist(dbs):
    raw = sqlite_value("orders", "placed_at", first_order_id())     # naive text, e.g. "2025-12-05 10:15:00"
    pg = dbs.owner.execute(text("SELECT placed_at FROM source.orders WHERE order_id=:o"), {"o": first_order_id()}).scalar()
    assert pg.astimezone(IST).strftime("%Y-%m-%d %H:%M:%S") == raw[:19]

def test_reimport_same_sha_is_noop(dbs):
    assert load(dbs.owner, BUNDLE, actor=None).skipped is True

def test_app_cannot_modify_source(dbs):
    with pytest.raises(sqlalchemy.exc.ProgrammingError, match="permission denied"):
        dbs.app.execute(text("UPDATE source.customers SET customer_id = customer_id"))

def test_margin_view_present(dbs):
    assert dbs.app.execute(text("SELECT count(*) FROM source.v_marketing_order_margin")).scalar() > 0
```
- [ ] **Step 2: Run** `uv run pytest tests/ingest/test_load_source.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** the type map, `load`, and the new CLI and template behaviour. The type map:
  - columns ending in `_ts`, `_at`, `_date` or `_time`, or matching the data dictionary's timestamp type → `timestamptz`, parsed as `Asia/Kolkata`;
  - money columns per `data/data_dictionary.csv` (`*_inr`, `price`, `cost`) → `numeric(12,2)`;
  - integers → `bigint`, everything else `text`;
  - `''` → NULL;
  - primary keys and foreign keys as in the SQLite schema.

  `load` streams each table with `cursor.copy("COPY source.t (...) FROM STDIN")`, recreates `v_marketing_order_margin` in Postgres SQL, and writes `runtime.source_imports` plus an audit event `source.import`. Column names follow the SQLite schema (e.g. `orders.placed_at`, `order_items.line_total_inr`, `app_sessions.started_at`).
- [ ] **Step 4: Run** the same tests. Expected: PASS. Template build time is under 90 s.
- [ ] **Step 5: Commit:** `git commit -m "ingest: typed source schema and verified COPY import"`.

### Task 1.3: Clean views at the correct grain

**Files:**
- Create: `backend/migrations/sql/0004_clean_views.sql`
- Test: `backend/tests/clean/test_clean_views.py`

- [ ] **Step 1: Write the failing tests** (expected values are the pre-design audit facts).
```python
def test_sessions_deduplicated(dbs):
    raw = q(dbs, "SELECT count(*) FROM source.app_sessions"); clean = q(dbs, "SELECT count(*) FROM clean.sessions")
    assert raw - clean == 372 and q(dbs, "SELECT count(*) FROM clean.session_conflicts") == 0

def test_december_gmv_true_grain(dbs):
    v = q(dbs, "SELECT sum(order_value) FROM clean.orders WHERE placed_at >= '2025-12-01 00:00+05:30' AND placed_at < '2026-01-01 00:00+05:30'")
    assert round(float(v) / 1e6, 2) == 8.14

def test_unknown_asof_flagged(dbs):
    assert q(dbs, "SELECT count(*) FROM clean.orders WHERE NOT outcome_known") == 553

def test_open_cases_at_cutoff(dbs):
    assert q(dbs, "SELECT count(DISTINCT customer_id) FROM clean.support_cases WHERE open_at_cutoff") == 711

def test_cutoff_filter_drops_injected_future_rows(dbs):          # SC21, clean half
    before = snapshot_clean_counts(dbs)
    inject_duplicate_sessions(dbs.owner, n=5); inject_order(dbs.owner, placed_at="2026-01-02 11:00+05:30")
    assert snapshot_clean_counts(dbs) == before
```
- [ ] **Step 2: Run** `uv run pytest tests/clean -v`. Expected: FAIL.
- [ ] **Step 3: Implement** the views per design §7.
  - `clean.sessions` keeps `min(session_export_id)` per `session_id`. `session_conflicts` lists the `session_id`s whose duplicates differ in any other column.
  - `clean.orders` aggregates `order_items` per order *before* any customer join, giving `order_value`, `line_count` and `outcome_known = status <> 'UNKNOWN_ASOF'`.
  - Every view applies `< '2026-01-01 00:00+05:30'` on its business-time column.
  - Each view's header comment lists its grain and columns.
- [ ] **Step 4: Run** the same tests. Expected: PASS. If an audited number differs, stop and re-check the grain. Don't edit the expected value.
- [ ] **Step 5: Commit:** `git commit -m "clean: grain-correct cutoff-filtered views"`.

### Task 1.4: Audit queries A01–A12 and report

**Files:**
- Create: `backend/app/audit_queries/sql/A01_duplicate_sessions.sql` … `A12_declared_vs_behaviour.sql`. Each has a header block: `-- id:`, `-- question:`, `-- finding_template:`, `-- consequence:`.
- Create: `backend/app/audit_queries/runner.py`
- Modify: `cli.py` (`audit`)
- Test: `backend/tests/audit_queries/test_runner.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_runner_produces_12_findings(dbs, tmp_path):
    f = {x.query_id: x for x in run_all(dbs.app, tmp_path)}
    assert sorted(f) == [f"A{i:02d}" for i in range(1, 13)]
    assert all(len(x.sql_sha256) == 64 and x.csv_path.exists() for x in f.values())
    assert (tmp_path / "data_audit.md").read_text().count("## A") == 12

def test_key_findings(dbs, tmp_path):
    rows = {x.query_id: x.rows for x in run_all(dbs.app, tmp_path)}
    assert rows["A01"][0]["duplicate_rows"] == 372
    assert rows["A03"][0]["unknown_asof_orders"] == 553
    assert rows["A04"][0]["customers_open_case"] == 711
    assert (rows["A05"][0]["pref_not_permitted"], rows["A05"][0]["no_opted_in_channel"]) == (924, 179)
    assert rows["A09"][0]["email_eligible"] == 3_619
    assert rows["A07"][0]["sends_to_open_case"] == 443
```
- [ ] **Step 2: Run** `uv run pytest tests/audit_queries -v`. Expected: FAIL.
- [ ] **Step 3: Implement** the SQL files and `run_all`.
  - `run_all` executes each file read-only, writes `A0N.csv` with a first-line comment `# sql_sha256=…, run_at=…`, and renders `data_audit.md` with a finding, a consequence and a "what this data cannot establish" section (design §7).
  - It inserts `runtime.audit_query_runs`.
  - `marketlane audit` writes to `evidence/`.
  - The A09 eligibility funnel here is a pure-SQL pre-design count: OPTED_IN on EMAIL, no suppression, no open case. P03's rules module must reproduce 3,619 at PLANNING for EMAIL before frequency, budget and experiment rules apply.
- [ ] **Step 4: Run** `uv run pytest tests/audit_queries -v && uv run marketlane audit`. Expected: PASS; `evidence/data_audit.md` written.
- [ ] **Step 5: Commit:** `git add backend/app/audit_queries evidence/data_audit.md evidence/audit/*.csv && git commit -m "audit: A01-A12 reproducible queries and report"`.

### Task 1.5: Overview data-audit panel

**Files:**
- Create: `backend/app/api/audit.py` (`GET /api/audit/findings`), `frontend/src/pages/overview/AuditFindings.tsx`
- Modify: `frontend/src/pages/Overview.tsx`
- Test: `backend/tests/api/test_audit_findings.py`, `frontend/src/pages/overview/__tests__/AuditFindings.test.tsx`

- [ ] **Step 1: Write the failing tests.** The API returns 12 findings with `query_id`, `question`, `finding`, `consequence`, `sql_sha256` and `run_at`, and a viewer may read them. The panel renders 12 rows, each with its consequence and a link to the CSV name.
- [ ] **Step 2: Run** both test commands. Expected: FAIL.
- [ ] **Step 3: Implement** the route (reads the latest `audit_query_runs` per query, joined with the parsed SQL headers) and the panel (a shadcn `Table`). Run `npm run gen:api`.
- [ ] **Step 4: Run** both test commands. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "overview: data audit findings panel"`.

### Task 1.6: Hosted database smoke check (Supabase)

This is an early risk check, so a hosted problem shows up on day 1, not day 8.

- [ ] Create a Supabase project, using its free tier. Check that `postgres` can create roles. Run `marketlane bootstrap-roles` with `DATABASE_URL_ADMIN`, then `marketlane init`, against it. Use the direct connection if the pooler rejects custom roles.
- [ ] Run the API locally against the hosted database: log in, then check that the Overview audit panel loads.
- [ ] Record in `evidence/hosted_check.md`: the date, region, plan, limits seen (storage, pausing), import time, and any role or pooler workaround. Keep the URLs in `.env` only.
- [ ] If hosting fails, record the failure and keep local Docker as the demo database (design §20). Don't let it block P02.
- [ ] Commit `evidence/hosted_check.md`.

## Definition of Done

- [ ] `marketlane init` on an empty database imports 24 tables and 426,210 rows. A tampered bundle is refused with a clear message and a BLOCKED audit row.
- [ ] Clean-view tests reproduce 372, ₹8.14M, 553 and 711, and the SC21 clean-half test passes.
- [ ] `evidence/data_audit.md` and 12 CSVs are committed, each stamped with the SQL hash.
- [ ] The Overview tab shows the 12 findings to all roles.
- [ ] The source schema can't be written by `ml_app` (test).
- [ ] `evidence/hosted_check.md` records the Supabase result, success or an honest failure.

## Evidence produced

`evidence/data_audit.md`, `evidence/audit/A01.csv … A12.csv`, a `runtime.source_imports` row.

# P11 — Evidence, documents, report and packaging

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. Global Constraints and Review Focus in [README.md](README.md) apply to every task.

**Goal:** Regenerate every evidence file from the real system, finish product.md and architecture.md to the final build, render the 8–12 page report, rehearse the 8-minute demo, and build a clean submission ZIP. The ZIP must fail the build if any secret or email address slips in.

**Architecture:**
- **Evidence:** scripted end to end. `marketlane evidence all` runs, in order:
  1. reset the database;
  2. the full EXP-001 lifecycle;
  3. the scenarios;
  4. the benchmark;
  5. the exports;
  6. the cost projections.
- **Report:** Markdown with generated charts, rendered to PDF by headless Chromium.
- **Packaging:** a stdlib script with an allowlist-based secret and email scan.

**Tech stack:** Typer, matplotlib (report charts), markdown-it-py, Playwright Chromium (PDF), zipfile.

**Spec:** design §16 (Section 10); product (all FRs, final status); the pack's `SUBMISSION_CHECKLIST.md`, `templates/report_outline.md`, `templates/demo.md`, `TOOL_AND_COST_GUIDE.md`.

**Depends on:** all phases | **Target:** Sat 26 Dec (afternoon) – Sun 27 Dec | **Branch:** `p11-evidence`

**Scenarios:** all 24 rows final, each with an honest status.

## Scope

**In:**
- `marketlane evidence all`, `evidence export`, `costs project` and `demo reset`;
- all 24 harness cases final;
- the final product.md and architecture.md;
- the report and PDF;
- demo.md;
- `scripts/package_submission.py` and its tests;
- a fresh-clone verification.

**Out:** new features. If a scenario fails now, record it honestly and don't patch around it at the last minute.

## Interfaces

**Consumes:** every CLI command and table.

**Produces:**
- `app.evidence.export.export_all(conn, out: Path) -> list[Path]`, which writes:
  - `trace.jsonl`;
  - `model_usage.csv` (template columns);
  - `tool_cost_ledger.csv` (template columns);
  - `experiment_results.csv`, `cluster_profiles.csv` and `experiment_plan.md`;
  - `live_integration_receipts/`.
- `app.costs.projections.project(conn) -> Projection`, which writes `evidence/cost_projection.md`.
- `app.demo.reset(conn) -> None` restores the post-init, pre-EXP-001 state. It refuses unless `SEND_MODE != LIVE_TEST` or `--force`.
- `scripts/package_submission.py --team "$TEAM_NAME" --out dist/` produces `<TEAM_NAME>_MarketLane_Campaign_Submission.zip`.

## Tasks (TODO)

### Task 11.1: Exports and cost projections

**Files:**
- Create: `backend/app/evidence/{__init__,export}.py`, `backend/app/costs/projections.py`
- Modify: `cli.py` (`evidence export`, `costs project`, `evidence all`)
- Test: `backend/tests/evidence/test_export.py`, `backend/tests/costs/test_projections.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_model_usage_csv_template_header(dbs, tmp_path):
    export_all(dbs.app, tmp_path)
    assert header(tmp_path / "model_usage.csv") == "run_id,purpose,timestamp,mode,provider,model,input_tokens,output_tokens,cached_tokens,calls,latency_ms,status,currency,gross_cost,cash_cost,trace_id"

def test_tool_cost_ledger_template_header_and_dated_rows(dbs, tmp_path): ...   # every row has checked_on and pricing_url
def test_trace_jsonl_is_redacted(dbs, tmp_path):
    record_event(dbs.app, action="x", target_type="t", target_id="1", outcome="ALLOWED", details={"to": "a@b.com"})
    export_all(dbs.app, tmp_path); assert "a@b.com" not in (tmp_path / "trace.jsonl").read_text()

def test_projection_inputs(dbs):
    p = project(dbs.app)
    assert p.benchmark == {"campaigns": 10, "simulated_customers": 5000, "questions": 500, "classmate_messages": 100}
    assert p.production_emails == 50_000 and p.fx_checked_on and p.fx_rate > 0
```
- [ ] **Step 2: Run** `uv run pytest tests/evidence tests/costs -v`. Expected: FAIL.
- [ ] **Step 3: Implement** the exports and projections.
  - **Projections:** costs come from *measured* averages:
    - tokens per question and per draft, from `model_calls`;
    - attempts per send, from `send_attempts`;
    - searches per draft, from `tool_usage`;

    multiplied by dated unit prices from `pricing.yaml`. Show gross cost and cash cost, with free tiers and allowances as separate columns, plus the Jev vs OpenAI routing cost difference.
  - **`evidence all`:**
    1. `demo reset`;
    2. clusters (frozen CL-v1 reused);
    3. EXP-001 draft, register, approve, start;
    4. clock to 10:00, worker drain, clock to 12 Jan, then 19 Jan;
    5. analyse;
    6. rollout (SCALE or DEMO_FIXTURE), worker drain;
    7. scenarios, benchmark, exports, projection, sensitivity.
- [ ] **Step 4: Run** `uv run pytest tests/evidence tests/costs -v && uv run marketlane evidence all`. Expected: PASS, and every evidence file regenerated.
- [ ] **Step 5: Commit:** `git add evidence backend/app/evidence backend/app/costs && git commit -m "evidence: scripted exports and dated cost projections"`.

### Task 11.2: Final scenario sweep

- [ ] Run `uv run marketlane scenarios run`. For every row that isn't PASS, one of two things happens:
  - fix it if the fix is inside the phase design and under 1 hour;
  - otherwise leave FAIL or NOT_IMPLEMENTED with an exact `actual_behaviour` and `limitations`.
- [ ] Every PASS row has an `experiment_id` (where relevant) and a `trace_reference` that exists in `trace.jsonl`.
- [ ] Commit `evidence/scenario_results.csv`.

### Task 11.3: Final product.md and architecture.md

- [ ] Update every FR's "Final status" in `specs/product.md` to implemented, partial or deferred, with a one-line note for anything not implemented.
- [ ] Update `specs/architecture.md` to the final build: code revision (the git SHA), any renamed modules, final table changes, the real provider (or placeholder), measured latencies and the remaining risks.
- [ ] Update the measured numbers in both: benchmark score, decisions per cluster, costs.
- [ ] Commit.

### Task 11.4: Report (8–12 pages)

**Files:**
- Create: `report/approach_and_results.md` (following `templates/report_outline.md`), `scripts/render_report.py`, `report/charts/*.png` (generated)

- [ ] Write the report in Markdown.
  - Every number comes from an evidence file, cited by file name.
  - The charts, built with matplotlib from the evidence CSVs, are:
    - the eligibility funnel;
    - the cluster profiles;
    - per-arm rates with CIs;
    - profit per assigned;
    - the cost projection.
  - Include the approaches considered and rejected (design tables), the limitations, and "what simulation does not prove".
- [ ] `python scripts/render_report.py` renders Markdown → HTML (markdown-it-py with a print CSS) → PDF (Playwright Chromium, A4) as `report/approach_and_results.pdf`, then checks that the page count is 8–12.
- [ ] Commit.

### Task 11.5: Demo script and reset

**Files:**
- Create: `evidence/demo.md` (from `templates/demo.md`), `backend/app/demo.py`
- Modify: `cli.py` (`demo reset`)

- [ ] Write the 8-minute running order, mapped to screens and roles:
  1. problem: the audit panel;
  2. clusters;
  3. the EXP-001 plan;
  4. clock advance;
  5. decisions;
  6. rollout approval;
  7. live classmate email in Mailpit (or the real provider);
  8. Ask.
- [ ] Add the rehearsed change drills, each with its expected visible effect:
  - opt out CU000001 → SUPPRESSED CONSENT;
  - edit copy to 25% → OFFER rejected;
  - zero stock → STOCK;
  - seed change → sensitivity;
  - viewer approve → 403;
  - metric question → Ask.
- [ ] Test: `demo reset` followed by `evidence all` is reproducible twice. The decisions are identical and so is the event count.
- [ ] Rehearse once against the clock and note the timings in demo.md.
- [ ] Commit.

### Task 11.6: Packaging with secret and email scan

**Files:**
- Create: `scripts/package_submission.py`, `scripts/tests/test_package.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_zip_layout(tmp_path, repo_fixture):
    z = build(repo_fixture, team="TEAMX", out=tmp_path)
    names = set(zipfile.ZipFile(z).namelist())
    assert z.name == "TEAMX_MarketLane_Campaign_Submission.zip"
    assert {"product.md", "architecture.md", "approach_and_results.pdf"} <= names
    assert any(n.startswith("codebase/backend/") for n in names) and any(n.startswith("evidence/") for n in names)
    assert not any(n.endswith(".env") or "node_modules/" in n or ".venv/" in n or ".superpowers/" in n for n in names)

def test_fails_on_secret_pattern(tmp_path, repo_fixture):
    (repo_fixture / "backend/app/leak.py").write_text('KEY = "sk-proj-abcdefghijklmnopqrstuvwx"')
    with pytest.raises(SystemExit, match="SECRET"): build(repo_fixture, team="T", out=tmp_path)

def test_fails_on_email_outside_allowlist(tmp_path, repo_fixture):
    (repo_fixture / "evidence/x.md").write_text("contact real.person@gmail.com")
    with pytest.raises(SystemExit, match="EMAIL"): build(repo_fixture, team="T", out=tmp_path)

def test_allowlisted_fixture_emails_pass(tmp_path, repo_fixture): ...   # *@marketlane.local, *@example.org/com, *.test
```
- [ ] **Step 2: Run** `python -m pytest scripts/tests -v`. Expected: FAIL.
- [ ] **Step 3: Implement** `build`.
  - **Mapping:**
    - `backend/`, `frontend/`, `docker-compose.yml`, `README.md` and `.env.example` go to `codebase/`;
    - `specs/product.md` and `specs/architecture.md` go to the root;
    - `evidence/` goes to `evidence/`;
    - `report/approach_and_results.pdf` goes to the root.
  - **Excluded:** `.env*` (except `.env.example`), `runtime/`, `node_modules/`, `.venv/`, `dist/`, `__pycache__/`, `.superpowers/` and the peer-registry exports.
  - **Scan:**
    - secret regexes: `sk-[A-Za-z0-9_-]{20,}`, `tvly-`, `-----BEGIN`, `AKIA[0-9A-Z]{16}`, `password\s*=\s*['"][^'"]+`;
    - an email regex, with the allowlist from `scripts/email_allowlist.txt`.
  - **Integrity:** the SHA-256 of the ZIP is printed and written to `dist/SHA256SUMS`.
- [ ] **Step 4: Run** `python -m pytest scripts/tests -v && python scripts/package_submission.py --team "$TEAM_NAME" --out dist/`. Expected: PASS and the ZIP built.
- [ ] **Step 5: Commit:** `git commit -m "packaging: submission zip with secret and email scan"`.

### Task 11.7: Fresh-clone verification (27 Dec morning)

- [ ] Clone into an empty folder, copy `.env.example` to `.env` and fill it, then run:
  - `docker compose up -d`;
  - `bootstrap-roles`, `init` and `evidence all`.

  Check that all of it completes without manual steps.
- [ ] Check through the pack's `SUBMISSION_CHECKLIST.md`, line by line, and record the result in `evidence/submission_check.md`.
- [ ] Build the ZIP from the clean clone, unzip it to a temp folder and grep it once more for `@` and `sk-`.
- [ ] Tag the commit `submission-2026-12-27`. Push only when the user asks.

## Definition of Done

- [ ] `marketlane evidence all` regenerates every evidence file from scratch on a fresh clone.
- [ ] 24 scenario rows, each PASS or honestly FAIL / NOT_IMPLEMENTED with its limitations.
- [ ] product.md and architecture.md reflect the final build; the report PDF is 8–12 pages.
- [ ] The demo has been rehearsed within 8 minutes.
- [ ] The ZIP is built by the script with a clean scan, and `SUBMISSION_CHECKLIST.md` is fully ticked.

## Evidence produced

The whole `evidence/` folder, `report/approach_and_results.pdf`, and `dist/<TEAM>_MarketLane_Campaign_Submission.zip` with its SHA256SUMS.

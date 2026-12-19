# P02 — Customer features and clusters

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. Global Constraints and Review Focus in [README.md](README.md) apply to every task.

**Goal:** Build the cutoff-safe feature set FS-v1. Compare three clustering methods. Freeze CL-v1 with stable cluster IDs. Profile each cluster with AI-drafted, analyst-approved names and hypotheses. Show it all on the Clusters tab.

**Architecture:**
- Feature SQL runs over `clean` views only, into `runtime.customer_features`.
- pandas and scikit-learn do preparation and the method comparison.
- The frozen model stores the scaler and centroids as JSON, so `assign_persona` can place classmates with the identical transform.

**Tech stack:** pandas 2.2.3, numpy 2.3.5, scikit-learn 1.8.0, SQLAlchemy Core, `get_chat_model` (structured output).

**Spec:** design §8 (Section 2); architecture §3.3 (`feature_sets` … `cluster_profiles`), §4.

**Depends on:** P01 | **Target:** Mon 21 Dec | **Branch:** `p02-features-clusters`

**Scenarios:** SC01 (cluster evidence and differing hypotheses), SC21 (feature half).

## Scope

**In:**
- migration `0006_features_clusters.sql`;
- `features.spec` / `build`;
- `segmentation.prepare` / `compare` / `freeze` / `persona` / `profiles`;
- AI-draft naming and approval;
- `evidence/cluster_profiles.csv` and `evidence/method_comparison.csv`;
- CLI `features build`, `clusters compare` and `clusters freeze`;
- the Clusters and ClusterDetail pages;
- harness cases SC01 and SC21.

**Out:** eligibility counts per cluster beyond consent-based "contactable" counts (P03 adds full eligibility), and experiments.

## Interfaces

**Consumes:** the `clean.*` views (P01), `get_chat_model` and `UsageCallback` (P00), `record_event`, `require_role`.

**Produces:**
- `app.features.spec.FEATURES: list[FeatureSpec(name: str, area: Literal["purchase","engagement","service","contact","declared"], cluster_input: bool, transform: Literal["log1p_cap99","share","raw"])]`.
- `app.features.build.build_feature_set(conn, feature_set_id: str = "FS-v1", cutoff: datetime = settings.feature_cutoff_exclusive) -> int`. It returns the row count and is idempotent: it replaces rows for the ID.
- `app.features.build.features_for(conn, feature_set_id, customer_id) -> dict[str, float | str | None]`.
- `app.segmentation.prepare.fit_transform(df, specs) -> tuple[np.ndarray, Scaler]` and `Scaler.to_json()` / `Scaler.from_json()`.
- `app.segmentation.prepare.is_no_history(features: dict) -> bool`.
- `app.segmentation.compare.compare_methods(conn, feature_set_id, k_range=range(3, 9), algorithms=("kmeans","gmm","ward"), resamples=20, seed=73) -> list[MethodScore]`.
- `app.segmentation.freeze.freeze_model(conn, feature_set_id, algorithm, k, seed=73, cluster_model_id="CL-v1", actor=...) -> str`.
- `app.segmentation.persona.assign_persona(conn, features: dict, cluster_model_id="CL-v1") -> str` (a cluster ID).
- `app.segmentation.profiles.build_profiles(conn, cluster_model_id) -> list[ClusterProfile]`, `draft_names(conn, cluster_model_id) -> None`, and `approve_name(conn, cluster_model_id, cluster_id, name, hypothesis, actor) -> None`.
- **Cluster ID format:** `C1 … Ck`, ordered by ascending median days since last order, then descending median 365-day value, plus `NO_HISTORY`.
- **Routes:**
  - `GET /api/clusters?model=CL-v1`
  - `GET /api/clusters/{model}/{cluster_id}`
  - `GET /api/clusters/{model}/comparison`
  - `POST /api/clusters/{model}/{cluster_id}/approve-name` (ANALYST)

## Tasks (TODO)

### Task 2.1: FS-v1 features

**Files:**
- Create: `backend/migrations/sql/0006_features_clusters.sql`, `backend/app/features/{spec,build}.py`, `backend/app/features/sql/fs_v1.sql`
- Test: `backend/tests/features/test_build.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_one_row_per_customer(dbs):
    assert build_feature_set(dbs.app) == q(dbs, "SELECT count(*) FROM source.customers") == 5_200

def test_no_order_customers(dbs):
    build_feature_set(dbs.app)
    rows = feature_rows(dbs, where="(values->>'orders_365')::int = 0 AND (values->>'orders_all')::int = 0")
    assert len(rows) == 104 and all(r["days_since_last_order"] is None for r in rows)

def test_spend_shares_sum_to_one_or_zero(dbs): ...   # 8 category shares sum to 1 ± 1e-9, or 0 with no spend
def test_declared_fields_are_not_cluster_inputs():
    assert not any(f.cluster_input for f in FEATURES if f.area == "declared")

def test_sc21_injected_rows_do_not_change_features(dbs):
    build_feature_set(dbs.app); before = features_hash(dbs, "FS-v1")
    inject_duplicate_sessions(dbs.owner, n=5); inject_order(dbs.owner, placed_at="2026-01-02 11:00+05:30")
    build_feature_set(dbs.app); assert features_hash(dbs, "FS-v1") == before
```
- [ ] **Step 2: Run** `uv run pytest tests/features -v`. Expected: FAIL.
- [ ] **Step 3: Implement** the features in design §8's table, as one SQL file of CTEs per area joined on `customer_id`.
  - Known-retained value counts DELIVERED orders only; RETURNED orders feed `return_rate`; UNKNOWN_ASOF orders feed `orders_outcome_unknown`.
  - Abandoned-cart rate = sessions with `add_to_cart_events > 0` and no order within 7 days ÷ such sessions.
  - The `feature_sets` row stores the names, transforms and `code_version` (the git short SHA).
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "features: FS-v1 cutoff-safe customer features"`.

### Task 2.2: Preparation, sparse rule, method comparison

**Files:**
- Create: `backend/app/segmentation/{prepare,compare}.py`
- Test: `backend/tests/segmentation/test_prepare_compare.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_prepare_caps_at_p99_then_scales():
    X, sc = fit_transform(df_with_outlier(), SPECS)
    assert np.isclose(X.mean(axis=0), 0, atol=1e-9).all() and sc.caps["value_365"] == pytest.approx(np.percentile(np.log1p(raw), 99))

def test_scaler_roundtrip_json():
    _, sc = fit_transform(sample_df(), SPECS); assert Scaler.from_json(sc.to_json()).transform(row) == pytest.approx(sc.transform(row))

def test_no_history_rule():
    assert is_no_history({"orders_all": 0}) is True
    assert is_no_history({"orders_all": 1, "orders_known": 1, "sessions_90": 0}) is True
    assert is_no_history({"orders_all": 1, "orders_known": 1, "sessions_90": 3}) is False

def test_compare_covers_grid_and_is_deterministic(dbs):
    build_feature_set(dbs.app)
    a = compare_methods(dbs.app, "FS-v1", resamples=5); b = compare_methods(dbs.app, "FS-v1", resamples=5)
    assert len(a) == 18 and [x.stability_ari for x in a] == [x.stability_ari for x in b]
```
- [ ] **Step 2: Run** `uv run pytest tests/segmentation/test_prepare_compare.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement:**
  - **`fit_transform`:** log1p, then cap at the 99th percentile, then `StandardScaler` for `log1p_cap99`; shares pass through; NaN → median.
  - **`compare_methods`:**
    - inputs: NO_HISTORY customers excluded, then clustered with `KMeans(n_init=10, random_state=seed)`, `GaussianMixture(random_state=seed)` and `AgglomerativeClustering(linkage="ward")`;
    - stability = mean ARI between the full-data labels and labels refit on each bootstrap resample (compared on the resampled rows);
    - business separation = Kruskal–Wallis H on recency, value_365, top-category share and late-delivery share;
    - writes `method_comparisons`.
  - **Selection rule (P02 call):** a candidate is valid if stability ARI ≥ 0.75 and the smallest cluster has ≥ 5% of clustered customers. Choose the valid candidate with the highest stability; break ties by mean separation. The analyst may override with a recorded reason. Report the rule in the method-comparison evidence.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "segmentation: preparation, sparse rule, three-method comparison"`.

### Task 2.3: Freeze CL-v1 and place personas

**Files:**
- Create: `backend/app/segmentation/{freeze,persona}.py`
- Modify: `cli.py` (`features build`, `clusters compare`, `clusters freeze --algorithm --k`)
- Test: `backend/tests/segmentation/test_freeze_persona.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_freeze_orders_ids_by_recency_then_value(dbs, built):
    freeze_model(dbs.app, "FS-v1", "kmeans", 5)
    prof = cluster_medians(dbs, "CL-v1")                   # C1..C5, NO_HISTORY excluded
    assert [p.recency for p in prof] == sorted(p.recency for p in prof)

def test_refreeze_gives_identical_assignments(dbs, built):
    freeze_model(dbs.app, "FS-v1", "kmeans", 5, cluster_model_id="CL-t1")
    freeze_model(dbs.app, "FS-v1", "kmeans", 5, cluster_model_id="CL-t2")
    assert assignments(dbs, "CL-t1") == assignments(dbs, "CL-t2")

def test_assign_persona_matches_batch_assignment(dbs, frozen):
    for cid in sample_customer_ids(dbs, 25):
        assert assign_persona(dbs.app, features_for(dbs.app, "FS-v1", cid)) == batch_cluster(dbs, cid)

def test_sparse_persona_goes_to_no_history(dbs, frozen):
    assert assign_persona(dbs.app, {"orders_all": 0}) == "NO_HISTORY"

def test_frozen_model_is_immutable(dbs, frozen):
    with pytest.raises(sqlalchemy.exc.DBAPIError):
        dbs.app.execute(text("UPDATE runtime.cluster_models SET k = 9 WHERE cluster_model_id='CL-v1'"))
```
- [ ] **Step 2: Run** `uv run pytest tests/segmentation/test_freeze_persona.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** `freeze_model` and `assign_persona`.
  - **`freeze_model`:**
    - fits on all non-sparse customers;
    - stores the algorithm, k, seed, input names, scaler JSON and centroids (k-means centres; GMM means, covariances and weights; Ward cluster means for nearest-centroid placement);
    - relabels clusters by the business ordering;
    - writes `cluster_assignments` with the distance to the assigned centroid;
    - adds a trigger that blocks UPDATE once `frozen_at` is set.
  - **`assign_persona`:** applies `is_no_history`, then the scaler, then the nearest centroid (GMM: argmax responsibility).
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "segmentation: frozen CL-v1 with stable ids and persona placement"`.

### Task 2.4: Profiles, AI-drafted names, approval, evidence

**Files:**
- Create: `backend/app/segmentation/profiles.py`, `backend/app/segmentation/prompts/cluster_naming_v1.md`, `backend/app/api/clusters.py`
- Modify: `cli.py` (`clusters profile` writes the evidence CSVs)
- Test: `backend/tests/segmentation/test_profiles.py`, `backend/tests/api/test_clusters_api.py`

- [ ] **Step 1: Write the failing tests.**
```python
def test_profile_contents(dbs, frozen):
    p = build_profiles(dbs.app, "CL-v1")
    assert {x.cluster_id for x in p} >= {"NO_HISTORY", "C1"} and sum(x.size for x in p) == 5_200
    c = p[0]
    assert {"median", "q1", "q3"} <= set(c.profile["features"]["value_365"])
    assert set(c.profile["contactable"]) == {"EMAIL", "PUSH", "ANY"} and len(c.profile["examples"]) == 3

def test_ai_draft_names_are_labelled(dbs, frozen, fake_chat_model):
    draft_names(dbs.app, "CL-v1")
    assert {r.name_status for r in profile_rows(dbs)} == {"AI_DRAFT"}
    assert all(r.hypothesis["objective"] and r.hypothesis["candidate_offers"] for r in profile_rows(dbs))

def test_candidate_offers_exist_in_catalog(dbs, frozen, fake_chat_model):  # model can't invent offers
    draft_names(dbs.app, "CL-v1"); assert all_offer_ids_in_catalog(dbs)

def test_viewer_cannot_approve_name(client_as):
    assert client_as("VIEWER").post("/api/clusters/CL-v1/C1/approve-name", json={"name": "x", "hypothesis": {}}).status_code == 403

def test_cluster_profiles_csv_matches_template(tmp_path, dbs, frozen):
    export_cluster_profiles(dbs.app, tmp_path / "cluster_profiles.csv")
    assert header(tmp_path / "cluster_profiles.csv") == "cluster_version,cluster_id,size,name,feature_profile,external_business_profile,eligibility_count,campaign_hypothesis,evidence_reference"
```
- [ ] **Step 2: Run** `uv run pytest tests/segmentation/test_profiles.py tests/api/test_clusters_api.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** `build_profiles`, `draft_names`, `approve_name` and the routes (pydantic response models), then run `npm run gen:api`.
  - **`build_profiles`:**
    - medians and quartiles of the key features;
    - the category mix;
    - contactable counts from `clean.consent_snapshot` (OPTED_IN per channel and ANY);
    - 3 example customers nearest the centroid: ID plus 5 key features, no PII.
  - **`draft_names`:**
    - calls `get_chat_model("cluster_naming").with_structured_output(ClusterNaming)` with the profile numbers and the offer catalog as quoted data;
    - validates that `candidate_offers ⊆ offer_catalog.offer_id` and drops any that aren't;
    - stores the result as AI_DRAFT.
  - **`approve_name`:** sets APPROVED and `approved_by`, and writes an audit event.
- [ ] **Step 4: Run** the same tests. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "segmentation: profiles, AI-drafted names, analyst approval, evidence csv"`.

### Task 2.5: Clusters UI and SC01/SC21 cases

**Files:**
- Create: `frontend/src/pages/Clusters.tsx`, `frontend/src/pages/ClusterDetail.tsx`, `backend/app/scenarios/cases/{sc01,sc21}.py`
- Test: `frontend/src/pages/__tests__/Clusters.test.tsx`, `backend/tests/scenarios/test_sc01_sc21.py`

- [ ] **Step 1: Write the failing tests.**
  - Clusters list: shows each cluster's ID, name, an AI_DRAFT/APPROVED badge, size, and EMAIL-contactable count.
  - ClusterDetail: shows the feature quartiles, category mix, examples, hypothesis and the method-comparison table, with the chosen row highlighted. The Approve form is hidden for VIEWER and APPROVER and visible for ANALYST.
  - `run_all(only=["SC01","SC21"])` gives two PASS rows.
- [ ] **Step 2: Run** `npm test -- --run src/pages/__tests__/Clusters.test.tsx` and `uv run pytest tests/scenarios/test_sc01_sc21.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** the pages (shadcn `Card`, `Table`, `Badge`; category mix as a Recharts horizontal bar) and the cases.
  - SC01 asserts ≥ 3 clusters plus NO_HISTORY, differing hypotheses, and the method comparison present.
  - SC21 runs the injection check from Task 2.1.
- [ ] **Step 4: Run** both test commands. Expected: PASS.
- [ ] **Step 5: Commit:** `git commit -m "clusters: list and profile pages; SC01 and SC21 cases"`.

## Definition of Done

- [ ] `marketlane features build && marketlane clusters compare && marketlane clusters freeze --algorithm <chosen> --k <chosen> && marketlane clusters profile` runs end to end on a clean database.
- [ ] `evidence/method_comparison.csv` (18 rows plus the selection rule) and `evidence/cluster_profiles.csv` (template columns) are committed.
- [ ] The analyst approved a name and hypothesis for every cluster in the UI before P04 registration. The approval is visible in the audit log.
- [ ] SC01 and SC21 are PASS in `scenario_results.csv`.
- [ ] Persona placement equals batch placement (test).

## Evidence produced

`evidence/cluster_profiles.csv`, `evidence/method_comparison.csv`, and `runtime.cluster_models` (CL-v1) with its parameters.

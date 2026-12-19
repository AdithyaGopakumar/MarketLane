# MarketLane Campaign Lab

MarketLane Campaign Lab is the capstone for FDE Challenge 01. It is a campaign lab that does five jobs:
- finds customer groups in MarketLane's data;
- decides who may be contacted;
- runs frozen per-cluster experiments against a simulated response model;
- reports honest results, including profit;
- sends only approved rollouts, through a durable, audited pipeline.

A read-only assistant answers marketing questions with sources.

**Status:** specification complete (19 Dec 2026); build in progress. Final submission is due 27 Dec 2026.

## Where to start

| Read | For |
|---|---|
| [specs/2026-12-19-marketlane-design.md](specs/2026-12-19-marketlane-design.md) | The design: why each part is built the way it is, the approaches considered, and the calls made |
| [specs/product.md](specs/product.md) | Users, journeys, requirements FR-001…FR-042, and acceptance measures |
| [specs/architecture.md](specs/architecture.md) | Components, code layout, schema, interfaces, flows, security |
| [specs/phases/README.md](specs/phases/README.md) | The implementation plan: 12 phases, each with scope, tasks and a Definition of Done |

## Stack

- **Backend:** FastAPI, Python 3.12 (uv), PostgreSQL 16 (schemas, grants and triggers enforce the boundaries), LangGraph assistant and copywriter (LLM via `.env`; OpenAI initially), with Jev optional.
- **Frontend:** React + Vite + TypeScript.
- **Local infrastructure:** Docker Compose with Postgres and Mailpit as the placeholder email inbox.

## Quick start (once P00 is built)

```bash
cp .env.example .env          # fill in secrets; never commit .env
docker compose up -d
docker compose exec backend marketlane bootstrap-roles
docker compose exec backend marketlane init
# app: http://localhost:5173   api docs: http://localhost:8000/docs   mail inbox: http://localhost:8025
```

## Repository layout

```
specs/      design, product.md, architecture.md, phases/
backend/    FastAPI app, worker, CLI, migrations, tests, bundled source data
frontend/   React app
evidence/   generated evidence (scenario results, traces, ledgers, receipts)
report/     report source and rendered PDF
scripts/    packaging and helpers
```

The starter pack (`../MarketLane_Campaign_Student_Pack/`) stays outside this repo. Its data is copied into `backend/data/source/` and hash-verified on import.

## Rules this repo keeps

- **No secrets or real email addresses** in git, evidence or the submission ZIP. The packaging script scans and fails if it finds any.
- **Modes stay separate.** Simulated results are labelled SIMULATED and are not presented as real customer behaviour.

<div align="center">

# Multi-Agent Business Decision Engine

**An API-first engine where specialised agents produce auditable fraud-risk, financial-distress and ESG assessments for companies a bank lends to. Every number comes from a deterministic formula, every step is written to a tamper-evident ledger, and a human signs off on the hard cases.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-0.6-1C3C3C?logo=langchain&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-v2-E92063?logo=pydantic&logoColor=white)
![Tests](https://img.shields.io/badge/integration-406%20assertions%2C%200%20failures-2EA44F)

[**Try the scoring core live →**](https://adithyag11.github.io/MultiAgent_/) · [Architecture](#architecture) · [Agents](#the-agents) · [Audit ledger](#audit-ledger) · [Run it](#run-it)

</div>

[![Formula Bench: the engine's three scoring functions running in the browser](docs/images/formula-bench.png)](https://adithyag11.github.io/MultiAgent_/)

<sub>**Formula Bench**, the engine's scoring core ported to the browser. A company with a manipulation signature is flagged (Beneish M-Score 1.49, critical), a distressed one lands in the Altman distress zone (Z''-Score −2.59), and a strong ESG profile rates AAA. The Beneish and ESG panels were cross-checked against the Python source on 800 random cases (12,000 field comparisons, all exact).</sub>

## Why it's built this way

Most "AI agent" demos let a language model do the maths and decide the outcome. A bank's model-risk team would reject that. This engine is designed to pass that review:

- **No LLM arithmetic.** Scores come from named, versioned, unit-tested functions (`FORMULA_REGISTRY`), never from model output. The LLM only writes narrative and judges genuinely grey cases.
- **Two independent risk signals.** Beneish asks whether this year's accounts look manipulated compared with last year's. Altman asks whether the company is in financial distress right now. Each has its own escalation gate, so neither is a single point of failure.
- **Hard rules run before the LLM.** "Critical fraud signal → human review" is code, so a model cannot reason its way around it.
- **A human makes the final call when it matters.** The graph pauses with LangGraph `interrupt()`, durably, until a reviewer resumes it.
- **Nothing can be quietly rewritten.** The audit ledger is hash-chained and insert-only, enforced by database triggers *and* Postgres grants.
- **No orphaned runs.** Requests go through a durable Postgres work queue. If a worker crashes, another resumes from the last checkpoint, and a test proves it.

## Architecture

```mermaid
flowchart TD
    Client["Client System<br/>(e.g. loan underwriting platform)"]

    Client -->|"POST /v1/assessments<br/>X-API-Key: caller scope"| Gateway["FastAPI Gateway"]
    Gateway -->|"401 / 403 on bad or under-scoped key"| Client
    Gateway -->|"202 Accepted<br/>(fire-and-forget)"| Client
    Client -->|"GET /v1/assessments/{id}"| Gateway
    Client -->|"POST .../resume<br/>X-API-Key: reviewer scope"| Gateway

    Gateway -->|"INSERT run_queue row<br/>(kind='start' / 'resume')"| Queue[("run_queue<br/>durable work queue")]
    Worker["app/worker.py<br/>(N replicas, FOR UPDATE SKIP LOCKED)"] -->|claims + runs| Queue
    Worker --> Supervisor

    subgraph Orchestration["LangGraph Orchestration Engine (per-assessment run)"]
        Supervisor["Supervisor Agent<br/>intake + delegation<br/>(deterministic routing)"]
        DataEng["Data Engineer Agent<br/>parameterized retrieval"]
        FinAnalyst["Financial Analyst Agent<br/>deterministic scoring"]
        RiskCritic["Risk / Critic Agent<br/>policy gates + judgment"]
        HumanEsc["Human Escalation<br/>interrupt() / resume"]
        Finalize["Finalize Decision"]

        Supervisor --> DataEng
        DataEng --> FinAnalyst
        FinAnalyst --> RiskCritic
        RiskCritic -->|approve| Finalize
        RiskCritic -->|"reject (retries remain)"| DataEng
        RiskCritic -->|"reject (retries exhausted)<br/>or escalate"| HumanEsc
        HumanEsc --> Finalize
    end

    DataEng -->|"allowlisted parameterized SQL<br/>engine_readonly role"| DW[("Data Warehouse<br/>financial_statements<br/>esg_disclosures")]
    FinAnalyst -->|formula registry call<br/>no LLM arithmetic| Tools["Deterministic Tools<br/>Beneish M-Score /<br/>Altman Z''-Score /<br/>ESG Composite Rubric"]

    DataEng -.structured-output LLM call<br/>untrusted-data wrapped.-> LLM[("LLM<br/>(Anthropic API)")]
    FinAnalyst -.narrative drafting only.-> LLM
    RiskCritic -.judgment-zone cases only.-> LLM

    Supervisor -->|"routing_decision<br/>engine_app role"| Ledger
    DataEng -->|tool_call| Ledger
    FinAnalyst -->|tool_call| Ledger
    RiskCritic -->|"agent_call + conflict"| Ledger
    HumanEsc -->|human_decision| Ledger
    Finalize -->|final_decision + decisions row| Ledger[("Postgres Audit Ledger<br/>hash-chained, insert-only<br/>audit_events / conflicts / decisions")]

    Gateway -->|"GET .../trace"| Ledger
    Orchestration -.every node write persisted.-> Checkpointer[("LangGraph Checkpointer<br/>durable execution state<br/>(PostgresSaver)")]
```

The only real decision point is **after the Risk/Critic agent**: approve, send the Data Engineer back to redo its work, or escalate to a human. Keeping all branching there makes every path the system can take small enough to list in a model-risk review. The API never runs the graph itself; it only writes a queue row, so a slow LLM provider can never hang an HTTP request.

## The agents

| Agent | Job | LLM use |
| --- | --- | --- |
| **Supervisor** | Intake and routing | None; routing is plain Python |
| **Data Engineer** | Chooses the fiscal-year window (or turns the Critic's rejection into a new fetch plan) and pulls data through allowlisted, parameterised SQL as a **read-only** Postgres role | One structured-output call |
| **Financial Analyst** | Computes Beneish M-Score (needs 2 years), Altman Z''-Score (needs 1) and the ESG composite | **None for the numbers**; one call drafts the narrative afterwards |
| **Risk / Critic** | Gates, in order: data completeness → Beneish critical band → Altman distress zone. Only grey-zone cases reach the LLM, whose answer must fit a validated `RiskVerdict` schema | Grey zone only |
| **Human Escalation** | Pauses the graph until a `reviewer`-scoped key calls `/resume` | None |

**Disagreements are bounded.** If the Critic rejects the analysis, the graph loops back to the Data Engineer with the disputed fields. After `MAX_CONFLICT_RETRIES` (default 2) rejections it escalates to a human instead of looping forever. Every LLM call uses `temperature=0`, and every dynamic value placed in a prompt is wrapped as untrusted data, so the pattern is already in place for when free-text filings are ingested.

## API

```
POST   /v1/assessments              [caller]    202 Accepted, enqueues a 'start' job
GET    /v1/assessments/{id}         [caller]    status + decision (or the pending human-review payload)
POST   /v1/assessments/{id}/resume  [reviewer]  202 Accepted, enqueues a 'resume' job
GET    /v1/assessments/{id}/trace   [caller]    full ordered, hash-chained reasoning trace
```

Every route requires an `X-API-Key`. `caller` and `reviewer` are separate scopes, so the system that asks for an assessment cannot also override the Critic. The identity written to the ledger always comes from the authenticated key, never from the request body.

## Audit ledger

| Table | Purpose |
| --- | --- |
| `assessments` | The mutable case file, one row per request |
| `audit_events` | The immutable ledger. A `BEFORE INSERT` trigger computes `sha256(prev_hash ‖ row)` server-side; a `BEFORE UPDATE OR DELETE` trigger rejects any change |
| `conflicts` | Every Risk-versus-agent disagreement, for compliance reporting |
| `decisions` | Versioned final output (fraud, distress and ESG fields), also insert-only |
| `run_queue` | Durable work queue, claimed with `FOR UPDATE SKIP LOCKED` |

Two database roles enforce least privilege, and both were tested by attempting the forbidden operations:

- **`engine_app`** (API and workers): `SELECT`/`INSERT` on the ledger, never `UPDATE`/`DELETE`, and no access to the source financial tables.
- **`engine_readonly`** (Data Engineer only): `SELECT` on the two source tables and nothing else, so it cannot read the ledger.

## Tests

[`tests/test_integration.py`](tests/test_integration.py) drives the **real** FastAPI app, queue, worker, LangGraph graph and Postgres ledger, connected as the restricted roles rather than a superuser. Only the LLM boundary is mocked, so it needs no API key.

**10 scenarios, 58 checks, run 7 times in a row: 406 assertions, zero failures.** They cover:

- auth failures (401, 401, 403)
- immediate approval
- Critic rejections followed by approval
- retries exhausted → human → resumed both ways
- a second resume refused (409)
- a critical fraud signal escalating without reaching the LLM
- incomplete data ending at a human, not hanging
- ESG-only and fraud-only scopes
- an escalation on the Altman gate alone
- crash recovery of a stale claimed job

A closing pass checks hash-chain integrity across every assessment created.

**Bugs that only running it for real exposed:**

- A module-level import captured the checkpointer as `None` before the pools started, so every request would have failed.
- A status update placed after `interrupt()` never ran, so callers polling the API would have waited forever.
- The checkpointer's `setup()` needs `CREATE`, which the locked-down app role correctly lacks. Table creation moved into a one-time admin migration.
- Postgres views need their own `GRANT SELECT`, separate from grants on the tables behind them.
- An early ESG scoring helper applied "lower is better" twice, silently inverting every environmental and social score. Fixed by making it direction-agnostic.

## Run it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

createdb decision_engine
psql decision_engine -f app/db/schema.sql
psql decision_engine -v engine_app_pw=... -v engine_readonly_pw=... -f app/db/roles.sql
ADMIN_DATABASE_URL=postgresql://<admin>@localhost:5432/decision_engine python -m app.db.migrate

cp .env.example .env   # DATABASE_URL, DATA_WAREHOUSE_URL, ANTHROPIC_API_KEY, API_KEY_REGISTRY

uvicorn app.main:app --reload    # API
python -m app.worker             # worker (scale independently)
```

```bash
curl -X POST localhost:8000/v1/assessments \
  -H 'content-type: application/json' -H 'X-API-Key: sk-caller-changeme' \
  -d '{"external_reference":"LOAN-2026-04831","subject_type":"counterparty",
       "subject_id":"LEI-549300ABCXYZ1234567","request_type":"combined","fiscal_year":2025}'

curl -H 'X-API-Key: sk-caller-changeme' localhost:8000/v1/assessments/<id>/trace
```

<details>
<summary><b>Running the integration tests</b></summary>

```bash
createdb decision_engine_test
psql decision_engine_test -f app/db/schema.sql
psql decision_engine_test -v engine_app_pw=app_test_pw -v engine_readonly_pw=ro_test_pw -f app/db/roles.sql
ADMIN_DATABASE_URL=postgresql://<admin>@localhost:5432/decision_engine_test python -m app.db.migrate
pip install -r requirements-dev.txt

DATABASE_URL=postgresql://engine_app:app_test_pw@localhost:5432/decision_engine_test \
DATA_WAREHOUSE_URL=postgresql://engine_readonly:ro_test_pw@localhost:5432/decision_engine_test \
TEST_ADMIN_DATABASE_URL=postgresql://<admin>@localhost:5432/decision_engine_test \
python tests/test_integration.py
```

</details>

<details>
<summary><b>Project structure</b></summary>

```
app/
  agents/   state.py · schemas.py (structured outputs) · nodes.py (5 agents + router) · graph.py
  api/      auth.py (API-key scopes) · schemas.py · routes.py
  db/       schema.sql (ledger, triggers, queue) · roles.sql (grants) · migrate.py · pool.py · ledger.py
  tools/    formulas.py (Beneish, Altman, ESG rubric) · data_warehouse.py (query allowlist)
  main.py   FastAPI app, lifespan-managed pools + checkpointer
  worker.py queue consumer that drives the graph
docs/       Formula Bench (static page)
tests/      end-to-end integration suite
```

</details>

## Scope and honest limits

- **The ESG rubric is not an industry standard.** Commercial raters don't publish theirs, so every weight and threshold sits in one swappable `EsgRubricConfig`.
- **No live LLM call was made in testing**, since the boundary is mocked.
- **No load testing** has been done on the connection pools.
- **API keys are a static registry**, not a rotatable identity store.

## Author

**Adithya Girish**, B.Tech Computer Science (AI/ML), SRM Institute of Science and Technology

[LinkedIn](https://linkedin.com/in/adithya-girish-372109337) · [Portfolio](https://adithyagirishportfolio.vercel.app) · [Email](mailto:adithyagirish52@gmail.com)

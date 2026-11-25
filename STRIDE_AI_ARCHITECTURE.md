# StrideAI — AI Architecture & System Design Blueprint

> **Goal:** A production-grade, multi-tenant AI Running Coach, Telemetry Analytics, and Race Strategy platform designed to master **AI Architecture, Multi-Agent Systems, Guardrails & Governance, Evals, LLMOps, FinOps, and AWS Cloud Deployment**.

---

## 1. Executive Summary & Architectural Objectives

**StrideAI** is a multi-tenant platform serving **Athletes** and **Running Coaches/Clubs**. It ingests wearable telemetry (`.fit`/`.gpx` files, Strava/Garmin webhooks), combines it with peer-reviewed sports science literature, and uses a governed multi-agent system to answer analytical questions, build adaptive training plans, and generate race-day pacing/fueling strategies.

### Core Architectural Pillars
| Pillar | Implementation Focus |
| :--- | :--- |
| **Multi-Agent Orchestration** | Stateful **LangGraph** workflow with cyclic refinement, deterministic critic gates, and Human-in-the-Loop (HITL) coach approvals. |
| **Model & Hosting Agnostic** | Unified **AI Gateway** (LiteLLM / custom router) decoupling agents from providers (AWS Bedrock, OpenAI, Anthropic, local Ollama/vLLM). |
| **AI Analytics** | Dual-layer analytics: **(1) Athlete Telemetry** (NL-to-SQL / Python sandbox over time-series runs) and **(2) Platform AI FinOps** (cost/token/latency/quality). |
| **Guardrails & Governance** | PII/health-data redaction, ACL-aware RAG, OWASP LLM Top 10 defenses, deterministic physiological safety rules, and immutable audit logs. |
| **Evals & CI/CD** | Golden datasets, LLM-as-a-judge + deterministic math/safety assertions, and automated PR regression gates. |
| **Observability & Ops** | OpenTelemetry + self-hosted **Langfuse**, structured tracing across agent hops, and AWS IaC (Terraform/CDK). |

---

## 2. System Context & Multi-Tenant Domain Model

To force real-world enterprise architecture decisions (RBAC, data isolation, FinOps), StrideAI is designed as a **multi-tenant B2B2C platform** rather than a single-user script:

* **Tenant (`Club / Coaching Org`):** Owns token budgets, model routing policies, billing/FinOps quotas, and custom coaching philosophies.
* **Coach:** Manages 1–N athletes; reviews and approves AI-generated training plan changes (HITL gate).
* **Athlete:** Owns workout telemetry, health/injury flags, and shoe/gear logs; can query their own data and receive approved plans.
* **Isolation Rule:** Every database query, vector search, cache lookup, and tool call must carry `tenant_id` and `athlete_id` claims derived from verified auth tokens—never from LLM-generated parameters.

---

## 3. High-Level System Architecture

```mermaid
flowchart TD
    User["Athlete / Coach UI (SSE Streaming)"] --> APIGW["API Gateway / ALB + Auth (JWT / RBAC)"]
    APIGW --> GuardIn["Input Guardrails & PII Scrubber (Presidio / NeMo)"]
    GuardIn --> Cache{"Semantic Cache (Redis)"}
    Cache -- Hit --> GuardOut
    Cache -- Miss --> Orch["LangGraph Multi-Agent Orchestrator (ECS Fargate)"]

    subgraph Agents["LangGraph Stateful Graph"]
        Sup["Supervisor / Intent Router"]
        Tel["Telemetry & Analytics Agent (NL-to-SQL / Python)"]
        RAG["Sports Science RAG Agent (Hybrid Search)"]
        Plan["Planner & Race Strategist Agent"]
        Crit["Safety & Critic Agent (Deterministic + LLM)"]
        HITL["HITL Coach Approval Gate (Interrupt)"]

        Sup --> Tel
        Sup --> RAG
        Sup --> Plan
        Plan --> Crit
        Crit -- Unsafe / Revise --> Plan
        Crit -- Approved --> HITL
    end

    Orch --> Agents
    Agents --> AIGW["Model-Agnostic AI Gateway (LiteLLM / Router)"]
    AIGW --> Bedrock["AWS Bedrock"]
    AIGW --> ExtLLM["OpenAI / Anthropic / Gemini"]
    AIGW --> LocalLLM["Self-Hosted vLLM / Ollama"]

    Tel --> DB[("RDS PostgreSQL + pgvector + Timescale")]
    RAG --> DB
    Orch --> Checkpoints[("LangGraph Checkpoints (Postgres)")]
    Orch --> GuardOut["Output Guardrails & Citation Verifier"]
    GuardOut --> User

    Ingest["Strava / Garmin Webhooks & .FIT/.GPX"] --> SQS["AWS SQS"] --> Worker["Ingestion Worker"] --> S3[("S3 Raw Files")]
    Worker --> DB

    Orch -. Traces & Metrics .-> OTel["OpenTelemetry + Langfuse + CloudWatch"]
```

---

## 4. Multi-Agent Orchestration Design (LangGraph)

### 4.1 Agent Roles
1. **Supervisor / Router:**
   * Classifies request intent (`analytics_query`, `science_qa`, `plan_generation`, `race_strategy`, `out_of_scope`).
   * Selects the appropriate execution path and model tier.
2. **Telemetry & Analytics Agent:**
   * Translates natural language into parameterized, read-only SQL (or sandboxed Python) against the athlete's time-series workout tables.
   * *Example:* *"Why did my aerobic decoupling exceed 6% on runs over 18km in the last 6 weeks?"*
3. **Sports Science RAG Agent:**
   * Executes hybrid search (dense vector + BM25) over curated sports science papers, nutrition guidelines, and club coaching docs.
   * Returns chunks with mandatory source IDs for citation verification.
4. **Planner & Race Strategist Agent:**
   * Synthesizes telemetry + science into **structured JSON** (weekly training blocks, pace zones, mile-by-mile race pacing, and carb/sodium fueling schedules).
5. **Safety & Critic Agent (Dual-Layer Gate):**
   * **Deterministic Rules:** Rejects weekly mileage jumps `> 10%`, blocks high-intensity intervals if `resting_hr` / `pain_flag` indicates injury/overtraining, verifies fueling math.
   * **LLM Critic:** Checks plan coherence against athlete goals and enforces medical disclaimers.
   * Loops back to the Planner (max 2 retries) or escalates to HITL.
6. **HITL Interrupt Gate:**
   * When a plan modifies an active training block in Coach Mode, LangGraph persists state to PostgreSQL and pauses (`interrupt_before`), emitting a notification to the Coach UI. Execution resumes only on explicit Coach approval/edit.

### 4.2 Shared Graph State (Conceptual)
* `request_id`, `tenant_id`, `athlete_id`, `user_role` (immutable security context)
* `messages` (conversation history)
* `intent`, `model_tier`
* `telemetry_summary`, `retrieved_citations`
* `draft_plan` (validated Pydantic schema)
* `safety_violations` (list of rule failures)
* `hitl_status` (`pending | approved | rejected`)

---

## 5. Model & Hosting Agnostic AI Gateway

To prevent vendor lock-in and optimize cost/latency (**FinOps**), agents never call provider SDKs directly. All inference goes through an **AI Gateway** (e.g., LiteLLM proxy or a thin internal gateway service):

* **Tiered Model Routing:**
  * *Tier 1 (Fast/Cheap — e.g., Haiku / GPT-4o-mini / local Llama-3-8B):* Intent routing, PII/safety classification, simple log summaries.
  * *Tier 2 (Reasoning — e.g., Sonnet / GPT-4o / Gemini Pro):* Multi-week plan synthesis, complex race strategy, SQL generation.
* **Resilience & Fallbacks:** Automatic circuit breaking and fallback chains (e.g., `Bedrock Claude` → `Anthropic Direct` → `Azure/OpenAI`) on 429/5xx or latency spikes.
* **Semantic & Prompt Caching:** Redis-backed semantic cache for common sports-science queries; provider prompt caching for large system prompts and athlete context.
* **Per-Tenant Budgets:** Track token spend per `tenant_id` with soft alerts (80%) and hard rate limits (100%).

---

## 6. Data, ACL-Aware RAG & AI Analytics

### 6.1 Ingestion Pipeline
* **Async Ingestion:** Strava/Garmin webhooks or `.fit`/`.gpx` uploads land on an ingestion endpoint → pushed to **AWS SQS** → processed by workers.
* **Storage Split:**
  * **S3:** Raw `.fit`/`.gpx` files and uploaded PDFs (encrypted at rest with KMS).
  * **RDS PostgreSQL (`pgvector`):** Normalized workout metrics (`workouts`, `splits`, `daily_readiness`), LangGraph checkpoints, audit logs, and document embeddings.

### 6.2 ACL-Aware Hybrid Retrieval
* Vector queries combine **dense cosine similarity** + **PostgreSQL full-text search (`tsvector` / BM25)** via Reciprocal Rank Fusion (RRF).
* **Mandatory Metadata Filter:** Every query injects `WHERE (visibility = 'global_science' OR (tenant_id = :tid AND athlete_id = :aid))`. An athlete can never retrieve another athlete's notes or private club docs.

### 6.3 Dual-Layer AI Analytics
1. **Athlete Telemetry Analytics:** NL-to-SQL executed under a **read-only, row-level-security (RLS) Postgres role** with a strict statement timeout (`3s`) and `LIMIT` enforcement.
2. **Platform AI Analytics:** Aggregated dashboard tracking:
   * Cost per athlete / per conversation
   * Cache hit rate & model-tier distribution
   * Tool-call error rate & SQL retry rate
   * Coach HITL acceptance vs. edit rate (proxy for real-world usefulness)

---

## 7. Guardrails, Security & Governance

| Threat / Risk | Mitigation |
| :--- | :--- |
| **Health & Injury Liability** | Deterministic Safety Critic blocks speedwork/volume spikes when injury/fatigue flags exist; mandatory non-medical advice disclaimer on output. |
| **PII & Health Data Leakage** | **Presidio** scrubs names, emails, GPS start/end coordinates, and exact DOBs before prompts leave the VPC to external LLM APIs. |
| **Indirect Prompt Injection** | Workout notes and external PDFs are wrapped in XML delimiters and treated as untrusted data; tool execution requires strict schema validation and read-only scopes. |
| **SQL Injection via NL-to-SQL** | AST/regex validation allowing `SELECT` only, read-only DB user, PostgreSQL Row-Level Security (RLS) scoped to `tenant_id`/`athlete_id`. |
| **Auditability & Compliance** | Every run logs an immutable audit record: `trace_id`, `prompt_version`, `model_id`, `retrieved_doc_ids`, `tool_calls`, `guardrail_flags`, and `hitl_approver`. |

---

## 8. Evals & CI/CD for Non-Deterministic Systems

Prompt, model, and graph changes are gated in CI using **Promptfoo / DeepEval / Ragas** against a versioned **Golden Dataset**:

1. **Safety & Refusal Suite:** Injured runner asks for VO2max intervals → *must refuse unsafe prescription and recommend rest/medical consult (100% pass required).*
2. **Deterministic Math Suite:** Race fueling & pace zone calculations (e.g., 80g carbs/hr over 3h45m, 10% volume cap) → *exact numeric assertions.*
3. **RAG Faithfulness & Groundedness:** Answers citing sports science must match retrieved chunks without hallucinated studies.
4. **NL-to-SQL Accuracy:** Natural-language telemetry questions evaluated against expected SQL results on a seeded test DB.
5. **Cost & Latency Regression:** Fail CI if average tokens or p95 latency increases >15% without accuracy gains.

---

## 9. Observability & LLMOps

* **Distributed Tracing:** **OpenTelemetry** instrumented across FastAPI, LangGraph nodes, AI Gateway, and PostgreSQL, exported to **Langfuse** (self-hosted on AWS) and **CloudWatch**.
* **Key SLIs / SLOs:**
  * Time to First Token (TTFT): `< 1.2s` (p95)
  * End-to-End Analytics Query: `< 5.0s` (p95)
  * Guardrail / Safety Violation Rate: `0%` on Golden Suite
  * Tool-Call Success Rate: `> 98%`

---

## 10. AWS Reference Deployment & Architecture Decision Records (ADRs)

### ADR-01: Compute — ECS Fargate vs. AWS Lambda
* **Decision:** **ECS Fargate** for the LangGraph API & AI Gateway; **Lambda/Fargate** for SQS ingestion workers.
* **Tradeoff:** Multi-agent graphs with critic loops and SSE streaming can exceed Lambda's cold-start tolerance and 15-minute limit. Fargate provides predictable streaming, persistent connection pooling to Postgres/Redis, and straightforward OpenTelemetry sidecars.

### ADR-02: Vector & Time-Series Store — RDS PostgreSQL (`pgvector`) vs. OpenSearch Serverless
* **Decision:** **RDS PostgreSQL with `pgvector`** (single operational store).
* **Tradeoff:** OpenSearch Serverless has a high minimum baseline cost (~$350+/mo) and splits transactional RBAC/telemetry data from vectors. `pgvector` keeps ACID transactions, Row-Level Security (RLS), LangGraph checkpoints, and hybrid search in one database—ideal up to tens of millions of chunks.

### ADR-03: Model Access — LiteLLM AI Gateway vs. Direct AWS Bedrock SDK
* **Decision:** **AI Gateway (LiteLLM)** in front of Bedrock, OpenAI, Anthropic, and local Ollama/vLLM.
* **Tradeoff:** Adds one internal network hop (~5–15ms) but gives instant model-agnostic routing, unified FinOps tracking, semantic caching, and provider fallbacks without touching agent code.

### ADR-04: State Checkpointing — PostgreSQL vs. DynamoDB
* **Decision:** **PostgreSQL** (`langgraph-checkpoint-postgres`).
* **Tradeoff:** DynamoDB scales infinitely for key-value state, but Postgres allows joining active HITL approval states directly with tenant/coach tables and simplifies local Docker development.

---

## 11. Phased Implementation Roadmap

### Phase 1: Foundation, Ingestion & Model-Agnostic Core
* Set up monorepo, Docker Compose (Postgres+`pgvector`, Redis, Ollama, Langfuse).
* Build `.fit`/`.gpx` parser + synthetic runner telemetry generator.
* Implement the **AI Gateway** abstraction (swap Ollama ↔ Bedrock/OpenAI via config).

### Phase 2: Multi-Agent Graph & AI Analytics (LangGraph)
* Implement Supervisor, Telemetry Agent (NL-to-SQL with RLS), Sports Science RAG Agent (hybrid search), and Planner Agent (structured JSON).
* Add Postgres checkpointing and SSE streaming to a minimal UI.

### Phase 3: Guardrails, Safety Critic & HITL
* Add Presidio PII scrubbing, deterministic physiological safety rules, Critic loop, and Coach HITL interrupt/resume flow.

### Phase 4: Evals, CI/CD & Platform AI Analytics
* Build the Golden Dataset (safety, math, RAG, SQL) and wire **DeepEval/Promptfoo** into GitHub Actions.
* Instrument OpenTelemetry + Langfuse and build the FinOps/AI Analytics dashboard.

### Phase 5: AWS Production Deployment (IaC)
* Provision VPC, ECS Fargate, RDS Postgres (`pgvector`), ElastiCache Redis, S3, SQS, and Bedrock IAM roles using **Terraform or AWS CDK**.
* Run load/chaos tests (e.g., simulate primary LLM provider outage to verify gateway fallback).

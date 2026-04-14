

### Architecture Wiki · Developer Reference · v1.0

> **Stack:** LangGraph · LangChain · LangSmith · CrewAI · FastAPI · PostgreSQL (Docker)

* * *

📋 Table of Contents
--------------------

| # | Section |
| --- | --- |
| 1 | [System Overview](https://claude.ai/new?incognito#1-system-overview) |
| 2 | [Technology Stack](https://claude.ai/new?incognito#2-technology-stack) |
| 3 | [System Architecture](https://claude.ai/new?incognito#3-system-architecture) |
| 4 | [Agent Specifications](https://claude.ai/new?incognito#4-agent-specifications) |
| 5 | [Data Flows](https://claude.ai/new?incognito#5-data-flows) |
| 6 | [FastAPI Layer](https://claude.ai/new?incognito#6-fastapi-layer) |
| 7 | [PostgreSQL Schema (Docker)](https://claude.ai/new?incognito#7-postgresql-schema-docker) |
| 8 | [Project Structure](https://claude.ai/new?incognito#8-project-structure) |
| 9 | [Docker Setup](https://claude.ai/new?incognito#9-docker-setup) |
| 10 | [LangSmith Observability](https://claude.ai/new?incognito#10-langsmith-observability) |
| 11 | [Phased Roadmap](https://claude.ai/new?incognito#11-phased-roadmap) |
| 12 | [Environment Variables](https://claude.ai/new?incognito#12-environment-variables) |

* * *

1. System Overview
------------------

A **multi-agent AI pipeline** that accepts a student's quiz answers, academic marks, and parent income — then produces a fully personalized career roadmap through six coordinated autonomous agents.

### 🎯 Core Principles

| Principle | Description |
| --- | --- |
| **Goal-driven reasoning** | Each agent plans, decides, calls tools, and iterates — not just a single prompt |
| **Modular agents** | Self-contained Python modules with defined inputs/outputs — swap any agent independently |
| **State continuity** | LangGraph typed state graph flows context agent-to-agent without data loss |
| **Full observability** | LangSmith traces every agent call, tool use, and token spend at step level |
| **Deterministic first** | Agents 1–4 use pure Python logic. LLM only in Roadmap Agent narrative |

* * *

2. Technology Stack
-------------------

    ╔══════════════════════════════════════════════════════════════════╗
    ║                    TECHNOLOGY LAYERS                             ║
    ╠══════════════╦═══════════════════╦══════════════════════════════╣
    ║  Framework   ║  Technology       ║  Role                        ║
    ╠══════════════╬═══════════════════╬══════════════════════════════╣
    ║ Orchestration║ LangGraph         ║ State graph, routing, retry  ║
    ║ Chains/Tools ║ LangChain         ║ Tool wrappers, prompt chains ║
    ║ Observability║ LangSmith         ║ Tracing, evals, monitoring   ║
    ║ Multi-Agent  ║ CrewAI            ║ Agent roles, coordination    ║
    ║ API Layer    ║ FastAPI           ║ REST endpoints, validation   ║
    ║ Database     ║ PostgreSQL/Docker ║ All persistent data storage  ║
    ║ LLM          ║ Claude / GPT-4o   ║ Roadmap narrative only       ║
    ╚══════════════╩═══════════════════╩══════════════════════════════╝
    

### 📦 Python Dependencies

    # pyproject.toml
    [tool.poetry.dependencies]
    python           = "^3.11"
    langgraph        = "^0.2"
    langchain        = "^0.3"
    langchain-openai = "^0.2"
    langsmith        = "^0.1"
    crewai           = "^0.63"
    fastapi          = "^0.115"
    uvicorn          = "^0.30"
    asyncpg          = "^0.29"
    sqlalchemy       = "^2.0"
    alembic          = "^1.13"
    pydantic         = "^2.8"
    pydantic-settings= "^2.4"
    python-dotenv    = "^1.0"
    anthropic        = "^0.34"
    

* * *

3. System Architecture
----------------------

### 🗺️ High-Level Architecture

    graph TB
        subgraph CLIENT["🖥️ Client Layer"]
            FE["Frontend\nQuiz / Dashboard"]
        end
    
        subgraph API["⚡ FastAPI Layer"]
            EP1["POST /api/v1/orchestrate"]
            EP2["GET  /api/v1/roadmap/{id}"]
            EP3["GET  /api/v1/agents/status"]
        end
    
        subgraph ORCH["🧠 Orchestrator — LangGraph StateGraph"]
            OA["ADK Orchestrator Agent\nflow detection · routing · retry · merge"]
        end
    
        subgraph AGENTS["🤖 Agent Layer — CrewAI + LangChain"]
            AA["Agent 1\nAssessment\nAnalysis"]
            EA["Agent 2\nAcademic\nEligibility"]
            CA["Agent 3\nCareer\nMatching"]
            FA["Agent 4\nFinancial\nGuidance"]
            RA["Agent 5\nRoadmap\nGeneration"]
        end
    
        subgraph DATA["🗄️ Data Layer — PostgreSQL Docker"]
            DB[("PostgreSQL\nDocker Container")]
            Q1["quiz_answers"]
            Q2["student_profiles"]
            Q3["career_catalog"]
            Q4["roadmaps"]
        end
    
        subgraph OBS["📊 Observability — LangSmith"]
            LS["LangSmith\nTracing · Evals · Playground"]
        end
    
        FE -->|"quiz submit"| EP1
        FE -->|"fetch roadmap"| EP2
        EP1 --> OA
        OA --> AA
        OA --> EA
        OA --> CA
        OA --> FA
        OA --> RA
        AA & EA & CA & FA & RA --> DB
        DB --- Q1 & Q2 & Q3 & Q4
        OA -->|"traces"| LS
    
        style CLIENT fill:#EEEDFE,stroke:#7F77DD,color:#26215C
        style API fill:#E6F1FB,stroke:#378ADD,color:#042C53
        style ORCH fill:#FAEEDA,stroke:#BA7517,color:#412402
        style AGENTS fill:#E1F5EE,stroke:#1D9E75,color:#04342C
        style DATA fill:#FAECE7,stroke:#D85A30,color:#4A1B0C
        style OBS fill:#EAF3DE,stroke:#639922,color:#173404
    

* * *

### 🔗 LangGraph State Graph — Agent Routing

    flowchart LR
        START(["▶ START"])
        DET{"Detect\nFlow Type"}
        AS["Assessment\nAgent"]
        EL["Eligibility\nAgent"]
        CM["Career\nMatching"]
        FI["Financial\nAgent"]
        RM["Roadmap\nAgent"]
        END(["⏹ END"])
    
        START --> DET
    
        DET -->|"student flow"| AS
        DET -->|"parent flow"| EL
    
        AS -->|"RIASEC + profile"| CM
        EL -->|"eligible streams"| CM
        CM -->|"top careers"| FI
        FI -->|"funding options"| RM
        RM --> END
    
        style START fill:#7F77DD,color:#fff
        style END   fill:#1D9E75,color:#fff
        style DET   fill:#FAEEDA,stroke:#BA7517,color:#412402
        style AS    fill:#EEEDFE,stroke:#7F77DD,color:#26215C
        style EL    fill:#E6F1FB,stroke:#378ADD,color:#042C53
        style CM    fill:#E1F5EE,stroke:#1D9E75,color:#04342C
        style FI    fill:#FAECE7,stroke:#D85A30,color:#4A1B0C
        style RM    fill:#EAF3DE,stroke:#639922,color:#173404
    

* * *

### 🧩 Agent Hierarchy Tree

    Orchestrator Agent  (LangGraph StateGraph)
    │
    ├── 🔵 Assessment Agent      →  RIASEC · Quadrant · Strengths
    ├── 🟢 Eligibility Agent     →  Stream eligibility · Marks fitness
    ├── 🟣 Career Agent          →  Top careers · Scores · Signals  ← PostgreSQL pg_trgm
    ├── 🟠 Financial Agent       →  Affordability · Funding · Costs
    └── 🔴 Roadmap Agent         →  Narrative roadmap  ← LLM (Explainer ONLY)
    

* * *

4. Agent Specifications
-----------------------

* * *

### 🟡 Agent 0 — ADK Orchestrator

    ┌─────────────────────────────────────────────────────────┐
    │  ORCHESTRATOR AGENT                                     │
    │  Framework: LangGraph StateGraph + CrewAI Crew          │
    ├────────────────────────┬────────────────────────────────┤
    │  INPUTS                │  OUTPUTS                       │
    │  • Raw payload (dict)  │  • Final merged JSON payload   │
    │  • Student ID          │  • Roadmap narrative           │
    │  • Flow type flag      │  • Error / retry log           │
    ├────────────────────────┴────────────────────────────────┤
    │  RESPONSIBILITIES                                       │
    │  ✔ Detect flow type (student / parent)                  │
    │  ✔ Route to correct agent chain                         │
    │  ✔ Accumulate shared state context                      │
    │  ✔ Handle agent retries (max 2 per agent)               │
    │  ✔ Merge all agent outputs                              │
    │  ✔ Return final structured payload                      │
    └─────────────────────────────────────────────────────────┘
    

#### LangGraph State Schema

    # graph/state.py
    from typing import TypedDict, Literal
    from schemas.agent_outputs import (
        AssessmentResult, EligibilityResult,
        CareerResult, FinancialResult, RoadmapResult
    )
    
    class CareerGuidanceState(TypedDict):
        # ── Identity ──────────────────────────────────
        flow_type:       Literal["student", "parent"]
        student_id:      str
        # ── Raw inputs ────────────────────────────────
        quiz_answers:    dict
        marks:           dict
        parent_income:   float
        education_stage: str
        # ── Agent outputs (None until computed) ───────
        assessment_out:  AssessmentResult | None
        eligibility_out: EligibilityResult | None
        career_out:      CareerResult | None
        financial_out:   FinancialResult | None
        roadmap_out:     RoadmapResult | None
        # ── Control ───────────────────────────────────
        errors:          list[str]
        retries:         dict[str, int]
    

* * *

### 🔵 Agent 1 — Assessment Analysis Agent

    ┌─────────────────────────────────────────────────────────┐
    │  ASSESSMENT AGENT                                       │
    │  Mode: Deterministic · No LLM · Pure Python             │
    ├────────────────────────┬────────────────────────────────┤
    │  INPUTS                │  OUTPUTS                       │
    │  • Quiz answers (dict) │  • RIASEC code  (e.g. "ISA")  │
    │  • Domain score map    │  • Quadrant label              │
    │                        │  • Strengths summary dict      │
    ├────────────────────────┴────────────────────────────────┤
    │  LOGIC                                                  │
    │  1. Map quiz answers to 6 RIASEC dimensions             │
    │  2. Apply weighted scoring per dimension                │
    │  3. Sort dimensions → top 3 = RIASEC code               │
    │  4. Assign quadrant from code lookup table              │
    │  5. Extract top strengths per domain                    │
    └─────────────────────────────────────────────────────────┘
    

#### RIASEC Scoring Flow

    flowchart LR
        QA["Quiz\nAnswers"] --> WS["Weighted\nScoring\n6 dimensions"]
        WS --> SORT["Sort\nDimensions"]
        SORT --> CODE["RIASEC\nCode\n(top 3)"]
        CODE --> QUAD["Quadrant\nAssignment"]
        CODE --> STR["Strengths\nSummary"]
    
        style QA   fill:#EEEDFE,stroke:#7F77DD,color:#26215C
        style CODE fill:#7F77DD,color:#fff
        style QUAD fill:#E1F5EE,stroke:#1D9E75,color:#04342C
        style STR  fill:#E1F5EE,stroke:#1D9E75,color:#04342C
    

    # agents/assessment_agent.py
    class AssessmentAgent(BaseAgent):
        name = "assessment_agent"
    
        async def run(self, state: CareerGuidanceState) -> CareerGuidanceState:
            scores = self._compute_riasec(state["quiz_answers"])
            riasec_code = self._top3_code(scores)
            quadrant = QUADRANT_MAP[riasec_code[:2]]
            strengths = self._extract_strengths(scores)
    
            state["assessment_out"] = AssessmentResult(
                riasec_code=riasec_code,
                quadrant=quadrant,
                strengths=strengths,
                raw_scores=scores
            )
            return state
    

* * *

### 🟢 Agent 2 — Academic Eligibility Agent

    ┌─────────────────────────────────────────────────────────┐
    │  ELIGIBILITY AGENT                                      │
    │  Mode: Deterministic · Rule engine · No LLM             │
    ├────────────────────────┬────────────────────────────────┤
    │  INPUTS                │  OUTPUTS                       │
    │  • Subject marks (dict)│  • Eligible streams list       │
    │  • Education stage     │  • Marks fitness score (0–100) │
    │                        │  • Career blocklist            │
    ├────────────────────────┴────────────────────────────────┤
    │  LOGIC                                                  │
    │  1. Load stream eligibility rules from DB               │
    │  2. Compare marks against minimum thresholds            │
    │  3. Score each subject (gap analysis)                   │
    │  4. Determine eligible streams                          │
    │  5. Block careers requiring failed subjects             │
    └─────────────────────────────────────────────────────────┘
    

    flowchart TD
        MK["Subject Marks"] --> COMP["Compare vs\nThresholds\n(DB rules)"]
        COMP -->|"pass"| ES["Eligible\nStreams"]
        COMP -->|"fail"| BL["Career\nBlocklist"]
        ES --> FIT["Marks Fitness\nScore 0–100"]
    
        style MK   fill:#E6F1FB,stroke:#378ADD,color:#042C53
        style ES   fill:#EAF3DE,stroke:#639922,color:#173404
        style BL   fill:#FCEBEB,stroke:#E24B4A,color:#501313
        style FIT  fill:#E1F5EE,stroke:#1D9E75,color:#04342C
    

* * *

### 🟣 Agent 3 — Career Matching Agent

    ┌─────────────────────────────────────────────────────────┐
    │  CAREER MATCHING AGENT                                  │
    │  Mode: Hybrid — PostgreSQL full-text + Rule scoring     │
    ├────────────────────────┬────────────────────────────────┤
    │  INPUTS                │  OUTPUTS                       │
    │  • Student profile     │  • Top-10 career list          │
    │  • RIASEC code         │  • Match scores per career     │
    │  • Domain scores       │  • Reasoning signals dict      │
    │  • Eligible streams    │                                │
    ├────────────────────────┴────────────────────────────────┤
    │  LOGIC                                                  │
    │  1. Query career_catalog via pg_trgm similarity         │
    │  2. Apply RIASEC affinity weights from DB               │
    │  3. Compute deterministic rule score                    │
    │  4. Merge: final = 0.6×rule + 0.4×similarity           │
    │  5. Filter blocklisted careers                          │
    │  6. Return top-N ranked results                         │
    └─────────────────────────────────────────────────────────┘
    

#### Career Scoring Flow

    flowchart LR
        PRF["Student\nProfile"] --> PG["PostgreSQL\npg_trgm query"]
        PG --> SIM["Similarity\nScore"]
        PRF --> RS["Rule-based\nScore"]
        SIM --> MERGE["Score Merge\n0.6×rule + 0.4×sim"]
        RS  --> MERGE
        MERGE --> FILTER["Filter\nBlocklist"]
        FILTER --> RANK["Top-10\nRanked Careers"]
    
        style PRF    fill:#EEEDFE,stroke:#7F77DD,color:#26215C
        style PG     fill:#FAECE7,stroke:#D85A30,color:#4A1B0C
        style MERGE  fill:#FAEEDA,stroke:#BA7517,color:#412402
        style RANK   fill:#E1F5EE,stroke:#1D9E75,color:#04342C
    

    -- tools/career_query.sql
    SELECT
        c.career_id,
        c.career_name,
        c.riasec_affinity,
        c.required_streams,
        similarity(c.riasec_affinity, $1)       AS riasec_sim,
        c.avg_salary,
        c.education_years
    FROM career_catalog c
    WHERE
        c.required_stream = ANY($2::text[])     -- eligible streams
        AND c.career_id   != ALL($3::int[])     -- blocklist
    ORDER BY riasec_sim DESC
    LIMIT 20;
    

* * *

### 🟠 Agent 4 — Financial Guidance Agent

    ┌─────────────────────────────────────────────────────────┐
    │  FINANCIAL AGENT                                        │
    │  Mode: Deterministic · Cost tables from PostgreSQL      │
    ├────────────────────────┬────────────────────────────────┤
    │  INPUTS                │  OUTPUTS                       │
    │  • Parent income       │  • Affordability band label    │
    │  • Top career choice   │  • Funding options list        │
    │  • Education duration  │  • Cost breakdown (per year)   │
    ├────────────────────────┴────────────────────────────────┤
    │  LOGIC                                                  │
    │  1. Look up career cost band from DB                    │
    │  2. Classify family into affordability tier             │
    │  3. Compare govt vs private institution costs           │
    │  4. Query scholarship table for eligibility             │
    │  5. Add loan options if income < threshold              │
    │  6. Build cost breakdown object                         │
    └─────────────────────────────────────────────────────────┘
    

    flowchart TD
        IN["Income +\nCareer Choice"] --> TIER["Affordability\nTier\nClassification"]
        TIER --> COST["Cost Band\nLookup\n(PostgreSQL)"]
        COST --> GOVPRI{"Govt vs\nPrivate\nComparison"}
        GOVPRI --> SCHOL["Scholarship\nQuery"]
        GOVPRI --> LOAN["Loan\nEligibility\nCheck"]
        SCHOL & LOAN --> OUT["Funding Options\n+ Cost Breakdown"]
    
        style IN   fill:#FAECE7,stroke:#D85A30,color:#4A1B0C
        style TIER fill:#FAEEDA,stroke:#BA7517,color:#412402
        style OUT  fill:#E1F5EE,stroke:#1D9E75,color:#04342C
    

* * *

### 🔴 Agent 5 — Roadmap Generation Agent

    ┌─────────────────────────────────────────────────────────┐
    │  ROADMAP AGENT                                          │
    │  Mode: LLM narrative + Jinja2 templates                 │
    ├────────────────────────┬────────────────────────────────┤
    │  INPUTS                │  OUTPUTS                       │
    │  • All prior outputs   │  • Step-by-step narrative      │
    │  • Student name/stage  │  • Personalized guidance text  │
    │                        │  • Dashboard-ready JSON        │
    ├────────────────────────┴────────────────────────────────┤
    │  ⚠️  CRITICAL RULE                                       │
    │  This agent NEVER decides careers.                      │
    │  It ONLY explains what prior agents determined.         │
    │  No scoring. No filtering. READ + WRITE only.           │
    └─────────────────────────────────────────────────────────┘
    

    flowchart LR
        A1["Assessment\nOutput"] --> AGG
        A2["Eligibility\nOutput"] --> AGG
        A3["Career\nOutput"] --> AGG
        A4["Financial\nOutput"] --> AGG
        AGG["Aggregate\nAll Outputs"] --> TMPL["Jinja2\nTemplate\nRender"]
        TMPL --> LLM["LLM\nPersonalization\n(optional)"]
        LLM --> JSON["Structured\nDashboard JSON\n+ Narrative"]
    
        style AGG  fill:#FAEEDA,stroke:#BA7517,color:#412402
        style LLM  fill:#EEEDFE,stroke:#7F77DD,color:#26215C
        style JSON fill:#E1F5EE,stroke:#1D9E75,color:#04342C
    

* * *

5. Data Flows
-------------

### 🎓 Student Flow (Quiz-based)

    sequenceDiagram
        actor Student
        participant FE as Frontend
        participant API as FastAPI
        participant DB as PostgreSQL
        participant ORC as Orchestrator
        participant ASS as Assessment Agent
        participant CAR as Career Agent
        participant FIN as Financial Agent
        participant RMP as Roadmap Agent
        participant LS as LangSmith
    
        Student->>FE: Submit quiz answers
        FE->>API: POST /api/v1/orchestrate
        API->>DB: Store quiz_answers
        API->>ORC: Trigger pipeline (student flow)
        ORC->>LS: Start trace span
    
        ORC->>ASS: Run(quiz_answers, domain_scores)
        ASS-->>ORC: RIASEC code, quadrant, strengths
    
        ORC->>CAR: Run(profile, RIASEC, eligible_streams)
        CAR->>DB: Query career_catalog (pg_trgm)
        DB-->>CAR: Candidate careers
        CAR-->>ORC: Top-10 careers + match scores
    
        ORC->>FIN: Run(income, top_career, duration)
        FIN->>DB: Query scholarships, cost_bands
        DB-->>FIN: Funding data
        FIN-->>ORC: Affordability + funding options
    
        ORC->>RMP: Run(all_outputs)
        RMP-->>ORC: Roadmap narrative + JSON
    
        ORC->>DB: Store roadmap (roadmaps table)
        ORC->>LS: End trace span
        ORC-->>API: Final payload
        API-->>FE: 200 OK + roadmap JSON
        FE-->>Student: Dashboard renders
    

* * *

### 👨‍👩‍👦 Parent Flow (Marks + Income)

    sequenceDiagram
        actor Parent
        participant FE as Frontend
        participant API as FastAPI
        participant DB as PostgreSQL
        participant ORC as Orchestrator
        participant ELG as Eligibility Agent
        participant CAR as Career Agent
        participant FIN as Financial Agent
        participant RMP as Roadmap Agent
    
        Parent->>FE: Submit marks + income
        FE->>API: POST /api/v1/orchestrate
        API->>DB: Store student_profiles
        API->>ORC: Trigger pipeline (parent flow)
    
        ORC->>ELG: Run(subject_marks, education_stage)
        ELG->>DB: Load stream_rules
        DB-->>ELG: Eligibility rules
        ELG-->>ORC: Eligible streams + marks fitness
    
        ORC->>CAR: Run(eligible_streams, marks_fitness)
        CAR->>DB: Query career_catalog
        CAR-->>ORC: Top careers
    
        ORC->>FIN: Run(parent_income, top_career)
        FIN->>DB: Query cost_bands, scholarships
        FIN-->>ORC: Funding breakdown
    
        ORC->>RMP: Run(all_outputs)
        RMP-->>ORC: Roadmap narrative
    
        ORC->>DB: Store roadmap
        ORC-->>API: Final payload
        API-->>FE: 200 OK
        FE-->>Parent: Dashboard renders
    

* * *

6. FastAPI Layer
----------------

### 🔌 API Endpoints

    ┌────────────────────────────────────────────────────────────────────┐
    │  FASTAPI ROUTES                                                    │
    ├──────────────────────┬────────┬───────────────────────────────────┤
    │  Endpoint            │ Method │ Description                       │
    ├──────────────────────┼────────┼───────────────────────────────────┤
    │ /api/v1/orchestrate  │ POST   │ Main entry — triggers full pipeline│
    │ /api/v1/roadmap/{id} │ GET    │ Fetch cached roadmap              │
    │ /api/v1/careers      │ GET    │ Browse career catalog             │
    │ /api/v1/agents/status│ GET    │ Health check all agents           │
    │ /api/v1/quiz/submit  │ POST   │ Store quiz answers                │
    │ /docs                │ GET    │ Swagger UI (auto-generated)       │
    └──────────────────────┴────────┴───────────────────────────────────┘
    

### FastAPI App Structure

    # api/main.py
    from fastapi import FastAPI
    from fastapi.middleware.cors import CORSMiddleware
    from contextlib import asynccontextmanager
    from api.routes import router
    from config.settings import settings
    from graph.graph_builder import build_graph
    
    @asynccontextmanager
    async def lifespan(app: FastAPI):
        app.state.graph = build_graph()          # Build LangGraph on startup
        app.state.db_pool = await create_pool()  # Async PG connection pool
        yield
        await app.state.db_pool.close()
    
    app = FastAPI(
        title="AI Career Guidance API",
        version="1.0.0",
        lifespan=lifespan
    )
    app.add_middleware(CORSMiddleware, allow_origins=["*"])
    app.include_router(router, prefix="/api/v1")
    

### Request / Response Contracts

    # schemas/api_contracts.py
    from pydantic import BaseModel, Field
    
    class OrchestrateRequest(BaseModel):
        student_id:      str
        flow_type:       Literal["student", "parent"]
        quiz_answers:    dict[str, int]   | None = None
        marks:           dict[str, float] | None = None
        parent_income:   float            | None = None
        education_stage: str              = "grade_10"
    
    class OrchestrateResponse(BaseModel):
        student_id:    str
        status:        Literal["success", "partial", "failed"]
        roadmap:       RoadmapResult
        top_careers:   list[CareerMatch]
        funding:       FinancialResult
        trace_url:     str | None         # LangSmith trace link
        processing_ms: int
    
    # POST /api/v1/orchestrate
    @router.post("/orchestrate", response_model=OrchestrateResponse)
    async def orchestrate(req: OrchestrateRequest, request: Request):
        graph = request.app.state.graph
        initial_state = CareerGuidanceState(
            flow_type    = req.flow_type,
            student_id   = req.student_id,
            quiz_answers = req.quiz_answers or {},
            marks        = req.marks or {},
            parent_income= req.parent_income or 0.0,
            **_empty_agent_outputs()
        )
        result = await graph.ainvoke(initial_state)
        return build_response(result)
    

* * *

7. PostgreSQL Schema (Docker)
-----------------------------

### 📐 Entity Relationship

    erDiagram
        STUDENTS {
            uuid student_id PK
            varchar name
            varchar education_stage
            timestamp created_at
        }
        QUIZ_ANSWERS {
            uuid answer_id PK
            uuid student_id FK
            jsonb answers
            jsonb domain_scores
            timestamp submitted_at
        }
        STUDENT_PROFILES {
            uuid profile_id PK
            uuid student_id FK
            jsonb marks
            float parent_income
            timestamp created_at
        }
        CAREER_CATALOG {
            int career_id PK
            varchar career_name
            varchar riasec_affinity
            text[] required_streams
            int[] required_subjects
            float avg_salary
            int education_years
            text description
        }
        SCHOLARSHIPS {
            int scholarship_id PK
            varchar name
            float max_income
            float amount
            text[] eligible_streams
        }
        COST_BANDS {
            int cost_id PK
            varchar career_name
            varchar institution_type
            float annual_cost_govt
            float annual_cost_private
        }
        STREAM_RULES {
            int rule_id PK
            varchar stream_name
            varchar subject_code
            float min_marks
            varchar education_stage
        }
        ROADMAPS {
            uuid roadmap_id PK
            uuid student_id FK
            jsonb full_payload
            text narrative
            timestamp generated_at
            int version
        }
    
        STUDENTS        ||--o{ QUIZ_ANSWERS      : "submits"
        STUDENTS        ||--o{ STUDENT_PROFILES  : "has"
        STUDENTS        ||--o{ ROADMAPS          : "receives"
    

### SQL — Init Script

    -- docker/init.sql
    
    CREATE EXTENSION IF NOT EXISTS pg_trgm;   -- For career similarity search
    
    CREATE TABLE students (
        student_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
        name            VARCHAR(255) NOT NULL,
        education_stage VARCHAR(50)  NOT NULL DEFAULT 'grade_10',
        created_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW()
    );
    
    CREATE TABLE quiz_answers (
        answer_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
        student_id      UUID NOT NULL REFERENCES students(student_id),
        answers         JSONB NOT NULL,
        domain_scores   JSONB,
        submitted_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
    );
    
    CREATE TABLE student_profiles (
        profile_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
        student_id      UUID NOT NULL REFERENCES students(student_id),
        marks           JSONB NOT NULL,
        parent_income   NUMERIC(12,2),
        created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
    );
    
    CREATE TABLE career_catalog (
        career_id       SERIAL PRIMARY KEY,
        career_name     VARCHAR(255) NOT NULL,
        riasec_affinity VARCHAR(6)   NOT NULL,   -- e.g. 'ISA'
        required_streams TEXT[]      NOT NULL,
        avg_salary      NUMERIC(12,2),
        education_years INT          NOT NULL DEFAULT 4,
        description     TEXT
    );
    
    -- pg_trgm index for career similarity search
    CREATE INDEX idx_career_riasec ON career_catalog
        USING gin (riasec_affinity gin_trgm_ops);
    
    CREATE TABLE scholarships (
        scholarship_id  SERIAL PRIMARY KEY,
        name            VARCHAR(255) NOT NULL,
        max_income      NUMERIC(12,2),
        amount          NUMERIC(12,2),
        eligible_streams TEXT[]
    );
    
    CREATE TABLE cost_bands (
        cost_id             SERIAL PRIMARY KEY,
        career_name         VARCHAR(255) NOT NULL,
        institution_type    VARCHAR(50)  NOT NULL,  -- 'govt' | 'private'
        annual_cost         NUMERIC(12,2) NOT NULL
    );
    
    CREATE TABLE stream_rules (
        rule_id         SERIAL PRIMARY KEY,
        stream_name     VARCHAR(100) NOT NULL,
        subject_code    VARCHAR(20)  NOT NULL,
        min_marks       NUMERIC(5,2) NOT NULL,
        education_stage VARCHAR(50)  NOT NULL
    );
    
    CREATE TABLE roadmaps (
        roadmap_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
        student_id      UUID NOT NULL REFERENCES students(student_id),
        full_payload    JSONB NOT NULL,
        narrative       TEXT,
        generated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
        version         INT NOT NULL DEFAULT 1
    );
    
    -- Indexes
    CREATE INDEX idx_quiz_student    ON quiz_answers(student_id);
    CREATE INDEX idx_profile_student ON student_profiles(student_id);
    CREATE INDEX idx_roadmap_student ON roadmaps(student_id);
    

* * *

8. Project Structure
--------------------

    career-guidance-agents/
    │
    ├── 📁 agents/
    │   ├── base_agent.py          # BaseAgent: run(), retry, error handling
    │   ├── orchestrator.py        # ADK Orchestrator — routes & merges
    │   ├── assessment_agent.py    # RIASEC scoring, quadrant assignment
    │   ├── eligibility_agent.py   # Stream rule engine, marks fitness
    │   ├── career_agent.py        # PostgreSQL pg_trgm + hybrid scoring
    │   ├── financial_agent.py     # Cost, scholarship, loan logic
    │   └── roadmap_agent.py       # Jinja2 + optional LLM narrative
    │
    ├── 📁 graph/
    │   ├── state.py               # CareerGuidanceState TypedDict
    │   ├── graph_builder.py       # LangGraph StateGraph construction
    │   ├── edges.py               # Conditional edge functions
    │   └── checkpointer.py        # Postgres-backed LangGraph checkpointer
    │
    ├── 📁 tools/
    │   ├── riasec_scorer.py       # RIASEC weighted scoring logic
    │   ├── career_query.py        # PostgreSQL career catalog queries
    │   ├── scholarship_lookup.py  # Scholarship eligibility queries
    │   ├── cost_estimator.py      # Education cost calculation
    │   └── stream_rules.py        # Stream eligibility rule loader
    │
    ├── 📁 api/
    │   ├── main.py                # FastAPI app, lifespan, middleware
    │   ├── routes.py              # All endpoint definitions
    │   ├── dependencies.py        # DB pool, graph injection
    │   └── middleware.py          # Logging, timing, CORS
    │
    ├── 📁 schemas/
    │   ├── agent_outputs.py       # Pydantic output models (per agent)
    │   ├── api_contracts.py       # Request/response models
    │   └── db_models.py           # SQLAlchemy ORM models
    │
    ├── 📁 db/
    │   ├── connection.py          # asyncpg pool setup
    │   ├── repositories/
    │   │   ├── student_repo.py
    │   │   ├── career_repo.py
    │   │   └── roadmap_repo.py
    │   └── migrations/            # Alembic migration scripts
    │
    ├── 📁 prompts/
    │   ├── roadmap_template.jinja2
    │   └── career_narrative.jinja2
    │
    ├── 📁 config/
    │   ├── settings.py            # Pydantic Settings from .env
    │   └── langsmith_config.py    # LangSmith project setup
    │
    ├── 📁 docker/
    │   ├── docker-compose.yml     # Full stack compose
    │   ├── Dockerfile             # FastAPI app image
    │   └── init.sql               # DB init script (auto-run on first start)
    │
    ├── 📁 evals/
    │   ├── datasets/              # LangSmith eval datasets (JSON)
    │   ├── evaluators.py          # Custom evaluator functions
    │   └── run_evals.py           # Eval runner script
    │
    ├── 📁 tests/
    │   ├── unit/                  # Per-agent unit tests
    │   └── integration/           # End-to-end flow tests
    │
    ├── pyproject.toml
    ├── .env.example
    └── README.md
    

* * *

9. Docker Setup
---------------

### 🐳 docker-compose.yml

    # docker/docker-compose.yml
    version: "3.9"
    
    services:
    
      postgres:
        image: postgres:16-alpine
        container_name: career_postgres
        environment:
          POSTGRES_USER:     ${POSTGRES_USER:-admin}
          POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-secret}
          POSTGRES_DB:       ${POSTGRES_DB:-career_db}
        volumes:
          - postgres_data:/var/lib/postgresql/data
          - ./docker/init.sql:/docker-entrypoint-initdb.d/init.sql
        ports:
          - "5432:5432"
        healthcheck:
          test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-admin}"]
          interval: 5s
          timeout: 5s
          retries: 5
    
      api:
        build:
          context: ..
          dockerfile: docker/Dockerfile
        container_name: career_api
        environment:
          DATABASE_URL:             postgresql+asyncpg://admin:secret@postgres:5432/career_db
          LANGCHAIN_TRACING_V2:     "true"
          LANGCHAIN_API_KEY:        ${LANGCHAIN_API_KEY}
          LANGCHAIN_PROJECT:        career-guidance-agents
          ANTHROPIC_API_KEY:        ${ANTHROPIC_API_KEY}
        ports:
          - "8000:8000"
        depends_on:
          postgres:
            condition: service_healthy
        volumes:
          - ../:/app
        command: uvicorn api.main:app --host 0.0.0.0 --port 8000 --reload
    
      pgadmin:
        image: dpage/pgadmin4:latest
        container_name: career_pgadmin
        environment:
          PGADMIN_DEFAULT_EMAIL:    admin@local.dev
          PGADMIN_DEFAULT_PASSWORD: admin
        ports:
          - "5050:80"
        depends_on:
          - postgres
    
    volumes:
      postgres_data:
    

### Dockerfile

    # docker/Dockerfile
    FROM python:3.11-slim
    
    WORKDIR /app
    
    RUN pip install poetry==1.8.0
    COPY pyproject.toml poetry.lock ./
    RUN poetry config virtualenvs.create false \
     && poetry install --no-dev --no-interaction
    
    COPY . .
    
    EXPOSE 8000
    CMD ["uvicorn", "api.main:app", "--host", "0.0.0.0", "--port", "8000"]
    

### 🚀 Quick Start Commands

    # Clone and setup
    git clone https://github.com/your-org/career-guidance-agents
    cd career-guidance-agents
    cp .env.example .env             # Fill in API keys
    
    # Start all services
    docker compose -f docker/docker-compose.yml up -d
    
    # Check services
    docker compose ps
    docker compose logs api -f
    
    # Run DB migrations
    docker exec career_api alembic upgrade head
    
    # Access
    # API:       http://localhost:8000
    # Swagger:   http://localhost:8000/docs
    # PGAdmin:   http://localhost:5050
    
    # Run tests
    docker exec career_api pytest tests/ -v
    
    # Tear down
    docker compose down -v
    

* * *

10. LangSmith Observability
---------------------------

### 📊 Tracing Architecture

    flowchart TD
        ORC["Orchestrator\n(root trace)"]
        ORC -->|"child span"| ASS["Assessment\nAgent span"]
        ORC -->|"child span"| ELG["Eligibility\nAgent span"]
        ORC -->|"child span"| CAR["Career Agent\nspan"]
        CAR -->|"nested span"| PGQ["PostgreSQL\nQuery span"]
        ORC -->|"child span"| FIN["Financial\nAgent span"]
        ORC -->|"child span"| RMP["Roadmap Agent\nspan"]
        RMP -->|"nested span"| LLM["LLM call\nspan"]
    
        style ORC fill:#FAEEDA,stroke:#BA7517,color:#412402
        style PGQ fill:#FAECE7,stroke:#D85A30,color:#4A1B0C
        style LLM fill:#EEEDFE,stroke:#7F77DD,color:#26215C
    

### LangSmith Setup

    # config/langsmith_config.py
    import os
    from langsmith import Client
    
    def configure_langsmith():
        os.environ["LANGCHAIN_TRACING_V2"]  = "true"
        os.environ["LANGCHAIN_API_KEY"]     = os.getenv("LANGCHAIN_API_KEY")
        os.environ["LANGCHAIN_PROJECT"]     = "career-guidance-agents"
        return Client()
    
    # Usage in agents — automatic via @traceable decorator
    from langsmith import traceable
    
    @traceable(name="assessment_agent", run_type="chain")
    async def run_assessment(quiz_answers: dict, domain_scores: dict) -> dict:
        ...
    

### Evaluation Targets

| Agent | Eval Metric | Dataset |
| --- | --- | --- |
| Assessment Agent | RIASEC accuracy (vs human labels) | `evals/datasets/riasec_gold.json` |
| Eligibility Agent | Stream eligibility F1 score | `evals/datasets/eligibility_gold.json` |
| Career Agent | Top-5 career precision@k | `evals/datasets/career_gold.json` |
| Financial Agent | Affordability tier accuracy | `evals/datasets/financial_gold.json` |
| Roadmap Agent | Fluency + factual consistency | `evals/datasets/roadmap_gold.json` |

### Performance Targets

    ┌──────────────────────┬───────────────┬──────────────────┐
    │  Component           │  P50 Target   │  P95 Target      │
    ├──────────────────────┼───────────────┼──────────────────┤
    │  Assessment Agent    │  < 50ms       │  < 100ms         │
    │  Eligibility Agent   │  < 80ms       │  < 150ms         │
    │  Career Agent (PG)   │  < 150ms      │  < 300ms         │
    │  Financial Agent     │  < 80ms       │  < 150ms         │
    │  Roadmap Agent (LLM) │  < 1,500ms    │  < 3,000ms       │
    │  FULL PIPELINE       │  < 2,500ms    │  < 5,000ms       │
    └──────────────────────┴───────────────┴──────────────────┘
    

* * *

11. Phased Roadmap
------------------

    gantt
        title  Development Phases
        dateFormat  YYYY-MM-DD
        section Phase 1 — Foundation
        State schema & LangGraph graph       :p1a, 2025-01-01, 5d
        BaseAgent + retry logic              :p1b, after p1a, 3d
        Assessment + Eligibility agents      :p1c, after p1b, 5d
        Financial agent                      :p1d, after p1c, 4d
        FastAPI skeleton + routes            :p1e, after p1b, 5d
    
        section Phase 2 — PostgreSQL + Career Agent
        Docker Compose + init.sql            :p2a, after p1e, 2d
        DB repos + asyncpg pool              :p2b, after p2a, 4d
        Career Agent pg_trgm query           :p2c, after p2b, 5d
        Hybrid scoring logic                 :p2d, after p2c, 3d
    
        section Phase 3 — LLM Narrative
        Jinja2 roadmap templates             :p3a, after p2d, 3d
        Roadmap Agent LLM integration        :p3b, after p3a, 4d
        Dashboard JSON payload               :p3c, after p3b, 3d
    
        section Phase 4 — Observability
        LangSmith tracing all agents         :p4a, after p3c, 3d
        Eval datasets + evaluators           :p4b, after p4a, 5d
        Latency dashboards                   :p4c, after p4b, 2d
    
        section Phase 5 — CrewAI Layer
        CrewAI agent roles + backstory       :p5a, after p4c, 4d
        Parallel task delegation             :p5b, after p5a, 4d
        Full integration tests               :p5c, after p5b, 3d
    

### Phase Checklist

#### ✅ Phase 1 — Foundation

*   [ ] `graph/state.py` — CareerGuidanceState TypedDict
*   [ ] `graph/graph_builder.py` — LangGraph StateGraph with conditional edges
*   [ ] `agents/base_agent.py` — BaseAgent with `run()` + retry logic
*   [ ] `agents/assessment_agent.py` — RIASEC weighted scorer
*   [ ] `agents/eligibility_agent.py` — Stream rule engine
*   [ ] `agents/financial_agent.py` — Cost + funding logic
*   [ ] `agents/roadmap_agent.py` — Jinja2 template render (no LLM yet)
*   [ ] `api/main.py` + `api/routes.py` — FastAPI skeleton
*   [ ] `schemas/agent_outputs.py` — Pydantic output models
*   [ ] `config/langsmith_config.py` — LangSmith tracer setup

#### ✅ Phase 2 — PostgreSQL + Career Agent

*   [ ] `docker/docker-compose.yml` — PostgreSQL + PGAdmin
*   [ ] `docker/init.sql` — Schema + pg_trgm extension
*   [ ] `db/connection.py` — asyncpg pool
*   [ ] `db/repositories/` — student, career, roadmap repos
*   [ ] `agents/career_agent.py` — pg_trgm query + hybrid scoring
*   [ ] `tools/career_query.py` — parameterized SQL queries

#### ✅ Phase 3 — LLM Narrative

*   [ ] `prompts/roadmap_template.jinja2` — roadmap template
*   [ ] Update `roadmap_agent.py` — add LLM call for personalization
*   [ ] Build dashboard-ready JSON payload structure
*   [ ] Connect roadmap output → `roadmaps` table

#### ✅ Phase 4 — Observability

*   [ ] `@traceable` decorators on all agent `run()` methods
*   [ ] `evals/datasets/` — gold dataset per agent
*   [ ] `evals/evaluators.py` — custom evaluator functions
*   [ ] Prometheus metrics endpoint `/metrics`

#### ✅ Phase 5 — CrewAI

*   [ ] Define CrewAI `Agent` objects with roles + backstory
*   [ ] Define `Task` objects per agent
*   [ ] Build `Crew` with `Process.hierarchical`
*   [ ] Wire CrewAI Crew inside LangGraph Orchestrator node
*   [ ] Full integration test suite

* * *

12. Environment Variables
-------------------------

    # .env.example
    
    # ── PostgreSQL ─────────────────────────────────────────────
    DATABASE_URL=postgresql+asyncpg://admin:secret@localhost:5432/career_db
    POSTGRES_USER=admin
    POSTGRES_PASSWORD=secret
    POSTGRES_DB=career_db
    
    # ── LangSmith ──────────────────────────────────────────────
    LANGCHAIN_TRACING_V2=true
    LANGCHAIN_API_KEY=lsv2_pt_...
    LANGCHAIN_PROJECT=career-guidance-agents
    LANGCHAIN_ENDPOINT=https://api.smith.langchain.com
    
    # ── LLM (Roadmap Agent only) ───────────────────────────────
    ANTHROPIC_API_KEY=sk-ant-api03-...
    # or
    OPENAI_API_KEY=sk-...
    LLM_MODEL=claude-sonnet-4-20250514
    
    # ── FastAPI ────────────────────────────────────────────────
    API_HOST=0.0.0.0
    API_PORT=8000
    API_DEBUG=true
    SECRET_KEY=change-me-in-production
    
    # ── Agent Config ───────────────────────────────────────────
    MAX_RETRIES_PER_AGENT=2
    CAREER_TOP_N=10
    PIPELINE_TIMEOUT_SECONDS=30
    

* * *

⚠️ Key Rules Summary
--------------------

| Rule | Agent | Enforcement |
| --- | --- | --- |
| Never decide careers | Roadmap Agent | Code review gate |
| Deterministic only (Phase 1–4) | Agents 1, 2, 4 | No LLM imports |
| Read DB → don't write | Career, Eligibility | Repos are read-only |
| Max 2 retries per agent | All | BaseAgent enforced |
| All outputs are Pydantic models | All | Type validation at graph edges |
| Trace every agent call | All | `@traceable` required |

* * *

_AI Career Guidance System — Architecture Wiki v1.0_ _LangGraph · LangChain · LangSmith · CrewAI · FastAPI · PostgreSQL Docker_
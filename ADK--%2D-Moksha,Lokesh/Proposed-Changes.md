Multi-Agent Career Guidance System
==================================

Build a multi-agent orchestration system for CareerG1 that supports two distinct flows:
1.  **Student Flow** — Quiz answers → Assessment → Career Matching → Roadmap → Dashboard
2.  **Parent Flow** — Marks + Income → Eligibility → Financial → Roadmap → Dashboard
Each "agent" is a pure-Python module (no external AI calls for now) with deterministic, template-based logic. The **Orchestrator** detects the flow type and chains the appropriate agents, accumulating context at each step.

* * *

Proposed Changes
----------------

### Agent System — Backend Core

Create a new `backend/app/agents/` package containing all agent logic.

#### [NEW] 

__init__.py

Empty package init.

#### [NEW] 

assessment.py

*   Input: raw quiz answers (RIASEC scores)
*   Logic: compute top-3 RIASEC code, map to quadrant (Analytical Thinker, Creative Visionary, etc.), compute domain scores (TC, ED, etc.)
*   Output: `{ riasec_code, quadrant, domain_scores }`

#### [NEW] 

career_matching.py

*   Input: assessment output (riasec_code, quadrant, domain_scores)
*   Logic: look up career templates by RIASEC code, rank by domain score overlap, return top career + confidence 0-1
*   Output: `{ top_career, confidence }`

#### [NEW] 

eligibility.py

*   Input: subject marks (biology, science, math, etc.)
*   Logic: identify strongest subject, map to eligible streams (e.g. Biology Strong → Healthcare, Life Sciences)
*   Output: `{ eligible_streams, marks_strength }`

#### [NEW] 

financial.py

*   Input: parent_income
*   Logic: classify into budget bands, output affordability guidance
*   Output: `{ affordability, estimated_budget_band }`

#### [NEW] 

roadmap.py

*   Input: career title + enrichment context from prior agents
*   Logic: load matching career template from `career_templates.json`, merge with fit_reason / financial_note, produce final roadmap
*   Output: `{ career_title, recommended_stream, degree, duration_years, skills_to_learn, fit_reason, financial_note?, confidence? }`

#### [NEW] 

orchestrator.py

*   Detect flow type (
    
    student or `parent`) from the incoming payload
*   **Student flow**: Assessment → Career Matching → Roadmap
*   **Parent flow**: Eligibility → Financial → Roadmap
*   Accumulate each agent's output in a shared context dict
*   Return final roadmap to the caller

#### [NEW] 

career_templates.json

Static JSON file containing ~10 career templates, each with career, stream, degree, duration_years, skills, entrance_exams, and associated RIASEC codes.

* * *

### API Endpoints

#### [NEW] 

orchestrator.py

Two new endpoints:
*   `POST /orchestrator/student` — accepts quiz answers, runs student flow, returns roadmap
*   `POST /orchestrator/parent` — accepts marks + income, runs parent flow, returns roadmap

#### [MODIFY] 

main.py

*   Register the new `orchestrator` router

* * *

### Schemas

#### [NEW] 

orchestrator.py

Pydantic models:
*   `StudentQuizRequest` — student_id, quiz answers (R, I, A, S, E, C scores)
*   `ParentMarksRequest` — student_id, subject marks, parent_income
*   `RoadmapResponse` — career_title, recommended_stream, degree, duration_years, skills_to_learn, fit_reason, confidence, financial_note (optional)

* * *

### Frontend — Student Flow

#### [MODIFY] 

DashboardPage.tsx

*   Replace the placeholder "Coming Soon" in the RIASEC tab with a functional quiz form
*   Replace the placeholder "Coming Soon" in the AI Analysis tab with a roadmap display component
*   After quiz submission, call `POST /orchestrator/student` and show the returned roadmap

#### [NEW] 

RiasecQuiz.tsx

Interactive form with sliders/number inputs for the 6 RIASEC dimensions; calls the orchestrator on submit.

#### [NEW] 

RoadmapDisplay.tsx

Renders the full roadmap: career title, stream, degree, duration, skills list, fit reason, confidence badge, and optional financial note.

* * *

### Frontend — Parent Flow

#### [MODIFY] 

App.tsx

*   Add a `/parent` route that renders the parent dashboard

#### [NEW] 

ParentDashboardPage.tsx

Parent-specific dashboard with:
*   Marks entry form (biology, science, math + income)
*   Roadmap display + affordability guidance
*   Calls `POST /orchestrator/parent`

#### [NEW] 

orchestratorService.ts

Service functions wrapping the two orchestrator endpoints.

* * *

Verification Plan
-----------------

### Manual API Testing (Swagger UI)

IMPORTANT
The app must be running locally via `docker-compose up -d --build` or `uvicorn` for these tests.

1.  **Student Flow** — Open `http://localhost:8000/docs`, call `POST /orchestrator/student` with:
    
    json
    
    {
    
      "student_id": "S123",
    
      "answers": { "R": 10, "I": 45, "A": 30, "S": 15, "E": 20, "C": 25 }
    
    }
    
    Verify response contains `career_title`, `recommended_stream`, `degree`, `skills_to_learn`, `fit_reason`, and `confidence` fields.
    
2.  **Parent Flow** — Call `POST /orchestrator/parent` with:
    
    json
    
    {
    
      "student_id": "S555",
    
      "biology": 89,
    
      "science": 86,
    
      "math": 62,
    
      "parent_income": 300000
    
    }
    
    Verify response contains `career_title`, `recommended_stream`, `degree`, `skills_to_learn`, `fit_reason`, and `financial_note` fields.
    

### Browser Verification

3.  **Student Dashboard** — Navigate to `http://localhost:3000`, login, go to RIASEC Test tab, fill out quiz, submit. Verify the roadmap displays in the AI Analysis tab.
4.  **Parent Dashboard** — Navigate to `http://localhost:3000/parent`, fill in marks + income, submit. Verify roadmap + affordability note display correctly.
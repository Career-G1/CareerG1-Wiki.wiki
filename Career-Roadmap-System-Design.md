Career Roadmap System Design
============================

This document contains a complete system design for the student/parent career roadmap product using the Quadrant + RIASEC model, Qdrant vector DB, and free LLMs. It includes:
*   ER Diagram (Mermaid)
    
*   Workflow diagrams (Mermaid)
    
*   JSON structures for quiz → scoring → mapping
    
*   Domain → RIASEC scoring sheet
    
*   Financial model formulas (India-specific)
    
*   Qdrant collection design and example queries
    
*   LLM prompt templates and integration notes
    

* * *

1. ER Diagram (Mermaid)
-----------------------

    %%{init: {"theme": "default"}}%%
    erDiagram
        USER ||--o{ STUDENT_PROFILE : owns
        USER ||--o{ PARENT_PROFILE : owns
        STUDENT_PROFILE }o--o{ ASSESSMENT_ATTEMPT : takes
        STUDENT_PROFILE ||--o{ ROADMAP : has
        PARENT_PROFILE ||--o{ PARENT_INPUT : provides
        ASSESSMENT_ATTEMPT ||--o{ DOMAIN_SCORE : results_in
        ASSESSMENT_ATTEMPT ||--o{ RIASEC_SCORE : results_in
        DOMAIN_SCORE ||--o{ EMBEDDING : produces
        RIASEC_SCORE ||--o{ EMBEDDING : produces
        ROADMAP ||--o{ MILESTONE : contains
        ROADMAP ||--o{ FINANCIAL_PLAN : contains
        COLLEGE ||--o{ SCHOLARSHIP : offers
        ROADMAP ||--o{ RECOMMENDED_COURSE : contains
    
        USER {
            string id PK
            string email
            string role
            datetime created_at
        }
        STUDENT_PROFILE {
            string id PK
            string user_id FK
            string name
            int class_level
            string board
            string locale
            json preferences
            datetime created_at
        }
        PARENT_PROFILE {
            string id PK
            string user_id FK
            string name
            int annual_income
            json constraints
            datetime created_at
        }
        ASSESSMENT_ATTEMPT {
            string id PK
            string student_id FK
            json answers
            float total_score
            datetime taken_at
        }
        DOMAIN_SCORE {
            string id PK
            string attempt_id FK
            float tc
            float bm
            float hs
            float cd
            float ed
            float mc
        }
        RIASEC_SCORE {
            string id PK
            string attempt_id FK
            float r
            float i
            float a
            float s
            float e
            float c
        }
        EMBEDDING {
            string id PK
            string source_type
            string source_id
            vector embedding
            json metadata
            datetime created_at
        }
        ROADMAP {
            string id PK
            string student_id FK
            string quadrant
            json steps
            json skills
            json course_suggestions
            json financial_plan_id FK
            datetime generated_at
        }
        FINANCIAL_PLAN {
            string id PK
            string parent_id FK
            json costs_breakdown
            json scholarships
            json loan_options
            float estimated_annual_cost
        }
        COLLEGE {
            string id PK
            string name
            string state
            string course
            int duration_years
            string type
        }
        SCHOLARSHIP {
            string id PK
            string college_id FK
            string name
            string criteria
            float amount
        }
        RECOMMENDED_COURSE {
            string id PK
            string roadmap_id FK
            string course_name
            string provider
            float estimated_cost
        }
    

* * *

2. High-Level Workflow (Mermaid)
--------------------------------
::: mermaid
flowchart TD
  A[Student Login] --> B[Start Career Discovery Quiz]
  B --> C[Store Answers]
  C --> D[Compute Domain Scores]
  C --> E[Compute RIASEC Scores]
  D & E --> F[Compose Profile Embedding]
  F -->|store| Qdrant[(Qdrant Vector DB)]
  Qdrant --> G[Retrieve Top Similar Career Matches]
  G --> H[LLM: Generate Roadmap + Financial Plan]
  H --> I[Student Dashboard: Roadmap]
  J[Parent Login] --> K[Enter Marks & Income]
  K --> L[Parent Feasibility Engine]
  L & H --> M[Parent Dashboard: Adjusted Roadmap + Scholarships]
  I & M --> N[Progress Tracking & Milestones]
:::
    

* * *

3. JSON Structures
------------------

### 3.1 Student Profile (example)

    {
      "id": "student_001",
      "user_id": "user_001",
      "name": "Ananya",
      "class_level": 11,
      "board": "CBSE",
      "locale": "Telangana",
      "preferences": {
        "preferred_language": "English",
        "available_time_hours_week": 10
      }
    }
    

### 3.2 Assessment Attempt (answers + meta)

    {
      "id": "attempt_0001",
      "student_id": "student_001",
      "answers": {
        "q1": "Quiet focused spaces",
        "q2": "Take things apart to find the source of the problem",
        "q3": "Working through complex code",
        "q4": "Find system weaknesses",
        "q5": "Complex technical puzzles",
        "q6": "Mathematical and logical thinking",
        "q7": "Finding patterns in data",
        "q8": "Deep technical immersion",
        "q9": "Troubleshoot systematically",
        "q10": "Test hypotheses and isolate issues",
        "q11": "How things work",
        "q12": "Code documentation and developer guides",
        "q13": "Software development and code languages",
        "q14": "Code libraries and dev forums",
        "q15": "System improvements and efficiencies",
        "q16": "Cracking tough code",
        "q17": "Solving complex problems",
        "q18": "Pushes technical boundaries",
        "q19": "Building innovative systems",
        "q20": "Finding elegant solutions"
      },
      "metadata": {
        "ip": "203.0.113.12",
        "device": "web",
        "taken_at": "2025-11-19T15:00:00+05:30"
      }
    }
    

### 3.3 Domain Score Output

    {
      "attempt_id": "attempt_0001",
      "tc": 42.0,
      "bm": 18.0,
      "hs": 4.0,
      "cd": 6.0,
      "ed": 38.0,
      "mc": 12.0
    }
    

### 3.4 RIASEC Score Output (calculated)

    {
      "attempt_id": "attempt_0001",
      "r": 0.35,
      "i": 0.40,
      "a": 0.05,
      "s": 0.01,
      "e": 0.10,
      "c": 0.09
    }
    

### 3.5 Roadmap (generated)

    {
      "id": "roadmap_1001",
      "student_id": "student_001",
      "quadrant": "Analytical Thinker",
      "steps": [
        {"year": "11-12", "action": "Choose Science (PCM) and strengthen math"},
        {"year": "1-4 BTech", "action": "Enroll in B.Tech CSE; take Data Structures course"},
        {"year": "during degree", "action": "3 internships; 2 projects; participate in hackathons"},
        {"year": "post-degree", "action": "Apply for Software Engineer roles; continue upskilling"}
      ],
      "skills": ["Python", "Algorithms", "System Design"],
      "course_suggestions": [
        {"name": "DSA in Python", "provider": "Free Course X", "cost": 0}
      ],
      "financial_plan_id": "fin_2001",
      "generated_at": "2025-11-19T15:01:30+05:30"
    }
    

* * *

4. Domain-to-RIASEC Scoring Sheet (Mapping & Weights)
-----------------------------------------------------

**Purpose:** Convert domain scores (TC, BM, HS, CD, ED, MC) into R/I/A/S/E/C weights.

### 4.1 Base Weight Mapping (suggested)

| Domain | R | I | A | S | E | C |
| --- | --- | --- | --- | --- | --- | --- |
| TC | 0.05 | 0.35 | 0.05 | 0.00 | 0.00 | 0.05 |
| BM | 0.00 | 0.05 | 0.00 | 0.00 | 0.40 | 0.40 |
| HS | 0.00 | 0.25 | 0.00 | 0.55 | 0.00 | 0.05 |
| CD | 0.00 | 0.00 | 0.85 | 0.05 | 0.00 | 0.00 |
| ED | 0.25 | 0.40 | 0.00 | 0.00 | 0.00 | 0.10 |
| MC | 0.05 | 0.05 | 0.20 | 0.30 | 0.30 | 0.10 |
**Computation:**
*   Normalize domain scores to 0–1 (score/50).
    
*   Multiply each normalized domain score by the domain→RIASEC weights.
    
*   Sum across domains to get R/I/A/S/E/C raw values.
    
*   Normalize R/I/A/S/E/C to sum to 1.
    

### 4.2 Example (walkthrough)

Given domain scores: TC=42, BM=18, HS=4, CD=6, ED=38, MC=12
1.  Normalize: TC=0.84, BM=0.36, HS=0.08, CD=0.12, ED=0.76, MC=0.24
    
2.  Multiply & sum by column (R/I/A/S/E/C) → raw R/I/A/S/E/C
    
3.  Normalize final RIASEC vector.
    
(An implementation snippet can be provided if you want code.)

* * *

5. Financial Model Formulas (India-specific)
--------------------------------------------

### 5.1 Cost Components

*   **Tuition (T)** (annual)
    
*   **Hostel (H)** (annual)
    
*   **Books & Supplies (B)** (annual)
    
*   **Transport (Tr)** (annual)
    
*   **Misc (M)** (annual)
    
**Estimated Annual Cost (EAC)** = T + H + B + Tr + M
**Total Course Cost (TCC)** = EAC * Duration_years
**Family Contribution (FC)** = min(Annual_income * family_contribution_pct, TCC)
**Scholarship Amount (S)** = sum of matched scholarship awards
**Loan Needed (L)** = max(0, TCC - FC - S - Savings)
**Monthly EMI (E)** formula (standard amortization):
(E = \frac{L \times r \times (1 + r)^n}{(1 + r)^n - 1})
*   r = monthly interest rate (annual_rate / 12)
    
*   n = number of months (years * 12)
    

### 5.2 Examples / Heuristics (Defaults)

*   Government college tuition T ≈ ₹10,000 - ₹80,000/yr
    
*   Private college tuition T ≈ ₹80,000 - ₹2,00,000/yr
    
*   B-category seat cost (management quota) ≈ ₹3,00,000 - ₹10,00,000 total (varies)
    
*   Hostel H ≈ ₹30,000 - ₹1,00,000/yr
    
**Policy Recommendations**
*   If annual income < ₹2,00,000 → prioritize scholarships & state/national schemes
    
*   Present EMI options only when L > ₹50,000
    

* * *

6. Qdrant Collection Design
---------------------------

### 6.1 Collections (recommended)

1.  **profiles** – Student profile embeddings
    
2.  **careers** – Career descriptions & embeddings
    
3.  **roadmaps** – Past generated roadmaps embeddings
    
4.  **courses** – Course catalog embeddings
    
5.  **colleges** – College metadata embeddings
    

### 6.2 profiles collection schema (example)

    {
      "id": "profile_001",
      "metadata": {
        "student_id": "student_001",
        "class_level": 11,
        "top_domains": ["TC","ED"],
        "riasec_top": ["I","R"],
        "quadrant": "Analytical Thinker"
      },
      "vector": [ /* 1536-d embedding float list */ ]
    }
    

### 6.3 careers collection schema

    {
      "id": "career_software_engineer",
      "metadata": {
        "title": "Software Engineer",
        "industries": ["Tech"],
        "typical_degree": "B.Tech CSE",
        "duration_years": 4,
        "riasec": ["I","R","C"]
      },
      "vector": [ /* embedding */ ]
    }
    

### 6.4 courses & colleges

*   Store short descriptions, pre-reqs, duration, cost, tags
    
*   Index both textual metadata and structured metadata (duration, cost, locale) for filterable retrieval
    

### 6.5 Query Examples

*   **Find careers similar to student profile:**
    *   Query `profiles` embedding -> find nearest in `careers` collection
        
*   **Filter by cost / location:**
    *   Use metadata filters while performing vector search
        

### 6.6 Retraining / Updating

*   Each new assessment attempt produces an embedding stored in `profiles` and optionally appended to `roadmaps` for continuous learning
    
*   Periodically re-index career and course embeddings (quarterly)
    

* * *

7. LLM Prompt Templates & Usage
-------------------------------

### 7.1 Retrieval-augmented prompt (RAG) Template

    System: You are a career guidance assistant specialized for Indian students. Use the retrieved documents to generate a clear, step-by-step 6-year roadmap.
    
    Input:
    - StudentName: {{name}}
    - ClassLevel: {{class_level}}
    - TopDomains: {{domains}}
    - RIASEC: {{riasec}}
    - Quadrant: {{quadrant}}
    - ParentMarks: {{marks}}
    - ParentIncome: {{income}}
    - RetrievedCareers: {{retrieved_careers}}  <-- (top N from Qdrant)
    
    Task: Produce a roadmap that includes: degree path with duration(years), skill learning plan (with monthly milestones), 3 scholarship matches (with eligibility), and a finance plan including estimated cost and loan suggestion.
    
    Tone: Clear, concise, parent-friendly and student-friendly sections.
    

### 7.2 LLM Output Sections

*   One-line summary (career match)
    
*   Education path (years + degrees) with timelines
    
*   Skills to acquire (with monthly tasks)
    
*   College & course suggestions (with cost brackets)
    
*   Scholarship & loan suggestions (eligibility + next steps)
    
*   Parent action items & support checklist
    

* * *

8. Metrics & Analytics
----------------------

*   **Coverage metrics:** % of students with clear quadrant assignment
    
*   **Conversion metrics:** % students who follow a recommended course within 1 year
    
*   **Scholarship success rate:** % of recommended scholarships that resulted in awards
    
*   **Roadmap satisfaction:** post-survey score
    

* * *

9. APIs (High level)
--------------------

### POST /api/assessments/start

*   Creates attempt record
    
*   Returns attempt_id
    

### POST /api/assessments/{attempt_id}/submit

*   Accepts answers
    
*   Returns domain scores + RIASEC + roadmap_id
    

### GET /api/students/{id}/roadmap

*   Returns latest roadmap
    

### POST /api/parents/{id}/marks

*   Accepts marks/income
    
*   Returns parent-adjusted recommendations
    

* * *

10. Implementation Notes & Priorities
-------------------------------------

1.  **MVP**: Student quiz → domain/RIASEC → Qdrant+LLM → basic roadmap + years and basic financial estimate
    
2.  **Phase 2**: Parent marks integration, scholarship catalogs, filters by state/board
    
3.  **Phase 3**: Tracking, feedback loop, mentor matching, advanced finance modeling
    

* * *

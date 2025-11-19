0. What We Are Building
-----------------------

_We are creating an AI-driven system that recommends careers and education paths for students based on quiz responses, parent inputs, and AI analysis._

### Students

*   Login
    
*   Complete 20-question Career Discovery Quiz
    
*   System generates: Domain scores, RIASEC scores, Quadrant
    
*   AI + Qdrant generate a personalized career roadmap
    
*   Roadmap includes education, skills, courses, scholarships, and financial plan
    

### Parents

*   Login
    
*   Enter marks + income
    
*   System generates stream suggestion, careers, costs, scholarships, and B-category seat guidance
    

### Admins

*   Manage career data
    
*   Approve scraped data
    
*   Update scholarship/college info
    
*   View usage analytics
    

* * *

1. Tech Stack
-------------

_These tools form the backend foundation and run via Docker._
| Component | Technology |
| --- | --- |
| Backend API | FastAPI |
| Database | PostgreSQL |
| Vector DB | Qdrant |
| AI Model | Local LLM (Llama/Gemma) or Online LLM |
| Containers | Docker + Docker Compose |
| ORM | SQLAlchemy (async) |
| DB Migrations | Alembic |

* * *

2. Repository Structure
-----------------------

_Organizes backend code into clean modules._

    backend/
      app/
        api/
        db/
        services/
        core/
        schemas/
        main.py
      docker-compose.yml
      Dockerfile
      requirements.txt
    

* * *

3. System Architecture
----------------------

    Student/Parent → FastAPI → PostgreSQL (main system data)
                               ↓
                             Qdrant (vector embeddings)
                               ↑
                         Local LLM (context + generation)
    

*   PostgreSQL stores users, scores, roadmaps
    
*   Qdrant stores embeddings for vector search
    
*   LLM generates final roadmap text
    

* * *

4. Step-by-Step Tasks (Beginner Friendly)
-----------------------------------------

### Task 1 — Setup the Project

_Run the full system locally using Docker._
1.  Install Docker
    
2.  Clone repository
    
3.  Run `docker compose up --build`
    
4.  Open API docs: `http://localhost:8000/docs`
    

* * *

### Task 2 — Implement PostgreSQL Models

_Create database tables for users, assessments, scores, and roadmaps._
Implement SQLAlchemy models:
*   users
    
*   student_profiles
    
*   parent_profiles
    
*   assessment_attempts
    
*   domain_scores
    
*   riasec_scores
    
*   roadmaps
    
*   vector_links
    
*   scraped_data_log
    
Run Alembic migrations after creating models.

* * *

### Task 3 — Build Student Quiz → Score Module

_Convert quiz answers into domain scores, RIASEC scores, and quadrant._
Example:

    domain_scores = compute_domain_scores(answers)
    riasec_scores = domain_to_riasec(domain_scores)
    

* * *

### Task 4 — Integrate Qdrant

_Store embeddings and perform vector search for similar careers._
Upload embedding:

    upload_vector("profiles", qdrant_id, vector, payload)
    

Search:

    search_similar("careers", vector)
    

* * *

### Task 5 — Integrate Local LLM

_LLM generates embeddings and career roadmaps._
Two endpoints to call:
*   `/embed`
    
*   `/generate`
    
LLM receives domain/RIASEC scores + top careers and returns a roadmap.

* * *

### Task 6 — Submit Assessment Endpoint

_This is the main pipeline that transforms quiz → roadmap._
Flow:
1.  Receive quiz
    
2.  Compute domain/RIASEC
    
3.  Save attempt
    
4.  Generate embedding
    
5.  Upload to Qdrant
    
6.  Search careers
    
7.  Generate roadmap (LLM)
    
8.  Save roadmap
    
9.  Return roadmap ID
    

* * *

### Task 7 — Parent Module

_Convert marks + income into recommendations and financial insights._
Endpoint:  
`POST /parents/{id}/marks`
Produces:
*   Stream suggestion
    
*   Career suggestions
    
*   Scholarships
    
*   Financial projections
    

* * *

### Task 8 — Admin Module

_Admins manage data and system operations._
Admin capabilities:
*   Add/edit careers
    
*   Approve scraped data
    
*   Trigger scraping
    
*   Reindex Qdrant
    
*   View platform metrics
    

* * *

5. Full Development Cycle
-------------------------

### Stage 1 — Setup

Run project using Docker.

### Stage 2 — Database

Create models and migrations.

### Stage 3 — Qdrant

Create collections and insert sample embeddings.

### Stage 4 — Quiz Module

Implement scoring and assessment submission endpoint.

### Stage 5 — Parent Module

Implement stream and financial recommendation logic.

### Stage 6 — Roadmap Engine

Implement Qdrant retrieval and LLM generation.

### Stage 7 — Admin Tools

Build career management, scraping, and metrics.

* * *

6. Data Privacy and LLM Safety
------------------------------

_LLM must only use system-provided context._
Rules:
*   No internet access
    
*   Only approved data goes into LLM context
    
*   No sensitive data stored in Qdrant
    
*   RAG (retrieval augmented generation) required
    

* * *

7. Roadmap Generation Logic
---------------------------

_Roadmap is generated by combining:_
*   RIASEC scores
    
*   Domain scores
    
*   Parent marks
    
*   Income
    
*   Vector-matched careers
    
*   Scholarships
    
*   Degree durations
    
LLM uses all of the above to generate the final roadmap.

* * *

8. Docker Flow Summary
----------------------

_Docker Compose runs all services automatically._

    docker compose up --build
    

Starts:
*   FastAPI backend
    
*   PostgreSQL
    
*   Qdrant
    
*   Local LLM service
    

* * *

9. Team Responsibilities (Generalized)
--------------------------------------

_General responsibility guidelines for all developers._

### Backend Developers

*   Build API endpoints for students, parents, and admins
    
*   Implement scoring logic (domain + RIASEC)
    
*   Integrate PostgreSQL models and migrations
    
*   Connect backend to Qdrant for vector search
    
*   Connect backend to LLM for embeddings and roadmap generation
    
*   Build financial calculation logic
    
*   Ensure all data flows follow the pipeline (Quiz → DB → Qdrant → LLM → Roadmap)
    

### AI/LLM Developers

*   Setup LLM container
    
*   Expose `/embed` and `/generate` endpoints
    
*   Train/fine-tune LLM using internal datasets
    
*   Implement Retrieval-Augmented Generation (RAG)
    
*   Ensure LLM only uses approved context
    

### Infra/DevOps Developers

*   Maintain Docker Compose environment
    
*   Manage Qdrant collections and indexing
    
*   Handle backups and environment secrets
    
*   Monitor system performance and health
    

* * *

10. Final Summary
-----------------

_The entire platform connects FastAPI → PostgreSQL → Qdrant → Local LLM to generate personalized career roadmaps._
Development flow:
1.  Run Docker
    
2.  Build DB models
    
3.  Implement endpoints
    
4.  Add Qdrant + LLM integration
    
5.  Test full pipeline end-to-end
    
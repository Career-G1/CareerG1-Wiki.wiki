## Project Requirements Document (PRD)
---

## 📋 Table of Contents

1. [Executive Summary](#executive-summary)
2. [Project Vision & Objectives](#project-vision--objectives)
3. [System Architecture](#system-architecture)
4. [Technology Stack](#technology-stack)
5. [Data Models & Relationships](#data-models--relationships)
6. [System Workflows](#system-workflows)
7. [Module Dependencies](#module-dependencies)
8. [Development Phases](#development-phases)
9. [Work Items Breakdown](#work-items-breakdown)
10. [Prerequisites & Requirements](#prerequisites--requirements)

---

## 1. Executive Summary

### What We're Building

The **Career Guidance & Personality Assessment Platform** is an intelligent web application that helps students discover their career paths through AI-powered personality assessments and personalized recommendations.

### Real-World Example

**Scenario**: Sarah, a 10th-grade student, is confused about which career to pursue.

1. **She signs up** on our platform as a Student
2. **Takes a 20-question assessment** covering interests, strengths, and preferences
3. **Our AI analyzes her responses** and generates a personality summary
4. **System recommends 5 career paths** (e.g., Software Engineer, Data Analyst, UX Designer)
5. **Matches her with 3 mentors** who work in those fields
6. **Shows a learning roadmap** with courses and skills needed
7. **Parents can view** her progress and recommendations through their own login

### Business Value

- **For Students**: Clarity on career direction, personalized guidance
- **For Parents**: Visibility into child's strengths and career options
- **For Mentors**: Platform to guide and inspire young professionals
- **For Institutions**: Data-driven insights on student career interests

---

## 2. Project Vision & Objectives

### Primary Goals

| Goal | Description | Success Metric |
|------|-------------|----------------|
| **Career Discovery** | Help students identify suitable career paths | 80% user satisfaction with recommendations |
| **Skill Mapping** | Show which skills are needed for each career | Complete skill trees for top 20 careers |
| **Mentor Connection** | Connect students with industry professionals | 100+ active mentors in first 6 months |
| **Progress Tracking** | Monitor student growth and learning | Dashboard with completion metrics |

### Target Users

#### Student (Primary)
- Age: 14-25 years
- Need: Career guidance, skill development roadmap
- Pain Point: "I don't know what career suits me"

#### Parent (Secondary)
- Age: 35-55 years
- Need: Understand child's potential career paths
- Pain Point: "How do I guide my child's career?"

#### Mentor (Tertiary)
- Age: 25-45 years
- Need: Give back to community, build personal brand
- Pain Point: "How can I guide students in my field?"

#### Institution Admin (Support)
- Role: School counselor, training institute
- Need: Track student assessments, identify trends
- Pain Point: "What careers are students interested in?"

---

## 3. System Architecture

### High-Level Architecture
::: mermaid
 graph LR;
A[Wiki supports Mermaid] --> B[Visit <a href="https://www.mermaidchart.com/app/projects/3c464276-84d0-4b39-8f7c-20df7d3eb59f/diagrams/51069b66-98c0-4e68-a860-b23f58cd5ba1/share/invite/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJkb2N1bWVudElEIjoiNTEwNjliNjYtOThjMC00ZTY4LWE4NjAtYjIzZjU4Y2Q1YmExIiwiYWNjZXNzIjoiRWRpdCIsImlhdCI6MTc2MzEwMDI0NH0.elG8Tf_3uVvaH8DtaUvXgldfgRqKB0md6JAo-H0wwL0">Mermaid Chart Diagram</a>];

:::


```mermaid
graph TB
    subgraph "User Layer"
        A[Web Browser]
        B[Mobile Browser]
    end
    
    subgraph "Frontend Layer"
        C[React Application]
        D[TailwindCSS Styling]
        E[React Router]
    end
    
    subgraph "API Layer"
        F[FastAPI Backend]
        G[JWT Authentication]
        H[API Endpoints]
    end
    
    subgraph "Business Logic"
        I[Assessment Engine]
        J[AI Recommendation Engine]
        K[Mentor Matching Service]
        L[Analytics Service]
    end
    
    subgraph "Data Layer"
        M[(PostgreSQL)]
        N[(Qdrant Vector DB)]
    end
    
    subgraph "AI/ML Layer"
        O[Sentence Transformers]
        P[LangChain]
        Q[Embedding Generator]
    end
    
    subgraph "Infrastructure"
        R[Docker Containers]
        S[Docker Compose]
    end
    
    A --> C
    B --> C
    C --> F
    F --> G
    F --> H
    H --> I
    H --> J
    H --> K
    H --> L
    I --> M
    J --> N
    J --> O
    K --> M
    L --> M
    O --> P
    P --> Q
    Q --> N
    R --> F
    R --> M
    R --> N
    S --> R
```

### Architecture Explanation (Simple Terms)

Think of the system like a restaurant:

- **Frontend (React)**: The dining area where customers see the menu and place orders
- **Backend (FastAPI)**: The kitchen where orders are processed
- **PostgreSQL Database**: The recipe book storing all standard information
- **Qdrant Vector DB**: A special cookbook that finds similar recipes based on taste patterns
- **AI Layer**: The master chef who creates unique recommendations
- **Docker**: The restaurant building that keeps everything organized in one place

### Why This Architecture?

| Component | Why We Chose It | What It Does |
|-----------|----------------|--------------|
| **React** | Most popular frontend framework | Creates interactive user interfaces |
| **FastAPI** | Fast, modern Python framework | Handles API requests quickly |
| **PostgreSQL** | Reliable, powerful SQL database | Stores structured data (users, assessments) |
| **Qdrant** | Specialized vector database | Finds similar personality profiles using AI |
| **Docker** | Industry standard containerization | Makes deployment consistent across all environments |

---

## 4. Technology Stack

### Complete Technology Breakdown

#### Frontend Technologies

| Technology | Version | Purpose | Beginner Explanation |
|------------|---------|---------|---------------------|
| **React** | 18.x | UI Framework | Library that helps build interactive web pages using components (like LEGO blocks) |
| **React Router** | 6.x | Navigation | Controls what page shows when you click links |
| **TailwindCSS** | 3.x | Styling | Pre-made design classes to make things look good without writing custom CSS |
| **Axios** | 1.x | HTTP Client | Tool to send data between frontend and backend |
| **React Query** | 4.x | Data Fetching | Manages loading, caching, and updating data from backend |

#### Backend Technologies

| Technology | Version | Purpose | Beginner Explanation |
|------------|---------|---------|---------------------|
| **FastAPI** | 0.104.x | Web Framework | Creates the API endpoints that frontend calls to get data |
| **Python** | 3.11+ | Programming Language | The language we write backend code in |
| **Pydantic** | 2.x | Data Validation | Checks that incoming data is correct before processing |
| **SQLAlchemy** | 2.x | ORM | Lets us talk to PostgreSQL using Python code instead of SQL |
| **Alembic** | 1.x | Migrations | Manages database changes over time |
| **JWT** | - | Authentication | Creates secure tokens so users stay logged in |

#### Database Technologies

| Technology | Version | Purpose | Beginner Explanation |
|------------|---------|---------|---------------------|
| **PostgreSQL** | 15.x | Relational Database | Stores structured data in tables (like Excel sheets) |
| **Qdrant** | 1.7.x | Vector Database | Stores AI-generated numbers that represent personality patterns |

#### AI/ML Technologies

| Technology | Version | Purpose | Beginner Explanation |
|------------|---------|---------|---------------------|
| **Sentence Transformers** | 2.x | Text Embeddings | Converts text into numbers that AI can understand |
| **LangChain** | 0.1.x | AI Orchestration | Helps chain together AI tasks in workflows |
| **OpenAI API** | 1.x | AI Generation | (Optional) Generates personality summaries |

#### Infrastructure

| Technology | Version | Purpose | Beginner Explanation |
|------------|---------|---------|---------------------|
| **Docker** | 24.x | Containerization | Packages the app so it runs the same everywhere |
| **Docker Compose** | 2.x | Multi-Container | Runs multiple Docker containers together |

---

## 5. Data Models & Relationships

### Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ ASSESSMENT : takes
    USER ||--o{ MENTOR_PROFILE : "can become"
    USER ||--o{ PARENT_CHILD : "is parent of"
    USER ||--o{ PARENT_CHILD : "is child of"
    
    ASSESSMENT ||--|| ASSESSMENT_RESULT : generates
    ASSESSMENT_RESULT ||--|| EMBEDDING : "has vector"
    ASSESSMENT_RESULT ||--o{ CAREER_RECOMMENDATION : produces
    ASSESSMENT_RESULT ||--o{ MENTOR_MATCH : "matched with"
    
    MENTOR_PROFILE ||--o{ MENTOR_MATCH : "matches to"
    CAREER_RECOMMENDATION }o--|| CAREER : references
    CAREER ||--o{ SKILL : requires
    CAREER ||--o{ LEARNING_PATH : "has roadmap"
    
    USER {
        uuid id PK
        string email UK
        string password_hash
        string first_name
        string last_name
        enum role "student|parent|mentor|admin"
        timestamp created_at
        timestamp last_login
        boolean is_active
    }
    
    ASSESSMENT {
        uuid id PK
        uuid user_id FK
        json questions
        json answers
        string status "in_progress|completed"
        timestamp started_at
        timestamp completed_at
    }
    
    ASSESSMENT_RESULT {
        uuid id PK
        uuid assessment_id FK
        text personality_summary
        json strengths
        json weaknesses
        json interests
        float confidence_score
        timestamp generated_at
    }
    
    EMBEDDING {
        uuid id PK
        uuid result_id FK
        float[] vector "1536 dimensions"
        string model_used
        timestamp created_at
    }
    
    CAREER_RECOMMENDATION {
        uuid id PK
        uuid result_id FK
        uuid career_id FK
        float match_score
        text reasoning
        int rank
    }
    
    CAREER {
        uuid id PK
        string name
        string category
        text description
        json typical_salary_range
        json growth_outlook
    }
    
    SKILL {
        uuid id PK
        uuid career_id FK
        string name
        string category
        string proficiency_level "beginner|intermediate|advanced"
    }
    
    MENTOR_PROFILE {
        uuid id PK
        uuid user_id FK
        string field_of_expertise
        text bio
        int years_of_experience
        json areas_of_interest
        boolean accepting_students
    }
    
    MENTOR_MATCH {
        uuid id PK
        uuid result_id FK
        uuid mentor_id FK
        float compatibility_score
        text match_reason
    }
    
    LEARNING_PATH {
        uuid id PK
        uuid career_id FK
        string title
        text description
        json milestones
        int estimated_duration_months
    }
    
    PARENT_CHILD {
        uuid id PK
        uuid parent_user_id FK
        uuid child_user_id FK
        string relationship_type
        timestamp linked_at
    }
```

### Database Design Explanation

#### What is a Database Table?

Think of each table as a spreadsheet in Excel. Each row is one record, each column is one piece of information.

**Example - USER Table**:
```
| id    | email              | role    | first_name |
|-------|--------------------|---------|------------|
| 001   | sarah@email.com    | student | Sarah      |
| 002   | john@email.com     | mentor  | John       |
```

#### Key Relationships Explained

1. **USER → ASSESSMENT** (One-to-Many)
   - Real World: One student can take multiple assessments over time
   - Example: Sarah takes assessment in Grade 10, again in Grade 12

2. **ASSESSMENT → ASSESSMENT_RESULT** (One-to-One)
   - Real World: Each completed assessment generates exactly one result
   - Example: Sarah's Grade 10 assessment produces one personality summary

3. **ASSESSMENT_RESULT → CAREER_RECOMMENDATION** (One-to-Many)
   - Real World: One assessment result produces multiple career suggestions
   - Example: Sarah's result suggests: Software Engineer, Data Scientist, UX Designer

4. **ASSESSMENT_RESULT → EMBEDDING** (One-to-One)
   - Real World: Each personality summary is converted to one AI vector
   - Example: Sarah's summary becomes a list of 1536 numbers for AI matching

5. **CAREER → SKILL** (One-to-Many)
   - Real World: Each career requires multiple skills
   - Example: Software Engineer needs: Python, JavaScript, Problem-solving, Communication

#### Why Two Databases?

| Database | Stores | Example Data | Why We Need It |
|----------|--------|--------------|----------------|
| **PostgreSQL** | Structured data | User email, assessment answers, career names | Fast searches by exact match (find user by email) |
| **Qdrant** | AI vectors | [0.23, -0.45, 0.67, ...] (1536 numbers) | Fast searches by similarity (find similar personalities) |

**Real Example**:
- **PostgreSQL Query**: "Find the user with email sarah@email.com" → Exact match
- **Qdrant Query**: "Find 5 students with personalities similar to Sarah" → Similarity search

---

## 6. System Workflows

### User Registration & Login Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant PostgreSQL
    participant JWT
    
    User->>Frontend: Enters email & password
    Frontend->>Frontend: Validates input format
    Frontend->>Backend: POST /auth/signup
    Backend->>Backend: Hash password
    Backend->>PostgreSQL: INSERT INTO users
    PostgreSQL-->>Backend: User created (id: 123)
    Backend->>JWT: Generate token
    JWT-->>Backend: Token created
    Backend-->>Frontend: {token, user_data}
    Frontend->>Frontend: Store token in memory
    Frontend-->>User: Redirect to Dashboard
    
    Note over User,PostgreSQL: Login uses same flow but checks password hash
```

**Flow Explanation (Simple Terms)**:

1. **User Action**: Sarah types her email and password, clicks "Sign Up"
2. **Frontend Validation**: Check if email looks valid (has @), password is strong
3. **Send to Backend**: Frontend sends data to backend API
4. **Password Security**: Backend converts password to unreadable hash (like a one-way lock)
5. **Save to Database**: Store user details in PostgreSQL users table
6. **Create Login Token**: Generate a JWT token (like a movie ticket that proves you paid)
7. **Send Back**: Frontend receives token and user data
8. **Store Token**: Frontend remembers the token (but NOT in localStorage - in memory only)
9. **Redirect**: Sarah sees her dashboard

---

### Complete Assessment Journey

```mermaid
flowchart TD
    A[Student Logs In] --> B[Dashboard Shows 'Take Assessment']
    B --> C[Click Start Assessment]
    C --> D[Load Questions from Backend]
    D --> E[Question 1: What subjects interest you?]
    E --> F[Student Selects Options]
    F --> G{More Questions?}
    G -->|Yes| H[Next Question]
    H --> G
    G -->|No| I[Submit All Answers]
    
    I --> J[Backend Receives Answers]
    J --> K[Save to PostgreSQL assessments table]
    K --> L[Call AI Engine]
    
    L --> M[AI Analyzes Answers]
    M --> N[Generate Personality Summary]
    N --> O[Create Text: 'Sarah is analytical, creative...']
    
    O --> P[Convert Summary to Vector]
    P --> Q[Sentence Transformer Creates 1536 Numbers]
    Q --> R[Store Vector in Qdrant]
    
    R --> S[Search Qdrant for Similar Profiles]
    S --> T[Find Top 5 Matching Career Patterns]
    T --> U[Generate Career Recommendations]
    
    U --> V[Match with Mentors]
    V --> W[Find Mentors in Recommended Fields]
    
    W --> X[Save Everything to PostgreSQL]
    X --> Y[Return Results to Frontend]
    Y --> Z[Display Results Dashboard]
    
    Z --> AA[Show Personality Summary]
    Z --> AB[Show Career Recommendations]
    Z --> AC[Show Matched Mentors]
    Z --> AD[Show Learning Roadmap]
```

**Step-by-Step Explanation**:

#### Phase 1: Taking the Assessment (Steps A-I)
- **Real Example**: Sarah sees 20 questions like "Do you prefer working alone or in teams?"
- **What Happens**: Frontend shows one question at a time, saves answers temporarily
- **Duration**: 10-15 minutes

#### Phase 2: Processing Answers (Steps J-K)
- **Real Example**: System saves Sarah's answers in PostgreSQL: `{"q1": "teams", "q2": "creative", ...}`
- **What Happens**: Raw data is stored safely
- **Duration**: < 1 second

#### Phase 3: AI Analysis (Steps L-O)
- **Real Example**: AI reads all answers and writes: "Sarah is an analytical thinker who enjoys creative problem-solving. She prefers collaborative environments..."
- **What Happens**: LangChain processes answers through AI model
- **Duration**: 3-5 seconds

#### Phase 4: Creating Vector Embedding (Steps P-R)
- **Real Example**: Summary text → `[0.234, -0.567, 0.123, ... 1536 numbers]`
- **What Happens**: Sentence Transformer converts text to numbers, stores in Qdrant
- **Why**: So we can find similar personalities mathematically
- **Duration**: 1-2 seconds

#### Phase 5: Career Matching (Steps S-U)
- **Real Example**: System finds Sarah's vector is similar to vectors of successful Software Engineers, UX Designers, Data Analysts
- **What Happens**: Qdrant searches for nearest neighbor vectors
- **Duration**: < 1 second

#### Phase 6: Mentor Matching (Steps V-W)
- **Real Example**: Find mentors who work in Software Engineering, UX Design
- **What Happens**: PostgreSQL query filters mentors by field
- **Duration**: < 1 second

#### Phase 7: Display Results (Steps X-AD)
- **Real Example**: Sarah sees her personalized dashboard with 5 careers, 3 mentors, learning paths
- **What Happens**: Frontend renders beautiful cards and charts
- **Duration**: Instant

---

### AI Recommendation Engine Workflow

```mermaid
flowchart LR
    subgraph Input
        A[Assessment Summary Text]
    end
    
    subgraph Embedding Generation
        B[Load Sentence Transformer Model]
        C[Convert Text to Tokens]
        D[Generate 1536-Dimensional Vector]
    end
    
    subgraph Vector Storage
        E[Create Qdrant Point]
        F[Add Metadata: user_id, timestamp]
        G[Store in Collection: 'assessments']
    end
    
    subgraph Similarity Search
        H[Query Qdrant]
        I[Find Top 10 Similar Vectors]
        J[Filter by Relevance Score > 0.7]
    end
    
    subgraph Career Mapping
        K[Retrieve Career IDs from Metadata]
        L[Group by Career Type]
        M[Calculate Confidence Scores]
    end
    
    subgraph Recommendation Output
        N[Rank Careers by Score]
        O[Select Top 5]
        P[Generate Reasoning Text]
        Q[Return to User]
    end
    
    A --> B --> C --> D --> E --> F --> G --> H --> I --> J --> K --> L --> M --> N --> O --> P --> Q
```

**How Vector Search Works (Simple Analogy)**:

Imagine you're trying to find friends with similar interests:

1. **Your Profile**: "I like coding, design, and teamwork" → becomes numbers `[0.8, 0.9, 0.7]`
2. **Friend 1**: "I like coding and solo work" → becomes `[0.9, 0.3, 0.2]`
3. **Friend 2**: "I like design and teamwork" → becomes `[0.4, 0.9, 0.8]`
4. **Math Calculation**: Your numbers are closer to Friend 2 → Friend 2 is more similar

In our system:
- Vectors have 1536 numbers (not just 3)
- Qdrant does this math for millions of profiles in milliseconds

---

### Mentor Matching Workflow

```mermaid
sequenceDiagram
    participant Student
    participant Backend
    participant PostgreSQL
    participant Qdrant
    participant MentorService
    
    Student->>Backend: Request Mentor Matches
    Backend->>PostgreSQL: Get Student's Career Recommendations
    PostgreSQL-->>Backend: [Software Engineer, Data Analyst, UX Designer]
    
    Backend->>PostgreSQL: Find Mentors in These Fields
    PostgreSQL-->>Backend: [10 Mentor Profiles]
    
    Backend->>Qdrant: Get Student's Embedding Vector
    Qdrant-->>Backend: [0.23, -0.45, ...]
    
    Backend->>Qdrant: Search Mentor Vectors Similar to Student
    Qdrant-->>Backend: [Mentor IDs with Similarity Scores]
    
    Backend->>MentorService: Calculate Compatibility
    MentorService->>MentorService: Combine Career Match + Vector Similarity
    MentorService-->>Backend: Ranked Mentor List
    
    Backend->>PostgreSQL: Get Full Mentor Profiles
    PostgreSQL-->>Backend: [Mentor Details with Bios]
    
    Backend-->>Student: Top 3 Matched Mentors with Scores
```

**Matching Algorithm Explained**:

```
Compatibility Score = (Career Match × 0.6) + (Personality Similarity × 0.4)

Example:
Mentor John:
- Career Match: 100% (is Software Engineer) = 1.0
- Personality Similarity: 85% (vector distance) = 0.85
- Total Score: (1.0 × 0.6) + (0.85 × 0.4) = 0.94 (94%)

Mentor Sarah:
- Career Match: 50% (is Data Analyst, student wants Software) = 0.5
- Personality Similarity: 95% (very similar personality) = 0.95
- Total Score: (0.5 × 0.6) + (0.95 × 0.4) = 0.68 (68%)

Result: John ranks higher despite Sarah's higher personality match
```

---

### Admin Analytics Dashboard Flow

```mermaid
flowchart TD
    A[Admin Logs In] --> B[Request Dashboard Data]
    B --> C[Backend Aggregates Data]
    
    C --> D[Total Assessments Query]
    C --> E[Career Distribution Query]
    C --> F[User Growth Query]
    C --> G[Mentor Utilization Query]
    
    D --> H[PostgreSQL: COUNT assessments]
    E --> I[PostgreSQL: GROUP BY career]
    F --> J[PostgreSQL: DATE aggregation]
    G --> K[PostgreSQL: JOIN mentor_matches]
    
    H --> L[Combine Results]
    I --> L
    J --> L
    K --> L
    
    L --> M[Format as JSON]
    M --> N[Send to Frontend]
    N --> O[Render Charts]
    
    O --> P[Line Chart: User Growth]
    O --> Q[Bar Chart: Popular Careers]
    O --> R[Pie Chart: Assessment Completion]
    O --> S[Table: Top Mentors]
```

---

## 7. Module Dependencies

### Dependency Graph

```mermaid
graph TD
    A[Infrastructure Setup] --> B[Database Setup]
    A --> C[Docker Configuration]
    
    B --> D[PostgreSQL Tables]
    B --> E[Qdrant Collection]
    
    D --> F[User Authentication]
    F --> G[Assessment Module]
    
    G --> H[AI Summary Generation]
    H --> I[Embedding Generation]
    
    I --> J[Vector Storage in Qdrant]
    J --> K[Recommendation Engine]
    
    K --> L[Career Suggestions]
    K --> M[Mentor Matching]
    
    L --> N[Dashboard Display]
    M --> N
    
    F --> O[Admin Panel]
    G --> O
    
    N --> P[Parent View]
```

### Dependency Explanation Table

| Module | Depends On | Reason | Cannot Start Until |
|--------|-----------|--------|-------------------|
| **User Auth** | PostgreSQL | Needs to store user credentials | Database tables created |
| **Assessment** | User Auth, PostgreSQL | Only logged-in users can take assessments | Auth working |
| **AI Summary** | Assessment | Needs assessment answers to analyze | Assessment module complete |
| **Embeddings** | AI Summary, Qdrant | Needs text summary to convert to vectors | Summary generated, Qdrant running |
| **Recommendations** | Embeddings, Qdrant | Needs vectors to search for similar profiles | Vectors stored in Qdrant |
| **Mentor Match** | Recommendations, PostgreSQL | Needs career suggestions to find mentors | Recommendations working |
| **Dashboard** | All above | Displays data from all modules | All modules have APIs |
| **Admin Panel** | Assessment, User Auth | Needs data to analyze | Assessment module working |

### Critical Path (Must Complete in Order)

```
1. Docker Setup
2. PostgreSQL Setup
3. Qdrant Setup
4. User Authentication
5. Assessment Module
6. AI Processing
7. Recommendations
8. Dashboard
```

**Why This Order?**

Think of building a house:
1. **Foundation** (Docker) - Must be first
2. **Plumbing** (Databases) - Needs foundation
3. **Walls** (Auth, Assessment) - Needs plumbing
4. **Electrical** (AI, Recommendations) - Needs walls
5. **Interior** (Dashboard) - Needs everything else

---

## 8. Development Phases

### Phase Timeline

```mermaid
gantt
    title Development Roadmap
    dateFormat YYYY-MM-DD
    section Setup
    Environment Setup           :done, setup, 2024-01-01, 3d
    Docker Configuration        :done, docker, after setup, 2d
    Database Schema             :active, db, after docker, 3d
    
    section Backend Core
    User Authentication         :auth, after db, 5d
    Assessment API              :assess, after auth, 5d
    AI Integration              :ai, after assess, 7d
    
    section AI/ML
    Embedding Generation        :embed, after ai, 4d
    Qdrant Integration          :qdrant, after embed, 3d
    Recommendation Engine       :rec, after qdrant, 5d
    
    section Frontend
    UI Components               :ui, after auth, 7d
    Assessment Interface        :ui-assess, after ui, 4d
    Dashboard                   :dash, after rec, 5d
    
    section Advanced Features
    Mentor Matching             :mentor, after rec, 4d
    Admin Analytics             :admin, after mentor, 5d
    Parent Portal               :parent, after admin, 3d
    
    section Testing & Deploy
    Integration Testing         :test, after parent, 5d
    Production Deployment       :deploy, after test, 3d
```

### Phase 1: Foundation (Week 1)

**Goal**: Set up development environment and infrastructure

#### Tasks
1. ✅ Install Docker Desktop
2. ✅ Create project folder structure
3. ✅ Setup Python virtual environment
4. ✅ Initialize Git repository
5. ✅ Create docker-compose.yml
6. ✅ Start PostgreSQL container
7. ✅ Start Qdrant container
8. ✅ Verify all containers running

#### Success Criteria
- [ ] Docker containers start without errors
- [ ] Can connect to PostgreSQL on port 5432
- [ ] Can access Qdrant dashboard on port 6333
- [ ] All teammates can run same setup

#### Deliverables
- `docker-compose.yml` file
- `README.md` with setup instructions
- `.env.example` with required variables

---

### Phase 2: Database & Authentication (Week 2)

**Goal**: Create database schema and user authentication system

#### Tasks
1. Design database schema
2. Create Alembic migrations
3. Implement User model
4. Build signup API endpoint
5. Build login API endpoint
6. Implement JWT token generation
7. Add password hashing
8. Create authentication middleware
9. Test auth flow end-to-end

#### Success Criteria
- [ ] Users can sign up with email/password
- [ ] Users can log in and receive JWT token
- [ ] Protected endpoints reject invalid tokens
- [ ] Passwords are hashed in database
- [ ] Multiple user roles work correctly

#### Deliverables
- PostgreSQL database with users table
- `/auth/signup` API endpoint
- `/auth/login` API endpoint
- JWT authentication middleware
- API documentation

---

### Phase 3: Assessment Module (Week 3)

**Goal**: Build assessment questionnaire and answer storage

#### Tasks
1. Design assessment questions JSON structure
2. Create assessment table in PostgreSQL
3. Build assessment submission API
4. Implement question delivery endpoint
5. Add answer validation
6. Create assessment status tracking
7. Build assessment history endpoint

#### Success Criteria
- [ ] Students can start new assessment
- [ ] Questions load dynamically
- [ ] Answers save successfully
- [ ] Can retrieve past assessments
- [ ] Assessment marked as complete when done

#### Deliverables
- Assessment questions JSON file
- `/assessments/start` endpoint
- `/assessments/submit` endpoint
- `/assessments/history` endpoint
- Frontend assessment interface

---

### Phase 4: AI Integration (Week 4)

**Goal**: Generate personality summaries using AI

#### Tasks
1. Setup OpenAI/LangChain integration
2. Design personality summary prompt
3. Create summary generation service
4. Implement embedding generation
5. Setup Qdrant collection
6. Store embeddings in Qdrant
7. Add error handling for AI calls
8. Test with sample assessments

#### Success Criteria
- [ ] AI generates coherent summaries
- [ ] Summaries are 150-200 words
- [ ] Embeddings created successfully
- [ ] Vectors stored in Qdrant
- [ ] Process completes in < 10 seconds

#### Deliverables
- AI summary service
- Embedding generation service
- Qdrant collection: `assessments`
- Summary API endpoint
- Test cases with sample data

---

### Phase 5: Recommendations (Week 5)

**Goal**: Build career recommendation engine

#### Tasks
1. Seed career database with 50+ careers
2. Create career-skill mappings
3. Implement vector similarity search
4. Build recommendation algorithm
5. Create ranking system
6. Add reasoning generation
7. Build recommendation API
8. Test recommendation accuracy

#### Success Criteria
- [ ] Returns 5 relevant career suggestions
- [ ] Recommendations are diverse
- [ ] Match scores make sense
- [ ] Includes reasoning for each
- [ ] Similar profiles get similar careers

#### Deliverables
- Career database (50+ entries)
- Recommendation engine service
- `/recommendations/get` endpoint
- Recommendation explanation text
- Accuracy testing report

---

### Phase 6: Mentor Matching (Week 6)

**Goal**: Match students with mentors

#### Tasks
1. Create mentor profile system
2. Allow mentors to register
3. Build mentor search algorithm
4. Implement compatibility scoring
5. Create mentor matching API
6. Add mentor profile pages
7. Build messaging interface (optional)

#### Success Criteria
- [ ] Mentors can create profiles
- [ ] Students see top 3 mentor matches
- [ ] Match scores are accurate
- [ ] Can filter mentors by field
- [ ] Mentor profiles are complete

#### Deliverables
- Mentor registration flow
- Mentor matching service
- `/mentors/matches` endpoint
- Mentor profile pages
- Match explanation text

---

### Phase 7: Dashboard & Frontend (Week 7)

**Goal**: Build comprehensive user dashboards

#### Tasks
1. Design dashboard layouts
2. Implement student dashboard
3. Build parent dashboard
4. Create mentor dashboard
5. Add progress tracking visualizations
6. Implement career roadmap view
7. Build learning path components
8. Add skill progress tracking
9. Create responsive mobile views
10. Add loading states and error handling

#### Success Criteria
- [ ] Students see complete assessment results
- [ ] Parents can view child's progress
- [ ] Mentors see matched students
- [ ] All dashboards mobile-responsive
- [ ] Charts and visualizations work
- [ ] Page loads in < 2 seconds

#### Deliverables
- Student dashboard with personality summary
- Career recommendations cards
- Matched mentors display
- Learning roadmap visualization
- Parent monitoring interface
- Mentor student list

---

### Phase 8: Admin Analytics (Week 8)

**Goal**: Build administrative analytics and reporting

#### Tasks
1. Design analytics queries
2. Create data aggregation services
3. Build admin dashboard
4. Implement user management
5. Add assessment analytics
6. Create career trend reports
7. Build mentor utilization reports
8. Add data export functionality

#### Success Criteria
- [ ] Admins can view all statistics
- [ ] Real-time user count updates
- [ ] Career trends visualized
- [ ] Can export data to CSV
- [ ] Performance remains fast

#### Deliverables
- Admin dashboard
- User management interface
- Analytics API endpoints
- Report generation service
- Data export functionality

---

### Phase 9: Testing & Refinement (Week 9)

**Goal**: Comprehensive testing and bug fixes

#### Tasks
1. Write unit tests (80%+ coverage)
2. Create integration tests
3. Perform load testing
4. Conduct user acceptance testing
5. Fix identified bugs
6. Optimize database queries
7. Improve API response times
8. Enhance error messages
9. Update documentation

#### Success Criteria
- [ ] 80%+ code coverage
- [ ] All critical paths tested
- [ ] System handles 100 concurrent users
- [ ] No critical bugs remaining
- [ ] API response < 500ms average

#### Deliverables
- Test suite
- Test coverage report
- Performance test results
- Bug fix list
- Updated documentation

---

### Phase 10: Deployment (Week 10)

**Goal**: Deploy to production environment

#### Tasks
1. Setup production environment
2. Configure SSL certificates
3. Setup database backups
4. Configure monitoring
5. Deploy backend services
6. Deploy frontend application
7. Run smoke tests
8. Create deployment documentation
9. Train support team

#### Success Criteria
- [ ] Application accessible via HTTPS
- [ ] All features working in production
- [ ] Monitoring alerts configured
- [ ] Daily backups running
- [ ] Zero downtime deployment

#### Deliverables
- Production environment
- Deployment scripts
- Monitoring dashboards
- Backup strategy document
- Operations runbook

---

## 9. Work Items Breakdown

### Epic 1: Infrastructure & Environment Setup

#### User Story 1.1: Development Environment
**As a** developer  
**I want** a consistent development environment  
**So that** everyone can run the project without issues

**Acceptance Criteria**:
- Docker Compose starts all services
- Environment variables documented
- Setup works on Windows, Mac, Linux
- Takes less than 15 minutes to setup

**Tasks**:
- [ ] Create docker-compose.yml with PostgreSQL, Qdrant, backend
- [ ] Write .env.example with all required variables
- [ ] Create setup script for dependencies
- [ ] Document setup process in README
- [ ] Test on all operating systems

**Estimated Effort**: 8 hours  
**Priority**: P0 (Critical)  
**Dependencies**: None

---

#### User Story 1.2: Database Schema Creation
**As a** backend developer  
**I want** a complete database schema  
**So that** I can start building features

**Acceptance Criteria**:
- All tables from ER diagram created
- Foreign keys properly configured
- Indexes on frequently queried columns
- Alembic migrations working
- Sample data seeded for testing

**Tasks**:
- [ ] Create users table with role enum
- [ ] Create assessments table with JSON columns
- [ ] Create assessment_results table
- [ ] Create careers, skills tables
- [ ] Create mentor_profiles table
- [ ] Create mentor_matches table
- [ ] Setup Alembic for migrations
- [ ] Create seed data script
- [ ] Add database indexes

**Estimated Effort**: 12 hours  
**Priority**: P0 (Critical)  
**Dependencies**: 1.1 (Docker setup)

---

#### User Story 1.3: Qdrant Vector Database Setup
**As a** backend developer  
**I want** Qdrant vector database configured  
**So that** I can store and search embeddings

**Acceptance Criteria**:
- Qdrant running in Docker
- Collection created with correct dimensions
- Can insert test vectors
- Can perform similarity search
- Dashboard accessible for debugging

**Tasks**:
- [ ] Add Qdrant to docker-compose
- [ ] Create collection with 1536 dimensions
- [ ] Configure cosine similarity metric
- [ ] Create test insertion script
- [ ] Create test search script
- [ ] Document Qdrant API usage

**Estimated Effort**: 6 hours  
**Priority**: P0 (Critical)  
**Dependencies**: 1.1 (Docker setup)

---

### Epic 2: Authentication & User Management

#### User Story 2.1: User Registration
**As a** new user  
**I want** to create an account  
**So that** I can access the platform

**Acceptance Criteria**:
- Can sign up with email and password
- Email validation works
- Password must be 8+ characters
- Duplicate emails rejected
- Receive confirmation message
- Auto-login after signup

**Tasks**:
- [ ] Create User model with SQLAlchemy
- [ ] Implement password hashing with bcrypt
- [ ] Build POST /auth/signup endpoint
- [ ] Add email format validation
- [ ] Add duplicate email check
- [ ] Generate JWT token on signup
- [ ] Create signup API tests
- [ ] Build frontend signup form

**Estimated Effort**: 10 hours  
**Priority**: P0 (Critical)  
**Dependencies**: 1.2 (Database)

---

#### User Story 2.2: User Login
**As a** registered user  
**I want** to log into my account  
**So that** I can access my data

**Acceptance Criteria**:
- Can login with email and password
- Invalid credentials show error
- Receive JWT token on success
- Token expires after 24 hours
- Remember last login time

**Tasks**:
- [ ] Build POST /auth/login endpoint
- [ ] Verify password hash
- [ ] Generate JWT with user ID and role
- [ ] Set token expiration
- [ ] Update last_login timestamp
- [ ] Create login API tests
- [ ] Build frontend login form
- [ ] Add "Forgot Password" link (placeholder)

**Estimated Effort**: 8 hours  
**Priority**: P0 (Critical)  
**Dependencies**: 2.1 (Signup)

---

#### User Story 2.3: Protected Routes
**As a** developer  
**I want** authentication middleware  
**So that** only logged-in users access protected endpoints

**Acceptance Criteria**:
- Middleware validates JWT tokens
- Invalid tokens return 401 error
- Expired tokens return 401 error
- User object available in request context
- Role-based access control works

**Tasks**:
- [ ] Create JWT verification function
- [ ] Build authentication middleware
- [ ] Add role checking decorator
- [ ] Handle expired tokens
- [ ] Add middleware to protected routes
- [ ] Create middleware tests
- [ ] Document protected endpoints

**Estimated Effort**: 6 hours  
**Priority**: P0 (Critical)  
**Dependencies**: 2.2 (Login)

---

### Epic 3: Assessment System

#### User Story 3.1: Assessment Questions
**As a** student  
**I want** to see assessment questions  
**So that** I can understand what will be asked

**Acceptance Criteria**:
- 20 questions covering personality, interests, skills
- Questions clear and age-appropriate
- Multiple choice format
- Progress indicator shows completion %
- Can save and resume later

**Tasks**:
- [ ] Design 20 assessment questions
- [ ] Create questions JSON file
- [ ] Build GET /assessments/questions endpoint
- [ ] Add question categories (personality, interest, skills)
- [ ] Create question validation
- [ ] Build frontend question display
- [ ] Add progress bar component
- [ ] Test question flow

**Estimated Effort**: 12 hours  
**Priority**: P0 (Critical)  
**Dependencies**: 2.3 (Auth middleware)

---

#### User Story 3.2: Submit Assessment
**As a** student  
**I want** to submit my assessment answers  
**So that** I can get my results

**Acceptance Criteria**:
- All questions must be answered
- Answers saved to database
- Validation prevents incomplete submissions
- Show confirmation message
- Redirect to results page

**Tasks**:
- [ ] Create assessments table
- [ ] Build POST /assessments/submit endpoint
- [ ] Validate all questions answered
- [ ] Save answers as JSON
- [ ] Set status to "completed"
- [ ] Store completion timestamp
- [ ] Create submission API tests
- [ ] Build frontend submission handling
- [ ] Add loading spinner during submission

**Estimated Effort**: 10 hours  
**Priority**: P0 (Critical)  
**Dependencies**: 3.1 (Questions)

---

#### User Story 3.3: Assessment History
**As a** student  
**I want** to view my past assessments  
**So that** I can track my progress over time

**Acceptance Criteria**:
- See list of all past assessments
- Show completion date
- Link to view results
- Sort by date (newest first)
- Show status (in_progress, completed)

**Tasks**:
- [ ] Build GET /assessments/history endpoint
- [ ] Query user's assessments from database
- [ ] Order by date descending
- [ ] Return assessment summaries
- [ ] Create API tests
- [ ] Build frontend history list
- [ ] Add "View Results" buttons
- [ ] Style with TailwindCSS

**Estimated Effort**: 6 hours  
**Priority**: P1 (High)  
**Dependencies**: 3.2 (Submit)

---

### Epic 4: AI & Personality Analysis

#### User Story 4.1: Generate Personality Summary
**As a** student  
**I want** AI to analyze my answers  
**So that** I get a personalized personality summary

**Acceptance Criteria**:
- Summary is 150-200 words
- Covers strengths, weaknesses, interests
- Written in encouraging, professional tone
- Takes less than 10 seconds
- Stored in database

**Tasks**:
- [ ] Setup LangChain integration
- [ ] Design personality summary prompt
- [ ] Create AI service class
- [ ] Build summary generation function
- [ ] Parse AI response
- [ ] Save to assessment_results table
- [ ] Add error handling for AI failures
- [ ] Create AI service tests
- [ ] Add retry logic for failures

**Estimated Effort**: 14 hours  
**Priority**: P0 (Critical)  
**Dependencies**: 3.2 (Assessment submission)

---

#### User Story 4.2: Create Embeddings
**As a** system  
**I want** to convert summaries to vectors  
**So that** I can find similar profiles

**Acceptance Criteria**:
- Uses Sentence Transformers model
- Generates 1536-dimensional vector
- Vector stored in Qdrant
- Includes metadata (user_id, timestamp)
- Takes less than 2 seconds

**Tasks**:
- [ ] Install sentence-transformers library
- [ ] Download embedding model
- [ ] Create embedding service
- [ ] Build vector generation function
- [ ] Create Qdrant insertion function
- [ ] Add metadata fields
- [ ] Handle embedding failures
- [ ] Create embedding tests
- [ ] Optimize model loading time

**Estimated Effort**: 12 hours  
**Priority**: P0 (Critical)  
**Dependencies**: 4.1 (Summary), 1.3 (Qdrant)

---

### Epic 5: Career Recommendations

#### User Story 5.1: Career Database
**As a** system  
**I want** a comprehensive career database  
**So that** I can recommend relevant careers

**Acceptance Criteria**:
- At least 50 diverse careers
- Each has description, skills, salary info
- Covers multiple industries
- Includes growth outlook
- Categorized by field

**Tasks**:
- [ ] Research 50+ careers
- [ ] Create career data JSON
- [ ] Build career seeding script
- [ ] Create careers table
- [ ] Create skills table
- [ ] Link careers to skills (many-to-many)
- [ ] Add career categories
- [ ] Seed database with career data
- [ ] Create career API endpoints

**Estimated Effort**: 16 hours  
**Priority**: P0 (Critical)  
**Dependencies**: 1.2 (Database)

---

#### User Story 5.2: Generate Career Recommendations
**As a** student  
**I want** to receive career recommendations  
**So that** I can explore suitable career paths

**Acceptance Criteria**:
- Receive 5 career recommendations
- Each has match score (0-100)
- Includes reasoning for each
- Recommendations are diverse
- Based on personality and interests

**Tasks**:
- [ ] Build vector similarity search
- [ ] Query Qdrant for similar profiles
- [ ] Map similar profiles to careers
- [ ] Calculate match scores
- [ ] Rank recommendations
- [ ] Generate reasoning text
- [ ] Build GET /recommendations endpoint
- [ ] Create recommendation tests
- [ ] Optimize search performance

**Estimated Effort**: 16 hours  
**Priority**: P0 (Critical)  
**Dependencies**: 4.2 (Embeddings), 5.1 (Career DB)

---

#### User Story 5.3: Learning Roadmap
**As a** student  
**I want** a learning roadmap for my career  
**So that** I know what skills to learn

**Acceptance Criteria**:
- Shows required skills
- Organized by proficiency level
- Includes estimated learning time
- Suggests courses/resources
- Shows career milestones

**Tasks**:
- [ ] Create learning_paths table
- [ ] Design roadmap structure
- [ ] Link skills to learning resources
- [ ] Build roadmap generation logic
- [ ] Create GET /roadmap/:careerId endpoint
- [ ] Build frontend roadmap visualization
- [ ] Add timeline component
- [ ] Style with TailwindCSS

**Estimated Effort**: 14 hours  
**Priority**: P1 (High)  
**Dependencies**: 5.2 (Recommendations)

---

### Epic 6: Mentor Matching

#### User Story 6.1: Mentor Registration
**As a** professional  
**I want** to register as a mentor  
**So that** I can guide students

**Acceptance Criteria**:
- Can create mentor profile
- Specify field of expertise
- Add years of experience
- Write bio (200-500 words)
- List areas of interest
- Set availability status

**Tasks**:
- [ ] Create mentor_profiles table
- [ ] Build POST /mentors/register endpoint
- [ ] Add profile validation
- [ ] Create mentor profile page
- [ ] Build frontend registration form
- [ ] Add bio text editor
- [ ] Create profile approval workflow (optional)
- [ ] Send welcome email

**Estimated Effort**: 12 hours  
**Priority**: P1 (High)  
**Dependencies**: 2.3 (Auth)

---

#### User Story 6.2: Match Students with Mentors
**As a** student  
**I want** to see matched mentors  
**So that** I can connect with industry professionals

**Acceptance Criteria**:
- See top 3 mentor matches
- Matches based on career interest
- Shows compatibility score
- Includes mentor bio and experience
- Can view full mentor profile

**Tasks**:
- [ ] Build mentor matching algorithm
- [ ] Combine career match + personality similarity
- [ ] Query PostgreSQL for mentors in fields
- [ ] Calculate compatibility scores
- [ ] Rank mentors
- [ ] Build GET /mentors/matches endpoint
- [ ] Create mentor card component
- [ ] Add "Contact Mentor" button
- [ ] Display match reasoning

**Estimated Effort**: 14 hours  
**Priority**: P1 (High)  
**Dependencies**: 5.2 (Recommendations), 6.1 (Mentor profiles)

---

### Epic 7: User Dashboards

#### User Story 7.1: Student Dashboard
**As a** student  
**I want** a comprehensive dashboard  
**So that** I can see all my information in one place

**Acceptance Criteria**:
- Shows personality summary
- Displays career recommendations
- Shows matched mentors
- Displays learning progress
- Shows assessment history
- Mobile responsive

**Tasks**:
- [ ] Design dashboard layout
- [ ] Create dashboard API endpoint
- [ ] Build personality summary card
- [ ] Build career recommendations section
- [ ] Build mentor matches section
- [ ] Add progress tracking charts
- [ ] Implement responsive grid
- [ ] Add loading states
- [ ] Style with TailwindCSS

**Estimated Effort**: 18 hours  
**Priority**: P0 (Critical)  
**Dependencies**: 4.1, 5.2, 6.2

---

#### User Story 7.2: Parent Dashboard
**As a** parent  
**I want** to monitor my child's progress  
**So that** I can support their career exploration

**Acceptance Criteria**:
- View child's assessment results
- See career recommendations
- Track learning progress
- View assessment history
- Cannot edit child's data

**Tasks**:
- [ ] Create parent-child linking system
- [ ] Build parent dashboard API
- [ ] Create read-only view components
- [ ] Add child selector dropdown
- [ ] Build progress timeline
- [ ] Add comparison charts
- [ ] Implement access controls
- [ ] Create parent dashboard page

**Estimated Effort**: 14 hours  
**Priority**: P1 (High)  
**Dependencies**: 7.1 (Student dashboard)

---

#### User Story 7.3: Mentor Dashboard
**As a** mentor  
**I want** to see matched students  
**So that** I can reach out and offer guidance

**Acceptance Criteria**:
- See list of matched students
- View match compatibility scores
- See student interests and goals
- Can accept/decline matches
- View conversation history

**Tasks**:
- [ ] Build mentor dashboard API
- [ ] Create student match list
- [ ] Add filtering by compatibility
- [ ] Build student profile preview
- [ ] Add accept/decline buttons
- [ ] Create messaging interface (basic)
- [ ] Build mentor dashboard page
- [ ] Add notification system

**Estimated Effort**: 16 hours  
**Priority**: P2 (Medium)  
**Dependencies**: 6.2 (Mentor matching)

---

### Epic 8: Admin & Analytics

#### User Story 8.1: Admin User Management
**As an** admin  
**I want** to manage all users  
**So that** I can maintain platform quality

**Acceptance Criteria**:
- View all users by role
- Search users by email/name
- Deactivate/activate accounts
- View user activity logs
- Reset passwords

**Tasks**:
- [ ] Build admin authentication check
- [ ] Create GET /admin/users endpoint
- [ ] Add search functionality
- [ ] Build user activation/deactivation
- [ ] Create user activity logs
- [ ] Build admin user management UI
- [ ] Add pagination
- [ ] Add filtering by role

**Estimated Effort**: 12 hours  
**Priority**: P2 (Medium)  
**Dependencies**: 2.3 (Auth)

---

#### User Story 8.2: Platform Analytics
**As an** admin  
**I want** to view platform analytics  
**So that** I can track growth and usage

**Acceptance Criteria**:
- Total users count
- Assessments completed count
- Popular career recommendations
- Mentor utilization rate
- User growth over time
- Interactive charts

**Tasks**:
- [ ] Build analytics aggregation queries
- [ ] Create GET /admin/analytics endpoint
- [ ] Calculate key metrics
- [ ] Build user growth chart
- [ ] Build career distribution chart
- [ ] Build mentor utilization chart
- [ ] Create analytics dashboard page
- [ ] Add date range filters

**Estimated Effort**: 16 hours  
**Priority**: P2 (Medium)  
**Dependencies**: 8.1 (Admin auth)

---

## 10. Prerequisites & Requirements

### Development Machine Requirements

#### Hardware Minimum
- **CPU**: 4 cores
- **RAM**: 8 GB (16 GB recommended)
- **Storage**: 20 GB free space
- **Internet**: Stable connection for Docker images

#### Software Requirements

| Software | Version | Purpose | Installation |
|----------|---------|---------|--------------|
| **Python** | 3.11+ | Backend development | python.org |
| **Node.js** | 18+ | Frontend development | nodejs.org |
| **Docker Desktop** | 24.x | Container runtime | docker.com/desktop |
| **Git** | 2.x | Version control | git-scm.com |
| **VS Code** | Latest | Code editor | code.visualstudio.com |
| **PostgreSQL Client** | 15+ | Database management (optional) | postgresql.org |

---

### Knowledge Prerequisites

#### Essential Skills (Must Have)

**For Backend Developers**:
- ✅ Basic Python programming
- ✅ Understanding of REST APIs
- ✅ Basic SQL queries (SELECT, INSERT, UPDATE)
- ✅ JSON data format
- ✅ Command line basics

**For Frontend Developers**:
- ✅ HTML, CSS, JavaScript
- ✅ React fundamentals (components, props, state)
- ✅ API consumption (fetch/axios)
- ✅ Basic responsive design

**For Everyone**:
- ✅ Git basics (clone, commit, push, pull)
- ✅ Understanding of client-server architecture
- ✅ Basic Docker concepts

#### Nice to Have

- 🌟 FastAPI experience
- 🌟 PostgreSQL advanced queries
- 🌟 Vector databases concept
- 🌟 Machine learning basics
- 🌟 TailwindCSS
- 🌟 Docker Compose

---

### Learning Resources

#### Beginners Start Here

**Week -2: Pre-Project Learning**

| Topic | Resource | Duration | Priority |
|-------|----------|----------|----------|
| Python Basics | Python for Everybody (Coursera) | 10 hours | P0 |
| SQL Basics | SQLBolt Interactive Tutorial | 5 hours | P0 |
| React Basics | React Official Tutorial | 8 hours | P0 |
| Docker Basics | Docker Getting Started | 3 hours | P0 |
| Git Basics | Git Handbook | 2 hours | P0 |

**Week -1: Project-Specific Learning**

| Topic | Resource | Duration | Priority |
|-------|----------|----------|----------|
| FastAPI Tutorial | FastAPI Official Docs | 6 hours | P0 |
| PostgreSQL Tutorial | PostgreSQL Tutorial | 4 hours | P0 |
| Vector Databases | Qdrant Documentation | 3 hours | P1 |
| REST APIs | REST API Design Guide | 3 hours | P0 |

---

### Python Dependencies

```
# Backend Requirements (requirements.txt)
fastapi==0.104.1
uvicorn[standard]==0.24.0
sqlalchemy==2.0.23
alembic==1.12.1
psycopg2-binary==2.9.9
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
python-multipart==0.0.6
pydantic==2.5.0
qdrant-client==1.7.0
sentence-transformers==2.2.2
langchain==0.1.0
python-dotenv==1.0.0
```

### Node.js Dependencies

```json
{
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.20.0",
    "axios": "^1.6.2",
    "tailwindcss": "^3.3.5",
    "recharts": "^2.10.3",
    "lucide-react": "^0.294.0"
  }
}
```

---

### Environment Variables

```bash
# .env file
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/career_db

# Qdrant
QDRANT_URL=http://localhost:6333
QDRANT_API_KEY=your_key_here

# JWT
SECRET_KEY=your_secret_key_here_change_in_production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=1440

# AI (Optional)
OPENAI_API_KEY=your_openai_key_here

# Frontend
REACT_APP_API_URL=http://localhost:8000
```

---

### Azure DevOps Setup

#### Required Extensions
- [ ] **Mermaid Chart** - For ER diagrams
- [ ] **Work Item Visualization** - For dependency tracking
- [ ] **Test Plans** - For QA testing

#### Repository Structure
```
career-platform/
├── backend/
│   ├── app/
│   ├── tests/
│   ├── alembic/
│   └── requirements.txt
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
├── docker/
│   └── docker-compose.yml
├── docs/
│   └── README.md
└── .gitignore
```

---

## Glossary of Terms

| Term | Simple Explanation | Technical Definition |
|------|-------------------|---------------------|
| **API** | A way for programs to talk to each other | Application Programming Interface |
| **JWT** | A secure ticket that proves you're logged in | JSON Web Token for authentication |
| **Vector** | A list of numbers representing something | Mathematical array in multi-dimensional space |
| **Embedding** | Converting text to numbers for AI | Dense numerical representation of data |
| **Qdrant** | A special database for AI search | Vector database optimized for similarity search |
| **Docker** | A box that contains your entire app | Containerization platform |
| **FastAPI** | A tool to build fast Python APIs | Modern web framework for Python |
| **PostgreSQL** | A powerful database | Open-source relational database |
| **React** | A tool to build interactive websites | JavaScript library for UI |
| **TailwindCSS** | Pre-made design styles | Utility-first CSS framework |

---

## Success Metrics

### Project Success Criteria

| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| **User Adoption** | 1000 students in 3 months | User registrations |
| **Assessment Completion** | 80% completion rate | Completed / Started |
| **Recommendation Accuracy** | 75% user satisfaction | Post-assessment survey |
| **Mentor Engagement** | 50 active mentors | Mentor profiles created |
| **System Performance** | < 2s page load | Performance monitoring |
| **System Uptime** | 99.5% | Uptime monitoring |

---

## Risk Assessment

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| AI API costs exceed budget | High | Medium | Implement caching, rate limiting |
| Qdrant performance issues | High | Low | Regular performance testing |
| Low user adoption | High | Medium | Beta testing with target users |
| Data privacy concerns | Critical | Low | Implement encryption, GDPR compliance |
| Team knowledge gaps | Medium | Medium | Training sessions, documentation |

---

## Next Steps

### Immediate Actions (Week 1)
1. ✅ Setup Azure DevOps project
2. ✅ Create repository structure
3. ✅ Install required software
4. ✅ Review this PRD with team
5. ✅ Assign Epic owners
6. ✅ Schedule daily standups

### Getting Started Checklist
- [ ] All team members have Azure DevOps access
- [ ] Development machines meet requirements
- [ ] Docker Desktop installed and running
- [ ] Team completed prerequisite training
- [ ] Git repository cloned locally
- [ ] First sprint planned (2 weeks)

---

## Appendix: Quick Reference

### Useful Commands

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop all services
docker-compose down

# Run backend
cd backend && uvicorn app.main:app --reload

# Run frontend
cd frontend && npm start

# Database migrations
alembic upgrade head

# Run tests
pytest

# Format code
black backend/
```

### API Endpoints Quick Reference

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/auth/signup` | POST | User registration |
| `/auth/login` | POST | User login |
| `/assessments/start` | POST | Start assessment |
| `/assessments/submit` | POST | Submit answers |
| `/recommendations` | GET | Get career recommendations |
| `/mentors/matches` | GET | Get matched mentors |
| `/dashboard` | GET | Get dashboard data |

---

**Document Version**: 1.0  
**Last Updated**: November 2024  
**Maintained By**: Development Team  
**Questions**: manojkasula@careerg1.microsoft.com
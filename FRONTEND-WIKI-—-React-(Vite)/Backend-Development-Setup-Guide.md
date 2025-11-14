Purpose and Overview
--------------------

This guide explains how to build the backend system using FastAPI, PostgreSQL, and Qdrant. The backend serves as the bridge between the frontend user interface and the databases, handling all business logic, data processing, and AI operations.
**Architecture Overview:**
*   Frontend sends HTTP requests to the backend
*   Backend processes requests and applies business logic
*   Backend stores/retrieves data from PostgreSQL (structured data) and Qdrant (AI embeddings)
*   Backend returns processed data to frontend

* * *

1. What You Are Building
------------------------

### Three-Layer Backend Architecture

The backend consists of three interconnected components:
**Layer 1: FastAPI (Application Server)**
*   Receives HTTP requests from the frontend
*   Validates incoming data
*   Processes business logic
*   Coordinates between PostgreSQL and Qdrant
*   Returns formatted responses to frontend
**Layer 2: PostgreSQL (Relational Database)**
*   Stores structured data (users, accounts, assessments, profiles)
*   Maintains relationships between data entities
*   Ensures data integrity with constraints
*   Handles complex queries and transactions
**Layer 3: Qdrant (Vector Database)**
*   Stores AI-generated embeddings (mathematical representations of text)
*   Performs similarity searches for recommendations
*   Powers AI features like career matching and mentor suggestions
*   Optimized for vector operations

### Data Flow Example

When a user submits a career assessment:
1.  Frontend sends assessment answers to FastAPI endpoint
2.  FastAPI validates and saves answers to PostgreSQL
3.  FastAPI generates text summary of assessment
4.  FastAPI converts summary to embedding vector
5.  FastAPI stores vector in Qdrant for future similarity searches
6.  FastAPI returns assessment results to frontend

* * *

2. Prerequisites: What You Need to Learn
----------------------------------------

Before starting backend development, you should understand these foundational concepts:

### Python Fundamentals

**What you need to know:**
*   Functions and classes for code organization
*   Virtual environments for dependency isolation
*   Import system and module structure
*   Exception handling for error management
**Why it matters:** All backend code is written in Python. Understanding these basics ensures you can read, write, and debug backend code effectively.

### FastAPI Framework

**What you need to know:**
*   Creating API endpoints (routes that handle HTTP requests)
*   Pydantic models for data validation
*   Request and response handling
*   Dependency injection for shared resources
**Why it matters:** FastAPI is the web framework that handles all communication between frontend and backend. It provides automatic API documentation and data validation.
**Simple example:**

    @app.get("/users/{user_id}")
    def get_user(user_id: str):
        # Fetch user from database
        return {"id": user_id, "name": "John"}
    

### SQL Fundamentals

**What you need to know:**
*   Database tables and columns
*   Primary keys and foreign keys for relationships
*   Basic operations: INSERT, SELECT, UPDATE, DELETE
*   Indexing for query performance
**Why it matters:** Even though we use an ORM, understanding SQL helps you design efficient database schemas and troubleshoot data issues.

### SQLAlchemy / SQLModel (ORM)

**What you need to know:**
*   Object-Relational Mapping (write Python instead of SQL)
*   Defining models that represent database tables
*   Sessions for database connections
*   Relationships between models
**Why it matters:** ORMs let you work with database data using Python objects, making code cleaner and more maintainable.
**Simple example:**

    class User(SQLModel, table=True):
        id: str
        email: str
        name: str
    

### Qdrant Vector Database

**What you need to know:**
*   What vectors/embeddings are (mathematical representations of data)
*   Creating collections (similar to database tables)
*   Uploading vectors with metadata
*   Searching for similar vectors
**Why it matters:** Vector databases enable AI features like semantic search and recommendations by finding similar content based on meaning, not just keywords.

### Docker and Docker Compose

**What you need to know:**
*   Docker images (blueprints) and containers (running instances)
*   Volumes for persistent data storage
*   Environment variables for configuration
*   Container networking and communication
**Why it matters:** Docker ensures all developers run the same environment and simplifies deployment. One command starts all services.

* * *

3. Backend Project Structure
----------------------------

Understanding where code lives helps you navigate and maintain the project.

    backend/
    ├── app/
    │   ├── main.py                    # Application entry point, starts FastAPI server
    │   ├── api/                       # API endpoint definitions (routes)
    │   │   ├── __init__.py
    │   │   ├── auth.py               # Login, signup, password reset endpoints
    │   │   ├── users.py              # User profile management endpoints
    │   │   ├── assessments.py       # Assessment submission and retrieval
    │   │   └── ai.py                 # AI-powered recommendations and search
    │   ├── core/                      # Core configuration and setup
    │   │   ├── config.py             # Environment variables and settings
    │   │   ├── database.py           # PostgreSQL connection setup
    │   │   └── security.py           # Authentication and password hashing
    │   ├── models/                    # Database models (SQLModel classes)
    │   │   ├── user.py               # User table definition
    │   │   ├── assessment.py         # Assessment table definition
    │   │   └── career.py             # Career data table definition
    │   ├── schemas/                   # Pydantic schemas for request/response validation
    │   │   ├── user.py               # User-related data structures
    │   │   └── assessment.py         # Assessment-related data structures
    │   └── services/                  # Business logic and external service integration
    │       ├── qdrant_service.py     # Qdrant vector database operations
    │       ├── embedding_service.py  # Text-to-vector conversion
    │       └── ai_service.py         # AI recommendation logic
    ├── alembic/                       # Database migration files
    │   └── versions/                 # Individual migration scripts
    ├── tests/                         # Unit and integration tests
    ├── Dockerfile                     # Docker image definition for backend
    ├── docker-compose.yml            # Multi-container setup (backend, postgres, qdrant)
    ├── requirements.txt              # Python dependencies
    ├── .env                          # Environment variables (not committed to git)
    └── .env.example                  # Template for environment variables
    

**Key Folder Purposes:**
*   **api/**: Contains all API endpoints. Each file handles a specific feature area.
*   **core/**: Shared configuration and utilities used throughout the application.
*   **models/**: Database table definitions. Each class represents a table.
*   **schemas/**: Data validation models. Define what data API endpoints accept and return.
*   **services/**: Business logic that's reused across multiple endpoints.

* * *

4. Required Python Dependencies
-------------------------------

These packages provide all functionality needed for the backend.
**requirements.txt**

    # Web Framework
    fastapi==0.104.1              # Modern web framework for building APIs
    uvicorn==0.24.0               # ASGI server to run FastAPI
    
    # Database and ORM
    sqlalchemy==2.0.23            # SQL toolkit and ORM
    sqlmodel==0.0.14              # SQLAlchemy wrapper with Pydantic integration
    psycopg2-binary==2.9.9        # PostgreSQL database adapter
    alembic==1.12.1               # Database migration tool
    
    # Configuration
    python-dotenv==1.0.0          # Load environment variables from .env files
    
    # Vector Database
    qdrant-client==1.7.0          # Qdrant vector database client
    
    # AI and ML
    numpy==1.26.2                 # Numerical computing (used by ML libraries)
    sentence-transformers==2.2.2  # Generate text embeddings
    transformers==4.35.2          # Hugging Face transformers library
    
    # Data Validation
    pydantic==2.5.0               # Data validation using Python type hints
    
    # Security
    passlib[bcrypt]==1.7.4        # Password hashing
    python-jose[cryptography]==3.3.0  # JWT token generation and validation
    
    # HTTP Client
    httpx==0.25.2                 # Async HTTP client for external API calls
    

**Installation:**

    pip install -r requirements.txt
    

**What Each Category Does:**
*   **Web Framework**: Handles HTTP requests and responses
*   **Database and ORM**: Connects to PostgreSQL and maps Python objects to database tables
*   **Vector Database**: Stores and searches AI embeddings
*   **AI and ML**: Converts text to numerical vectors for similarity matching
*   **Security**: Protects passwords and manages user sessions
*   **Data Validation**: Ensures incoming data matches expected format

* * *

5. Docker Compose Configuration
-------------------------------

Docker Compose orchestrates multiple services (backend, PostgreSQL, Qdrant) with a single command.
**docker-compose.yml**

    version: "3.8"
    
    services:
      # FastAPI Backend Service
      backend:
        build: ./backend
        container_name: career_backend
        ports:
          - "8000:8000"                    # Expose port 8000 to host machine
        env_file:
          - ./backend/.env                 # Load environment variables
        depends_on:
          - postgres                       # Wait for PostgreSQL to start
          - qdrant                         # Wait for Qdrant to start
        volumes:
          - ./backend:/app                 # Mount code for hot reload during development
        command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
    
      # PostgreSQL Database Service
      postgres:
        image: postgres:15-alpine          # Lightweight PostgreSQL image
        container_name: career_postgres
        environment:
          POSTGRES_USER: dev
          POSTGRES_PASSWORD: devpass
          POSTGRES_DB: career_db
        ports:
          - "5432:5432"                    # Expose PostgreSQL port
        volumes:
          - pgdata:/var/lib/postgresql/data  # Persist data between restarts
        healthcheck:
          test: ["CMD-SHELL", "pg_isready -U dev"]
          interval: 10s
          timeout: 5s
          retries: 5
    
      # Qdrant Vector Database Service
      qdrant:
        image: qdrant/qdrant:latest
        container_name: career_qdrant
        ports:
          - "6333:6333"                    # HTTP API port
          - "6334:6334"                    # gRPC port (optional)
        volumes:
          - qdrantdata:/qdrant/storage     # Persist vector data
        environment:
          QDRANT__SERVICE__HTTP_PORT: 6333
    
    volumes:
      pgdata:                              # Named volume for PostgreSQL data
      qdrantdata:                          # Named volume for Qdrant data
    

**Starting All Services:**

    docker compose up --build
    

**What This Does:**
1.  Builds the backend Docker image
2.  Pulls PostgreSQL and Qdrant images
3.  Creates a shared network for container communication
4.  Starts all three services
5.  Services can communicate using their service names (e.g., `postgres`, `qdrant`)
**Stopping All Services:**

    docker compose down
    

* * *

6. PostgreSQL: Structured Data Storage
--------------------------------------

PostgreSQL stores all structured, relational data for your application.

### What Data Goes in PostgreSQL

**User Information:**
*   Email, password, profile details
*   Account settings and preferences
*   Authentication tokens
**Assessment Data:**
*   User-submitted answers
*   Assessment scores and results
*   Text summaries
**Career Information:**
*   Career titles and descriptions
*   Salary ranges and growth statistics
*   Required skills and qualifications
**Relationships:**
*   Which user owns which assessment
*   Which careers match which assessments
*   User bookmarks and favorites

### Example Table Structure

**Users Table:**

    id (uuid)          | email              | hashed_password | role      | created_at
    -------------------|--------------------|-----------------|-----------|-----------
    a1b2c3-...         | john@example.com   | $2b$12$...     | student   | 2024-01-15
    d4e5f6-...         | mentor@example.com | $2b$12$...     | mentor    | 2024-01-16
    

**Assessments Table:**

    id (uuid)  | user_id    | answers (json)           | summary                      | created_at
    -----------|------------|--------------------------|------------------------------|------------
    x1y2z3-... | a1b2c3-... | {"q1": "A", "q2": "B"}  | Analytical and strategic    | 2024-01-20
    

### Why PostgreSQL

*   **ACID Compliance**: Guarantees data consistency and reliability
*   **Relationships**: Easily connect related data (users to assessments)
*   **Complex Queries**: Efficient filtering, sorting, and aggregation
*   **Data Integrity**: Enforce rules (e.g., email must be unique)

* * *

7. Qdrant: Vector Database for AI Features
------------------------------------------

Qdrant stores mathematical representations (embeddings) of text for AI-powered similarity matching.

### What Are Embeddings?

An embedding is a list of numbers that represents the meaning of text:

    Text: "I enjoy analyzing data and solving problems"
    Embedding: [0.86, 0.11, -0.43, 0.72, ..., -0.15]  (768 numbers total)
    

Similar texts have similar embeddings, enabling semantic search.

### What Data Goes in Qdrant

*   **Assessment Summaries**: Vector representations of user personality profiles
*   **Career Descriptions**: Embeddings of career requirements and characteristics
*   **User Preferences**: Vectorized interest statements
*   **Mentor Profiles**: Embeddings of mentor expertise and background

### Example Qdrant Collection Structure

**Collection Name:** "career_embeddings"

    Point ID: "assessment-x1y2z3"
    Vector: [0.86, 0.11, -0.43, ..., -0.15]  (768 dimensions)
    Payload: {
      "user_id": "a1b2c3-...",
      "type": "assessment",
      "summary": "Analytical and strategic",
      "created_at": "2024-01-20"
    }
    

### Why Use Qdrant

*   **Semantic Search**: Find similar content by meaning, not keywords
*   **Fast Similarity**: Optimized for finding nearest neighbors in high-dimensional space
*   **Scalability**: Handles millions of vectors efficiently
*   **Filtering**: Combine vector search with metadata filters

### PostgreSQL vs Qdrant

**Use PostgreSQL when:**
*   Data is structured (rows and columns)
*   You need exact matches or relational queries
*   Data integrity and transactions are critical
**Use Qdrant when:**
*   You need similarity/semantic search
*   Working with AI-generated embeddings
*   Finding recommendations based on meaning
**Example:** User email and password go in PostgreSQL. Assessment personality profile embedding goes in Qdrant.

* * *

8. Connecting Backend to PostgreSQL
-----------------------------------

### Database Configuration

**app/core/config.py**

    from pydantic_settings import BaseSettings
    
    class Settings(BaseSettings):
        # Database connection string
        DATABASE_URL: str = "postgresql://dev:devpass@postgres:5432/career_db"
        
        # Security
        SECRET_KEY: str
        ALGORITHM: str = "HS256"
        ACCESS_TOKEN_EXPIRE_MINUTES: int = 30
        
        class Config:
            env_file = ".env"
    
    settings = Settings()
    

**app/core/database.py**

    from sqlmodel import SQLModel, create_engine, Session
    
    # Create database engine
    engine = create_engine(
        settings.DATABASE_URL,
        echo=True,  # Log all SQL queries (disable in production)
        pool_pre_ping=True  # Verify connections before using
    )
    
    # Dependency to get database session in API endpoints
    def get_session():
        with Session(engine) as session:
            yield session
    

**What This Does:**
*   `create_engine()`: Establishes connection pool to PostgreSQL
*   `get_session()`: Provides database session to API endpoints (using dependency injection)
*   `echo=True`: Prints SQL queries to console for debugging

### Environment Variables

**.env file**

    DATABASE_URL=postgresql://dev:devpass@postgres:5432/career_db
    SECRET_KEY=your-secret-key-here-change-in-production
    QDRANT_HOST=qdrant
    QDRANT_PORT=6333
    

**Never commit .env to version control.** Use .env.example as a template.

* * *

9. Connecting Backend to Qdrant
-------------------------------

### Qdrant Service Configuration

**app/services/qdrant_service.py**

    from qdrant_client import QdrantClient
    from qdrant_client.models import Distance, VectorParams
    
    # Initialize Qdrant client
    client = QdrantClient(host="qdrant", port=6333)
    
    def initialize_collections():
        """Create collections if they don't exist"""
        
        # Create career embeddings collection
        client.recreate_collection(
            collection_name="career_embeddings",
            vectors_config=VectorParams(
                size=768,  # Embedding dimension
                distance=Distance.COSINE  # Similarity metric
            )
        )
    
    def store_vector(collection: str, point_id: str, vector: list, payload: dict):
        """Store a vector with metadata"""
        client.upsert(
            collection_name=collection,
            points=[{
                "id": point_id,
                "vector": vector,
                "payload": payload
            }]
        )
    
    def search_similar(collection: str, query_vector: list, limit: int = 5):
        """Find similar vectors"""
        return client.search(
            collection_name=collection,
            query_vector=query_vector,
            limit=limit
        )
    

**What Each Function Does:**
*   **initialize_collections()**: Sets up vector collections (like creating database tables)
*   **store_vector()**: Saves an embedding with associated metadata
*   **search_similar()**: Finds the most similar embeddings to a query vector
**Call initialize_collections() once when starting the application.**

* * *

10. Defining Database Models
----------------------------

Models represent database tables as Python classes.

### User Model

**app/models/user.py**

    from sqlmodel import SQLModel, Field
    from datetime import datetime
    import uuid
    
    class User(SQLModel, table=True):
        """User account information"""
        
        id: str = Field(
            default_factory=lambda: str(uuid.uuid4()),
            primary_key=True
        )
        email: str = Field(unique=True, index=True)
        hashed_password: str
        full_name: str
        role: str = Field(default="student")  # student, mentor, admin
        is_active: bool = Field(default=True)
        created_at: datetime = Field(default_factory=datetime.utcnow)
    

### Assessment Model

**app/models/assessment.py**

    from sqlmodel import SQLModel, Field, JSON
    from datetime import datetime
    import uuid
    
    class Assessment(SQLModel, table=True):
        """Career assessment submissions"""
        
        id: str = Field(
            default_factory=lambda: str(uuid.uuid4()),
            primary_key=True
        )
        user_id: str = Field(foreign_key="user.id")
        answers: dict = Field(sa_column=Column(JSON))  # Store JSON data
        summary: str | None = None
        personality_type: str | None = None
        completed_at: datetime = Field(default_factory=datetime.utcnow)
    

**Key Concepts:**
*   **primary_key=True**: Unique identifier for each row
*   **foreign_key="user.id"**: Links assessment to a user
*   **unique=True**: Ensures no duplicate values (e.g., email)
*   **index=True**: Speeds up queries on this column
*   **default_factory**: Function to generate default values

* * *

11. Generating Text Embeddings
------------------------------

Convert text into vectors that can be stored in Qdrant.
**app/services/embedding_service.py**

    from sentence_transformers import SentenceTransformer
    import numpy as np
    
    # Load pre-trained model (happens once at startup)
    model = SentenceTransformer("all-MiniLM-L6-v2")
    
    def generate_embedding(text: str) -> list[float]:
        """Convert text to 768-dimensional vector"""
        embedding = model.encode(text)
        return embedding.tolist()
    
    def generate_batch_embeddings(texts: list[str]) -> list[list[float]]:
        """Convert multiple texts to vectors efficiently"""
        embeddings = model.encode(texts)
        return embeddings.tolist()
    

**Model Choice:**
*   **all-MiniLM-L6-v2**: Fast, good quality, 768 dimensions
*   Other options: all-mpnet-base-v2 (higher quality, slower)
**Example Usage:**

    text = "I enjoy analyzing data and solving complex problems"
    vector = generate_embedding(text)
    # vector = [0.86, 0.11, -0.43, ..., -0.15]  (768 numbers)
    

* * *

12. API Endpoint Examples
-------------------------

### Submitting an Assessment

**app/api/assessments.py**

    from fastapi import APIRouter, Depends
    from sqlmodel import Session
    
    router = APIRouter(prefix="/assessments", tags=["assessments"])
    
    @router.post("/")
    def submit_assessment(
        data: AssessmentCreate,  # Validated input from frontend
        session: Session = Depends(get_session)  # Database connection
    ):
        # Step 1: Save answers to PostgreSQL
        assessment = Assessment(
            user_id=data.user_id,
            answers=data.answers
        )
        session.add(assessment)
        session.commit()
        session.refresh(assessment)  # Get generated ID
        
        # Step 2: Generate summary (could use AI model)
        summary = generate_summary(data.answers)
        assessment.summary = summary
        session.commit()
        
        # Step 3: Create embedding from summary
        vector = generate_embedding(summary)
        
        # Step 4: Store in Qdrant for future similarity search
        store_vector(
            collection="career_embeddings",
            point_id=assessment.id,
            vector=vector,
            payload={
                "user_id": data.user_id,
                "type": "assessment",
                "summary": summary
            }
        )
        
        return {
            "id": assessment.id,
            "summary": summary
        }
    

### Getting Career Recommendations

**app/api/ai.py**

    @router.get("/recommendations")
    def get_recommendations(
        assessment_id: str,
        limit: int = 5,
        session: Session = Depends(get_session)
    ):
        # Step 1: Get assessment from PostgreSQL
        assessment = session.get(Assessment, assessment_id)
        
        # Step 2: Generate embedding from assessment summary
        query_vector = generate_embedding(assessment.summary)
        
        # Step 3: Find similar careers in Qdrant
        similar_careers = search_similar(
            collection="career_embeddings",
            query_vector=query_vector,
            limit=limit
        )
        
        # Step 4: Return formatted results
        return {
            "assessment_id": assessment_id,
            "recommendations": [
                {
                    "career_id": result.id,
                    "title": result.payload["title"],
                    "match_score": result.score,
                    "description": result.payload["description"]
                }
                for result in similar_careers
            ]
        }
    

* * *

13. Database Migrations with Alembic
------------------------------------

Database migrations track changes to your database schema over time.

### Initial Setup

    # Initialize Alembic
    alembic init alembic
    
    # Configure alembic.ini to use your database URL
    # Edit: sqlalchemy.url = postgresql://dev:devpass@localhost:5432/career_db
    

### Creating Migrations

    # Generate migration from model changes
    alembic revision --autogenerate -m "Create users and assessments tables"
    
    # Apply migration to database
    alembic upgrade head
    

**What This Does:**
*   Compares your SQLModel classes to the current database schema
*   Generates SQL commands to update the database
*   Applies changes in a trackable, reversible way

### Example Migration

    def upgrade():
        op.create_table(
            'user',
            sa.Column('id', sa.String(), primary_key=True),
            sa.Column('email', sa.String(), unique=True),
            sa.Column('hashed_password', sa.String()),
        )
    
    def downgrade():
        op.drop_table('user')
    

* * *

14. Authentication and Security
-------------------------------

### Password Hashing

**app/core/security.py**

    from passlib.context import CryptContext
    from datetime import datetime, timedelta
    from jose import jwt
    
    pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
    
    def hash_password(password: str) -> str:
        """Hash password for storage"""
        return pwd_context.hash(password)
    
    def verify_password(plain: str, hashed: str) -> bool:
        """Check if password matches hash"""
        return pwd_context.verify(plain, hashed)
    
    def create_access_token(data: dict, expires_delta: timedelta = None):
        """Generate JWT token"""
        to_encode = data.copy()
        expire = datetime.utcnow() + (expires_delta or timedelta(minutes=15))
        to_encode.update({"exp": expire})
        return jwt.encode(to_encode, settings.SECRET_KEY, algorithm=settings.ALGORITHM)
    

### Authentication Endpoint

**app/api/auth.py**

    @router.post("/login")
    def login(credentials: LoginRequest, session: Session = Depends(get_session)):
        # Find user by email
        user = session.exec(
            select(User).where(User.email == credentials.email)
        ).first()
        
        if not user or not verify_password(credentials.password, user.hashed_password):
            raise HTTPException(status_code=401, detail="Invalid credentials")
        
        # Create access token
        token = create_access_token(data={"sub": user.id})
        
        return {
            "access_token": token,
            "token_type": "bearer",
            "user": {"id": user.id, "email": user.email}
        }
    

* * *

15. Development Workflow
------------------------

### Step-by-Step Development Process

**Step 1: Setup Environment**

    # Create virtual environment
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    
    # Install dependencies
    pip install -r requirements.txt
    

**Step 2: Start Services**

    # Start PostgreSQL and Qdrant
    docker compose up -d postgres qdrant
    
    # Or start everything including backend
    docker compose up --build
    

**Step 3: Run Database Migrations**

    alembic upgrade head
    

**Step 4: Start Development Server**

    # If not using Docker
    uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
    

**Step 5: Access API Documentation**
*   Swagger UI: http://localhost:8000/docs
*   ReDoc: http://localhost:8000/redoc
**Step 6: Test Endpoints**
*   Use the interactive docs to test API endpoints
*   Or use tools like Postman, curl, or HTTPie

### Common Development Commands

    # View running containers
    docker compose ps
    
    # View logs
    docker compose logs backend
    docker compose logs postgres
    
    # Stop all services
    docker compose down
    
    # Reset database (WARNING: deletes all data)
    docker compose down -v
    docker compose up -d
    alembic upgrade head
    
    # Run tests
    pytest
    
    # Check code style
    black app/
    flake8 app/
    

* * *

16. Component Responsibilities Reference
----------------------------------------

| Component | What It Does | Example Operations |
| --- | --- | --- |
| **FastAPI** | Web framework, handles HTTP requests | Create endpoints, validate input, return JSON |
| **PostgreSQL** | Stores structured relational data | Save users, assessments, relationships |
| **Qdrant** | Stores and searches vector embeddings | Find similar assessments, recommend careers |
| **SQLModel** | Database ORM, maps Python to SQL | Define models, query database |
| **Alembic** | Database migration tool | Update schema, version control database changes |
| **Pydantic** | Data validation and serialization | Validate API input/output |
| **SentenceTransformers** | Generate text embeddings | Convert text to 768-dimensional vectors |
| **Docker** | Container platform | Run all services with one command |

* * *

17. Data Storage Decision Guide
-------------------------------

### When to Use PostgreSQL

Store data in PostgreSQL when:
*   Data has clear structure (rows and columns)
*   You need relationships between entities
*   Require ACID transactions and data consistency
*   Need complex filtering, sorting, or aggregation
*   Data must be unique or constrained
**Examples:**
*   User accounts and profiles
*   Assessment submissions and answers
*   Career information and metadata
*   Mentor profiles and availability
*   Application settings

### When to Use Qdrant

Store data in Qdrant when:
*   Working with AI-generated embeddings
*   Need similarity or semantic search
*   Finding recommendations based on meaning
*   Comparing high-dimensional vectors
**Examples:**
*   Assessment personality profile embeddings
*   Career description embeddings for matching
*   User interest and preference vectors
*   Mentor expertise embeddings

### Using Both Together

Most features use both databases:
**Example: Career Recommendations**
1.  PostgreSQL stores assessment answers and results (structured data)
2.  Qdrant stores assessment summary embeddings (vectors)
3.  Query Qdrant for similar embeddings
4.  Use Qdrant results to query PostgreSQL for full career details
5.  Return combined data to frontend

* * *

18. API Design Best Practices
-----------------------------

### Endpoint Structure

Use RESTful conventions:

    GET    /api/v1/users           # List all users
    GET    /api/v1/users/{id}      # Get specific user
    POST   /api/v1/users           # Create new user
    PUT    /api/v1/users/{id}      # Update user (full)
    PATCH  /api/v1/users/{id}      # Update user (partial)
    DELETE /api/v1/users/{id}      # Delete user
    

### Request/Response Format

**Request Example:**

    POST /api/v1/assessments
    {
      "user_id": "abc123",
      "answers": {
        "question_1": "strongly_agree",
        "question_2": "agree"
      }
    }
    

**Success Response:**

    {
      "id": "assessment-xyz",
      "summary": "Analytical and detail-oriented",
      "completed_at": "2024-01-20T10:30:00Z"
    }
    

**Error Response:**

    {
      "detail": "User not found",
      "status_code": 404
    }
    

### Status Codes

*   **200 OK**: Successful GET, PUT, PATCH
*   **201 Created**: Successful POST
*   **204 No Content**: Successful DELETE
*   **400 Bad Request**: Invalid input data
*   **401 Unauthorized**: Missing or invalid authentication
*   **403 Forbidden**: Authenticated but not authorized
*   **404 Not Found**: Resource doesn't exist
*   **500 Internal Server Error**: Server-side error

* * *

19. Testing Your Backend
------------------------

### Unit Testing Example

**tests/test_embedding.py**

    def test_generate_embedding():
        text = "I enjoy solving problems"
        embedding = generate_embedding(text)
        
        assert len(embedding) == 768
        assert all(isinstance(x, float) for x in embedding)
    

### Integration Testing Example

**tests/test_api.py**

    from fastapi.testclient import TestClient
    
    client = TestClient(app)
    
    def test_create_assessment():
        response = client.post("/api/v1/assessments", json={
            "user_id": "test-user",
            "answers": {"q1": "A", "q2": "B"}
        })
        
        assert response.status_code == 201
        assert "id" in response.json()
    

### Running Tests

    # Run all tests
    pytest
    
    # Run specific test file
    pytest tests/test_api.py
    
    # Run with coverage report
    pytest --cov=app tests/
    

* * *

20. Troubleshooting Common Issues
---------------------------------

### Database Connection Errors

**Problem:** "could not connect to server"
**Solutions:**
*   Verify PostgreSQL container is running: `docker compose ps`
*   Check connection string in .env matches docker-compose.yml
*   Ensure using service name `postgres` not `localhost` in Docker
*   Wait for PostgreSQL to fully initialize (check logs: `docker compose logs postgres`)

### Migration Errors

**Problem:** "Target database is not up to date"
**Solutions:**

    # Check current migration version
    alembic current
    
    # View migration history
    alembic history
    
    # Upgrade to latest
    alembic upgrade head
    
    # If migrations are out of sync, reset (WARNING: deletes data)
    docker compose down -v
    docker compose up -d
    alembic upgrade head
    

### Qdrant Connection Issues

**Problem:** "Connection refused" when accessing Qdrant
**Solutions:**
*   Verify Qdrant container is running: `docker compose ps`
*   Check Qdrant logs: `docker compose logs qdrant`
*   Ensure correct host and port in configuration
*   Initialize collections before using them

### Import Errors

**Problem:** "ModuleNotFoundError"
**Solutions:**
*   Verify virtual environment is activated
*   Reinstall dependencies: `pip install -r requirements.txt`
*   Check Python version (3.10+ required)
*   Ensure you're in the correct directory

### JWT Authentication Errors

**Problem:** "Could not validate credentials"
**Solutions:**
*   Check SECRET_KEY is set in .env
*   Verify token hasn't expired
*   Ensure Authorization header format: `Bearer <token>`
*   Check token signing algorithm matches

* * *

21. Environment Variables Reference
-----------------------------------

Complete list of required environment variables for the backend.
**.env file structure:**

    # Application Settings
    APP_NAME=Career Platform API
    APP_VERSION=1.0.0
    DEBUG=true
    
    # Database Configuration
    DATABASE_URL=postgresql://dev:devpass@postgres:5432/career_db
    DB_POOL_SIZE=5
    DB_MAX_OVERFLOW=10
    
    # Vector Database Configuration
    QDRANT_HOST=qdrant
    QDRANT_PORT=6333
    QDRANT_API_KEY=
    
    # Security and Authentication
    SECRET_KEY=your-secret-key-min-32-characters-change-in-production
    ALGORITHM=HS256
    ACCESS_TOKEN_EXPIRE_MINUTES=30
    REFRESH_TOKEN_EXPIRE_DAYS=7
    
    # CORS Configuration (Frontend URLs allowed to access API)
    CORS_ORIGINS=http://localhost:3000,http://localhost:5173
    
    # AI Model Configuration
    EMBEDDING_MODEL=all-MiniLM-L6-v2
    EMBEDDING_DIMENSION=768
    
    # External API Keys (if needed)
    OPENAI_API_KEY=
    SMTP_HOST=
    SMTP_PORT=587
    SMTP_USER=
    SMTP_PASSWORD=
    
    # Logging
    LOG_LEVEL=INFO
    

**.env.example file (commit this to git):**

    # Copy this file to .env and fill in actual values
    
    DATABASE_URL=postgresql://user:password@postgres:5432/dbname
    QDRANT_HOST=qdrant
    QDRANT_PORT=6333
    SECRET_KEY=change-this-to-a-secure-random-string
    CORS_ORIGINS=http://localhost:3000
    

* * *

22. API Documentation
---------------------

FastAPI automatically generates interactive API documentation.

### Accessing Documentation

**Swagger UI (Interactive):**
*   URL: http://localhost:8000/docs
*   Features: Test endpoints directly in browser
*   View request/response schemas
*   See authentication requirements
**ReDoc (Readable):**
*   URL: http://localhost:8000/redoc
*   Features: Clean, readable documentation
*   Better for sharing with frontend team
*   Organized by tags

### Customizing Documentation

**app/main.py**

    app = FastAPI(
        title="Career Platform API",
        description="Backend API for career assessment and recommendations",
        version="1.0.0",
        docs_url="/docs",
        redoc_url="/redoc"
    )
    

### Documenting Endpoints

    @router.post(
        "/assessments",
        response_model=AssessmentResponse,
        status_code=201,
        summary="Submit career assessment",
        description="Process and store user's career assessment answers",
        tags=["assessments"]
    )
    def submit_assessment(data: AssessmentCreate):
        """
        Submit a completed career assessment.
        
        Args:
            data: Assessment answers and user information
            
        Returns:
            Assessment ID and generated summary
            
        Raises:
            400: Invalid assessment data
            404: User not found
        """
        pass
    

* * *

23. Performance Optimization Tips
---------------------------------

### Database Query Optimization

**Use Indexes:**

    class User(SQLModel, table=True):
        email: str = Field(unique=True, index=True)  # Index for fast lookups
        created_at: datetime = Field(index=True)     # Index for sorting
    

**Eager Loading (Avoid N+1 queries):**

    # Bad: Makes N+1 queries
    users = session.exec(select(User)).all()
    for user in users:
        assessments = user.assessments  # Separate query for each user
    
    # Good: Single query with join
    users = session.exec(
        select(User).options(selectinload(User.assessments))
    ).all()
    

**Limit Result Sets:**

    # Always use pagination for large datasets
    @router.get("/users")
    def list_users(skip: int = 0, limit: int = 100):
        return session.exec(select(User).offset(skip).limit(limit)).all()
    

### Caching Strategies

**Cache Expensive Operations:**

    from functools import lru_cache
    
    @lru_cache(maxsize=128)
    def get_career_embedding(career_id: str):
        """Cache embeddings in memory"""
        return generate_embedding(get_career_description(career_id))
    

**Use Redis for Distributed Caching (Advanced):**

    # Cache API responses
    @router.get("/careers/{id}")
    async def get_career(id: str, cache: Redis = Depends(get_redis)):
        cached = await cache.get(f"career:{id}")
        if cached:
            return json.loads(cached)
        
        career = fetch_career_from_db(id)
        await cache.setex(f"career:{id}", 3600, json.dumps(career))
        return career
    

### Qdrant Optimization

**Batch Operations:**

    # Instead of inserting vectors one by one
    for item in items:
        store_vector(item.id, item.vector, item.payload)
    
    # Batch insert
    client.upsert(
        collection_name="embeddings",
        points=[
            {"id": item.id, "vector": item.vector, "payload": item.payload}
            for item in items
        ]
    )
    

**Use Filters to Narrow Search:**

    # Search with metadata filtering
    results = client.search(
        collection_name="careers",
        query_vector=query_vector,
        query_filter=Filter(
            must=[
                FieldCondition(
                    key="industry",
                    match=MatchValue(value="technology")
                )
            ]
        ),
        limit=10
    )
    

* * *

24. Security Best Practices
---------------------------

### Password Security

**Never store plain text passwords:**

    # Wrong
    user.password = "password123"
    
    # Correct
    user.hashed_password = hash_password("password123")
    

**Enforce Password Requirements:**

    def validate_password(password: str):
        if len(password) < 8:
            raise ValueError("Password must be at least 8 characters")
        if not any(c.isupper() for c in password):
            raise ValueError("Password must contain uppercase letter")
        if not any(c.isdigit() for c in password):
            raise ValueError("Password must contain number")
    

### SQL Injection Prevention

**SQLModel/SQLAlchemy automatically prevents SQL injection:**

    # Safe - parameterized query
    user = session.exec(
        select(User).where(User.email == user_email)
    ).first()
    
    # Unsafe - never do this
    user = session.exec(f"SELECT * FROM user WHERE email = '{user_email}'")
    

### Input Validation

**Use Pydantic for automatic validation:**

    class AssessmentCreate(BaseModel):
        user_id: str = Field(min_length=1)
        answers: dict = Field(min_items=1)
        
        @validator('user_id')
        def validate_user_id(cls, v):
            if not is_valid_uuid(v):
                raise ValueError('Invalid user ID format')
            return v
    

### CORS Configuration

**Restrict allowed origins:**

    from fastapi.middleware.cors import CORSMiddleware
    
    app.add_middleware(
        CORSMiddleware,
        allow_origins=settings.CORS_ORIGINS.split(","),  # Only specific domains
        allow_credentials=True,
        allow_methods=["GET", "POST", "PUT", "DELETE"],
        allow_headers=["*"],
    )
    

### Rate Limiting

**Prevent abuse with rate limiting:**

    from slowapi import Limiter, _rate_limit_exceeded_handler
    from slowapi.util import get_remote_address
    
    limiter = Limiter(key_func=get_remote_address)
    app.state.limiter = limiter
    
    @router.post("/login")
    @limiter.limit("5/minute")  # Max 5 attempts per minute
    def login(request: Request, credentials: LoginRequest):
        pass
    

* * *

25. Monitoring and Logging
--------------------------

### Structured Logging

**app/core/logging.py**

    import logging
    import sys
    
    def setup_logging():
        logging.basicConfig(
            level=logging.INFO,
            format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
            handlers=[
                logging.StreamHandler(sys.stdout),
                logging.FileHandler('app.log')
            ]
        )
    
    logger = logging.getLogger(__name__)
    

**Usage in endpoints:**

    @router.post("/assessments")
    def submit_assessment(data: AssessmentCreate):
        logger.info(f"Assessment submission started for user {data.user_id}")
        
        try:
            result = process_assessment(data)
            logger.info(f"Assessment {result.id} completed successfully")
            return result
        except Exception as e:
            logger.error(f"Assessment processing failed: {str(e)}", exc_info=True)
            raise
    

### Health Check Endpoint

**Monitor service health:**

    @router.get("/health")
    def health_check(session: Session = Depends(get_session)):
        try:
            # Check database connection
            session.exec(select(1))
            
            # Check Qdrant connection
            qdrant_client.get_collections()
            
            return {
                "status": "healthy",
                "database": "connected",
                "qdrant": "connected",
                "timestamp": datetime.utcnow()
            }
        except Exception as e:
            return {
                "status": "unhealthy",
                "error": str(e)
            }, 503
    

* * *

26. Deployment Considerations
-----------------------------

### Production Environment Variables

    # Use strong secrets in production
    SECRET_KEY=$(python -c 'import secrets; print(secrets.token_urlsafe(32))')
    
    # Disable debug mode
    DEBUG=false
    
    # Use production database
    DATABASE_URL=postgresql://prod_user:strong_password@prod-db:5432/career_db
    
    # Configure proper CORS
    CORS_ORIGINS=https://yourdomain.com
    
    # Enable HTTPS only
    SECURE_COOKIES=true
    

### Docker Production Configuration

**Dockerfile (optimized for production):**

    FROM python:3.11-slim
    
    WORKDIR /app
    
    # Install dependencies
    COPY requirements.txt .
    RUN pip install --no-cache-dir -r requirements.txt
    
    # Copy application code
    COPY ./app ./app
    
    # Create non-root user
    RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
    USER appuser
    
    # Run with production server
    CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4"]
    

### Database Backup Strategy

    # Automated daily backups
    docker exec career_postgres pg_dump -U dev career_db > backup_$(date +%Y%m%d).sql
    
    # Restore from backup
    docker exec -i career_postgres psql -U dev career_db < backup_20240120.sql
    

* * *

27. Quick Reference Commands
----------------------------

### Docker Operations

    # Start all services
    docker compose up -d
    
    # Start with rebuild
    docker compose up --build
    
    # Stop all services
    docker compose down
    
    # Stop and remove volumes (deletes data)
    docker compose down -v
    
    # View logs
    docker compose logs -f backend
    docker compose logs -f postgres
    
    # Execute command in container
    docker compose exec backend python -m pytest
    docker compose exec postgres psql -U dev career_db
    
    # Restart single service
    docker compose restart backend
    

### Database Operations

    # Create new migration
    alembic revision --autogenerate -m "description"
    
    # Apply migrations
    alembic upgrade head
    
    # Rollback one migration
    alembic downgrade -1
    
    # View migration history
    alembic history
    
    # Check current version
    alembic current
    
    # Access PostgreSQL CLI
    docker compose exec postgres psql -U dev career_db
    
    # Run SQL query
    docker compose exec postgres psql -U dev career_db -c "SELECT * FROM user LIMIT 5;"
    

### Python Development

    # Create virtual environment
    python -m venv venv
    
    # Activate virtual environment
    source venv/bin/activate  # Linux/Mac
    venv\Scripts\activate     # Windows
    
    # Install dependencies
    pip install -r requirements.txt
    
    # Update dependencies
    pip freeze > requirements.txt
    
    # Run development server
    uvicorn app.main:app --reload
    
    # Run tests
    pytest
    pytest -v                    # Verbose
    pytest --cov=app            # With coverage
    pytest tests/test_api.py    # Specific file
    
    # Code formatting
    black app/
    isort app/
    
    # Type checking
    mypy app/
    
    # Linting
    flake8 app/
    pylint app/
    

### Qdrant Operations

    # Access Qdrant dashboard
    open http://localhost:6333/dashboard
    
    # List collections via API
    curl http://localhost:6333/collections
    
    # Delete collection
    curl -X DELETE http://localhost:6333/collections/embeddings
    

* * *

28. Summary and Next Steps
--------------------------

### What You've Learned

You now understand:
*   **Architecture**: How FastAPI, PostgreSQL, and Qdrant work together
*   **Setup**: How to configure Docker, dependencies, and environment
*   **Development**: How to create models, endpoints, and services
*   **Integration**: How to connect databases and generate embeddings
*   **Security**: How to handle authentication and protect data
*   **Deployment**: How to prepare for production

### Development Roadmap

**Phase 1: Setup (Week 1)**
1.  Install prerequisites (Python, Docker)
2.  Set up project structure
3.  Configure Docker Compose
4.  Initialize databases
5.  Create first API endpoint
**Phase 2: Core Features (Weeks 2-3)**
1.  Implement authentication system
2.  Create user management endpoints
3.  Build assessment submission flow
4.  Set up Qdrant collections
5.  Implement embedding generation
**Phase 3: AI Features (Weeks 4-5)**
1.  Create career recommendation system
2.  Implement similarity search
3.  Build mentor matching algorithm
4.  Add filtering and ranking
**Phase 4: Testing & Polish (Week 6)**
1.  Write unit tests
2.  Add integration tests
3.  Implement logging
4.  Set up monitoring
5.  Optimize performance

### Essential Resources

**Official Documentation:**
*   FastAPI: https://fastapi.tiangolo.com
*   SQLModel: https://sqlmodel.tiangolo.com
*   Qdrant: https://qdrant.tech/documentation
*   Docker: https://docs.docker.com
**Learning Resources:**
*   FastAPI tutorial series
*   PostgreSQL fundamentals course
*   Vector databases introduction
*   Python async programming

### Getting Help

**When stuck:**
1.  Check error messages carefully
2.  Review relevant documentation section
3.  Search for similar issues online
4.  Ask team members
5.  Check Docker/database logs
**Common debugging steps:**
1.  Verify all services are running
2.  Check environment variables
3.  Review API request/response in docs
4.  Examine database state
5.  Check logs for errors

* * *

29. Best Practices Checklist
----------------------------

### Code Quality

*   [ ] Follow PEP 8 style guidelines
*   [ ] Write descriptive variable and function names
*   [ ] Add docstrings to functions and classes
*   [ ] Keep functions small and focused
*   [ ] Remove commented-out code before committing

### Database

*   [ ] Always use migrations for schema changes
*   [ ] Add indexes to frequently queried columns
*   [ ] Use foreign keys to maintain relationships
*   [ ] Never store sensitive data unencrypted
*   [ ] Use transactions for multi-step operations

### API Design

*   [ ] Use RESTful conventions
*   [ ] Return appropriate HTTP status codes
*   [ ] Validate all input data with Pydantic
*   [ ] Document all endpoints
*   [ ] Version your API (e.g., /api/v1/)

### Security

*   [ ] Hash all passwords
*   [ ] Use environment variables for secrets
*   [ ] Implement authentication on protected endpoints
*   [ ] Configure CORS properly
*   [ ] Validate and sanitize user input

### Testing

*   [ ] Write tests for all endpoints
*   [ ] Test error cases, not just happy paths
*   [ ] Use test database, not production
*   [ ] Mock external services
*   [ ] Aim for >80% code coverage

### Deployment

*   [ ] Use production-ready secrets
*   [ ] Disable debug mode
*   [ ] Set up automated backups
*   [ ] Configure proper logging
*   [ ] Monitor application health

* * *

Conclusion
----------

This guide provides everything needed to build a production-ready backend with FastAPI, PostgreSQL, and Qdrant. Start with the basics, understand each component's purpose, and gradually build more complex features.
**Remember:**
*   Backend handles all business logic and data processing
*   PostgreSQL stores structured data
*   Qdrant stores AI embeddings for semantic search
*   Frontend communicates only through REST APIs
*   Security and data validation are critical
**Key Principle:** Keep it simple, modular, and well-documented. Write code that others (including future you) can easily understand and maintain.
# High-Level Design (HLD)

## AI Interview Preparation Copilot

**Version:** 2.0  
**Updated:** September 2026

## 1. Architecture Overview

```mermaid
flowchart LR
    U[User] --> FE[React + Vite Frontend]
    FE -->|REST + JWT| API[FastAPI Backend]
    API --> AUTH[Auth Service]
    API --> RES[Resume Service]
    API --> JD[Job Description Service]
    API --> MATCH[Matching Service]
    API --> Q[Interview Question Service]
    API --> A[Answer Evaluation Service]
    API --> S[Interview Session Service]
    API --> DASH[Dashboard Service]
    AUTH --> DB[(PostgreSQL)]
    RES --> DB
    JD --> DB
    MATCH --> DB
    Q --> DB
    A --> DB
    S --> DB
    API --> REDIS[(Redis)]
    Q --> RAG[RAG Components]
    RAG --> GEM[Google Gemini]
    Q --> GEM
    A --> GEM
    RES --> FS[Filesystem Upload Storage]
    JD --> FS
```

## 2. Deployment Topology

The supplied project configuration and deployment URLs indicate a separate frontend and backend deployment on Render:

```text
Browser
  │
  ├──> Render Frontend
  │      https://ai-interview-preparation-copilot-frontend.onrender.com
  │
  └──> Render Backend API
         https://ai-interview-preparation-copilot-backend.onrender.com
              │
              ├── PostgreSQL
              ├── Redis
              └── Google Gemini API
```

The frontend production environment explicitly points `VITE_API_BASE_URL` to the deployed backend URL. The backend CORS configuration explicitly allows the deployed frontend origin.

## 3. Backend Layering

```text
API Routes
    ↓
Services
    ↓
Repositories / AI Components
    ↓
SQLAlchemy Models / External AI / Cache / Filesystem
```

### API Layer

FastAPI routers expose authentication, user, resume, JD, matching, dashboard, question, answer, and session operations.

### Service Layer

Business workflows are implemented in dedicated services such as `ResumeService`, `JobDescriptionService`, `MatchingService`, `InterviewQuestionService`, `InterviewAnswerService`, and `InterviewSessionService`.

### Repository Layer

Repositories isolate database access for users, resumes, JDs, matches, questions, answers, sessions, and dashboard data.

### AI Layer

Gemini-specific question generation, answer evaluation, embeddings, and resume parsing components are separated from API routes.

## 4. Authentication Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant API as FastAPI
    participant Auth as AuthService
    participant DB as PostgreSQL

    C->>API: POST /auth/login
    API->>Auth: validate credentials
    Auth->>DB: find user
    DB-->>Auth: user + password hash
    Auth-->>API: token response
    API-->>C: token response
    C->>API: Protected request + Bearer token
    API->>API: JWT validation
    API-->>C: Protected resource
```

## 5. Resume/JD Processing

```mermaid
flowchart TD
    F[Uploaded PDF/DOCX] --> V[File Validation]
    V --> ST[Filesystem Storage]
    ST --> P[Text Parser]
    P --> DB[(PostgreSQL)]
    DB --> M[Matching / Question Generation]
```

## 6. Matching Architecture

The current matching algorithm is deterministic and does not call Gemini. It extracts skills and keywords from both documents, calculates overlap, then combines the two scores:

```text
Skill Score   = matched skills / JD skills × 100
Keyword Score = matched keywords / JD keywords × 100
Overall       = 70% Skill Score + 30% Keyword Score
```

## 7. Question Generation and RAG

```mermaid
sequenceDiagram
    participant C as Frontend
    participant API as FastAPI
    participant Q as Question Service
    participant DB as PostgreSQL
    participant E as Gemini Embeddings
    participant R as Simple Retriever
    participant G as Gemini Generator

    C->>API: Generate questions
    API->>Q: resume + JD + options
    Q->>DB: Load resume/JD/existing questions
    Q->>E: Embed available document text
    E-->>Q: Embeddings
    Q->>R: Cosine similarity retrieval
    R-->>Q: Relevant context
    Q->>G: Structured generation prompt
    G-->>Q: JSON questions
    Q->>DB: Save questions
    Q-->>API: Questions
    API-->>C: Questions
```

Current RAG is lightweight: embeddings and retrieved documents are held in memory for the request. There is no evidence in the current source of persistent pgvector storage.

## 8. Answer Evaluation

```mermaid
flowchart LR
    A[Candidate Answer] --> API[FastAPI]
    API --> S[InterviewAnswerService]
    S --> G[Gemini Answer Evaluator]
    G --> JSON[Structured Evaluation]
    JSON --> DB[(PostgreSQL)]
    DB --> H[History / Performance]
```

## 9. Data Model

```mermaid
erDiagram
    USERS ||--o{ RESUMES : owns
    USERS ||--o{ JOB_DESCRIPTIONS : owns
    USERS ||--o{ MATCH_RESULTS : owns
    USERS ||--o{ INTERVIEW_QUESTIONS : owns
    USERS ||--o{ INTERVIEW_ANSWERS : owns
    USERS ||--o{ INTERVIEW_SESSIONS : owns
    RESUMES ||--o{ MATCH_RESULTS : used_in
    JOB_DESCRIPTIONS ||--o{ MATCH_RESULTS : used_in
    RESUMES ||--o{ INTERVIEW_QUESTIONS : contextualizes
    JOB_DESCRIPTIONS ||--o{ INTERVIEW_QUESTIONS : contextualizes
    INTERVIEW_QUESTIONS ||--o{ INTERVIEW_ANSWERS : receives
    RESUMES ||--o{ INTERVIEW_SESSIONS : selected_for
    JOB_DESCRIPTIONS ||--o{ INTERVIEW_SESSIONS : selected_for
```

## 10. Infrastructure

- FastAPI/Uvicorn backend
- React/Vite frontend
- PostgreSQL via SQLAlchemy async
- Alembic migrations
- Redis async client/cache abstractions
- Dockerfile and Docker Compose configuration
- Render deployment configuration through the deployed services

## 11. Current Architectural Limitations

- Files are stored on the local filesystem.
- RAG retrieval is not backed by a persistent vector database.
- Gemini is the implemented AI provider.
- Cache classes exist, but the source should not be documented as having a measured or fully integrated cache hit rate without runtime evidence.
- The production deployment configuration is external to the uploaded source where Render service settings are concerned; only repository-level deployment-related configuration can be documented from the ZIP.

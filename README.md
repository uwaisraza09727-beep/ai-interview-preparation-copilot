# AI Interview Preparation Copilot

An AI-powered interview preparation platform that personalizes interview practice using a candidate's resume and target job description. The application supports resume/JD management, resume-JD matching, AI question generation, answer evaluation, interview sessions, progress tracking, and history.

## Live Application

- **Frontend:** https://ai-interview-preparation-copilot-frontend.onrender.com
- **Backend API:** https://ai-interview-preparation-copilot-backend.onrender.com

The frontend is configured to use the deployed backend through `VITE_API_BASE_URL`.

## GitHub

Repository: `uwaisraza09727-beep/ai-interview-preparation-copilot`

## Main Features

- User registration and JWT-based authentication
- PDF/DOCX resume upload, storage, parsing, retrieval, and deletion
- Job description upload and text-based job description creation
- Resume-JD matching with matched/missing skills and keywords
- Weighted compatibility score: 70% skill score + 30% keyword score
- Gemini-powered personalized interview question generation
- Question categories and difficulty selection
- Duplicate-question avoidance using previously generated questions
- AI answer evaluation with a 0-100 score, feedback, strengths, improvements, and overall result
- Interview session lifecycle: start, active session, current question, progress, finish, summary, and recent sessions
- Interview history and performance statistics
- Redis infrastructure and question-cache implementation
- RAG foundation using Gemini embeddings, document chunking, and in-memory cosine-similarity retrieval

## Architecture

```text
React + Vite Frontend
        |
        | REST / JSON + JWT
        v
FastAPI Backend
        |
        +--> Authentication / User APIs
        +--> Resume & JD APIs
        +--> Matching Service
        +--> Interview Question Service
        +--> Answer Evaluation Service
        +--> Interview Session Service
        |
        +--> Gemini AI APIs
        +--> PostgreSQL
        +--> Redis
        +--> Local file storage
```

## Technology Stack

### Frontend

- React 19
- Vite 8
- React Router
- Axios

### Backend

- Python 3.12
- FastAPI
- SQLAlchemy 2.x async
- Alembic
- Pydantic Settings
- Uvicorn

### Data & Infrastructure

- PostgreSQL
- Redis
- Docker / Docker Compose configuration
- Render deployment

### AI

- Google Gemini for interview question generation and answer evaluation
- Gemini Embedding API (`gemini-embedding-001`) for the current RAG foundation
- Custom cosine-similarity retrieval

## Project Structure

```text
app/
├── api/v1/             # FastAPI route modules
├── ai/                 # AI providers, matching, parsing, RAG
├── core/               # configuration, database, security, cache
├── models/             # SQLAlchemy database models
├── repositories/       # database access layer
├── schemas/            # Pydantic request/response schemas
├── services/           # application/business services
└── utils/              # parsers, validation and matching helpers

alembic/                # database migrations
frontend/               # React/Vite application
docs/                   # project documentation
tests/                  # automated tests
```

## Local Backend Setup

1. Install Python 3.12 and `uv`.
2. Create a PostgreSQL database.
3. Start Redis.
4. Create `.env` from your local environment requirements.
5. Install dependencies:

```bash
uv sync
```

6. Run migrations:

```bash
uv run alembic upgrade head
```

7. Start the API:

```bash
uv run uvicorn app.main:app --reload --port 8000
```

The local API is then available at `http://localhost:8000`. FastAPI exposes its interactive API documentation through `/docs`.

## Local Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

For production builds:

```bash
npm run build
```

The production frontend uses:

```text
VITE_API_BASE_URL=https://ai-interview-preparation-copilot-backend.onrender.com
```

## Environment Variables

The backend expects settings including:

- `APP_NAME`
- `DATABASE_URL`
- `REDIS_URL`
- `JWT_SECRET_KEY`
- `ACCESS_TOKEN_EXPIRE_MINUTES`
- `REFRESH_TOKEN_EXPIRE_DAYS`
- `ENVIRONMENT`
- `UPLOAD_DIR`
- `JOB_DESCRIPTION_UPLOAD_DIR`
- `GEMINI_API_KEY`
- `GEMINI_MODEL`

Do not commit secrets.

## API Overview

| Area            | Main endpoints                                                                                                      |
| --------------- | ------------------------------------------------------------------------------------------------------------------- |
| Auth            | `/auth/register`, `/auth/login`                                                                                     |
| User            | `/users/me`                                                                                                         |
| Resume          | `/resume/upload`, `/resume/my-resumes`, `/resume/{resume_id}`                                                       |
| Job Description | `/job-description/upload`, `/job-description/text`, `/job-description/my-job-descriptions`, `/job-description/{id}` |
| Matching        | `/matching/{resume_id}/{job_description_id}`, `/matching/history`                                                   |
| Dashboard       | `/dashboard`                                                                                                        |
| Questions       | `/interview/questions/generate`, `/interview/questions/regenerate`, `/interview/questions/my-questions`             |
| Answers         | `/interview/answers/evaluate`, `/interview/answers/my`, `/interview/answers/performance`                            |
| Sessions        | `/interview/session/start`, `/active`, `/finish`, `/current-question`, `/dashboard`, `/summary`, `/recent`          |

All application endpoints other than registration/login require the authenticated user's JWT.

## Important Implementation Notes

- The current AI provider is **Google Gemini**. The code does not implement OpenAI/Claude provider switching.
- Resume-JD matching is deterministic: extracted skill overlap contributes 70% and keyword overlap contributes 30%.
- The current RAG implementation embeds the resume/JD text at question-generation time and retrieves from an in-memory document list using cosine similarity. It is **not** a persistent pgvector knowledge base in the current codebase.
- Redis connectivity and cache classes are present. The documentation should not claim a measured cache-hit ratio or full question-cache usage unless separately verified.
- The login endpoint currently returns the implemented token response; a completed refresh-token rotation flow is not evidenced by the current route implementation.
- The frontend currently displays answer-history scores as `/100`; the interview evaluation card UI still contains `/10` text and should be treated as a UI consistency backlog item rather than a different scoring system.
- Uploaded files are stored on the application's filesystem in the current implementation. Deployment environments with ephemeral filesystems should be considered when hardening production storage.

## Testing

The repository contains tests for authentication, users, exceptions, validation, interview answers, interview sessions, and application startup, plus standalone configuration/database/Gemini/password checks. Test results should be reported only after running the current test suite.

## Documentation

- `docs/01-prd.md` — current Product Requirements Document
- `docs/02-srs.md` — current Software Requirements Specification
- `docs/03-HLD.md` — current High-Level Design
- `docs/04-LLD.md` — current Low-Level Design

## Future Scope

Potential future work includes persistent vector storage, stronger retrieval pipelines, provider abstraction beyond Gemini, refresh-token lifecycle completion, production object storage, richer recommendation workflows, voice/video interview modes, and broader deployment automation. These are not described as current implemented features unless present in the codebase.

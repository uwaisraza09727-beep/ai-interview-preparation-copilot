# Low-Level Design (LLD)

## AI Interview Preparation Copilot

**Version:** 2.0  
**Updated:** September 2026

## 1. Backend Package Responsibilities

| Package             | Responsibility                              |
| ------------------- | ------------------------------------------- |
| `app/api/v1`        | HTTP endpoints and dependency injection     |
| `app/services`      | Application/business workflows              |
| `app/repositories`  | Database access                             |
| `app/models`        | SQLAlchemy persistence models               |
| `app/schemas`       | Pydantic request/response validation        |
| `app/ai`            | AI, matching, resume parsing and RAG logic  |
| `app/core/security` | Password hashing and JWT utilities          |
| `app/core/database` | Async DB and Redis clients                  |
| `app/core/cache`    | Redis cache helpers                         |
| `app/utils`         | File validation, parsing and skill matching |
| `alembic`           | Database migrations                         |

## 2. Authentication Components

### `AuthService`

Responsible for registration and login workflows.

### `password.py`

Provides password hashing/verification utilities.

### `jwt.py`

Provides JWT creation/validation utilities used by authenticated dependencies.

### `get_current_user`

Resolves the authenticated user for protected routes.

## 3. Resume Workflow

```text
POST /resume/upload
    ↓
ResumeService.upload_resume()
    ↓
validate_resume_file()
    ↓
Generate UUID filename
    ↓
Write file to upload directory
    ↓
extract_resume_text()
    ↓
ResumeParser.parse()
    ↓
ResumeRepository.create()
    ↓
ResumeResponse
```

The current persistence model stores original filename, generated filename, file path, file size/type, upload status, owner ID, and extracted resume text.

## 4. Job Description Workflow

The upload workflow mirrors resume handling. A second route also accepts direct JD text and stores it without requiring a file upload.

## 5. Matching Algorithm

`ResumeMatcher.calculate_match()` performs:

1. Extract skills from resume.
2. Extract skills from JD.
3. Calculate matched/missing skills.
4. Tokenize resume and JD text.
5. Remove configured stop words.
6. Calculate matched/missing keywords.
7. Calculate skill score.
8. Calculate keyword score.
9. Combine using 0.70/0.30 weights.

Returned structure contains:

```text
overall_score
matched_skills
missing_skills
matched_keywords
missing_keywords
```

## 6. Question Generation Workflow

`InterviewQuestionService.generate_questions()`:

1. Loads the selected resume and JD.
2. Verifies ownership.
3. Loads existing user questions.
4. Creates document inputs from resume/JD text.
5. Calls `GeminiEmbeddingProvider`.
6. Builds in-memory documents containing text + embedding.
7. Calls `SimpleRetriever` with cosine similarity.
8. Builds retrieved context.
9. Calls `GeminiQuestionGenerator`.
10. Validates structured Gemini output.
11. Filters questions already present in existing-question data.
12. Creates `InterviewQuestion` models.
13. Persists generated questions.

## 7. Gemini Question Generator

The generator requests JSON conforming to the `GeneratedQuestions` schema. The prompt instructs Gemini to:

- stay relevant to resume/JD
- avoid invented candidate experience
- avoid duplicates
- generate practical questions
- classify question types
- return the requested question count

## 8. Answer Evaluation Workflow

`InterviewAnswerService.evaluate_answer()`:

1. Loads the target question.
2. Verifies question ownership.
3. Rejects duplicate answers for the same question.
4. Calls `GeminiAnswerEvaluator`.
5. Validates structured evaluation output.
6. Persists the evaluation.
7. Increments answered-question count for an active session.

Evaluation fields:

```text
score: 0-100
feedback
strengths
improvements
overall_result
```

## 9. Interview Session State

`InterviewSession` tracks:

- user ID
- resume ID
- job description ID
- total questions
- answered questions
- status

The service derives the current question from the number of answered questions and the question list for the selected resume/JD.

## 10. Database Models

### User

- full name
- email
- password hash
- role
- active flag

### Resume

- owner
- original/stored filename
- path
- size/type
- upload status
- extracted text

### JobDescription

- owner
- original/stored filename
- path
- size/type
- upload status
- JD text

### MatchResult

- owner
- resume
- job description
- overall score
- matched/missing skills
- matched/missing keywords

### InterviewQuestion

- owner
- resume
- job description
- question text
- category
- difficulty
- question type

### InterviewAnswer

- owner
- question
- answer text
- score
- feedback
- strengths
- improvements
- overall result

### InterviewSession

- owner
- resume
- job description
- total questions
- answered questions
- status

## 11. RAG Components

### `DocumentChunker`

Splits text using configurable chunk size and overlap.

### `GeminiEmbeddingProvider`

Calls Gemini embedding model `gemini-embedding-001`.

### `SimpleRetriever`

Computes cosine similarity between query and document embeddings and returns top-k results.

### `RAGService`

Coordinates query embedding, document embedding, and retrieval.

## 12. Redis Components

`redis_client` creates an async Redis connection from `REDIS_URL`. `QuestionCache` provides key construction plus get/set/delete operations with expiration. `CacheService` provides generic Redis get/set/delete operations.

The current source does not establish a measured cache-performance claim.

## 13. Frontend Structure

The React application contains pages for:

- Landing
- Login
- Register
- Dashboard
- Resume
- Job Description
- Interview
- History

`ProtectedRoute` handles protected navigation, while `api.js` creates the Axios client and adds the JWT access token from local storage to requests.

## 14. Deployment Configuration

Frontend production API configuration:

```text
VITE_API_BASE_URL=https://ai-interview-preparation-copilot-backend.onrender.com
```

Backend CORS includes:

```text
https://ai-interview-preparation-copilot-frontend.onrender.com
```

Backend Dockerfile runs Uvicorn on port 8000. Docker Compose defines the backend container and Redis service for local/containerized use.

## 15. Known Documentation/Code Consistency Backlog

- Frontend interview evaluation card currently displays `/10` while the backend schema/evaluator uses 0-100 and the history page displays `/100`.
- Refresh-token expiration settings exist, but the currently exposed login route returns the implemented token response; complete refresh-token rotation should not be documented until the flow is implemented and verified.
- Persistent vector storage is not currently implemented.
- Filesystem uploads are not durable object storage.

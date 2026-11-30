# Software Requirements Specification (SRS)

## AI Interview Preparation Copilot

**Version:** 2.0  
**Author:** Uwais  
**Updated:** September 2026

## 1. Purpose

This SRS describes the requirements evidenced by the current source code for the deployed AI Interview Preparation Copilot. It intentionally separates implemented behavior from future scope.

## 2. System Scope

The system provides a React frontend and FastAPI backend connected to PostgreSQL, Redis, local file storage, and Google Gemini services.

## 3. Functional Requirements

### FR-01 Registration

The system shall allow a user to register with name, email, and password. Duplicate-email validation is handled by the authentication service.

### FR-02 Login

The system shall authenticate a user through the `/auth/login` endpoint and return the implemented token response.

### FR-03 Authenticated Access

Protected endpoints shall use the authenticated user identity obtained from JWT authentication. User-owned resources shall be checked against the current user.

### FR-04 Resume Upload

The system shall accept supported resume files, store them with generated filenames, extract text, and persist resume metadata/text.

### FR-05 Resume Management

Authenticated users shall be able to list, retrieve, and delete their own resumes.

### FR-06 Job Description Upload

The system shall accept job-description files, extract their text, and persist metadata/text.

### FR-07 Job Description Text Creation

The system shall allow authenticated users to create a job description directly from title/text input.

### FR-08 Job Description Management

Authenticated users shall be able to list, retrieve, and delete their own job descriptions.

### FR-09 Resume-JD Matching

The system shall compare resume and JD skills/keywords and persist match results. The current implementation weights skills at 70% and keywords at 30%.

### FR-10 Question Generation

The system shall generate interview questions from a selected resume and JD using category, difficulty, and question-count inputs. Gemini is the current AI provider.

### FR-11 Question Persistence

Generated questions shall be stored with user, resume, JD, category, difficulty, and generated question type metadata.

### FR-12 Duplicate Avoidance

The question-generation service shall provide previously generated questions to the AI prompt and filter returned questions against existing question text.

### FR-13 RAG-Assisted Context

The current question-generation service shall use Gemini embeddings and simple cosine-similarity retrieval to select relevant resume/JD context.

### FR-14 Answer Evaluation

The system shall evaluate an authenticated user's answer with Gemini and persist score, feedback, strengths, improvements, and overall result. Score range is 0-100.

### FR-15 Answer History

Authenticated users shall be able to retrieve, inspect, delete, and summarize their own evaluated answers.

### FR-16 Interview Sessions

The system shall support starting, viewing, progressing, finishing, summarizing, and listing recent interview sessions.

### FR-17 Dashboard

The system shall provide authenticated dashboard data and interview statistics.

## 4. API Requirements

### Authentication

- `POST /auth/register`
- `POST /auth/login`

### User

- `GET /users/me`

### Resume

- `POST /resume/upload`
- `GET /resume/my-resumes`
- `GET /resume/{resume_id}`
- `DELETE /resume/{resume_id}`

### Job Description

- `POST /job-description/upload`
- `POST /job-description/text`
- `GET /job-description/my-job-descriptions`
- `GET /job-description/{job_description_id}`
- `DELETE /job-description/{job_description_id}`

### Matching

- `POST /matching/{resume_id}/{job_description_id}`
- `GET /matching/history`
- `GET /matching/history/{match_result_id}`
- `DELETE /matching/{match_result_id}`

### Dashboard

- `GET /dashboard`

### Interview Questions

- `POST /interview/questions/generate`
- `POST /interview/questions/regenerate`
- `GET /interview/questions/my-questions`
- `GET /interview/questions/{question_id}`

### Interview Answers

- `POST /interview/answers/evaluate`
- `GET /interview/answers/my`
- `GET /interview/answers/performance`
- `GET /interview/answers/{answer_id}`
- `DELETE /interview/answers/{answer_id}`

### Interview Session

- `POST /interview/session/start`
- `GET /interview/session/active`
- `POST /interview/session/finish`
- `GET /interview/session/current-question`
- `GET /interview/session/dashboard`
- `GET /interview/session/summary`
- `GET /interview/session/recent`

## 5. Data Requirements

The current Alembic migrations evidence these main entities:

- users
- resumes
- job_descriptions
- match_results
- interview_questions
- interview_answers
- interview_sessions

## 6. Non-Functional Requirements

### Security

- Passwords are stored as hashes rather than plaintext.
- Protected APIs use JWT authentication.
- Resource ownership is checked in service methods.
- Secrets are provided through environment configuration.

### Performance

- Async FastAPI/SQLAlchemy APIs are used.
- Redis client and cache abstractions are present.
- AI requests are asynchronous.

### Reliability

- FastAPI exception handlers are registered.
- AI responses use structured JSON schemas in the Gemini calls.

### Maintainability

- Route, service, repository, model, schema, AI, and utility layers are separated.
- Alembic manages database migrations.

## 7. Constraints

- Gemini availability is required for AI features.
- PostgreSQL is required for persistent application data.
- Redis is configured for cache infrastructure.
- Current uploaded-file storage is filesystem based.

## 8. Requirements Not Yet Evidenced as Complete

The current source does not justify claiming persistent pgvector storage, Celery workers, object storage, full refresh-token rotation, or a complete learning-resource recommendation engine as implemented.

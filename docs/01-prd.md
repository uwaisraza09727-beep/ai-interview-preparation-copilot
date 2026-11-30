# Product Requirements Document (PRD)

## AI Interview Preparation Copilot

**Version:** 2.0  
**Author:** Uwais  
**Updated:** September 2026

## 1. Product Overview

AI Interview Preparation Copilot is a web application that helps candidates practice technical interviews using their own resume and a target job description. The current product combines deterministic resume-JD matching with Gemini-powered interview question generation and answer evaluation.

## 2. Problem Statement

Generic interview preparation does not account for a candidate's actual resume or the requirements of a target role. Candidates need a workflow that connects their resume, target JD, interview questions, answers, feedback, and preparation history.

## 3. Product Goal

Provide a focused interview-practice workflow in which a user can:

1. Create an account and authenticate.
2. Upload or manage resumes.
3. Upload or enter a job description.
4. Compare resume skills/keywords against the JD.
5. Generate personalized interview questions.
6. Submit answers for AI evaluation.
7. Track interview sessions and historical performance.

## 4. Target Users

- Students and fresh graduates
- Candidates preparing for entry-level technical roles
- Working professionals preparing for job changes
- Career switchers

## 5. Current User Journey

```text
Register/Login
    ↓
Upload Resume
    ↓
Upload JD or Enter JD Text
    ↓
Run Resume-JD Match
    ↓
Select Resume + JD + Category + Difficulty + Question Count
    ↓
Generate Questions
    ↓
Answer Questions
    ↓
Gemini Evaluation (0-100)
    ↓
Review Feedback / History / Performance
```

## 6. Current Product Scope

### 6.1 Authentication

- Registration
- Login
- JWT access-token authentication
- Authenticated user profile

### 6.2 Resume Management

- PDF/DOCX upload
- Resume text extraction
- Basic resume parsing support
- Multiple stored resumes
- Resume retrieval/deletion

### 6.3 Job Description Management

- PDF/DOCX upload
- Text extraction
- Direct text-based JD creation
- Multiple stored JDs
- Retrieval/deletion

### 6.4 Resume-JD Matching

- Skill extraction and overlap
- Missing skills
- Keyword overlap
- Missing keywords
- Overall weighted score

Current formula:

`overall_score = (skill_score × 0.70) + (keyword_score × 0.30)`

### 6.5 AI Interview Questions

- Category selection
- Difficulty selection
- Dynamic question count
- Gemini generation
- Existing-question avoidance
- Question persistence
- RAG-assisted context retrieval

Supported generated question types in the AI schema:

- technical
- project
- behavioral
- situational
- conceptual

### 6.6 Answer Evaluation

Gemini evaluates:

- correctness
- completeness
- communication
- practical understanding

Output includes:

- score from 0 to 100
- feedback
- strengths
- improvements
- overall result

### 6.7 Interview Sessions

- Start session
- Active session retrieval
- Current-question tracking
- Progress dashboard
- Finish session
- Summary statistics
- Recent sessions

### 6.8 History and Dashboard

- Interview answers/history
- Average score
- Session statistics
- Dashboard data

## 7. Current AI/RAG Approach

The current implementation uses Google Gemini for question generation, answer evaluation, and embeddings. The RAG foundation uses document chunking utilities, Gemini embeddings, and a simple in-memory cosine-similarity retriever. The current question-generation flow embeds the available resume/JD text and retrieves the most relevant documents for prompt context.

A persistent vector database is not part of the current implementation.

## 8. Non-Goals / Not Currently Implemented

The following should not be represented as completed product capabilities based on the current source code:

- Voice interview mode
- Video interview mode
- Persistent pgvector knowledge base
- OpenAI/Claude provider switching
- Full recommendation/learning-resource engine
- Company-specific interview packs
- Resume builder
- ATS optimization workflow
- Production object-storage integration
- Celery/background-worker architecture

## 9. Success Measures

Current product-level measures can include:

- Successful user registration/login
- Successful resume/JD processing
- Match results generated
- Questions generated and stored
- Answers evaluated
- Interview sessions completed
- Historical performance available

No numerical production KPI should be claimed unless measured from the deployed system.

## 10. Product Risks

| Risk              | Current consideration                                                                             |
| ----------------- | ------------------------------------------------------------------------------------------------- |
| AI output quality | Structured Gemini prompts and JSON schemas are used                                               |
| AI latency/cost   | External Gemini calls are used; caching infrastructure exists                                     |
| File persistence  | Current implementation uses local filesystem storage                                              |
| Retrieval quality | Current RAG retrieval is simple cosine similarity over in-memory documents                        |
| Token lifecycle   | Access-token authentication is implemented; refresh-token lifecycle needs verification/completion |

## 11. Future Scope

- Persistent vector database and scalable retrieval
- More AI provider abstractions
- Completed refresh-token lifecycle
- Production object storage
- Better recommendation and skill-gap workflows
- Voice/video interview modes
- Company-specific preparation
- Deployment/CI automation

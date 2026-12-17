# NEXORA AI
## AI-Powered Voice Sales Assistant & Intelligent CRM Platform

**Tagline:** Your AI-Powered Voice Sales Assistant.

NEXORA AI is an autonomous, multi-tenant B2B sales automation platform. It seamlessly connects a customer-facing AI voice sales development representative (SDR) with an intelligent CRM.

Prospective customers can visit a public company voice assistant page (`/voice/:orgSlug`), speak naturally into their microphone, have their requirements understood, get accurate product and pricing answers grounded in verified company documents through RAG, get qualified objectively using an explainable 0–100 scoring model, and schedule live sales consultations—with every detail, audio turn, and post-call intelligence automatically synchronized into the CRM.

---

## 🌟 Key Features

### 1. Customer-Facing AI Voice Sales Assistant
- **Zero Friction Public Voice Interface**: Prospective customers access company assistant pages (e.g. `/voice/acme-solutions`) without needing a CRM account or login.
- **Local Speech Recognition (STT)**: Whisper converts customer audio into accurate text locally without relying on paid transcription APIs.
- **Multi-Turn Contextual Memory**: Context from earlier conversational turns is preserved in the database and injected into AI reasoning prompts.
- **RAG Knowledge Retrieval**: Company knowledge documents (PDF, TXT, MD) are chunked and embedded in PostgreSQL/pgvector. Answers are strictly grounded in company ground truth to prevent hallucinations.
- **Multi-Provider AI Reasoning with Automatic Fallback**: Primary reasoning via Gemini API with automatic fallback to OpenAI API upon rate limits, 401s, or timeouts. Includes deterministic offline SDR reasoning for zero downtime.
- **Voice Speech Generation (TTS)**: Gemini TTS with automatic browser Speech Synthesis fallback.
- **Real-Time Visual States**: Displays Idle, Listening, Recording, Transcribing, Thinking, Speaking, Error, and Completed.

### 2. Intelligent CRM & Sales Operations
- **Multi-Tenant SaaS Architecture**: Strict organization-level data isolation across all database queries, leads, deals, appointments, and knowledge vectors.
- **Deterministic 0–100 Qualification Scoring**: Explainable scoring across 6 key factors (Business Need 25pts, Budget Fit 20pts, Purchase Timeline 20pts, Authority 15pts, Product Fit 10pts, Engagement Intent 10pts). Categorizes leads as Hot (75-100), Warm (45-74), or Cold (0-44).
- **Human Score Override with Audit Trail**: Sales reps can override scores with mandatory justification reasons logged to immutable audit records.
- **Sentiment Analysis**: Tracks customer sentiment (Positive, Neutral, Negative) with supporting conversational quotes.
- **Automated Conflict-Free Appointment Scheduling**: Checks calendar slot availability with buffer windows to prevent double booking.
- **Deals & Interactive Kanban Pipeline**: Visual stages from *New → Contacted → Qualified → Demo Scheduled → Proposal Sent → Negotiation → Won/Lost*.
- **Post-Call Intelligence Summaries**: Generates conversation summaries, key information, qualification evidence, next best actions, and call outcomes.
- **Executive Dashboard**: Live KPIs calculated from real database records (conversion rate, lead counts, pipeline revenue, sentiment distribution, and recent activity streams).

---

## 🚀 Quick Start Guide

### Prerequisites
- Python 3.10+
- Node.js 18+ and npm
- PostgreSQL 16 with pgvector (or automated local SQLite fallback during standalone development)
- Docker & Docker Compose (optional for full containerized stack)

### 1. Environment Setup

Clone repository and configure environment:
```bash
cp backend/.env.example backend/.env
```

### 2. Backend Startup
```bash
# In project root
python -m uvicorn app.main:app --app-dir backend --reload --port 8000
```
- API Base: `http://localhost:8000/api`
- Interactive Swagger Docs: `http://localhost:8000/docs`
- Health check: `http://localhost:8000/health`

### 3. Frontend Startup
```bash
cd frontend
npm install
npm run dev
```
- Web Application: `http://localhost:5173`
- Public Acme Solutions Voice Assistant: `http://localhost:5173/voice/acme-solutions`

### 4. Default Seeded Credentials
- **Organization**: Acme Solutions (slug: `acme-solutions`)
- **Admin Email**: `anamtabassum164@gmail.com`
- **Password**: `anam123`

---

## 🐳 Docker Deployment
To run the entire multi-tenant stack with PostgreSQL (pgvector), FastAPI backend, and React frontend:
```bash
docker compose up -d --build
```
- Frontend UI: `http://localhost:5173`
- Backend API: `http://localhost:8000`
- PostgreSQL pgvector: `localhost:5432`

---

## 🧪 Running Automated Tests
```bash
pytest backend/tests -v
```
All tests verify real database persistence, tenant isolation, Argon2id security, deterministic qualification scoring, appointment conflicts, and the voice-to-CRM pipeline.

To execute the complete end-to-end Acme Solutions business scenario:
```bash
python backend/scripts/run_demo_scenario.py
```

# NEXORA AI - System Architecture & Technical Design

## 1. High-Level Architecture Overview

NEXORA AI is built as an enterprise-grade modular monolith designed for high throughput, maintainability, and clean separation of concerns.

```mermaid
flowchart TD
    C[Prospective Customer]
    S[Sales Team]
    F[React Frontend]
    V[Public Voice Assistant]
    D[CRM Dashboard]
    API[FastAPI Backend]
    AUTH[Authentication and RBAC]
    ORG[Organization and Tenant Context]
    VOICE[Voice Processing Service]
    STT[Local Whisper STT]
    AI[AI Conversation Service]
    GEM[Gemini API]
    OAI[OpenAI Fallback]
    TTS[Gemini TTS]
    BST[Browser Speech Synthesis]
    RAG[RAG Retrieval Service]
    EMB[Embedding Service]
    PG[(PostgreSQL)]
    VEC[(pgvector)]
    CRM[CRM Business Services]
    QUAL[Lead Qualification]
    SENT[Sentiment Analysis]
    APPT[Appointment Service]
    SUM[Call Summary Service]

    C --> V
    S --> D
    V --> F
    D --> F
    F --> API
    API --> AUTH
    AUTH --> ORG
    ORG --> VOICE
    ORG --> CRM

    VOICE --> STT
    STT --> AI
    AI --> RAG
    RAG --> EMB
    EMB --> VEC
    RAG --> PG

    AI --> GEM
    GEM -. Retryable failure .-> OAI
    AI --> TTS
    TTS -. Fallback .-> BST

    AI --> QUAL
    AI --> SENT
    QUAL --> CRM
    SENT --> CRM
    VOICE --> SUM
    SUM --> CRM
    CRM --> APPT
    CRM --> PG
    APPT --> PG
    VEC --> PG
```

---

## 2. Customer Voice Workflow Sequence Diagram

This sequence diagram depicts the end-to-end lifecycle of a prospective customer interacting with the AI Voice Sales Assistant:

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Prospective Customer
    participant UI as React Voice Assistant
    participant API as FastAPI Backend
    participant Whisper as Whisper STT Engine
    participant RAG as RAG & pgvector Store
    participant AI as AI Reasoning (Gemini / OpenAI)
    participant Engine as Qualification & Sentiment Engine
    participant CRM as CRM DB (PostgreSQL)

    Customer->>UI: Visits /voice/acme-solutions & clicks Start Call
    UI->>API: POST /api/public/voice/sessions {org_slug: 'acme-solutions'}
    API->>CRM: Create Conversation (status='active')
    API-->>UI: Return session_id, token & spoken greeting text
    UI->>Customer: Plays greeting audio & displays speaking indicator

    Customer->>UI: Speaks inquiry into microphone
    UI->>API: POST /api/public/voice/sessions/{id}/audio (audio blob / transcript)
    API->>Whisper: Transcribe audio bytes locally
    Whisper-->>API: "I want an AI sales automation solution for my company"
    
    API->>CRM: Save customer ConversationMessage
    API->>RAG: Search relevant company chunks (filtered by organization_id)
    RAG-->>API: Top matching pricing & product context
    
    API->>AI: Reason turn with history, company context & RAG ground truth
    alt Gemini API Available
        AI-->>API: Conversational reply + extracted BANT lead info
    else Gemini Error / Rate Limit
        AI->>AI: Fallback to OpenAI API (gpt-4o-mini)
        AI-->>API: Fallback response + provider attribution
    end

    API->>Engine: Deterministic Qualification Scoring (0-100) & Sentiment
    Engine-->>API: Score breakdown, category (Hot/Warm/Cold), quotes
    
    API->>CRM: Sync Lead, match by email/phone, record Activity
    API->>CRM: Save assistant ConversationMessage
    API-->>UI: Return reply_text, audio/TTS instruction, qualification result
    UI->>Customer: Speaks response via TTS & renders transcript

    Customer->>UI: Clicks End Conversation
    UI->>API: POST /api/public/voice/sessions/{id}/end
    API->>CRM: Generate post-call intelligence summary & set status='completed'
    API-->>UI: Return summary, call outcome & next best action
```

---

## 3. Core Subsystems

### A. Authentication & Tenant Isolation
- **Argon2id Password Hashing**: Utilizes memory-hard password hashing parameters (time_cost=2, memory_cost=19MB, parallelism=1) resistant to GPU brute-force attacks.
- **RFC 7519 HS256 JWTs**: Strict cryptographic signing with token expiration and in-memory/DB revocation tracking.
- **Tenant Context Injection**: Every protected route derives `organization_id` strictly from the verified JWT payload. SQL queries explicitly enforce `WHERE organization_id = :org_id`.
- **Public Voice Security**: Customers access the assistant via scoped, short-lived tokens (`type: 'public_voice_session'`) that can only execute voice turns for that specific session without granting any read or write access to internal CRM routes.

### B. Speech-to-Text & Text-to-Speech
- **STT**: `faster-whisper` processes audio chunks locally on CPU/GPU without external vendor lock-in or recurring per-minute charges.
- **Speech Bridge**: Frontend leverages HTML5 MediaRecorder alongside Web Speech recognition as a zero-latency realtime bridge.
- **TTS**: Server returns synthesized audio where supported, with automatic client-side Web Speech Synthesis fallback so speech output works 100% reliably in any environment.

### C. Multi-Provider AI Reasoning & Error Fallback
- **Primary Provider**: Google Gemini API (`gemini-1.5-flash`) for low-latency sales dialogue and structured JSON schema extraction.
- **Fallback Provider**: OpenAI API (`gpt-4o-mini`) automatically invoked when Gemini returns retryable 401, 429 rate limit, or timeout errors.
- **Deterministic SDR Engine**: If external cloud providers exhaust quotas, a built-in rule-based conversational SDR takes over, extracting requirements, evaluating qualification factors, formulating consultative replies, and maintaining full CRM synchronization without crashing.
- **Audit Attribution**: The exact provider used (`gemini`, `openai`, `deterministic_fallback`) is recorded in each message and conversation log.

### D. Grounded RAG Knowledge Base
1. Documents (PDF, TXT, MD) uploaded by admins are validated for size and type.
2. Text is extracted and partitioned into overlapping chunks (400 chars, 50 chars overlap).
3. 128-dimensional normalized embeddings are computed.
4. Chunks are stored in the database scoped by `organization_id`.
5. Customer questions trigger vector similarity search strictly within the company's documents, providing verified ground truth to the AI prompt and preventing hallucinations.

### E. Explainable Lead Qualification
Scored from 0 to 100 based on verified conversational evidence:
- **Clear Business Need**: 25 points
- **Budget Fit**: 20 points
- **Purchase Timeline**: 20 points
- **Decision-Making Authority**: 15 points
- **Product / Service Fit**: 10 points
- **Engagement & Intent**: 10 points
- **Total**: 100 points
- **Classification**: Hot (75–100), Warm (45–74), Cold (0–44).
- **Human Override**: Authorized sales representatives can adjust scores with mandatory audit justification notes.

---

## 4. Scalability Roadmap: Designing for 100,000 Users

### Distinguishing User Scale Metrics
- **100,000 Registered Users**: Total accounts in database. Addressed by standard B-Tree indexing, partition tables, and connection pooling.
- **100,000 Monthly Active Users (MAU)**: Roughly ~3,300 daily active users with low server concurrency. Readily served by 2–4 backend instances.
- **100,000 Concurrent Users**: Active browser web socket / HTTP connections. Requires horizontal backend autoscaling behind an Application Load Balancer (ALB / NGINX).
- **100,000 Simultaneous Voice Sessions**: Requires dedicated audio transcoding clusters, edge WebRTC gateways, and distributed Whisper worker pools.

### Architectural Evolution Steps
1. **Stateless Backend Nodes**: FastAPI instances maintain zero session state in local memory.
2. **Database Connection Pooling**: PgBouncer sits before PostgreSQL to multiplex thousands of client connections into a controlled connection pool.
3. **Read Replicas**: Route heavy analytical dashboard read queries to PostgreSQL read replicas, reserving the primary node for transactional CRM writes.
4. **Independent Whisper Worker Pool**: Separate CPU/GPU intensive speech recognition into dedicated background consumer nodes.
5. **PostgreSQL-Backed Durable Queue**: For long-running document embeddings and analytical aggregation, use a PostgreSQL SKIP LOCKED queue pattern (avoiding Redis per architectural constraints).

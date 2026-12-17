# NEXORA AI - Technical Interview & Architecture Defense Guide

This guide is designed to help any engineer or student thoroughly explain, defend, and walk through every critical architectural and AI decision made in NEXORA AI during a technical interview.

---

## 1. The Core Business Problem

### "Why does NEXORA AI exist and what problem does it solve?"
**Model Answer:**
> "Imagine a mid-sized B2B company receiving 1,000 incoming customer inquiries every day. Human sales representatives face three major bottlenecks:
> 1. **Response Latency**: Prospects expect instant responses; delays cause high bounce rates and lost deals.
> 2. **Repetitive Qualification Burnout**: SDRs spend 80% of their day asking repetitive BANT qualification questions (Budget, Authority, Need, Timeline) rather than closing deals.
> 3. **Manual CRM Hygiene**: Call notes, sentiment, and scheduling details are often forgotten or poorly documented.
>
> NEXORA AI solves this by serving as the autonomous front-line voice sales assistant. A customer visits a company's public voice link (`/voice/:orgSlug`), talks directly with an AI SDR that answers product questions using grounded company documents (RAG), qualifies them objectively using an explainable 0–100 score, books a consultation calendar slot, and syncs all conversation records, sentiment, and summaries automatically into our built-in CRM."

---

## 2. Architecture & Design Rationale

### Q1: "Why did you build a Modular Monolith rather than microservices?"
**Key Points:**
- **Premature Distribution Pitfall**: Microservices introduce network serialization overhead, distributed transactions, 2-phase commits, deployment complexity, and eventual consistency issues.
- **Shared Domain Context**: The Voice Assistant and the CRM share the exact same core models: Organizations, Leads, Conversations, and Appointments.
- **Clean Boundaries**: Modules in `backend/app/services/` (`voice_service`, `ai_service`, `rag_service`, `qualification_service`, `appointment_service`, `lead_service`) are strictly decoupled and communicate via clean method interfaces. If Whisper processing or AI orchestration ever needs to scale independently, it can be extracted into a dedicated worker service without refactoring business logic.

### Q2: "How does NEXORA AI enforce multi-tenant isolation?"
**Key Points:**
- **Tenant Context Injection**: Every authenticated request passes through FastAPI dependencies (`get_current_user`, `get_current_org_id`).
- **Organization Scoping**: The `organization_id` is extracted strictly from the cryptographically verified JWT payload (never trusted from user-supplied query strings or body parameters).
- **SQL Level Guarantee**: Every database query explicitly applies `WHERE organization_id = current_org_id`.
- **Public Voice Security**: Public customers never access CRM routes. When a customer initiates a voice session, a short-lived token (`type: 'public_voice_session'`) is generated that is strictly bound to that single `session_id` and `organization_id`.
- **Knowledge Isolation**: In RAG retrieval, vector search explicitly joins and filters on `KnowledgeChunk.organization_id == org_id`, preventing any cross-tenant data leakage.

### Q3: "Why is Redis prohibited in this project?"
**Key Points:**
- **Operational Simplicity**: Introducing Redis or Celery adds an external operational dependency, cache invalidation complexity, and synchronization overhead for an MVP.
- **Lightweight Async**: FastAPI's native `BackgroundTasks` cleanly handles post-call summary generation and logging without requiring an external broker.
- **Durable Alternative**: For future durable asynchronous jobs, PostgreSQL's `FOR UPDATE SKIP LOCKED` pattern provides transactional, zero-dependency job queues with ACID guarantees directly inside the primary database.

---

## 3. AI & Voice Engineering Decisions

### Q4: "Why use local Whisper STT instead of a hosted cloud transcription API?"
**Key Points:**
- **Cost Efficiency**: Hosted cloud speech APIs charge between $0.006 to $0.024 per minute. For 1,000 daily calls of 5 minutes each, hosted APIs cost $900–$3,600/month. Local Whisper operates at $0 per-minute compute cost.
- **Data Privacy & Compliance**: Audio stays within the organization's infrastructure rather than being piped to third-party transcription vendors.
- **Short Audio Turns**: For MVP reliability, we process short conversational turns (audio chunks) rather than pretending to maintain unstable continuous bidirectional WebRTC streaming.

### Q5: "How does the Multi-Provider AI Fallback work?"
**Key Points:**
- **Primary Provider (Gemini API)**: Uses `gemini-1.5-flash` for high-speed, cost-effective reasoning and structured JSON output.
- **Fallback Trigger**: If Gemini encounters a 401 unauthorized, 429 rate limit, 5xx outage, or network timeout, it raises `GeminiUnavailableError`.
- **Secondary Provider (OpenAI API)**: The fallback service (`gpt-4o-mini`) is immediately called with the identical system prompt and JSON schema.
- **Deterministic SDR Safety Net**: If both cloud providers exhaust API quotas or experience network disruption, NEXORA AI falls back to a deterministic rule-based SDR engine that extracts BANT details using NLP heuristics, formulates consultative replies, and maintains full CRM synchronization without crashing.
- **Transparency**: Every conversation and message records the exact provider used (`gemini`, `openai`, or `deterministic_fallback`) and whether fallback was triggered.

### Q6: "Why is Lead Qualification deterministic rather than LLM-generated?"
**Key Points:**
- **Explainability & Trust**: Enterprise sales managers will not trust a black-box AI score. An LLM might give 85 to one customer and 40 to an identical customer due to stochastic temperature variance.
- **Deterministic Scoring Matrix (0–100)**:
  - Clear Business Need: 25 pts
  - Budget Fit: 20 pts
  - Purchase Timeline: 20 pts
  - Decision Authority: 15 pts
  - Product Fit: 10 pts
  - Engagement & Intent: 10 pts
- **AI as Evidence Extractor, Backend as Judge**: The AI extracts the exact customer quotes (evidence), but the backend calculates the point score using deterministic logic.
- **Human In The Loop**: Sales reps can override scores, which automatically creates an immutable audit log entry documenting previous score, new score, and mandatory justification reason.

### Q7: "How does RAG prevent AI hallucinations?"
**Key Points:**
- **Ground Truth Grounding**: Uploaded company documents (pricing guides, SLAs, product specs) are chunked and embedded using normalized vector representations in PostgreSQL/pgvector.
- **Context Injection**: When a customer asks about enterprise pricing, the top matching chunks are retrieved and prepended to the prompt under strict system instructions: *"Ground your answer exclusively in the verified knowledge above. If not verified, state that you will connect them with a human specialist."*

---

## 4. Scalability: Designing for 100,000 Users

### Q8: "How would you scale this system from an MVP to 100,000 users?"
**Key Distinction:**
In technical interviews, always clarify the metric:
1. **100,000 Registered Users**: Trivial for PostgreSQL; requires clean B-Tree indexes on `organization_id`, `email`, and foreign keys.
2. **100,000 Monthly Active Users (MAU)**: Represents ~3,300 daily active users, typically generating ~5–10 requests per second. A single well-tuned FastAPI instance with Uvicorn workers easily handles this load.
3. **100,000 Concurrent Users**: Requires horizontal scaling:
   - Stateless FastAPI containers behind an Application Load Balancer (ALB / NGINX).
   - PgBouncer for database connection multiplexing.
   - PostgreSQL Read Replicas for read-heavy CRM dashboards.
4. **100,000 Simultaneous Voice Sessions**:
   - Audio processing must be completely decoupled from the web tier.
   - Dedicated GPU-backed Whisper worker clusters auto-scaled on queue depth.
   - Edge WebRTC media gateways terminating audio close to the user geographically.

---

## 5. Security Architecture Summary
- **Password Security**: Argon2id (RFC 9106) with memory-hard parameters.
- **Token Security**: HS256 JWTs with explicit expiration (`exp`), issued-at (`iat`), unique IDs (`jti`), and revocation tracking.
- **Audit Logging**: Every sensitive action (login, lead creation, score override, AI fallback) writes an audit record to the `audit_logs` table.
- **File Validation**: Strict file type whitelisting (`.wav`, `.mp3`, `.pdf`, `.txt`) and 25MB payload size limits.

# NEXORA AI - REST API Documentation

Base URL: `http://localhost:8000/api`

---

## 1. Authentication & Tenant Authorization

### POST `/auth/register`
Create a new tenant organization and primary administrator account.
- **Request Body**:
```json
{
  "name": "Sarah Connor",
  "email": "sarah@cyberdyne.com",
  "password": "SecurePassword123!",
  "organization_name": "Cyberdyne Systems",
  "organization_slug": "cyberdyne-systems",
  "role": "admin"
}
```
- **Response (200 OK)**:
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
  "token_type": "bearer",
  "user": {
    "id": "c1a2b3c4-...",
    "organization_id": "org-9988-...",
    "organization_name": "Cyberdyne Systems",
    "organization_slug": "cyberdyne-systems",
    "name": "Sarah Connor",
    "email": "sarah@cyberdyne.com",
    "role": "admin",
    "is_active": true
  }
}
```

### POST `/auth/login`
Authenticate using email and Argon2id password.
- **Response (200 OK)**: Returns `access_token` and `refresh_token`.

### GET `/auth/me`
Retrieve currently authenticated user profile and organization details.
- **Headers**: `Authorization: Bearer <token>`

---

## 2. Public Voice Assistant Endpoints

*(Zero authentication required for prospective customers; protected via temporary session tokens)*

### GET `/public/voice/organizations/{slug}`
Retrieve public organization branding and greeting for voice assistant UI.
- **Response (200 OK)**:
```json
{
  "id": "org-uuid",
  "name": "Acme Solutions",
  "slug": "acme-solutions",
  "description": "Enterprise AI Sales Automation",
  "greeting": "Hello! Welcome to Acme Solutions. I'm your AI sales assistant. How can I help your business today?",
  "working_hours": "09:00 - 18:00 UTC"
}
```

### POST `/public/voice/sessions`
Start a new customer voice conversation session.
- **Request Body**:
```json
{
  "org_slug": "acme-solutions"
}
```
- **Response (200 OK)**:
```json
{
  "session_id": "voice_709eeb0143e94200",
  "conversation_id": "conv-uuid",
  "organization_name": "Acme Solutions",
  "organization_slug": "acme-solutions",
  "token": "scoped-session-jwt",
  "greeting_text": "Hello! Welcome to Acme Solutions...",
  "greeting_audio_url": null
}
```

### POST `/public/voice/sessions/{session_id}/messages`
Send text/speech turn to the AI Sales Assistant.
- **Headers**: `X-Session-Token: <token>`
- **Request Body**:
```json
{
  "message_text": "I run a marketing agency with 500 daily inquiries and need sales automation."
}
```
- **Response (200 OK)**:
```json
{
  "user_transcript": "I run a marketing agency with 500 daily inquiries...",
  "reply_text": "Understood. What is your expected monthly budget for an AI sales solution?",
  "reply_audio_url": null,
  "ai_provider": "gemini",
  "extracted_info": {
    "requirements": "Automation for 500 daily inquiries",
    "industry": "Marketing Agency"
  },
  "qualification": {
    "score": 60,
    "category": "Warm",
    "breakdown": {
      "clear_need": 25,
      "budget_fit": 0,
      "purchase_timeline": 0,
      "decision_authority": 15,
      "product_fit": 10,
      "engagement_intent": 10,
      "total": 60
    }
  },
  "sentiment": "Positive",
  "suggested_action": "Ask for budget details",
  "is_completed": false
}
```

### POST `/public/voice/sessions/{session_id}/audio`
Upload recorded customer audio blob (`multipart/form-data`) for local Whisper speech recognition.
- **Headers**: `X-Session-Token: <token>`
- **Form Data**: `audio_file` (Binary .wav, .webm), `transcript` (Optional fallback text)

### POST `/public/voice/sessions/{session_id}/end`
Customer concludes conversation. Triggers post-call intelligence summary.
- **Response (200 OK)**:
```json
{
  "status": "completed",
  "conversation_id": "conv-uuid",
  "summary": {
    "summary": "Voice consultation covered customer needs and solution fit over 6 turns.",
    "outcome": "Qualified",
    "next_best_action": "Schedule solution architecture demo",
    "duration_seconds": 94,
    "sentiment": "Positive",
    "qualification_score": 85
  }
}
```

---

## 3. Leads Management

### GET `/leads`
List all leads for the organization with search, filtering, and pagination.
- **Headers**: `Authorization: Bearer <token>`
- **Query Parameters**:
  - `search`: Filter by name, email, or company.
  - `category`: Filter by `'Hot'`, `'Warm'`, or `'Cold'`.
  - `status`: Filter by `'new'`, `'contacted'`, `'qualified'`, `'lost'`.
  - `skip`: Pagination offset (default 0).
  - `limit`: Pagination page size (default 50).

### POST `/leads/{id}/override`
Human representative overrides the AI qualification score with an audit record.
- **Request Body**:
```json
{
  "score": 92,
  "category": "Hot",
  "reason": "Spoke directly with CEO on phone; confirmed enterprise budget of $4,000/mo."
}
```

---

## 4. Sales Pipeline & Deals

### GET `/deals`
Retrieve pipeline deals. Filterable by `?stage=new|qualified|won|etc.`

### POST `/deals`
Create a new deal opportunity.

### PATCH `/deals/{id}`
Update deal details or advance Kanban stage.

---

## 5. Appointments & Calendar

### GET `/appointments`
List upcoming and completed consultations.

### POST `/appointments`
Schedule an appointment with automated conflict detection.
- **Request Body**:
```json
{
  "customer_name": "Mark Sterling",
  "customer_email": "mark@sterlingmedia.test",
  "scheduled_at": "2026-11-28T15:00:00Z",
  "purpose": "Solution Architecture & Custom Rollout Demo",
  "lead_id": "lead-uuid"
}
```
- **Error Response (409 Conflict)**: Returned if the slot within buffer minutes is already booked.

---

## 6. Knowledge Base & Grounded RAG

### POST `/knowledge/documents`
Upload knowledge document (`multipart/form-data`) for text extraction, chunking, and vector embedding.

### POST `/knowledge/query`
Test vector similarity search against the organization's stored chunks.
- **Request Body**:
```json
{
  "query": "What are your enterprise package pricing and SLA?",
  "top_k": 3
}
```

---

## 7. Executive Dashboard

### GET `/dashboard/summary`
Calculates live KPIs from database records:
```json
{
  "total_leads": 12,
  "new_leads": 4,
  "hot_leads": 5,
  "warm_leads": 4,
  "cold_leads": 3,
  "total_conversations": 14,
  "total_appointments": 6,
  "conversion_rate": 75.0,
  "pipeline_overview": [...],
  "sentiment_distribution": [...],
  "recent_activities": [...]
}
```

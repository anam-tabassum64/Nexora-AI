# NEXORA AI - Database Schema & Relational Models

## 1. Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    ORGANIZATIONS ||--o{ USERS : "has"
    ORGANIZATIONS ||--o{ LEADS : "owns"
    ORGANIZATIONS ||--o{ COMPANIES : "manages"
    ORGANIZATIONS ||--o{ CONTACTS : "manages"
    ORGANIZATIONS ||--o{ DEALS : "tracks"
    ORGANIZATIONS ||--o{ CONVERSATIONS : "records"
    ORGANIZATIONS ||--o{ APPOINTMENTS : "schedules"
    ORGANIZATIONS ||--o{ ACTIVITIES : "logs"
    ORGANIZATIONS ||--o{ KNOWLEDGE_DOCUMENTS : "stores"
    ORGANIZATIONS ||--o{ AUDIT_LOGS : "audits"

    USERS ||--o{ LEADS : "assigned_to"
    USERS ||--o{ DEALS : "manages"
    USERS ||--o{ APPOINTMENTS : "attends"
    USERS ||--o{ ACTIVITIES : "performs"

    COMPANIES ||--o{ CONTACTS : "employs"
    COMPANIES ||--o{ LEADS : "associated_with"
    COMPANIES ||--o{ DEALS : "associated_with"

    LEADS ||--o{ CONVERSATIONS : "has"
    LEADS ||--o{ DEALS : "advances_to"
    LEADS ||--o{ APPOINTMENTS : "books"
    LEADS ||--o{ ACTIVITIES : "generates"

    CONVERSATIONS ||--o{ CONVERSATION_MESSAGES : "contains"
    CONVERSATIONS ||--o{ APPOINTMENTS : "triggers"

    KNOWLEDGE_DOCUMENTS ||--o{ KNOWLEDGE_CHUNKS : "chunked_into"

    ORGANIZATIONS {
        string id PK "UUID"
        string name "Company Name"
        string slug UK "Unique Subdomain/Path"
        text description "Overview"
        json settings "Working hours, greeting"
        datetime created_at
    }

    USERS {
        string id PK "UUID"
        string organization_id FK "Tenant ID"
        string name "Full Name"
        string email "Email Address"
        string password_hash "Argon2id Hash"
        string role "admin | sales_manager | sales_rep"
        boolean is_active
        datetime created_at
    }

    LEADS {
        string id PK "UUID"
        string organization_id FK
        string assigned_user_id FK
        string company_id FK
        string name "Prospect Name"
        string email
        string phone
        string company_name
        string industry
        string source "voice_assistant | web | manual"
        string status "new | contacted | qualified | lost"
        integer qualification_score "0-100"
        string qualification_category "Hot | Warm | Cold"
        string sentiment "Positive | Neutral | Negative"
        text requirements
        string budget
        string purchase_timeline
        string decision_authority
        text current_solution
        text pain_points
        json score_breakdown "Factor points"
        json score_evidence "Conversation quotes"
        json missing_fields "Unverified factors"
        json human_override "Audit record of changes"
        datetime created_at
        datetime updated_at
    }

    CONVERSATIONS {
        string id PK "UUID"
        string organization_id FK
        string lead_id FK
        string session_id UK "Public Session Identifier"
        string status "active | completed"
        datetime started_at
        datetime ended_at
        integer duration_seconds
        text summary
        json key_information
        string sentiment
        text sentiment_evidence
        json qualification_result
        string ai_provider "gemini | openai | fallback"
        boolean fallback_triggered
        string next_best_action
        string call_outcome
        datetime created_at
    }

    CONVERSATION_MESSAGES {
        string id PK "UUID"
        string conversation_id FK
        string speaker "customer | assistant | system"
        text message_text
        string audio_path
        datetime timestamp
        json msg_metadata
    }

    DEALS {
        string id PK "UUID"
        string organization_id FK
        string lead_id FK
        string company_id FK
        string assigned_user_id FK
        string title "Deal Name"
        float amount "Opportunity Value"
        string currency "USD"
        string stage "new...won/lost"
        datetime expected_close_date
        datetime created_at
    }

    APPOINTMENTS {
        string id PK "UUID"
        string organization_id FK
        string lead_id FK
        string conversation_id FK
        string assigned_user_id FK
        string customer_name
        string customer_email
        string customer_phone
        datetime scheduled_at
        string timezone
        string status "scheduled | completed | cancelled"
        string purpose
        text meeting_notes
        datetime created_at
    }

    KNOWLEDGE_DOCUMENTS {
        string id PK "UUID"
        string organization_id FK
        string filename
        string file_type "pdf | txt | md | docx"
        integer file_size
        string processing_status "pending | processed | failed"
        integer chunk_count
        text error_message
        datetime created_at
    }

    KNOWLEDGE_CHUNKS {
        string id PK "UUID"
        string organization_id FK
        string document_id FK
        integer chunk_index
        text chunk_text
        json embedding_json "Normalized 128D/pgvector"
        integer token_count
        datetime created_at
    }

    ACTIVITIES {
        string id PK "UUID"
        string organization_id FK
        string lead_id FK
        string user_id FK
        string activity_type "call | meeting | email | note | task"
        string title
        text description
        datetime due_at
        datetime completed_at
        datetime created_at
    }

    AUDIT_LOGS {
        string id PK "UUID"
        string organization_id FK
        string user_id FK
        string action "override_score | login | create"
        string entity_type "lead | deal | user"
        string entity_id
        json details
        string ip_address
        datetime created_at
    }
```

---

## 2. Table Specifications & Indexes

### `organizations`
- `id` (VARCHAR(36), PK): UUID.
- `name` (VARCHAR(255), NOT NULL): Organization display name.
- `slug` (VARCHAR(100), UNIQUE, INDEX): Subdomain/URL identifier for public voice assistant.
- `settings` (JSON): Operating hours, default voice greeting, target industries.
- `created_at` (DATETIME): Timestamp.

### `users`
- `id` (VARCHAR(36), PK): UUID.
- `organization_id` (VARCHAR(36), FK -> organizations.id, ON DELETE CASCADE, INDEX).
- `name` (VARCHAR(255), NOT NULL).
- `email` (VARCHAR(255), NOT NULL, INDEX).
- `password_hash` (VARCHAR(255), NOT NULL): Argon2id password hash.
- `role` (VARCHAR(50), NOT NULL): `'admin'`, `'sales_manager'`, `'sales_rep'`.
- `is_active` (BOOLEAN, DEFAULT TRUE).
- Unique Composite Index: `(organization_id, email)`.

### `leads`
- `id` (VARCHAR(36), PK): UUID.
- `organization_id` (VARCHAR(36), FK -> organizations.id, INDEX).
- `assigned_user_id` (VARCHAR(36), FK -> users.id, ON DELETE SET NULL, INDEX).
- `company_id` (VARCHAR(36), FK -> companies.id, ON DELETE SET NULL, INDEX).
- `name` (VARCHAR(255), NOT NULL, INDEX).
- `email` (VARCHAR(255), NULLABLE, INDEX).
- `phone` (VARCHAR(50), NULLABLE).
- `source` (VARCHAR(50), DEFAULT `'voice_assistant'`, INDEX).
- `status` (VARCHAR(50), DEFAULT `'new'`, INDEX): `'new'`, `'contacted'`, `'qualified'`, `'lost'`.
- `qualification_score` (INTEGER, DEFAULT 0, INDEX): 0 to 100.
- `qualification_category` (VARCHAR(20), DEFAULT `'Cold'`, INDEX): `'Hot'`, `'Warm'`, `'Cold'`.
- `sentiment` (VARCHAR(20), DEFAULT `'Neutral'`, INDEX).
- `score_breakdown` (JSON): Points per factor.
- `score_evidence` (JSON): Exact quote extracts from conversation.
- `missing_fields` (JSON): Array of unverified factors.
- `human_override` (JSON): Audit history of representative overrides.
- Composite Indexes: `(organization_id, status)`, `(organization_id, qualification_score)`.

### `conversations` & `conversation_messages`
- `conversations.id` (VARCHAR(36), PK).
- `session_id` (VARCHAR(64), UNIQUE, INDEX): Public customer session identifier.
- `organization_id` (VARCHAR(36), FK -> organizations.id, INDEX).
- `lead_id` (VARCHAR(36), FK -> leads.id, ON DELETE SET NULL, INDEX).
- `status` (VARCHAR(30), DEFAULT `'active'`).
- `ai_provider` (VARCHAR(50)): `'gemini'`, `'openai'`, `'deterministic_fallback'`.
- `fallback_triggered` (BOOLEAN, DEFAULT FALSE).
- `conversation_messages.conversation_id` (VARCHAR(36), FK -> conversations.id, ON DELETE CASCADE, INDEX).
- `speaker` (VARCHAR(20)): `'customer'`, `'assistant'`, `'system'`.
- `message_text` (TEXT, NOT NULL).
- `timestamp` (DATETIME, INDEX).

### `knowledge_documents` & `knowledge_chunks`
- `knowledge_documents.id` (VARCHAR(36), PK).
- `organization_id` (VARCHAR(36), FK -> organizations.id, INDEX).
- `filename` (VARCHAR(255), NOT NULL).
- `file_type` (VARCHAR(50)): `'pdf'`, `'txt'`, `'md'`, `'docx'`.
- `processing_status` (VARCHAR(30)): `'pending'`, `'processing'`, `'processed'`, `'failed'`.
- `knowledge_chunks.document_id` (VARCHAR(36), FK -> knowledge_documents.id, ON DELETE CASCADE, INDEX).
- `organization_id` (VARCHAR(36), FK -> organizations.id, INDEX).
- `chunk_text` (TEXT, NOT NULL).
- `embedding_json` (JSON): Normalized vector representation for cosine distance similarity.
- Composite Index: `(organization_id, document_id)`.

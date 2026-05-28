# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Contract Lifecycle Management (CLM) · Created: 2026-05-12

## Philosophy

This model treats every change to every entity as an immutable event appended to a central event store. The event store is the single source of truth; all queryable state — contracts, clauses, obligations, approvals — is derived by replaying events into materialised read models (projections). This is the Command Query Responsibility Segregation (CQRS) pattern: commands produce events, queries read projections.

The event-sourced approach is a natural fit for CLM because contracts are inherently temporal, audit-sensitive documents. Every redline, every approval, every status change must be reconstructable for compliance evidence (SOX, SOC 2, ISO 27001). Rather than bolting an audit log onto a mutable relational schema, this model makes auditability the foundational architectural property: the audit trail is not a secondary table — it is the database itself.

Real-world systems that use event sourcing for document-centric workflows include banking transaction ledgers, insurance claims processing systems, and government document registries where immutability and temporal reconstruction are regulatory requirements. Microsoft's Azure Architecture Centre and AWS Prescriptive Guidance both recommend event sourcing for systems requiring full audit trails and temporal queries.

**Best for:** Organisations where complete, tamper-evident audit trails are the primary requirement — particularly regulated industries (finance, pharma, government contracting) where auditors need to answer "what was the state of this contract on date X?" and "who changed what, when, and why?" with absolute certainty.

**Trade-offs:**
- (+) Complete, immutable audit trail by design — every state change is a permanent record
- (+) Temporal queries are trivial — replay events to any point in time to see historical state
- (+) AI analytics on change patterns — event streams enable ML models to detect anomalies, predict delays, and score risk from behavioural data
- (+) Decoupled read/write scaling — event ingestion and query projections scale independently
- (+) Compliance evidence is effortless — SOX, SOC 2, ISO 27001 audit evidence is the event store itself
- (-) Higher implementation complexity — developers must think in events rather than CRUD
- (-) Eventual consistency between event store and projections — read models may lag writes
- (-) Projection rebuilds can be slow for large event volumes — requires careful partitioning
- (-) Simple queries that would be a single SELECT in a relational model require reading from projections
- (-) Schema evolution of events requires careful versioning (upcasting)

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| OASIS eContracts v1.0 | Document structure events (`SectionAdded`, `ClauseUpdated`) follow eContracts hierarchical model |
| OCDS v1.1.5 | The OCDS release/record pattern directly mirrors event sourcing — each OCDS release is an event, each record is a projection |
| ISO/IEC 27001 | Immutable event store satisfies ISO 27001 change management and access control audit requirements |
| SOX / SOC 2 Type II | Event store provides tamper-evident, timestamped evidence of every approval and signatory action |
| eIDAS / ESIGN / UETA | Signature events capture full provenance chain including certificate details and timestamp authority |
| GDPR / CCPA | Crypto-erasure pattern: encrypt PII fields per data subject; destroy key on erasure request without deleting events |
| ISO 19005 (PDF/A) | Document storage events track archive format compliance |
| RFC 3126 | Long-term electronic signature events store certificate chains and timestamp authority proofs |
| IACCM/WorldCC | Playbook deviation events reference WorldCC clause benchmarks |

---

## Event Store

### Core Event Tables

```sql
-- The immutable event store — the single source of truth
CREATE TABLE events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    stream_id       UUID NOT NULL,             -- aggregate root ID (contract, template, etc.)
    stream_type     VARCHAR(50) NOT NULL,       -- 'contract', 'template', 'playbook', 'organisation'
    event_type      VARCHAR(100) NOT NULL,      -- e.g., 'ContractCreated', 'ClauseReviewed'
    event_version   INTEGER NOT NULL,           -- schema version of this event type
    sequence_number BIGINT NOT NULL,            -- position within the stream
    global_position BIGSERIAL,                 -- global ordering across all streams
    
    -- Event payload
    data            JSONB NOT NULL,             -- the event-specific data
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- metadata example:
    -- {
    --   "user_id": "...",
    --   "ip_address": "192.168.1.1",
    --   "user_agent": "Mozilla/5.0...",
    --   "correlation_id": "...",
    --   "causation_id": "..."
    -- }
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    -- Uniqueness constraint ensures no duplicate events per stream position
    UNIQUE(stream_id, sequence_number)
);

-- Partitioned by month for performance on large event volumes
-- In production, consider range partitioning on created_at

CREATE INDEX idx_events_stream ON events(stream_id, sequence_number);
CREATE INDEX idx_events_tenant ON events(tenant_id);
CREATE INDEX idx_events_type ON events(event_type);
CREATE INDEX idx_events_global ON events(global_position);
CREATE INDEX idx_events_created ON events(created_at);

-- Snapshots — periodic state snapshots to avoid replaying entire streams
CREATE TABLE snapshots (
    stream_id       UUID NOT NULL,
    stream_type     VARCHAR(50) NOT NULL,
    sequence_number BIGINT NOT NULL,           -- last event included in this snapshot
    state           JSONB NOT NULL,            -- the aggregate state at this point
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, sequence_number)
);
```

### Event Type Catalogue

The following event types define the CLM domain. Each event type has a versioned JSON schema.

```sql
-- Event type registry (for documentation and schema validation)
CREATE TABLE event_type_registry (
    event_type      VARCHAR(100) PRIMARY KEY,
    stream_type     VARCHAR(50) NOT NULL,
    current_version INTEGER NOT NULL DEFAULT 1,
    json_schema     JSONB NOT NULL,            -- JSON Schema for validation
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**Contract Lifecycle Events:**

```
ContractCreated          — initial contract creation with metadata
ContractUpdated          — field-level changes to contract metadata
ContractStatusChanged    — status transitions (draft → review → negotiation → ...)
ContractAssigned         — ownership change
ContractLinked           — linked to another contract (amendment, renewal, parent)
ContractArchived         — moved to archive
ContractDeleted          — soft delete (event, not physical deletion)
```

**Example: ContractCreated event data payload:**
```json
{
    "contract_number": "CLM-2026-00142",
    "title": "Master Services Agreement — Acme Corp",
    "contract_type": "msa",
    "parties": [
        {"organisation_id": "org-uuid-1", "role": "service_provider", "is_counterparty": false},
        {"organisation_id": "org-uuid-2", "role": "client", "is_counterparty": true}
    ],
    "total_value": 250000.00,
    "currency": "USD",
    "governing_law": "US",
    "governing_law_subdivision": "US-DE",
    "effective_date": "2026-07-01",
    "expiry_date": "2028-06-30",
    "owner_user_id": "user-uuid-1",
    "intake_submission_id": "submission-uuid-1"
}
```

**Document Events:**
```
DocumentUploaded         — new document version added
DocumentVersionCreated   — explicit version bump
DocumentRedlined         — redlined version created from source
DocumentCommentAdded     — inline comment added
DocumentCommentResolved  — inline comment resolved
DocumentArchived         — marked for long-term archival (PDF/A)
```

**Clause & Playbook Events:**
```
ClauseExtracted          — AI or manual clause extraction from contract
ClauseReviewed           — reviewer accepted/rejected/redlined a clause
ClauseDeviationDetected  — AI detected deviation from playbook
RedlineSuggested         — AI proposed replacement text
PlaybookPositionCreated  — new clause position added to playbook
PlaybookPositionUpdated  — existing position modified
ClauseLibraryEntryAdded  — new clause added to library
```

**Example: ClauseDeviationDetected event data payload:**
```json
{
    "contract_id": "contract-uuid-1",
    "clause_type": "limitation_of_liability",
    "extracted_text": "Provider's total liability shall not exceed the fees paid in the preceding 6 months.",
    "matched_library_clause_id": "clause-uuid-1",
    "deviation_level": "moderate",
    "deviation_explanation": "Playbook preferred position limits liability to 12 months of fees. Counterparty proposes 6 months — 50% reduction in liability cap.",
    "suggested_redline": "Provider's total liability shall not exceed the fees paid in the preceding 12 months.",
    "risk_score": 45.00,
    "confidence_score": 0.9234,
    "playbook_position": "preferred",
    "worldcc_reference": "WCC-LOL-001"
}
```

**Approval Events:**
```
ApprovalRequested        — approval step triggered
ApprovalGranted          — approver approved
ApprovalRejected         — approver rejected with reason
ApprovalEscalated        — escalated to next level
ApprovalDelegated        — delegated to another user
```

**Signature Events:**
```
SignatureRequested       — signature request created
SignatureEnvelopeSent    — e-sign envelope dispatched
SignatureViewed          — recipient viewed the document
SignatureSigned          — recipient signed
SignatureDeclined        — recipient declined with reason
SignatureVoided          — envelope voided
SignatureCompleted       — all parties signed; contract fully executed
```

**Obligation Events:**
```
ObligationExtracted      — AI extracted obligation from contract
ObligationCreated        — manual obligation creation
ObligationUpdated        — obligation details changed
ObligationCompleted      — obligation fulfilled
ObligationOverdue        — obligation passed due date unfulfilled
ObligationWaived         — obligation explicitly waived
ObligationAlertTriggered — reminder/escalation alert fired
RenewalAlertTriggered    — contract renewal window alert
```

---

## Read Model Projections

Projections are materialised views rebuilt from events. Each projection is a regular PostgreSQL table optimised for specific query patterns.

### Contract Projection (Current State)

```sql
-- Materialised read model: current contract state
CREATE TABLE proj_contracts (
    id              UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    contract_number VARCHAR(100) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    contract_type   VARCHAR(50) NOT NULL,
    status          VARCHAR(50) NOT NULL,
    priority        VARCHAR(20),
    
    -- Financial
    total_value     NUMERIC(18,2),
    currency        CHAR(3),
    
    -- Dates
    effective_date  DATE,
    expiry_date     DATE,
    execution_date  DATE,
    renewal_date    DATE,
    notice_period_days INTEGER,
    auto_renew      BOOLEAN DEFAULT false,
    
    -- Jurisdiction
    governing_law   CHAR(2),
    governing_law_subdivision VARCHAR(10),
    
    -- Ownership
    owner_user_id   UUID,
    owner_name      VARCHAR(255),              -- denormalized for read performance
    created_by      UUID,
    
    -- AI analysis
    risk_score      NUMERIC(5,2),
    ai_summary      TEXT,
    clause_count    INTEGER DEFAULT 0,         -- denormalized count
    deviation_count INTEGER DEFAULT 0,         -- denormalized count
    obligation_count INTEGER DEFAULT 0,        -- denormalized count
    
    -- Parties (denormalized for search)
    party_names     TEXT[],                    -- all party names for search
    counterparty_names TEXT[],                 -- counterparty names
    
    -- Event tracking
    last_event_sequence BIGINT NOT NULL,       -- last processed event
    last_event_at   TIMESTAMPTZ NOT NULL,
    
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL,
    UNIQUE(tenant_id, contract_number)
);
CREATE INDEX idx_proj_contracts_tenant ON proj_contracts(tenant_id);
CREATE INDEX idx_proj_contracts_status ON proj_contracts(tenant_id, status);
CREATE INDEX idx_proj_contracts_expiry ON proj_contracts(expiry_date);
CREATE INDEX idx_proj_contracts_risk ON proj_contracts(tenant_id, risk_score DESC);
CREATE INDEX idx_proj_contracts_parties ON proj_contracts USING GIN(party_names);
CREATE INDEX idx_proj_contracts_counterparties ON proj_contracts USING GIN(counterparty_names);
```

### Obligation Dashboard Projection

```sql
-- Materialised read model: obligation tracking dashboard
CREATE TABLE proj_obligations (
    id              UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    contract_id     UUID NOT NULL,
    contract_number VARCHAR(100) NOT NULL,     -- denormalized
    contract_title  VARCHAR(500) NOT NULL,     -- denormalized
    
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    obligation_type VARCHAR(50) NOT NULL,
    
    obligor_name    VARCHAR(500),              -- denormalized
    obligee_name    VARCHAR(500),              -- denormalized
    owner_user_id   UUID,
    owner_name      VARCHAR(255),              -- denormalized
    
    due_date        DATE,
    recurrence      VARCHAR(50),
    next_due_date   DATE,                      -- computed for recurring obligations
    lead_time_days  INTEGER,
    
    status          VARCHAR(30) NOT NULL,
    days_until_due  INTEGER,                   -- computed, updated by projection
    is_overdue      BOOLEAN DEFAULT false,     -- computed flag
    
    financial_value NUMERIC(18,2),
    currency        CHAR(3),
    
    source_text     TEXT,
    extraction_method VARCHAR(30),
    confidence_score NUMERIC(5,4),
    
    last_event_sequence BIGINT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);
CREATE INDEX idx_proj_obligations_tenant ON proj_obligations(tenant_id);
CREATE INDEX idx_proj_obligations_contract ON proj_obligations(contract_id);
CREATE INDEX idx_proj_obligations_due ON proj_obligations(due_date) WHERE status IN ('pending', 'in_progress');
CREATE INDEX idx_proj_obligations_overdue ON proj_obligations(tenant_id) WHERE is_overdue = true;
CREATE INDEX idx_proj_obligations_owner ON proj_obligations(owner_user_id, status);
```

### Portfolio Risk Projection

```sql
-- Materialised read model: portfolio-level risk analytics
CREATE TABLE proj_portfolio_risk (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    
    -- Aggregation dimensions
    clause_type     VARCHAR(100) NOT NULL,
    deviation_level VARCHAR(30) NOT NULL,
    governing_law   CHAR(2),
    contract_type   VARCHAR(50),
    
    -- Aggregated metrics
    contract_count  INTEGER NOT NULL DEFAULT 0,
    clause_count    INTEGER NOT NULL DEFAULT 0,
    total_value_at_risk NUMERIC(18,2) DEFAULT 0,
    avg_risk_score  NUMERIC(5,2),
    max_risk_score  NUMERIC(5,2),
    
    -- Example contracts (for drill-down)
    sample_contract_ids UUID[] DEFAULT '{}',
    
    last_rebuilt_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, clause_type, deviation_level, governing_law, contract_type)
);
CREATE INDEX idx_proj_risk_tenant ON proj_portfolio_risk(tenant_id);
CREATE INDEX idx_proj_risk_clause ON proj_portfolio_risk(tenant_id, clause_type);
```

### Approval Pipeline Projection

```sql
-- Materialised read model: approval workflow status
CREATE TABLE proj_approval_pipeline (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    contract_id     UUID NOT NULL,
    contract_number VARCHAR(100),
    contract_title  VARCHAR(500),
    
    workflow_name   VARCHAR(255),
    current_step    VARCHAR(255),
    current_step_order INTEGER,
    total_steps     INTEGER,
    
    assigned_to     UUID,
    assigned_to_name VARCHAR(255),
    
    status          VARCHAR(30) NOT NULL,       -- pending, in_progress, completed, rejected
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    sla_due_at      TIMESTAMPTZ,
    is_overdue      BOOLEAN DEFAULT false,
    
    elapsed_hours   NUMERIC(10,2),
    
    last_event_sequence BIGINT NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);
CREATE INDEX idx_proj_approvals_tenant ON proj_approval_pipeline(tenant_id);
CREATE INDEX idx_proj_approvals_assignee ON proj_approval_pipeline(assigned_to, status);
CREATE INDEX idx_proj_approvals_overdue ON proj_approval_pipeline(tenant_id) WHERE is_overdue = true;
```

### Signature Tracking Projection

```sql
-- Materialised read model: signature status tracking
CREATE TABLE proj_signature_status (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    contract_id     UUID NOT NULL,
    contract_number VARCHAR(100),
    
    total_signatories INTEGER NOT NULL DEFAULT 0,
    signed_count    INTEGER NOT NULL DEFAULT 0,
    pending_count   INTEGER NOT NULL DEFAULT 0,
    declined_count  INTEGER NOT NULL DEFAULT 0,
    
    -- Per-signatory status (denormalized array)
    signatories     JSONB NOT NULL DEFAULT '[]',
    -- signatories example:
    -- [
    --   {"name": "Jane Doe", "email": "jane@acme.com", "role": "CFO", "status": "signed", "signed_at": "2026-05-10T14:30:00Z"},
    --   {"name": "John Smith", "email": "john@partner.com", "role": "CEO", "status": "pending", "sent_at": "2026-05-09T10:00:00Z"}
    -- ]
    
    is_fully_executed BOOLEAN DEFAULT false,
    signature_method VARCHAR(50),
    provider        VARCHAR(50),
    provider_envelope_id VARCHAR(255),
    
    last_event_sequence BIGINT NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);
CREATE INDEX idx_proj_signatures_tenant ON proj_signature_status(tenant_id);
CREATE INDEX idx_proj_signatures_contract ON proj_signature_status(contract_id);
CREATE INDEX idx_proj_signatures_pending ON proj_signature_status(tenant_id) WHERE pending_count > 0;
```

---

## Supporting Tables (Non-Event-Sourced)

Reference data and configuration tables that do not benefit from event sourcing are stored as regular relational tables.

```sql
-- Tenants (reference data)
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan            VARCHAR(50) NOT NULL DEFAULT 'free',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Users (reference data, updated via events but also directly queryable)
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    email           VARCHAR(320) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, email)
);

-- Organisations (reference data)
CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(500) NOT NULL,
    legal_name      VARCHAR(500),
    lei             VARCHAR(20),
    jurisdiction_country CHAR(2),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Contract types (reference data)
CREATE TABLE contract_types (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(100) NOT NULL,
    code            VARCHAR(50) NOT NULL,
    UNIQUE(tenant_id, code)
);

-- Clause library (reference data — also event-sourced for audit)
CREATE TABLE clause_library (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(255) NOT NULL,
    clause_type     VARCHAR(100) NOT NULL,
    text            TEXT NOT NULL,
    version         INTEGER NOT NULL DEFAULT 1,
    status          VARCHAR(30) NOT NULL DEFAULT 'active',
    risk_level      VARCHAR(20),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Document storage references
CREATE TABLE document_storage (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL,
    version_number  INTEGER NOT NULL,
    file_name       VARCHAR(500) NOT NULL,
    file_size_bytes BIGINT NOT NULL,
    mime_type       VARCHAR(100) NOT NULL,
    storage_path    VARCHAR(1000) NOT NULL,
    checksum_sha256 CHAR(64) NOT NULL,
    archive_format  VARCHAR(20),
    uploaded_by     UUID NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(contract_id, version_number)
);

-- Notification outbox (for event-driven notifications)
CREATE TABLE notification_outbox (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    recipient_id    UUID NOT NULL,
    notification_type VARCHAR(50) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    body            TEXT,
    entity_type     VARCHAR(50),
    entity_id       UUID,
    source_event_id UUID,                      -- which event triggered this
    channel         VARCHAR(30) NOT NULL DEFAULT 'in_app',
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',  -- pending, sent, failed
    sent_at         TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_outbox_pending ON notification_outbox(status, created_at) WHERE status = 'pending';

-- Subscription positions (tracks which events each projection has processed)
CREATE TABLE projection_positions (
    projection_name VARCHAR(100) PRIMARY KEY,
    last_global_position BIGINT NOT NULL DEFAULT 0,
    last_processed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Event Processing and Projection Rebuilds

### Example: Contract Projection Builder (Pseudocode)

```sql
-- Query to catch up the contract projection from the event store
-- A projection worker runs this continuously or on a schedule

-- Get unprocessed events for the contract projection
SELECT e.* 
FROM events e
WHERE e.global_position > (
    SELECT last_global_position 
    FROM projection_positions 
    WHERE projection_name = 'proj_contracts'
)
AND e.stream_type = 'contract'
ORDER BY e.global_position ASC
LIMIT 1000;

-- For each event, apply the appropriate handler:
-- ContractCreated     → INSERT INTO proj_contracts
-- ContractUpdated     → UPDATE proj_contracts SET ... WHERE id = stream_id
-- ContractStatusChanged → UPDATE proj_contracts SET status = data->>'to_status'
-- ClauseDeviationDetected → UPDATE proj_contracts SET deviation_count = deviation_count + 1
-- etc.

-- After processing, update the position checkpoint:
UPDATE projection_positions 
SET last_global_position = <last_processed_position>,
    last_processed_at = now()
WHERE projection_name = 'proj_contracts';
```

### Temporal Query Example

```sql
-- "What was the state of contract CLM-2026-00142 on March 15, 2026?"
-- Replay all events up to that date:

SELECT e.event_type, e.data, e.created_at
FROM events e
WHERE e.stream_id = 'contract-uuid-1'
  AND e.created_at <= '2026-03-15T23:59:59Z'
ORDER BY e.sequence_number ASC;

-- The application replays these events to reconstruct the contract state
-- as it existed on that date — including status, parties, clauses, and approvals.
```

### GDPR Erasure via Crypto-Erasure

```sql
-- Events are immutable, but GDPR right to erasure is supported via crypto-erasure.
-- Personal data in events is encrypted with a per-data-subject key.
-- On erasure request, the key is destroyed — events remain but PII is unreadable.

-- Encryption key store (per data subject)
CREATE TABLE data_subject_keys (
    data_subject_id UUID PRIMARY KEY,          -- contact or user ID
    tenant_id       UUID NOT NULL,
    encryption_key_encrypted BYTEA NOT NULL,   -- AES-256 key, encrypted with master key
    is_erased       BOOLEAN NOT NULL DEFAULT false,
    erased_at       TIMESTAMPTZ,
    erased_reason   VARCHAR(255),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- On GDPR erasure request:
-- 1. Mark key as erased
-- 2. Destroy the actual encryption key
-- 3. Events remain intact but PII fields become undecryptable
-- 4. Projections are rebuilt — PII fields show "[ERASED]"
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 3 | events, snapshots, event_type_registry |
| Reference Data | 5 | tenants, users, organisations, contract_types, clause_library |
| Document Storage | 1 | document_storage |
| Read Projections | 5 | proj_contracts, proj_obligations, proj_portfolio_risk, proj_approval_pipeline, proj_signature_status |
| Infrastructure | 3 | notification_outbox, projection_positions, data_subject_keys |
| **Total** | **17** | Fewer tables than normalized model; complexity is in event processing logic |

---

## Key Design Decisions

1. **Single event store table** — all domain events live in one `events` table partitioned by `stream_type` and `created_at`. This simplifies the write path and enables cross-aggregate queries (e.g., "all events for tenant X in the last 24 hours") while maintaining per-stream ordering via `sequence_number`.

2. **Global position for projection ordering** — `global_position` (BIGSERIAL) provides a total ordering across all streams, enabling projections to process events in a deterministic, resumable sequence without gaps.

3. **Snapshots for performance** — for contracts with hundreds of events, replaying the full stream becomes expensive. The `snapshots` table stores periodic aggregate state so replay starts from the last snapshot rather than from event zero.

4. **Event versioning and registry** — `event_version` on each event and the `event_type_registry` table support schema evolution. When an event format changes, new events use a higher version number, and the projection builder includes upcasting logic to transform old event formats to current.

5. **Projections are disposable and rebuildable** — every `proj_*` table can be dropped and rebuilt from the event store. This means schema changes to read models are non-destructive: add a new column, rebuild the projection, and the new column is populated from historical events.

6. **GDPR compliance via crypto-erasure** — rather than deleting events (which would break the immutable log), personal data is encrypted with per-data-subject keys. On erasure request, the key is destroyed. Events remain for audit purposes but PII becomes unreadable.

7. **Notification outbox pattern** — rather than sending notifications inline with event processing, events trigger outbox entries that a separate worker processes. This ensures notifications are sent exactly once even if event processing is retried.

8. **OCDS alignment** — the event-sourced model naturally aligns with the OCDS release/record pattern. Each OCDS "release" maps to an event; each OCDS "record" maps to a projection. This makes OCDS export trivial: serialize events for a contract as OCDS releases.

9. **Separation of command and query models** — commands (create contract, review clause, approve) only write to the event store. Queries only read from projections. This separation enables the write path to be optimised for throughput (append-only) and the read path to be optimised for the specific query patterns of each consumer (legal ops dashboard, risk analytics, obligation tracker).

10. **AI event streams enable behavioural analytics** — because every clause review, deviation detection, and approval action is an event, AI models can be trained on the event stream to predict contract risk, identify bottleneck approvers, detect unusual clause patterns, and forecast obligation completion rates — capabilities that would require complex ETL in a traditional CRUD system.

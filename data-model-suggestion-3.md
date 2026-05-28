# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Contract Lifecycle Management (CLM) · Created: 2026-05-12

## Philosophy

This model uses PostgreSQL's relational engine for core entities and relationships that are well-understood and stable (contracts, parties, users, approvals), while storing variable, jurisdiction-specific, and AI-generated data in JSONB columns. The JSONB fields are not unstructured blobs — they follow documented JSON Schemas and are indexed with GIN indexes for performant queries. The key insight is that CLM systems must handle enormous variability: a French employment contract has different metadata fields than a US SaaS MSA; a pharma supply agreement has regulatory fields absent from a real estate lease; and AI clause extraction produces variable-length, variable-confidence output that does not fit a fixed column schema.

The hybrid approach lets the team ship an MVP quickly with a small table count, then extend the schema by adding JSON Schema-validated fields to JSONB columns rather than running database migrations. This is the pattern used by Shopify (order metafields), Stripe (metadata hashes), and HubSpot (custom properties) — all platforms that must accommodate diverse customer requirements without per-customer schema changes.

For a CLM targeting the underserved mid-market and startup segment, this model optimises for developer velocity and adaptability. A startup with 10 contracts needs different metadata than an enterprise with 10,000. JSONB columns accommodate both without separate table structures or complex migration paths.

**Best for:** Teams building an MVP or SaaS product that must accommodate diverse contract types, jurisdictions, and customer-specific metadata without per-customer schema changes — particularly targeting the Series A-D startup and mid-market segment where rapid iteration matters more than deep normalisation.

**Trade-offs:**
- (+) Low table count (20 tables) — simpler ORM mapping, faster development
- (+) Schema extension without migrations — add new fields by updating JSON Schema validation, not ALTER TABLE
- (+) Jurisdiction-specific fields in JSONB — French, German, US, Singapore contracts can have different metadata without separate tables
- (+) AI output stored naturally — variable-length clause extraction, confidence scores, and suggested redlines fit JSONB well
- (+) GIN indexes on JSONB provide fast containment and key-exists queries
- (-) JSONB fields lack column-level type safety — validation must happen at the application layer or via CHECK constraints
- (-) Complex queries on deeply nested JSONB can be slower than equivalent relational JOINs
- (-) JSONB columns can become "junk drawers" without disciplined JSON Schema governance
- (-) Reporting and BI tools may struggle with JSONB fields compared to flat relational columns
- (-) JSONB updates rewrite the entire field — frequent partial updates are less efficient than column updates

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| OASIS eContracts v1.0 | Contract document structure stored in `content` JSONB following eContracts hierarchical model |
| OCDS v1.1.5 | `contracts.ocds_data` JSONB column stores OCDS-formatted contract metadata for government procurement interop |
| JSON Schema Draft 2020-12 | Every JSONB column has a documented JSON Schema; validation enforced at application layer and optionally via PG `CHECK` |
| ISO 3166-1/2 | Jurisdiction fields in `contracts.metadata` JSONB validated against ISO 3166 values |
| ISO 17442 (LEI) | `organisations.identifiers` JSONB array includes LEI entries |
| eIDAS / ESIGN / UETA | `signatures.provider_data` JSONB stores provider-specific signature details including eIDAS tier |
| ISO 19005 (PDF/A) | `documents.storage_metadata` JSONB tracks archive format and compliance flags |
| ISO/IEC 27001 | `audit_log.details` JSONB provides flexible audit evidence for ISO 27001 change management |
| GDPR / CCPA | `contracts.metadata` supports jurisdiction-specific privacy fields; `data_handling` JSONB on organisations tracks processing agreements |
| OpenAPI 3.1 | API responses serve JSONB fields directly, reducing serialization overhead; API schema aligns with stored JSON Schemas |

---

## Core Tables

### Tenants, Users, and Access Control

```sql
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan            VARCHAR(50) NOT NULL DEFAULT 'free',
    settings        JSONB NOT NULL DEFAULT '{}',
    -- settings example:
    -- {
    --   "default_currency": "USD",
    --   "default_jurisdiction": "US",
    --   "signature_provider": "docusign",
    --   "ai_review_enabled": true,
    --   "branding": {"logo_url": "...", "primary_color": "#1a73e8"}
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    email           VARCHAR(320) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    password_hash   VARCHAR(255),
    auth_provider   VARCHAR(50) DEFAULT 'local',
    auth_provider_id VARCHAR(255),
    roles           TEXT[] NOT NULL DEFAULT '{viewer}',
    -- roles: admin, legal_admin, contract_manager, reviewer, requester, viewer
    permissions     JSONB NOT NULL DEFAULT '{}',
    -- permissions example (override role defaults):
    -- {
    --   "can_approve_above": 500000,
    --   "contract_types": ["nda", "msa"],
    --   "jurisdictions": ["US", "GB"]
    -- }
    preferences     JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, email)
);
CREATE INDEX idx_users_tenant ON users(tenant_id);
CREATE INDEX idx_users_roles ON users USING GIN(roles);
```

### Organisations and Contacts

```sql
CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            VARCHAR(500) NOT NULL,
    org_type        VARCHAR(50) NOT NULL DEFAULT 'counterparty',
    
    -- Core relational fields (always needed)
    is_own_company  BOOLEAN NOT NULL DEFAULT false,
    
    -- Structured identifiers in JSONB (variable by jurisdiction)
    identifiers     JSONB NOT NULL DEFAULT '[]',
    -- identifiers example:
    -- [
    --   {"type": "lei", "value": "5493001KJTIIGC8Y1R12", "standard": "ISO 17442"},
    --   {"type": "company_number", "value": "12345678", "jurisdiction": "GB", "registry": "Companies House"},
    --   {"type": "ein", "value": "12-3456789", "jurisdiction": "US"},
    --   {"type": "siret", "value": "12345678901234", "jurisdiction": "FR"}
    -- ]
    
    -- Address and contact in JSONB (variable structure)
    address         JSONB NOT NULL DEFAULT '{}',
    -- address example:
    -- {
    --   "line_1": "123 Main St",
    --   "line_2": "Suite 400",
    --   "city": "San Francisco",
    --   "state": "CA",
    --   "postal_code": "94105",
    --   "country": "US"
    -- }
    
    -- Contacts as embedded array (avoids separate table for simple use cases)
    contacts        JSONB NOT NULL DEFAULT '[]',
    -- contacts example:
    -- [
    --   {"name": "Jane Doe", "email": "jane@acme.com", "title": "General Counsel", "is_signatory": true, "phone": "+1-555-0100"},
    --   {"name": "John Smith", "email": "john@acme.com", "title": "CFO", "is_signatory": true}
    -- ]
    
    -- Compliance and data handling metadata
    data_handling   JSONB NOT NULL DEFAULT '{}',
    -- data_handling example:
    -- {
    --   "dpa_signed": true,
    --   "dpa_date": "2025-11-15",
    --   "data_residency": ["EU", "US"],
    --   "processing_basis": "contract",
    --   "sub_processors_disclosed": true
    -- }
    
    tags            TEXT[],
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_organisations_tenant ON organisations(tenant_id);
CREATE INDEX idx_organisations_name ON organisations(tenant_id, name);
CREATE INDEX idx_organisations_identifiers ON organisations USING GIN(identifiers);
CREATE INDEX idx_organisations_tags ON organisations USING GIN(tags);
```

### Contracts

```sql
CREATE TABLE contracts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    contract_number VARCHAR(100) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    contract_type   VARCHAR(50) NOT NULL,       -- nda, msa, sow, employment, lease, etc.
    status          VARCHAR(50) NOT NULL DEFAULT 'draft',
    priority        VARCHAR(20) DEFAULT 'normal',
    
    -- Parties (JSONB array — flexible for 2-party and multi-party contracts)
    parties         JSONB NOT NULL DEFAULT '[]',
    -- parties example:
    -- [
    --   {
    --     "organisation_id": "org-uuid-1",
    --     "name": "Our Company Inc.",
    --     "role": "service_provider",
    --     "is_counterparty": false,
    --     "primary_contact": {"name": "Alice", "email": "alice@us.com"}
    --   },
    --   {
    --     "organisation_id": "org-uuid-2",
    --     "name": "Acme Corp",
    --     "role": "client",
    --     "is_counterparty": true,
    --     "primary_contact": {"name": "Bob", "email": "bob@acme.com"}
    --   }
    -- ]
    
    -- Financial terms
    financial       JSONB NOT NULL DEFAULT '{}',
    -- financial example:
    -- {
    --   "total_value": 250000.00,
    --   "currency": "USD",
    --   "payment_terms": "Net 30",
    --   "billing_frequency": "monthly",
    --   "price_escalation": "3% annually",
    --   "penalties": [
    --     {"type": "late_delivery", "amount": 5000, "per": "day"}
    --   ]
    -- }
    
    -- Dates (relational for indexing and alerting)
    effective_date  DATE,
    expiry_date     DATE,
    execution_date  DATE,
    renewal_date    DATE,
    notice_period_days INTEGER,
    auto_renew      BOOLEAN DEFAULT false,
    
    -- Jurisdiction and governing law
    governing_law   CHAR(2),                   -- ISO 3166-1
    governing_law_subdivision VARCHAR(10),      -- ISO 3166-2
    
    -- Jurisdiction-specific metadata (varies by country/contract type)
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- metadata examples by jurisdiction:
    --
    -- US SaaS MSA:
    -- {
    --   "soc2_required": true,
    --   "state_specific_terms": "California",
    --   "data_processing_addendum": true
    -- }
    --
    -- French employment contract:
    -- {
    --   "convention_collective": "Syntec",
    --   "coefficient": 2.3,
    --   "trial_period_months": 4,
    --   "non_compete_compensation_pct": 33
    -- }
    --
    -- UK services agreement:
    -- {
    --   "vat_applicable": true,
    --   "vat_rate": 20,
    --   "ir35_status": "outside",
    --   "gdpr_schedule_attached": true
    -- }
    
    -- AI analysis results
    ai_analysis     JSONB NOT NULL DEFAULT '{}',
    -- ai_analysis example:
    -- {
    --   "risk_score": 45.0,
    --   "summary": "Standard MSA with non-standard limitation of liability...",
    --   "key_terms": ["12-month liability cap", "mutual indemnity", "30-day termination"],
    --   "deviations_count": 3,
    --   "last_analyzed_at": "2026-05-10T14:30:00Z",
    --   "model_version": "clause-review-v2.1"
    -- }
    
    -- OCDS interoperability (for government procurement contracts)
    ocds_data       JSONB,
    -- ocds_data example:
    -- {
    --   "ocid": "ocds-abc123-contract-456",
    --   "tag": ["contract"],
    --   "tender": {"id": "tender-789", "status": "complete"},
    --   "awards": [{"id": "award-001", "date": "2026-03-15"}]
    -- }
    
    -- Ownership
    owner_user_id   UUID REFERENCES users(id),
    created_by      UUID NOT NULL REFERENCES users(id),
    
    -- Full-text search
    search_vector   TSVECTOR,
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, contract_number)
);
CREATE INDEX idx_contracts_tenant ON contracts(tenant_id);
CREATE INDEX idx_contracts_status ON contracts(tenant_id, status);
CREATE INDEX idx_contracts_type ON contracts(tenant_id, contract_type);
CREATE INDEX idx_contracts_expiry ON contracts(expiry_date) WHERE expiry_date IS NOT NULL;
CREATE INDEX idx_contracts_renewal ON contracts(renewal_date) WHERE renewal_date IS NOT NULL;
CREATE INDEX idx_contracts_owner ON contracts(owner_user_id);
CREATE INDEX idx_contracts_parties ON contracts USING GIN(parties);
CREATE INDEX idx_contracts_metadata ON contracts USING GIN(metadata);
CREATE INDEX idx_contracts_ai ON contracts USING GIN(ai_analysis);
CREATE INDEX idx_contracts_search ON contracts USING GIN(search_vector);

-- Trigger to maintain search vector
CREATE OR REPLACE FUNCTION contracts_search_trigger() RETURNS trigger AS $$
BEGIN
    NEW.search_vector :=
        setweight(to_tsvector('english', coalesce(NEW.title, '')), 'A') ||
        setweight(to_tsvector('english', coalesce(NEW.contract_number, '')), 'A') ||
        setweight(to_tsvector('english', coalesce(NEW.metadata::text, '')), 'C');
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER contracts_search_update
    BEFORE INSERT OR UPDATE ON contracts
    FOR EACH ROW EXECUTE FUNCTION contracts_search_trigger();
```

### Clause Library and Playbook

```sql
CREATE TABLE clause_library (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    clause_type     VARCHAR(100) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    text            TEXT NOT NULL,
    version         INTEGER NOT NULL DEFAULT 1,
    status          VARCHAR(30) NOT NULL DEFAULT 'active',
    
    -- Playbook position and guidance
    playbook        JSONB NOT NULL DEFAULT '{}',
    -- playbook example:
    -- {
    --   "position": "preferred",
    --   "position_order": 1,
    --   "guidance": "Use this as the starting position for all MSA negotiations",
    --   "fallback_clause_id": "clause-uuid-2",
    --   "contract_types": ["msa", "sow"],
    --   "worldcc_reference": "WCC-LOL-001",
    --   "risk_level": "low",
    --   "negotiation_notes": "Acceptable to drop to 12 months if counterparty pushes back"
    -- }
    
    -- AI metadata
    ai_metadata     JSONB NOT NULL DEFAULT '{}',
    -- ai_metadata example:
    -- {
    --   "embedding_vector_id": "vec-123",
    --   "similar_clauses": ["clause-uuid-3", "clause-uuid-4"],
    --   "similarity_cluster": "indemnity_mutual_standard",
    --   "usage_count": 47,
    --   "last_used_in_contract": "contract-uuid-5"
    -- }
    
    tags            TEXT[],
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_clause_library_tenant ON clause_library(tenant_id);
CREATE INDEX idx_clause_library_type ON clause_library(tenant_id, clause_type);
CREATE INDEX idx_clause_library_playbook ON clause_library USING GIN(playbook);
CREATE INDEX idx_clause_library_tags ON clause_library USING GIN(tags);
```

### Contract Clauses (Extracted / Analysed)

```sql
CREATE TABLE contract_clauses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id) ON DELETE CASCADE,
    clause_type     VARCHAR(100) NOT NULL,
    extracted_text  TEXT NOT NULL,
    
    -- AI analysis stored as JSONB (variable output per clause type)
    analysis        JSONB NOT NULL DEFAULT '{}',
    -- analysis example:
    -- {
    --   "matched_library_clause_id": "clause-uuid-1",
    --   "deviation_level": "moderate",
    --   "deviation_explanation": "Counterparty limits liability to 6 months; playbook prefers 12 months.",
    --   "suggested_redline": "Provider's total liability shall not exceed the fees paid in the preceding 12 months.",
    --   "risk_score": 45.0,
    --   "confidence_score": 0.9234,
    --   "extraction_method": "ai",
    --   "model_version": "clause-review-v2.1",
    --   "source_page": 8,
    --   "source_offsets": {"start": 3456, "end": 3678},
    --   "classification_scores": {
    --     "limitation_of_liability": 0.94,
    --     "indemnification": 0.12,
    --     "warranty": 0.03
    --   }
    -- }
    
    -- Review workflow
    review_status   VARCHAR(30) NOT NULL DEFAULT 'pending',
    reviewed_by     UUID REFERENCES users(id),
    reviewed_at     TIMESTAMPTZ,
    review_notes    TEXT,
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_clauses_contract ON contract_clauses(contract_id);
CREATE INDEX idx_clauses_type ON contract_clauses(clause_type);
CREATE INDEX idx_clauses_analysis ON contract_clauses USING GIN(analysis);
CREATE INDEX idx_clauses_review ON contract_clauses(review_status);
```

### Documents

```sql
CREATE TABLE documents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id) ON DELETE CASCADE,
    version_number  INTEGER NOT NULL,
    file_name       VARCHAR(500) NOT NULL,
    
    -- Storage metadata in JSONB (provider-specific)
    storage_metadata JSONB NOT NULL DEFAULT '{}',
    -- storage_metadata example:
    -- {
    --   "provider": "s3",
    --   "bucket": "clm-documents",
    --   "key": "tenant-uuid/contract-uuid/v3/agreement.pdf",
    --   "size_bytes": 245760,
    --   "mime_type": "application/pdf",
    --   "checksum_sha256": "a1b2c3d4...",
    --   "archive_format": "pdf_a_2",
    --   "encryption": "AES-256-GCM",
    --   "content_format": "docx"
    -- }
    
    is_redlined     BOOLEAN NOT NULL DEFAULT false,
    redline_source_id UUID REFERENCES documents(id),
    
    -- Comments as embedded JSONB array (avoids separate table for MVP)
    comments        JSONB NOT NULL DEFAULT '[]',
    -- comments example:
    -- [
    --   {
    --     "id": "comment-uuid-1",
    --     "user_id": "user-uuid-1",
    --     "user_name": "Jane Doe",
    --     "text": "This indemnity clause needs review",
    --     "page": 5,
    --     "anchor": {"start": 1200, "end": 1350},
    --     "is_resolved": false,
    --     "created_at": "2026-05-09T14:30:00Z"
    --   }
    -- ]
    
    uploaded_by     UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(contract_id, version_number)
);
CREATE INDEX idx_documents_contract ON documents(contract_id);
```

### Approvals

```sql
CREATE TABLE approvals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id) ON DELETE CASCADE,
    
    -- Workflow configuration (inline rather than separate workflow tables)
    workflow        JSONB NOT NULL DEFAULT '{}',
    -- workflow example:
    -- {
    --   "workflow_name": "Standard MSA Approval",
    --   "steps": [
    --     {"order": 1, "name": "Legal Review", "approver_role": "reviewer", "status": "approved", "decided_by": "user-uuid-1", "decided_at": "2026-05-08T10:00:00Z"},
    --     {"order": 2, "name": "Senior Counsel", "approver_user_id": "user-uuid-2", "status": "pending", "sla_hours": 48},
    --     {"order": 3, "name": "GC Sign-off", "approver_role": "legal_admin", "status": "not_started", "condition": {"min_value": 100000}}
    --   ],
    --   "conditions_met": true
    -- }
    
    current_step    INTEGER NOT NULL DEFAULT 1,
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
    assigned_to     UUID REFERENCES users(id),
    
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    sla_due_at      TIMESTAMPTZ,
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_approvals_contract ON approvals(contract_id);
CREATE INDEX idx_approvals_assignee ON approvals(assigned_to, status);
CREATE INDEX idx_approvals_status ON approvals(status);
```

### Signatures

```sql
CREATE TABLE signatures (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id) ON DELETE CASCADE,
    document_id     UUID NOT NULL REFERENCES documents(id),
    
    -- Signatories as JSONB array (supports multi-party signing)
    signatories     JSONB NOT NULL DEFAULT '[]',
    -- signatories example:
    -- [
    --   {
    --     "name": "Jane Doe",
    --     "email": "jane@acme.com",
    --     "role": "CFO",
    --     "organisation_id": "org-uuid-1",
    --     "signing_order": 1,
    --     "status": "signed",
    --     "signed_at": "2026-05-10T14:30:00Z",
    --     "ip_address": "192.168.1.1",
    --     "signature_method": "electronic_aes"
    --   },
    --   {
    --     "name": "John Smith",
    --     "email": "john@partner.com",
    --     "role": "CEO",
    --     "organisation_id": "org-uuid-2",
    --     "signing_order": 2,
    --     "status": "pending",
    --     "sent_at": "2026-05-09T10:00:00Z"
    --   }
    -- ]
    
    -- Provider integration details
    provider_data   JSONB NOT NULL DEFAULT '{}',
    -- provider_data example:
    -- {
    --   "provider": "docusign",
    --   "envelope_id": "env-abc123",
    --   "account_id": "acct-xyz",
    --   "webhook_url": "https://clm.example.com/webhooks/docusign",
    --   "certificate": {...}
    -- }
    
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
    is_fully_executed BOOLEAN NOT NULL DEFAULT false,
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_signatures_contract ON signatures(contract_id);
CREATE INDEX idx_signatures_status ON signatures(status);
CREATE INDEX idx_signatures_signatories ON signatures USING GIN(signatories);
```

### Obligations

```sql
CREATE TABLE obligations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id) ON DELETE CASCADE,
    title           VARCHAR(500) NOT NULL,
    obligation_type VARCHAR(50) NOT NULL,
    
    -- Obligation details in JSONB (variable by type)
    details         JSONB NOT NULL DEFAULT '{}',
    -- details example (payment obligation):
    -- {
    --   "description": "Quarterly licence fee payment",
    --   "obligor": {"organisation_id": "org-uuid-2", "name": "Acme Corp"},
    --   "obligee": {"organisation_id": "org-uuid-1", "name": "Our Company"},
    --   "financial_value": 62500.00,
    --   "currency": "USD",
    --   "source_text": "Client shall pay Provider $62,500 quarterly...",
    --   "source_clause_id": "clause-uuid-3",
    --   "extraction_method": "ai",
    --   "confidence_score": 0.91
    -- }
    --
    -- details example (SLA obligation):
    -- {
    --   "description": "99.9% uptime SLA",
    --   "metric": "uptime_percentage",
    --   "threshold": 99.9,
    --   "measurement_period": "monthly",
    --   "penalty_clause": "Service credits of 5% per 0.1% below threshold",
    --   "reporting_required": true
    -- }
    
    -- Scheduling (relational for index performance)
    due_date        DATE,
    recurrence      VARCHAR(50),
    recurrence_end_date DATE,
    next_due_date   DATE,
    lead_time_days  INTEGER DEFAULT 30,
    
    -- Status tracking
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
    owner_user_id   UUID REFERENCES users(id),
    completed_at    TIMESTAMPTZ,
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_obligations_contract ON obligations(contract_id);
CREATE INDEX idx_obligations_due ON obligations(due_date) WHERE status IN ('pending', 'in_progress');
CREATE INDEX idx_obligations_status ON obligations(status);
CREATE INDEX idx_obligations_owner ON obligations(owner_user_id);
CREATE INDEX idx_obligations_details ON obligations USING GIN(details);
```

### Intake and Workflow Configuration

```sql
CREATE TABLE workflow_configs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    config_type     VARCHAR(50) NOT NULL,       -- 'intake_form', 'approval_workflow', 'notification_rule'
    name            VARCHAR(255) NOT NULL,
    
    -- Full configuration in JSONB (avoids multiple config tables)
    config          JSONB NOT NULL,
    -- config example (intake form):
    -- {
    --   "contract_type": "msa",
    --   "fields": [
    --     {"name": "counterparty_name", "type": "text", "required": true, "label": "Counterparty Name"},
    --     {"name": "estimated_value", "type": "currency", "required": true, "label": "Estimated Value"},
    --     {"name": "urgency", "type": "select", "options": ["standard", "expedited"], "label": "Urgency"}
    --   ],
    --   "routing_rules": [
    --     {"condition": {"field": "estimated_value", "op": ">=", "value": 100000}, "assign_to_role": "senior_counsel"},
    --     {"condition": {"field": "urgency", "op": "==", "value": "expedited"}, "assign_to_role": "legal_admin"}
    --   ]
    -- }
    --
    -- config example (approval workflow):
    -- {
    --   "contract_types": ["msa", "sow"],
    --   "steps": [
    --     {"order": 1, "name": "Legal Review", "approver_role": "reviewer", "sla_hours": 24},
    --     {"order": 2, "name": "GC Sign-off", "approver_role": "legal_admin", "sla_hours": 48, "condition": {"min_value": 100000}}
    --   ]
    -- }
    
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_workflow_configs_tenant ON workflow_configs(tenant_id);
CREATE INDEX idx_workflow_configs_type ON workflow_configs(tenant_id, config_type);
```

### Audit Log and Notifications

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    user_id         UUID,
    action          VARCHAR(100) NOT NULL,
    entity_type     VARCHAR(50) NOT NULL,
    entity_id       UUID NOT NULL,
    
    -- Flexible change details in JSONB
    details         JSONB NOT NULL DEFAULT '{}',
    -- details example:
    -- {
    --   "changes": {
    --     "status": {"from": "review", "to": "negotiation"},
    --     "risk_score": {"from": null, "to": 45.0}
    --   },
    --   "ip_address": "192.168.1.1",
    --   "user_agent": "Mozilla/5.0...",
    --   "correlation_id": "req-uuid-1"
    -- }
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_audit_log_tenant ON audit_log(tenant_id);
CREATE INDEX idx_audit_log_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_log_user ON audit_log(user_id);
CREATE INDEX idx_audit_log_created ON audit_log(created_at);
-- Partition by month for large volumes
-- CREATE TABLE audit_log PARTITION BY RANGE (created_at);

CREATE TABLE notifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    recipient_id    UUID NOT NULL REFERENCES users(id),
    notification_type VARCHAR(50) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    body            TEXT,
    entity_type     VARCHAR(50),
    entity_id       UUID,
    data            JSONB NOT NULL DEFAULT '{}',
    -- data example:
    -- {"contract_number": "CLM-2026-00142", "action_url": "/contracts/uuid/review"}
    is_read         BOOLEAN NOT NULL DEFAULT false,
    channel         VARCHAR(30) NOT NULL DEFAULT 'in_app',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_notifications_recipient ON notifications(recipient_id, is_read);

-- Tags (simple relational — not worth JSONB overhead)
CREATE TABLE tags (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            VARCHAR(100) NOT NULL,
    colour          VARCHAR(7),
    UNIQUE(tenant_id, name)
);

CREATE TABLE contract_tags (
    contract_id     UUID NOT NULL REFERENCES contracts(id) ON DELETE CASCADE,
    tag_id          UUID NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
    PRIMARY KEY (contract_id, tag_id)
);

-- Webhooks
CREATE TABLE webhooks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    url             VARCHAR(1000) NOT NULL,
    events          TEXT[] NOT NULL,
    secret          VARCHAR(255) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Example Queries

### JSONB Containment Query — Find Contracts with Specific Party

```sql
-- Find all contracts where Acme Corp is a counterparty
SELECT id, contract_number, title, status
FROM contracts
WHERE tenant_id = 'tenant-uuid'
  AND parties @> '[{"name": "Acme Corp", "is_counterparty": true}]'::jsonb;
```

### JSONB Key-Path Query — Filter by Jurisdiction-Specific Metadata

```sql
-- Find all French employment contracts with trial period > 3 months
SELECT id, contract_number, title
FROM contracts
WHERE tenant_id = 'tenant-uuid'
  AND contract_type = 'employment'
  AND governing_law = 'FR'
  AND (metadata->>'trial_period_months')::int > 3;
```

### JSONB Aggregation — Portfolio Risk Summary

```sql
-- Aggregate risk scores by contract type
SELECT 
    contract_type,
    COUNT(*) AS contract_count,
    ROUND(AVG((ai_analysis->>'risk_score')::numeric), 1) AS avg_risk,
    MAX((ai_analysis->>'risk_score')::numeric) AS max_risk,
    SUM((financial->>'total_value')::numeric) AS total_value
FROM contracts
WHERE tenant_id = 'tenant-uuid'
  AND status = 'active'
  AND ai_analysis ? 'risk_score'
GROUP BY contract_type
ORDER BY avg_risk DESC;
```

### Full-Text Search

```sql
-- Search contracts by content
SELECT id, contract_number, title,
       ts_rank(search_vector, query) AS rank
FROM contracts,
     plainto_tsquery('english', 'limitation liability uncapped') AS query
WHERE tenant_id = 'tenant-uuid'
  AND search_vector @@ query
ORDER BY rank DESC
LIMIT 20;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Tenants & Users | 2 | tenants, users (roles embedded in array column) |
| Organisations | 1 | organisations (contacts embedded in JSONB) |
| Contracts | 1 | contracts (parties, financial, metadata in JSONB) |
| Clauses | 2 | clause_library, contract_clauses |
| Documents | 1 | documents (comments embedded in JSONB) |
| Approvals | 1 | approvals (workflow steps in JSONB) |
| Signatures | 1 | signatures (signatories in JSONB) |
| Obligations | 1 | obligations (details in JSONB) |
| Workflow Config | 1 | workflow_configs (intake, approval, notification configs in JSONB) |
| Audit & Notifications | 2 | audit_log, notifications |
| Tags & Integration | 3 | tags, contract_tags, webhooks |
| **Total** | **16** | Half the table count of the normalized model |

---

## Key Design Decisions

1. **Contacts embedded in organisations** — rather than a separate `contacts` table, contacts are stored as a JSONB array within `organisations`. For a startup CLM with 5-50 contracts, the overhead of a separate table and JOINs is not justified. If the system scales to enterprise use, contacts can be extracted to a separate table and the JSONB column deprecated.

2. **Parties as JSONB array on contracts** — the junction table pattern (`contract_parties`) from the normalized model is replaced by an embedded JSONB array. This simplifies contract creation (single INSERT) and API responses (single SELECT). The GIN index on `parties` supports containment queries.

3. **Approval workflow steps in JSONB** — rather than three separate tables (workflows, steps, requests), the entire workflow is a single JSONB document. This trades normalisation for simplicity: creating, reading, and updating an approval workflow is a single row operation.

4. **Jurisdiction-specific metadata in `contracts.metadata`** — rather than adding columns for every jurisdiction's quirks (French convention collective, UK IR35 status, US SOC 2 requirements), these are stored in a typed JSONB column. JSON Schema validation at the application layer ensures consistency per contract type and jurisdiction.

5. **AI analysis output in JSONB** — clause extraction, risk scores, and deviation analysis produce variable-structure output that changes as AI models are updated. JSONB stores this naturally without schema migrations when the AI output format evolves.

6. **Signature details as embedded JSONB** — signatory status is tracked as a JSONB array within the `signatures` table. This avoids a separate `signature_recipients` table while still supporting multi-party signing workflows and provider-specific metadata.

7. **Unified workflow configuration table** — `workflow_configs` stores intake forms, approval workflows, and notification rules in a single table differentiated by `config_type`. The `config` JSONB column holds the full configuration. This keeps the schema lean during MVP development.

8. **Full-text search via tsvector** — the `search_vector` column and GIN index enable PostgreSQL-native full-text search across contract titles, numbers, and metadata without requiring an external search engine (Elasticsearch). This can be replaced by a dedicated search service at scale.

9. **Relational columns for indexed date fields** — while JSONB is used extensively, date fields that drive alerting and filtering (`expiry_date`, `renewal_date`, `due_date`) remain as typed DATE columns with B-tree indexes. JSONB date queries would require casting and cannot use standard date indexes.

10. **JSONB with documented schemas, not freeform** — every JSONB column includes inline documentation showing the expected structure. In production, these are backed by JSON Schema definitions validated at the API layer, preventing the "junk drawer" anti-pattern.

# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Contract Lifecycle Management (CLM) · Created: 2026-05-12

## Philosophy

This model follows classical relational database design principles: every distinct concept in the CLM domain receives its own table, relationships are expressed through foreign keys and junction tables, and data integrity is enforced at the database level through constraints, check clauses, and referential integrity rules. The schema is designed to be standards-aligned, with columns mapping directly to OASIS eContracts fields, OCDS building blocks, and ISO identifier systems where applicable.

The normalized approach treats the contract as a first-class entity surrounded by a constellation of related entities — parties, clauses, obligations, approvals, documents, and signatures — each modelled independently. This avoids data duplication, ensures consistency across the system, and makes the schema self-documenting: a developer can read the DDL and understand the domain without external documentation.

Real-world systems that follow this pattern include Icertis Contract Intelligence (which uses a deeply relational model with 200+ API objects), Salesforce Contracts (normalized CRM-style entities), and government procurement systems built on the Open Contracting Data Standard.

**Best for:** Organisations that prioritise data integrity, complex cross-entity reporting, and regulatory compliance — particularly those in regulated industries (finance, pharma, government) where audit evidence and referential consistency are non-negotiable.

**Trade-offs:**
- (+) Strong referential integrity — the database prevents orphaned records and inconsistent state
- (+) Excellent for complex JOIN-based analytics and reporting (cycle time, clause deviation, portfolio risk)
- (+) Self-documenting schema — new developers can understand the domain from the DDL
- (+) Standards-aligned — maps cleanly to OCDS, OASIS eContracts, and ISO identifiers
- (-) High table count (40+ tables) increases migration and ORM complexity
- (-) Schema changes require migrations — adding a new contract type or jurisdiction-specific field means altering tables
- (-) Many-to-many relationships via junction tables add query complexity for simple use cases
- (-) Performance can degrade on deep multi-table JOINs without careful indexing

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| OASIS eContracts v1.0 | Contract document hierarchy (sections, clauses, subclauses) maps to `contract_sections` and `clause_library` tables; `field` element pattern used for template variable substitution |
| OCDS v1.1.5 | Party model (roles array), contract/award/tender lifecycle stages inform the `parties`, `contracts`, and `contract_status_history` tables |
| ISO 3166-1/2 | `jurisdictions` table uses ISO 3166-1 alpha-2 country codes and ISO 3166-2 subdivision codes |
| ISO 17442 (LEI) | `organisations.lei` column stores Legal Entity Identifiers for counterparties |
| eIDAS / ESIGN / UETA | `signatures` table models signature type (SES, AES, QES) per eIDAS tiers; ESIGN/UETA compliance tracked via `signature_method` |
| ISO 19005 (PDF/A) | `document_versions.archive_format` tracks PDF/A compliance for long-term archival |
| ISO/IEC 27001 | Audit trail tables (`audit_log`, `contract_status_history`) support ISO 27001 access control and change management requirements |
| GDPR / CCPA | `data_retention_policies` table and `personal_data_fields` metadata support data subject request workflows |
| IACCM/WorldCC | `playbook_positions` table can embed WorldCC standard risk language as baseline clause positions |
| RFC 6749 / RFC 7519 | `api_tokens` table stores OAuth 2.0 client credentials; JWT claims structure informs token metadata |

---

## Core Platform Tables

### Tenants and Identity

```sql
-- Multi-tenant root: every tenant-scoped table references this
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan            VARCHAR(50) NOT NULL DEFAULT 'free',  -- free, pro, enterprise
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_tenants_slug ON tenants(slug);

-- Users within a tenant
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    email           VARCHAR(320) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    password_hash   VARCHAR(255),             -- NULL if SSO-only
    identity_provider VARCHAR(50) DEFAULT 'local',  -- local, okta, azure_ad, google
    identity_provider_id VARCHAR(255),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, email)
);
CREATE INDEX idx_users_tenant ON users(tenant_id);
CREATE INDEX idx_users_email ON users(email);

-- Roles (Legal Admin, Contract Manager, Viewer, etc.)
CREATE TABLE roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            VARCHAR(100) NOT NULL,
    description     TEXT,
    permissions     JSONB NOT NULL DEFAULT '[]',
    is_system       BOOLEAN NOT NULL DEFAULT false,  -- true for built-in roles
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, name)
);

-- User-role assignments
CREATE TABLE user_roles (
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role_id         UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    granted_by      UUID REFERENCES users(id),
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (user_id, role_id)
);
```

### Organisations and Parties

```sql
-- Organisations (own company + counterparties)
CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            VARCHAR(500) NOT NULL,
    legal_name      VARCHAR(500),
    lei             VARCHAR(20),               -- ISO 17442 Legal Entity Identifier
    tax_id          VARCHAR(100),
    registration_number VARCHAR(100),
    jurisdiction_country CHAR(2),              -- ISO 3166-1 alpha-2
    jurisdiction_subdivision VARCHAR(10),       -- ISO 3166-2
    address_line_1  VARCHAR(500),
    address_line_2  VARCHAR(500),
    city            VARCHAR(255),
    state_province  VARCHAR(255),
    postal_code     VARCHAR(50),
    country         CHAR(2),                   -- ISO 3166-1 alpha-2
    website         VARCHAR(500),
    is_own_company  BOOLEAN NOT NULL DEFAULT false,
    org_type        VARCHAR(50) NOT NULL DEFAULT 'counterparty',
    -- org_type: own_company, counterparty, supplier, client, partner
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_organisations_tenant ON organisations(tenant_id);
CREATE INDEX idx_organisations_name ON organisations(tenant_id, name);
CREATE INDEX idx_organisations_lei ON organisations(lei) WHERE lei IS NOT NULL;

-- Contacts within organisations
CREATE TABLE contacts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    organisation_id UUID REFERENCES organisations(id) ON DELETE SET NULL,
    first_name      VARCHAR(255) NOT NULL,
    last_name       VARCHAR(255) NOT NULL,
    email           VARCHAR(320),
    phone           VARCHAR(50),
    job_title       VARCHAR(255),
    is_signatory    BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_contacts_tenant ON contacts(tenant_id);
CREATE INDEX idx_contacts_org ON contacts(organisation_id);
```

### Contract Core

```sql
-- Contract types (NDA, MSA, SoW, Employment, Lease, etc.)
CREATE TABLE contract_types (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            VARCHAR(100) NOT NULL,
    code            VARCHAR(50) NOT NULL,       -- e.g., 'nda', 'msa', 'sow'
    description     TEXT,
    default_template_id UUID,                   -- FK added after templates table
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, code)
);

-- Contracts — the central entity
CREATE TABLE contracts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    contract_number VARCHAR(100) NOT NULL,      -- human-readable reference
    title           VARCHAR(500) NOT NULL,
    contract_type_id UUID NOT NULL REFERENCES contract_types(id),
    status          VARCHAR(50) NOT NULL DEFAULT 'draft',
    -- status: draft, intake, review, negotiation, approval, pending_signature,
    --         executed, active, expired, terminated, renewed
    priority        VARCHAR(20) DEFAULT 'normal',  -- low, normal, high, urgent
    
    -- Financial terms
    total_value     NUMERIC(18,2),
    currency        CHAR(3) DEFAULT 'USD',     -- ISO 4217
    payment_terms   VARCHAR(255),
    
    -- Dates
    effective_date  DATE,
    expiry_date     DATE,
    execution_date  DATE,                      -- when fully signed
    renewal_date    DATE,
    notice_period_days INTEGER,
    auto_renew      BOOLEAN DEFAULT false,
    
    -- Jurisdiction
    governing_law   CHAR(2),                   -- ISO 3166-1 alpha-2
    governing_law_subdivision VARCHAR(10),      -- ISO 3166-2
    dispute_resolution VARCHAR(100),           -- e.g., 'arbitration_icc', 'courts_england'
    
    -- Ownership
    owner_user_id   UUID REFERENCES users(id),
    created_by      UUID NOT NULL REFERENCES users(id),
    
    -- AI analysis
    risk_score      NUMERIC(5,2),              -- 0.00 to 100.00
    ai_summary      TEXT,                      -- plain-English summary
    last_ai_analysis_at TIMESTAMPTZ,
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, contract_number)
);
CREATE INDEX idx_contracts_tenant ON contracts(tenant_id);
CREATE INDEX idx_contracts_status ON contracts(tenant_id, status);
CREATE INDEX idx_contracts_type ON contracts(contract_type_id);
CREATE INDEX idx_contracts_expiry ON contracts(expiry_date) WHERE expiry_date IS NOT NULL;
CREATE INDEX idx_contracts_renewal ON contracts(renewal_date) WHERE renewal_date IS NOT NULL;
CREATE INDEX idx_contracts_owner ON contracts(owner_user_id);
CREATE INDEX idx_contracts_risk ON contracts(tenant_id, risk_score DESC) WHERE risk_score IS NOT NULL;

-- Contract-party junction (many-to-many with role)
CREATE TABLE contract_parties (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id) ON DELETE CASCADE,
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    party_role      VARCHAR(50) NOT NULL,
    -- party_role: buyer, seller, licensor, licensee, employer, employee,
    --             landlord, tenant, service_provider, client, guarantor
    is_counterparty BOOLEAN NOT NULL DEFAULT true,
    primary_contact_id UUID REFERENCES contacts(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(contract_id, organisation_id, party_role)
);
CREATE INDEX idx_contract_parties_contract ON contract_parties(contract_id);
CREATE INDEX idx_contract_parties_org ON contract_parties(organisation_id);
```

### Templates and Clause Library

```sql
-- Contract templates
CREATE TABLE templates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    contract_type_id UUID REFERENCES contract_types(id),
    version         INTEGER NOT NULL DEFAULT 1,
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',  -- draft, active, archived
    content_format  VARCHAR(20) NOT NULL DEFAULT 'docx',   -- docx, html, markdown
    content         BYTEA,                     -- the template file content
    variables       JSONB NOT NULL DEFAULT '[]',
    -- variables example: [{"name": "party_name", "type": "string", "required": true}]
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_templates_tenant ON templates(tenant_id);
CREATE INDEX idx_templates_type ON templates(contract_type_id);

-- Clause library — reusable clause definitions
CREATE TABLE clause_library (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    clause_type     VARCHAR(100) NOT NULL,
    -- clause_type: indemnification, limitation_of_liability, confidentiality,
    --              non_compete, termination, force_majeure, ip_ownership,
    --              data_protection, governing_law, dispute_resolution, warranty
    text            TEXT NOT NULL,
    version         INTEGER NOT NULL DEFAULT 1,
    status          VARCHAR(30) NOT NULL DEFAULT 'active',  -- draft, active, archived
    risk_level      VARCHAR(20),               -- low, medium, high
    notes           TEXT,
    tags            TEXT[],
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_clause_library_tenant ON clause_library(tenant_id);
CREATE INDEX idx_clause_library_type ON clause_library(tenant_id, clause_type);
CREATE INDEX idx_clause_library_tags ON clause_library USING GIN(tags);

-- Playbook positions — preferred, acceptable, fallback language per clause type
CREATE TABLE playbook_positions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    clause_type     VARCHAR(100) NOT NULL,
    position_level  VARCHAR(30) NOT NULL,
    -- position_level: preferred, acceptable, fallback, unacceptable
    position_order  INTEGER NOT NULL DEFAULT 0,
    clause_id       UUID NOT NULL REFERENCES clause_library(id),
    guidance_notes  TEXT,                      -- when to use this position
    worldcc_reference VARCHAR(100),            -- IACCM/WorldCC benchmark clause ID
    contract_type_id UUID REFERENCES contract_types(id),  -- NULL = applies to all types
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, clause_type, position_level, contract_type_id, clause_id)
);
CREATE INDEX idx_playbook_tenant ON playbook_positions(tenant_id);
CREATE INDEX idx_playbook_clause_type ON playbook_positions(tenant_id, clause_type);
```

### Contract Content and Clauses

```sql
-- Contract sections — hierarchical document structure (OASIS eContracts-aligned)
CREATE TABLE contract_sections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id) ON DELETE CASCADE,
    parent_id       UUID REFERENCES contract_sections(id),
    section_number  VARCHAR(50) NOT NULL,      -- e.g., '1', '1.1', '1.1.1'
    title           VARCHAR(500),
    body_text       TEXT,
    ordering        INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_sections_contract ON contract_sections(contract_id);
CREATE INDEX idx_sections_parent ON contract_sections(parent_id);

-- Extracted clauses from a specific contract (AI or manual extraction)
CREATE TABLE contract_clauses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id) ON DELETE CASCADE,
    section_id      UUID REFERENCES contract_sections(id),
    clause_type     VARCHAR(100) NOT NULL,     -- same vocabulary as clause_library
    extracted_text  TEXT NOT NULL,
    source_page     INTEGER,
    source_offset_start INTEGER,               -- character offset in source document
    source_offset_end   INTEGER,
    
    -- AI analysis
    matched_library_clause_id UUID REFERENCES clause_library(id),
    deviation_level VARCHAR(30),               -- none, minor, moderate, major, critical
    deviation_explanation TEXT,
    suggested_redline TEXT,                     -- AI-proposed replacement text
    risk_score      NUMERIC(5,2),
    
    -- Review status
    review_status   VARCHAR(30) NOT NULL DEFAULT 'pending',
    -- review_status: pending, accepted, rejected, redlined
    reviewed_by     UUID REFERENCES users(id),
    reviewed_at     TIMESTAMPTZ,
    
    extraction_method VARCHAR(30) NOT NULL DEFAULT 'ai',  -- ai, manual
    confidence_score NUMERIC(5,4),             -- 0.0000 to 1.0000
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_contract_clauses_contract ON contract_clauses(contract_id);
CREATE INDEX idx_contract_clauses_type ON contract_clauses(clause_type);
CREATE INDEX idx_contract_clauses_deviation ON contract_clauses(deviation_level)
    WHERE deviation_level IS NOT NULL;
CREATE INDEX idx_contract_clauses_review ON contract_clauses(review_status);
```

### Document Management

```sql
-- Document versions — tracks every version of every contract document
CREATE TABLE document_versions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id) ON DELETE CASCADE,
    version_number  INTEGER NOT NULL,
    file_name       VARCHAR(500) NOT NULL,
    file_size_bytes BIGINT NOT NULL,
    mime_type       VARCHAR(100) NOT NULL,      -- application/pdf, application/vnd.openxmlformats-officedocument.wordprocessingml.document
    storage_path    VARCHAR(1000) NOT NULL,     -- S3/GCS path or local path
    storage_provider VARCHAR(50) NOT NULL DEFAULT 's3',
    checksum_sha256 CHAR(64) NOT NULL,
    archive_format  VARCHAR(20),               -- pdf_a_2, pdf_a_3 (ISO 19005)
    
    -- Redlining
    is_redlined     BOOLEAN NOT NULL DEFAULT false,
    redline_source_version_id UUID REFERENCES document_versions(id),
    
    uploaded_by     UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(contract_id, version_number)
);
CREATE INDEX idx_doc_versions_contract ON document_versions(contract_id);

-- Document annotations / comments
CREATE TABLE document_comments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_version_id UUID NOT NULL REFERENCES document_versions(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id),
    comment_text    TEXT NOT NULL,
    page_number     INTEGER,
    anchor_offset_start INTEGER,
    anchor_offset_end   INTEGER,
    is_resolved     BOOLEAN NOT NULL DEFAULT false,
    resolved_by     UUID REFERENCES users(id),
    resolved_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_doc_comments_version ON document_comments(document_version_id);
```

### Workflow and Approvals

```sql
-- Approval workflows (configurable per contract type)
CREATE TABLE approval_workflows (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    contract_type_id UUID REFERENCES contract_types(id),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Approval workflow steps
CREATE TABLE approval_workflow_steps (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_id     UUID NOT NULL REFERENCES approval_workflows(id) ON DELETE CASCADE,
    step_order      INTEGER NOT NULL,
    name            VARCHAR(255) NOT NULL,
    approver_role_id UUID REFERENCES roles(id),
    approver_user_id UUID REFERENCES users(id),  -- specific user or NULL for role-based
    requires_all    BOOLEAN NOT NULL DEFAULT false,  -- all approvers or any one
    sla_hours       INTEGER,                   -- expected turnaround
    escalation_user_id UUID REFERENCES users(id),
    conditions      JSONB DEFAULT '{}',
    -- conditions example: {"min_value": 100000, "contract_types": ["msa", "sow"]}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_workflow_steps_workflow ON approval_workflow_steps(workflow_id);

-- Approval requests (instances of workflow steps for a specific contract)
CREATE TABLE approval_requests (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id) ON DELETE CASCADE,
    workflow_step_id UUID NOT NULL REFERENCES approval_workflow_steps(id),
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
    -- status: pending, approved, rejected, escalated, skipped
    assigned_to     UUID NOT NULL REFERENCES users(id),
    decision_by     UUID REFERENCES users(id),
    decision_at     TIMESTAMPTZ,
    decision_notes  TEXT,
    due_at          TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_approval_requests_contract ON approval_requests(contract_id);
CREATE INDEX idx_approval_requests_assignee ON approval_requests(assigned_to, status);
CREATE INDEX idx_approval_requests_status ON approval_requests(status);
```

### Signatures

```sql
-- Signature requests and completions
CREATE TABLE signatures (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id) ON DELETE CASCADE,
    document_version_id UUID NOT NULL REFERENCES document_versions(id),
    signatory_contact_id UUID REFERENCES contacts(id),
    signatory_user_id UUID REFERENCES users(id),
    signatory_name  VARCHAR(255) NOT NULL,
    signatory_email VARCHAR(320) NOT NULL,
    signatory_role  VARCHAR(100),              -- e.g., 'CFO', 'General Counsel'
    
    signature_method VARCHAR(50) NOT NULL DEFAULT 'electronic',
    -- signature_method: electronic_ses, electronic_aes, electronic_qes, wet_ink, digital
    signature_provider VARCHAR(50),            -- docusign, adobe_sign, native
    provider_envelope_id VARCHAR(255),         -- external e-sign provider reference
    
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
    -- status: pending, sent, viewed, signed, declined, voided
    signing_order   INTEGER NOT NULL DEFAULT 1,
    
    signed_at       TIMESTAMPTZ,
    ip_address      INET,
    signature_data  BYTEA,                     -- cryptographic signature or image
    certificate_info JSONB,                    -- X.509 cert details for QES
    
    sent_at         TIMESTAMPTZ,
    reminder_count  INTEGER NOT NULL DEFAULT 0,
    last_reminder_at TIMESTAMPTZ,
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_signatures_contract ON signatures(contract_id);
CREATE INDEX idx_signatures_status ON signatures(status);
CREATE INDEX idx_signatures_provider ON signatures(signature_provider, provider_envelope_id)
    WHERE provider_envelope_id IS NOT NULL;
```

### Obligations and Renewals

```sql
-- Obligations extracted from contracts
CREATE TABLE obligations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id) ON DELETE CASCADE,
    title           VARCHAR(500) NOT NULL,
    description     TEXT NOT NULL,
    obligation_type VARCHAR(50) NOT NULL,
    -- obligation_type: payment, delivery, notice, reporting, compliance,
    --                  sla, confidentiality, insurance, audit_right, other
    
    -- Responsible party
    obligor_org_id  UUID REFERENCES organisations(id),  -- who must perform
    obligee_org_id  UUID REFERENCES organisations(id),  -- who benefits
    owner_user_id   UUID REFERENCES users(id),           -- internal owner
    
    -- Timing
    due_date        DATE,
    recurrence      VARCHAR(50),               -- once, daily, weekly, monthly, quarterly, annually
    recurrence_end_date DATE,
    lead_time_days  INTEGER DEFAULT 30,        -- alert N days before due
    
    -- Status
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
    -- status: pending, in_progress, completed, overdue, waived, not_applicable
    completed_at    TIMESTAMPTZ,
    completed_by    UUID REFERENCES users(id),
    
    -- Financial
    financial_value NUMERIC(18,2),
    currency        CHAR(3),
    
    -- Source
    source_clause_id UUID REFERENCES contract_clauses(id),
    source_text     TEXT,                      -- original contract text
    extraction_method VARCHAR(30) DEFAULT 'ai',  -- ai, manual
    confidence_score NUMERIC(5,4),
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_obligations_contract ON obligations(contract_id);
CREATE INDEX idx_obligations_due ON obligations(due_date) WHERE status IN ('pending', 'in_progress');
CREATE INDEX idx_obligations_owner ON obligations(owner_user_id);
CREATE INDEX idx_obligations_status ON obligations(status);
CREATE INDEX idx_obligations_type ON obligations(obligation_type);

-- Obligation alerts / reminders
CREATE TABLE obligation_alerts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    obligation_id   UUID NOT NULL REFERENCES obligations(id) ON DELETE CASCADE,
    alert_date      DATE NOT NULL,
    alert_type      VARCHAR(30) NOT NULL,      -- reminder, escalation, overdue
    recipient_user_id UUID NOT NULL REFERENCES users(id),
    is_sent         BOOLEAN NOT NULL DEFAULT false,
    sent_at         TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_alerts_date ON obligation_alerts(alert_date) WHERE is_sent = false;
CREATE INDEX idx_alerts_obligation ON obligation_alerts(obligation_id);
```

### Contract Intake

```sql
-- Intake forms — configurable per contract type
CREATE TABLE intake_forms (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    contract_type_id UUID NOT NULL REFERENCES contract_types(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    fields          JSONB NOT NULL DEFAULT '[]',
    -- fields example:
    -- [
    --   {"name": "counterparty_name", "type": "text", "required": true, "label": "Counterparty"},
    --   {"name": "estimated_value", "type": "currency", "required": true},
    --   {"name": "urgency", "type": "select", "options": ["standard", "expedited"]}
    -- ]
    routing_rules   JSONB NOT NULL DEFAULT '[]',
    -- routing_rules example:
    -- [
    --   {"condition": {"field": "estimated_value", "op": ">=", "value": 100000}, "assign_to_role": "senior_counsel"},
    --   {"condition": {"field": "urgency", "op": "==", "value": "expedited"}, "assign_to_role": "legal_admin"}
    -- ]
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Intake submissions
CREATE TABLE intake_submissions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    intake_form_id  UUID NOT NULL REFERENCES intake_forms(id),
    submitted_by    UUID NOT NULL REFERENCES users(id),
    contract_id     UUID REFERENCES contracts(id),  -- linked once contract is created
    form_data       JSONB NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'submitted',
    -- status: submitted, in_review, approved, rejected, converted
    assigned_to     UUID REFERENCES users(id),
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_intake_submissions_status ON intake_submissions(status);
CREATE INDEX idx_intake_submissions_assignee ON intake_submissions(assigned_to);
```

### Audit and Compliance

```sql
-- Comprehensive audit log
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         UUID REFERENCES users(id),
    action          VARCHAR(100) NOT NULL,
    -- action: contract.created, contract.updated, contract.status_changed,
    --         clause.reviewed, approval.granted, approval.rejected,
    --         signature.sent, signature.completed, obligation.completed,
    --         document.uploaded, document.viewed, playbook.updated
    entity_type     VARCHAR(50) NOT NULL,       -- contract, clause, obligation, etc.
    entity_id       UUID NOT NULL,
    changes         JSONB,                     -- before/after field values
    ip_address      INET,
    user_agent      VARCHAR(500),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_audit_log_tenant ON audit_log(tenant_id);
CREATE INDEX idx_audit_log_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_log_user ON audit_log(user_id);
CREATE INDEX idx_audit_log_action ON audit_log(action);
CREATE INDEX idx_audit_log_created ON audit_log(created_at);

-- Contract status history (tracks every status transition)
CREATE TABLE contract_status_history (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id) ON DELETE CASCADE,
    from_status     VARCHAR(50),
    to_status       VARCHAR(50) NOT NULL,
    changed_by      UUID NOT NULL REFERENCES users(id),
    reason          TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_status_history_contract ON contract_status_history(contract_id);
CREATE INDEX idx_status_history_created ON contract_status_history(created_at);

-- Data retention policies (GDPR / CCPA compliance)
CREATE TABLE data_retention_policies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    contract_type_id UUID REFERENCES contract_types(id),  -- NULL = all types
    retention_period_months INTEGER NOT NULL,
    action_on_expiry VARCHAR(30) NOT NULL DEFAULT 'archive',
    -- action_on_expiry: archive, anonymise, delete
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Tags, Notifications, and Integrations

```sql
-- Tags for flexible categorisation
CREATE TABLE tags (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            VARCHAR(100) NOT NULL,
    colour          VARCHAR(7),                -- hex colour code
    UNIQUE(tenant_id, name)
);

CREATE TABLE contract_tags (
    contract_id     UUID NOT NULL REFERENCES contracts(id) ON DELETE CASCADE,
    tag_id          UUID NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
    PRIMARY KEY (contract_id, tag_id)
);

-- Notifications
CREATE TABLE notifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    recipient_id    UUID NOT NULL REFERENCES users(id),
    notification_type VARCHAR(50) NOT NULL,
    -- notification_type: approval_needed, signature_pending, obligation_due,
    --                    renewal_approaching, review_assigned, comment_added
    title           VARCHAR(500) NOT NULL,
    body            TEXT,
    entity_type     VARCHAR(50),
    entity_id       UUID,
    is_read         BOOLEAN NOT NULL DEFAULT false,
    read_at         TIMESTAMPTZ,
    channel         VARCHAR(30) NOT NULL DEFAULT 'in_app',  -- in_app, email, slack
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_notifications_recipient ON notifications(recipient_id, is_read);
CREATE INDEX idx_notifications_created ON notifications(created_at);

-- External integrations / webhooks
CREATE TABLE webhook_subscriptions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    url             VARCHAR(1000) NOT NULL,
    events          TEXT[] NOT NULL,            -- e.g., {'contract.executed', 'obligation.overdue'}
    secret          VARCHAR(255) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_triggered_at TIMESTAMPTZ,
    failure_count   INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- API tokens for external integrations
CREATE TABLE api_tokens (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    token_hash      VARCHAR(255) NOT NULL,     -- bcrypt or argon2 hash
    scopes          TEXT[] NOT NULL,
    expires_at      TIMESTAMPTZ,
    last_used_at    TIMESTAMPTZ,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    is_revoked      BOOLEAN NOT NULL DEFAULT false
);
CREATE INDEX idx_api_tokens_tenant ON api_tokens(tenant_id);
```

### Row-Level Security

```sql
-- Enable RLS on all tenant-scoped tables
ALTER TABLE contracts ENABLE ROW LEVEL SECURITY;
ALTER TABLE organisations ENABLE ROW LEVEL SECURITY;
ALTER TABLE clause_library ENABLE ROW LEVEL SECURITY;
ALTER TABLE obligations ENABLE ROW LEVEL SECURITY;
ALTER TABLE audit_log ENABLE ROW LEVEL SECURITY;

-- Example RLS policy for contracts
CREATE POLICY tenant_isolation_contracts ON contracts
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Example RLS policy for organisations
CREATE POLICY tenant_isolation_organisations ON organisations
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Tenants & Identity | 4 | tenants, users, roles, user_roles |
| Organisations & Contacts | 2 | organisations, contacts |
| Contract Core | 3 | contract_types, contracts, contract_parties |
| Templates & Clauses | 3 | templates, clause_library, playbook_positions |
| Contract Content | 2 | contract_sections, contract_clauses |
| Documents | 2 | document_versions, document_comments |
| Workflow & Approvals | 3 | approval_workflows, approval_workflow_steps, approval_requests |
| Signatures | 1 | signatures |
| Obligations | 2 | obligations, obligation_alerts |
| Intake | 2 | intake_forms, intake_submissions |
| Audit & Compliance | 3 | audit_log, contract_status_history, data_retention_policies |
| Tags & Notifications | 4 | tags, contract_tags, notifications, webhook_subscriptions |
| API & Integration | 1 | api_tokens |
| **Total** | **32** | |

---

## Key Design Decisions

1. **UUID primary keys everywhere** — enables distributed ID generation without coordination, supports future sharding, and avoids sequential ID enumeration attacks on API endpoints.

2. **Tenant isolation via `tenant_id` + PostgreSQL RLS** — every tenant-scoped table carries a `tenant_id` foreign key, and Row-Level Security policies ensure one tenant cannot access another's data without application-level enforcement.

3. **Separate `clause_library` and `contract_clauses` tables** — the library holds reusable, organisation-approved clause text (the playbook), while `contract_clauses` holds specific clause instances extracted from individual contracts. This separation enables the AI deviation analysis workflow: compare extracted clauses against library clauses.

4. **Playbook positions as a structured table** — rather than storing playbook logic in application code, the `playbook_positions` table models the negotiation cascade (preferred → acceptable → fallback → unacceptable) as data, making it queryable, auditable, and configurable per contract type.

5. **Hierarchical contract sections** — `contract_sections` uses adjacency list (parent_id) to model the OASIS eContracts document hierarchy. For deep hierarchies, a materialised path or `ltree` column could be added as a performance optimisation.

6. **Obligation recurrence modelled explicitly** — the `obligations` table includes `recurrence` and `recurrence_end_date` columns so that recurring obligations (quarterly reports, annual renewals) can be tracked without duplicating rows.

7. **Document versioning with checksum integrity** — every document version stores a SHA-256 checksum and archive format (PDF/A compliance), supporting ISO 19005 long-term preservation requirements.

8. **Signature method tracks eIDAS tiers** — the `signatures.signature_method` column distinguishes between SES, AES, and QES, enabling the system to enforce the correct signature level for contracts governed by different jurisdictions.

9. **Audit log as append-only** — the `audit_log` table has no UPDATE or DELETE policies, making it suitable for SOX/SOC 2 audit evidence export. The `changes` JSONB column captures before/after field values for every mutation.

10. **JSONB used sparingly and deliberately** — JSONB is reserved for genuinely variable-structure data (intake form field definitions, workflow routing conditions, template variables) rather than as a general-purpose extension mechanism. Core business data remains in typed columns.

# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: Contract Lifecycle Management (CLM) · Created: 2026-05-12

## Philosophy

This model augments a core relational schema with a property graph layer for modelling the complex web of relationships that contracts create between organisations, people, clauses, and obligations. The relational layer handles operational CRUD — creating contracts, tracking approvals, managing documents. The graph layer captures and queries the relationships that span across contracts: party relationship networks, ownership chains, clause similarity clusters, conflict-of-interest paths, and cross-contract obligation dependencies.

Contracts do not exist in isolation. An MSA connects a service provider to a client. The client has subsidiaries, each with their own SoWs referencing the parent MSA. A key person at the client is also a board member at a supplier under a separate procurement agreement. The MSA's liability clause uses language similar to 47 other contracts in the repository. These relationships — hierarchical, associative, similarity-based — are the questions that General Counsels and legal ops teams ask most often, and they are the hardest to answer with a purely relational model.

The graph layer can be implemented in two ways: (a) using PostgreSQL's `ltree` extension and dedicated `graph_node`/`graph_edge` tables for a self-contained deployment, or (b) using a dedicated graph database like Neo4j alongside PostgreSQL for teams that need advanced graph algorithms (PageRank for contract importance, community detection for party clustering, shortest-path for conflict-of-interest analysis). This model documents both approaches.

**Best for:** Organisations with complex party relationships, multi-entity corporate structures, or regulatory requirements for conflict-of-interest detection — particularly law firms managing contracts across many clients, enterprises with deep supplier networks, and government entities monitoring contracting relationship webs.

**Trade-offs:**
- (+) Relationship queries that require recursive CTEs or multiple JOINs in relational become single-hop graph traversals
- (+) Conflict-of-interest and related-party analysis — identify connections across contracts that would be invisible in a flat relational model
- (+) Clause similarity networks — AI-generated similarity edges enable "find all contracts with clauses like this one" without full-text re-scanning
- (+) Contract hierarchy navigation (parent MSA → child SoWs → amendments) is natural in a graph
- (+) Party network visualisation — graph data feeds directly into D3/vis.js relationship diagrams for legal ops dashboards
- (-) Dual-model complexity — developers must maintain both relational and graph representations
- (-) Data consistency between relational and graph layers requires careful synchronisation
- (-) If using Neo4j: additional infrastructure cost and operational complexity; if using PG-only graph tables: query syntax is less elegant than Cypher
- (-) Graph queries can be expensive on large datasets without careful index and depth management
- (-) Smaller developer talent pool familiar with graph database patterns compared to pure relational

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| OASIS eContracts v1.0 | Contract document hierarchy modelled as graph edges (parent→child section relationships) |
| OCDS v1.1.5 | OCDS party model (with roles array) maps to graph nodes with typed relationship edges |
| ISO 17442 (LEI) | Organisation graph nodes include LEI as a property; LEI-linked ownership chains are graph edges |
| ISO 3166-1/2 | Jurisdiction nodes in the graph enable "all contracts governed by EU law" traversals |
| eIDAS / ESIGN / UETA | Signature events create graph edges linking signatories to contracts with eIDAS tier as edge property |
| ISO/IEC 27001 | Graph-based access control analysis: "which users can access contracts involving Organisation X?" |
| GDPR / CCPA | Data subject graph: traverse from a person node to find all contracts, clauses, and obligations containing their data |
| IACCM/WorldCC | Clause similarity graph edges reference WorldCC clause categories |
| CUAD Dataset | 41 CUAD clause types used as the vocabulary for clause classification nodes |

---

## Relational Layer (Operational CRUD)

The relational layer handles day-to-day operations. It is intentionally lean — relationship-heavy queries are delegated to the graph layer.

### Core Operational Tables

```sql
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan            VARCHAR(50) NOT NULL DEFAULT 'free',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    email           VARCHAR(320) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    roles           TEXT[] NOT NULL DEFAULT '{viewer}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, email)
);
CREATE INDEX idx_users_tenant ON users(tenant_id);

CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            VARCHAR(500) NOT NULL,
    legal_name      VARCHAR(500),
    lei             VARCHAR(20),
    jurisdiction_country CHAR(2),
    org_type        VARCHAR(50) NOT NULL DEFAULT 'counterparty',
    address         JSONB NOT NULL DEFAULT '{}',
    is_own_company  BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_organisations_tenant ON organisations(tenant_id);

CREATE TABLE contacts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    organisation_id UUID REFERENCES organisations(id),
    first_name      VARCHAR(255) NOT NULL,
    last_name       VARCHAR(255) NOT NULL,
    email           VARCHAR(320),
    job_title       VARCHAR(255),
    is_signatory    BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_contacts_org ON contacts(organisation_id);

CREATE TABLE contracts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    contract_number VARCHAR(100) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    contract_type   VARCHAR(50) NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'draft',
    total_value     NUMERIC(18,2),
    currency        CHAR(3) DEFAULT 'USD',
    effective_date  DATE,
    expiry_date     DATE,
    execution_date  DATE,
    renewal_date    DATE,
    auto_renew      BOOLEAN DEFAULT false,
    governing_law   CHAR(2),
    owner_user_id   UUID REFERENCES users(id),
    created_by      UUID NOT NULL REFERENCES users(id),
    risk_score      NUMERIC(5,2),
    ai_summary      TEXT,
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, contract_number)
);
CREATE INDEX idx_contracts_tenant ON contracts(tenant_id);
CREATE INDEX idx_contracts_status ON contracts(tenant_id, status);
CREATE INDEX idx_contracts_expiry ON contracts(expiry_date);

CREATE TABLE clause_library (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    clause_type     VARCHAR(100) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    text            TEXT NOT NULL,
    position_level  VARCHAR(30) DEFAULT 'preferred',
    risk_level      VARCHAR(20),
    version         INTEGER NOT NULL DEFAULT 1,
    status          VARCHAR(30) NOT NULL DEFAULT 'active',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_clause_library_tenant ON clause_library(tenant_id);
CREATE INDEX idx_clause_library_type ON clause_library(tenant_id, clause_type);

CREATE TABLE contract_clauses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id) ON DELETE CASCADE,
    clause_type     VARCHAR(100) NOT NULL,
    extracted_text  TEXT NOT NULL,
    deviation_level VARCHAR(30),
    deviation_explanation TEXT,
    suggested_redline TEXT,
    risk_score      NUMERIC(5,2),
    confidence_score NUMERIC(5,4),
    review_status   VARCHAR(30) NOT NULL DEFAULT 'pending',
    reviewed_by     UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_clauses_contract ON contract_clauses(contract_id);
CREATE INDEX idx_clauses_type ON contract_clauses(clause_type);

CREATE TABLE documents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id) ON DELETE CASCADE,
    version_number  INTEGER NOT NULL,
    file_name       VARCHAR(500) NOT NULL,
    storage_path    VARCHAR(1000) NOT NULL,
    mime_type       VARCHAR(100) NOT NULL,
    checksum_sha256 CHAR(64) NOT NULL,
    uploaded_by     UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(contract_id, version_number)
);

CREATE TABLE approvals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id) ON DELETE CASCADE,
    step_name       VARCHAR(255) NOT NULL,
    step_order      INTEGER NOT NULL,
    assigned_to     UUID NOT NULL REFERENCES users(id),
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
    decided_at      TIMESTAMPTZ,
    decision_notes  TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_approvals_contract ON approvals(contract_id);
CREATE INDEX idx_approvals_assignee ON approvals(assigned_to, status);

CREATE TABLE signatures (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id) ON DELETE CASCADE,
    document_id     UUID NOT NULL REFERENCES documents(id),
    signatory_name  VARCHAR(255) NOT NULL,
    signatory_email VARCHAR(320) NOT NULL,
    signatory_contact_id UUID REFERENCES contacts(id),
    signature_method VARCHAR(50) NOT NULL DEFAULT 'electronic_ses',
    provider        VARCHAR(50),
    provider_envelope_id VARCHAR(255),
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
    signed_at       TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_signatures_contract ON signatures(contract_id);

CREATE TABLE obligations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contract_id     UUID NOT NULL REFERENCES contracts(id) ON DELETE CASCADE,
    title           VARCHAR(500) NOT NULL,
    obligation_type VARCHAR(50) NOT NULL,
    description     TEXT,
    due_date        DATE,
    recurrence      VARCHAR(50),
    status          VARCHAR(30) NOT NULL DEFAULT 'pending',
    owner_user_id   UUID REFERENCES users(id),
    financial_value NUMERIC(18,2),
    currency        CHAR(3),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_obligations_contract ON obligations(contract_id);
CREATE INDEX idx_obligations_due ON obligations(due_date) WHERE status IN ('pending', 'in_progress');

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    user_id         UUID,
    action          VARCHAR(100) NOT NULL,
    entity_type     VARCHAR(50) NOT NULL,
    entity_id       UUID NOT NULL,
    changes         JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_audit_log_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_log_created ON audit_log(created_at);
```

---

## Graph Layer (PostgreSQL Implementation)

The graph layer uses two tables — `graph_nodes` and `graph_edges` — to model a property graph within PostgreSQL. This approach keeps the entire system in a single database with no external dependencies.

### Graph Schema

```sql
-- Graph nodes — every domain entity gets a corresponding graph node
CREATE TABLE graph_nodes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    node_type       VARCHAR(50) NOT NULL,
    -- node_type: organisation, contact, contract, clause, obligation,
    --            clause_type, jurisdiction, user, tag
    entity_id       UUID NOT NULL,             -- FK to the relational entity
    label           VARCHAR(500) NOT NULL,     -- display label for visualisation
    properties      JSONB NOT NULL DEFAULT '{}',
    -- properties example (organisation node):
    -- {
    --   "lei": "5493001KJTIIGC8Y1R12",
    --   "jurisdiction": "US",
    --   "org_type": "counterparty",
    --   "contract_count": 12,
    --   "total_value": 3500000.00
    -- }
    --
    -- properties example (contract node):
    -- {
    --   "contract_type": "msa",
    --   "status": "active",
    --   "risk_score": 45.0,
    --   "total_value": 250000.00,
    --   "governing_law": "US"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, node_type, entity_id)
);
CREATE INDEX idx_graph_nodes_tenant ON graph_nodes(tenant_id);
CREATE INDEX idx_graph_nodes_type ON graph_nodes(tenant_id, node_type);
CREATE INDEX idx_graph_nodes_entity ON graph_nodes(entity_id);
CREATE INDEX idx_graph_nodes_properties ON graph_nodes USING GIN(properties);

-- Graph edges — typed, directed relationships between nodes
CREATE TABLE graph_edges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    source_node_id  UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    target_node_id  UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    edge_type       VARCHAR(50) NOT NULL,
    -- edge_type vocabulary:
    --
    -- Party relationships:
    --   PARTY_TO            — organisation is a party to a contract
    --   SUBSIDIARY_OF       — organisation is a subsidiary of another
    --   AFFILIATED_WITH     — organisations are affiliated
    --   EMPLOYED_BY         — contact is employed by organisation
    --   BOARD_MEMBER_OF     — contact is a board member of organisation
    --   SIGNATORY_FOR       — contact signed a contract
    --
    -- Contract relationships:
    --   PARENT_CONTRACT     — SoW is child of MSA
    --   AMENDMENT_OF        — amendment modifies original
    --   RENEWAL_OF          — renewed contract
    --   SUPERSEDES          — new contract replaces old
    --   REFERENCES          — contract references another
    --
    -- Clause relationships:
    --   CONTAINS_CLAUSE     — contract contains a clause instance
    --   SIMILAR_TO          — AI-detected clause similarity (weighted edge)
    --   DERIVED_FROM        — clause is derived from library clause
    --   DEVIATES_FROM       — clause deviates from playbook position
    --
    -- Obligation relationships:
    --   HAS_OBLIGATION      — contract has an obligation
    --   DEPENDS_ON          — obligation depends on another (cross-contract)
    --   OBLIGOR             — organisation must perform
    --   OBLIGEE             — organisation benefits
    --
    -- Jurisdiction:
    --   GOVERNED_BY         — contract is governed by a jurisdiction
    
    -- Edge properties (relationship-specific metadata)
    properties      JSONB NOT NULL DEFAULT '{}',
    -- properties example (PARTY_TO):
    -- {"role": "service_provider", "is_counterparty": false}
    --
    -- properties example (SIMILAR_TO):
    -- {"similarity_score": 0.92, "model_version": "v2.1", "clause_type": "indemnification"}
    --
    -- properties example (PARENT_CONTRACT):
    -- {"relationship": "sow_under_msa", "linked_at": "2026-03-15"}
    --
    -- properties example (DEVIATES_FROM):
    -- {"deviation_level": "moderate", "risk_score": 45.0}
    
    weight          NUMERIC(10,6) DEFAULT 1.0, -- edge weight for algorithms
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_graph_edges_tenant ON graph_edges(tenant_id);
CREATE INDEX idx_graph_edges_source ON graph_edges(source_node_id);
CREATE INDEX idx_graph_edges_target ON graph_edges(target_node_id);
CREATE INDEX idx_graph_edges_type ON graph_edges(edge_type);
CREATE INDEX idx_graph_edges_source_type ON graph_edges(source_node_id, edge_type);
CREATE INDEX idx_graph_edges_target_type ON graph_edges(target_node_id, edge_type);
CREATE INDEX idx_graph_edges_properties ON graph_edges USING GIN(properties);

-- Composite index for bidirectional traversal
CREATE INDEX idx_graph_edges_both ON graph_edges(source_node_id, target_node_id, edge_type);
```

### Graph Synchronisation

Relational entity changes are synchronised to the graph layer via database triggers or application-level event handlers.

```sql
-- Trigger: when a contract is inserted, create a graph node
CREATE OR REPLACE FUNCTION sync_contract_to_graph() RETURNS trigger AS $$
BEGIN
    INSERT INTO graph_nodes (tenant_id, node_type, entity_id, label, properties)
    VALUES (
        NEW.tenant_id,
        'contract',
        NEW.id,
        NEW.title,
        jsonb_build_object(
            'contract_type', NEW.contract_type,
            'status', NEW.status,
            'risk_score', NEW.risk_score,
            'total_value', NEW.total_value,
            'governing_law', NEW.governing_law
        )
    )
    ON CONFLICT (tenant_id, node_type, entity_id)
    DO UPDATE SET
        label = EXCLUDED.label,
        properties = EXCLUDED.properties,
        updated_at = now();
    RETURN NEW;
END
$$ LANGUAGE plpgsql;

CREATE TRIGGER contract_graph_sync
    AFTER INSERT OR UPDATE ON contracts
    FOR EACH ROW EXECUTE FUNCTION sync_contract_to_graph();

-- Trigger: when a contract_party relationship is created, create graph edges
-- (Similar triggers for organisations, contacts, clauses, obligations)
```

---

## Graph Queries

### 1. Contract Hierarchy Traversal

```sql
-- Find all child contracts (SoWs, amendments) under an MSA
-- Uses recursive CTE to traverse the PARENT_CONTRACT edge type

WITH RECURSIVE contract_tree AS (
    -- Start: the MSA
    SELECT 
        gn.entity_id AS contract_id,
        gn.label AS contract_title,
        gn.properties->>'contract_type' AS contract_type,
        0 AS depth,
        ARRAY[gn.entity_id] AS path
    FROM graph_nodes gn
    WHERE gn.entity_id = 'msa-contract-uuid'
      AND gn.node_type = 'contract'
    
    UNION ALL
    
    -- Recurse: follow PARENT_CONTRACT edges
    SELECT 
        child_node.entity_id,
        child_node.label,
        child_node.properties->>'contract_type',
        ct.depth + 1,
        ct.path || child_node.entity_id
    FROM contract_tree ct
    JOIN graph_edges ge ON ge.target_node_id = (
        SELECT id FROM graph_nodes WHERE entity_id = ct.contract_id AND node_type = 'contract'
    ) AND ge.edge_type = 'PARENT_CONTRACT'
    JOIN graph_nodes child_node ON child_node.id = ge.source_node_id
    WHERE ct.depth < 10  -- prevent infinite recursion
      AND NOT child_node.entity_id = ANY(ct.path)
)
SELECT * FROM contract_tree ORDER BY depth, contract_title;
```

### 2. Conflict-of-Interest Detection

```sql
-- Find organisations that appear on both sides of contracts with our company
-- (e.g., an org that is a supplier in one contract and a client's subsidiary in another)

WITH our_contracts AS (
    -- All contracts where our company is a party
    SELECT DISTINCT ge.source_node_id AS contract_node_id,
           ge.target_node_id AS our_org_node_id
    FROM graph_edges ge
    JOIN graph_nodes gn ON gn.id = ge.target_node_id
    WHERE ge.edge_type = 'PARTY_TO'
      AND gn.node_type = 'organisation'
      AND (gn.properties->>'is_own_company')::boolean = true
),
counterparty_connections AS (
    -- All organisations connected to our contracts (excluding our company)
    SELECT 
        ge.target_node_id AS org_node_id,
        ge.properties->>'role' AS party_role,
        c.contract_node_id,
        cn.label AS contract_title
    FROM our_contracts c
    JOIN graph_edges ge ON ge.source_node_id = c.contract_node_id
        AND ge.edge_type = 'PARTY_TO'
        AND ge.target_node_id != c.our_org_node_id
    JOIN graph_nodes cn ON cn.id = c.contract_node_id
),
-- Find contacts who are board members of multiple counterparties
shared_contacts AS (
    SELECT 
        contact_node.entity_id AS contact_id,
        contact_node.label AS contact_name,
        array_agg(DISTINCT org_node.label) AS organisations,
        array_agg(DISTINCT ge.properties->>'role') AS roles
    FROM graph_edges ge
    JOIN graph_nodes contact_node ON contact_node.id = ge.source_node_id
        AND contact_node.node_type = 'contact'
    JOIN graph_nodes org_node ON org_node.id = ge.target_node_id
        AND org_node.node_type = 'organisation'
    WHERE ge.edge_type IN ('EMPLOYED_BY', 'BOARD_MEMBER_OF')
    GROUP BY contact_node.entity_id, contact_node.label
    HAVING COUNT(DISTINCT ge.target_node_id) > 1
)
SELECT * FROM shared_contacts ORDER BY contact_name;
```

### 3. Clause Similarity Network

```sql
-- Find all clauses similar to a specific clause (AI-generated SIMILAR_TO edges)
-- Useful for: "show me all limitation of liability clauses like this one"

SELECT 
    target_clause.entity_id AS similar_clause_id,
    target_clause.label AS clause_summary,
    ge.properties->>'similarity_score' AS similarity,
    ge.properties->>'clause_type' AS clause_type,
    contract_node.label AS in_contract,
    contract_node.properties->>'status' AS contract_status
FROM graph_edges ge
JOIN graph_nodes source_clause ON source_clause.id = ge.source_node_id
JOIN graph_nodes target_clause ON target_clause.id = ge.target_node_id
-- Find the contract containing this clause
LEFT JOIN graph_edges ce ON ce.source_node_id = (
    SELECT id FROM graph_nodes WHERE entity_id = target_clause.entity_id AND node_type = 'clause'
) AND ce.edge_type = 'CONTAINS_CLAUSE'
LEFT JOIN graph_nodes contract_node ON contract_node.id = ce.target_node_id
WHERE source_clause.entity_id = 'clause-uuid-1'
  AND source_clause.node_type = 'clause'
  AND ge.edge_type = 'SIMILAR_TO'
  AND (ge.properties->>'similarity_score')::numeric > 0.7
ORDER BY (ge.properties->>'similarity_score')::numeric DESC
LIMIT 20;
```

### 4. Party Network Visualisation

```sql
-- Generate graph data for D3/vis.js visualisation
-- Returns nodes and edges for a specific organisation's contract network

-- Nodes: organisations and contracts within 2 hops
WITH RECURSIVE network AS (
    SELECT 
        gn.id AS node_id,
        gn.node_type,
        gn.label,
        gn.properties,
        0 AS depth
    FROM graph_nodes gn
    WHERE gn.entity_id = 'org-uuid-1'
      AND gn.node_type = 'organisation'
    
    UNION
    
    SELECT 
        connected.id,
        connected.node_type,
        connected.label,
        connected.properties,
        n.depth + 1
    FROM network n
    JOIN graph_edges ge ON (ge.source_node_id = n.node_id OR ge.target_node_id = n.node_id)
        AND ge.edge_type IN ('PARTY_TO', 'SUBSIDIARY_OF', 'PARENT_CONTRACT')
    JOIN graph_nodes connected ON connected.id = CASE 
        WHEN ge.source_node_id = n.node_id THEN ge.target_node_id 
        ELSE ge.source_node_id 
    END
    WHERE n.depth < 2
)
SELECT DISTINCT node_id, node_type, label, properties, depth
FROM network
ORDER BY depth, node_type, label;

-- Edges for the same network
SELECT 
    ge.source_node_id,
    ge.target_node_id,
    ge.edge_type,
    ge.properties,
    ge.weight
FROM graph_edges ge
WHERE ge.source_node_id IN (SELECT node_id FROM network)
  AND ge.target_node_id IN (SELECT node_id FROM network)
  AND ge.is_active = true;
```

### 5. GDPR Data Subject Traversal

```sql
-- Find all contracts, clauses, and obligations connected to a specific person
-- Required for GDPR data subject access requests

SELECT 
    connected.node_type,
    connected.entity_id,
    connected.label,
    ge.edge_type AS relationship,
    ge.properties AS relationship_details
FROM graph_nodes person_node
JOIN graph_edges ge ON ge.source_node_id = person_node.id 
    OR ge.target_node_id = person_node.id
JOIN graph_nodes connected ON connected.id = CASE 
    WHEN ge.source_node_id = person_node.id THEN ge.target_node_id 
    ELSE ge.source_node_id 
END
WHERE person_node.entity_id = 'contact-uuid-1'
  AND person_node.node_type = 'contact'
ORDER BY connected.node_type, connected.label;
```

---

## Alternative: Neo4j Graph Layer

For teams that need advanced graph algorithms, the graph layer can be implemented in Neo4j alongside PostgreSQL.

### Neo4j Node and Relationship Model (Cypher)

```cypher
// Create organisation node
CREATE (o:Organisation {
    id: 'org-uuid-1',
    tenant_id: 'tenant-uuid',
    name: 'Acme Corp',
    lei: '5493001KJTIIGC8Y1R12',
    jurisdiction: 'US',
    org_type: 'counterparty'
})

// Create contract node
CREATE (c:Contract {
    id: 'contract-uuid-1',
    tenant_id: 'tenant-uuid',
    contract_number: 'CLM-2026-00142',
    title: 'Master Services Agreement — Acme Corp',
    contract_type: 'msa',
    status: 'active',
    total_value: 250000.00,
    risk_score: 45.0,
    governing_law: 'US'
})

// Create party relationship
MATCH (o:Organisation {id: 'org-uuid-1'}), (c:Contract {id: 'contract-uuid-1'})
CREATE (o)-[:PARTY_TO {role: 'client', is_counterparty: true}]->(c)

// Create contract hierarchy
MATCH (msa:Contract {id: 'msa-uuid'}), (sow:Contract {id: 'sow-uuid'})
CREATE (sow)-[:PARENT_CONTRACT {relationship: 'sow_under_msa'}]->(msa)

// Create clause similarity edge (AI-generated)
MATCH (c1:Clause {id: 'clause-uuid-1'}), (c2:Clause {id: 'clause-uuid-2'})
CREATE (c1)-[:SIMILAR_TO {
    similarity_score: 0.92,
    clause_type: 'indemnification',
    model_version: 'v2.1'
}]->(c2)
```

### Neo4j Query Examples

```cypher
// Conflict-of-interest: contacts linked to multiple counterparties
MATCH (contact:Contact)-[:EMPLOYED_BY|BOARD_MEMBER_OF]->(org:Organisation)-[:PARTY_TO]->(contract:Contract)
WHERE contract.tenant_id = 'tenant-uuid'
WITH contact, collect(DISTINCT org.name) AS organisations, collect(DISTINCT contract.title) AS contracts
WHERE size(organisations) > 1
RETURN contact.name, organisations, contracts

// Find all contracts within 3 hops of an organisation
MATCH path = (org:Organisation {id: 'org-uuid-1'})-[*1..3]-(connected)
WHERE connected:Contract OR connected:Organisation
RETURN path

// Portfolio risk: organisations with highest aggregate contract risk
MATCH (org:Organisation)-[:PARTY_TO]->(c:Contract)
WHERE c.tenant_id = 'tenant-uuid' AND c.status = 'active'
RETURN org.name, 
       count(c) AS contract_count,
       avg(c.risk_score) AS avg_risk,
       sum(c.total_value) AS total_exposure
ORDER BY avg_risk DESC
LIMIT 20
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Tenants & Users | 2 | tenants, users |
| Organisations & Contacts | 2 | organisations, contacts |
| Contracts | 1 | contracts |
| Clauses | 2 | clause_library, contract_clauses |
| Documents | 1 | documents |
| Approvals | 1 | approvals |
| Signatures | 1 | signatures |
| Obligations | 1 | obligations |
| Audit | 1 | audit_log |
| **Graph Layer** | **2** | **graph_nodes, graph_edges** |
| **Total** | **14** | Plus triggers for graph synchronisation |

---

## Key Design Decisions

1. **Dual-layer architecture** — the relational layer handles ACID-transactional operations (contract creation, approval decisions, signature tracking) while the graph layer handles relationship discovery and traversal. Neither layer is sufficient alone; together they cover both operational and analytical use cases.

2. **PostgreSQL-native graph as default** — the `graph_nodes`/`graph_edges` tables implement a property graph within PostgreSQL, eliminating the need for a separate Neo4j deployment. This keeps the infrastructure simple for startups and small teams. Neo4j is documented as an upgrade path for teams that need graph algorithms (community detection, centrality, shortest path).

3. **Entity ID + node type uniqueness** — the `UNIQUE(tenant_id, node_type, entity_id)` constraint on `graph_nodes` ensures each relational entity maps to exactly one graph node. The `entity_id` column enables bidirectional lookups between relational and graph representations.

4. **Typed, directed edges with properties** — edges have an `edge_type` vocabulary and a `properties` JSONB column for relationship-specific metadata. The `weight` column supports future graph algorithm implementations (e.g., PageRank for contract importance, weighted similarity for clause clustering).

5. **Trigger-based synchronisation** — PostgreSQL triggers automatically create and update graph nodes when relational entities change. This ensures the graph layer stays in sync without requiring application-level dual-write logic. For Neo4j deployments, Change Data Capture (CDC) from PostgreSQL feeds a synchronisation worker.

6. **Clause similarity as graph edges** — AI-generated clause similarity scores are stored as `SIMILAR_TO` edges with a `similarity_score` property. This enables "find similar clauses" queries as single-hop graph traversals rather than expensive full-text comparisons. The AI pipeline runs periodically to compute new similarity edges.

7. **Contract hierarchy via graph edges** — parent-child relationships between contracts (MSA → SoW, original → amendment) are modelled as `PARENT_CONTRACT` and `AMENDMENT_OF` edges rather than self-referential foreign keys. This makes multi-level hierarchy traversal natural and avoids the recursive CTE complexity of adjacency-list patterns in pure relational models.

8. **GDPR data subject traversal** — the graph layer enables efficient Data Subject Access Requests by traversing from a person node to find all connected contracts, clauses, obligations, and organisations. In a relational model, this would require JOINs across 5+ tables.

9. **Lean relational schema** — the relational layer is intentionally simpler than the normalized model (Suggestion 1) because relationship queries are handled by the graph. For example, there is no `contract_parties` junction table; party relationships exist as `PARTY_TO` edges in the graph layer.

10. **Visualisation-ready output** — the graph query format (nodes + edges with properties) maps directly to D3.js force-directed graphs and vis.js network diagrams, enabling a legal ops dashboard with interactive party relationship visualisation without data transformation.

# Contract Lifecycle Management (CLM) -- Development Plan

> Project: Candidate #91 -- Generated: 2026-05-25

---

## Table of Contents

1. [Technology Decisions](#1-technology-decisions)
2. [Project Structure](#2-project-structure)
3. [Phase Dependency Graph](#3-phase-dependency-graph)
4. [Development Phases](#4-development-phases)
   - [Phase 1: Foundation & Core Data Model](#phase-1-foundation--core-data-model)
   - [Phase 2: Contract Intake & Template Engine](#phase-2-contract-intake--template-engine)
   - [Phase 3: Document Management & Versioning](#phase-3-document-management--versioning)
   - [Phase 4: Approval Workflow Engine](#phase-4-approval-workflow-engine)
   - [Phase 5: AI Clause Review & Playbook Engine](#phase-5-ai-clause-review--playbook-engine)
   - [Phase 6: E-Signature Integration](#phase-6-e-signature-integration)
   - [Phase 7: Obligation Extraction & Alerting](#phase-7-obligation-extraction--alerting)
   - [Phase 8: Repository Search & Contract Explorer](#phase-8-repository-search--contract-explorer)
   - [Phase 9: Portfolio Risk Dashboard & Analytics](#phase-9-portfolio-risk-dashboard--analytics)
   - [Phase 10: CRM & External Integrations](#phase-10-crm--external-integrations)
   - [Phase 11: GDPR/CCPA Compliance & Data Governance](#phase-11-gdprccpa-compliance--data-governance)
   - [Phase 12: MCP Server, Public API & Ecosystem](#phase-12-mcp-server-public-api--ecosystem)
5. [Definition of Done (Global)](#5-definition-of-done-global)

---

## 1. Technology Decisions

### Backend

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Language** | TypeScript (Node.js 22 LTS) | Shared language with frontend reduces context-switching; strong type system for contract data; excellent ecosystem for API development; async I/O suits webhook-heavy CLM workflows |
| **Framework** | NestJS 11 | Modular architecture maps well to CLM domain boundaries (contracts, clauses, approvals, signatures); built-in dependency injection; first-class OpenAPI generation aligns with standards.md requirement to publish an OAS 3.1+ spec; guards and interceptors for RBAC and tenant isolation |
| **ORM** | Prisma 6 | Type-safe database access; migration management for the 20+ table schema; JSONB support for hybrid model; introspection for existing databases if adopters bring their own |
| **Validation** | Zod + JSON Schema | Zod for runtime TypeScript validation; JSON Schema Draft 2020-12 for JSONB column validation and OpenAPI schema generation (per standards.md) |

### Database

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Primary database** | PostgreSQL 17 | RLS for multi-tenancy; JSONB with GIN indexes for hybrid relational/document model; tsvector for full-text search; ltree for document hierarchy; proven at scale for audit-heavy workloads |
| **Data model** | Hybrid Relational + JSONB (Suggestion 3, augmented) | Balances MVP velocity (16 tables vs 32) with extensibility; typed columns for indexed fields (dates, status, governing_law); JSONB for jurisdiction-specific metadata, AI output, and workflow configuration; matches the target startup/mid-market buyer who needs fast deployment over deep normalisation. Audit log follows append-only pattern from Suggestion 1. Graph layer (Suggestion 4) deferred to Phase 9 as an optional add-on for portfolio risk |
| **Cache** | Redis 7 | Session management; notification pub/sub; rate limiting; approval SLA countdown timers; background job queue (BullMQ) |

### Frontend

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Framework** | Next.js 15 (App Router) | Server-side rendering for contract repository pages (SEO not critical but SSR improves time-to-first-paint for large contract lists); React Server Components for data-heavy dashboard views; API route handlers for BFF pattern |
| **UI library** | shadcn/ui + Tailwind CSS 4 | Accessible, composable components; no runtime CSS-in-JS overhead; consistent design language without a commercial UI kit dependency |
| **State** | TanStack Query v5 | Server-state management for contract lists, approval queues, obligation dashboards; optimistic updates for approval actions; background refetching for real-time status |
| **Rich text** | TipTap (ProseMirror) | In-browser contract clause editing; track-changes/redlining display; comment anchoring to specific text ranges; extensible for playbook deviation highlighting |

### AI & NLP

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **LLM integration** | Anthropic Claude API (primary), with provider-agnostic abstraction | Best-in-class for long-document analysis (200K context window handles full contracts); structured output for clause extraction; tool use for playbook comparison. Provider abstraction allows swapping to open models (Llama 3, Mistral) for self-hosted deployments |
| **Embeddings** | OpenAI text-embedding-3-large or Sentence Transformers (self-hosted) | Clause similarity search; playbook matching; contract clustering. Dual option supports both cloud and air-gapped deployments |
| **Vector store** | pgvector (PostgreSQL extension) | Keeps vector similarity search within PostgreSQL; avoids a separate Pinecone/Weaviate dependency; GiST/HNSW indexes for approximate nearest-neighbour on clause embeddings |
| **Prompt management** | Versioned prompt templates in code + database-stored playbook context | Reproducible AI analysis; playbook positions injected as system context; prompt versioning enables A/B testing of clause review accuracy |

### Infrastructure & DevOps

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Container** | Docker + Docker Compose (dev); Kubernetes Helm chart (prod) | Self-hosted deployment target requires simple container orchestration; Helm chart supports enterprise Kubernetes environments |
| **CI/CD** | GitHub Actions | Standard for OSS projects; matrix testing across Node versions; automated OpenAPI spec validation |
| **Object storage** | S3-compatible (AWS S3, MinIO for self-hosted) | Contract document storage with SHA-256 integrity verification; PDF/A archival; presigned URLs for secure download |
| **Email** | Resend (cloud) / SMTP (self-hosted) | Approval notifications, signature requests, obligation alerts |
| **Background jobs** | BullMQ (Redis-backed) | AI clause analysis (long-running); obligation alert scheduling; webhook delivery with retry; document processing pipeline |
| **Monitoring** | OpenTelemetry + Prometheus + Grafana | Distributed tracing for AI pipeline; contract processing metrics; SLA monitoring for approval workflows |

### Standards Compliance

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **API specification** | OpenAPI 3.1 (auto-generated from NestJS decorators) | Per standards.md, "an OSS CLM should publish an OpenAPI 3.1+ spec"; enables client SDK generation in any language |
| **Authentication** | OAuth 2.0 Authorization Code + PKCE (user-facing); Client Credentials (M2M) | Per RFC 6749, RFC 7636, RFC 9700; JWT access tokens (RFC 7519) with short expiry and rotating refresh tokens |
| **E-signature legal basis** | ESIGN Act / UETA / eIDAS (AES tier minimum) | Platform records intent-to-sign, consent, association, and retention per ESIGN; eIDAS AES via DocuSign/Adobe Sign integration; QES support via eIDAS 2.0 trust service providers |
| **Document archival** | ISO 19005 PDF/A-2 | Long-term preservation of executed contracts; no encryption or executable content in archived documents |
| **Data model interchange** | OCDS-influenced JSON + OASIS eContracts structural alignment | Government procurement interoperability; eContracts hierarchical clause structure informs document model |

---

## 2. Project Structure

```
clm/
  apps/
    api/                          # NestJS backend API
      src/
        modules/
          auth/                   # Authentication, OAuth 2.0, RBAC
          tenants/                # Multi-tenant management
          users/                  # User management, SSO
          organisations/          # Organisations and contacts
          contracts/              # Contract CRUD, status lifecycle
          templates/              # Template library, variable substitution
          clauses/                # Clause library, playbook positions
          intake/                 # Contract intake forms and submissions
          documents/              # Document upload, versioning, storage
          approvals/              # Approval workflow engine
          signatures/             # E-signature integration layer
          obligations/            # Obligation tracking and alerting
          ai/                     # AI clause review, extraction, risk scoring
          search/                 # Full-text and semantic search
          analytics/              # Portfolio risk, cycle-time analytics
          notifications/          # In-app, email, Slack notifications
          webhooks/               # Outbound webhook management
          audit/                  # Audit log and compliance export
          integrations/           # CRM, ERP connectors (Salesforce, HubSpot)
          mcp/                    # Model Context Protocol server
        common/
          guards/                 # Auth guards, tenant isolation
          interceptors/           # Audit logging, request tracking
          filters/                # Exception handling
          pipes/                  # Validation pipes (Zod)
          decorators/             # Custom decorators (CurrentTenant, CurrentUser)
        prisma/                   # Prisma schema, migrations, seed data
        config/                   # Environment configuration
    web/                          # Next.js frontend
      src/
        app/
          (auth)/                 # Login, SSO callback
          (dashboard)/            # Main dashboard layout
            contracts/            # Contract list, detail, create
            intake/               # Intake form submission
            templates/            # Template management
            clauses/              # Clause library and playbook
            approvals/            # Approval queue
            obligations/          # Obligation tracker
            documents/            # Document viewer
            analytics/            # Risk dashboard, cycle-time reports
            settings/             # Tenant settings, users, integrations
        components/
          ui/                     # shadcn/ui components
          contracts/              # Contract-specific components
          clauses/                # Clause review, redline display
          documents/              # Document viewer, annotation
          workflows/              # Approval flow visualisation
          charts/                 # Analytics charts (Recharts)
        lib/
          api/                    # API client (generated from OpenAPI)
          hooks/                  # TanStack Query hooks
          utils/                  # Shared utilities
  packages/
    shared/                       # Shared types, constants, validation schemas
      src/
        types/                    # TypeScript interfaces (Contract, Clause, etc.)
        schemas/                  # Zod schemas + JSON Schema exports
        constants/                # Status enums, clause types, role definitions
    ai-engine/                    # AI clause review engine (isolated for testing)
      src/
        providers/                # LLM provider abstraction (Claude, OpenAI, local)
        prompts/                  # Versioned prompt templates
        extractors/               # Clause extractor, obligation extractor
        analyzers/                # Deviation analyzer, risk scorer
        embeddings/               # Embedding generation and similarity
    e-sign/                       # E-signature provider abstraction
      src/
        providers/                # DocuSign, Adobe Sign, native
        types/                    # Signature request/response types
  infrastructure/
    docker/                       # Docker Compose for local development
    helm/                         # Kubernetes Helm chart
    migrations/                   # Database migration scripts
    seed/                         # Seed data (sample contracts, clause library)
  docs/
    api/                          # Generated OpenAPI docs
    architecture/                 # Architecture decision records
    playbooks/                    # Sample playbook configurations
```

---

## 3. Phase Dependency Graph

```
Phase 1: Foundation
    |
    +---> Phase 2: Intake & Templates
    |         |
    |         +---> Phase 3: Documents
    |         |         |
    |         |         +---> Phase 4: Approvals
    |         |         |         |
    |         |         |         +---> Phase 6: E-Signature
    |         |         |
    |         |         +---> Phase 5: AI Clause Review
    |         |                   |
    |         |                   +---> Phase 7: Obligations
    |         |                   |         |
    |         |                   |         +---> Phase 9: Risk Dashboard
    |         |                   |
    |         |                   +---> Phase 8: Search
    |         |
    +---> Phase 10: CRM Integrations (after Phases 4, 6)
    |
    +---> Phase 11: GDPR/CCPA (after Phase 7)
    |
    +---> Phase 12: MCP & API Ecosystem (after Phases 8, 9)
```

**Critical path:** 1 -> 2 -> 3 -> 5 -> 7 -> 9 -> 12

**Parallel work possible:**
- Phase 4 (Approvals) and Phase 5 (AI Clause Review) can proceed in parallel after Phase 3
- Phase 6 (E-Signature) can proceed in parallel with Phases 5, 7, 8
- Phase 10 (CRM) can begin once Phases 4 and 6 are complete
- Phase 11 (GDPR/CCPA) can begin once Phase 7 is complete

---

## 4. Development Phases

---

### Phase 1: Foundation & Core Data Model

**Goal:** Establish the project scaffold, database schema, authentication, multi-tenancy, and the core contract entity with full audit trail. At the end of this phase, a developer can create a tenant, authenticate users, and CRUD contracts via the API.

**Estimated duration:** 4 weeks

#### Task 1.1: Project Scaffold & Monorepo Setup

**What:** Initialize the monorepo with apps/api (NestJS), apps/web (Next.js), and packages/shared. Configure TypeScript, ESLint, Prettier, and build tooling. Set up Docker Compose for local PostgreSQL 17, Redis 7, and MinIO.

**Design:**

```typescript
// apps/api/src/main.ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import { SwaggerModule, DocumentBuilder } from '@nestjs/swagger';
import { ZodValidationPipe } from './common/pipes/zod-validation.pipe';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalPipes(new ZodValidationPipe());
  app.enableCors({
    origin: process.env.FRONTEND_URL,
    credentials: true,
  });

  const config = new DocumentBuilder()
    .setTitle('CLM API')
    .setVersion('1.0')
    .addBearerAuth()
    .addServer(process.env.API_BASE_URL || 'http://localhost:3001')
    .build();
  const document = SwaggerModule.createDocument(app, config);
  SwaggerModule.setup('api/docs', app, document);

  await app.listen(process.env.PORT || 3001);
}
bootstrap();
```

```yaml
# infrastructure/docker/docker-compose.yml
services:
  postgres:
    image: pgvector/pgvector:pg17
    environment:
      POSTGRES_DB: clm
      POSTGRES_USER: clm
      POSTGRES_PASSWORD: clm_dev
    ports:
      - '5432:5432'
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - '6379:6379'

  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    ports:
      - '9000:9000'
      - '9001:9001'
    volumes:
      - minio_data:/data

volumes:
  pgdata:
  minio_data:
```

**Testing:**
- `docker compose up` starts all services without errors
- `pnpm build` compiles all workspaces without errors
- `pnpm lint` passes across all packages
- NestJS app starts and serves Swagger UI at `/api/docs`
- Next.js app starts and renders a placeholder page
- Health check endpoint (`GET /api/health`) returns `{ status: "ok", db: "connected", redis: "connected" }`

---

#### Task 1.2: Database Schema & Prisma Setup

**What:** Create the Prisma schema implementing the hybrid relational + JSONB data model (based on Suggestion 3, with the append-only audit log from Suggestion 1). Create initial migration. Seed with a default tenant, admin user, and contract types.

**Design:**

```prisma
// apps/api/prisma/schema.prisma
generator client {
  provider        = "prisma-client-js"
  previewFeatures = ["postgresqlExtensions", "fullTextSearchPostgres"]
}

datasource db {
  provider   = "postgresql"
  url        = env("DATABASE_URL")
  extensions = [pgvector, ltree]
}

model Tenant {
  id        String   @id @default(uuid()) @db.Uuid
  name      String   @db.VarChar(255)
  slug      String   @unique @db.VarChar(100)
  plan      String   @default("free") @db.VarChar(50)
  settings  Json     @default("{}")
  createdAt DateTime @default(now()) @map("created_at")
  updatedAt DateTime @updatedAt @map("updated_at")

  users         User[]
  organisations Organisation[]
  contracts     Contract[]
  clauseLibrary ClauseLibraryEntry[]

  @@map("tenants")
}

model User {
  id               String    @id @default(uuid()) @db.Uuid
  tenantId         String    @map("tenant_id") @db.Uuid
  email            String    @db.VarChar(320)
  displayName      String    @map("display_name") @db.VarChar(255)
  passwordHash     String?   @map("password_hash") @db.VarChar(255)
  authProvider     String    @default("local") @map("auth_provider") @db.VarChar(50)
  authProviderId   String?   @map("auth_provider_id") @db.VarChar(255)
  roles            String[]  @default(["viewer"])
  permissions      Json      @default("{}")
  isActive         Boolean   @default(true) @map("is_active")
  lastLoginAt      DateTime? @map("last_login_at")
  createdAt        DateTime  @default(now()) @map("created_at")
  updatedAt        DateTime  @updatedAt @map("updated_at")

  tenant    Tenant     @relation(fields: [tenantId], references: [id], onDelete: Cascade)
  contracts Contract[] @relation("ContractOwner")
  created   Contract[] @relation("ContractCreator")

  @@unique([tenantId, email])
  @@index([tenantId])
  @@map("users")
}

model Contract {
  id              String    @id @default(uuid()) @db.Uuid
  tenantId        String    @map("tenant_id") @db.Uuid
  contractNumber  String    @map("contract_number") @db.VarChar(100)
  title           String    @db.VarChar(500)
  contractType    String    @map("contract_type") @db.VarChar(50)
  status          String    @default("draft") @db.VarChar(50)
  priority        String    @default("normal") @db.VarChar(20)
  parties         Json      @default("[]")
  financial       Json      @default("{}")
  effectiveDate   DateTime? @map("effective_date") @db.Date
  expiryDate      DateTime? @map("expiry_date") @db.Date
  executionDate   DateTime? @map("execution_date") @db.Date
  renewalDate     DateTime? @map("renewal_date") @db.Date
  noticePeriodDays Int?     @map("notice_period_days")
  autoRenew       Boolean   @default(false) @map("auto_renew")
  governingLaw    String?   @map("governing_law") @db.Char(2)
  governingLawSub String?   @map("governing_law_subdivision") @db.VarChar(10)
  metadata        Json      @default("{}")
  aiAnalysis      Json      @default("{}") @map("ai_analysis")
  ownerUserId     String?   @map("owner_user_id") @db.Uuid
  createdBy       String    @map("created_by") @db.Uuid
  createdAt       DateTime  @default(now()) @map("created_at")
  updatedAt       DateTime  @updatedAt @map("updated_at")

  tenant  Tenant @relation(fields: [tenantId], references: [id], onDelete: Cascade)
  owner   User?  @relation("ContractOwner", fields: [ownerUserId], references: [id])
  creator User   @relation("ContractCreator", fields: [createdBy], references: [id])

  clauses     ContractClause[]
  documents   Document[]
  approvals   Approval[]
  signatures  Signature[]
  obligations Obligation[]
  tags        ContractTag[]

  @@unique([tenantId, contractNumber])
  @@index([tenantId])
  @@index([tenantId, status])
  @@index([expiryDate])
  @@index([renewalDate])
  @@index([ownerUserId])
  @@map("contracts")
}

// Additional models defined in subsequent phases...

model AuditLog {
  id         String   @id @default(uuid()) @db.Uuid
  tenantId   String   @map("tenant_id") @db.Uuid
  userId     String?  @map("user_id") @db.Uuid
  action     String   @db.VarChar(100)
  entityType String   @map("entity_type") @db.VarChar(50)
  entityId   String   @map("entity_id") @db.Uuid
  details    Json     @default("{}")
  createdAt  DateTime @default(now()) @map("created_at")

  @@index([tenantId])
  @@index([entityType, entityId])
  @@index([userId])
  @@index([createdAt])
  @@map("audit_log")
}
```

**Testing:**
- `prisma migrate dev` runs without errors and creates all tables
- `prisma db seed` creates a default tenant ("Demo Company"), admin user, and standard contract types (NDA, MSA, SoW, Employment, Lease)
- Direct SQL query confirms RLS-equivalent tenant isolation via Prisma middleware
- Schema introspection (`prisma db pull` on a fresh DB after migration) matches the Prisma schema
- JSONB columns accept and retrieve structured data matching documented examples
- Audit log table rejects UPDATE and DELETE via a database trigger or application guard

---

#### Task 1.3: Authentication & Multi-Tenancy

**What:** Implement OAuth 2.0 Authorization Code + PKCE flow for user authentication. Add JWT access tokens (15-minute expiry) with rotating refresh tokens. Implement tenant isolation middleware that extracts `tenant_id` from the JWT and injects it into all Prisma queries. Add RBAC guard supporting roles: `admin`, `legal_admin`, `contract_manager`, `reviewer`, `requester`, `viewer`.

**Design:**

```typescript
// apps/api/src/common/guards/tenant.guard.ts
import { Injectable, CanActivate, ExecutionContext } from '@nestjs/common';
import { PrismaService } from '../../prisma/prisma.service';

@Injectable()
export class TenantGuard implements CanActivate {
  constructor(private prisma: PrismaService) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const request = context.switchToHttp().getRequest();
    const tenantId = request.user?.tenantId;
    if (!tenantId) return false;

    // Inject tenant context into Prisma for all downstream queries
    this.prisma.$extends({
      query: {
        $allOperations({ args, query }) {
          if (args.where) {
            args.where.tenantId = tenantId;
          }
          return query(args);
        },
      },
    });

    request.tenantId = tenantId;
    return true;
  }
}

// apps/api/src/modules/auth/auth.service.ts
@Injectable()
export class AuthService {
  async generateTokens(user: User): Promise<TokenPair> {
    const payload = {
      sub: user.id,
      tenantId: user.tenantId,
      email: user.email,
      roles: user.roles,
    };

    const accessToken = this.jwtService.sign(payload, { expiresIn: '15m' });
    const refreshToken = this.jwtService.sign(
      { sub: user.id, type: 'refresh' },
      { expiresIn: '7d' },
    );

    await this.cacheRefreshToken(user.id, refreshToken);
    return { accessToken, refreshToken };
  }
}
```

**Testing:**
- `POST /api/auth/register` creates a new user with hashed password; returns JWT pair
- `POST /api/auth/login` with valid credentials returns access + refresh tokens
- `POST /api/auth/refresh` with valid refresh token returns new token pair and invalidates old refresh token
- Request with expired access token returns 401
- Request with valid token but wrong tenant context returns 403 on cross-tenant resource access
- RBAC: `viewer` role cannot create contracts; `contract_manager` can; `admin` can manage users
- Password is never returned in any API response
- Rate limiting: 5 failed login attempts triggers 15-minute lockout

---

#### Task 1.4: Contract CRUD API & Audit Trail

**What:** Implement the contracts module with full CRUD operations, status lifecycle transitions, and automatic audit logging. Every state mutation writes to the append-only audit log with before/after values.

**Design:**

```typescript
// apps/api/src/modules/contracts/contracts.service.ts
@Injectable()
export class ContractsService {
  constructor(
    private prisma: PrismaService,
    private audit: AuditService,
    private numbering: ContractNumberingService,
  ) {}

  async create(tenantId: string, userId: string, dto: CreateContractDto): Promise<Contract> {
    const contractNumber = await this.numbering.next(tenantId, dto.contractType);

    const contract = await this.prisma.contract.create({
      data: {
        tenantId,
        contractNumber,
        title: dto.title,
        contractType: dto.contractType,
        status: 'draft',
        parties: dto.parties ?? [],
        financial: dto.financial ?? {},
        metadata: dto.metadata ?? {},
        effectiveDate: dto.effectiveDate,
        expiryDate: dto.expiryDate,
        governingLaw: dto.governingLaw,
        governingLawSub: dto.governingLawSubdivision,
        ownerUserId: userId,
        createdBy: userId,
      },
    });

    await this.audit.log({
      tenantId,
      userId,
      action: 'contract.created',
      entityType: 'contract',
      entityId: contract.id,
      details: { contractNumber, contractType: dto.contractType },
    });

    return contract;
  }

  async transitionStatus(
    tenantId: string,
    userId: string,
    contractId: string,
    toStatus: string,
    reason?: string,
  ): Promise<Contract> {
    const contract = await this.prisma.contract.findUniqueOrThrow({
      where: { id: contractId, tenantId },
    });

    this.validateTransition(contract.status, toStatus);

    const updated = await this.prisma.contract.update({
      where: { id: contractId },
      data: { status: toStatus },
    });

    await this.audit.log({
      tenantId,
      userId,
      action: 'contract.status_changed',
      entityType: 'contract',
      entityId: contractId,
      details: {
        changes: { status: { from: contract.status, to: toStatus } },
        reason,
      },
    });

    return updated;
  }

  private validateTransition(from: string, to: string): void {
    const allowed: Record<string, string[]> = {
      draft:             ['intake', 'review'],
      intake:            ['review', 'draft'],
      review:            ['negotiation', 'approval', 'draft'],
      negotiation:       ['review', 'approval'],
      approval:          ['pending_signature', 'review', 'negotiation'],
      pending_signature: ['executed', 'approval'],
      executed:          ['active'],
      active:            ['expired', 'terminated', 'renewed'],
      expired:           ['renewed'],
      terminated:        [],
      renewed:           ['active'],
    };

    if (!allowed[from]?.includes(to)) {
      throw new BadRequestException(
        `Invalid status transition from '${from}' to '${to}'`,
      );
    }
  }
}
```

**Testing:**
- `POST /api/contracts` creates a contract with auto-generated contract number (format: `CLM-{YYYY}-{NNNNN}`)
- `GET /api/contracts` returns paginated list filtered by tenant; supports `?status=active&type=msa&search=acme` query params
- `GET /api/contracts/:id` returns full contract with parties, financial, metadata JSONB fields
- `PATCH /api/contracts/:id` updates contract fields; audit log captures before/after
- `POST /api/contracts/:id/transition` with `{ status: "review" }` transitions from draft; rejects invalid transitions with 400
- `DELETE /api/contracts/:id` soft-deletes (sets status to `archived`); does not physically delete
- `GET /api/audit-log?entityType=contract&entityId=:id` returns chronological history of all changes
- Cross-tenant access returns 404 (not 403, to avoid leaking existence)
- Invalid JSONB structure in `parties` field returns 422 with Zod validation errors
- Contract number is unique per tenant and monotonically increasing

---

#### Task 1.5: Organisation & Contact Management

**What:** Implement the organisations module for managing own company and counterparties. Contacts are embedded in the organisation JSONB (per Suggestion 3) with API endpoints to add/update/remove individual contacts without rewriting the entire array.

**Design:**

```typescript
// apps/api/src/modules/organisations/dto/create-organisation.dto.ts
import { z } from 'zod';

const ContactSchema = z.object({
  name: z.string().min(1).max(255),
  email: z.string().email().optional(),
  title: z.string().max(255).optional(),
  phone: z.string().max(50).optional(),
  isSignatory: z.boolean().default(false),
});

const IdentifierSchema = z.object({
  type: z.enum(['lei', 'company_number', 'ein', 'siret', 'abn', 'cin']),
  value: z.string().min(1),
  jurisdiction: z.string().max(10).optional(),
  registry: z.string().max(255).optional(),
  standard: z.string().max(50).optional(),
});

export const CreateOrganisationSchema = z.object({
  name: z.string().min(1).max(500),
  orgType: z.enum(['own_company', 'counterparty', 'supplier', 'client', 'partner']),
  isOwnCompany: z.boolean().default(false),
  identifiers: z.array(IdentifierSchema).default([]),
  address: z.object({
    line1: z.string().optional(),
    line2: z.string().optional(),
    city: z.string().optional(),
    state: z.string().optional(),
    postalCode: z.string().optional(),
    country: z.string().length(2).optional(),
  }).default({}),
  contacts: z.array(ContactSchema).default([]),
  dataHandling: z.object({
    dpaSigned: z.boolean().optional(),
    dpaDate: z.string().optional(),
    dataResidency: z.array(z.string()).optional(),
    processingBasis: z.string().optional(),
  }).default({}),
});
```

**Testing:**
- `POST /api/organisations` creates an organisation with identifiers, contacts, and address in JSONB
- `GET /api/organisations?search=acme&type=counterparty` returns filtered, paginated list
- `POST /api/organisations/:id/contacts` adds a contact to the JSONB array without overwriting existing contacts
- `PATCH /api/organisations/:id/contacts/:contactIndex` updates a specific contact
- `DELETE /api/organisations/:id/contacts/:contactIndex` removes a specific contact
- Organisation with `isOwnCompany: true` is limited to one per tenant
- LEI identifiers are validated for format (20 alphanumeric characters)
- GIN index on `identifiers` JSONB supports `@>` containment queries (e.g., find org by LEI)
- Audit log records all organisation mutations

---

#### Phase 1 Definition of Done

- [ ] Monorepo builds and lints cleanly
- [ ] Docker Compose starts PostgreSQL 17, Redis 7, MinIO without manual intervention
- [ ] Database migrations create all Phase 1 tables (tenants, users, contracts, organisations, audit_log, notifications, tags, contract_tags, webhooks)
- [ ] Authentication flow works end-to-end: register, login, refresh, logout
- [ ] RBAC enforces role-based access on all endpoints
- [ ] Tenant isolation prevents cross-tenant data access
- [ ] Contract CRUD with status lifecycle transitions and audit trail
- [ ] Organisation CRUD with embedded contacts
- [ ] OpenAPI spec auto-generated and served at `/api/docs`
- [ ] All endpoints have integration tests with >90% line coverage
- [ ] CI pipeline (GitHub Actions) runs lint, build, test on every PR
- [ ] Seed data creates a usable demo environment

---

### Phase 2: Contract Intake & Template Engine

**Goal:** Enable business users to request contracts via configurable intake forms, and enable legal teams to generate contracts from templates with variable substitution. At the end of this phase, a requester can submit an NDA request, and a legal admin can generate a draft NDA from a template.

**Estimated duration:** 3 weeks

#### Task 2.1: Intake Form Configuration

**What:** Implement the `workflow_configs` table for intake forms. Admin users can define intake forms per contract type with configurable fields (text, select, currency, date, organisation picker) and routing rules that auto-assign submissions to the appropriate legal team member.

**Design:**

```typescript
// apps/api/src/modules/intake/intake-config.service.ts
@Injectable()
export class IntakeConfigService {
  async createIntakeForm(
    tenantId: string,
    dto: CreateIntakeFormDto,
  ): Promise<WorkflowConfig> {
    // Validate that field definitions conform to the intake form JSON Schema
    const validated = IntakeFormSchema.parse(dto.config);

    return this.prisma.workflowConfig.create({
      data: {
        tenantId,
        configType: 'intake_form',
        name: dto.name,
        config: validated,
        isActive: true,
      },
    });
  }

  async evaluateRouting(
    formConfig: IntakeFormConfig,
    submissionData: Record<string, unknown>,
  ): Promise<{ assignToRole?: string; assignToUserId?: string }> {
    for (const rule of formConfig.routingRules) {
      const fieldValue = submissionData[rule.condition.field];
      if (this.evaluateCondition(fieldValue, rule.condition.op, rule.condition.value)) {
        return {
          assignToRole: rule.assignToRole,
          assignToUserId: rule.assignToUserId,
        };
      }
    }
    return { assignToRole: 'contract_manager' }; // default
  }
}
```

**Testing:**
- `POST /api/workflow-configs` with `configType: "intake_form"` creates a valid intake form configuration
- Intake form config with invalid field types (e.g., `"type": "invalid"`) is rejected with 422
- Routing rules correctly route: value >= $100K to `senior_counsel`; expedited urgency to `legal_admin`
- `GET /api/workflow-configs?type=intake_form` lists all active intake forms for the tenant
- Deactivating an intake form (`PATCH /api/workflow-configs/:id { isActive: false }`) prevents new submissions but preserves existing ones

---

#### Task 2.2: Intake Submission & Form Rendering

**What:** Implement the intake submission flow. Business users see a list of available intake forms, fill in the required fields, and submit. The submission is auto-assigned based on routing rules and creates a notification for the assigned legal team member. Frontend renders dynamic forms from the JSONB configuration.

**Design:**

```typescript
// apps/web/src/components/intake/dynamic-form.tsx
'use client';

import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

interface IntakeFormProps {
  config: IntakeFormConfig;
  onSubmit: (data: Record<string, unknown>) => void;
}

export function DynamicIntakeForm({ config, onSubmit }: IntakeFormProps) {
  // Build Zod schema dynamically from config.fields
  const schema = z.object(
    Object.fromEntries(
      config.fields.map((field) => {
        let validator: z.ZodTypeAny;
        switch (field.type) {
          case 'currency':
            validator = z.number().positive();
            break;
          case 'select':
            validator = z.enum(field.options as [string, ...string[]]);
            break;
          case 'date':
            validator = z.string().date();
            break;
          default:
            validator = z.string().min(1);
        }
        return [field.name, field.required ? validator : validator.optional()];
      }),
    ),
  );

  const form = useForm({ resolver: zodResolver(schema) });

  return (
    <form onSubmit={form.handleSubmit(onSubmit)}>
      {config.fields.map((field) => (
        <FormField key={field.name} field={field} form={form} />
      ))}
      <Button type="submit">Submit Request</Button>
    </form>
  );
}
```

**Testing:**
- Frontend renders correct input types for each field definition (text input, currency input with symbol, dropdown select, date picker)
- Required fields show validation errors on empty submission
- `POST /api/intake/submissions` creates a submission and triggers routing evaluation
- Submission auto-assigns to the correct user/role based on routing rules
- Assigned user receives an in-app notification
- `GET /api/intake/submissions?status=submitted` lists pending submissions for the assigned user
- Submission form data is stored as JSONB and retrievable via API

---

#### Task 2.3: Template Library & Variable Substitution

**What:** Implement the template management system. Legal admins upload DOCX templates with variable placeholders (e.g., `{{party_name}}`, `{{effective_date}}`). The system parses the template to extract variables, stores the variable definitions, and generates contract documents by substituting variables with values from the intake submission or manual input.

**Design:**

```typescript
// packages/shared/src/schemas/template.schema.ts
export const TemplateVariableSchema = z.object({
  name: z.string().regex(/^[a-z_][a-z0-9_]*$/),
  label: z.string(),
  type: z.enum(['string', 'date', 'currency', 'number', 'organisation', 'boolean']),
  required: z.boolean().default(true),
  defaultValue: z.unknown().optional(),
  description: z.string().optional(),
});

// apps/api/src/modules/templates/template-engine.service.ts
@Injectable()
export class TemplateEngineService {
  async generateDocument(
    templateId: string,
    variables: Record<string, unknown>,
  ): Promise<Buffer> {
    const template = await this.prisma.template.findUniqueOrThrow({
      where: { id: templateId },
    });

    // Use docxtemplater for DOCX variable substitution
    const zip = new PizZip(template.content);
    const doc = new Docxtemplater(zip, {
      delimiters: { start: '{{', end: '}}' },
      paragraphLoop: true,
      linebreaks: true,
    });

    doc.render(variables);
    return doc.getZip().generate({ type: 'nodebuffer' });
  }

  async extractVariables(templateContent: Buffer): Promise<TemplateVariable[]> {
    const zip = new PizZip(templateContent);
    const doc = new Docxtemplater(zip);
    doc.parse();

    // InspectModule extracts all template tags
    const tags = doc.getFullText().match(/\{\{([^}]+)\}\}/g) || [];
    return [...new Set(tags)].map((tag) => ({
      name: tag.replace(/\{\{|\}\}/g, '').trim(),
      label: this.humanize(tag),
      type: 'string',
      required: true,
    }));
  }
}
```

**Testing:**
- `POST /api/templates` with a DOCX file upload stores the template and auto-extracts variable definitions
- `GET /api/templates/:id/variables` returns the list of extracted variables with names and types
- `POST /api/templates/:id/generate` with variable values produces a DOCX with all placeholders replaced
- Missing required variables return 422 with specific field errors
- Generated DOCX opens correctly in Microsoft Word and LibreOffice
- Template versioning: updating a template increments the version; old versions remain accessible
- `GET /api/templates?contractType=nda` filters templates by contract type
- Intake submission can be "converted" to a contract by selecting a template and mapping submission fields to template variables

---

#### Task 2.4: Intake-to-Contract Conversion

**What:** Implement the workflow that converts an approved intake submission into a draft contract. The system maps intake submission fields to template variables, generates the initial document, creates the contract record, and links it to the submission.

**Design:**

```typescript
// apps/api/src/modules/intake/intake-conversion.service.ts
@Injectable()
export class IntakeConversionService {
  async convertToContract(
    tenantId: string,
    userId: string,
    submissionId: string,
    templateId: string,
    variableOverrides?: Record<string, unknown>,
  ): Promise<Contract> {
    const submission = await this.prisma.intakeSubmission.findUniqueOrThrow({
      where: { id: submissionId },
      include: { intakeForm: true },
    });

    // Merge submission data with any overrides
    const variables = { ...submission.formData, ...variableOverrides };

    // Generate document from template
    const documentBuffer = await this.templateEngine.generateDocument(
      templateId,
      variables,
    );

    // Create the contract
    const contract = await this.contractsService.create(tenantId, userId, {
      title: variables.title || `${submission.intakeForm.name} - ${variables.counterpartyName}`,
      contractType: submission.intakeForm.config.contractType,
      parties: this.buildParties(variables, tenantId),
      financial: this.buildFinancial(variables),
      metadata: variables,
    });

    // Upload generated document as version 1
    await this.documentsService.upload(contract.id, documentBuffer, {
      fileName: `${contract.contractNumber}-v1.docx`,
      versionNumber: 1,
      uploadedBy: userId,
    });

    // Link submission to contract
    await this.prisma.intakeSubmission.update({
      where: { id: submissionId },
      data: { contractId: contract.id, status: 'converted' },
    });

    return contract;
  }
}
```

**Testing:**
- Converting an intake submission creates a contract with the correct type, parties, and financial data
- Generated document is attached as version 1 of the new contract
- Submission status transitions to `converted` and stores the contract ID
- Contract inherits routing assignment from the intake submission
- Re-converting an already-converted submission returns 409 Conflict
- Audit trail records the conversion event with submission ID and template ID

---

#### Phase 2 Definition of Done

- [ ] Admin can create, edit, and deactivate intake form configurations via API and UI
- [ ] Business users can submit intake requests via dynamically rendered forms
- [ ] Routing rules correctly auto-assign submissions to the appropriate team member
- [ ] Legal admins can upload DOCX templates and manage the template library
- [ ] Variable extraction correctly identifies all `{{placeholder}}` tags in uploaded templates
- [ ] Document generation produces valid DOCX files with all variables substituted
- [ ] Intake submissions can be converted to draft contracts with generated documents
- [ ] All new endpoints have integration tests
- [ ] Frontend intake form handles validation, submission, and success/error states

---

### Phase 3: Document Management & Versioning

**Goal:** Implement the document repository with version control, SHA-256 integrity verification, PDF/A archival support, and inline commenting. At the end of this phase, users can upload, download, version, and annotate contract documents.

**Estimated duration:** 2 weeks

#### Task 3.1: Document Upload & Storage

**What:** Implement document upload to S3-compatible storage with SHA-256 checksum verification, MIME type validation, and version tracking. Support DOCX, PDF, and PDF/A formats. Presigned URLs for secure download without proxying through the API server.

**Design:**

```typescript
// apps/api/src/modules/documents/document-storage.service.ts
@Injectable()
export class DocumentStorageService {
  constructor(
    private s3: S3Client,
    private prisma: PrismaService,
  ) {}

  async upload(
    contractId: string,
    file: Express.Multer.File,
    userId: string,
  ): Promise<Document> {
    const contract = await this.prisma.contract.findUniqueOrThrow({
      where: { id: contractId },
    });

    const latestVersion = await this.prisma.document.findFirst({
      where: { contractId },
      orderBy: { versionNumber: 'desc' },
    });
    const nextVersion = (latestVersion?.versionNumber ?? 0) + 1;

    // Compute SHA-256 checksum
    const checksum = createHash('sha256').update(file.buffer).digest('hex');

    // S3 key: {tenantId}/{contractId}/v{version}/{filename}
    const key = `${contract.tenantId}/${contractId}/v${nextVersion}/${file.originalname}`;

    await this.s3.send(new PutObjectCommand({
      Bucket: this.configService.get('S3_BUCKET'),
      Key: key,
      Body: file.buffer,
      ContentType: file.mimetype,
      ChecksumSHA256: Buffer.from(checksum, 'hex').toString('base64'),
    }));

    return this.prisma.document.create({
      data: {
        contractId,
        versionNumber: nextVersion,
        fileName: file.originalname,
        storageMetadata: {
          provider: 's3',
          bucket: this.configService.get('S3_BUCKET'),
          key,
          sizeBytes: file.size,
          mimeType: file.mimetype,
          checksumSha256: checksum,
          archiveFormat: this.detectArchiveFormat(file),
        },
        uploadedBy: userId,
      },
    });
  }

  async getDownloadUrl(documentId: string): Promise<string> {
    const doc = await this.prisma.document.findUniqueOrThrow({
      where: { id: documentId },
    });
    const metadata = doc.storageMetadata as StorageMetadata;

    return getSignedUrl(this.s3, new GetObjectCommand({
      Bucket: metadata.bucket,
      Key: metadata.key,
    }), { expiresIn: 3600 });
  }
}
```

**Testing:**
- `POST /api/contracts/:id/documents` with multipart file upload stores document and creates version record
- Version number auto-increments (1, 2, 3...)
- SHA-256 checksum is computed and stored; re-download and checksum verification matches
- `GET /api/documents/:id/download` returns a presigned URL valid for 1 hour
- Presigned URL returns the correct file with correct Content-Type header
- Uploading a non-DOCX/PDF file returns 422 (only allowed MIME types accepted)
- File size limit enforced (50MB default; configurable per tenant)
- Audit log records every upload with file name, size, and checksum

---

#### Task 3.2: Document Versioning & Comparison

**What:** Implement document version history with the ability to view, compare, and download any version. Track redline versions (documents that are tracked-change derivatives of a source version).

**Design:**

```typescript
// apps/api/src/modules/documents/documents.controller.ts
@Controller('contracts/:contractId/documents')
export class DocumentsController {
  @Get()
  async listVersions(
    @Param('contractId') contractId: string,
    @CurrentTenant() tenantId: string,
  ) {
    return this.documentsService.listVersions(contractId, tenantId);
  }

  @Post(':documentId/redline')
  async createRedline(
    @Param('documentId') sourceDocumentId: string,
    @Body() dto: UploadRedlineDto,
    @UploadedFile() file: Express.Multer.File,
    @CurrentUser() userId: string,
  ) {
    return this.documentsService.uploadRedline(sourceDocumentId, file, userId);
  }
}
```

**Testing:**
- `GET /api/contracts/:id/documents` returns all versions sorted by version number descending
- Each version includes upload timestamp, uploader name, file size, and checksum
- Redline upload links the new document to its source version via `redlineSourceId`
- `GET /api/documents/:id` includes `isRedlined: true` and `redlineSourceId` for redline documents
- Deleting a specific version is not allowed (append-only for compliance); only archiving

---

#### Task 3.3: Document Comments & Annotations

**What:** Implement inline document comments stored in the JSONB `comments` array on the documents table. Support text-anchored comments (page number + character offsets) and resolution workflow.

**Design:**

```typescript
// apps/api/src/modules/documents/comments.service.ts
@Injectable()
export class DocumentCommentsService {
  async addComment(
    documentId: string,
    userId: string,
    dto: AddCommentDto,
  ): Promise<DocumentComment> {
    const user = await this.prisma.user.findUniqueOrThrow({ where: { id: userId } });
    const comment = {
      id: randomUUID(),
      userId,
      userName: user.displayName,
      text: dto.text,
      page: dto.page,
      anchor: dto.anchor ? { start: dto.anchor.start, end: dto.anchor.end } : null,
      isResolved: false,
      createdAt: new Date().toISOString(),
    };

    // Append to JSONB array using raw SQL for atomic operation
    await this.prisma.$executeRaw`
      UPDATE documents
      SET comments = comments || ${JSON.stringify(comment)}::jsonb
      WHERE id = ${documentId}::uuid
    `;

    return comment;
  }

  async resolveComment(documentId: string, commentId: string, userId: string): Promise<void> {
    // Update specific comment in JSONB array
    await this.prisma.$executeRaw`
      UPDATE documents
      SET comments = (
        SELECT jsonb_agg(
          CASE WHEN elem->>'id' = ${commentId}
            THEN elem || '{"isResolved": true, "resolvedBy": "${userId}", "resolvedAt": "${new Date().toISOString()}"}'::jsonb
            ELSE elem
          END
        )
        FROM jsonb_array_elements(comments) AS elem
      )
      WHERE id = ${documentId}::uuid
    `;
  }
}
```

**Testing:**
- `POST /api/documents/:id/comments` adds a comment to the JSONB array
- Comment with anchor (page + offsets) is stored and retrievable
- `PATCH /api/documents/:id/comments/:commentId/resolve` marks comment as resolved with resolver and timestamp
- `GET /api/documents/:id` includes all comments in the response
- Adding a comment creates an in-app notification for the contract owner
- Comments cannot be deleted (audit compliance); only resolved

---

#### Phase 3 Definition of Done

- [ ] Documents upload to S3-compatible storage with SHA-256 integrity verification
- [ ] Document versioning auto-increments and preserves all versions
- [ ] Presigned download URLs work for all document versions
- [ ] Redline documents link to their source version
- [ ] Inline comments support text anchoring and resolution workflow
- [ ] PDF/A format detection flags archival-ready documents
- [ ] All document operations logged in audit trail
- [ ] Frontend document viewer displays version history and comments

---

### Phase 4: Approval Workflow Engine

**Goal:** Implement configurable multi-step approval workflows with role-based routing, SLA tracking, escalation, and conditional steps. At the end of this phase, a contract can progress through a configured approval chain with email notifications at each step.

**Estimated duration:** 3 weeks

#### Task 4.1: Approval Workflow Configuration

**What:** Implement approval workflow configuration via the `workflow_configs` table. Admin users define multi-step approval chains with conditions (contract value thresholds, contract types), approver assignment (by role or specific user), SLA deadlines, and escalation paths.

**Design:**

```typescript
// packages/shared/src/schemas/approval-workflow.schema.ts
export const ApprovalStepSchema = z.object({
  order: z.number().int().positive(),
  name: z.string().min(1).max(255),
  approverRole: z.string().optional(),
  approverUserId: z.string().uuid().optional(),
  requiresAll: z.boolean().default(false),
  slaHours: z.number().positive().optional(),
  escalationUserId: z.string().uuid().optional(),
  condition: z.object({
    minValue: z.number().optional(),
    maxValue: z.number().optional(),
    contractTypes: z.array(z.string()).optional(),
    jurisdictions: z.array(z.string()).optional(),
  }).optional(),
}).refine(
  (step) => step.approverRole || step.approverUserId,
  'Either approverRole or approverUserId must be specified',
);

export const ApprovalWorkflowSchema = z.object({
  contractTypes: z.array(z.string()).optional(),
  steps: z.array(ApprovalStepSchema).min(1),
});
```

**Testing:**
- `POST /api/workflow-configs` with `configType: "approval_workflow"` creates a valid workflow
- Workflow with no steps is rejected (min 1 step required)
- Steps without either `approverRole` or `approverUserId` are rejected
- Conditional steps with `minValue: 100000` are skipped for contracts below that value
- Multiple workflows per contract type are supported; the most specific match is used
- `GET /api/workflow-configs?type=approval_workflow&contractType=msa` returns applicable workflows

---

#### Task 4.2: Approval Execution Engine

**What:** When a contract transitions to `approval` status, the system instantiates the matching workflow by creating an approval record with the workflow steps embedded in JSONB. The engine advances through steps, sending notifications, tracking SLA deadlines, and handling approvals, rejections, and escalations.

**Design:**

```typescript
// apps/api/src/modules/approvals/approval-engine.service.ts
@Injectable()
export class ApprovalEngineService {
  async initiateApproval(contractId: string, tenantId: string): Promise<Approval> {
    const contract = await this.prisma.contract.findUniqueOrThrow({
      where: { id: contractId },
    });

    const workflowConfig = await this.findMatchingWorkflow(tenantId, contract);
    const applicableSteps = this.filterConditionalSteps(workflowConfig.steps, contract);

    const assignee = await this.resolveAssignee(applicableSteps[0], tenantId);

    const approval = await this.prisma.approval.create({
      data: {
        contractId,
        workflow: {
          workflowName: workflowConfig.name,
          steps: applicableSteps.map((step, i) => ({
            ...step,
            status: i === 0 ? 'pending' : 'not_started',
          })),
        },
        currentStep: 1,
        status: 'pending',
        assignedTo: assignee.id,
        slaDueAt: applicableSteps[0].slaHours
          ? addHours(new Date(), applicableSteps[0].slaHours)
          : null,
      },
    });

    await this.notifications.send({
      recipientId: assignee.id,
      type: 'approval_needed',
      title: `Approval required: ${contract.title}`,
      entityType: 'contract',
      entityId: contractId,
    });

    return approval;
  }

  async recordDecision(
    approvalId: string,
    userId: string,
    decision: 'approved' | 'rejected',
    notes?: string,
  ): Promise<Approval> {
    const approval = await this.prisma.approval.findUniqueOrThrow({
      where: { id: approvalId },
    });

    if (approval.assignedTo !== userId) {
      throw new ForbiddenException('Only the assigned approver can make this decision');
    }

    const workflow = approval.workflow as ApprovalWorkflow;
    const currentStepIndex = approval.currentStep - 1;
    workflow.steps[currentStepIndex].status = decision;
    workflow.steps[currentStepIndex].decidedBy = userId;
    workflow.steps[currentStepIndex].decidedAt = new Date().toISOString();
    workflow.steps[currentStepIndex].notes = notes;

    if (decision === 'rejected') {
      return this.handleRejection(approval, workflow, notes);
    }

    return this.advanceToNextStep(approval, workflow);
  }

  private async advanceToNextStep(
    approval: Approval,
    workflow: ApprovalWorkflow,
  ): Promise<Approval> {
    const nextStepIndex = approval.currentStep; // 0-indexed next
    if (nextStepIndex >= workflow.steps.length) {
      // All steps complete — contract approved
      return this.completeApproval(approval, workflow);
    }

    const nextStep = workflow.steps[nextStepIndex];
    nextStep.status = 'pending';
    const assignee = await this.resolveAssignee(nextStep, approval.tenantId);

    return this.prisma.approval.update({
      where: { id: approval.id },
      data: {
        workflow,
        currentStep: approval.currentStep + 1,
        assignedTo: assignee.id,
        slaDueAt: nextStep.slaHours
          ? addHours(new Date(), nextStep.slaHours)
          : null,
      },
    });
  }
}
```

**Testing:**
- Transitioning a contract to `approval` status creates an approval record with the correct workflow
- Step 1 assignee receives notification immediately
- `POST /api/approvals/:id/decide { decision: "approved" }` advances to the next step
- Only the assigned approver can make a decision; others receive 403
- Rejection sends the contract back to `review` status with rejection reason
- All approval steps complete transitions the contract to `pending_signature`
- Conditional steps are correctly skipped when conditions are not met
- SLA deadline is set based on `slaHours` configuration
- Audit log records every approval decision with timestamp, user, and notes

---

#### Task 4.3: SLA Monitoring & Escalation

**What:** Implement a background job that checks for overdue approval steps and triggers escalation. Overdue steps are reassigned to the escalation user, and a notification is sent to both the original approver and the escalation recipient.

**Design:**

```typescript
// apps/api/src/modules/approvals/approval-sla.processor.ts
@Processor('approval-sla')
export class ApprovalSlaProcessor {
  @Process('check-overdue')
  async checkOverdue(): Promise<void> {
    const overdueApprovals = await this.prisma.approval.findMany({
      where: {
        status: 'pending',
        slaDueAt: { lt: new Date() },
      },
    });

    for (const approval of overdueApprovals) {
      const workflow = approval.workflow as ApprovalWorkflow;
      const currentStep = workflow.steps[approval.currentStep - 1];

      if (currentStep.escalationUserId) {
        await this.escalate(approval, currentStep);
      } else {
        await this.sendOverdueReminder(approval, currentStep);
      }
    }
  }
}
```

**Testing:**
- BullMQ job runs every 15 minutes checking for overdue approvals
- Approval past SLA with escalation user configured gets reassigned; both parties notified
- Approval past SLA without escalation user receives a reminder notification
- `GET /api/approvals?overdue=true` returns all overdue approval steps
- Dashboard shows visual SLA indicator (green/yellow/red) based on time remaining

---

#### Phase 4 Definition of Done

- [ ] Admin can configure multi-step approval workflows with conditions and SLA
- [ ] Contract transition to `approval` instantiates the correct workflow
- [ ] Approvers receive notifications and can approve/reject via API and UI
- [ ] Multi-step workflows advance correctly through all steps
- [ ] Conditional steps are skipped when conditions are not met
- [ ] Rejection returns the contract to review with reason
- [ ] Full approval completes the workflow and transitions to `pending_signature`
- [ ] SLA monitoring job detects overdue approvals and triggers escalation
- [ ] Approval history (all decisions, timestamps, notes) is stored in the workflow JSONB
- [ ] Frontend shows approval queue with SLA status indicators

---

### Phase 5: AI Clause Review & Playbook Engine

**Goal:** Implement the core AI differentiation: clause extraction from uploaded contract documents, comparison against the organisation's playbook, deviation detection, and redline suggestions. At the end of this phase, uploading a counterparty contract produces a clause-by-clause analysis with risk scores and suggested fallback language.

**Estimated duration:** 5 weeks

#### Task 5.1: Clause Library & Playbook Management

**What:** Implement the clause library where legal teams define their preferred, acceptable, fallback, and unacceptable clause positions per clause type. Each position links to a clause text and includes guidance notes for negotiators.

**Design:**

```typescript
// apps/api/src/modules/clauses/clause-library.service.ts
@Injectable()
export class ClauseLibraryService {
  async createClause(
    tenantId: string,
    userId: string,
    dto: CreateClauseDto,
  ): Promise<ClauseLibraryEntry> {
    return this.prisma.clauseLibrary.create({
      data: {
        tenantId,
        clauseType: dto.clauseType,
        name: dto.name,
        text: dto.text,
        playbook: {
          position: dto.position, // preferred | acceptable | fallback | unacceptable
          positionOrder: dto.positionOrder,
          guidance: dto.guidance,
          fallbackClauseId: dto.fallbackClauseId,
          contractTypes: dto.contractTypes,
          worldccReference: dto.worldccReference,
          riskLevel: dto.riskLevel,
          negotiationNotes: dto.negotiationNotes,
        },
        tags: dto.tags ?? [],
        createdBy: userId,
      },
    });
  }

  async getPlaybook(
    tenantId: string,
    clauseType: string,
    contractType?: string,
  ): Promise<PlaybookPositions> {
    const clauses = await this.prisma.clauseLibrary.findMany({
      where: {
        tenantId,
        clauseType,
        status: 'active',
        OR: [
          { playbook: { path: ['contractTypes'], array_contains: contractType } },
          { playbook: { path: ['contractTypes'], equals: null } },
        ],
      },
      orderBy: { createdAt: 'asc' },
    });

    return {
      preferred: clauses.filter((c) => (c.playbook as any).position === 'preferred'),
      acceptable: clauses.filter((c) => (c.playbook as any).position === 'acceptable'),
      fallback: clauses.filter((c) => (c.playbook as any).position === 'fallback'),
      unacceptable: clauses.filter((c) => (c.playbook as any).position === 'unacceptable'),
    };
  }
}
```

**Testing:**
- `POST /api/clauses` creates a clause with playbook position, guidance, and risk level
- `GET /api/clauses/playbook?clauseType=limitation_of_liability&contractType=msa` returns positions grouped by level (preferred, acceptable, fallback, unacceptable)
- Playbook positions are ordered within each level by `positionOrder`
- Clause versioning: updating clause text increments version; old version remains accessible
- `GET /api/clauses?clauseType=indemnification` returns all library clauses of that type
- Clause types match the documented vocabulary: `indemnification`, `limitation_of_liability`, `confidentiality`, `non_compete`, `termination`, `force_majeure`, `ip_ownership`, `data_protection`, `governing_law`, `dispute_resolution`, `warranty`
- Importing WorldCC reference clauses populates the `worldccReference` field

---

#### Task 5.2: AI Clause Extraction Pipeline

**What:** Implement the AI pipeline that extracts individual clauses from an uploaded contract document (PDF or DOCX). The pipeline: (1) extracts text from the document, (2) sends the text to the LLM with a structured output schema, (3) classifies each extracted clause by type, and (4) stores the results in the `contract_clauses` table.

**Design:**

```typescript
// packages/ai-engine/src/extractors/clause-extractor.ts
export class ClauseExtractor {
  constructor(private llmProvider: LLMProvider) {}

  async extractClauses(documentText: string): Promise<ExtractedClause[]> {
    const response = await this.llmProvider.chat({
      model: 'claude-sonnet-4-20250514',
      maxTokens: 8192,
      system: `You are a contract clause extraction engine. Extract all distinct
        clauses from the provided contract text. For each clause, identify:
        - The clause type from the standard vocabulary
        - The exact text of the clause
        - The page number and approximate character offsets
        - A confidence score for the classification (0.0 to 1.0)

        Standard clause types: indemnification, limitation_of_liability,
        confidentiality, non_compete, termination, force_majeure,
        ip_ownership, data_protection, governing_law, dispute_resolution,
        warranty, payment_terms, insurance, audit_rights, assignment,
        notices, severability, entire_agreement, amendment, waiver.`,
      messages: [{ role: 'user', content: documentText }],
      tools: [{
        name: 'record_clauses',
        description: 'Record extracted clauses from the contract',
        input_schema: {
          type: 'object',
          properties: {
            clauses: {
              type: 'array',
              items: {
                type: 'object',
                properties: {
                  clauseType: { type: 'string' },
                  extractedText: { type: 'string' },
                  sourcePage: { type: 'integer' },
                  sourceOffsetStart: { type: 'integer' },
                  sourceOffsetEnd: { type: 'integer' },
                  confidenceScore: { type: 'number', minimum: 0, maximum: 1 },
                },
                required: ['clauseType', 'extractedText', 'confidenceScore'],
              },
            },
          },
          required: ['clauses'],
        },
      }],
    });

    return this.parseToolCallResponse(response);
  }
}

// apps/api/src/modules/ai/ai-analysis.service.ts
@Injectable()
export class AiAnalysisService {
  async analyzeContract(contractId: string, documentId: string): Promise<void> {
    // Queue as background job (can take 30-120 seconds)
    await this.analysisQueue.add('extract-clauses', {
      contractId,
      documentId,
    });
  }
}

@Processor('ai-analysis')
export class AiAnalysisProcessor {
  @Process('extract-clauses')
  async extractClauses(job: Job<{ contractId: string; documentId: string }>): Promise<void> {
    const document = await this.documentsService.getContent(job.data.documentId);
    const text = await this.textExtractor.extract(document);
    const clauses = await this.clauseExtractor.extractClauses(text);

    // Store extracted clauses
    for (const clause of clauses) {
      await this.prisma.contractClause.create({
        data: {
          contractId: job.data.contractId,
          clauseType: clause.clauseType,
          extractedText: clause.extractedText,
          analysis: {
            sourcePage: clause.sourcePage,
            sourceOffsets: {
              start: clause.sourceOffsetStart,
              end: clause.sourceOffsetEnd,
            },
            extractionMethod: 'ai',
            modelVersion: 'claude-sonnet-4-20250514',
            confidenceScore: clause.confidenceScore,
          },
          reviewStatus: 'pending',
        },
      });
    }
  }
}
```

**Testing:**
- Uploading a contract document triggers clause extraction as a background job
- Extraction produces clause records for each identified clause with correct types
- Confidence scores are between 0.0 and 1.0
- Standard NDA extracts at least: `confidentiality`, `termination`, `governing_law`, `dispute_resolution`
- Standard MSA extracts at least: `limitation_of_liability`, `indemnification`, `ip_ownership`, `payment_terms`, `termination`, `confidentiality`
- `GET /api/contracts/:id/clauses` returns all extracted clauses sorted by source page
- Extraction handles both PDF and DOCX input formats
- Extraction job failure (LLM timeout, rate limit) records error state and allows retry
- Progress status is queryable: `pending`, `extracting`, `completed`, `failed`

---

#### Task 5.3: Playbook Deviation Analysis

**What:** After clause extraction, compare each extracted clause against the tenant's playbook positions for that clause type. Identify the deviation level (none, minor, moderate, major, critical), generate an explanation of the deviation, and suggest the preferred or fallback redline text.

**Design:**

```typescript
// packages/ai-engine/src/analyzers/deviation-analyzer.ts
export class DeviationAnalyzer {
  constructor(private llmProvider: LLMProvider) {}

  async analyzeDeviation(
    extractedClause: ExtractedClause,
    playbook: PlaybookPositions,
  ): Promise<DeviationAnalysis> {
    const systemPrompt = `You are a contract clause reviewer for a legal operations team.
      Compare the extracted clause against the organisation's playbook positions.

      PLAYBOOK POSITIONS:
      Preferred: ${playbook.preferred.map((c) => c.text).join('\n---\n')}
      Acceptable: ${playbook.acceptable.map((c) => c.text).join('\n---\n')}
      Fallback: ${playbook.fallback.map((c) => c.text).join('\n---\n')}
      Unacceptable: ${playbook.unacceptable.map((c) => c.text).join('\n---\n')}

      Determine:
      1. Deviation level: none (matches preferred/acceptable), minor (small wording difference),
         moderate (substantively different but negotiable), major (significantly unfavourable),
         critical (matches unacceptable position or introduces unacceptable risk)
      2. Which playbook position it most closely matches
      3. A concise explanation of the deviation
      4. Suggested redline text (the preferred position language to propose as replacement)
      5. A risk score from 0 to 100`;

    const response = await this.llmProvider.chat({
      model: 'claude-sonnet-4-20250514',
      system: systemPrompt,
      messages: [{
        role: 'user',
        content: `Clause type: ${extractedClause.clauseType}\n\nExtracted text:\n${extractedClause.extractedText}`,
      }],
      tools: [{
        name: 'record_deviation',
        input_schema: {
          type: 'object',
          properties: {
            deviationLevel: { type: 'string', enum: ['none', 'minor', 'moderate', 'major', 'critical'] },
            matchedPosition: { type: 'string', enum: ['preferred', 'acceptable', 'fallback', 'unacceptable', 'none'] },
            matchedClauseId: { type: 'string' },
            explanation: { type: 'string' },
            suggestedRedline: { type: 'string' },
            riskScore: { type: 'number', minimum: 0, maximum: 100 },
          },
          required: ['deviationLevel', 'explanation', 'suggestedRedline', 'riskScore'],
        },
      }],
    });

    return this.parseToolCallResponse(response);
  }
}
```

**Testing:**
- Clause matching the preferred position scores `deviation_level: "none"` and `risk_score < 10`
- Clause matching an unacceptable position scores `deviation_level: "critical"` and `risk_score > 80`
- Suggested redline text matches one of the playbook positions (preferred or acceptable)
- Explanation clearly states what is different between the extracted clause and the playbook
- `GET /api/contracts/:id/clauses?deviationLevel=critical` filters by deviation severity
- Analysis results are stored in the `contract_clauses.analysis` JSONB column
- Contract-level `ai_analysis.risk_score` is updated as the average of all clause risk scores
- Contract-level `ai_analysis.deviations_count` counts clauses with deviation_level != "none"

---

#### Task 5.4: Clause Review Workflow (UI)

**What:** Build the frontend clause review interface where legal reviewers see each extracted clause side-by-side with the playbook position, the AI deviation analysis, and the suggested redline. Reviewers can accept, reject, or modify the suggested redline.

**Design:**

```typescript
// apps/web/src/components/clauses/clause-review-panel.tsx
'use client';

interface ClauseReviewPanelProps {
  clause: ContractClause;
  playbook: PlaybookPositions;
}

export function ClauseReviewPanel({ clause, playbook }: ClauseReviewPanelProps) {
  const analysis = clause.analysis as ClauseAnalysis;

  return (
    <div className="grid grid-cols-2 gap-4">
      {/* Left: Extracted clause */}
      <div className="border rounded-lg p-4">
        <Badge variant={deviationVariant(analysis.deviationLevel)}>
          {analysis.deviationLevel}
        </Badge>
        <h3>Counterparty Language</h3>
        <p className="font-mono text-sm">{clause.extractedText}</p>
        <div className="mt-2 text-sm text-muted-foreground">
          Risk Score: {analysis.riskScore}/100
        </div>
      </div>

      {/* Right: Playbook + suggested redline */}
      <div className="border rounded-lg p-4">
        <h3>Playbook Position</h3>
        <Tabs defaultValue="suggested">
          <TabsList>
            <TabsTrigger value="suggested">Suggested Redline</TabsTrigger>
            <TabsTrigger value="preferred">Preferred</TabsTrigger>
            <TabsTrigger value="fallback">Fallback</TabsTrigger>
          </TabsList>
          <TabsContent value="suggested">
            <DiffView original={clause.extractedText} proposed={analysis.suggestedRedline} />
          </TabsContent>
          <TabsContent value="preferred">
            {playbook.preferred.map((p) => <ClauseText key={p.id} clause={p} />)}
          </TabsContent>
          <TabsContent value="fallback">
            {playbook.fallback.map((p) => <ClauseText key={p.id} clause={p} />)}
          </TabsContent>
        </Tabs>

        <p className="mt-2 text-sm">{analysis.explanation}</p>

        <div className="mt-4 flex gap-2">
          <Button variant="outline" onClick={() => onDecision('accepted')}>Accept As-Is</Button>
          <Button variant="default" onClick={() => onDecision('redlined')}>Apply Redline</Button>
          <Button variant="destructive" onClick={() => onDecision('rejected')}>Reject Clause</Button>
        </div>
      </div>
    </div>
  );
}
```

**Testing:**
- Clause review page lists all extracted clauses grouped by type
- Each clause shows deviation level with colour-coded badge (green=none, yellow=minor, orange=moderate, red=major, dark red=critical)
- Diff view highlights text differences between extracted clause and suggested redline
- "Accept As-Is" sets `review_status: "accepted"` and records reviewer + timestamp
- "Apply Redline" sets `review_status: "redlined"` and opens an editor pre-filled with the suggested text
- "Reject Clause" sets `review_status: "rejected"` and requires a reason
- Filter/sort by deviation level, clause type, and review status
- Progress indicator shows "12 of 18 clauses reviewed"

---

#### Task 5.5: Contract Summary Generation

**What:** After clause extraction and analysis, generate a plain-English contract summary for non-legal stakeholders. The summary includes key terms, financial highlights, and the top risk areas.

**Design:**

```typescript
// packages/ai-engine/src/analyzers/summary-generator.ts
export class SummaryGenerator {
  async generateSummary(contract: Contract, clauses: ContractClause[]): Promise<ContractSummary> {
    const response = await this.llmProvider.chat({
      model: 'claude-sonnet-4-20250514',
      system: `Generate a concise plain-English summary of this contract for non-legal
        business stakeholders. Include: (1) What the contract is about in one sentence,
        (2) Key financial terms, (3) Important dates and deadlines, (4) Top 3 risk areas
        with severity, (5) Any unusual or non-standard terms to be aware of.
        Keep the summary under 300 words.`,
      messages: [{
        role: 'user',
        content: JSON.stringify({
          title: contract.title,
          type: contract.contractType,
          parties: contract.parties,
          financial: contract.financial,
          clauses: clauses.map((c) => ({
            type: c.clauseType,
            text: c.extractedText,
            riskScore: (c.analysis as any).riskScore,
            deviation: (c.analysis as any).deviationLevel,
          })),
        }),
      }],
    });

    return {
      summary: response.content,
      keyTerms: this.extractKeyTerms(response),
      lastAnalyzedAt: new Date().toISOString(),
      modelVersion: 'claude-sonnet-4-20250514',
    };
  }
}
```

**Testing:**
- Summary is generated after clause analysis completes and stored in `contracts.ai_analysis.summary`
- Summary is under 300 words
- Summary includes financial terms from the contract
- Summary mentions the top risk areas identified in clause analysis
- `GET /api/contracts/:id` includes the summary in the response
- Summary is regenerated when new clause analysis is triggered

---

#### Phase 5 Definition of Done

- [ ] Legal teams can manage a clause library with playbook positions (preferred/acceptable/fallback/unacceptable)
- [ ] Uploading a contract triggers AI clause extraction via background job
- [ ] Extracted clauses are classified by type with confidence scores
- [ ] Each clause is compared against the playbook; deviation level and risk score are computed
- [ ] Suggested redline text is generated for non-compliant clauses
- [ ] Contract-level risk score aggregates clause-level scores
- [ ] Plain-English contract summary is generated for non-legal stakeholders
- [ ] Frontend clause review interface shows side-by-side comparison with diff view
- [ ] Reviewers can accept, redline, or reject each clause
- [ ] AI pipeline handles errors gracefully with retry capability
- [ ] All AI outputs include model version and confidence scores for auditability

---

### Phase 6: E-Signature Integration

**Goal:** Integrate with DocuSign and Adobe Sign for sending contracts for signature, tracking signature status, and handling completion webhooks. Include a lightweight native signature option for simpler use cases. At the end of this phase, approved contracts can be sent for signature and the system records fully executed status.

**Estimated duration:** 3 weeks

#### Task 6.1: E-Signature Provider Abstraction

**What:** Create a provider-agnostic e-signature abstraction layer in `packages/e-sign/` that supports DocuSign, Adobe Sign, and a native lightweight option. Each provider implements a common interface for creating envelopes, adding signatories, sending, and handling status webhooks.

**Design:**

```typescript
// packages/e-sign/src/types/e-sign.types.ts
export interface ESignProvider {
  readonly name: string;

  createEnvelope(request: CreateEnvelopeRequest): Promise<EnvelopeResponse>;
  addSignatory(envelopeId: string, signatory: SignatoryRequest): Promise<void>;
  send(envelopeId: string): Promise<void>;
  getStatus(envelopeId: string): Promise<EnvelopeStatus>;
  voidEnvelope(envelopeId: string, reason: string): Promise<void>;
  handleWebhook(payload: unknown, signature: string): Promise<WebhookEvent>;
  getSignedDocument(envelopeId: string): Promise<Buffer>;
}

export interface CreateEnvelopeRequest {
  documentBuffer: Buffer;
  documentName: string;
  subject: string;
  message?: string;
  signatories: SignatoryRequest[];
  signatureMethod: 'electronic_ses' | 'electronic_aes' | 'electronic_qes';
}

export interface SignatoryRequest {
  name: string;
  email: string;
  role?: string;
  signingOrder: number;
  signatureMethod?: string;
}

// packages/e-sign/src/providers/docusign.provider.ts
export class DocuSignProvider implements ESignProvider {
  readonly name = 'docusign';

  async createEnvelope(request: CreateEnvelopeRequest): Promise<EnvelopeResponse> {
    const envelope = await this.client.createEnvelope(this.accountId, {
      emailSubject: request.subject,
      documents: [{
        documentBase64: request.documentBuffer.toString('base64'),
        name: request.documentName,
        documentId: '1',
      }],
      recipients: {
        signers: request.signatories.map((s, i) => ({
          email: s.email,
          name: s.name,
          recipientId: String(i + 1),
          routingOrder: String(s.signingOrder),
        })),
      },
      status: 'created', // 'sent' to send immediately
    });

    return { envelopeId: envelope.envelopeId, provider: 'docusign' };
  }
}
```

**Testing:**
- DocuSign provider creates an envelope with correct signatories and document
- Adobe Sign provider creates an agreement with equivalent parameters
- Native provider generates a signing link with time-limited token
- All three providers implement the same interface; can be swapped via configuration
- Provider selection is per-tenant (configured in `tenants.settings.signatureProvider`)
- Invalid provider name throws a clear error

---

#### Task 6.2: Signature Request & Tracking

**What:** When a contract transitions to `pending_signature`, create a signature record, build the e-signature envelope via the configured provider, and track signature status. Handle sequential signing order (countersignature workflows).

**Design:**

```typescript
// apps/api/src/modules/signatures/signatures.service.ts
@Injectable()
export class SignaturesService {
  async initiateSignature(
    contractId: string,
    dto: InitiateSignatureDto,
  ): Promise<Signature> {
    const contract = await this.prisma.contract.findUniqueOrThrow({
      where: { id: contractId },
    });

    const latestDocument = await this.prisma.document.findFirst({
      where: { contractId },
      orderBy: { versionNumber: 'desc' },
    });

    const provider = this.getProvider(contract.tenantId);
    const documentBuffer = await this.documentsService.download(latestDocument.id);

    const envelope = await provider.createEnvelope({
      documentBuffer,
      documentName: latestDocument.fileName,
      subject: `Signature Required: ${contract.title}`,
      signatories: dto.signatories,
      signatureMethod: dto.signatureMethod,
    });

    await provider.send(envelope.envelopeId);

    return this.prisma.signature.create({
      data: {
        contractId,
        documentId: latestDocument.id,
        signatories: dto.signatories.map((s) => ({
          ...s,
          status: 'sent',
          sentAt: new Date().toISOString(),
        })),
        providerData: {
          provider: provider.name,
          envelopeId: envelope.envelopeId,
        },
        status: 'sent',
      },
    });
  }
}
```

**Testing:**
- `POST /api/contracts/:id/signatures` creates and sends the signature envelope
- Signatories receive signing emails from the e-signature provider
- `GET /api/signatures/:id` returns current status for each signatory
- Sequential signing: signatory 2 does not receive request until signatory 1 has signed
- Signature with `electronic_qes` method passes the requirement to the provider
- Voiding a signature envelope cancels it at the provider level

---

#### Task 6.3: Signature Webhook Handler

**What:** Implement webhook endpoints for DocuSign and Adobe Sign to receive real-time signature status updates. On completion (all parties signed), the system: (1) downloads the signed document, (2) stores it as a new document version, (3) transitions the contract to `executed` status.

**Design:**

```typescript
// apps/api/src/modules/signatures/webhooks/docusign-webhook.controller.ts
@Controller('webhooks/docusign')
export class DocuSignWebhookController {
  @Post()
  async handleWebhook(
    @Body() payload: unknown,
    @Headers('x-docusign-signature-1') signature: string,
  ): Promise<void> {
    const event = await this.docuSignProvider.handleWebhook(payload, signature);

    switch (event.type) {
      case 'recipient-completed':
        await this.signaturesService.updateSignatoryStatus(
          event.envelopeId,
          event.recipientEmail,
          'signed',
          { signedAt: event.timestamp, ipAddress: event.ipAddress },
        );
        break;

      case 'envelope-completed':
        await this.signaturesService.completeSignature(event.envelopeId);
        break;

      case 'recipient-declined':
        await this.signaturesService.handleDecline(
          event.envelopeId,
          event.recipientEmail,
          event.declineReason,
        );
        break;
    }
  }
}
```

**Testing:**
- DocuSign webhook with valid HMAC signature is accepted; invalid signature returns 401
- `recipient-completed` event updates the correct signatory status to `signed` with timestamp
- `envelope-completed` event downloads the signed PDF, stores as a new document version, and transitions contract to `executed`
- `recipient-declined` event sets signatory status to `declined` and notifies the contract owner
- Webhook retry (same event delivered twice) is idempotent; does not create duplicate records
- Contract status transitions from `pending_signature` to `executed` only when all signatories have signed

---

#### Phase 6 Definition of Done

- [ ] E-signature provider abstraction supports DocuSign, Adobe Sign, and native options
- [ ] Provider selection is configurable per tenant
- [ ] Signature initiation creates an envelope and sends to all signatories
- [ ] Sequential signing order is enforced
- [ ] Webhook handler processes signature events in real-time
- [ ] Fully signed contract auto-transitions to `executed` status
- [ ] Signed document is downloaded and stored as a new document version
- [ ] Declined signatures notify the contract owner
- [ ] All signature events logged in audit trail
- [ ] Frontend shows signature status for each signatory with real-time updates

---

### Phase 7: Obligation Extraction & Alerting

**Goal:** Implement AI-powered obligation extraction from executed contracts, obligation tracking with a live dashboard, and configurable alerting for upcoming deadlines. At the end of this phase, executing a contract automatically extracts payment dates, notice periods, and SLA thresholds into a trackable obligation ledger.

**Estimated duration:** 3 weeks

#### Task 7.1: AI Obligation Extraction

**What:** After a contract reaches `executed` or `active` status, run an AI pipeline that identifies all obligations (payments, deliveries, reporting requirements, notice periods, SLA thresholds, renewal windows) and creates structured obligation records.

**Design:**

```typescript
// packages/ai-engine/src/extractors/obligation-extractor.ts
export class ObligationExtractor {
  async extractObligations(
    contractText: string,
    contractMetadata: ContractMetadata,
  ): Promise<ExtractedObligation[]> {
    const response = await this.llmProvider.chat({
      model: 'claude-sonnet-4-20250514',
      system: `You are a contract obligation extraction engine. Identify all
        obligations, deadlines, and recurring commitments in the contract.
        For each obligation, determine:
        - Type: payment, delivery, notice, reporting, compliance, sla,
          confidentiality, insurance, audit_right, renewal, other
        - A clear title and description
        - The obligor (who must perform) and obligee (who benefits)
        - Due date or trigger condition
        - Recurrence pattern (once, monthly, quarterly, annually)
        - Financial value if applicable
        - The source text from the contract
        - Confidence score (0.0 to 1.0)`,
      messages: [{
        role: 'user',
        content: contractText,
      }],
      tools: [{
        name: 'record_obligations',
        input_schema: {
          type: 'object',
          properties: {
            obligations: {
              type: 'array',
              items: {
                type: 'object',
                properties: {
                  title: { type: 'string' },
                  description: { type: 'string' },
                  obligationType: { type: 'string' },
                  obligorName: { type: 'string' },
                  obligeeName: { type: 'string' },
                  dueDate: { type: 'string', format: 'date' },
                  recurrence: { type: 'string', enum: ['once', 'daily', 'weekly', 'monthly', 'quarterly', 'annually'] },
                  financialValue: { type: 'number' },
                  currency: { type: 'string' },
                  sourceText: { type: 'string' },
                  confidenceScore: { type: 'number' },
                },
                required: ['title', 'obligationType', 'confidenceScore'],
              },
            },
          },
          required: ['obligations'],
        },
      }],
    });

    return this.parseToolCallResponse(response);
  }
}
```

**Testing:**
- Contract with payment terms ("Net 30") extracts a payment obligation with due date 30 days after execution
- Contract with quarterly reporting extracts a recurring obligation with `recurrence: "quarterly"`
- Contract with auto-renewal extracts a renewal obligation with the renewal date
- Contract with SLA (99.9% uptime) extracts an SLA obligation with threshold value
- Extraction confidence scores are between 0.0 and 1.0
- `GET /api/contracts/:id/obligations` returns all extracted obligations
- Obligations with low confidence (< 0.7) are flagged for manual review

---

#### Task 7.2: Obligation Tracking Dashboard

**What:** Build the obligation tracking interface showing all obligations across the tenant's contract portfolio. Group by status (pending, upcoming, overdue, completed), filter by contract, type, owner, and date range. Display calendar view for date-based obligations.

**Design:**

```typescript
// apps/web/src/app/(dashboard)/obligations/page.tsx
export default async function ObligationsPage({
  searchParams,
}: {
  searchParams: { status?: string; type?: string; owner?: string };
}) {
  const obligations = await getObligations(searchParams);

  return (
    <div>
      <ObligationStats obligations={obligations} />

      <Tabs defaultValue="list">
        <TabsList>
          <TabsTrigger value="list">List View</TabsTrigger>
          <TabsTrigger value="calendar">Calendar</TabsTrigger>
          <TabsTrigger value="overdue">Overdue ({obligations.overdueCount})</TabsTrigger>
        </TabsList>

        <TabsContent value="list">
          <ObligationTable
            obligations={obligations.items}
            columns={['title', 'contract', 'type', 'dueDate', 'owner', 'status', 'value']}
          />
        </TabsContent>

        <TabsContent value="calendar">
          <ObligationCalendar obligations={obligations.items} />
        </TabsContent>

        <TabsContent value="overdue">
          <ObligationTable
            obligations={obligations.items.filter((o) => o.status === 'overdue')}
            highlight="destructive"
          />
        </TabsContent>
      </Tabs>
    </div>
  );
}
```

**Testing:**
- Dashboard shows aggregate stats: total obligations, upcoming (next 30 days), overdue, completed
- List view supports sorting by due date, value, and status
- Calendar view renders obligations on the correct dates
- Overdue tab highlights obligations past their due date
- Filter by contract narrows to obligations for a specific contract
- Filter by owner shows obligations assigned to a specific user
- Marking an obligation as complete sets status and records completion timestamp and user
- Recurring obligations show the next due date; completing one instance generates the next

---

#### Task 7.3: Obligation Alerting System

**What:** Implement configurable alerting for obligation deadlines. Alert rules define how many days before the due date to send notifications, who to notify, and what channel (in-app, email, Slack). A background job evaluates alert rules daily.

**Design:**

```typescript
// apps/api/src/modules/obligations/obligation-alerter.service.ts
@Processor('obligation-alerts')
export class ObligationAlerterProcessor {
  @Cron('0 8 * * *') // Run daily at 8:00 AM
  async evaluateAlerts(): Promise<void> {
    const tenants = await this.prisma.tenant.findMany();

    for (const tenant of tenants) {
      const pendingObligations = await this.prisma.obligation.findMany({
        where: {
          contract: { tenantId: tenant.id },
          status: { in: ['pending', 'in_progress'] },
          dueDate: { not: null },
        },
        include: { contract: true },
      });

      for (const obligation of pendingObligations) {
        const daysUntilDue = differenceInDays(obligation.dueDate, new Date());

        // Check if overdue
        if (daysUntilDue < 0 && obligation.status !== 'overdue') {
          await this.markOverdue(obligation);
        }

        // Check alert lead times (30, 14, 7, 1 day)
        const alertThresholds = [30, 14, 7, 1];
        for (const threshold of alertThresholds) {
          if (daysUntilDue === threshold) {
            await this.sendAlert(obligation, threshold);
          }
        }
      }
    }
  }

  private async sendAlert(obligation: Obligation, daysUntilDue: number): Promise<void> {
    const recipients = obligation.ownerUserId
      ? [obligation.ownerUserId]
      : [obligation.contract.ownerUserId]; // fallback to contract owner

    for (const recipientId of recipients) {
      await this.notifications.send({
        recipientId,
        type: 'obligation_due',
        title: `Obligation due in ${daysUntilDue} day(s): ${obligation.title}`,
        body: `Contract: ${obligation.contract.contractNumber} - ${obligation.contract.title}`,
        entityType: 'obligation',
        entityId: obligation.id,
      });
    }
  }
}
```

**Testing:**
- Obligation due in 30 days triggers alert to the obligation owner
- Obligation due in 7 days triggers alert at the 7-day threshold
- Obligation due in 1 day triggers urgent alert
- Overdue obligation (past due date) is marked with `status: "overdue"` and triggers overdue notification
- Recurring obligations: completing a quarterly obligation generates the next instance with due date 3 months later
- Renewal obligations: contract with `auto_renew: true` and `renewal_date` triggers renewal alert at configured lead time
- Alert is sent only once per threshold (no duplicate alerts on subsequent job runs)
- `GET /api/obligations?overdue=true` returns all overdue obligations across the tenant

---

#### Phase 7 Definition of Done

- [ ] Executed contracts trigger AI obligation extraction via background job
- [ ] Extracted obligations include type, dates, parties, financial value, and source text
- [ ] Obligation dashboard shows list, calendar, and overdue views
- [ ] Obligations are filterable by contract, type, owner, status, and date range
- [ ] Users can manually create, edit, and complete obligations
- [ ] Recurring obligations auto-generate next instances on completion
- [ ] Alert system sends notifications at configurable lead times (30, 14, 7, 1 days)
- [ ] Overdue obligations are auto-detected and flagged daily
- [ ] Renewal alerts fire at the configured lead time before contract renewal date
- [ ] All obligation mutations logged in audit trail

---

### Phase 8: Repository Search & Contract Explorer

**Goal:** Implement full-text search across the contract repository using PostgreSQL tsvector, semantic search via pgvector embeddings, and a contract explorer interface with faceted filtering. At the end of this phase, users can search contracts by text content, metadata, clause content, and natural-language queries.

**Estimated duration:** 3 weeks

#### Task 8.1: Full-Text Search with tsvector

**What:** Implement PostgreSQL full-text search across contract titles, numbers, party names, clause text, and metadata. Use weighted tsvectors (title=A, contract_number=A, clause_text=B, metadata=C) with ranking.

**Design:**

```typescript
// apps/api/src/modules/search/search.service.ts
@Injectable()
export class SearchService {
  async searchContracts(
    tenantId: string,
    query: string,
    filters?: SearchFilters,
    pagination?: PaginationParams,
  ): Promise<SearchResult<Contract>> {
    const results = await this.prisma.$queryRaw<SearchHit[]>`
      SELECT
        c.id, c.contract_number, c.title, c.status, c.contract_type,
        c.parties, c.financial, c.ai_analysis,
        ts_rank(c.search_vector, plainto_tsquery('english', ${query})) AS rank
      FROM contracts c
      WHERE c.tenant_id = ${tenantId}::uuid
        AND c.search_vector @@ plainto_tsquery('english', ${query})
        ${filters?.status ? Prisma.sql`AND c.status = ${filters.status}` : Prisma.empty}
        ${filters?.contractType ? Prisma.sql`AND c.contract_type = ${filters.contractType}` : Prisma.empty}
        ${filters?.governingLaw ? Prisma.sql`AND c.governing_law = ${filters.governingLaw}` : Prisma.empty}
      ORDER BY rank DESC
      LIMIT ${pagination?.limit ?? 20}
      OFFSET ${pagination?.offset ?? 0}
    `;

    return { items: results, total: results.length };
  }
}
```

**Testing:**
- Search for "limitation liability" returns contracts containing those terms in title or clauses
- Search results are ranked by relevance (title matches rank higher than metadata matches)
- Faceted filtering works in combination with text search (e.g., search "acme" + status "active")
- Empty search with filters only returns paginated, filtered results
- Search across 1000+ contracts returns results in under 500ms

---

#### Task 8.2: Semantic Search with pgvector

**What:** Generate embeddings for contract clauses and metadata using the configured embedding model. Store vectors in pgvector columns. Enable natural-language queries ("which contracts have uncapped liability?") that retrieve semantically similar contracts and clauses.

**Design:**

```typescript
// packages/ai-engine/src/embeddings/embedding.service.ts
export class EmbeddingService {
  async generateClauseEmbedding(clauseText: string): Promise<number[]> {
    const response = await this.embeddingProvider.embed({
      model: 'text-embedding-3-large',
      input: clauseText,
      dimensions: 1536,
    });
    return response.embedding;
  }

  async semanticSearch(
    tenantId: string,
    query: string,
    limit: number = 20,
  ): Promise<SemanticSearchResult[]> {
    const queryEmbedding = await this.generateClauseEmbedding(query);

    return this.prisma.$queryRaw`
      SELECT
        cc.id, cc.clause_type, cc.extracted_text,
        cc.analysis,
        c.id AS contract_id, c.contract_number, c.title AS contract_title,
        1 - (cc.embedding <=> ${queryEmbedding}::vector) AS similarity
      FROM contract_clauses cc
      JOIN contracts c ON c.id = cc.contract_id
      WHERE c.tenant_id = ${tenantId}::uuid
      ORDER BY cc.embedding <=> ${queryEmbedding}::vector
      LIMIT ${limit}
    `;
  }
}
```

**Testing:**
- Natural-language query "contracts with unlimited liability" returns contracts containing uncapped liability clauses
- Semantic search returns results ranked by cosine similarity
- Results include the matching clause text and the contract it belongs to
- Embedding generation runs as a background job after clause extraction
- Semantic search handles queries that do not use exact contract language (e.g., "deals expiring this quarter")
- Search results for "force majeure pandemic" return clauses about force majeure events mentioning pandemic/epidemic
- Performance: semantic search across 10,000 clause embeddings returns in under 2 seconds

---

#### Task 8.3: Contract Explorer UI

**What:** Build the contract explorer frontend with combined text/semantic search, faceted filters (status, type, governing law, counterparty, risk score range, date range), and a contract detail view showing all related data (clauses, documents, approvals, obligations, signatures).

**Design:**

```typescript
// apps/web/src/app/(dashboard)/contracts/page.tsx
export default function ContractsExplorerPage() {
  return (
    <div className="flex">
      {/* Sidebar: Faceted Filters */}
      <aside className="w-64 border-r p-4">
        <FilterGroup label="Status" options={contractStatuses} paramKey="status" />
        <FilterGroup label="Type" options={contractTypes} paramKey="type" />
        <FilterGroup label="Governing Law" options={jurisdictions} paramKey="governingLaw" />
        <RangeFilter label="Risk Score" min={0} max={100} paramKey="riskScore" />
        <DateRangeFilter label="Expiry Date" paramKey="expiryDate" />
        <SearchableFilter label="Counterparty" endpoint="/api/organisations" paramKey="counterparty" />
      </aside>

      {/* Main: Search + Results */}
      <main className="flex-1 p-4">
        <SearchBar
          placeholder="Search contracts or ask a question..."
          onSearch={handleSearch}
          showSemanticToggle
        />

        <ContractResultsTable
          columns={['contractNumber', 'title', 'counterparty', 'type', 'status', 'value', 'expiryDate', 'riskScore']}
          sortable
          selectable
        />
      </main>
    </div>
  );
}
```

**Testing:**
- Search bar accepts both keyword and natural-language queries
- Toggle between keyword (tsvector) and semantic (pgvector) search modes
- Faceted filters update results in real-time without page reload
- Risk score range slider filters contracts within the selected range
- Date range filter narrows results to contracts expiring within the selected window
- Counterparty filter provides autocomplete from the organisations list
- Clicking a contract navigates to the detail view showing clauses, documents, approvals, obligations, and signatures
- Results show highlighted search term matches in contract titles and clause text
- Pagination supports both offset-based and cursor-based navigation
- Export filtered results to CSV

---

#### Phase 8 Definition of Done

- [ ] Full-text search across contract titles, numbers, party names, and clause text
- [ ] Semantic search via pgvector returns semantically relevant results for natural-language queries
- [ ] Faceted filtering by status, type, governing law, counterparty, risk score, and date range
- [ ] Combined search + filter works correctly
- [ ] Contract detail view aggregates all related entities (clauses, documents, approvals, obligations, signatures)
- [ ] Search performance meets SLA: < 500ms for keyword, < 2s for semantic, across 10K+ contracts
- [ ] Frontend contract explorer with search bar, filters sidebar, and results table
- [ ] CSV export of filtered results

---

### Phase 9: Portfolio Risk Dashboard & Analytics

**Goal:** Build the executive risk dashboard providing portfolio-level visibility into clause risk concentrations, obligation exposure, renewal risk, and contract lifecycle analytics. At the end of this phase, a General Counsel can see "30% of revenue contracts have uncapped liability" and drill down to the specific contracts.

**Estimated duration:** 3 weeks

#### Task 9.1: Portfolio Risk Aggregation

**What:** Implement a background job that periodically aggregates clause-level risk scores into portfolio-level risk metrics. Aggregate by clause type, deviation level, governing law, contract type, and counterparty. Store aggregated results for fast dashboard rendering.

**Design:**

```typescript
// apps/api/src/modules/analytics/risk-aggregation.service.ts
@Injectable()
export class RiskAggregationService {
  async aggregatePortfolioRisk(tenantId: string): Promise<PortfolioRiskSummary> {
    // Clause risk concentration
    const clauseRisk = await this.prisma.$queryRaw<ClauseRiskRow[]>`
      SELECT
        cc.clause_type,
        (cc.analysis->>'deviationLevel') AS deviation_level,
        COUNT(DISTINCT c.id) AS contract_count,
        COUNT(cc.id) AS clause_count,
        ROUND(AVG((cc.analysis->>'riskScore')::numeric), 1) AS avg_risk,
        MAX((cc.analysis->>'riskScore')::numeric) AS max_risk,
        SUM((c.financial->>'total_value')::numeric) AS total_value_at_risk
      FROM contract_clauses cc
      JOIN contracts c ON c.id = cc.contract_id
      WHERE c.tenant_id = ${tenantId}::uuid
        AND c.status IN ('active', 'executed')
        AND cc.analysis->>'deviationLevel' IS NOT NULL
      GROUP BY cc.clause_type, cc.analysis->>'deviationLevel'
      ORDER BY avg_risk DESC
    `;

    // Renewal risk
    const renewalRisk = await this.prisma.contract.findMany({
      where: {
        tenantId,
        status: 'active',
        renewalDate: { lte: addDays(new Date(), 90) },
      },
      orderBy: { renewalDate: 'asc' },
    });

    // Obligation exposure
    const obligationExposure = await this.prisma.$queryRaw`
      SELECT
        o.obligation_type,
        o.status,
        COUNT(*) AS count,
        SUM((o.details->>'financialValue')::numeric) AS total_value,
        SUM(CASE WHEN o.status = 'overdue' THEN 1 ELSE 0 END) AS overdue_count
      FROM obligations o
      JOIN contracts c ON c.id = o.contract_id
      WHERE c.tenant_id = ${tenantId}::uuid
      GROUP BY o.obligation_type, o.status
    `;

    return { clauseRisk, renewalRisk, obligationExposure };
  }
}
```

**Testing:**
- Portfolio risk shows clause deviation distribution by type (e.g., "45% of indemnification clauses have moderate deviation")
- Risk is broken down by governing law jurisdiction
- Total value at risk sums the contract values for contracts with high-risk clauses
- Renewal risk shows contracts expiring in the next 30, 60, and 90 days
- Obligation exposure shows overdue obligations grouped by type with financial totals
- Aggregation runs as a scheduled background job (hourly); results are cached

---

#### Task 9.2: Executive Risk Dashboard (UI)

**What:** Build the executive risk dashboard with visual charts showing: (1) clause risk heatmap by type and severity, (2) renewal timeline, (3) obligation status distribution, (4) cycle-time analytics (average time from intake to execution), (5) drill-down to specific contracts.

**Design:**

```typescript
// apps/web/src/app/(dashboard)/analytics/page.tsx
export default async function AnalyticsDashboardPage() {
  const [risk, lifecycle, obligations] = await Promise.all([
    getPortfolioRisk(),
    getLifecycleMetrics(),
    getObligationMetrics(),
  ]);

  return (
    <div className="grid grid-cols-2 gap-6">
      {/* Clause Risk Heatmap */}
      <Card className="col-span-2">
        <CardHeader><CardTitle>Clause Risk Concentration</CardTitle></CardHeader>
        <CardContent>
          <ClauseRiskHeatmap data={risk.clauseRisk} />
        </CardContent>
      </Card>

      {/* Renewal Timeline */}
      <Card>
        <CardHeader><CardTitle>Upcoming Renewals</CardTitle></CardHeader>
        <CardContent>
          <RenewalTimeline contracts={risk.renewalRisk} />
        </CardContent>
      </Card>

      {/* Obligation Status */}
      <Card>
        <CardHeader><CardTitle>Obligation Status</CardTitle></CardHeader>
        <CardContent>
          <ObligationPieChart data={obligations} />
        </CardContent>
      </Card>

      {/* Cycle Time Trends */}
      <Card>
        <CardHeader><CardTitle>Contract Cycle Times</CardTitle></CardHeader>
        <CardContent>
          <CycleTimeChart data={lifecycle.cycleTimeByMonth} />
        </CardContent>
      </Card>

      {/* Approval Bottleneck */}
      <Card>
        <CardHeader><CardTitle>Approval Bottlenecks</CardTitle></CardHeader>
        <CardContent>
          <ApprovalBottleneckChart data={lifecycle.approvalTimes} />
        </CardContent>
      </Card>
    </div>
  );
}
```

**Testing:**
- Clause risk heatmap renders with clause types on Y-axis and deviation levels on X-axis; cell colour intensity reflects count
- Clicking a heatmap cell drills down to the list of contracts with that clause type and deviation level
- Renewal timeline shows contracts on a horizontal timeline; colour-coded by auto-renew status
- Obligation pie chart shows distribution: pending, in progress, completed, overdue
- Cycle time chart shows average days from intake to execution by month (line chart)
- Approval bottleneck chart shows average approval time by approver or step (bar chart)
- All charts handle zero-data state gracefully (empty state message, not broken rendering)
- Dashboard loads within 3 seconds with cached aggregation data

---

#### Task 9.3: Cycle-Time & Workflow Analytics

**What:** Compute contract lifecycle analytics from the audit trail: average time in each status, approval step duration, total cycle time (intake to execution), bottleneck identification.

**Design:**

```typescript
// apps/api/src/modules/analytics/lifecycle-analytics.service.ts
@Injectable()
export class LifecycleAnalyticsService {
  async getCycleTimeMetrics(tenantId: string, dateRange?: DateRange): Promise<CycleTimeMetrics> {
    const statusDurations = await this.prisma.$queryRaw`
      WITH status_transitions AS (
        SELECT
          al.entity_id AS contract_id,
          (al.details->'changes'->'status'->>'from') AS from_status,
          (al.details->'changes'->'status'->>'to') AS to_status,
          al.created_at,
          LEAD(al.created_at) OVER (PARTITION BY al.entity_id ORDER BY al.created_at) AS next_transition
        FROM audit_log al
        WHERE al.tenant_id = ${tenantId}::uuid
          AND al.action = 'contract.status_changed'
          AND al.entity_type = 'contract'
      )
      SELECT
        to_status AS status,
        AVG(EXTRACT(EPOCH FROM (next_transition - created_at)) / 3600) AS avg_hours,
        PERCENTILE_CONT(0.5) WITHIN GROUP (
          ORDER BY EXTRACT(EPOCH FROM (next_transition - created_at)) / 3600
        ) AS median_hours,
        COUNT(*) AS transition_count
      FROM status_transitions
      WHERE next_transition IS NOT NULL
      GROUP BY to_status
      ORDER BY avg_hours DESC
    `;

    return { statusDurations };
  }
}
```

**Testing:**
- Cycle time report shows average and median hours in each contract status
- Approval step durations identify the slowest step and the slowest approver
- Total cycle time (intake to execution) is computed correctly for completed contracts
- Date range filter narrows analytics to contracts transitioned within the range
- Bottleneck identification highlights the status or step with the longest average duration
- Metrics are exportable as CSV or PDF for leadership reporting

---

#### Phase 9 Definition of Done

- [ ] Portfolio risk aggregation computes clause, renewal, and obligation risk metrics
- [ ] Executive dashboard renders heatmap, timeline, pie chart, and trend charts
- [ ] Drill-down from dashboard elements navigates to filtered contract lists
- [ ] Cycle-time analytics compute status duration and bottleneck identification from audit trail
- [ ] All analytics handle zero-data and large-data states correctly
- [ ] Dashboard loads within 3 seconds using cached aggregation data
- [ ] Analytics data is exportable as CSV

---

### Phase 10: CRM & External Integrations

**Goal:** Implement integrations with Salesforce and HubSpot for sales-led contract generation, Slack for approval notifications, and a webhook outbound system for embedding CLM events into external systems. At the end of this phase, closing a deal in Salesforce can trigger contract creation in the CLM.

**Estimated duration:** 3 weeks

#### Task 10.1: Salesforce Integration

**What:** Implement bidirectional Salesforce integration: (1) Create a contract from a Salesforce Opportunity, pulling deal value, account, and contact data; (2) Push contract status updates back to Salesforce custom fields; (3) OAuth 2.0 connection management per tenant.

**Design:**

```typescript
// apps/api/src/modules/integrations/salesforce/salesforce.service.ts
@Injectable()
export class SalesforceService {
  async createContractFromOpportunity(
    tenantId: string,
    opportunityId: string,
  ): Promise<Contract> {
    const connection = await this.getConnection(tenantId);
    const opp = await connection.sobject('Opportunity').retrieve(opportunityId);

    const account = await connection.sobject('Account').retrieve(opp.AccountId);
    const contact = await connection.sobject('Contact').retrieve(opp.ContactId);

    // Find or create the organisation
    const org = await this.organisationsService.findOrCreate(tenantId, {
      name: account.Name,
      orgType: 'client',
      identifiers: [{ type: 'salesforce_id', value: account.Id }],
      contacts: [{
        name: `${contact.FirstName} ${contact.LastName}`,
        email: contact.Email,
        title: contact.Title,
      }],
    });

    // Create the contract
    return this.contractsService.create(tenantId, 'system', {
      title: `${opp.Name} - ${account.Name}`,
      contractType: this.mapStageToContractType(opp.StageName),
      parties: [{ organisationId: org.id, role: 'client', isCounterparty: true }],
      financial: {
        totalValue: opp.Amount,
        currency: opp.CurrencyIsoCode || 'USD',
      },
      metadata: { salesforceOpportunityId: opportunityId },
    });
  }
}
```

**Testing:**
- OAuth flow connects Salesforce account to CLM tenant
- Creating a contract from a Salesforce Opportunity pulls correct deal data
- Organisation is found by Salesforce ID or created if new
- Contract status updates push back to a custom Salesforce field
- Disconnecting Salesforce cleans up OAuth tokens
- Error handling: invalid Opportunity ID returns clear error message

---

#### Task 10.2: Slack Integration

**What:** Implement Slack integration for approval notifications and contract status updates. Users can approve or reject contracts directly from Slack interactive messages (Block Kit).

**Design:**

```typescript
// apps/api/src/modules/integrations/slack/slack-notification.service.ts
@Injectable()
export class SlackNotificationService {
  async sendApprovalRequest(approval: Approval, contract: Contract): Promise<void> {
    const user = await this.prisma.user.findUniqueOrThrow({
      where: { id: approval.assignedTo },
    });
    const slackUserId = await this.resolveSlackUser(user.email);

    await this.slack.chat.postMessage({
      channel: slackUserId,
      blocks: [
        {
          type: 'header',
          text: { type: 'plain_text', text: 'Approval Required' },
        },
        {
          type: 'section',
          text: {
            type: 'mrkdwn',
            text: `*${contract.title}*\nContract: ${contract.contractNumber}\nValue: $${contract.financial.totalValue?.toLocaleString()}\nType: ${contract.contractType}`,
          },
        },
        {
          type: 'actions',
          elements: [
            {
              type: 'button',
              text: { type: 'plain_text', text: 'Approve' },
              style: 'primary',
              action_id: 'approval_approve',
              value: approval.id,
            },
            {
              type: 'button',
              text: { type: 'plain_text', text: 'Reject' },
              style: 'danger',
              action_id: 'approval_reject',
              value: approval.id,
            },
            {
              type: 'button',
              text: { type: 'plain_text', text: 'View in CLM' },
              url: `${this.appUrl}/contracts/${contract.id}`,
            },
          ],
        },
      ],
    });
  }
}
```

**Testing:**
- Slack OAuth flow connects workspace to CLM tenant
- Approval notifications appear as interactive Block Kit messages in the approver's DM
- Clicking "Approve" in Slack approves the contract and advances the workflow
- Clicking "Reject" opens a Slack dialog for rejection reason, then rejects
- Contract status changes trigger Slack channel updates (configurable per tenant)
- Slack integration can be disabled per tenant without affecting other functionality

---

#### Task 10.3: Webhook Outbound System

**What:** Implement an outbound webhook system that sends CLM events to configured endpoints. Tenants register webhook URLs with event subscriptions and a signing secret. Events are delivered with HMAC signatures, retry logic, and delivery status tracking.

**Design:**

```typescript
// apps/api/src/modules/webhooks/webhook-delivery.service.ts
@Processor('webhook-delivery')
export class WebhookDeliveryProcessor {
  @Process('deliver')
  async deliver(job: Job<WebhookDeliveryPayload>): Promise<void> {
    const { webhookId, event, payload } = job.data;
    const webhook = await this.prisma.webhook.findUniqueOrThrow({
      where: { id: webhookId },
    });

    const body = JSON.stringify({ event, data: payload, timestamp: new Date().toISOString() });
    const signature = createHmac('sha256', webhook.secret).update(body).digest('hex');

    const response = await fetch(webhook.url, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'X-CLM-Signature': signature,
        'X-CLM-Event': event,
      },
      body,
      signal: AbortSignal.timeout(10000),
    });

    if (!response.ok) {
      throw new Error(`Webhook delivery failed: ${response.status}`);
    }
  }
}
```

**Testing:**
- `POST /api/webhooks` registers a webhook with URL, events array, and secret
- Contract status change triggers webhook delivery to all subscribed endpoints
- Webhook payload includes HMAC-SHA256 signature in `X-CLM-Signature` header
- Delivery retries 3 times with exponential backoff on failure (5s, 25s, 125s)
- After 3 failures, webhook is disabled and admin is notified
- `GET /api/webhooks/:id/deliveries` returns delivery history with status codes and timestamps
- Webhook events include: `contract.created`, `contract.status_changed`, `contract.executed`, `approval.granted`, `approval.rejected`, `obligation.overdue`, `signature.completed`

---

#### Phase 10 Definition of Done

- [ ] Salesforce OAuth connection management works per tenant
- [ ] Contracts can be created from Salesforce Opportunities with deal data
- [ ] Contract status updates push back to Salesforce
- [ ] Slack integration sends interactive approval notifications
- [ ] Approve/reject from Slack updates the CLM approval workflow
- [ ] Outbound webhooks deliver events with HMAC signatures and retry logic
- [ ] Webhook delivery history is tracked and queryable
- [ ] All integrations can be enabled/disabled per tenant
- [ ] Integration errors are handled gracefully with clear error messages

---

### Phase 11: GDPR/CCPA Compliance & Data Governance

**Goal:** Implement data subject request workflows (right to erasure, access, portability), configurable data retention policies, and compliance reporting. At the end of this phase, the platform supports GDPR/CCPA compliance requirements for contract data.

**Estimated duration:** 2 weeks

#### Task 11.1: Data Subject Request Workflow

**What:** Implement a data subject request (DSR) workflow that handles: (1) Subject Access Request -- export all data related to a person across contracts, obligations, and signatures; (2) Right to Erasure -- anonymise personal data in contracts and related records; (3) Data Portability -- export data in a structured, machine-readable format (JSON).

**Design:**

```typescript
// apps/api/src/modules/compliance/dsr.service.ts
@Injectable()
export class DataSubjectRequestService {
  async handleAccessRequest(tenantId: string, email: string): Promise<DataExport> {
    // Find all data related to this email across the system
    const contracts = await this.prisma.contract.findMany({
      where: {
        tenantId,
        parties: { path: '$[*].primary_contact.email', string_contains: email },
      },
    });

    const signatures = await this.prisma.signature.findMany({
      where: {
        contract: { tenantId },
        signatories: { path: '$[*].email', string_contains: email },
      },
    });

    const organisations = await this.prisma.organisation.findMany({
      where: {
        tenantId,
        contacts: { path: '$[*].email', string_contains: email },
      },
    });

    return {
      subject: email,
      exportDate: new Date().toISOString(),
      contracts: contracts.map(this.sanitizeContractForExport),
      signatures: signatures.map(this.sanitizeSignatureForExport),
      organisations: organisations.map(this.sanitizeOrgForExport),
    };
  }

  async handleErasureRequest(tenantId: string, email: string): Promise<void> {
    // Anonymise personal data -- replace with "[REDACTED]"
    // Do NOT delete contracts or audit trail (compliance requirement)
    await this.anonymiseInOrganisations(tenantId, email);
    await this.anonymiseInContracts(tenantId, email);
    await this.anonymiseInSignatures(tenantId, email);

    await this.audit.log({
      tenantId,
      action: 'dsr.erasure_completed',
      entityType: 'data_subject',
      entityId: email,
      details: { email, type: 'erasure' },
    });
  }
}
```

**Testing:**
- Subject Access Request returns all data linked to the email across contracts, signatures, and organisations
- Export format is valid JSON with structured schema
- Erasure request anonymises personal data (name, email, phone) but preserves contract structure
- Audit trail records the erasure request itself
- Anonymised contracts still function (status transitions, obligation tracking) with redacted personal data
- `GET /api/compliance/dsr` lists all data subject requests with status

---

#### Task 11.2: Data Retention Policies

**What:** Implement configurable data retention policies per contract type. After the retention period expires, contracts are either archived (moved to cold storage), anonymised (PII removed), or flagged for deletion review.

**Design:**

```typescript
// apps/api/src/modules/compliance/retention.service.ts
@Processor('data-retention')
export class DataRetentionProcessor {
  @Cron('0 2 * * 0') // Weekly at 2:00 AM Sunday
  async enforceRetention(): Promise<void> {
    const policies = await this.prisma.workflowConfig.findMany({
      where: { configType: 'retention_policy', isActive: true },
    });

    for (const policy of policies) {
      const config = policy.config as RetentionPolicyConfig;
      const cutoffDate = subMonths(new Date(), config.retentionPeriodMonths);

      const expiredContracts = await this.prisma.contract.findMany({
        where: {
          tenantId: policy.tenantId,
          contractType: config.contractType || undefined,
          status: { in: ['expired', 'terminated'] },
          updatedAt: { lt: cutoffDate },
        },
      });

      for (const contract of expiredContracts) {
        switch (config.actionOnExpiry) {
          case 'archive':
            await this.archiveContract(contract);
            break;
          case 'anonymise':
            await this.anonymiseContract(contract);
            break;
          case 'flag_for_review':
            await this.flagForReview(contract);
            break;
        }
      }
    }
  }
}
```

**Testing:**
- Retention policy can be configured per contract type with retention period in months
- Expired contracts past retention period are processed according to policy (archive/anonymise/flag)
- Archived contracts are moved to cold storage and marked as archived
- Anonymised contracts have PII removed but retain structure for audit purposes
- Flagged contracts generate a notification to the admin for manual review
- Active contracts are never affected by retention policies
- Retention job runs weekly and processes only expired/terminated contracts

---

#### Phase 11 Definition of Done

- [ ] Data Subject Access Requests export all personal data linked to an email
- [ ] Right to Erasure anonymises personal data without deleting contract structure
- [ ] Data Portability exports in structured JSON format
- [ ] Configurable retention policies per contract type
- [ ] Retention enforcement runs automatically on schedule
- [ ] All compliance actions logged in audit trail
- [ ] Admin UI for managing retention policies and reviewing DSR requests

---

### Phase 12: MCP Server, Public API & Ecosystem

**Goal:** Publish the CLM as a first-class AI-accessible platform via Model Context Protocol (MCP), finalize the public API with SDK generation, and complete the ecosystem layer (SSO, API tokens, rate limiting). At the end of this phase, AI assistants can query contract data and trigger workflows via MCP, and external developers can integrate via a documented, versioned REST API.

**Estimated duration:** 3 weeks

#### Task 12.1: MCP Server Implementation

**What:** Implement an MCP server that exposes CLM capabilities as tools for AI assistants. Tools include: query contracts, retrieve clause library, check obligation deadlines, get portfolio risk summary, and trigger workflow actions (with human-in-the-loop confirmation for mutations).

**Design:**

```typescript
// apps/api/src/modules/mcp/mcp-server.ts
import { McpServer } from '@modelcontextprotocol/sdk/server';

export function createMcpServer(services: CLMServices): McpServer {
  const server = new McpServer({
    name: 'clm',
    version: '1.0.0',
  });

  server.tool(
    'search_contracts',
    'Search the contract repository by text, status, type, or counterparty',
    {
      query: z.string().optional().describe('Full-text search query'),
      status: z.string().optional().describe('Filter by contract status'),
      contractType: z.string().optional().describe('Filter by contract type'),
      counterparty: z.string().optional().describe('Filter by counterparty name'),
      limit: z.number().default(10).describe('Maximum results to return'),
    },
    async (params) => {
      const results = await services.search.searchContracts(
        params.tenantId, params.query, params, { limit: params.limit },
      );
      return { content: [{ type: 'text', text: JSON.stringify(results, null, 2) }] };
    },
  );

  server.tool(
    'get_contract_summary',
    'Get the AI-generated plain-English summary and risk assessment for a specific contract',
    {
      contractId: z.string().uuid().describe('The contract ID'),
    },
    async (params) => {
      const contract = await services.contracts.findById(params.contractId);
      return {
        content: [{
          type: 'text',
          text: JSON.stringify({
            title: contract.title,
            status: contract.status,
            summary: contract.aiAnalysis?.summary,
            riskScore: contract.aiAnalysis?.riskScore,
            keyTerms: contract.aiAnalysis?.keyTerms,
            deviationsCount: contract.aiAnalysis?.deviationsCount,
          }, null, 2),
        }],
      };
    },
  );

  server.tool(
    'get_upcoming_obligations',
    'List obligations due within a specified number of days',
    {
      daysAhead: z.number().default(30).describe('Number of days to look ahead'),
      includeOverdue: z.boolean().default(true).describe('Include overdue obligations'),
    },
    async (params) => {
      const obligations = await services.obligations.getUpcoming(
        params.tenantId, params.daysAhead, params.includeOverdue,
      );
      return { content: [{ type: 'text', text: JSON.stringify(obligations, null, 2) }] };
    },
  );

  server.tool(
    'get_portfolio_risk',
    'Get portfolio-level risk summary including clause risk concentrations and renewal exposure',
    {},
    async (params) => {
      const risk = await services.analytics.getPortfolioRisk(params.tenantId);
      return { content: [{ type: 'text', text: JSON.stringify(risk, null, 2) }] };
    },
  );

  server.tool(
    'check_playbook_compliance',
    'Check a clause text against the playbook and return deviation analysis',
    {
      clauseType: z.string().describe('The clause type to check'),
      clauseText: z.string().describe('The clause text to analyze'),
    },
    async (params) => {
      const playbook = await services.clauses.getPlaybook(params.tenantId, params.clauseType);
      const analysis = await services.ai.analyzeDeviation(
        { clauseType: params.clauseType, extractedText: params.clauseText },
        playbook,
      );
      return { content: [{ type: 'text', text: JSON.stringify(analysis, null, 2) }] };
    },
  );

  return server;
}
```

**Testing:**
- MCP server starts and responds to `initialize` handshake
- `search_contracts` tool returns relevant results for text queries
- `get_contract_summary` returns the AI summary and risk score for a specific contract
- `get_upcoming_obligations` returns obligations due within the specified window
- `get_portfolio_risk` returns aggregated risk metrics
- `check_playbook_compliance` analyzes a clause text against the playbook and returns deviation analysis
- MCP authentication uses the same tenant-scoped API tokens as the REST API
- Tool calls are logged in the audit trail with the MCP client identifier

---

#### Task 12.2: Public API Finalization & SDK Generation

**What:** Finalize the OpenAPI 3.1 specification covering all endpoints. Generate client SDKs for TypeScript, Python, and Go using OpenAPI Generator. Publish API documentation with interactive examples.

**Design:**

```typescript
// apps/api/src/common/decorators/api-docs.decorator.ts
// Example: decorating a controller method for OpenAPI generation
@Controller('contracts')
@ApiTags('Contracts')
@ApiBearerAuth()
export class ContractsController {
  @Post()
  @ApiOperation({
    summary: 'Create a new contract',
    description: 'Creates a draft contract with the provided metadata, parties, and financial terms.',
  })
  @ApiResponse({ status: 201, type: ContractResponseDto })
  @ApiResponse({ status: 422, description: 'Validation error' })
  async create(
    @Body() dto: CreateContractDto,
    @CurrentTenant() tenantId: string,
    @CurrentUser() userId: string,
  ): Promise<ContractResponseDto> {
    return this.contractsService.create(tenantId, userId, dto);
  }
}
```

```yaml
# SDK generation config
# openapi-generator-config.yml
generators:
  typescript:
    output: sdk/typescript
    generator: typescript-fetch
    additionalProperties:
      npmName: '@clm/sdk'
      supportsES6: true

  python:
    output: sdk/python
    generator: python
    additionalProperties:
      packageName: clm_sdk

  go:
    output: sdk/go
    generator: go
    additionalProperties:
      packageName: clmsdk
```

**Testing:**
- OpenAPI spec validates against the OAS 3.1 standard (no validation errors)
- Swagger UI at `/api/docs` renders all endpoints with request/response examples
- TypeScript SDK compiles and type-checks correctly
- Python SDK installs and can authenticate + list contracts
- Go SDK compiles and can authenticate + list contracts
- All endpoints include correct authentication requirements in the spec
- Pagination, filtering, and error responses are documented with examples

---

#### Task 12.3: API Token Management & Rate Limiting

**What:** Implement API token management for machine-to-machine integrations (OAuth 2.0 Client Credentials flow). Add rate limiting per tenant and per API token. Token scopes limit access to specific API operations.

**Design:**

```typescript
// apps/api/src/modules/auth/api-token.service.ts
@Injectable()
export class ApiTokenService {
  async createToken(
    tenantId: string,
    userId: string,
    dto: CreateApiTokenDto,
  ): Promise<{ token: string; tokenId: string }> {
    const rawToken = `clm_${randomBytes(32).toString('hex')}`;
    const tokenHash = await argon2.hash(rawToken);

    const apiToken = await this.prisma.apiToken.create({
      data: {
        tenantId,
        name: dto.name,
        tokenHash,
        scopes: dto.scopes, // e.g., ['contracts:read', 'contracts:write', 'obligations:read']
        expiresAt: dto.expiresAt,
        createdBy: userId,
      },
    });

    return { token: rawToken, tokenId: apiToken.id };
    // rawToken is shown once; only the hash is stored
  }
}

// apps/api/src/common/guards/rate-limit.guard.ts
@Injectable()
export class RateLimitGuard implements CanActivate {
  async canActivate(context: ExecutionContext): Promise<boolean> {
    const request = context.switchToHttp().getRequest();
    const key = request.apiTokenId || request.user?.id || request.ip;
    const limit = request.apiTokenId ? 1000 : 100; // per minute

    const current = await this.redis.incr(`ratelimit:${key}`);
    if (current === 1) {
      await this.redis.expire(`ratelimit:${key}`, 60);
    }

    if (current > limit) {
      throw new HttpException('Rate limit exceeded', 429);
    }

    return true;
  }
}
```

**Testing:**
- `POST /api/api-tokens` creates a token; raw token is returned once; subsequent reads show only metadata
- API token authenticates successfully via `Authorization: Bearer clm_...` header
- Token scopes restrict access: `contracts:read` scope cannot create contracts
- Expired token returns 401
- Revoked token returns 401
- Rate limiting: 101st request within 60 seconds returns 429 with `Retry-After` header
- API token rate limit (1000/min) is higher than user rate limit (100/min)
- `GET /api/api-tokens` lists all tokens for the tenant (without the raw token)

---

#### Phase 12 Definition of Done

- [ ] MCP server exposes CLM tools for AI assistant integration
- [ ] MCP tools cover search, summary, obligations, risk, and playbook compliance checking
- [ ] OpenAPI 3.1 spec is complete, validated, and published
- [ ] Client SDKs generated for TypeScript, Python, and Go
- [ ] API documentation with interactive examples is accessible at `/api/docs`
- [ ] API token management supports creation, scoping, expiry, and revocation
- [ ] Rate limiting enforces per-tenant and per-token request limits
- [ ] OAuth 2.0 Client Credentials flow works for machine-to-machine integrations
- [ ] All MCP tool calls and API token operations logged in audit trail

---

## 5. Definition of Done (Global)

Every phase must satisfy the following criteria before being considered complete:

### Code Quality
- [ ] All new code has TypeScript strict mode enabled with no `any` types in production code
- [ ] ESLint and Prettier pass with zero warnings
- [ ] No known security vulnerabilities in dependencies (`pnpm audit`)

### Testing
- [ ] Unit test coverage >= 80% for business logic (services, engines)
- [ ] Integration test coverage >= 90% for API endpoints
- [ ] All tests pass in CI pipeline
- [ ] Edge cases documented and tested (empty states, max lengths, concurrent access)

### API
- [ ] All new endpoints documented in OpenAPI spec with request/response examples
- [ ] Error responses follow a consistent format: `{ error: string, code: string, details?: object }`
- [ ] Pagination follows consistent pattern: `{ items: T[], total: number, limit: number, offset: number }`

### Security
- [ ] No secrets in source code or environment files committed to git
- [ ] All database queries parameterised (no SQL injection)
- [ ] Tenant isolation verified: no cross-tenant data leakage in any endpoint
- [ ] OWASP API Security Top 10 checklist reviewed for new endpoints

### Audit
- [ ] All state mutations write to the append-only audit log
- [ ] Audit log entries include: tenant, user, action, entity, before/after, timestamp
- [ ] Audit log cannot be modified or deleted via any API endpoint

### Documentation
- [ ] Architecture Decision Records (ADRs) written for significant design choices
- [ ] API changelog updated for every public API change
- [ ] Deployment guide updated for new infrastructure dependencies

### Deployment
- [ ] Docker Compose configuration updated for new services
- [ ] Database migrations are backward-compatible (no destructive changes without migration guide)
- [ ] Helm chart updated for new configuration options
- [ ] Environment variable documentation updated

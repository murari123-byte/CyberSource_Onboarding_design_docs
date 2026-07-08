# CyberSource Merchant Onboarding — Final Architecture & Design Document

| Field | Value |
|---|---|
| **Document Version** | 3.0 |
| **Date** | 2026-07-08 |
| **Status** | Final — Pending Architecture Review Board (ARB) Approval |
| **Author** | Ramamurari A (AI/ML Intern) |
| **Reviewed By** | Sriram (Engineering Manager) |
| **Classification** | Internal — Engineering |

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Phase 1 — Understand the Problem](#phase-1--understand-the-problem)
3. [Phase 2 — Analyze Current Design](#phase-2--analyze-current-design)
4. [Phase 3 — Design the Final Architecture](#phase-3--design-the-final-architecture)
5. [Phase 4 — Merchant Onboarding Workflow](#phase-4--merchant-onboarding-workflow)
6. [Phase 5 — API Design](#phase-5--api-design)
7. [Phase 6 — Database Design](#phase-6--database-design)
8. [Phase 7 — Authentication & Security](#phase-7--authentication--security)
9. [Phase 8 — Error Handling & Resiliency](#phase-8--error-handling--resiliency)
10. [Phase 9 — CyberSource Validation Strategy](#phase-9--cybersource-validation-strategy)
11. [Phase 10 — Open Questions for CyberSource](#phase-10--open-questions-for-cybersource)
12. [Phase 11 — Architecture Review Readiness](#phase-11--architecture-review-readiness)
13. [Phase 12 — Final Deliverable Summary](#phase-12--final-deliverable-summary)

---

## Executive Summary

### What We Are Building

A CyberSource Merchant Onboarding integration that programmatically creates merchant organizations and transacting organizations in CyberSource via the Boarding Registration Service (BRS) API. This enables our platform to onboard merchants for payment processing without manual intervention in the CyberSource Business Center.

### Architecture

```
Existing UI → Node API Layer → Java Onboarding Service → CyberSource Boarding API → PostgreSQL
```

- **Node** acts as the UI/API gateway layer — accepts UI requests, validates inputs, routes to Java
- **Java** acts as the onboarding service layer — builds CyberSource payloads, authenticates via JWT, invokes boarding APIs, persists results, handles errors

### Key Architectural Decisions

| # | Decision | Choice | Rationale |
|---|---|---|---|
| ADR-1 | Authentication | JWT with P12 Certificate | HTTP Signature deprecated Sept 2026; JWT supports MLE |
| ADR-2 | Boarding Flow | ENTERPRISE | Full control over org hierarchy; no template dependency |
| ADR-3 | Org Creation | Two-step (Merchant Org + Transacting Org) | CyberSource requires separate entities for business and payment processing |
| ADR-4 | Integration | CyberSource Java SDK | Handles JWT construction, MLE, serialization automatically |
| ADR-5 | Database | PostgreSQL | ACID compliance, JSONB support for flexible CyberSource payloads |
| ADR-6 | Secrets | HashiCorp Vault / AWS Secrets Manager | P12 certs and passwords must never be in code or config files |

### Current Scope

**In scope:** Merchant onboarding only — creating organizations in CyberSource, persisting onboarding data, exposing APIs for Node consumption.

**Out of scope (future):** Payment processing (authorize, capture, refund). However, the design stores Transacting Org IDs and product configuration to support future payment integration.

### Critical Finding

The original design assumed the boarding API returns credentials (JWT tokens, secret keys, Key IDs). **It does not.** The boarding API returns organization IDs, registration IDs, and boarding status only. Credentials are provisioned separately through the CyberSource Business Center or Key Management APIs.

### Critical Next Step

**Sandbox API validation has NOT been done.** The design is based on CyberSource documentation. Actual API behavior must be validated via POC (Phase 9) before implementation begins.

---

## PHASE 1 — Understand the Problem

### 1.1 What Is CyberSource Merchant Onboarding?

CyberSource is a payment gateway owned by Visa. Before any business can accept payments through CyberSource, it must be "onboarded" — registered as an organization inside the CyberSource system.

**"Merchant onboarding" means:** Registering a business inside CyberSource so it can accept payments. It is not just creating an account — it builds a hierarchy of organizations, each with specific roles.

Our platform needs to do this **programmatically via APIs**, not manually through the CyberSource Business Center UI. This allows us to onboard merchants as part of our existing merchant signup flow.

### 1.2 What Entities Are Created During Onboarding?

Two distinct entities are created, each via a separate API call:

**Entity 1: Merchant Organization**

| Aspect | Detail |
|---|---|
| What it represents | The business entity (legal name, address, contacts) |
| API call | `POST /boarding/v1/registrations` with `type = "MERCHANT"` |
| Parent | Portfolio Org (our partner account) |
| Can it process payments? | **NO** — it is a business container only |
| Example | "ABC Utilities LLC" |

**Entity 2: Transacting Organization**

| Aspect | Detail |
|---|---|
| What it represents | The payment processing point (website, mobile app, POS) |
| API call | `POST /boarding/v1/registrations` with `type = "TRANSACTING"` |
| Parent | The Merchant Org created in the first call |
| Can it process payments? | **YES** — this is where payments actually happen |
| Products enabled here | Card processing, tokenization, reporting, etc. |
| Example | "ABC Utilities Online Payments" |

**Why two entities?** CyberSource separates "who the business is" from "where payments are processed." A single business might have multiple payment points (website, mobile app, physical stores), each as a separate Transacting Org.

### 1.3 Merchant Organization Hierarchy

```
Portfolio (Our Partner Account — provisioned by CyberSource, cannot create via API)
│
├── Merchant Org: "ABC Utilities" (type=MERCHANT)
│     │
│     └── Transacting Org: "ABC Utilities Online" (type=TRANSACTING)
│           └── Products: Unified Checkout, Reporting, Token Management
│
├── Merchant Org: "XYZ Corp" (type=MERCHANT)
│     │
│     ├── Transacting Org: "XYZ Website" (type=TRANSACTING)
│     │     └── Products: Card Processing, Reporting
│     │
│     └── Transacting Org: "XYZ Mobile App" (type=TRANSACTING)
│           └── Products: Card Processing, Token Management
│
└── Merchant Org: "Beta Inc" (type=MERCHANT)
      └── Transacting Org: "Beta Online Store" (type=TRANSACTING)
```

**Hierarchy Rules:**

| Rule | Explanation |
|---|---|
| Portfolio is the root | CyberSource provisions this for you. You cannot create it via API. |
| Merchant Org is the business | One per business entity. Parent is the Portfolio. |
| Transacting Org processes payments | At least one per Merchant Org. Parent is the Merchant Org. |
| Transacting Org is always a leaf | Nothing can exist below it in the hierarchy. |
| You cannot nest Merchant Orgs | A Merchant Org cannot be a child of another Merchant Org. |

### 1.4 Are Merchant Org and Transacting Org Separate Steps?

**YES — they are two separate API calls to the same endpoint.**

| Step | API Call | `type` Field | `parentOrganizationId` | What It Creates |
|---|---|---|---|---|
| Step 1 | `POST /boarding/v1/registrations` | `MERCHANT` | Portfolio Org ID | Business entity in CyberSource |
| Step 2 | `POST /boarding/v1/registrations` | `TRANSACTING` | Merchant Org ID (from Step 1) | Payment processing entity |

Step 2 **cannot** happen before Step 1 — the Transacting Org needs the Merchant Org as its parent.

### 1.5 Credentials and Configuration Generated After Onboarding

**What CyberSource returns after each boarding call:**

| Data | Returned? | Response Field | Purpose |
|---|---|---|---|
| Registration ID | YES | `response.id` | CyberSource's reference for this boarding request |
| Organization ID | YES | `response.organizationInformation.organizationId` | The org ID (ours or auto-generated) |
| Boarding Status | YES | `response.status` | SUCCESS, PARTIAL, FAILURE, or PROCESSING |
| Boarding Package ID | YES | `response.registrationInformation.boardingPackageId` | Internal CyberSource tracking ID |
| Submit Time | YES | `response.submitTimeUtc` | Timestamp of the boarding request |

**CRITICAL — What the Boarding API Does NOT Return:**

| Data | Returned? | How To Get It |
|---|---|---|
| API Key / Key ID | **NO** | Generated manually in Business Center → Key Management |
| Secret Key | **NO** | Generated manually in Business Center → Key Management |
| JWT Token | **NO** | Built per-request by SDK using P12 certificate |
| P12 Certificate | **NO** | Downloaded manually from Business Center |
| OAuth Credentials | **NO** | Created separately via Business Center |

> **This is a critical correction from the original design.** The original `cybersource_credentials` table assumed JWT tokens, secret keys, and Key IDs would be returned by the boarding API. They are not. These are provisioned through a separate process after onboarding.

**What should be stored after onboarding:**

| Data | Store? | Table | Purpose |
|---|---|---|---|
| CyberSource Merchant Org ID | Yes | cybersource_merchant | Identifies the business in CyberSource |
| CyberSource Transacting Org ID | Yes | cybersource_merchant | Identifies the payment entity |
| Registration ID (Merchant Org) | Yes | cybersource_merchant | CyberSource reference for support |
| Registration ID (Transacting Org) | Yes | cybersource_merchant | CyberSource reference for support |
| Boarding Package ID | Yes | cybersource_merchant | CyberSource internal tracking |
| Boarding Status | Yes | cybersource_merchant | Track onboarding state |
| Boarding Step | Yes | cybersource_merchant | Track which step completed |
| Portfolio Org ID | Yes | cybersource_merchant | Parent reference (from config) |
| Products Enabled | Yes | cybersource_merchant | What payment capabilities are active |
| Full API Response | Yes (masked) | cybersource_onboarding_audit | Troubleshooting and audit |

### 1.6 How Onboarding Data Supports Future Payment Processing

```
ONBOARDING (Current Scope)              PAYMENT PROCESSING (Future Scope)
──────────────────────────              ─────────────────────────────────
Creates Merchant Org             →      Identifies the business
Creates Transacting Org          →      Org ID used as v-c-merchant-id header in payment APIs
Enables Products                 →      Determines what payment types are allowed
Stores Org IDs in DB             →      Retrieved at payment time to route to correct org
```

The Transacting Org ID becomes the `v-c-merchant-id` header value in all future payment API calls (`POST /pts/v2/payments`, etc.). Without onboarding, no payments can be processed.

Payment credentials (P12 cert, Key ID) are **separate from onboarding** and must be provisioned through Business Center or Key Management APIs after the org is created.

---

## PHASE 2 — Analyze Current Design

### 2.1 Current Proposed Architecture

```
Existing UI
    ↓
Node Layer (POST /v2/us/cybersource/onboard)
    ↓
Java Onboarding Service (POST /api/cybersource/onboard)
    ↓
CyberSource APIs (POST /boarding/v1/registrations)
    ↓
Database (cybersource_merchant, cybersource_credentials, cybersource_onboarding_audit)
```

**Current Request Payload:**
```json
{
  "merchantId": 1001,
  "merchantName": "ABC Utilities",
  "country": "US"
}
```

### 2.2 Strengths

| # | Strength | Why It Matters |
|---|---|---|
| S1 | Clear Node/Java separation | Node handles UI/API concerns, Java handles business logic — matches team architecture and Sriram's direction |
| S2 | Dedicated audit table | `cybersource_onboarding_audit` captures request/response for troubleshooting |
| S3 | Credential storage planned | Recognizes that payment processing will need stored credentials |
| S4 | Status tracking | GET endpoint allows checking onboarding progress |
| S5 | Simple API contract | Minimal input makes integration easy for the Node team |
| S6 | Layered Java components | Controller → Service → Client → Repository separation follows best practices |

### 2.3 Weaknesses

| # | Weakness | Impact | Recommendation |
|---|---|---|---|
| W1 | Missing Transacting Org creation | Merchant Org alone cannot process payments | Add second API call for Transacting Org |
| W2 | Credential assumptions incorrect | JWT Token, Secret Key, Key ID are NOT returned by boarding API | Redesign `cybersource_credentials` table |
| W3 | No idempotency handling | Retry after failure could create duplicate orgs (which cannot be deleted) | Add idempotency key support |
| W4 | No partial failure recovery | If Step 1 succeeds but Step 2 fails, no recovery path | Add `boarding_step` tracking |
| W5 | Insufficient input data | Only merchantId, merchantName, country — CyberSource requires address, contacts, phone, email | Expand request payload |
| W6 | No org ID generation strategy | CyberSource org IDs must be 6–25 chars, globally unique, immutable | Add deterministic ID generation |
| W7 | Authentication method not finalized | "Possible methods" listed but no decision | Decision: JWT with P12 certificate |
| W8 | No error classification | All errors treated the same — no retry vs. non-retry distinction | Add error classification |

### 2.4 Missing Components

| # | Component | Why It's Needed |
|---|---|---|
| M1 | Transacting Org creation flow | Without it, onboarded merchants cannot process payments |
| M2 | Product enablement | Products (card processing, tokenization) must be explicitly enabled on the Transacting Org |
| M3 | Request payload mapper | Transforms our flat model to CyberSource's deeply nested request structure |
| M4 | Response parser | Extracts org IDs, status, and error details from CyberSource responses |
| M5 | Retry mechanism | Exponential backoff for 502/503/timeout errors |
| M6 | Circuit breaker | Prevents cascading failures when CyberSource is down |
| M7 | Boarding state machine | Tracks exactly where in the multi-step process each merchant is |
| M8 | Encryption for sensitive data | Business details need encryption at rest |
| M9 | Org ID generation logic | Deterministic, readable, globally unique IDs |

### 2.5 Design Risks

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R1 | Duplicate merchant orgs in CyberSource | High (no idempotency) | Cannot delete orgs — requires CyberSource support | Implement idempotency key + DB unique constraints |
| R2 | Partial onboarding with no recovery | High (two API calls) | Merchant stuck in unusable state | Track `boarding_step`, expose retry endpoint |
| R3 | Incorrect credential storage design | Confirmed | Storing non-existent data (JWT tokens from boarding) | Redesign based on actual API responses |
| R4 | Sandbox validation not done | Confirmed | Design may be based on incorrect assumptions | Execute sandbox POC before implementation |
| R5 | Insufficient request data | High | CyberSource returns 400 for missing required fields | Expand request model with all mandatory fields |

### 2.6 Gap Analysis Table

| Area | Current Design | Required | Gap | Priority |
|---|---|---|---|---|
| Org Creation | Single API call implied | Two API calls (Merchant + Transacting) | Missing Transacting Org step | **Critical** |
| Input Fields | merchantId, merchantName, country | + address, contacts, phone, email, MCC, timezone | Missing ~10 required fields | **Critical** |
| Credentials | Assumes boarding API returns keys | Boarding API returns org IDs only | Wrong assumption — redesign needed | **Critical** |
| Idempotency | None | Idempotency key on requests | No duplicate protection | **High** |
| Error Handling | Basic | Retry, circuit breaker, error classification | Incomplete | **High** |
| State Tracking | Single status field | Multi-step state machine (boarding_step) | Cannot recover from partial failures | **High** |
| Authentication | "Possible methods" listed | JWT with P12 certificate (decided) | No firm decision | **Medium** |
| Product Enablement | Not addressed | Products enabled inline on Transacting Org | Missing entirely | **Medium** |
| Encryption | Not addressed | AES-256 for sensitive fields | Missing | **Medium** |
| Monitoring | Not addressed | Alerts, dashboards, metrics | Missing | Low (Phase 2) |

---

## PHASE 3 — Design the Final Architecture

### 3.1 System Context Diagram

```mermaid
graph TB
    UI["Merchant Onboarding UI<br/>(Existing Web Application)"]
    NODE["Node API Layer<br/>(REST API Gateway)"]
    JAVA["Java Onboarding Service<br/>(Business Logic & Orchestration)"]
    CS["CyberSource APIs<br/>(Boarding Registration Service)"]
    DB[("PostgreSQL<br/>(Merchant Data Store)")]
    VAULT["Secrets Vault<br/>(HashiCorp Vault / AWS SM)"]

    UI -->|"HTTP REST"| NODE
    NODE -->|"HTTP REST"| JAVA
    JAVA -->|"HTTPS + JWT Auth"| CS
    JAVA -->|"JDBC"| DB
    JAVA -->|"Read P12 Cert"| VAULT
    CS -->|"JSON Response"| JAVA
```

### 3.2 Component Diagram

```mermaid
graph TB
    subgraph "Node Layer — UI/API Gateway"
        NR["Node REST Controller<br/>POST /v2/us/cybersource/onboard<br/>GET /v2/us/cybersource/onboard/{merchantId}"]
        NV["Request Validator<br/>(Basic input validation)"]
        NM["Request Mapper<br/>(UI model → Java API model)"]
    end

    subgraph "Java Layer — Onboarding Service"
        JC["CyberSourceOnboardingController<br/>POST /api/cybersource/onboard<br/>GET /api/cybersource/onboard/{merchantId}<br/>GET /api/cybersource/onboard/status/{merchantId}"]
        JS["CyberSourceOnboardingService<br/>(Orchestration & Business Logic)"]
        JM["BoardingRequestMapper<br/>(Internal Model → CyberSource Model)"]
        JCL["CyberSourceClient<br/>(SDK Wrapper + Auth + Retry + Circuit Breaker)"]
        JR["Repository Layer<br/>(CRUD Operations)"]
    end

    subgraph "External"
        CS["CyberSource Boarding API<br/>POST /boarding/v1/registrations"]
    end

    subgraph "Data Layer"
        DB[("PostgreSQL")]
        VAULT["Secrets Vault"]
    end

    NR --> NV --> NM --> JC
    JC --> JS
    JS --> JM
    JS --> JCL
    JS --> JR
    JCL --> CS
    JR --> DB
    JCL -.->|"Load P12 Cert"| VAULT
```

### 3.3 Deployment Diagram

```mermaid
graph TB
    subgraph "Client Tier"
        BROWSER["Web Browser"]
    end

    subgraph "Application Tier"
        subgraph "Node Service (Existing)"
            NODE1["Node Pod 1"]
            NODE2["Node Pod 2"]
        end
        subgraph "Java Onboarding Service (New)"
            JAVA1["Java Pod 1"]
            JAVA2["Java Pod 2"]
        end
    end

    subgraph "Data Tier"
        PG[("PostgreSQL Primary")]
        PG_R[("PostgreSQL Read Replica")]
    end

    subgraph "Security Tier"
        VAULT["Secrets Vault<br/>(P12 Cert + Password)"]
    end

    subgraph "External"
        CS_SB["CyberSource Sandbox<br/>apitest.cybersource.com"]
        CS_PROD["CyberSource Production<br/>api.cybersource.com"]
    end

    BROWSER --> NODE1 & NODE2
    NODE1 & NODE2 --> JAVA1 & JAVA2
    JAVA1 & JAVA2 --> PG
    JAVA1 & JAVA2 --> VAULT
    JAVA1 --> CS_SB
    JAVA2 --> CS_PROD
    PG --> PG_R
```

### 3.4 Integration Sequence Diagram

```mermaid
sequenceDiagram
    participant UI as Merchant UI
    participant Node as Node API Layer
    participant Java as Java Onboarding Service
    participant CS as CyberSource API
    participant DB as PostgreSQL
    participant Vault as Secrets Vault

    UI->>Node: POST /v2/us/cybersource/onboard
    Node->>Node: Validate basic inputs
    Node->>Java: POST /api/cybersource/onboard
    Java->>DB: Check idempotency (duplicate check)
    Java->>DB: INSERT merchant record (status=PENDING)
    Java->>Vault: Load P12 certificate + password
    Java->>Java: Build Merchant Org request payload
    Java->>CS: POST /boarding/v1/registrations (type=MERCHANT)
    CS-->>Java: Response (org ID, status=SUCCESS)
    Java->>DB: UPDATE merchant (step=MERCHANT_ORG_CREATED)
    Java->>DB: INSERT audit record
    Java->>Java: Build Transacting Org request payload
    Java->>CS: POST /boarding/v1/registrations (type=TRANSACTING)
    CS-->>Java: Response (org ID, status=SUCCESS)
    Java->>DB: UPDATE merchant (status=SUCCESS, step=COMPLETE)
    Java->>DB: INSERT audit record
    Java-->>Node: 201 Created (merchant details + org IDs)
    Node-->>UI: 201 Created
```

### 3.5 Data Flow Diagram

```mermaid
flowchart LR
    subgraph "Input Data"
        A["Merchant Name"]
        B["Address"]
        C["Contacts"]
        D["Country"]
        E["MCC Code"]
    end

    subgraph "Node Layer"
        F["Validate & Forward"]
    end

    subgraph "Java Layer"
        G["Business Validation"]
        H["Build CS Request"]
        I["Invoke CS API"]
        J["Parse Response"]
        K["Persist Data"]
    end

    subgraph "CyberSource"
        L["Create Merchant Org"]
        M["Create Transacting Org"]
    end

    subgraph "Database"
        N["cybersource_merchant"]
        O["cybersource_onboarding_audit"]
    end

    A & B & C & D & E --> F --> G --> H --> I
    I --> L --> J
    I --> M --> J
    J --> K --> N & O
```

### 3.6 Responsibility Matrix

| Responsibility | Node | Java | CyberSource | Database | Vault |
|---|---|---|---|---|---|
| Accept UI requests | ✅ | | | | |
| Basic input validation | ✅ | | | | |
| Map UI model to API model | ✅ | | | | |
| Route to Java service | ✅ | | | | |
| Business validation | | ✅ | | | |
| Idempotency check | | ✅ | | ✅ | |
| Build CyberSource request payload | | ✅ | | | |
| Authenticate with CyberSource (JWT) | | ✅ (via SDK) | | | ✅ |
| Invoke Boarding API | | ✅ | | | |
| Create Merchant Organization | | | ✅ | | |
| Create Transacting Organization | | | ✅ | | |
| Enable Products | | | ✅ | | |
| Return org IDs and status | | | ✅ | | |
| Parse CyberSource response | | ✅ | | | |
| Persist merchant data | | ✅ | | ✅ | |
| Persist audit records | | ✅ | | ✅ | |
| Handle errors and retries | | ✅ | | | |
| Return response to Node | | ✅ | | | |
| Store P12 certificate securely | | | | | ✅ |

---

## PHASE 4 — Merchant Onboarding Workflow

### 4.1 Detailed 10-Step Onboarding Flow

**Step 1: Merchant Enters Details**
- User fills out merchant information in the existing UI
- Fields: business name, legal name, address, city, state, postal code, country, contact person (name, phone, email), website, merchant category code
- UI performs client-side validation (required fields, format checks)

**Step 2: Node Validation**
- Node receives `POST /v2/us/cybersource/onboard`
- Validates: all required fields present, country is valid ISO-2 code, email format valid, phone is digits only
- If validation fails: returns 400 with specific field errors
- If valid: maps UI model to Java API model and forwards to Java service

**Step 3: Java Onboarding Service Validation**
- Java receives `POST /api/cybersource/onboard`
- Business validation:
  - Merchant ID exists in our system
  - Merchant is not already onboarded (check `cybersource_merchant` table)
  - Idempotency check (if idempotency key provided, check for existing result)
  - Country is supported for CyberSource boarding
- If already onboarded: returns existing onboarding record
- If validation fails: returns 400/409 with details

**Step 4: Build CyberSource Registration Payload**
- Java builds the nested CyberSource request body:
  - `registrationInformation.boardingFlow` = `"ENTERPRISE"`
  - `organizationInformation.type` = `"MERCHANT"` (first of two calls)
  - `organizationInformation.parentOrganizationId` = Portfolio Org ID (from config)
  - `organizationInformation.organizationId` = generated unique ID (e.g., `abc_utilities_001`)
  - `organizationInformation.businessInformation` = mapped from input (name, address, contacts)
  - `organizationInformation.configurable` = `true`
  - `organizationInformation.status` = `"LIVE"`

**Step 5: Authentication**
- Java loads P12 certificate and password from Secrets Vault
- CyberSource SDK automatically:
  - Reads private key from P12 file
  - Builds JWT with claims (`iat`, `exp`, `iss`, `jti`, `digest`)
  - Signs JWT with RS256 algorithm
  - Sets `Authorization: Bearer <jwt>` header
- No manual JWT construction needed — the SDK handles it entirely

**Step 6: CyberSource Onboarding API — Create Merchant Org**
- Java invokes: `POST /boarding/v1/registrations` (type=MERCHANT)
- CyberSource validates the request
- CyberSource creates the Merchant Organization
- Returns response with: registration ID, organization ID, status
- Java persists result and updates `boarding_step = MERCHANT_ORG_CREATED`

**Step 7: Create Transacting Organization**
- If Step 6 succeeded (status=SUCCESS):
  - Java builds second request with `type = "TRANSACTING"`
  - `parentOrganizationId` = Merchant Org ID from Step 6
  - Includes `productInformation` for product enablement
  - Java invokes: `POST /boarding/v1/registrations` (type=TRANSACTING)
  - CyberSource creates Transacting Organization with enabled products

**Step 8: Credential/Configuration Retrieval**
- Extract from both responses:
  - Merchant Org ID, Transacting Org ID
  - Registration IDs (both calls)
  - Boarding Package ID
  - Boarding Status
  - Products enabled / products failed
- **NOTE:** API keys and certificates are NOT returned here — they are provisioned separately

**Step 9: Persistence**
- Update `cybersource_merchant` table with all organization details
- Insert `cybersource_onboarding_audit` records for both API calls (request + response)
- Update `boarding_status` and `boarding_step` fields
- Store masked request/response payloads for audit trail

**Step 10: Success Response**
- Java returns structured response to Node with: internal merchant ID, CyberSource org IDs, boarding status, products enabled
- Node returns response to UI
- User sees: "Merchant onboarded successfully"

### 4.2 Full Sequence Diagram

```mermaid
sequenceDiagram
    actor User as Merchant User
    participant UI as Onboarding UI
    participant Node as Node API Layer
    participant Java as Java Onboarding Service
    participant Mapper as BoardingRequestMapper
    participant Client as CyberSourceClient
    participant CS as CyberSource API
    participant DB as PostgreSQL
    participant Vault as Secrets Vault

    User->>UI: Fill merchant details
    UI->>Node: POST /v2/us/cybersource/onboard

    Note over Node: Step 2 — Node Validation
    Node->>Node: Validate required fields and formats

    Node->>Java: POST /api/cybersource/onboard

    Note over Java: Step 3 — Business Validation
    Java->>DB: Check if merchant already onboarded
    DB-->>Java: Not found
    Java->>DB: INSERT cybersource_merchant (status=PENDING, step=NOT_STARTED)

    Note over Java: Step 4 — Build Merchant Org Payload
    Java->>Mapper: toMerchantOrgRequest(merchantData)
    Mapper-->>Java: CyberSource request body (type=MERCHANT)

    Note over Java: Step 5 — Authenticate
    Java->>Vault: Load P12 cert + password
    Vault-->>Java: Certificate loaded

    Note over Java,CS: Step 6 — Create Merchant Org
    Java->>Client: createRegistration(merchantOrgRequest)
    Client->>CS: POST /boarding/v1/registrations (type=MERCHANT)
    CS-->>Client: 200 OK — status: SUCCESS, orgId: "abc_utilities_001"
    Client-->>Java: Parsed response

    Java->>DB: UPDATE step=MERCHANT_ORG_CREATED
    Java->>DB: INSERT audit record (MERCHANT_ORG_CREATE)

    Note over Java,CS: Step 7 — Create Transacting Org
    Java->>Mapper: toTransactingOrgRequest(merchantData, merchantOrgId)
    Mapper-->>Java: CyberSource request body (type=TRANSACTING)
    Java->>Client: createRegistration(transactingOrgRequest)
    Client->>CS: POST /boarding/v1/registrations (type=TRANSACTING)
    CS-->>Client: 200 OK — status: SUCCESS, orgId: "abc_utilities_001_txn"
    Client-->>Java: Parsed response

    Note over Java: Steps 8–9 — Extract & Persist
    Java->>DB: UPDATE status=SUCCESS, step=COMPLETE, store org IDs + products
    Java->>DB: INSERT audit record (TRANSACTING_ORG_CREATE)

    Note over Java: Step 10 — Return Success
    Java-->>Node: 201 Created — merchantId, orgIds, status, products
    Node-->>UI: 201 Created
    UI-->>User: Onboarding successful
```

### 4.3 Workflow State Diagram

```mermaid
flowchart TD
    A["User Submits Form"] --> B{"Node Validation"}
    B -->|Fail| B_ERR["400 Bad Request<br/>Return field errors"]
    B -->|Pass| C{"Java Business Validation"}
    C -->|Already Onboarded| C_DUP["Return existing record"]
    C -->|Invalid| C_ERR["400/409 Error"]
    C -->|Valid| D["Insert Merchant Record<br/>status=PENDING, step=NOT_STARTED"]
    D --> E["Build Merchant Org Payload"]
    E --> F["Call CyberSource<br/>type=MERCHANT"]
    F --> G{"Merchant Org Response?"}
    G -->|SUCCESS| H["Update step=MERCHANT_ORG_CREATED"]
    G -->|FAILURE| G_FAIL["Update status=FAILURE<br/>Log error, return failure response"]
    G -->|PROCESSING| G_PROC["Update status=PROCESSING<br/>Schedule polling job"]
    H --> I["Build Transacting Org Payload"]
    I --> J["Call CyberSource<br/>type=TRANSACTING"]
    J --> K{"Transacting Org Response?"}
    K -->|SUCCESS| L["Update status=SUCCESS<br/>step=COMPLETE"]
    K -->|PARTIAL| K_PART["Update status=PARTIAL<br/>step=TRANSACTING_ORG_CREATED<br/>Record failed products"]
    K -->|FAILURE| K_FAIL["Update status=PARTIAL<br/>step=MERCHANT_ORG_CREATED<br/>Transacting Org retry needed"]
    L --> M["Return 201 Created"]
    K_PART --> M
```

### 4.4 Boarding State Machine

```mermaid
stateDiagram-v2
    [*] --> NOT_STARTED: Merchant record created (PENDING)

    NOT_STARTED --> MERCHANT_ORG_CREATED: Merchant Org API → SUCCESS
    NOT_STARTED --> FAILURE: Merchant Org API → FAILURE
    NOT_STARTED --> PROCESSING: Merchant Org API → PROCESSING

    PROCESSING --> MERCHANT_ORG_CREATED: Poll returns SUCCESS
    PROCESSING --> FAILURE: Poll returns FAILURE or timeout

    MERCHANT_ORG_CREATED --> COMPLETE: Transacting Org API → SUCCESS
    MERCHANT_ORG_CREATED --> TRANSACTING_ORG_CREATED: Transacting Org → PARTIAL (products failed)
    MERCHANT_ORG_CREATED --> MERCHANT_ORG_CREATED: Transacting Org → FAILURE (retry pending)

    TRANSACTING_ORG_CREATED --> COMPLETE: Product retry succeeds

    FAILURE --> NOT_STARTED: Manual retry initiated

    COMPLETE --> [*]
```

---

## PHASE 5 — API Design

### 5.1 API Overview

| # | Layer | Method | Endpoint | Purpose |
|---|---|---|---|---|
| 1 | Node | POST | `/v2/us/cybersource/onboard` | Initiate merchant onboarding (UI-facing) |
| 2 | Node | GET | `/v2/us/cybersource/onboard/{merchantId}` | Get onboarding details (UI-facing) |
| 3 | Node | GET | `/v2/us/cybersource/onboard/status/{merchantId}` | Get onboarding status (UI-facing) |
| 4 | Java | POST | `/api/cybersource/onboard` | Execute merchant onboarding (internal) |
| 5 | Java | GET | `/api/cybersource/onboard/{merchantId}` | Get onboarding details (internal) |
| 6 | Java | GET | `/api/cybersource/onboard/status/{merchantId}` | Get onboarding status (internal) |

### 5.2 POST /api/cybersource/onboard — Onboard Merchant

**Purpose:** Execute the full merchant onboarding flow (create Merchant Org + Transacting Org in CyberSource)

**Called by:** Node layer

**Request Body:**
```json
{
  "merchantId": 1001,
  "merchantName": "ABC Utilities",
  "legalName": "ABC Utilities LLC",
  "website": "https://www.abcutilities.com",
  "merchantCategoryCode": "4900",
  "timezone": "America/New_York",
  "address": {
    "line1": "123 Main Street",
    "line2": "Suite 100",
    "city": "New York",
    "state": "NY",
    "postalCode": "10001",
    "country": "US"
  },
  "businessContact": {
    "firstName": "John",
    "lastName": "Doe",
    "phone": "2125551234",
    "email": "john.doe@abcutilities.com"
  },
  "technicalContact": {
    "firstName": "Jane",
    "lastName": "Smith",
    "phone": "2125555678",
    "email": "jane.smith@abcutilities.com"
  },
  "products": ["UNIFIED_CHECKOUT", "REPORTING", "TOKEN_MANAGEMENT"],
  "idempotencyKey": "onboard_1001_20260708"
}
```

**Validation Rules:**

| Field | Rule | Error Code |
|---|---|---|
| merchantId | Required, must exist in our system | MERCHANT_NOT_FOUND |
| merchantName | Required, max 255 chars | INVALID_MERCHANT_NAME |
| address.line1 | Required, max 255 chars | INVALID_ADDRESS |
| address.city | Required, max 100 chars | INVALID_ADDRESS |
| address.country | Required, ISO 3166 alpha-2 (e.g., "US") | INVALID_COUNTRY |
| address.state | Required if country is US or CA | INVALID_STATE |
| address.postalCode | Required if country is US or CA; US: 5 or 9 digits | INVALID_POSTAL_CODE |
| businessContact.firstName | Required, max 50 chars | INVALID_CONTACT |
| businessContact.lastName | Required, max 50 chars | INVALID_CONTACT |
| businessContact.phone | Required, digits only, 7–15 digits | INVALID_PHONE |
| businessContact.email | Required, valid email format | INVALID_EMAIL |
| products | Optional; valid: UNIFIED_CHECKOUT, REPORTING, TOKEN_MANAGEMENT, CARD_PROCESSING, VIRTUAL_TERMINAL | INVALID_PRODUCT |
| idempotencyKey | Optional, max 100 chars | INVALID_IDEMPOTENCY_KEY |

**Success Response (201 Created):**
```json
{
  "merchantId": 1001,
  "cybersource": {
    "merchantOrgId": "abc_utilities_001",
    "transactingOrgId": "abc_utilities_001_txn",
    "portfolioOrgId": "our_portfolio_id",
    "merchantRegistrationId": "1695804001",
    "transactingRegistrationId": "1695804002",
    "boardingPackageId": "123456789012"
  },
  "boardingStatus": "SUCCESS",
  "boardingStep": "COMPLETE",
  "organizationStatus": "LIVE",
  "products": [
    {"name": "UNIFIED_CHECKOUT", "status": "ENABLED"},
    {"name": "REPORTING", "status": "ENABLED"},
    {"name": "TOKEN_MANAGEMENT", "status": "ENABLED"}
  ],
  "createdAt": "2026-07-08T10:30:00Z"
}
```

**Partial Success Response (201 Created, boardingStatus=PARTIAL):**
```json
{
  "merchantId": 1001,
  "cybersource": {
    "merchantOrgId": "abc_utilities_001",
    "transactingOrgId": "abc_utilities_001_txn",
    "portfolioOrgId": "our_portfolio_id",
    "merchantRegistrationId": "1695804001",
    "transactingRegistrationId": "1695804002"
  },
  "boardingStatus": "PARTIAL",
  "boardingStep": "TRANSACTING_ORG_CREATED",
  "products": [
    {"name": "UNIFIED_CHECKOUT", "status": "ENABLED"},
    {"name": "REPORTING", "status": "ENABLED"},
    {"name": "TOKEN_MANAGEMENT", "status": "FAILED", "error": "Template not found"}
  ],
  "createdAt": "2026-07-08T10:30:00Z"
}
```

**Error Responses:**

| HTTP Status | Error Code | Scenario |
|---|---|---|
| 400 | VALIDATION_ERROR | Missing or invalid input fields |
| 404 | MERCHANT_NOT_FOUND | merchantId does not exist in our system |
| 409 | MERCHANT_ALREADY_ONBOARDED | Merchant already has a CyberSource org |
| 409 | DUPLICATE_REQUEST | Idempotency key already used (returns cached result) |
| 422 | BOARDING_FAILED | CyberSource returned FAILURE status |
| 502 | CYBERSOURCE_ERROR | CyberSource returned 5xx or timed out |
| 503 | SERVICE_UNAVAILABLE | Circuit breaker is open |

**Error Response Format:**
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Missing required field: businessContact.email",
    "details": [
      {
        "field": "businessContact.email",
        "message": "Email is required"
      }
    ],
    "timestamp": "2026-07-08T10:30:00Z"
  }
}
```

**Business Rules:**
1. Each merchantId can be onboarded once. Attempting to re-onboard returns 409.
2. If an idempotency key matches an existing record, return the cached result without calling CyberSource.
3. Java creates both Merchant Org and Transacting Org in a single request flow. If Merchant Org succeeds but Transacting Org fails, response is 201 with `boardingStatus=PARTIAL`.
4. Products are enabled on the Transacting Org only. If no products specified, only orgs are created.
5. CyberSource org ID is auto-generated from merchant name: sanitized, lowercase, 6–25 chars with unique suffix.

### 5.3 GET /api/cybersource/onboard/{merchantId} — Get Onboarding Details

**Purpose:** Retrieve full onboarding details for a merchant.

**Response (200 OK):**
```json
{
  "merchantId": 1001,
  "merchantName": "ABC Utilities",
  "cybersource": {
    "merchantOrgId": "abc_utilities_001",
    "transactingOrgId": "abc_utilities_001_txn",
    "portfolioOrgId": "our_portfolio_id",
    "merchantRegistrationId": "1695804001",
    "transactingRegistrationId": "1695804002",
    "boardingPackageId": "123456789012"
  },
  "boardingStatus": "SUCCESS",
  "boardingStep": "COMPLETE",
  "organizationStatus": "LIVE",
  "products": [
    {"name": "UNIFIED_CHECKOUT", "status": "ENABLED"},
    {"name": "REPORTING", "status": "ENABLED"},
    {"name": "TOKEN_MANAGEMENT", "status": "ENABLED"}
  ],
  "address": {
    "line1": "123 Main Street",
    "city": "New York",
    "state": "NY",
    "postalCode": "10001",
    "country": "US"
  },
  "businessContact": {
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@abcutilities.com"
  },
  "createdAt": "2026-07-08T10:30:00Z",
  "updatedAt": "2026-07-08T10:30:05Z"
}
```

**Error:** 404 `MERCHANT_NOT_FOUND` if no onboarding record exists for this merchantId.

### 5.4 GET /api/cybersource/onboard/status/{merchantId} — Get Onboarding Status

**Purpose:** Lightweight status check — returns only status information, not full details. Designed for polling.

**Response (200 OK):**
```json
{
  "merchantId": 1001,
  "boardingStatus": "SUCCESS",
  "boardingStep": "COMPLETE",
  "organizationStatus": "LIVE",
  "cybersourceMerchantOrgId": "abc_utilities_001",
  "cybersourceTransactingOrgId": "abc_utilities_001_txn",
  "updatedAt": "2026-07-08T10:30:05Z"
}
```

**Business Rules:**
1. If `boardingStatus` is `PROCESSING`, the caller should poll again after 30 seconds.
2. This endpoint returns minimal data compared to the full GET endpoint.

### 5.5 Node Layer API Contract

The Node layer acts as a pass-through gateway with basic validation:

**Node receives from UI:**
```json
{
  "merchantId": 1001,
  "merchantName": "ABC Utilities",
  "country": "US",
  "address": { "line1": "...", "city": "...", "state": "...", "postalCode": "...", "country": "US" },
  "businessContact": { "firstName": "...", "lastName": "...", "phone": "...", "email": "..." },
  "products": ["UNIFIED_CHECKOUT", "REPORTING"]
}
```

**Node validates:** merchantId present and numeric, merchantName present, country present (2 chars), businessContact has required fields.

**Node forwards to Java:** Maps to Java API request format, adds correlation ID, forwards to `POST /api/cybersource/onboard`.

**Node returns to UI:** Passes through Java response, translates error codes to UI-friendly messages if needed.

---

## PHASE 6 — Database Design

### 6.1 Design Principles

1. **Single source of truth** — All CyberSource onboarding data lives in these tables
2. **Audit everything** — Every API call to CyberSource is recorded with request/response
3. **Sensitive data protection** — Encrypt PII, mask in logs, never store raw secrets in DB
4. **Recovery support** — `boarding_step` enables partial failure recovery
5. **Payment readiness** — Transacting Org ID and product status stored for future payment use

### 6.2 Table 1: cybersource_merchant

**Purpose:** Stores the CyberSource organizations created for each merchant. This is the primary onboarding record.

```sql
CREATE TABLE cybersource_merchant (
    id                              BIGSERIAL PRIMARY KEY,
    merchant_id                     BIGINT NOT NULL,

    -- CyberSource Organization Information
    cs_merchant_org_id              VARCHAR(25) UNIQUE,
    cs_transacting_org_id           VARCHAR(25) UNIQUE,
    cs_portfolio_org_id             VARCHAR(25) NOT NULL,
    cs_merchant_registration_id     VARCHAR(64),
    cs_transacting_registration_id  VARCHAR(64),
    cs_boarding_package_id          VARCHAR(64),

    -- Merchant Information
    merchant_name                   VARCHAR(255) NOT NULL,
    legal_name                      VARCHAR(255),
    website                         VARCHAR(512),
    merchant_category_code          VARCHAR(4),
    timezone                        VARCHAR(64),

    -- Address
    address_line1                   VARCHAR(255) NOT NULL,
    address_line2                   VARCHAR(255),
    city                            VARCHAR(100) NOT NULL,
    state                           VARCHAR(50),
    postal_code                     VARCHAR(20),
    country                         CHAR(2) NOT NULL,

    -- Contacts (JSONB for flexibility)
    business_contact                JSONB NOT NULL,
    technical_contact               JSONB,

    -- Onboarding Status
    boarding_status                 VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    boarding_step                   VARCHAR(30) NOT NULL DEFAULT 'NOT_STARTED',
    organization_status             VARCHAR(10) DEFAULT 'DRAFT',
    boarding_flow                   VARCHAR(20) NOT NULL DEFAULT 'ENTERPRISE',

    -- Products
    products_requested              JSONB,
    products_enabled                JSONB,
    products_failed                 JSONB,

    -- Error Information
    error_message                   TEXT,
    error_details                   JSONB,

    -- Idempotency
    idempotency_key                 VARCHAR(100) UNIQUE,

    -- Timestamps
    created_date                    TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_date                    TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT uq_merchant_id UNIQUE (merchant_id),
    CONSTRAINT chk_boarding_status CHECK (
        boarding_status IN ('PENDING', 'PROCESSING', 'SUCCESS', 'PARTIAL', 'FAILURE')
    ),
    CONSTRAINT chk_boarding_step CHECK (
        boarding_step IN ('NOT_STARTED', 'MERCHANT_ORG_CREATED', 'TRANSACTING_ORG_CREATED', 'COMPLETE')
    ),
    CONSTRAINT chk_organization_status CHECK (
        organization_status IN ('DRAFT', 'TEST', 'LIVE')
    ),
    CONSTRAINT chk_boarding_flow CHECK (
        boarding_flow IN ('ENTERPRISE', 'SMB')
    )
);

-- Indexes
CREATE INDEX idx_cs_merchant_merchant_id ON cybersource_merchant(merchant_id);
CREATE INDEX idx_cs_merchant_boarding_status ON cybersource_merchant(boarding_status);
CREATE INDEX idx_cs_merchant_org_id ON cybersource_merchant(cs_merchant_org_id);
CREATE INDEX idx_cs_merchant_created ON cybersource_merchant(created_date);
```

**Boarding Status Values:**

| Status | Meaning | Next Action |
|---|---|---|
| PENDING | Record created, CyberSource not yet called | Processing in progress |
| PROCESSING | CyberSource returned async status | Poll for completion |
| SUCCESS | Both orgs created, all products enabled | None — complete |
| PARTIAL | Orgs created but products failed, OR Merchant Org created but Transacting Org failed | Retry failed step |
| FAILURE | Merchant Org creation failed | Retry from beginning |

**Boarding Step Values:**

| Step | What Succeeded | What Needs To Happen |
|---|---|---|
| NOT_STARTED | Nothing | Call Merchant Org API |
| MERCHANT_ORG_CREATED | Merchant Org exists in CS | Call Transacting Org API |
| TRANSACTING_ORG_CREATED | Both orgs exist | Retry failed products (if any) |
| COMPLETE | Everything | Nothing |

### 6.3 Table 2: cybersource_credentials

**Purpose:** Stores credentials needed for future payment processing. These are NOT returned by the boarding API — they are provisioned separately through CyberSource Business Center or Key Management APIs.

> **DESIGN CORRECTION:** The original design stored `jwt_token` and `secret_key` columns assuming the boarding API returns them. It does not. This table has been redesigned to store credentials provisioned after onboarding.

```sql
CREATE TABLE cybersource_credentials (
    id                          BIGSERIAL PRIMARY KEY,
    merchant_id                 BIGINT NOT NULL,
    cs_organization_id          VARCHAR(25) NOT NULL,

    -- Credential Information
    credential_type             VARCHAR(30) NOT NULL,
    key_id                      VARCHAR(100),
    key_alias                   VARCHAR(100),

    -- Encrypted Storage (AES-256 encrypted before storage)
    encrypted_value             TEXT,
    encryption_key_reference    VARCHAR(100),

    -- Status
    credential_status           VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    expires_at                  TIMESTAMP,

    -- Metadata
    provisioned_by              VARCHAR(100),
    provisioned_method          VARCHAR(30),

    -- Timestamps
    created_date                TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_date                TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT fk_credential_merchant FOREIGN KEY (merchant_id)
        REFERENCES cybersource_merchant(merchant_id),
    CONSTRAINT chk_credential_type CHECK (
        credential_type IN ('P12_CERTIFICATE', 'SHARED_SECRET', 'OAUTH_CLIENT')
    ),
    CONSTRAINT chk_credential_status CHECK (
        credential_status IN ('ACTIVE', 'EXPIRED', 'REVOKED', 'PENDING')
    )
);

CREATE INDEX idx_cs_credentials_merchant ON cybersource_credentials(merchant_id);
CREATE INDEX idx_cs_credentials_org ON cybersource_credentials(cs_organization_id);
CREATE INDEX idx_cs_credentials_status ON cybersource_credentials(credential_status);
```

**What Goes in DB vs. Vault:**

| Data | This Table? | Vault? | Reasoning |
|---|---|---|---|
| Key ID / Serial Number | Yes | No | Non-sensitive identifier |
| P12 Certificate File | Reference only | **YES** (actual file) | Sensitive cryptographic material |
| P12 Password | **NO** | **YES** | Highly sensitive |
| Credential expiry date | Yes | No | For monitoring alerts |
| Credential status | Yes | No | For application logic |

**When This Table Gets Populated:**
- **NOT** during onboarding (boarding API doesn't return credentials)
- After onboarding, when an admin provisions credentials in Business Center
- Or via automated key management process (future)
- For initial implementation, our **partner-level P12 certificate** (in Vault) is used for all boarding calls

### 6.4 Table 3: cybersource_onboarding_audit

**Purpose:** Stores every API request and response for troubleshooting and compliance audit.

```sql
CREATE TABLE cybersource_onboarding_audit (
    id                      BIGSERIAL PRIMARY KEY,
    merchant_id             BIGINT NOT NULL,
    cs_organization_id      VARCHAR(25),

    -- API Call Information
    api_endpoint            VARCHAR(255) NOT NULL,
    api_method              VARCHAR(10) NOT NULL DEFAULT 'POST',
    request_type            VARCHAR(30) NOT NULL,

    -- Request/Response (sensitive fields masked before storage)
    request_payload         JSONB,
    response_payload        JSONB,

    -- Result
    http_status_code        SMALLINT,
    cs_status               VARCHAR(20),
    cs_registration_id      VARCHAR(64),

    -- Error Details
    error_message           TEXT,
    error_details           JSONB,

    -- Performance
    latency_ms              INTEGER,

    -- Timestamps
    created_date            TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_request_type CHECK (
        request_type IN ('MERCHANT_ORG_CREATE', 'TRANSACTING_ORG_CREATE', 'PRODUCT_ENABLE', 'STATUS_CHECK')
    ),
    CONSTRAINT chk_cs_status CHECK (
        cs_status IS NULL OR cs_status IN ('SUCCESS', 'PARTIAL', 'FAILURE', 'PROCESSING', 'INVALID_REQUEST')
    )
);

CREATE INDEX idx_cs_audit_merchant ON cybersource_onboarding_audit(merchant_id);
CREATE INDEX idx_cs_audit_status ON cybersource_onboarding_audit(cs_status);
CREATE INDEX idx_cs_audit_created ON cybersource_onboarding_audit(created_date);
CREATE INDEX idx_cs_audit_request_type ON cybersource_onboarding_audit(request_type);
```

### 6.5 Entity Relationship Diagram

```mermaid
erDiagram
    MERCHANT ||--o| CYBERSOURCE_MERCHANT : "has onboarding record"
    CYBERSOURCE_MERCHANT ||--o{ CYBERSOURCE_CREDENTIALS : "has credentials"
    CYBERSOURCE_MERCHANT ||--o{ CYBERSOURCE_ONBOARDING_AUDIT : "has audit records"

    CYBERSOURCE_MERCHANT {
        bigserial id PK
        bigint merchant_id UK
        varchar cs_merchant_org_id UK
        varchar cs_transacting_org_id UK
        varchar cs_portfolio_org_id
        varchar boarding_status
        varchar boarding_step
        varchar merchant_name
        char country
        jsonb products_enabled
        timestamp created_date
    }

    CYBERSOURCE_CREDENTIALS {
        bigserial id PK
        bigint merchant_id FK
        varchar cs_organization_id
        varchar credential_type
        varchar key_id
        text encrypted_value
        varchar credential_status
        timestamp expires_at
    }

    CYBERSOURCE_ONBOARDING_AUDIT {
        bigserial id PK
        bigint merchant_id
        varchar cs_organization_id
        varchar request_type
        jsonb request_payload
        jsonb response_payload
        smallint http_status_code
        varchar cs_status
        integer latency_ms
        timestamp created_date
    }
```

### 6.6 Keys, Constraints, and Sensitive Data Summary

| Table | Primary Key | Foreign Keys | Unique Constraints | Check Constraints |
|---|---|---|---|---|
| cybersource_merchant | id (BIGSERIAL) | None (merchant_id refs external table) | merchant_id, cs_merchant_org_id, cs_transacting_org_id, idempotency_key | boarding_status, boarding_step, organization_status, boarding_flow |
| cybersource_credentials | id (BIGSERIAL) | merchant_id → cybersource_merchant.merchant_id | None | credential_type, credential_status |
| cybersource_onboarding_audit | id (BIGSERIAL) | None (no FK — allows writes even if merchant insert fails) | None | request_type, cs_status |

**Sensitive Data Handling:**

| Data | Storage | Access Control |
|---|---|---|
| Business name, address | Plaintext in cybersource_merchant | Application-level access control |
| Contact phone, email | JSONB in cybersource_merchant | Masked in logs and audit payloads |
| P12 certificate file | Secrets Vault only (NOT in database) | Vault policy — Java service only |
| P12 password | Secrets Vault only (NOT in database) | Vault policy — Java service only |
| API request bodies | Masked JSONB in cybersource_onboarding_audit | PII fields redacted before storage |
| Tax ID / EIN | NOT stored in these tables | If needed, encrypt separately |

**Data Retention:**

| Table | Retention | Cleanup |
|---|---|---|
| cybersource_merchant | Indefinite | Soft delete via status |
| cybersource_credentials | Until expiry + 90 days | Automated cleanup job |
| cybersource_onboarding_audit | 7 years (financial compliance) | Partition by created_date |

---

## PHASE 7 — Authentication & Security

### 7.1 CyberSource Authentication Decision

| Method | Status | Our Decision |
|---|---|---|
| HTTP Signature (Shared Secret) | **DEPRECATED** — ends September 2026 | Do NOT use |
| JWT with P12 Certificate | **CURRENT** — required for new integrations | **USE THIS** |
| OAuth 2.0 | Available for specific use cases | Not needed for boarding |

### 7.2 How JWT Authentication Works (Per Request)

```mermaid
sequenceDiagram
    participant Java as Java Service
    participant SDK as CyberSource SDK
    participant Vault as Secrets Vault
    participant CS as CyberSource API

    Java->>Vault: Load P12 cert + password
    Vault-->>Java: Certificate loaded
    Java->>SDK: Configure SDK with P12 path + password
    Java->>SDK: Call createRegistration(requestBody)

    Note over SDK: SDK handles auth automatically
    SDK->>SDK: 1. Extract private key from P12
    SDK->>SDK: 2. Compute SHA-256 digest of body
    SDK->>SDK: 3. Build JWT claims (iat, exp, iss, jti, digest)
    SDK->>SDK: 4. Sign JWT with RS256
    SDK->>SDK: 5. Set Authorization: Bearer header

    SDK->>CS: POST /boarding/v1/registrations<br/>Authorization: Bearer eyJhbG...
    CS->>CS: Verify JWT signature
    CS->>CS: Verify body digest
    CS->>CS: Process boarding request
    CS-->>SDK: 200 OK — status: SUCCESS
    SDK-->>Java: Parsed response
```

**JWT Claims built by SDK:**

| Claim | Value | Purpose |
|---|---|---|
| `iat` | Current timestamp | Issued-at time |
| `exp` | Current + 2 minutes | Expiration (max 2 min) |
| `iss` | Our merchant/partner ID | Identifies who we are |
| `jti` | UUID v4 (unique per request) | Prevents replay attacks |
| `digest` | SHA-256 of request body | Ensures body integrity |
| `digestAlgorithm` | "SHA-256" | Algorithm used |

### 7.3 P12 Certificate Management

**What is a P12 file?**
A PKCS#12 (.p12) file containing: private key (for signing JWTs), public certificate (for CyberSource to verify), and certificate chain.

**How to get it:**
1. Log in to CyberSource Business Center (test: `ebc2test.cybersource.com`)
2. Navigate: Payment Configuration → Key Management
3. Click: + Generate Key
4. Select: **REST - Certificate** (NOT Shared Secret)
5. Click: Generate
6. **IMMEDIATELY** save: download .p12 file, copy password (shown ONCE), note Key ID / Serial Number

**Key Rotation Lifecycle:**

```mermaid
flowchart TD
    A["Day 0: Generate P12 cert"] --> B["Store cert + password in Vault"]
    B --> C["Configure SDK to read from Vault"]
    C --> D["Service uses cert for API calls"]
    D --> E{"Cert age > 10 months?"}
    E -->|No| D
    E -->|Yes| F["ALERT: Certificate expiring"]
    F --> G["Generate NEW P12 cert"]
    G --> H["Update Vault with new cert"]
    H --> I["Rolling restart services"]
    I --> J["Verify new cert works"]
    J --> K["Deactivate old cert in Business Center"]
```

| Day | Action |
|---|---|
| Day 0 | Generate P12 cert, store in Vault |
| Day 300 | ALERT: Certificate expires in 65 days |
| Day 330 | ALERT: Certificate expires in 35 days |
| Day 335 | Generate NEW P12 cert (old still valid) |
| Day 336 | Update Vault with new cert |
| Day 337 | Rolling restart services to pick up new cert |
| Day 340 | Verify new cert works via test API call |
| Day 345 | Deactivate old cert in Business Center |
| Day 365 | Old cert expires (already replaced) |

### 7.4 Secret Storage — What Goes Where

| Secret | Storage Location | Why |
|---|---|---|
| P12 certificate file | **Secrets Vault** | Cryptographic material — never in code/config/DB |
| P12 password | **Secrets Vault** | Highly sensitive — decrypts private key |
| Key ID / Serial Number | Secrets Vault or app config | Less sensitive, but keep with cert |
| Partner/Merchant ID | Application config (env var) | Non-sensitive identifier |
| Portfolio Org ID | Application config (env var) | Non-sensitive identifier |
| CyberSource base URL | Application config | Environment-specific |

**What should NEVER be stored in code, config files, or environment variables:**
- P12 certificate file
- P12 password
- Any shared secrets

### 7.5 Encryption Requirements

| Data | Encryption | Method |
|---|---|---|
| Data in transit to CyberSource | TLS 1.2+ | HTTPS (mandatory) |
| Request/response payloads | MLE (Message-Level Encryption) | Required by Sept 2026; SDK handles it |
| Data at rest in PostgreSQL | Database-level encryption | Managed PostgreSQL encryption |
| Sensitive fields in cybersource_credentials | Application-level AES-256 | Encrypt before INSERT |
| P12 cert in Vault | Vault's encryption | Transparent |

### 7.6 PCI Compliance Considerations

| Concern | Our Approach | PCI Impact |
|---|---|---|
| Card data capture | NOT in scope for onboarding | Onboarding has **no PCI scope** |
| Merchant PII | Stored with access controls | Privacy-sensitive, not PCI-regulated |
| CyberSource credentials | Vault + encrypted DB fields | Must be protected per CyberSource agreement |
| Network access | Outbound HTTPS only to CyberSource | Firewall rules restrict egress |

Since we are NOT handling card data during onboarding, PCI DSS does not directly apply. However, we follow PCI best practices for credential management because the same infrastructure will later handle payment processing.

### 7.7 Environment Separation

| Config | Sandbox | Production |
|---|---|---|
| Base URL | `apitest.cybersource.com` | `api.cybersource.com` |
| Business Center | `ebc2test.cybersource.com` | `ebc2.cybersource.com` |
| P12 Certificate | Separate cert | Separate cert |
| Vault Path | `secret/cybersource/sandbox/*` | `secret/cybersource/production/*` |

**CRITICAL:** Sandbox and production credentials must NEVER be mixed.

---

## PHASE 8 — Error Handling & Resiliency

### 8.1 Error Classification

**Retryable Errors (automatic retry with backoff):**

| Error | HTTP Status | CS Status | Action |
|---|---|---|---|
| Bad Gateway | 502 | — | Retry with exponential backoff |
| Service Unavailable | 503 | — | Retry with exponential backoff |
| Gateway Timeout | 504 | — | Retry with exponential backoff |
| Connection Timeout | — | — | Retry with exponential backoff |
| Server Error | 200 | SERVER_ERROR | Retry with exponential backoff |
| Async Processing | 200 | PROCESSING | Poll for completion (not immediate retry) |

**Non-Retryable Errors (fix and retry manually):**

| Error | HTTP Status | CS Status | Action |
|---|---|---|---|
| Bad Request | 400 | INVALID_REQUEST | Fix request data |
| Auth Failed | 401 | — | Check/rotate P12 certificate |
| Forbidden | 403 | — | Check permissions/org hierarchy |
| Duplicate Org | 200 | FAILURE (DUPLICATE) | Org already exists |
| Invalid Data | 200 | FAILURE (INVALID_DATA) | Fix specific field |

### 8.2 Retry Strategy

```
Strategy: Exponential backoff with jitter

Attempt 1: wait 1 second  + random(0–500ms)
Attempt 2: wait 2 seconds + random(0–500ms)
Attempt 3: wait 4 seconds + random(0–500ms)
Attempt 4: wait 8 seconds + random(0–500ms)

Maximum attempts: 4
Total max wait: ~15.5 seconds + call times

After 4 failed attempts:
  → Mark boarding_status = FAILURE
  → Log error with full context
  → Return error to caller
  → Alert operations team
```

**Why jitter?** Prevents "thundering herd" — if CyberSource recovers from an outage, all retrying clients would hit it simultaneously without jitter.

### 8.3 Timeout Strategy

| Operation | Timeout | Rationale |
|---|---|---|
| HTTP connection timeout | 5 seconds | Detect unreachable CyberSource quickly |
| HTTP read timeout | 30 seconds | Boarding API may be slower than payment APIs |
| Overall onboarding flow | 120 seconds | Two API calls + retries must complete |
| Node → Java timeout | 90 seconds | Must be less than Node's client-facing timeout |
| UI → Node timeout | 120 seconds | User-facing — show loading state |

**Cascade rule:** Each layer's timeout must be GREATER than the layer it calls.

### 8.4 Circuit Breaker

```mermaid
stateDiagram-v2
    [*] --> CLOSED: Normal operation
    CLOSED --> OPEN: 5 consecutive failures
    OPEN --> HALF_OPEN: After 30 seconds
    HALF_OPEN --> CLOSED: 1 successful request
    HALF_OPEN --> OPEN: 1 failed request
```

| State | Behavior | Duration |
|---|---|---|
| CLOSED | All requests pass through to CyberSource | Until 5 consecutive failures |
| OPEN | All requests immediately fail with 503 | 30 seconds |
| HALF_OPEN | One test request allowed through | Until success or failure |

### 8.5 Audit Logging

**Structured log format:**
```json
{
  "timestamp": "2026-07-08T10:30:00.123Z",
  "level": "INFO",
  "service": "cybersource-onboarding",
  "event": "cybersource.boarding.merchant_org_created",
  "merchantId": 1001,
  "csOrgId": "abc_utilities_001",
  "csRegistrationId": "1695804001",
  "csStatus": "SUCCESS",
  "latencyMs": 1234,
  "boardingStep": "MERCHANT_ORG_CREATED"
}
```

**What NEVER appears in logs:** P12 password, full phone numbers, full email addresses, Tax IDs, unmasked PII.

### 8.6 Failure Recovery

**Scenario 1: Merchant Org created, Transacting Org fails**
- State: `boarding_step = MERCHANT_ORG_CREATED, boarding_status = PARTIAL`
- Recovery: Skip Merchant Org creation, build Transacting Org request with existing Merchant Org ID as parent, call CyberSource for Transacting Org only

**Scenario 2: Timeout during Merchant Org creation (unknown state)**
- State: `boarding_step = NOT_STARTED, boarding_status = PROCESSING`
- Recovery: Poll `GET /boarding/v1/registrations/{registrationId}` every 30 seconds, max 10 attempts

**Scenario 3: Products partially failed**
- State: `boarding_step = TRANSACTING_ORG_CREATED, boarding_status = PARTIAL`
- Recovery: Failed products stored in `products_failed` column; retry via PECS API (future enhancement)

### 8.7 Duplicate Merchant Handling — Three Layers

| Layer | Mechanism | How It Works |
|---|---|---|
| Layer 1 | Idempotency key | Client sends unique key; if seen before, return cached result |
| Layer 2 | DB unique constraint | `merchant_id` is UNIQUE in cybersource_merchant |
| Layer 3 | CyberSource rejection | CyberSource rejects duplicate org IDs with FAILURE/DUPLICATE |

### 8.8 Partial Onboarding Recovery — Decision Table

| Current Status | Current Step | Action on Retry |
|---|---|---|
| PENDING | NOT_STARTED | Retry from beginning (both org calls) |
| PROCESSING | NOT_STARTED | Poll CyberSource for status first |
| PROCESSING | MERCHANT_ORG_CREATED | Poll for Transacting Org status |
| PARTIAL | MERCHANT_ORG_CREATED | Create Transacting Org only |
| PARTIAL | TRANSACTING_ORG_CREATED | Retry failed products (future: PECS) |
| FAILURE | NOT_STARTED | Retry from beginning |
| SUCCESS | COMPLETE | Return existing record |

### 8.9 Error Handling Decision Table

| CS Response | HTTP | CS Status | Retryable? | Our Action | Our HTTP Response |
|---|---|---|---|---|---|
| Org created | 200 | SUCCESS | N/A | Persist, proceed | 201 Created |
| Org created, products failed | 200 | PARTIAL | Products only | Persist, mark PARTIAL | 201 Created (PARTIAL) |
| Org creation failed | 200 | FAILURE | No | Persist error | 422 Unprocessable |
| Async processing | 200 | PROCESSING | Poll | Schedule poll | 202 Accepted |
| Validation error | 400 | INVALID_REQUEST | No | Log, return details | 400 Bad Request |
| Auth failed | 401 | — | No | Alert ops | 500 Internal Error |
| Server error | 500 | — | Yes | Retry with backoff | 502 if exhausted |
| Bad gateway | 502 | — | Yes | Retry with backoff | 502 if exhausted |
| Timeout | — | — | Yes | Retry with backoff | 504 if exhausted |

---

## PHASE 9 — CyberSource Validation Strategy

### 9.1 Purpose

Before writing production code, we must validate the CyberSource Boarding API using sandbox credentials and test data. This POC answers Sriram's key question: **"Can we execute the actual CyberSource onboarding APIs using sandbox credentials and dummy data?"**

### 9.2 Sandbox Setup Steps

**Step 1: Create CyberSource Sandbox Account**
- Go to: `https://developer.cybersource.com/hello-world/sandbox.html`
- Sign up for a sandbox account
- Note the Merchant ID / Partner ID assigned

**Step 2: Generate P12 Certificate**
- Log in to: `https://ebc2test.cybersource.com`
- Navigate: Payment Configuration → Key Management
- Click: + Generate Key → Select: REST - Certificate
- Download .p12 file, copy password (shown ONCE), note Key ID

**Step 3: Get Portfolio Org ID**
- In Business Center: Account Management → Organizations
- Note the top-level org ID (Portfolio)

**Step 4: Install CyberSource Java SDK**
```xml
<dependency>
    <groupId>com.cybersource</groupId>
    <artifactId>cybersource-rest-client-java</artifactId>
    <version>LATEST</version>
</dependency>
```

**Step 5: Configure SDK**
```properties
cybersource.merchantId = <sandbox_merchant_id>
cybersource.authenticationType = JWT
cybersource.keyId = <serial_number>
cybersource.p12FilePath = /path/to/sandbox-cert.p12
cybersource.p12Password = <password>
cybersource.runEnvironment = apitest.cybersource.com
```

### 9.3 Required Credentials Checklist

| Credential | How to Get | Status |
|---|---|---|
| Sandbox Merchant ID | CyberSource sandbox signup | ☐ Not yet obtained |
| P12 Certificate (.p12) | Business Center → Key Management | ☐ Not yet obtained |
| P12 Password | Shown once during generation | ☐ Not yet obtained |
| Key ID / Serial Number | Business Center → Key Management | ☐ Not yet obtained |
| Portfolio Org ID | Business Center → Account Management | ☐ Not yet obtained |

### 9.4 Test Data — Merchant Org

```json
{
  "registrationInformation": {
    "boardingFlow": "ENTERPRISE"
  },
  "organizationInformation": {
    "organizationId": "test_merchant_001",
    "parentOrganizationId": "<YOUR_PORTFOLIO_ORG_ID>",
    "type": "MERCHANT",
    "configurable": true,
    "status": "LIVE",
    "businessInformation": {
      "name": "Test Merchant POC",
      "websiteUrl": "https://www.testmerchant.com",
      "phoneNumber": "2125551234",
      "timeZone": "America/New_York",
      "merchantCategoryCode": "5999",
      "address": {
        "country": "US",
        "address1": "123 Test Street",
        "locality": "New York",
        "administrativeArea": "NY",
        "postalCode": "10001"
      },
      "businessContact": {
        "firstName": "Test",
        "lastName": "User",
        "phoneNumber": "2125551234",
        "email": "test@example.com"
      },
      "technicalContact": {
        "firstName": "Tech",
        "lastName": "User",
        "phoneNumber": "2125555678",
        "email": "tech@example.com"
      }
    }
  }
}
```

### 9.5 Test Data — Transacting Org

```json
{
  "registrationInformation": {
    "boardingFlow": "ENTERPRISE"
  },
  "organizationInformation": {
    "organizationId": "test_merchant_001_txn",
    "parentOrganizationId": "test_merchant_001",
    "type": "TRANSACTING",
    "configurable": true,
    "status": "LIVE",
    "businessInformation": {
      "name": "Test Merchant POC - Transactions",
      "websiteUrl": "https://www.testmerchant.com",
      "phoneNumber": "2125551234",
      "timeZone": "America/New_York",
      "merchantCategoryCode": "5999",
      "address": {
        "country": "US",
        "address1": "123 Test Street",
        "locality": "New York",
        "administrativeArea": "NY",
        "postalCode": "10001"
      },
      "businessContact": {
        "firstName": "Test",
        "lastName": "User",
        "phoneNumber": "2125551234",
        "email": "test@example.com"
      }
    }
  },
  "productInformation": {
    "selectedProducts": {
      "payments": {
        "unifiedCheckout": {
          "subscriptionInformation": { "enabled": "true" }
        },
        "reporting": {
          "subscriptionInformation": { "enabled": "true" }
        }
      }
    }
  }
}
```

### 9.6 POC Execution Flow

```
Step 1: Verify Authentication
  API: GET /reporting/v3/report-definitions
  Expected: 200 OK
  Purpose: Confirm P12 cert and SDK config work

Step 2: Create Merchant Organization
  API: POST /boarding/v1/registrations (type=MERCHANT)
  Expected: 200 OK, status=SUCCESS
  Capture: registration ID, organization ID

Step 3: Create Transacting Organization
  API: POST /boarding/v1/registrations (type=TRANSACTING, parent=test_merchant_001)
  Expected: 200 OK, status=SUCCESS
  Capture: registration ID, organization ID

Step 4: Verify Hierarchy
  Verify in Business Center: Portfolio → test_merchant_001 → test_merchant_001_txn

Step 5: Test Error Scenarios
  5a. Duplicate org ID → Expected: FAILURE with DUPLICATE
  5b. Missing required field → Expected: 400 INVALID_REQUEST
  5c. Invalid parent org → Expected: FAILURE

Step 6: Capture Real Responses
  Save ALL actual JSON responses — these become source of truth
```

### 9.7 Success Criteria

| # | Criterion | Status |
|---|---|---|
| SC1 | SDK authentication works (GET returns 200) | ☐ |
| SC2 | Merchant Org creation succeeds | ☐ |
| SC3 | Transacting Org creation succeeds | ☐ |
| SC4 | Products enabled successfully | ☐ |
| SC5 | Hierarchy correct in Business Center | ☐ |
| SC6 | Duplicate org returns FAILURE/DUPLICATE | ☐ |
| SC7 | Missing field returns 400 | ☐ |
| SC8 | Real response JSONs captured | ☐ |
| SC9 | Confirmed: boarding API does NOT return credentials | ☐ |
| SC10 | All findings documented | ☐ |

### 9.8 Risk: Sandbox Limitations

If sandbox doesn't support boarding:
1. Contact CyberSource support for partner sandbox access
2. Escalate to management for partner enrollment if needed
3. Request test templates if product enablement requires them
4. Board orgs only, enable products manually as fallback

---

## PHASE 10 — Open Questions for CyberSource

### 10.1 Merchant Hierarchy (Q1–Q6)

| # | Question | Why We Need It |
|---|---|---|
| Q1 | What is our Portfolio Organization ID in sandbox? | Required as `parentOrganizationId` for Merchant Org |
| Q2 | Can we create multiple Merchant Orgs under one Portfolio? | Confirms multi-merchant architecture |
| Q3 | Can we create multiple Transacting Orgs under one Merchant Org? | For multi-channel merchants |
| Q4 | Is there a limit on orgs we can create in sandbox? | Prevent hitting limits during testing |
| Q5 | Can we delete or deactivate test organizations? | Cleanup after testing |
| Q6 | What happens if Transacting Org is created before Merchant Org? | Edge case error handling |

### 10.2 Credentials & Authentication (Q7–Q12)

| # | Question | Why We Need It |
|---|---|---|
| Q7 | Does the boarding API return any credentials after org creation? | Confirms credentials NOT returned |
| Q8 | How are per-merchant API credentials provisioned after onboarding? | Credential management design |
| Q9 | Can our partner-level P12 cert make calls on behalf of child orgs? | Determines if per-merchant certs needed |
| Q10 | What is the `v-c-merchant-id` header value for boarding calls? | Critical for correct API construction |
| Q11 | Is there a Key Management API for programmatic credential creation? | Automated credential provisioning |
| Q12 | What is P12 certificate expiry period (sandbox vs production)? | Rotation planning |

### 10.3 API Behavior (Q13–Q18)

| # | Question | Why We Need It |
|---|---|---|
| Q13 | What is the typical response time for the boarding API? | Timeout configuration |
| Q14 | Does the boarding API ever return PROCESSING (async)? | Polling requirement |
| Q15 | Can we get a sample of the exact response format? | Response parser validation |
| Q16 | If Merchant Org succeeds and Transacting Org fails, can we retry just the second? | Partial recovery confirmation |
| Q17 | Is there an API to check if an org ID already exists? | Duplicate detection |
| Q18 | What rate limits apply to the boarding API? | Throttling configuration |

### 10.4 Sandbox Limitations (Q19–Q22)

| # | Question | Why We Need It |
|---|---|---|
| Q19 | Does sandbox support POST /boarding/v1/registrations? | Must confirm before POC |
| Q20 | Any features that work in production but NOT in sandbox? | Avoid building untestable features |
| Q21 | Is sandbox data persistent or periodically wiped? | Test data management |
| Q22 | Can we use dummy/test data for all fields? | Need to know if CyberSource validates against real records |

### 10.5 Status & Configuration (Q23–Q29)

| # | Question | Why We Need It |
|---|---|---|
| Q23 | Is there a GET API to check boarding registration status? | Polling for PROCESSING status |
| Q24 | Does CyberSource send webhooks for boarding status changes? | Push vs pull notifications |
| Q25 | Full list of possible boarding status values and sub-statuses? | Complete error handling |
| Q26 | What products can be enabled inline vs. requiring separate PECS calls? | Boarding flow design |
| Q27 | Does product enablement require templates? | Template provisioning |
| Q28 | Minimum products needed for a merchant to process payments? | Default product set |
| Q29 | Can products be enabled/disabled after initial boarding? | Future product management |

### 10.6 Webhooks & Error Scenarios (Q30–Q35)

| # | Question | Why We Need It |
|---|---|---|
| Q30 | Are there webhooks for onboarding events? | Async notification design |
| Q31 | If webhooks exist, what is the payload format? | Webhook handler implementation |
| Q32 | What happens when same org ID is sent twice? | Duplicate handling behavior |
| Q33 | What happens when parent org ID doesn't exist? | Error handling |
| Q34 | Most common boarding failures and solutions? | Proactive error handling |
| Q35 | Can a partially-created org be recovered? | Partial failure recovery |

### 10.7 Future Payment Integration (Q36–Q38)

| # | Question | Why We Need It |
|---|---|---|
| Q36 | After onboarding, what's needed before processing payments? | Post-onboarding setup |
| Q37 | Is Transacting Org ID used as v-c-merchant-id for payments? | Payment routing design |
| Q38 | Do we need separate processor configs per transacting org? | Processor setup requirements |

### 10.8 Questions Prioritized by Urgency

| Priority | Questions | Reason |
|---|---|---|
| **P0 — Blocks POC** | Q1, Q19, Q22 | Cannot start POC without answers |
| **P1 — Blocks Design** | Q7, Q8, Q9, Q10, Q14, Q15, Q16 | Design decisions depend on answers |
| **P2 — Blocks Implementation** | Q13, Q17, Q18, Q23, Q26, Q27, Q28 | Implementation details depend on answers |
| **P3 — Future Phase** | Q24, Q29, Q30, Q31, Q36, Q37, Q38 | Payment processing phase |
| **P4 — Nice to Have** | Q2–Q6, Q11, Q12, Q20, Q21, Q25, Q32–Q35 | Helpful but discoverable during testing |

---

## PHASE 11 — Architecture Review Readiness

### 11.1 Executive Summary for ARB

**What:** CyberSource Merchant Onboarding via Boarding Registration Service (BRS) API.

**Architecture:** `UI → Node (API Gateway) → Java (Onboarding Service) → CyberSource → PostgreSQL`

**Key decisions:** Two-step org creation, JWT with P12, ENTERPRISE boarding flow, Java owns all CyberSource logic.

**Scope:** Onboarding only. Payment processing is future scope.

**Critical next step:** Sandbox POC (Phase 9) — design is based on documentation, not validated against live APIs.

### 11.2 Design Assumptions

| # | Assumption | Risk if Wrong | Validation |
|---|---|---|---|
| A1 | Sandbox supports Boarding API | Cannot test | POC execution |
| A2 | Two API calls required (Merchant + Transacting) | Over-engineering | POC execution |
| A3 | Boarding API does NOT return credentials | Table design wrong | POC — inspect response |
| A4 | Org IDs chosen by us, not auto-generated | ID strategy unnecessary | POC execution |
| A5 | Products can be enabled inline during boarding | May need PECS calls | POC execution |
| A6 | Partner-level P12 cert works for boarding | May need per-org certs | POC + CS confirmation |
| A7 | ENTERPRISE flow doesn't require templates | May need CS setup | POC execution |
| A8 | parentOrganizationId for Merchant Org = Portfolio ID | Hierarchy error | POC execution |
| A9 | Response format matches documentation | Parser may break | POC — capture real responses |
| A10 | Sandbox and production behavior identical | Go-live issues | CS confirmation |

### 11.3 Risks

| # | Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|---|
| R1 | Sandbox doesn't support boarding | Cannot validate design | Medium | Contact CS for partner access |
| R2 | Response format differs from docs | Parser fails | Medium | POC captures actual responses |
| R3 | Per-merchant credentials required | Complexity increase | Low | Test partner-level auth in POC |
| R4 | Products require templates | Enablement fails | Medium | Test in sandbox; PECS fallback |
| R5 | Rate limits on boarding API | Bulk boarding throttled | Low | Queue-based boarding |
| R6 | P12 cert expiry in production | 401 on all calls | Medium | Monitoring at 60/30/7 days |
| R7 | Partial onboarding → unusable merchant | Manual intervention | High | boarding_step tracking + retry |
| R8 | HTTP Sig deprecation (Sept 2026) | Must migrate | N/A (mitigated) | JWT from day one |
| R9 | Design based on docs, not API testing | Undocumented requirements | High | POC is immediate next step |

### 11.4 Dependencies

| # | Dependency | Status | Impact if Delayed |
|---|---|---|---|
| D1 | CyberSource sandbox account | ☐ Not started | Blocks all POC work |
| D2 | P12 certificate | ☐ Not started | Blocks all API calls |
| D3 | Portfolio Org ID | ☐ Not started | Blocks Merchant Org creation |
| D4 | Java CyberSource SDK | ✅ Available | None |
| D5 | PostgreSQL (dev) | ☐ To be confirmed | Blocks persistence |
| D6 | Vault access (dev) | ☐ To be confirmed | Blocks cert storage |
| D7 | Node integration point | ☐ To be discussed | Blocks E2E testing |
| D8 | CyberSource technical contact | ☐ Not established | Blocks question resolution |

### 11.5 Tradeoffs

| Decision | Option A | Option B | Chosen | Rationale |
|---|---|---|---|---|
| Boarding flow | ENTERPRISE | SMB | ENTERPRISE | Full control; no template dependency |
| Authentication | HTTP Signature | JWT with P12 | JWT | HTTP Sig deprecated Sept 2026 |
| Org ID generation | Auto by CyberSource | Generated by us | By us | Readable, meaningful for debugging |
| Product enablement | Inline during boarding | Separate PECS calls | Inline (PECS as fallback) | Simpler flow |
| Credential storage | All in DB | Hybrid (DB + Vault) | Hybrid | Secrets must be in Vault |
| Error handling | Simple fail/success | Full state machine | State machine | Orgs cannot be deleted |
| API style | Synchronous | Asynchronous | Sync (async fallback) | Most boardings are fast |

### 11.6 Recommendations

| # | Recommendation | Priority |
|---|---|---|
| REC1 | Execute sandbox POC BEFORE writing production code | **Critical** |
| REC2 | Capture actual CyberSource responses during POC | **Critical** |
| REC3 | Schedule call with CyberSource technical support | **High** |
| REC4 | Expand request payload (address, contacts, phone, email) | **High** |
| REC5 | Remove JWT token / secret key from cybersource_credentials | **High** |
| REC6 | Implement idempotency before production | **High** |
| REC7 | Use partner-level cert initially; per-merchant certs later | Medium |
| REC8 | Implement circuit breaker | Medium |
| REC9 | Build retry endpoint for partial onboarding | Medium |
| REC10 | Monitor P12 certificate expiry | Medium |

### 11.7 Questions Sriram Is Likely to Ask

| # | Question | Answer |
|---|---|---|
| 1 | "What is the exact role of Node vs Java?" | Node = API gateway (validates, routes). Java = onboarding engine (builds payloads, authenticates, calls CS, persists). All CyberSource logic lives in Java. |
| 2 | "Does Java make one API call or two?" | Two. First creates Merchant Org, second creates Transacting Org under it. Same endpoint, different `type` field. |
| 3 | "What credentials does CyberSource return?" | Boarding API returns: registration ID, org ID, status, package ID. It does NOT return API keys, secrets, JWT tokens, or certificates. |
| 4 | "Have you tested with the actual API?" | Not yet. POC (Phase 9) is the immediate next step. Design is based on documentation. |
| 5 | "What if first call succeeds but second fails?" | `boarding_step` tracks this. State = `MERCHANT_ORG_CREATED, PARTIAL`. On retry, skip first call, only attempt Transacting Org. |
| 6 | "How is auth handled?" | JWT with P12 certificate. SDK handles JWT construction. P12 cert stored in Vault. |
| 7 | "Why three database tables?" | `cybersource_merchant` = org details. `cybersource_credentials` = payment creds (future). `cybersource_onboarding_audit` = API audit trail. |
| 8 | "How do we prevent duplicates?" | Three layers: idempotency key, DB UNIQUE constraint, CyberSource duplicate rejection. |
| 9 | "What if CyberSource is down?" | Circuit breaker opens after 5 failures → 503 to client → test after 30s → resume if success. |
| 10 | "Is this ready for payments?" | Onboarding stores Transacting Org ID and products — the prerequisites. Actual payment flow is future scope. |
| 11 | "Key risks?" | (1) Sandbox validation not done. (2) Credential assumptions corrected. (3) Partial onboarding now handled with boarding_step. |
| 12 | "What should I approve next?" | Sandbox POC execution — validate two-step boarding with dummy data before coding. |

### 11.8 Evidence Required from API Testing

| Area | What to Confirm | How |
|---|---|---|
| Response format | Exact JSON structure | Capture actual POC responses |
| Required fields | Which are truly mandatory | Test minimal payloads |
| Org ID behavior | Are chosen IDs always accepted | Test various formats |
| Product enablement | Can products be enabled inline | Test with productInformation |
| Error messages | Exact error codes/messages | Test error scenarios |
| Authentication | Partner cert works for boarding | Make boarding call |
| Sandbox limits | Any boarding restrictions | Execute full flow |

---

## PHASE 12 — Final Deliverable Summary

### 12.1 Document Map

| Section | Content | Primary Audience |
|---|---|---|
| Executive Summary | Business context, scope, key decisions | Engineering Managers |
| Phase 1 | CyberSource concepts, org hierarchy, what's returned | New Developers, Interns |
| Phase 2 | Strengths, weaknesses, gaps in current design | Architects, Senior Engineers |
| Phase 3 | System context, component, deployment, integration diagrams | Architects, DevOps |
| Phase 4 | 10-step flow, sequence diagrams, state machine | All Engineers |
| Phase 5 | API contracts, validation, error codes | Frontend + Backend Engineers |
| Phase 6 | Table schemas, constraints, sensitive data handling | Backend Engineers, DBAs |
| Phase 7 | JWT, P12, Vault, encryption, PCI | Security Team, Architects |
| Phase 8 | Retry, timeout, circuit breaker, recovery | Backend Engineers |
| Phase 9 | Sandbox POC plan, test data, success criteria | QA, Developers |
| Phase 10 | 38 questions for CyberSource | Technical Leads |
| Phase 11 | Assumptions, risks, dependencies, tradeoffs | Engineering Managers |
| Phase 12 | Summary, roadmap, recommendations | All |

### 12.2 Architecture Summary

```
┌────────────────────────────────────────────────────────────────────┐
│                   MERCHANT ONBOARDING SYSTEM                        │
│                                                                     │
│  ┌───────────┐    ┌───────────────┐    ┌─────────────────────────┐│
│  │ Existing  │    │  Node API     │    │  Java Onboarding        ││
│  │ UI        │───>│  Layer        │───>│  Service                ││
│  │           │    │               │    │                         ││
│  │ Merchant  │    │ • Validates   │    │ • Builds CS requests    ││
│  │ Form      │    │ • Routes      │    │ • Authenticates (JWT)   ││
│  │           │    │ • Maps models │    │ • Calls boarding API    ││
│  └───────────┘    └───────────────┘    │ • Parses responses     ││
│                                         │ • Persists data        ││
│                                         │ • Handles errors       ││
│                                         └──────────┬──────────────┘│
│                                                     │              │
│                              ┌──────────────────────┼─────────┐   │
│                              │                      │         │   │
│                              ▼                      ▼         ▼   │
│                     ┌──────────────┐      ┌────────┐  ┌──────┐  │
│                     │ CyberSource  │      │PostgreSQL│  │Vault │  │
│                     │ Boarding API │      │        │  │      │  │
│                     └──────────────┘      └────────┘  └──────┘  │
└────────────────────────────────────────────────────────────────────┘
```

### 12.3 Component Summary

| Component | Technology | Purpose |
|---|---|---|
| UI | Existing web app | Merchant data entry |
| Node API | Node.js (existing) | API gateway, validation, routing |
| Java Service | Java/Spring Boot (new) | CyberSource integration, business logic |
| CyberSource SDK | cybersource-rest-client-java | Authentication, API calls |
| PostgreSQL | Managed PostgreSQL | Merchant data, audit records |
| Secrets Vault | HashiCorp Vault / AWS SM | P12 certificate, passwords |

### 12.4 Java Component Summary

| Component | Class | Key Methods |
|---|---|---|
| Controller | CyberSourceOnboardingController | `onboardMerchant()`, `getMerchant()`, `getStatus()` |
| Service | CyberSourceOnboardingService | `onboardMerchant()`, `createMerchantOrg()`, `createTransactingOrg()` |
| Mapper | BoardingRequestMapper | `toMerchantOrgRequest()`, `toTransactingOrgRequest()`, `toResponse()` |
| Client | CyberSourceClient | `createRegistration()`, `getRegistration()` |
| Repository | CyberSourceMerchantRepository | `save()`, `findByMerchantId()`, `findByIdempotencyKey()` |
| Repository | CyberSourceAuditRepository | `save()`, `findByMerchantId()` |
| Repository | CyberSourceCredentialRepository | `save()`, `findByMerchantId()` |

### 12.5 Database Summary

| Table | Purpose | Key Columns |
|---|---|---|
| cybersource_merchant | Onboarding records | merchant_id, cs_merchant_org_id, cs_transacting_org_id, boarding_status, boarding_step |
| cybersource_credentials | Payment credentials (future) | merchant_id, credential_type, key_id, encrypted_value |
| cybersource_onboarding_audit | API audit trail | merchant_id, request_type, request_payload, response_payload, cs_status |

### 12.6 API Summary

| Method | Endpoint | Layer | Purpose |
|---|---|---|---|
| POST | `/v2/us/cybersource/onboard` | Node | UI-facing onboard |
| GET | `/v2/us/cybersource/onboard/{merchantId}` | Node | UI-facing details |
| GET | `/v2/us/cybersource/onboard/status/{merchantId}` | Node | UI-facing status |
| POST | `/api/cybersource/onboard` | Java | Internal onboard |
| GET | `/api/cybersource/onboard/{merchantId}` | Java | Internal details |
| GET | `/api/cybersource/onboard/status/{merchantId}` | Java | Internal status |

### 12.7 Implementation Roadmap

```mermaid
gantt
    title CyberSource Merchant Onboarding — Implementation Roadmap
    dateFormat  YYYY-MM-DD

    section Phase 0 — Validation
    Obtain sandbox credentials          :p0a, 2026-07-09, 3d
    Execute sandbox POC                 :p0b, after p0a, 5d
    Update design with findings         :p0c, after p0b, 2d
    Present findings to Sriram          :milestone, after p0c, 0d

    section Phase 1 — Foundation
    Database schema migration           :p1a, after p0c, 2d
    CyberSource SDK integration         :p1b, after p0c, 3d
    Vault integration for P12           :p1c, after p0c, 2d

    section Phase 2 — Core Onboarding
    Java Controller + Service           :p2a, after p1b, 5d
    Boarding Request Mapper             :p2b, after p1b, 3d
    CyberSource Client (retry + CB)     :p2c, after p1b, 4d
    Response Parser + Persistence       :p2d, after p2a, 3d

    section Phase 3 — Integration
    Node API integration                :p3a, after p2d, 3d
    End-to-end testing (sandbox)        :p3b, after p3a, 3d
    Error handling + edge cases         :p3c, after p3b, 3d

    section Phase 4 — Review
    Code review                         :p4a, after p3c, 2d
    Demo to Sriram                      :milestone, after p4a, 0d
```

### 12.8 Final Recommendations

**Immediate Actions (This Week):**
1. Obtain CyberSource sandbox credentials
2. Execute POC (Phase 9) to validate assumptions
3. Schedule call with CyberSource for open questions (Phase 10)

**Before Implementation:**
4. Update this document with actual API response formats
5. Get ARB approval on final architecture
6. Confirm database and Vault access with platform team

**During Implementation:**
7. Build in order: SDK config → Client → Mapper → Service → Controller
8. Write unit tests alongside (especially mapper and response parser)
9. Integration test against sandbox after each component

**Before Production:**
10. Full end-to-end sandbox test
11. Separate production P12 certificate
12. Production Vault configuration
13. Monitoring and alerting setup
14. Demo to Sriram and team

### 12.9 Conclusion

This document presents a production-ready architecture for CyberSource Merchant Onboarding that:

1. **Addresses Sriram's feedback:** Clear Node/Java separation, Java handles all CyberSource logic, persistence designed, credential handling corrected, open questions documented.

2. **Corrects the original design:** Two-step org creation explicit, credential assumptions corrected (boarding API does not return keys), input fields expanded, error handling covers partial failure recovery.

3. **Is ready for validation:** POC plan (Phase 9) provides a concrete path to validate every assumption.

4. **Accommodates future payments:** Transacting Org IDs and product configuration stored for use by future payment services.

**The single most important next step: Execute the sandbox POC (Phase 9) to validate the design before writing production code.**

---

*Document prepared by Ramamurari A | Reviewed by Sriram | Date: 2026-07-08*

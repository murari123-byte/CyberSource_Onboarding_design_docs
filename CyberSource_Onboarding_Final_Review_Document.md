# CyberSource Merchant Onboarding — Architecture & Design Document

## Section 1 — Executive Summary

**Business Objective:** Enable programmatic merchant onboarding into CyberSource so that approved merchants can accept payments without manual intervention in the CyberSource Business Center.

**Why CyberSource Onboarding:** CyberSource (Visa) provides the Boarding Registration Service (BRS) API that allows partners to programmatically create merchant organizations and enable payment products. This integration automates what would otherwise be a manual, error-prone process.

**Business Flow:** A merchant first completes registration and data collection, then goes through Persona and KYB verification. Once the merchant is `APPROVED`, CyberSource onboarding begins.

**Expected Outcome:** A Java-based onboarding service that accepts approved merchant data from the Node API layer, creates the required organizations in CyberSource, persists the results in the Java service database, and makes the merchant ready for future payment processing.

## Section 2 — Scope

### In Scope

- CyberSource Merchant Onboarding via boarding API
- Merchant Organization + Transacting Organization creation
- Internal REST APIs (Node → Java)
- Request validation, payload mapping, response parsing
- JWT authentication with P12 certificate
- Persistence (merchant data, credentials metadata, audit trail)
- Onboarding state lifecycle management
- Error handling, retry, circuit breaker
- Sandbox validation strategy
- Audit logging

## Section 3 — High-Level Architecture

```
                          ┌──────────────────┐
                          │  Merchant Portal │
                          │  (Data Collection)│
                          └────────┬─────────┘
                                   │
                                   ▼
                          ┌──────────────────┐
                          │     Persona      │
                          └────────┬─────────┘
                                   │
                                   ▼
                          ┌──────────────────┐
                          │       KYB        │
                          └────────┬─────────┘
                                   │
                             MERCHANT APPROVED
                                   │
                                   ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                       CYBERSOURCE ONBOARDING                              │
│                                                                           │
│   ┌──────────────────┐         ┌───────────────────────────────────────┐ │
│   │  Node API Layer  │         │  Java Onboarding Service             │ │
│   │                  │         │                                      │ │
│   │  • Validates     │────────>│  • Business validation               │ │
│   │  • Routes        │         │  • Builds CyberSource payload        │ │
│   │  • Maps models   │         │  • JWT authentication                │ │
│   │                  │         │  • Calls Boarding API                │ │
│   └──────────────────┘         │  • Parses response                  │ │
│                                 │  • Persists data to DB              │ │
│                                 └──────┬──────────┬───────────────────┘ │
│                                        │          │                     │
│                    ┌───────────────────┐│          │                     │
│                    │                   ││          │                     │
│                    ▼                   ▼│          ▼                     │
│           ┌──────────────┐   ┌─────────┴──────┐  ┌──────────────────┐  │
│           │ CyberSource  │   │  PostgreSQL DB  │  │  Secrets Vault   │  │
│           │ Boarding API │   │  (Java Service  │  │  (P12 Cert +     │  │
│           │              │   │   Database)     │  │   Password)      │  │
│           └──────────────┘   └────────────────┘  └──────────────────┘  │
│                                      │                                  │
│                          ┌───────────┴───────────┐                     │
│                          │   Tables:             │                     │
│                          │   • cybersource_merchant│                    │
│                          │   • cybersource_credentials│                 │
│                          │   • cybersource_onboarding_audit│            │
│                          └───────────────────────┘                     │
└──────────────────────────────────────────────────────────────────────────┘
```

**Key Point:** The database belongs to the Java Onboarding Service. Node does not have its own database for CyberSource data. All persistence is handled by Java.

**Responsibility Summary:**

| Component | Responsibility |
|---|---|
| **Merchant Portal** | Collects merchant data (name, address, contacts, business details) |
| **Persona** | Identity verification (runs after merchant data collection) |
| **KYB** | Business verification (runs after Persona) |
| **Node API Layer** | Accepts UI requests, validates inputs, routes to Java service |
| **Java Onboarding Service** | All CyberSource logic: validation, payload construction, auth, API invocation, response parsing, persistence, error handling |
| **PostgreSQL (Java Service DB)** | Stores onboarding records, credentials metadata, audit trail — owned by Java service |
| **CyberSource API** | Creates Merchant Org and Transacting Org, enables products |
| **Secrets Vault** | Stores P12 certificate and password (never in code or DB) |

---

## Section 4 — End-to-End Workflow

| Step | Actor | Action |
|---|---|---|
| 1 | Merchant | Completes data collection → Persona → KYB → status becomes `APPROVED` |
| 2 | System | Merchant is now eligible for CyberSource onboarding |
| 3 | Portal/Node | Sends onboarding request to Java: `POST /api/cybersource/onboard` |
| 4 | Java Service | Validates: merchant exists, is approved, not already onboarded |
| 5 | Java Service | Generates CyberSource org ID, builds Merchant Org registration payload |
| 6 | Java Service | Loads P12 cert from Vault; SDK constructs JWT automatically |
| 7 | Java Service | Calls `POST /boarding/v1/registrations` (type=MERCHANT) |
| 8 | CyberSource | Creates Merchant Organization, returns org ID + registration ID |
| 9 | Java Service | Calls `POST /boarding/v1/registrations` (type=TRANSACTING, parent=Merchant Org) |
| 10 | CyberSource | Creates Transacting Organization with enabled products |
| 11 | Java Service | Persists org IDs, status, products to `cybersource_merchant` table |
| 12 | Java Service | Persists request/response to `cybersource_onboarding_audit` table |
| 13 | Java Service | Updates onboarding status to `ACTIVE` |
| 14 | Java Service | Returns success response to Node → Portal |

---

## Section 5 — Sequence Diagram

```mermaid
sequenceDiagram
    participant Portal as Merchant Portal
    participant Node as Node API Layer
    participant Java as Java Onboarding Service
    participant Vault as Secrets Vault
    participant CS as CyberSource API
    participant DB as PostgreSQL DB<br/>(Java Service Database)

    Note over Portal: Merchant data collected → Persona → KYB → APPROVED

    Portal->>Node: POST /v2/us/cybersource/onboard
    Node->>Node: Validate inputs
    Node->>Java: POST /api/cybersource/onboard

    Java->>DB: Check: merchant approved? Already onboarded?
    DB-->>Java: Merchant approved, not yet onboarded
    Java->>DB: INSERT cybersource_merchant (status=PENDING)

    Java->>Vault: Load P12 certificate + password
    Vault-->>Java: Certificate loaded

    Java->>Java: Build Merchant Org payload (type=MERCHANT)
    Java->>CS: POST /boarding/v1/registrations
    CS-->>Java: 200 OK — merchantOrgId, registrationId, SUCCESS

    Java->>DB: UPDATE status=SUBMITTED, step=MERCHANT_ORG_CREATED
    Java->>DB: INSERT audit record

    Java->>Java: Build Transacting Org payload (type=TRANSACTING)
    Java->>CS: POST /boarding/v1/registrations
    CS-->>Java: 200 OK — transactingOrgId, registrationId, SUCCESS

    Java->>DB: UPDATE status=ACTIVE, step=COMPLETE
    Java->>DB: INSERT audit record

    Java-->>Node: 201 Created (orgIds, status, products)
    Node-->>Portal: 201 Created
```


## Section 6 — Component Design

All components below are part of the **Java Onboarding Service**. Node does not contain any of these layers.

```
┌─────────────────────────────────────────────────────────────┐
│                    JAVA ONBOARDING SERVICE                  │
│                                                             │
│   ┌──────────────────────────────────────────────────────┐  │
│   │  Controller Layer (REST Endpoints)                   │  │
│   └──────────────────────┬───────────────────────────────┘  │
│                           │                                 │
│   ┌──────────────────────▼───────────────────────────────┐  │
│   │  Service Layer (Orchestration + Business Logic)      │  │
│   └───────┬──────────────────────────────────┬───────────┘  │
│           │                                  │              │
│   ┌───────▼──────────┐            ┌──────────▼───────────┐  │
│   │  CyberSource     │            │  Repository Layer    │  │
│   │  Client Layer    │            │  (DB Access)         │  │
│   │  (SDK + Auth)    │            │                      │  │
│   └───────┬──────────┘            └──────────┬───────────┘  │
│           │                                  │              │
└───────────┼──────────────────────────────────┼──────────────┘
            │                                  │
            ▼                                  ▼
   ┌──────────────┐                  ┌─────────────────┐
   │ CyberSource  │                  │  PostgreSQL DB  │
   │ Boarding API │                  │  (Java Service  │
   └──────────────┘                  │   Database)     │
                                     └─────────────────┘
```

| Layer | Class | Purpose | Input | Output |
|---|---|---|---|---|
| **Controller** | `CyberSourceOnboardingController` | REST endpoints; delegates to service | HTTP request | HTTP response |
| **Service** | `CyberSourceOnboardingService` | Orchestrates onboarding: validation → build → call → persist | Onboarding request DTO | Onboarding response DTO |
| **Mapper** | `BoardingRequestMapper` | Transforms internal model to CyberSource's nested structure | Internal merchant data | CyberSource registration body |
| **Client** | `CyberSourceClient` | SDK wrapper with retry + circuit breaker | CyberSource request | CyberSource response |
| **Repository** | `CyberSourceMerchantRepository` | CRUD for cybersource_merchant table (Java DB) | Entity | Entity |
| **Repository** | `CyberSourceAuditRepository` | CRUD for audit table (Java DB) | Audit entity | Audit entity |


## Section 7 — API Design

### POST /api/cybersource/onboard

**Purpose:** Execute merchant onboarding (called by Node after merchant is approved).

```json
// Request
{
  "merchantId": 1001,
  "merchantName": "ABC Utilities",
  "merchantCategoryCode": "4900",
  "timezone": "America/New_York",
  "address": { "line1": "123 Main St", "city": "New York", "state": "NY", "postalCode": "10001", "country": "US" },
  "businessContact": { "firstName": "John", "lastName": "Doe", "phone": "2125551234", "email": "john@abc.com" },
  "products": ["UNIFIED_CHECKOUT", "REPORTING"],
  "idempotencyKey": "onboard_1001_20260708"
}

// Success Response (201)
{
  "merchantId": 1001,
  "boardingStatus": "ACTIVE",
  "cybersource": {
    "merchantOrgId": "abc_utilities_001",
    "transactingOrgId": "abc_utilities_001_txn",
    "merchantRegistrationId": "1695804001",
    "transactingRegistrationId": "1695804002"
  },
  "products": [{ "name": "UNIFIED_CHECKOUT", "status": "ENABLED" }, { "name": "REPORTING", "status": "ENABLED" }],
  "createdAt": "2026-07-08T10:30:00Z"
}
```

| Validation Rule | Error Code | HTTP |
|---|---|---|
| merchantId missing or not found | MERCHANT_NOT_FOUND | 404 |
| Merchant not yet approved | MERCHANT_NOT_APPROVED | 403 |
| Already onboarded | MERCHANT_ALREADY_ONBOARDED | 409 |
| Missing required fields | VALIDATION_ERROR | 400 |
| CyberSource failure | BOARDING_FAILED | 422 |
| CyberSource unavailable | CYBERSOURCE_ERROR | 502 |

### GET /api/cybersource/onboard/{merchantId}

**Purpose:** Retrieve full onboarding details. Returns merchant data, org IDs, products, status, timestamps.

### GET /api/cybersource/onboard/status/{merchantId}

**Purpose:** Lightweight status check for polling. Returns: `merchantId`, `boardingStatus`, `boardingStep`, `updatedAt`.

---

## Section 8 — CyberSource Onboarding Design

### Organization Hierarchy

```
Portfolio (our partner account — provisioned by CyberSource)
  └── Merchant Org (type=MERCHANT) — one per business entity
        └── Transacting Org (type=TRANSACTING) — processes payments
              └── Products: Unified Checkout, Reporting, Token Management
```

**Two separate API calls** to the same endpoint (`POST /boarding/v1/registrations`):

| Call | type | parentOrganizationId | Creates |
|---|---|---|---|
| First | MERCHANT | Portfolio Org ID | Business entity |
| Second | TRANSACTING | Merchant Org ID (from first call) | Payment processing entity |

### What CyberSource Returns

| Data | Returned | Not Returned |
|---|---|---|
| Registration ID | Yes | — |
| Organization ID | Yes | — |
| Boarding Status (SUCCESS/PARTIAL/FAILURE) | Yes | — |
| Boarding Package ID | Yes | — |
| API Keys / Key ID | — | Not returned by boarding API |
| Secret Key / JWT Token | — | Not returned by boarding API |
| P12 Certificate | — | Not returned by boarding API |

**Key assumption:** Credentials (P12 cert, keys) are provisioned separately via Business Center, not via the boarding API. This must be confirmed during sandbox validation.

**CyberSource-dependent areas requiring confirmation:** exact response format, product enablement behavior, org ID constraints, sandbox support for boarding API.

---

## Section 9 — Database Design

**Database Location:** The database is owned by the **Java Onboarding Service**. Node does not directly access the database — all data access flows through Java APIs. Node calls Java REST endpoints, and Java handles all reads/writes to PostgreSQL.

```
Node API Layer ──(REST)──> Java Onboarding Service ──(JDBC)──> PostgreSQL DB
                                                                    │
                                                    ┌───────────────┴───────────────┐
                                                    │  cybersource_merchant         │
                                                    │  cybersource_credentials      │
                                                    │  cybersource_onboarding_audit │
                                                    └───────────────────────────────┘
```

### cybersource_merchant

```sql
CREATE TABLE cybersource_merchant (
    id                              BIGSERIAL PRIMARY KEY,
    merchant_id                     BIGINT NOT NULL UNIQUE,
    cs_merchant_org_id              VARCHAR(25) UNIQUE,
    cs_transacting_org_id           VARCHAR(25) UNIQUE,
    cs_portfolio_org_id             VARCHAR(25) NOT NULL,
    cs_merchant_registration_id     VARCHAR(64),
    cs_transacting_registration_id  VARCHAR(64),
    merchant_name                   VARCHAR(255) NOT NULL,
    country                         CHAR(2) NOT NULL,
    boarding_status                 VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    boarding_step                   VARCHAR(30) NOT NULL DEFAULT 'NOT_STARTED',
    business_contact                JSONB NOT NULL,
    products_enabled                JSONB,
    products_failed                 JSONB,
    idempotency_key                 VARCHAR(100) UNIQUE,
    error_message                   TEXT,
    created_date                    TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_date                    TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_merchant_status ON cybersource_merchant(boarding_status);
```

### cybersource_credentials

```sql
CREATE TABLE cybersource_credentials (
    id                      BIGSERIAL PRIMARY KEY,
    merchant_id             BIGINT NOT NULL REFERENCES cybersource_merchant(merchant_id),
    credential_type         VARCHAR(30) NOT NULL,  -- P12_CERTIFICATE, SHARED_SECRET
    key_id                  VARCHAR(100),
    encrypted_value         TEXT,                   -- AES-256 encrypted
    credential_status       VARCHAR(20) DEFAULT 'ACTIVE',
    expires_at              TIMESTAMP,
    created_date            TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

> **Note:** This table stores credential metadata. Actual P12 files and passwords live in Vault. Populated after onboarding via separate provisioning, not by the boarding API.

### cybersource_onboarding_audit

```sql
CREATE TABLE cybersource_onboarding_audit (
    id                  BIGSERIAL PRIMARY KEY,
    merchant_id         BIGINT NOT NULL,
    request_type        VARCHAR(30) NOT NULL,   -- MERCHANT_ORG_CREATE, TRANSACTING_ORG_CREATE
    request_payload     JSONB,                  -- PII masked before storage
    response_payload    JSONB,
    http_status_code    SMALLINT,
    cs_status           VARCHAR(20),
    latency_ms          INTEGER,
    error_message       TEXT,
    created_date        TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_audit_merchant ON cybersource_onboarding_audit(merchant_id);
CREATE INDEX idx_audit_created ON cybersource_onboarding_audit(created_date);
```

**Encryption:** `business_contact` JSONB contains phone/email — masked in audit payloads. `encrypted_value` in credentials table uses AES-256. P12 cert and password stored only in Vault.


## Section 10 — State Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING: Onboarding request received
    PENDING --> VALIDATED: Business validation passed
    VALIDATED --> SUBMITTED: CyberSource Merchant Org API called
    SUBMITTED --> PROCESSING: CyberSource returns async status
    SUBMITTED --> ACTIVE: Both orgs created successfully
    SUBMITTED --> FAILED: CyberSource returns FAILURE
    PROCESSING --> ACTIVE: Polling confirms success
    PROCESSING --> FAILED: Polling confirms failure or timeout
    FAILED --> PENDING: Manual retry initiated
    ACTIVE --> [*]
```

| State | Meaning | Trigger |
|---|---|---|
| PENDING | Record created, validation not started | Onboarding request received |
| VALIDATED | Business rules passed, ready for CyberSource | Validation success |
| SUBMITTED | At least one CyberSource API call made | First API call sent |
| PROCESSING | CyberSource returned async status | Awaiting CyberSource completion |
| ACTIVE | Both orgs created, products enabled | Full success |
| FAILED | Onboarding failed at any step | CS failure, timeout, validation error |


### Storage Classification

| Data | Store In | Never Store In |
|---|---|---|
| P12 certificate file | **Vault** | DB, code, config, env vars |
| P12 password | **Vault** | DB, code, config, env vars |
| Key ID / Serial | Vault or app config | Source code |
| Org IDs, registration IDs | **Database** | — |
| Boarding status | **Database** | — |
| API request/response | **Database** (masked) | — |
| Full card numbers (PAN) | **Do not store** | Anywhere |
| CVV | **Do not store** | Anywhere |


## Section 12 — Error Handling & Resiliency

| Scenario | Retryable? | Strategy |
|---|---|---|
| Validation failure (400) | No | Return error details to caller |
| Duplicate onboarding (409) | No | Return existing record |
| CyberSource 502/503/504 | Yes | Exponential backoff: 1s → 2s → 4s → 8s, max 4 attempts |
| CyberSource timeout | Yes | Retry with backoff |
| Auth failure (401) | No | Alert ops — P12 cert may be expired |
| Merchant Org OK, Transacting Org fails | Partial | `boarding_step` tracks progress; retry from last step |
| CyberSource consistently down | N/A | Circuit breaker opens after 5 failures; 503 to callers; test after 30s |

**Circuit Breaker:** CLOSED → (5 failures) → OPEN → (30s) → HALF_OPEN → (1 success) → CLOSED.

**Idempotency:** Client provides `idempotencyKey`. If seen before, return cached result. DB UNIQUE constraint prevents duplicates. CyberSource rejects duplicate org IDs.

---

## Section 13 — Audit & Monitoring

| Concern | Implementation |
|---|---|
| **Audit trail** | Every CyberSource API call logged in `cybersource_onboarding_audit` with request, response, status, latency |
| **Request logging** | Structured JSON logs with PII masked (phone: `***1234`, email: `j***@abc.com`) |
| **Correlation IDs** | UUID generated per onboarding request, propagated across Node → Java → CyberSource |
| **Error logging** | CyberSource error codes, HTTP status, full error details logged (not PII) |
| **Metrics** | `boarding.success_rate`, `boarding.latency_p99`, `boarding.failure_count`, `circuit_breaker.state` |
| **Alerts** | Circuit breaker OPEN, auth failures (401), P12 cert expiring (<30 days), failure rate >10% |

---

### Validation Steps

| Step | API Call | Expected Result |
|---|---|---|
| 1. Auth test | `GET /reporting/v3/report-definitions` | 200 OK — confirms P12 cert works |
| 2. Create Merchant Org | `POST /boarding/v1/registrations` (type=MERCHANT) | SUCCESS, org ID returned |
| 3. Create Transacting Org | `POST /boarding/v1/registrations` (type=TRANSACTING) | SUCCESS, org ID returned |
| 4. Verify hierarchy | Check Business Center UI | Portfolio → Merchant → Transacting visible |
| 5. Duplicate test | Re-send Step 2 with same org ID | FAILURE/DUPLICATE |
| 6. Missing field test | Omit required field | 400 INVALID_REQUEST |

### Success Criteria

- [ ] SDK authentication works
- [ ] Merchant Org creation succeeds
- [ ] Transacting Org creation succeeds under Merchant Org
- [ ] Hierarchy visible in Business Center
- [ ] Actual response JSON captured and documented
- [ ] Confirmed: boarding API does NOT return credentials

---

## Section 14 — Risks & Mitigations

| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|
| Sandbox doesn't support boarding API | Blocks all validation | Medium | Contact CyberSource for partner sandbox access |
| Response format differs from documentation | Parser implementation fails | Medium | POC captures actual responses before coding |
| P12 certificate expires unnoticed | All API calls return 401 | Medium | Automated alerts at 60/30/7 days |
| Duplicate merchant org created | Cannot delete in CyberSource | High (without idempotency) | Idempotency key + DB unique constraint + CS duplicate rejection |
| Partial onboarding (Merchant Org OK, Transacting fails) | Merchant stuck | High (two API calls) | `boarding_step` tracking + retry from last successful step |
| CyberSource API contract changes | Breaking changes | Low | Version-pinned SDK + integration test suite |
| Credential assumptions incorrect | Wrong storage design | Confirmed risk | POC validates what boarding API actually returns |

---

## Section 15 — Implementation Roadmap

| Phase | Deliverables |
|---|---|
| **Phase 1: API Validation** | Obtain sandbox credentials; execute POC (Section 14); capture real responses; validate assumptions |
| **Phase 2: Java Service** | Controller, Service, Mapper, Client, Repository layers; SDK integration; JWT auth via Vault |
| **Phase 3: Persistence** | Database migration (3 tables); idempotency logic; audit logging |
| **Phase 4: Testing** | Unit tests (mapper, validation); integration tests (SDK mock + DB); E2E sandbox test |
| **Phase 5: Production Readiness** | Production P12 cert; Vault config; monitoring/alerts; Node integration; code review; stakeholder demo |

---

## Section 16 — Review Readiness

### Key Assumptions

1. CyberSource sandbox supports the Boarding API
2. Two API calls required: Merchant Org (type=MERCHANT) then Transacting Org (type=TRANSACTING)
3. Boarding API returns org IDs and status only — not credentials
4. Partner-level P12 cert can be used for all boarding calls
5. ENTERPRISE boarding flow does not require pre-configured templates
6. Merchant must be approved (Persona + KYB complete) before onboarding begins

### Design Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Auth method | JWT with P12 | HTTP Signature deprecated Sept 2026 |
| Boarding flow | ENTERPRISE | Full org hierarchy control |
| Credential storage | Vault (secrets) + DB (metadata) | Separation of sensitive material |
| Error recovery | State machine with `boarding_step` | Orgs cannot be deleted; must handle partial states |
| API style | Synchronous | Boarding typically completes in seconds |

### Dependencies

| Dependency | Status |
|---|---|
| CyberSource sandbox credentials | ☐ Not obtained |
| PostgreSQL (dev environment) | ☐ To confirm |
| Vault access (dev environment) | ☐ To confirm |
| Node team integration point | ☐ To discuss |
| Merchant approval status available to Java service | ☐ To confirm |


## Section 17 — Payment Flow After Onboarding (Reference)

This section documents how CyberSource payments work after merchant onboarding is complete, showing how onboarding data connects to the payment lifecycle.

### 17.1 How Onboarding Enables Payments

Once onboarding is complete, the following data is stored in our database:

| Onboarding Data | Used During Payments As |
|---|---|
| Transacting Org ID (`cs_transacting_org_id`) | Sent as `v-c-merchant-id` HTTP header in every payment API call |
| Products Enabled (e.g., CARD_PROCESSING) | Determines which payment operations are allowed |
| Portfolio Org ID | Used for partner-level authentication context |

Without onboarding, no payment API calls can be made — CyberSource rejects requests for unknown organizations.

### 17.2 Payment Initiation Flow

```
Customer Ready to Pay
       │
       ▼
┌──────────────────┐
│ Card Capture     │   Customer enters card details in CyberSource-hosted
│ (Flex Microform) │   iframe. Card data NEVER touches our servers.
└────────┬─────────┘   CyberSource returns a transient token.
         │
         ▼
┌──────────────────┐
│ Our Payment      │   Receives transient token from frontend.
│ Service (Java)   │   Looks up Transacting Org ID from DB (stored during onboarding).
└────────┬─────────┘   Builds payment request with token + merchant context.
         │
         ▼
┌──────────────────┐
│ CyberSource      │   POST /pts/v2/payments
│ Payment API      │   Header: v-c-merchant-id = <transacting_org_id>
└────────┬─────────┘   Processes authorization against card network (Visa, MC, etc.)
         │
         ▼
   Payment Result
   (AUTHORIZED / DECLINED / FAILED)
```

### 17.3 CyberSource Payment Lifecycle

```mermaid
stateDiagram-v2
    [*] --> AUTHORIZED: POST /pts/v2/payments (success)
    [*] --> DECLINED: POST /pts/v2/payments (issuer declines)
    [*] --> FAILED: POST /pts/v2/payments (validation/system error)

    AUTHORIZED --> CAPTURED: POST /pts/v2/payments/{id}/captures
    AUTHORIZED --> VOIDED: POST /pts/v2/payments/{id}/voids
    AUTHORIZED --> REVERSED: POST /pts/v2/payments/{id}/reversals

    CAPTURED --> SETTLED: Settlement (batch process, typically next day)
    CAPTURED --> REFUNDED: POST /pts/v2/payments/{id}/refunds
    CAPTURED --> VOIDED_CAPTURE: POST /pts/v2/payments/{id}/voids (pre-settlement)

    REFUNDED --> [*]
    SETTLED --> [*]
    VOIDED --> [*]
    REVERSED --> [*]
    DECLINED --> [*]
```

### 17.4 Payment Operations Explained

| Operation | CyberSource API | What It Does | When Used |
|---|---|---|---|
| **Authorize** | `POST /pts/v2/payments` | Places a hold on the customer's card. No money moves yet. | Customer clicks "Pay" |
| **Capture** | `POST /pts/v2/payments/{id}/captures` | Tells the bank to move the money. Settles the transaction. | Order is confirmed / shipped |
| **Sale** | `POST /pts/v2/payments` (with auto-capture) | Authorize + Capture in one step. Money moves immediately. | Digital goods, instant delivery |
| **Void** | `POST /pts/v2/payments/{id}/voids` | Cancels an authorization or capture before settlement. No money moved. | Customer cancels before shipment |
| **Reversal** | `POST /pts/v2/payments/{id}/reversals` | Releases the hold on the customer's card (full auth amount). | Authorization needs to be undone |
| **Refund** | `POST /pts/v2/payments/{id}/refunds` | Returns money to the customer after capture/settlement. Can be full or partial. | Customer returns product |

### 17.5 Payment API Request Example

```json
// POST /pts/v2/payments
// Header: v-c-merchant-id: abc_utilities_001_txn   ← FROM ONBOARDING
{
  "clientReferenceInformation": {
    "code": "ORDER-12345"
  },
  "paymentInformation": {
    "card": {
      "number": "4111111111111111",
      "expirationMonth": "12",
      "expirationYear": "2030",
      "securityCode": "123"
    }
  },
  "orderInformation": {
    "amountDetails": {
      "totalAmount": "102.21",
      "currency": "USD"
    },
    "billTo": {
      "firstName": "John",
      "lastName": "Doe",
      "address1": "201 S Division St",
      "locality": "Ann Arbor",
      "administrativeArea": "MI",
      "postalCode": "48104",
      "country": "US",
      "email": "john@example.com"
    }
  }
}
```

> **Note:** In production, card numbers are never sent directly. Instead, a token from Flex Microform is used. The example above uses a test card number for sandbox illustration.

### 17.6 Payment API Response Example

```json
// 201 Created
{
  "id": "6485004068966546103093",
  "status": "AUTHORIZED",
  "clientReferenceInformation": {
    "code": "ORDER-12345"
  },
  "processorInformation": {
    "responseCode": "00",
    "approvalCode": "831000",
    "avs": {
      "code": "Y"
    }
  },
  "orderInformation": {
    "amountDetails": {
      "authorizedAmount": "102.21",
      "currency": "USD"
    }
  },
  "reconciliationId": "78243988SD234",
  "_links": {
    "self": { "href": "/pts/v2/payments/6485004068966546103093" },
    "capture": { "href": "/pts/v2/payments/6485004068966546103093/captures" },
    "reversal": { "href": "/pts/v2/payments/6485004068966546103093/reversals" },
    "void": { "href": "/pts/v2/payments/6485004068966546103093/voids" }
  }
}
```

**Key fields:**

| Field | Meaning |
|---|---|
| `id` | CyberSource transaction ID — store this for all follow-up operations |
| `status` | AUTHORIZED, DECLINED, or error status |
| `processorInformation.responseCode` | `00` = approved. Other codes = decline reasons |
| `processorInformation.approvalCode` | Bank's approval code (proof of authorization) |
| `reconciliationId` | Used for settlement matching |
| `_links` | HATEOAS links — tells you what operations are available next (capture, void, reverse) |

### 17.7 Payment Flow Summary Diagram

```mermaid
sequenceDiagram
    participant Customer
    participant Frontend
    participant FlexMicroform as Flex Microform (CyberSource iframe)
    participant PayService as Payment Service (Java)
    participant DB as PostgreSQL DB
    participant CS as CyberSource Payment API

    Customer->>Frontend: Clicks "Pay"
    Frontend->>FlexMicroform: Load card capture iframe
    Customer->>FlexMicroform: Enters card details
    FlexMicroform->>CS: Tokenize card (direct)
    CS-->>FlexMicroform: Transient token
    FlexMicroform-->>Frontend: Token received

    Frontend->>PayService: POST /api/payments/authorize {token, amount, merchantId}

    PayService->>DB: SELECT cs_transacting_org_id FROM cybersource_merchant WHERE merchant_id = ?
    DB-->>PayService: "abc_utilities_001_txn"

    PayService->>CS: POST /pts/v2/payments<br/>v-c-merchant-id: abc_utilities_001_txn
    CS-->>PayService: 201 AUTHORIZED {transactionId, approvalCode}

    PayService->>DB: INSERT transaction record
    PayService-->>Frontend: AUTHORIZED

    Note over Frontend,CS: Later — when order ships

    Frontend->>PayService: POST /api/payments/{id}/capture
    PayService->>CS: POST /pts/v2/payments/{txnId}/captures<br/>v-c-merchant-id: abc_utilities_001_txn
    CS-->>PayService: 201 CAPTURED
    PayService->>DB: UPDATE transaction status = CAPTURED
    PayService-->>Frontend: CAPTURED
```

### 17.8 Connection Between Onboarding and Payment Data

```
ONBOARDING                                  PAYMENTS
──────────                                  ────────

cybersource_merchant table                  Used at payment time
┌────────────────────────────┐              ┌─────────────────────────────┐
│ merchant_id: 1001          │─────────────>│ Look up by merchant_id      │
│ cs_transacting_org_id:     │─────────────>│ Set as v-c-merchant-id      │
│   "abc_utilities_001_txn"  │              │ header in payment request   │
│ products_enabled:          │─────────────>│ Validate: is CARD_PROCESSING│
│   ["CARD_PROCESSING",...]  │              │ enabled for this merchant?  │
│ boarding_status: ACTIVE    │─────────────>│ Only process payments for   │
│                            │              │ ACTIVE merchants            │
└────────────────────────────┘              └─────────────────────────────┘
```


## Section 18 — Token Management Flow (Summary)

After onboarding and payments are established, merchants may need to store customer payment methods for repeat purchases and subscriptions. CyberSource provides the **Token Management Service (TMS)** for this purpose.

### 18.1 What Is Tokenization?

Tokenization replaces sensitive card data (card number, expiry) with a non-sensitive reference called a **token**. The actual card data is stored securely in CyberSource's vault — our systems only store the token reference IDs. This keeps us at PCI SAQ-A compliance (lightest level) since no raw card data ever touches our servers.

### 18.2 How It Works

**Card Capture:** Customer enters card details into a **Flex Microform** — a CyberSource-hosted iframe embedded in the frontend. Card data flows directly from the browser to CyberSource, never passing through our servers. CyberSource returns a **transient token** (valid ~15 minutes, one-time use).

**Token Creation:** The Java service sends the transient token to `POST /tms/v2/customers` with the `v-c-merchant-id` header (the `cs_transacting_org_id` from onboarding). CyberSource creates three permanent token entities:

- **Customer Token** — represents the customer (can have multiple cards)
- **Payment Instrument** — represents a specific card + billing address
- **Instrument Identifier** — the tokenized card number (PAN)

Our database stores only these token reference IDs plus masked card info (last 4 digits, network) for display purposes.

**Paying with a Saved Card:** At payment time, the Java service looks up the stored Payment Instrument ID from our database and sends it to `POST /pts/v2/payments`. CyberSource retrieves the actual card details from its vault and processes the payment. No card data is needed from our side.

### 18.3 Key TMS APIs

- `POST /flex/v2/sessions` — generate a Flex Microform session for card capture
- `POST /tms/v2/customers` — create a customer token and save their first card
- `POST /tms/v2/customers/{id}/payment-instruments` — add another card to an existing customer
- `GET /tms/v2/customers/{id}/payment-instruments` — list all saved cards
- `PATCH /tms/v2/payment-instruments/{id}` — update card details (e.g., new expiry)
- `DELETE /tms/v2/payment-instruments/{id}` — remove a saved card

### 18.4 How Onboarding Enables Tokenization

- **TOKEN_MANAGEMENT** must be included in the `products` array during onboarding — if not enabled, TMS API calls will fail for that merchant
- The `cs_transacting_org_id` stored during onboarding is used as the `v-c-merchant-id` header on all TMS API calls
- The same partner P12 certificate used for onboarding authenticates TMS API calls

### 18.5 What We Store vs. What CyberSource Stores

- **Our database:** Token reference IDs (customer token ID, payment instrument ID, instrument identifier ID), masked card info (last 4 digits, card network), merchant/customer associations
- **CyberSource TMS vault:** Full card number (encrypted), card expiry, billing address, cardholder name
- **Neither system stores:** CVV / security code (used only during authorization, never persisted)



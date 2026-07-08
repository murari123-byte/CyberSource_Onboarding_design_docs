# CyberSource API Integration -- Technical Design Document

| Field | Value |
|---|---|
| **Document Version** | 2.0 |
| **Date** | 2026-07-02 |
| **Status** | Draft -- Pending Design Review |
| **Author** | Engineering Team |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Architecture Overview](#2-architecture-overview)
3. [Internal API Design](#3-internal-api-design)
4. [Data Model & Database Schema](#4-data-model--database-schema)
5. [Domain Model Mapping](#5-domain-model-mapping)
6. [Authentication & Security](#6-authentication--security)
7. [Merchant Onboarding Flow](#7-merchant-onboarding-flow)
8. [Payment Processing Flow](#8-payment-processing-flow)
9. [Token Management](#9-token-management)
10. [Webhooks & Notifications](#10-webhooks--notifications)
11. [Error Handling & Resilience](#11-error-handling--resilience)
12. [Concurrency & Data Consistency](#12-concurrency--data-consistency)
13. [Testing Strategy](#13-testing-strategy)
14. [Deployment Architecture](#14-deployment-architecture)
15. [Configuration Management](#15-configuration-management)
16. [Observability & Monitoring](#16-observability--monitoring)
17. [Compliance & Data Governance](#17-compliance--data-governance)
18. [Disaster Recovery & Rollback](#18-disaster-recovery--rollback)
19. [SLA & SLO Definitions](#19-sla--slo-definitions)
20. [Risks & Mitigations](#20-risks--mitigations)
21. [Implementation Phases](#21-implementation-phases)
22. [Appendix](#22-appendix)

---

## 1. Executive Summary

This document defines the technical architecture, system design, and integration approach for integrating with CyberSource's REST APIs. The scope covers:

1. **Merchant Onboarding** -- Automated boarding via the Boarding Registration Service (BRS) and Product Enablement & Configuration Service (PECS) APIs.
2. **Payment Processing** -- Authorization, capture, refund, void, and reversal via the Payments API.
3. **Token Management** -- Secure storage of payment credentials via the Token Management Service (TMS).

### Key Architectural Decisions

| # | Decision | Choice | Rationale |
|---|---|---|---|
| ADR-1 | Authentication | JWT with P12 Certificate | HTTP Signature deprecated Sept 2026; JWT supports MLE |
| ADR-2 | Message-Level Encryption | Enabled | Mandatory by Sept 2026; end-to-end payload encryption |
| ADR-3 | Integration method | Official CyberSource SDK | Handles auth, serialization, MLE automatically |
| ADR-4 | Tokenization approach | TMS with Customer Token hierarchy | Multi-card support, network tokens, PCI scope reduction |
| ADR-5 | Default payment flow | Auth-then-Capture | Supports split shipments and partial captures |
| ADR-6 | Card data capture | Flex Microform (iframe) | PCI SAQ-A compliance; card data never touches our servers |
| ADR-7 | Database | PostgreSQL | ACID compliance, JSON support for flexible CyberSource payloads |
| ADR-8 | Idempotency | Client-generated reference codes + DB unique constraints | Prevents duplicate transactions |

---

## 2. Architecture Overview

### 2.1 High-Level System Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           Client Layer                                  │
│  ┌──────────────┐    ┌───────────────────┐                              │
│  │  Web / Mobile │    │  Flex Microform    │ (CyberSource-hosted iframe) │
│  │  Application  │───>│  Card Capture      │                             │
│  └──────┬───────┘    └────────┬──────────┘                              │
│         │ REST API            │ Transient Token                         │
└─────────┼─────────────────────┼─────────────────────────────────────────┘
          │                     │
          ▼                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         API Gateway / Load Balancer                      │
│                    (TLS termination, rate limiting, auth)                │
└─────────┬───────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         Backend Service Layer                            │
│                                                                          │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐         │
│  │  Merchant        │  │  Payment         │  │  Webhook         │        │
│  │  Onboarding      │  │  Service         │  │  Listener        │        │
│  │  Service         │  │                  │  │  Service         │        │
│  └────────┬────────┘  └────────┬────────┘  └────────┬────────┘         │
│           │                    │                     │                   │
│  ┌────────┴────────────────────┴─────────────────────┴────────┐         │
│  │                    CyberSource Client Layer                 │         │
│  │           (SDK wrapper, auth, retry, circuit breaker)       │         │
│  └────────────────────────────┬────────────────────────────────┘         │
└───────────────────────────────┼──────────────────────────────────────────┘
                                │ HTTPS (TLS 1.2+ / MLE)
                                ▼
                  ┌──────────────────────────┐
                  │    CyberSource APIs       │
                  │  apitest.cybersource.com   │
                  │  api.cybersource.com       │
                  └──────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                         Data Layer                                       │
│                                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                   │
│  │  PostgreSQL   │  │  Redis        │  │  Secrets      │                  │
│  │  (primary DB) │  │  (cache,      │  │  Vault        │                  │
│  │              │  │   idempotency) │  │  (keys, certs)│                  │
│  └──────────────┘  └──────────────┘  └──────────────┘                   │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Component Responsibilities

| Component | Responsibility |
|---|---|
| **API Gateway** | TLS termination, rate limiting, JWT validation of our own auth, request routing |
| **Merchant Onboarding Service** | Orchestrates merchant creation (BRS), product enablement (PECS), org hierarchy management |
| **Payment Service** | Handles auth, capture, sale, refund, void, reversal; manages transaction state machine |
| **Webhook Listener Service** | Receives CyberSource event callbacks, validates signatures, dispatches to internal handlers |
| **CyberSource Client Layer** | Shared SDK wrapper with JWT auth, retry logic, circuit breaker, request/response logging |
| **PostgreSQL** | Primary store for merchants, transactions, tokens, audit logs |
| **Redis** | Idempotency key cache, rate limit counters, transient state |
| **Secrets Vault** | P12 certificates, API keys, shared secrets, OAuth credentials |

### 2.3 CyberSource Organization Hierarchy

```
Portfolio (provisioned by CyberSource -- our partner account)
  │
  ├── Merchant Org (type: MERCHANT) ── one per business entity
  │     │
  │     ├── [Optional] Structural Org ── logical grouping (region/channel)
  │     │     │
  │     │     └── Transacting Org (type: TRANSACTING) ── processes payments
  │     │
  │     └── Transacting Org (type: TRANSACTING) ── processes payments
  │
  └── Merchant Org ...
```

### 2.4 CyberSource API Summary

Full endpoint details: [CyberSource API Reference](https://developer.cybersource.com/api-reference-assets/index.html)

| API Group | Key Endpoints | Purpose |
|---|---|---|
| Boarding (BRS) | `POST /boarding/v1/registrations` | Create merchant/transacting orgs |
| PECS | `POST /products/v1/product-setups` | Enable/configure products post-boarding |
| Org Management | `GET/PATCH /oms/v1/organizations` | Query/update org hierarchy |
| Payments | `POST /pts/v2/payments`, `.../captures`, `.../refunds`, `.../reversals`, `.../voids` | Full payment lifecycle |
| Standalone Credit | `POST /pts/v2/credits` | Credit without prior capture |
| TMS | `POST/GET/PATCH/DELETE /tms/v2/customers`, `.../payment-instruments` | Token CRUD |
| Flex Microform | `POST /flex/v2/sessions` | Client-side card tokenization |
| Webhooks | `POST/GET/PATCH/DELETE /notification-subscriptions/v1/webhooks` | Event subscriptions |

---

## 3. Internal API Design

These are **our own service APIs** that wrap CyberSource and expose functionality to our frontend/clients.

### 3.1 Merchant Onboarding APIs

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/merchants` | Board a new merchant (creates merchant + transacting org + products) |
| `GET` | `/api/v1/merchants/{merchantId}` | Get merchant details and boarding status |
| `GET` | `/api/v1/merchants` | List all merchants (with pagination, filters) |
| `PATCH` | `/api/v1/merchants/{merchantId}` | Update merchant business information |
| `POST` | `/api/v1/merchants/{merchantId}/products` | Enable additional products on an existing merchant |
| `GET` | `/api/v1/merchants/{merchantId}/products` | List enabled products |
| `PATCH` | `/api/v1/merchants/{merchantId}/status` | Change merchant status (LIVE/TEST/DRAFT) |

**POST /api/v1/merchants -- Request:**
```json
{
  "businessName": "Acme Corporation",
  "website": "https://www.acme.com",
  "merchantCategoryCode": "5999",
  "timezone": "America/Los_Angeles",
  "address": {
    "line1": "123 Main Street",
    "city": "San Francisco",
    "state": "CA",
    "postalCode": "94105",
    "country": "US"
  },
  "contacts": {
    "business": { "firstName": "Jane", "lastName": "Doe", "phone": "4155551234", "email": "jane@acme.com" },
    "technical": { "firstName": "John", "lastName": "Smith", "phone": "4155559876", "email": "john@acme.com" },
    "emergency": { "firstName": "Jane", "lastName": "Doe", "phone": "4155551234", "email": "jane@acme.com" }
  },
  "products": ["UNIFIED_CHECKOUT", "REPORTING", "TOKEN_MANAGEMENT"]
}
```

**POST /api/v1/merchants -- Response (201 Created):**
```json
{
  "id": "mcht_a1b2c3d4",
  "cybersourceMerchantOrgId": "acme_corp_001",
  "cybersourceTransactingOrgId": "acme_corp_001_txn",
  "boardingStatus": "SUCCESS",
  "organizationStatus": "LIVE",
  "businessName": "Acme Corporation",
  "products": [
    { "name": "UNIFIED_CHECKOUT", "status": "ENABLED" },
    { "name": "REPORTING", "status": "ENABLED" },
    { "name": "TOKEN_MANAGEMENT", "status": "ENABLED" }
  ],
  "createdAt": "2026-07-02T10:30:00Z"
}
```

### 3.2 Payment APIs

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/payments/authorize` | Create authorization (hold funds) |
| `POST` | `/api/v1/payments/sale` | Authorize + capture in one step |
| `POST` | `/api/v1/payments/{paymentId}/capture` | Capture a prior authorization |
| `POST` | `/api/v1/payments/{paymentId}/refund` | Refund a captured payment |
| `POST` | `/api/v1/payments/{paymentId}/void` | Void a payment/capture/refund before settlement |
| `POST` | `/api/v1/payments/{paymentId}/reverse` | Reverse an authorization (release hold) |
| `GET` | `/api/v1/payments/{paymentId}` | Get payment details and full history |
| `GET` | `/api/v1/payments` | List payments (filters: merchantId, status, dateRange) |

**POST /api/v1/payments/authorize -- Request:**
```json
{
  "merchantId": "mcht_a1b2c3d4",
  "orderReference": "ORDER-12345",
  "amount": 102.21,
  "currency": "USD",
  "paymentMethod": {
    "type": "TOKEN",
    "tokenId": "tok_x9y8z7"
  },
  "billing": {
    "firstName": "John",
    "lastName": "Doe",
    "email": "john@example.com",
    "address": { "line1": "201 S. Division St.", "city": "Ann Arbor", "state": "MI", "postalCode": "48104", "country": "US" }
  },
  "idempotencyKey": "idem_abc123def456"
}
```

**POST /api/v1/payments/authorize -- Response (201 Created):**
```json
{
  "id": "pay_q1w2e3r4",
  "cybersourceTransactionId": "6485004068966546103093",
  "status": "AUTHORIZED",
  "orderReference": "ORDER-12345",
  "amount": 102.21,
  "authorizedAmount": 102.21,
  "currency": "USD",
  "processorResponse": {
    "code": "00",
    "approvalCode": "831000",
    "avsCode": "Y"
  },
  "availableActions": ["CAPTURE", "VOID", "REVERSE"],
  "createdAt": "2026-07-02T10:35:00Z"
}
```

### 3.3 Token APIs

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/tokens/session` | Create Flex Microform session for client-side card capture |
| `POST` | `/api/v1/tokens` | Store a transient token as a permanent TMS token |
| `GET` | `/api/v1/tokens/{tokenId}` | Get token details (masked card info) |
| `GET` | `/api/v1/customers/{customerId}/tokens` | List saved payment methods for a customer |
| `DELETE` | `/api/v1/tokens/{tokenId}` | Delete a saved payment method |

### 3.4 Webhook Receiver

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/webhooks/cybersource` | Receive CyberSource event notifications |
| `GET` | `/webhooks/cybersource/health` | Health check (required by CyberSource for subscription validation) |

---

## 4. Data Model & Database Schema

### 4.1 Entity Relationship Diagram

```
┌─────────────┐       ┌──────────────────┐       ┌─────────────────┐
│  merchants   │──1:N──│   transactions    │──1:N──│ transaction_    │
│              │       │                  │       │ events          │
└──────┬──────┘       └────────┬─────────┘       └─────────────────┘
       │                       │
       │ 1:N                   │ N:1
       │                       │
┌──────┴──────┐       ┌────────┴─────────┐
│  merchant_   │       │  payment_tokens   │
│  products    │       │                  │
└─────────────┘       └──────────────────┘

┌──────────────────┐       ┌──────────────────┐
│  webhook_events   │       │  idempotency_    │
│                  │       │  keys            │
└──────────────────┘       └──────────────────┘

┌──────────────────┐
│  audit_logs       │
│                  │
└──────────────────┘
```

### 4.2 Table Definitions

#### merchants

```sql
CREATE TABLE merchants (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    business_name               VARCHAR(255) NOT NULL,
    website                     VARCHAR(512),
    merchant_category_code      VARCHAR(4),
    timezone                    VARCHAR(64),

    -- CyberSource identifiers
    cs_merchant_org_id          VARCHAR(25) UNIQUE NOT NULL,
    cs_transacting_org_id       VARCHAR(25) UNIQUE,
    cs_portfolio_org_id         VARCHAR(25) NOT NULL,
    cs_boarding_registration_id VARCHAR(64),
    cs_boarding_package_id      VARCHAR(64),

    -- Status
    boarding_status             VARCHAR(20) NOT NULL DEFAULT 'PENDING',
        -- PENDING, PROCESSING, SUCCESS, PARTIAL, FAILURE
    organization_status         VARCHAR(10) NOT NULL DEFAULT 'DRAFT',
        -- DRAFT, TEST, LIVE

    -- Address
    address_line1               VARCHAR(255) NOT NULL,
    address_line2               VARCHAR(255),
    city                        VARCHAR(100) NOT NULL,
    state                       VARCHAR(50),
    postal_code                 VARCHAR(20),
    country                     CHAR(2) NOT NULL,

    -- Contacts (stored as JSONB for flexibility)
    business_contact            JSONB NOT NULL,
    technical_contact           JSONB,
    emergency_contact           JSONB,

    -- Metadata
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT chk_boarding_status CHECK (
        boarding_status IN ('PENDING','PROCESSING','SUCCESS','PARTIAL','FAILURE')
    ),
    CONSTRAINT chk_org_status CHECK (
        organization_status IN ('DRAFT','TEST','LIVE')
    )
);

CREATE INDEX idx_merchants_cs_merchant_org ON merchants(cs_merchant_org_id);
CREATE INDEX idx_merchants_boarding_status ON merchants(boarding_status);
CREATE INDEX idx_merchants_created_at ON merchants(created_at);
```

#### merchant_products

```sql
CREATE TABLE merchant_products (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    merchant_id     UUID NOT NULL REFERENCES merchants(id) ON DELETE CASCADE,
    product_name    VARCHAR(50) NOT NULL,
        -- UNIFIED_CHECKOUT, CARD_PROCESSING, TOKEN_MANAGEMENT, REPORTING, etc.
    status          VARCHAR(20) NOT NULL DEFAULT 'PENDING',
        -- PENDING, ENABLED, FAILED, DISABLED
    cs_template_id  VARCHAR(64),
    configuration   JSONB,
    error_message   TEXT,
    enabled_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    UNIQUE (merchant_id, product_name)
);

CREATE INDEX idx_merchant_products_merchant ON merchant_products(merchant_id);
```

#### transactions

```sql
CREATE TABLE transactions (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    merchant_id             UUID NOT NULL REFERENCES merchants(id),

    -- Our identifiers
    order_reference         VARCHAR(100) NOT NULL,
    idempotency_key         VARCHAR(100) UNIQUE,

    -- CyberSource identifiers
    cs_transaction_id       VARCHAR(64),
    cs_reconciliation_id    VARCHAR(64),
    cs_approval_code        VARCHAR(20),

    -- Transaction details
    type                    VARCHAR(20) NOT NULL,
        -- AUTHORIZATION, SALE, CAPTURE, REFUND, VOID, REVERSAL, CREDIT
    status                  VARCHAR(20) NOT NULL DEFAULT 'PENDING',
        -- PENDING, AUTHORIZED, CAPTURED, SETTLED, DECLINED, VOIDED,
        -- REVERSED, REFUNDED, FAILED, SERVER_ERROR
    amount                  DECIMAL(12,2) NOT NULL,
    authorized_amount       DECIMAL(12,2),
    captured_amount         DECIMAL(12,2) DEFAULT 0,
    refunded_amount         DECIMAL(12,2) DEFAULT 0,
    currency                CHAR(3) NOT NULL,

    -- Payment method (token reference, never raw card data)
    payment_token_id        UUID REFERENCES payment_tokens(id),
    card_last_four          CHAR(4),
    card_network            VARCHAR(20),

    -- Parent transaction (for captures, refunds, voids linked to an auth)
    parent_transaction_id   UUID REFERENCES transactions(id),

    -- Processor response
    processor_response_code VARCHAR(10),
    processor_message       TEXT,
    avs_code                VARCHAR(5),
    cvn_code                VARCHAR(5),

    -- Error details (for declined/failed)
    decline_reason          VARCHAR(50),
    error_details           JSONB,

    -- Timestamps
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    settled_at              TIMESTAMPTZ,

    CONSTRAINT chk_txn_type CHECK (
        type IN ('AUTHORIZATION','SALE','CAPTURE','REFUND','VOID','REVERSAL','CREDIT')
    )
);

CREATE INDEX idx_transactions_merchant ON transactions(merchant_id);
CREATE INDEX idx_transactions_order_ref ON transactions(merchant_id, order_reference);
CREATE INDEX idx_transactions_cs_txn_id ON transactions(cs_transaction_id);
CREATE INDEX idx_transactions_parent ON transactions(parent_transaction_id);
CREATE INDEX idx_transactions_status ON transactions(status);
CREATE INDEX idx_transactions_created ON transactions(created_at);
CREATE INDEX idx_transactions_idempotency ON transactions(idempotency_key);
```

#### transaction_events

```sql
CREATE TABLE transaction_events (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    transaction_id      UUID NOT NULL REFERENCES transactions(id) ON DELETE CASCADE,
    event_type          VARCHAR(30) NOT NULL,
        -- CREATED, AUTHORIZED, CAPTURED, DECLINED, VOIDED, REVERSED,
        -- REFUNDED, SETTLED, FAILED, WEBHOOK_RECEIVED
    previous_status     VARCHAR(20),
    new_status          VARCHAR(20) NOT NULL,
    amount              DECIMAL(12,2),
    cs_transaction_id   VARCHAR(64),
    cs_response         JSONB,       -- full CyberSource response (PAN masked)
    source              VARCHAR(20) NOT NULL DEFAULT 'API',
        -- API, WEBHOOK, SYSTEM
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_txn_events_transaction ON transaction_events(transaction_id);
CREATE INDEX idx_txn_events_created ON transaction_events(created_at);
```

#### payment_tokens

```sql
CREATE TABLE payment_tokens (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    merchant_id             UUID NOT NULL REFERENCES merchants(id),
    customer_id             VARCHAR(100),       -- our internal customer ID

    -- CyberSource TMS identifiers
    cs_customer_token_id    VARCHAR(64),
    cs_payment_instrument_id VARCHAR(64),
    cs_instrument_identifier_id VARCHAR(64),

    -- Masked card info (never store full PAN)
    card_last_four          CHAR(4) NOT NULL,
    card_network            VARCHAR(20) NOT NULL,
    card_expiry_month       SMALLINT,
    card_expiry_year        SMALLINT,
    cardholder_name         VARCHAR(100),

    -- Status
    is_active               BOOLEAN NOT NULL DEFAULT TRUE,
    is_default              BOOLEAN NOT NULL DEFAULT FALSE,

    -- Metadata
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deactivated_at          TIMESTAMPTZ
);

CREATE INDEX idx_tokens_merchant_customer ON payment_tokens(merchant_id, customer_id);
CREATE INDEX idx_tokens_cs_instrument ON payment_tokens(cs_payment_instrument_id);
CREATE INDEX idx_tokens_active ON payment_tokens(is_active) WHERE is_active = TRUE;
```

#### webhook_events

```sql
CREATE TABLE webhook_events (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cs_webhook_id       VARCHAR(64),
    event_type          VARCHAR(100) NOT NULL,
    product_id          VARCHAR(50) NOT NULL,
    organization_id     VARCHAR(25),

    -- Processing
    status              VARCHAR(20) NOT NULL DEFAULT 'RECEIVED',
        -- RECEIVED, PROCESSING, PROCESSED, FAILED, SKIPPED
    retry_count         SMALLINT NOT NULL DEFAULT 0,
    error_message       TEXT,

    -- Payload (MLE-decrypted)
    payload             JSONB NOT NULL,
    signature_valid     BOOLEAN NOT NULL,

    -- Correlation
    transaction_id      UUID REFERENCES transactions(id),
    merchant_id         UUID REFERENCES merchants(id),

    received_at         TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    processed_at        TIMESTAMPTZ
);

CREATE INDEX idx_webhook_events_type ON webhook_events(event_type);
CREATE INDEX idx_webhook_events_status ON webhook_events(status);
CREATE INDEX idx_webhook_events_received ON webhook_events(received_at);
```

#### idempotency_keys

```sql
CREATE TABLE idempotency_keys (
    key                 VARCHAR(100) PRIMARY KEY,
    transaction_id      UUID REFERENCES transactions(id),
    response_status     SMALLINT NOT NULL,
    response_body       JSONB NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at          TIMESTAMPTZ NOT NULL DEFAULT NOW() + INTERVAL '24 hours'
);

CREATE INDEX idx_idempotency_expires ON idempotency_keys(expires_at);
```

#### audit_logs

```sql
CREATE TABLE audit_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entity_type     VARCHAR(30) NOT NULL,   -- MERCHANT, TRANSACTION, TOKEN
    entity_id       UUID NOT NULL,
    action          VARCHAR(30) NOT NULL,   -- CREATE, UPDATE, DELETE, STATUS_CHANGE
    actor           VARCHAR(100),           -- user or system identifier
    changes         JSONB,                  -- before/after diff
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_audit_entity ON audit_logs(entity_type, entity_id);
CREATE INDEX idx_audit_created ON audit_logs(created_at);
```

---

## 5. Domain Model Mapping

### 5.1 Merchant Onboarding -- Our Model to CyberSource

| Our Field | CyberSource Field | Transform |
|---|---|---|
| `businessName` | `organizationInformation.businessInformation.name` | Direct |
| `website` | `organizationInformation.businessInformation.websiteUrl` | Direct |
| `merchantCategoryCode` | `organizationInformation.businessInformation.merchantCategoryCode` | Direct |
| `timezone` | `organizationInformation.businessInformation.timeZone` | Direct |
| `address.line1` | `...businessInformation.address.address1` | Direct |
| `address.city` | `...businessInformation.address.locality` | Direct |
| `address.state` | `...businessInformation.address.administrativeArea` | Direct |
| `address.postalCode` | `...businessInformation.address.postalCode` | Direct |
| `address.country` | `...businessInformation.address.country` | Direct |
| `contacts.business.firstName` | `...businessContact.firstName` | Direct |
| `contacts.business.phone` | `...businessContact.phoneNumber` | Strip formatting |
| `contacts.business.email` | `...businessContact.email` | Direct |
| (auto-generated) | `organizationInformation.organizationId` | Generate: `{sanitized_name}_{random_suffix}` (6-25 chars) |
| (hardcoded) | `organizationInformation.type` | `"MERCHANT"` for first call, `"TRANSACTING"` for second |
| (hardcoded) | `organizationInformation.configurable` | `true` |
| (from config) | `organizationInformation.parentOrganizationId` | Our portfolio org ID from config |
| (hardcoded) | `registrationInformation.boardingFlow` | `"ENTERPRISE"` |
| `products[]` | `productInformation.selectedProducts` | Map enum to nested CyberSource product structure |

### 5.2 Product Name Mapping

| Our Enum | CyberSource Path |
|---|---|
| `UNIFIED_CHECKOUT` | `payments.unifiedCheckout` |
| `CUSTOMER_INVOICING` | `payments.customerInvoicing` |
| `REPORTING` | `payments.reporting` |
| `RECURRING_BILLING` | `payments.recurringBilling` |
| `TOKEN_MANAGEMENT` | `commerceSolutions.tokenManagement` |
| `CARD_PROCESSING` | `payments.cardProcessing` |
| `DECISION_MANAGER` | `riskProducts.decisionManager` |
| `PAYER_AUTH` | `riskProducts.payerAuthentication` |
| `VIRTUAL_TERMINAL` | `payments.virtualTerminal` |

### 5.3 Payment Authorization -- Our Model to CyberSource

| Our Field | CyberSource Field | Transform |
|---|---|---|
| `orderReference` | `clientReferenceInformation.code` | Direct |
| `amount` | `orderInformation.amountDetails.totalAmount` | Decimal to string |
| `currency` | `orderInformation.amountDetails.currency` | Direct (ISO 4217) |
| `paymentMethod.tokenId` | Lookup `cs_payment_instrument_id` from `payment_tokens` table | DB lookup, then set in `paymentInformation.paymentInstrument.id` |
| `billing.firstName` | `orderInformation.billTo.firstName` | Direct |
| `billing.address.line1` | `orderInformation.billTo.address1` | Direct |
| `billing.address.city` | `orderInformation.billTo.locality` | Direct |
| `billing.address.state` | `orderInformation.billTo.administrativeArea` | Direct |

### 5.4 CyberSource Response to Our Model

| CyberSource Field | Our Field | Transform |
|---|---|---|
| `id` | `cs_transaction_id` | Direct |
| `status` | `status` | Map: `AUTHORIZED`->`AUTHORIZED`, `PENDING`->`CAPTURED` (for captures) |
| `processorInformation.responseCode` | `processor_response_code` | Direct |
| `processorInformation.approvalCode` | `cs_approval_code` | Direct |
| `reconciliationId` | `cs_reconciliation_id` | Direct |
| `processorInformation.avs.code` | `avs_code` | Direct |
| `errorInformation.reason` | `decline_reason` | Direct |
| `_links` | `availableActions` | Extract keys: capture->CAPTURE, reversal->REVERSE, void->VOID |

### 5.5 Transaction Status Mapping

| CyberSource Status | Our Status | Notes |
|---|---|---|
| `AUTHORIZED` | `AUTHORIZED` | Auth approved, funds on hold |
| `PENDING` (capture) | `CAPTURED` | Capture submitted for settlement |
| `PENDING` (refund) | `REFUNDED` | Refund submitted |
| `DECLINED` | `DECLINED` | Issuer declined |
| `REVERSED` | `REVERSED` | Auth reversal succeeded |
| `VOIDED` | `VOIDED` | Transaction voided pre-settlement |
| `INVALID_REQUEST` | `FAILED` | Validation error |
| `SERVER_ERROR` | `SERVER_ERROR` | CyberSource system error, retry eligible |

---

## 6. Authentication & Security

### 6.1 CyberSource Authentication: JWT with P12 Certificate

We use JWT with P12 certificates exclusively (ADR-1). The SDK handles token construction automatically. Key parameters:

- **Algorithm:** RS256
- **Token lifetime:** Max 2 minutes
- **Replay prevention:** UUID v4 `jti` claim per request
- **Digest:** SHA-256 of request body (POST/PUT/PATCH only)
- **MLE:** Enabled (ADR-2), encrypts both request and response payloads

Full JWT specification: [CyberSource JWT Docs](https://developer.cybersource.com/docs/cybs/en-us/platform/developer/all/rest/rest-getting-started/restgs-jwt-message-intro.html)

### 6.2 Our API Authentication

Our internal APIs use a separate auth layer (not CyberSource credentials):

| Aspect | Implementation |
|---|---|
| Method | OAuth 2.0 Bearer tokens (our own identity provider) |
| Token validation | API Gateway validates JWT before routing to services |
| Scopes | `merchants:read`, `merchants:write`, `payments:read`, `payments:write`, `tokens:manage` |
| Rate limiting | Per-tenant, enforced at API Gateway |

### 6.3 Key Management Lifecycle

```
Generate P12 cert in Business Center (12-month expiry)
  │
  ├── Store in Secrets Vault (AWS Secrets Manager / HashiCorp Vault)
  │
  ├── SDK loads cert path + password from vault at startup
  │
  ├── Monitor: Alert at 60 days, 30 days, 7 days before expiry
  │
  ├── Rotate: Generate new cert → update vault → rolling restart
  │
  └── Cleanup: Deactivate old cert in Business Center after rollover
```

**Separate keys per environment** -- test and production credentials never co-mingle.

### 6.4 Sensitive Data Masking Rules

| Data Type | Storage Rule | Logging Rule |
|---|---|---|
| Full PAN (card number) | **Never stored** | **Never logged** |
| Card last 4 digits | Stored in `payment_tokens.card_last_four` | Logged as `****1111` |
| CVV/Security code | **Never stored** | **Never logged** |
| P12 certificate password | Secrets vault only | **Never logged** |
| Shared secret | Secrets vault only | **Never logged** |
| Customer email | Stored encrypted at rest | Logged as `j***@example.com` |
| CyberSource transaction ID | Stored in plaintext | Logged in plaintext |
| Full CyberSource request body | **Not stored** | Logged with PAN/CVV stripped |
| Full CyberSource response body | Stored in `transaction_events.cs_response` | Logged with PAN stripped |

---

## 7. Merchant Onboarding Flow

### 7.1 Sequence Diagram

```
Client                Our API              Onboarding Service        CyberSource           Database
  │                      │                        │                       │                     │
  │  POST /api/v1/       │                        │                       │                     │
  │  merchants           │                        │                       │                     │
  │─────────────────────>│                        │                       │                     │
  │                      │  validate request      │                       │                     │
  │                      │  check idempotency     │                       │                     │
  │                      │───────────────────────>│                       │                     │
  │                      │                        │  INSERT merchant      │                     │
  │                      │                        │  (status=PENDING)     │                     │
  │                      │                        │──────────────────────────────────────────────>│
  │                      │                        │                       │                     │
  │                      │                        │  POST /boarding/v1/   │                     │
  │                      │                        │  registrations        │                     │
  │                      │                        │  (type=MERCHANT)      │                     │
  │                      │                        │──────────────────────>│                     │
  │                      │                        │      201 SUCCESS      │                     │
  │                      │                        │<──────────────────────│                     │
  │                      │                        │                       │                     │
  │                      │                        │  POST /boarding/v1/   │                     │
  │                      │                        │  registrations        │                     │
  │                      │                        │  (type=TRANSACTING    │                     │
  │                      │                        │   + products)         │                     │
  │                      │                        │──────────────────────>│                     │
  │                      │                        │      201 SUCCESS      │                     │
  │                      │                        │<──────────────────────│                     │
  │                      │                        │                       │                     │
  │                      │                        │  UPDATE merchant      │                     │
  │                      │                        │  (status=SUCCESS)     │                     │
  │                      │                        │──────────────────────────────────────────────>│
  │                      │                        │                       │                     │
  │                      │   201 Created          │                       │                     │
  │<─────────────────────│                        │                       │                     │
```

### 7.2 Boarding Error Recovery

| Scenario | Detection | Recovery |
|---|---|---|
| Merchant org created, transacting org fails | BRS returns FAILURE on second call | Retry transacting org creation with same parent |
| Org created, product enablement fails | BRS returns PARTIAL | Call PECS API to retry individual product enablement |
| CyberSource timeout (502) | HTTP status | Retry with exponential backoff; poll `GET /boarding/v1/registrations/{id}` for status |
| Duplicate org ID | 400 INVALID_DATA | Append incremented suffix to org ID and retry |
| Network failure mid-boarding | Connection error | Mark merchant as PARTIAL; expose retry endpoint |

### 7.3 Required Fields Reference

Full required fields: [CyberSource Required Fields](https://developer.cybersource.com/docs/cybs/en-us/boarding/user/all/rest/boarding/boarding-reg-intro/boarding-reg-create-merch-acct/boarding-reg-create-merch-api-intro/boarding-reg-create-merch-api/boarding-reg-create-merch-api-req-fields.html)

---

## 8. Payment Processing Flow

### 8.1 Transaction State Machine

```
                          ┌─────────┐
               ┌─────────>│ DECLINED │
               │          └─────────┘
               │
┌─────────┐    │    ┌────────────┐         ┌──────────┐         ┌──────────┐
│ PENDING  │───────>│ AUTHORIZED │────────>│ CAPTURED  │────────>│ SETTLED  │
└─────────┘  auth   └──────┬─────┘ capture └─────┬────┘ settle  └──────────┘
               │           │                     │
               │      ┌────┴─────┐          ┌────┴─────┐
               │      │ REVERSED │          │ REFUNDED │ (full or partial)
               │      └──────────┘          └────┬─────┘
               │           │                     │
               │      ┌────┴──┐             ┌────┴──┐
               └─────>│ VOIDED │             │ VOIDED │ (pre-settlement only)
                      └───────┘             └───────┘

               ┌──────────┐
               │ FAILED    │ (validation / system error)
               └──────────┘
```

**Allowed state transitions:**

| From | To | Trigger |
|---|---|---|
| PENDING | AUTHORIZED | Successful auth response |
| PENDING | DECLINED | Issuer decline |
| PENDING | FAILED | Validation or system error |
| AUTHORIZED | CAPTURED | Successful capture |
| AUTHORIZED | REVERSED | Successful auth reversal |
| AUTHORIZED | VOIDED | Successful void |
| CAPTURED | REFUNDED | Successful refund (partial updates `refunded_amount`) |
| CAPTURED | SETTLED | Settlement confirmation (webhook or reconciliation) |
| CAPTURED | VOIDED | Successful void (pre-settlement only) |
| REFUNDED | VOIDED | Void the refund (pre-settlement only) |

### 8.2 Sequence Diagram -- Auth-Then-Capture

```
Client           Our API          Payment Service       CyberSource         Database
  │                  │                   │                    │                  │
  │ POST /payments/  │                   │                    │                  │
  │ authorize        │                   │                    │                  │
  │─────────────────>│                   │                    │                  │
  │                  │ check idempotency │                    │                  │
  │                  │──────────────────>│                    │                  │
  │                  │                   │ INSERT transaction │                  │
  │                  │                   │ (status=PENDING)   │                  │
  │                  │                   │─────────────────────────────────────>│
  │                  │                   │                    │                  │
  │                  │                   │ POST /pts/v2/      │                  │
  │                  │                   │ payments           │                  │
  │                  │                   │───────────────────>│                  │
  │                  │                   │  201 AUTHORIZED    │                  │
  │                  │                   │<───────────────────│                  │
  │                  │                   │                    │                  │
  │                  │                   │ UPDATE transaction │                  │
  │                  │                   │ (status=AUTHORIZED)│                  │
  │                  │                   │ INSERT txn_event   │                  │
  │                  │                   │─────────────────────────────────────>│
  │                  │                   │                    │                  │
  │  201 Created     │                   │                    │                  │
  │<─────────────────│                   │                    │                  │
  │                  │                   │                    │                  │
  │   ... later ...  │                   │                    │                  │
  │                  │                   │                    │                  │
  │ POST /payments/  │                   │                    │                  │
  │ {id}/capture     │                   │                    │                  │
  │─────────────────>│                   │                    │                  │
  │                  │ validate state=   │                    │                  │
  │                  │ AUTHORIZED        │                    │                  │
  │                  │──────────────────>│                    │                  │
  │                  │                   │ POST /pts/v2/      │                  │
  │                  │                   │ payments/{id}/     │                  │
  │                  │                   │ captures           │                  │
  │                  │                   │───────────────────>│                  │
  │                  │                   │  201 PENDING       │                  │
  │                  │                   │<───────────────────│                  │
  │                  │                   │                    │                  │
  │                  │                   │ UPDATE transaction │                  │
  │                  │                   │ (status=CAPTURED)  │                  │
  │                  │                   │─────────────────────────────────────>│
  │  200 OK          │                   │                    │                  │
  │<─────────────────│                   │                    │                  │
```

### 8.3 Key Constraints

- Auth reversals must match the full authorized amount
- Follow-on refunds: within 60 days (180 days for Visa Platform Connect)
- Cannot refund a voided capture; cannot capture a reversed auth
- Partial captures supported (update `captured_amount` incrementally)
- Multiple partial refunds allowed (cumulative `refunded_amount` <= `captured_amount`)

---

## 9. Token Management

### 9.1 Flex Microform Card Capture Flow

```
Frontend                    Our Backend              CyberSource
  │                              │                        │
  │  1. GET /api/v1/tokens/      │                        │
  │     session                  │                        │
  │─────────────────────────────>│                        │
  │                              │  POST /flex/v2/sessions│
  │                              │───────────────────────>│
  │                              │     capture context    │
  │                              │<───────────────────────│
  │      session token           │                        │
  │<─────────────────────────────│                        │
  │                              │                        │
  │  2. Render Microform iframe  │                        │
  │     with session token       │                        │
  │  3. Customer enters card     │                        │
  │     data in iframe           │                        │
  │  4. Microform tokenizes      │                        │
  │     directly with CS ────────────────────────────────>│
  │     transient token  <────────────────────────────────│
  │                              │                        │
  │  5. POST /api/v1/tokens      │                        │
  │     { transientToken }       │                        │
  │─────────────────────────────>│                        │
  │                              │  Create TMS token      │
  │                              │───────────────────────>│
  │                              │  token IDs returned    │
  │                              │<───────────────────────│
  │                              │  INSERT payment_tokens │
  │      tok_x9y8z7             │                        │
  │<─────────────────────────────│                        │
```

Card data **never touches our servers** -- PCI SAQ-A compliance.

### 9.2 Token Hierarchy (CyberSource TMS)

```
Customer Token (cs_customer_token_id)
  ├── Payment Instrument (cs_payment_instrument_id) -- card + billing address
  │     └── Instrument Identifier (cs_instrument_identifier_id) -- tokenized PAN
  │           └── Network Token (optional, Visa/MC managed)
  └── Shipping Address (optional)
```

Our `payment_tokens` table stores references to all three CyberSource token IDs. Payment requests use the `cs_payment_instrument_id`.

---

## 10. Webhooks & Notifications

### 10.1 Webhook Processing Flow

```
CyberSource              Webhook Listener           Database              Internal Handlers
  │                           │                        │                        │
  │  POST /webhooks/          │                        │                        │
  │  cybersource              │                        │                        │
  │──────────────────────────>│                        │                        │
  │                           │  1. Validate HMAC sig  │                        │
  │                           │  2. Decrypt MLE payload│                        │
  │                           │  3. INSERT webhook_event                       │
  │                           │     (status=RECEIVED)  │                        │
  │                           │───────────────────────>│                        │
  │      200 OK               │                        │                        │
  │<──────────────────────────│                        │                        │
  │                           │                        │                        │
  │                           │  4. Dispatch to handler │                       │
  │                           │───────────────────────────────────────────────>│
  │                           │                        │  5. Update transaction │
  │                           │                        │<──────────────────────│
  │                           │  6. UPDATE webhook_event                       │
  │                           │     (status=PROCESSED) │                        │
  │                           │───────────────────────>│                        │
```

### 10.2 Event Handling Matrix

| Event Type | Handler Action |
|---|---|
| `payments.payments.accept` | Update transaction status to AUTHORIZED/CAPTURED |
| `payments.payments.review` | Flag transaction for manual review |
| `payments.captures.accept` | Update transaction status to SETTLED |
| `tms.token.pan_updated` | Update `payment_tokens.card_expiry_month/year` |
| `tms.networktoken.provisioned` | Log network token association |

### 10.3 Webhook Security

- **HMAC signature verification** on every incoming payload (shared secret)
- **MLE decryption** mandatory for `cardProcessing` events
- **Idempotency:** Deduplicate by `cs_webhook_id` before processing
- **Health check:** `GET /webhooks/cybersource/health` returns 200 (required by CyberSource)

### 10.4 Polling Fallback

If webhooks are delayed or missed, a scheduled job polls CyberSource for transaction status updates:

```
Every 5 minutes:
  SELECT transactions WHERE status IN ('AUTHORIZED','CAPTURED')
    AND updated_at < NOW() - INTERVAL '1 hour'
  FOR EACH: GET /pts/v2/payments/{cs_transaction_id}
    → reconcile status
```

---

## 11. Error Handling & Resilience

### 11.1 Retry Strategy

```
Retryable conditions:
  - HTTP 502 (Bad Gateway)
  - CyberSource status: SERVER_ERROR, PROCESSOR_UNAVAILABLE

Backoff: Exponential with jitter
  Attempt 1:  1s + random(0-500ms)
  Attempt 2:  2s + random(0-500ms)
  Attempt 3:  4s + random(0-500ms)
  Attempt 4:  8s + random(0-500ms)
  Max attempts: 4

Non-retryable:
  - HTTP 400 (Bad Request)
  - HTTP 401/403 (Auth failure)
  - DECLINED, INVALID_REQUEST, DUPLICATE_REQUEST
```

### 11.2 Circuit Breaker

```
State machine:
  CLOSED ──(5 consecutive failures)──> OPEN ──(30s timeout)──> HALF_OPEN
    ^                                                              │
    └──────────────────(1 success)─────────────────────────────────┘
                                          │
                            (1 failure)───> OPEN

When OPEN:
  - All CyberSource calls fail-fast with 503 Service Unavailable
  - Alert triggered immediately
```

### 11.3 Error Response Structure (Our API)

```json
{
  "error": {
    "code": "PAYMENT_DECLINED",
    "message": "The payment was declined by the card issuer.",
    "details": {
      "declineReason": "INSUFFICIENT_FUND",
      "processorResponseCode": "51"
    },
    "retryable": false,
    "paymentId": "pay_q1w2e3r4"
  }
}
```

### 11.4 Error Code Mapping

| CyberSource Reason | Our Error Code | HTTP Status | Retryable |
|---|---|---|---|
| `PROCESSOR_DECLINED` | `PAYMENT_DECLINED` | 402 | No |
| `EXPIRED_CARD` | `CARD_EXPIRED` | 402 | No |
| `INSUFFICIENT_FUND` | `INSUFFICIENT_FUNDS` | 402 | No |
| `CVN_NOT_MATCH` | `INVALID_CVV` | 402 | No |
| `MISSING_FIELD` | `VALIDATION_ERROR` | 400 | No |
| `INVALID_DATA` | `VALIDATION_ERROR` | 400 | No |
| `DUPLICATE_REQUEST` | `DUPLICATE_PAYMENT` | 409 | No |
| `PROCESSOR_UNAVAILABLE` | `SERVICE_UNAVAILABLE` | 503 | Yes |
| `SERVER_ERROR` | `UPSTREAM_ERROR` | 502 | Yes |
| Auth failure (401) | `CONFIGURATION_ERROR` | 500 | No (alert ops) |

---

## 12. Concurrency & Data Consistency

### 12.1 Preventing Double Captures

```sql
-- Use SELECT FOR UPDATE to lock the transaction row before capture
BEGIN;
  SELECT * FROM transactions
    WHERE id = $1 AND status = 'AUTHORIZED'
    FOR UPDATE SKIP LOCKED;

  -- If no row returned: already captured/voided/reversed → return 409 Conflict
  -- If row returned: proceed with CyberSource capture call

  UPDATE transactions SET status = 'CAPTURED', captured_amount = $2, updated_at = NOW()
    WHERE id = $1;
COMMIT;
```

### 12.2 Preventing Double Refunds Beyond Captured Amount

```sql
BEGIN;
  SELECT captured_amount, refunded_amount FROM transactions
    WHERE id = $1 AND status IN ('CAPTURED', 'REFUNDED')
    FOR UPDATE;

  -- Validate: refunded_amount + requested_refund <= captured_amount
  -- If exceeded → return 400 "Refund amount exceeds capturable balance"

  UPDATE transactions
    SET refunded_amount = refunded_amount + $2,
        status = CASE
          WHEN refunded_amount + $2 >= captured_amount THEN 'REFUNDED'
          ELSE status
        END,
        updated_at = NOW()
    WHERE id = $1;
COMMIT;
```

### 12.3 Idempotency Implementation

```
1. Client sends request with header: Idempotency-Key: idem_abc123def456

2. Lookup: SELECT * FROM idempotency_keys WHERE key = 'idem_abc123def456'
   - If found AND not expired → return cached response_body with response_status
   - If found AND expired → delete, treat as new

3. If not found:
   - INSERT INTO idempotency_keys (key) VALUES ('idem_abc123def456')
     ON CONFLICT DO NOTHING
   - If INSERT succeeded → process the request, then UPDATE with response
   - If INSERT conflict → concurrent duplicate, return 409

4. Redis fast-path (optional):
   - SETNX idempotency:idem_abc123def456 "processing" EX 300
   - If key exists → return cached or 409
```

### 12.4 Webhook Deduplication

```sql
-- Before processing a webhook:
INSERT INTO webhook_events (cs_webhook_id, event_type, product_id, payload, signature_valid)
  VALUES ($1, $2, $3, $4, $5)
  ON CONFLICT (cs_webhook_id) DO NOTHING
  RETURNING id;

-- If no row returned → duplicate webhook, skip processing
```

Add unique constraint:
```sql
ALTER TABLE webhook_events ADD CONSTRAINT uq_cs_webhook_id UNIQUE (cs_webhook_id);
```

---

## 13. Testing Strategy

### 13.1 Test Pyramid

```
          ┌───────────┐
          │   E2E     │  5-10 scenarios
          │  Tests    │  Real sandbox calls
          ├───────────┤
          │Integration│  20-30 scenarios
          │  Tests    │  SDK mock + DB
          ├───────────┤
          │  Unit     │  100+ tests
          │  Tests    │  Pure logic, no I/O
          └───────────┘
```

### 13.2 Unit Tests

| Area | What to Test | Mocking |
|---|---|---|
| Domain model mapping | Our model → CyberSource request mapping | None (pure transforms) |
| Response mapping | CyberSource response → our model | None (pure transforms) |
| State machine | Valid/invalid state transitions | None |
| Validation | Required fields, format validation | None |
| Idempotency logic | Cache hit/miss/expired scenarios | In-memory store |
| Error mapping | CyberSource error → our error code | None |

### 13.3 Integration Tests

| Area | What to Test | Dependencies |
|---|---|---|
| CyberSource client layer | SDK call construction, auth headers | Mocked HTTP responses (WireMock) |
| Database operations | CRUD, constraints, concurrent access | Real PostgreSQL (testcontainers) |
| Webhook processing | Signature validation, event dispatch | Mocked payloads |
| Idempotency | DB + Redis interaction | Real PostgreSQL + Redis (testcontainers) |
| Circuit breaker | State transitions, recovery | Mocked failures |

### 13.4 E2E Tests (Sandbox)

Run against the CyberSource sandbox (`apitest.cybersource.com`):

| Scenario | Steps | Expected Outcome |
|---|---|---|
| Happy path: auth + capture | Authorize → Capture | Both succeed, transaction status = CAPTURED |
| Auth + void | Authorize → Void | Auth voided, status = VOIDED |
| Auth + reversal | Authorize → Reverse | Auth reversed, status = REVERSED |
| Sale (one-step) | Sale | Status = CAPTURED |
| Capture + full refund | Auth → Capture → Refund (full amount) | refunded_amount = captured_amount |
| Capture + partial refund | Auth → Capture → Refund (50%) | refunded_amount = 50% of captured |
| Declined card | Auth with test decline card | Status = DECLINED, decline_reason populated |
| Duplicate request | Send same idempotency key twice | Second call returns cached response |
| Merchant onboarding | Create merchant + transacting org | boarding_status = SUCCESS |
| Token lifecycle | Create session → tokenize → pay with token | Payment succeeds with token |

### 13.5 Test Data

| Purpose | Card Number | Behavior |
|---|---|---|
| Successful auth | `4111111111111111` (Visa) | Always approved |
| Successful auth | `5555555555554444` (MC) | Always approved |
| Decline | `4000000000000002` | Always declined |

Full test card list: [CyberSource Testing Guide](https://developer.cybersource.com/hello-world/testing-guide.html)

### 13.6 Sandbox Restrictions

- No real PII; use synthetic test data only
- No load testing permitted
- Sandbox may have availability windows; E2E tests should tolerate intermittent 502s

---

## 14. Deployment Architecture

### 14.1 Infrastructure Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        Cloud Provider (AWS / GCP / Azure)        │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    VPC / Virtual Network                   │   │
│  │                                                           │   │
│  │  ┌─────────────┐    ┌─────────────────────────────────┐  │   │
│  │  │ API Gateway  │───>│  Container Orchestration (K8s)   │  │   │
│  │  │ / ALB       │    │                                  │  │   │
│  │  └─────────────┘    │  ┌────────────────────────────┐ │  │   │
│  │                     │  │ Onboarding Service (2 pods) │ │  │   │
│  │                     │  ├────────────────────────────┤ │  │   │
│  │                     │  │ Payment Service (3 pods)    │ │  │   │
│  │                     │  ├────────────────────────────┤ │  │   │
│  │                     │  │ Webhook Listener (2 pods)   │ │  │   │
│  │                     │  └────────────────────────────┘ │  │   │
│  │                     └─────────────────────────────────┘  │   │
│  │                                                           │   │
│  │  ┌──────────────┐  ┌──────────┐  ┌───────────────────┐  │   │
│  │  │ PostgreSQL    │  │ Redis    │  │ Secrets Manager    │  │   │
│  │  │ (primary +    │  │ (cluster)│  │ / Vault           │  │   │
│  │  │  read replica)│  │          │  │                   │  │   │
│  │  └──────────────┘  └──────────┘  └───────────────────┘  │   │
│  │                                                           │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### 14.2 Service Scaling

| Service | Min Pods | Max Pods | Scaling Trigger |
|---|---|---|---|
| Onboarding Service | 2 | 5 | CPU > 70% or RPS > 50 |
| Payment Service | 3 | 10 | CPU > 60% or RPS > 200 |
| Webhook Listener | 2 | 5 | Queue depth > 100 |

### 14.3 Database Configuration

| Parameter | Value | Rationale |
|---|---|---|
| Instance type | db.r6g.xlarge (or equivalent) | 4 vCPU, 32 GB RAM for transaction workload |
| Storage | 500 GB gp3, auto-scaling | Transaction data growth |
| Read replicas | 1 (same region) | Offload read queries (payment history, merchant listing) |
| Backups | Daily automated, 30-day retention | Compliance and DR |
| Encryption | AES-256 at rest, TLS in transit | PCI requirement |
| Connection pooling | PgBouncer, max 100 connections per service | Prevent connection exhaustion |

### 14.4 Network Security

| Rule | From | To | Port |
|---|---|---|---|
| Ingress | Internet | API Gateway | 443 (HTTPS) |
| Ingress | CyberSource webhook IPs | Webhook Listener | 443 |
| Internal | Services | PostgreSQL | 5432 |
| Internal | Services | Redis | 6379 |
| Egress | Services | CyberSource APIs | 443 |
| Egress | Services | Secrets Manager | 443 |
| Blocked | All | All other | * |

---

## 15. Configuration Management

### 15.1 Environment-Specific Configuration

| Config Key | Test/Sandbox | Production |
|---|---|---|
| `cybersource.baseUrl` | `https://apitest.cybersource.com` | `https://api.cybersource.com` |
| `cybersource.flexBaseUrl` | `https://testflex.cybersource.com` | `https://flex.cybersource.com` |
| `cybersource.merchantId` | `<test_merchant_id>` | `<prod_merchant_id>` |
| `cybersource.portfolioOrgId` | `<test_portfolio_id>` | `<prod_portfolio_id>` |
| `cybersource.mleEnabled` | `true` | `true` |
| `cybersource.authType` | `JWT` | `JWT` |

### 15.2 Secrets (Vault-Managed, Never in Code/Config Files)

| Secret | Vault Path | Rotation |
|---|---|---|
| P12 certificate file | `secret/cybersource/{env}/p12_cert` | Every 11 months |
| P12 password | `secret/cybersource/{env}/p12_password` | With cert rotation |
| P12 key ID (serial number) | `secret/cybersource/{env}/key_id` | With cert rotation |
| MLE response key | `secret/cybersource/{env}/mle_key` | Annually |
| Webhook shared secret | `secret/cybersource/{env}/webhook_secret` | Annually |
| OAuth client ID | `secret/cybersource/{env}/oauth_client_id` | On regeneration |
| OAuth client secret | `secret/cybersource/{env}/oauth_client_secret` | On regeneration |
| Database connection string | `secret/database/{env}/url` | On password rotation |

### 15.3 Feature Flags

| Flag | Default | Purpose |
|---|---|---|
| `ff.mle.enabled` | `true` | Toggle MLE encryption (for debugging) |
| `ff.webhooks.enabled` | `true` | Enable/disable webhook processing |
| `ff.polling.fallback.enabled` | `true` | Enable polling fallback for missed webhooks |
| `ff.circuit_breaker.enabled` | `true` | Enable/disable circuit breaker |
| `ff.partial_captures.enabled` | `false` | Gate partial capture feature rollout |

---

## 16. Observability & Monitoring

### 16.1 Structured Logging Format

```json
{
  "timestamp": "2026-07-02T10:35:00.123Z",
  "level": "INFO",
  "service": "payment-service",
  "traceId": "abc123",
  "spanId": "def456",
  "event": "cybersource.payment.authorized",
  "merchantId": "mcht_a1b2c3d4",
  "transactionId": "pay_q1w2e3r4",
  "csTransactionId": "6485004068966546103093",
  "amount": 102.21,
  "currency": "USD",
  "status": "AUTHORIZED",
  "latencyMs": 342,
  "cardLast4": "1111"
}
```

**Masking rules:** PAN, CVV, full names, and email addresses are **never** logged in plaintext. See Section 6.4 for full masking rules.

### 16.2 Key Metrics

| Metric | Type | Alert Threshold |
|---|---|---|
| `cs.payment.auth.success_rate` | Gauge (%) | < 95% over 5 min |
| `cs.payment.auth.latency_p99` | Histogram (ms) | > 3000ms over 5 min |
| `cs.payment.decline_rate` | Gauge (%) | > 15% over 15 min |
| `cs.api.error_rate_5xx` | Counter (rate) | > 5/min over 5 min |
| `cs.circuit_breaker.state` | Gauge (0/1/2) | State = OPEN |
| `cs.webhook.processing_lag` | Histogram (ms) | > 60000ms |
| `cs.webhook.failure_rate` | Gauge (%) | > 5% over 10 min |
| `cs.boarding.failure_rate` | Gauge (%) | > 10% over 1 hour |
| `cs.key.days_until_expiry` | Gauge (days) | < 30 days |
| `db.connection_pool.usage` | Gauge (%) | > 80% |

### 16.3 Dashboards

| Dashboard | Panels |
|---|---|
| Payment Operations | Auth success rate, decline breakdown by reason, latency P50/P95/P99, volume by card network |
| Merchant Onboarding | Boarding success/partial/failure counts, average boarding duration, product enablement status |
| System Health | Circuit breaker state, error rates, CyberSource API latency, webhook processing lag |
| Security | Auth failures, key expiry countdown, MLE errors, signature validation failures |

### 16.4 Alerting Tiers

| Severity | Condition | Response |
|---|---|---|
| **P1 - Critical** | Circuit breaker OPEN; auth success rate < 80%; key expired | Page on-call immediately |
| **P2 - High** | Auth success rate < 95%; 5xx error rate > 5/min; webhook lag > 5 min | Slack alert, investigate within 30 min |
| **P3 - Medium** | Decline rate > 15%; key expiry < 30 days; boarding failures > 10% | Slack alert, investigate within 4 hours |
| **P4 - Low** | Latency P99 > 2s; connection pool > 70% | Dashboard review, next business day |

---

## 17. Compliance & Data Governance

### 17.1 PCI DSS

| Requirement | Implementation |
|---|---|
| Card data capture | Flex Microform (SAQ-A) -- card data never touches our servers |
| Card data storage | **Never stored**; only TMS token references and last-4 digits |
| Card data in transit | TLS 1.2+ to CyberSource + MLE payload encryption |
| Card data in logs | Fully masked -- PAN, CVV never logged |
| Access control | Role-based access; secrets vault for credentials |
| Audit trail | `audit_logs` table tracks all operations |

### 17.2 GDPR / Data Privacy

| Requirement | Implementation |
|---|---|
| Data minimization | Store only what's needed: token refs, masked card info, transaction records |
| Right to erasure | DELETE cascade: `payment_tokens` → deactivate tokens in CyberSource TMS → anonymize transaction records |
| Data retention | Transactions: 7 years (financial regulation). Audit logs: 7 years. Webhook events: 90 days. Idempotency keys: 24 hours |
| Data location | PostgreSQL in region matching merchant's jurisdiction |
| Consent | Card tokenization requires explicit customer consent (managed by frontend) |
| Breach notification | 72-hour notification process documented in incident response plan |

### 17.3 Data Retention & Cleanup

```sql
-- Scheduled cleanup jobs

-- Purge expired idempotency keys (runs hourly)
DELETE FROM idempotency_keys WHERE expires_at < NOW();

-- Purge old webhook events (runs daily)
DELETE FROM webhook_events WHERE received_at < NOW() - INTERVAL '90 days';

-- Anonymize old transactions (runs monthly) -- preserve for financial compliance
UPDATE transactions
  SET card_last_four = 'XXXX',
      billing_email = NULL
  WHERE created_at < NOW() - INTERVAL '7 years';
```

### 17.4 CyberSource Rate Limits

CyberSource does not publish hard rate limits but enforces fair-use throttling. Our safeguards:

| Control | Implementation |
|---|---|
| Client-side rate limiting | Max 100 CyberSource API calls/sec per merchant |
| Queue-based boarding | Merchant boarding requests queued, processed serially per portfolio |
| Bulk operation throttle | Max 10 concurrent boarding registrations |

---

## 18. Disaster Recovery & Rollback

### 18.1 Failure Scenarios & Recovery

| Scenario | Impact | Recovery Procedure |
|---|---|---|
| **CyberSource outage** | No new payments processed | Circuit breaker opens; queue payments for retry; surface 503 to clients |
| **Database failure** | All operations halt | Failover to read replica (promote to primary); restore from backup if needed |
| **Partial boarding failure** | Merchant stuck in PARTIAL state | Retry failed product enablement via PECS; manual intervention endpoint |
| **Key expiry (unnoticed)** | All API calls return 401 | Generate new P12 in Business Center; update vault; rolling restart |
| **Webhook endpoint down** | Missed event notifications | CyberSource retries; polling fallback picks up after 1 hour |
| **Bad deployment** | Service errors | Rollback container image to previous version; DB migrations are backwards-compatible |

### 18.2 Database Migration Safety

- All migrations must be **backwards-compatible** (no column renames or drops in the same release)
- Blue-green deployment: old and new code must work with the same schema
- Drop deprecated columns only after 2 release cycles

### 18.3 Rollback Procedure

```
1. Detect: Monitoring alerts fire (P1/P2)
2. Decide: On-call confirms rollback needed
3. Execute:
   a. kubectl rollout undo deployment/<service-name>
   b. Verify health checks pass
   c. Run smoke test suite against rolled-back version
4. Notify: Post incident in #incidents channel
5. RCA: Root cause analysis within 48 hours
```

### 18.4 Data Reconciliation

Daily reconciliation job compares our transaction records against CyberSource reporting:

```
1. Fetch settlement report from CyberSource Reporting API
2. Compare each transaction: our status vs CyberSource status
3. Flag mismatches for manual review
4. Auto-correct status for known safe transitions (e.g., CAPTURED → SETTLED)
```

---

## 19. SLA & SLO Definitions

### 19.1 Service Level Objectives

| Metric | Target | Measurement Window |
|---|---|---|
| **Payment API availability** | 99.95% | Monthly (excludes planned maintenance) |
| **Payment auth latency (P50)** | < 500ms | Rolling 5 min |
| **Payment auth latency (P99)** | < 2000ms | Rolling 5 min |
| **Merchant boarding success rate** | > 98% | Weekly |
| **Webhook processing latency** | < 5s from receipt to completion | Rolling 10 min |
| **Webhook processing success rate** | > 99% | Daily |
| **Data reconciliation accuracy** | 100% | Daily |

### 19.2 Error Budgets

| SLO | Error Budget (monthly) | Policy |
|---|---|---|
| 99.95% availability | 21.6 minutes downtime | Below budget: normal releases. Above budget: freeze non-critical changes |
| Auth latency P99 < 2s | 0.1% of requests > 2s (~43 per 43,200) | Investigate when > 50% of budget consumed |

### 19.3 External Dependencies

| Dependency | Expected Availability | Our Mitigation |
|---|---|---|
| CyberSource API | 99.9% (per their SLA) | Circuit breaker, retry, queue |
| PostgreSQL (managed) | 99.95% | Read replica failover, backups |
| Redis (managed) | 99.9% | Graceful degradation (skip cache, use DB) |
| Secrets Vault | 99.9% | Cache secrets locally with TTL |

---

## 20. Risks & Mitigations

| # | Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|---|
| 1 | HTTP Signature deprecation (Sept 2026) | Auth failures | High (deadline) | JWT from day one (ADR-1) |
| 2 | MLE mandate (Sept 2026) | API calls rejected | High (deadline) | MLE enabled from Phase 1 (ADR-2) |
| 3 | P12 certificate expiry | Auth failures | Medium | Automated monitoring + 30-day alert (Section 16.2) |
| 4 | CyberSource API outage | Payments blocked | Low | Circuit breaker + queue + 503 response (Section 11) |
| 5 | Partial boarding | Merchant unusable | Medium | PECS retry logic + manual resolution endpoint (Section 7.2) |
| 6 | Webhook delivery failure | Stale transaction state | Medium | Polling fallback every 5 min (Section 10.4) |
| 7 | PCI compliance gap | Fines, reputation | High | Flex Microform only, never handle raw card data (ADR-6) |
| 8 | Double charge (concurrency) | Financial loss, customer trust | Medium | DB-level locking + idempotency (Section 12) |
| 9 | Sandbox vs production differences | Go-live failures | Medium | E2E tests in sandbox, identical code paths (Section 13) |
| 10 | Data breach | Regulatory penalties | Low | Encryption at rest/transit, masking, access control (Sections 6, 17) |

---

## 21. Implementation Phases

### Phase 1 -- Foundation

- Set up sandbox environment and API credentials (P12 cert)
- Implement CyberSource client layer (SDK wrapper with JWT, MLE, retry, circuit breaker)
- Database schema migration (all tables)
- Build Payment Service: authorize + capture + sale
- Integrate Flex Microform for card capture
- Implement idempotency layer
- Unit + integration test suites
- Logging, metrics, and base dashboard

### Phase 2 -- Merchant Onboarding

- Build Merchant Onboarding Service (BRS + PECS integration)
- Org hierarchy management (create, query, update)
- Product enablement with error recovery
- Boarding status tracking and retry logic
- Onboarding API endpoints + integration tests

### Phase 3 -- Full Payment Operations

- Add refund, void, reversal operations
- Partial capture and partial refund support
- TMS token lifecycle (create, list, delete)
- Webhook listener with signature validation and MLE decryption
- Polling fallback job
- E2E test suite against sandbox

### Phase 4 -- Production Readiness

- Production credential provisioning
- Key rotation automation
- PCI SAQ-A self-assessment
- Data reconciliation job
- Alert tuning and runbook documentation
- Load testing (against our services, not CyberSource sandbox)
- Security review and penetration testing
- Go-live cutover and smoke tests

---

## 22. Appendix

### 22.1 CyberSource Migration Timeline

| Date | Mandate |
|---|---|
| April 2024 | HTTP Signature `(request-target)` parenthesis requirement relaxed |
| September 2025 | SOAP API must use P12 certificates |
| February 2026 | Updated JWT construction requirements |
| **September 2026** | **HTTP Signature deprecated; JWT + MLE mandatory** |

### 22.2 Reference Links

| Resource | URL |
|---|---|
| API Reference (live console) | https://developer.cybersource.com/api-reference-assets/index.html |
| Boarding Developer Guide | https://developer.cybersource.com/docs/cybs/en-us/boarding/developer/all/rest/boarding.html |
| Boarding Required Fields | https://developer.cybersource.com/docs/cybs/en-us/boarding/user/all/rest/boarding/boarding-reg-intro/boarding-reg-create-merch-acct/boarding-reg-create-merch-api-intro/boarding-reg-create-merch-api/boarding-reg-create-merch-api-req-fields.html |
| Payment Processing Guide | https://developer.cybersource.com/docs/cybs/en-us/payments/developer/ctv/rest/payments.html |
| TMS Developer Guide | https://developer.cybersource.com/docs/cybs/en-us/tms/developer/ctv/rest/tms.html |
| JWT Authentication | https://developer.cybersource.com/docs/cybs/en-us/platform/developer/all/rest/rest-getting-started/restgs-jwt-message-intro.html |
| OAuth 2.0 Guide | https://developer.cybersource.com/docs/cybs/en-us/oauth/developer/all/rest/oauth.html |
| REST SDKs (GitHub) | https://developer.cybersource.com/resources/rest-api-sdks.html |
| Webhooks Guide | https://developer.cybersource.com/docs/cybs/en-us/webhooks/implementation/all/rest/webhooks.html |
| Sandbox Signup | https://developer.cybersource.com/hello-world/sandbox.html |
| Testing Guide | https://developer.cybersource.com/hello-world/testing-guide.html |
| Response Codes | https://developer.cybersource.com/api/reference/response-codes.html |
| PECS Product Config | https://developer.cybersource.com/docs/cybs/en-us/boarding/user/all/rest/boarding/boarding-products.html |
| Reason Codes | https://developer.cybersource.com/docs/cybs/en-us/boarding/user/all/rest/boarding/boarding-error-codes.html |

### 22.3 Glossary

| Term | Definition |
|---|---|
| BRS | Boarding Registration Service -- API for creating merchant organizations |
| PECS | Product Enablement and Configuration Service -- enable/configure products |
| TMS | Token Management Service -- secure token vault for payment credentials |
| MLE | Message-Level Encryption -- payload-level encryption over TLS |
| SAQ-A | Self-Assessment Questionnaire A -- lowest PCI compliance burden |
| Flex Microform | CyberSource-hosted iframe for PCI-safe card data capture |
| HATEOAS | Hypermedia links in responses indicating available follow-on operations |
| ADR | Architecture Decision Record |

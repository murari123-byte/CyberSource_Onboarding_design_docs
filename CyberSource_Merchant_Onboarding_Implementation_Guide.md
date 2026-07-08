# CyberSource Merchant Onboarding -- Implementation Guide

**Role:** Senior Payment Solutions Architect & CyberSource Integration Expert
**Audience:** Developer new to CyberSource merchant onboarding
**Approach:** Teach-first, code-later


# PHASE 1 -- Understand the Merchant Onboarding Flow

## 1.1 WHY This Phase Is Necessary

Before writing a single line of code, you must understand what "merchant onboarding" means in the CyberSource world. CyberSource doesn't just create an account -- it builds a **hierarchy of organizations**, each with specific roles. If you don't understand this hierarchy, you'll make API calls that succeed but produce a non-functional merchant setup.

## 1.2 The Complete Onboarding Lifecycle

Think of onboarding as a 5-stage process:

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  STAGE 1     │    │  STAGE 2     │    │  STAGE 3     │    │  STAGE 4     │    │  STAGE 5     │
│              │    │              │    │              │    │              │    │              │
│  Collect     │──> │  Verify      │──> │  Board       │──> │  Configure   │──> │  Activate    │
│  Merchant    │    │  Identity    │    │  Merchant    │    │  Products    │    │  & Process   │
│  Data        │    │  (KYB/KYC)   │    │  on CS       │    │  (PECS)      │    │  Payments    │
│              │    │              │    │              │    │              │    │              │
└──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
                                              │
                                    ┌─────────┴─────────┐
                                    │ TWO API CALLS:    │
                                    │ 1. Create Merchant│
                                    │    Org            │
                                    │ 2. Create         │
                                    │    Transacting    │
                                    │    Org            │
                                    └───────────────────┘
```

**What happens at each stage:**

| Stage | What Happens | Who Does It | API Involved |
|---|---|---|---|
| 1. Collect | Your platform collects business info from the merchant (name, address, tax ID, etc.) | Your platform UI | None (your internal system) |
| 2. Verify | You verify the merchant's identity using KYB/KYC (e.g., Persona) | Your platform + Persona | Persona API (not CyberSource) |
| 3. Board | You create the merchant as an organization inside CyberSource | Your backend → CyberSource | `POST /boarding/v1/registrations` |
| 4. Configure | You enable payment products (card processing, tokenization, etc.) | Your backend → CyberSource | `POST /products/v1/product-setups` (PECS) or inline during boarding |
| 5. Activate | Merchant starts processing real payments | Merchant | `POST /pts/v2/payments` |

**Key insight:** Stages 3 and 4 are what this task covers. Stage 2 (Persona) feeds data INTO stage 3.

## 1.3 The Registration API (BRS)

The **Boarding Registration Service (BRS)** is the API you'll use. It has one primary endpoint:

```
POST /boarding/v1/registrations
```

This single endpoint does different things based on the `type` field:

| `type` Value | What It Creates | When To Call |
|---|---|---|
| `MERCHANT` | A merchant organization (the business entity) | First call |
| `TRANSACTING` | A transacting organization (the entity that processes payments) | Second call |

**Why two calls?** Because CyberSource separates "who the business is" (Merchant Org) from "where payments are processed" (Transacting Org). A single business might have multiple payment processing points (website, mobile app, physical stores).

## 1.4 Organizations -- The Core Concept

CyberSource uses a strict **tree hierarchy**:

```
Portfolio (YOUR partner account)
  │
  │   You CANNOT create this via API.
  │   CyberSource provisions this when you sign up as a partner.
  │
  ├── Merchant Org: "Acme Corp" (type=MERCHANT)
  │     │
  │     │   Represents the BUSINESS ENTITY.
  │     │   Has business info, contacts, address.
  │     │   CANNOT process payments directly.
  │     │
  │     ├── Transacting Org: "Acme Website" (type=TRANSACTING)
  │     │     │
  │     │     │   This is where payments actually happen.
  │     │     │   Has products enabled (card processing, etc.)
  │     │     │   Is always a LEAF NODE (nothing below it).
  │     │     │
  │     │     └── (no children allowed)
  │     │
  │     └── Transacting Org: "Acme Mobile App" (type=TRANSACTING)
  │           └── (no children allowed)
  │
  └── Merchant Org: "Beta Inc" (type=MERCHANT)
        │
        └── Transacting Org: "Beta Online Store" (type=TRANSACTING)
              └── (no children allowed)
```

**Rules to remember:**

| Rule | Explanation |
|---|---|
| Portfolio is the root | You get one. CyberSource creates it for you. |
| Merchant Org is the business | One per business entity. Parent is your Portfolio. |
| Transacting Org processes payments | At least one per Merchant. Parent is the Merchant Org. |
| Transacting Org is always a leaf | Nothing can exist below it. |
| Only one Merchant per branch | You can't nest a Merchant inside another Merchant. |

## 1.5 Organization IDs

Every org has a unique **Organization ID** that you define. This is important because:

- You choose the ID (it's not auto-generated)
- It must be **6-25 characters**, alphanumeric + underscores only
- It must be **globally unique** within CyberSource
- It **cannot be changed** after creation
- It **must not contain PAN** (card numbers) or sensitive data

**Naming strategy:**

```
Merchant Org ID:     acme_corp_001
Transacting Org ID:  acme_corp_001_txn

Pattern:
  {sanitized_business_name}_{unique_suffix}
  {merchant_org_id}_txn
```

**Common mistake:** Developers use random UUIDs. This makes debugging in the CyberSource Business Center very difficult. Use readable, meaningful IDs.

## 1.6 Enterprise vs SMB Onboarding

CyberSource supports two boarding flows:

| Flow | `boardingFlow` Value | Use Case | Complexity |
|---|---|---|---|
| **Enterprise** | `"ENTERPRISE"` | Large merchants with complex hierarchies, multiple locations, custom processor configs | Higher -- more fields, more control |
| **SMB (Small Business)** | `"SMB"` | Small merchants with simple needs, single location, standard config | Lower -- fewer fields, uses templates |

**For this implementation, use `ENTERPRISE`** because:
- It gives you full control over the org hierarchy
- It doesn't require pre-configured boarding templates
- It works for both simple and complex merchants

## 1.7 Where Persona/KYB Fits

**Persona** (or any KYB provider) sits at Stage 2 -- before you call CyberSource. Here's how the data flows:

```
Merchant fills form          Persona verifies          You board on CyberSource
on your platform             the business              using verified data
      │                           │                           │
      ▼                           ▼                           ▼
┌─────────────┐            ┌─────────────┐            ┌─────────────┐
│ Raw merchant │           │ Verified    │            │ CyberSource │
│ input:       │──────────>│ data:        │──────────>│ boarding    │
│ - name       │           │ - legal name │           │ request:    │
│ - address    │ KYB check │ - EIN/Tax ID │  mapping  │ - orgInfo   │
│ - tax ID     │           │ - address    │           │ - bizInfo   │
│ - owner info │           │ - status:    │           │ - contacts  │
│              │           │   APPROVED   │           │             │
└─────────────┘            └─────────────┘            └─────────────┘
```

**What Persona provides that CyberSource needs:**

| Persona Output | Maps To CyberSource Field | Why It Matters |
|---|---|---|
| Verified business name | `businessInformation.name` | CyberSource uses the legal business name |
| Verified address | `businessInformation.address.*` | Must match registration records |
| Tax ID / EIN | Not directly in boarding request (stored internally) | Used for compliance; CyberSource may request separately |
| KYB status | Your internal gating logic | Only board APPROVED merchants |
| Beneficial owners | Not in boarding request (stored internally) | Required for compliance; may need for some processors |

**Key point:** You should **only board merchants that have passed KYB verification**. Never board unverified merchants.

## 1.8 What Success Looks Like (Phase 1)

You can explain to someone:
- The difference between Merchant Org and Transacting Org
- Why two API calls are needed
- How data flows from your platform → Persona → CyberSource
- What `ENTERPRISE` boarding flow means
- How Organization IDs work

---

# PHASE 2 -- Authentication Setup

## 2.1 WHY Authentication Matters

CyberSource APIs reject every request that isn't properly authenticated. Authentication isn't just "login" -- it's a per-request cryptographic signature that proves:
1. **Who you are** (your merchant/partner ID)
2. **The request wasn't tampered with** (body integrity)
3. **The request is fresh** (timestamp/replay protection)

If your auth is wrong, you'll get `401 Unauthorized` and nothing else works.

## 2.2 Three Authentication Mechanisms

### Mechanism 1: HTTP Signature Authentication

```
How it works:
  1. You have a Shared Secret Key (Base64-encoded, from Business Center)
  2. For each request, you construct a "signing string" from:
     - Host header
     - Date header
     - Request-target (method + path)
     - Digest (SHA-256 hash of the body, for POST/PUT/PATCH)
     - v-c-merchant-id header
  3. You HMAC-SHA256 the signing string using your shared secret
  4. You put the result in the Authorization header

Authorization: Signature keyid="<key_id>", algorithm="HmacSHA256",
  headers="host date request-target digest v-c-merchant-id",
  signature="<base64_hmac_result>"
```

**Status:** DEPRECATED. CyberSource will stop accepting this by **September 2026**. Do NOT use for new integrations.

### Mechanism 2: JWT Authentication (RECOMMENDED)

```
How it works:
  1. You have a P12 certificate file (downloaded from Business Center)
  2. The P12 contains a private key and certificate chain
  3. For each request, you build a JWT with claims:
     - iat (issued at), exp (expiry, max 2 min)
     - iss (your merchant ID)
     - jti (unique UUID per request -- prevents replay)
     - digest + digestAlgorithm (SHA-256 of body)
     - request-host, request-method, request-resource-path
  4. You sign the JWT using RS256 (RSA + SHA-256) with your P12 private key
  5. You send it as: Authorization: Bearer <jwt_token>

Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6Ii...
```

**Status:** CURRENT and REQUIRED for new integrations. Supports MLE.

### Mechanism 3: P12 Certificate (This IS JWT)

There's no separate "P12 authentication" -- the P12 certificate is the **key material used BY JWT authentication**. When people say "P12 auth," they mean "JWT auth using a P12 certificate for signing."

```
P12 File Contents:
  ├── Private Key (for signing JWTs)
  ├── Public Certificate (for verification)
  └── Certificate Chain (trust chain)

You download this from:
  Business Center → Payment Configuration → Key Management → + Generate Key
```

## 2.3 Which Authentication for Boarding APIs?

**Answer: JWT with P12 Certificate.**

| Reason | Explanation |
|---|---|
| HTTP Sig is deprecated | Dead by Sept 2026 |
| Boarding API requires it | Some boarding operations only work with JWT |
| MLE support | JWT is required for Message-Level Encryption |
| SDK handles it | The official SDK builds the JWT for you automatically |

## 2.4 What You Need from CyberSource

Before you write any code, you need these items from the CyberSource Business Center:

| Item | Where To Get It | What It Is |
|---|---|---|
| **Merchant ID** | Business Center → Account Info | Your partner/merchant identifier (e.g., `your_partner_id`) |
| **P12 Certificate File** | Business Center → Payment Configuration → Key Management → Generate Key → REST - Certificate | A `.p12` file downloaded to your machine |
| **P12 Password** | Displayed once when generating the key | The password to open the P12 file |
| **Key ID (Serial Number)** | Shown on the Key Management page after generation | Identifies which key you're using (the `kid` in JWT header) |
| **Portfolio Org ID** | Business Center → Account Info or provided by CyberSource | Your top-level organization ID |

**Step-by-step to get credentials:**

```
1. Log in to Test Business Center: https://ebc2test.cybersource.com
2. Navigate: Payment Configuration → Key Management
3. Click: + Generate Key
4. Select: REST - Certificate (not REST - Shared Secret)
5. Click: Generate
6. IMMEDIATELY save:
   - Download the .p12 file
   - Copy the password (shown ONCE, never again)
   - Note the Key ID / Serial Number
7. Store all three in your secrets vault
```

## 2.5 How the SDK Handles Authentication

The SDK abstracts away all JWT construction. You just configure it:

```
SDK Configuration (pseudocode):
  config.authenticationType = "JWT"
  config.merchantId = "your_merchant_id"
  config.keyId = "serial_number_from_business_center"
  config.p12FilePath = "/path/to/your-cert.p12"
  config.p12Password = "the_password"
  config.environment = "SANDBOX"   // or "PRODUCTION"

That's it. The SDK:
  - Reads the P12 file
  - Extracts the private key
  - Builds the JWT for every request
  - Sets the Authorization header
  - Handles digest calculation for POST bodies
```

## 2.6 Data Flow for Authentication

```
Your Service                     SDK                          CyberSource
     │                            │                                │
     │  1. Make API call          │                                │
     │   (pass request body)      │                                │
     │ ──────────────────────────>│                                │
     │                            │  2. Read P12 cert              │
     │                            │  3. Compute SHA-256 digest     │
     │                            │     of request body            │
     │                            │  4. Build JWT claims           │
     │                            │  5. Sign JWT with private key  │
     │                            │  6. Set Authorization: Bearer  │
     │                            │     header                     │
     │                            │                                │
     │                            │  7. Send HTTPS request         │
     │                            │  ─────────────────────────────>│
     │                            │                                │
     │                            │                8. Verify JWT   │
     │                            │                9. Verify digest│
     │                            │                10. Process req │
     │                            │                                │
     │                            │  11. Return response           │
     │                            │  <─────────────────────────────│
     │  12. Return to service     │                                │
     │<────────────────────────── │                                │
```

## 2.7 Common Mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Wrong merchant ID | `401 Unauthorized` | Double-check the ID in Business Center |
| P12 password wrong | SDK throws "keystore" exception | Regenerate key, save password carefully |
| Using test creds in prod (or vice versa) | `401 Unauthorized` | Separate config per environment |
| P12 cert expired | `401 Unauthorized` | Check expiry in Business Center; regenerate |
| Clock skew > 2 min | `401 Unauthorized` | Sync server clock with NTP |
| Shared secret instead of P12 | `401` or SDK config error | Generate REST - Certificate, not Shared Secret |

## 2.8 What Success Looks Like (Phase 2)

- P12 certificate downloaded and stored in secrets vault
- SDK configured with correct merchant ID, key ID, P12 path, and password
- A simple test call (e.g., `GET /reporting/v3/report-definitions`) returns `200 OK`
- You understand that the SDK handles JWT construction for you

## 2.9 How to Demonstrate to Your Manager

```
Demo script:
  1. Show the SDK configuration (with secrets redacted)
  2. Make a simple GET call to CyberSource sandbox
  3. Show the 200 OK response
  4. Explain: "Authentication is working. The SDK builds a JWT
     signed with our P12 certificate for every request."
```

---

# PHASE 3 -- API Analysis

## 3.1 WHY Analyze the API Before Building

If you build without fully understanding the API contract, you'll discover field requirements through trial-and-error -- getting 400 errors repeatedly. Analyzing the API upfront saves you from this.

## 3.2 The Boarding Registration API -- Anatomy

```
Endpoint:  POST /boarding/v1/registrations
Base URL:  https://apitest.cybersource.com  (sandbox)
           https://api.cybersource.com      (production)
Auth:      JWT with P12 Certificate
```

## 3.3 Request Structure (Top-Level)

The request body has three top-level sections:

```json
{
  "registrationInformation": { ... },    // HOW to board (flow type)
  "organizationInformation": { ... },    // WHO the merchant is
  "productInformation": { ... }          // WHAT products to enable (optional, usually on transacting org)
}
```

**Think of it as answering three questions:**
1. **registrationInformation** → "What kind of boarding is this?"
2. **organizationInformation** → "Tell me about this business"
3. **productInformation** → "What payment capabilities do they need?"

## 3.4 registrationInformation

```json
{
  "registrationInformation": {
    "boardingFlow": "ENTERPRISE"
  }
}
```

| Field | Required | Values | Purpose |
|---|---|---|---|
| `boardingFlow` | Yes | `"ENTERPRISE"` or `"SMB"` | Determines the boarding template and required fields |

This is simple. Set it to `"ENTERPRISE"` and move on.

## 3.5 organizationInformation -- The Core Section

This is where most of the work is. It has nested objects:

```
organizationInformation
  ├── organizationId          (your chosen ID)
  ├── parentOrganizationId    (portfolio ID for merchant, merchant ID for transacting)
  ├── type                    (MERCHANT or TRANSACTING)
  ├── configurable            (always true)
  ├── status                  (LIVE, TEST, or DRAFT)
  └── businessInformation
        ├── name              (business name)
        ├── websiteUrl
        ├── phoneNumber
        ├── timeZone
        ├── merchantCategoryCode (MCC)
        ├── address
        │     ├── country     (ISO 2-letter)
        │     ├── address1
        │     ├── locality    (city)
        │     ├── administrativeArea (state)
        │     └── postalCode
        ├── businessContact
        │     ├── firstName
        │     ├── lastName
        │     ├── phoneNumber
        │     └── email
        ├── technicalContact
        │     ├── firstName
        │     ├── lastName
        │     ├── phoneNumber
        │     └── email
        └── emergencyContact
              ├── firstName
              ├── lastName
              ├── phoneNumber
              └── email
```

## 3.6 Mandatory Fields

These fields MUST be present or the API returns `400 Bad Request`:

| Field | Path | Notes |
|---|---|---|
| Parent Org ID | `organizationInformation.parentOrganizationId` | Portfolio ID (for merchant), Merchant Org ID (for transacting) |
| Type | `organizationInformation.type` | `"MERCHANT"` or `"TRANSACTING"` |
| Configurable | `organizationInformation.configurable` | Always `true` |
| Business Name | `...businessInformation.name` | Legal name of the business |
| Country | `...businessInformation.address.country` | ISO 3166 alpha-2 (e.g., `"US"`) |
| Address Line 1 | `...businessInformation.address.address1` | Street address |
| City | `...businessInformation.address.locality` | City name |
| Contact First Name | `...businessContact.firstName` | Primary business contact |
| Contact Last Name | `...businessContact.lastName` | |
| Contact Phone | `...businessContact.phoneNumber` | Digits only, no formatting |
| Contact Email | `...businessContact.email` | Valid email address |

## 3.7 Optional But Recommended Fields

| Field | Path | Why Include It |
|---|---|---|
| Organization ID | `organizationInformation.organizationId` | If omitted, CyberSource auto-generates one (less readable) |
| Status | `organizationInformation.status` | Defaults to `"DRAFT"` if omitted; set `"LIVE"` for production-ready |
| Website | `...businessInformation.websiteUrl` | Required by some processors |
| MCC | `...businessInformation.merchantCategoryCode` | Required for card processing |
| Time Zone | `...businessInformation.timeZone` | Affects reporting and settlement |
| State | `...businessInformation.address.administrativeArea` | Required for US/CA merchants |
| Postal Code | `...businessInformation.address.postalCode` | Required for US/CA merchants |
| Technical Contact | `...technicalContact.*` | Best practice; different from business contact |
| Emergency Contact | `...emergencyContact.*` | Best practice for production merchants |

## 3.8 productInformation (For Transacting Orgs)

Products are enabled on the **transacting org** (not the merchant org). You can enable them inline during boarding:

```json
{
  "productInformation": {
    "selectedProducts": {
      "payments": {
        "unifiedCheckout": {
          "subscriptionInformation": { "enabled": "true" }
        }
      }
    }
  }
}
```

Products are grouped into categories:

```
selectedProducts
  ├── payments
  │     ├── unifiedCheckout
  │     ├── customerInvoicing
  │     ├── recurringBilling
  │     ├── reporting
  │     ├── transactionSearch
  │     ├── cardProcessing (requires configuration)
  │     └── virtualTerminal
  ├── riskProducts
  │     ├── decisionManager
  │     └── payerAuthentication
  └── commerceSolutions
        └── tokenManagement (requires configuration)
```

## 3.9 Expected Responses

### Success (HTTP 200)

```json
{
  "id": "1695804001",
  "submitTimeUtc": "2026-07-02T10:30:00Z",
  "status": "SUCCESS",
  "registrationInformation": {
    "mode": "COMPLETE",
    "boardingPackageId": "123456789012"
  },
  "organizationInformation": {
    "organizationId": "acme_corp_001",
    "parentOrganizationId": "your_portfolio_id"
  },
  "message": "Request was processed successfully"
}
```

**Key fields to extract:**

| Response Field | What It Means | What To Store |
|---|---|---|
| `id` | CyberSource registration ID | Store in DB as `cs_boarding_registration_id` |
| `status` | `SUCCESS`, `PARTIAL`, `FAILURE`, `PROCESSING` | Store and act on |
| `organizationInformation.organizationId` | The org ID (yours or auto-generated) | Store in DB as `cs_merchant_org_id` or `cs_transacting_org_id` |
| `registrationInformation.boardingPackageId` | Internal CyberSource tracking | Store for support reference |

### Partial Success (HTTP 200, status=PARTIAL)

```json
{
  "id": "1695804002",
  "status": "PARTIAL",
  "message": "Organization created but product configuration failed",
  "details": [
    {
      "field": "productInformation.selectedProducts.payments.cardProcessing",
      "reason": "INVALID_REQUEST",
      "message": "Template not found"
    }
  ]
}
```

This means: the org was created, but one or more products failed to configure. You need to handle this.

### Failure (HTTP 200, status=FAILURE)

```json
{
  "id": "1695804003",
  "status": "FAILURE",
  "message": "Organization creation failed",
  "details": [
    {
      "field": "organizationInformation.organizationId",
      "reason": "DUPLICATE",
      "message": "Organization ID already exists"
    }
  ]
}
```

### Validation Error (HTTP 400)

```json
{
  "submitTimeUtc": "2026-07-02T10:30:00Z",
  "status": "INVALID_REQUEST",
  "reason": "MISSING_FIELD",
  "message": "Required field missing: organizationInformation.businessInformation.name"
}
```

### Authentication Error (HTTP 401)

```json
{
  "response": {
    "rmsg": "Authentication Failed"
  }
}
```

## 3.10 Error Response Summary

| HTTP Code | Status | Meaning | Retryable? |
|---|---|---|---|
| 200 | `SUCCESS` | Everything worked | N/A |
| 200 | `PARTIAL` | Org created, product config failed | Yes (retry products via PECS) |
| 200 | `FAILURE` | Org was NOT created | Depends on reason |
| 200 | `PROCESSING` | Async; poll for result | Yes (poll) |
| 400 | `INVALID_REQUEST` | Validation failed | No (fix the request) |
| 401 | -- | Authentication failed | No (fix credentials) |
| 500 | -- | CyberSource internal error | Yes (retry) |
| 502 | -- | Gateway/timeout | Yes (retry) |

## 3.11 What Success Looks Like (Phase 3)

- You can explain every field in the request and why it's there
- You know which fields are mandatory vs optional
- You understand the four response statuses (SUCCESS, PARTIAL, FAILURE, PROCESSING)
- You know what to extract from responses and what to store

---

# PHASE 4 -- Service Design

## 4.1 WHY a Layered Architecture

You need clean separation because:
- **Controller** handles HTTP concerns (validation, status codes) -- not business logic
- **Service** handles orchestration (two API calls, status tracking) -- not HTTP concerns
- **Mapper** handles field transformation (your model → CyberSource model) -- not business logic
- **Client** handles CyberSource communication (auth, retries) -- nothing else
- **Repository** handles persistence -- not CyberSource concerns

If you mix these, you get untestable, unreusable code.

## 4.2 Component Diagram

```
┌───────────────────────────────────────────────────────────────────┐
│                        API Layer                                  │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │  MerchantOnboardingController                                │ │
│  │  - POST /api/v1/merchants                                    │ │
│  │  - GET  /api/v1/merchants/{id}                               │ │
│  │  - POST /api/v1/merchants/{id}/retry-products                │ │
│  │  Responsibilities:                                           │ │
│  │  - Request validation                                        │ │
│  │  - HTTP status code mapping                                  │ │
│  │  - Response formatting                                       │ │
│  └──────────────────────┬───────────────────────────────────────┘ │
└─────────────────────────┼─────────────────────────────────────────┘
                          │
                          ▼
┌───────────────────────────────────────────────────────────────────┐
│                      Service Layer                                │
│                                                                   │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │  MerchantOnboardingService                                   │ │
│  │  Responsibilities:                                           │ │
│  │  - Orchestrate the 2-step boarding (merchant + transacting)  │ │
│  │  - Manage boarding state machine                             │ │
│  │  - Handle partial success / failure recovery                 │ │
│  │  - Idempotency checks                                        │ │
│  │  - Audit logging                                             │ │
│  └──────┬──────────────────────┬────────────────────────────────┘ │
└─────────┼──────────────────────┼──────────────────────────────────┘
          │                      │
          ▼                      ▼
┌──────────────────┐   ┌──────────────────────────────────────────┐
│   Mapper Layer   │   │              Client Layer                │
│                  │   │                                          │
│ BoardingMapper   │   │  CyberSourceBoardingClient               │
│ Responsibilities:│   │  Responsibilities:                       │
│ - Our model →    │   │  - SDK configuration                     │
│   CS request     │   │  - Make HTTP calls to CyberSource        │
│ - CS response →  │   │  - Retry logic                           │
│   our model      │   │  - Circuit breaker                       │
│ - Field name     │   │  - Request/response logging              │
│   translation    │   │  - Error classification                  │
│ - Data formatting│   │                                          │
└──────────────────┘   └──────────────────┬───────────────────────┘
                                          │
                                          ▼
                                ┌──────────────────┐
                                │  CyberSource SDK │
                                │  (handles JWT,   │
                                │   TLS, MLE)      │
                                └──────────────────┘

┌───────────────────────────────────────────────────────────────────┐
│                    Persistence Layer                              │
│                                                                   │
│  ┌─────────────────────┐  ┌─────────────────────┐                 │
│  │ MerchantRepository  │  │ OnboardingEvent     │                 │
│  │ - CRUD merchants    │  │ Repository          │                 │
│  │ - Status updates    │  │ - Audit trail       │                 │
│  └─────────────────────┘  └─────────────────────┘                 │
└───────────────────────────────────────────────────────────────────┘
```

## 4.3 Class Diagram

```
┌─────────────────────────────────┐
│  MerchantOnboardingController   │
├─────────────────────────────────┤
│ - onboardingService             │
├─────────────────────────────────┤
│ + createMerchant(request)       │
│ + getMerchant(id)               │
│ + retryProducts(id)             │
└──────────────┬──────────────────┘
               │ uses
               ▼
┌─────────────────────────────────┐
│  MerchantOnboardingService      │
├─────────────────────────────────┤
│ - boardingClient                │
│ - boardingMapper                │
│ - merchantRepository            │
│ - eventRepository               │
├─────────────────────────────────┤
│ + onboardMerchant(request)      │  ← orchestrates both API calls
│ + getMerchant(id)               │
│ + retryFailedProducts(id)       │
│ - createMerchantOrg(merchant)   │  ← step 1: create merchant org
│ - createTransactingOrg(merchant)│  ← step 2: create transacting org
│ - handlePartialSuccess(resp)    │
│ - handleFailure(resp)           │
│ - generateOrgId(name)           │
│ - checkIdempotency(key)         │
└──────┬──────────────┬───────────┘
       │              │
       ▼              ▼
┌──────────────┐  ┌──────────────────────┐
│BoardingMapper│  │CyberSourceBoarding   │
│              │  │Client                │
├──────────────┤  ├──────────────────────┤
│+toMerchant   │  │ - sdkConfig          │
│ OrgRequest() │  │ - circuitBreaker     │
│+toTransacting│  ├──────────────────────┤
│ OrgRequest() │  │ + createRegistration │
│+toMerchant   │  │   (request)          │
│ Response()   │  │ + getRegistration    │
│+toProduct    │  │   (registrationId)   │
│ Request()    │  └──────────────────────┘
└──────────────┘

┌─────────────────────────────────┐
│  Domain Models                  │
├─────────────────────────────────┤
│                                 │
│  MerchantOnboardingRequest      │  ← what our API receives
│  ├── businessName               │
│  ├── legalName                  │
│  ├── address                    │
│  ├── contacts                   │
│  ├── products                   │
│  └── idempotencyKey             │
│                                 │
│  MerchantEntity                 │  ← what we store in DB
│  ├── id (UUID)                  │
│  ├── businessName               │
│  ├── csMerchantOrgId            │
│  ├── csTransactingOrgId         │
│  ├── boardingStatus             │
│  ├── organizationStatus         │
│  └── createdAt                  │
│                                 │
│  OnboardingEvent                │  ← audit trail
│  ├── id (UUID)                  │
│  ├── merchantId                 │
│  ├── eventType                  │
│  ├── csResponse (JSON)          │
│  └── createdAt                  │
│                                 │
└─────────────────────────────────┘
```

## 4.4 Sequence Diagram -- Full Onboarding

```
Client          Controller        Service            Mapper           CS Client        CyberSource       Database
  │                 │                 │                  │                 │                 │               │
  │ POST /api/v1/   │                 │                  │                 │                 │               │
  │ merchants       │                 │                  │                 │                 │               │
  │────────────────>│                 │                  │                 │                 │               │
  │                 │ validate        │                  │                 │                 │               │
  │                 │ request         │                  │                 │                 │               │
  │                 │                 │                  │                 │                 │               │
  │                 │ onboardMerchant │                  │                 │                 │               │
  │                 │────────────────>│                  │                 │                 │               │
  │                 │                 │                  │                 │                 │               │
  │                 │                 │ check            │                 │                 │               │
  │                 │                 │ idempotency      │                 │                 │               │
  │                 │                 │─────────────────────────────────────────────────────────────────────>│
  │                 │                 │                  │                 │                 │               │
  │                 │                 │ INSERT merchant  │                 │                 │               │
  │                 │                 │ (PENDING)        │                 │                 │               │
  │                 │                 │─────────────────────────────────────────────────────────────────────>│
  │                 │                 │                  │                 │                 │               │
  │                 │                 │ ── STEP 1: Create Merchant Org ────────────────────  │               │
  │                 │                 │                  │                 │                 │               │
  │                 │                 │ toMerchantOrg    │                 │                 │               │
  │                 │                 │ Request()        │                 │                 │               │
  │                 │                 │─────────────────>│                 │                 │               │
  │                 │                 │   CS request obj │                 │                 │               │
  │                 │                 │<─────────────────│                 │                 │               │
  │                 │                 │                  │                 │                 │               │
  │                 │                 │ createRegistration                 │                 │               │
  │                 │                 │ ──────────────────────────────────>│                 │               │
  │                 │                 │                  │                 │ POST /boarding/ │               │
  │                 │                 │                  │                 │ v1/registrations│               │
  │                 │                 │                  │                 │────────────────>│               │
  │                 │                 │                  │                 │    SUCCESS      │               │
  │                 │                 │                  │                 │<────────────────│               │
  │                 │                 │   CS response    │                 │                 │               │
  │                 │                 │<────────────────────────────────── │                 │               │
  │                 │                 │                  │                 │                 │               │
  │                 │                 │ INSERT event     │                 │                 │               │
  │                 │                 │ (MERCHANT_ORG_   │                 │                 │               │
  │                 │                 │  CREATED)        │                 │                 │               │
  │                 │                 │─────────────────────────────────────────────────────────────────────>│
  │                 │                 │                  │                 │                 │               │
  │                 │                 │ ── STEP 2: Create Transacting Org ────────────────   │               │
  │                 │                 │                  │                 │                 │               │
  │                 │                 │ toTransactingOrg │                 │                 │               │
  │                 │                 │ Request()        │                 │                 │               │
  │                 │                 │─────────────────>│                 │                 │               │
  │                 │                 │   CS request obj │                 │                 │               │
  │                 │                 │<─────────────────│                 │                 │               │
  │                 │                 │                  │                 │                 │               │
  │                 │                 │ createRegistration                 │                 │               │
  │                 │                 │ ──────────────────────────────────>│                 │               │
  │                 │                 │                  │                 │ POST /boarding/ │               │
  │                 │                 │                  │                 │ v1/registrations│               │
  │                 │                 │                  │                 │────────────────>│               │
  │                 │                 │                  │                 │    SUCCESS      │               │
  │                 │                 │                  │                 │<────────────────│               │
  │                 │                 │   CS response    │                 │                 │               │
  │                 │                 │<────────────────────────────────── │                 │               │
  │                 │                 │                  │                 │                 │               │
  │                 │                 │ UPDATE merchant  │                 │                 │               │
  │                 │                 │ (SUCCESS)        │                 │                 │               │
  │                 │                 │ INSERT event     │                 │                 │               │
  │                 │                 │─────────────────────────────────────────────────────────────────────>│
  │                 │                 │                  │                 │                 │               │
  │                 │  201 Created    │                  │                 │                 │               │
  │                 │<────────────────│                  │                 │                 │               │
  │ 201 Created     │                 │                  │                 │                 │               │
  │<────────────────│                 │                  │                 │                 │               │
```

## 4.5 Database Entities

```sql
-- Core merchant record
CREATE TABLE merchants (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    business_name               VARCHAR(255) NOT NULL,
    legal_name                  VARCHAR(255),
    tax_id_encrypted            TEXT,                    -- encrypted, never plaintext
    cs_merchant_org_id          VARCHAR(25) UNIQUE,
    cs_transacting_org_id       VARCHAR(25) UNIQUE,
    cs_portfolio_org_id         VARCHAR(25) NOT NULL,
    cs_registration_id_merchant VARCHAR(64),
    cs_registration_id_txn      VARCHAR(64),
    boarding_status             VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    organization_status         VARCHAR(10) NOT NULL DEFAULT 'DRAFT',
    boarding_step               VARCHAR(30) NOT NULL DEFAULT 'NOT_STARTED',
        -- NOT_STARTED, MERCHANT_ORG_CREATED, TRANSACTING_ORG_CREATED, PRODUCTS_ENABLED, COMPLETE
    address_line1               VARCHAR(255),
    city                        VARCHAR(100),
    state                       VARCHAR(50),
    postal_code                 VARCHAR(20),
    country                     CHAR(2),
    business_contact            JSONB,
    technical_contact           JSONB,
    products_requested          JSONB,       -- what was requested
    products_enabled            JSONB,       -- what actually succeeded
    products_failed             JSONB,       -- what failed (for retry)
    persona_verification_id     VARCHAR(100),
    persona_status              VARCHAR(20),
    idempotency_key             VARCHAR(100) UNIQUE,
    error_message               TEXT,
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Audit trail of every onboarding step
CREATE TABLE onboarding_events (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    merchant_id         UUID NOT NULL REFERENCES merchants(id),
    event_type          VARCHAR(50) NOT NULL,
        -- MERCHANT_ORG_REQUESTED, MERCHANT_ORG_CREATED, MERCHANT_ORG_FAILED,
        -- TRANSACTING_ORG_REQUESTED, TRANSACTING_ORG_CREATED, TRANSACTING_ORG_FAILED,
        -- PRODUCTS_ENABLED, PRODUCTS_PARTIAL, PRODUCTS_FAILED
    cs_request          JSONB,       -- what we sent (sensitive fields masked)
    cs_response         JSONB,       -- what CyberSource returned
    cs_http_status      SMALLINT,
    cs_status           VARCHAR(20), -- SUCCESS, PARTIAL, FAILURE, PROCESSING
    error_details       JSONB,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

**Why `boarding_step`?** It tracks exactly where in the 2-step process the merchant is. If step 1 succeeds but step 2 fails, you know to retry only step 2.

---

# PHASE 5 -- Field Mapping Design

## 5.1 WHY Field Mapping Is a Separate Concern

Your platform's data model is different from CyberSource's. For example:
- You call it `businessName`; CyberSource calls it `organizationInformation.businessInformation.name`
- You store phone as `+1-415-555-1234`; CyberSource wants `4155551234`
- You have a flat address; CyberSource nests it under `businessInformation.address`

A dedicated mapper keeps this translation clean and testable.

## 5.2 Complete Field Mapping Table

### Your Platform → CyberSource (Merchant Org)

| Your Platform Field | CyberSource Field | Transform | Source |
|---|---|---|---|
| `businessName` | `organizationInformation.businessInformation.name` | Direct | Platform input |
| `legalName` | (Not in boarding request -- store internally) | None | Persona |
| `taxId` | (Not in boarding request -- store internally, encrypted) | None | Persona |
| `address.line1` | `...businessInformation.address.address1` | Direct | Platform / Persona |
| `address.line2` | `...businessInformation.address.address2` | Direct, omit if empty | Platform |
| `address.city` | `...businessInformation.address.locality` | Direct | Platform / Persona |
| `address.state` | `...businessInformation.address.administrativeArea` | Direct | Platform / Persona |
| `address.postalCode` | `...businessInformation.address.postalCode` | Direct | Platform / Persona |
| `address.country` | `...businessInformation.address.country` | Ensure ISO 3166 alpha-2 | Platform / Persona |
| `phone` | `...businessInformation.phoneNumber` | Strip `+`, `-`, spaces, `(`, `)` | Platform |
| `email` | `...businessContact.email` | Direct | Platform |
| `contactPerson.firstName` | `...businessContact.firstName` | Direct | Platform |
| `contactPerson.lastName` | `...businessContact.lastName` | Direct | Platform |
| `contactPerson.phone` | `...businessContact.phoneNumber` | Strip formatting | Platform |
| `contactPerson.email` | `...businessContact.email` | Direct | Platform |
| `website` | `...businessInformation.websiteUrl` | Ensure `https://` prefix | Platform |
| `merchantCategoryCode` | `...businessInformation.merchantCategoryCode` | 4-digit string | Platform / Config |
| `timezone` | `...businessInformation.timeZone` | IANA format (e.g., `America/Los_Angeles`) | Platform / Config |
| (generated) | `organizationInformation.organizationId` | `{sanitized_name}_{suffix}` | Generated |
| (from config) | `organizationInformation.parentOrganizationId` | Portfolio Org ID | Config |
| (hardcoded) | `organizationInformation.type` | `"MERCHANT"` | Hardcoded |
| (hardcoded) | `organizationInformation.configurable` | `true` | Hardcoded |
| (hardcoded) | `registrationInformation.boardingFlow` | `"ENTERPRISE"` | Hardcoded |

### Fields That Come From Persona (KYB Verification)

| Persona Output | What It Provides | How It's Used |
|---|---|---|
| `inquiry.attributes.name-business` | Verified legal business name | Cross-check with `businessName`; use as `legalName` |
| `inquiry.attributes.address-*` | Verified business address | Use verified address for CyberSource boarding |
| `inquiry.attributes.identification-number` | Tax ID / EIN | Store encrypted; don't send to CyberSource |
| `inquiry.status` | `approved` / `declined` / `needs_review` | Only board if `approved` |
| `inquiry.attributes.beneficial-owners` | Owner details | Store for compliance; not in boarding request |

### Field Transformation Logic

```
TRANSFORM: Phone Number
  Input:   "+1 (415) 555-1234"
  Process: Strip all non-digit characters
  Output:  "14155551234"

TRANSFORM: Organization ID
  Input:   "Acme Corporation & Sons, LLC"
  Process: Lowercase → remove special chars → replace spaces with _ → truncate to 20 → append _XXXX
  Output:  "acme_corporation_sons_a7b3"

TRANSFORM: Country
  Input:   "United States" or "USA" or "us"
  Process: Map to ISO 3166 alpha-2 uppercase
  Output:  "US"

TRANSFORM: Website
  Input:   "www.acme.com"
  Process: Prepend "https://" if no protocol
  Output:  "https://www.acme.com"
```

## 5.3 What Success Looks Like (Phase 5)

You have a clear table showing exactly how every field from your platform maps to CyberSource, including transformations. A developer can look at this table and implement the mapper without ambiguity.

---

# PHASE 6 -- Request Handling Implementation

## 6.1 WHY Careful Request Handling Matters

A boarding request creates a permanent organization in CyberSource. Unlike a payment (which can be voided), **you can't delete an organization**. A carelessly sent request with bad data creates a mess that requires CyberSource support to clean up.

## 6.2 Request Validation

Before calling CyberSource, validate locally. This saves API calls and provides better error messages.

```
PSEUDOCODE: validateOnboardingRequest(request)

  // 1. Null checks on required fields
  ASSERT request.businessName IS NOT EMPTY
  ASSERT request.address.line1 IS NOT EMPTY
  ASSERT request.address.city IS NOT EMPTY
  ASSERT request.address.country IS NOT EMPTY AND LENGTH == 2
  ASSERT request.contacts.business.firstName IS NOT EMPTY
  ASSERT request.contacts.business.lastName IS NOT EMPTY
  ASSERT request.contacts.business.phone IS NOT EMPTY
  ASSERT request.contacts.business.email IS NOT EMPTY AND IS VALID EMAIL

  // 2. Format validation
  ASSERT request.contacts.business.phone MATCHES regex "^[0-9]{7,15}$" AFTER stripping
  ASSERT request.address.country IN SUPPORTED_COUNTRIES
  IF request.address.country == "US"
    ASSERT request.address.state IS NOT EMPTY
    ASSERT request.address.postalCode MATCHES regex "^[0-9]{5}(-[0-9]{4})?$"

  // 3. Business rule validation
  IF request.personaVerificationStatus != "APPROVED"
    REJECT "Merchant must pass KYB verification before boarding"

  // 4. Idempotency check
  IF request.idempotencyKey IS NOT EMPTY
    existingMerchant = merchantRepository.findByIdempotencyKey(request.idempotencyKey)
    IF existingMerchant EXISTS
      RETURN existingMerchant  // return cached result, don't call CyberSource again
```

## 6.3 Building the CyberSource Request

```
PSEUDOCODE: buildBoardingRequest(merchant, type, parentOrgId, products)

  request = new BoardingRegistrationRequest()

  // Registration info
  request.registrationInformation.boardingFlow = "ENTERPRISE"

  // Organization info
  request.organizationInformation.organizationId = generateOrgId(merchant.businessName)
  request.organizationInformation.parentOrganizationId = parentOrgId
  request.organizationInformation.type = type   // "MERCHANT" or "TRANSACTING"
  request.organizationInformation.configurable = true
  request.organizationInformation.status = "LIVE"

  // Business info
  bizInfo = request.organizationInformation.businessInformation
  bizInfo.name = merchant.businessName
  bizInfo.websiteUrl = ensureHttpsPrefix(merchant.website)
  bizInfo.phoneNumber = stripPhoneFormatting(merchant.phone)
  bizInfo.timeZone = merchant.timezone OR "America/Los_Angeles"
  bizInfo.merchantCategoryCode = merchant.mcc OR "5999"

  // Address
  bizInfo.address.country = merchant.address.country.toUpperCase()
  bizInfo.address.address1 = merchant.address.line1
  bizInfo.address.locality = merchant.address.city
  bizInfo.address.administrativeArea = merchant.address.state
  bizInfo.address.postalCode = merchant.address.postalCode

  // Business contact
  bizInfo.businessContact.firstName = merchant.contacts.business.firstName
  bizInfo.businessContact.lastName = merchant.contacts.business.lastName
  bizInfo.businessContact.phoneNumber = stripPhoneFormatting(merchant.contacts.business.phone)
  bizInfo.businessContact.email = merchant.contacts.business.email

  // Technical + emergency contacts (use business contact if not provided)
  bizInfo.technicalContact = merchant.contacts.technical OR merchant.contacts.business
  bizInfo.emergencyContact = merchant.contacts.emergency OR merchant.contacts.business

  // Products (only for transacting org)
  IF type == "TRANSACTING" AND products IS NOT EMPTY
    request.productInformation = mapProducts(products)

  RETURN request
```

## 6.4 Sending the Request (Orchestration)

```
PSEUDOCODE: onboardMerchant(request)

  // 0. Validate
  validationErrors = validateOnboardingRequest(request)
  IF validationErrors IS NOT EMPTY
    THROW ValidationException(validationErrors)

  // 1. Check idempotency
  IF request.idempotencyKey IS NOT EMPTY
    existing = merchantRepository.findByIdempotencyKey(request.idempotencyKey)
    IF existing IS NOT NULL
      RETURN toResponse(existing)

  // 2. Create merchant record (status = PENDING)
  merchant = new MerchantEntity()
  merchant.businessName = request.businessName
  merchant.boardingStatus = "PENDING"
  merchant.boardingStep = "NOT_STARTED"
  merchant.idempotencyKey = request.idempotencyKey
  merchant.productsRequested = request.products
  merchantRepository.save(merchant)

  TRY
    // 3. STEP 1: Create Merchant Org
    merchantOrgRequest = boardingMapper.toMerchantOrgRequest(merchant)
    merchantOrgResponse = cyberSourceClient.createRegistration(merchantOrgRequest)

    logOnboardingEvent(merchant.id, "MERCHANT_ORG_REQUESTED", merchantOrgRequest, merchantOrgResponse)

    IF merchantOrgResponse.status == "FAILURE"
      merchant.boardingStatus = "FAILURE"
      merchant.errorMessage = merchantOrgResponse.message
      merchantRepository.save(merchant)
      THROW BoardingException("Merchant org creation failed: " + merchantOrgResponse.message)

    merchant.csMerchantOrgId = merchantOrgResponse.organizationId
    merchant.csRegistrationIdMerchant = merchantOrgResponse.id
    merchant.boardingStep = "MERCHANT_ORG_CREATED"
    merchantRepository.save(merchant)

    // 4. STEP 2: Create Transacting Org (with products)
    txnOrgRequest = boardingMapper.toTransactingOrgRequest(merchant)
    txnOrgResponse = cyberSourceClient.createRegistration(txnOrgRequest)

    logOnboardingEvent(merchant.id, "TRANSACTING_ORG_REQUESTED", txnOrgRequest, txnOrgResponse)

    IF txnOrgResponse.status == "SUCCESS"
      merchant.csTransactingOrgId = txnOrgResponse.organizationId
      merchant.boardingStatus = "SUCCESS"
      merchant.boardingStep = "COMPLETE"
      merchant.organizationStatus = "LIVE"
      merchant.productsEnabled = request.products
      merchantRepository.save(merchant)

    ELSE IF txnOrgResponse.status == "PARTIAL"
      merchant.csTransactingOrgId = txnOrgResponse.organizationId
      merchant.boardingStatus = "PARTIAL"
      merchant.boardingStep = "TRANSACTING_ORG_CREATED"
      merchant.productsEnabled = extractSuccessfulProducts(txnOrgResponse)
      merchant.productsFailed = extractFailedProducts(txnOrgResponse)
      merchantRepository.save(merchant)
      // Products can be retried later via PECS

    ELSE IF txnOrgResponse.status == "FAILURE"
      merchant.boardingStatus = "PARTIAL"
      merchant.boardingStep = "MERCHANT_ORG_CREATED"
      merchant.errorMessage = txnOrgResponse.message
      merchantRepository.save(merchant)

    RETURN toResponse(merchant)

  CATCH (CyberSourceTimeoutException e)
    merchant.boardingStatus = "PROCESSING"
    merchant.errorMessage = "CyberSource timeout, will retry"
    merchantRepository.save(merchant)
    // Queue for async retry
    THROW ServiceUnavailableException("Boarding in progress, check status later")
```

## 6.5 Idempotency

```
WHY: If your server crashes after CyberSource creates the org but before you save
the response, the client retries, and you'd create a DUPLICATE org.

HOW:
  1. Client sends: Idempotency-Key: "idem_abc123"
  2. Before calling CyberSource: check DB for this key
  3. If found: return the stored result (don't call CyberSource)
  4. If not found: proceed, and store the key with the result

ALSO: Use a unique constraint on cs_merchant_org_id to prevent duplicates
even if the idempotency check fails.
```

## 6.6 Logging Strategy

```
WHAT TO LOG:
  ✅ Request timestamp
  ✅ Merchant ID (internal)
  ✅ CyberSource org ID
  ✅ Boarding step (MERCHANT_ORG / TRANSACTING_ORG)
  ✅ CyberSource response status
  ✅ CyberSource registration ID
  ✅ Error messages
  ✅ Latency (ms)

  ❌ NEVER log: Tax ID, full address with name, P12 password, raw request bodies
     with PII unless masked

LOG FORMAT:
  {
    "timestamp": "2026-07-02T10:35:00Z",
    "level": "INFO",
    "event": "cybersource.boarding.merchant_org_created",
    "merchantId": "mcht_abc123",
    "csOrgId": "acme_corp_001",
    "csRegistrationId": "1695804001",
    "csStatus": "SUCCESS",
    "latencyMs": 1234
  }
```

## 6.7 Error Handling Strategy

```
CLASSIFY ERRORS:

  RETRIABLE (retry with backoff):
    - HTTP 502 (Bad Gateway)
    - HTTP 503 (Service Unavailable)
    - Connection timeout
    - CyberSource status: PROCESSING

  NON-RETRIABLE (fix and retry manually):
    - HTTP 400 (Bad Request) → fix the data
    - HTTP 401 (Auth failure) → fix credentials
    - CyberSource status: FAILURE with DUPLICATE → org already exists
    - CyberSource status: FAILURE with INVALID_DATA → fix specific field

  PARTIALLY SUCCESSFUL (continue with recovery):
    - CyberSource status: PARTIAL → org created, products failed
    - Log which products failed
    - Store failed products for retry via PECS API
```

---

# PHASE 7 -- Response Handling Implementation

## 7.1 WHY Response Handling Is Critical

The CyberSource boarding response tells you not just "did it work" but "what exactly happened." You need to parse this carefully because:
- `SUCCESS` and `FAILURE` are straightforward
- `PARTIAL` means half-done -- you need to know what succeeded and what didn't
- `PROCESSING` means "ask me later" -- you need polling

## 7.2 Response Parsing

```
PSEUDOCODE: handleBoardingResponse(csResponse, merchant, step)

  // 1. Extract common fields
  registrationId = csResponse.id
  status = csResponse.status
  orgId = csResponse.organizationInformation.organizationId
  message = csResponse.message

  // 2. Branch on status
  SWITCH status:

    CASE "SUCCESS":
      IF step == "MERCHANT_ORG"
        merchant.csMerchantOrgId = orgId
        merchant.csRegistrationIdMerchant = registrationId
        merchant.boardingStep = "MERCHANT_ORG_CREATED"
      ELSE IF step == "TRANSACTING_ORG"
        merchant.csTransactingOrgId = orgId
        merchant.csRegistrationIdTxn = registrationId
        merchant.boardingStep = "COMPLETE"
        merchant.boardingStatus = "SUCCESS"
        merchant.productsEnabled = merchant.productsRequested

    CASE "PARTIAL":
      IF step == "TRANSACTING_ORG"
        merchant.csTransactingOrgId = orgId
        merchant.boardingStep = "TRANSACTING_ORG_CREATED"
        merchant.boardingStatus = "PARTIAL"

        // Parse details array to find what failed
        FOR EACH detail IN csResponse.details
          failedProduct = detail.field
          failureReason = detail.reason
          failureMessage = detail.message
          ADD to merchant.productsFailed: {product: failedProduct, reason: failureReason}

        // Products that aren't in the failed list succeeded
        merchant.productsEnabled = merchant.productsRequested MINUS merchant.productsFailed

    CASE "FAILURE":
      merchant.boardingStatus = "FAILURE"
      merchant.errorMessage = message

      // Parse the specific failure reason
      IF csResponse.details IS NOT EMPTY
        FOR EACH detail IN csResponse.details
          IF detail.reason == "DUPLICATE"
            merchant.errorMessage = "Organization ID already exists: " + orgId
          ELSE
            merchant.errorMessage = detail.message

    CASE "PROCESSING":
      merchant.boardingStatus = "PROCESSING"
      // Schedule a polling job
      scheduleStatusPoll(registrationId, merchant.id, delaySeconds=30)

  // 3. Save everything
  merchantRepository.save(merchant)
  logOnboardingEvent(merchant.id, step + "_" + status, csResponse)
```

## 7.3 Handling PROCESSING (Async) Status

```
PSEUDOCODE: pollBoardingStatus(registrationId, merchantId, attempt)

  MAX_ATTEMPTS = 10
  DELAY_SECONDS = 30

  IF attempt > MAX_ATTEMPTS
    merchant = merchantRepository.find(merchantId)
    merchant.boardingStatus = "FAILED"
    merchant.errorMessage = "Boarding timed out after polling"
    merchantRepository.save(merchant)
    ALERT("Boarding stuck in PROCESSING for merchant: " + merchantId)
    RETURN

  response = cyberSourceClient.getRegistration(registrationId)

  IF response.status == "PROCESSING"
    // Still processing, try again later
    scheduleStatusPoll(registrationId, merchantId, attempt + 1, DELAY_SECONDS)
  ELSE
    // Got a final status, handle it
    merchant = merchantRepository.find(merchantId)
    handleBoardingResponse(response, merchant, currentStep)
```

## 7.4 Database State After Each Scenario

| Scenario | boarding_status | boarding_step | What Happened |
|---|---|---|---|
| Both calls succeed | `SUCCESS` | `COMPLETE` | Merchant fully boarded |
| Merchant org succeeds, transacting org succeeds but products partial | `PARTIAL` | `TRANSACTING_ORG_CREATED` | Org exists, some products need retry via PECS |
| Merchant org succeeds, transacting org fails | `PARTIAL` | `MERCHANT_ORG_CREATED` | Need to retry transacting org creation |
| Merchant org fails | `FAILURE` | `NOT_STARTED` | Nothing created; can retry from scratch |
| Timeout during merchant org | `PROCESSING` | `NOT_STARTED` | Poll for result |
| Timeout during transacting org | `PROCESSING` | `MERCHANT_ORG_CREATED` | Merchant org exists; poll for transacting org result |

## 7.5 What Success Looks Like (Phase 7)

You handle all five response scenarios correctly. Your database always reflects the true state of the boarding. You never lose track of a partially-boarded merchant.

---

# PHASE 8 -- Sandbox Validation

## 8.1 WHY Sandbox Testing Is Mandatory

CyberSource sandbox (`apitest.cybersource.com`) simulates the real API. If it works in sandbox, it will work in production (with the right credentials). If you skip sandbox testing, you'll discover issues with real merchants.

## 8.2 Test Cases

### Positive Scenarios

| # | Test Case | Steps | Expected Result |
|---|---|---|---|
| P1 | Happy path -- full onboarding | Create merchant org → create transacting org with products | Both return SUCCESS. Verify in Business Center. |
| P2 | Onboarding with minimal fields | Only mandatory fields, no optional fields | SUCCESS. Org created with defaults. |
| P3 | Onboarding with all fields | All mandatory + all optional fields | SUCCESS. All fields populated in Business Center. |
| P4 | Multiple merchants | Board 3 different merchants sequentially | All three succeed with unique org IDs. |
| P5 | Idempotent retry | Send same request with same idempotency key twice | Second call returns cached result, no duplicate org. |
| P6 | Transacting org with multiple products | Enable Unified Checkout + Reporting + Token Management | All products show as enabled in Business Center. |

### Negative Scenarios

| # | Test Case | Steps | Expected Result |
|---|---|---|---|
| N1 | Missing required field | Omit `businessInformation.name` | HTTP 400, `MISSING_FIELD` error |
| N2 | Invalid country code | Set country to `"XYZ"` | HTTP 400, `INVALID_DATA` error |
| N3 | Duplicate org ID | Use same org ID as an existing org | FAILURE with `DUPLICATE` reason |
| N4 | Invalid parent org ID | Set `parentOrganizationId` to a non-existent ID | FAILURE |
| N5 | Empty request body | Send `{}` | HTTP 400 |
| N6 | Invalid email format | Set email to `"not-an-email"` | HTTP 400, `INVALID_DATA` |
| N7 | Phone with letters | Set phone to `"abc123"` | HTTP 400, `INVALID_DATA` |

### Authentication Failure Scenarios

| # | Test Case | Steps | Expected Result |
|---|---|---|---|
| A1 | Wrong merchant ID | Change merchant ID in SDK config | HTTP 401 |
| A2 | Expired P12 cert | Use an expired certificate | HTTP 401 |
| A3 | Wrong P12 password | Incorrect password in config | SDK throws exception before sending |
| A4 | No auth header | Send request without Authorization header | HTTP 401 |

### Edge Cases

| # | Test Case | Steps | Expected Result |
|---|---|---|---|
| E1 | Very long business name | 255-character name | SUCCESS (truncation may occur) |
| E2 | Special characters in name | `"Acme & Sons (LLC)"` | SUCCESS |
| E3 | Non-US merchant | Set country to `"GB"`, omit state | SUCCESS |
| E4 | Merchant org only (no transacting) | Create merchant org, don't create transacting | Merchant org exists but can't process payments |

## 8.3 How to Verify Merchant Was Created in CyberSource

### Method 1: API Verification

```
GET /oms/v1/organizations/{orgId}

Response should contain:
  - Organization ID matching what you sent
  - Business name matching what you sent
  - Status matching what you set (LIVE/TEST/DRAFT)
```

### Method 2: Business Center UI

```
1. Log in to https://ebc2test.cybersource.com
2. Navigate to: Account Management → Organizations
3. Search for your org ID
4. Verify:
   - Business name is correct
   - Address is correct
   - Contact info is correct
   - Products are enabled (for transacting org)
   - Status is LIVE (or what you set)
```

### Method 3: Hierarchy Query

```
GET /oms/v1/organizations?hierarchyQuery={portfolioOrgId}.descendents.2

This returns your entire org tree. Verify:
  - Your merchant org appears under the portfolio
  - Your transacting org appears under the merchant org
```

## 8.4 Test Execution Checklist

```
[ ] Sandbox credentials configured and verified
[ ] P1-P6 positive scenarios pass
[ ] N1-N7 negative scenarios return correct errors
[ ] A1-A4 auth failures handled gracefully
[ ] E1-E4 edge cases handled
[ ] Merchant verified in Business Center UI
[ ] Hierarchy verified via API
[ ] All events logged in onboarding_events table
[ ] Idempotency works (P5)
[ ] Database state is correct after each scenario
```

---

# PHASE 9 -- Production Readiness

## 9.1 Security

| Area | Requirement | Implementation |
|---|---|---|
| P12 certificate | Never in source code, never in config files | Stored in secrets vault (AWS Secrets Manager / HashiCorp Vault) |
| P12 password | Never hardcoded | Retrieved from vault at runtime |
| Tax ID / EIN | Encrypted at rest | AES-256 encryption; separate encryption key in vault |
| PII in logs | Masked | Business name: visible. Phone/email: masked. Tax ID: never logged |
| API keys | Rotated before expiry | Automated monitoring; rotate at 11 months (P12 has 12-month default) |
| TLS | 1.2 minimum | Server configuration; reject older protocols |
| Network | Restrict outbound | Only allow outbound HTTPS to `apitest.cybersource.com` and `api.cybersource.com` |

## 9.2 Certificate Management

```
LIFECYCLE:

  Day 0:    Generate P12 cert in Business Center
  Day 0:    Store cert + password in secrets vault
  Day 1:    Configure SDK to read from vault
  Day 300:  ALERT: Certificate expires in 65 days
  Day 330:  ALERT: Certificate expires in 35 days
  Day 335:  Generate NEW P12 cert (old one still valid)
  Day 336:  Update vault with new cert
  Day 337:  Rolling restart services to pick up new cert
  Day 340:  Verify new cert works
  Day 345:  Deactivate old cert in Business Center
  Day 365:  Old cert would have expired (already replaced)
```

## 9.3 Retry Mechanism

```
RETRIABLE ERRORS:
  - HTTP 502, 503
  - Connection timeout
  - CyberSource status: PROCESSING

STRATEGY:
  - Exponential backoff: 1s → 2s → 4s → 8s
  - Max 4 attempts
  - Jitter: add random 0-500ms to prevent thundering herd
  - Circuit breaker: open after 5 consecutive failures, half-open after 30s

NON-RETRIABLE:
  - HTTP 400 (fix the data)
  - HTTP 401 (fix credentials)
  - FAILURE with DUPLICATE (org already exists)
```

## 9.4 Monitoring

| Metric | Alert Threshold | Severity |
|---|---|---|
| Boarding success rate | < 90% over 1 hour | P2 |
| Boarding latency P99 | > 10 seconds | P3 |
| Auth failures (401) | > 0 in 5 min | P1 (cert may be expired) |
| CyberSource 5xx rate | > 3 in 5 min | P2 |
| Circuit breaker OPEN | Any occurrence | P1 |
| Cert expiry | < 30 days remaining | P2 |

## 9.5 Auditing

Every boarding operation must be traceable. The `onboarding_events` table provides:
- What was requested (masked)
- What CyberSource returned
- When it happened
- What the outcome was

Retention: **7 years** (financial compliance).

## 9.6 Compliance Considerations

| Requirement | How to Meet |
|---|---|
| KYB/KYC must precede boarding | Enforce in code: check `persona_status == APPROVED` before boarding |
| Tax ID must be encrypted | AES-256 at rest, never in logs |
| Organization IDs must not contain PAN | Validate org ID generation |
| Audit trail required | `onboarding_events` table with full request/response history |
| Data residency | Store merchant data in region matching their jurisdiction |

---

# PHASE 10 -- Deliverables & Checklists

## 10.1 Implementation Checklist

```
PHASE 1: Understanding
  [ ] Can explain CyberSource org hierarchy
  [ ] Can explain difference between Merchant and Transacting org
  [ ] Can explain the 2-step boarding process
  [ ] Can explain Enterprise vs SMB flow
  [ ] Can explain where Persona fits

PHASE 2: Authentication
  [ ] P12 certificate generated in sandbox Business Center
  [ ] Certificate stored in secrets vault (not in code)
  [ ] SDK configured with correct credentials
  [ ] Test API call succeeds (200 OK)

PHASE 3: API Understanding
  [ ] Can explain all mandatory fields from memory
  [ ] Can explain all four response statuses
  [ ] Can explain what to do for each error type

PHASE 4: Service Built
  [ ] Controller layer implemented
  [ ] Service layer with 2-step orchestration implemented
  [ ] Mapper layer implemented
  [ ] CyberSource client layer implemented
  [ ] Database schema migrated

PHASE 5: Field Mapping
  [ ] All platform fields mapped to CyberSource fields
  [ ] Phone number formatting implemented
  [ ] Org ID generation implemented
  [ ] Country code normalization implemented

PHASE 6: Request Handling
  [ ] Local validation before API calls
  [ ] Idempotency implemented
  [ ] Logging implemented (with PII masking)
  [ ] Error handling for all error types

PHASE 7: Response Handling
  [ ] SUCCESS handling implemented
  [ ] PARTIAL handling implemented
  [ ] FAILURE handling implemented
  [ ] PROCESSING (polling) handling implemented
  [ ] Database updated correctly for each scenario

PHASE 8: Sandbox Testing
  [ ] All positive scenarios pass
  [ ] All negative scenarios return correct errors
  [ ] Auth failure scenarios handled
  [ ] Merchant verified in Business Center
  [ ] Hierarchy verified via API

PHASE 9: Production Ready
  [ ] Secrets in vault (not config files)
  [ ] Certificate rotation plan documented
  [ ] Retry mechanism implemented
  [ ] Circuit breaker implemented
  [ ] Monitoring alerts configured
  [ ] Audit trail verified
```

## 10.2 Design Review Checklist

```
For your design review meeting:

  [ ] Architecture diagram presented (component diagram from Phase 4)
  [ ] Sequence diagram walked through (Phase 4.4)
  [ ] Database schema reviewed (Phase 4.5)
  [ ] Field mapping table reviewed (Phase 5.2)
  [ ] Error handling strategy agreed (Phase 6.7)
  [ ] Security considerations reviewed (Phase 9.1)
  [ ] Idempotency approach agreed (Phase 6.5)
  [ ] Retry strategy agreed (Phase 9.3)
  [ ] Monitoring plan agreed (Phase 9.4)
```

## 10.3 Development Checklist

```
  [ ] Branch created from main
  [ ] Database migration script written and tested
  [ ] Domain models created (request, entity, response)
  [ ] Mapper implemented with unit tests
  [ ] CyberSource client implemented with integration tests
  [ ] Service layer implemented with unit tests
  [ ] Controller implemented with request validation
  [ ] Idempotency layer implemented
  [ ] Error handling implemented
  [ ] Logging implemented with masking
  [ ] Code reviewed by peer
  [ ] All unit tests pass
  [ ] All integration tests pass
  [ ] Sandbox E2E tests pass
```

## 10.4 Testing Checklist

```
Unit Tests:
  [ ] Mapper: toMerchantOrgRequest -- all fields mapped correctly
  [ ] Mapper: toTransactingOrgRequest -- all fields + products mapped
  [ ] Mapper: phone formatting
  [ ] Mapper: org ID generation
  [ ] Service: idempotency check (cache hit)
  [ ] Service: SUCCESS response handling
  [ ] Service: PARTIAL response handling
  [ ] Service: FAILURE response handling
  [ ] Validation: missing required fields
  [ ] Validation: invalid field formats

Integration Tests:
  [ ] Database: merchant CRUD
  [ ] Database: onboarding events CRUD
  [ ] Database: idempotency constraint
  [ ] CyberSource client: successful boarding (mocked)
  [ ] CyberSource client: retry on 502 (mocked)
  [ ] CyberSource client: circuit breaker opens (mocked)

E2E Tests (Sandbox):
  [ ] P1: Happy path full onboarding
  [ ] P2: Minimal fields
  [ ] P5: Idempotent retry
  [ ] N1: Missing required field
  [ ] N3: Duplicate org ID
  [ ] A1: Wrong credentials
  [ ] Verify merchant in Business Center
```

## 10.5 Manager Demo Checklist

```
DEMO SCRIPT (10 minutes):

1. SHOW: Architecture diagram (2 min)
   "Here's how our onboarding service integrates with CyberSource."

2. SHOW: Database schema (1 min)
   "We track every step of boarding with full audit trail."

3. DEMO: Happy path onboarding (3 min)
   - Send POST /api/v1/merchants with real merchant data
   - Show 201 Created response with CyberSource org IDs
   - Show database record with status = SUCCESS
   - Open Business Center, show the created merchant

4. DEMO: Error handling (2 min)
   - Send request with missing field → show 400 error
   - Send duplicate request → show idempotent response

5. SHOW: Test results (1 min)
   "All 20+ test cases pass, including sandbox E2E."

6. EXPLAIN: Production readiness (1 min)
   "Secrets are in vault, retry logic is in place,
    monitoring alerts are configured, cert rotation is planned."

MATERIALS TO PREPARE:
  [ ] Architecture diagram (printed or on screen)
  [ ] Sandbox Business Center open in browser
  [ ] Postman or curl commands ready
  [ ] Test results summary
  [ ] Database query ready to show merchant record
```

---

## Summary -- Your Learning Path

```
You are here ──────────────────────────────────────────────────>

Phase 1         Phase 2        Phase 3       Phase 4
Understand  →  Auth Setup  →  API Analysis → Service Design
(concepts)     (credentials)  (fields)       (architecture)

Phase 5         Phase 6        Phase 7       Phase 8
Field       →  Request     →  Response   →  Sandbox
Mapping        Handling       Handling       Testing

Phase 9         Phase 10
Production  →  Deliver &
Readiness      Demo
```

**Guiding principle:** Understand BEFORE you build. Every phase builds on the previous one. Don't skip ahead.

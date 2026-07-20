# CyberSource Merchant Onboarding — Implementation Design Document

## 1. Summary

CyberSource is the **first TilliPay gateway with programmatic merchant onboarding** — all 14 others (Fiserv, Worldpay, MerchantE, Nuvei, Stripe, etc.) use manually-obtained credentials. The Boarding Registration Service (BRS) API creates merchant organizations and enables payment products automatically.

**Triggers:**
- **Test Mode:** After first KYC page (business info) — sandbox onboarding, immediate
- **Live Mode:** After full KYC approval (Persona + KYB) — production onboarding

**What it does:** Java service accepts merchant data from Node, creates two orgs in CyberSource (Merchant Org + Transacting Org), persists org IDs to DB, merchant can then process payments.

### Scope

**In Scope:** BRS API integration, two org creation calls, Java endpoints in existing `CyberSourceController`, SDK payload mapping, JWT/P12 auth (reusing `buildApiClient()`), persistence, audit logging, sandbox validation.

**Not In Scope (separate work):** Node.js CyberSource gateway module (`cybersource.js`), `CYBERSOURCE` constant in `PAYMENT_GATEWAY`, `getEndpointBasedOnType()` routing, Persona/KYB integration, React KYC form changes.

---

## 2. Integration Point — Current vs New Flow

### Exact Integration Chain (Traced from Codebase)

```
React: KycNewBusiness component
  │  reactjs_gps/src/layouts/kyc-merchant/new-business-info/index.js:156
  │  Fun_SubmitHandlerNext() → submitKYCApi(payload)
  │
  ▼
React API: POST /kyc/business_info
  │  reactjs_gps/src/apis/kyc.js:22
  │
  ▼
Node Route: POST /v1/kyc/business_info
  │  nodejs_gps/src/routes/kyc/kyc.js:31
  │
  ▼
Node Controller: submitBusinessInfo()
  │  nodejs_gps/src/modules/kyc/kyc.controller.js:82
  │
  ▼
Account Service: saveAccountBusinessInfo()
  │  nodejs_gps/src/modules/account/account.service.js:153 & 284
  │
  ▼
Merchant Service: registrationTestMerchants()
  │  nodejs_gps/src/modules/merchant/merchant.service.js:565
  │
  ├── registerMerchant()              → Java POST /gps/v2/merchant/registration
  ├── saveMainMerchantCredentials()   → apiKeyGeneration()
  ├── registerSubMerchantForTest()    → hardcoded fake credentials
  │
  └── *** NEW: Call Java POST /cybersource/onboard/merchant HERE ***
```

**Today's flow:**
1. Node calls Java `POST /gps/v2/merchant/registration` → saves to local DB only
2. `apiKeyGeneration()` → generates internal TilliPay credentials (not gateway credentials)
3. `registerSubMerchantForTest()` → uses hardcoded env var credentials → **cannot process real transactions**

**New flow adds:** Node also calls `POST /cybersource/onboard/merchant` → Java creates real CyberSource sandbox merchant → **merchant can process real sandbox transactions**.

---

## 3. Architecture

```
Portal (KYC) → Node API → Java Onboarding Service → CyberSource Boarding API
                                    ↓
                              PostgreSQL DB          P12 Cert (file on disk)
                              ├ cybersource_merchant_config (EXISTING)
                              ├ cybersource_merchant_boarding (NEW)
                              └ cybersource_transaction_log (EXISTING)
```

All CyberSource logic lives in Java. Node has no CyberSource DB tables. P12 certificate stored as file on disk; path, key ID, and password stored in `cybersource_merchant_config` table, loaded by `buildApiClient()` at runtime.

---

## 4. Sequence Diagram

```mermaid
sequenceDiagram
    participant Node as Node API
    participant Java as Java Service
    participant CS as CyberSource API
    participant DB as PostgreSQL DB

    Node->>Java: POST /cybersource/onboard/merchant
    Java->>DB: Check not already onboarded
    Java->>DB: INSERT boarding record as PENDING
    Java->>DB: Load P12 config from merchant_config
    Java->>Java: buildApiClient with JWT and P12

    Java->>CS: POST /boarding/v1/registrations MERCHANT
    CS-->>Java: merchantOrgId + registrationId + SUCCESS
    Java->>DB: UPDATE boarding step MERCHANT_ORG_CREATED

    Java->>CS: POST /boarding/v1/registrations TRANSACTING
    CS-->>Java: transactingOrgId + SUCCESS
    Java->>DB: UPDATE boarding step COMPLETE status ACTIVE
    Java->>DB: Save org IDs to merchant_config
    Java->>DB: Log both calls to transaction_log

    Java-->>Node: 201 Created with orgIds and status
```

---

## 5. CyberSource API — Two Calls

```
Portfolio (TilliPay partner account — already provisioned by CyberSource)
  └── Merchant Org (type=MERCHANT) → cs_org_id
        └── Transacting Org (type=TRANSACTING) → cs_transacting_org_id
```

Both calls use `POST /boarding/v1/registrations` (same endpoint, different payload):

| | Call 1 — Merchant Org | Call 2 — Transacting Org |
|---|---|---|
| `type` | `MERCHANT` | `TRANSACTING` |
| `boardingFlow` | `ENTERPRISE` | `ADDPRODUCT` |
| `parentOrganizationId` | Portfolio Org ID | Merchant Org ID (from Call 1) |
| `configurable` | `true` | `false` |
| `organizationId` | You provide it | CyberSource generates it |
| Contacts required | 3 (business, technical, emergency) | 1 (business only) |
| `productInformation` | Not included | Included — enables products |

### Call 1 — Create Merchant Organization

**Request:**
```json
{
    "registrationInformation": {
        "boardingFlow": "ENTERPRISE"
    },
    "organizationInformation": {
        "organizationId": "abc_utilities_001",
        "status": "LIVE",
        "parentOrganizationId": "tillipay_portfolio_org_id",
        "type": "MERCHANT",
        "configurable": true,
        "businessInformation": {
            "address": {
                "country": "US",
                "address1": "123 Main St",
                "postalCode": "10001",
                "administrativeArea": "NY",
                "locality": "New York"
            },
            "businessContact": {
                "firstName": "John",
                "lastName": "Doe",
                "phoneNumber": "2125551234",
                "email": "john@abcutilities.com"
            },
            "technicalContact": {
                "firstName": "John",
                "lastName": "Doe",
                "phoneNumber": "2125551234",
                "email": "john@abcutilities.com"
            },
            "emergencyContact": {
                "firstName": "John",
                "lastName": "Doe",
                "phoneNumber": "2125551234",
                "email": "john@abcutilities.com"
            },
            "name": "ABC Utilities LLC",
            "websiteUrl": "https://www.abcutilities.com",
            "phoneNumber": "2125551234",
            "timeZone": "America/New_York",
            "merchantCategoryCode": "4900"
        }
    }
}
```

**Response (SUCCESS):**
```json
{
    "id": "1695804001",
    "submitTimeUtc": "2026-07-16T10:30:00Z",
    "status": "SUCCESS",
    "registrationInformation": {
        "mode": "COMPLETE",
        "boardingPackageId": "123456789012"
    },
    "organizationInformation": {
        "organizationId": "abc_utilities_001",
        "parentOrganizationId": "tillipay_portfolio_org_id"
    },
    "message": "Request was processed successfully"
}
```

### Call 2 — Create Transacting Organization

**Request:**
```json
{
    "registrationInformation": {
        "boardingFlow": "ADDPRODUCT"
    },
    "organizationInformation": {
        "parentOrganizationId": "abc_utilities_001",
        "type": "TRANSACTING",
        "configurable": false,
        "businessInformation": {
            "name": "ABC Utilities LLC",
            "address": {
                "country": "US",
                "address1": "123 Main St",
                "locality": "New York",
                "administrativeArea": "NY",
                "postalCode": "10001"
            },
            "businessContact": {
                "firstName": "John",
                "lastName": "Doe",
                "phoneNumber": "2125551234",
                "email": "john@abcutilities.com"
            }
        }
    },
    "productInformation": {
        "selectedProducts": {
            "commerceSolutions": {
                "tokenManagement": {
                    "subscriptionInformation": {
                        "enabled": true,
                        "selfServiceability": "NOT_SELF_SERVICEABLE"
                    }
                }
            }
        }
    }
}
```

**Response (SUCCESS):** Same structure as Call 1, with transacting org ID returned.

### Required Fields (Merchant Org — 11 minimum)

| Field | Value |
|---|---|
| `organizationInformation.type` | `MERCHANT` |
| `organizationInformation.parentOrganizationId` | Portfolio org ID |
| `organizationInformation.configurable` | `true` |
| `organizationInformation.businessInformation.name` | Business legal name |
| `organizationInformation.businessInformation.address.address1` | Street address |
| `organizationInformation.businessInformation.address.country` | Country code |
| `organizationInformation.businessInformation.address.locality` | City |
| `organizationInformation.businessInformation.businessContact.firstName` | Contact first name |
| `organizationInformation.businessInformation.businessContact.lastName` | Contact last name |
| `organizationInformation.businessInformation.businessContact.phoneNumber` | Contact phone |
| `organizationInformation.businessInformation.businessContact.email` | Contact email |

---

## 6. Code Changes

All under existing `com.utilli.gps.cybersource` package.

**Files Modified:**

| File | New Methods |
|---|---|
| `CyberSourceController.java` | `POST /cybersource/onboard/merchant`, `GET /cybersource/onboard/status/{registrationId}` |
| `CyberSourceService.java` | `onboardMerchant()`, `getOnboardingStatus()` |
| `CyberSourceApiClient.java` | `submitMerchantRegistration()`, `getRegistrationStatus()` |
| `CyberSourcePayloadMapper.java` | `buildOnboardingPayload()` |

**Files Created:**

| File | Purpose |
|---|---|
| `bean/MerchantOnboardingRequest.java` | Input DTO (business info, contacts, owners, bank account) |
| `bean/MerchantOnboardingResponse.java` | Output DTO (registrationId, orgIds, status) |
| `entity/CyberSourceMerchantBoardingEntity.java` | JPA entity for boarding tracking |
| `repository/CyberSourceMerchantBoardingRepo.java` | `findByMerchantIdAndIsActiveTrue()`, `findByRegistrationId()` |

**Existing patterns reused:** `getMerchantConfig()` (loads config, sets 404 if missing), `logTransaction()` (audit), controller headers (`gpsToken` + `merchantId`), error pattern (try/catch → 502).

**SDK classes used** (already in `cybersource-rest-client-java:0.0.58`): `MerchantBoardingApi`, `PostRegistrationBody`, `InlineResponse2011`/`2002`, `Boardingv1registrations*` model classes.

### API Client Pattern

Reuses existing `buildApiClient()`:
```java
// Existing — loads P12 from DB, creates JWT-authenticated ApiClient
private ApiClient buildApiClient(CyberSourceMerchantConfigEntity config) { ... }

// NEW — boarding methods
public InlineResponse2011 submitMerchantRegistration(
        CyberSourceMerchantConfigEntity config, PostRegistrationBody body) {
    ApiClient apiClient = buildApiClient(config);
    return new MerchantBoardingApi(apiClient).postRegistration(body, config.getCsOrgId());
}

public InlineResponse2002 getRegistrationStatus(
        CyberSourceMerchantConfigEntity config, String registrationId) {
    ApiClient apiClient = buildApiClient(config);
    return new MerchantBoardingApi(apiClient).getRegistration(registrationId);
}
```

---

## 7. API Endpoints

Headers (both endpoints): `gpsToken` (required), `merchantId` (required)

### POST /cybersource/onboard/merchant

**Request (`MerchantOnboardingRequest`):** businessName, doingBusinessAs, businessDescription, taxId, merchantCategoryCode, websiteUrl, phoneNumber, timeZone, address (address1, locality, administrativeArea, postalCode, country), contact (firstName, lastName, phone, email), owners[] (firstName, lastName, birthDate, ssn, jobTitle, ownershipPercentage, isPrimary, address, phone, email), KYC (estimatedMonthlySales, averageOrderAmount, largestExpectedOrderAmount, whenIsCustomerCharged, timeToProductDelivery), bank (accountHolderName, accountType, accountRoutingNumber, accountNumber), mode (TEST/PRODUCTION).

**Response (`MerchantOnboardingResponse`):** statusCode, statusMessage, registrationId, boardingStatus, organizationId, transactingOrgId, parentOrganizationId, submitTimeUtc.

| Validation | HTTP |
|---|---|
| Missing required fields | 400 |
| Merchant config not found | 404 |
| Already onboarded | 409 |
| CyberSource API failure | 502 |

### GET /cybersource/onboard/status/{registrationId}

Returns `MerchantOnboardingResponse` with current boarding status.

---

## 8. Database

### Existing: `cybersource_merchant_config`

After onboarding, a row is inserted/updated with:
- `cs_org_id` ← Merchant Org ID (from call 1)
- `cs_transacting_org_id` ← Transacting Org ID (from call 2)
- `p12_cert_path`, `p12_key_id`, `p12_key_password` ← P12 auth config
- `environment` ← SANDBOX or PRODUCTION

Extends `BaseEntity`: `createdDate`, `updatedDate`, `createdBy`, `updatedBy`.

### New: `cybersource_merchant_boarding`

```sql
CREATE TABLE cybersource_merchant_boarding (
    id                    BIGINT AUTO_INCREMENT PRIMARY KEY,
    merchant_id           BIGINT NOT NULL,
    registration_id       VARCHAR(100),
    boarding_status       VARCHAR(30) DEFAULT 'PENDING',
    boarding_step         VARCHAR(30) DEFAULT 'NOT_STARTED',
    cs_organization_id    VARCHAR(50),
    cs_transacting_org_id VARCHAR(50),
    cs_portfolio_org_id   VARCHAR(50),
    business_name         VARCHAR(200),
    mode                  VARCHAR(20),
    error_message         LONGTEXT,
    is_active             BOOLEAN DEFAULT TRUE,
    created_date          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_date          TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    created_by            VARCHAR(100),
    updated_by            VARCHAR(100)
);
```

Entity extends `BaseEntity` (`createdDate`, `updatedDate`, `createdBy`, `updatedBy`).

### Audit: `cybersource_transaction_log` (EXISTING)

Onboarding logged with `transaction_type`: `MERCHANT_ORG_CREATE`, `TRANSACTING_ORG_CREATE`, `BOARDING_STATUS_CHECK`.

---

## 9. SDK Payload Mapping

`buildOnboardingPayload()` maps `MerchantOnboardingRequest` → `PostRegistrationBody`. Two separate payloads are built:

**Call 1 — Merchant Org:**

| Request Fields | SDK Target |
|---|---|
| (hardcoded) | `registrationInformation.boardingFlow` = `ENTERPRISE` |
| (hardcoded) | `organizationInformation.type` = `MERCHANT`, `configurable` = `true`, `status` = `LIVE` |
| portfolioOrgId | `organizationInformation.parentOrganizationId` |
| businessName | `organizationInformation.businessInformation.name` |
| websiteUrl, phoneNumber, timeZone, merchantCategoryCode | `businessInformation.*` |
| address1, locality, administrativeArea, postalCode, country | `businessInformation.address.*` |
| contactFirstName/LastName/Phone/Email | `businessInformation.businessContact` + `technicalContact` + `emergencyContact` (all 3 required, can be same) |

**Call 2 — Transacting Org:**

| Request Fields | SDK Target |
|---|---|
| (hardcoded) | `registrationInformation.boardingFlow` = `ADDPRODUCT` |
| (hardcoded) | `organizationInformation.type` = `TRANSACTING`, `configurable` = `false` |
| merchantOrgId (from Call 1 response) | `organizationInformation.parentOrganizationId` |
| businessName, address, businessContact | Same as Call 1 (only businessContact required, not all 3) |
| products to enable | `productInformation.selectedProducts.*` |

---

## 10. KYC Data Availability

**Already collected in Node (ready to pass to Java):**

| Data | Node Source |
|---|---|
| Business name, DBA, description, type, address, phone | `account.*` |
| TIN (SSN/EIN) | Boarding model `tin_type` |
| Owner name, SSN, DOB, title, ownership %, address | `contact.*` |
| Bank routing (ABA), account (DDA), DBA name | Boarding model |
| Merchant type, estimated volumes | Boarding model |

**May need new fields:**

| Missing | Action |
|---|---|
| Website URL | Verify if exists in account model |
| Time zone | Derive from address or add field |
| Largest expected order, when charged, delivery time | Add to boarding form |
| Account type (CHECKING/SAVINGS) | Add to boarding form |

---

## 11. State Lifecycle & Error Handling

**Boarding status:** PENDING → VALIDATED → SUBMITTED → ACTIVE (or FAILED)

**`boarding_step` (partial recovery):**

| Step | Meaning | On Retry |
|---|---|---|
| NOT_STARTED | No API calls made | Start from beginning |
| MERCHANT_ORG_CREATED | Call 1 OK, Call 2 pending | Retry only Call 2 |
| COMPLETE | Both calls succeeded | No action |

**Error handling:** Follows existing try/catch → `res.setStatus(502)` pattern. Retryable: 502/503/504 with exponential backoff (max 4 attempts). Non-retryable: 400 (return error), 401 (alert ops — P12 expired), 409 (return existing record).

**Idempotency:** Client provides `idempotencyKey`; DB UNIQUE constraint prevents duplicates.

### Storage Classification

| Data | Store In |
|---|---|
| P12 certificate file | File system (path in `cybersource_merchant_config.p12_cert_path`) |
| P12 key password/ID | Database (`p12_key_password`, `p12_key_id`) |
| Org IDs, boarding status | Database |
| API audit trail | `cybersource_transaction_log` (masked) |
| Card numbers (PAN), CVV | Never stored |

---

## 12. Sandbox Validation

**Test infrastructure (existing):** `CyberSourceTestApp.java` (H2 in-memory DB), `data-cstest.sql` (seeds with `testrest` credentials), `CyberSourceApiTest.java` (6 existing test scenarios). Extend with boarding test method.

**Validation steps:**
1. Auth test — `GET /reporting/v3/report-definitions` → 200
2. Create Merchant Org → SUCCESS, org ID returned
3. Create Transacting Org → SUCCESS, org ID returned
4. Verify hierarchy in Business Center
5. Duplicate test → FAILURE/DUPLICATE
6. Test payment with new transacting org → AUTHORIZED

## 13. Risks

| Risk | Mitigation |
|---|---|
| Sandbox doesn't support boarding API | Contact CyberSource for partner sandbox access |
| P12 cert expires unnoticed | Automated alerts at 60/30/7 days |
| Duplicate merchant org (can't delete) | Idempotency key + DB unique constraint |
| Partial onboarding (Call 1 OK, Call 2 fails) | `boarding_step` tracking + retry from last step |
| Credential assumptions incorrect | POC validates what boarding API actually returns |

---

## 14. Implementation Phases

| Phase | Deliverables |
|---|---|
| **1. API Validation** | Obtain sandbox credentials; POC; capture real responses; validate assumptions |
| **2. Java Service** | Controller, Service, Mapper, Client, Repository; SDK integration; JWT auth |
| **3. Persistence** | 1 new table (`cybersource_merchant_boarding`); idempotency; audit via existing `cybersource_transaction_log` |
| **4. Testing** | Unit tests (mapper, validation); integration tests (SDK mock + DB); E2E sandbox |
| **5. Production** | Production P12 cert; DB config; monitoring/alerts; Node integration; code review |

---

## 15. Key Assumptions & Design Decisions

**Assumptions:**
1. Two API calls required: Merchant Org then Transacting Org
2. Boarding API returns org IDs only — not credentials
3. Test mode triggers after KYC step 1; live mode after full KYC approval
4. CyberSource is first gateway with programmatic onboarding

**Decisions:**

| Decision | Choice | Rationale |
|---|---|---|
| Auth | JWT with P12 | HTTP Signature deprecated Sept 2026; matches existing pattern |
| Boarding flow | ENTERPRISE (Call 1) + ADDPRODUCT (Call 2) | ENTERPRISE creates merchant org hierarchy; ADDPRODUCT adds transacting org with products |
| Code placement | Existing CyberSource package | Shares `buildApiClient()`, follows existing structure |
| Credential storage | P12 on disk + DB (path, key, password) | Matches existing `cybersource_merchant_config` pattern |
| Error recovery | `boarding_step` state machine | Orgs can't be deleted; must handle partial states |
| Audit | Existing `cybersource_transaction_log` | Follows `logTransaction()` pattern |

**Dependencies:**

| Dependency | Status |
|---|---|
| CyberSource sandbox credentials (portfolio-level with boarding permissions) | ☐ Not obtained |
| CyberSource SDK `0.0.58` (`MerchantBoardingApi`, `Boardingv1registrations*`) | ✅ In pom.xml |
| Existing CyberSource package (controller, service, client, mapper, entities) | ✅ Exists |
| `cybersource_merchant_config` table (`cs_org_id`, `cs_transacting_org_id`) | ✅ Ready |
| `BaseEntity` (`createdDate`, `updatedDate`, `createdBy`, `updatedBy`) | ✅ In `tillipay_common-0.0.3.jar` |
| Node `registrationTestMerchants()` flow | ✅ Exists; needs modification |
| Sandbox validation | ☐ Must complete before implementation |

---

## 16. Onboarding Outcome — What Changes

| Before Onboarding | After Onboarding |
|---|---|
| Merchant doesn't exist in CyberSource | Merchant org created under TilliPay's portfolio |
| No transacting entity | Transacting org created, products enabled |
| Payment API calls rejected | Payment API calls succeed with `v-c-merchant-id` header |
| Merchant gets fake test credentials | Merchant can process real sandbox transactions |
| No card tokenization possible | Token Management enabled on transacting org |

**How payments work after onboarding:** TilliPay uses its own **portfolio-level P12 cert** for authentication. The merchant's `cs_transacting_org_id` is sent as `v-c-merchant-id` header — CyberSource routes the payment to the correct merchant. The merchant does not need their own P12 cert or API keys.

```
POST /pts/v2/payments
  Auth: TilliPay portfolio P12 (JWT)
  Header: v-c-merchant-id = cs_transacting_org_id (from onboarding)
  → CyberSource processes payment under that merchant
```

Payment and token integration details are documented separately in `CyberSource_TilliPay_Integration_Design.md`.


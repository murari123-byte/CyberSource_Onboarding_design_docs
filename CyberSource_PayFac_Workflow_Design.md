# CyberSource PayFac Workflow Design — TilliPay
## 1. Summary

TilliPay is expanding its Payment Facilitator (PayFac) model to include **CyberSource** alongside the existing **Fiserv IPG** gateway. The existing KYC onboarding flow (test mode → live mode) is built around IPG. This document defines the equivalent PayFac workflow for CyberSource — how merchants are boarded, verified, activated, and settled.

**Core concept:** TilliPay holds a single parent account (`monay_sandbox` in sandbox, or equivalent in production) with CyberSource. Sub-merchants are created programmatically under this parent using the Boarding API. Payments are processed using TilliPay's portfolio-level credentials with the `v-c-merchant-id` header routing transactions to the correct merchant.

**Gateway selection:** The PayFac provider is determined by a `payfac_provider` column in the existing `config` database table (values: `fiserv_ipg` or `cybersource`). This value is read inside `registrationTestMerchants()` to determine which flow to execute. It is changeable via admin API without requiring app restarts.

**Test → Live pattern:** The same boarding APIs are called **twice**:
1. **Test mode** — after KYC page 1 (business info), structural and transacting MIDs are created immediately (e.g., `merchant_001_test`). Merchant can start test payments right away.
2. **Live mode** — after full KYC + Persona PASS, **new** structural and transacting MIDs are created (e.g., `merchant_001`). Test MIDs are not reused.

> Once a name is used in test, it **cannot** be reused in production. Test and production names must be different.
---

## 2. Organization Hierarchy

### Structure 
```
monay_sandbox (Parent ORG )
  │
  ├── merchant_a_structural_test (Structural MID — groups a merchant)
  │     ├── merchant_a_branch1_test (Transacting MID — Branch 1)
  │     ├── merchant_a_branch2_test (Transacting MID — Branch 2)
  │     └── merchant_a_branch3_test (Transacting MID — Branch 3)
  │
  └── merchant_b_structural_test (Structural MID — another merchant)
        └── merchant_b_branch1_test (Transacting MID — single branch)
```

### Three Organization Types

| Type | Purpose | When to Use |
|----|----|----|
| `structural` | Groups a merchant's transacting MIDs | One per merchant — created first |
| `transacting` | Processes actual payments | One per branch/location — created under structural |
| `merchant` | Generic merchant org | TilliPay will mostly NOT use this type |

### Rules 

- **Always create structural MID first**, then transacting MID(s) under it
- **Do NOT create transacting MID directly under `monay_sandbox`** — this is not recommended
- One merchant can have **multiple branches** = multiple transacting MIDs under one structural MID
- Each transacting MID differentiates payments for that branch
- **Payments API uses the transacting MID** (via `v-c-merchant-id` header)

### Sandbox vs Production

| Attribute | Sandbox | Production |
|---|---|---|
| Parent Org ID | `monay_sandbox` | `monay_production` (TBD) |
| Naming | Append `_test` (e.g., `merchant_a_structural_test`) | Remove `_test` (e.g., `merchant_a_structural`) |
| API Host | `apitest.cybersource.com` | `api.cybersource.com` |
| P12 Certificate | Sandbox cert | Production cert (separate) |
| Card Numbers | Test cards only | Real cards |
| Settlement | No real fund movement | Real fund movement |

### Two Org ID Variables

Maintain **2 separate org ID variables** (in config/environment):

| Variable | QA / Staging | Production |
|---|---|---|
| `test_mode_org_id` | `monay_sandbox` | `monay_sandbox` |
| `live_mode_org_id` | `monay_sandbox` | production org ID (TBD) |

In QA/staging, both values are `monay_sandbox`. In production, test mode still uses `monay_sandbox` but live mode uses the production org ID (to be provisioned by Visa).
---

## 3. Merchant Onboarding Lifecycle

### End-to-End Flow
```
Step 1: Merchant Signup
  │  System: reactjs_gps (Portal UI)
  │  Merchant registers on TilliPay portal
  │
  ▼
Step 2: KYC Page 1 — Business Info
  │  System: nodejs_gps
  │  API: POST /v1/kyc/business_info
  │  Collects: Business name, address, MCC, contact info
  │  Call chain:
  │    React (KycNewBusiness) → submitKYCApi()
  │    → Node Route (kyc.js:31) → submitBusinessInfo()
  │    → Node Controller (kyc.controller.js:82) → saveAccountBusinessInfo()
  │    → Account Service (account.service.js:153) → registrationTestMerchants()
  │    → Merchant Service (merchant.service.js:565)
  │
  ▼
Step 3: TEST MODE BOARDING (triggered by KYC page 1)
  │  System: nodejs_gps → tilligps_java
  │  Trigger: registrationTestMerchants() reads payfac_provider from config table
  │  If payfac_provider = fiserv_ipg → existing IPG flow (dummy credentials)
  │  If payfac_provider = cybersource → CyberSource onboard API (below)
  │  Parent: test_mode_org_id (monay_sandbox)
  │  All names appended with _test
  │  NOTE: Unlike IPG, CyberSource test mode HITS the actual gateway
  │
  │  Call A: Create Structural MID
  │    Endpoint: POST /onboarding/v2/organizations
  │    Type: structural
  │    Name: {merchant_name}_structural_test
  │    Parent: monay_sandbox
  │
  │  Call B: Create Transacting MID
  │    Endpoint: POST /onboarding/v2/organizations
  │    Type: transacting
  │    Name: {merchant_name}_branch1_test
  │    Parent: structural MID from Call A
  │
  │  Call C: Activate Structural MID
  │    Endpoint: PATCH /onboarding/v2/organizations/{structural_mid}
  │    Body: { "organizationInformation": { "status": "ACTIVE" } }
  │
  │  Call D: Activate Transacting MID
  │    Endpoint: PATCH /onboarding/v2/organizations/{transacting_mid}
  │    Body: { "organizationInformation": { "status": "ACTIVE" } }
  │
  ▼
Step 4: Poll / Verify Test MIDs
  │  System: tilligps_java / tillipay_jobs (cron)
  │  API: GET /onboarding/v2/organizations/{organizationId}
  │  Verify: status → ACTIVE
  │
  ▼
Step 5: Store Test Merchant Config
  │  System: tilligps_java
  │  Stores: csOrgId, csTransactingOrgId in cybersource_merchant_config
  │  Inherits: P12 credentials from parent (Meta Key)
  │
  ▼
Step 6: Merchant can process TEST payments
  │  Payments via: POST /pts/v2/payments
  │  Header: v-c-merchant-id = {transacting_mid_test}
  │  NOTE: Hits actual CyberSource gateway (test cards only)
  │
  ▼
Step 7: Complete remaining KYC (pages 2-4)
  │  System: nodejs_gps
  │  Collects: Owner info, bank details, additional docs
  │  Bank details tokenized via Enigma Vault
  │
  ▼
Step 8: KYB Verification (Persona)
  │  System: Persona (other team)
  │  Input: Business docs, owner identity, EIN
  │  Output: PASS / FAIL
  │  Gate: Live mode CANNOT proceed until Persona returns PASS
  │
  ▼
Step 9: LIVE MODE BOARDING (after Persona PASS + full KYC approval)
  │  System: tilligps_java
  │  Parent: live_mode_org_id (monay_sandbox in QA, production org in prod)
  │  Creates NEW structural + transacting MIDs (test MIDs NOT reused)
  │  Names WITHOUT _test suffix
  │
  │  Call A: Create NEW Structural MID
  │    POST /onboarding/v2/organizations → {merchant_name}_structural
  │  Call B: Create NEW Transacting MID
  │    POST /onboarding/v2/organizations → {merchant_name}_branch1
  │  Call C: Activate Structural MID → ACTIVE
  │  Call D: Activate Transacting MID → ACTIVE
  │
  ▼
Step 10: Store Live Merchant Config
  │  Update cybersource_merchant_config with live MID values
  │
  ▼
Step 11: Merchant can process LIVE payments
     Payments via: POST /pts/v2/payments
     Header: v-c-merchant-id = {transacting_mid_live}
```

### Boarding API Calls Per Mode (v2)

Each boarding (test or live) requires **4 API calls** in sequence:

| | Call A — Create Structural | Call B — Create Transacting | Call C — Activate Structural | Call D — Activate Transacting |
|----|----|----|----|----|
| **Method** | POST | POST | PATCH | PATCH |
| **Endpoint** | `/onboarding/v2/organizations` | `/onboarding/v2/organizations` | `/onboarding/v2/organizations/{id}` | `/onboarding/v2/organizations/{id}` |
| **Type** | `structural` | `transacting` | — | — |
| **Parent** | `monay_sandbox` | Structural MID from Call A | — | — |
| **Name** | `{merchant}_structural_test` | `{merchant}_branch1_test` | — | — |
| **Products** | Not included | Included (payments, tokenManagement) | — | — |
| **Body** | organizationInformation + boardingPackageId | organizationInformation + boardingPackageId + products[] | `{ status: "ACTIVE" }` | `{ status: "ACTIVE" }` |
| **Result** | Creates grouping org (PENDING) | Creates payment-processing org (PENDING) | Structural goes ACTIVE | Transacting goes ACTIVE |

### Sample Request Bodies (from Partner Boarding Guide)

**Call A — Create Structural MID:**
```json
{
  "organizationInformation": {
    "parentOrganizationId": "monay_sandbox",
    "type": "structural",
    "businessInformation": {
      "name": "{merchant_name}_structural_test"
    }
  },
  "boardingPackageId": "{boarding_package_id}"
}
```

**Call B — Create Transacting MID:**
```json
{
  "organizationInformation": {
    "parentOrganizationId": "{structural_mid_from_call_A}",
    "type": "transacting",
    "businessInformation": {
      "name": "{merchant_name}_branch1_test",
      "doingBusinessAs": "{dba_name}",
      "address": {
        "country": "US",
        "administrativeArea": "CA",
        "locality": "San Francisco",
        "postalCode": "94105",
        "street1": "123 Main St"
      },
      "merchantCategoryCode": "5999"
    }
  },
  "boardingPackageId": "{boarding_package_id}",
  "contactInformation": [
    {
      "firstName": "{contact_first}",
      "lastName": "{contact_last}",
      "email": "{contact_email}",
      "phoneNumber": "{contact_phone}"
    }
  ],
  "products": {
    "payments": {
      "cardProcessing": {
        "currencies": {
          "USD": {}
        }
      }
    },
    "payerAuthentication": {
      "configurations": {}
    },
    "tokenManagement": {
      "configurations": {}
    }
  }
}
```

**Calls C & D — Activate MID:**
```json
{
  "organizationInformation": {
    "status": "ACTIVE"
  }
}
```

### IPG vs CyberSource Gateway Selection

| Aspect | IPG (Fiserv) — Existing | CyberSource — New |
|----|----|----|
| PayFac model | TilliPay is PayFac on IPG | TilliPay is PayFac on CyberSource |
| Boarding | Manual/hardcoded fake credentials | Programmatic via Boarding API |
| Test mode trigger | After KYC page 1 | After KYC page 1 |
| Test mode behavior | Java returns dummy responses, does NOT hit gateway | Hits actual CyberSource gateway (test cards) |
| Live mode trigger | After full KYC + approval | After full KYC + Persona PASS |
| Payment API | Fiserv IPG endpoints | CyberSource `/pts/v2/payments` |
| Determined by | `payfac_provider` column in `config` table | `payfac_provider` column in `config` table |

The `payfac_provider` value is read inside `registrationTestMerchants()` at `merchant.service.js:565` to determine IPG vs CyberSource flow.
---

## 4. KYB Dependency Flow

### Flow
```
                    ┌─────────────────┐
                    │  Merchant Signs │
                    │      Up         │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │ KYC Page 1      │
                    │ (Business Info) │
                    └────────┬────────┘
                             │
                ┌────────────┴────────────┐
                │                         │
       ┌────────▼────────┐       ┌────────▼────────┐
       │ payfac_provider │       │ payfac_provider │
       │ = fiserv_ipg    │       │ = cybersource   │
       └────────┬────────┘       └────────┬────────┘
                │                         │
       ┌────────▼────────┐       ┌────────▼────────┐
       │ Existing IPG    │       │ TEST MODE       │
       │ flow (dummy     │       │ BOARDING        │
       │ credentials)    │       │ (Structural +   │
       └────────┬────────┘       │  Transacting)   │
                │                └────────┬────────┘
                │                         │
                └────────────┬────────────┘
                             │
                    ┌────────▼────────┐
                    │ Merchant can    │
                    │ process TEST    │
                    │ payments        │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │ Complete KYC    │
                    │ (pages 2-4)     │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │  Persona KYB    │
                    └────────┬────────┘
                             │
                     ┌───────┴───────┐
                     │               │
              ┌──────▼──┐     ┌──────▼──┐
              │  PASS   │     │  FAIL   │
              └──────┬──┘     └──────┬──┘
                     │               │
           ┌─────────▼──────┐  ┌─────▼────────┐
           │ LIVE MODE      │  │ Notify       │
           │ BOARDING       │  │ Merchant     │
           │ (NEW Structural│  │ (rejected)   │
           │ + Transacting) │  │              │
           └─────────┬──────┘  └──────────────┘
                     │
           ┌─────────▼──────┐
           │ Merchant can   │
           │ process LIVE   │
           │ payments       │
           └────────────────┘
```

### What Gates What

| Gate | What Must Complete | What It Unlocks |
|-----|-----|-----|
| KYC page 1 (business info) | Business name, address, MCC, contact | Test mode boarding (CyberSource) or dummy creds (IPG) |
| Test MIDs created | Calls A, B, C, D success | Test payment processing |
| Remaining KYC (pages 2-4) | Owner info, bank details, docs | Persona KYB verification |
| Bank details tokenization | Enigma Vault tokenization | Bank account stored for settlement |
| Persona KYB PASS | Business verification, owner identity | Live mode boarding |
| Live MIDs created | NEW Calls A, B, C, D success | Live payment processing |

### Data Mapping: KYC → CyberSource Boarding

| Collected at KYC | Maps to CyberSource Boarding Field |
|---|---|
| Business legal name | `businessInformation.name` |
| DBA name | `businessInformation.doingBusinessAs` |
| Business address | `businessInformation.address` (country, administrativeArea, locality, postalCode, street1) |
| MCC code | `businessInformation.merchantCategoryCode` |
| Contact first/last name | `contactInformation[].firstName`, `lastName` |
| Contact email | `contactInformation[].email` |
| Contact phone | `contactInformation[].phoneNumber` |
| EIN / Tax ID | Used by Persona, not directly in boarding payload |
| Owner SSN, DOB | Used by Persona, not in v2 boarding payload |
| Bank account/routing | Tokenized via Enigma; used for settlement, not in boarding payload |

## 5. Settlement Workflow
### Flow
```
┌──────────┐     ┌──────────┐     ┌──────────────┐     ┌───────────┐
│ Customer │────>│ Authorize│────>│ Capture      │────>│ Batch     │
│ Payment  │     │ (201)    │     │ (201)        │     │ Close     │
└──────────┘     └──────────┘     └──────────────┘     └─────┬─────┘
                                                             │
                                                    ┌────────▼────────┐
                                                    │ Processor       │
                                                    │ Settlement      │
                                                    │ (Chase/Elavon/  │
                                                    │  Fiserv)        │
                                                    └────────┬────────┘
                                                             │
                                                    ┌────────▼────────┐
                                                    │ Funds arrive in │
                                                    │ TilliPay Master │
                                                    │ Settlement Acct │
                                                    └────────┬────────┘
                                                             │
                                                    ┌────────▼────────┐
                                                    │ TilliPay Splits │
                                                    │ Funds Per       │
                                                    │ Merchant        │
                                                    │ - Deduct fees   │
                                                    │ - Deduct comm.  │
                                                    └────────┬────────┘
                                                             │
                                                    ┌────────▼────────┐
                                                    │ Payout to       │
                                                    │ Merchant Bank   │
                                                    │ (via tokenized  │
                                                    │  bank details)  │
                                                    └─────────────────┘
```

### Transaction Lifecycle
```
AUTHORIZED ──▶ CAPTURED ──▶ SETTLED ──▶ PAID OUT
     │              │
     ▼              ▼
  VOIDED        REFUNDED
 (pre-capture)  (post-capture, partial or full)
```

### Payment APIs (All Tested and Working)

| Operation | API | Status |
|---|---|---|
| Authorize | `POST /pts/v2/payments` | 201 — Working |
| Capture | `POST /pts/v2/payments/{id}/captures` | 201 — Working |
| Void | `POST /pts/v2/payments/{id}/voids` | 201 — Working |
| Refund | `POST /pts/v2/payments/{id}/refunds` | 201 — Working |
| Reversal | `POST /pts/v2/payments/{id}/reversals` | 201 — Working |
| Credit | `POST /pts/v2/credits` | 201 — Working |

### How Payments Work (Meta Key / On-Behalf-Of)

TilliPay uses a single portfolio credential for all merchants:
```
POST /pts/v2/payments
  Auth: TilliPay portfolio P12 (JWT)
  Header: v-c-merchant-id = {transacting_mid}
  → CyberSource routes payment to the correct merchant
```
The transacting MID is the one created during boarding (e.g., `merchant_a_branch1_test` in sandbox). Each branch has its own transacting MID to differentiate payments.

### PayFac Settlement Responsibilities

| Responsibility | Details |
|---|---|
| Receive aggregated funds | From processor into TilliPay master settlement account |
| Track per-merchant transactions | Via `cybersource_transaction_log` — each transaction tagged with merchant's transacting MID |
| Calculate fees/commissions | TilliPay deducts its cut per transaction |
| Split and distribute | Payout to each merchant's bank account (tokenized via Enigma) |
| Handle refunds/chargebacks | Deduct from future merchant payouts |
| Reporting | Merchant dashboard: transactions, settlements, payouts |
| Reconciliation | Match CyberSource settlement reports with internal records |


## 6. Merchant Activation Process

### Flow
```
┌───────────────────────────────────────────┐
│         CyberSource Boarding API          │
│  Call A: Create Structural MID            │
│    POST /onboarding/v2/organizations      │
│  Call B: Create Transacting MID           │
│    POST /onboarding/v2/organizations      │
└─────────────────┬─────────────────────────┘
                  │
                  ▼
         Status: PENDING
                  │
                  ▼
    ┌─────────────────────────────────────┐
    │ Activate MIDs                       │
    │ PATCH /onboarding/v2/               │
    │ organizations/{id}                  │
    │ Body: { status: "ACTIVE" }          │
    └─────────────────┬───────────────────┘
                  │
                  ▼
    ┌─────────────────────────┐
    │ Verify status           │
    │ GET /onboarding/v2/     │
    │ organizations/{id}      │◀──── tillipay_jobs (cron)
    └────────────┬────────────┘
                 │
        ┌────────┴────────┐
        │                 │
   ┌────▼────┐      ┌────▼────┐
   │ SUCCESS │      │ FAILED  │
   └────┬────┘      └────┬────┘
        │                 │
        ▼                 ▼
  ┌───────────────┐  ┌──────────────┐
  │ Store config  │  │ Notify admin │
  │ in DB         │  │ + merchant   │
  └───────┬───────┘  └──────────────┘
          │
          ▼
  ┌───────────────────────────────┐
  │ Store Merchant Config (new)   │
  │ - csOrgId = structural MID    │
  │ - csTransactingOrgId =        │
  │   transacting MID             │
  │ - P12 creds inherited from    │
  │   parent (Meta Key)           │
  │ - environment = SANDBOX       │
  └───────────┬───────────────────┘
              │
              ▼
  ┌───────────────────────────────┐
  │ Post-Activation Checklist     │
  │ ☐ Merchant config in DB       │
  │ ☐ Test transaction verified   │
  │ ☐ TRID assigned (manual)      │
  │ ☐ MLE key provisioned (EBC)   │
  └───────────┬───────────────────┘
              │
              ▼
      Merchant is LIVE
```

### Activation via v2 API (if using Partner Boarding Guide endpoint)
```
PATCH /onboarding/v2/organizations/{organizationId}
```
```json
{
  "organizationInformation": {
    "status": "ACTIVE"
  }
}
```

### What Should Happen at Activation (To Be Implemented)
The activation flow needs to be built as a new service:
1. Call `PATCH /onboarding/v2/organizations/{id}` with `{ "organizationInformation": { "status": "ACTIVE" } }` for both structural and transacting MIDs
2. Poll CyberSource via `GET /onboarding/v2/organizations/{id}` to verify status
3. On `ACTIVE` → store merchant config in `cybersource_merchant_config` table (csOrgId, csTransactingOrgId)
4. Inherit P12 credentials from parent config (Meta Key — merchant never needs own keys)
5. Merchant can now process payments

### Test → Live Transition 

The same APIs are called **twice** — this is the core PayFac pattern for CyberSource:

| | Test Mode | Live Mode |
|---|---|---|
| **When** | After KYC page 1 (business info) | After full KYC + Persona PASS |
| **Parent Org** | `test_mode_org_id` (`monay_sandbox`) | `live_mode_org_id` (`monay_sandbox` in QA, production org in prod) |
| **Structural MID name** | `{merchant}_structural_test` | `{merchant}_structural` (NEW, not reused from test) |
| **Transacting MID name** | `{merchant}_branch1_test` | `{merchant}_branch1` (NEW, not reused from test) |
| **Hits gateway** | Yes — actual CyberSource gateway | Yes — actual CyberSource gateway |
| **Can process payments** | Yes — test cards only | Yes — real cards |
| **Settlement** | No real funds | Real fund movement |
---

## 7. Boarding API — Current Status

### Two API Approaches Found

| | BRS API (v1) | VAP Onboarding API (v2) |
|---|---|---|
| **Endpoint** | `POST /boarding/v1/registrations/{parentOrgId}` | `POST /onboarding/v2/organizations` |
| **Reference** | CyberSource REST SDK | Partner Boarding Guide PDF |
| **Auth** | JWT with P12 certificate only | HTTP Signature or JWT |
| **Body format** | `registrationInformation` + `organizationInformation` + `productInformation` | `organizationInformation` + `boardingPackageId` + `products[]` |
| **Implementation** | Not implemented | To be implemented (recommended) |

### API Testing Results

| API | Endpoint | Result | Issue |
|---|---|---|---|
| Board merchant (v2) | `POST /onboarding/v2/organizations` | 400 Bad Request | Generic error — likely invalid `boardingPackageId` or endpoint not provisioned |
| Board merchant (v1) | `POST /boarding/v1/registrations` | 401 Auth Failure | Requires JWT/P12 auth; Postman uses HTTP Signature |
---

## 8. Implementation Plan — CyberSource Onboarding 

> **Note:**  All onboarding-related code listed below needs to be built from scratch using the v2 Boarding API from the Partner Boarding Guide.

### Files To Be Created

| File | Purpose | Status |
|---|---|---|
| `CyberSourceOnboardingController.java` | `POST /cybersource/onboard/merchant`, `GET /cybersource/onboard/status/{id}` | To be created |
| `CyberSourceOnboardingService.java` | `onboardMerchant()`, `getOnboardingStatus()`, `storeMerchantConfig()` | To be created |
| `CyberSourceOnboardingClient.java` | v2 Boarding API calls — create org, activate org, get status | To be created |
| `CyberSourceOnboardingPayloadMapper.java` | Maps KYC data → v2 boarding request body | To be created |
| `MerchantOnboardingRequest.java` | Input DTO for onboarding endpoint | To be created |
| `MerchantOnboardingResponse.java` | Output DTO with structural/transacting MID info | To be created |
| `CyberSourceMerchantBoardingEntity.java` | Boarding record persistence (tracks lifecycle) | To be created |

### Node.js Integration Point

The CyberSource onboarding call is triggered from the existing KYC flow:
```
POST /v1/kyc/business_info
  → React: KycNewBusiness (new-business-info/index.js:156)
  → Node Route: kyc.js:31 → submitBusinessInfo()
  → Node Controller: kyc.controller.js:82 → saveAccountBusinessInfo()
  → Account Service: account.service.js:153 → registrationTestMerchants()
  → Merchant Service: merchant.service.js:565
      ├── If payfac_provider = fiserv_ipg:
      │     registerMerchant() → Java POST /gps/v2/merchant/registration
      │     saveMainMerchantCredentials() → apiKeyGeneration()
      │     registerSubMerchantForTest() → hardcoded fake credentials
      └── If payfac_provider = cybersource:  ← NEW
            Call Java CyberSource onboard API
            Create structural MID + transacting MID
```
### PayFac Provider Flag

| Item | Detail |
|---|---|
| **Table** | `config` (existing) |
| **New column** | `payfac_provider` |
| **Values** | `fiserv_ipg` or `cybersource` |
| **Read at** | `registrationTestMerchants()` in `merchant.service.js:565` |
| **Changeable via** | Admin API (no app restart needed) |

### Payment Gateway — Where the Value Comes From

The admin portal's **Main Merchant Details** page shows a Payment Gateway dropdown. The value displayed in the `getMerchantDetails` API response originates from:

| Layer | File | Detail |
|---|---|---|
| **Database table** | `account_config` | Column `payment_gateway` (STRING) — stores the gateway per merchant |
| **Model default** | `nodejs_gps/src/db/models/account_config.js:42` | `defaultValue: 'FISERV_IPG'` — set at Sequelize model level |
| **Sub-merchant inheritance** | `nodejs_gps/src/db/models/sub_merchant.js:55` | `payment_gateway` (STRING, no default) — inherits from `account_config` if NULL |
| **Inheritance logic** | `nodejs_gps/src/modules/merchant/merchant.service.js:791-796` | Sub-merchants get `payment_gateway` from `account_config` when their own value is NULL |
| **Admin UI (read)** | `gps_admin/src/layouts/admin/sub-merchants/components/mainMerchantDetails/index.js:368-399` | Payment Gateway dropdown (`<Select>` component) |
| **Admin UI (update)** | `gps_admin/src/apis/subMerchants.js` → `Fun_updateSubMerchant_api()` | Sends `PUT` with `payment_gateway` field |
| **Admin API endpoint** | `nodejs_gps/src/routes/auth/admin.js:535` | `PUT /v1/admin/update/submerchant/share_link/max_amount` |
| **Admin service** | `nodejs_gps/src/modules/admin/admin.service.js:1341-1390` | Validates gateway against `US_PAYMENT_GATEWAY_TYPE` or `IND_PAYMENT_GATEWAY_TYPE`, updates `account_config` |
| **Constants** | `nodejs_gps/src/utils/constants.js` | `PAYMENT_GATEWAY` object — currently includes: `FISERV_IPG`, `FISERV_BILLPAY`, `MERCHANT_E`, `SNAP_PAY`, etc. |
| **Redux initial state** | `gps_admin/src/store/slices/profile/index.js:5` | `paymentGateway: "FISERV_IPG"` — frontend default |

**Key point:** The `payment_gateway` value is a **Node.js concept** — stored in the `account_config` table, defaulted at the Sequelize model level, and served by the Node.js `getMerchantDetails` API. It is NOT set by Java.

### Before CyberSource (Current State)
- Every new merchant gets `payment_gateway = 'FISERV_IPG'` automatically (hardcoded default in `account_config.js:42`)
- Admin dropdown shows `FISERV_IPG` as default
- All sub-merchants inherit `FISERV_IPG`
- When merchant goes live, admin manually changes gateway to `BILLPAY`, `MERCHANT_E`, `SNAP_PAY` etc. based on where they onboard

### After CyberSource (New Behavior)
- System reads `payfac_provider` from config table
- If `payfac_provider = fiserv_ipg` → default stays `FISERV_IPG` (same as today)
- If `payfac_provider = cybersource` → default becomes `CYBERSOURCE` for new merchants
- Admin can still manually change the gateway later if needed
- `CYBERSOURCE` needs to be added to the constants and dropdown (doesn't exist yet)

### How the Gateway Value Flows
```
New Merchant Signup
  │
  ▼
Read payfac_provider from config table
  │
  ├── payfac_provider = fiserv_ipg
  │     → account_config.payment_gateway = 'FISERV_IPG' (current behavior)
  │
  └── payfac_provider = cybersource
        → account_config.payment_gateway = 'CYBERSOURCE' (new behavior)
  │
  ▼
Admin views Main Merchant Details
  │  GET /v1/merchant/getMerchantDetails?account_id=...&origin=US
  │  → reads account_config.payment_gateway → returns gateway value
  │
  ▼
Admin can override gateway later from Main Merchant Details dropdown
  │  PUT /v1/admin/update/submerchant/share_link/max_amount
  │  → validates against PAYMENT_GATEWAY constants
  │  → updates account_config.payment_gateway
  │
  ▼
Sub-merchants inherit gateway
  │  merchant.service.js:791-796 applies account_config.payment_gateway
  │  to any sub_merchant where payment_gateway is NULL
```

> **Note:** The merchant does NOT choose the gateway — TilliPay assigns it. When `payfac_provider` is set to `cybersource` in the config table, new merchants should automatically get `payment_gateway = 'CYBERSOURCE'` as their default.


### Database Tables

**cybersource_merchant_config** — stores merchant credentials after activation:
- `merchant_id`, `cs_org_id`, `cs_transacting_org_id`, `p12_cert_path`, `p12_key_id`, `p12_key_password`, `environment`, `is_active`

**cybersource_merchant_boarding** — tracks boarding lifecycle:
- `merchant_id`, `registration_id`, `boarding_status`, `cs_organization_id`, `business_name`, `boarding_flow`, `mode`, `is_active`

**transactionlog_cybersource** — transaction log (follows existing naming: `transactionlog_fiserv`, `transactionlog_bill_pay`, `transactionlog_snap_pay`, etc.):
- `merchant_id`, `transaction_type`, `cs_transaction_id`, `client_req_id`, `request_endpoint`, `response_status`, `http_status_code`, `latency_ms`, `error_message`

**cybersource_transaction_log_rr** — request-response detail log (follows existing pattern: `ipg_transaction_log_rr`, `snappay_transaction_log_rr`, etc.):
- Stores full request/response payloads between Node, Java, and CyberSource gateway
- Used by the admin Unzip feature to extract and debug transactions

### Unzip Transaction Feature (Admin Portal)

The admin portal has an **Unzip** page (`gps_admin/src/layouts/admin/unzip/index.jsx`) that allows extracting request/response data for debugging. CyberSource must be integrated into this existing feature.

**How Unzip works today:**
1. Admin enters a sub-merchant ID → clicks "Get Tables"
2. A dropdown shows available transaction log tables (e.g., `transactionlog_fiserv`, `transactionlog_bill_pay`, `transactionlog_snap_pay`.....)
3. Admin selects a table → field dropdown populates (e.g., `client_req_id`)
4. Admin pastes a value (e.g., client request ID) → clicks "Extract"
5. System returns all request/response data between Node, Java, and the gateway for that transaction

**What needs to be added for CyberSource:**

| Change | File | Detail |
|---|---|---|
| Create transaction log table | Database | `transactionlog_cybersource` — follows existing naming convention |
| Create RR table | Database | `cybersource_transaction_log_rr` — stores request/response payloads |
| Create Java entity | `TransactionlogCybersource.java` | Entity for `transactionlog_cybersource` (follow `TransactionlogFiserv.java` pattern) |
| Create RR entity | `CybersourceTransactionLogRREntity.java` | Entity for `cybersource_transaction_log_rr` (follow `IPGTransactionRREntity.java` pattern) |
| Add to unzip mapping | `TransactionUnzipDetailsService.java:177-191` | Add `childTables.put("transactionlog_cybersource", "cybersource_transaction_log_rr")` |
| Table appears in dropdown | Automatic | Once the table and mapping exist, it will appear in the admin Unzip page dropdown |

**Existing unzip table mapping (in `TransactionUnzipDetailsService.java`):**
```
transactionlog_fiserv         → ipg_transaction_log_rr
transactionlog_bill_pay       → bp_transaction_log_rr
transactionlog_snap_pay       → snappay_transaction_log_rr
transactionlog_commerce_hub   → ch_transaction_log_rr
transactionlog_merchant_e     → merchante_transaction_log_rr
transactionlog_paya           → paya_transaction_log_rr
transactionlog_paymentus      → paymentus_transaction_log_rr
transactionlog_cybersource    → cybersource_transaction_log_rr  ← NEW
```

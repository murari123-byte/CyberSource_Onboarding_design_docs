# CyberSource Payment Integration Design for TilliPay

## 1. High-Level Architecture

```
  React UI                Node.js API             Java Service            CyberSource
  (gps_payments_app)      (gps_node_sdk)          (gps-java)              REST APIs
 +-----------------+    +------------------+    +--------------------+    +------------------+
 | Payment form    |--->| /v2/us/payment   |--->| /cybersource/*     |--->| /pts/v2/payments |
 | Token mgmt UI   |    | cybersource.js   |    | CyberSourceCtrl    |    | /tms/v2/*        |
 |                 |<---|  gateway module  |<---|  Service + Client  |<---|                  |
 +-----------------+    +------------------+    +--------------------+    +------------------+
         |                                              |
    Flex Microform                               PostgreSQL DB
    (card capture)                               (Java-owned)

Gateway selection is driven by `account_config.payment_gateway`. When set to `"CYBERSOURCE"`, the Node SDK routes requests to the new `cybersource.js` gateway module, which forwards them to new Java REST endpoints under `/cybersource/`.

All new Java code lives in a new package: `com.utilli.gps.cybersource/`. No existing code in `fiserv/`, `worldpay/`, or `commercehub/` packages is modified. No changes to Node routes, controllers, or React components.

## 2. Integration Points

**Node SDK Layer:** A new `cybersource.js` module in `gps_node_sdk` receives payment and token requests when the merchant's gateway is `CYBERSOURCE`. It forwards the request to the Java service, passing the `gpsToken` for authentication.

**Java Service Layer:** A new `CyberSourceController` exposes REST endpoints for payment and token operations. The controller delegates to `CyberSourceService`, which builds CyberSource API payloads and invokes the `CyberSourceClient`.

**Authentication Flow:**
1. Node obtains a `gpsToken` (existing JWT mechanism) and passes it to Java in the `Authorization` header
2. Java validates the `gpsToken`, then loads the merchant's P12 certificate from the credential store
3. Java authenticates with CyberSource using JWT signed with the P12 certificate
4. CyberSource API calls include the `v-c-merchant-id` header set to the merchant's Transacting Org ID


## 3. Business Scenarios -- API Design

### Summary Table

| # | Scenario                 | TilliPay Java Endpoint                 | CyberSource API                          |
|---|--------------------------|----------------------------------------|------------------------------------------|
| 1 | Only Payment             | POST /cybersource/payment              | POST /pts/v2/payments                    |
| 2 | Payment + Save Card      | POST /cybersource/payment              | POST /pts/v2/payments (with token info)  |
| 3 | Payment with Saved Token | POST /cybersource/payment              | POST /pts/v2/payments (with instrument)  |
| 4 | Create Token Only        | POST /cybersource/save/card            | POST /tms/v2/customers                   |
| 5 | Edit Token               | PATCH /cybersource/update/token        | PATCH /tms/v2/payment-instruments/{id}   |
| 6 | Delete Token             | DELETE /cybersource/delete/token       | DELETE /tms/v2/payment-instruments/{id}  |


### Scenario 1: Only Payment (Card, No Save)

**Purpose:** Customer pays with a card and does not want to save it for future use.

**TilliPay Endpoint:** POST /cybersource/payment
- Key request fields: paymentType=Card, isSaveCard=N, transientToken, amount, currency, billTo, merchantRef
- Key response fields: csTransactionId, status (AUTHORIZED/DECLINED), approvalCode, responseCode

**CyberSource API:** POST /pts/v2/payments
- Sends: tokenInformation.transientToken, orderInformation.amountDetails, orderInformation.billTo, clientReferenceInformation.code

**Flow:** Customer enters card in Flex Microform, which returns a transient token to the browser. React sends the token + payment details to Node. Node routes to Java (POST /cybersource/payment, paymentType=Card, isSaveCard=N). Java loads merchant credentials, calls POST /pts/v2/payments with v-c-merchant-id header. CyberSource authorizes and returns transaction ID + status. Java logs the transaction and returns the result.


### Scenario 2: Payment + Save Card

**Purpose:** Customer pays and opts to save their card for future purchases.

**TilliPay Endpoint:** POST /cybersource/payment
- Key request fields: paymentType=Card, isSaveCard=Y, transientToken, amount, currency, billTo, merchantRef
- Key response fields: csTransactionId, status, approvalCode, customerTokenId, paymentInstrumentId

**CyberSource API:** POST /pts/v2/payments
- Sends: same as Scenario 1 plus tokenInformation.actionList=["TOKEN_CREATE"]

**Flow:** Same as Scenario 1, but isSaveCard=Y triggers Java to add TOKEN_CREATE to the payload. CyberSource processes the payment AND creates a permanent token in one call. Response includes both the payment result and token references. Java stores token references in cybersource_customer_token table before returning.


### Scenario 3: Payment with Saved Token

**Purpose:** Returning customer pays using a previously saved card.

**TilliPay Endpoint:** POST /cybersource/payment
- Key request fields: paymentType=Token, paymentInstrumentId, amount, currency, merchantRef
- Key response fields: csTransactionId, status, approvalCode, responseCode

**CyberSource API:** POST /pts/v2/payments
- Sends: paymentInformation.paymentInstrument.id, orderInformation.amountDetails

**Flow:** Customer selects a saved card from the UI. React sends paymentInstrumentId + payment details to Node. Node routes to Java (paymentType=Token). Java validates the token exists in DB, builds payload using paymentInformation.paymentInstrument.id. CyberSource retrieves full card data from its vault and processes the payment.


### Scenario 4: Create Token Only (Save Card Without Payment)

**Purpose:** Customer saves a card for future use without making a payment.

**TilliPay Endpoint:** POST /cybersource/save/card
- Key request fields: transientToken, billTo, customerEmail
- Key response fields: customerTokenId, paymentInstrumentId, instrumentIdentifierId, maskedCard, cardNetwork

**CyberSource API:** POST /tms/v2/customers
- Sends: buyerInformation, paymentInformation with transient token reference

**Flow:** Customer enters card in Flex Microform. React sends transient token + billing info to Node. Node routes to Java (POST /cybersource/save/card). Java calls POST /tms/v2/customers. CyberSource creates Customer Token, Payment Instrument, and Instrument Identifier. Java stores token references and masked card info in DB.


### Scenario 5: Edit Token (Update Saved Card)

**Purpose:** Customer updates a saved card (e.g., new expiration date, billing address).

**TilliPay Endpoint:** PATCH /cybersource/update/token
- Key request fields: paymentInstrumentId, updated fields (expirationMonth, expirationYear, billTo)

**CyberSource API:** PATCH /tms/v2/payment-instruments/{paymentInstrumentId}

**Flow:** React sends updated fields + paymentInstrumentId to Node. Node forwards to Java. Java validates the token exists, calls PATCH /tms/v2/payment-instruments/{id}, updates the local record, returns confirmation.


### Scenario 6: Delete Token (Remove Saved Card)

**Purpose:** Customer removes a saved card from their account.

**TilliPay Endpoint:** DELETE /cybersource/delete/token
- Key request fields: paymentInstrumentId

**CyberSource API:** DELETE /tms/v2/payment-instruments/{paymentInstrumentId}

**Flow:** React sends paymentInstrumentId to Node. Node forwards to Java. Java validates the token exists, calls DELETE /tms/v2/payment-instruments/{id}, soft-deletes the local record, returns confirmation.


## 4. CyberSource API Field Mapping

### Payment Fields (Scenarios 1, 2, 3)

| TilliPay Request Field     | CyberSource API Field                                |
|----------------------------|------------------------------------------------------|
| transientToken             | tokenInformation.transientToken                      |
| paymentInstrumentId        | paymentInformation.paymentInstrument.id              |
| amount                     | orderInformation.amountDetails.totalAmount           |
| currency                   | orderInformation.amountDetails.currency              |
| merchantRef                | clientReferenceInformation.code                      |
| billTo.firstName           | orderInformation.billTo.firstName                    |
| billTo.lastName            | orderInformation.billTo.lastName                     |
| billTo.address1            | orderInformation.billTo.address1                     |
| billTo.city                | orderInformation.billTo.locality                     |
| billTo.state               | orderInformation.billTo.administrativeArea           |
| billTo.postalCode          | orderInformation.billTo.postalCode                   |
| billTo.country             | orderInformation.billTo.country                      |
| billTo.email               | orderInformation.billTo.email                        |
| isSaveCard=Y               | tokenInformation.actionList=["TOKEN_CREATE"]         |

### Token Management Fields (Scenarios 4, 5, 6)

| TilliPay Request Field     | CyberSource API Field                               |
|----------------------------|-----------------------------------------------------|
| transientToken             | paymentInformation (within TMS customer create)     |
| customerEmail              | buyerInformation.email                              |
| expirationMonth            | card.expirationMonth                                |
| expirationYear             | card.expirationYear                                 |
| billTo fields              | billTo (within payment instrument)                  |


## 5. Database Design

Three new tables in the Java service PostgreSQL database. No changes to existing tables.

### cybersource_merchant_config -- CyberSource credentials and config per merchant

| Column                | Type         | Purpose                                          |
|-----------------------|--------------|--------------------------------------------------|
| id                    | BIGSERIAL PK | Auto-generated primary key                       |
| merchant_id           | BIGINT UQ    | TilliPay merchant identifier                     |
| cs_org_id             | VARCHAR(50)  | CyberSource organization ID                      |
| cs_transacting_org_id | VARCHAR(50)  | Transacting org ID (used as v-c-merchant-id)     |
| p12_cert_path         | VARCHAR(255) | Path or Vault reference for P12 certificate      |
| p12_key_id            | VARCHAR(100) | Key ID associated with the P12 cert              |
| environment           | VARCHAR(10)  | SANDBOX or PRODUCTION                            |
| is_active             | BOOLEAN      | Whether this config is active                    |
| created_date          | TIMESTAMP    | Record creation timestamp                        |
| updated_date          | TIMESTAMP    | Last update timestamp                            |

### cybersource_transaction_log -- Audit log for every CyberSource API call

| Column             | Type         | Purpose                                          |
|--------------------|--------------|--------------------------------------------------|
| id                 | BIGSERIAL PK | Auto-generated primary key                       |
| merchant_id        | BIGINT       | TilliPay merchant identifier                     |
| transaction_type   | VARCHAR(30)  | PAYMENT, SAVE_CARD, UPDATE_TOKEN, DELETE_TOKEN   |
| cs_transaction_id  | VARCHAR(64)  | CyberSource transaction/request ID               |
| request_endpoint   | VARCHAR(100) | CyberSource API endpoint called                  |
| request_summary    | TEXT         | Masked summary of request sent                   |
| response_status    | VARCHAR(20)  | AUTHORIZED, DECLINED, FAILED, SUCCESS, ERROR     |
| response_code      | VARCHAR(10)  | CyberSource response code                        |
| http_status_code   | SMALLINT     | HTTP status returned by CyberSource              |
| latency_ms         | INTEGER      | Round-trip time in milliseconds                  |
| error_message      | TEXT         | Error details if failed                          |
| idempotency_key    | VARCHAR(100) | Client-provided idempotency key                  |
| created_date       | TIMESTAMP    | Record creation timestamp                        |

### cybersource_customer_token -- Tokenized card references from CyberSource TMS

| Column                   | Type         | Purpose                                     |
|--------------------------|--------------|---------------------------------------------|
| id                       | BIGSERIAL PK | Auto-generated primary key                  |
| merchant_id              | BIGINT       | TilliPay merchant identifier                |
| customer_id              | BIGINT       | TilliPay customer identifier                |
| cs_customer_token_id     | VARCHAR(64)  | CyberSource customer token ID               |
| cs_payment_instrument_id | VARCHAR(64)  | CyberSource payment instrument ID           |
| cs_instrument_ident_id   | VARCHAR(64)  | CyberSource instrument identifier ID        |
| card_last_four           | CHAR(4)      | Last 4 digits of card for display           |
| card_network             | VARCHAR(20)  | VISA, MASTERCARD, AMEX, DISCOVER            |
| expiration_month         | CHAR(2)      | Card expiration month                       |
| expiration_year          | CHAR(4)      | Card expiration year                        |
| is_active                | BOOLEAN      | Soft-delete flag (false = deleted)          |
| created_date             | TIMESTAMP    | Record creation timestamp                   |
| updated_date             | TIMESTAMP    | Last update timestamp                       |


## 6. Sequence Diagrams

### Scenario 1: Card Payment (No Save)

```
Customer       React UI       Node SDK        Java Service      CyberSource
   |              |              |                  |                |
   |--enter card->|         [Flex Microform: card goes to CS]        |
   |              |<--------transient token---------|                |
   |--click pay-->|--POST /pay-->|--POST /payment-->|                |
   |              |              | paymentType=Card |                |
   |              |              | isSaveCard=N     |--POST /pts/v2->|
   |              |              |                  |   /payments    |
   |              |              |                  |<--AUTHORIZED---|
   |              |              |<---result--------|--log to DB     |
   |<---receipt---|<---result----|                  |                |
```

### Scenario 2: Payment + Save Card (same flow, key difference noted)

Customer       React UI       Node SDK        Java Service      CyberSource
   |              |              |                  |                |
   |--enter card->|         [Flex Microform: card goes to CS]        |
   |  [save=Y]    |<--------transient token---------|                |
   |--click pay-->|--POST /pay-->|--POST /payment-->|                |
   |              |              | isSaveCard=Y     |--POST /pts/v2->|
   |              |              |                  | +TOKEN_CREATE  |
   |              |              |                  |<--AUTHORIZED---|
   |              |              |                  | +tokenIds      |
   |              |              |<---result--------|--save token+log|
   |<---receipt---|<---result----|                  |                |
```

### Scenario 3: Token-Based Payment

```
Customer       React UI       Node SDK        Java Service      CyberSource
   |              |              |                  |                |
   |--select card>|              |                  |                |
   |--click pay-->|--POST /pay-->|--POST /payment-->|                |
   |              |              | paymentType=     |--lookup token  |
   |              |              | Token            |  in DB         |
   |              |              |                  |--POST /pts/v2->|
   |              |              |                  | +instrument.id |
   |              |              |                  |<--AUTHORIZED---|
   |              |              |<---result--------|--log to DB     |
   |<---receipt---|<---result----|                  |                |
```

### Token Management (Scenarios 4, 5, 6)

**Create Token (4):** React captures card via Flex Microform, sends transient token to Node, Node forwards to Java POST /cybersource/save/card, Java calls POST /tms/v2/customers, stores token references in DB, returns masked card info.

**Edit Token (5):** React sends updated fields to Node, Node forwards to Java PATCH /cybersource/update/token, Java calls PATCH /tms/v2/payment-instruments/{id}, updates local record, returns confirmation.

**Delete Token (6):** React sends paymentInstrumentId to Node, Node forwards to Java DELETE /cybersource/delete/token, Java calls DELETE /tms/v2/payment-instruments/{id}, soft-deletes local record, returns confirmation.

## 7. Java Files and Endpoints

All new Java files reside under `com.utilli.gps.cybersource`, following the same pattern as existing `CommerceHub` and `WorldPay` gateway packages.

### 7.1 Java Files

| Layer | File Name | Purpose |
|---|---|---|
| **Controller** | CyberSourceController.java | REST controller — exposes all CyberSource endpoints to Node. Receives gpsToken + merchantId headers, delegates to service |
| **Service** | CyberSourceService.java | Business logic — validates requests, routes by paymentType/isSaveCard, calls mapper + client, logs transactions, persists tokens |
| **Client** | CyberSourceApiClient.java | HTTP client wrapper — builds HTTP requests to CyberSource APIs, handles JWT auth with P12 cert, manages timeouts and retries |
| **Mapper** | CyberSourcePayloadMapper.java | Transforms TilliPay request DTOs into CyberSource API payload structures (different mapping per scenario) |
| **Request DTO** | ClientPaymentRequestCyberSource.java | Inbound payment request bean — fields: paymentType, isSaveCard, transientToken, paymentInstrumentId, amount, currency, billTo, merchantRef |
| **Response DTO** | ClientPaymentResponseCyberSource.java | Outbound payment response bean — fields: csTransactionId, status, approvalCode, responseCode, customerTokenId, paymentInstrumentId |
| **Request DTO** | ClientTokenRequestCyberSource.java | Inbound token request bean — fields: transientToken, paymentInstrumentId, customerEmail, expirationMonth, expirationYear, billTo |
| **Response DTO** | ClientTokenResponseCyberSource.java | Outbound token response bean — fields: customerTokenId, paymentInstrumentId, instrumentIdentifierId, cardLastFour, cardNetwork |
| **Entity** | CyberSourceMerchantConfigEntity.java | JPA entity for cybersource_merchant_config table — stores merchant's CyberSource org IDs, P12 cert path, environment |
| **Entity** | CyberSourceTransactionLogEntity.java | JPA entity for cybersource_transaction_log table — logs every CyberSource API call with request/response/latency |
| **Entity** | CyberSourceCustomerTokenEntity.java | JPA entity for cybersource_customer_token table — stores saved card token references and masked card info |
| **Bean** | BillingAddress.java | Nested bean for billing address fields (firstName, lastName, address1, city, state, postalCode, country, email) |

### 7.2 Java Endpoints (exposed by CyberSourceController)

All endpoints require headers: `gpsToken` (authentication) and `merchantId` (merchant context).

| Method | Endpoint | Scenario | What It Does | Request Body | CyberSource API Called |
|---|---|---|---|---|---|
| POST | /cybersource/payment | 1, 2, 3 | Processes a card payment. Behavior depends on `paymentType` and `isSaveCard` fields in the request body. When paymentType=Card and isSaveCard=N, does payment only. When isSaveCard=Y, also saves the card as a token. When paymentType=Token, pays using a previously saved card. | ClientPaymentRequestCyberSource | POST /pts/v2/payments |
| POST | /cybersource/save/card | 4 | Saves a card for future use without making a payment. Takes a Flex Microform transient token and creates a permanent token in CyberSource TMS. Stores token references in our DB. | ClientTokenRequestCyberSource | POST /tms/v2/customers |
| PATCH | /cybersource/update/token | 5 | Updates a saved card's details (expiration date, billing address). Takes a paymentInstrumentId and the updated fields. | ClientTokenRequestCyberSource | PATCH /tms/v2/payment-instruments/{id} |
| DELETE | /cybersource/delete/token | 6 | Removes a saved card. Takes paymentInstrumentId as a query parameter. Deletes from CyberSource and soft-deletes from our DB. | None (query param) | DELETE /tms/v2/payment-instruments/{id} |
| GET | /cybersource/transaction/enquiry/{merchantTransactionId} | — | Retrieves details of a past transaction using the merchant's transaction ID. | None (path param) | GET /pts/v2/payments/{id} |
| GET | /cybersource/payment/refund/{merchantTransactionId} | — | Initiates a full or partial refund for a captured transaction. Optional `amount` query parameter for partial refunds. | None (path + query param) | POST /pts/v2/payments/{id}/refunds |

### 7.3 How Node Consumes These Endpoints

Node SDK (`cybersource.js` gateway module) calls these Java endpoints the same way it calls existing CommerceHub endpoints:

1. Node receives payment/token request from React UI
2. Node checks `account_config.payment_gateway` — if `"CYBERSOURCE"`, routes to `cybersource.js`
3. `cybersource.js` calls the corresponding Java endpoint above, passing `gpsToken` and `merchantId` as headers
4. Java processes the request, calls CyberSource APIs, and returns the response
5. Node returns the response to React UI

## 8. Security

### PCI DSS Compliance

Card data is captured exclusively through CyberSource Flex Microform, an iframe hosted by CyberSource. Raw card numbers and CVVs never touch TilliPay servers (Node or Java). This maintains PCI SAQ-A compliance, the lightest certification level.

For token-based payments (Scenario 3), only the CyberSource-issued payment instrument ID is sent -- no card data is transmitted or stored by TilliPay.
""
When a customer needs to enter their card number and CVV, TilliPay does not show its own input fields. Instead, CyberSource provides a small iframe (Flex Microform) that gets embedded inside TilliPay's payment page. The customer types their card details directly into that iframe.

The key point: the card data goes straight from the customer's browser to CyberSource's servers. It never passes through TilliPay's React UI, Node.js API, or Java service. CyberSource then returns a transient token (a temporary reference, valid ~15 minutes) back to the browser. TilliPay only ever sees and works with that transient token, not the actual card number or CVV.)
""
### Card Data Encryption

Any card-adjacent data (masked card number, expiration) stored in the cybersource_customer_token table uses the existing `Ecrypter.java` utility for encryption at rest. Full card numbers are never stored in TilliPay databases.

### CyberSource Credential Storage

| Credential         | Storage Location                                  |
|--------------------|---------------------------------------------------|
| P12 Certificate    | Secrets vault (AWS Secrets Manager / Vault)       |
| P12 Password       | Secrets vault (never in code, config, or DB)      |
| Key ID             | cybersource_merchant_config table                 |
| Org ID             | cybersource_merchant_config table                 |
| Environment (URL)  | cybersource_merchant_config table                 |

### JWT Authentication with CyberSource

All CyberSource API calls are authenticated via JWT signed with the merchant's P12 certificate. The CyberSource Java SDK handles JWT construction automatically when provided the P12 cert and key ID. HTTP Signature authentication is not used (deprecated September 2026). Message Level Encryption (MLE) is enabled for all API calls as it becomes mandatory September 2026.


## 9. Error Handling

### CyberSource Error Code Mapping

| CyberSource Status / Code         | HTTP Status | TilliPay Error Response                |
|-----------------------------------|-------------|----------------------------------------|
| AUTHORIZED                        | 200         | Success -- return transaction details  |
| DECLINED                          | 200         | Payment declined -- return reason code |
| INVALID_REQUEST (missing fields)  | 400         | VALIDATION_ERROR with field details    |
| NOT_AUTHENTICATED (401)           | 401         | CREDENTIAL_ERROR -- alert ops team     |
| NOT_FOUND (token/instrument)      | 404         | TOKEN_NOT_FOUND                        |
| SERVER_ERROR (500)                | 502         | CYBERSOURCE_ERROR -- retry eligible    |
| SERVICE_UNAVAILABLE (503)         | 502         | CYBERSOURCE_UNAVAILABLE                |
| GATEWAY_TIMEOUT (504)             | 504         | CYBERSOURCE_TIMEOUT -- retry eligible  |
| DUPLICATE_REQUEST                 | 409         | Return cached result from original     |

### Retry Strategy

Retries apply only to transient failures (HTTP 502, 503, 504 from CyberSource). Non-retryable errors (400, 401, 404) fail immediately.

- Retry schedule: exponential backoff at 1s, 2s, 4s, 8s (max 4 attempts)
- Each retry is logged in cybersource_transaction_log with attempt number
- If all retries fail, the error is returned to the caller with CYBERSOURCE_UNAVAILABLE


## 10. Scalability Considerations

### Future ACH/eCheck Support

The endpoint and service design accommodates future payment types. The `paymentType` field in PaymentRequestDto can be extended to support ACH/eCheck without changing the endpoint structure. CyberSource supports eCheck via the same /pts/v2/payments endpoint with different paymentInformation fields.

### Idempotency

All payment endpoints accept an optional `idempotencyKey` header. Java checks the cybersource_transaction_log table for a matching key before calling CyberSource. If found, the cached response is returned without making a duplicate API call. CyberSource also supports server-side idempotency, providing a second layer of protection.

### Circuit Breaker

A circuit breaker wraps all CyberSource API calls in CyberSourceApiClient:
- **CLOSED** (normal): requests flow through; failures are counted
- **OPEN** (after 5 consecutive failures): all requests fail immediately with CYBERSOURCE_UNAVAILABLE; no calls to CyberSource
- **HALF-OPEN** (after 30 seconds): one test request is allowed through; success resets to CLOSED, failure returns to OPEN

## 11. Recommendation

Use 6 separate API endpoints as described in the document. This matches the existing CommerceHub gateway pattern already in use in TilliPay, where each business scenario has its own endpoint with clear request/response contracts.

The payment endpoint (POST /cybersource/payment) handles Scenarios 1-3 via the `paymentType` and `isSaveCard` fields, keeping the interface simple while supporting all payment variations. Token management endpoints (Scenarios 4-6) each have distinct HTTP methods and paths, following REST conventions.

This approach ensures consistency with existing TilliPay gateway integrations and allows the Node SDK to route to CyberSource using the same patterns established for other gateways.
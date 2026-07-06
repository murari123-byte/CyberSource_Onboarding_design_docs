# CyberSource API Integration -- Architecture & Approach

---

## 1. System Architecture

```
┌──────────┐       ┌──────────────────────────┐       ┌────────────────┐
│  Client   │──────>│     Our Backend           │──────>│  CyberSource   │
│  (Web/    │ REST  │                           │ HTTPS │  REST APIs     │
│   Mobile) │<──────│  ┌─────────────────────┐  │<──────│                │
└──────────┘       │  │ Onboarding Service  │  │       └───────┬────────┘
     │              │  │ Payment Service     │  │               │
     │              │  │ Webhook Listener    │  │          Webhooks
     │              │  └──────────┬──────────┘  │               │
     │              │             │              │<──────────────┘
     │              │  ┌──────────▼──────────┐  │
     │              │  │  PostgreSQL + Redis  │  │
     │              │  └─────────────────────┘  │
     │              └──────────────────────────┘
     │
     └──── Flex Microform (CyberSource iframe for card entry)
           Card data never touches our servers
```

---

## 2. Three Core Capabilities

| Capability | CyberSource API | What It Does |
|---|---|---|
| **Merchant Onboarding** | `POST /boarding/v1/registrations` + PECS API | Board new merchants, create org hierarchy, enable products |
| **Payment Processing** | `POST /pts/v2/payments`, `/captures`, `/refunds`, `/voids` | Full payment lifecycle: authorize, capture, refund, void, reverse |
| **Token Management** | TMS API + Flex Microform | Store cards securely as tokens, PCI SAQ-A compliant |

---

## 3. CyberSource Org Hierarchy

```
Portfolio (our partner account, provisioned by CyberSource)
  └── Merchant Org (one per business)
        └── Transacting Org (processes actual payments)
```

Boarding requires **two API calls minimum**: create merchant org, then create transacting org beneath it.

---

## 4. Authentication Approach

| Aspect | Choice |
|---|---|
| Auth method | JWT with P12 certificate (via SDK) |
| Encryption | MLE enabled (mandatory Sept 2026) |
| Card capture | Flex Microform iframe -- card data never hits our servers |
| Key storage | Secrets vault (AWS Secrets Manager / HashiCorp Vault) |

---

## 5. Payment Flow

```
AUTHORIZE ──> CAPTURE ──> SETTLE
    │             │
    ├── VOID      ├── REFUND (full/partial)
    └── REVERSE   └── VOID (pre-settlement)
```

Default: **Auth-then-Capture** (hold funds at checkout, settle at shipment).

---

## 6. Resilience Strategy

| Concern | Approach |
|---|---|
| Retries | Exponential backoff (1s → 2s → 4s → 8s), only on 502 / SERVER_ERROR |
| Circuit breaker | Open after 5 failures, half-open after 30s |
| Idempotency | Client-provided `Idempotency-Key` header, cached in DB + Redis |
| Concurrency | `SELECT FOR UPDATE` DB locks to prevent double-capture / over-refund |
| Webhook reliability | HMAC signature validation + polling fallback for missed events |

---

## 7. Environments

| | Sandbox | Production |
|---|---|---|
| Base URL | `apitest.cybersource.com` | `api.cybersource.com` |
| Credentials | Separate P12 cert per env | Separate P12 cert per env |

---

## 8. Implementation Approach

```
Phase 1: Foundation
  SDK wrapper (JWT + MLE + retry + circuit breaker)
  Database schema
  Payments: authorize + capture + sale
  Flex Microform card capture

Phase 2: Merchant Onboarding
  BRS + PECS integration
  Org hierarchy management
  Boarding error recovery

Phase 3: Full Operations
  Refund, void, reversal
  Token lifecycle
  Webhook listener + polling fallback

Phase 4: Production Readiness
  Key rotation automation
  Monitoring + alerting
  PCI SAQ-A assessment
  Go-live
```

---

## 9. Key Risks

| Risk | Mitigation |
|---|---|
| HTTP Signature deprecated Sept 2026 | JWT from day one |
| P12 cert expires unnoticed | Alert at 60/30/7 days |
| CyberSource outage | Circuit breaker + 503 to clients |
| Double-charge | DB locking + idempotency |
| Card data breach | Flex Microform only -- never handle raw card data |


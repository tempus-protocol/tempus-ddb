# B2A Financial Gate for Multi-Agent Crews — Architecture Blueprint

*Standardized architectural specification for implementing cryptographic toll gates in autonomous financial multi-agent systems (CrewAI, LangGraph, AutoGen, OpenClaw, Hermes Agent).*

---

## 🔄 Interaction Flow

```mermaid
sequenceDiagram
    autonumber
    actor CFO as Finance Operator / Admin
    participant Decisor as Decisor Agent (CrewAI / LangGraph / AutoGen)
    participant Gate as Tempus Financial Gate
    participant Exec as Isolated Payment Executor
    participant Stripe as External Payment Rail (Stripe / Bank API)

    CFO->>Gate: Install signed policy bundle (vendor allowlist, max minor units, currency exponents)
    Decisor->>Gate: Submit locally signed payment intent (money amount string, asset, beneficiary, idempotency_key)
    Gate->>Gate: Validate agent signature, policy constraints, currency exponents, ceilings and rules
    alt Exceeds Policy (e.g. amount > ceiling or unlisted vendor)
        Gate-->>Decisor: Gate-signed denial trace (BLOCKED) with reason code
    else Within Policy
        Gate-->>Decisor: Single-use payment permit (ALLOWED, expires in 60s) with verify_url
    end
    Decisor->>Exec: Present payment permit
    Exec->>Exec: Verify Gate signature, unconsumed state, and expiration
    Exec->>Stripe: Execute charge / transfer with isolated provider credential (via PaymentTransport)
    Stripe-->>Exec: Payment confirmation (charge_id: ch_3M...)
    Exec->>Gate: Commit executor-signed outcome (status: SUCCEEDED, external_ref: ch_3M...)
    Gate->>Gate: Invalidate permit permanently & append gate-signed receipt
    Gate-->>Decisor: Verifiable financial receipt
    Note over CFO,Stripe: Internal and external auditors can verify payment provenance offline
```

---

## 🏛️ System Role Mapping

| Generic Security Role | Financial Implementation | Protection Guarantee |
|---|---|---|
| **Requester (Decisor)** | **CrewAI Decisor / LangGraph Node** | Signs the payment request; cannot deny requesting the transfer. |
| **Authorizer** | **Tempus Financial Gate** | Prevents an agent from approving its own disbursement. |
| **Policy Engine** | **Signed Money Policy Bundle** | Enforces per-intent amount ceilings, currency allowlists and exponents, action/resource/executor patterns and optional typed rules. |
| **Payment Permit** | **Single-Use Cryptographic Permit** | Protects against duplicate charges, double-spending, and network replay attacks. |
| **Isolated Executor** | **`tempus-payment-executor` (contrib reference)** | Holds the provider credential in an isolated process; inaccessible to agents. The reference uses a `PaymentTransport` with a mock transport, so bring your own provider. |
| **Financial Receipt** | **Gate-Signed Receipt + Executor Outcome** | Immutable audit trail binding intent, authorization, and external transaction ID. |

---

## 📋 Machine Contracts & Schemas

### 1. Payment Intent with Universal Money Contract (`tempus.action-intent.v1`)
Submitted by the Decisor Agent to the Gate:
```json
{
  "schema_version": "tempus.action-intent.v1",
  "tenant_id": "corporate-treasury",
  "agent_id": "<64-hex-agent-public-key>",
  "idempotency_key": "inv-2026-09-vendor-acme",
  "action_type": "finance.disburse",
  "resource": "stripe/connected-accounts/acct_12345",
  "requested_at": 1725868800000000,
  "input": {
    "recipient_id": "vendor_acme_corp",
    "invoice_number": "INV-99824",
    "notes": "Approved Q3 infrastructure billing"
  },
  "money": {
    "amount": "4500.00",
    "asset": "USD",
    "beneficiary": "vendor_acme_corp"
  }
}
```

> **Exact amounts, real currency decimals.** Money is `{"amount": "<decimal string>", "asset": "<currency>", "beneficiary": "<id>"}`. Floating-point numbers are rejected. A policy can set `currency_exponents` (for example `{"JPY": 0, "KWD": 3}`) so the gate reads each currency in its own decimals; `max_money_amount_minor` and policy `rules` see those minor units. `amount_minor` with `currency` is accepted when it agrees with `amount`/`asset`.

### 2. Financial Permit (`tempus.authorization-receipt.v1`)
Issued and signed by the Gate. The amount ceiling and currency exponents live in the signed
policy bundle the permit binds by digest; the permit itself carries the decision, policy
digest and allowed executor identities:
```json
{
  "schema_version": "tempus.authorization-receipt.v1",
  "action_id": "<sha256-hex-deterministic-action-id>",
  "tenant_id": "corporate-treasury",
  "agent_id": "<64-hex-agent-public-key>",
  "intent_hash": "<sha256-hex-of-canonical-intent>",
  "decision": "ALLOWED",
  "reason_codes": ["POLICY_ALLOWED"],
  "policy_version": "treasury-payments-v1",
  "policy_digest": "<sha256-hex-of-signed-policy>",
  "evidence_digest": "<sha256-hex-of-policy-evidence>",
  "executor_constraints": {
    "allowed_executors": ["<64-hex-executor-public-key>"]
  },
  "issued_at": 1725868800000000,
  "expires_at": 1725868860000000,
  "gate_id": "<64-hex-gate-public-key>",
  "gate_signer": {
    "public_key": "<64-hex-gate-public-key>",
    "signer_uri": "file://keys.json",
    "key_version": 1,
    "algorithm": "Ed25519"
  },
  "verify_url": "https://tempus-protocol.github.io/tempus-ddb/verify.html#action=<action_id>",
  "authorization_id": "<sha256-hex-of-receipt-body>",
  "gate_signature": "<128-hex-digest-signature>"
}
```

### 3. Executor Outcome (`tempus.action-outcome.v1`) and Financial Execution Receipt (`tempus.execution-receipt.v1`)
The executor reports the outcome and signs it; the Gate then signs the execution receipt:
```json
{
  "schema_version": "tempus.execution-receipt.v1",
  "authorization_id": "<from-permit>",
  "action_id": "<from-permit>",
  "intent_hash": "<from-permit>",
  "outcome_hash": "<sha256-hex-of-outcome-without-signature>",
  "executor_id": "<64-hex-executor-public-key>",
  "status": "SUCCEEDED",
  "completed_at": 1725868805000000,
  "gate_id": "<64-hex-gate-public-key>",
  "verify_url": "https://tempus-protocol.github.io/tempus-ddb/verify.html#action=<action_id>",
  "receipt_id": "<sha256-hex-of-receipt-body>",
  "gate_signature": "<128-hex-digest-signature>"
}
```
The signed outcome may carry `external_reference` (for example `ch_3M45ABCXYZ1234`) and an
`output` object with the provider's response. A provider timeout or ambiguous result is
recorded as `UNKNOWN` and never retried automatically.

---

## 🔒 Security Checklist for Financial Operations

- [x] **Exact Decimal Amounts:** Money amounts are decimal strings with at most the currency's decimals (`"4500.00"`), or `amount_minor` in minor units; floating-point numbers are rejected.
- [x] **Exact Currency Codes and Exponents:** `asset` and `allowed_currencies` take exact 3-letter codes; `currency_exponents` tells the Gate and verifiers how many decimals a currency has, and `max_money_amount_minor` is checked in those minor units.
- [x] **Strict Credential Isolation:** The provider credential is present only in the isolated executor runtime, never in LLM prompts or CrewAI agent configurations. The contrib `tempus-payment-executor` reference uses a `PaymentTransport` with a mock transport, so bring your own provider transport.
- [x] **Atomic Single-Use Invalidation:** Consuming a permit permanently flags it in SQLite; retry attempts abort immediately.
- [x] **Idempotency Binding:** `idempotency_key` deterministically derives `action_id`; reusing a key with different content is refused with `TEMPUS_IDEMPOTENCY_CONFLICT`.
- [x] **Ambiguous Outcome Recovery:** A provider timeout or ambiguous result is recorded as `UNKNOWN` and is never retried automatically; reconcile it manually.

---

## ⚠️ Known Limitations & Threat Boundaries
* **Executor Infrastructure Trust:** The executor holds the real provider credential. If the host machine running the executor is compromised, an attacker could interact directly with the provider outside of Tempus. The contrib reference executor ships a mock transport only.
* **Banking Ledger Authority:** Tempus receipts prove authorization and intention; they do not replace Stripe's official monthly financial statements.
* For full threat modeling details, see [THREAT_MODEL.md](../../THREAT_MODEL.md).

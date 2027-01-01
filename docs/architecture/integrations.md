# Matchi | Integration Catalogue

**Version:** 0.1 · **Status:** Planning draft · **Approval:** Pending

## 1. Principles

Integrations must be selected based on security, jurisdiction, reliability, cost, accessibility, data minimisation, and exit options. No provider is selected by this document.

## 2. Candidate integration domains

| Domain | Purpose | Key controls |
|---|---|---|
| Identity verification | Validate individuals and representatives | Minimise evidence transfer; retain result and reference where possible |
| Business verification | Validate registration and status | Jurisdiction coverage, freshness, source provenance |
| E-signature | Execute NDAs and agreements | Legal validity, signer identity, audit evidence, masking workflow |
| Video/audio | Browser meetings | Access tokens, no recording by default, data-region review |
| Email/SMS | Notifications and verification codes | Generic confidential notifications, anti-abuse controls |
| Search | Provider and opportunity discovery | Access-aware indexing, deletion propagation |
| Document scanning | Malware and file validation | Quarantine, size/type restrictions, safe processing |
| Analytics | Product and operational metrics | Data minimisation, aggregation, role restrictions |
| Billing | Subscription and platform fee collection | Separate platform fees from project payments |
| Support | Customer support and case management | Redaction, role-based access, retention controls |

## 3. Integration pattern

Use provider adapters behind internal interfaces. Keep provider-specific identifiers and payloads out of core domain logic where possible. Apply authentication, signed callbacks, request validation, idempotency, retries with limits, timeouts, circuit breakers, and reconciliation for asynchronous events.

## 4. Data-sharing review

Before enabling an integration, document the data sent, purpose, legal basis, recipient, region, retention, subprocessors, security posture, breach obligations, and deletion process. Do not send full identity or opportunity content when a verification token or status is sufficient.

## 5. Vendor assessment

Evaluate security certifications and independent reports, encryption, access controls, audit capability, data residency, incident history, availability, accessibility, pricing, support, portability, and contractual terms. Certification alone is not sufficient evidence of suitability.

## 6. Failure handling

A provider outage must not cause accidental disclosure or inconsistent workflow state. Sensitive actions should fail closed. Retry-safe operations require idempotency keys and reconciliation. Users should receive clear status without exposing provider secrets or confidential data.

## 7. Open decisions

Select vendors only after requirements and jurisdiction coverage are documented. Record alternatives, evaluation scores, contract owner, data-processing terms, exit plan, and periodic review date.

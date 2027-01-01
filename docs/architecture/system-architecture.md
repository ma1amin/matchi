# Matchi | System Architecture

**Version:** 0.1 · **Status:** Conceptual architecture · **Approval:** Pending

## 1. Architecture objectives

The architecture must support confidentiality, strong tenant and opportunity isolation, bilingual web experiences, auditable workflows, maintainability, and incremental scaling. Technology selection is intentionally open until requirements, cost, and operational constraints are validated.

## 2. Logical domains

- Identity and access management
- Organisations and memberships
- Verification and credentials
- Opportunity management
- Taxonomy and capability profiles
- Matching and eligibility
- Invitations and applications
- Briefing, Q&A, and messaging
- Proposal management and evaluation
- Agreements and disclosure
- Reputation and outcome records
- Billing and subscription entitlements
- Administration, moderation, and audit
- Notifications and integrations
- Analytics and reporting

## 3. Logical components

A responsive web client communicates with an authenticated application/API layer. Domain services enforce business rules and authorisation. A relational system of record stores transactional data. Object storage holds protected documents. Search infrastructure supports discovery. Background workers handle notifications, verification callbacks, document processing, and scheduled tasks. Observability services collect privacy-aware telemetry.

This is a logical model, not a commitment to microservices. A modular monolith may be preferable initially if it provides clear domain boundaries and lower operational complexity.

## 4. Trust boundaries

Treat browser clients, external providers, uploaded documents, integrations, and administrative tools as separate trust boundaries. Never rely on UI hiding as an access control. Every API and file access must enforce server-side authorisation.

Identity records should be separated logically and access-controlled independently from blind-stage profile projections. Disclosure should be an explicit domain action with a recorded authorisation.

## 5. Security architecture

Use strong authentication, MFA for privileged roles, secure sessions, RBAC plus resource-level authorisation, tenant isolation, encryption, secrets management, rate limiting, input validation, output encoding, secure file scanning, and immutable or tamper-evident audit records where feasible.

## 6. Data and integration architecture

Use a system of record for core entities. External services should be accessed through controlled adapters with timeouts, retries, idempotency, failure handling, and minimal data sharing. Avoid coupling core workflow state to a single provider.

## 7. Availability and resilience

Define service-level objectives, recovery point objective (RPO), recovery time objective (RTO), backup policy, disaster recovery, and dependency failure behaviour before launch. Sensitive workflows should fail closed when authorisation or disclosure status cannot be confirmed.

## 8. Deployment

Use separate development, test, staging, and production environments. Protect production data, isolate secrets, automate build and deployment checks, and require approval for production changes. Infrastructure as code and reproducible environments are recommended.

## 9. Decisions required

Hosting provider and region, application framework, database, search engine, video provider, e-signature provider, identity verification provider, queue, observability stack, deployment model, and service objectives remain open.

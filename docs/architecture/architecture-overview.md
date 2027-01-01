# Matchi Architecture Overview
> Working architecture direction | v0.1 | Proposed, not an implementation record

## 1. Architecture goals
The architecture must support confidential multi-party workflows, progressive disclosure, auditable decisions, Arabic/English experiences, and controlled scale across industries and regions.

## 2. Logical architecture

```mermaid
flowchart TB
    U[Opportunity Owners] --> WEB[Responsive Web Experience]
    P[Providers and Partners] --> WEB
    A[Platform Operators] --> ADMIN[Admin Workspace]
    WEB --> API[API and Application Services]
    ADMIN --> API
    API --> IAM[Identity and Access]
    API --> OPP[Opportunity Lifecycle]
    API --> MATCH[Matching and Qualification]
    API --> PROP[Proposal and Evaluation]
    API --> DISC[Confidentiality and Disclosure]
    API --> MSG[Notifications and Moderated Q&A]
    API --> GOV[Governance and Audit]
    IAM --> DB[(Operational Data Store)]
    OPP --> DB
    MATCH --> DB
    PROP --> DB
    DISC --> VAULT[(Protected Document Storage)]
    MSG --> DB
    GOV --> AUDIT[(Append-only Audit Records)]
    API --> EXT[External Verification and Communication Providers]
```

## 3. Core domains
| Domain | Responsibility |
|---|---|
| Identity and access | Authentication, MFA, sessions, roles, organisation membership |
| Opportunity management | Drafting, publication, qualification, lifecycle and deadlines |
| Matching | Eligibility rules, relevance scoring, human qualification |
| Participation | Invitations, applications, eligibility and controlled access |
| Proposals | Submission, versioning, structured commercial and technical responses |
| Evaluation | Criteria, scoring, reviewer separation, decision records |
| Confidentiality | Disclosure levels, redaction, NDA status, identity release |
| Communication | Moderated Q&A, notifications, controlled sessions |
| Governance | Verification, moderation, complaints, audit and administration |

## 4. Security boundaries
- Keep verified identity data separate from the pseudonymous participation profile.
- Enforce opportunity-level authorisation on every read and write.
- Treat document metadata, attachments, free text, and live sessions as possible identity leakage channels.
- Store sensitive files in protected storage with short-lived authorised access.
- Record disclosure decisions and privileged administrative actions.
- Never expose hidden budgets or private evaluation notes through search, logs, notifications, exports, or analytics.

## 5. Data and service principles
- Use a relational system of record for transactional workflows.
- Keep file storage separate from transactional records.
- Use explicit state transitions and server-side policy checks.
- Design idempotent operations for submissions, notifications, and webhook processing.
- Separate audit records from mutable business records.
- Introduce search indexing and asynchronous processing only where requirements justify them.

## 6. Deployment direction
A modular application is the preferred starting point unless scale or team boundaries justify separate services. Define bounded domains and stable interfaces first; split services only when operational evidence supports it.

## 7. Architecture decisions still open
- Cloud and hosting region strategy.
- Framework, language, and database selection.
- Identity provider and verification vendors.
- Document encryption and key-management approach.
- Search engine and matching implementation.
- Video / voice provider and no-recording enforcement model.
- Data residency, retention, and deletion requirements by jurisdiction.
- Availability, recovery, RPO, and RTO targets.

## 8. Required validation
Threat-model the identity boundary, opportunity access, proposal integrity, document handling, administrator privileges, and disclosure workflow before implementation. Validate all architecture decisions against the product requirements and applicable legal obligations.

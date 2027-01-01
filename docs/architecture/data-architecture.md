# Matchi | Data Architecture

**Version:** 0.1 · **Status:** Conceptual draft · **Approval:** Pending

## 1. Objectives

Design a data model that supports multi-tenant organisations, confidential opportunities, controlled identity disclosure, structured proposals, and auditable decisions.

## 2. Core conceptual entities

- User
- Organisation
- OrganisationMembership
- Role and Permission
- VerificationCase and VerificationEvidenceReference
- ProviderCapability
- Credential
- Opportunity
- OpportunityWorkPackage
- OpportunityRequirement
- DisclosurePolicy
- OpportunityParticipant
- Invitation and Application
- BriefVersion
- Question and Clarification
- Proposal and ProposalVersion
- EvaluationCriterion and EvaluationRecord
- SelectionDecision
- Agreement and SignatureStatus
- DisclosureEvent
- Introduction
- EngagementOutcome
- ReputationEvidence
- Subscription and Entitlement
- FeeObligation
- SupportCase and ModerationAction
- AuditEvent
- Notification

## 3. Identity separation

Store legal identity and verification data separately from blind-stage presentation data. A provider's public-to-opportunity representation should use a controlled projection containing only approved capability information and neutral identifiers.

Disclosure should not mutate or overwrite identity records. It should create an auditable event authorising specific fields or documents to specific recipients for a defined purpose.

## 4. Tenant and resource isolation

Every organisation-owned resource must have an explicit tenant or ownership relationship. Opportunity access should be based on participant membership and disclosure policy, not merely organisation membership. Prevent insecure direct object references through server-side authorisation on every request.

## 5. Document storage

Store file metadata and content separately. Use private object storage, opaque identifiers, short-lived authorised download links, malware scanning, content-type validation, size limits, and metadata sanitisation. Track classification, owner, opportunity, access policy, retention class, and deletion status.

## 6. Audit data

Record actor, action, target, timestamp, outcome, relevant policy version, and correlation identifier. Avoid putting sensitive content, credentials, or full identity evidence into logs. Protect audit records from ordinary user modification.

## 7. Search and derived data

Search indexes and analytics datasets are derived data stores and must preserve access restrictions. Do not index hidden identity fields or restricted content into broadly accessible search. Deletion and permission changes must propagate to indexes, caches, and exports.

## 8. Retention and lifecycle

Assign retention classes to each data category. Support legal holds, deletion workflows, backup expiry, and evidence of disposal. The final schedule requires jurisdictional legal review.

## 9. Data quality

Use controlled taxonomies, validation, versioning, provenance, and correction workflows. Store timestamps consistently and retain currency and locale context for commercial values.

## 10. Open decisions

Physical schema, database technology, tenant model, encryption key strategy, search indexing, data residency, backup retention, analytics access, and retention schedule remain open.

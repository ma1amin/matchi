# Matchi | Product Requirements Document

**Version:** 0.1 · **Status:** Initial baseline draft · **Approval:** Pending

## 1. Purpose

Define the product capabilities and quality requirements for Matchi. This document is a baseline for review, not an implementation-ready specification. Detailed acceptance criteria, edge cases, and legal rules must be refined before development.

## 2. Product scope

Matchi is a responsive web platform for confidential opportunity creation, participant verification, provider discovery, qualification, briefing, Q&A, proposal submission, evaluation, NDA workflow, identity disclosure, and post-introduction records.

Arabic and English are required from the first release. The initial product does not include native mobile apps or project payment processing.

## 3. User groups

- Opportunity owner and authorised organisation members
- Provider and provider organisation members
- Platform administrator and operator
- Verification reviewer
- Moderator or support operator
- Enterprise workspace administrator
- Read-only auditor, where required

A person may hold more than one business role, but permissions and data boundaries must remain explicit.

## 4. Functional requirements

### Identity and accounts
- FR-001: Users can register, authenticate, recover accounts, and manage profile data.
- FR-002: Users can represent an individual or an organisation where permitted.
- FR-003: The platform supports verification workflows and records status, evidence references, reviewer, and decision.
- FR-004: Users can manage team membership and delegated permissions.

### Opportunity management
- FR-010: Eligible owners can create, save, submit, edit, pause, cancel, and close opportunities according to lifecycle rules.
- FR-011: Opportunity forms vary by category and engagement type.
- FR-012: Owners can configure budget visibility, disclosure level, participation mode, deadlines, and provider count.
- FR-013: The platform validates required information and flags incomplete or contradictory briefs.
- FR-014: Owners can define evaluation criteria before proposal review.

### Matching and participation
- FR-020: The platform discovers providers using capability, category, credentials, location, availability, and other approved attributes.
- FR-021: Mandatory eligibility checks occur before relevance ranking.
- FR-022: Matching results provide explainable reasons and do not use paid membership as a technical ranking advantage.
- FR-023: The platform supports invitations and controlled applications.
- FR-024: A competitive opportunity can configure its participant limit, subject to platform policy.

### Confidential workflow
- FR-030: The platform masks identity and identifying metadata during blind stages.
- FR-031: Access to opportunity information is controlled by disclosure level and participant authorisation.
- FR-032: Participants can submit questions through moderated Q&A.
- FR-033: Material answers can be shared consistently with the relevant participant group.
- FR-034: The platform supports browser-based text, audio, and video sessions, subject to the approved technical design.
- FR-035: Live meetings are not recorded under the current product direction.

### Proposals and evaluation
- FR-040: Providers can submit, revise, withdraw, and view proposal status within configured deadlines.
- FR-041: Proposal templates are configurable by opportunity type.
- FR-042: Owners can compare proposals against predeclared criteria.
- FR-043: The platform records shortlist, selection, rejection, and decision rationale where required.
- FR-044: Opportunities can select one or multiple providers.

### Agreements and disclosure
- FR-050: The platform supports standard and opportunity-specific confidentiality agreements.
- FR-051: Agreement status and signing evidence are recorded.
- FR-052: Identity disclosure requires the configured authorisation conditions.
- FR-053: The platform records who authorised disclosure, what was disclosed, to whom, and when.

### Administration and trust
- FR-060: Administrators can review participants, opportunities, reports, and policy exceptions according to role.
- FR-061: Sensitive administrative actions are logged.
- FR-062: The platform supports complaints, moderation, restrictions, and appeals.
- FR-063: Verification and reputation indicators are distinguishable and evidence-based.

### Commercial capabilities
- FR-070: The platform supports free registration and configurable subscription entitlements.
- FR-071: Paid entitlements cannot override eligibility or technical evaluation rules.
- FR-072: The platform can record fee obligations and outcomes once the commercial model is approved.
- FR-073: Project payments between parties remain outside the platform in the initial scope.

### Language and accessibility
- FR-080: All core journeys support Arabic and English.
- FR-081: Layout supports RTL and LTR correctly.
- FR-082: Search supports relevant Arabic-English terminology and synonyms.
- FR-083: Dates, numbers, and currencies follow user and opportunity locale settings.

## 5. Non-functional requirements

- Security: secure authentication, least privilege, tenant isolation, encryption, auditability, and secure file handling.
- Privacy: data minimisation, purpose limitation, controlled disclosure, and documented retention.
- Availability: define service objectives and recovery targets before launch.
- Performance: establish measurable response-time targets for key journeys and search.
- Scalability: support growth in users, opportunities, documents, and concurrent sessions.
- Accessibility: target WCAG 2.2 AA where applicable.
- Localisation: no hard-coded language assumptions; support RTL and LTR.
- Observability: privacy-aware logs, metrics, traces, alerts, and operational dashboards.
- Maintainability: modular architecture, automated tests, documented interfaces, and controlled releases.

## 6. Business rules

1. Verification status is not a guarantee of service quality.
2. Paid membership does not buy technical ranking or bypass eligibility.
3. No identity disclosure before the required authorisation and agreement conditions.
4. Opportunity owners define criteria before reviewing proposals.
5. Participants receive consistent material clarifications.
6. The platform does not record live meetings under the current direction.
7. The platform is not the contracting party for provider engagements under the initial model.
8. New providers are not penalised solely for having no platform history.

## 7. Dependencies

Legal review of NDA and e-signature workflows; identity and business verification providers; video/audio infrastructure; secure document storage; notification delivery; search infrastructure; analytics; and market-specific compliance assessments.

## 8. Acceptance approach

Each requirement must be mapped to user stories, acceptance criteria, test cases, and evidence. Security-sensitive requirements require negative testing and access-control verification. Bilingual journeys require functional and linguistic review in both directions.

## 9. Open specification items

Detailed user permissions, opportunity state machine, matching weights, scoring policy, exact verification tiers, retention schedules, service objectives, subscription entitlements, fee trigger, integration providers, and legal terms remain open.

# Matchi | Development Plan

**Version:** 0.1 · **Status:** Initial plan · **Approval:** Pending

## 1. Delivery objective

Deliver a complete, secure, bilingual web platform before public launch. Work may be developed in phases, with internal testing and a controlled private beta used for validation. Public launch requires all agreed release scope and acceptance criteria to be met.

## 2. Workstreams and gates

| Phase | Workstream | Key outputs | Exit gate |
|---|---|---|---|
| P0 | Business validation | Approved concept, segments, category hypotheses, business model | Founder approval and evidence plan |
| P1 | Product definition | PRD, roles, journeys, lifecycle, matching rules | Requirements baselined |
| P2 | Trust and legal | Confidentiality, verification, privacy, terms, NDA process | Legal and operational review |
| P3 | Architecture and UX | Architecture, data model, threat model, bilingual UX | Architecture and design review |
| P4 | Platform foundation | Identity, organisations, RBAC, audit, localisation | Foundation tests pass |
| P5 | Core opportunity workflows | Create, qualify, invite, brief, Q&A, proposals, evaluation | End-to-end workflow passes |
| P6 | Trust workflows | Verification, NDA, disclosure, moderation, reporting | Security and policy tests pass |
| P7 | Commercial and admin | Subscriptions, entitlements, enterprise administration, fee records as approved | Commercial controls validated |
| P8 | Quality and assurance | Functional, security, performance, accessibility, recovery tests | No release-blocking findings |
| P9 | Controlled beta | Limited users, operational monitoring, feedback | Beta exit criteria met |
| P10 | Public launch readiness | Support, legal, security, operations, rollback, communications | Formal launch approval |

## 3. Dependencies

Product requirements precede architecture. Legal review precedes production NDA and disclosure workflows. Data classification precedes storage and retention implementation. Role and permission definitions precede sensitive workflow development. Vendor selection precedes integration implementation.

## 4. Delivery controls

- Maintain a prioritised backlog linked to requirements.
- Define acceptance criteria before implementation.
- Track risks, assumptions, issues, and decisions.
- Use small reviewed changes and automated CI.
- Maintain separate environments and synthetic test data.
- Require security review for identity, disclosure, file, and permission changes.
- Record evidence for phase exit gates.

## 5. Milestone tracking

Each milestone should include owner, planned start and finish, dependencies, deliverables, acceptance criteria, status, risks, and evidence links. Dates and estimates are intentionally not set until scope and delivery capacity are understood.

## 6. Definition of done

A feature is done only when requirements are met, tests pass, Arabic and English behaviour is reviewed, accessibility and security impacts are addressed, logs and support needs are considered, documentation is updated, and acceptance evidence is recorded.

## 7. Launch gates

No public launch with unresolved critical security issues, unapproved legal terms, broken confidentiality controls, incomplete core bilingual journeys, untested recovery, or unsupported operational processes.

## 8. Open items

Team capacity, technology stack, estimates, delivery dates, category scope, beta cohort, vendor dependencies, and release thresholds require approval.

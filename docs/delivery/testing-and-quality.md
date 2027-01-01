# Matchi | Testing and Quality Strategy

**Version:** 0.1 · **Status:** Baseline draft · **Approval:** Pending

## 1. Quality objectives

Verify that Matchi behaves correctly, protects confidential information, applies permissions consistently, supports Arabic and English, and remains usable and reliable under expected conditions.

## 2. Test layers

- Unit tests for domain rules and validation.
- Integration tests for database, storage, queues, and external providers.
- API contract and authorisation tests.
- End-to-end tests for complete owner, provider, and administrator journeys.
- Regression tests for critical workflows.
- Security tests and penetration testing.
- Performance, load, and resilience tests.
- Accessibility and usability testing.
- Arabic and English linguistic and layout review.
- Backup restoration and disaster recovery tests.

## 3. Critical test scenarios

- A provider cannot access another provider's proposal.
- A user cannot access another tenant's restricted resources.
- Identity remains hidden until authorised disclosure.
- Hidden budget data never appears in provider views or derived outputs.
- Uploaded documents do not expose identifying metadata in blind stages.
- Notifications do not reveal confidential content.
- Revoked participants lose access according to policy.
- Administrative access is logged and constrained.
- Failed NDA completion does not trigger disclosure.
- External provider callbacks cannot forge verification or signature state.
- RTL and LTR layouts preserve field order, validation, and navigation.
- New providers can qualify without a historical reputation score.

## 4. Test data

Use synthetic identities, organisations, documents, and opportunities in non-production. Never copy real identity evidence or confidential customer proposals into development or test environments without an approved, lawful, protected process.

## 5. Quality gates

Release-blocking defects include unauthorised disclosure, cross-tenant access, privilege escalation, data loss, broken identity verification, and critical security vulnerabilities. Other severity thresholds and service targets must be defined before launch.

## 6. Evidence

Retain test plans, automated results, manual test records, defect references, security findings, remediation evidence, accessibility results, and release sign-off. Evidence must not itself expose sensitive user data.

## 7. Beta feedback

Collect structured feedback from both opportunity owners and providers. Separate usability issues, process friction, trust concerns, matching quality, and technical defects. Prioritise issues by risk and impact rather than volume alone.

## 8. Open items

Test tooling, supported browser matrix, performance targets, accessibility conformance target, severity definitions, penetration-test scope, beta sample, and acceptance thresholds require approval.

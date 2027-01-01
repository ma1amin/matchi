# Matchi | Threat Model

**Version:** 0.1 · **Status:** Initial threat model · **Approval:** Pending

## 1. Scope and method

This initial model identifies key assets, trust boundaries, threat actors, and plausible attack paths. It is not a completed security assessment. A detailed STRIDE-based review and data-flow diagrams must be completed against the selected architecture.

## 2. Assets

- Legal identity and verification evidence
- Confidential opportunity briefs and restricted documents
- Provider proposals and commercial terms
- NDA and signature records
- Hidden budget and evaluation information
- User accounts, sessions, and permissions
- Matching and reputation data
- Audit logs and administrative tools
- Enterprise tenant data and integration credentials

## 3. Threat actors

External attackers, malicious or compromised users, dishonest providers or owners, colluding participants, compromised administrators, malicious insiders, compromised vendors, and automated scraping or abuse operators.

## 4. Trust boundaries

Browser to application; user to organisation; participant to opportunity; blind-stage data to identity vault; application to file storage; platform to external providers; administrator to privileged systems; tenant to tenant; and production to non-production.

## 5. Threat scenarios

| Threat | Potential impact | Core mitigations |
|---|---|---|
| Account takeover | Access to opportunities and proposals | MFA, anomaly detection, secure recovery |
| IDOR or broken authorisation | Cross-user or cross-tenant disclosure | Server-side resource checks and negative tests |
| Identity leakage in documents | Loss of anonymity | Metadata sanitisation, previews, user warnings |
| Hidden budget exposure | Commercial disadvantage | Data separation, access tests, output review |
| Malicious file upload | Malware or parser compromise | Quarantine, scanning, sandboxed processing |
| Insider misuse | Identity or document exposure | Least privilege, just-in-time access, audit review |
| Proposal collusion | Unfair competition | Isolation, behavioural monitoring, reporting |
| Fake verification evidence | Fraud and trust loss | Source validation, reviewer controls, appeals |
| Search-index leakage | Restricted content exposure | Access-aware indexing and deletion propagation |
| Integration compromise | Data exfiltration or workflow abuse | Minimal scopes, signed callbacks, vendor review |
| Meeting identity inference | Anonymity failure | Neutral labels, no recording, participant guidance |
| Audit tampering | Loss of accountability | Protected logs and restricted administration |
| Denial of service | Service disruption | Rate limits, capacity controls, incident playbooks |

## 6. Abuse cases

A participant may attempt to infer identity from a portfolio, ask another participant to disclose contact details, submit a proposal containing identifiers, exploit a moderator, create duplicate accounts, or use the platform to harvest commercial intelligence. Controls must cover both technical attacks and misuse of legitimate features.

## 7. Security requirements derived

- Enforce access control at every data boundary.
- Test all blind-stage views and exports for identity leakage.
- Keep hidden budget data out of provider-facing responses and analytics.
- Protect verification evidence separately.
- Monitor administrative identity access.
- Prevent proposal visibility across competing providers.
- Make disclosure a deliberate, auditable workflow.
- Validate external callbacks and integration permissions.
- Maintain abuse reporting and incident escalation.

## 8. Validation plan

Create data-flow diagrams, enumerate endpoints and roles, run threat workshops, test tenant isolation, test disclosure transitions, inspect documents and notifications for leakage, conduct penetration testing, and retest after remediation.

## 9. Open items

Architecture-specific attack paths, risk ratings, threat ownership, residual-risk acceptance, abuse thresholds, and detailed security test cases remain open.

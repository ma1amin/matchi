# Matchi | Security Requirements

**Version:** 0.1 · **Status:** Baseline draft · **Approval:** Pending

## 1. Security objectives

Protect identity records, confidential opportunities, proposals, agreements, user accounts, and platform operations. Preserve confidentiality, integrity, availability, accountability, and controlled disclosure.

## 2. Identity and authentication

- Require secure authentication and verified account recovery.
- Require MFA for privileged roles and consider risk-based MFA for users.
- Use secure session management, rotation, expiry, and revocation.
- Protect against credential stuffing, brute force, and account enumeration.
- Support secure organisation membership and invitation flows.

## 3. Authorisation

- Enforce server-side RBAC and resource-level access checks.
- Apply tenant, opportunity, work-package, and disclosure boundaries.
- Deny by default and grant least privilege.
- Revalidate permissions for every API, file, export, and background task.
- Log privileged access and sensitive actions.

## 4. Confidentiality controls

- Separate identity data from blind-stage profile data.
- Mask identifiers and metadata in blind views.
- Sanitise files and document metadata.
- Prevent sensitive content leakage through notifications, logs, URLs, search, analytics, and exports.
- Require explicit, recorded authorisation for identity disclosure.
- Use private storage and expiring access links where suitable.

## 5. Application and API security

Apply secure input validation, output encoding, CSRF protection where applicable, secure CORS, rate limiting, abuse detection, parameterised database access, safe deserialisation, SSRF protections, and secure error handling. Protect against OWASP Top 10 and API Security Top 10 risks.

## 6. Data protection

Encrypt data in transit and at rest. Manage keys and secrets through a dedicated secrets and key-management mechanism. Separate production and non-production data. Do not use real identity evidence in development or test environments.

## 7. File and meeting security

Quarantine and scan uploads, validate file type and size, remove unsafe metadata, and control downloads. Meeting access must use short-lived authorisation and participant checks. Live recording remains disabled under the current product direction.

## 8. Monitoring and response

Collect security events with minimal sensitive content. Alert on unusual identity access, disclosure, export, authentication, privilege changes, and abuse patterns. Maintain incident response, evidence preservation, notification assessment, and recovery procedures.

## 9. Secure engineering

Require code review, automated testing, dependency scanning, secret scanning, static analysis, dynamic testing where appropriate, infrastructure review, and release approval. Critical vulnerabilities must block release.

## 10. Assurance

Perform threat modelling, privacy impact assessment, penetration testing, access-control testing, backup restoration tests, and independent review before public launch and after material changes.

## 11. Open items

Security objectives and SLAs, MFA policy, cryptographic standards, key custody, logging retention, vulnerability SLAs, incident notification criteria, and assurance scope require formal approval.

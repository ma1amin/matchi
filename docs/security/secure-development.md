# Matchi | Secure Development Standard

**Version:** 0.1 · **Status:** Baseline draft · **Approval:** Pending

## 1. Purpose

Set minimum secure engineering practices for code, infrastructure, dependencies, and releases. The standard should be adapted to the selected technology stack and mapped to recognised secure development guidance.

## 2. Development lifecycle

1. Define security and privacy requirements with product requirements.
2. Threat-model new trust boundaries and sensitive workflows.
3. Design least-privilege access and safe data flows.
4. Implement using approved patterns and peer review.
5. Run automated and manual security tests.
6. Review findings and remediate according to severity.
7. Approve and deploy through controlled pipelines.
8. Monitor production and feed lessons into the backlog.

## 3. Source control

- Protect the default branch and require reviewed pull requests.
- Require status checks before merge.
- Use signed or attributable commits where practical.
- Prohibit secrets, private keys, identity evidence, and production data in source control.
- Scan commits and repository history for secrets.
- Keep changes small and traceable to requirements.

## 4. Code and API controls

Use input validation, output encoding, parameterised queries, safe file handling, secure authentication libraries, server-side authorisation, rate limiting, and safe error messages. Do not trust client-side role or disclosure flags.

## 5. Dependency and supply-chain controls

Pin and review dependencies, scan for known vulnerabilities and malicious packages, generate a software bill of materials where feasible, verify build provenance, and remove unsupported dependencies. Review third-party SDK permissions and data handling.

## 6. Testing

Include unit, integration, end-to-end, authorisation, tenant-isolation, disclosure-leakage, file-upload, abuse, and regression tests. Security tests must include negative cases and attempts to access resources as another role or tenant.

## 7. Environments and secrets

Separate development, test, staging, and production. Use synthetic data outside production. Store secrets in managed secret storage, rotate credentials, and restrict production access. Never place secrets in logs or client bundles.

## 8. CI/CD controls

Run linting, tests, secret scanning, dependency scanning, static analysis, and build checks. Protect deployment credentials. Require approval for production deployments and maintain rollback capability.

## 9. Vulnerability management

Provide a reporting channel, triage findings, assign owners, set severity-based remediation targets, document exceptions, and verify fixes. Critical unresolved issues block release unless a formally authorised risk decision says otherwise.

## 10. Open items

Toolchain, severity definitions, remediation SLAs, review ownership, branch protections, signing policy, SBOM format, and release approvals require implementation decisions.

# Matchi | User Roles and Journeys

**Version:** 0.1 · **Status:** Working draft · **Approval:** Pending

## 1. Purpose

Define the principal user roles, permissions boundaries, and end-to-end journeys. Final permissions must be implemented through role-based access control (RBAC), organisation membership, opportunity membership, and contextual policy checks.

## 2. Roles

| Role | Primary responsibility | Core boundary |
|---|---|---|
| Individual owner | Create and manage own opportunities | Access only own opportunities and authorised participants |
| Organisation owner | Manage organisation opportunities | Authority limited to assigned organisation |
| Owner team member | Support opportunity workflow | Permissions delegated by organisation owner |
| Provider owner | Manage provider identity and submissions | Controls provider organisation and authorised team |
| Provider team member | Prepare proposals and deliver profile tasks | Access only assigned opportunities and permitted data |
| Platform administrator | Govern platform operations | No unrestricted access by default; sensitive access is justified and logged |
| Verification reviewer | Assess identity and credential evidence | Access only required verification data |
| Moderator | Manage sessions, Q&A, and reports | Cannot disclose identities without separate authority |
| Support operator | Assist users and resolve account issues | Limited access; no unnecessary proposal or identity visibility |
| Enterprise administrator | Manage private workspace | Scope limited to own enterprise tenant |
| Auditor | Review approved records | Read-only, time-bound access |

## 3. Permission principles

- Least privilege and separation of duties.
- Explicit organisation and opportunity membership.
- Sensitive identity data separated from blind-stage display data.
- Time-bound, justified administrative access.
- Strong authentication for privileged roles.
- Audit logs for access, exports, moderation, verification decisions, and identity disclosure.
- No implicit access based only on subscription tier.

## 4. Opportunity-owner journey

1. Register and verify identity or organisation.
2. Create an opportunity using a category-specific form.
3. Define scope, outcomes, engagement type, budget visibility, disclosure level, deadline, and evaluation criteria.
4. Submit for automated completeness checks and any required platform review.
5. Review qualified providers or configure invitations and applications.
6. Provide the brief and respond to moderated questions.
7. Receive proposals and compare them against predeclared criteria.
8. Shortlist or select one or more providers.
9. Complete the required confidentiality agreement and authorise disclosure.
10. Meet the selected provider and negotiate independently.
11. Confirm an outcome where required and provide evidence-based feedback.

## 5. Provider journey

1. Register as an individual or organisation.
2. Complete relevant verification and capability profile.
3. Discover eligible opportunities or receive an invitation.
4. Review the permitted brief and participation conditions.
5. Ask questions through the platform.
6. Decide whether to participate.
7. Submit a proposal using the required format.
8. Revise or withdraw before the deadline if allowed.
9. Receive status updates and selection outcome.
10. If selected, complete agreement and disclosure steps.
11. Proceed to direct engagement and provide outcome information where appropriate.

## 6. Administrator journey

1. Review queues and risk-based alerts.
2. Verify only the evidence required for the assigned task.
3. Approve, reject, or request further information with a recorded reason.
4. Monitor reports and moderation events.
5. Apply policy-based restrictions or escalate serious matters.
6. Review access and disclosure audit records.
7. Close cases with documented outcomes.

## 7. Key states and access

A user's access should depend on account status, organisation membership, opportunity membership, verification status, disclosure stage, and role permissions. A user who can view an opportunity brief must not automatically gain access to identity records or restricted documents.

## 8. Journey failure and recovery

The product must handle incomplete verification, expired invitations, withdrawn opportunities, missed deadlines, rejected proposals, failed NDA signing, revoked access, account suspension, and disputed decisions. Each state needs a clear user message and a defined recovery or appeal path.

## 9. Open items

Detailed permission matrix, delegation model, multi-organisation membership, identity-disclosure authorisers, enterprise tenant administrators, and emergency access procedure require approval.

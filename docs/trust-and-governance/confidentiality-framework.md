# Matchi | Confidentiality Framework

**Version:** 0.1 · **Status:** Working draft · **Approval:** Pending

## 1. Purpose

Define how Matchi protects opportunity information and controls identity disclosure throughout the opportunity lifecycle. This framework requires legal review and must be translated into enforceable product controls and operating procedures.

## 2. Confidentiality principles

- Collect only information required for a defined purpose.
- Separate verified identity from blind-stage presentation data.
- Disclose information progressively to authorised participants.
- Apply least privilege and opportunity-specific access.
- Record access, exports, administrative views, and disclosure events.
- Explain the limits of anonymity and confidentiality to users.
- Apply retention and deletion rules to every information class.

## 3. Information classification

| Class | Examples | Default handling |
|---|---|---|
| Public | Published platform information | Public access as approved |
| General opportunity | Sanitised title, category, broad scope | Eligible discovery audience |
| Participant-restricted | Detailed brief, deliverables, clarifications | Approved participants |
| Confidential | Sensitive documents, commercial context | Specifically authorised users under required terms |
| Identity-restricted | Legal name, contact, registration, identity evidence | Restricted verification and authorised disclosure roles |
| Security-sensitive | Credentials, tokens, security logs | Privileged access and protected storage |

Classification must be assigned to fields and files, not only entire records.

## 4. Progressive disclosure

- Level 1: initial brief and broad requirements.
- Level 2: qualified brief and detailed deliverables for approved participants.
- Level 3: restricted documents or sensitive details for specifically authorised parties.

The owner and platform policy determine access. Access may be time-bound and revoked when participation ends, subject to legal preservation requirements.

## 5. Identity masking

Mask names, logos, direct contact details, profile URLs, document metadata, meeting display names, and other identifiers during blind stages. Sanitise uploaded files and warn users against disclosing identifying information in content.

Administrators may access identity data only where their role and a documented purpose permit it. Such access must be logged and reviewed.

## 6. NDA and disclosure

The proposed sequence is selection or shortlist, mutual intent to proceed, agreement preparation, legally valid signing, verification of completion, authorised identity disclosure, and direct introduction.

The platform must define which legal identities are required by the signing provider, what each party sees at each stage, and what evidence is retained. Jurisdiction-specific counsel must validate templates and process.

## 7. Meetings and communications

Use platform-mediated communications until disclosure is authorised. The current direction is no recording of live meetings. Participants must be warned that voice, background, screen sharing, and voluntary statements can reveal identity. Moderators should have clear authority and escalation procedures.

## 8. Data handling and incidents

Use secure transport, encryption at rest, access controls, secure document delivery, expiring links where appropriate, and audit logs. A suspected disclosure incident must trigger containment, evidence preservation, impact assessment, notification decisions, and remediation under the incident response plan.

## 9. Retention

Retention periods must be set by data class, purpose, jurisdiction, and legal hold requirements. Do not retain sensitive documents indefinitely by default. Deletion must cover derived copies and backups according to documented schedules.

## 10. Open items

Final classification taxonomy, default disclosure settings, NDA templates, signing provider, retention schedule, moderator playbooks, incident notification thresholds, and legal basis by market remain open.

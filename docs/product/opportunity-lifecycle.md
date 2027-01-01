# Matchi | Opportunity Lifecycle

**Version:** 0.1 · **Status:** Working draft · **Approval:** Pending

## 1. Purpose

Define a common lifecycle for opportunities while allowing category-specific variations. The platform must not assume that every opportunity is a competitive tender.

## 2. Proposed states

| State | Meaning | Typical permitted action |
|---|---|---|
| Draft | Owner is preparing the brief | Edit and validate |
| Submitted | Sent for checks or review | Track review status |
| Needs information | Required details are missing | Amend and resubmit |
| Approved | Eligible for launch configuration | Set participants and schedule |
| Matching | Candidate providers are being identified | Review qualification results |
| Invitation/application | Eligible providers can respond | Invite, apply, accept, decline |
| Briefing | Participants access permitted information and ask questions | Q&A and clarification |
| Proposal open | Submissions are accepted | Submit, revise, withdraw |
| Evaluation | Owner reviews submissions | Score, compare, shortlist |
| Selected | One or more providers are selected | Start agreement process |
| Agreement pending | NDA or required terms are awaiting completion | Sign, decline, request changes |
| Disclosure authorised | Identity disclosure conditions are satisfied | Reveal authorised information |
| Introduced | Parties have been introduced | Record introduction |
| In engagement | Parties report that commercial work has begun | Update outcome status |
| Completed | Opportunity process is complete | Feedback and closeout |
| Cancelled | Owner or platform has cancelled under policy | Record reason and notify |
| Expired | Deadline or validity period ended | Close or request extension |
| Suspended | Platform has paused the opportunity | Resolve issue or appeal |

The final state machine must specify allowed transitions, actors, preconditions, and audit events.

## 3. Lifecycle controls

### Creation and review
Validate required fields, prohibited content, category rules, budget configuration, deadline logic, and disclosure settings. Review may be automated, human, or risk-based.

### Matching and participation
Run eligibility checks before relevance ranking. Record the criteria and version used. Invitation and application windows must have explicit opening and closing times.

### Briefing and Q&A
Publish a versioned brief. Material clarifications should be distributed consistently to participants with equivalent access. Sensitive one-to-one responses must be marked and justified.

### Proposal window
Enforce deadlines and version history. Define whether late submissions, revisions, and withdrawals are permitted. Do not expose one provider's proposal to competitors.

### Evaluation
Evaluation criteria should be set before the proposal window closes. Any change after submissions begin requires a documented reason and, where material, participant notification or restart.

### Selection and disclosure
Record selection decisions. Apply the required NDA, signature, and identity-disclosure conditions. Disclosure must be granular and logged.

### Closeout
Capture outcome status, cancellation reason, feedback, fee-relevant events if approved, and retention classification.

## 4. Cancellation and integrity

Owners should provide a reason when cancelling after participants have invested effort. The platform may limit repeated non-serious opportunities or abusive behaviour under published policy. Providers should be able to report misleading briefs or unfair process changes.

## 5. Work packages and multiple providers

An opportunity may contain work packages with separate requirements, evaluation, and provider selection. Access to one package must not reveal restricted details of another unless authorised.

## 6. Notifications

Notifications must avoid exposing confidential brief content or identities on lock screens, email subjects, URLs, or shared devices. Provide generic notifications with authenticated in-platform detail.

## 7. Open items

Exact state transitions, cancellation windows, deadline extensions, late-submission rules, restart conditions, work-package dependencies, and fee-relevant status events require specification.

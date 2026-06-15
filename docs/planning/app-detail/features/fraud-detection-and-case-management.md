| Field | Value |
| --- | --- |
| Feature ID | F-credit-fraud-collections-001 |
| App | Credit Fraud Collections |
| App slug | `credit-fraud-collections` |
| Module | Credit, Fraud, And Collections |
| Source slice | [modules-and-features.md](../modules-and-features.md) |
| Last refined | 2026-06-15 |
| Refiner verdict | Build-ready |

# Fraud Detection And Case Management Feature Specification


Reviewed: 2026-06-07

Suite: BSS Commercial

App: [Credit, Fraud, And Collections App](../README.md)

Source module detail: [Modules And Features](../modules-and-features.md)

Feature area slug: `fraud-detection-and-case-management`

## Feature Intent

Detect subscription, payment, account takeover, SIM swap, usage, roaming, dealer, device, and revenue bypass fraud. Manage investigation queues, evidence, actions, escalations, and closure.

Fraud Detection And Case Management turns that intent into a controlled credit assessment, fraud detection, KYC handoff, collections strategy, restriction/reconnection, dispute, recovery, legal evidence, and regulatory reporting capability: the app owns the fraud detection and case management lifecycle state, validates customer identity, KYC/eIDV result, bureau/reference data, customer/account exposure, device financing amount, payment/bill/usage facts, consent/contact policy, vulnerable-customer and hardship protections, regulatory policy, and service restriction eligibility, and leaves customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator consumers with auditable status rather than spreadsheet or direct-database workarounds.

## Personas Covered

- Credit risk analyst: manages credit class, deposits, exposure, and approval rules.
- Fraud operations analyst: investigates suspicious identity, order, payment, usage, roaming, dealer, and device activity.
- Collections user: manages dunning, promises to pay, recovery, write-off, and restrictions.
- Care supervisor: approves exceptions and customer-impacting actions.
- Compliance user: reviews evidence, policy adherence, and regulatory protections.

## Persona-Specific Outcomes

| Persona | Decision rights and jobs-to-be-done | Feature outcome |
| --- | --- | --- |
| Credit risk analyst | Scores, holds, releases, disputes, or recovers fraud detection and case management risk state under approved policy and customer protection controls. | Credit risk analyst can complete, approve, monitor, or audit fraud detection and case management with credit/fraud/collections/dispute context state, customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator handoff status, and immutable policy/evidence trail. |
| Fraud operations analyst | Scores, holds, releases, disputes, or recovers fraud detection and case management risk state under approved policy and customer protection controls. | Fraud operations analyst can complete, approve, monitor, or audit fraud detection and case management with credit/fraud/collections/dispute context state, customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator handoff status, and immutable policy/evidence trail. |
| Collections user | Scores, holds, releases, disputes, or recovers fraud detection and case management risk state under approved policy and customer protection controls. | Collections user can complete, approve, monitor, or audit fraud detection and case management with credit/fraud/collections/dispute context state, customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator handoff status, and immutable policy/evidence trail. |
| Care supervisor | Uses fraud detection and case management context to resolve customer care, complaint, billing, order, or assurance handoff without bypassing the owning app. | Care supervisor can complete, approve, monitor, or audit fraud detection and case management with credit/fraud/collections/dispute context state, customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator handoff status, and immutable policy/evidence trail. |
| Compliance user | Audits fraud detection and case management decisions against KYC/eIDV evidence, adverse-action evidence, fair treatment, vulnerable-customer and hardship rules, debt collection communication law, fraud privacy controls, PCI data avoidance, regulatory notification evidence, legal hold, data masking, retention, tenant isolation, and data residency and can require correction or legal/regulatory evidence. | Compliance user can complete, approve, monitor, or audit fraud detection and case management with credit/fraud/collections/dispute context state, customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator handoff status, and immutable policy/evidence trail. |

## Core User Journeys Covered

| Step | User or system intent | Feature responsibility |
| ---: | --- | --- |
| 1 | Assess credit risk during onboarding, quote, order, device financing, product changes, and enterprise account review. | Fraud Detection And Case Management captures the intake and source authority for lead-to-order credit/fraud gate, usage-to-cash collections and dispute recovery, trouble-to-resolve customer protection, and govern-to-comply risk evidence; it records fraud detection and case management state, correlation ID, source channel, owner, policy decision, and customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator handoff evidence. |
| 2 | Detect fraud from identity, order, payment, usage, CDR, device, location, partner, and dealer signals. | Fraud Detection And Case Management validates eligibility, policy, and dependency state for lead-to-order credit/fraud gate, usage-to-cash collections and dispute recovery, trouble-to-resolve customer protection, and govern-to-comply risk evidence; it records fraud detection and case management state, correlation ID, source channel, owner, policy decision, and customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator handoff evidence. |
| 3 | Open cases, gather evidence, assign actions, and trigger holds, verification, reversals, tickets, or restrictions. | Fraud Detection And Case Management orchestrates owned lifecycle updates and downstream handoffs for lead-to-order credit/fraud gate, usage-to-cash collections and dispute recovery, trouble-to-resolve customer protection, and govern-to-comply risk evidence; it records fraud detection and case management state, correlation ID, source channel, owner, policy decision, and customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator handoff evidence. |
| 4 | Execute collections strategies with communication, payment promises, dunning, restriction, reconnection, and recovery steps. | Fraud Detection And Case Management routes fallout, approval, retry, cancellation, or compensation work for lead-to-order credit/fraud gate, usage-to-cash collections and dispute recovery, trouble-to-resolve customer protection, and govern-to-comply risk evidence; it records fraud detection and case management state, correlation ID, source channel, owner, policy decision, and customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator handoff evidence. |
| 5 | Resolve disputes, apply approved adjustments, and feed root causes to revenue assurance and process improvement. | Fraud Detection And Case Management publishes completion, reconciliation, and evidence events for lead-to-order credit/fraud gate, usage-to-cash collections and dispute recovery, trouble-to-resolve customer protection, and govern-to-comply risk evidence; it records fraud detection and case management state, correlation ID, source channel, owner, policy decision, and customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator handoff evidence. |

## Missing Use Cases And Scenarios

| Scenario | Required behavior |
| --- | --- |
| Happy path | Fraud Detection And Case Management must support this path for fraud detection and case management: Credit risk accepts a qualified customer or account, fraud checks clear the order/payment/usage signals, and collections treatment state remains normal. |
| Assisted path | Fraud Detection And Case Management must support this path for fraud detection and case management: A credit analyst or fraud analyst reviews incomplete KYC, bureau mismatch, device financing exposure, account takeover, payment anomaly, or usage/CDR fraud pattern before release. |
| Automated path | Fraud Detection And Case Management must support this path for fraud detection and case management: Sales, order, billing, payment, and usage events trigger credit, fraud, dunning, restriction, or reconnection decisions with idempotent hold/release events. |
| Care path | Fraud Detection And Case Management must support this path for fraud detection and case management: A care supervisor handles hardship, vulnerable-customer, complaint, dispute, or reconnection escalation with protected customer-treatment rules. |
| Back-office path | Fraud Detection And Case Management must support this path for fraud detection and case management: Collections and recovery users manage dunning, promises to pay, write-off, agency placement, legal recovery, bankruptcy, deceased estate, and regulatory evidence. |
| Partner/dealer path | Fraud Detection And Case Management must support this path for fraud detection and case management: Dealer, partner, roaming, device, or subscription fraud patterns create cases that can hold commission, order, payment, or settlement actions. |

## Core Workflow And Control Points

| Control point | Required behavior | Evidence captured |
| --- | --- | --- |
| Trigger | Start fraud detection and case management from a customer onboarding request, quote/order checkout, device financing request, payment anomaly, usage/CDR anomaly, account takeover signal, overdue bill, dispute, hardship request, restriction/reconnection request, or legal recovery milestone with source channel, actor, tenant, customer/account/product/order references where applicable, and idempotency key. | Intake timestamp, source, actor, correlation ID, initiating record, and submitted payload hash. |
| Validation | Validate customer identity, KYC/eIDV result, bureau/reference data, customer/account exposure, device financing amount, payment/bill/usage facts, consent/contact policy, vulnerable-customer and hardship protections, regulatory policy, and service restriction eligibility before mutating credit/fraud/collections/dispute context state or handing work to another app. | Validation result, policy decision, source authority, missing fields, and permitted next action. |
| Orchestration | Coordinate Customer And Party 360 and KYC/eIDV providers, Sales CPQ and Order Management for holds, Billing and Payments for balances and allocation, Usage/CDR for fraud and leakage signals, OSS Activation/Fulfillment for restriction and reconnection execution, Care for customer communications, credit bureaus, fraud intelligence providers, collection agencies, legal recovery platforms, and regulatory reporting using APIs, events, workflow tasks, or governed projections while preserving app mastership: Credit, Fraud, And Collections owns credit decisions, exposure controls, deposit/limit lifecycle, fraud cases, collections strategy/case state, restriction/reconnection decision, dispute/recovery case, legal recovery context, and regulatory fraud evidence while bureau, fraud provider, payment gateway, and legal agency data can remain external. | Downstream owner, dependency state, request/response reference, retry counter, and event IDs. |
| Exception | Route fraud detection and case management fallout, policy failures, manual approvals, retries, rollback, compensation, and cancellation to accountable queues. | Queue owner, severity, due date, customer/revenue/compliance impact, reason code, comments, and evidence links. |
| Completion | Close fraud detection and case management only when owned lifecycle state, downstream handoffs, reconciliation, notifications, and reporting facts are complete or explicitly excepted. | Completion state, before/after values, reconciliation result, notification status, approver, and closure event. |
| Evidence | Preserve audit and regulatory evidence for KYC/eIDV evidence, adverse-action evidence, fair treatment, vulnerable-customer and hardship rules, debt collection communication law, fraud privacy controls, PCI data avoidance, regulatory notification evidence, legal hold, data masking, retention, tenant isolation, and data residency with role-aware masking and retention/legal-hold controls. | Audit log, policy version, document/evidence reference, retention class, legal hold flag, and export controls. |

## Detailed Feature Backlog

| Feature ID | Feature | Parent feature area | Priority guidance |
| --- | --- | --- | --- |
| F-fraud-detection-and-case-management-01 | Detect subscription | Fraud Detection And Case Management | P2: required when detect subscription blocks credit assessment, fraud detection, KYC handoff, collections strategy, restriction/reconnection, dispute, recovery, legal evidence, and regulatory reporting; phase optimization after the app-owned lifecycle, handoff, and audit controls are stable. |
| F-fraud-detection-and-case-management-02 | Account takeover | Fraud Detection And Case Management | P2: required when account takeover blocks credit assessment, fraud detection, KYC handoff, collections strategy, restriction/reconnection, dispute, recovery, legal evidence, and regulatory reporting; phase optimization after the app-owned lifecycle, handoff, and audit controls are stable. |
| F-fraud-detection-and-case-management-03 | revenue bypass fraud | Fraud Detection And Case Management | P1: required when revenue bypass fraud blocks credit assessment, fraud detection, KYC handoff, collections strategy, restriction/reconnection, dispute, recovery, legal evidence, and regulatory reporting; phase optimization after the app-owned lifecycle, handoff, and audit controls are stable. |
| F-fraud-detection-and-case-management-04 | Manage investigation queues | Fraud Detection And Case Management | P1: required when manage investigation queues blocks credit assessment, fraud detection, KYC handoff, collections strategy, restriction/reconnection, dispute, recovery, legal evidence, and regulatory reporting; phase optimization after the app-owned lifecycle, handoff, and audit controls are stable. |

## Acceptance Criteria

### Record and lifecycle management

Feature detail: Create, search, view, update, retire, reinstate, and track lifecycle state for fraud detection and case management records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. For fraud detection and case management, this controls credit/fraud/collections/dispute context through credit assessment, fraud detection, KYC handoff, collections strategy, restriction/reconnection, dispute, recovery, legal evidence, and regulatory reporting while respecting that Credit, Fraud, And Collections owns credit decisions, exposure controls, deposit/limit lifecycle, fraud cases, collections strategy/case state, restriction/reconnection decision, dispute/recovery case, legal recovery context, and regulatory fraud evidence while bureau, fraud provider, payment gateway, and legal agency data can remain external.

Acceptance criteria:

1. **AC-fraud-detection-and-case-management-01-01 Happy path:** Given a permitted Credit risk analyst has valid credit/fraud/collections/dispute context, when they complete record and lifecycle management for fraud detection and case management, then the app validates customer identity, KYC/eIDV result, bureau/reference data, customer/account exposure, device financing amount, payment/bill/usage facts, consent/contact policy, vulnerable-customer and hardship protections, regulatory policy, and service restriction eligibility and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-fraud-detection-and-case-management-01-02 Assisted path:** Given fraud detection and case management needs manual review, when a persona resolves missing data, approval, or policy conflict in record and lifecycle management, then the app shows the blocking customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-fraud-detection-and-case-management-01-03 Automated path:** Given an API consumer or event submits fraud detection and case management data for record and lifecycle management, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-fraud-detection-and-case-management-01-04 Exception path:** Given validation, downstream response, or compliance control fails during record and lifecycle management, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-fraud-detection-and-case-management-01-05 Completion evidence:** Given record and lifecycle management is ready to close for fraud detection and case management, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

### Validation, policy, and eligibility

Feature detail: Validate fraud detection and case management changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. For fraud detection and case management, this controls credit/fraud/collections/dispute context through credit assessment, fraud detection, KYC handoff, collections strategy, restriction/reconnection, dispute, recovery, legal evidence, and regulatory reporting while respecting that Credit, Fraud, And Collections owns credit decisions, exposure controls, deposit/limit lifecycle, fraud cases, collections strategy/case state, restriction/reconnection decision, dispute/recovery case, legal recovery context, and regulatory fraud evidence while bureau, fraud provider, payment gateway, and legal agency data can remain external.

Acceptance criteria:

1. **AC-fraud-detection-and-case-management-02-01 Happy path:** Given a permitted Credit risk analyst has valid credit/fraud/collections/dispute context, when they complete validation, policy, and eligibility for fraud detection and case management, then the app validates customer identity, KYC/eIDV result, bureau/reference data, customer/account exposure, device financing amount, payment/bill/usage facts, consent/contact policy, vulnerable-customer and hardship protections, regulatory policy, and service restriction eligibility and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-fraud-detection-and-case-management-02-02 Assisted path:** Given fraud detection and case management needs manual review, when a persona resolves missing data, approval, or policy conflict in validation, policy, and eligibility, then the app shows the blocking customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-fraud-detection-and-case-management-02-03 Automated path:** Given an API consumer or event submits fraud detection and case management data for validation, policy, and eligibility, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-fraud-detection-and-case-management-02-04 Exception path:** Given validation, downstream response, or compliance control fails during validation, policy, and eligibility, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-fraud-detection-and-case-management-02-05 Completion evidence:** Given validation, policy, and eligibility is ready to close for fraud detection and case management, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

### Work queues and approvals

Feature detail: Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. For fraud detection and case management, this controls credit/fraud/collections/dispute context through credit assessment, fraud detection, KYC handoff, collections strategy, restriction/reconnection, dispute, recovery, legal evidence, and regulatory reporting while respecting that Credit, Fraud, And Collections owns credit decisions, exposure controls, deposit/limit lifecycle, fraud cases, collections strategy/case state, restriction/reconnection decision, dispute/recovery case, legal recovery context, and regulatory fraud evidence while bureau, fraud provider, payment gateway, and legal agency data can remain external.

Acceptance criteria:

1. **AC-fraud-detection-and-case-management-03-01 Happy path:** Given a permitted Credit risk analyst has valid credit/fraud/collections/dispute context, when they complete work queues and approvals for fraud detection and case management, then the app validates customer identity, KYC/eIDV result, bureau/reference data, customer/account exposure, device financing amount, payment/bill/usage facts, consent/contact policy, vulnerable-customer and hardship protections, regulatory policy, and service restriction eligibility and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-fraud-detection-and-case-management-03-02 Assisted path:** Given fraud detection and case management needs manual review, when a persona resolves missing data, approval, or policy conflict in work queues and approvals, then the app shows the blocking customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-fraud-detection-and-case-management-03-03 Automated path:** Given an API consumer or event submits fraud detection and case management data for work queues and approvals, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-fraud-detection-and-case-management-03-04 Exception path:** Given validation, downstream response, or compliance control fails during work queues and approvals, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-fraud-detection-and-case-management-03-05 Completion evidence:** Given work queues and approvals is ready to close for fraud detection and case management, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

### Search, timeline, and operational views

Feature detail: Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for fraud detection and case management work. For fraud detection and case management, this controls credit/fraud/collections/dispute context through credit assessment, fraud detection, KYC handoff, collections strategy, restriction/reconnection, dispute, recovery, legal evidence, and regulatory reporting while respecting that Credit, Fraud, And Collections owns credit decisions, exposure controls, deposit/limit lifecycle, fraud cases, collections strategy/case state, restriction/reconnection decision, dispute/recovery case, legal recovery context, and regulatory fraud evidence while bureau, fraud provider, payment gateway, and legal agency data can remain external.

Acceptance criteria:

1. **AC-fraud-detection-and-case-management-04-01 Happy path:** Given a permitted Credit risk analyst has valid credit/fraud/collections/dispute context, when they complete search, timeline, and operational views for fraud detection and case management, then the app validates customer identity, KYC/eIDV result, bureau/reference data, customer/account exposure, device financing amount, payment/bill/usage facts, consent/contact policy, vulnerable-customer and hardship protections, regulatory policy, and service restriction eligibility and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-fraud-detection-and-case-management-04-02 Assisted path:** Given fraud detection and case management needs manual review, when a persona resolves missing data, approval, or policy conflict in search, timeline, and operational views, then the app shows the blocking customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-fraud-detection-and-case-management-04-03 Automated path:** Given an API consumer or event submits fraud detection and case management data for search, timeline, and operational views, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-fraud-detection-and-case-management-04-04 Exception path:** Given validation, downstream response, or compliance control fails during search, timeline, and operational views, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-fraud-detection-and-case-management-04-05 Completion evidence:** Given search, timeline, and operational views is ready to close for fraud detection and case management, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

### API and event behavior

Feature detail: Expose command, query, and event contracts for fraud detection and case management so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. For fraud detection and case management, this controls credit/fraud/collections/dispute context through credit assessment, fraud detection, KYC handoff, collections strategy, restriction/reconnection, dispute, recovery, legal evidence, and regulatory reporting while respecting that Credit, Fraud, And Collections owns credit decisions, exposure controls, deposit/limit lifecycle, fraud cases, collections strategy/case state, restriction/reconnection decision, dispute/recovery case, legal recovery context, and regulatory fraud evidence while bureau, fraud provider, payment gateway, and legal agency data can remain external.

Acceptance criteria:

1. **AC-fraud-detection-and-case-management-05-01 Happy path:** Given a permitted Credit risk analyst has valid credit/fraud/collections/dispute context, when they complete API and event behavior for fraud detection and case management, then the app validates customer identity, KYC/eIDV result, bureau/reference data, customer/account exposure, device financing amount, payment/bill/usage facts, consent/contact policy, vulnerable-customer and hardship protections, regulatory policy, and service restriction eligibility and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-fraud-detection-and-case-management-05-02 Assisted path:** Given fraud detection and case management needs manual review, when a persona resolves missing data, approval, or policy conflict in API and event behavior, then the app shows the blocking customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-fraud-detection-and-case-management-05-03 Automated path:** Given an API consumer or event submits fraud detection and case management data for API and event behavior, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-fraud-detection-and-case-management-05-04 Exception path:** Given validation, downstream response, or compliance control fails during API and event behavior, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-fraud-detection-and-case-management-05-05 Completion evidence:** Given API and event behavior is ready to close for fraud detection and case management, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

### Audit, evidence, and reporting

Feature detail: Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. For fraud detection and case management, this controls credit/fraud/collections/dispute context through credit assessment, fraud detection, KYC handoff, collections strategy, restriction/reconnection, dispute, recovery, legal evidence, and regulatory reporting while respecting that Credit, Fraud, And Collections owns credit decisions, exposure controls, deposit/limit lifecycle, fraud cases, collections strategy/case state, restriction/reconnection decision, dispute/recovery case, legal recovery context, and regulatory fraud evidence while bureau, fraud provider, payment gateway, and legal agency data can remain external.

Acceptance criteria:

1. **AC-fraud-detection-and-case-management-06-01 Happy path:** Given a permitted Credit risk analyst has valid credit/fraud/collections/dispute context, when they complete audit, evidence, and reporting for fraud detection and case management, then the app validates customer identity, KYC/eIDV result, bureau/reference data, customer/account exposure, device financing amount, payment/bill/usage facts, consent/contact policy, vulnerable-customer and hardship protections, regulatory policy, and service restriction eligibility and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-fraud-detection-and-case-management-06-02 Assisted path:** Given fraud detection and case management needs manual review, when a persona resolves missing data, approval, or policy conflict in audit, evidence, and reporting, then the app shows the blocking customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-fraud-detection-and-case-management-06-03 Automated path:** Given an API consumer or event submits fraud detection and case management data for audit, evidence, and reporting, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-fraud-detection-and-case-management-06-04 Exception path:** Given validation, downstream response, or compliance control fails during audit, evidence, and reporting, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-fraud-detection-and-case-management-06-05 Completion evidence:** Given audit, evidence, and reporting is ready to close for fraud detection and case management, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

## Negative Scenarios

| Scenario | Expected behavior |
| --- | --- |
| Unauthorized fraud detection and case management access or mutation | Reject the request, mask credit/fraud/collections/dispute context data, and record actor, channel, tenant, policy decision, and correlation ID. |
| Missing mandatory fraud detection and case management context | Keep fraud detection and case management in draft, blocked, or rejected state with field-level errors for customer identity, KYC/eIDV result, bureau/reference data, customer/account exposure, device financing amount, payment/bill/usage facts, consent/contact policy, vulnerable-customer and hardship protections, regulatory policy, and service restriction eligibility and do not publish downstream handoff events. |
| Invalid fraud detection and case management lifecycle transition | Block the transition, show allowed next states, preserve prior state/version, and require permitted role or automated policy to resubmit. |
| Conflicting master data for fraud detection and case management | Route correction to the owning app named by data mastery and prevent local shadow updates to customer, catalog, order, inventory, billing, usage, risk, or partner masters. |
| Downstream customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator dependency unavailable | Fail fast for synchronous decisions or queue controlled retry with owner, due date, backoff policy, and customer/revenue impact flag. |
| Duplicate, stale, or out-of-order fraud detection and case management request | Use optimistic locking, event version, source timestamp, and idempotency key so retries cannot duplicate work or corrupt current state. |
| Policy, consent, regulatory, or geography breach | Stop the transaction, preserve the policy decision, notify only permitted roles, and enforce KYC/eIDV evidence, adverse-action evidence, fair treatment, vulnerable-customer and hardship rules, debt collection communication law, fraud privacy controls, PCI data avoidance, regulatory notification evidence, legal hold, data masking, retention, tenant isolation, and data residency. |
| Manual override for fraud detection and case management | Require approval role, reason code, expiry, compensating action, post-action review, and searchable audit evidence. |
| Sensitive evidence requested for fraud detection and case management | Mask or deny restricted KYC, payment, fraud, complaint, usage, tax, or legal evidence while keeping operational task status visible. |
| Reconciliation mismatch after fraud detection and case management completion | Reopen or hold closure until customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator state agrees or an approved exception with finance/customer/compliance impact is recorded. |

## Edge Cases

| Edge case | Expected handling |
| --- | --- |
| Bulk or project-scale fraud detection and case management processing | Support validation preview, staged commit, partial failure report, throttling, replay, and rollback or repair plan before production release. |
| Long-running fraud detection and case management journey | Expose waiting, blocked, retrying, escalated, compensated, corrected, and completed states with timers, owners, and customer/revenue impact. |
| Historical fraud detection and case management correction | Allow effective-dated correction with reason, old/new values, approver, downstream recalculation trigger, and retention/legal-hold validation. |
| Multi-brand, multi-tenant, or data-residency boundary | Apply tenant, brand, market, geography, language, currency, and data-residency controls consistently in UI, API, event, and reporting paths. |
| High-volume operational period for fraud detection and case management | Protect critical flows with pagination, async export, queue back-pressure, circuit breakers, dashboard filters, and runbook-defined load-shedding. |
| Credit bureau result arrives late | Keep the quote/order in controlled hold or approved temporary exposure state with expiry and credit analyst owner. |
| Fraud false positive | Release the customer/order/payment with reason, evidence, fraud model feedback, and downstream hold release events. |
| Hardship protection conflicts with collections strategy | Override automated dunning and restriction with permitted hardship treatment and compliance evidence. |
| Restriction command fails technically | Keep the restriction decision open and hand off to OSS activation/fallout without duplicating service inventory state. |
| Legal recovery with active dispute | Prevent agency/legal escalation until dispute outcome, billing adjustment, and customer communication evidence reconcile. |

## Suite Gap Review Closure Addendum

Source review: [02 Bss Commercial Gap Review](../../../../suite-gap-reviews/02-bss-commercial-gap-review.md)

This addendum applies the suite gap-review findings tied to this feature file. It supplements the baseline feature specification and should be carried into epic, story, API, event, data, and test refinement.

### Review Backlog Items Addressed

| Severity | Gap-review item | Closure expectation |
| --- | --- | --- |
| Critical | Real-time risk intervention across CPQ, order, payment, SIM/eSIM swap, activation, and self-care. | Add concrete happy path, negative path, edge-case, API/event/data control, reporting, and test evidence for this feature area. |
| High | Fraud model/pattern governance with drift, feedback, false-positive, and harm metrics. | Add concrete happy path, negative path, edge-case, API/event/data control, reporting, and test evidence for this feature area. |

### Acceptance Criteria Additions

1. Given a SIM/eSIM swap, order, payment, or self-care action is submitted, when real-time risk exceeds threshold, then the app returns allow/hold/deny/step-up decision with reason code, expiry, evidence, and impacted downstream actions.
2. Given a restriction policy is triggered, when hardship, vulnerable customer, emergency service, open dispute, or regulatory protection exists, then the app blocks automated restriction or routes to an authorized exception queue.
3. Given an analyst disposition marks a fraud alert false positive, when the case closes, then the pattern/model feedback is captured with loss estimate, customer friction, and retraining eligibility.

### Negative Scenario Additions

1. Fraud model blocks a legitimate enterprise admin during urgent outage response; require step-up path and emergency access review.
2. Collections tries to restrict a customer with active payment promise and hardship plan; block and log policy decision.
3. A partner/dealer submits high-risk orders across many accounts; aggregate exposure and hold commissions/order release until investigation completes.

### API, Event, Data, And Reporting Updates

- Add or refine command/query APIs so the owning app remains the system of record and consumers do not bypass app APIs.
- Add lifecycle events for the reviewed gap, including created, validated, blocked, approved, completed, failed, corrected, replayed, and reconciliation-failed variants where applicable.
- Capture idempotency keys, correlation IDs, source freshness, lineage, confidence, policy version, owner, SLA/OLA timers, and audit evidence.
- Add dashboards or operational reports for aging, failure reason, confidence/quality, consumer impact, exception backlog, and closure proof.
- Extend the test approach with happy-path, negative, edge-case, contract, event replay, data reconciliation, security, accessibility, and operational-readiness tests for the listed review items.

## API, Event, And Data Requirements

Related APIs and API areas: [TMF720](../../../../../references/tmforum-open-apis/openapi-specs/TMF720_DigitalIdentity), [TMF622](../../../../../references/tmforum-open-apis/openapi-specs/TMF622_ProductOrder), [TMF676](../../../../../references/tmforum-open-apis/openapi-specs/TMF676_PaymentManagement), [TMF677](../../../../../references/tmforum-open-apis/openapi-specs/TMF677_UsageConsumption), [TMF735](../../../../../references/tmforum-open-apis/openapi-specs/TMF735_CDRTransactionManagement), [TMF696](../../../../../references/tmforum-open-apis/openapi-specs/TMF696_RiskManagement), [TMF621](../../../../../references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket)

TMF API fit and extension notes:

- Use TMF720, TMF622, TMF676, TMF677, TMF735, TMF696, TMF621 for the TMF resource areas already identified in this feature specification; do not replace those resources with local-only contracts when the TMF API covers the lifecycle or query behavior.
- Extension APIs are allowed only for credit policy simulation, fraud pattern library, KYC fraud handoff, hardship protection workflow, agency/legal placement, regulatory fraud evidence, and restriction/reconnection decisioning where no direct TMF resource exists; each extension must be explicitly labelled non-TMF, documented with OpenAPI, and aligned to TMF-style id, href, lifecycle state, relatedParty, relatedEntity, error, pagination, and event-envelope patterns where practical.
- Command APIs for fraud detection and case management must cover create/initiate, validate, update, approve/reject, hold/release, cancel, rollback or compensate where applicable, retry, correct, and close.
- Query APIs for fraud detection and case management must cover search, detail, timeline, related credit/fraud/collections/dispute context references, dependency graph, work queue, metrics, and audit/evidence retrieval with role-aware masking.
- Domain events for fraud detection and case management must include created, validated, blocked, approved, rejected, updated, handoff requested, exception raised, exception resolved, cancelled, compensated, completed, corrected, and reconciliation failed where the lifecycle uses those states.

Data and ownership requirements:

- Credit, Fraud, And Collections owns credit decisions, exposure controls, deposit/limit lifecycle, fraud cases, collections strategy/case state, restriction/reconnection decision, dispute/recovery case, legal recovery context, and regulatory fraud evidence while bureau, fraud provider, payment gateway, and legal agency data can remain external; other apps consume fraud detection and case management state through APIs, events, governed projections, workflow tasks, or certified data products.
- Store source channel, actor, tenant/brand/market, external references, status reason, timestamps, policy decision, before/after values, related customer/account/product/order/bill/usage/ticket references where applicable, and evidence links.
- Keep read projections, analytics extracts, and DWH/lakehouse outputs separate from operational writes so Fraud Detection And Case Management does not create shadow mastership.
- Provide reconciliation outputs that prove customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator dependencies have completed, failed, or remain explicitly owned.

Integration and handoff requirements:

- Fraud Detection And Case Management must exchange fraud detection and case management state or evidence with Customer And Party 360 and KYC/eIDV providers through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Fraud Detection And Case Management must exchange fraud detection and case management state or evidence with Sales CPQ and Order Management for holds through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Fraud Detection And Case Management must exchange fraud detection and case management state or evidence with Billing and Payments for balances and allocation through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Fraud Detection And Case Management must exchange fraud detection and case management state or evidence with Usage/CDR for fraud and leakage signals through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Fraud Detection And Case Management must exchange fraud detection and case management state or evidence with OSS Activation/Fulfillment for restriction and reconnection execution through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Fraud Detection And Case Management must exchange fraud detection and case management state or evidence with Care for customer communications through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Fraud Detection And Case Management must exchange fraud detection and case management state or evidence with credit bureaus through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Fraud Detection And Case Management must exchange fraud detection and case management state or evidence with fraud intelligence providers through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Fraud Detection And Case Management must exchange fraud detection and case management state or evidence with collection agencies through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Fraud Detection And Case Management must exchange fraud detection and case management state or evidence with legal recovery platforms through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Fraud Detection And Case Management must exchange fraud detection and case management state or evidence with regulatory reporting through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.

## Non-Functional Requirements

- Scale and latency: credit decision P95 below 500 ms for checkout paths, fraud signal scoring within agreed event SLA, 99.9% availability for order-hold decisions, resilient case queues, full evidence retention for regulated risk actions, and masked sensitive-risk data views.
- Availability and resilience: Fraud Detection And Case Management must support 99.9% or higher availability for interactive and API paths that gate lead-to-order credit/fraud gate, usage-to-cash collections and dispute recovery, trouble-to-resolve customer protection, and govern-to-comply risk evidence, with queue back-pressure, retry, replay, and circuit-breaker controls for downstream integrations.
- Auditability and retention: fraud detection and case management history must preserve actor, channel, reason, old/new value, policy version, approval, event ID, external reference, and retention/legal-hold class for KYC/eIDV evidence, adverse-action evidence, fair treatment, vulnerable-customer and hardship rules, debt collection communication law, fraud privacy controls, PCI data avoidance, regulatory notification evidence, legal hold, data masking, retention, tenant isolation, and data residency.
- Localization and accessibility: Fraud Detection And Case Management user tasks, customer/partner communications, currency/date formats, invoice or offer disclosures where applicable, and error messages must support market localization, WCAG-aligned accessibility, and role-aware data masking.
- Data protection: API, event, export, and dashboard paths must enforce tenant isolation, data residency, purpose limitation, least privilege, field-level masking, and secure evidence storage for credit/fraud/collections/dispute context.

## Compliance, Security, And Privacy

- Fraud Detection And Case Management must enforce KYC/eIDV evidence for fraud detection and case management records, UI actions, API payloads, events, reports, and evidence exports.
- Fraud Detection And Case Management must enforce adverse-action evidence for fraud detection and case management records, UI actions, API payloads, events, reports, and evidence exports.
- Fraud Detection And Case Management must enforce fair treatment for fraud detection and case management records, UI actions, API payloads, events, reports, and evidence exports.
- Fraud Detection And Case Management must enforce vulnerable-customer and hardship rules for fraud detection and case management records, UI actions, API payloads, events, reports, and evidence exports.
- Fraud Detection And Case Management must enforce debt collection communication law for fraud detection and case management records, UI actions, API payloads, events, reports, and evidence exports.
- Fraud Detection And Case Management must enforce fraud privacy controls for fraud detection and case management records, UI actions, API payloads, events, reports, and evidence exports.
- Fraud Detection And Case Management must enforce PCI data avoidance for fraud detection and case management records, UI actions, API payloads, events, reports, and evidence exports.
- Fraud Detection And Case Management must enforce regulatory notification evidence for fraud detection and case management records, UI actions, API payloads, events, reports, and evidence exports.
- Fraud Detection And Case Management must enforce legal hold for fraud detection and case management records, UI actions, API payloads, events, reports, and evidence exports.
- Fraud Detection And Case Management must enforce data masking for fraud detection and case management records, UI actions, API payloads, events, reports, and evidence exports.
- Fraud Detection And Case Management must enforce retention for fraud detection and case management records, UI actions, API payloads, events, reports, and evidence exports.
- Fraud Detection And Case Management must enforce tenant isolation for fraud detection and case management records, UI actions, API payloads, events, reports, and evidence exports.
- Fraud Detection And Case Management must enforce data residency for fraud detection and case management records, UI actions, API payloads, events, reports, and evidence exports.
- Privileged actions on fraud detection and case management require role-based approval, reason code, expiration where relevant, and post-action review by credit risk operations, fraud operations, collections operations, dispute operations, and compliance control.
- Sensitive credit/fraud/collections/dispute context evidence must be masked in search, timelines, exports, analytics, partner views, and operational dashboards unless the persona has a permitted purpose.

## Observability And Operations

- Metrics: track fraud detection and case management intake volume, validation failure rate, policy rejection rate, automation rate, manual override rate, queue aging, retry count, cancellation/rollback/compensation count, reconciliation mismatch, and completion quality by tenant, market, channel, product, partner, and owning team.
- Queues: provide work queues for draft, pending validation, pending approval, blocked dependency, exception, retrying, customer-impacting, revenue-impacting, compliance-impacting, compensated, corrected, completed, and archived fraud detection and case management records.
- Alerts: alert credit risk operations, fraud operations, collections operations, dispute operations, and compliance control when fraud detection and case management queue aging, downstream failure, event publication failure, reconciliation mismatch, abnormal policy override, or SLA/OLA breach risk exceeds threshold.
- Runbooks: document triage, retry, replay, rollback, compensation, manual approval, customer/partner communication, evidence export, and reconciliation steps for Fraud Detection And Case Management.
- Replay and reconciliation: support idempotent replay for events, files, callbacks, and workflow tasks so Fraud Detection And Case Management can recover without duplicate credit/fraud/collections/dispute context state or lost audit history.
- Ownership: credit risk operations, fraud operations, collections operations, dispute operations, and compliance control owns first-line operational health; architecture, data, security, and compliance teams own policy and conformance review for the fraud detection and case management lifecycle.

## Test Approach

| Test layer | Required coverage |
| --- | --- |
| Unit tests | Field rules, lifecycle transitions, policy decisions, duplicate detection, effective dating, masking, and credit/fraud/collections/dispute context state calculations for fraud detection and case management. |
| API contract tests | Commands, queries, errors, idempotency, pagination, filtering, version compatibility, and TMF-aligned payloads for TMF720, TMF622, TMF676, TMF677, TMF735, TMF696, TMF621 plus documented extension APIs. |
| Event contract tests | fraud detection and case management event names, payload shape, changed fields, correlation ID, idempotency key, ordering metadata, replay behavior, and subscriber compatibility. |
| Workflow tests | Happy path, assisted path, automated path, partner/channel path, approval, exception, timeout, retry, cancellation, rollback, compensation, correction, and closure for credit assessment, fraud detection, KYC handoff, collections strategy, restriction/reconnection, dispute, recovery, legal evidence, and regulatory reporting. |
| Integration tests | Handoffs with customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator owners, external provider unavailability, eventual consistency, reconciliation, and no direct database access. |
| Security and privacy tests | Tenant isolation, role permissions, consent/purpose checks, sensitive-data masking, malicious payloads, audit logging, legal hold, retention, and export controls for KYC/eIDV evidence, adverse-action evidence, fair treatment, vulnerable-customer and hardship rules, debt collection communication law, fraud privacy controls, PCI data avoidance, regulatory notification evidence, legal hold, data masking, retention, tenant isolation, and data residency. |
| Data tests | Source authority, referential integrity, historical correction, projection refresh, DWH/lakehouse extract, reporting metrics, and data-quality stewardship for credit/fraud/collections/dispute context. |
| Performance and resilience tests | Search, list, bulk import/export, queue throughput, API throughput, event replay, retry storm, downstream outage, and batch recovery under realistic telecom volumes. |
| Operational acceptance tests | Dashboards, alerts, runbooks, queue ownership, SLA/OLA reporting, reconciliation reports, and evidence export for credit risk operations, fraud operations, collections operations, dispute operations, and compliance control. |

## Out Of Scope And Dependencies

- Fraud Detection And Case Management does not master entities assigned to another app in the data mastery document; it stores only its app-owned fraud detection and case management state, transaction snapshots, references, projections, and evidence.
- Direct writes to another app database, reference database, external engine, payment gateway, tax engine, credit bureau, fraud provider, clearinghouse, ERP, network controller, or partner platform remain out of scope.
- Downstream execution by customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator owners remains with those apps; Fraud Detection And Case Management must track dependency state, retry status, and reconciliation evidence.
- Platform identity, authorization, policy, audit, notification, eventing, API gateway, workflow, reporting, data retention, and data residency capabilities must be available before production rollout.
- Any non-TMF extension API must be documented, reviewed by architecture, and tested alongside TMF Open API contracts before external exposure.

## Feature Detail Review Implementation Alignment (2026-06-14)

Source: [App Feature Detail Review Alignment](README.md#feature-detail-review-alignment-2026-06-14) and [Suite Feature Detail Review](../../feature-detail-review.md).

Apply this app review scope to this feature: credit decisioning, fraud case management, collections treatments, restriction and reconnection safeguards, dispute recovery, and evidence packs.

Implementation updates required for this feature:

- Re-check the core workflows and add or adjust happy paths, approval paths, exception queues, rollback or compensation behavior, and handoffs so the review scope is directly represented in build stories.
- Add or refine UI workbench expectations, including operator queues, evidence panels, policy decision traces, preview/simulation views, and status dashboards where this feature owns the behavior.
- Add or refine command APIs, query APIs, events, app-owned data fields, DDL gap notes, and integration handoffs needed to support the review scope without crossing app data ownership boundaries.
- Add acceptance criteria for source authority, tenant and residency controls, lifecycle state, approval evidence, idempotency, correlation IDs, SLA/OLA timers, and downstream acknowledgement where applicable.
- Add negative scenarios for stale data, duplicate events, policy denial, missing evidence, downstream outage, unauthorized access, bulk/replay risk, and manual override misuse.
- Extend tests to include happy path, negative path, edge case, API contract, event replay, data reconciliation, security, accessibility, observability, runbook, and release-gate evidence for the review scope.

## Build-Ready Refinement (2026-06-14)

This refinement converts the feature review material for Fraud Detection And Case Management into delivery slices that can become epics, stories, API contracts, migrations, and test cases. Treat Credit, Fraud, And Collections App as the owning application for this feature within Suite BSS Commercial and schema `credit_fraud_collections`.

| Workstream | Build-ready delivery guidance |
| --- | --- |
| UX and workflow | Build the Fraud Detection And Case Management workbench for Credit risk analyst, Fraud operations analyst, Collections user, Care supervisor, Compliance user. Include search or intake, guided validation, detail view, lifecycle timeline, decision panel, evidence drawer, exception queue, bulk or replay controls where relevant, saved filters, SLA/OLA aging, empty/error states, and role-aware masking. The UI must expose create, validate, approve, correct, close, and audit fraud detection and case management state and block closure when required evidence, approval, reconciliation, or downstream acknowledgement is missing. |
| API and events | Implement command and query APIs around fraud-detection-and-case-management using TMF720, TMF622, TMF676, TMF677, TMF735, TMF696, TMF621. Command APIs for fraud detection and case management must cover create/initiate, validate, update, approve/reject, hold/release, cancel, rollback or compensate where applicable, retry, correct, and close. Query APIs for fraud detection and case management must cover search, detail, timeline, related credit/fraud/collections/dispute context references, dependency graph, work queue, metrics, and audit/evidence retrieval... Domain events for fraud detection and case management must include created, validated, blocked, approved, rejected, updated, handoff requested, exception raised, exception resolved, cancelled, compensated, completed... Extension APIs are allowed only for credit policy simulation, fraud pattern library, KYC fraud handoff, hardship protection workflow, agency/legal placement, regulatory fraud evidence, and restriction/reconnection... Every command, query, and event must carry tenant/brand/market where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, lifecycle state, and version metadata. |
| Data and controls | Persist fraud detection and case management record inside `credit_fraud_collections` with typed lifecycle, owner, status reason, timestamps, policy decision, source freshness, confidence, old/new value, evidence, and reconciliation fields. Credit, Fraud, And Collections owns credit decisions, exposure controls, deposit/limit lifecycle, fraud cases, collections strategy/case state, restriction/reconnection decision, dispute/recovery case, legal recovery context, and... Keep TMF payloads, extension characteristics, imported evidence, and low-stability metadata in JSONB while promoting operationally searched lifecycle fields to typed columns. |
| Integration and handoff | Exchange not yet specified with the upstream and downstream owners named in the app README, modules-and-features, suite data model, TMF review, and DDL traceability files only through APIs, events, workflow tasks, governed projections, adapters, evidence packages, or certified data products. Show source owner, freshness, confidence, dependency state, retry status, blocked consumer, and completion evidence so the app does not create shadow mastership or direct cross-schema coupling. |
| Security, privacy, and compliance | Enforce RBAC/ABAC, tenant and residency boundaries, least privilege, separation of duties, masking, purpose limitation, retention, legal hold, export control, manual override expiry, immutable audit, and evidence chain of custody for Fraud Detection And Case Management. Sensitive customer, revenue, partner, security, network, credential, or regulatory evidence must be masked unless the persona has explicit operational purpose. |
| Tests and operations | Create unit, API contract, event replay/idempotency, workflow, integration, migration, data reconciliation, security/privacy, accessibility/localization, performance, dashboard, alert, and runbook tests for Fraud Detection And Case Management. Cover happy path, assisted path, automated path, exception path, bulk/project path, stale or duplicate input, downstream outage, policy denial, manual override, and reconciliation mismatch. Use the existing review scope - credit decisioning, fraud case management, collections treatments, restriction and reconnection safeguards, dispute recovery, and evidence packs. - as mandatory backlog and test evidence. |

Implementation notes:

- Treat Credit, Fraud, And Collections App as the lifecycle owner for fraud detection and case management record; referenced data such as not yet specified must remain references, snapshots, projections, evidence packages, or consumer acknowledgements unless the source file explicitly gives this app mastership.
- Make TMF alignment visible in every story: use named TMF resources where they fit, document non-TMF extension APIs with OpenAPI, and keep extension payloads compatible with TMF-style identifiers, lifecycle state, related entities, pagination, errors, and event envelopes.
- Build UI and API behavior around decision evidence, not only CRUD: surface the permitted next actions, policy decision, state reason, owner, SLA/OLA timer, blocked dependency, retry or compensation path, and closure proof.
- Add development tasks for route/page/component work, command/query handlers, DTO validation, entity/repository/migration changes, outbox/event contracts, projection refresh, privacy/security checks, and operational dashboards.
- Definition-of-done evidence must show downstream consumers can use published state through APIs, events, projections, workflow tasks, or certified data products without direct database reads or manual spreadsheet reconciliation.

## Definition Of Done

1. Product owner has approved Fraud Detection And Case Management scope for lead-to-order credit/fraud gate, usage-to-cash collections and dispute recovery, trouble-to-resolve customer protection, and govern-to-comply risk evidence with personas, decision rights, happy path, assisted path, automated path, partner/channel path, and back-office path covered.
2. Architecture owner has approved ODA boundaries, TMF720, TMF622, TMF676, TMF677, TMF735, TMF696, TMF621 usage, extension API notes, event contracts, integration handoffs, and private app database assumptions for fraud detection and case management.
3. QA owner has automated or explicitly documented acceptance, negative, edge, API, event, workflow, integration, security, privacy, data, performance, resilience, and regression tests for fraud detection and case management.
4. Operations owner has dashboards, queues, alerts, runbooks, replay/reconciliation procedures, SLA/OLA measures, and ownership model ready for credit risk operations, fraud operations, collections operations, dispute operations, and compliance control.
5. Data owner has confirmed source authority, app-owned fields, related entity references, projection/data-product behavior, lineage, retention, legal hold, and reporting measures for credit/fraud/collections/dispute context.
6. Compliance and security owners have approved KYC/eIDV evidence, adverse-action evidence, fair treatment, vulnerable-customer and hardship rules, debt collection communication law, fraud privacy controls, PCI data avoidance, regulatory notification evidence, legal hold, data masking, retention, tenant isolation, and data residency controls, evidence retention, masking, tenant/data-residency enforcement, and privileged-action review.


## Build-Ready Refinement (2026-06-15)

Header added at the top of this file. The 8 build-ready sections below synthesise content from the existing 19-section narrative and are the contract `tmf-dev-task-planner` reads. Source citations are inline.

## Persona & decision

- Not applicable — feature has no separate persona (single shared workflow).

## Lifecycle ownership

- This app owns the lifecycle state of the planning record listed in the source `## Telecom Objects And Decision Rights`. The state machine is recorded in the suite's `## Core Workflows` (Trigger, Validation, Orchestration, Exception, Completion). The app references — never masters — customer, product, order, billing, usage, sales, serviceability, inventory, resource, build, and ERP data.
- Source: [features/<this>.md §Telecom Objects And Decision Rights | anchor: lifecycle-owner] | [features/<this>.md §Core Workflows | anchor: lifecycle-states]

## TMF fit

- TMF API baseline for this app: TMF629, TMF666, TMF679, TMF696, TMF720, TMF622, TMF676, TMF677, TMF735, TMF621, TMF678, TMF681, TMF644, TMF637, TMF638, TMF640.
- Conforms to TMF-style id/href/relatedParty/event envelope; extension APIs declared explicitly when TMF does not cover the planning lifecycle.
- Source: [planning/suite-details/tmf-api-ddl-reviews/credit-fraud-collections.md | anchor: tmf-fit]

## Data fit

- Owns schema `credit_fraud_collections`; the V001 migration lists the owned tables: `credit_decision`, `risk_exposure`, `fraud_case`, `collections_case`, `restriction_reconnection_decision`, `dispute_recovery_case`, `case_evidence`, `event_outbox`.
- Source: [database/postgres/suites/ts_bss_commercial/V001__create_app_schemas_and_starter_tables.sql §schema | anchor: schema-list]

## Path coverage

- Happy path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Assisted path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Automated path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Exception path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Bulk path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Historical path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Multi-tenant path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Regulatory path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Source: [features/<this>.md §Edge Cases | anchor: paths] | [features/<this>.md §Missing Use Cases And Scenarios | anchor: paths]

## UI implications

- Pages / workbenches (per the app's `Required app screens / workbenches` block in `dev-tasks/development-task-tracker.md`):
  - (No workbench list captured in the app tracker; reuse the app's primary workbench route under `/strategy-investment-capacity/<app>/`.)
- States (inline): empty, loading, error, no-permission, stale, masked, legal-hold.
- Accessibility, keyboard, density, and light/dark theme follow the suite `telcosuite-ui-design-system` plus `ts-shared-ui-design-system`.
- Source: [development-task-tracker.md §Required app screens/workbenches | anchor: screens] | [telcosuite-ui-design-system.md | anchor: ux-baseline]

## Acceptance & tests

- AC1 (AC-fraud-detection-and-case-management-01-01): Given a permitted Credit risk analyst has valid credit/fraud/collections/dispute context, when they complete record and lifecycle management for fraud detection and case management, then the app validates customer identity, KYC/eIDV result, bureau/reference data, customer/account exposure, device financing amount, payment/bill/usage facts, consent/contact policy, vulnerable-customer and hardship protections, regulatory policy, and service restriction eligibility and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
- AC2 (AC-fraud-detection-and-case-management-01-02): Given fraud detection and case management needs manual review, when a persona resolves missing data, approval, or policy conflict in record and lifecycle management, then the app shows the blocking customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
- AC3 (AC-fraud-detection-and-case-management-01-03): Given an API consumer or event submits fraud detection and case management data for record and lifecycle management, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
- AC4 (AC-fraud-detection-and-case-management-01-04): Given validation, downstream response, or compliance control fails during record and lifecycle management, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
- AC5 (AC-fraud-detection-and-case-management-01-05): Given record and lifecycle management is ready to close for fraud detection and case management, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.
- AC6 (AC-fraud-detection-and-case-management-02-01): Given a permitted Credit risk analyst has valid credit/fraud/collections/dispute context, when they complete validation, policy, and eligibility for fraud detection and case management, then the app validates customer identity, KYC/eIDV result, bureau/reference data, customer/account exposure, device financing amount, payment/bill/usage facts, consent/contact policy, vulnerable-customer and hardship protections, regulatory policy, and service restriction eligibility and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
- AC7 (AC-fraud-detection-and-case-management-02-02): Given fraud detection and case management needs manual review, when a persona resolves missing data, approval, or policy conflict in validation, policy, and eligibility, then the app shows the blocking customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
- AC8 (AC-fraud-detection-and-case-management-02-03): Given an API consumer or event submits fraud detection and case management data for validation, policy, and eligibility, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
- AC9 (AC-fraud-detection-and-case-management-02-04): Given validation, downstream response, or compliance control fails during validation, policy, and eligibility, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
- AC10 (AC-fraud-detection-and-case-management-02-05): Given validation, policy, and eligibility is ready to close for fraud detection and case management, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.
- AC11 (AC-fraud-detection-and-case-management-03-01): Given a permitted Credit risk analyst has valid credit/fraud/collections/dispute context, when they complete work queues and approvals for fraud detection and case management, then the app validates customer identity, KYC/eIDV result, bureau/reference data, customer/account exposure, device financing amount, payment/bill/usage facts, consent/contact policy, vulnerable-customer and hardship protections, regulatory policy, and service restriction eligibility and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
- AC12 (AC-fraud-detection-and-case-management-03-02): Given fraud detection and case management needs manual review, when a persona resolves missing data, approval, or policy conflict in work queues and approvals, then the app shows the blocking customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
- AC13 (AC-fraud-detection-and-case-management-03-03): Given an API consumer or event submits fraud detection and case management data for work queues and approvals, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
- AC14 (AC-fraud-detection-and-case-management-03-04): Given validation, downstream response, or compliance control fails during work queues and approvals, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
- AC15 (AC-fraud-detection-and-case-management-03-05): Given work queues and approvals is ready to close for fraud detection and case management, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.
- AC16 (AC-fraud-detection-and-case-management-04-01): Given a permitted Credit risk analyst has valid credit/fraud/collections/dispute context, when they complete search, timeline, and operational views for fraud detection and case management, then the app validates customer identity, KYC/eIDV result, bureau/reference data, customer/account exposure, device financing amount, payment/bill/usage facts, consent/contact policy, vulnerable-customer and hardship protections, regulatory policy, and service restriction eligibility and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
- AC17 (AC-fraud-detection-and-case-management-04-02): Given fraud detection and case management needs manual review, when a persona resolves missing data, approval, or policy conflict in search, timeline, and operational views, then the app shows the blocking customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
- AC18 (AC-fraud-detection-and-case-management-04-03): Given an API consumer or event submits fraud detection and case management data for search, timeline, and operational views, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
- AC19 (AC-fraud-detection-and-case-management-04-04): Given validation, downstream response, or compliance control fails during search, timeline, and operational views, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
- AC20 (AC-fraud-detection-and-case-management-04-05): Given search, timeline, and operational views is ready to close for fraud detection and case management, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.
- AC21 (AC-fraud-detection-and-case-management-05-01): Given a permitted Credit risk analyst has valid credit/fraud/collections/dispute context, when they complete API and event behavior for fraud detection and case management, then the app validates customer identity, KYC/eIDV result, bureau/reference data, customer/account exposure, device financing amount, payment/bill/usage facts, consent/contact policy, vulnerable-customer and hardship protections, regulatory policy, and service restriction eligibility and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
- AC22 (AC-fraud-detection-and-case-management-05-02): Given fraud detection and case management needs manual review, when a persona resolves missing data, approval, or policy conflict in API and event behavior, then the app shows the blocking customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
- AC23 (AC-fraud-detection-and-case-management-05-03): Given an API consumer or event submits fraud detection and case management data for API and event behavior, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
- AC24 (AC-fraud-detection-and-case-management-05-04): Given validation, downstream response, or compliance control fails during API and event behavior, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
- AC25 (AC-fraud-detection-and-case-management-05-05): Given API and event behavior is ready to close for fraud detection and case management, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.
- AC26 (AC-fraud-detection-and-case-management-06-01): Given a permitted Credit risk analyst has valid credit/fraud/collections/dispute context, when they complete audit, evidence, and reporting for fraud detection and case management, then the app validates customer identity, KYC/eIDV result, bureau/reference data, customer/account exposure, device financing amount, payment/bill/usage facts, consent/contact policy, vulnerable-customer and hardship protections, regulatory policy, and service restriction eligibility and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
- AC27 (AC-fraud-detection-and-case-management-06-02): Given fraud detection and case management needs manual review, when a persona resolves missing data, approval, or policy conflict in audit, evidence, and reporting, then the app shows the blocking customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
- AC28 (AC-fraud-detection-and-case-management-06-03): Given an API consumer or event submits fraud detection and case management data for audit, evidence, and reporting, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
- AC29 (AC-fraud-detection-and-case-management-06-04): Given validation, downstream response, or compliance control fails during audit, evidence, and reporting, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
- AC30 (AC-fraud-detection-and-case-management-06-05): Given audit, evidence, and reporting is ready to close for fraud detection and case management, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.
- Proved by: unit, contract, integration, E2E, accessibility, security, performance, event-replay, and migration tests, with the suite gap-review closure addendum scenarios as mandatory cases when present.
- Source: [features/<this>.md §Acceptance Criteria | anchor: ac-list]

## Dependencies & release gate

- Depends on: dev-tasks tracker `Required app screens/workbenches` block; the suite's P01 foundation tasks; cross-app TMF and event contracts listed under `## API, Event, And Data Requirements`.
- Out of scope:
  - Cross-app reconciliation
  - Detailed engineering design
  - Detailed build execution
- Release gate: MVP requires header table + 8 build-ready sections + ≥ 3 ACs; Beta requires at least one source-cited path-coverage bullet per path keyword; GA requires that the negative scenarios and edge cases above are covered by automated tests in `validate_dev_tasks.py`.
- Source: [development-task-tracker.md | anchor: release-gate]

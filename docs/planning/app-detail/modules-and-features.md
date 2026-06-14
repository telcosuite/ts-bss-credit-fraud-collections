# Credit, Fraud, And Collections App Modules And Features

Reviewed: 2026-06-06

This document expands each app module into feature-level planning guidance. It should be used to create epics, stories, API contracts, event contracts, screens, permissions, and test cases.

Source overview: [credit-fraud-collections.md](../credit-fraud-collections.md)

## App-Level Feature Principles

- Every feature must have an owning module and an owning app API.
- UI actions must call app APIs rather than writing directly to shared data stores.
- Cross-app reads should use APIs, subscribed events, governed projections, or data products.
- Each module should expose enough lifecycle state for operations, audit, automation, and customer/partner visibility.
- Feature design must include happy path, exception path, audit path, and reporting path.

## App Data Ownership Context

Owns credit decisions, fraud cases, risk signals, collections treatments, restriction/reconnection decisions, dispute cases, recovery actions, and investigation evidence.

## First Release Context

Start with credit eligibility hooks, collections strategy, dispute cases, and manual fraud case management. Add automated fraud models, device reputation, bureau integrations, and advanced recovery analytics after data quality matures.

## Module 1: Credit Risk And Eligibility

Anchor: `credit-risk-and-eligibility`

### Capability Intent

Assess credit during onboarding, quote, order, device financing, and product changes. Manage credit class, deposits, spending limits, exposure, account flags, approvals, and enterprise exposure.

### Primary Personas Supported

- Credit risk analyst: manages credit class, deposits, exposure, and approval rules.
- Fraud operations analyst: investigates suspicious identity, order, payment, usage, roaming, dealer, and device activity.
- Collections user: manages dunning, promises to pay, recovery, write-off, and restrictions.
- Care supervisor: approves exceptions and customer-impacting actions.
- Compliance user: reviews evidence, policy adherence, and regulatory protections.

### Feature Backlog Candidates

- Assess credit during onboarding.
- Device financing.
- And product changes.
- Manage credit class.
- Spending limits.
- Account flags.
- And enterprise exposure.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for credit risk and eligibility records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate credit risk and eligibility changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for credit risk and eligibility work. |
| API and event behavior | Expose command, query, and event contracts for credit risk and eligibility so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Credit Risk And Eligibility | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate credit risk and eligibility state available through APIs |
| Handle Credit Risk And Eligibility exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Credit Risk And Eligibility performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF629](../../../../references/tmforum-open-apis/openapi-specs/TMF629_CustomerManagement), [TMF666](../../../../references/tmforum-open-apis/openapi-specs/TMF666_AccountManagement), [TMF679](../../../../references/tmforum-open-apis/openapi-specs/TMF679_ProductOfferingQualification), [TMF696](../../../../references/tmforum-open-apis/openapi-specs/TMF696_RiskManagement)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 2: Fraud Detection And Case Management

Anchor: `fraud-detection-and-case-management`

### Capability Intent

Detect subscription, payment, account takeover, SIM swap, usage, roaming, dealer, device, and revenue bypass fraud. Manage investigation queues, evidence, actions, escalations, and closure.

### Primary Personas Supported

- Credit risk analyst: manages credit class, deposits, exposure, and approval rules.
- Fraud operations analyst: investigates suspicious identity, order, payment, usage, roaming, dealer, and device activity.
- Collections user: manages dunning, promises to pay, recovery, write-off, and restrictions.
- Care supervisor: approves exceptions and customer-impacting actions.
- Compliance user: reviews evidence, policy adherence, and regulatory protections.

### Feature Backlog Candidates

- Detect subscription.
- Account takeover.
- And revenue bypass fraud.
- Manage investigation queues.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for fraud detection and case management records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate fraud detection and case management changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for fraud detection and case management work. |
| API and event behavior | Expose command, query, and event contracts for fraud detection and case management so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Fraud Detection And Case Management | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate fraud detection and case management state available through APIs |
| Handle Fraud Detection And Case Management exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Fraud Detection And Case Management performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF720](../../../../references/tmforum-open-apis/openapi-specs/TMF720_DigitalIdentity), [TMF622](../../../../references/tmforum-open-apis/openapi-specs/TMF622_ProductOrder), [TMF676](../../../../references/tmforum-open-apis/openapi-specs/TMF676_PaymentManagement), [TMF677](../../../../references/tmforum-open-apis/openapi-specs/TMF677_UsageConsumption), [TMF735](../../../../references/tmforum-open-apis/openapi-specs/TMF735_CDRTransactionManagement), [TMF696](../../../../references/tmforum-open-apis/openapi-specs/TMF696_RiskManagement), [TMF621](../../../../references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 3: Collections Strategy

Anchor: `collections-strategy`

### Capability Intent

Define dunning paths, reminders, treatments, payment promises, restrictions, reconnection, write-off, recovery, segmentation, regulatory constraints, and coordination with care and billing.

### Primary Personas Supported

- Credit risk analyst: manages credit class, deposits, exposure, and approval rules.
- Fraud operations analyst: investigates suspicious identity, order, payment, usage, roaming, dealer, and device activity.
- Collections user: manages dunning, promises to pay, recovery, write-off, and restrictions.
- Care supervisor: approves exceptions and customer-impacting actions.
- Compliance user: reviews evidence, policy adherence, and regulatory protections.

### Feature Backlog Candidates

- Define dunning paths.
- Payment promises.
- Restrictions.
- Reconnection.
- Segmentation.
- Regulatory constraints.
- And coordination with care and billing.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for collections strategy records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate collections strategy changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for collections strategy work. |
| API and event behavior | Expose command, query, and event contracts for collections strategy so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Collections Strategy | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate collections strategy state available through APIs |
| Handle Collections Strategy exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Collections Strategy performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF678](../../../../references/tmforum-open-apis/openapi-specs/TMF678_CustomerBill), [TMF676](../../../../references/tmforum-open-apis/openapi-specs/TMF676_PaymentManagement), [TMF681](../../../../references/tmforum-open-apis/openapi-specs/TMF681_Communication), [TMF644](../../../../references/tmforum-open-apis/openapi-specs/TMF644_Privacy)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 4: Service Restriction And Reconnection

Anchor: `service-restriction-and-reconnection`

### Capability Intent

Trigger suspension, barring, throttling, feature restriction, restoration, and reconnection. Track exemptions, customer impact, approvals, and regulatory protections.

### Primary Personas Supported

- Credit risk analyst: manages credit class, deposits, exposure, and approval rules.
- Fraud operations analyst: investigates suspicious identity, order, payment, usage, roaming, dealer, and device activity.
- Collections user: manages dunning, promises to pay, recovery, write-off, and restrictions.
- Care supervisor: approves exceptions and customer-impacting actions.
- Compliance user: reviews evidence, policy adherence, and regulatory protections.

### Feature Backlog Candidates

- Trigger suspension.
- Feature restriction.
- And reconnection.
- Track exemptions.
- Customer impact.
- And regulatory protections.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for service restriction and reconnection records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate service restriction and reconnection changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for service restriction and reconnection work. |
| API and event behavior | Expose command, query, and event contracts for service restriction and reconnection so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Service Restriction And Reconnection | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate service restriction and reconnection state available through APIs |
| Handle Service Restriction And Reconnection exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Service Restriction And Reconnection performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF637](../../../../references/tmforum-open-apis/openapi-specs/TMF637_ProductInventory), [TMF638](../../../../references/tmforum-open-apis/openapi-specs/TMF638_ServiceInventory), [TMF640](../../../../references/tmforum-open-apis/openapi-specs/TMF640_ActivationConfiguration), [TMF681](../../../../references/tmforum-open-apis/openapi-specs/TMF681_Communication)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 5: Dispute And Recovery

Anchor: `dispute-and-recovery`

### Capability Intent

Manage bill, payment, usage, settlement, device, contract, and partner disputes. Track evidence, investigation, communication, adjustment, settlement, and recovery.

### Primary Personas Supported

- Credit risk analyst: manages credit class, deposits, exposure, and approval rules.
- Fraud operations analyst: investigates suspicious identity, order, payment, usage, roaming, dealer, and device activity.
- Collections user: manages dunning, promises to pay, recovery, write-off, and restrictions.
- Care supervisor: approves exceptions and customer-impacting actions.
- Compliance user: reviews evidence, policy adherence, and regulatory protections.

### Feature Backlog Candidates

- And partner disputes.
- Track evidence.
- Investigation.
- Communication.
- And recovery.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for dispute and recovery records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate dispute and recovery changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for dispute and recovery work. |
| API and event behavior | Expose command, query, and event contracts for dispute and recovery so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Dispute And Recovery | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate dispute and recovery state available through APIs |
| Handle Dispute And Recovery exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Dispute And Recovery performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF678](../../../../references/tmforum-open-apis/openapi-specs/TMF678_CustomerBill), [TMF676](../../../../references/tmforum-open-apis/openapi-specs/TMF676_PaymentManagement), [TMF621](../../../../references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Critical Feature Review Enhancements (2026-06-14)

### Critical Assessment

The baseline identifies the right risk modules, but the app needs clearer decision governance. Credit, fraud, collections, restriction, reconnection, dispute, and recovery work must be evidence-based, explainable, auditable, reversible where allowed, and isolated from direct OSS execution.

### Enhancements To Add

| Enhancement | Modules | Implementation need |
| --- | --- | --- |
| Credit decision workbench | Credit Risk And Eligibility | Capture exposure, score, bureau/provider reference, affordability context, product/order/quote context, model/rule version, override, approval, and expiration. |
| Fraud case investigation board | Fraud Detection And Case Management | Correlate identity, order, payment, device, usage, channel, partner, location, and velocity signals with evidence, confidence, action, and appeal path. |
| Collections treatment strategy | Collections Strategy | Manage segmentation, dunning stage, promise-to-pay, hardship, dispute hold, contact policy, communication evidence, and treatment outcome. |
| Restriction/reconnection decision gate | Service Restriction And Reconnection | Decide commercial restriction, reconnection, waiver, or exception with legal/regulatory checks, customer vulnerability, active dispute, and OSS execution request. |
| Dispute and recovery case workspace | Dispute And Recovery | Link bill/payment/order/usage evidence, customer communication, investigation owner, recovery amount, write-off, refund, and closure reason. |
| Risk policy and model version registry | Credit Risk And Eligibility; Fraud Detection And Case Management | Track rule/model versions, provider decisions, thresholds, effective dates, approval evidence, and monitoring outcomes. |
| Sensitive access and appeal controls | Fraud Detection And Case Management; Dispute And Recovery | Restrict privileged case data, preserve appeal/correction workflow, and audit every access to restricted evidence. |

### Required Screens

| Screen | Required behavior |
| --- | --- |
| Risk operations cockpit | Credit exposure, fraud case backlog, collections aging, restriction queue, dispute recovery, and high-risk overrides. |
| Credit decision detail | Source signals, rule/model version, recommendation, override, approval, related quote/order/account, and expiration. |
| Fraud investigation workspace | Entity graph/table, evidence, confidence, recommended action, communication status, and appeal/correction trail. |
| Collections treatment board | Stage, balance, promise-to-pay, customer vulnerability, consent/contact rules, dispute hold, and next action. |

### Open-Source Decision Points

| Need | Candidate options | Decision prompt |
| --- | --- | --- |
| Risk and treatment rules | Spring/PostgreSQL rule tables; Drools/Kogito; external provider adapter only | Ask before adding a rules engine; choose only if audited business-owned rule changes are needed. |
| Case evidence storage | PostgreSQL metadata plus object adapter; MinIO | Ask before storing large investigation, correspondence, or dispute evidence outside PostgreSQL. |
| Link analysis | Dense table/timeline first; graph visualization library if needed | Add graph tooling only if fraud investigation cannot be handled with table/timeline relationships. |

### API/Event/Data Additions

| Area | Additions |
| --- | --- |
| APIs | Credit assess/approve/expire, fraud case open/update/close, collections treatment assign, restriction decision approve/waive, reconnection decision, dispute recovery close. |
| Events | `CreditDecisionMade`, `CreditOverrideApproved`, `FraudCaseOpened`, `CollectionsTreatmentAssigned`, `RestrictionDecisionApproved`, `ReconnectionDecisionApproved`, `DisputeRecoveryClosed`. |
| Data | Risk decisions and cases are mastered here; service restriction/reconnection execution remains with OSS activation/fulfillment through controlled requests. |

### First Release Scope

Include credit decision workbench, fraud case board, collections treatment board, restriction/reconnection decision gate, dispute recovery workspace, and policy/model version evidence. Defer advanced fraud ML and graph analytics until the case evidence model is reliable.

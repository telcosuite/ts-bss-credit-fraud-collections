# Credit, Fraud, And Collections App Feature Specifications

Reviewed: 2026-06-07

This folder contains the build-ready feature specifications for the Credit, Fraud, And Collections app in Suite 02 BSS Commercial. Each specification defines concrete credit/fraud/collections/dispute context lifecycle behavior, personas and decision rights, use cases, workflow controls, Given/When/Then acceptance criteria, TMF API fit, extension notes, integrations, NFRs, compliance controls, observability, and definition of done.

Parent app: [Credit, Fraud, And Collections App](../README.md)

## Suite 02 Domain Lenses

- Primary journey coverage: credit assessment, fraud detection, KYC handoff, collections strategy, restriction/reconnection, dispute, recovery, legal evidence, and regulatory reporting.
- BSS lens: lead-to-order credit/fraud gate, usage-to-cash collections and dispute recovery, trouble-to-resolve customer protection, and govern-to-comply risk evidence.
- Data boundary: Credit, Fraud, And Collections owns credit decisions, exposure controls, deposit/limit lifecycle, fraud cases, collections strategy/case state, restriction/reconnection decision, dispute/recovery case, legal recovery context, and regulatory fraud evidence while bureau, fraud provider, payment gateway, and legal agency data can remain external.
- Integration handoffs: Customer And Party 360 and KYC/eIDV providers, Sales CPQ and Order Management for holds, Billing and Payments for balances and allocation, Usage/CDR for fraud and leakage signals, OSS Activation/Fulfillment for restriction and reconnection execution, Care for customer communications, credit bureaus, fraud intelligence providers, collection agencies, legal recovery platforms, and regulatory reporting.
- Compliance focus: KYC/eIDV evidence, adverse-action evidence, fair treatment, vulnerable-customer and hardship rules, debt collection communication law, fraud privacy controls, PCI data avoidance, regulatory notification evidence, legal hold, data masking, retention, tenant isolation, and data residency.

## Feature Specification Index

| Feature specification | Commercial outcome | API basis | Evidence and control focus |
| --- | --- | --- | --- |
| [Collections Strategy](collections-strategy.md) | Define dunning paths, reminders, treatments, payment promises, restrictions, reconnection, write-off, recovery, segmentation, regulatory constraints, and coordination with care and billing. | TMF678, TMF676, TMF681, TMF644 | Collections Strategy must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order credit/fraud gate, usage-to-cash collections and dispute recovery, trouble-to-resolve customer protection, and govern-to-comply risk evidence. |
| [Credit Risk And Eligibility](credit-risk-and-eligibility.md) | Assess credit during onboarding, quote, order, device financing, and product changes. Manage credit class, deposits, spending limits, exposure, account flags, approvals, and enterprise exposure. | TMF629, TMF666, TMF679, TMF696 | Credit Risk And Eligibility must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order credit/fraud gate, usage-to-cash collections and dispute recovery, trouble-to-resolve customer protection, and govern-to-comply risk evidence. |
| [Deposit Credit Limit And Hardship Lifecycle](deposit-credit-limit-and-hardship-lifecycle.md) | Manage deposits, credit limits, exposure, hardship protection, vulnerable customer handling, and service restriction guardrails. | TMF666, TMF676, TMF696, TMF644, TMF621 | Deposit Credit Limit And Hardship Lifecycle must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order credit/fraud gate, usage-to-cash collections and dispute recovery, trouble-to-resolve customer protection, and govern-to-comply risk evidence. |
| [Dispute And Recovery](dispute-and-recovery.md) | Manage bill, payment, usage, settlement, device, contract, and partner disputes. Track evidence, investigation, communication, adjustment, settlement, and recovery. | TMF678, TMF676, TMF621 | Dispute And Recovery must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order credit/fraud gate, usage-to-cash collections and dispute recovery, trouble-to-resolve customer protection, and govern-to-comply risk evidence. |
| [Fraud Detection And Case Management](fraud-detection-and-case-management.md) | Detect subscription, payment, account takeover, SIM swap, usage, roaming, dealer, device, and revenue bypass fraud. Manage investigation queues, evidence, actions, escalations, and closure. | TMF720, TMF622, TMF676, TMF677, TMF735, TMF696, TMF621 | Fraud Detection And Case Management must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order credit/fraud gate, usage-to-cash collections and dispute recovery, trouble-to-resolve customer protection, and govern-to-comply risk evidence. |
| [Fraud Pattern Library And KYC Handoff](fraud-pattern-library-and-kyc-handoff.md) | Detect identity, account takeover, SIM swap, dealer, device, roaming, payment, and subscription fraud using reusable patterns and KYC evidence. | TMF696, TMF720, TMF632, TMF622, TMF676 | Fraud Pattern Library And KYC Handoff must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order credit/fraud gate, usage-to-cash collections and dispute recovery, trouble-to-resolve customer protection, and govern-to-comply risk evidence. |
| [Legal Recovery And Regulatory Fraud Evidence](legal-recovery-and-regulatory-fraud-evidence.md) | Manage agency placement, bankruptcy, deceased estate, legal recovery, suspicious activity evidence, and regulatory notification packages. | TMF621, TMF667, TMF681, TMF696, TMF666 | Legal Recovery And Regulatory Fraud Evidence must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order credit/fraud gate, usage-to-cash collections and dispute recovery, trouble-to-resolve customer protection, and govern-to-comply risk evidence. |
| [Service Restriction And Reconnection](service-restriction-and-reconnection.md) | Trigger suspension, barring, throttling, feature restriction, restoration, and reconnection. Track exemptions, customer impact, approvals, and regulatory protections. | TMF637, TMF638, TMF640, TMF681 | Service Restriction And Reconnection must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order credit/fraud gate, usage-to-cash collections and dispute recovery, trouble-to-resolve customer protection, and govern-to-comply risk evidence. |

## Implementation Guardrails

- Keep app-owned writes inside the app boundary; other apps use APIs, events, governed projections, workflow tasks, or certified data products.
- Preserve the TMF API references already identified in each feature file and label any non-TMF extension API explicitly.
- Validate customer identity, KYC/eIDV result, bureau/reference data, customer/account exposure, device financing amount, payment/bill/usage facts, consent/contact policy, vulnerable-customer and hardship protections, regulatory policy, and service restriction eligibility before accepting work that affects credit/fraud/collections/dispute context state.
- Record source channel, actor, tenant/market, related entity references, policy decision, before/after values, correlation ID, and evidence links for every material credit/fraud/collections/dispute context change.
- Route unresolved customer/KYC, sales, order, billing, usage, activation, care, bureau, fraud provider, agency, legal, and regulator dependencies to visible queues with owner, severity, due date, retry/rollback/compensation path, and customer/revenue/compliance impact.
- Enforce KYC/eIDV evidence, adverse-action evidence, fair treatment, vulnerable-customer and hardship rules, debt collection communication law, fraud privacy controls, PCI data avoidance, regulatory notification evidence, legal hold, data masking, retention, tenant isolation, and data residency in UI, API, event, dashboard, export, and evidence-retrieval paths.

## Definition Of Feature Completion

A feature specification in this folder is implementation-ready only when product, architecture, QA, operations, data, security, and compliance owners can trace the feature from persona decision rights through API/event contracts, negative scenarios, NFRs, observability, evidence retention, and cross-app handoff closure.

## Feature Detail Review Alignment (2026-06-14)

Source: [Suite Feature Detail Review](../../feature-detail-review.md) and [Critical Feature Review Enhancements](../modules-and-features.md#critical-feature-review-enhancements-2026-06-14).

The 2026-06-14 review upgrades this app feature set with required scope: credit decisioning, fraud case management, collections treatments, restriction and reconnection safeguards, dispute recovery, and evidence packs.

Apply this scope when refining the feature specifications in this folder:

- Add or update epics, stories, UI workbenches, APIs, events, app-owned data fields, DDL gaps, test cases, observability, runbooks, and definition-of-done evidence for the review scope.
- Preserve the app data ownership boundary. Cross-app access must use APIs, events, workflow tasks, governed projections, or certified data products rather than direct database sharing.
- If this scope needs technology beyond Angular, Spring Boot, PostgreSQL, and PrimeNG, offer open-source options with pros, cons, and a recommendation before implementation.

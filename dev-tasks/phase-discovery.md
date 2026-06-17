# Credit, Fraud, And Collections Phase Discovery

## App Identity

| Field | Value |
| --- | --- |
| Suite | BSS Commercial |
| App | Credit, Fraud, And Collections |
| App slug | `credit-fraud-collections` |
| Implementation repo | `ts-bss-credit-fraud-collections` |
| Database | `ts_bss_commercial` |
| Schema | `credit_fraud_collections` |
| APIs | TMF696, TMF629, TMF666, TMF679, TMF720, TMF622, TMF676, TMF677, TMF735, TMF621, TMF678, TMF681, TMF644, TMF637, TMF638, TMF640 |
| Generated date | 2026-06-17 |
| Phase/task signature | 6 phases / P01=14, P02=3, P03=5, P04=3, P05=3, P06=7 |

Phase count decision: 6 phases are evidence-derived from the current app-repo state, P01 runtime bootstrap requirements, and 8 build-ready feature files grouped by lifecycle, UI/API/data/event ownership, integration risk, and release gates.

Repeated skeleton audit: Evidence-derived and accepted for this app. Even when another app shares a phase/task-count signature, this discovery file cites this app's feature files, phase files, current repo state, and split/merge decisions; regenerate and split or merge phases if those inputs change.

## Input Evidence Inventory

| Evidence | Link | Status |
| --- | --- | --- |
| App implementation usage | [../implementation-file-usage.md](../implementation-file-usage.md) | Present |
| App README | [../README.md](../README.md) | Present |
| Modules and features | [../modules-and-features.md](../modules-and-features.md) | Present |
| Personas and journeys | [../personas-and-user-journeys.md](../personas-and-user-journeys.md) | Present |
| Suite data model | [../../data-model.md](../../data-model.md) | Present |
| Suite tech/UI guidance | [../../tech-and-ui-guidance.md](../../tech-and-ui-guidance.md) | Present |
| Suite implementation guide | [../../implementation-file-usage-guide.md](../../implementation-file-usage-guide.md) | Present |
| Repository strategy | [../../../../repository-strategy.md](../../../../repository-strategy.md) | Present |
| Feature: Collections Strategy | [../features/collections-strategy.md](../features/collections-strategy.md) | Present |
| Feature: Credit Risk And Eligibility | [../features/credit-risk-and-eligibility.md](../features/credit-risk-and-eligibility.md) | Present |
| Feature: Deposit Credit Limit And Hardship Lifecycle | [../features/deposit-credit-limit-and-hardship-lifecycle.md](../features/deposit-credit-limit-and-hardship-lifecycle.md) | Present |
| Feature: Dispute And Recovery | [../features/dispute-and-recovery.md](../features/dispute-and-recovery.md) | Present |
| Feature: Fraud Detection And Case Management | [../features/fraud-detection-and-case-management.md](../features/fraud-detection-and-case-management.md) | Present |
| Feature: Fraud Pattern Library And KYC Handoff | [../features/fraud-pattern-library-and-kyc-handoff.md](../features/fraud-pattern-library-and-kyc-handoff.md) | Present |
| Feature: Legal Recovery And Regulatory Fraud Evidence | [../features/legal-recovery-and-regulatory-fraud-evidence.md](../features/legal-recovery-and-regulatory-fraud-evidence.md) | Present |
| Feature: Service Restriction And Reconnection | [../features/service-restriction-and-reconnection.md](../features/service-restriction-and-reconnection.md) | Present |

## App Repository Current State Inventory

| Marker | Value |
| --- | --- |
| Repo exists | Yes |
| Runnable frontend: | No |
| Runnable backend: | No |
| App-specific migrations: | Yes |
| OpenAPI contract | Yes |
| Event contracts | Yes |
| Deployment skeleton | Yes |
| CI workflow | No |
| Current implementation conclusion: | Keep the zero-to-one foundation explicit until runnable frontend, backend, migrations, contracts, CI, deployment, and proof-slice evidence are all present in `ts-bss-credit-fraud-collections`. |

## Feature/Module Cluster Analysis

| Feature | Feature ID | Source detail carried into tasks | Implementing task IDs | Phase |
| --- | --- | --- | --- | --- |
| [Collections Strategy](../features/collections-strategy.md) | F-credit-fraud-collections-001 |  | DT-02-credit-fraud-collections-P05-T001, DT-02-credit-fraud-collections-P05-T002, DT-02-credit-fraud-collections-P05-T003 | P05 - Collections Strategy And Recovery Execution |
| [Credit Risk And Eligibility](../features/credit-risk-and-eligibility.md) | F-credit-fraud-collections-001 |  | DT-02-credit-fraud-collections-P02-T001, DT-02-credit-fraud-collections-P02-T002, DT-02-credit-fraud-collections-P02-T003 | P02 - Customer Credit Risk Profile And Eligibility Decisions |
| [Deposit Credit Limit And Hardship Lifecycle](../features/deposit-credit-limit-and-hardship-lifecycle.md) | F-credit-fraud-collections-001 |  | DT-02-credit-fraud-collections-P04-T001, DT-02-credit-fraud-collections-P04-T002, DT-02-credit-fraud-collections-P04-T003 | P04 - Deposit Credit Limit And Hardship Lifecycle |
| [Dispute And Recovery](../features/dispute-and-recovery.md) | F-credit-fraud-collections-001 |  | DT-02-credit-fraud-collections-P06-T001, DT-02-credit-fraud-collections-P06-T002, DT-02-credit-fraud-collections-P06-T007 | P06 - Dispute Service Restriction Reconnection And Legal Recovery |
| [Fraud Detection And Case Management](../features/fraud-detection-and-case-management.md) | F-credit-fraud-collections-001 |  | DT-02-credit-fraud-collections-P03-T001, DT-02-credit-fraud-collections-P03-T002, DT-02-credit-fraud-collections-P03-T005 | P03 - Fraud Detection Case Management And Kyc Pattern Library |
| [Fraud Pattern Library And KYC Handoff](../features/fraud-pattern-library-and-kyc-handoff.md) | F-credit-fraud-collections-001 |  | DT-02-credit-fraud-collections-P03-T003, DT-02-credit-fraud-collections-P03-T004, DT-02-credit-fraud-collections-P03-T005 | P03 - Fraud Detection Case Management And Kyc Pattern Library |
| [Legal Recovery And Regulatory Fraud Evidence](../features/legal-recovery-and-regulatory-fraud-evidence.md) | F-credit-fraud-collections-001 |  | DT-02-credit-fraud-collections-P06-T005, DT-02-credit-fraud-collections-P06-T006, DT-02-credit-fraud-collections-P06-T007 | P06 - Dispute Service Restriction Reconnection And Legal Recovery |
| [Service Restriction And Reconnection](../features/service-restriction-and-reconnection.md) | F-credit-fraud-collections-001 |  | DT-02-credit-fraud-collections-P06-T003, DT-02-credit-fraud-collections-P06-T004, DT-02-credit-fraud-collections-P06-T007 | P06 - Dispute Service Restriction Reconnection And Legal Recovery |

## Phase Decision Matrix

| Phase file | Task count | Evidence basis | Exit gate |
| --- | --- | --- | --- |
| [P01-from-scratch-app-foundation-and-delivery-runtime.md](P01-from-scratch-app-foundation-and-delivery-runtime.md) | 14 | The planning pack and local repo inspection do not prove a complete runnable implementation for `ts-bss-credit-fraud-collections`; this from-scratch foundation phase creates the app-root runtime, governance, contracts, data, CI, deployment, observability, and proof slice before feature delivery. | A clean checkout of `ts-bss-credit-fraud-collections` can run Angular and Spring Boot, apply `credit_fraud_collections` migrations, validate contracts/events, run Docker Compose and Helm checks, and prove one UI/API/data/event slice. |
| [P02-customer-credit-risk-profile-and-eligibility-decisions.md](P02-customer-credit-risk-profile-and-eligibility-decisions.md) | 3 | Build the Credit Risk And Eligibility capability cluster for Credit, Fraud, And Collections, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Credit, Fraud, And Collections can execute the Credit Risk And Eligibility workflows through UI, API, `credit_fraud_collections` persistence, outbox events, audit evidence, and release tests. |
| [P03-fraud-detection-case-management-and-kyc-pattern-library.md](P03-fraud-detection-case-management-and-kyc-pattern-library.md) | 5 | Build the Fraud Detection And Case Management, Fraud Pattern Library And KYC Handoff capability cluster for Credit, Fraud, And Collections, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Credit, Fraud, And Collections can execute the Fraud Detection And Case Management, Fraud Pattern Library And KYC Handoff workflows through UI, API, `credit_fraud_collections` persistence, outbox events, audit evidence, and release tests. |
| [P04-deposit-credit-limit-and-hardship-lifecycle.md](P04-deposit-credit-limit-and-hardship-lifecycle.md) | 3 | Build the Deposit Credit Limit And Hardship Lifecycle capability cluster for Credit, Fraud, And Collections, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Credit, Fraud, And Collections can execute the Deposit Credit Limit And Hardship Lifecycle workflows through UI, API, `credit_fraud_collections` persistence, outbox events, audit evidence, and release tests. |
| [P05-collections-strategy-and-recovery-execution.md](P05-collections-strategy-and-recovery-execution.md) | 3 | Build the Collections Strategy capability cluster for Credit, Fraud, And Collections, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Credit, Fraud, And Collections can execute the Collections Strategy workflows through UI, API, `credit_fraud_collections` persistence, outbox events, audit evidence, and release tests. |
| [P06-dispute-service-restriction-reconnection-and-legal-recovery.md](P06-dispute-service-restriction-reconnection-and-legal-recovery.md) | 7 | Build the Dispute And Recovery, Service Restriction And Reconnection, Legal Recovery And Regulatory Fraud Evidence capability cluster for Credit, Fraud, And Collections, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Credit, Fraud, And Collections can execute the Dispute And Recovery, Service Restriction And Reconnection, Legal Recovery And Regulatory Fraud Evidence workflows through UI, API, `credit_fraud_collections` persistence, outbox events, audit evidence, and release tests. |

## Split/Merge Decisions

- P01 remains the app-runtime foundation because the local repo inspection does not prove a complete runnable implementation for `ts-bss-credit-fraud-collections`.
- Feature phases are grouped from source `features/*.md` files by lifecycle ownership, UI workbench/API/data/event coupling, security/privacy controls, observability, and release-test needs.
- Every feature file appears in task `Source evidence`, the tracker coverage matrix, and this discovery artifact; tracker-only feature references are not accepted as coverage.
- Generic phase names from older task packs are retired by this refresh and replaced with feature-derived phase names.

## Validator and Regeneration Notes

- Run `python3 telcosuite-skills/skills/tmf-dev-task-planner/scripts/validate_dev_tasks.py --root ts-planning/planning/suite-details/02-bss-commercial/credit-fraud-collections --strict` after refresh.
- Re-run the mirror driver after validation so `ts-bss-credit-fraud-collections/dev-tasks/` remains byte-identical to the planning source.
- If a source feature changes, refresh this app pack and verify phase count, feature coverage, task detail quality, and mirror parity again.

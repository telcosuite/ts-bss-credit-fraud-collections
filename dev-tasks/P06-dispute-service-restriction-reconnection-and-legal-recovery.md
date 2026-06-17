# Credit, Fraud, And Collections P06 - Dispute Service Restriction Reconnection And Legal Recovery Development Tasks

Suite: BSS Commercial

App: Credit, Fraud, And Collections

App slug: `credit-fraud-collections`

Implementation repository: `ts-bss-credit-fraud-collections`

Phase: P06 - Dispute Service Restriction Reconnection And Legal Recovery

Phase file: `P06-dispute-service-restriction-reconnection-and-legal-recovery.md`

Phase rationale: Build the Dispute And Recovery, Service Restriction And Reconnection, Legal Recovery And Regulatory Fraud Evidence capability cluster for Credit, Fraud, And Collections, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work.

Phase exit gate: Credit, Fraud, And Collections can execute the Dispute And Recovery, Service Restriction And Reconnection, Legal Recovery And Regulatory Fraud Evidence workflows through UI, API, `credit_fraud_collections` persistence, outbox events, audit evidence, and release tests.

Out of scope for this phase: Runtime bootstrap is in P01; unrelated feature clusters and post-launch operations remain in their own phases.

Source tracker: [development-task-tracker.md](development-task-tracker.md)

Repository strategy: [TelcoSuite Repository Strategy](../../../../repository-strategy.md)

## Phase Coverage

- [Dispute And Recovery](../features/dispute-and-recovery.md)
- [Service Restriction And Reconnection](../features/service-restriction-and-reconnection.md)
- [Legal Recovery And Regulatory Fraud Evidence](../features/legal-recovery-and-regulatory-fraud-evidence.md)

## Phase Tasks

### DT-02-credit-fraud-collections-P06-T001: Build Dispute And Recovery API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P06 - Dispute Service Restriction Reconnection And Legal Recovery |
| Priority | P0 |
| Source evidence | [Dispute And Recovery](../features/dispute-and-recovery.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../credit-fraud-collections.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Dispute And Recovery |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/bsscommercial/creditfraudcollections/DisputeAndRecoveryController.java`, `credit_fraud_collections.dispute_and_recovery`, `contracts/events/DisputeAndRecoveryStateChangedEvent.json`, and `/api/02-bss-commercial/credit-fraud-collections/v1/dispute-and-recovery` |
| Dependencies | DT-02-credit-fraud-collections-P01-T013 |
| Outputs | `DisputeAndRecoveryController`, `DisputeAndRecoveryService`, `credit_fraud_collections.dispute_and_recovery` migration, `DisputeAndRecoveryStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/02-bss-commercial/credit-fraud-collections/v1/dispute-and-recovery` using TMF621, TMF622, TMF629, TMF637, TMF638, TMF640, TMF644, TMF666, TMF676, TMF677, TMF678, TMF679, TMF681, TMF696, TMF720, TMF735, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Dispute And Recovery` state in `credit_fraud_collections.dispute_and_recovery` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `DisputeAndRecoveryStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: create or update, validate, close.
- Carry source details into code and tests for personas authorized operator and objects dispute and recovery; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/02-bss-commercial/credit-fraud-collections/v1/dispute-and-recovery`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `credit_fraud_collections.dispute_and_recovery.id`, and appends `DisputeAndRecoveryStateChangedEvent` to `credit_fraud_collections.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/02-bss-commercial/credit-fraud-collections/v1/dispute-and-recovery/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Dispute And Recovery` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `credit_fraud_collections.dispute_and_recovery` is required.

#### Definition Of Done

- `DisputeAndRecoveryController`, service, repository, DTOs, validation, error model, and migration for `credit_fraud_collections.dispute_and_recovery` are committed under `ts-bss-credit-fraud-collections`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/02-bss-commercial/credit-fraud-collections/v1/dispute-and-recovery`, `credit_fraud_collections.dispute_and_recovery`, and `DisputeAndRecoveryStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/02-bss-commercial/credit-fraud-collections/v1/dispute-and-recovery` return `403` and write a denial audit row instead of exposing `Dispute And Recovery` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `credit_fraud_collections.dispute_and_recovery` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `DisputeAndRecoveryStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Dispute And Recovery` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `credit_fraud_collections.dispute_and_recovery` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `DisputeAndRecoveryService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/02-bss-commercial/credit-fraud-collections/v1/dispute-and-recovery` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `credit_fraud_collections.dispute_and_recovery` columns and indexes; event replay tests validate `contracts/events/DisputeAndRecoveryStateChangedEvent.json` and `credit_fraud_collections.event_outbox` ordering.

### DT-02-credit-fraud-collections-P06-T002: Build Dispute And Recovery workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P06 - Dispute Service Restriction Reconnection And Legal Recovery |
| Priority | P1 |
| Source evidence | [Dispute And Recovery](../features/dispute-and-recovery.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../credit-fraud-collections.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Dispute And Recovery |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/dispute-and-recovery/`, `tests/e2e/dispute-and-recovery.spec.ts`, Grafana panel `dispute-and-recovery`, and `docs/operations-runbook.md#dispute-and-recovery` |
| Dependencies | DT-02-credit-fraud-collections-P06-T001 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/dispute-and-recovery/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas authorized operator.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows create or update, validate, close, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/credit-fraud-collections/dispute-and-recovery`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Dispute And Recovery` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `dispute-and-recovery` refreshes, then it shows the metric and links to `docs/operations-runbook.md#dispute-and-recovery`.

#### Definition Of Done

- `frontend/src/app/pages/dispute-and-recovery/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/dispute-and-recovery.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Dispute And Recovery` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Dispute And Recovery` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/dispute-and-recovery.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-02-credit-fraud-collections-P06-T003: Build Service Restriction And Reconnection API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P06 - Dispute Service Restriction Reconnection And Legal Recovery |
| Priority | P0 |
| Source evidence | [Service Restriction And Reconnection](../features/service-restriction-and-reconnection.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../credit-fraud-collections.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Service Restriction And Reconnection |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/bsscommercial/creditfraudcollections/ServiceRestrictionAndReconnectionController.java`, `credit_fraud_collections.service_restriction_and_reconnection`, `contracts/events/ServiceRestrictionAndReconnectionStateChangedEvent.json`, and `/api/02-bss-commercial/credit-fraud-collections/v1/service-restriction-and-reconnection` |
| Dependencies | DT-02-credit-fraud-collections-P06-T001 |
| Outputs | `ServiceRestrictionAndReconnectionController`, `ServiceRestrictionAndReconnectionService`, `credit_fraud_collections.service_restriction_and_reconnection` migration, `ServiceRestrictionAndReconnectionStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/02-bss-commercial/credit-fraud-collections/v1/service-restriction-and-reconnection` using TMF621, TMF622, TMF629, TMF637, TMF638, TMF640, TMF644, TMF666, TMF676, TMF677, TMF678, TMF679, TMF681, TMF696, TMF720, TMF735, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Service Restriction And Reconnection` state in `credit_fraud_collections.service_restriction_and_reconnection` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `ServiceRestrictionAndReconnectionStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: create or update, validate, close.
- Carry source details into code and tests for personas authorized operator and objects service restriction and reconnection; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/02-bss-commercial/credit-fraud-collections/v1/service-restriction-and-reconnection`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `credit_fraud_collections.service_restriction_and_reconnection.id`, and appends `ServiceRestrictionAndReconnectionStateChangedEvent` to `credit_fraud_collections.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/02-bss-commercial/credit-fraud-collections/v1/service-restriction-and-reconnection/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Service Restriction And Reconnection` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `credit_fraud_collections.service_restriction_and_reconnection` is required.

#### Definition Of Done

- `ServiceRestrictionAndReconnectionController`, service, repository, DTOs, validation, error model, and migration for `credit_fraud_collections.service_restriction_and_reconnection` are committed under `ts-bss-credit-fraud-collections`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/02-bss-commercial/credit-fraud-collections/v1/service-restriction-and-reconnection`, `credit_fraud_collections.service_restriction_and_reconnection`, and `ServiceRestrictionAndReconnectionStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/02-bss-commercial/credit-fraud-collections/v1/service-restriction-and-reconnection` return `403` and write a denial audit row instead of exposing `Service Restriction And Reconnection` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `credit_fraud_collections.service_restriction_and_reconnection` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `ServiceRestrictionAndReconnectionStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Service Restriction And Reconnection` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `credit_fraud_collections.service_restriction_and_reconnection` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `ServiceRestrictionAndReconnectionService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/02-bss-commercial/credit-fraud-collections/v1/service-restriction-and-reconnection` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `credit_fraud_collections.service_restriction_and_reconnection` columns and indexes; event replay tests validate `contracts/events/ServiceRestrictionAndReconnectionStateChangedEvent.json` and `credit_fraud_collections.event_outbox` ordering.

### DT-02-credit-fraud-collections-P06-T004: Build Service Restriction And Reconnection workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P06 - Dispute Service Restriction Reconnection And Legal Recovery |
| Priority | P1 |
| Source evidence | [Service Restriction And Reconnection](../features/service-restriction-and-reconnection.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../credit-fraud-collections.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Service Restriction And Reconnection |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/service-restriction-and-reconnection/`, `tests/e2e/service-restriction-and-reconnection.spec.ts`, Grafana panel `service-restriction-and-reconnection`, and `docs/operations-runbook.md#service-restriction-and-reconnection` |
| Dependencies | DT-02-credit-fraud-collections-P06-T003 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/service-restriction-and-reconnection/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas authorized operator.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows create or update, validate, close, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/credit-fraud-collections/service-restriction-and-reconnection`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Service Restriction And Reconnection` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `service-restriction-and-reconnection` refreshes, then it shows the metric and links to `docs/operations-runbook.md#service-restriction-and-reconnection`.

#### Definition Of Done

- `frontend/src/app/pages/service-restriction-and-reconnection/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/service-restriction-and-reconnection.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Service Restriction And Reconnection` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Service Restriction And Reconnection` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/service-restriction-and-reconnection.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-02-credit-fraud-collections-P06-T005: Build Legal Recovery And Regulatory Fraud Evidence API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P06 - Dispute Service Restriction Reconnection And Legal Recovery |
| Priority | P0 |
| Source evidence | [Legal Recovery And Regulatory Fraud Evidence](../features/legal-recovery-and-regulatory-fraud-evidence.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../credit-fraud-collections.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Legal Recovery And Regulatory Fraud Evidence |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/bsscommercial/creditfraudcollections/LegalRecoveryAndRegulatoryFraudEvidenceController.java`, `credit_fraud_collections.legal_recovery_and_regulatory_fraud_evidence`, `contracts/events/LegalRecoveryAndRegulatoryFraudEvidenceStateChangedEvent.json`, and `/api/02-bss-commercial/credit-fraud-collections/v1/legal-recovery-and-regulatory-fraud-evidence` |
| Dependencies | DT-02-credit-fraud-collections-P06-T003 |
| Outputs | `LegalRecoveryAndRegulatoryFraudEvidenceController`, `LegalRecoveryAndRegulatoryFraudEvidenceService`, `credit_fraud_collections.legal_recovery_and_regulatory_fraud_evidence` migration, `LegalRecoveryAndRegulatoryFraudEvidenceStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/02-bss-commercial/credit-fraud-collections/v1/legal-recovery-and-regulatory-fraud-evidence` using TMF621, TMF622, TMF629, TMF637, TMF638, TMF640, TMF644, TMF666, TMF667, TMF676, TMF677, TMF678, TMF679, TMF681, TMF696, TMF720, TMF735, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Legal Recovery And Regulatory Fraud Evidence` state in `credit_fraud_collections.legal_recovery_and_regulatory_fraud_evidence` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `LegalRecoveryAndRegulatoryFraudEvidenceStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: create or update, validate, close.
- Carry source details into code and tests for personas authorized operator and objects legal recovery and regulatory fraud evidence; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/02-bss-commercial/credit-fraud-collections/v1/legal-recovery-and-regulatory-fraud-evidence`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `credit_fraud_collections.legal_recovery_and_regulatory_fraud_evidence.id`, and appends `LegalRecoveryAndRegulatoryFraudEvidenceStateChangedEvent` to `credit_fraud_collections.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/02-bss-commercial/credit-fraud-collections/v1/legal-recovery-and-regulatory-fraud-evidence/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Legal Recovery And Regulatory Fraud Evidence` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `credit_fraud_collections.legal_recovery_and_regulatory_fraud_evidence` is required.

#### Definition Of Done

- `LegalRecoveryAndRegulatoryFraudEvidenceController`, service, repository, DTOs, validation, error model, and migration for `credit_fraud_collections.legal_recovery_and_regulatory_fraud_evidence` are committed under `ts-bss-credit-fraud-collections`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/02-bss-commercial/credit-fraud-collections/v1/legal-recovery-and-regulatory-fraud-evidence`, `credit_fraud_collections.legal_recovery_and_regulatory_fraud_evidence`, and `LegalRecoveryAndRegulatoryFraudEvidenceStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/02-bss-commercial/credit-fraud-collections/v1/legal-recovery-and-regulatory-fraud-evidence` return `403` and write a denial audit row instead of exposing `Legal Recovery And Regulatory Fraud Evidence` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `credit_fraud_collections.legal_recovery_and_regulatory_fraud_evidence` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `LegalRecoveryAndRegulatoryFraudEvidenceStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Legal Recovery And Regulatory Fraud Evidence` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `credit_fraud_collections.legal_recovery_and_regulatory_fraud_evidence` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `LegalRecoveryAndRegulatoryFraudEvidenceService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/02-bss-commercial/credit-fraud-collections/v1/legal-recovery-and-regulatory-fraud-evidence` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `credit_fraud_collections.legal_recovery_and_regulatory_fraud_evidence` columns and indexes; event replay tests validate `contracts/events/LegalRecoveryAndRegulatoryFraudEvidenceStateChangedEvent.json` and `credit_fraud_collections.event_outbox` ordering.

### DT-02-credit-fraud-collections-P06-T006: Build Legal Recovery And Regulatory Fraud Evidence workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P06 - Dispute Service Restriction Reconnection And Legal Recovery |
| Priority | P1 |
| Source evidence | [Legal Recovery And Regulatory Fraud Evidence](../features/legal-recovery-and-regulatory-fraud-evidence.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../credit-fraud-collections.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Legal Recovery And Regulatory Fraud Evidence |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/legal-recovery-and-regulatory-fraud-evidence/`, `tests/e2e/legal-recovery-and-regulatory-fraud-evidence.spec.ts`, Grafana panel `legal-recovery-and-regulatory-fraud-evidence`, and `docs/operations-runbook.md#legal-recovery-and-regulatory-fraud-evidence` |
| Dependencies | DT-02-credit-fraud-collections-P06-T005 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/legal-recovery-and-regulatory-fraud-evidence/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas authorized operator.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows create or update, validate, close, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/credit-fraud-collections/legal-recovery-and-regulatory-fraud-evidence`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Legal Recovery And Regulatory Fraud Evidence` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `legal-recovery-and-regulatory-fraud-evidence` refreshes, then it shows the metric and links to `docs/operations-runbook.md#legal-recovery-and-regulatory-fraud-evidence`.

#### Definition Of Done

- `frontend/src/app/pages/legal-recovery-and-regulatory-fraud-evidence/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/legal-recovery-and-regulatory-fraud-evidence.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Legal Recovery And Regulatory Fraud Evidence` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Legal Recovery And Regulatory Fraud Evidence` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/legal-recovery-and-regulatory-fraud-evidence.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-02-credit-fraud-collections-P06-T007: Prove Dispute Service Restriction Reconnection And Legal Recovery release gate, replay, and handoff evidence

| Field | Value |
| --- | --- |
| Phase | P06 - Dispute Service Restriction Reconnection And Legal Recovery |
| Priority | P1 |
| Source evidence | [Dispute And Recovery](../features/dispute-and-recovery.md), [Service Restriction And Reconnection](../features/service-restriction-and-reconnection.md), [Legal Recovery And Regulatory Fraud Evidence](../features/legal-recovery-and-regulatory-fraud-evidence.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../credit-fraud-collections.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Dispute Service Restriction Reconnection And Legal Recovery |
| Build area | Test/Ops/Release/Event |
| Target artifact | `tests/release/dispute-service-restriction-reconnection-and-legal-recovery.spec.ts`, `docs/release-notes/dispute-service-restriction-reconnection-and-legal-recovery.md`, Grafana dashboard `dispute-service-restriction-reconnection-and-legal-recovery`, and replay fixtures |
| Dependencies | DT-02-credit-fraud-collections-P06-T002, DT-02-credit-fraud-collections-P06-T004, DT-02-credit-fraud-collections-P06-T006 |
| Outputs | Release-gate test, replay/reconciliation evidence, accessibility/security/performance reports, dashboard/runbook links, support handoff notes |
| Missing evidence | No |

#### Implementation Notes

- Create a release-gate checklist for `dispute-service-restriction-reconnection-and-legal-recovery` covering Dispute And Recovery, Service Restriction And Reconnection, Legal Recovery And Regulatory Fraud Evidence, with happy path, assisted path, negative path, edge cases, event replay, data reconciliation, security, accessibility, performance, and support evidence.
- Record producer and consumer acknowledgements for phase events, reconcile `credit_fraud_collections.event_outbox`, and link replay fixtures and correlation IDs.
- Update `docs/operations-runbook.md`, `docs/release-notes/dispute-service-restriction-reconnection-and-legal-recovery.md`, and `development-task-tracker.md` with release evidence and unresolved blockers.

#### Acceptance Criteria

1. Given all tasks in `P06-dispute-service-restriction-reconnection-and-legal-recovery.md` are complete, when `tests/release/dispute-service-restriction-reconnection-and-legal-recovery.spec.ts` runs, then it returns exit code `0` and links evidence for UI, API, data, event, security, ops, and test gates.
2. Given a consumer rejects an event from `dispute-service-restriction-reconnection-and-legal-recovery`, when replay is triggered, then the replay fixture preserves `$.correlationId`, `$.eventId`, and consumer acknowledgement state.
3. Given release notes are generated, when support reviews `docs/release-notes/dispute-service-restriction-reconnection-and-legal-recovery.md`, then open blockers, rollback steps, runbook links, and ownership contacts are present.

#### Definition Of Done

- `tests/release/dispute-service-restriction-reconnection-and-legal-recovery.spec.ts`, replay fixtures, dashboard/runbook links, and release notes are committed.
- Accessibility, security, contract, migration, event replay, performance, and operational-readiness evidence is linked from the tracker.
- Open blockers have owner, due date, target increment, and rollback or removal criteria.

#### Negative Scenarios

- Do not mark the phase Done if event replay, reconciliation, accessibility, security, or downstream acknowledgement evidence is missing.
- Do not release `dispute-service-restriction-reconnection-and-legal-recovery` with unresolved cross-app writes, direct schema coupling, or stale source authority assumptions.
- Do not suppress failed release gates; record failures with owner, due date, and target increment.

#### Edge Cases

- Coordinated release gates may require downstream app windows; record scheduling, owner, and fallback route in release notes.
- Historical backfill, replay, bulk update, or migration repair runs must include preview, partial failure report, and rollback evidence.
- High-volume launch periods require dashboard thresholds, alert owners, queue back-pressure, and support escalation paths.

#### Test Expectations

- `tests/release/dispute-service-restriction-reconnection-and-legal-recovery.spec.ts`, `mvn test`, OpenAPI/event replay tests, Flyway checks, Playwright/Cypress E2E, accessibility, security, and k6/performance gates pass.
- `docker compose config`, clean-checkout smoke, `helm lint`, Kubernetes dry-run, dashboard JSON validation, and runbook link checks pass.
- Tracker evidence links command output, PRs, screenshots, replay payloads, dashboards, release notes, and support handoff notes.

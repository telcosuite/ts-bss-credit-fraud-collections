# Credit, Fraud, And Collections P05 - Collections Strategy And Recovery Execution Development Tasks

Suite: BSS Commercial

App: Credit, Fraud, And Collections

App slug: `credit-fraud-collections`

Implementation repository: `ts-bss-credit-fraud-collections`

Phase: P05 - Collections Strategy And Recovery Execution

Phase file: `P05-collections-strategy-and-recovery-execution.md`

Phase rationale: Build the Collections Strategy capability cluster for Credit, Fraud, And Collections, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work.

Phase exit gate: Credit, Fraud, And Collections can execute the Collections Strategy workflows through UI, API, `credit_fraud_collections` persistence, outbox events, audit evidence, and release tests.

Out of scope for this phase: Runtime bootstrap is in P01; unrelated feature clusters and post-launch operations remain in their own phases.

Source tracker: [development-task-tracker.md](development-task-tracker.md)

Repository strategy: [TelcoSuite Repository Strategy](../../../../repository-strategy.md)

## Phase Coverage

- [Collections Strategy](../features/collections-strategy.md)

## Phase Tasks

### DT-02-credit-fraud-collections-P05-T001: Build Collections Strategy API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P05 - Collections Strategy And Recovery Execution |
| Priority | P0 |
| Source evidence | [Collections Strategy](../features/collections-strategy.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../credit-fraud-collections.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Collections Strategy |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/bsscommercial/creditfraudcollections/CollectionsStrategyController.java`, `credit_fraud_collections.collections_strategy`, `contracts/events/CollectionsStrategyStateChangedEvent.json`, and `/api/02-bss-commercial/credit-fraud-collections/v1/collections-strategy` |
| Dependencies | DT-02-credit-fraud-collections-P01-T013 |
| Outputs | `CollectionsStrategyController`, `CollectionsStrategyService`, `credit_fraud_collections.collections_strategy` migration, `CollectionsStrategyStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/02-bss-commercial/credit-fraud-collections/v1/collections-strategy` using TMF621, TMF622, TMF629, TMF637, TMF638, TMF640, TMF644, TMF666, TMF676, TMF677, TMF678, TMF679, TMF681, TMF696, TMF720, TMF735, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Collections Strategy` state in `credit_fraud_collections.collections_strategy` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `CollectionsStrategyStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: create or update, validate, close.
- Carry source details into code and tests for personas authorized operator and objects collections strategy; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/02-bss-commercial/credit-fraud-collections/v1/collections-strategy`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `credit_fraud_collections.collections_strategy.id`, and appends `CollectionsStrategyStateChangedEvent` to `credit_fraud_collections.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/02-bss-commercial/credit-fraud-collections/v1/collections-strategy/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Collections Strategy` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `credit_fraud_collections.collections_strategy` is required.

#### Definition Of Done

- `CollectionsStrategyController`, service, repository, DTOs, validation, error model, and migration for `credit_fraud_collections.collections_strategy` are committed under `ts-bss-credit-fraud-collections`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/02-bss-commercial/credit-fraud-collections/v1/collections-strategy`, `credit_fraud_collections.collections_strategy`, and `CollectionsStrategyStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/02-bss-commercial/credit-fraud-collections/v1/collections-strategy` return `403` and write a denial audit row instead of exposing `Collections Strategy` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `credit_fraud_collections.collections_strategy` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `CollectionsStrategyStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Collections Strategy` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `credit_fraud_collections.collections_strategy` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `CollectionsStrategyService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/02-bss-commercial/credit-fraud-collections/v1/collections-strategy` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `credit_fraud_collections.collections_strategy` columns and indexes; event replay tests validate `contracts/events/CollectionsStrategyStateChangedEvent.json` and `credit_fraud_collections.event_outbox` ordering.

### DT-02-credit-fraud-collections-P05-T002: Build Collections Strategy workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P05 - Collections Strategy And Recovery Execution |
| Priority | P1 |
| Source evidence | [Collections Strategy](../features/collections-strategy.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../credit-fraud-collections.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Collections Strategy |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/collections-strategy/`, `tests/e2e/collections-strategy.spec.ts`, Grafana panel `collections-strategy`, and `docs/operations-runbook.md#collections-strategy` |
| Dependencies | DT-02-credit-fraud-collections-P05-T001 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/collections-strategy/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas authorized operator.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows create or update, validate, close, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/credit-fraud-collections/collections-strategy`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Collections Strategy` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `collections-strategy` refreshes, then it shows the metric and links to `docs/operations-runbook.md#collections-strategy`.

#### Definition Of Done

- `frontend/src/app/pages/collections-strategy/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/collections-strategy.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Collections Strategy` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Collections Strategy` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/collections-strategy.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-02-credit-fraud-collections-P05-T003: Prove Collections Strategy And Recovery Execution release gate, replay, and handoff evidence

| Field | Value |
| --- | --- |
| Phase | P05 - Collections Strategy And Recovery Execution |
| Priority | P1 |
| Source evidence | [Collections Strategy](../features/collections-strategy.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../credit-fraud-collections.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Collections Strategy And Recovery Execution |
| Build area | Test/Ops/Release/Event |
| Target artifact | `tests/release/collections-strategy-and-recovery-execution.spec.ts`, `docs/release-notes/collections-strategy-and-recovery-execution.md`, Grafana dashboard `collections-strategy-and-recovery-execution`, and replay fixtures |
| Dependencies | DT-02-credit-fraud-collections-P05-T002 |
| Outputs | Release-gate test, replay/reconciliation evidence, accessibility/security/performance reports, dashboard/runbook links, support handoff notes |
| Missing evidence | No |

#### Implementation Notes

- Create a release-gate checklist for `collections-strategy-and-recovery-execution` covering Collections Strategy, with happy path, assisted path, negative path, edge cases, event replay, data reconciliation, security, accessibility, performance, and support evidence.
- Record producer and consumer acknowledgements for phase events, reconcile `credit_fraud_collections.event_outbox`, and link replay fixtures and correlation IDs.
- Update `docs/operations-runbook.md`, `docs/release-notes/collections-strategy-and-recovery-execution.md`, and `development-task-tracker.md` with release evidence and unresolved blockers.

#### Acceptance Criteria

1. Given all tasks in `P05-collections-strategy-and-recovery-execution.md` are complete, when `tests/release/collections-strategy-and-recovery-execution.spec.ts` runs, then it returns exit code `0` and links evidence for UI, API, data, event, security, ops, and test gates.
2. Given a consumer rejects an event from `collections-strategy-and-recovery-execution`, when replay is triggered, then the replay fixture preserves `$.correlationId`, `$.eventId`, and consumer acknowledgement state.
3. Given release notes are generated, when support reviews `docs/release-notes/collections-strategy-and-recovery-execution.md`, then open blockers, rollback steps, runbook links, and ownership contacts are present.

#### Definition Of Done

- `tests/release/collections-strategy-and-recovery-execution.spec.ts`, replay fixtures, dashboard/runbook links, and release notes are committed.
- Accessibility, security, contract, migration, event replay, performance, and operational-readiness evidence is linked from the tracker.
- Open blockers have owner, due date, target increment, and rollback or removal criteria.

#### Negative Scenarios

- Do not mark the phase Done if event replay, reconciliation, accessibility, security, or downstream acknowledgement evidence is missing.
- Do not release `collections-strategy-and-recovery-execution` with unresolved cross-app writes, direct schema coupling, or stale source authority assumptions.
- Do not suppress failed release gates; record failures with owner, due date, and target increment.

#### Edge Cases

- Coordinated release gates may require downstream app windows; record scheduling, owner, and fallback route in release notes.
- Historical backfill, replay, bulk update, or migration repair runs must include preview, partial failure report, and rollback evidence.
- High-volume launch periods require dashboard thresholds, alert owners, queue back-pressure, and support escalation paths.

#### Test Expectations

- `tests/release/collections-strategy-and-recovery-execution.spec.ts`, `mvn test`, OpenAPI/event replay tests, Flyway checks, Playwright/Cypress E2E, accessibility, security, and k6/performance gates pass.
- `docker compose config`, clean-checkout smoke, `helm lint`, Kubernetes dry-run, dashboard JSON validation, and runbook link checks pass.
- Tracker evidence links command output, PRs, screenshots, replay payloads, dashboards, release notes, and support handoff notes.

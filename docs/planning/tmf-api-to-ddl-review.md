# Credit, Fraud, And Collections TMF API To DDL Review

Reviewed: 2026-06-14

Status: Complete for baseline app implementation. Endpoint-specific contract tests and final story-level field promotion still happen during build.

## Scope

This review covers `credit_fraud_collections` in suite database `ts_bss_commercial`. It uses the local TMF Open API reference set, the suite data model, the API-to-DDL traceability matrix, and the V001 starter DDL.

The review confirms that the app can move into implementation with a V002 typed DDL baseline while preserving full TMF payload compatibility through validated `tmf_payload`, typed common TMF columns, and normalized support tables.

## TMF API Baseline Selection

| TMF API | Local baseline spec | Resources/path roots reviewed | V001 table groups |
| --- | --- | --- | --- |
| TMF629 | `references/tmforum-open-apis/openapi-specs/TMF629_CustomerManagement/TMF629-Customer_Management-v5.0.1.oas.yaml` | `customer` | customer; segment and customer-impact snapshots |
| TMF666 | `references/tmforum-open-apis/openapi-specs/TMF666_AccountManagement/TMF666-Account_Management-v5.0.0.oas.yaml` | `billFormat`, `billPresentationMedia`, `billingAccount`, `billingCycleSpecification`, `financialAccount`, `partyAccount`, `settlementAccount` | customer_account_hierarchy; billing_account_operation references |
| TMF679 | `references/tmforum-open-apis/openapi-specs/TMF679_ProductOfferingQualification/TMF679-Product_Offering_Qualification-v5.0.0.oas.yaml` | `checkProductOfferingQualification`, `queryProductOfferingQualification` | offering_qualification; serviceability_decision references |
| TMF696 | `references/tmforum-open-apis/openapi-specs/TMF696_RiskManagement/TMF696_Risk_Management_API_v4.0.0_swagger.json` | `partyRoleProductOfferingRiskAssessment`, `partyRoleRiskAssessment`, `productOfferingRiskAssessment`, `productOrderRiskAssessment`, `shoppingCartRiskAssessment` | rule_definition; decision_definition; credit_decision; risk_exposure; compliance_control |
| TMF720 | `references/tmforum-open-apis/openapi-specs/TMF720_DigitalIdentity/TMF720_Digital_Identity_Management_API_v4.0.0_swagger.json` | `digitalIdentity` | platform_user; customer_identity_link; developer_organization; developer_application |
| TMF622 | `references/tmforum-open-apis/openapi-specs/TMF622_ProductOrder/TMF622-ProductOrdering-v5.0.0.oas.yaml` | `cancelProductOrder`, `productOrder` | product_order; product_order_item; order_decomposition_plan; customer_draft_action references |
| TMF676 | `references/tmforum-open-apis/openapi-specs/TMF676_PaymentManagement/TMF676_Payment_Management_API_v4.0.0_swagger.json` | `payment`, `refund` | payment; payment_allocation; billing_adjustment references |
| TMF677 | `references/tmforum-open-apis/openapi-specs/TMF677_UsageConsumption/TMF677-Usage_Consumption-v5.1.0.oas.yaml` | `queryUsageConsumption`, `usageConsumptionReport` | consumption_summary; demand_signal_snapshot references |
| TMF735 | `references/tmforum-open-apis/openapi-specs/TMF735_CDRTransactionManagement/TMF735-CDR_Transaction_Management-v5.0.0.oas.yaml` | `cdrTransaction` | cdr_transaction; usage_ingestion_batch; revenue_assurance_case |
| TMF621 | `references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket/TMF621-Trouble_Ticket-v5.0.1.oas.yaml` | `troubleTicket`, `troubleTicketSpecification` | trouble_ticket; service_problem; operational_incident; care_case references in BSS |
| TMF678 | `references/tmforum-open-apis/openapi-specs/TMF678_CustomerBill/TMF678-CustomerBill-v5.0.0.oas.yaml` | `appliedCustomerBillingRate`, `billCycle`, `customerBill`, `customerBillOnDemand` | customer_bill; bill_item; billing_adjustment; revenue_margin_scenario references |
| TMF681 | `references/tmforum-open-apis/openapi-specs/TMF681_Communication/TMF681_Communication_Management_API_v4.0.0_swagger.json` | `communicationMessage` | communication_record; notification_template; notification_delivery_attempt references |
| TMF644 | `references/tmforum-open-apis/openapi-specs/TMF644_Privacy/TMF644-Privacy-v5.0.0.oas.yaml` | `partyPrivacyAgreement`, `partyPrivacyProfile`, `partyPrivacyProfileSpecification` | consent; privacy_preference; retention_policy references in platform |
| TMF637 | `references/tmforum-open-apis/openapi-specs/TMF637_ProductInventory/TMF637-ProductInventory-v5.0.0.oas.yaml` | `product` | installed_product_inventory; migration_decommissioning_state |
| TMF638 | `references/tmforum-open-apis/openapi-specs/TMF638_ServiceInventory/TMF638-Service_Inventory_Management-v5.0.0.oas.yaml` | `service` | service_inventory; topology_edge; topology_node; discovered_resource_staging |
| TMF640 | `references/tmforum-open-apis/openapi-specs/TMF640_ActivationConfiguration/TMF640_Service_Activation_Management_API_v4.0.0_swagger.json` | `monitor`, `service` | activation_request; activation_response; restriction/reconnection execution references |

## Current DDL Coverage

Current starter DDL is in `database/postgres/suites/ts_bss_commercial/V001__create_app_schemas_and_starter_tables.sql` under schema `credit_fraud_collections`.

| Current table | TMF purpose | V002 decision |
| --- | --- | --- |
| `credit_fraud_collections.credit_decision` | Starter table for Credit, Fraud, And Collections; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V009__refine_credit_fraud_collections_tmf_core.sql` |
| `credit_fraud_collections.risk_exposure` | Starter table for Credit, Fraud, And Collections; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V009__refine_credit_fraud_collections_tmf_core.sql` |
| `credit_fraud_collections.fraud_case` | Starter table for Credit, Fraud, And Collections; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V009__refine_credit_fraud_collections_tmf_core.sql` |
| `credit_fraud_collections.collections_case` | Starter table for Credit, Fraud, And Collections; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V009__refine_credit_fraud_collections_tmf_core.sql` |
| `credit_fraud_collections.restriction_reconnection_decision` | Starter table for Credit, Fraud, And Collections; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V009__refine_credit_fraud_collections_tmf_core.sql` |
| `credit_fraud_collections.dispute_recovery_case` | Starter table for Credit, Fraud, And Collections; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V009__refine_credit_fraud_collections_tmf_core.sql` |
| `credit_fraud_collections.case_evidence` | Starter table for Credit, Fraud, And Collections; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V009__refine_credit_fraud_collections_tmf_core.sql` |
| `credit_fraud_collections.event_outbox` | App outbox for domain and TMF notification events. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V009__refine_credit_fraud_collections_tmf_core.sql` |

## Resource To Table Decisions

| TMF API/resource | Master or anchor table | Path coverage | Promoted field candidates | Field handling strategy |
| --- | --- | --- | --- | --- |
| TMF629 `customer` | `credit_fraud_collections.credit_decision` | `/customer`, `/customer/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF666 `billFormat` | `credit_fraud_collections.credit_decision` | `/billFormat`, `/billFormat/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF666 `billPresentationMedia` | `credit_fraud_collections.credit_decision` | `/billPresentationMedia`, `/billPresentationMedia/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF666 `billingAccount` | `credit_fraud_collections.credit_decision` | `/billingAccount`, `/billingAccount/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF666 `billingCycleSpecification` | `credit_fraud_collections.credit_decision` | `/billingCycleSpecification`, `/billingCycleSpecification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF666 `financialAccount` | `credit_fraud_collections.credit_decision` | `/financialAccount`, `/financialAccount/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF666 `partyAccount` | `credit_fraud_collections.credit_decision` | `/partyAccount`, `/partyAccount/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF666 `settlementAccount` | `credit_fraud_collections.credit_decision` | `/settlementAccount`, `/settlementAccount/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF679 `checkProductOfferingQualification` | `credit_fraud_collections.credit_decision` | `/checkProductOfferingQualification`, `/checkProductOfferingQualification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF679 `queryProductOfferingQualification` | `credit_fraud_collections.credit_decision` | `/queryProductOfferingQualification`, `/queryProductOfferingQualification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF696 `partyRoleProductOfferingRiskAssessment` | `credit_fraud_collections.risk_exposure` | `/partyRoleProductOfferingRiskAssessment`, `/partyRoleProductOfferingRiskAssessment/{id}` | `id`, `href`, `status`, `characteristic`, `partyRole`, `place`, `productOffering`, `riskAssessmentResult` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF696 `partyRoleRiskAssessment` | `credit_fraud_collections.risk_exposure` | `/partyRoleRiskAssessment`, `/partyRoleRiskAssessment/{id}` | `id`, `href`, `status`, `characteristic`, `place`, `riskAssessmentResult`, `@baseType`, `@schemaLocation` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF696 `productOfferingRiskAssessment` | `credit_fraud_collections.risk_exposure` | `/productOfferingRiskAssessment`, `/productOfferingRiskAssessment/{id}` | `id`, `href`, `status`, `characteristic`, `partyRole`, `place`, `productOffering`, `riskAssessmentResult` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF696 `productOrderRiskAssessment` | `credit_fraud_collections.risk_exposure` | `/productOrderRiskAssessment`, `/productOrderRiskAssessment/{id}` | `id`, `href`, `status`, `characteristic`, `place`, `productOrder`, `riskAssessmentResult`, `@baseType` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF696 `shoppingCartRiskAssessment` | `credit_fraud_collections.risk_exposure` | `/shoppingCartRiskAssessment`, `/shoppingCartRiskAssessment/{id}` | `id`, `href`, `status`, `characteristic`, `place`, `riskAssessmentResult`, `shoppingCart`, `@baseType` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF720 `digitalIdentity` | `credit_fraud_collections.credit_decision` | `/digitalIdentity`, `/digitalIdentity/{id}` | `id`, `href`, `creationDate`, `lastUpdate`, `nickname`, `status`, `attachment`, `contactMedium` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF622 `cancelProductOrder` | `credit_fraud_collections.credit_decision` | `/cancelProductOrder`, `/cancelProductOrder/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF622 `productOrder` | `credit_fraud_collections.credit_decision` | `/productOrder`, `/productOrder/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF676 `payment` | `credit_fraud_collections.credit_decision` | `/payment`, `/payment/{id}` | `id`, `href`, `authorizationCode`, `correlatorId`, `description`, `name`, `paymentDate`, `status` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF676 `refund` | `credit_fraud_collections.credit_decision` | `/refund`, `/refund/{id}` | `id`, `href`, `authorizationCode`, `correlatorId`, `description`, `name`, `refundDate`, `status` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF677 `queryUsageConsumption` | `credit_fraud_collections.credit_decision` | `/queryUsageConsumption`, `/queryUsageConsumption/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF677 `usageConsumptionReport` | `credit_fraud_collections.credit_decision` | `/usageConsumptionReport`, `/usageConsumptionReport/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF735 `cdrTransaction` | `credit_fraud_collections.credit_decision` | `/cdrTransaction`, `/cdrTransaction/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF621 `troubleTicket` | `credit_fraud_collections.credit_decision` | `/troubleTicket`, `/troubleTicket/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF621 `troubleTicketSpecification` | `credit_fraud_collections.credit_decision` | `/troubleTicketSpecification`, `/troubleTicketSpecification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF678 `appliedCustomerBillingRate` | `credit_fraud_collections.credit_decision` | `/appliedCustomerBillingRate`, `/appliedCustomerBillingRate/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF678 `billCycle` | `credit_fraud_collections.credit_decision` | `/billCycle`, `/billCycle/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF678 `customerBill` | `credit_fraud_collections.credit_decision` | `/customerBill`, `/customerBill/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF678 `customerBillOnDemand` | `credit_fraud_collections.credit_decision` | `/customerBillOnDemand`, `/customerBillOnDemand/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF681 `communicationMessage` | `credit_fraud_collections.credit_decision` | `/communicationMessage`, `/communicationMessage/{id}` | `id`, `href`, `content`, `description`, `logFlag`, `messageType`, `priority`, `scheduledSendTime` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF644 `partyPrivacyAgreement` | `credit_fraud_collections.credit_decision` | `/partyPrivacyAgreement`, `/partyPrivacyAgreement/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF644 `partyPrivacyProfile` | `credit_fraud_collections.credit_decision` | `/partyPrivacyProfile`, `/partyPrivacyProfile/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF644 `partyPrivacyProfileSpecification` | `credit_fraud_collections.credit_decision` | `/partyPrivacyProfileSpecification`, `/partyPrivacyProfileSpecification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF637 `product` | `credit_fraud_collections.credit_decision` | `/product`, `/product/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF638 `service` | `credit_fraud_collections.credit_decision` | `/service`, `/service/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF640 `monitor` | `credit_fraud_collections.credit_decision` | `/monitor`, `/monitor/{id}` | `id`, `href`, `sourceHref`, `state`, `request`, `response`, `@baseType`, `@schemaLocation` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF640 `service` | `credit_fraud_collections.credit_decision` | `/service`, `/service/{id}` | `id`, `href`, `category`, `description`, `endDate`, `hasStarted`, `isBundle`, `isServiceEnabled` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |

## V002 DDL Refinement

Migration: `database/postgres/suites/ts_bss_commercial/V009__refine_credit_fraud_collections_tmf_core.sql`

The migration adds this implementation baseline for the app:

| Area | Decision |
| --- | --- |
| Common TMF fields | Add reusable typed columns such as `tmf_id`, `tmf_href`, `tmf_type`, `tmf_base_type`, `tmf_schema_location`, `tmf_referred_type`, `tmf_name`, `tmf_description`, `tmf_lifecycle_status`, `tmf_state`, dates, priority, and external ID to every V001 app table. |
| Full TMF compatibility | Keep the V001 `tmf_payload` column as the complete validated TMF resource snapshot for fields that are not yet promoted to typed columns. |
| Characteristics and references | Add normalized `tmf_characteristic`, `tmf_resource_reference`, `tmf_external_identifier`, `tmf_related_party`, `tmf_note`, `tmf_attachment`, and `tmf_relationship` support tables. |
| API/resource map | Add `tmf_api_resource_map` rows for the selected local TMF APIs and resource roots. |
| Event contracts | Add baseline event contract rows for create, update, state-change, and delete events per reviewed API resource. |
| Privacy and audit | Add table-level privacy, retention, legal-hold, residency, masking, and audit policy rows. |
| High-volume candidates | `credit_fraud_collections.event_outbox` |

## Event Contract Baseline

Events are registered in `credit_fraud_collections.event_contract` using `credit_fraud_collections.event_outbox` as the publication basis. Consumers must be added when integrations are designed; no app should directly write another app schema.

## Privacy, Retention, And Audit Baseline

| Table | Data classification | Retention class | Audit level |
| --- | --- | --- | --- |
| `credit_fraud_collections.credit_decision` | restricted | regulated_lifecycle | high |
| `credit_fraud_collections.risk_exposure` | restricted | regulated_lifecycle | high |
| `credit_fraud_collections.fraud_case` | restricted | regulated_lifecycle | high |
| `credit_fraud_collections.collections_case` | restricted | regulated_lifecycle | high |
| `credit_fraud_collections.restriction_reconnection_decision` | restricted | regulated_lifecycle | high |
| `credit_fraud_collections.dispute_recovery_case` | restricted | regulated_lifecycle | high |
| `credit_fraud_collections.case_evidence` | restricted | regulated_lifecycle | high |
| `credit_fraud_collections.event_outbox` | restricted | regulated_lifecycle | high |

## Build Gate Result

| Gate item | Result |
| --- | --- |
| API/resource review | Complete for baseline implementation |
| V002 typed DDL | Complete: `database/postgres/suites/ts_bss_commercial/V009__refine_credit_fraud_collections_tmf_core.sql` |
| Event contract register | Baseline complete |
| Privacy/retention/audit classification | Baseline complete |
| Remaining implementation control | Validate exact endpoint operations and contract tests as Angular/Spring Boot features are built |

# FacilityFlow — Pre-Database Requirements Reconciliation & Design Plan

**Document version:** 0.1  
**Status:** Proposed planning baseline — for discussion, not yet approved for execution  
**Purpose:** Reconcile the user's legacy CAFM requirements with FacilityFlow's current application, approved architecture, logical database design, No-Code design, security model and roadmap before physical database creation.

---

## 1. Executive objective

Ensure that every requirement in the user's legacy CAFM requirements draft is either:

1. already implemented and independently demonstrated in the application;
2. architecturally designed but not yet implemented;
3. partially covered and requiring a defined enhancement;
4. genuinely missing and requiring new design; or
5. ambiguous and requiring a documented decision.

The outcome must be a traceable, internally consistent FacilityFlow target design. No requirement is considered covered merely because a similarly named module, table or placeholder screen exists.

**Primary gate:** Do not begin physical database creation, SQL/DDL execution, Supabase provisioning or production implementation until the reconciliation, justified design changes, security impacts and approval gates are complete.

## 2. Protected architecture and governance

The work must preserve the following approved baselines unless a formally documented and approved change is raised:

- The 14-module FacilityFlow structure. No 15th module.
- The seven-part business/property structure and `account_id` as the SaaS isolation boundary.
- The approved hybrid deployment direction: Shared Cloud SaaS first, with Dedicated Cloud and Customer On-Premise portability designed for.
- Stage 2 Packages 2A–2F as six separate documents; Package 2E v1.5 is the approved 213-table master integration register and Package 2F v1.7 is the approved No-Code logical addendum.
- The ten mandatory No-Code capabilities and their approved placement within Module 14 Administration & Integrations.
- The approved dynamic route registry / record-linking architecture and its tracked implementation gap `NC-GAP-16`.
- Existing Stage 3 security principles and all approved Stage 26/27 corrections. Stage 28 findings C, D and E must be completed and reviewed from the actual working documents.
- Stage 4 remains not started and not authorized. No physical database or production changes are permitted by this plan.

### Change-control rule

Stage 2 is formally approved and closed as a logical design. If reconciliation proves a schema change is necessary, do not edit the approved packages informally. Raise a controlled **Stage 2 Baseline Change Request** that records the exact requirement, affected package/table/column/relationship, alternatives, downstream effects, security impact and approval. Only after approval should the affected package(s), Package 2E integration register, Stage 3 matrix and dependent specifications be revised in a synchronized release. Do not create speculative tables or a new package before the evidence supports them.

## 3. Coverage definitions

Every requirement must receive exactly one primary status, with evidence:

| Status | Meaning |
|---|---|
| Implemented — Verified | Working application behaviour was directly inspected and exercised; evidence and test result are recorded. |
| Implemented — Partial | Some working behaviour exists, but the complete requirement is not met. |
| Designed — Approved | Explicitly covered by an approved architecture or logical schema, but not demonstrated in the running application. |
| Designed — Draft | Present only in a draft or proposed specification. |
| Planned | Assigned to a future milestone but not yet designed or built in sufficient detail. |
| Missing | No adequate design or implementation was found. |
| Not Verified | Evidence was unavailable or the feature could not be tested. |
| Decision Required | The business meaning, operating model or required depth is ambiguous. |

A database table, route, module label, prototype card or No-Code metadata definition does not by itself prove that a user-facing feature is implemented.

## 4. Work programme and sequence

### Workstream 0 — Stage 28 completion and Stage 3 review readiness

**Purpose:** Finish the security correction already in progress without allowing this broader requirements discussion to disrupt it unnecessarily.

Actions:
- Obtain the actual Stage 28 workspace outputs and read them back in full.
- Verify Findings C, D and E: function volatility/time source/cache expiry; defensible HMAC verification/comparison; database principal, proxy login, role switching and pooling portability.
- Confirm Stage 26 and Stage 27 controls remain intact.
- Confirm document revision consistency and QA evidence.
- Keep Stage 3 documents in draft status until both the Stage 28 corrections and this requirements reconciliation's security/schema consequences have been resolved.

**Exit evidence:** Stage 28 findings are resolved or explicitly recorded with technically justified residual risks; runtime and external verification remain honestly marked Not Verified where not performed.

### Workstream 1 — Legacy source capture and atomic requirement inventory

**Purpose:** Convert the user's full legacy CAFM draft into a stable, complete source register.

Actions:
- Re-open and capture the complete source document, preserving its headings, original wording, tables, examples and references.
- Break compound statements into atomic requirements while retaining the source section and exact source text.
- Assign stable IDs such as `LEG-001`, `LEG-002`, etc.
- Record requirement type: business capability, workflow, data, integration, UI/UX, mobile, reporting, security, performance, operational rule or deployment.
- Flag unclear terminology (including `CAI` until its intended meaning is confirmed), assumptions, duplicate statements and internal conflicts.

**Deliverable:** `Legacy_CAFM_Requirements_Register` with 100% source coverage and an explicit source-to-requirement completeness check.

### Workstream 2 — FacilityFlow coverage and evidence audit

**Purpose:** Determine what FacilityFlow actually has, not what its roadmap says it will have.

Audit layers:
1. Current application source and running UI.
2. Current frontend routes and placeholder/working-page distinction.
3. Approved business and application architecture.
4. Stage 2 Packages 2A–2F and Package 2E v1.5 integrated register.
5. Package 2F v1.7 No-Code metadata/runtime design.
6. Stage 3 security architecture and 213-table RLS matrix.
7. Module roadmap, milestone ownership and acceptance criteria.

For each requirement, capture:
- actual screen/component/API evidence (where implemented);
- architecture section/module reference;
- exact table and relationship references (where designed);
- No-Code capability and governance implications;
- current roadmap milestone;
- confidence/evidence quality and any unverified claims.

**Deliverable:** Requirement-to-FacilityFlow coverage matrix, with separate columns for application implementation, architecture, database, No-Code, security and roadmap coverage.

### Workstream 3 — Domain deep dives and functional specification

**Purpose:** Specify the legacy requirements at an operational level, not merely map names to modules.

#### 3A. Drawing-centric CAFM, As-Builts and spatial information

Assess and specify:
- architectural, structural, HVAC, electrical, plumbing, fire/life-safety and other discipline drawings;
- drawing register, discipline, building/floor/space association, revision/status and approval history;
- CAD/BIM file support and viewer/conversion strategy, including supported formats and licensing/deployment dependencies;
- drawing sheets, layers, references, symbols, overlays, visibility controls and MEP discipline separation;
- drawing version comparison, superseded/replaced revisions and traceability;
- mapping between drawing features, location hierarchy, spaces, assets, meters, equipment and documents;
- select-on-drawing actions: open asset, create/locate work order, inspect, view service history and navigate to related records;
- coordinate system, scale, alignment, multi-floor navigation and spatial accuracy;
- large-file delivery, caching, access control, audit and mobile viewing constraints.

Existing foundation to verify: `floor_plans` (`2B-T13`), `spatial_map_features` (`2B-T14`), location hierarchy, asset/location relationships and document/version entities. These do not automatically establish full CAD/BIM/MEP capability.

#### 3B. Asset Management and lifecycle

Specify asset register, classification, hierarchy, parent/child components, technical specifications, warranties, depreciation/financial history, condition, criticality, location history, meters, lifecycle events, replacement and disposal. Define drawing links and work-order/PPM/inspection/project/energy integration.

#### 3C. Work orders, service requests and technician execution

Define work-order types and their distinct lifecycles, including reactive, corrective, rectification, inspection-related and customer/service requests where required. Specify requester intake, prioritisation, triage, approval, dispatch, assignment, scheduling, task execution, labour, materials, evidence, quality review, completion, closure, reopening and escalation.

Assess whether each work-order type needs a separate form/layout using the No-Code Form and Page/Layout Builders, while retaining common governed lifecycle and data relationships.

#### 3D. PPM, job plans and planned maintenance

Specify:
- maintenance plans, asset/location targets, job plans and step-by-step procedures;
- frequencies and recurrence rules (daily, weekly, monthly and other supported cycles);
- manual generation, automatic generation, advance generation horizon and execution windows;
- generation day/time/time zone and holiday/calendar behaviour;
- last service, next due, planned date, forecast and overdue treatment;
- missed, skipped, deferred, cancelled and rescheduled occurrences;
- individual task/checklist completion and evidence requirements;
- 52-week planner, calendar and Gantt views, resource loading and conflict visibility;
- links from occurrence to work order and from completion back to asset/maintenance history.

Use the existing logical foundations (`job_plans`, `job_plan_tasks`, `pm_plans`, `pm_schedules`, `pm_plan_targets`, `pm_occurrences`) as the starting point. Confirm the required rules and UI rather than assuming tables alone solve them.

#### 3E. SLA and priority management

Explicitly assess four possible clock stages: Response, Attend, Contain and Resolution. For each, define start event, pause/resume conditions, stop event, target units, working calendar, holidays, time zone, business hours, priority mapping, breach rules, warning thresholds and escalation actions.

Define internal-team versus vendor/contractor targets, contractual variations, reassignment, multiple linked SLAs, exclusions, evidence and reporting. Reconcile these rules against `sla_policies`, work-order/request relationships, `work_order_sla_events` and existing approval/automation structures. Do not assume all four clocks are already correctly modelled.

#### 3F. Inventory and stores

Specify distinct workflows for inventory request, reservation, issue, return, transfer, adjustment, replenishment, receipt and work-order consumption. Include store/warehouse/bin locations, authorisation, custody, quantity/UOM, batch/serial/lot/expiry where needed, cost valuation, audit trail and stock availability. Reconcile with items, storerooms, balances, transactions, procurement and work-order material entities.

#### 3G. Mobile and field operations

Define responsive browser/mobile app requirements, role-specific technician workflows, offline scope, local data limits, synchronisation, conflict handling, retry/idempotency, evidence capture, photos, annotations, signatures, barcode/QR scanning, GPS/location use, push notifications, security and lost-device behaviour. Separate mobile UI design from proven offline implementation.

#### 3H. Inspections, condition, compliance and fire/life safety

Define inspection regimes, schedules, templates, checklists, defect grading, condition assessment methodology, statutory/mandatory test records, failed-item actions, corrective work orders, evidence, certificate/document controls, compliance registers and dashboards. Identify specialist fire/life-safety equipment and testing requirements rather than assuming generic inspections fully cover them.

#### 3I. Capital planning, energy and sustainability

Specify long-range capital plans, condition/risk/criticality inputs, renewal forecasts, options, budget scenarios, funding, project approval and lifecycle cost analysis. Define energy/water/metering, interval data, utility billing, tariffs, emissions factors, targets, baselines and performance reporting.

#### 3J. Workforce, employee, fleet, furniture and key management

For each candidate capability, decide whether it is:
- a native FacilityFlow domain with its own lifecycle and relationships;
- an account-configurable Custom Entity for customer-specific registers; or
- an integration to an external system.

Decision criteria: transaction complexity, safety/regulatory requirements, asset lifecycle, approvals, custody, reporting, cross-module integration, data volume and commonality across FM providers/owners.

A simple key register may fit Custom Entities; a full fleet lifecycle or workforce rostering/competency system may require native capabilities or integration. Do not force all such requirements into generic custom records.

#### 3K. Documents, integrations and reporting

Define document classification, revision, approvals, retention, drawing-specific metadata, links and offline access. Specify web-service/API, identity, CAD/BIM, ERP/finance, HR, BMS/IoT and notification integrations only where present in the source requirements. Define operational reports, role dashboards, KPIs, exports, audit and cross-account data boundaries.

**Deliverable:** Functional capability specifications and acceptance scenarios for each domain, with unresolved decisions clearly identified.

### Workstream 4 — Architecture and No-Code fit assessment

For every requirement, decide whether it should be delivered through:
- native specialized domain functionality;
- a shared platform service;
- the No-Code Studio (forms, layouts, workflows, rules, automation, custom entities, reports, permissions and publishing);
- a customer-specific Custom Entity/field/relationship; or
- an integration.

Preserve all ten mandatory No-Code capabilities. The No-Code layer must configure and extend the product; it must not be used to disguise missing core transaction models or bypass server-side authorization and RLS.

Cross-cutting services to assess once and reuse: drawing/spatial viewer, document service, notification service, scheduling/automation, workflow/approval engine, search/record linking, mobile sync, audit/event service and reporting semantics.

**Deliverable:** Target capability architecture and explicit native-vs-No-Code-vs-integration decisions.

### Workstream 5 — Database impact and controlled Stage 2 change assessment

For each requirement, classify database impact:

- **DB-0:** No schema impact; existing model is sufficient.
- **DB-1:** Existing tables appear sufficient, but constraints, indexes, views, event semantics or Stage 4 implementation details need specification.
- **DB-2:** Logical schema amendment required (new/changed columns, relationships, constraints or tables).
- **DB-3:** External storage/service/integration design required, with PostgreSQL metadata and links as appropriate.
- **DB-4:** Further discovery required before impact can be determined.

For every DB-2 proposal:
- identify exact source requirement and business rationale;
- identify affected package/table/column/FK/index/scope class;
- assess account isolation, Hybrid scope, append-only rules and lifecycle;
- assess impacts on Package 2E's 213-table register and counts;
- assess impacts on Package 2F No-Code metadata/runtime;
- assess existing application modules, APIs, reporting and migrations;
- compare alternatives, including reuse of existing tables or external object storage;
- record Stage 3 RLS, FLS, audit, permissions and retention impacts;
- prepare a controlled baseline change request for owner approval.

No schema change is presumed necessary just because a workflow is not yet implemented. Conversely, do not force a genuinely required domain model into an inappropriate existing table merely to preserve the current count.

**Deliverable:** Database Impact Register and, only where justified, proposed Stage 2 Baseline Change Requests.

### Workstream 6 — Security and Stage 3 reconciliation

After the functional and database impact work:
- map every new or changed table to an RLS matrix entry and correct scope classification;
- map read/write/execute permissions, field-level security, data classification, SoD and audit requirements;
- identify cross-account/counterparty access and ensure fail-closed grants where applicable;
- define mobile/offline token and synchronisation trust boundaries;
- define drawing/document access and download/export controls;
- verify workflow/automation worker identities, signed context, replay semantics and queue boundaries;
- verify reporting FLS across filters, sorting, grouping, aggregation and exports;
- update Stage 3 Security Architecture and 213-table RLS Matrix only after schema changes are approved and synchronized.

If no schema changes result, still document whether the new functional requirements are fully represented by the current Stage 3 security model. Stage 3 must not be approved while security impacts from this reconciliation remain unresolved.

**Deliverable:** Stage 3 delta register and synchronized security documents ready for technical review.

### Workstream 7 — Roadmap, dependencies and acceptance readiness

Preserve the 14 modules and existing milestone structure unless a justified, approved sequencing change is required. Assign each requirement to an implementation milestone and define prerequisites.

Planning rules:
- M1B remains focused on foundation/operations command-centre work already assigned.
- M2 remains the platform/location foundation and must include required No-Code runtime and navigation/security foundations before downstream data-dependent modules.
- M3–M10 retain their approved module ownership; adjust sequencing only where a dependency is proven.
- Shared drawing and mobile services should be planned as reusable capabilities, not duplicated separately inside each module.
- Every feature must have acceptance scenarios, test data, authorization tests, failure behaviour and completion evidence.

**Deliverables:** Updated traceable roadmap delta, dependency map, acceptance-test catalogue and release readiness checklist.

## 5. Master deliverables

1. `Legacy_CAFM_Requirements_Register.md` — atomic source requirements and source coverage.
2. `FacilityFlow_Legacy_Requirements_vs_Application_Traceability_Matrix.md` — actual application status and evidence.
3. `FacilityFlow_Capability_Coverage_and_Gap_Assessment.md` — architecture, database, No-Code, security and functional gaps.
4. `FacilityFlow_Domain_Functional_Specifications.md` — detailed behaviours and acceptance criteria for agreed domains.
5. `FacilityFlow_Native_NoCode_Integration_Decision_Register.md` — delivery pattern for each capability.
6. `FacilityFlow_Database_Impact_Register.md` — DB-0 to DB-4 classifications and dependencies.
7. `FacilityFlow_Stage2_Baseline_Change_Requests.md` — only justified proposed schema amendments.
8. `FacilityFlow_Stage3_Security_Delta_Register.md` — RLS, FLS, permissions, audit, federation and worker impacts.
9. `FacilityFlow_Roadmap_and_Acceptance_Delta.md` — module/milestone ownership and testable exit criteria.
10. `FacilityFlow_Pre_Database_Readiness_Report.md` — consolidated recommendation and formal gate checklist.

The Persistent Working File should be updated during the work so long-running analysis can resume without losing decisions. Published GitHub copies remain manually maintained by the user; no synchronization should be assumed.

## 6. Master traceability matrix — required columns

At minimum:

- Requirement ID
- Original source section
- Exact source wording
- Atomic requirement statement
- Requirement category
- Priority/business criticality
- FacilityFlow module(s)
- Cross-cutting service(s)
- Application status
- Application evidence (file, component, screen, route, test)
- Architecture status/reference
- Database status/table/column/reference
- No-Code coverage and limitation
- Security/privacy/RLS/FLS impact
- Integration/storage impact
- Functional gap
- Proposed resolution
- Native / No-Code / custom entity / integration classification
- Database impact class (DB-0…DB-4)
- Stage/milestone
- Acceptance scenario ID
- Decision owner/status
- Dependencies and notes

Every original source statement must map to one or more requirements, and every resulting requirement must map back to its source. No silent omissions.

## 7. Decision rules for native functionality versus Custom Entities

Prefer a native domain capability when the requirement has one or more of these characteristics:
- high-volume or transactional operational workflow;
- regulatory, safety or contractual significance;
- complex lifecycle/state transitions;
- shared cross-module relationships and reporting;
- asset/financial/custody history requiring durable typed relationships;
- common requirement across multiple FacilityFlow customers.

Prefer a Custom Entity when it is a governed, customer-specific register with modest lifecycle complexity, declarative fields and relationships, and no need to weaken core integrity or security. Prefer integration when another authoritative enterprise system owns the process/data.

## 8. Pre-database approval gates

Physical database creation may be considered only when all applicable gates are satisfied:

1. Full legacy requirement source captured and 100% traced.
2. Every requirement has an evidence-backed coverage status.
3. All critical/high functional gaps have an agreed disposition.
4. Drawing/CAD/BIM, PPM, work-order, SLA, inventory and mobile domain specifications are complete to the agreed scope.
5. Native-vs-No-Code-vs-custom-entity-vs-integration decisions are recorded.
6. Database impact is classified for every requirement.
7. Proposed Stage 2 changes, if any, are formally reviewed and approved; Package 2E/2F and dependent documents are synchronized.
8. Stage 3 security design incorporates the final agreed schema and workflows and has completed technical review/approval.
9. Stage 4 DDL, triggers, migrations, tests, recovery, concurrency and portability plans are separately prepared and authorized.
10. The user explicitly authorizes physical database creation/provisioning as a separate action.

## 9. Explicit non-goals and restrictions during this planning work

- Do not provision Supabase or create a database.
- Do not execute SQL/DDL, migrations, triggers, grants or RLS policies.
- Do not modify application source code or infrastructure.
- Do not silently alter approved Stage 2 packages or approved architecture.
- Do not add a 15th module.
- Do not claim future, draft or database-only capabilities are implemented.
- Do not create duplicate modules or tables before validating existing design.
- Do not infer a complete CAD/BIM, offline-mobile, fleet, employee or furniture solution from a placeholder, generic table or Custom Entity example.

## 10. Final outcome

The final recommendation must state, with evidence:

- what already works in the application;
- what is approved in design but not built;
- what is partially covered;
- what is genuinely missing;
- which requirements can use existing schema;
- which require controlled schema amendments;
- how each requirement fits the existing 14 modules and No-Code architecture;
- which Stage 3 security changes are necessary;
- which milestone should deliver each capability;
- whether FacilityFlow is genuinely ready to proceed to physical database design.

A successful reconciliation is not a claim that every requested feature has already been implemented. It is a complete, approved and traceable plan for implementing them without compromising FacilityFlow's enterprise architecture, security, portability or future extensibility.

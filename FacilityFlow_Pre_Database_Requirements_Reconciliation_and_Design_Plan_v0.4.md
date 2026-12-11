# FacilityFlow — Pre-Database Requirements Reconciliation & Design Plan

**Document version:** 0.4  
**Status:** Corrected planning baseline — document-control and Stage 28–31 sequencing synchronized; execution of Workstreams 1 and 2 authorized (Phase 1 discovery/analysis only); does not approve requirements, change approved architecture, amend Stage 2, approve Stage 3, or authorize Stage 4.  
**Purpose:** Reconcile the user's legacy CAFM requirements with FacilityFlow's current application, approved architecture, logical database design, No-Code design, security model and roadmap before physical database creation.  
**Storage Location:** `docs/requirements/FacilityFlow_Pre_Database_Requirements_Reconciliation_and_Design_Plan_v0.4.md`  
**Last Verified:** `2026-12-11` *(Phase 1 QA & Read-Back Complete)*  
**Supersedes:** `FacilityFlow_Pre_Database_Requirements_Reconciliation_and_Design_Plan_v0.3.md` (historical planning-file input retained unmodified as revision history; note that the v0.3-named file carried an internal metadata defect whose header erroneously stated `Document version: 0.2`, `Supersedes: v0.2`, and `Revision 0.2 change note`).

### Revision History

| Version | Date | Scope & Change Summary |
|---|---|---|
| **0.1** | Prior baseline | Initial pre-database requirements reconciliation plan. |
| **0.2** | Prior baseline | Expanded Work Order, PPM, Priority/SLA and Stock Control requirements into explicit, independently traceable items (`§4A`), including priority-level configuration, four-stage SLA PASS/FAIL outcomes, PPM Trigger settings, manual multi-select generation, last/next service dates, safety checklists, mobile task evidence, before/after photos for all work orders, type-specific forms, and 52-week Gantt planner. |
| **0.3** | Prior baseline *(historical input — absent from AI Studio workspace; verified on GitHub: 850 lines / 87,763 bytes)* | Expanded enterprise CAFM scope with `§4B` (142 total `LEG-*` IDs across 13 families), domain deep dives `3A–3R`, 17 master deliverables, extended `§6` traceability columns, and `§9A` module ownership map. **Document-control defect noted:** internal document header erroneously remained labelled `Document version: 0.2`, `Supersedes: v0.2`, and `Revision 0.2 change note`. |
| **0.4** | 2026-12-11 | **Document-control and current project-sequencing correction only:** corrects version metadata and revision history (documenting the `v0.3` header defect without altering `v0.3`); updates Workstream 0 status to reflect documentation/design-level completion of Stages 28, 29, 30 and 31 (`Stage 3 v1.6` remains `Draft for Technical Review — Not Yet Approved`; Stage 31 Option C preserved; `Stage 4` remains `Not Started / Not Authorized`); logs the Stage 3 consolidated review backlog (`S3-BKL-01`, `S3-BKL-02`); transparently reconciles the locked 10 mandatory No-Code capabilities against `No-Code Assessment v3.0` (`3 foundational + 7 mandatory builders + 2 supporting/extended builders`); and sets current next work to Workstreams 1 & 2 (Phase 1) followed by Workstreams 3–7. **Preserves 100% of all 142 existing `LEG-*` IDs, `3A–3R` specifications, `DB-0`–`DB-4` definitions, 17 planned deliverables, module ownership map, native-vs-No-Code rules, and pre-database gates unchanged. Does not approve requirements, change the approved architecture, or amend Stage 2.** |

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
- The ten locked mandatory No-Code capabilities (1. Visual Form Builder; 2. Page & Layout Builder; 3. Workflow Designer; 4. Business Rules Engine; 5. Automation Builder; 6. Custom Module / Entity Builder; 7. Report & Dashboard Designer; 8. Permissions Configuration with real server-side/RLS enforcement; 9. Configuration Publishing with draft/preview/validate/publish/version/config-only rollback; 10. Multi-Tenant Configuration) and their approved placement within Module 14 Administration & Integrations. *(Reconciliation with `No-Code Assessment v3.0`: Assessment v3.0's 3 Core Foundational capabilities map to Mandatory #8–#10, 7 of its 9 Additional Builders map to Mandatory #1–#7, and 2 Additional Builders — List & View Builder and Document & Notification Template Builder — are retained as supporting/extended builders outside the locked mandatory 10.)*
- The approved dynamic route registry / record-linking architecture and its tracked implementation gap `NC-GAP-16`.
- Existing Stage 3 security principles and all Stage 26–31 design-level corrections (`FacilityFlow_Stage3_Security_Architecture_and_Permissions_Model.md` v1.6, `FacilityFlow_Stage3_RLS_Policy_Matrix_213_Tables.md` v1.6, `FacilityFlow_No_Code_Architecture_and_Gap_Assessment.md` v3.0, and `FacilityFlow_No_Code_Assessment_Working.md` v3.0), including Stage 31 Option C (direct-SQL `bi_semantic_ro` / external semantic views disabled in Stage 3 and deferred to Open Decision #6; backend `reporting_svc` using private `reporting_ro` is the sole supported BI connector path). Both Stage 3 v1.6 documents remain `Draft for Technical Review — Not Yet Approved` pending final consolidated security review.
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

### Workstream 0 — Stage 28–31 completion status and Stage 3 review backlog

**Status (Updated in v0.4):** **Completed at the documentation/design level for Stages 28, 29, 30 and 31.** Stage 3 remains **`Draft for Technical Review — Not Yet Approved`**. Stage 4 remains **`NOT STARTED / NOT AUTHORIZED`**.

**Verified design-level state (as of v0.4 / 2026-12-11):**
- **Stages 28, 29, 30 and 31 completed in workspace documentation:**
  - `docs/database/stage-3/FacilityFlow_Stage3_Security_Architecture_and_Permissions_Model.md` (`v1.6` — Draft for Technical Review — Not Yet Approved)
  - `docs/database/stage-3/FacilityFlow_Stage3_RLS_Policy_Matrix_213_Tables.md` (`v1.6` — Draft for Technical Review — Not Yet Approved)
  - `docs/architecture/FacilityFlow_No_Code_Architecture_and_Gap_Assessment.md` (`v3.0`)
  - `docs/architecture/_working/FacilityFlow_No_Code_Assessment_Working.md` (`v3.0`)
- **Stage 31 Decision Preserved (Option C):** Direct-SQL BI (`bi_semantic_ro` / external semantic views) is disabled/not supported in Stage 3 and deferred to Open Decision #6 across deployment models. Backend `reporting_svc` using private `reporting_ro` is the sole currently supported reporting/BI connector path. Do not reopen this decision during CAFM requirements reconciliation unless a genuine new requirement is logged for later security review.
- **Verification boundary (honest reporting):** Stage 31 reports 213/213 table mapping, 62 acceptance scenarios (preserving all 60 earlier IDs), document/source QA, and unchanged protected baselines. Physical PostgreSQL, connection pooler, managed Supabase, and external BI connector runtime tests remain **`NOT VERIFIED`**. Ongoing AI Studio / GitHub synchronization is not assumed; point-in-time parity is verified only per explicit comparison.

**Stage 3 Review Backlog (Carry Forward — Do Not Fix During Phase 1 Reconciliation):**
1. **`S3-BKL-01` (`TPL-02` / `2A-T03` vs. `SEC-07` wording reconciliation):** RLS Matrix v1.6 (`TPL-02` and detailed `2A-T03` row) states that the zero-grant SQL privilege gate stops the query before RLS while also stating `RG-02` evaluates `FALSE`. Security Architecture v1.6 (`SEC-07`) correctly clarifies that `RG-02` is not executed when the SQL privilege gate blocks the query and acts solely as a defense-in-depth policy outcome if a query reaches RLS (e.g., after a privilege misconfiguration). Reconcile this wording during the consolidated Stage 3 review without changing the control.
2. **`S3-BKL-02` (`§4.6.2` runtime-verification wording qualification):** Security Architecture v1.6 `§4.6.2` describes Option C as “100% technically coherent, secure and portable across all three deployment models”, while its QA boundary notes that live deployment/runtime checks and some managed-platform configurability remain unverified. Carry a wording qualification into the consolidated Stage 3 review so design-level assessment is not mistaken for runtime proof.

**Current Next Work Sequencing (Authorized Scope):**
- **Immediate Phase 1 Execution:** Execute **Workstream 1** (Legacy source capture and atomic requirement inventory → `Legacy_CAFM_Requirements_Register.md`) and **Workstream 2** (FacilityFlow coverage and evidence audit → `FacilityFlow_Legacy_Requirements_vs_Application_Traceability_Matrix.md`), tracked in a separate persistent working file (`FacilityFlow_Pre_Database_Reconciliation_Working.md`).
- **Subsequent Gated Phases:** Execute **Workstreams 3 (domain deep dives 3A–3R), 4, 5, 6, and 7** strictly in the order defined below only after Phase 1 deliverables pass independent QA.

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

#### 3B. Asset Management, asset information depth, transfer, condition and lifecycle

Treat Asset Management as a major native CAFM domain, not a simple asset register. The user explicitly requires substantially richer asset information than the current prototype presents, end-to-end movement between places, deep operational links and lifecycle planning.

**Asset register and information model**
- Define a configurable but governed asset information model that captures, as applicable: asset reference/unique tag; asset name and description; asset category and subcategory; asset class/type; parent system and child components; manufacturer; model; serial number; barcode/QR identifier; installation/commissioning date; age; expected/design life; warranty provider and expiry; ownership; operator/custodian; site/building/floor/zone/space/room; technical specifications; dimensions/capacity; operational status; criticality; risk rating; condition grade; maintenance strategy; energy/utility relationships; documents, manuals, certificates and drawings.
- Define which information is mandatory by asset category/subcategory and which fields are account-configurable through governed custom fields. Avoid one excessively large universal form; use category-specific sections/forms with common identity and lifecycle fields.
- Support asset hierarchies and system relationships (parent/child/component/served-by/connected-to) with explicit relationship types, lifecycle rules and safe navigation.
- Support asset identification, search, filters, bulk import/update with validation, barcode/QR lookup, attachments and record history. Define duplicate detection for serial numbers/tags within the appropriate scope.
- Maintain auditable asset status and location history; distinguish current location from historical events and planned transfers.

**Asset transfers between locations and places**
- Provide a controlled Asset Transfer workflow for movements between rooms, spaces, floors, zones, buildings, sites and other approved locations. Define whether movement between accounts is prohibited, supported through cross-account federation, or handled as a separate ownership/hand-over process; never treat it as an ordinary location move.
- Capture source location, destination location, asset(s), requested/effective/actual dates, reason, requestor, releasing custodian, receiving custodian, responsible team, approvals, condition at dispatch/receipt, supporting documents/photos and transfer status.
- Support single and bulk transfers, multi-step dispatch/receipt confirmation, rejected/partial receipt, cancellation, discrepancy handling and a full immutable/auditable movement trail.
- Update the current asset location only at the agreed authoritative transfer event; prevent conflicting simultaneous active location assignments. Link transfers to work orders, projects, mobilization or inventory/equipment custody where relevant.

**Deep asset relationships**
- An asset must be directly discoverable from and linked to Reactive/Corrective/Rectification/Inspection work orders, PPM Schedules, generated PPM work orders, job plans/procedures, inspection/condition surveys, incidents, permits, risk assessments, method statements, projects, warranties, documents, meters and utility records as appropriate.
- From an asset record, users should navigate to its active/open and historical work orders, PPM plan/schedule and next due work, last service, inspections, condition assessments, incidents, location/drawing pin, warranties, costs, energy/utility data and lifecycle plan.
- From a work order or PPM record, users must be able to open the correct asset and its canonical location/drawing. Enforce account and location scope on every link.

**Asset condition survey and assessment**
- Provide scheduled and ad-hoc Asset/Building/Component Condition Surveys, with survey templates, condition-rating scale, assessment criteria, defects, observations, photographs, recommendations, risk/criticality, surveyor, survey date, review/approval and next assessment date.
- Permit condition findings to generate or link corrective work orders, risk records, projects and capital renewal recommendations without losing the source survey finding.
- Retain survey history and trend condition over time; distinguish survey grade, operational status and risk rating.
- Define assessment methodology and rating scales by asset class/building element; support bulk survey campaigns and evidence-backed sign-off.

**Asset lifecycle and lifecycle planner**
- Define the complete lifecycle: specification/proposal, acquisition, receipt, installation, commissioning, operational use, inspection/maintenance, repair/refurbishment, relocation, upgrade, impairment/obsolescence, replacement planning, decommissioning and disposal.
- Capture acquisition and commissioning details, capital/operating costs, warranty, depreciation/accounting links where in scope, maintenance cost history, downtime, failure/reliability history, expected useful life, residual value where applicable and disposal proceeds.
- Provide a Life Cycle Planner/forecast view showing age, condition, criticality, risk, expected life, replacement year, forecast cost, planned intervention, priority and dependencies. Support lifecycle scenario analysis and links to Module 10 Capital Works/Projects and budget planning.
- Define rules for remaining useful life and replacement recommendations; do not infer a financial depreciation calculation from a condition grade alone.

**Acceptance evidence:** Create category-specific asset records; verify required data and duplicate controls; move assets across location levels with approval and receipt; reject invalid/cross-account moves; verify location history; trace asset ↔ work order ↔ PPM ↔ inspection ↔ survey ↔ project; prove condition trend and lifecycle forecast; and test decommissioning/disposal without breaking historical records.

Existing foundations to inspect include the assets and asset-category structures, technical specification, warranty/financial/reliability records, asset status and location history, meters, spatial features, work orders, PPM targets/occurrences, documents, projects and inspection/risk entities. The presence of some of these structures does not prove that the complete workflows, required data depth, transfer controls, condition-survey methodology or lifecycle planner are fully designed. Verify detailed Package 2C/2D blueprints and exact columns before proposing schema amendments.

#### 3C. Work orders, service requests and technician execution

Specify the work-order type catalogue, type-specific forms and the complete work-order lifecycle. At minimum, explicitly assess these selectable types from the source requirement:

- Reactive
- Corrective
- Rectification
- Inspection
- Customer Service

Requirements:
- The work-order creation page must allow the user to select the work-order type.
- Each type must be able to have its own separately designed/configured form. The capability to create, edit, validate, publish and assign a form to a work-order type must be treated as a distinct No-Code Form Builder use case—not assumed to exist merely because a generic form renderer is planned.
- Type selection must load the correct form, fields, validation, mandatory rules, defaults, workflow and permitted actions. Common fields and shared lifecycle rules should not be duplicated unnecessarily.
- Reactive intake must capture requester details and the approved location hierarchy: Building → Floor → Zone → Space → Room, using the real location relationships and valid selections. The UI must make the relevant levels selectable/searchable and preserve the canonical hierarchy.
- Reactive intake must allow asset selection and retrieval by Asset Category, Asset Subcategory, Asset Name and Asset Reference Code. Validate that the selected asset belongs to the permitted account/site/location scope; show enough identifying details to avoid selecting the wrong asset.
- Specify how corrective, rectification, inspection and customer-service requests differ in mandatory fields, routing, approvals, priority, SLA, task structure and closure criteria.
- Define requester, source/channel, classification, priority, triage, approval, dispatch, assignment, schedule, task execution, labour, materials, evidence, quality review, completion, closure, reopening and escalation.
- **Before and after photographs must be supported for all applicable work orders**, not just PPM. Define configurable mandatory/optional evidence rules by work-order type, task, asset class or policy; capture timestamp, actor, related task/asset and audit trail. Define whether other evidence (documents, notes, signatures) is required.
- Support mobile engineer/technician execution, including task-level completion and evidence capture, while treating offline capability as a separate design and test requirement.
- Work-order calendar view must display current/open and upcoming work orders, all relevant statuses, and filter/search/sort by agreed operational dimensions. Define whether the calendar is schedule-based, due-date-based or both.

**Acceptance evidence:** Create at least one scenario for each work-order type; prove the correct form loads, the correct required data is captured, an asset can be resolved correctly where applicable, location relationships are valid, priority/SLA is applied, and completion evidence is retained.

#### 3D. PPM, PPM Schedules, Procedures, Tasks and Checklists

Treat PPM as an end-to-end domain, not just a recurring work-order generator. Reconcile every item below against the existing `job_plans`, `job_plan_tasks`, `pm_plans`, `pm_schedules`, `pm_plan_targets` and `pm_occurrences` design and the approved No-Code/automation architecture.

**PPM procedures and tasks**
- A PPM Procedure must define the maintenance jobs/tasks to be performed and the associated safety checklist.
- Tasks/checklist items must support the required response types (for example completed/ticked, answer, measurement, pass/fail, not applicable and comments where appropriate); exact types and validation must be specified.
- Procedures/tasks/checklists must be selectable from and tightly linked to the PPM Schedule.
- Procedure revisions must be controlled. Generated work orders must retain the procedure/schedule revision or an immutable execution snapshot so later edits do not silently change already-generated work.

**PPM schedule creation and scope**
- PPM Schedule creation must support selection of one or multiple assets and/or other approved targets, with clear validation for site/location/asset scope.
- It must allow selection of predefined PPM Procedures/tasks/checklists and support the agreed scheduling options. The phrase “all possible scheduling options” must be converted into an explicit recurrence catalogue and decision list; do not assume Daily/Weekly/Monthly are the only required recurrence patterns.
- Evaluate calendar-based recurrence and, where appropriate, meter/usage/condition-based triggers; identify whether these are in the source requirement or a proposed extension and seek a documented decision before treating them as mandatory.
- Define start/end dates, effective dates, due-date rules, generation horizon, holidays/calendars, time zone, exceptions, missed/overdue handling, defer/reschedule/cancel behaviour and duplicate prevention.
- PPM Schedule list/detail views must include **Last Service Date** and **Next Service Date** with precise definitions and rules for multi-asset schedules.

**PPM Trigger configuration and automatic generation**
- Add a clearly named **PPM Trigger** configuration area under the appropriate settings/administration experience.
- Provide a master enable/disable control for automatic PPM generation.
- Provide Frequency choices explicitly including **Daily, Weekly and Monthly**.
- Provide trigger-day selection where relevant and trigger-time selection; define time zone, daylight-saving behaviour, execution window, missed-run recovery, retries, idempotency and run history.
- Clarify whether this trigger is an account-wide scheduler, a per-site scheduler, or both, and how schedule-specific recurrence interacts with the global PPM Trigger. Do not collapse the PPM schedule recurrence and the system's batch-generation trigger into one setting without validating the intended behaviour.
- Use the approved portable automation/job-queue architecture where suitable; do not introduce a competing scheduler without justification.

**Manual generation**
- From the PPM Schedule section, authorized users must be able to filter/search schedules, select multiple schedules and manually trigger PPM generation in one operation.
- Define preview/confirmation, eligibility validation, skipped/rejected schedules with reasons, duplicate protection, generated work-order references and audit history.
- Manual generation must remain available independently of the automatic PPM Trigger enable/disable state, subject to permissions and schedule validity, unless the user explicitly chooses a different rule.

**Generated PPM work orders**
- Automatically or manually generated PPM work orders must carry the applicable location hierarchy (Building → Floor → Zone → Space → Room, as applicable), asset details, PPM Schedule details, linked Procedure, tasks and safety checklist information.
- Define whether generated work-order fields are live references or execution snapshots. Preserve traceability to the originating PPM Schedule, target asset/location, procedure revision and occurrence.
- Define how a multi-asset schedule generates work orders: one per asset, one per location, grouped or another rule. This is a business decision that must be made explicitly; never assume one work order for multiple assets.
- Define work-order numbering, planned date, due date, assignment, priority, SLA applicability and generation audit details.

**Technician execution and evidence**
- On mobile login, the engineer/technician must be able to open the generated PPM work order and individually answer/tick each task or procedure item.
- Support task-level safety checklist completion, required answers/measurements, remarks and photo evidence, with configurable mandatory evidence rules.
- Capture before/after photographs for all applicable work orders, including PPM, and link photos to the correct work order/task/asset and actor.
- Define incomplete-task blocking rules, failed safety checks, defect creation, escalation and automatic creation/linking of corrective work orders.

**Operational views**
- Provide a PPM Schedule list/detail view with Last Service Date and Next Service Date.
- Provide a work-order calendar showing current/open and upcoming work orders with all relevant statuses.
- Provide a **52-week PPM Planner in Gantt-chart form** showing schedules across the 52-week planning horizon. Define whether it shows recurrence bars, individual forecast occurrences, work-order execution, resources, assets and conflicts; allow appropriate filtering, drill-down and rescheduling controls.
- Specify whether the 52-week horizon is rolling or fixed financial/calendar year and how it responds to schedule changes.

**Acceptance evidence:** Test automatic generation for Daily/Weekly/Monthly settings; enabled/disabled behaviour; manual multi-select generation; schedule recurrence and exceptions; multiple asset targeting; linked procedure revision; work-order location/detail propagation; task-by-task mobile completion; safety checklist outcomes; before/after photos; last/next service calculations; work-order calendar statuses; and the 52-week Gantt planner.

#### 3E. Priority Levels and SLA Management

**Priority Levels must be treated as a distinct first-class configuration capability**, not as an incidental field inside an SLA policy. The requirement has two related but separate parts: (1) define and govern the available Priority Levels; and (2) define SLA policies that use those levels.

**Priority Levels**
- Provide an administration/settings register to create, edit, activate/deactivate and order Priority Levels.
- Define the fields and governance needed for each level, such as stable code, display name, description, severity/rank, active status and effective dates. Visual colour/icon is optional UX and must not be used as the underlying severity logic.
- Define which work-order types can use each priority and whether priority choices are account-wide or configurable by site/service/contract.
- Define who may assign/change priority, whether changes require a reason/approval, and how changes are audited.
- Define whether a priority can be selected manually, assigned through triage/business rules, or both.

**SLA policy definition and matching**
- SLA Policies must be configurable separately for **internal teams** and **external teams** (vendors/contractors). Do not assume that one undifferentiated policy covers both populations.
- An SLA policy must be associated with a Priority Level. The policy designer must provide multiple condition selectors so policy applicability can be determined from the agreed context (candidate dimensions to assess include work-order type, service category, site/location, asset criticality/category, contract/service, performing team/vendor and customer/account service context).
- Define policy precedence and conflict resolution where more than one policy matches; reject ambiguous or overlapping policies at publish/activation unless a clear precedence rule exists.
- Determine whether a work order can carry both a client/internal service SLA and a separate contractor/vendor performance SLA simultaneously. Record this as an explicit business decision; do not silently overwrite one SLA when assignment changes.
- Define coverage calendar, business hours, weekends, public holidays, time zone, daylight-saving rules, pauses/exclusions, stop/reopen conditions, reassignment, cancellation and policy versioning.

**Four independent SLA breach clocks**
For each applicable policy and priority, configure the following breach types independently:
1. Response
2. Attend
3. Contain
4. Resolution

For each breach type, configure the target duration using **Days, Hours and Minutes** (or an equivalent unambiguous duration representation), with validation and zero/blank handling. Define the start event, completion/stop event, pause/resume conditions and what constitutes a breach. Do not assume the four stages share the same clock start or stop event.

**Automatic calculation when priority is assigned**
- When a user selects/assigns a Priority Level to a Work Order, the system must resolve the applicable internal or external SLA Policy using the configured conditions.
- It must automatically calculate and populate the **Expected Date & Time** for each applicable breach type: Response, Attend, Contain and Resolution.
- The expected deadline calculation must use the applicable policy duration and its calendar/time-zone rules. The policy and revision used must be traceable.
- Define what happens if priority, site, work-order type, contract, performing team/vendor or other condition changes after calculation: preserve the original SLA snapshot, recalculate with a controlled audit trail, apply prospectively, or require approval. Do not silently rewrite SLA history.
- Ensure the applicable expected deadlines are visible on the Work Order and available for filtering, dispatch, alerts and reporting.

**Actual-versus-expected result and breach outcome**
- During the Work Order journey, record the actual timestamp when each stage is crossed/completed.
- Compare the actual timestamp for each stage against its expected deadline and independently record **PASS** or **FAIL** for Response, Attend, Contain and Resolution.
- If an applicable stage remains incomplete after its deadline, it must become overdue/breached according to the agreed rule even if no completion timestamp exists yet. Define pending/running/paused/met/breached/excluded states so an unresolved clock is not incorrectly reported as passed.
- Retain expected deadline, actual event timestamp, duration, policy/revision, pause intervals, breach status and reason/evidence for each stage. Keep history immutable or append-only as appropriate; a later priority/policy change must not erase earlier performance.
- Show the individual stage outcomes and an overall SLA result on the Work Order. Define aggregation where one or more stages are not applicable or multiple SLA policies apply.
- Support alerts/escalations before and at breach thresholds, and SLA performance reporting by priority, work-order type, internal team, vendor/contractor, site and account.

**Existing design to reconcile, not presume sufficient:** `sla_policies`, `work_order_sla_events`, work orders, service requests, approval/workflow and automation structures. The existence of `sla_policies` or an event ledger does not prove that a configurable Priority Level register, policy condition selector, separate internal/external policies, four independently timed breach clocks, expected deadline fields, or stage-by-stage PASS/FAIL outcomes are fully represented. Verify the detailed Package 2C source blueprint and exact columns before proposing any schema amendment.

**Acceptance evidence:** Define priorities; match multiple conditions; verify internal and vendor/contractor policy selection; test all four clocks with durations expressed in days/hours/minutes; calculate expected dates/times when priority is assigned; test business calendars/pauses; record actual stage timestamps; verify each PASS/FAIL result and overdue behaviour; and prove priority/policy changes do not corrupt historical SLA results.

#### 3F. Stock Control, Inventory and Stores/Warehouse

The source explicitly requires these distinct, connected capabilities and each must be traceable as its own workflow/use case:

1. **Items** — item/spare-part/consumable catalogue, identifiers, descriptions, category, unit of measure and controlled item attributes.
2. **Inventory** — on-hand, available, reserved, allocated and in-transit quantities, stock visibility and valuation as applicable.
3. **Inventory Request** — request creation, requester, required date, item/quantity, destination/work order, approval and fulfilment status.
4. **Material Issued** — issue against an approved request, work order or authorized use; record store, item, quantity, recipient/custodian, issuer and timestamp.
5. **Material Return** — full/partial return, condition, return-to-stock/quarantine/scrap disposition, quantities and original issue traceability.
6. **Material Transfer** — authorized inter-store/warehouse transfers with dispatch, in-transit and receipt confirmation; preserve source/destination and quantity reconciliation.
7. **Store/Warehouse** — store/warehouse hierarchy, bins/locations, store custodians, access, stock ownership and operational controls.

Also assess replenishment, goods receipt, stock adjustment, reservation, cycle counts, batch/lot/serial/expiry tracking and procurement integration as supporting scope. Keep the original seven named capabilities visible in the traceability matrix; additional processes must not obscure them. Reconcile with existing items, storerooms, balances, transactions, procurement and work-order material entities. Verify each workflow's audit trail, account/site/store scope, approval, quantity/UOM integrity and stock-ledger effect.

#### 3G. Mobile and field operations

Define responsive browser/mobile app requirements and role-specific engineer/technician workflows. Mobile users must be able to open assigned work orders and PPM tasks, answer/tick individual procedure and safety-checklist items, capture required before/after photographs for all applicable work orders, add task-linked evidence/remarks and submit completion. Also assess offline scope, local data limits, synchronisation, conflict handling, retry/idempotency, annotations, signatures, barcode/QR scanning, GPS/location use, push notifications, security and lost-device behaviour. Separate mobile UI design from proven offline implementation.

#### 3H. Inspections, condition, compliance and fire/life safety

Define inspection regimes, schedules, templates, checklists, defect grading, condition assessment methodology, statutory/mandatory test records, failed-item actions, corrective work orders, evidence, certificate/document controls, compliance registers and dashboards. Identify specialist fire/life-safety equipment and testing requirements rather than assuming generic inspections fully cover them.

#### 3I. Capital planning, energy and sustainability

Specify long-range capital plans, condition/risk/criticality inputs, renewal forecasts, options, budget scenarios, funding, project approval and lifecycle cost analysis. Define energy/water/metering, interval data, utility billing, tariffs, emissions factors, targets, baselines and performance reporting.

#### 3J. Employee, client, subcontractor and workforce relationship management

Define the people/party model carefully so that a login identity, employee, client contact, contractor worker and subcontractor are not incorrectly treated as the same record.

- **Employees/workforce:** assess a native employee/workforce profile linked to user identity where applicable, including employee/staff reference, employing organisation, employment/engagement status, role, trade/skills, team, manager/supervisor, site/service assignment, competency, training, licence/certificate issue/expiry, shift/availability and work allocation. Define data minimisation, privacy classification, retention and restricted HR-field access. Do not assume `user_identities` or `account_memberships` alone constitute a full HR employee management system.
- **Clients:** support client organisations, client contacts/requesters, account/site/service relationships, service entitlements, nominated approvers, escalation contacts, client portal access and client-visible work-order/service-request status, subject to cross-account grants and data-authority rules.
- **Subcontractors and contractors:** support organisation/role profiles, onboarding/prequalification, scopes of work, approved sites, personnel/competency evidence, insurance/licence/certificate expiry, service performance, work assignments, permits, RAMS acknowledgements, access/induction and completion evidence. Distinguish the contracting organisation from each individual worker.
- **Workforce scheduling:** evaluate team/technician availability, skills/trade matching, shift patterns, leave/unavailability integration, workload/capacity and dispatch planning. Decide what is native versus HR/workforce-system integration.
- **Fleet, furniture and key management:** determine native lifecycle depth versus governed Custom Entity or integration. Full fleet capabilities should assess vehicle/plant registration, assignment, inspections, servicing, fuel/usage and disposal; furniture should assess inventory, location, assignment, movement and condition; key management should assess key register, access/custody, issue, return, loss and audit.

Decision criteria include operational volume, regulatory/safety significance, lifecycle complexity, custody, approvals, reporting, cross-module relationships and whether another system remains authoritative. Do not assume all these capabilities are included merely because Organisations, Contacts, Teams, User Identities or Custom Entities exist.

#### 3K. Documents, integrations and reporting

Define document classification, revision, approvals, retention, drawing-specific metadata, links, evidence attachments and offline access. Specify document templates, certificates, signed acknowledgements and controlled version snapshots for issued permits/RAMS/PPM procedures. Specify web-service/API, identity, CAD/BIM, ERP/finance, HR, BMS/IoT, access-control and notification integrations only where required. Define operational reports, role dashboards, KPIs, exports, audit and cross-account data boundaries.

#### 3L. Mobilization Planner and Mobilization Gantt

Provide a structured Mobilization Planner for new FM contracts, new sites, contract takeovers, service commencement, major scope changes and demobilization where applicable.
- Define mobilization templates/work packages for people, assets, equipment, inventory, subcontractors, permits/licences, statutory documents, site information, drawings/As-Builts, IT/access, training/induction, PPM setup, helpdesk/customer-service setup, emergency arrangements and client handover.
- Each activity should support owner/responsible party, predecessor/dependency, planned start/finish, actual start/finish, duration, milestone, status, progress, priority, evidence, comments, risk/issue, approval and accountable organisation/team.
- Provide a Mobilization Gantt chart with dependency lines, milestones, critical path/at-risk tasks, baseline versus forecast versus actual dates, progress, filters and drill-through to the related work package/record.
- Support reusable templates, multiple mobilization projects, stage gates/readiness criteria, RAG/status rules, overdue alerts, resource constraints and auditable changes to baselines.
- Link mobilization activities to contracts, sites, projects, assets, staff, vendors/subcontractors, inventory, documents, PPM schedules, permits and client approvals.
- Define demobilization/exit tasks, asset and key returns, stock reconciliation, documentation handover, open work orders, data handback and final acceptance where relevant.

**Module fit:** Operational contract mobilization belongs primarily with Module 08 Vendors, Contracts & Service Providers; use Module 10 project planning/Gantt foundations where suitable. It is a capability/workspace, not a new module. Verify whether existing project/task/milestone entities can support it cleanly or require a controlled extension.

#### 3M. Governance Matrix, responsibility and approval authority

Specify a configurable Governance Matrix that makes operational accountability and decision rights explicit. At minimum assess:
- RACI/responsibility by process, activity, role, organisation, account, site and service/contract scope;
- who may request, create, review, verify, approve, reject, assign, execute, close, reopen and audit each record/process;
- delegated authority and monetary/operational approval thresholds, duration/expiry and substitute/delegation rules;
- segregation-of-duties conflicts, maker-checker/dual control and exception approval;
- approval routing, quorum where applicable, escalation, timeout, fallback and escalation owner;
- contractor/client/FM-provider responsibility boundaries and cross-account visibility;
- versioning, effective dates, publishing/approval, change history and audit reporting.

The matrix must be understandable to administrators and operational managers, searchable/exportable and connected to workflow/approval definitions, permissions, role/permission sets and access simulation. It must not replace or bypass server-side authorization, PostgreSQL RLS, field-level security or the approved account/federation model. Confirm whether the user's intended “Governance Matrix” means primarily RACI, authority/approval matrix, permissions matrix or a combined governed model; plan for a combined model with separately identifiable views unless a narrower scope is agreed.

**Module fit:** Governance configuration and administration in Module 14; process ownership in each operational module; cross-cutting reports in Module 13.

#### 3N. Facility and equipment booking

**Facility/space booking** should assess room, meeting space, hall, desk, parking, amenity and other bookable facility resources as applicable. Define availability, capacity, equipment/services, opening hours, blackout periods, recurring bookings, lead time, approval, cancellation, check-in/check-out, no-show and conflict prevention. Link bookings to the canonical Site/Building/Floor/Zone/Space/Room hierarchy, requester/organisation, visitor where relevant and service requests/charges where in scope.

**Equipment booking** should assess reservable equipment/portable assets, availability calendars, eligibility/competency, requested period, approvals, collection/issue, custody, return, condition at issue/return, maintenance/out-of-service blocks, late return, loss/damage and utilization reporting. Distinguish a booking reservation from stock issue/consumption and from permanent asset transfer.

**Module fit:** Space/facility booking primarily Module 03; shared workplace services and equipment checkout may sit in Module 09, with bookable asset availability linked to Module 04. Reconcile existing `reservations` and space/asset data before proposing a separate booking schema.

#### 3O. Visitor Management

Specify visitor pre-registration/invitation, host/sponsor, visitor type/purpose, destination/site, expected arrival/departure, approval, check-in/check-out, pass/badge status, host notification, visitor log, contractor/vendor worker distinction, safety induction/acknowledgement, emergency muster/evacuation information and retention/privacy controls. Define walk-in handling, denied/cancelled visits, multiple visitors/groups, repeat visitors, access-control integration and audit. Do not expose employee, client or visitor personal data outside authorized roles.

**Module fit:** Module 09 Workplace Services, integrated with Module 08 contractors/vendors and Module 11 safety/emergency processes. Verify the existing visitor register/event structures and determine whether they cover full reception, pre-registration and access workflows.

#### 3P. Utility Management

Specify an operational Utility Management capability spanning electricity, water, gas, chilled water, district cooling/heating and other account/site-specific utilities where applicable:
- utility accounts, suppliers, service agreements, supply points, meters/submeters and meter-to-site/building/space/asset relationships;
- meter installation/commission/removal and change history; manual, imported and automated/IoT readings with validation, estimated/actual flags and anomaly handling;
- tariff/rate schedules, time-of-use, demand charges, taxes/fees, billing periods, invoices, payment/variance reconciliation and cost allocation;
- consumption, demand, cost, intensity and emissions analysis by account/site/building/area/tenant/asset as authorized;
- budgets, forecasts, targets, baselines, exceptions, alerts, leak/abnormal-consumption detection and corrective actions;
- utility supplier/client/landlord responsibility and meter reading/cost allocation across occupied premises;
- audit trail, data quality, units/conversions, time zones, currency and reporting rules.

**Module fit:** Module 12 Energy & Sustainability, linked to Module 02 locations, Module 04 assets, Module 13 reporting and relevant occupancy/contract records. Existing meters, readings, tariffs, utility bills, interval readings, emission factors and sustainability targets are foundations to verify; their presence does not prove end-to-end utility-account, invoice, allocation and analytics workflows.

#### 3Q. Customer Service, Service Catalogue and linked sub-services

Specify Customer Service as an operational intake and service-fulfilment capability, not merely a work-order type label:
- channels for portal, mobile, email/API, telephone/manual entry and other approved intake sources;
- requester/client/contact, organisation, service entitlement, site/location, subject, description, attachments, impact/urgency, category/subcategory, service type, priority and status;
- a governed Service Catalogue with parent categories, subcategories, service items, sub-services and explicit parent/child or related-service links; define whether “sub-links” means subcategories, dependent services, bundled services or linked child requests and keep that interpretation as a decision item;
- catalogued request forms, eligibility, required information, service hours, routing, assignment, approval, SLA and escalation;
- parent request and child/sub-request relationships, linked work orders, tasks, bookings, assets, incidents, permits and documents;
- communication history, requester updates, comments, attachments, satisfaction/feedback, closure confirmation, reopening and audit;
- client-visible versus internal-only fields and progress status, with account/cross-account authorization enforced.

Clarify the relationship among Customer Service request, Service Request, Work Order and any child request: define canonical records and avoid duplicate records for the same customer issue. A Customer Service work-order type may be one execution path, but it should not replace the service-request intake and tracking model.

**Module fit:** Module 05 Service Desk & Maintenance for intake/triage/work-order fulfilment; Module 09 Workplace Services for relevant employee-facing services; Module 08 for contractual/client service context; Module 14 for catalogue/forms configuration.

#### 3R. QHSE, Permit to Work, Risk Assessment, Method Statements and Incident Management

Treat QHSE (Quality, Health, Safety and Environment) as an integrated operational governance domain, with specialized records and workflows. It must not be reduced to generic attachments or checkboxes.

**Permit to Work (PTW)**
- Provide a governed Permit Type/Template catalogue and separate configurable forms for applicable trades and hazardous activities, such as HVAC/mechanical, electrical, plumbing, hot work, confined space, work at height, lifting/hoisting, excavation and other account/site-specific categories.
- Each permit template must define scope, location, equipment/asset, work window/validity, performing organisation, supervisor, workers, trade/competency requirements, hazards, controls, required isolations/LOTO, PPE, emergency arrangements, attachments and mandatory acknowledgements as appropriate.
- Support request, risk review, approval, issue, active, suspend, resume, extend, hand-back, close and cancellation states with named issuer/acceptor and time-stamped audit trail.
- Define permit conflict checks (e.g. overlapping work, simultaneous operations, shared area/asset, isolation dependencies), expiry alerts, extension approvals and hand-back verification.
- HVAC/electrical/plumbing and other trade-specific forms must be independently configurable and governed through the approved No-Code form/template architecture, while high-risk validation and approval rules remain server-side and non-bypassable.

**Risk Assessment and Method Statement (RAMS)**
- Provide separate but linked Risk Assessment and Method Statement records/templates, including task steps, hazards, initial risk, likelihood/severity matrix, controls, residual risk, responsible person, approval/review, revision, validity and evidence.
- Link RAMS to work orders, PPM jobs where appropriate, projects, contractor/subcontractor, work location, asset and PTW. Preserve the exact approved revision used for the work.
- Support worker briefings/toolbox talks, acknowledgements, competency checks, stop-work/escalation and reassessment when scope/conditions change.

**Incident reporting and investigation**
- Capture incidents, near misses, injuries, property damage, environmental events, unsafe conditions/acts, quality non-conformities and other defined event types.
- Capture event date/time/location, involved parties/organisation, event classification/severity, immediate actions, evidence/photos/documents, witnesses where authorized, notification/escalation, investigation, root cause, corrective/preventive actions, owner, due dates, approval and closure verification.
- Link incidents to assets, work orders, permits, RAMS, inspections, sites, contractors and relevant projects. Preserve confidentiality and restricted access for sensitive cases.

**QHSE governance**
- Assess quality audits, safety observations, environmental inspections, non-conformance records, corrective/preventive action (CAPA), compliance obligations, statutory certificates, training/competence, contractor prequalification and QHSE performance dashboards.
- Define severity, investigation, escalation and regulatory/reportable-event decision rules by jurisdiction/account; do not hard-code jurisdiction-specific legal obligations before requirements are confirmed.

**Module fit:** Module 11 Safety & Risk Management is the primary domain; Module 06 inspections/compliance, Module 05 work orders, Module 08 vendors/subcontractors and Module 14 form/workflow governance are integrated participants. Existing risk assessments, permits-to-work, incidents/incident actions, corrective actions, inspections, compliance obligations and documents must be checked at detailed blueprint and workflow level before determining gaps.

**Deliverable:** Functional capability specifications and acceptance scenarios for every domain above, with original-source requirements traceable to stable IDs, exact existing design references, gaps, unresolved decisions and proposed module ownership.

### Workstream 4 — Architecture and No-Code fit assessment

For every requirement, decide whether it should be delivered through:
- native specialized domain functionality;
- a shared platform service;
- the No-Code Studio (forms, layouts, workflows, rules, automation, custom entities, reports, permissions and publishing);
- a customer-specific Custom Entity/field/relationship; or
- an integration.

Preserve all ten mandatory No-Code capabilities. The No-Code layer must configure and extend the product; it must not be used to disguise missing core transaction models or bypass server-side authorization and RLS.

Cross-cutting services to assess once and reuse: drawing/spatial viewer; asset identity and relationship service; document/evidence service; notification service; scheduling/automation; workflow/approval engine; Governance Matrix/authority resolution; calendar/Gantt planning component; search/record linking; mobile/offline sync; visitor/access-control integration; utility data ingestion; audit/event service; and reporting semantics.

**Deliverable:** Target capability architecture and explicit native-vs-No-Code-vs-integration decisions.

### Workstream 5 — Database impact and controlled Stage 2 change assessment

For each requirement, classify database impact:

- **DB-0:** No schema impact; existing model is sufficient.
- **DB-1:** Existing tables appear sufficient, but constraints, indexes, views, event semantics or Stage 4 implementation details need specification.
- **DB-2:** Logical schema amendment required (new/changed columns, relationships, constraints or tables).
- **DB-3:** External storage/service/integration design required, with PostgreSQL metadata and links as appropriate.
- **DB-4:** Further discovery required before impact can be determined.

For every DB-2 proposal, explicitly examine asset lifecycle/transfer and condition-survey records; asset-to-work-order/PPM/inspection/project/RAMS/PTW links; mobilization work packages/dependencies; governance/RACI/authority relationships; employee-versus-user and contractor-worker identity distinctions; facility/equipment bookings and availability locks; visitor pre-registration/events; utility accounts/meters/readings/billing/allocation; parent-child service catalogue and customer-service request relationships; and QHSE/incident/permit/RAMS evidence retention. Reuse existing typed relationships and ledgers where appropriate, but do not force unlike business concepts into generic polymorphic or Custom Entity structures merely to avoid schema change.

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
- Shared drawing/spatial, asset relationship, mobile evidence, calendar/Gantt, governance, document, visitor, utility-ingestion and service-catalogue services should be planned as reusable capabilities, not duplicated separately inside each module. Mobilization planning should be owned by Module 08 with reusable project/Gantt capabilities from Module 10; QHSE/PTW/RAMS/incident workflows should be owned by Module 11 with work-order, inspection and contractor integrations.
- Every feature must have acceptance scenarios, test data, authorization tests, failure behaviour and completion evidence.

**Deliverables:** Updated traceable roadmap delta, dependency map, acceptance-test catalogue and release readiness checklist.

## 4A. Explicit requirement checklist captured from the original Work Order, PPM, Priority/SLA and Stock Control paragraphs

The following checklist is a mandatory minimum traceability baseline. Each line must become one or more individually numbered atomic requirements in the Legacy CAFM Requirements Register. The IDs below are grouping IDs for planning; the final register may assign child IDs while retaining these parent groupings.

### Work Orders

- `LEG-WO-01` — Select a work-order type at creation: Reactive, Corrective, Rectification, Inspection or Customer Service.
- `LEG-WO-02` — Provide separate design/configuration/creation of the form for each work-order type.
- `LEG-WO-03` — Reactive work orders capture requester details.
- `LEG-WO-04` — Reactive work orders capture the approved hierarchical location details: Building, Floor, Zone, Space and Room.
- `LEG-WO-05` — Reactive work orders support asset retrieval/selection by Asset Category, Asset Subcategory, Asset Name and Asset Reference Code.
- `LEG-WO-06` — Link the selected asset to the reactive work order with validation and traceability.
- `LEG-WO-07` — Support before and after photographs for all applicable work-order types, not only PPM.
- `LEG-WO-08` — Provide a work-order calendar showing current/open and upcoming work orders across relevant statuses.

### PPM Schedule, Trigger, Procedure and Execution

- `LEG-PPM-01` — PPM Work Orders originate from PPM Schedules.
- `LEG-PPM-02` — PPM Schedules link to PPM Procedures, tasks and checklists.
- `LEG-PPM-03` — PPM Procedures define maintenance jobs/tasks and safety checklists.
- `LEG-PPM-04` — Automatic PPM generation creates Work Orders from eligible schedules.
- `LEG-PPM-05` — Generated PPM Work Orders carry the applicable Building/Floor/Zone/Space/Room details.
- `LEG-PPM-06` — Generated PPM Work Orders carry Schedule and Procedure/task/checklist details and preserve revision/occurrence traceability.
- `LEG-PPM-07` — Provide a settings area named **PPM Trigger**.
- `LEG-PPM-08` — PPM Trigger has a master automatic-generation enable/disable control.
- `LEG-PPM-09` — PPM Trigger frequency includes Daily, Weekly and Monthly.
- `LEG-PPM-10` — PPM Trigger supports trigger-day selection.
- `LEG-PPM-11` — PPM Trigger supports trigger-time selection.
- `LEG-PPM-12` — Authorized users can filter/search PPM Schedules, select multiple schedules and manually trigger generation.
- `LEG-PPM-13` — PPM Schedule list/detail includes Last Service Date.
- `LEG-PPM-14` — PPM Schedule list/detail includes Next Service Date.
- `LEG-PPM-15` — PPM Schedule creation supports multiple asset selection.
- `LEG-PPM-16` — PPM Schedule creation supports selection of predefined Procedures/tasks/checklists.
- `LEG-PPM-17` — Define and support the agreed full set of PPM scheduling/recurrence options.
- `LEG-PPM-18` — Engineers/technicians can individually answer/tick each PPM procedure/task/checklist item on mobile.
- `LEG-PPM-19` — Individual PPM tasks/checklist items can capture linked photo evidence on mobile.
- `LEG-PPM-20` — Provide a 52-week PPM Schedule planner in Gantt-chart format.

### Priority Levels and SLA Policies

- `LEG-SLA-01` — Provide configurable Priority Levels as a separate governed configuration/register.
- `LEG-SLA-02` — Priority Levels are selectable/assignable on Work Orders and drive SLA policy resolution.
- `LEG-SLA-03` — Define SLA Policies separately for internal teams.
- `LEG-SLA-04` — Define SLA Policies separately for external teams, including vendors/contractors.
- `LEG-SLA-05` — Associate SLA Policies with Priority Levels.
- `LEG-SLA-06` — SLA policy conditions support multiple condition selectors.
- `LEG-SLA-07` — SLA policies define a Response breach target.
- `LEG-SLA-08` — SLA policies define an Attend breach target.
- `LEG-SLA-09` — SLA policies define a Contain breach target.
- `LEG-SLA-10` — SLA policies define a Resolution breach target.
- `LEG-SLA-11` — Each breach target is configurable in Days, Hours and Minutes.
- `LEG-SLA-12` — Assigning/selecting a Priority Level on a Work Order automatically calculates the expected Response, Attend, Contain and Resolution deadline date/time, as applicable.
- `LEG-SLA-13` — Store/display the expected SLA deadlines on the Work Order with traceability to the selected policy/revision.
- `LEG-SLA-14` — Record the actual timestamp when each SLA stage is crossed/completed.
- `LEG-SLA-15` — Compare each actual timestamp with its corresponding expected deadline.
- `LEG-SLA-16` — Independently record PASS/FAIL for Response, Attend, Contain and Resolution.
- `LEG-SLA-17` — Record a failure/breach when an applicable stage remains incomplete past its deadline.
- `LEG-SLA-18` — Preserve stage-level expected/actual values and results through later priority, assignment or policy changes.

### Stock Control

- `LEG-STK-01` — Items catalogue.
- `LEG-STK-02` — Inventory/stock visibility and balance control.
- `LEG-STK-03` — Inventory Request workflow.
- `LEG-STK-04` — Material Issued workflow.
- `LEG-STK-05` — Material Return workflow.
- `LEG-STK-06` — Material Transfer workflow.
- `LEG-STK-07` — Store/Warehouse management.

**Completeness rule:** The final register must show a trace for every ID above, including an explicit disposition if the user chooses not to include a requirement. Do not silently merge a requirement into a broad phrase such as “PPM covered”, “SLA covered” or “Inventory covered”.

## 4B. Additional requirements raised for Asset Management and enterprise FM operations

The following requirement IDs are added from the user's latest instructions. Treat them as explicit requirements for reconciliation, not assumptions that the current application or approved schema already supports them. Break compound IDs into smaller atomic requirements in the final Master Requirements Register while retaining these group IDs as parent references.

### Asset Management, asset information and asset lifecycle

- `LEG-AST-01` — Expand asset information capture materially beyond the current prototype, with category/subcategory-driven technical and operational data requirements.
- `LEG-AST-02` — Support asset identity and reference, serial/tag/QR/barcode, manufacturer/model, technical attributes and supporting documents.
- `LEG-AST-03` — Support asset parent/child/component/system relationships.
- `LEG-AST-04` — Capture installation, commissioning, age, expected life, warranty and ownership/operator/custodian details as applicable.
- `LEG-AST-05` — Capture current location in the approved hierarchy and maintain complete asset location history.
- `LEG-AST-06` — Support controlled asset transfer between locations/places, including multi-level moves, approvals, dispatch/receipt, condition and custody.
- `LEG-AST-07` — Provide asset deep links to Work Orders and PPM Schedules/generated PPM Work Orders.
- `LEG-AST-08` — Provide related-record navigation between assets, drawings, locations, inspections, condition surveys, projects, incidents, permits and utility records as applicable.
- `LEG-AST-09` — Capture full asset lifecycle events from acquisition/commissioning through operation, maintenance, upgrade, replacement and disposal.
- `LEG-AST-10` — Provide asset condition survey/assessment with templates, ratings, defects, recommendations, evidence, survey history and next due date.
- `LEG-AST-11` — Link condition findings to corrective work orders, risk records, projects and capital renewal recommendations.
- `LEG-AST-12` — Provide an Asset Lifecycle Planner/forecast with expected life, condition, criticality, risk, replacement forecast, projected costs and planned interventions.
- `LEG-AST-13` — Retain audit history and enforce correct permissions on asset information, movements and lifecycle changes.

### Expanded Work Order and PPM information

- `LEG-WO-09` — Define a comprehensive common Work Order data model covering source, requester, classification, priority, location, asset, assignment, schedule, execution, labour, materials, cost, evidence, quality review and closure.
- `LEG-WO-10` — Capture diagnosis/problem, cause, failure mode, remedy/action, defect and resolution details where relevant.
- `LEG-WO-11` — Link Work Orders to applicable PTW, risk assessment, method statement/RAMS, incident, inspection and corrective action records.
- `LEG-WO-12` — Capture responsible internal team and/or external vendor/subcontractor, named supervisor/technicians, assignment and handover history.
- `LEG-WO-13` — Capture planned/actual dates, work duration, downtime, labour/time, materials and cost details.
- `LEG-WO-14` — Support configurable closure validation, quality review, requester confirmation, reopen and cancellation reasons.
- `LEG-WO-15` — Preserve complete status, assignment, priority, SLA and operational audit history.
- `LEG-PPM-21` — Enrich PPM Schedule and Procedure data with all applicable asset, location, technical, frequency, task, checklist, safety, assignment and evidence information.
- `LEG-PPM-22` — Preserve PPM Schedule, Procedure revision, target asset/location and generated occurrence/work-order lineage.
- `LEG-PPM-23` — Make PPM execution results and service history visible from both asset and PPM Schedule records.

### Mobilization Planner

- `LEG-MOB-01` — Provide a Mobilization Planner for new contracts/sites, FM service transitions, takeover and service commencement.
- `LEG-MOB-02` — Support reusable mobilization plans/templates and work packages.
- `LEG-MOB-03` — Track activities, owners, responsible organisations, dates, durations, milestones, dependencies, progress and status.
- `LEG-MOB-04` — Provide a Mobilization Gantt chart with dependency lines, milestones, baseline/forecast/actual dates and progress.
- `LEG-MOB-05` — Link mobilization activities to contracts, sites, employees, clients, vendors/subcontractors, assets, inventory, drawings, documents, PPM, permits, training and approvals.
- `LEG-MOB-06` — Support risks/issues, readiness gates, overdue alerts, approvals, handover evidence and auditable baseline changes.
- `LEG-MOB-07` — Assess demobilization/exit planning and return/handover controls.

### Governance Matrix

- `LEG-GOV-01` — Provide a configurable Governance Matrix for FacilityFlow operational processes.
- `LEG-GOV-02` — Define responsibility/decision rights using RACI or equivalent role/activity mapping.
- `LEG-GOV-03` — Define authority to request, create, review, approve, reject, assign, execute, close and audit activities.
- `LEG-GOV-04` — Define delegated authority, approval thresholds, substitutes, effective dates and expiry.
- `LEG-GOV-05` — Enforce segregation of duties, maker-checker, escalation and exception approval.
- `LEG-GOV-06` — Support internal, client, FM-provider, vendor and subcontractor responsibility boundaries.
- `LEG-GOV-07` — Version, publish, audit, search and report governance matrices and their changes.
- `LEG-GOV-08` — Integrate governance decisions with roles/permission sets, workflow/approval policies and server-side enforcement without replacing RLS/FLS.

### QHSE, Permit to Work, Risk Assessment, Method Statement and incidents

- `LEG-QHSE-01` — Provide QHSE processes for Quality, Health, Safety and Environment.
- `LEG-QHSE-02` — Provide configurable Permit to Work templates/forms for each applicable trade/activity, including HVAC, electrical and plumbing.
- `LEG-QHSE-03` — Support additional permit types/hazardous activities as approved, with their own mandatory fields, checks and approvals.
- `LEG-QHSE-04` — Link permits to work orders, PPM/jobs where applicable, locations, assets, contractors and work windows.
- `LEG-QHSE-05` — Capture permit hazards, precautions/controls, isolations, PPE, emergency arrangements, validity and issue/acceptance/closure evidence as relevant.
- `LEG-QHSE-06` — Provide Risk Assessment records/templates with hazard identification, risk rating, controls, residual risk, review and approval.
- `LEG-QHSE-07` — Provide Method Statement records/templates describing task sequence, resources, controls and safe execution method.
- `LEG-QHSE-08` — Link approved Risk Assessments and Method Statements as RAMS to the applicable work order/project/permit and preserve the used revision.
- `LEG-QHSE-09` — Provide incident reports for incidents, near misses, unsafe conditions, injury/property damage/environmental events as configured.
- `LEG-QHSE-10` — Support incident evidence, classification/severity, investigation, root cause, corrective/preventive actions, ownership and closure verification.
- `LEG-QHSE-11` — Link incidents and corrective actions to relevant assets, work orders, permits, RAMS, inspections, contractors and sites.
- `LEG-QHSE-12` — Support quality audits, observations, non-conformities, CAPA and QHSE reporting.
- `LEG-QHSE-13` — Support contractor/subcontractor competency, training, licence/certificate and induction checks relevant to permitted work.

### Employee, client, subcontractor and workforce management

- `LEG-WF-01` — Distinguish login/user identity, employee/workforce profile, client contact, contractor worker and subcontractor personnel.
- `LEG-WF-02` — Define employee/workforce information, role/trade, skills, competency, certificates/training, team, supervisor, assignment and availability where in scope.
- `LEG-WF-03` — Manage client organisations/contacts, requesters, service entitlements, approvers, escalation contacts and portal visibility.
- `LEG-WF-04` — Manage contractor/subcontractor organisations and their personnel separately, including onboarding/prequalification and approved scopes/sites.
- `LEG-WF-05` — Track contractor/subcontractor insurance, licences, qualifications, training and expiry evidence where applicable.
- `LEG-WF-06` — Link workforce/client/subcontractor records to work orders, mobilization, permits, RAMS, bookings, visitors and governance.
- `LEG-WF-07` — Define workforce scheduling/competency matching and decide native delivery versus HR/workforce integration.

### Facility and equipment booking

- `LEG-BKG-01` — Provide facility/space booking for approved bookable locations/resources.
- `LEG-BKG-02` — Support availability, capacity, hours, blackout periods, recurrence and booking conflict prevention.
- `LEG-BKG-03` — Support requester/organisation, approval, cancellation, check-in/out, no-show and audit.
- `LEG-BKG-04` — Provide equipment booking/reservation with availability, eligibility, requested period and approval.
- `LEG-BKG-05` — Support equipment issue/collection, custody, return, condition, late return, loss/damage and audit.
- `LEG-BKG-06` — Prevent bookings that conflict with maintenance, PPM, asset unavailability or another reservation.
- `LEG-BKG-07` — Link facility/equipment bookings to space hierarchy, assets, service requests, visitors and services as applicable.

### Visitor Management

- `LEG-VIS-01` — Provide visitor pre-registration/invitation and walk-in registration.
- `LEG-VIS-02` — Capture host/sponsor, organisation, visitor type/purpose, destination and expected visit window.
- `LEG-VIS-03` — Support approval, check-in/check-out, pass/badge status and host notification.
- `LEG-VIS-04` — Support visitor/group and contractor/vendor visitor scenarios.
- `LEG-VIS-05` — Support required safety induction/acknowledgement and emergency muster information.
- `LEG-VIS-06` — Maintain visitor event history, audit, privacy controls and retention policy.
- `LEG-VIS-07` — Assess access-control integration and emergency/evacuation reporting.

### Utility Management

- `LEG-UTL-01` — Manage utility accounts, suppliers, service agreements and supply points.
- `LEG-UTL-02` — Link meters/submeters to utility, site, building, space, tenant/occupier and asset as appropriate.
- `LEG-UTL-03` — Capture manual/imported/automated meter readings with validation and reading history.
- `LEG-UTL-04` — Manage tariffs/rate schedules and billing periods.
- `LEG-UTL-05` — Capture utility bills, charges, taxes/fees, variances and reconciliation.
- `LEG-UTL-06` — Analyse utility consumption, demand, cost and emissions by authorized dimensions.
- `LEG-UTL-07` — Support budgets, forecasts, targets, baselines, anomalies, alerts and corrective actions.
- `LEG-UTL-08` — Support utility cost allocation/responsibility among owner, FM provider, client and occupiers where required.
- `LEG-UTL-09` — Integrate relevant BMS/IoT/meter data sources with data-quality and audit controls.

### Customer Service and service sub-links

- `LEG-CS-01` — Provide an end-to-end Customer Service intake and fulfilment capability separate from merely choosing a Customer Service Work Order type.
- `LEG-CS-02` — Support request channels, requester/client details, service entitlement, location, category, priority, attachments and status.
- `LEG-CS-03` — Provide a governed Service Catalogue with parent categories, subcategories, service items and linked sub-services.
- `LEG-CS-04` — Support parent/child or related service requests and define the meaning of “sub-links” precisely.
- `LEG-CS-05` — Configure request-specific forms, routing, approvals, SLA, assignment and service hours.
- `LEG-CS-06` — Link service requests to work orders, tasks, bookings, assets, incidents, permits and documents.
- `LEG-CS-07` — Provide communication history, status updates, customer feedback, closure confirmation, reopening and audit.
- `LEG-CS-08` — Enforce client-visible/internal-only data boundaries and authorized cross-account access.

**Interpretation note:** “Customer service and sub links” is provisionally interpreted as a hierarchical Service Catalogue with parent categories/subcategories/service items and linked child/sub-service requests. Confirm the intended meaning during source-requirement review rather than silently narrowing it.

## 5. Master deliverables

1. `Legacy_CAFM_Requirements_Register.md` — atomic source requirements and source coverage.
2. `FacilityFlow_Legacy_Requirements_vs_Application_Traceability_Matrix.md` — actual application status and evidence.
3. `FacilityFlow_Capability_Coverage_and_Gap_Assessment.md` — architecture, database, No-Code, security and functional gaps.
4. `FacilityFlow_Work_Order_PPM_Priority_and_SLA_Functional_Specification.md` — separately specified work-order types/forms, PPM Schedule/Trigger/Procedure execution, Priority Levels and four-stage SLA outcomes.
5. `FacilityFlow_Domain_Functional_Specifications.md` — detailed behaviours and acceptance criteria for agreed domains.
6. `FacilityFlow_Native_NoCode_Integration_Decision_Register.md` — delivery pattern for each capability.
7. `FacilityFlow_Database_Impact_Register.md` — DB-0 to DB-4 classifications and dependencies.
8. `FacilityFlow_Stage2_Baseline_Change_Requests.md` — only justified proposed schema amendments.
9. `FacilityFlow_Stage3_Security_Delta_Register.md` — RLS, FLS, permissions, audit, federation and worker impacts.
10. `FacilityFlow_Roadmap_and_Acceptance_Delta.md` — module/milestone ownership and testable exit criteria.
11. `FacilityFlow_Pre_Database_Readiness_Report.md` — consolidated recommendation and formal gate checklist.
12. `FacilityFlow_Asset_Management_and_Lifecycle_Functional_Specification.md` — asset data model, location transfers, condition survey, lifecycle planner and cross-module relationships.
13. `FacilityFlow_Mobilization_and_Governance_Functional_Specification.md` — mobilization lifecycle/Gantt, governance matrix, responsibilities and authority.
14. `FacilityFlow_QHSE_PTW_RAMS_and_Incident_Functional_Specification.md` — trade-specific permits, risk assessment, method statements, incident reporting and QHSE.
15. `FacilityFlow_Workforce_Client_Subcontractor_and_Visitor_Specification.md` — employee/party distinction, contractor onboarding, workforce and visitor workflows.
16. `FacilityFlow_Booking_Utility_and_Customer_Service_Specification.md` — facility/equipment booking, utility management and service catalogue/parent-child links.
17. `FacilityFlow_Expanded_Operations_Acceptance_Catalogue.md` — end-to-end acceptance scenarios covering assets, work orders, PPM, mobilization, QHSE, bookings, visitors, utilities and customer service.

The Persistent Working File should be updated during the work so long-running analysis can resume without losing decisions. Published GitHub copies remain manually maintained by the user; no synchronization should be assumed.

## 6. Master traceability matrix — required columns

At minimum:

- Requirement ID
- Original source section
- Original requirement grouping (e.g., Work Order Type, PPM Trigger, Priority Levels, SLA Breach Type, Inventory Request)
- Source completeness status / source line or paragraph reference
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
- Priority-level configuration coverage
- SLA policy audience (internal / vendor / contractor)
- SLA breach-clock coverage (Response / Attend / Contain / Resolution)
- Expected deadline / actual timestamp / PASS-FAIL evidence
- PPM Trigger settings and execution evidence
- Manual multi-schedule generation evidence
- PPM Schedule last/next service date evidence
- PPM Procedure/task/safety checklist evidence
- Before/after photo and mobile task-level evidence
- Calendar and 52-week Gantt coverage
- Asset information depth/category-specific fields
- Asset transfer/custody/location-history evidence
- Asset lifecycle and condition-survey evidence
- Asset lifecycle planner/replacement forecast coverage
- Asset-to-work-order/PPM/inspection/project/permit links
- Mobilization package/task/dependency/Gantt evidence
- Governance/RACI/authority/SoD evidence
- PTW trade/template type and approval evidence
- Risk Assessment / Method Statement / RAMS revision evidence
- Incident/QHSE/CAPA evidence
- Employee/client/contractor/subcontractor identity and relationship evidence
- Facility booking and equipment booking evidence
- Visitor pre-registration/check-in/out/induction evidence
- Utility account/meter/reading/tariff/bill/allocation evidence
- Customer Service/service catalogue/sub-service/parent-child linkage evidence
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

Native domain modelling should be strongly favoured for asset lifecycle and transfers, work orders/PPM, inventory transactions, SLA clocks, permits/RAMS, incidents/CAPA, bookings with resource locks, visitor event/custody records, utility billing/consumption ledgers and customer-service request relationships where transactional integrity, traceability, safety or regulatory significance is high. No-Code should configure forms, layouts, rules, workflow, approvals, schedules, templates and reporting around these native capabilities, not replace their essential typed records and invariants.

## 8. Pre-database approval gates

Physical database creation may be considered only when all applicable gates are satisfied:

1. Full legacy requirement source captured and 100% traced.
2. Every requirement has an evidence-backed coverage status.
3. All critical/high functional gaps have an agreed disposition.
4. Drawing/CAD/BIM, Asset Management/lifecycle, transfers/condition surveys, Work Orders, PPM, Priority/SLA, Inventory, Mobilization, Governance Matrix, PTW/RAMS/QHSE/incidents, workforce/clients/subcontractors, facility/equipment booking, Visitor Management, Utility Management, Customer Service and mobile domain specifications are complete to the agreed scope.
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
- Do not infer a complete CAD/BIM, offline-mobile, Asset Lifecycle Planner, mobilization Gantt, Governance Matrix, trade-specific PTW/RAMS, QHSE/incident, fleet, employee, client/subcontractor, facility/equipment booking, Visitor Management, Utility Management or Customer Service solution from a placeholder, generic table or Custom Entity example.

## 9A. Updated module ownership map for the newly raised capabilities

| Capability | Primary FacilityFlow module | Integrated modules / shared services | Planning rule |
|---|---|---|---|
| Asset information, hierarchy, transfer, lifecycle and condition survey | M04 Asset Management | M02 locations/drawings; M05 work orders/PPM; M06 inspections; M10 projects; M12 utilities; M13 reporting | Native asset domain; shared location/drawing/record-link services |
| Detailed Work Orders, PPM, Priority and SLA | M05 Service Desk & Maintenance | M04 assets; M06 inspections; M07 inventory; M08 contractors/contracts; M11 QHSE; M14 No-Code | Native transactional workflow with configurable forms/rules |
| Mobilization Planner | M08 Vendors, Contracts & Service Providers | M10 project planning/Gantt; M02 sites; M04 assets; M05 PPM; M07 inventory; M11 QHSE; M14 governance | Contract/service mobilization ownership in M08; reuse planning components from M10 |
| Governance Matrix | M14 Administration & Integrations | All operational modules; M08 contracts; M11 QHSE; M13 reporting | Shared governance capability; never replaces RLS/FLS or server authorization |
| Permit to Work, RAMS, Risk, Incident and QHSE | M11 Safety & Risk Management | M05 work orders; M06 inspections/compliance; M08 contractors; M14 forms/workflows | Native safety/permit records with governed trade-specific templates |
| Employee/workforce and client/subcontractor relationships | M08 for providers/contractors and service relationships; M09 for workplace workforce services | M02 sites; M05 work orders; M11 permits/competence; M14 identity/access | Separate workforce profiles from login identity; decide HR integration boundary |
| Facility/space booking | M03 Space & Workplace Management | M02 location hierarchy; M09 services; M14 booking rules | Native reservation capability tied to canonical spaces |
| Equipment booking | M09 Workplace Services | M04 assets; M05 work orders; M07 stock where consumable | Distinguish reservable asset, custody movement and stock issue |
| Visitor Management | M09 Workplace Services | M08 contractor/vendor; M11 safety/emergency; identity/access integration | Native visitor workflow with privacy/retention controls |
| Utility Management | M12 Energy & Sustainability | M02 locations/occupancy; M04 assets/meters; M08 agreements; M13 reports | Native utility/meter/billing workflows plus ingestion integrations |
| Customer Service and sub-services | M05 Service Desk & Maintenance | M08 contracts/client context; M09 employee services; M14 catalogue/forms; M13 reports | Separate intake/request hierarchy from downstream execution work orders |
| Drawing/CAD/BIM and spatial viewer | Shared cross-module service | M02, M03, M04, M05, M06, M10, M11, M14 | Reusable spatial/drawing capability, not a separate module |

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
- whether FacilityFlow is genuinely ready to proceed to physical database design;
- whether asset data depth, transfers, condition assessments and lifecycle planning are complete;
- whether mobilization, governance, PTW/RAMS/QHSE, employee/client/subcontractor, booking, visitor, utility and customer-service requirements are adequately represented and assigned;
- whether the proposed design avoids confusing user identities with employees/contractor personnel, bookings with stock issues, facility reservations with asset transfers, and Customer Service requests with execution Work Orders.

A successful reconciliation is not a claim that every requested feature has already been implemented. It is a complete, approved and traceable plan for implementing them without compromising FacilityFlow's enterprise architecture, security, portability or future extensibility.

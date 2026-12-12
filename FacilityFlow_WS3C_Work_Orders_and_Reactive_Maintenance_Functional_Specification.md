# FacilityFlow — Workstream 3C Functional Specification: Work Orders & Reactive Maintenance

## 1. Document Control & Traceability Header

| Control Attribute | Value |
|---|---|
| **Document ID** | `FF-WS3C-FS-001` |
| **Document Version** | `v1.0` *(Workstream 3 — Batch 2 Initial Complete Functional Specification)* |
| **Status** | Draft for Functional Review — Pre-Database Specification |
| **Workstream & Domain** | Workstream 3 — **Domain `3C`: Work Orders & Reactive Maintenance** (`Batch 2`) |
| **Primary FacilityFlow Module** | **Module 05: Service Desk & Maintenance** *(Consumes M02 Locations/Drawings, M04 Assets, M06 Inspections, M07 Inventory, M08 Vendors/Contracts, M11 Safety/PTW, M14 Admin)* |
| **Registered Application Routes (`src/config/routes.ts`)** | `5` Blueprint pages (`4.5.5`–`4.5.9`) / `6` registered M05 WO route patterns (`/app/work-orders`, `/app/work-orders/new`, `/app/work-orders/:workOrderId/edit`, `/app/work-orders/:workOrderId`, `/app/maintenance/dispatch`, `/app/technician/workbench`) + `/portal/vendor/work-orders` (`M08` vendor portal) *(currently placeholder UI; `Not Verified`)* |
| **Primary `LEG-*` IDs Owned (`15`)** | `LEG-WO-01` through `LEG-WO-15` *(100% of `WO` family; zero unmapped IDs)* |
| **Secondary / Interfacing `LEG-*` IDs** | `LEG-CAD-04` (`3A`), `LEG-AST-07` (`3B`), `LEG-PPM-01`/`04`/`05`/`06`/`18`/`19` (`3D`), `LEG-SLA-01..18` (`3E`), `LEG-STK-03..05` (`3F`), `LEG-PLT-03` (`3G`), `LEG-CMP-02`/`04` (`3H`), `LEG-CS-01`/`06`/`08` (`3Q`), `LEG-QHSE-04`/`05`/`11` (`3R`), `LEG-GOV-03`/`05` (`3M`) |
| **Authoritative Stage 2 Baseline Tables** | `2C-T36 work_orders` (86 cols), `2C-T37 work_order_tasks` (18 cols), `2C-T38 work_order_assignments` (25 cols), `2C-T39 work_order_labor` (27 cols), `2C-T40 work_order_materials` (23 cols), `2C-T41 work_order_cost_lines` (34 cols), `2C-T42 work_order_failure_analysis` (23 cols), `2C-T43 work_order_quality_reviews` (19 cols), `2C-T44 work_order_status_history` (14 cols), `2C-T54 fm_commercial_execution_extensions` (37 cols) *(interfacing `2C-T30`, `2C-T33`, `2C-T45`, `2C-T51`, `2B-T03/T06/T14`, `2C-T19/T25`, `2D-T05/T07/T09..T12/T31..T32/T36/T45..T64`, `2F-T01..T36`)* |
| **Related Open Decisions** | Phase 1: `OD-11`, `OD-15`, `OD-15b`, `OD-16`, `OD-17`, `OD-20`, `OD-22` · Batch 2 New: `FD-DEC-013`, `FD-DEC-014`, `FD-DEC-015` |
| **Date Created** | `2026-12-12` |
| **Governance & Runtime Status** | Pre-database functional specification only. **Zero SQL/DDL, zero code edits, zero Stage 2/3 modifications.** Live application, PostgreSQL, RLS, and automated acceptance execution: **`Not Verified`**. |

---

## 2. Domain Purpose & Scope

### 2.1 Business Purpose

Domain **`3C` (Work Orders & Reactive Maintenance)** is the authoritative operational execution backbone of FacilityFlow's **Module 05 (Service Desk & Maintenance)**. It governs the complete lifecycle of maintenance and operational work orders — from multi-type creation and reactive fault intake through triage, safety gating, scheduling, dispatch, field execution, evidence capture, labour/material/cost recording, root-cause failure analysis, quality verification, closeout, and controlled reopening.

### 2.2 In-Scope Capabilities

1. **Controlled Work Order Types & Separately Configurable Forms (`LEG-WO-01`, `LEG-WO-02`):** Support for user-selectable work order types (**Reactive**, **Corrective**, **Rectification**, **Inspection**, **Customer Service**) plus planned **PPM-generated Work Orders** originating from Domain `3D`, with separate per-type form layout, field requiredness, validation, routing, and approval rules backed by the governed No-Code platform (`2F-T22`, `2F-T23`, `2F-T29`, `2D-T48`).
2. **Reactive Work Order Intake (`LEG-WO-03..06`):** Capturing requester identity/context, canonical 5-level hierarchical location (**Building → Floor → Zone → Space → Room**), cascading Asset Category → Subcategory → Asset lookup/linkage (plus an explicit location-only intake rule when no asset applies), symptom/category/impact/urgency/priority, duplicate detection, triage, and supporting photos/files.
3. **Comprehensive Operational Work Order Data Model & Lifecycle (`LEG-WO-09..15`):** Common core plus type-specific fields, multi-task checklists, multi-technician/multi-visit assignments, parent/child follow-up linkage, failure/cause/remedy coding, safety/QHSE/inspection gates, labour/downtime/material/multi-currency cost capture, quality review, requester acceptance, closeout, cancellation, controlled reopen, and immutable status/audit history.
4. **Before/After Evidence Across All Work Order Types (`LEG-WO-07`):** Governed photo and document capture with explicit `before_photo` / `after_photo` / `in_progress_evidence` tagging across Reactive, Corrective, Rectification, Inspection, Customer Service, and PPM Work Orders.
5. **Work Order Calendar, Dispatch & Navigation (`LEG-WO-08`):** Filterable calendar and list/board views exposing all operational statuses (open, upcoming, overdue, on hold, completed, verified, closed, cancelled) without silent omission, technician/team workload dispatch, and canonical `RecordLink`/`buildRoute` navigation across modules.
6. **Desktop & Mobile Execution Contract (`3G` Interface):** Task-by-task execution, safety acknowledgements, material requests (`3F`), and offline-resilient submission/idempotency contracts consumed by Domain `3G`.

### 2.3 Explicit Non-Goals & Single-Owner Boundaries

- **Does NOT duplicate Customer Service Request master records (`3Q`):** `3Q` (`2C-T31..T35`) owns self-service catalogue, occupant intake, client communications, and request lifecycle; a Service Request may convert to or link a `3C` Work Order (`2C-T36.request_id`), while `3C` owns WO execution.
- **Does NOT own PPM schedules, recurrence, triggers, or 52-week Gantt (`3D`):** `3D` (`2C-T46..T51`) generates PPM occurrences and requests WO creation through the governed `3C` Work Order Creation Service; once created, `3C` owns the WO lifecycle.
- **Does NOT own Priority definitions or SLA calculation rules (`3E`):** `3E` (`2C-T30`, `2C-T45` + proposed normalized tables) owns priority catalogue, policy matching, four-stage clocks, and PASS/FAIL evaluation; `3C` emits lifecycle transition timestamps and displays `3E`-computed deadlines and outcomes.
- **Does NOT duplicate Inventory stock ledgers (`3F`):** `3C` records WO material usage lines (`2C-T40`) strictly through governed `3F` reserve/issue/return interfaces (`2D-T09..T12`).
- **Does NOT duplicate Inspection templates (`3H`) or Permit/RAMS/Incident masters (`3R`):** `3C` enforces pre-start safety gates and typed links (`2C-T36.risk_assessment_id`/`permit_id`, `2D-T32`, `2D-T05`, `2D-T07`, `2D-T36`).
- **Does NOT build a parallel offline sync engine (`3G`) or duplicate Location (`2B`) / Asset (`3B`) / Drawing (`3A`) masters.**
- **Does NOT create a 15th module or alter approved Stage 2 (`213` tables) or Stage 3 `v1.6` draft baselines.**

---

## 3. Legacy & User Requirements Covered

| `LEG-*` ID | Source Provenance | Verbatim Legacy / User Requirement Summary (`Register v1.0`) | Child `FD-3C-*` ID(s) | Primary Target Section(s) | Coverage Status |
|---|---|---|---|---|---|
| `LEG-WO-01` | `P14`, `v0.3 §4A L506` | Select a work-order type at creation: Reactive, Corrective, Rectification, Inspection or Customer Service. | `FD-3C-01` | `§4`, `§6`, `§7`, `§8`, `§18`, `§23` | **`Specified — Partial`** (`FD-DEC-013`) |
| `LEG-WO-02` | `P14`, `v0.3 §4A L507` | Provide separate design/configuration/creation of the form for each work-order type. | `FD-3C-01` | `§4`, `§8`, `§11`, `§17`, `§18` | **`Specified — Partial`** (`FD-DEC-013`) |
| `LEG-WO-03` | `P14`, `v0.3 §4A L508` | Reactive work orders capture requester details. | `FD-3C-02` | `§4`, `§6`, `§7`, `§11`, `§18`, `§23` | **`Specified — Partial`** (`FD-DEC-014`) |
| `LEG-WO-04` | `P14`, `v0.3 §4A L509` | Reactive work orders capture the approved hierarchical location details: Building, Floor, Zone, Space and Room. | `FD-3C-03` | `§4`, `§6`, `§8`, `§10`, `§11` | **`Specified — Complete`** |
| `LEG-WO-05` | `P14`, `v0.3 §4A L510` | Reactive work orders support asset retrieval/selection by Asset Category, Asset Subcategory, Asset Name and Asset Reference Code. | `FD-3C-04` | `§4`, `§6`, `§8`, `§11`, `§12`, `§19` | **`Specified — Complete`** |
| `LEG-WO-06` | `P14`, `v0.3 §4A L511` | Link the selected asset to the reactive work order with validation and traceability. | `FD-3C-04` | `§4`, `§6`, `§8`, `§18`, `§19` | **`Specified — Partial`** (`FD-DEC-015`, `OD-11`) |
| `LEG-WO-07` | `P14`, `v0.3 §4A L512` | Support before and after photographs for all applicable work-order types, not only PPM. | `FD-3C-08` | `§4`, `§6`, `§8`, `§11`, `§13`, `§18` | **`Specified — Partial`** (`OD-17`) |
| `LEG-WO-08` | `P14`, `v0.3 §4A L513` | Provide a work-order calendar showing current/open and upcoming work orders across relevant statuses. | `FD-3C-07` | `§4`, `§8`, `§10`, `§12`, `§23` | **`Specified — Partial`** (`OD-16`) |
| `LEG-WO-09` | `v0.3 §4B L593` | Define a comprehensive common Work Order data model covering source, requester, classification, priority, location, asset, assignment, schedule, execution, labour, materials, cost, evidence, quality review and closure. | `FD-3C-05` | `§4`, `§6`, `§7`, `§11`, `§18` | **`Specified — Partial`** (`FD-DEC-013`, `FD-DEC-014`, `FD-DEC-015`) |
| `LEG-WO-10` | `v0.3 §4B L594` | Capture diagnosis/problem, cause, failure mode, remedy/action, defect and resolution details where relevant. | `FD-3C-11` | `§4`, `§6`, `§7`, `§8`, `§11`, `§19` | **`Specified — Complete`** |
| `LEG-WO-11` | `v0.3 §4B L595` | Link Work Orders to applicable PTW, risk assessment, method statement/RAMS, incident, inspection and corrective action records. | `FD-3C-09` | `§4`, `§6`, `§7`, `§8`, `§16`, `§19` | **`Specified — Complete`** |
| `LEG-WO-12` | `v0.3 §4B L596` | Capture responsible internal team and/or external vendor/subcontractor, named supervisor/technicians, assignment and handover history. | `FD-3C-06` | `§4`, `§6`, `§7`, `§10`, `§16`, `§19` | **`Specified — Complete`** |
| `LEG-WO-13` | `v0.3 §4B L597` | Capture planned/actual dates, work duration, downtime, labour/time, materials and cost details. | `FD-3C-10` | `§4`, `§6`, `§8`, `§11`, `§16`, `§19` | **`Specified — Complete`** |
| `LEG-WO-14` | `v0.3 §4B L598` | Support configurable closure validation, quality review, requester confirmation, reopen and cancellation reasons. | `FD-3C-11` | `§4`, `§7`, `§8`, `§16`, `§17`, `§23` | **`Specified — Partial`** (`FD-DEC-015`, `OD-20`) |
| `LEG-WO-15` | `v0.3 §4B L599` | Preserve complete status, assignment, priority, SLA and operational audit history. | `FD-3C-12` | `§4`, `§6`, `§15`, `§16`, `§18`, `§19` | **`Specified — Complete`** |

---

## 4. Functional Capabilities & Sub-Capabilities

| Capability ID | Capability Name | Linked `LEG-*` IDs | Core Functional Scope |
|---|---|---|---|
| `FD-3C-01` | Work Order Type Taxonomy, Origin Separation & Per-Type Dynamic Forms | `LEG-WO-01`, `LEG-WO-02` | Separates business work classification (`Reactive`, `Corrective`, `Rectification`, `Inspection`, `Customer Service`, `PPM/Preventive`, etc.) from `origin_source` (`manual`, `service_request`, `ppm_generation`, `inspection`, `incident`, `condition_survey`, `mobile`, `api`); binds each WO type to a published `2F-T22` form layout, mandatory-field profile, and `2D-T48` workflow (`FD-DEC-013`). |
| `FD-3C-02` | Reactive Intake, Requester Context & Duplicate Detection | `LEG-WO-03`, `LEG-CS-06` | Captures internal member or external/tenant contact requester identity, callback details, channel, reported timestamp, safety hazard / service interruption flags, and runs automated duplicate-WO proximity detection (same site + location/asset + category within configurable lookback window) before commit (`FD-DEC-014`). |
| `FD-3C-03` | Canonical 5-Level Location Selector & Spatial Context | `LEG-WO-04`, `LEG-CAD-04` | Cascading location picker strictly enforcing **Building → Floor → Zone → Space → Room** from Package 2B (`2B-T03 sites`, `2B-T06 location_nodes`), enforcing parent-child and same-site membership invariants, plus pre-population when launched from a `3A` floor plan pin/polygon. |
| `FD-3C-04` | Cascading Asset Lookup, Linkage & Location-Only Rule | `LEG-WO-05`, `LEG-WO-06`, `LEG-AST-07` | Cascading **Asset Category (`2C-T18`) → Subcategory → Asset Name / `asset_tag` / `serial_number`** search filtered to active, non-disposed same-site `2C-T19` assets; auto-populates canonical location when asset is chosen first; supports explicit **Location-Only** intake (`asset_id IS NULL`) when no asset applies (e.g., general fabric/cleaning/access) with configurable per-type/category asset requirement. |
| `FD-3C-05` | Expanded Common WO Model, Tasks, Visits & Parent/Child Linkage | `LEG-WO-09` | Common 86-column `2C-T36` core plus `2C-T37 work_order_tasks` step checklists, multiple scheduled visits (`2C-T38`), acyclic parent/child follow-up WOs (`parent_work_order_id`), and structured separation of common vs. type-specific fields (`2D-T56..T57` custom fields). |
| `FD-3C-06` | Dispatch, Internal Team / Technician / Vendor Assignment & Handover | `LEG-WO-12` | Skill/trade matching (`required_skill_codes`), dispatch to internal teams (`assigned_team_id`), named lead/assistant technicians and supervisors (`2C-T38`), external vendor organisations (`vendor_organisation_id`) and federated FM accounts (`executing_account_id`/`collaboration_grant_id`), explicit Accept/Decline (with mandatory `decline_reason`), and auditable shift/vendor handovers. |
| `FD-3C-07` | Work Order Calendar, Dispatch Board & Cross-Module Navigation | `LEG-WO-08` | Multi-mode Day/Week/Month Calendar + List + Dispatch Board displaying all statuses (open, upcoming, overdue, on hold, completed, verified, closed, cancelled) as filterable facets, time-zone aware rendering, overlap/conflict alerts, and canonical `buildRoute`/`RecordLink` navigation (`OD-16`). |
| `FD-3C-08` | Desktop & Mobile Execution and Before/After Photo Evidence | `LEG-WO-07`, `LEG-PLT-03` | Task-by-task execution (`checkbox`, `pass_fail`, `numeric_reading`, `text`, `photo_evidence`, `signature`, `meter_capture`), mandatory/optional before & after photos (`2D-T60`/`2D-T64`) across **all** WO types with timestamp/actor/stage attribution, malware scan gate, and `3G` offline queue/idempotency contract (`OD-17`). |
| `FD-3C-09` | Safety, QHSE, Permit & Inspection Gating | `LEG-WO-11`, `LEG-QHSE-04` | Enforces pre-execution safety gates (`risk_assessment_required` → approved RA; `permit_required` → active PTW via `2D-T32`; `loto_required` → active isolation plan; RAMS acknowledgement) and bidirectional traceability to `2D-T05` inspections, `2D-T07` CAPA, and `2D-T36` incident actions. |
| `FD-3C-10` | Labour, Downtime, 3F Materials & Multi-Currency Cost Roll-Up | `LEG-WO-13`, `LEG-STK-03..05` | Time/overtime capture (`2C-T39`), planned/actual dates and equipment `downtime_window`, governed `3F` material reservation/issue/return (`2C-T40` ↔ `2D-T12`), multi-currency FX-audited cost lines (`2C-T41` `TPL-07F`), and strictly isolated FM private margin extensions (`2C-T54` `TPL-05B`). |
| `FD-3C-11` | Failure/Resolution Coding, Quality Review, Closure & Controlled Reopen | `LEG-WO-10`, `LEG-WO-14` | Problem/cause/remedy codes (`2C-T36`), deep root-cause analysis (`2C-T42`) linked to `2C-T25 asset_failure_events`, completion checklist validation, supervisor/statutory/client QA review (`2C-T43`), maker-checker closure, defect rework spawning, cancellation reasons, and governed reopening (`FD-DEC-015`). |
| `FD-3C-12` | Immutable Audit Trail, Priority/SLA Integration & No-Code Governance | `LEG-WO-15`, `LEG-SLA-01..18` | Append-only status history (`2C-T44` `TPL-10`), `2D-T45` audit trail on all state/assignment/priority/cost edits, governed `3E` priority & 4-stage SLA deadline/crossing handshake, and strict separation between tenant-configurable No-Code settings and non-overridable platform security/integrity invariants. |

---

## 5. User Personas, Roles & External Parties

| Role / Persona | Primary Domain `3C` Responsibilities | Access Scope & Restrictions |
|---|---|---|
| **Requester (Employee / Tenant Occupant)** | Submits reactive/customer service intake (usually via `3Q` or self-service portal), views client-visible progress updates, confirms customer acceptance (`customer_acceptance_state`), provides feedback. | Read-only access to own/organisation-scoped requests/WOs (`client_visible` notes & photos only); **zero access** to internal technical notes, `2C-T41` cost lines, or `2C-T54` FM margins. |
| **Service Desk / Triage Coordinator** | Validates reactive intake, detects duplicates, verifies canonical location & asset linkage, sets initial classification/impact/urgency/priority (subject to policy), converts `3Q` Service Requests to WOs, routes to dispatcher/team. | Site-scoped `TPL-07` read/create/triage; cannot self-approve high-value overrides or bypass safety gates. |
| **Maintenance Planner / Dispatcher** | Schedules planned dates, matches skills/trades, assigns teams/technicians/vendors (`2C-T38`), manages Dispatch Board & WO Calendar, resolves scheduling conflicts and vendor declines. | Site-scoped `TPL-07`; can reassign and schedule; cannot approve financial invoices or delete history. |
| **Field Technician / Engineer (Internal)** | Accepts assigned WOs, acknowledges RAMS/PTW/LOTO, executes tasks (`2C-T37`), uploads before/after photos, logs labour (`2C-T39`), requests/returns parts (`2C-T40`), records diagnosis/failure codes and completion summary. | Assigned/team/site scope (`TPL-07`); cannot view `2C-T41` commercial cost lines (`TPL-07F`) or self-verify own work when maker-checker QA (`2C-T43`) is enabled. |
| **Maintenance Supervisor / FM Manager** | Reviews and approves WOs (where required), approves labour timesheets (`2C-T39`), performs supervisor quality review (`2C-T43`), authorizes controlled reopen/cancellation, monitors SLA breach escalations. | Site/portfolio `TPL-07`; subject to `2F-T19` SoD (cannot act as both completing technician and QA approver on the same WO when SoD rule active). |
| **External Vendor / Contractor Coordinator & Technician** | Accesses assigned WOs via `/portal/vendor/work-orders` or federated account under active `collaboration_grant_id` (`2A-T35..T37`), accepts/declines dispatch, submits task progress, before/after photos, and completion evidence. | Strictly scoped to granted `vendor_organisation_id` / `collaboration_grant_id` WOs; `executing_account_id` stamped on every mutation; zero visibility into other vendors or grantor private costs; own private margins live exclusively in `2C-T54` (`TPL-05B`). |
| **Client Representative / Contract Approver** | Reviews client-visible completion evidence, approves chargeable reactive/rectification works, records `customer_acceptance_state` (`accepted`/`disputed`). | Client/contract-scoped visibility; zero access to internal notes or FM buy-side costs. |
| **HSE / Permit Issuer (`3R`)** | Reviews and issues Risk Assessments, RAMS, Permits-to-Work (`2D-T31`/`T32`), and LOTO clearances required to unblock `awaiting_permit` WOs. | Authoritative issuer in `3R`; cannot silently close operational maintenance tasks without technician completion. |
| **Finance / Commercial Controller** | Reviews/posts `2C-T41 work_order_cost_lines` (`TPL-07F`), reconciles PO/invoice lines, validates multi-currency FX rates and credit adjustments, manages billing state. | Exclusive read/write access to `2C-T41` (`TPL-07F`); FM Provider Finance exclusively accesses `2C-T54` (`TPL-05B`). |
| **Account Administrator** | Configures per-type dynamic forms (`2F-T22`), page layouts (`2F-T23`), business rules (`2F-T29`), workflows (`2D-T48`), and custom fields (`2D-T56`) via governed Config Change Sets (`2F-T02..T10`). | Cannot disable RLS, hard-delete operational history, weaken `TPL-10`/`TPL-07F`/`TPL-05B`, or bypass safety/audit invariants. |

---

## 6. Core Domain Entities, Objects & Relationships (Reconciled Against Stage 2)

| Functional Entity | Stage 2 Table ID & Exact Name | Cols | Stage 3 `v1.6` RLS | Functional Role in Domain `3C` & Exact Schema Findings |
|---|---|---:|---|---|
| **Work Order Master** | `2C-T36 facilityflow.work_orders` | 86 | `TPL-07` | Authoritative WO record: `work_order_number`, `request_id`, `pm_occurrence_id`, `parent_work_order_id`, `site_id`, `location_node_id`, `asset_id`, `job_plan_id`, `job_plan_revision`, `sla_policy_id`, `contract_id`, `vendor_organisation_id`, `work_type`, `work_class`, `impact`, `urgency`, `priority`, `status`, assignment FKs, safety flags/FKs, planned/actual/downtime windows, rolled-up costs (`currency_code`), problem/cause/remedy codes, closeout/acceptance fields, cross-account attribution, `legal_hold`, `version`. **Gaps audited:** (1) `work_type` lacks `'reactive'`, `'rectification'`, `'customer_service'` and dedicated `origin_source` (`FD-DEC-013`); (2) no direct requester columns for standalone Reactive WOs (`FD-DEC-014`); (3) single `asset_id` only (`FD-DEC-015`); (4) only 2 SLA deadline cols (`3E` `FD-DEC-019`). |
| **Work Order Tasks / Steps** | `2C-T37 facilityflow.work_order_tasks` | 18 | `TPL-07` | Ordered task execution steps (`sequence_no`, `instruction`, `response_type`, `is_required`, `response_json`, `result_status`, `completed_by_user_id`, `completed_at`, `source_job_plan_task_id`). Immutable snapshot once generated from `2C-T47` or created on WO. |
| **Assignments & Visits** | `2C-T38 facilityflow.work_order_assignments` | 25 | `TPL-07` | Multi-technician, multi-visit, and vendor dispatch records (`assigned_membership_id`, `assigned_team_id`, `vendor_organisation_id`, `assignment_role`, `planned_start`, `planned_finish`, `accepted_at`, `declined_at`, `decline_reason`, `skill_match_snapshot_json`, `actual_hours`, `assignment_status`). |
| **Labour & Time Logs** | `2C-T39 facilityflow.work_order_labor` | 27 | `TPL-07` | Technician work sessions (`technician_membership_id`, `external_technician_user_identity_id`, `trade_code`, `work_date`, `started_at`, `ended_at`, `regular_hours`, `overtime_hours`, `billable_rate`, `currency_code`, `approval_status`, `approved_by_membership_id`, `approved_at`). |
| **Materials Usage** | `2C-T40 facilityflow.work_order_materials` | 23 | `TPL-07` | WO spare-parts/consumable lines (`inventory_item_id`, `storeroom_id`, `transaction_id`, `planned_quantity`, `actual_quantity`, `returned_quantity`, `unit_cost`, `currency_code`, `status`) reconciled strictly via `3F` `2D-T12`. |
| **Financial Cost Lines** | `2C-T41 facilityflow.work_order_cost_lines` | 34 | **`TPL-07F`** | Finance-restricted cost & credit-adjustment ledger (`entry_kind`, `adjusted_cost_line_id`, `cost_type`, `source_labor_id`, `source_material_id`, `contract_rate_card_id`, `purchase_order_line_id`, `supplier_invoice_line_id`, `amount`, `currency_code`, `reporting_currency_code`, `exchange_rate`, `reporting_amount`, `is_client_billable`, `cost_state`). |
| **Failure / Root-Cause Analysis** | `2C-T42 facilityflow.work_order_failure_analysis` | 23 | `TPL-07` | Structured breakdown diagnosis (`asset_failure_event_id`, `problem_code`, `failure_mode_code`, `cause_code`, `remedy_code`, `root_cause_method`, `root_cause_statement`, `contributing_factors_json`, `repeat_failure_flag`, `analysis_owner_membership_id`, `rca_document_id`). |
| **Quality & Closeout Reviews** | `2C-T43 facilityflow.work_order_quality_reviews` | 19 | `TPL-07` | Independent QA verification (`reviewer_membership_id`, `review_type`, `checklist_result_json`, `defect_found`, `defect_details`, `rework_work_order_id`, `decision`, `decision_at`). |
| **Immutable Status History** | `2C-T44 facilityflow.work_order_status_history` | 14 | **`TPL-10`** | Append-only lifecycle transition log (`from_status`, `to_status`, `transition_code`, `reason_code`, `reason_text`, `actor_user_id`, `occurred_at`, `executing_account_id`, `collaboration_grant_id`). Zero UPDATE/DELETE. |
| **Private FM Commercial Extension** | `2C-T54 facilityflow.fm_commercial_execution_extensions` | 37 | **`TPL-05B`** | Strictly executing-FM-owned buy-cost & gross-margin extension linked logically to `grantor_work_order_id` (`internal_labor_cost`, `subcontractor_buy_cost`, `material_buy_cost`, `gross_margin_amount`, `gross_margin_pct`). Zero grantor visibility ever. |
| **Evidence & Attachments (Shared `3K`)** | `2D-T60 documents`, `2D-T64 document_links` | 30 / 18 | `TPL-07` | Stores before/after photos, diagnostic videos, signatures, and completion PDFs with `entity_type` (`work_order` / `work_order_task`), `entity_id`, `relationship_code` (`before_photo`, `after_photo`, `in_progress_evidence`, `safety_evidence`), `visibility_scope`, and malware `scan_status`. |
| **Permit Linkage (Shared `3R`)** | `2D-T32 work_order_permits` | 16 | `TPL-07` | Many-to-many link between `work_orders` and `2D-T31 permits_to_work` (`link_role`, `is_primary`, `linked_by_membership_id`, `linked_at`). |
| **Originating Service Request (`3Q`)** | `2C-T33 service_requests` | 64 | `TPL-07` | Optional front-door request linked via `2C-T36.request_id`; holds `requester_membership_id`, `requester_contact_id`, `contact_email`, `contact_phone`, `channel`, `safety_hazard_flag`. |

---

## 7. End-to-End Workflows & State Transitions

### 7.1 Work Order Canonical Lifecycle State Machine

Stage 2 `2C-T36.status` defines 13 persisted states (`draft`, `ready`, `scheduled`, `dispatched`, `in_progress`, `on_hold`, `awaiting_parts`, `awaiting_permit`, `completed`, `verified`, `closed`, `cancelled`, `archived`). Operational sub-states requested by business workflows (such as `submitted`/`triaged`/`approved`, `accepted` via `2C-T38.assignment_status`, `awaiting_access`/`awaiting_client` via hold `reason_code`, and `reopened` via `verified/completed/closed → in_progress/ready` with `transition_code = 'reopen'`) are mapped deterministically below, with schema refinement options documented in **`FD-DEC-015`**.

| From State | Allowed To State(s) | Triggering Role / Actor | Mandatory Preconditions & Guards | Audit & Downstream Side Effects |
|---|---|---|---|---|
| *(New)* | `draft` · `ready` | Requester / Triage / Planner / System (`3D`/`3Q`/`3H`) | Valid `account_id`, `site_id`, canonical `location_node_id` matching `site_id`, valid WO type & type-specific form fields (`2F-T22`), active non-disposed `asset_id` (if supplied), duplicate check acknowledgement. | Assigns unique `work_order_number`; appends `2C-T44` (`from_status = NULL`); notifies `3E` to resolve SLA policy & calculate 4 deadlines if priority assigned. |
| `draft` | `ready` · `cancelled` | Creator / Triage / Supervisor | Submission passes all server-side & published form validations; if approval workflow (`2D-T48`/`2D-T51`) required, `approval_state = 'pending'` holds release until approved. | Appends `2C-T44`; emits `3E` clock start event if policy `clock_start_event = 'submitted'` or `'triaged'`. |
| `ready` | `scheduled` · `dispatched` · `on_hold` · `awaiting_permit` · `cancelled` | Triage / Planner / Dispatcher | If `approval_state` required, must be `'approved'`; `scheduled` requires `planned_start` <= `planned_finish`; `dispatched` requires active `2C-T38` assignment (team, technician, or vendor). | Appends `2C-T44`; sends dispatch notification (`2C-T08`) to assignee/vendor; emits `3E` event if `clock_start_event = 'dispatched'`. |
| `scheduled` | `dispatched` · `ready` · `on_hold` · `awaiting_permit` · `cancelled` | Planner / Dispatcher | Valid assignee/team/vendor; checks `3N` booking/outage conflicts when `outage_required = true`. | Appends `2C-T44`; updates calendar/dispatch board; notifies assignee. |
| `dispatched` | `in_progress` · `ready` (on decline) · `on_hold` · `awaiting_parts` · `awaiting_permit` · `cancelled` | Technician / Vendor / Dispatcher | **Mandatory HSE Pre-Start Gate:** if `risk_assessment_required = true`, approved `risk_assessment_id` required; if `permit_required = true`, active/valid `2D-T31` via `2D-T32` required; if `loto_required = true`, `isolation_plan_ref` acknowledged. Vendor/technician acceptance stamps `2C-T38.accepted_at`. | Stamps `actual_start` (first entry to `in_progress`); appends `2C-T44`; emits `3E` Attend/Arrival or clock event per policy. |
| `in_progress` | `on_hold` · `awaiting_parts` · `awaiting_permit` · `completed` · `cancelled` | Technician / Vendor / Supervisor | **To Hold/Awaiting:** mandatory structured `reason_code` + `reason_text` (`awaiting_access`, `awaiting_client`, `awaiting_parts`, `awaiting_permit`, `weather`, `force_majeure`). **To `completed`:** all `is_required = true` `2C-T37` tasks have non-`pending` result; mandatory before/after photos (`LEG-WO-07`) have `scan_status = 'clean'`; `completion_summary` populated; failure codes populated if `failure_event_flag = true`. | Stamps `actual_finish`, `completed_at`, `completed_by_user_id`; appends `2C-T44`; emits `3E` Contain/Resolution crossing timestamps; updates `2C-T51 pm_occurrences.completed_at` if PPM WO (`3D`). |
| `on_hold` · `awaiting_parts` · `awaiting_permit` | `in_progress` · `scheduled` · `dispatched` · `cancelled` | Technician / Dispatcher / Supervisor / System (`3F`/`3R`) | Hold clearance validated (e.g., parts issued in `3F`, permit activated in `3R`). | Appends `2C-T44` with `transition_code = 'resume'`; emits `3E` `clock_resumed` event for clocks paused by that hold reason. |
| `completed` | `verified` · `closed` · `in_progress` *(Rework/Reopen)* | Supervisor / QA Reviewer / Client Rep | If QA review required (`2C-T43`), reviewer (`<> completed_by_user_id` under `2F-T19` SoD) records `passed` / `passed_with_snags` → `verified`; if `failed_rework_required`, returns to `in_progress` or spawns linked `rework_work_order_id`. If `customer_acceptance_state = 'pending'`, awaits client confirmation before `closed`. | Appends `2C-T44`; posts `2C-T43`; updates asset condition/failure history (`2C-T25`/`2C-T26`) in `3B`; notifies `3Q` requester. |
| `verified` | `closed` · `in_progress` *(Reopen)* | Supervisor / FM Manager / Finance | All `2C-T39` labour entries approved (or none pending); all `2C-T40` reserved materials issued/returned; financial cost lines (`2C-T41`) reconciled; `customer_acceptance_state IN ('not_required','accepted')`. | Stamps `closed_at`, `closeout_reviewer_membership_id`; locks operational mutation fields; appends `2C-T44`. |
| `closed` | `in_progress` · `ready` *(Controlled Reopen)* · `archived` | Authorized Manager (`FD-DEC-015`) | **Controlled Reopen:** requires elevated permission, mandatory `reason_code` + `reason_text`, and SoD check where configured (`2F-T19`); never erases original `completed_at`, `closed_at` audit trail, or historical `3E` SLA outcomes (`LEG-SLA-18`). **Archive:** blocked if `legal_hold = true`. | Appends `2C-T44` (`transition_code = 'reopen'`); invokes `3E` reopen SLA policy (`FD-DEC-021`); logs `2D-T45`. |
| `cancelled` | `archived` | Supervisor / Admin | Mandatory `reason_code` + `reason_text`; open material reservations (`2C-T40`) released in `3F`; open `2D-T32` permit links flagged for cancellation/closure in `3R`. | Appends `2C-T44`; emits `3E` `clock_cancelled`; if PPM-originated, updates `2C-T51` occurrence status appropriately (`3D`). |

### 7.2 End-to-End Operational Flows

1. **Reactive Maintenance Flow (`LEG-WO-01..07`):** Requester or Service Desk selects WO Type `Reactive` → `2F-T22` renders Reactive-specific form → enters requester details (or inherits from `2C-T33`) → selects `Site → Building → Floor → Zone → Space → Room` → selects `Asset Category → Subcategory → Asset` (or ticks explicit `Location-Only — No Asset Applicable`) → enters issue category, description, urgency/impact/priority, optional initial photos → server checks duplicate open WOs → creates `2C-T36` → `3E` calculates 4 SLA deadlines → Dispatcher assigns team/technician/vendor → Technician accepts on mobile (`3G`), captures Before photo(s), clears PTW/RAMS/LOTO gate if required, executes tasks, logs labour & `3F` materials, captures After photo(s), enters Problem/Cause/Remedy + Completion Summary → Supervisor verifies (`2C-T43`) → Requester accepts (if enabled) → Closed.
2. **PPM-Generated Work Order Flow (`3D` → `3C`):** `3D` automated trigger or manual bulk run invokes `3C` WO Creation Service with `pm_occurrence_id`, `origin_source = 'ppm_generation'`, `job_plan_id`, `job_plan_revision`, `site_id`, canonical `location_node_id`, target `asset_id`, and task snapshot (`2C-T37` copied from `2C-T47`) → `3C` creates WO idempotently → executes full `3C` dispatch/mobile/photo/closeout lifecycle → posts completion timestamp and defect follow-up WOs back to `3D` (`2C-T51`) and `3B` (`2C-T19`).
3. **Inspection / Rectification / Customer Service Flow:** Inspection finding (`3H` `2D-T05`/`T07`), Condition Survey defect (`3B`), or Customer Service Request (`3Q` `2C-T33`) creates a typed `3C` WO (`Inspection`, `Rectification`, `Corrective`, or `Customer Service`) preserving bidirectional source FK (`request_id`, `parent_work_order_id`, `2D-T05.work_order_id`, `2D-T07.work_order_id`) while applying the type's own `2F-T22` form, routing, and approval rules.

---

## 8. Business Rules, Calculations, Validation & Invariants

| Rule ID | Business Rule & Enforcement Layer |
|---|---|
| `BR-3C-01` | **Account & Site Hierarchy Integrity (Server + DB FK):** `location_node_id` must belong to the same `(account_id, site_id)` and follow canonical `Building → Floor → Zone → Space → Room` ancestry (`2B-T06`); `asset_id` (when provided) must belong to the same `(account_id, site_id)` (`2C-T19`). |
| `BR-3C-02` | **Location-Only vs. Asset-Required Intake Rule:** A WO may be created with `asset_id IS NULL` (location-only) ONLY when the selected WO type / service category permits location-only work (e.g., general building fabric, cleaning, room access); if an equipment-specific category is chosen, the server requires an active `asset_id` unless an authorized triage override with `reason` is recorded. Selecting an asset first auto-populates its authoritative `site_id` and `location_node_id` from `3B` (`2C-T19`). |
| `BR-3C-03` | **Asset Lifecycle Guard (`3B` Coupling):** Assets in `status IN ('disposed','decommissioned','archived')` block creation of new Reactive, Corrective, Inspection, or PPM Work Orders (`ASSET_NOT_OPERATIONAL`), permitting only authorized administrative/decommissioning exceptions with explicit reason and audit. |
| `BR-3C-04` | **WO Type vs. Origin Separation (`FD-DEC-013`):** User-facing `work_order_type` (`Reactive`, `Corrective`, `Rectification`, `Inspection`, `Customer Service`, plus `Preventive/PPM` or `Emergency`/`Project`) determines form layout, checklist template, and workflow; `origin_source` (`manual`, `service_request`, `ppm_generation`, `inspection`, `incident`, `condition_survey`, `mobile`, `bms_fdd`, `api`) records immutable provenance and is never overwritten on re-classification. |
| `BR-3C-05` | **Mandatory Before/After Photo Rule (`LEG-WO-07`):** Configurable per `(account_id, work_order_type, service_category, priority)` via `2F-T29` Business Rules; when enabled, transition to `completed` is server-blocked unless `>= 1` `before_photo` and `>= 1` `after_photo` exist in `2D-T64`/`2D-T60` with `scan_status = 'clean'` (or an authorized supervisor photo-waiver with mandatory reason is logged in `2D-T45`). |
| `BR-3C-06` | **Mandatory Pre-Start HSE Gates (`LEG-WO-11`, `3R`):** When `risk_assessment_required = true`, `permit_required = true`, or `loto_required = true`, transition into `in_progress` is server-blocked until linked `2D-T29` RA is `approved`, linked `2D-T31` PTW (via `2D-T32`) is `active` and within `valid_from..valid_to`, and LOTO isolation acknowledgement is recorded. No-Code rules may add stricter gates, never bypass these gates. |
| `BR-3C-07` | **Duplicate Reactive WO Detection:** On Reactive creation, server evaluates open WOs (`status NOT IN ('completed','verified','closed','cancelled','archived')`) matching `(account_id, site_id, location_node_id OR asset_id, work_class/category)` within a configurable lookback window (default `24h`, tenant-configurable); presents matching candidates for link/merge or explicit "Proceed as Distinct WO" confirmation with audit log. |
| `BR-3C-08` | **Multi-Currency Net Cost Roll-Up Integrity (`2C-T41` → `2C-T36`):** Every `2C-T41` cost line converts `amount` (`currency_code`) to `reporting_amount` (`reporting_currency_code` matching `2C-T36.currency_code`) using historical `exchange_rate` and `exchange_rate_date`. `actual_material_cost`, `external_service_cost`, and `actual_total_cost` equal the exact sum of active `charge` (`+`) and `credit_adjustment` (`-`) lines rounded to `minor_unit(currency_code)`; negative net category subtotals raise a hard server error (never silently floored to `0`); `2C-T36.currency_code` is immutable once non-reversed `2C-T41` lines exist. |
| `BR-3C-09` | **Acyclic Parent/Child & Rework Lineage:** `parent_work_order_id <> id` and server/DB cycle guard prevents circular parent chains; closing a parent WO when mandatory child WOs remain open is governed by configurable rule (`warn` vs. `block`). |
| `BR-3C-10` | **Mandatory Task & Failure-Code Completion:** All `2C-T37` tasks with `is_required = true` must reach a terminal result (`passed`, `failed`, `not_applicable`, `skipped` with reason) prior to `completed`; if `failure_event_flag = true`, `problem_code`, `cause_code`, and `remedy_code` (and `2C-T42` for critical assets) are mandatory before `completed`/`verified`. |
| `BR-3C-11` | **Non-Overridable Platform Invariants:** Tenant No-Code configuration (`2F-T22`, `2F-T29`, `2D-T48`) can never weaken `account_id` isolation, site scope, safety PTW/RA/LOTO gates, `TPL-07F`/`TPL-05B` commercial secrecy, `TPL-10` audit immutability, `2F-T19` SoD rules, or `legal_hold` deletion blocks. |

---

## 9. Exceptions, Edge Cases, Failure Recovery & Idempotency

| Exception / Edge Case | Required System Behaviour |
|---|---|
| **Duplicate Submission / Mobile Double-Tap** | Every WO creation, status transition, photo link, labour post, and completion command accepts a client-generated `idempotency_key`; duplicate retries within the deduplication window return the original committed record/response without creating duplicate WOs, duplicate `2C-T44` transitions, or duplicate `2C-T39`/`2C-T40` lines. |
| **Concurrent Editing (`Optimistic Concurrency`)** | All mutating endpoints require `2C-T36.version` (or child table `version`); stale writes return `409 OPTIMISTIC_LOCK_CONFLICT` with current server version and diff prompt — never silently overwriting dispatcher assignments or technician completions. |
| **Vendor / Technician Declines Assignment** | Setting `2C-T38.assignment_status = 'declined'` requires mandatory `decline_reason`, reverts WO to `ready` (if no other active lead assignment exists), alerts Dispatcher immediately, and leaves `3E` SLA clocks running unless an approved policy rule specifies otherwise. |
| **Permit Expires Mid-Execution (`3R`)** | If a linked `2D-T31` PTW expires or is revoked while WO is `in_progress`, `3R` notifies `3C`, which flags the WO as `awaiting_permit` (with `reason_code = 'permit_expired'`), halts further task completion until renewed PTW is active, and records full audit trail. |
| **Malware-Infected or Corrupt Photo Upload** | Photos upload to staging with `2D-T60.scan_status = 'pending'`; if malware scan returns `'infected'` or upload fails mid-transfer, file is quarantined, never served via signed URL, and cannot satisfy mandatory before/after photo completion rules (`BR-3C-05`). |
| **Partial Material Return / Out-of-Stock (`3F`)** | If `3F` cannot issue requested parts, WO transitions to `awaiting_parts` (`reason_code = 'stock_unavailable'`), notifying procurement (`3F`) and evaluating `3E` hold-pause policy; unused issued materials must be returned (`returned_quantity <= actual_quantity`) via `3F` credit transaction before `closed`. |
| **Offline Mobile Field Sync Conflicts (`3G` / `OD-17`)** | When offline execution is enabled (`OD-17`), queued task ticks, photos, and completion payloads submit sequentially with captured device timestamp + `idempotency_key`; if WO was cancelled or reassigned on server while technician was offline, server routes the conflicting payload to a Supervisor Conflict Resolution Queue rather than silently discarding field evidence or mutating a cancelled WO. |
| **Asset Relocated or Disposed While WO Open** | If `3B` relocates an asset while a WO is open, WO displays an advisory banner comparing WO snapshot location vs. current `2C-T19.location_node_id`; if `3B` attempts disposal while active safety-critical WOs exist, `3B` blocks disposal until WOs are resolved or reassigned. |

---

## 10. Screens, Views, Navigation & Cross-Module Entry/Exit Points

### 10.1 Registered Application Routes (`src/config/routes.ts` — Verified)

| Blueprint Page | Registered Route Pattern(s) | Functional Purpose in Domain `3C` | Runtime Status |
|---|---|---|---|
| `4.5.5` | `/app/work-orders` | **Work Order Register & Calendar Switcher:** Tabular register, saved views, bulk actions, and integrated **Work Order Calendar** tab (Day / Week / Month / Timeline) displaying all filterable statuses (`LEG-WO-08`, `OD-16`). | `Not Verified` *(placeholder)* |
| `4.5.6` *(Dual-Route)* | `/app/work-orders/new` · `/app/work-orders/:workOrderId/edit` | **Create / Edit Work Order:** WO Type selector (`LEG-WO-01`) dynamically loading type-specific `2F-T22` form (`LEG-WO-02`), requester capture (`LEG-WO-03`), canonical 5-level Location selector (`LEG-WO-04`), cascading Asset lookup (`LEG-WO-05`/`06`), duplicate alert banner, and initial photo uploader. | `Not Verified` *(placeholder)* |
| `4.5.7` | `/app/work-orders/:workOrderId` | **Work Order Detail & Execution Workspace:** Header status/priority/4-stage SLA banner (`3E`), Overview, Tasks & Checklists (`2C-T37`), Before/After Photos & Documents (`2D-T64`), Assignments & Visits (`2C-T38`), Labour & Downtime (`2C-T39`), Materials (`2C-T40`), Costs (`2C-T41` — Finance `TPL-07F` only), Safety/PTW/RAMS (`2D-T32`), Failure/RCA (`2C-T42`), QA & Closeout (`2C-T43`), and Audit/Status History (`2C-T44`). | `Not Verified` *(placeholder)* |
| `4.5.8` | `/app/maintenance/dispatch` | **Dispatch & Resource Scheduler:** Unassigned triage queue, technician/team/vendor capacity swimlanes, skill-match badges, drag-to-schedule with overlap/conflict warnings, and SLA urgency indicators (`LEG-WO-08`, `LEG-WO-12`). | `Not Verified` *(placeholder)* |
| `4.5.9` | `/app/technician/workbench` | **Technician Workbench (Desktop & Mobile-Responsive):** Assigned/accepted work queue, one-tap Start/Hold/Complete, task-by-task execution, camera before/after photo capture, parts request, and labour timer (`LEG-WO-07`, `3G`). | `Not Verified` *(placeholder)* |
| `4.8.3` *(M08 Portal)* | `/portal/vendor/work-orders` | **External Vendor / Contractor Work Order Portal:** Scoped vendor queue for accepting/declining dispatches, uploading evidence, and submitting completion under `vendor_organisation_id` / `collaboration_grant_id`. | `Not Verified` *(placeholder)* |

*Unregistered Future Route Candidate (Workstream 4 Evaluation Only — NOT currently in `src/config/routes.ts`):* `/app/admin/work-order-types` (dedicated admin studio for per-WO-type form/workflow bindings — currently configurable via M14 `/app/admin/workflows` & No-Code Studio without adding a 15th module).

### 10.2 Work Order Calendar Specification (`LEG-WO-08`, `OD-16`)

- **All Statuses Filterable (Zero Silent Omission):** Calendar renders `draft`, `ready`, `scheduled`, `dispatched`, `in_progress`, `on_hold`, `awaiting_parts`, `awaiting_permit`, `completed`, `verified`, `closed`, and `cancelled` with distinct status badges/filters; default preset shows active/upcoming + overdue, while one-click status filter reveals completed/closed/cancelled records.
- **Date-Plot Basis (`OD-16`):** Supports toggleable plot modes pending `OD-16` default selection: (a) Planned Schedule Window (`planned_start`–`planned_finish`), (b) SLA Resolution/Next-Stage Due Date (`sla_due_at` / `3E` deadlines), and (c) Actual Execution Window (`actual_start`–`actual_finish`).
- **Time-Zone & Conflict Display:** Displays timestamps in user preference or site IANA time zone (explicitly labelled); flags technician double-booking, active `3N` room/equipment bookings, and overlapping `outage_window` shutdowns.
- **Separation from 52-Week PPM Gantt (`3D`):** The `3C` WO Calendar shows operational day/week/month Work Order execution across all WO types (including generated PPM WOs), whereas the `3D` 52-Week Gantt (`/app/maintenance/pm-calendar`) shows long-horizon annual PPM schedule forecasts (`2C-T51 pm_occurrences`).

### 10.3 Canonical Cross-Module Deep-Link Contracts (`NavigationResolver` / `RecordLink`)

- **Inbound Entry Points:** From `3A` Floor Plan (`/app/locations/:locationId/floor-plan` → "Raise WO" pre-fills `site_id`, `location_node_id`, `asset_id`); from `3B` Asset Profile (`/app/assets/:assetId` → Work Orders tab / "Create WO"); from `3Q` Service Request (`/app/requests/:requestId` → "Convert to WO"); from `3D` PPM Calendar/Plan (`/app/maintenance/pm-calendar` → generated WO link); from `3H` Inspection/CAPA (`/app/inspections/:inspectionId`, `/app/compliance/corrective-actions`); from `3R` Incident/Permit (`/app/safety/incidents`, `/app/safety/permits`); from `M01` Command Centre (`/app/operations/command-centre`).
- **Outbound Exit Points:** Clicking Location → `/app/locations/:locationId` or `/app/locations/:locationId/floor-plan?focusAsset=:assetId`; Asset → `/app/assets/:assetId`; Originating Request → `/app/requests/:requestId`; Originating PPM → `/app/maintenance/pm-plans`; Linked Permit → `/app/safety/permits`; Material Issue → `/app/inventory/transactions`.

---

## 11. Field-Level Functional Data Dictionary

| Field Group | Logical Field(s) | Exact Stage 2 Mapping | Requiredness & Validation | Visibility / Security |
|---|---|---|---|---|
| **Identity & Provenance** | WO Number, Type, Sub-Class, Origin Source, Originating Request, PPM Occurrence, Parent WO | `2C-T36.work_order_number`, `work_type`, `work_class`, `source_system`, `request_id`, `pm_occurrence_id`, `parent_work_order_id` *(+ `FD-DEC-013` proposed `work_order_type`/`origin_source`)* | `work_order_number` auto-generated unique per `account_id`; `work_type` mandatory (`NOT NULL`). | Read: all authorized WO viewers (`TPL-07`). |
| **Requester Details (`LEG-WO-03`)** | Requester Member / External Contact, Name, Phone, Email, Department, Channel, Reported At | Linked `2C-T33.requester_membership_id`, `requester_contact_id`, `contact_email`, `contact_phone`, `requester_department`, `channel`, `submitted_at` *(+ `FD-DEC-014` standalone WO requester columns candidate)* | Mandatory for `Reactive` and `Customer Service` WO types; optional for internal `PPM`/`Inspection`. | Contact PII governed by `2F-T17` FLS; masked from unauthorized external vendors if restricted. |
| **Canonical Location (`LEG-WO-04`)** | Site, Building, Floor, Zone, Space, Room | `2C-T36.site_id`, `location_node_id` → `2B-T03 sites`, `2B-T06 location_nodes` (5-level path resolved dynamically via ancestry) | `site_id` always `NOT NULL`; `location_node_id` mandatory for Reactive/PPM unless site-wide work explicitly selected. | Site-scoped RLS anchor (`TPL-07`). |
| **Asset Linkage (`LEG-WO-05/06`)** | Asset Category, Subcategory, Asset Name, Asset Tag / Reference Code, Serial Number | `2C-T36.asset_id` → `2C-T19 assets` (`asset_tag`, `name`, `serial_number`, `category_id` → `2C-T18`) *(+ `FD-DEC-015` optional `work_order_assets` join for multi-asset)* | Optional if location-only rule (`BR-3C-02`) permits; must match `(account_id, site_id)` and be non-disposed. | Inherits `2C-T19` `TPL-07`; never exposes `2C-T24` financials. |
| **Classification & Priority** | Title, Description, Impact, Urgency, Priority, Criticality, SLA Policy, Deadlines | `2C-T36.title`, `description`, `impact`, `urgency`, `priority`, `sla_policy_id`, `sla_response_due_at`, `sla_due_at` *(+ `3E` 4-stage projection `FD-DEC-019`)* | `title`, `impact`, `urgency`, `priority` `NOT NULL`; priority override requires permission + `change_reason`. | Priority & SLA summary client-visible where configured; override reason audited. |
| **Assignment & Schedule** | Assigned Team, Lead Tech, Supervisor, Vendor Org, Contract, Skills, Planned/Actual Dates, Outage & Downtime Windows | `2C-T36.assigned_team_id`, `lead_technician_membership_id`, `supervisor_membership_id`, `vendor_organisation_id`, `contract_id`, `required_skill_codes`, `planned_start/finish`, `actual_start/finish`, `outage_window`, `downtime_window`, `2C-T38.*` | `planned_finish >= planned_start`; `actual_finish >= actual_start`; vendor must be active in `2A`. | Vendor sees own assignments only; internal roster hidden from external requesters. |
| **Safety / QHSE Gates** | Risk Assessment Req/ID, Permit Req/ID, LOTO Req, Isolation Plan Ref, Method Statement | `2C-T36.risk_assessment_required`, `risk_assessment_id`, `permit_required`, `permit_id`, `loto_required`, `isolation_plan_ref`, `method_statement`, `2D-T32.*` | Enforced by `BR-3C-06` prior to `in_progress`. | Read by execution & HSE roles; issuer fields controlled by `3R`. |
| **Execution & Evidence (`LEG-WO-07`)** | Task Steps, Outcomes, Before/After Photos, Completion Summary, As-Found/As-Left Condition, Functional Test | `2C-T37.*`, `2D-T60.*`, `2D-T64.*` (`relationship_code`: `before_photo`/`after_photo`), `2C-T36.completion_summary`, `as_found_condition`, `as_left_condition`, `functional_test_result` | Before/After photos enforced per `BR-3C-05`; `scan_status = 'clean'` required. | `2D-T64.visibility_scope` separates `internal_only` vs. `client_visible` photos/notes. |
| **Failure & Closeout (`LEG-WO-10/14`)** | Problem/Cause/Remedy Codes, Failure Flag, RCA Record, QA Review, Customer Acceptance, Closed At | `2C-T36.problem_code`, `cause_code`, `remedy_code`, `failure_event_flag`, `customer_acceptance_state`, `closeout_reviewer_membership_id`, `closed_at`, `2C-T42.*`, `2C-T43.*` | Mandatory failure codes when `failure_event_flag = true`; `2C-T43` QA review enforced by workflow/SoD. | Internal technical diagnosis hidden from client portal unless marked client-visible. |
| **Labour, Materials & Commercial (`LEG-WO-13`)** | Regular/OT Hours, Materials Issued/Returned, Cost Lines, Total Cost, Currency, FM Private Margin | `2C-T39.*`, `2C-T40.*`, `2C-T41.*`, `2C-T36.actual_labor_hours`, `actual_material_cost`, `external_service_cost`, `actual_total_cost`, `currency_code`, `2C-T54.*` | Non-negative hours & net costs (`BR-3C-08`); FX rate required for multi-currency lines. | **`2C-T41`: `TPL-07F` Finance-Restricted**; **`2C-T54`: `TPL-05B` Executing FM Only**; `2F-T17` FLS masks cost columns on `2C-T36` from technicians & requesters. |

---

## 12. Search, Filtering, Saved Views, Sorting & Bulk Actions

- **Full-Text & Structured Search:** Instant search by `work_order_number`, `title`, `external_reference`, `asset_tag`, `serial_number`, location path, and requester name/contact.
- **Multi-Facet Filters:** Site, Building/Floor/Zone/Space/Room (hierarchical subtree filter), WO Type, Origin Source, Status (all 13 statuses), Priority, SLA Stage Status (`At Risk`, `Overdue`, `Breached`, `Met`), Assigned Team, Lead Technician, Vendor/Contractor, Asset Category/Asset, Permit/Safety Gate Flag, Planned Date Range, Due Date Range, and Custom Fields marked `searchable_flag = true` (`2D-T56`).
- **Saved Views & Role Presets:** Backed by `2C-T06 saved_views` and `2C-T07 saved_view_shares` (e.g., *"My Open Assigned WOs"*, *"Awaiting Permit/Parts"*, *"Overdue Critical Reactive"*, *"Pending Supervisor QA"*).
- **Governed Bulk Actions (Permission + Batch Audit):** Bulk Assign/Reassign Team or Vendor, Bulk Reschedule Planned Dates, Bulk Status Update (only where all target WOs satisfy transition guards — e.g., Bulk Cancel with mandatory reason), and Bulk Export (CSV/Excel/PDF strictly enforcing RLS and `2F-T17` FLS redaction). Bulk Closeout bypassing mandatory tasks, photos, or QA SoD is **strictly prohibited**.

---

## 13. Mobile & Field-User Behaviour (`LEG-PLT-03`, `OD-17`)

Domain `3C` defines the following operational field-execution contract consumed by **Domain `3G` (Mobile-First Field Execution)**:

1. **Responsive Mobile Workbench (`/app/technician/workbench` & `/app/work-orders/:workOrderId`):** Touch-friendly task checklists (`2C-T37`), one-tap status progression (`Accept → Arrived/In Progress → On Hold → Complete`), QR asset/location scan verification (`3B`/`3A`), and concise safety-gate banner (PTW/LOTO status).
2. **Native Camera Before/After Photo Capture (`LEG-WO-07`):** Supports multi-photo capture directly from smartphone camera with mandatory stage tag (`Before`, `In Progress`, `After`), automatic client capture timestamp, actor attribution, optional EXIF/GPS stripping per privacy policy, client-side compression, and server-side SHA-256 checksum + malware scan (`2D-T60`).
3. **Offline / Poor-Connectivity Interface (`OD-17`):** When offline execution is enabled by `OD-17`, `3G` queues WO task answers, status timestamps, labour logs, and photo binaries locally with deterministic `idempotency_key` and captured device timestamps (`client_captured_at` distinguished from server `synced_at`). `3C` validates queued mutations server-side on reconnect — enforcing optimistic concurrency (`version`), active safety-gate checks, and routing any cancelled/reassigned conflict to Supervisor Resolution without losing captured evidence.

---

## 14. Integration, Import/Export, External Service & Portability Boundaries

- **Outbound/Inbound API & Webhooks (`3K` / `OD-07`):** REST/OpenAPI endpoints for WO creation (e.g., BMS/IoT FDD alarms, external client ITSM/helpdesk portals, ERP work-order sync) with strict `external_reference` + `source_system` correlation, idempotency headers, and `account_id` OAuth/JWT token scoping.
- **Controlled Data Import (`2D-T58`):** Bulk migration of historical or open WOs during mobilization (`3L`) requires dry-run validation against `sites`, `location_nodes`, `assets`, `work_type`, and `currency_code`.
- **Export Parity:** CSV/XLSX/PDF Work Order packets (including embedded before/after photos for client closeout reports) execute strictly through server-side RLS + `2F-T17` FLS filters so internal notes, `2C-T41` costs, and `2C-T54` FM margins never leak into client or technician exports.
- **Three-Deployment-Model Portability (`Deployment Architecture v1.0`):** All `3C` logic relies exclusively on standard PostgreSQL/RLS, portable S3-compatible/local binary storage adapters for photos (`2D-T60`), and portable async job queues (`2F-T34`) — zero proprietary cloud-vendor lock-in across Shared Cloud, Dedicated Cloud, and Customer On-Premise.

---

## 15. Notifications, Reminders, Escalations & Audit Events

| Event Trigger | Recipients | Channel(s) (`2C-T08`) | Mandatory Audit Record |
|---|---|---|---|
| **WO Created / Converted from `3Q`** | Triage Team / Assigned Dispatcher; Requester (if `client_visible`) | In-App, Email, Push | `2C-T44` (`NULL → draft/ready`), `2D-T45` |
| **WO Dispatched / Reassigned / Handed Over** | Assigned Technician / Team Lead / Vendor Coordinator | In-App, Push, Email, Portal | `2C-T38`, `2C-T44`, `2D-T45` |
| **Assignment Declined** | Dispatcher & Maintenance Supervisor | In-App (High Priority), Email | `2C-T38` (`decline_reason`), `2C-T44`, `2D-T45` |
| **HSE Gate Blocked / Permit Expired (`3R`)** | Technician, Supervisor, HSE Permit Issuer | In-App, Push | `2C-T44` (`awaiting_permit`), `2D-T45` |
| **SLA Pre-Breach Warning / Stage Breach (`3E`)** | Assigned Technician, Supervisor, SLA Manager, Escalation Chain | In-App, Email, Push | `2C-T45` (`TPL-10`), `2D-T45` |
| **WO Completed / Pending QA or Client Acceptance** | Supervisor (`2C-T43`) and/or Requester / Client Rep (`3Q`) | In-App, Email, Portal | `2C-T44`, `2C-T43`, `2D-T45` |
| **WO Reopened / Cancelled / Priority Overridden** | Supervisor, Dispatcher, Assigned Team/Vendor, Requester | In-App, Email | `2C-T44` (`reason_code`/`reason_text`), `2D-T45` (`before_json`/`after_json`) |

---

## 16. Security, Tenant Isolation, RBAC, FLS, SoD & Stage 3 `v1.6` RLS Implications

*Reference: Stage 3 Security Architecture & RLS Policy Matrix (`v1.6` — Draft for Technical Review, Not Yet Approved; zero live RLS verification performed).*

1. **Tenant & Site Isolation (`TPL-07`):** Every query and mutation on `2C-T36..T40`, `2C-T42..T43`, and `2D-T32` enforces `account_id = verified_account_id` AND (`site_scope_mode = 'all'` OR `site_id = ANY(allowed_site_ids)`), with zero cross-account foreign keys.
2. **Commercial & Financial Confidentiality (`TPL-07F`, `TPL-05B` & `2F-T17` FLS):**
   - `2C-T41 work_order_cost_lines` is governed by **`TPL-07F` (Finance-Restricted)** — technicians, dispatchers, and requesters receive `0` rows from UI, API, and exports.
   - `2C-T54 fm_commercial_execution_extensions` is governed by **`TPL-05B` (Account-Owned Extension)** — strictly visible ONLY to the executing FM Provider's Finance/Commercial role inside the FM Provider's own Account (`zero grantor visibility ever`).
   - Summary cost fields on `2C-T36` (`estimated_cost`, `actual_material_cost`, `external_service_cost`, `actual_total_cost`) and `2C-T39.billable_rate` are protected via `2F-T17` Field-Level Security (FLS) for non-commercial roles.
3. **Client-Visible vs. Internal Data Separation:** Work logs, diagnosis notes, and `2D-T64` photos enforce explicit `visibility_scope` (`internal_only` vs. `client_visible`), preventing internal fault commentary or commercial disputes from leaking to occupant/client portals (`3Q`).
4. **Cross-Account Federation (`2A-T34..T37`):** External FM/Vendor Accounts executing WOs under an active `collaboration_grant_id` (`scope_level` = site/contract/work_order) can access ONLY granted WOs, must stamp `executing_account_id` + `collaboration_grant_id` on every write (`2C-T36`, `T38`, `T39`, `T40`, `T44`, `T45`), and are strictly denied grantor financials (`2C-T41`) and ungranted sites/assets.
5. **Segregation of Duties & Maker-Checker (`2F-T19`):** Server-enforced SoD prevents: (a) completing technician self-approving their own `2C-T43` supervisor QA review when maker-checker is active; (b) technician self-approving their own `2C-T39` timesheet; (c) requester self-approving chargeable WO authorization; (d) single-actor unauthorized priority downgrade or reopen where Governance Matrix (`3M`) requires dual control.
6. **Append-Only Immutability (`TPL-10`) & Retention:** `2C-T44 work_order_status_history` and `2D-T45 audit_logs` permit `INSERT`/`SELECT` only (zero `UPDATE`/`DELETE`); `2C-T36.legal_hold = true` blocks soft-archive and retention purge.
7. **Stage 3 Security Deltas Logged for Workstream 6 Review:** (a) Confirm `TPL-07` RLS policies for any approved `DB-2` candidates (`work_order_types`, `work_order_assets`); (b) Verify `2D-T64.visibility_scope` server-side enforcement on signed photo URL generation for external requesters vs. contractors; (c) Verify `2F-T17` FLS parity on CSV/PDF WO closeout exports.

---

## 17. No-Code Capability Boundaries (Locked 10 Mandatory + 2 Supporting)

| # | Mandatory No-Code Capability | Domain `3C` Usage (Tenant-Configurable) | Hard Platform Boundaries (Non-Overridable) |
|---:|---|---|---|
| 1 | **Visual Form Builder (`2F-T22`)** | Designs separate intake & edit forms per WO type (`Reactive`, `Corrective`, `Rectification`, `Inspection`, `Customer Service`, `PPM`) (`LEG-WO-02`) with conditional sections & field requiredness. | Cannot remove mandatory identity (`account_id`, `site_id`, `work_type`), bypass `BR-3C-01` hierarchy integrity, or hide mandatory safety-gate indicators. |
| 2 | **Page & Layout Builder (`2F-T23`)** | Customizes WO Detail tabs, summary cards, role-specific workbench panels, and printable closeout views. | Cannot render `TPL-07F` (`2C-T41`), `TPL-05B` (`2C-T54`), or `2F-T17`-masked columns to unauthorized roles. |
| 3 | **Workflow Designer (`2D-T48..T53`)** | Configures per-WO-type approval chains, triage routing, QA verification steps, and customer acceptance gates. | Must operate strictly within canonical `2C-T36` states and cannot bypass `BR-3C-06` HSE gates or `2F-T19` SoD rules. |
| 4 | **Business Rules Engine (`2F-T29`)** | Configures auto-triage rules, mandatory before/after photo thresholds, failure-code requirements on critical assets, and escalation triggers. | Cannot disable server-side foreign-key validation, cost roll-up integrity (`BR-3C-08`), or append-only history logging (`2C-T44`). |
| 5 | **Automation Builder (`2F-T30`)** | Automates duplicate alerts, vendor dispatch notifications, overdue reminders, follow-up WO spawning on failed QA, and status webhooks. | Executes inside `account_id` boundary via `2F-T34` with bounded retries and idempotency keys; zero cross-account leakage. |
| 6 | **Custom Module / Entity Builder (`2F-T25..T28` + `2D-T56..T57`)** | Adds tenant-specific custom fields (`2D-T56..T57`) per WO type (e.g., warranty claim ref, room access permit ref) and links custom entities via `2F-T28`. | Zero tenant DDL; cannot replace core `2C-T36..T44` operational schema or weaken relational FKs. |
| 7 | **Report & Dashboard Designer (`2D-T42..T44`, `2C-T02..T05`)** | Builds backlog, ageing, first-time-fix, trade workload, repeat-fault, and cost-by-building dashboards. | Every report/export executes through server-side RLS + `2F-T17` FLS; commercial reports restricted to finance roles. |
| 8 | **Permissions Configuration (`2F-T14..T19`)** | Grants role-based action privileges (create, dispatch, verify, reopen, override priority), FLS masks, and SoD conflict rules. | Cannot weaken Stage 3 RLS `account_id`/site boundaries, `TPL-07F`, `TPL-05B`, or `TPL-10`. |
| 9 | **Configuration Publishing (`2F-T02..T10`)** | Publishes per-WO-type forms, rules, and workflows through Draft → Validate → Publish release sets with versioned history. | Config-only rollback restores form/rule definitions only — **never** alters or rolls back committed operational WO data or `2C-T44` history. |
| 10 | **Multi-Tenant Configuration (`2A-T02`, `2F-T01`)** | Isolates WO type forms, numbering prefixes, lookback windows, and default currencies per `account_id`. | Strict tenant isolation; zero cross-tenant metadata bleed across Shared, Dedicated, and On-Premise models. |

*Two Supporting Builders (Outside Locked 10):* **Notification/Template Builder** (client vs. internal WO alert templates) and **Integration/Connector Builder** (BMS/ITSM/ERP inbound WO webhook mappings) — both strictly bounded by `account_id` and `OD-07`.

---

## 18. Stage 2 Database Reconciliation & Provisional Database Impact (`DB-0`–`DB-4`)

*Audit Scope: Verified directly against approved `Package 2C` (`2C-T30..T54`), `Package 2B` (`2B-T03/T06/T14`), `Package 2D` (`2D-T05/T07/T09..T12/T31..T32/T36/T45..T64`), and `Package 2F` (`2F-T01..T36`). All `DB-2` items are **proposals only** for Workstream 5 formal change control; zero Stage 2 edits or SQL/DDL executed.*

| `LEG-*` ID(s) | Existing Stage 2 Table(s) & Verified Columns | Classification | Detailed Reconciliation & Provisional Impact |
|---|---|---|---|
| `LEG-WO-01`, `LEG-WO-02` | `2C-T36.work_type`, `work_class`, `source_system`; `2F-T22` dynamic forms; `2D-T56..T57` custom fields | **`DB-1` / `DB-2` Candidate** | `2C-T36.work_type` CHECK currently has `'corrective'`, `'preventive'`, `'inspection'`, `'statutory_compliance'`, `'predictive'`, `'project'`, `'install_move'`, `'emergency'`, `'rework'` — missing explicit `'reactive'`, `'rectification'`, `'customer_service'` and dedicated `origin_source`. **Proposed `DB-2` Candidate (`FD-DEC-013`):** either controlled `work_order_types` configuration table binding each account/type to a `2F-T22` form, `2D-T48` workflow, and mandatory-photo/location-only flags + `work_order_type_id` / `origin_source` on `2C-T36`, OR controlled `DB-1` CHECK extension + `work_class` binding. |
| `LEG-WO-03` | `2C-T33.requester_membership_id`, `requester_contact_id`, `contact_email`, `contact_phone` (via `2C-T36.request_id`) | **`DB-1` / `DB-2` Candidate** | `2C-T36` has **zero direct requester columns**. If standalone Reactive WOs are permitted without auto-creating a `2C-T33` Service Request (`FD-DEC-014`), propose nullable requester columns on `2C-T36` (`requester_membership_id`, `requester_contact_id`, `requester_name_snapshot`, `requester_phone`, `requester_email`, `intake_channel`) in Workstream 5. |
| `LEG-WO-04`, `LEG-WO-05` | `2C-T36.site_id`, `location_node_id`, `asset_id`; `2B-T03/T06`; `2C-T18/T19` | **`DB-0`** | Approved composite FKs `(account_id, site_id, location_node_id)` and `(account_id, site_id, asset_id)` fully satisfy canonical 5-level location and cascading asset lookup. |
| `LEG-WO-06`, `LEG-WO-09` | `2C-T36` (86 cols), `2C-T37..T44` | **`DB-0` / `DB-2` Candidate** | Core single-asset WO model is fully supported (`DB-0`). If grouped multi-asset WOs are approved (`OD-11`, `FD-DEC-015`), propose `work_order_assets` join table (`account_id`, `work_order_id`, `asset_id`, `location_node_id`, `is_primary`, `asset_outcome_status`) rather than forcing asset lists into JSON. |
| `LEG-WO-07` | `2D-T60 documents`, `2D-T64 document_links` (`entity_type`, `entity_id`, `relationship_code`, `visibility_scope`) | **`DB-1`** | Existing `2D-T60`/`2D-T64` tables support WO and task-level photos; requires controlled lookup values on `relationship_code` (`before_photo`, `after_photo`, `in_progress_evidence`, `safety_evidence`) and `visibility_scope` (`internal_only`, `client_visible`) + optional `captured_at` metadata (`DB-1`). |
| `LEG-WO-08` | `2C-T36.planned_start`, `planned_finish`, `sla_due_at`, `actual_start`, `actual_finish`, `status`; `2C-T38` | **`DB-0` / `DB-1`** | Existing columns support WO Calendar & Dispatch Board; confirm composite calendar range index `(account_id, site_id, status, planned_start, planned_finish)` in Workstream 5 (`DB-1`). |
| `LEG-WO-10`, `LEG-WO-11`, `LEG-WO-12`, `LEG-WO-13`, `LEG-WO-15` | `2C-T36`, `2C-T38..T42`, `2C-T44`, `2C-T54`, `2D-T05/T07/T32/T36/T45` | **`DB-0`** | All failure coding, safety/permit/inspection linkages, multi-party dispatch/handover, labour/material/FX cost roll-ups, private FM extensions, and append-only status/audit histories are fully represented in approved Stage 2. |
| `LEG-WO-14` | `2C-T36.status`, `customer_acceptance_state`, `closeout_reviewer_membership_id`, `closed_at`, `change_reason`; `2C-T43`; `2C-T44` | **`DB-1` / `DB-2` Candidate** | Supports QA review, rework WO link, and closeout; `2C-T36.status` CHECK lacks explicit `'awaiting_access'`, `'awaiting_client'`, `'reopened'` (either modelled via `on_hold` + controlled `hold_reason_code` and `2C-T44` `transition_code = 'reopen'` [`DB-1`], or explicit status enum / `reopen_count` extension [`DB-2` candidate, `FD-DEC-015`]). |

---

## 19. Cross-Domain Dependencies & Interface Contracts

*Full structured contracts are maintained in `FacilityFlow_Workstream3_Domain_Dependencies_and_Interfaces.md` (`v1.2`, Section `§4.3`, IDs `IF-3C-01`–`IF-3C-09`). Summary:*

- **`IF-3C-01` (`3C ↔ 3A` Drawings/Spatial):** Live open-WO badge projection onto `2B-T13`/`2B-T14` floor plans via `location_node_id`/`asset_id`; one-click WO launch from floor plan pins pre-populating canonical location & asset.
- **`IF-3C-02` (`3C ↔ 3B` Assets):** Active-asset cascading lookup, disposed-asset creation guard, bidirectional WO history tab on `/app/assets/:assetId`, failure-event posting (`2C-T42` → `2C-T25`/`2C-T26`), and condition-finding WO spawning (`LEG-AST-11`).
- **`IF-3C-03` (`3C ↔ 3D` PPM):** Governed `3D → 3C` idempotent WO creation from `2C-T51 pm_occurrences` with `job_plan_revision` and `2C-T37` task snapshot; `3C → 3D` completion/cancellation callback updating `2C-T51.completed_at`/`status` and `last_executed_at`.
- **`IF-3C-04` (`3C ↔ 3E` Priority & 4-Stage SLA):** `3C` passes WO context (type, category, site, asset criticality, team/vendor, contract, priority) to `3E` for policy resolution & 4-stage deadline calculation; `3C` emits lifecycle crossing timestamps (`acknowledged`, `arrived/in_progress`, `contained`, `completed`, `on_hold`/`resumed`, `reopened`, `cancelled`) to `3E`.
- **`IF-3C-05` (`3C ↔ 3F` Inventory/Stock):** `3C` requests/reserves/issues/returns parts exclusively through `3F` (`2D-T09..T12`), synchronizing `2C-T40 work_order_materials` and posting material cost lines to `2C-T41`.
- **`IF-3C-06` (`3C ↔ 3G` Mobile Field Execution):** Consumes `3G` mobile responsive shell, camera photo capture, QR asset scanning, and offline sync/idempotency queue (`OD-17`).
- **`IF-3C-07` (`3C ↔ 3H` Inspections & Compliance):** Bidirectional links from `2D-T05 inspections` and `2D-T07 corrective_actions` (`work_order_id`) to `3C` rectification/inspection WOs without duplicating inspection templates or scoring records.
- **`IF-3C-08` (`3C ↔ 3R` QHSE/PTW/RAMS/Incidents):** Enforces pre-start RA/PTW/LOTO gates (`2D-T29`, `2D-T31`, `2D-T32`) and links `2D-T36 incident_actions` without duplicating safety records.
- **`IF-3C-09` (`3C ↔ 3Q` Customer Service):** Governed `2C-T33 service_requests → 2C-T36 work_orders` conversion/linkage preserving `client_visible` vs. `internal_only` data boundary and requester feedback/acceptance synchronization.

---

## 20. Data Migration, Bulk Import & Operational Readiness Requirements

1. **Migration Scope (`3L` Mobilization):** Support importing open/active legacy WOs and closed historical WO summaries (mapped to canonical `sites`, `location_nodes`, `assets`, `work_type`, `currency_code`, and `external_reference`) via `2D-T58 data_import_jobs` with dry-run validation.
2. **Legacy Historical Preservation:** Closed legacy WOs migrate with original `created_at`, `completed_at`, `closed_at`, and `source_system` preserved read-only without re-triggering live notifications or `3E` SLA alerts.
3. **Readiness Gates:** Prior to go-live per account/site, verify: published WO-type forms (`2F-T22`), active priority/SLA mappings (`3E`), canonical 5-level locations (`2B`), active asset register (`3B`), dispatch teams/vendors (`3J`), and configured HSE gate rules (`3R`).

---

## 21. Performance, Scale & Operational Constraints

- **Scale Targets:** Support accounts with `>= 500,000` cumulative Work Orders (`>= 25,000` concurrent open WOs), `>= 50` tasks per WO, and `>= 20` photos per WO without degrading Calendar or Dispatch Board responsiveness.
- **Query Discipline:** Paginated server-side keyset/cursor filtering on `/app/work-orders`; bounded date-window queries on WO Calendar and Dispatch Board; asynchronous image thumbnailing & malware scanning (`2F-T34`) so mobile photo capture never blocks technician workflow.
- **Availability & Integrity:** Optimistic locking (`version`), idempotency keys, and atomic DB transactions around status change + `2C-T44` append + `3E` clock event emission prevent split-brain states.

---

## 22. Acceptance Criteria & Scenario Traceability

All `20` Domain `3C` acceptance scenarios (`AT-3C-01`–`AT-3C-20`) are defined in full single-line Given/When/Then format in `docs/requirements/FacilityFlow_Expanded_Operations_Acceptance_Catalogue.md` (`v1.2`), covering all `9` mandatory classes. Runtime execution status: **`0 / 20` Executed — `Not Verified`**.

| Scenario ID | Linked `LEG-*` & `FD-3C-*` | Mandatory Category | Key Verification Focus | Status |
|---|---|---|---|---|
| `AT-3C-01` | `LEG-WO-01`, `LEG-WO-02`, `FD-3C-01` | Positive Flow | Select WO type (`Reactive`/`Corrective`/`Rectification`/`Inspection`/`Customer Service`) & render type-specific `2F-T22` form (`FD-DEC-013`). | `Not Verified` |
| `AT-3C-02` | `LEG-WO-03..06`, `FD-3C-02..04` | Positive Flow | Reactive intake with requester details, 5-level Location (`Building → Floor → Zone → Space → Room`), and cascading Asset lookup/link. | `Not Verified` |
| `AT-3C-03` | `LEG-WO-04`, `LEG-WO-06`, `FD-3C-03`, `FD-3C-04` | Positive Flow | Location-only Reactive WO (`asset_id IS NULL`) succeeds where permitted and rejects where asset is mandatory (`BR-3C-02`). | `Not Verified` |
| `AT-3C-04` | `LEG-WO-04..06`, `FD-3C-03`, `FD-3C-04` | Negative / Validation | Reject cross-site location/asset mismatch, out-of-hierarchy room selection, and WO creation against `disposed`/`decommissioned` asset (`BR-3C-03`). | `Not Verified` |
| `AT-3C-05` | `LEG-WO-07`, `FD-3C-08` | Positive Flow | Before & After photo upload, stage tagging, and attribution across Reactive, Corrective, Inspection, Rectification, Customer Service, and PPM WOs. | `Not Verified` |
| `AT-3C-06` | `LEG-WO-07`, `LEG-WO-11`, `FD-3C-08`, `FD-3C-09` | Negative / Validation | Block `in_progress` without approved RA/active PTW/LOTO (`BR-3C-06`) and block `completed` without mandatory clean before/after photos (`BR-3C-05`). | `Not Verified` |
| `AT-3C-07` | `LEG-WO-08`, `FD-3C-07` | Positive Flow | Work Order Calendar displays open, upcoming, overdue, on-hold, completed, and cancelled WOs with status filters & `OD-16` date-basis mode. | `Not Verified` |
| `AT-3C-08` | `LEG-WO-12`, `FD-3C-06` | Positive Flow | Team/technician/vendor dispatch, accept, decline with mandatory reason, reassignment, and shift handover (`2C-T38`). | `Not Verified` |
| `AT-3C-09` | `LEG-WO-13`, `FD-3C-10` *(Interfacing: `LEG-STK-03..05`)* | Positive Flow | Labour logging (`2C-T39`), `downtime_window`, `3F` material issue/return (`2C-T40` ↔ `2D-T12`), and FX-audited `2C-T41` cost roll-up (`BR-3C-08`). | `Not Verified` |
| `AT-3C-10` | `LEG-WO-10`, `LEG-WO-14`, `FD-3C-11` | Positive Flow | Problem/cause/remedy + `2C-T42` RCA, `2C-T43` supervisor QA pass/rework, client acceptance, closeout, and governed reopen (`FD-DEC-015`). | `Not Verified` |
| `AT-3C-11` | `LEG-WO-09`, `LEG-WO-14`, `FD-3C-05`, `FD-3C-11` | Negative / Validation | Reject illegal state transition (e.g., `draft → closed`), incomplete mandatory `2C-T37` tasks, missing failure codes when `failure_event_flag = true`, and cancellation without reason. | `Not Verified` |
| `AT-3C-12` | `LEG-WO-13`, `LEG-WO-14`, `LEG-WO-15`, `FD-3C-10..12` | Permission / RBAC / FLS / SoD | `TPL-07F` denies `2C-T41` to non-finance roles; `TPL-05B` denies `2C-T54` to grantor; `2F-T19` blocks technician self-approving own `2C-T43` QA review. | `Not Verified` |
| `AT-3C-13` | `LEG-WO-12`, `LEG-WO-15`, `FD-3C-06`, `FD-3C-12` *(Interfacing: `LEG-CS-08`)* | Cross-Account / Federation Isolation | Unrelated Account B gets `0` rows; federated Vendor Account C accesses only granted WOs (`executing_account_id` stamped); external requester sees `client_visible` notes/photos only. | `Not Verified` |
| `AT-3C-14` | `LEG-WO-03`, `LEG-WO-09`, `FD-3C-02`, `FD-3C-05` | Duplicate / Retry / Idempotency | Duplicate reactive intake detection prompts confirmation; retried submit with same `idempotency_key` returns single WO; stale `version` returns `409 OPTIMISTIC_LOCK_CONFLICT`. | `Not Verified` |
| `AT-3C-15` | `LEG-WO-07`, `FD-3C-08` | Failure / Recovery | Malware-infected photo quarantined (`SCAN_NOT_CLEAN`); permit expiry mid-execution transitions WO to `awaiting_permit`; offline `3G` sync conflict (`OD-17`) routes to supervisor queue without evidence loss. | `Not Verified` |
| `AT-3C-16` | `LEG-WO-15`, `FD-3C-12` | Audit & Immutability | `TPL-10` rejects `UPDATE`/`DELETE` on `2C-T44` status history; `legal_hold = true` blocks archive/purge; all priority/assignment/state edits logged in `2D-T45`. | `Not Verified` |
| `AT-3C-17` | `LEG-WO-08`, `LEG-WO-09`, `FD-3C-05`, `FD-3C-07` | Boundary / Scale | Calendar & Dispatch Board filter cleanly across large WO volume (`25,000` open WOs); acyclic parent/child WO chain blocks circular `parent_work_order_id`. | `Not Verified` |
| `AT-3C-18` | `LEG-WO-06`, `LEG-WO-09`, `LEG-WO-11`, `FD-3C-04`, `FD-3C-05` *(Interfacing: `LEG-CAD-04`, `LEG-AST-07`, `LEG-CS-06`)* | Data Integrity / Cross-Domain Sync | Bidirectional linkage verified across `3A` drawing launch, `3B` asset WO tab, `3Q` request conversion (`request_id`), `3D` PPM occurrence (`pm_occurrence_id`), and `3H` inspection/CAPA links without duplicating masters. | `Not Verified` |
| `AT-3C-19` | `LEG-WO-02`, `FD-3C-01`, `FD-3C-12` | No-Code Governance | Publishing a `2F-T22` Reactive form change and rolling back config preserves captured WO data; No-Code rule cannot bypass server-side `account_id`, HSE PTW gate, or `TPL-07F` FLS. | `Not Verified` |
| `AT-3C-20` | `LEG-WO-15`, `FD-3C-12` *(Interfacing: `LEG-SLA-02`, `LEG-SLA-12`, `LEG-SLA-18`)* | Data Integrity / Cross-Domain Sync | Priority assignment and lifecycle transitions on a `3C` WO trigger `3E` 4-stage deadline calculation and stage actual timestamps cleanly without mutating historical SLA outcomes. | `Not Verified` |

---

## 23. Open Decisions & Recommended Options

| Decision ID | Linked `LEG-*` / `OD-*` | Open Question & Bounded Options | Recommended Provisional Baseline | Status |
|---|---|---|---|---|
| `OD-16` *(Phase 1)* | `LEG-WO-08` | **WO Calendar Default Date Basis:** Plot by (A) `planned_start`/`planned_finish`, (B) SLA due date (`sla_due_at`), or (C) toggleable modes with Planned Window default? | Option C (toggleable modes; default Planned Window with SLA due markers). | **Open — Decision Required** |
| `FD-DEC-013` *(New Batch 2)* | `LEG-WO-01`, `LEG-WO-02`, `LEG-PPM-01` | **Work Order Type vs. Origin/Source Taxonomy & Per-Type Form Governance:** `2C-T36.work_type` lacks `'reactive'`, `'rectification'`, `'customer_service'` and dedicated `origin_source`. **Option A (`DB-1`):** Extend `work_type` CHECK + bind per-type `2F-T22` forms via `work_class`. **Option B (`DB-2` BCR):** Introduce controlled `work_order_types` config table (`code`, `name`, `form_definition_id`, `workflow_definition_id`, `allow_location_only`, `require_before_after_photos`) + `work_order_type_id` & immutable `origin_source` on `2C-T36` separating classification from PPM/SR/Inspection origin. | **Option B** (cleanly satisfies `LEG-WO-01` & `LEG-WO-02` without overloading `work_type` or conflating PPM origin with corrective work class). | **Open — Provisional Baseline Proposed** |
| `FD-DEC-014` *(New Batch 2)* | `LEG-WO-03`, `LEG-CS-01`, `LEG-CS-06`, `OD-22` | **Standalone Reactive WO Requester Persistence vs. Companion Service Request:** `2C-T36` has no requester columns (`2C-T33` holds them). **Option A (`DB-0`):** Every Reactive/Customer Service WO auto-creates or links a companion `2C-T33 service_requests` record. **Option B (`DB-2` BCR):** Add nullable requester snapshot/FK columns (`requester_membership_id`, `requester_contact_id`, `requester_name_snapshot`, `requester_phone`, `requester_email`, `intake_channel`) on `2C-T36` for direct Reactive WOs while keeping `request_id` authoritative when converted from `3Q`. | **Option B** (prevents artificial Service Request bloat for walk-up/phone technician-logged reactive WOs while keeping `3Q` authoritative for portal requests). | **Open — Decision Required** |
| `FD-DEC-015` *(New Batch 2)* | `LEG-WO-06`, `LEG-WO-09`, `LEG-WO-14`, `OD-11` | **WO Hold Sub-States, Controlled Reopen & Multi-Asset WO Persistence:** (1) Should `awaiting_access`, `awaiting_client`, and `reopened` use `2C-T36.status = 'on_hold'` + controlled `hold_reason_code` and `2C-T44` `transition_code = 'reopen'` (`DB-1`), or extend `2C-T36.status` CHECK + `reopen_count` (`DB-2`)? (2) If `OD-11` permits grouped multi-asset WOs, add normalized `work_order_assets` join table (`DB-2`) vs. restrict `2C-T36` to 1 primary asset + child WOs (`DB-0`)? | Sub-part (1): **`DB-1`** controlled `hold_reason_code` + `reopen_count` metadata if needed; Sub-part (2): **`work_order_assets` (`DB-2`)** contingent on `OD-11`. | **Open — Decision Required** |

---

## 24. Assumptions, Risks & Constraints

- **Key Assumptions:** Canonical 5-level Location Master (`Package 2B`) and Asset Register (`3B`) are populated prior to production WO intake; `3E` SLA Engine and `3R` PTW Engine are implemented in tandem for full enforcement.
- **Key Risks:** (1) Conflating `3Q` Service Requests with `3C` Reactive WOs risks duplicate tickets or broken client privacy (`mitigated by FD-DEC-014` & `IF-3C-09`); (2) Unbounded No-Code form edits could break required triage/safety fields (`mitigated by BR-3C-11`); (3) High-volume mobile photo uploads over poor connectivity require resilient chunked upload + `3G` offline queue (`OD-17`).
- **Constraints:** Strict 14-module lock; zero Stage 2/3 edits, SQL/DDL, or `src/` modifications during Workstream 3.

---

## 25. Implementation Handoff Notes (Design-Only — No Code or SQL)

1. **Workstream 4 (Architecture):** Confirm registered M05 routes (`4.5.5`–`4.5.9`), Calendar component architecture, signed-URL photo upload/scan pipeline, and whether `/app/admin/work-order-types` is needed as a sub-route under M14.
2. **Workstream 5 (Database Impact Reconciliation):** Evaluate `FD-DEC-013` (`work_order_types` / `origin_source`), `FD-DEC-014` (direct requester fields on `2C-T36`), `FD-DEC-015` (`work_order_assets` / hold/reopen controls), and `DB-1` calendar index & `2D-T64.relationship_code` lookup constraints via formal Stage 2 BCR.
3. **Workstream 6 (Security & RLS):** Validate Stage 3 `v1.6` RLS policies (`TPL-07`, `TPL-07F`, `TPL-05B`, `TPL-10`), `2F-T17` FLS export redaction, `2F-T19` QA/timesheet SoD, and `2D-T64.visibility_scope` photo isolation for client vs. internal vs. federated vendor callers.

---

## 26. Revision History & QA Sign-Off Record

| Version | Date | Authoring Checkpoint | Summary of Changes | Runtime Verification Status |
|---|---|---|---|---|
| `v1.0` | `2026-12-12` | Workstream 3 — Batch 2 Checkpoint 1 | Complete 26-section Domain `3C` functional specification mapping `15 / 15` `LEG-WO-01..15`, `12` `FD-3C-*` capabilities, exact `Package 2C` (`2C-T36..T44`, `T54`) & `2D`/`2F` column mapping, `3` new decisions (`FD-DEC-013..015`), and `20` acceptance scenarios (`AT-3C-01..20`). | **`Not Verified`** *(Pre-database design only)* |

# FacilityFlow — Workstream 3D Functional Specification: PPM Scheduling, Triggers, Procedures & 52-Week Gantt

## 1. Document Control & Traceability Header

| Control Attribute | Value |
|---|---|
| **Document ID** | `FF-WS3D-FS-001` |
| **Document Version** | `v1.0` *(Workstream 3 — Batch 2 Initial Complete Functional Specification)* |
| **Status** | Draft for Functional Review — Pre-Database Specification |
| **Workstream & Domain** | Workstream 3 — **Domain `3D`: PPM Scheduling, Triggers, Procedures & 52-Week Gantt** (`Batch 2`) |
| **Primary FacilityFlow Module** | **Module 05: Service Desk & Maintenance** *(Interfaces with M02 Locations/Drawings, M03/M09 Bookings, M04 Assets, M06 Inspections, M07 Inventory, M08 Vendors/Contracts, M11 Safety/PTW, M12 Meters, M14 Admin)* |
| **Registered Application Routes (`src/config/routes.ts`)** | `3` Blueprint pages (`4.5.10`–`4.5.12`) / `3` registered M05 PPM route patterns (`/app/maintenance/pm-plans`, `/app/maintenance/pm-calendar`, `/app/maintenance/job-plans`) *(plus M05 WO execution routes owned by `3C` and M14 Admin settings; currently placeholder UI; `Not Verified`)* |
| **Primary `LEG-*` IDs Owned (`23`)** | `LEG-PPM-01` through `LEG-PPM-23` *(100% of `PPM` family; zero unmapped IDs)* |
| **Secondary / Interfacing `LEG-*` IDs** | `LEG-AST-07` (`3B`), `LEG-WO-07` (`3C`), `LEG-SLA-01..18` (`3E`), `LEG-STK-03..05` (`3F`), `LEG-PLT-03` (`3G`), `LEG-CMP-02`/`04` (`3H`), `LEG-BKG-06` (`3N`), `LEG-UTL-02` (`3P`), `LEG-QHSE-04`/`05` (`3R`) |
| **Authoritative Stage 2 Baseline Tables** | `2C-T46 job_plans` (23 cols), `2C-T47 job_plan_tasks` (18 cols), `2C-T48 pm_plans` (49 cols), `2C-T49 pm_schedules` (27 cols), `2C-T50 pm_plan_targets` (18 cols), `2C-T51 pm_occurrences` (24 cols), `2C-T52 maintenance_routes` (20 cols), `2C-T53 maintenance_route_stops` (21 cols) *(interfacing `2C-T36`/`2C-T37` WOs/tasks, `2C-T19` assets, `2C-T28`/`T29` meters/readings, `2A-T26` availability calendars, `2D-T31..T32` permits, `2D-T60`/`T64` photos, `2F-T34` execution job queue)* |
| **Related Open Decisions** | Phase 1: `OD-11`, `OD-12`, `OD-13`, `OD-14`, `OD-17`, `OD-20` · Batch 2 New: `FD-DEC-016`, `FD-DEC-017`, `FD-DEC-018` |
| **Date Created** | `2026-12-12` |
| **Governance & Runtime Status** | Pre-database functional specification only. **Zero SQL/DDL, zero code edits, zero Stage 2/3 modifications.** Live application, PostgreSQL, RLS, and automated acceptance execution: **`Not Verified`**. |

---

## 2. Domain Purpose & Scope

### 2.1 Business Purpose

Domain **`3D` (PPM Scheduling, Triggers, Procedures & 52-Week Gantt)** governs the end-to-end Planned Preventive Maintenance (PPM) engine within **Module 05 (Service Desk & Maintenance)**. It establishes reusable versioned maintenance procedures with structured maintenance tasks and mandatory safety checklists, multi-asset PPM plans and recurrence schedules, an auditable automated **PPM Trigger** batch generator, manual multi-select bulk generation, a **52-Week PPM Gantt Planner**, and a governed generation interface into Domain `3C` Work Orders.

### 2.2 In-Scope Capabilities

1. **PPM Plans, Multi-Asset Targets & Schedule Governance (`LEG-PPM-01`, `LEG-PPM-15`, `LEG-PPM-21`):** Multi-asset inclusion/exclusion targeting (`2C-T50`) bound to authoritative `3B` assets (`2C-T19`) and canonical `2B` locations (`Building → Floor → Zone → Space → Room`), effective date ranges, lead times, tolerance windows, nesting ranks, and shutdown/permit indicators.
2. **PPM Procedures (Job Plans), Maintenance Tasks & Safety Checklists (`LEG-PPM-02`, `LEG-PPM-03`, `LEG-PPM-16`):** Predefined reusable procedure library (`2C-T46`/`2C-T47`) containing ordered maintenance tasks, skills, durations, materials/tools, specifications/tolerances, and explicit safety checklist items with stop-work/escalation behaviour (`FD-DEC-018`).
3. **Procedure Revision Pinning & Immutable Lineage (`LEG-PPM-06`, `LEG-PPM-22`):** Generated occurrences (`2C-T51`) and created WOs (`2C-T36`/`2C-T37`) retain the exact procedure revision and task snapshot active at generation time; later revisions never silently alter in-progress or historical WOs.
4. **Full Recurrence Catalogue & Service-Date Tracking (`LEG-PPM-13`, `LEG-PPM-14`, `LEG-PPM-17`):** Calendar (`Daily`, `Weekly`, `Bi-Weekly`, `Monthly`, `Quarterly`, `Semi-Annual`, `Annual`, N-day/floating-from-completion/fixed-schedule, seasonal windows), meter/usage delta, and hybrid whichever-first triggers (`OD-13`), plus accurate Last Service Date, Next Service Date, forecast, and overdue computation.
5. **Automated PPM Trigger Engine (`LEG-PPM-04`, `LEG-PPM-07..11`):** Dedicated **PPM Trigger** settings area featuring a master automatic-generation enable/disable toggle, generator cadence (`Daily`, `Weekly`, `Monthly`), trigger day selection, trigger time selection, explicit IANA time-zone handling, DST/month-end/leap-year rules, missed-run catch-up policy, concurrency protection, and idempotent WO generation (`OD-12`, `FD-DEC-016`).
6. **Manual Multi-Select Bulk Generation (`LEG-PPM-12`):** Search/filter PPM schedules, select multiple eligible schedules, preview target assets/procedures/expected WOs, and execute controlled bulk generation with per-schedule diagnostics, explicit batch transaction semantics (`FD-DEC-017`), idempotency, and audit logging.
7. **Mobile Task-Level Execution & Photo Evidence Contract (`LEG-PPM-18`, `LEG-PPM-19`):** Per-task individual technician outcomes/answers, safety acknowledgements, and task-level + WO-level before/after photo requirements consumed by `3C`/`3G` (`OD-17`).
8. **52-Week PPM Gantt Planner (`LEG-PPM-20`, `LEG-PPM-23`):** Visual 52-week planning horizon (`OD-14`) across schedules/assets/weeks/months showing planned windows, generated WOs, completed/overdue/paused/deferred/missed occurrences, workload overlap hints, governed rescheduling with conflict checks, baseline vs. current comparison, and bidirectional Asset (`3B`) ↔ PPM history.

### 2.3 Explicit Non-Goals & Single-Owner Boundaries

- **Does NOT own Work Order execution lifecycle (`3C`):** `3D` requests WO creation via the governed `3D → 3C` service contract (`IF-3D-01`); once created, `3C` owns dispatch, status transitions, labour, materials, and closeout.
- **Does NOT duplicate Asset master or Asset location/status history (`3B`):** `3D` tracks PPM schedule/occurrence history (`2C-T51`) separately from `3B`'s `2C-T19`/`2C-T20`/`2C-T21` asset history.
- **Does NOT duplicate Statutory Inspection templates (`3H`) or Permit/RAMS/LOTO masters (`3R`):** A **PPM Safety Checklist** is a pre-task technician hazard/readiness verification inside a maintenance job plan (`2C-T47`), distinct from a legally issued **Permit-to-Work / LOTO / RAMS** (`3R` `2D-T29`/`2D-T31`) and distinct from a **Statutory Compliance / Building Condition Inspection** (`3H` `2D-T02..T06`). `3D` links to `3R` and `3H` without copying their master records.
- **Does NOT own Priority/SLA engine (`3E`), Inventory ledger (`3F`), Offline Sync engine (`3G`), Booking ledger (`3N`), or Meter master (`3P`).**

---

## 3. Legacy & User Requirements Covered

| `LEG-*` ID | Source Provenance | Verbatim Legacy / User Requirement Summary (`Register v1.0`) | Child `FD-3D-*` ID(s) | Primary Target Section(s) | Coverage Status |
|---|---|---|---|---|---|
| `LEG-PPM-01` | `P13–P14`, `v0.3 §4A L517` | PPM Work Orders originate from PPM Schedules. | `FD-3D-01`, `FD-3D-08` | `§4`, `§6`, `§7`, `§19` | **`Specified — Complete`** |
| `LEG-PPM-02` | `P13–P14`, `v0.3 §4A L518` | PPM Schedules link to PPM Procedures, tasks and checklists. | `FD-3D-02` | `§4`, `§6`, `§8`, `§11` | **`Specified — Complete`** |
| `LEG-PPM-03` | `P14`, `v0.3 §4A L519` | PPM Procedures define maintenance jobs/tasks and safety checklists. | `FD-3D-02`, `FD-3D-09` | `§4`, `§6`, `§8`, `§18`, `§23` | **`Specified — Partial`** (`FD-DEC-018`) |
| `LEG-PPM-04` | `P14`, `v0.3 §4A L520` | Automatic PPM generation creates Work Orders from eligible schedules. | `FD-3D-06`, `FD-3D-08` | `§4`, `§7`, `§8`, `§9`, `§23` | **`Specified — Partial`** (`OD-11`, `OD-12`, `FD-DEC-016`, `FD-DEC-017`) |
| `LEG-PPM-05` | `P14`, `v0.3 §4A L521` | Generated PPM Work Orders carry the applicable Building/Floor/Zone/Space/Room details. | `FD-3D-08` | `§4`, `§7`, `§8`, `§11`, `§19` | **`Specified — Complete`** |
| `LEG-PPM-06` | `P14`, `v0.3 §4A L522` | Generated PPM Work Orders carry Schedule and Procedure/task/checklist details and preserve revision/occurrence traceability. | `FD-3D-03`, `FD-3D-08` | `§4`, `§6`, `§8`, `§18`, `§23` | **`Specified — Partial`** (`FD-DEC-018`) |
| `LEG-PPM-07` | `P14`, `v0.3 §4A L523` | Provide a settings area named **PPM Trigger**. | `FD-3D-06` | `§4`, `§6`, `§10`, `§18`, `§23` | **`Specified — Partial`** (`OD-12`, `FD-DEC-016`) |
| `LEG-PPM-08` | `P14`, `v0.3 §4A L524` | PPM Trigger has a master automatic-generation enable/disable control. | `FD-3D-06` | `§4`, `§7`, `§8`, `§18`, `§23` | **`Specified — Partial`** (`OD-12`, `FD-DEC-016`) |
| `LEG-PPM-09` | `P14`, `v0.3 §4A L525` | PPM Trigger frequency includes Daily, Weekly and Monthly. | `FD-3D-06` | `§4`, `§7`, `§8`, `§18`, `§23` | **`Specified — Partial`** (`OD-12`, `FD-DEC-016`) |
| `LEG-PPM-10` | `P14`, `v0.3 §4A L526` | PPM Trigger supports trigger-day selection. | `FD-3D-06` | `§4`, `§8`, `§9`, `§18`, `§23` | **`Specified — Partial`** (`OD-12`, `FD-DEC-016`) |
| `LEG-PPM-11` | `P14`, `v0.3 §4A L527` | PPM Trigger supports trigger-time selection. | `FD-3D-06` | `§4`, `§8`, `§9`, `§18`, `§23` | **`Specified — Partial`** (`OD-12`, `FD-DEC-016`) |
| `LEG-PPM-12` | `P14`, `v0.3 §4A L528` | Authorized users can filter/search PPM Schedules, select multiple schedules and manually trigger generation. | `FD-3D-07` | `§4`, `§7`, `§9`, `§12`, `§18`, `§23` | **`Specified — Partial`** (`OD-11`, `FD-DEC-017`) |
| `LEG-PPM-13` | `P14`, `v0.3 §4A L529` | PPM Schedule list/detail includes Last Service Date. | `FD-3D-05` | `§4`, `§6`, `§8`, `§10`, `§18` | **`Specified — Complete`** *(plan-level `2C-T48.last_executed_at` exists; per-schedule `last_executed_at` on `2C-T49` is a `DB-2` candidate)* |
| `LEG-PPM-14` | `P14`, `v0.3 §4A L530` | PPM Schedule list/detail includes Next Service Date. | `FD-3D-05` | `§4`, `§6`, `§8`, `§10` | **`Specified — Complete`** |
| `LEG-PPM-15` | `P14`, `v0.3 §4A L531` | PPM Schedule creation supports multiple asset selection. | `FD-3D-01` | `§4`, `§6`, `§8`, `§11`, `§23` | **`Specified — Partial`** (`OD-11`) |
| `LEG-PPM-16` | `P14`, `v0.3 §4A L532` | PPM Schedule creation supports selection of predefined Procedures/tasks/checklists. | `FD-3D-02` | `§4`, `§6`, `§8`, `§11` | **`Specified — Complete`** |
| `LEG-PPM-17` | `P14`, `v0.3 §4A L533` | Define and support the agreed full set of PPM scheduling/recurrence options. | `FD-3D-04` | `§4`, `§6`, `§8`, `§9`, `§23` | **`Specified — Partial`** (`OD-13`, `FD-DEC-016`) |
| `LEG-PPM-18` | `P14`, `v0.3 §4A L534` | Engineers/technicians can individually answer/tick each PPM procedure/task/checklist item on mobile. | `FD-3D-09` | `§4`, `§7`, `§13`, `§19` | **`Specified — Partial`** (`OD-17`, `FD-DEC-018`) |
| `LEG-PPM-19` | `P14`, `v0.3 §4A L535` | Individual PPM tasks/checklist items can capture linked photo evidence on mobile. | `FD-3D-09` | `§4`, `§8`, `§11`, `§13`, `§18` | **`Specified — Partial`** (`OD-17`) |
| `LEG-PPM-20` | `P14`, `v0.3 §4A L536` | Provide a 52-week PPM Schedule planner in Gantt-chart format. | `FD-3D-10` | `§4`, `§10`, `§12`, `§21`, `§23` | **`Specified — Partial`** (`OD-14`) |
| `LEG-PPM-21` | `v0.3 §4B L603` | Enrich PPM Schedule and Procedure data with all applicable asset, location, technical, frequency, task, checklist, safety, assignment and evidence information. | `FD-3D-01`, `FD-3D-02`, `FD-3D-12` | `§4`, `§6`, `§11`, `§17`, `§18` | **`Specified — Partial`** (`FD-DEC-018`) |
| `LEG-PPM-22` | `v0.3 §4B L604` | Preserve PPM Schedule, Procedure revision, target asset/location and generated occurrence/work-order lineage. | `FD-3D-03`, `FD-3D-12` | `§4`, `§6`, `§8`, `§16`, `§18` | **`Specified — Complete`** |
| `LEG-PPM-23` | `v0.3 §4B L605` | Make PPM execution results and service history visible from both asset and PPM Schedule records. | `FD-3D-11` | `§4`, `§10`, `§19` | **`Specified — Complete`** |

---

## 4. Functional Capabilities & Sub-Capabilities

| Capability ID | Capability Name | Linked `LEG-*` IDs | Core Functional Scope |
|---|---|---|---|
| `FD-3D-01` | PPM Plan Master, Multi-Asset Targets & Schedule Lifecycle | `LEG-PPM-01`, `LEG-PPM-15`, `LEG-PPM-21` | Manages `2C-T48 pm_plans` (`plan_code`, `plan_revision`, `strategy`, `site_id`, `assigned_team_id`, `vendor_organisation_id`, `contract_id`, `sla_policy_id`, `compliance_criticality`, `shutdown_required`, `effective_from/to`), `2C-T50 pm_plan_targets` (multi-asset/location/category `include`/`exclude`), and lifecycle (`draft → pending_approval → active → paused → retired → archived`). |
| `FD-3D-02` | PPM Procedure (Job Plan) Library, Tasks & Safety Checklists | `LEG-PPM-02`, `LEG-PPM-03`, `LEG-PPM-16`, `LEG-PPM-21` | Manages `2C-T46 job_plans` (system + account-scoped hybrid) and ordered `2C-T47 job_plan_tasks` (`sequence_no`, `instruction`, `response_type`, `response_schema_json`, `estimated_minutes`, `is_required`, `required_evidence`) plus distinct Safety Checklist items & stop-work rules (`FD-DEC-018`) and default `default_risk_assessment_id` (`3R`). |
| `FD-3D-03` | Procedure Revision Control & Immutable Snapshot Lineage | `LEG-PPM-06`, `LEG-PPM-22` | Enforces controlled `2C-T46.revision` and `2C-T48.plan_revision` increments; snapshots `plan_revision_snapshot` on `2C-T51`, `job_plan_revision` on `2C-T36`, and deep-copies `2C-T47` rows into `2C-T37 work_order_tasks` at WO generation so later edits never mutate in-flight or completed WOs. |
| `FD-3D-04` | Full PPM Recurrence Catalogue, Blackouts & Cadence Rules | `LEG-PPM-17` | Supports `2C-T49 pm_schedules` (`calendar`, `meter`, `hybrid_whichever_first`, `seasonal`), fixed-schedule vs. floating-from-completion `cadence_basis`, RFC-5545 `recurrence_rule` / `trigger_interval_days`, `seasonal_window_json`, `nesting_rank` (major supersedes minor), `2A-T26` business/holiday calendars, blackout windows, and asset-specific override governance (`OD-13`). |
| `FD-3D-05` | Last Service Date, Next Service Date, Forecast & Tolerance | `LEG-PPM-13`, `LEG-PPM-14` | Computes and exposes `last_executed_at` (plan + schedule level), `next_due_at`, `window_earliest_at`, `window_latest_at` (from `tolerance_policy_json`), and overdue flags across list, detail, and Gantt views. |
| `FD-3D-06` | Automated PPM Trigger Settings & Idempotent Batch Engine | `LEG-PPM-04`, `LEG-PPM-07..11` | Dedicated **PPM Trigger** configuration controlling master enable/disable, generator frequency (`Daily`, `Weekly`, `Monthly`), trigger day(s), local trigger time, explicit IANA time zone, DST/month-end/leap-year handling, missed-run catch-up, retry/dead-letter queue (`2F-T34`/`T33`), overlapping-run lock, and preview of next scheduled run (`OD-12`, `FD-DEC-016`). |
| `FD-3D-07` | Manual Multi-Select Bulk Schedule Generation | `LEG-PPM-12` | Filterable PPM Schedule list allowing multi-select of eligible schedules, pre-execution dry-run preview (targets, assets, procedures, due dates, expected WO count, skipped/blocked reasons), controlled bulk run execution with deterministic transaction boundary (`FD-DEC-017`), per-schedule result report, and safe idempotent retry. |
| `FD-3D-08` | `3D → 3C` PPM WO Generation & Canonical Location Propagation | `LEG-PPM-04`, `LEG-PPM-05`, `LEG-PPM-06` | Creates `2C-T51 pm_occurrences` and invokes `3C` WO Creation Service with `pm_occurrence_id`, resolved 5-level `Building → Floor → Zone → Space → Room` location, target asset(s) per `OD-11`, pinned procedure revision, copied `2C-T37` tasks, pre-assigned team/vendor, and safety/permit requirements. |
| `FD-3D-09` | Mobile Per-Task Execution, Safety Gate & Task-Level Photos | `LEG-PPM-18`, `LEG-PPM-19`, `LEG-WO-07` | Defines independent per-task outcomes (`passed`, `failed`, `not_applicable`, `skipped`), mandatory safety checklist acknowledgement & stop-work escalation (`FD-DEC-018`), numeric tolerance checks, and task-level + WO-level before/after photo attachment linkage (`2D-T64` with `entity_type = 'work_order_task'` or `'work_order'`). |
| `FD-3D-10` | 52-Week PPM Gantt Planner & Governed Rescheduling | `LEG-PPM-20` | Interactive 52-week Gantt (`OD-14`: rolling vs. fixed year) grouped by site/building/asset/plan/trade showing planned bars, generated WOs, completed/overdue/paused/deferred/missed occurrences, baseline vs. updated variance, workload density cues, conflict warnings (`3N`/`3C`), governed drag/reschedule with `defer_reason`, and print/CSV/PDF export. |
| `FD-3D-11` | Asset Lifecycle Coupling, Bidirectional History & Cross-Domain Coordination | `LEG-PPM-23`, `LEG-AST-07`, `LEG-BKG-06`, `LEG-UTL-02` | Suspends/flags `2C-T50` targets on asset decommission/disposal/out-of-service (`3B`), exposes bidirectional PPM history on Asset Profile (`3B`) and PPM Plan (`3D`), consumes `3P` `2C-T29` meter readings for usage triggers, and checks `3N` booking/outage conflicts. |
| `FD-3D-12` | Security, Immutability, Auditability & No-Code Boundaries | `LEG-PPM-21`, `LEG-PPM-22` | Enforces `TPL-07`/`TPL-11`/`TPL-12` RLS, deferral/trigger-change approval SoD, immutable occurrence/trigger audit logs, and strict No-Code boundaries preserving trigger idempotency and safety checklists. |

---

## 5. User Personas, Roles & External Parties

| Role / Persona | Primary Domain `3D` Responsibilities | Access Scope & Restrictions |
|---|---|---|
| **Maintenance / Reliability Engineer** | Authors and versions `2C-T46`/`2C-T47` Job Plans & Safety Checklists, defines `2C-T48` PM Plans, `2C-T49` Schedules, `2C-T50` multi-asset targets, and `2C-T52` Maintenance Routes. | Site/account `TPL-07` + account `TPL-11`/`TPL-12` (cannot modify platform system defaults `account_id IS NULL`; major statutory plan edits require approval). |
| **Maintenance Planner / Scheduler** | Operates 52-Week PPM Gantt (`/app/maintenance/pm-calendar`), runs manual multi-select bulk generation (`LEG-PPM-12`), manages deferrals/reschedules within tolerance, coordinates shutdowns/bookings (`3N`). | Site-scoped `TPL-07`; deferral beyond `window_latest_at` or on `statutory` plans requires supervisor/compliance approval (`2D-T51`). |
| **PPM Operations / Account Administrator** | Configures **PPM Trigger** settings (`LEG-PPM-07..11`: master enable/disable, frequency, day, time, IANA timezone, catch-up rules), monitors trigger run audit/dead-letter queue, manages No-Code checklist extensions. | Elevated M05/M14 admin role; trigger master toggle and timezone changes require explicit `change_reason` and audit logging (`2D-T45`). |
| **Field Technician / Engineer (Internal & Vendor)** | Executes generated PPM WOs via `3C`/`3G`, completes every maintenance task and safety checklist item individually, attaches task-level & WO-level before/after photos, logs readings/defects. | Read-only access to assigned PPM procedure/schedule context; cannot edit master `2C-T46`/`2C-T48` definitions or delete occurrences. |
| **Maintenance Supervisor / Compliance Officer** | Approves new/revised Job Plans and statutory PM Plans, approves deferrals (`deferred_by_membership_id`), reviews missed/overdue statutory occurrences, resolves safety-checklist stop-work escalations. | Subject to `2F-T19` SoD (cannot self-approve own statutory deferral or Job Plan publication when SoD active). |
| **External Vendor / Contractor Coordinator** | Views assigned vendor PM Plans/Gantt slice and executes generated PPM WOs under active `vendor_organisation_id` / `collaboration_grant_id`. | Strictly scoped to granted sites/contracts/WOs; cannot toggle account PPM Trigger or view other vendors' schedules. |

---

## 6. Core Domain Entities, Objects & Relationships (Reconciled Against Stage 2)

| Functional Entity | Stage 2 Table ID & Exact Name | Cols | Stage 3 `v1.6` RLS | Functional Role in Domain `3D` & Exact Schema Findings |
|---|---|---:|---|---|
| **PPM Procedure / Job Plan Master** | `2C-T46 facilityflow.job_plans` | 23 | `TPL-11` *(Hybrid)* | Reusable versioned procedure (`job_plan_code`, `name`, `revision`, `asset_category_id`, `trade_code`, `required_skill_codes`, `estimated_duration_minutes`, `safety_requirements`, `default_risk_assessment_id`, `approved_by_membership_id`, `effective_from`, `is_system_default`, `status`). |
| **Procedure Tasks & Checklists** | `2C-T47 facilityflow.job_plan_tasks` | 18 | `TPL-12` *(Hybrid)* | Ordered task items (`job_plan_id`, `sequence_no`, `instruction`, `response_type`, `response_schema_json`, `estimated_minutes`, `is_required`, `required_evidence`). **Gap audited:** lacks explicit `task_group` / `is_safety_check` boolean and `stop_work_on_fail` flag distinguishing Safety Checklist items from Maintenance Tasks (`LEG-PPM-03`, **`FD-DEC-018`** `DB-2` candidate). |
| **PPM Plan Master** | `2C-T48 facilityflow.pm_plans` | 49 | `TPL-07` | Master preventive plan (`plan_code`, `plan_revision`, `strategy`, `site_id`, `job_plan_id`, `job_plan_revision`, `maintenance_route_id`, `assigned_team_id`, `vendor_organisation_id`, `contract_id`, `sla_policy_id`, `default_lead_time_days`, `generation_horizon_days`, `tolerance_policy_json`, `shutdown_required`, `permit_package_json`, `compliance_criticality`, `deferral_policy_json`, `last_executed_at`, `next_due_at`, `status`, `effective_from/to`, `approval_state`, `legal_hold`). |
| **PPM Recurrence Schedules** | `2C-T49 facilityflow.pm_schedules` | 27 | `TPL-07` | Schedule frequency & triggers (`pm_plan_id`, `schedule_code`, `trigger_type`, `cadence_basis`, `recurrence_rule`, `trigger_interval_days`, `seasonal_window_json`, `meter_id`, `threshold_value`, `last_trigger_reading_value`, `override_job_plan_id`, `lead_time_days_override`, `priority_override`, `nesting_rank`, `next_due_at`, `status`). **Gap audited:** lacks `last_executed_at` at individual schedule granularity (`LEG-PPM-13`, `DB-2` candidate column) and explicit `calendar_id` / `timezone` override reference (`FD-DEC-016`). |
| **Multi-Asset / Location Targets** | `2C-T50 facilityflow.pm_plan_targets` | 18 | `TPL-07` | Explicit `include`/`exclude` targeting (`pm_plan_id`, `inclusion_mode`, `site_id`, `location_node_id`, `asset_id`, `asset_category_id`, `effective_from`, `effective_to`, `status`). Supports multi-asset selection (`LEG-PPM-15`) and asset-level suspension when an asset goes out of service. |
| **Forecast & Generated Occurrences** | `2C-T51 facilityflow.pm_occurrences` | 24 | `TPL-07` | Per-occurrence forecast & execution anchor (`site_id`, `pm_plan_id`, `pm_schedule_id`, `target_asset_id`, `target_location_node_id`, `due_at`, `window_earliest_at`, `window_latest_at`, `trigger_reading_id`, `plan_revision_snapshot`, `deferred_to_at`, `defer_reason`, `deferred_by_membership_id`, `completed_at`, `status`). Linked directionally from `2C-T36.pm_occurrence_id` (zero circular FK). **Gap audited:** lacks explicit `generation_run_id`, `trigger_mode` (`auto`/`manual`), and `job_plan_revision_snapshot` (`DB-2` candidate alongside `pm_trigger_configs`). |
| **Maintenance Routes & Stops** | `2C-T52`, `2C-T53` | 20 / 21 | `TPL-07` | Optional multi-stop inspection/service rounds (`maintenance_routes`, `maintenance_route_stops` with `location_node_id`, `asset_id`, `meter_id`, `qr_identifier`, `mandatory_flag`). |
| **PPM Trigger Config & Run Audit *(Proposed `DB-2` Candidate)*** | *Not in Stage 2 baseline* (`pm_trigger_configs`, `pm_generation_runs`, `pm_generation_run_items`) | — | *Proposed `TPL-07` / `TPL-10`* | Stage 2 has `2F-T34 execution_job_queue` for generic async jobs, **but zero normalized tables** for **PPM Trigger Settings** (`master_enabled`, `frequency_type` D/W/M, `trigger_days`, `trigger_time_local`, `iana_timezone`, `catchup_policy`, `site_id` nullable for account/site scope) or auditable auto/manual bulk generation run history (`LEG-PPM-07..12`, **`FD-DEC-016`/`FD-DEC-017`**). |

---

## 7. End-to-End Workflows & State Transitions

### 7.1 PPM Plan & Occurrence Lifecycle

1. **PPM Procedure (`2C-T46`) Lifecycle:** `draft → approved → active → superseded → archived`. Publishing a revised procedure increments `revision` (preserving prior revisions read-only so `2C-T36.job_plan_revision` remains historically accurate).
2. **PPM Plan (`2C-T48`) Lifecycle:** `draft → pending_approval → active ↔ paused → retired → archived`. Activating a plan validates `>= 1` active `2C-T49` schedule, `>= 1` valid `2C-T50` target, and an `active` `2C-T46` procedure, then materializes `forecast` rows in `2C-T51 pm_occurrences` across `generation_horizon_days` (minimum 365 days for 52-Week Gantt).
3. **PPM Occurrence (`2C-T51`) State Machine:** `forecast → ready` (when `now() >= due_at - lead_time_days`) `→ work_order_generated` (when auto Trigger or manual Bulk Run creates `2C-T36`) `→ completed` (synced from `3C` WO completion). Alternate valid transitions: `forecast/ready → deferred` (requires `deferred_to_at`, mandatory `defer_reason`, `deferred_by_membership_id`, and compliance check if beyond `window_latest_at`); `forecast/ready → superseded_by_nested` (when higher `nesting_rank` major schedule covers the same due window); `ready/work_order_generated → missed` (when `window_latest_at` passes uncompleted, triggering `missed_task_escalation_json`); `forecast/ready/deferred → cancelled` (e.g., asset disposed/decommissioned with audit reason).

### 7.2 Automated PPM Trigger Execution Flow (`LEG-PPM-04`, `LEG-PPM-07..11`)

1. Scheduler daemon evaluates active `pm_trigger_configs` whose `master_enabled = true` and whose next scheduled trigger timestamp (computed from `frequency_type` [`daily`/`weekly`/`monthly`], `trigger_days`, `trigger_time_local`, and explicit `iana_timezone`) has arrived.
2. Acquires distributed advisory/idempotency lock per `(account_id, scope_id, trigger_window_key)` to prevent overlapping concurrent triggers.
3. Selects all `active` `2C-T48` plans and `active` `2C-T49` schedules within scope having eligible `forecast`/`ready` `2C-T51` occurrences (or meter threshold crossed on `2C-T29`) inside `due_at - lead_time_days <= evaluation_timestamp` and not paused, expired, or blocked by asset disposal/blackout.
4. Resolves nesting (`nesting_rank` supersedes lower-rank schedules in the same tolerance window) and target cardinality (`OD-11`: 1 WO per asset vs. 1 per location vs. 1 grouped multi-asset WO).
5. Invokes `3C` Work Order Creation Service with deterministic idempotency key `(account_id, pm_occurrence_id, target_key)` — propagating canonical 5-level `Building → Floor → Zone → Space → Room` location, asset(s), pinned `job_plan_id`/`job_plan_revision`, copied `2C-T37` maintenance tasks & safety checklist items, pre-assigned team/vendor, and `sla_policy_id`.
6. Updates `2C-T51.status = 'work_order_generated'`, recalculates `2C-T48`/`2C-T49` `next_due_at`, writes immutable `pm_generation_runs` + `pm_generation_run_items` audit record, and routes any individual schedule/target errors to the Failed-Run Queue + Admin alert without silently dropping failures.

### 7.3 Manual Multi-Select Bulk PPM Generation Flow (`LEG-PPM-12`, `FD-DEC-017`)

1. Authorized Planner searches/filters the PPM Schedule list (by site, building, asset category, asset, frequency, trade, status, next due date, vendor) and multi-selects `N` schedules.
2. Planner selects target generation date/horizon and clicks **"Preview Manual PPM Run"**.
3. Server computes dry-run preview table showing for each selected schedule: eligibility (`Eligible`, `Disabled/Paused`, `Expired`, `No Active Assets`, `Blocked Asset — Disposed/Out-of-Service`, `Invalid/Missing Procedure`, `Already Generated — Duplicate Guard`), target asset count, pinned procedure revision, planned due date, and expected WO count.
4. Planner confirms execution with an explicit `idempotency_key` and optional `reason`.
5. Server executes per the governed transaction boundary approved in **`FD-DEC-017`** (`Sub-Option 17A` All-or-Nothing rollback if any selected schedule is invalid vs. `Sub-Option 17B` Per-Schedule Atomic Partial Run committing valid schedules individually while reporting exact failure reasons for invalid/blocked schedules — never silently ignoring failures).
6. Displays downloadable per-schedule result summary linking directly to every newly generated `2C-T36` Work Order, with safe idempotent retry for failed items once remediated.

---

## 8. Business Rules, Calculations, Validation & Invariants

| Rule ID | Business Rule & Enforcement Layer |
|---|---|
| `BR-3D-01` | **Distinct Dates Separation:** The system strictly distinguishes four timestamps and never conflates them: (1) **Trigger Run Time** (when PPM Trigger executes in explicit IANA TZ), (2) **WO Creation Timestamp** (`2C-T36.created_at` UTC), (3) **Planned Service / Due Date** (`2C-T51.due_at`, `2C-T36.planned_start`), and (4) **Compliance Window Bounds** (`window_earliest_at` .. `window_latest_at`). |
| `BR-3D-02` | **Master Trigger Enable/Disable Authority (`LEG-PPM-08`):** When `master_enabled = false`, the automated trigger engine executes **zero** automatic generations across its scope (account or site per `OD-12`), logging a skipped-disabled heartbeat if audited; authorized manual generation (`LEG-PPM-12`) remains independently permission-gated with explicit warning banner ("Automated PPM Trigger is currently disabled"). |
| `BR-3D-03` | **No Silent Timezone, DST, Month-End, or Catch-Up Assumptions (`FD-DEC-016`):** Every PPM Trigger configuration must declare an explicit IANA timezone (e.g., `Europe/London`, `Asia/Dubai`, `America/New_York`, never implicit server local time). DST spring-forward skipped local times, fall-back ambiguous local times, 29/30/31 month-end clamping, Feb 29 leap-year rules, and missed-run catch-up after system outage must follow explicitly configured account policies approved under `FD-DEC-016`. |
| `BR-3D-04` | **Strict Idempotency & Duplicate WO Prevention:** `2C-T36.pm_occurrence_id` enforces max `1` active non-cancelled WO per `pm_occurrence` (under 1:1 occurrence-to-WO mode), and every auto/manual generation request carries a deterministic deduplication key `(pm_schedule_id, target_key, due_bucket)` so overlapping trigger ticks or manual double-clicks never create duplicate PPM WOs. |
| `BR-3D-05` | **Procedure Revision Snapshot Immutability (`LEG-PPM-06`, `LEG-PPM-22`):** When a PPM WO is generated, `2C-T36.job_plan_id` + `job_plan_revision` and `2C-T51.plan_revision_snapshot` are frozen, and `2C-T47` tasks/safety checklist items are deep-copied into `2C-T37`. Editing or publishing Revision `N+1` of `2C-T46`/`2C-T47` affects only future newly generated occurrences — never in-progress or completed WOs. |
| `BR-3D-06` | **Safety Checklist Stop-Work Gate (`LEG-PPM-03`, `FD-DEC-018`):** Mandatory safety checklist items (`is_safety_check = true`, `is_required = true`) must be acknowledged/passed before maintenance task execution proceeds; a `failed` safety item with `stop_work_on_fail = true` immediately halts execution, triggers supervisor/HSE escalation (`3R`), and blocks WO `completed` transition until resolved or formally closed as aborted/deferred. |
| `BR-3D-07` | **Last Service Date & Next Service Date Calculation (`LEG-PPM-13`, `LEG-PPM-14`):** `last_executed_at` updates strictly when a generated PPM WO reaches `completed` (or `verified` per account closeout rule) — never on mere WO creation. For `fixed_schedule`, `next_due_at` anchors from prior planned `due_at`; for `floating_from_completion`, `next_due_at` anchors from `completed_at + interval`; blackout/holiday shift rules apply from `2A-T26 availability_calendars`. |
| `BR-3D-08` | **Asset Lifecycle Suspension (`3B` Coupling):** When an asset in `2C-T50` transitions to `Decommissioned`, `Disposed`, `Out of Service`, or `Archived` in `3B`, `3D` automatically flags/suspends future forecast occurrences for that asset target with audit reason (`ASSET_UNAVAILABLE`), preventing automated WO generation against disposed plant while preserving historical `2C-T51` records. |
| `BR-3D-09` | **Governed Deferral & Rescheduling (`LEG-PPM-20`):** Moving an occurrence inside `[window_earliest_at, window_latest_at]` requires planner permission + `defer_reason`; moving outside `window_latest_at` or deferring a `statutory` / `insurance_mandated` plan triggers mandatory supervisor/compliance approval (`2D-T51`) and SoD check (`2F-T19`), preserving baseline `due_at` separately from `deferred_to_at`. |
| `BR-3D-10` | **Canonical Location Inheritance (`LEG-PPM-05`):** For asset-targeted PPMs, generated WO inherits the target asset's authoritative `2C-T19.site_id` and `location_node_id` (resolving full 5-level `Building → Floor → Zone → Space → Room` path); for location-targeted PPMs (`target_asset_id IS NULL`), inherits `2C-T50.site_id` and `location_node_id`. |

---

## 9. Exceptions, Edge Cases, Failure Recovery & Idempotency

| Exception / Edge Case | Required System Behaviour |
|---|---|
| **DST Spring-Forward / Fall-Back Transitions (`FD-DEC-016`)** | If trigger time `02:30` falls in a spring-forward gap (non-existent local time) or fall-back overlap (occurs twice), engine applies the explicitly configured policy under `FD-DEC-016` (e.g., spring-forward → run at first valid minute post-gap `03:00`; fall-back → run once on first occurrence only) and logs exact UTC + local timezone conversion in run audit. |
| **Month-End (`29/30/31`) & Leap-Year (`Feb 29`)** | Monthly trigger configured for day `31` in February/April/June/September/November applies the explicit `FD-DEC-016` rule (`clamp_to_last_day_of_month` vs. `skip_month` vs. `roll_to_1st_of_next_month`), deterministically previewed in Trigger UI and 52-Week Gantt. |
| **System Outage / Missed Trigger Window** | When the trigger worker recovers after downtime, it consults `catchup_policy` (`FD-DEC-016`: `run_immediately_once_for_all_due_within_lookback` vs. `skip_missed_and_alert_admin` vs. `manual_approval_required`) and logs missed-run alerts in `2F-T33` / `2D-T45`. |
| **Transient Failure Mid-Generation (`2F-T34`)** | Per-occurrence creation retries with bounded exponential backoff via `2F-T34 execution_job_queue` using the same idempotency key; exhausted failures move to `2F-T33` dead-letter queue with exact error code (`ASSET_DISPOSED`, `PROCEDURE_ARCHIVED`, `3C_VALIDATION_FAILED`) and one-click admin replay. |
| **Pause & Reactivation of PPM Plan/Schedule** | Pausing a plan (`status = 'paused'`) requires `effective_from` and reason; forecast occurrences falling inside the pause window transition to `cancelled`/`skipped_paused` (never silently orphaned); reactivating recalculates `next_due_at` from reactivation date or next fixed anchor per `cadence_basis` without bulk-flooding backdated WOs unless explicitly confirmed. |
| **Meter Reading Rollover / Anomaly (`3P`)** | For `meter` / `hybrid_whichever_first` schedules (`2C-T49`), if `2C-T29` reports a meter reset/rollover or negative delta, `3D` validates against `2C-T28` rollover metadata and flags an anomaly alert instead of firing spurious PPM WOs. |
| **Nesting Collision (Monthly + Quarterly + Annual Same Week)** | When multiple `2C-T49` schedules under one `2C-T48` plan fall due inside the configured nesting tolerance window, the highest `nesting_rank` schedule generates the WO and lower-rank occurrences transition to `superseded_by_nested` with full audit lineage. |
| **Timezone Change on Active Trigger** | Editing `iana_timezone` on an active PPM Trigger logs old/new TZ in `2D-T45`, recalculates next trigger fire timestamp prospectively (never re-triggering already-completed windows on the same calendar day), and previews the new UTC run schedule before save. |

---

## 10. Screens, Views, Navigation & Cross-Module Entry/Exit Points

### 10.1 Registered Application Routes (`src/config/routes.ts` — Verified)

| Blueprint Page | Registered Route Pattern(s) | Functional Purpose in Domain `3D` | Runtime Status |
|---|---|---|---|
| `4.5.10` | `/app/maintenance/pm-plans` | **PPM Plans & Schedules Register:** Searchable/filterable schedule list with **Last Service Date (`LEG-PPM-13`)**, **Next Service Date (`LEG-PPM-14`)**, asset count, procedure link, status, multi-select checkboxes + **"Manual Trigger / Preview Bulk Run" (`LEG-PPM-12`)**, and plan detail drawer/tabs (Schedules, Multi-Asset Targets, Occurrences, Generated WOs, History). | `Not Verified` *(placeholder)* |
| `4.5.11` | `/app/maintenance/pm-calendar` | **52-Week PPM Gantt Planner & Calendar (`LEG-PPM-20`):** Interactive 52-week Gantt (`OD-14`), baseline vs. current bar comparison, status color coding (`forecast`, `ready`, `work_order_generated`, `completed`, `overdue`, `deferred`, `paused`, `missed`), workload/overlap indicators, governed reschedule modal, and CSV/PDF export. | `Not Verified` *(placeholder)* |
| `4.5.12` | `/app/maintenance/job-plans` | **PPM Procedure & Job Plan Library (`LEG-PPM-02`, `03`, `16`):** Versioned procedure editor with separate Maintenance Tasks and Safety Checklist sections (`FD-DEC-018`), response types, evidence rules, revision diff/history, and approval status. | `Not Verified` *(placeholder)* |

*Unregistered Future Route Candidate (Workstream 4 Evaluation Only — NOT currently in `src/config/routes.ts`):* `/app/admin/ppm-trigger` (dedicated **PPM Trigger** settings screen under M05/M14 Admin for `LEG-PPM-07..11`, currently hosted as a settings tab inside `/app/maintenance/pm-plans` or `/app/admin/workflows` until Workstream 4 route approval; zero Module 15).

### 10.2 52-Week PPM Gantt Planner Specification (`LEG-PPM-20`, `OD-14`)

- **Horizon & Anchor (`OD-14`):** Supports both Rolling 52-Week (default current week + 51 weeks) and Fixed Calendar/Financial Year selection pending `OD-14` product decision; displays ISO week numbers (`W01`–`W52/53`) grouped under months.
- **Row Grouping & Multi-Facet Filtering:** Group by Site → Building → Asset Category → Asset, or by PM Plan / Trade / Vendor; filter by Site/Location hierarchy, Asset Category/Asset, Frequency, Strategy, Compliance Criticality (`statutory`, `insurance_mandated`, `business_critical`, `operational`), Team/Trade, Vendor, and Occurrence Status.
- **Visual Clarity & Drill-Through:** Each cell/bar displays occurrence status, planned vs. baseline indicator (if deferred), and workload count badge (total estimated labor hours per week/trade without claiming full AI resource optimization). Clicking any Gantt bar opens an Occurrence Summary Drawer linking directly via `RecordLink` to the PPM Plan (`/app/maintenance/pm-plans`), Target Asset (`/app/assets/:assetId`), and Generated Work Order (`/app/work-orders/:workOrderId`).
- **Clear Boundary vs. `3C` WO Calendar:** `3D` 52-Week Gantt is the long-range preventive maintenance capacity and compliance planner (`2C-T51`), whereas `3C` WO Calendar (`/app/work-orders`) is the tactical day/week/month multi-type execution schedule (`2C-T36`).

---

## 11. Field-Level Functional Data Dictionary

| Field Group | Logical Field(s) | Exact Stage 2 Mapping | Requiredness & Validation | Visibility / Security |
|---|---|---|---|---|
| **PPM Plan Identity (`LEG-PPM-01/21`)** | Plan Code, Name, Plan Revision, Strategy, Compliance Criticality, Status, Effective Dates | `2C-T48.plan_code`, `name`, `plan_revision`, `strategy`, `compliance_criticality`, `status`, `effective_from`, `effective_to`, `approval_state` | `plan_code` unique per `account_id`; `effective_to >= effective_from`. | `TPL-07` site/account scoped. |
| **Multi-Asset Targets (`LEG-PPM-15`)** | Inclusion Mode, Site, Location Node, Asset, Asset Category, Target Effective Dates | `2C-T50.inclusion_mode`, `site_id`, `location_node_id`, `asset_id`, `asset_category_id`, `effective_from`, `effective_to` | At least one target anchor (`site_id`/`location_node_id`/`asset_id`/`asset_category_id`) per row; `asset_id` must belong to `(account_id, site_id)`. | `TPL-07` inherits parent plan scope. |
| **Recurrence & Service Dates (`LEG-PPM-13/14/17`)** | Trigger Type, Cadence Basis, RRULE, Interval Days, Seasonal Window, Meter ID, Threshold, Nesting Rank, Last Service Date, Next Service Date | `2C-T49.trigger_type`, `cadence_basis`, `recurrence_rule`, `trigger_interval_days`, `seasonal_window_json`, `meter_id`, `threshold_value`, `nesting_rank`, `next_due_at`; `2C-T48.last_executed_at`, `next_due_at` *(+ proposed per-schedule `last_executed_at` on `2C-T49`)* | Valid RFC-5545 RRULE or positive `trigger_interval_days` for calendar; `meter_id` + positive `threshold_value` for meter/hybrid. | `TPL-07`. |
| **Procedure & Safety Checklist (`LEG-PPM-02/03/16`)** | Job Plan Code, Revision, Trade, Skills, Est Duration, Safety Reqs, Default RA, Task Seq, Instruction, Response Type, Required, Evidence Required, Safety Check Flag | `2C-T46.*`, `2C-T47.sequence_no`, `instruction`, `response_type`, `response_schema_json`, `estimated_minutes`, `is_required`, `required_evidence` *(+ proposed `task_group`/`is_safety_check`/`stop_work_on_fail` `FD-DEC-018`)* | `sequence_no > 0` unique per active plan; `response_schema_json` validated against `response_type`. | `TPL-11` / `TPL-12` hybrid (system defaults read-only to tenants). |
| **PPM Trigger Config (`LEG-PPM-07..11`)** | Master Enable/Disable, Scope (Account/Site), Frequency (D/W/M), Trigger Day(s), Trigger Time (Local), IANA Timezone, Catch-Up Policy, DST Rule | *Proposed `DB-2` `pm_trigger_configs` + `pm_generation_runs` / `pm_generation_run_items` (`FD-DEC-016`/`017`)*; async dispatch via `2F-T34` | Explicit valid IANA timezone required; `trigger_days` validated per frequency (`1–7` weekly, `1–31` monthly); `trigger_time_local` (`HH:MM`). | Admin-only write (`2F-T18`), audited in `2D-T45`. |
| **Occurrence Lineage & Deferral (`LEG-PPM-06/22`)** | Due At, Window Earliest/Latest, Plan Revision Snapshot, Trigger Reading ID, Deferred To, Defer Reason, Approver, Completed At, Status | `2C-T51.*` *(+ proposed `job_plan_revision_snapshot`, `generation_run_id`, `trigger_mode`)*; `2C-T36.pm_occurrence_id`, `job_plan_id`, `job_plan_revision` | `defer_reason` mandatory when `status = 'deferred'`; `plan_revision_snapshot >= 1`. | `TPL-07`; completed/generated lineage immutable. |
| **Task Execution & Photos (`LEG-PPM-18/19`)** | Task Outcome, Response Payload, Completed By/At, Task/WO Before & After Photos | `2C-T37.result_status`, `response_json`, `completed_by_user_id`, `completed_at`, `source_job_plan_task_id`; `2D-T60`/`2D-T64` (`entity_type = 'work_order_task'` or `'work_order'`, `relationship_code = 'before_photo'`/`'after_photo'`) | Required tasks cannot stay `pending` at WO completion; `required_evidence = true` enforces `>= 1` clean photo linked to task. | `TPL-07`; signed URLs gated by `scan_status = 'clean'`. |

---

## 12. Search, Filtering, Saved Views, Sorting & Bulk Actions

- **PPM Schedule List Filtering:** Filter by Site, Building/Floor/Zone/Space/Room, Asset Category/Asset, Plan Status (`active`/`paused`/`draft`/`retired`), Frequency/Trigger Type, Compliance Criticality, Assigned Team/Vendor, Procedure/Job Plan, Last Service Date range, and Next Service Date range (`Due This Week`, `Overdue`, `Never Serviced`).
- **Multi-Select Manual Bulk Trigger (`LEG-PPM-12`):** Select 1 to `N` schedules across filter results (with explicit configurable batch cap, e.g., `<= 250` schedules per synchronous preview / async `2F-T34` handoff above threshold), preview exact WO generation impact, and trigger with per-schedule outcome report.
- **Additional Governed Bulk Actions:** Bulk Pause/Resume schedules (with effective date & reason), Bulk Reassign Team/Vendor, Bulk Update Trigger Lead Time, and Export 52-Week Schedule Plan (CSV/PDF respecting RLS).

---

## 13. Mobile & Field-User Behaviour (`LEG-PLT-03`, `OD-17`)

Domain `3D` defines the following PPM execution requirements for **Domain `3C` & Domain `3G`**:

1. **Per-Task Individual Execution (`LEG-PPM-18`):** Mobile screen renders Safety Checklist items prominently at the top (mandatory acknowledgement before maintenance steps unlock), followed by each numbered maintenance task with its exact input control (`checkbox`, `pass_fail`, `numeric_reading` with min/max tolerance warning, `text`, `meter_capture`, `signature`). A single global "Complete All Tasks" shortcut is **prohibited** on safety checklists and mandatory numeric/evidence tasks.
2. **Task-Level & WO-Level Photo Capture (`LEG-PPM-19`, `LEG-WO-07`):** Technicians attach one or more photos directly inside any individual task item (`2D-T64` `entity_type = 'work_order_task'`) as well as WO-level `before_photo` and `after_photo` evidence, capturing timestamp and actor attribution.
3. **Failed Task → Defect Follow-Up:** Marking any maintenance task `failed` prompts mandatory remark + photo and offers one-tap **"Flag Corrective Follow-Up WO"** (`2C-T36.follow_up_required = true`, spawning a linked `3C` Corrective/Rectification child WO referencing the failed task and target asset).
4. **Offline Support Contract (`OD-17`):** When offline execution is enabled, `3G` caches the frozen `2C-T37` task snapshot and queues task responses + task-level photos with deterministic `idempotency_key` per task update.

---

## 14. Integration, Import/Export, External Service & Portability Boundaries

- **Bulk Import (`2D-T58` & `3L` Mobilization):** Supports importing legacy Job Plans (`2C-T46`/`T47`), PM Plans (`2C-T48`), Schedules (`2C-T49`), and Asset Targets (`2C-T50`) during contract mobilization (`3L`) with dry-run validation of asset tags, canonical locations, and RRULE syntax.
- **BMS / IoT Meter Ingestion (`3P` / `OD-07`):** Consumes validated `2C-T29 meter_readings` to evaluate meter/hybrid schedule thresholds without polling external BMS APIs directly from `3D`.
- **Three-Deployment-Model Portability:** Automated PPM Trigger scheduling runs via portable scheduler worker + PostgreSQL advisory locks + `2F-T34 execution_job_queue` (zero cloud-vendor-only cron lock-in across Shared Cloud, Dedicated Cloud, and Customer On-Premise).

---

## 15. Notifications, Reminders, Escalations & Audit Events

| Event Trigger | Recipients | Channel(s) (`2C-T08`) | Mandatory Audit Record |
|---|---|---|---|
| **PPM Trigger Settings Modified (Enable/Disable, Freq, Day, Time, TZ)** | Account Admin, Maintenance Manager | In-App, Email | `2D-T45` (`before_json`/`after_json`, `reason`) |
| **Automated Trigger Run Completed / Partial Failure / Dead-Letter** | Maintenance Planner, Account Admin | In-App, Email (Alert on failure) | `pm_generation_runs` + `pm_generation_run_items` (`DB-2`), `2D-T45` |
| **Manual Multi-Select Bulk Run Executed** | Executing Planner, Maintenance Supervisor | In-App, Summary Report | `pm_generation_runs` (`trigger_mode = 'manual'`), `2D-T45` |
| **Occurrence Approaching Due / Statutory Overdue / Missed** | Assigned Team/Vendor, Supervisor, Compliance Officer | In-App, Email, Escalation (`missed_task_escalation_json`) | `2C-T51`, `2D-T45` |
| **Deferral Requested / Approved / Rejected** | Planner, Approver (`2D-T51`), Compliance Officer | In-App, Email | `2C-T51` (`deferred_to_at`, `defer_reason`, `deferred_by_membership_id`), `2D-T45` |
| **Safety Checklist Failed (Stop-Work)** | Supervisor, HSE Officer (`3R`), Assigned Technician | High-Priority Push, In-App, Email | `2C-T37`, `2C-T44`, `2D-T45` |

---

## 16. Security, Tenant Isolation, RBAC, FLS, SoD & Stage 3 `v1.6` RLS Implications

*Reference: Stage 3 Security Architecture & RLS Policy Matrix (`v1.6` — Draft for Technical Review, Not Yet Approved; zero live RLS verification performed).*

1. **Tenant & Site Scoping (`TPL-07`):** `2C-T48..T53` enforce `account_id = verified_account_id` and active site scope (`site_scope_mode = 'all'` OR `site_id = ANY(allowed_site_ids)`). PPM Trigger daemon executes strictly scoped per `account_id` (zero cross-account batch bleed).
2. **Hybrid Job Plan Isolation (`TPL-11` / `TPL-12`):** `2C-T46 job_plans` (`TPL-11`) and `2C-T47 job_plan_tasks` (`TPL-12`) permit tenants to read platform defaults (`account_id IS NULL`, `is_system_default = true`) and clone them into their own `account_id`, while strictly blocking tenant `UPDATE`/`DELETE` on system default rows.
3. **Segregation of Duties (`2F-T19`):** Maker-checker SoD prevents: (a) author of a statutory/compliance `2C-T46` Job Plan or `2C-T48` PM Plan self-approving publication when SoD active; (b) planner self-approving deferral of a `statutory` / `insurance_mandated` occurrence beyond `window_latest_at`.
4. **Cross-Account Federation (`2A-T35..T37`):** Federated FM/Vendor Accounts see only PPM plans/occurrences scoped to their granted sites/contracts (`vendor_organisation_id` / `collaboration_grant_id`), cannot access or modify account-wide PPM Trigger settings, and stamp `executing_account_id` on completed PPM WOs.
5. **Audit & Legal Hold:** `2C-T46`, `2C-T48`, `2C-T49`, and `2C-T52` enforce `legal_hold = true` archive protection; generated occurrence history (`2C-T51`) and proposed `pm_generation_runs` (`TPL-10` append-only) cannot be deleted or retroactively altered.
6. **Stage 3 Security Deltas Logged for Workstream 6 Review:** Add `TPL-07` RLS on proposed `pm_trigger_configs` (admin-only write) and `TPL-10` append-only RLS on proposed `pm_generation_runs` & `pm_generation_run_items`; verify `2D-T64` task-level photo RLS inherits parent `2C-T37`/`2C-T36` scope.

---

## 17. No-Code Capability Boundaries (Locked 10 Mandatory + 2 Supporting)

| # | Mandatory No-Code Capability | Domain `3D` Usage (Tenant-Configurable) | Hard Platform Boundaries (Non-Overridable) |
|---:|---|---|---|
| 1 | **Visual Form Builder (`2F-T22`)** | Configures PPM Plan creation forms, deferral request forms, and custom procedure task capture inputs. | Cannot remove mandatory asset/location scope, procedure linkage, or safety checklist acknowledgement fields. |
| 2 | **Page & Layout Builder (`2F-T23`)** | Customizes PPM Plan detail tabs, enriched procedure panels (`LEG-PPM-21`), and asset/schedule history cards (`LEG-PPM-23`). | Respects RLS/FLS; cannot expose cross-site/cross-account plans or finance-restricted cost data. |
| 3 | **Workflow Designer (`2D-T48..T53`)** | Configures Job Plan approval chains, statutory PM Plan activation approvals, and deferral escalation workflows. | Cannot bypass `2F-T19` SoD rules or statutory `window_latest_at` audit capture. |
| 4 | **Business Rules Engine (`2F-T29`)** | Configures auto-creation of corrective follow-up WOs on failed tasks, tolerance-breach flags, and lead-time defaults per asset criticality. | Cannot bypass `BR-3D-04` idempotency, `BR-3D-05` revision snapshot immutability, or `BR-3D-06` safety stop-work gates. |
| 5 | **Automation Builder (`2F-T30`)** | Sends pre-due reminders, missed statutory escalations, and asset-disposal target suspension alerts. | Runs strictly via `2F-T34` inside `account_id` boundary; does not replace the core deterministic PPM Trigger engine. |
| 6 | **Custom Module / Entity Builder (`2F-T25..T28` + `2D-T56..T57`)** | Adds tenant-specific custom attributes on PM Plans/Job Plans (e.g., OEM service bulletin code, regulatory clause ID). | Zero tenant DDL; cannot replace `2C-T46..T51` core scheduling tables. |
| 7 | **Report & Dashboard Designer (`2D-T42..T44`, `2C-T02..T05`)** | Builds PPM Compliance %, On-Time Completion, Deferred/Missed Statutory Backlog, and 52-Week Workload Forecast reports. | Enforces server-side RLS & site scope on all queries and scheduled exports. |
| 8 | **Permissions Configuration (`2F-T14..T19`)** | Controls who can toggle PPM Trigger, execute manual bulk runs, approve deferrals, and edit master procedures. | Cannot weaken `TPL-07`, `TPL-11`/`TPL-12` system-default immutability, or `TPL-10` audit logs. |
| 9 | **Configuration Publishing (`2F-T02..T10`)** | Versions and publishes PPM custom fields, approval workflows, and notification rules safely. | Config rollback never alters generated `2C-T51` occurrences or historical `2C-T36`/`2C-T37` WOs. |
| 10 | **Multi-Tenant Configuration (`2A-T02`, `2F-T01`)** | Isolates PPM Trigger settings, default IANA timezone, default 52-week horizon anchor, and nesting tolerances per `account_id`. | Strict tenant isolation across Shared, Dedicated, and On-Premise deployments. |

*Two Supporting Builders (Outside Locked 10):* **Notification/Template Builder** (PPM due/missed/deferral alerts) and **Integration/Connector Builder** (external BMS meter ingestion into `3P` feeding meter-based PPMs).

---

## 18. Stage 2 Database Reconciliation & Provisional Database Impact (`DB-0`–`DB-4`)

*Audit Scope: Verified directly against approved `Package 2C` (`2C-T46..T53`, `2C-T36..T37`), `Package 2A` (`2A-T26`), `Package 2D` (`2D-T60`/`T64`), and `Package 2F` (`2F-T34`). All `DB-2` items are **proposals only** for Workstream 5 formal change control; zero SQL/DDL or Stage 2 edits executed.*

| `LEG-*` ID(s) | Existing Stage 2 Table(s) & Verified Columns | Classification | Detailed Reconciliation & Provisional Impact |
|---|---|---|---|
| `LEG-PPM-01`, `LEG-PPM-02`, `LEG-PPM-05`, `LEG-PPM-14`, `LEG-PPM-15`, `LEG-PPM-16`, `LEG-PPM-23` | `2C-T46..T51`, `2C-T36`, `2C-T19`, `2B-T06` | **`DB-0`** | Core plan, schedule, multi-asset target (`2C-T50`), occurrence (`2C-T51`), procedure link (`2C-T46`), canonical location FK, `next_due_at`, and bidirectional asset/PPM query lineage are fully supported in approved Stage 2. |
| `LEG-PPM-03`, `LEG-PPM-21` | `2C-T46 job_plans`, `2C-T47 job_plan_tasks`, `2C-T37 work_order_tasks` | **`DB-2` Candidate** | `2C-T47` and `2C-T37` lack explicit `task_group` (`'maintenance_task'` / `'safety_checklist'`), `is_safety_check` boolean, and `stop_work_on_fail` boolean. **Proposed (`FD-DEC-018`):** add typed columns on `2C-T47` & `2C-T37` in Workstream 5 BCR rather than overloading `response_schema_json`. |
| `LEG-PPM-04`, `LEG-PPM-07..11`, `LEG-PPM-12` | `2F-T34 execution_job_queue`, `2C-T48..T51` *(missing trigger config & run tables)* | **`DB-2` Candidate** | Stage 2 has **zero normalized tables** for **PPM Trigger Settings** (`master_enabled`, `frequency_type`, `trigger_days`, `trigger_time_local`, `iana_timezone`, `dst_policy`, `month_end_policy`, `catchup_policy`, nullable `site_id`) or auditable auto/manual run logs. **Proposed (`FD-DEC-016`/`FD-DEC-017`):** `pm_trigger_configs` (`TPL-07`), `pm_generation_runs` (`TPL-10`), `pm_generation_run_items` (`TPL-10`). |
| `LEG-PPM-06`, `LEG-PPM-22` | `2C-T46.revision`, `2C-T48.plan_revision`/`job_plan_revision`, `2C-T51.plan_revision_snapshot`, `2C-T36.pm_occurrence_id`/`job_plan_revision`, `2C-T37.source_job_plan_task_id` | **`DB-1` / `DB-2` Candidate** | Strong baseline lineage (`DB-1`); adding `job_plan_revision_snapshot`, `generation_run_id`, and `trigger_mode` (`'auto'`/`'manual'`) on `2C-T51` completes end-to-end immutable audit traceability (`DB-2` candidate). |
| `LEG-PPM-13` | `2C-T48.last_executed_at` *(exists)*; `2C-T49` *(lacks `last_executed_at`)* | **`DB-2` Candidate** | `2C-T48` stores plan-level `last_executed_at`, but multi-schedule plans (e.g., Monthly + Annual under one plan) require schedule-level `last_executed_at` on `2C-T49` (or computed view over `2C-T51`); propose nullable `last_executed_at` on `2C-T49`. |
| `LEG-PPM-17` | `2C-T49.trigger_type`, `cadence_basis`, `recurrence_rule`, `trigger_interval_days`, `seasonal_window_json`, `meter_id`, `threshold_value`, `nesting_rank`; `2A-T26` | **`DB-1` / `DB-2` Candidate** | Supports calendar/meter/hybrid/seasonal recurrence; add nullable `calendar_id` FK (`2A-T26`) and `timezone` override on `2C-T48`/`2C-T49` if per-schedule calendars are selected (`FD-DEC-016`, `OD-13`). |
| `LEG-PPM-18`, `LEG-PPM-19` | `2C-T37 work_order_tasks`; `2D-T60 documents`; `2D-T64 document_links` | **`DB-0` / `DB-1`** | `2C-T37` supports individual task outcomes & `response_json`; `2D-T64` supports task-level photo links (`entity_type = 'work_order_task'`, `relationship_code = 'before_photo'`/`'after_photo'` — `DB-1` lookup constraint). |
| `LEG-PPM-20` | `2C-T51 pm_occurrences` (`due_at`, `window_earliest_at`, `window_latest_at`, `deferred_to_at`, `status`) | **`DB-1`** | Supports 52-Week Gantt directly; add composite Gantt range index `(account_id, site_id, due_at, status) WHERE archived_at IS NULL` in Workstream 5 (`DB-1`). |

---

## 19. Cross-Domain Dependencies & Interface Contracts

*Full structured contracts are maintained in `FacilityFlow_Workstream3_Domain_Dependencies_and_Interfaces.md` (`v1.2`, Section `§4.4`, IDs `IF-3D-01`–`IF-3D-07`). Summary:*

- **`IF-3D-01` (`3D ↔ 3C` Work Orders):** Idempotent `3D → 3C` PPM WO creation carrying `pm_occurrence_id`, canonical 5-level location, target asset(s), pinned `job_plan_id`/`job_plan_revision`, and copied `2C-T37` tasks/safety checklist; `3C → 3D` completion/cancellation callback syncing `2C-T51.completed_at`/`status` and `last_executed_at`.
- **`IF-3D-02` (`3D ↔ 3B` Assets):** Multi-asset target selection (`2C-T50`), automatic suspension/alerting on asset decommission/disposal/out-of-service, and bidirectional Asset Profile ↔ PPM Schedule service history (`LEG-PPM-23`, `LEG-AST-07`).
- **`IF-3D-03` (`3D ↔ 3E` Priority & 4-Stage SLA):** Applies `2C-T48.sla_policy_id` and `2C-T49.priority_override` onto generated PPM WOs so `3E` resolves applicable preventive SLA clocks where configured.
- **`IF-3D-04` (`3D ↔ 3G` Mobile Field Execution):** Supplies per-task checklist schema (`2C-T37`), safety stop-work metadata, and task-level photo rules for online/offline mobile execution (`OD-17`).
- **`IF-3D-05` (`3D ↔ 3H` & `3R` Compliance/QHSE):** Links `2C-T46.default_risk_assessment_id` and `2C-T48.permit_package_json` into `3R` PTW/RAMS gates and coordinates statutory PM compliance with `3H` obligations without duplicating inspection or permit masters.
- **`IF-3D-06` (`3D ↔ 3N` Facility/Equipment Booking):** Exposes planned shutdown/maintenance occurrence windows (`2C-T51`, `shutdown_required = true`) so `3N` blocks conflicting room/equipment reservations (`LEG-BKG-06`, `AT-3B-24`) and warns planners during Gantt rescheduling.
- **`IF-3D-07` (`3D ↔ 3P` Utilities & Meters):** Consumes validated `2C-T29 meter_readings` linked via `2C-T49.meter_id` (`2C-T28`) to drive meter-based and hybrid-whichever-first PPM triggers (`LEG-UTL-02`, `LEG-PPM-17`).

---

## 20. Data Migration, Bulk Import & Operational Readiness Requirements

1. **Contract Mobilization Import (`3L`):** Import standard Job Plans (`2C-T46`/`T47`), PM Plans (`2C-T48`), Schedules (`2C-T49`), and Asset Targets (`2C-T50`) with initial `last_executed_at` and anchor `next_due_at` so go-live resumes existing 52-week schedules without triggering duplicate day-1 backlogs.
2. **Pre-Activation Dry Run:** Before toggling `master_enabled = true` on a newly mobilized account/site, Admins run a mandatory 30-day & 52-week forecast simulation previewing expected WO volumes per week.

---

## 21. Performance, Scale & Operational Constraints

- **Scale Targets:** Support accounts with `>= 2,000` active PM Plans, `>= 25,000` asset targets, and `>= 150,000` forecast `2C-T51` occurrences across a 52-week horizon.
- **Trigger Throughput:** Automated PPM Trigger processes schedules in bounded chunked batches via `2F-T34 execution_job_queue` with per-occurrence idempotency locks so a Monday 00:00 monthly burst never exhausts DB connections or blocks interactive `3C` reactive intake.
- **52-Week Gantt Latency:** Server-side windowed aggregation + virtualized row pagination ensures sub-second filtering and zoom across 52 weeks (`2C-T51` composite range index `DB-1`).

---

## 22. Acceptance Criteria & Scenario Traceability

All `22` Domain `3D` acceptance scenarios (`AT-3D-01`–`AT-3D-22`) are defined in full single-line Given/When/Then format in `docs/requirements/FacilityFlow_Expanded_Operations_Acceptance_Catalogue.md` (`v1.2`), covering all `9` mandatory classes. Runtime execution status: **`0 / 22` Executed — `Not Verified`**.

| Scenario ID | Linked `LEG-*` & `FD-3D-*` | Mandatory Category | Key Verification Focus | Status |
|---|---|---|---|---|
| `AT-3D-01` | `LEG-PPM-01`, `LEG-PPM-02`, `LEG-PPM-15`, `LEG-PPM-16`, `FD-3D-01`, `FD-3D-02` | Positive Flow | Create PPM Plan linking multiple `3B` assets (`2C-T50`), predefined `2C-T46` Procedure, and active recurrence schedule. | `Not Verified` |
| `AT-3D-02` | `LEG-PPM-03`, `LEG-PPM-21`, `FD-3D-02` | Positive Flow | Author versioned PPM Procedure containing distinct Maintenance Tasks and Safety Checklist items (`FD-DEC-018`) with skills/evidence rules. | `Not Verified` |
| `AT-3D-03` | `LEG-PPM-07..11`, `FD-3D-06` | Positive Flow | Configure **PPM Trigger** (`master_enabled = true`, D/W/M frequency, trigger day, trigger time, explicit IANA TZ) and preview next run (`OD-12`, `FD-DEC-016`). | `Not Verified` |
| `AT-3D-04` | `LEG-PPM-04`, `LEG-PPM-08`, `FD-3D-06` | Negative / Validation | Setting Master Trigger `master_enabled = false` or pausing a PM Plan produces `0` automatic PPM WOs while logging disabled state cleanly. | `Not Verified` |
| `AT-3D-05` | `LEG-PPM-04`, `LEG-PPM-05`, `LEG-PPM-06`, `FD-3D-08` | Positive Flow | Automated PPM generation creates WO(s) per `OD-11`, propagating canonical 5-level `Building → Floor → Zone → Space → Room` location, schedule, and frozen procedure tasks. | `Not Verified` |
| `AT-3D-06` | `LEG-PPM-12`, `FD-3D-07` | Positive Flow | Filter PPM Schedule list, multi-select eligible schedules, inspect dry-run preview, and execute manual bulk generation producing linked WOs & audit report. | `Not Verified` |
| `AT-3D-07` | `LEG-PPM-12`, `FD-3D-07` | Failure / Recovery | Manual multi-select bulk run containing 1 disabled/disposed-asset/missing-procedure schedule behaves deterministically per approved `FD-DEC-017` policy (`17A` vs. `17B`). | `Not Verified` |
| `AT-3D-08` | `LEG-PPM-13`, `LEG-PPM-14`, `FD-3D-05` | Positive Flow | PPM Schedule list/detail displays accurate Last Service Date (updated only on WO completion) and Next Service Date under fixed & floating cadence. | `Not Verified` |
| `AT-3D-09` | `LEG-PPM-11`, `LEG-PPM-17`, `FD-3D-04`, `FD-3D-06` | Boundary / Scale | Calendar recurrence handles month-end (`31st` in Feb/Apr), leap-year (`Feb 29`), DST spring-forward/fall-back, and nesting supersession deterministically (`OD-13`, `FD-DEC-016`). | `Not Verified` |
| `AT-3D-10` | `LEG-PPM-18`, `LEG-PPM-19`, `FD-3D-09` *(Interfacing: `LEG-WO-07`)* | Positive Flow | Technician on mobile individually ticks/answers each PPM task and captures linked task-level + WO-level before/after photo evidence (`OD-17`). | `Not Verified` |
| `AT-3D-11` | `LEG-PPM-03`, `LEG-PPM-18`, `FD-3D-02`, `FD-3D-09` *(Interfacing: `LEG-QHSE-04`)* | Negative / Validation | Failing a mandatory `stop_work_on_fail` safety checklist item blocks maintenance task completion, triggers HSE/Supervisor escalation (`3R`), and requires controlled resolution (`FD-DEC-018`). | `Not Verified` |
| `AT-3D-12` | `LEG-PPM-20`, `FD-3D-10` | Positive Flow | 52-Week PPM Gantt renders forecast/generated/completed/overdue/deferred occurrences (`OD-14`), filters by site/asset/trade, drills to WO/Asset, and reschedules with `defer_reason`. | `Not Verified` |
| `AT-3D-13` | `LEG-PPM-06`, `LEG-PPM-22`, `FD-3D-03` | Audit & Immutability | Revising `2C-T46` Procedure from `Rev 1` to `Rev 2` after WO generation leaves in-progress & completed `Rev 1` WOs and `2C-T37` tasks strictly unchanged (`FD-DEC-018`). | `Not Verified` |
| `AT-3D-14` | `LEG-PPM-04`, `LEG-PPM-12`, `FD-3D-06`, `FD-3D-07` | Duplicate / Retry / Idempotency | Overlapping automated trigger tick or retried manual bulk submission with same `idempotency_key` creates zero duplicate `2C-T51` occurrences or `2C-T36` WOs. | `Not Verified` |
| `AT-3D-15` | `LEG-PPM-04`, `LEG-PPM-07..11`, `FD-3D-06` | Failure / Recovery | Trigger worker outage & recovery applies configured `FD-DEC-016` catch-up policy deterministically; exhausted occurrence errors land in `2F-T33` dead-letter queue for replay. | `Not Verified` |
| `AT-3D-16` | `LEG-PPM-15`, `LEG-PPM-23`, `FD-3D-11` *(Interfacing: `LEG-AST-07`)* | Data Integrity / Cross-Domain Sync | Completing a PPM WO updates bidirectional history on both Asset Profile (`3B`) and PPM Plan (`3D`); disposing an asset in `3B` auto-suspends its `2C-T50` targets. | `Not Verified` |
| `AT-3D-17` | `LEG-PPM-17`, `LEG-PPM-20`, `FD-3D-04`, `FD-3D-11` *(Interfacing: `LEG-UTL-02`, `LEG-BKG-06`)* | Data Integrity / Cross-Domain Sync | Validated `3P` `2C-T29` meter threshold crossing generates meter-based PPM occurrence; `3D` shutdown PPM window warns/blocks overlapping `3N` booking (`AT-3B-24` parity). | `Not Verified` |
| `AT-3D-18` | `LEG-PPM-07`, `LEG-PPM-20`, `LEG-PPM-22`, `FD-3D-06`, `FD-3D-10`, `FD-3D-12` | Permission / RBAC / FLS / SoD | Non-admin blocked from editing PPM Trigger; `2F-T19` SoD blocks planner self-approving statutory deferral beyond `window_latest_at`; tenant cannot edit `is_system_default = true` Job Plan (`TPL-11`). | `Not Verified` |
| `AT-3D-19` | `LEG-PPM-01`, `LEG-PPM-07`, `FD-3D-12` | Cross-Account / Federation Isolation | Account A's PPM Trigger never processes Account B schedules; federated Vendor Account C sees only granted site/contract schedules (`0` rows outside grant). | `Not Verified` |
| `AT-3D-20` | `LEG-PPM-15`, `LEG-PPM-20`, `FD-3D-01`, `FD-3D-10` | Boundary / Scale | 52-Week Gantt and trigger batch processing handle `500` active schedules / `2,000` asset targets / `10,000` forecast occurrences without timeout or duplicate generation. | `Not Verified` |
| `AT-3D-21` | `LEG-PPM-09..11`, `LEG-PPM-20`, `FD-3D-04`, `FD-3D-06`, `FD-3D-10` | Negative / Validation | Reject invalid IANA timezone, malformed RRULE, weekly trigger missing day selection, deferral without mandatory `defer_reason`, or activating a plan without an active Job Plan. | `Not Verified` |
| `AT-3D-22` | `LEG-PPM-03`, `LEG-PPM-21`, `FD-3D-12` | No-Code Governance | Custom fields (`2D-T56`) and automations (`2F-T30`) on PM Plans publish & roll back cleanly without mutating historical `2C-T51` occurrences or weakening safety stop-work / idempotency guards. | `Not Verified` |

---

## 23. Open Decisions & Recommended Options

| Decision ID | Linked `LEG-*` / `OD-*` | Open Question & Bounded Options | Recommended Provisional Baseline | Status |
|---|---|---|---|---|
| `OD-11` *(Phase 1)* | `LEG-PPM-04`, `LEG-PPM-15` | **Multi-Asset PPM WO Cardinality:** Generate (A) one WO per target asset, (B) one WO per location, (C) one grouped multi-asset WO, or (D) configurable per `2C-T48` PM Plan? | Option D (configurable per PM Plan; default 1 WO per asset for individual reliability/cost tracking; grouped option requires `FD-DEC-015` `work_order_assets`). | **Open — Decision Required** |
| `OD-12` *(Phase 1)* | `LEG-PPM-07..11` | **PPM Trigger Scope:** Is PPM Trigger (A) account-wide, (B) per-site, or (C) account default with optional per-site override? | Option C (account-level master control + optional per-site override where global portfolios span multiple time zones). | **Open — Decision Required** |
| `OD-13` *(Phase 1)* | `LEG-PPM-17` | **Approved Full Recurrence Catalogue:** Confirm full set (Daily, Weekly, Bi-Weekly, Monthly, Quarterly, Semi-Annual, Annual, N-day fixed/floating, seasonal windows, meter/usage, condition-triggered). | Support full calendar RRULE + floating/fixed + seasonal + meter/hybrid baseline present in `2C-T49`; confirm condition-triggered automation scope. | **Open — Decision Required** |
| `OD-14` *(Phase 1)* | `LEG-PPM-20` | **52-Week Gantt Window & Drag-Drop:** (A) Rolling 52 weeks vs. (B) Fixed Calendar/Financial Year vs. (C) Switchable; and permit governed drag-and-drop rescheduling with conflict/compliance checks? | Option C (switchable Rolling / Fixed Year + governed drag-and-drop rescheduling enforcing `BR-3D-09` & `3N`/`3C` conflict checks). | **Open — Decision Required** |
| `FD-DEC-016` *(New Batch 2)* | `LEG-PPM-07..11`, `LEG-PPM-17`, `OD-12`, `OD-13` | **PPM Trigger Persistence, IANA Timezone, DST, Month-End & Missed-Run Catch-Up Policy:** Stage 2 lacks dedicated `pm_trigger_configs` / `pm_generation_runs` tables and does not specify DST, month-end (`31st`), leap-year (`Feb 29`), or outage catch-up policies. **Options:** Define `DB-2` `pm_trigger_configs` + `pm_generation_runs` + `pm_generation_run_items` with explicit selectable account policies for: (1) TZ source (`site.timezone` vs. trigger-level `iana_timezone`); (2) DST (`shift_forward_once` / `run_first_occurrence_only`); (3) Month-end (`clamp_last_day` vs. `skip`); (4) Catch-up (`run_within_lookback_once` vs. `skip_and_alert` vs. `manual_approval`). | Propose **`DB-2`** `pm_trigger_configs` + `pm_generation_runs` + `pm_generation_run_items`; keep default DST/month-end/catch-up choices **Open — Decision Required** (no silent timezone or catch-up assumption). | **Open — Decision Required** |
| `FD-DEC-017` *(New Batch 2)* | `LEG-PPM-04`, `LEG-PPM-12`, `LEG-PPM-15`, `OD-11` | **Manual Multi-Select Bulk & Automated PPM Batch Transaction Boundary:** When a bulk run of `N` selected schedules encounters `1..k` invalid, disabled, expired, or disposed-asset schedules: **Sub-Option 17A (All-or-Nothing):** reject entire bulk run atomically (`0` WOs created) until selection is cleaned. **Sub-Option 17B (Per-Schedule Atomic Partial Run):** commit each valid schedule's WO(s) atomically while marking invalid/blocked schedules `failed`/`skipped` with exact item-level diagnostics and safe retry. | **Open — Decision Required** (no silent assumption; directly parameterizes `AT-3D-07`, mirroring `FD-DEC-007` discipline). | **Open — Decision Required** |
| `FD-DEC-018` *(New Batch 2)* | `LEG-PPM-02`, `LEG-PPM-03`, `LEG-PPM-06`, `LEG-PPM-22` | **PPM Safety-Checklist Structural Separation, Stop-Work Gate & Revision Pinning Default:** (1) Should `2C-T47` & `2C-T37` add typed `task_group` (`'maintenance_task'`/`'safety_checklist'`), `is_safety_check`, and `stop_work_on_fail` columns (`DB-2`) vs. encode in `response_schema_json` (`DB-1`)? (2) Should `2C-T48.job_plan_revision` default to `track_latest_approved` or `strict_pinned_revision` (requiring explicit plan update to adopt Rev N+1)? | Propose **`DB-2`** typed safety-checklist columns on `2C-T47`/`2C-T37` + configurable `job_plan_revision` pinning mode (with `track_latest_approved` for operational plans and `strict_pinned` for statutory plans). | **Open — Provisional Baseline Proposed** |

---

## 24. Assumptions, Risks & Constraints

- **Key Assumptions:** `2A-T26 availability_calendars` holds authoritative site holidays/blackouts; `3C` Work Order Creation Service enforces idempotency and safety gates; `3B` emits asset disposal/out-of-service events reliably.
- **Key Risks:** (1) Unbounded automatic trigger bursts on day 1 of month/quarter could overload dispatch if lead-time staggering is ignored; (2) Silently skipping failed schedules during bulk runs could cause statutory compliance breaches (`mitigated by FD-DEC-017` & `pm_generation_run_items`); (3) Conflating PPM safety checklists with legally issued `3R` PTWs risks HSE non-compliance (`mitigated by §2.3` & `FD-DEC-018`).
- **Constraints:** Strict 14-module lock; zero Stage 2/3 edits, SQL/DDL, or `src/` modifications during Workstream 3.

---

## 25. Implementation Handoff Notes (Design-Only — No Code or SQL)

1. **Workstream 4 (Architecture):** Confirm M05 routes (`4.5.10`–`4.5.12`), evaluate `/app/admin/ppm-trigger` route registration, design 52-Week Gantt virtualization & export service, and design portable scheduler worker + distributed lock architecture.
2. **Workstream 5 (Database Impact Reconciliation):** Evaluate `DB-2` proposals: `pm_trigger_configs`, `pm_generation_runs`, `pm_generation_run_items` (`FD-DEC-016`/`017`); `2C-T47`/`2C-T37` safety-checklist columns (`FD-DEC-018`); per-schedule `last_executed_at` & `calendar_id` on `2C-T49`; `job_plan_revision_snapshot`, `generation_run_id` & `trigger_mode` on `2C-T51`; and `2C-T51` 52-week range index (`DB-1`).
3. **Workstream 6 (Security & RLS):** Validate `TPL-07`/`TPL-11`/`TPL-12` RLS across `2C-T46..T53`, add `TPL-07`/`TPL-10` policies for proposed trigger/run tables, and enforce `2F-T19` statutory deferral SoD.

---

## 26. Revision History & QA Sign-Off Record

| Version | Date | Authoring Checkpoint | Summary of Changes | Runtime Verification Status |
|---|---|---|---|---|
| `v1.0` | `2026-12-12` | Workstream 3 — Batch 2 Checkpoint 2 | Complete 26-section Domain `3D` functional specification mapping `23 / 23` `LEG-PPM-01..23`, `12` `FD-3D-*` capabilities, exact `Package 2C` (`2C-T46..T53`) & `2A`/`2D`/`2F` column mapping, `3` new decisions (`FD-DEC-016..018`), and `22` acceptance scenarios (`AT-3D-01..22`). | **`Not Verified`** *(Pre-database design only)* |

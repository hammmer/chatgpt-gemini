# FacilityFlow — Workstream 3E Functional Specification: Priority Levels & Four-Stage SLA Engine

## 1. Document Control & Traceability Header

| Control Attribute | Value |
|---|---|
| **Document ID** | `FF-WS3E-FS-001` |
| **Document Version** | `v1.0` *(Workstream 3 — Batch 2 Initial Complete Functional Specification)* |
| **Status** | Draft for Functional Review — Pre-Database Specification |
| **Workstream & Domain** | Workstream 3 — **Domain `3E`: Configurable Priority Levels & Four-Stage SLA Engine** (`Batch 2`) |
| **Primary FacilityFlow Module** | **Module 05: Service Desk & Maintenance** *(Consumed by M05 Service Requests `3Q`, Work Orders `3C`, PPM `3D`; interfaces with M08 Contracts/Vendors, M13 Reporting `3K`, M14 Admin)* |
| **Registered Application Routes (`src/config/routes.ts`)** | `1` Blueprint page (`4.5.13`) / `1` registered M05 SLA route pattern (`/app/admin/slas`) *(plus SLA summary/stage widgets embedded on `/app/work-orders/:workOrderId`, `/app/requests/:requestId`, `/app/reports`, `/app/operations/command-centre`; currently placeholder UI; `Not Verified`)* |
| **Primary `LEG-*` IDs Owned (`18`)** | `LEG-SLA-01` through `LEG-SLA-18` *(100% of `SLA` family; zero unmapped IDs)* |
| **Secondary / Interfacing `LEG-*` IDs** | `LEG-WO-15` (`3C`), `LEG-CS-05` (`3Q`), `LEG-PLT-06` (`3K`), `LEG-GOV-03`/`05` (`3M`) |
| **Authoritative Stage 2 Baseline Tables** | `2C-T30 sla_policies` (40 cols), `2C-T45 work_order_sla_events` (19 cols), `2A-T26 availability_calendars` (19 cols) *(interfacing `2C-T36 work_orders`, `2C-T33 service_requests`, `2C-T31`/`T32` service catalogue, `2A-T29 contracts`, `2C-T01 operational_core_lookups`, `2D-T45 audit_logs`, `2F-T14..T34`)* |
| **Related Open Decisions** | Phase 1: `OD-15`, `OD-15b`, `OD-20` · Batch 2 New: `FD-DEC-019`, `FD-DEC-020`, `FD-DEC-021` |
| **Date Created** | `2026-12-12` |
| **Governance & Runtime Status** | Pre-database functional specification only. **Zero SQL/DDL, zero code edits, zero Stage 2/3 modifications.** Live application, PostgreSQL, RLS, and automated acceptance execution: **`Not Verified`**. |

---

## 2. Domain Purpose & Scope

### 2.1 Business Purpose

Domain **`3E` (Configurable Priority Levels & Four-Stage SLA Engine)** establishes a deterministic, auditable, account-configurable Service Level Agreement (SLA) and Priority management engine within **Module 05 (Service Desk & Maintenance)**. It cleanly separates (1) **first-class Priority Level governance** from (2) **separate Internal Team vs. External Vendor/Contractor (and optional Client-Facing) SLA policy populations**, and evaluates **four independent SLA breach clocks — Response, Attend, Contain, and Resolution** — each configured in **Days, Hours, and Minutes** with independent expected deadlines, actual crossing timestamps, PASS/FAIL outcomes, overdue breach detection, and immutable audit history.

### 2.2 In-Scope Capabilities

1. **Account-Configurable Priority Levels Master Register (`LEG-SLA-01`, `LEG-SLA-02`):** Create, edit, rank/order, activate/deactivate, and version account-scoped Priority Levels (stable code, display name, description, rank/severity, optional UX badge/colour, effective dates, default flag, allowed WO types) — **with zero hardcoded priority names, counts, colours, or durations**.
2. **Separate SLA Policy Populations (`LEG-SLA-03`, `LEG-SLA-04`):** Independently authored, versioned, and governed SLA policy sets for (a) **Internal FM/Operational Teams**, (b) **External Vendors/Contractors/Subcontractors**, and (c) **Client/Customer-Facing Commitments** where contracted, preventing conflation of vendor penalties with internal operational targets (`OD-15`).
3. **Priority Association & Multi-Condition Policy Resolution (`LEG-SLA-05`, `LEG-SLA-06`):** Associate policies with configured Priority Levels and multi-dimensional condition selectors (WO type, service category/subcategory, site/location, asset criticality/category, contract, performing internal team or external vendor, client/occupier context), with deterministic precedence, tie-breaking, and publish-time overlap rejection (`FD-DEC-020`).
4. **Four Independent SLA Breach Clocks (`LEG-SLA-07..11`):** Independent stage configuration and runtime evaluation for **Response**, **Attend**, **Contain**, and **Resolution**, each specifying target duration in **Days, Hours, and Minutes**, start event, completion/stop event, required evidence, pause/resume rules, and escalation ladder — explicitly reconciling Stage 2 `2C-T30`/`2C-T45` `response/workaround/restore/resolution` terminology (`OD-15b`, `FD-DEC-019`).
5. **Automatic Deadline Calculation & WO Display (`LEG-SLA-12`, `LEG-SLA-13`):** Selecting/assigning a Priority Level on a Work Order automatically resolves the applicable policy (and revision), computes all four expected due timestamps using calendar/working-hours/holiday/IANA timezone rules (`2A-T26`), and persists/displays them on the Work Order.
6. **Actual-vs-Expected Stage Crossing, Independent PASS/FAIL & Overdue Breach (`LEG-SLA-14..17`):** Captures actual crossing timestamp per stage, compares against expected deadline, independently marks each stage `PASS` or `FAIL` (never letting one stage's outcome mask another's), and automatically marks incomplete overdue stages as breached/failed.
7. **Immutable SLA Audit Trail & Reporting (`LEG-SLA-18`):** Preserves policy version, expected deadlines, pause intervals, actual timestamps, overrides, and PASS/FAIL outcomes across subsequent priority/policy/assignment edits or WO reopens, feeding four-stage compliance and vendor contract performance analytics (`LEG-PLT-06`).

### 2.3 Explicit Non-Goals & Single-Owner Boundaries

- **Does NOT own Work Order (`3C`), Service Request (`3Q`), or PPM (`3D`) lifecycles:** `3E` receives lifecycle events and context from `3C`/`3Q`/`3D`, calculates deadlines/breaches, and returns authoritative SLA state without mutating WO workflow transitions.
- **Does NOT hardcode legal/contractual SLA abatement formulas, global hold-pause rules, or fixed priority palettes:** Every non-source-defined business rule is registered as an open bounded decision (`OD-15`, `OD-15b`, `FD-DEC-019..021`).
- **Does NOT duplicate Contract master records (`2A-T29`), Availability Calendars (`2A-T26`), or Vendor profiles (`2A-T19`):** References them via composite same-account FKs.

---

## 3. Legacy & User Requirements Covered

| `LEG-*` ID | Source Provenance | Verbatim Legacy / User Requirement Summary (`Register v1.0`) | Child `FD-3E-*` ID(s) | Primary Target Section(s) | Coverage Status |
|---|---|---|---|---|---|
| `LEG-SLA-01` | `P19`, `v0.3 §4A L540` | Provide configurable Priority Levels as a separate governed configuration/register. | `FD-3E-01` | `§4`, `§6`, `§8`, `§11`, `§18`, `§23` | **`Specified — Partial`** (`FD-DEC-019`) |
| `LEG-SLA-02` | `P19`, `v0.3 §4A L541` | Priority Levels are selectable/assignable on Work Orders and drive SLA policy resolution. | `FD-3E-02`, `FD-3E-08` | `§4`, `§7`, `§8`, `§19` | **`Specified — Complete`** |
| `LEG-SLA-03` | `P19`, `v0.3 §4A L542` | Define SLA Policies separately for internal teams. | `FD-3E-03` | `§4`, `§6`, `§8`, `§18`, `§23` | **`Specified — Partial`** (`OD-15`, `FD-DEC-020`) |
| `LEG-SLA-04` | `P19`, `v0.3 §4A L543` | Define SLA Policies separately for external teams, including vendors/contractors. | `FD-3E-03` | `§4`, `§6`, `§8`, `§18`, `§23` | **`Specified — Partial`** (`OD-15`, `FD-DEC-020`) |
| `LEG-SLA-05` | `P19`, `v0.3 §4A L544` | Associate SLA Policies with Priority Levels. | `FD-3E-04` | `§4`, `§6`, `§8`, `§18` | **`Specified — Partial`** (`FD-DEC-019`) |
| `LEG-SLA-06` | `P19`, `v0.3 §4A L545` | SLA policy conditions support multiple condition selectors. | `FD-3E-04` | `§4`, `§6`, `§8`, `§11`, `§23` | **`Specified — Partial`** (`FD-DEC-020`) |
| `LEG-SLA-07` | `P19`, `v0.3 §4A L546` | SLA policies define a Response breach target. | `FD-3E-05` | `§4`, `§6`, `§7`, `§8`, `§18` | **`Specified — Complete`** |
| `LEG-SLA-08` | `P19`, `v0.3 §4A L547` | SLA policies define an Attend breach target. | `FD-3E-05` | `§4`, `§6`, `§7`, `§8`, `§18`, `§23` | **`Specified — Partial`** (`OD-15b`, `FD-DEC-019`) |
| `LEG-SLA-09` | `P19`, `v0.3 §4A L548` | SLA policies define a Contain breach target. | `FD-3E-05` | `§4`, `§6`, `§7`, `§8`, `§18`, `§23` | **`Specified — Partial`** (`OD-15b`, `FD-DEC-019`) |
| `LEG-SLA-10` | `P19`, `v0.3 §4A L549` | SLA policies define a Resolution breach target. | `FD-3E-05` | `§4`, `§6`, `§7`, `§8`, `§18` | **`Specified — Complete`** |
| `LEG-SLA-11` | `P19`, `v0.3 §4A L550` | Each breach target is configurable in Days, Hours and Minutes. | `FD-3E-06`, `FD-3E-07` | `§4`, `§8`, `§11`, `§18` | **`Specified — Complete`** |
| `LEG-SLA-12` | `P19`, `v0.3 §4A L551` | Assigning/selecting a Priority Level on a Work Order automatically calculates the expected Response, Attend, Contain and Resolution deadline date/time, as applicable. | `FD-3E-07`, `FD-3E-08` | `§4`, `§7`, `§8`, `§9`, `§23` | **`Specified — Partial`** (`OD-15b`, `FD-DEC-019`, `FD-DEC-021`) |
| `LEG-SLA-13` | `P19`, `v0.3 §4A L552` | Store/display the expected SLA deadlines on the Work Order with traceability to the selected policy/revision. | `FD-3E-08` | `§4`, `§6`, `§10`, `§18`, `§23` | **`Specified — Partial`** (`OD-15b`, `FD-DEC-019`) |
| `LEG-SLA-14` | `P19`, `v0.3 §4A L553` | Record the actual timestamp when each SLA stage is crossed/completed. | `FD-3E-09` | `§4`, `§7`, `§8`, `§18`, `§23` | **`Specified — Partial`** (`OD-15b`, `FD-DEC-019`, `FD-DEC-021`) |
| `LEG-SLA-15` | `P19`, `v0.3 §4A L554` | Compare each actual timestamp with its corresponding expected deadline. | `FD-3E-10` | `§4`, `§7`, `§8`, `§18` | **`Specified — Partial`** (`OD-15b`, `FD-DEC-019`) |
| `LEG-SLA-16` | `P19`, `v0.3 §4A L555` | Independently record PASS/FAIL for Response, Attend, Contain and Resolution. | `FD-3E-10`, `FD-3E-12` | `§4`, `§6`, `§8`, `§10`, `§18` | **`Specified — Partial`** (`OD-15b`, `FD-DEC-019`) |
| `LEG-SLA-17` | `P19`, `v0.3 §4A L556` | Record a failure/breach when an applicable stage remains incomplete past its deadline. | `FD-3E-10` | `§4`, `§7`, `§8`, `§9`, `§18` | **`Specified — Partial`** (`OD-15b`, `FD-DEC-019`) |
| `LEG-SLA-18` | `P19`, `v0.3 §4A L557` | Preserve stage-level expected/actual values and results through later priority, assignment or policy changes. | `FD-3E-11`, `FD-3E-12` | `§4`, `§6`, `§8`, `§16`, `§18`, `§23` | **`Specified — Partial`** (`FD-DEC-020`, `FD-DEC-021`) |

---

## 4. Functional Capabilities & Sub-Capabilities

| Capability ID | Capability Name | Linked `LEG-*` IDs | Core Functional Scope |
|---|---|---|---|
| `FD-3E-01` | Configurable Priority Levels Master Register | `LEG-SLA-01` | First-class account-scoped Priority Level entity (stable `priority_code`, display `name`, `description`, `severity_rank`, optional visual `color_token`/`icon_code`, `eligible_work_order_types`, `is_default`, `effective_from/to`, `status`, `override_requires_approval`) without hardcoded labels or severity assumptions (`FD-DEC-019`). |
| `FD-3E-02` | Priority Derivation, Assignment & Override Governance | `LEG-SLA-02` | Supports manual priority selection, deterministic Impact × Urgency × Asset Criticality matrix derivation, override permission enforcement, mandatory `change_reason`, maker-checker approval for downgrades/upgrades (`2D-T51`/`2F-T19`), and full audit trail (`2D-T45`). |
| `FD-3E-03` | Separate Internal, External Vendor & Client SLA Populations | `LEG-SLA-03`, `LEG-SLA-04` | Separates `party_scope` (`internal_team`, `external_vendor`, `client_commitment`) so internal targets never overwrite external contractual vendor SLAs (`OD-15`, `FD-DEC-020`); supports account, contract (`2A-T29`), client, site, and vendor bindings. |
| `FD-3E-04` | Multi-Condition Policy Selector, Precedence & Conflict Guard | `LEG-SLA-05`, `LEG-SLA-06` | Evaluates multi-condition rules (Priority Level, Party Scope, WO Type, Service Category/Subcategory, Site/Location, Asset Category/Criticality, Contract, Performing Team/Vendor, Client Org) via explicit specificity score + `precedence_rank`; rejects ambiguous overlapping active policies at publish (`FD-DEC-020`). |
| `FD-3E-05` | Four Independent SLA Breach Stages & Stage 2 Reconciliation | `LEG-SLA-07..10` | Defines independent **Response**, **Attend**, **Contain**, and **Resolution** clocks with distinct start triggers, completion events, evidence requirements, and `is_applicable` flags; formally reconciles Stage 2 `2C-T30`/`2C-T45` `response`/`workaround`/`restore`/`resolution` naming via `OD-15b` / `FD-DEC-019`. |
| `FD-3E-06` | Days / Hours / Minutes Target Duration Engine | `LEG-SLA-11` | Accepts non-negative integer inputs for `days`, `hours` (`0–23`), and `minutes` (`0–59`) per stage, normalizes cleanly to exact target minutes (`total_minutes = days*1440 + hours*60 + minutes` for 24×7 or configured business-day length for working-hour calendars), validates zero/blank handling, and preserves entered D/H/M display values. |
| `FD-3E-07` | Working-Hours Calendar, Holidays, IANA TZ & DST Engine | `LEG-SLA-12` | Consumes `2A-T26 availability_calendars` (`timezone`, `working_hours`, `holiday_dates`, `exception_dates`, `sla_calendar_flag`, `revision`) to compute exact UTC due timestamps across 24×7 vs. business-hours calendars, shifts, weekends, public holidays, midnight boundaries, and DST transitions (`FD-DEC-021`). |
| `FD-3E-08` | Automatic 4-Stage Deadline Calculation & WO Traceability | `LEG-SLA-12`, `LEG-SLA-13` | Automatically resolves policy revision and populates all four expected deadlines on priority assignment, displaying each stage's expected due time, remaining time, calendar basis, and pinned `sla_policy_id` + `policy_revision` on the WO header and SLA tab. |
| `FD-3E-09` | Actual Stage Crossing Capture, Hold-Pause Matrix & Late Corrections | `LEG-SLA-14` | Records authoritative UTC crossing timestamps per stage (`Response`, `Attend`, `Contain`, `Resolution`) with proof/evidence metadata, applies per-stage hold-reason pause/resume rules (`FD-DEC-021`), and governs late/corrected stage entries via auditable adjustment records without erasing original timestamps. |
| `FD-3E-10` | Independent Stage PASS/FAIL & Overdue Incomplete Breach | `LEG-SLA-15`, `LEG-SLA-16`, `LEG-SLA-17` | Independently evaluates each stage (`actual_at <= expected_due_at` → `PASS`, `actual_at > expected_due_at` → `FAIL`, or `now() > expected_due_at` while still incomplete → `FAIL / breached`), maintaining distinct lifecycle states (`not_started`, `running`, `paused`, `met`, `breached`, `exempt`, `cancelled`) and an explicit composite rollup rule. |
| `FD-3E-11` | Historical Immutability, Recalculation & Reopen Governance | `LEG-SLA-18` | Prevents retroactive mutation of historical SLA outcomes when a policy is edited, a WO priority changes, assignment shifts between internal team and external vendor, or a closed WO is reopened (`FD-DEC-020`, `FD-DEC-021`). |
| `FD-3E-12` | Escalations, 4-Stage Compliance Analytics & Security/No-Code | `LEG-SLA-16..18`, `LEG-PLT-06` | Triggers multi-tier warning/breach escalations (`escalation_rules_json`), powers independent 4-stage compliance & vendor contract KPI dashboards with drill-through to supporting WOs, enforces maker-checker policy publishing & commercial FLS, and keeps core SLA math non-overridable by No-Code. |

---

## 5. User Personas, Roles & External Parties

| Role / Persona | Primary Domain `3E` Responsibilities | Access Scope & Restrictions |
|---|---|---|
| **SLA / Contract Governance Manager** | Authors and versions Priority Levels, Internal/External/Client SLA Policies, multi-condition matching rules, 4-stage D/H/M targets, pause matrices, and escalation ladders; reviews breach reports and exemption requests. | Account/contract-scoped `TPL-07`; policy activation/publishing subject to `2F-T19` maker-checker SoD (`approval_state = 'approved'`). |
| **Account Administrator** | Maintains `2A-T26 availability_calendars` (working hours, holidays, IANA time zones), configures default fallback policies, and manages No-Code escalation automations (`2F-T30`). | Cannot alter or delete immutable `2C-T45` SLA event rows (`TPL-10`) or retroactively alter historical PASS/FAIL outcomes. |
| **Service Desk Triage / Dispatcher (`3C`/`3Q`)** | Assigns/adjusts priority on WOs/SRs (within permission), monitors at-risk/due-soon 4-stage timers on queues and dispatch board, requests priority overrides where justified. | Read-only access to active policies & deadlines; priority override logged with mandatory `change_reason` and subject to approval where configured. |
| **Field Technician / Supervisor (`3C`)** | Triggers authoritative stage-crossing events (`Response`, `Attend`, `Contain`, `Resolution`) via governed WO transitions/check-ins and records hold reasons; cannot manually backdate or override SLA PASS/FAIL results. | Read-only access to active stage countdowns; zero access to confidential commercial `service_credit_rule_json` (`2F-T17` FLS). |
| **External Vendor / Contractor Manager** | Views ONLY their own external vendor SLA targets, active deadlines, stage outcomes, and breach summaries for granted WOs/contracts under `vendor_organisation_id` / `collaboration_grant_id`. | Strictly isolated from internal FM targets, client-facing SLA targets (unless contractually shared), and other vendors' policies/scores. |
| **Client Representative / Auditor** | Views client-facing SLA compliance dashboards, stage PASS/FAIL drill-throughs, documented pause/exemption audit trails, and policy revision evidence. | Read-only client/contract scope; zero access to internal-only targets or private FM buy-side vendor penalty terms. |

---

## 6. Core Domain Entities, Objects & Relationships (Reconciled Against Stage 2)

| Functional Entity | Stage 2 Table ID & Exact Name | Cols | Stage 3 `v1.6` RLS | Functional Role in Domain `3E` & Exact Schema Findings |
|---|---|---:|---|---|
| **SLA Policy Master** | `2C-T30 facilityflow.sla_policies` | 40 | `TPL-07` | Baseline policy table (`policy_code`, `name`, `service_category`, `priority`, `calendar_id`, `contract_id`, `coverage_scope_json`, `priority_matrix_json`, `response_target_minutes`, `workaround_target_minutes`, `restore_target_minutes`, `resolution_target_minutes`, `clock_start_event`, `pause_conditions_json`, `resolution_stop_event`, `escalation_rules_json`, `service_credit_rule_json`, `status`, `effective_from`, `effective_to`, `approval_state`, `legal_hold`). **Critical gaps audited:** (1) hardcoded 5-value `priority` CHECK instead of FK to configurable Priority register (`LEG-SLA-01`); (2) **no `party_scope`** separating Internal Team vs. External Vendor vs. Client policies (`LEG-SLA-03/04`); (3) stage columns named `workaround`/`restore` instead of `attend`/`contain` (`OD-15b`); (4) no normalized `precedence_rank` or immutable business `policy_revision` snapshot; (5) no explicit per-stage D/H/M breakdown or per-stage start/stop/pause config (`FD-DEC-019`/`020`). |
| **Immutable SLA Event Ledger** | `2C-T45 facilityflow.work_order_sla_events` | 19 | **`TPL-10`** | Append-only event log (`service_request_id` XOR `work_order_id`, `sla_policy_id`, `clock_type`, `event_type`, `occurred_at`, `target_due_at`, `elapsed_business_minutes`, `paused_business_minutes`, `pause_reason_code`, `escalation_level`, `notes`, `actor_user_id`, `executing_account_id`, `collaboration_grant_id`). **Gaps audited:** `clock_type` CHECK currently restricts to `'response'`, `'workaround'`, `'restore'`, `'resolution'` (missing `'attend'` and `'contain'` per `OD-15b`); lacks `sla_instance_id` / `policy_revision` for dual-SLA (`OD-15`) and versioned audit (`FD-DEC-019`). |
| **Operating & Holiday Calendars** | `2A-T26 facilityflow.availability_calendars` | 19 | `TPL-07` | Authoritative SLA calendar master (`calendar_code`, `name`, `timezone`, `working_hours`, `holiday_dates`, `exception_dates`, `sla_calendar_flag`, `revision`, `status`, `legal_hold`). Sufficient (`DB-0` / `DB-1` pinning `calendar_revision` on SLA evaluation snapshot). |
| **Work Order SLA Anchors** | `2C-T36 facilityflow.work_orders` | 86 | `TPL-07` | Currently holds ONLY `sla_policy_id`, `sla_response_due_at`, and `sla_due_at` — **missing** Attend expected due, Contain expected due, all 4 actual crossing timestamps, per-stage PASS/FAIL statuses, and dual internal+external policy bindings (`OD-15`, `OD-15b`, `FD-DEC-019`). |
| **Priority Levels Register *(Proposed `DB-2` Candidate)*** | *Not in Stage 2 baseline* (`priority_levels`) | — | *Proposed `TPL-07`* | Account-configurable priority register (`account_id`, `priority_code`, `name`, `description`, `severity_rank`, `color_token`, `icon_code`, `eligible_work_types`, `is_default`, `override_requires_approval`, `effective_from`, `effective_to`, `status`) replacing hardcoded 5-value CHECKs (`LEG-SLA-01`, `FD-DEC-019`). |
| **SLA Policy Versions, Conditions & 4-Stage Targets *(Proposed `DB-2` Candidates)*** | *Not in Stage 2 baseline* (`sla_policy_revisions`, `sla_policy_conditions`, `sla_policy_stage_targets`) | — | *Proposed `TPL-07` / `TPL-10`* | Normalizes: immutable published policy revisions; typed multi-condition match selectors (`party_scope`, `priority_level_id`, `work_type`, `service_category`, `site_id`, `asset_criticality`, `contract_id`, `team_id`, `vendor_organisation_id`, `precedence_rank`); and 4-stage targets (`stage_code` IN `'response'`, `'attend'`, `'contain'`, `'resolution'`, `is_applicable`, `target_days`, `target_hours`, `target_minutes`, `normalized_target_minutes`, `start_event`, `stop_event`, `pause_reasons_json`). |
| **Per-WO SLA Instances & Stage Results *(Proposed `DB-2` Candidates)*** | *Not in Stage 2 baseline* (`work_order_sla_instances`, `work_order_sla_stage_results`) | — | *Proposed `TPL-07`* | Stores 1..N active/historical SLA bindings per WO (`party_scope`: internal vs. external vendor vs. client under `OD-15`, pinned `sla_policy_id` + `policy_revision` + `calendar_revision`, `is_current`) and 4 independent stage rows per instance (`stage_code`, `expected_due_at`, `actual_crossed_at`, `stage_state`, `outcome` [`PASS`/`FAIL`/`PENDING`/`EXEMPT`/`NA`], `elapsed_business_minutes`, `paused_business_minutes`, `breach_minutes`, `evidence_ref`, `exemption_reason`). |

---

## 7. End-to-End Workflows & State Transitions

### 7.1 Four Independent SLA Stage Definitions & Clock Semantics

| Stage # | Stage Name | Business Meaning | Candidate Start Event(s) *(Policy-Configurable)* | Candidate Stop / Crossing Event(s) & Authoritative Evidence | Stage 2 `2C-T30` Reconciliation (`OD-15b`) |
|---:|---|---|---|---|---|
| **1** | **Response** | Initial acknowledgement & operational response commitment | WO Created / Submitted / Triaged / Dispatched *(per policy)* | First authorized acknowledgement / triage acceptance / dispatch acceptance (`2C-T38.accepted_at` or explicit Response event with actor + timestamp). | Directly maps to `response_target_minutes` (`clock_type = 'response'`). |
| **2** | **Attend** | Physical or remote technical attendance / arrival at service location | WO Created / Submitted / Dispatched / Response Met *(independent per policy)* | Technician check-in / arrival at site/location (`2C-T36.actual_start` or mobile check-in/QR arrival scan with actor + timestamp). | **Gap (`OD-15b`):** Stage 2 `2C-T30` has `workaround_target_minutes` instead of `attend_target_minutes` — requires explicit BCR alignment (`FD-DEC-019`). |
| **3** | **Contain** | Hazard/risk made safe, leak/outage isolated, or temporary mitigation/stabilization achieved | WO Created / Submitted / Dispatched / Attend Met *(independent per policy)* | Technician records "Contained / Made Safe" milestone with mandatory containment note and/or evidence photo (`2D-T64`), or automatically met on `Resolution` if resolved directly without separate make-safe step. | **Gap (`OD-15b`):** Stage 2 `2C-T30` has `restore_target_minutes` / `workaround_target_minutes` instead of explicit `contain_target_minutes` — requires explicit BCR alignment (`FD-DEC-019`). |
| **4** | **Resolution** | Permanent technical fix completed to defined completion standard | WO Created / Submitted / Dispatched *(per policy)* | WO reaches policy's configured `resolution_stop_event` (`completed`, `technically_complete`, `verified`, `customer_accepted`, or `closed`) with required tasks/photos satisfied. | Directly maps to `resolution_target_minutes` (`clock_type = 'resolution'`). |

*Crucial Rule (`Prompt §5.3`):* Each stage has its own independent start/stop rules, target D/H/M duration, state machine (`not_started → running ↔ paused → met [PASS] | breached [FAIL] | exempt | cancelled`), expected deadline, actual timestamp, and PASS/FAIL outcome. **A Response PASS never forces Attend/Contain/Resolution to PASS, and a Response FAIL never hides or cancels Attend/Contain/Resolution evaluation.**

### 7.2 Policy Resolution & Runtime Evaluation Workflow

1. **Priority Configuration & Policy Publishing:** Admin defines Priority Levels (`priority_levels`) → SLA Manager creates Internal Team and/or External Vendor SLA Policies referencing active Priority Levels, `party_scope`, multi-condition selectors, `2A-T26` calendar, and 4-stage D/H/M targets → Server runs **Publish Overlap Check** (rejects conflicting equal-precedence policies) → Approver (`<> author` under `2F-T19` SoD) approves → Immutable `policy_revision` published.
2. **WO Priority Selection → Automatic 4-Stage Calculation (`LEG-SLA-02`, `12`, `13`):** User or rule assigns Priority Level on `3C` WO (or `3Q` SR) → `3E` evaluates active published policies for each applicable `party_scope` (`OD-15`: Internal Team policy AND/OR External Vendor policy) matching WO context → Selects single highest-precedence winning policy per scope (or flags explicit `NO_MATCHING_SLA_POLICY` fallback warning — never silently picks a random policy) → Computes `expected_due_at` for Response, Attend, Contain, and Resolution using `2A-T26` calendar + IANA timezone → Creates `work_order_sla_instances` + 4 `work_order_sla_stage_results` + appends `clock_started` rows to `2C-T45` → Projects deadlines onto WO header (`2C-T36` summary + full 4-stage panel).
3. **Runtime Monitoring, Pauses & Escalations:** Background breach-sweep worker evaluates running clocks against `expected_due_at`; fires pre-breach warnings (`escalation_rules_json`, e.g., 75% / 90% elapsed) and immediately marks any incomplete stage past `expected_due_at` as **`breached` (`FAIL`)** (`LEG-SLA-17`) while keeping the clock recording exact `breach_minutes` until actual completion or cancellation.
4. **Stage Crossing & Actual-vs-Expected Comparison (`LEG-SLA-14..16`):** When `3C` emits a stage crossing timestamp (`actual_crossed_at`), `3E` compares `actual_crossed_at <= expected_due_at` (adjusted for approved cumulative `paused_business_minutes` under `FD-DEC-021`) → Records `met` (**`PASS`**) or `breached` (**`FAIL`**) independently for that stage and appends immutable `clock_stopped_met` or `clock_stopped_breached` row to `2C-T45`.

---

## 8. Business Rules, Calculations, Validation & Invariants

| Rule ID | Business Rule & Enforcement Layer |
|---|---|
| `BR-3E-01` | **Zero Hardcoded Priority Values (`LEG-SLA-01`):** No UI, API, or engine rule may hardcode priority names, counts, colours, or fixed durations; all lookups resolve dynamically from the account's active `priority_levels` register (`FD-DEC-019`). Colour/icon tokens are purely visual UX metadata and never drive severity ordering (`severity_rank` drives ordering). |
| `BR-3E-02` | **Strict Separation of Internal vs. External Vendor SLA Populations (`LEG-SLA-03`, `04`):** Every SLA policy must declare `party_scope` (`internal_team`, `external_vendor`, or `client_commitment`). Assigning an external vendor to a WO must never silently overwrite or erase an existing internal/client SLA snapshot (`OD-15`, `FD-DEC-020`). |
| `BR-3E-03` | **Deterministic Policy Precedence & Publish-Time Ambiguity Rejection (`LEG-SLA-06`):** Multi-condition matchers use deterministic specificity ranking + explicit `precedence_rank`. Attempting to publish two overlapping active policies for the same `(account_id, party_scope, effective_window)` with equal precedence and intersecting condition sets is rejected server-side (`AMBIGUOUS_SLA_POLICY_OVERLAP`). |
| `BR-3E-04` | **Days / Hours / Minutes Validation (`LEG-SLA-11`):** For every applicable stage (`is_applicable = true`), `days >= 0`, `0 <= hours <= 23`, `0 <= minutes <= 59`, and total duration `> 0`. Blank/disabled stages must be explicitly marked `is_applicable = false` (`outcome = 'NA'`), never silently treated as `0` minutes or `PASS`. Configurable monotonic warning/check ensures `Resolution >= Contain >= Attend >= Response` where all four share the same start anchor. |
| `BR-3E-05` | **Business-Hours & IANA Timezone Arithmetic (`2A-T26`):** When `calendar_id IS NULL` (24×7 UTC), deadline = `start_at + total_minutes`; when bound to `2A-T26 availability_calendars` (`sla_calendar_flag = true`), clock advances **only** during active `working_hours` windows in the calendar's explicit IANA `timezone`, skipping weekends, `holiday_dates`, and closed `exception_dates`, handling midnight rollovers and DST transitions deterministically (`FD-DEC-021`). Creation outside business hours starts the working-hours clock at the next business-hour opening instant. |
| `BR-3E-06` | **Independent Four-Stage PASS/FAIL & Overdue Incomplete Rule (`LEG-SLA-15..17`):** Each stage evaluates independently: `PASS` iff `actual_crossed_at IS NOT NULL AND actual_crossed_at <= current_expected_due_at`; `FAIL` iff `(actual_crossed_at IS NOT NULL AND actual_crossed_at > current_expected_due_at)` OR `(actual_crossed_at IS NULL AND stage_state = 'running' AND now() > current_expected_due_at)`. A paused or pending unresolved clock is **never** reported as `PASS`. Overall WO SLA summary explicitly distinguishes `All Applicable Stages Met`, `Partial Breach (N of M Failed)`, `In Progress — At Risk`, and `All Failed`. |
| `BR-3E-07` | **No Silent Retroactive Alteration (`LEG-SLA-18`):** Publishing `policy_revision = N+1` of an SLA Policy applies strictly to newly evaluated WOs (unless an authorized prospective recalculation is explicitly triggered with audit trail). Already-crossed stages (`met`/`breached`) remain permanently frozen across later priority changes, vendor transfers, policy edits, or WO reopens. |
| `BR-3E-08` | **No Invented Hold-Pause or Penalty Rules (`FD-DEC-021`):** Whether a hold reason (`awaiting_parts`, `awaiting_access`, `awaiting_client`, `awaiting_permit`, `force_majeure`, `vendor_dependency`) pauses `Response`, `Attend`, `Contain`, and/or `Resolution` is configured explicitly per policy/stage — never assumed globally. |

---

## 9. Exceptions, Edge Cases, Failure Recovery & Idempotency

| Exception / Edge Case | Required System Behaviour |
|---|---|
| **Priority Changed While Clocks Are Running (`FD-DEC-021`)** | Already-completed stages (`met`/`breached`) stay **strictly frozen** (`LEG-SLA-18`). Running/not-started stages follow the explicitly configured policy under `FD-DEC-021`: (A) preserve original snapshot + append new superseded instance, (B) recalculate remaining open deadlines from original start with `target_recalculated` event in `2C-T45` + mandatory `change_reason`, or (C) require approval before downgrading priority. |
| **WO Transferred Between Internal Team & External Vendor (`OD-15`, `FD-DEC-020`)** | Under Dual-SLA (`OD-15` Option A), the internal/client SLA continues uninterrupted while a new independent `external_vendor` SLA instance starts on vendor dispatch/acceptance; under Single-Active-SLA (`OD-15` Option B), prior internal instance is frozen as `superseded` (preserving crossed stage outcomes) and vendor SLA instance activates prospectively with full `2C-T45` audit. |
| **WO Reopened After Resolution (`FD-DEC-021`)** | Original Resolution stage outcome (`PASS`/`FAIL`) is **never overwritten** (`LEG-SLA-18`). Controlled reopen follows `FD-DEC-021` option: (A) resume remaining budget on a tracked reopen cycle, (B) start a fresh linked `reopen_cycle_no = 2` SLA instance, or (C) track reopen under a dedicated rework SLA policy. |
| **Stage Completion Entered Late or Corrected (`FD-DEC-021`)** | If a technician records arrival/containment late (e.g., offline mobile sync `3G` or supervisor correction), system records both `client_event_at` / `corrected_actual_at` AND `server_recorded_at`, requires supervisor permission + mandatory `reason` for manual corrections, appends an auditable correction event in `2C-T45` / `2D-T45`, and never deletes the original event row. |
| **No Matching SLA Policy Found** | If a WO's priority + conditions match `0` active policies, system applies the account's explicit default fallback policy (if configured) OR flags `sla_status = 'unmatched_policy'` with an immediate SLA Manager alert — never silently pretending the WO is SLA-compliant. |
| **Calendar Revision Edited Mid-Clock** | Editing `2A-T26 availability_calendars` (e.g., adding a newly proclaimed public holiday) increments `2A-T26.revision`; in-flight SLA instances retain their pinned `calendar_revision` unless an admin executes an audited recalculation batch (`target_recalculated` events logged). |
| **Breach-Sweep Worker Delay / Outage** | Overdue evaluation computes exact breach timestamp deterministically from `expected_due_at` (not worker wake-up time), ensuring accurate `breach_minutes` and idempotent `breached` event insertion (`unique(sla_instance_id, stage_code, 'breached')`) on retry/recovery. |
| **Concurrent Stage Crossing & Priority Edit** | Optimistic locking (`version`) + serialized per-WO SLA evaluation lock prevents race conditions where a priority change and completion event arrive simultaneously. |

---

## 10. Screens, Views, Navigation & Cross-Module Entry/Exit Points

### 10.1 Registered Application Routes (`src/config/routes.ts` — Verified)

| Blueprint Page | Registered Route Pattern(s) | Functional Purpose in Domain `3E` | Runtime Status |
|---|---|---|---|
| `4.5.13` | `/app/admin/slas` | **Priority Levels & SLA Policies Administration Studio:** Dedicated tabs for (1) **Priority Levels Master Register (`LEG-SLA-01`)**, (2) **Internal Team SLA Policies (`LEG-SLA-03`)**, (3) **External Vendor/Contractor SLA Policies (`LEG-SLA-04`)**, (4) **Client Commitment Policies**, (5) **Multi-Condition Policy Simulator / Conflict Tester**, and (6) **Policy Revision & Approval History**. | `Not Verified` *(placeholder)* |
| `4.5.7` *(Embedded in `3C`)* | `/app/work-orders/:workOrderId` | **Work Order 4-Stage SLA Panel (`LEG-SLA-13`, `16`):** Displays active policy name/revision, party scope badge(s), and 4 independent stage cards (**Response**, **Attend**, **Contain**, **Resolution**) showing Expected Deadline, Actual Timestamp, Elapsed/Paused Business Time, Remaining/Overdue Countdown, and `PASS` / `FAIL` / `PAUSED` / `RUNNING` badge. | `Not Verified` *(placeholder)* |
| `4.13.1` / `4.13.2` *(M13)* | `/app/reports` · `/app/analytics/builder` | **4-Stage SLA Compliance & Contract Performance Dashboards:** Stage-by-stage compliance rates, vendor scorecard, ageing/breach trends, and clickable drill-through via `RecordLink` to supporting `/app/work-orders/:workOrderId` records (`LEG-PLT-06`). | `Not Verified` *(placeholder)* |

*Unregistered Future Route Candidate (Workstream 4 Evaluation Only — NOT currently in `src/config/routes.ts`):* `/app/admin/priorities` (optional standalone route if Priority Levels Register is split out of `/app/admin/slas` tabs in Workstream 4; zero Module 15).

---

## 11. Field-Level Functional Data Dictionary

| Field Group | Logical Field(s) | Exact Stage 2 Mapping | Requiredness & Validation | Visibility / Security |
|---|---|---|---|---|
| **Priority Level Register (`LEG-SLA-01`)** | Priority Code, Name, Description, Severity Rank, Visual Colour/Icon, Eligible WO Types, Default Flag, Effective Dates, Status | *Proposed `DB-2` `priority_levels` (`FD-DEC-019`)* *(currently hardcoded CHECK in `2C-T30.priority`, `2C-T36.priority`, `2C-T33.priority`)* | `priority_code` unique per `account_id`; `severity_rank > 0`; max 1 default per `(account_id, scope)`. | Read: all authenticated account users; Write: SLA/Account Admin (`TPL-07`). |
| **SLA Policy Identity & Scope (`LEG-SLA-03..06`)** | Policy Code, Name, Revision, Party Scope (`internal_team`/`external_vendor`/`client_commitment`), Priority Level FK, Precedence Rank, Conditions, Calendar FK, Contract FK, Effective Dates, Approval State | `2C-T30.policy_code`, `name`, `service_category`, `priority`, `calendar_id` → `2A-T26`, `contract_id` → `2A-T29`, `coverage_scope_json`, `effective_from`, `effective_to`, `approval_state`, `status` *(+ proposed `party_scope`, `priority_level_id`, `precedence_rank`, `sla_policy_revisions`, `sla_policy_conditions`)* | `policy_code` unique per `account_id`; overlap validation mandatory at publish (`BR-3E-03`). | `TPL-07`; external vendors read only policies explicitly scoped to their vendor/contract. |
| **Four-Stage Targets (`LEG-SLA-07..11`)** | Stage Code (`response`/`attend`/`contain`/`resolution`), Applicable Flag, Target Days/Hours/Minutes, Normalized Target Minutes, Start Event, Stop Event, Pause Reasons, Escalation Tiers | `2C-T30.response_target_minutes`, `workaround_target_minutes`, `restore_target_minutes`, `resolution_target_minutes`, `clock_start_event`, `pause_conditions_json`, `resolution_stop_event`, `escalation_rules_json` *(+ proposed `sla_policy_stage_targets` reconciling `OD-15b`)* | Valid D/H/M (`BR-3E-04`); `>= 1` applicable stage per active policy. | `TPL-07`; `service_credit_rule_json` protected via `2F-T17` FLS (commercial/finance roles only). |
| **Per-WO Calculated Deadlines & Outcomes (`LEG-SLA-12..18`)** | SLA Instance ID, Policy ID & Revision Snapshot, Calendar Revision, Party Scope, Per-Stage Expected Due At, Actual Crossed At, Elapsed/Paused Business Minutes, Stage State, PASS/FAIL Outcome, Breach Minutes, Exemption Reason | `2C-T36.sla_policy_id`, `sla_response_due_at`, `sla_due_at`; `2C-T45 work_order_sla_events` (`TPL-10`) *(+ proposed `work_order_sla_instances` & `work_order_sla_stage_results` `FD-DEC-019`)* | `expected_due_at` auto-calculated UTC; `PASS`/`FAIL` system-computed only (never manual free-text). | `TPL-07` (`2C-T45`: **`TPL-10` append-only**); client/vendor scoping enforces party isolation. |

---

## 12. Search, Filtering, Saved Views, Sorting & Bulk Actions

- **SLA Administration Filtering:** Filter policies by Party Scope (`Internal Team`, `External Vendor`, `Client`), Priority Level, Status (`draft`/`active`/`inactive`/`archived`), Approval State, Site, Service Category, Contract, Vendor Organisation, and Effective Date.
- **Policy Simulation Tool:** Interactive "Test Policy Resolution" drawer allowing SLA Managers to enter sample WO attributes (WO Type, Site, Category, Priority, Asset Criticality, Performing Team/Vendor, Created Date/Time) and preview the exact winning policy, precedence trace, and calculated 4-stage deadlines before publishing.
- **Work Order SLA Filters (`3C` Integration):** Filter WO Register & Dashboards by individual stage status (e.g., `Attend Breached`, `Contain At Risk < 30m`, `Resolution Overdue`, `All 4 Stages Passed`, `Paused — Awaiting Parts`, `External Vendor Breached`).

---

## 13. Mobile & Field-User Behaviour (`LEG-PLT-03`, `OD-17`)

- **Countdown Visibility on Technician Workbench (`3G`):** Displays concise next-active-stage target countdown (e.g., `Attend Due: 14:15` or `Contain Due: 16:00`) in site/user local timezone without cluttering mobile screens.
- **Authoritative Stage-Crossing Capture:** Mobile check-in / QR arrival (`Attend`), make-safe confirmation (`Contain`), and job completion (`Resolution`) capture both UTC device timestamp (`client_captured_at`) and server receipt timestamp (`synced_at`) so offline execution (`OD-17`) preserves fair, auditable SLA timestamp provenance subject to anti-tampering drift bounds (`FD-DEC-021`).

---

## 14. Integration, Import/Export, External Service & Portability Boundaries

- **External Contract & ITSM Sync (`OD-07`):** Expose read-only SLA compliance & breach webhooks/REST feeds for enterprise BI, client reporting portals, and vendor contract governance; inbound ITSM priority codes map via explicit account lookup tables (never unvalidated strings).
- **Reporting Exports (`LEG-PLT-06`):** Scheduled and on-demand SLA compliance packs (CSV/XLSX/PDF) include pinned `policy_code`, `policy_revision`, `calendar_code`, pause exclusions, and per-stage `PASS`/`FAIL` columns for contract auditability, strictly respecting RLS and commercial FLS.
- **Three-Deployment-Model Portability:** All business-calendar arithmetic (`2A-T26`), IANA timezone evaluation, and breach-sweep scheduling run using standard PostgreSQL + portable worker queues (`2F-T34`) across Shared Cloud, Dedicated Cloud, and Customer On-Premise.

---

## 15. Notifications, Reminders, Escalations & Audit Events

| Event Trigger | Recipients | Channel(s) (`2C-T08`) | Mandatory Audit Record |
|---|---|---|---|
| **Priority Level or SLA Policy Created / Revised / Published / Deactivated** | SLA Manager, Contract Approver, Account Admin | In-App, Email | `2D-T45` (`before_json`/`after_json`, `change_reason`) |
| **Pre-Breach Warning Threshold Hit (per stage, e.g. 75% / 90%)** | Assigned Technician/Vendor, Dispatcher, Supervisor (`escalation_rules_json`) | Push, In-App, Email | `2C-T45` (`warning_threshold`, `escalation_level`) |
| **Stage Breached (Incomplete Overdue or Crossed Late)** | Supervisor, SLA Manager, Escalation Chain, Vendor Manager (if external policy) | High-Priority Push, In-App, Email | `2C-T45` (`breached` / `clock_stopped_breached`, `TPL-10`) |
| **SLA Clock Paused / Resumed** | Dispatcher, Supervisor, Requester (if client-hold pause) | In-App, Portal | `2C-T45` (`clock_paused` / `clock_resumed`, `pause_reason_code`) |
| **Priority Overridden / SLA Recalculated / Stage Exempted or Corrected** | SLA Manager, Supervisor, Auditor | In-App, Email | `2C-T45` (`target_recalculated`), `2D-T45` (`reason`, actor, old/new values) |

---

## 16. Security, Tenant Isolation, RBAC, FLS, SoD & Stage 3 `v1.6` RLS Implications

*Reference: Stage 3 Security Architecture & RLS Policy Matrix (`v1.6` — Draft for Technical Review, Not Yet Approved; zero live RLS verification performed).*

1. **Tenant & Contract Scoping (`TPL-07`):** `2C-T30 sla_policies`, `2A-T26 availability_calendars`, and proposed `priority_levels` / `sla_policy_*` / `work_order_sla_*` tables enforce strict `account_id = verified_account_id` isolation plus contract/site visibility scope.
2. **Append-Only SLA Ledger (`TPL-10`):** `2C-T45 work_order_sla_events` (and proposed `sla_policy_revisions`) enforce `INSERT`/`SELECT` only — **zero `UPDATE` or `DELETE`** even by Account Administrators, guaranteeing tamper-evident contract performance evidence.
3. **Commercial & Abatement FLS (`2F-T17`):** `2C-T30.service_credit_rule_json` and contractual penalty/abatement metrics are restricted via `2F-T17` FLS to Commercial/Contract/Finance roles; technicians and dispatchers see operational deadlines and PASS/FAIL badges only.
4. **Party-Scope Isolation (Internal vs. Vendor vs. Client):** External Vendor users (`/portal/vendor/work-orders` or federated `collaboration_grant_id`) see ONLY `party_scope = 'external_vendor'` SLA targets and outcomes tied to their `vendor_organisation_id`/`contract_id`; internal FM targets and client-facing abatement terms remain completely invisible.
5. **Maker-Checker Segregation of Duties (`2F-T19`):** Enforced server-side on: (a) SLA Policy publishing (`author <> approver` via `approval_state`); (b) SLA breach exemption / waiver approval; (c) manual late stage-timestamp correction; and (d) privileged priority downgrade where configured by `3M` Governance Matrix.
6. **Stage 3 Security Deltas Logged for Workstream 6 Review:** Assign `TPL-07` RLS on proposed `priority_levels`, `sla_policy_conditions`, `sla_policy_stage_targets`, `work_order_sla_instances`, `work_order_sla_stage_results`; assign `TPL-10` append-only RLS on proposed `sla_policy_revisions`; enforce party-scope predicate separating vendor vs. client vs. internal SLA views across UI, API, and reporting exports.

---

## 17. No-Code Capability Boundaries (Locked 10 Mandatory + 2 Supporting)

| # | Mandatory No-Code Capability | Domain `3E` Usage (Tenant-Configurable) | Hard Platform Boundaries (Non-Overridable) |
|---:|---|---|---|
| 1 | **Visual Form Builder (`2F-T22`)** | Configures SLA exemption request forms, priority override justification forms, and custom policy metadata fields. | Cannot remove mandatory D/H/M validation, `party_scope`, or audit `change_reason`. |
| 2 | **Page & Layout Builder (`2F-T23`)** | Configures 4-stage SLA cards on WO Detail, SLA Policy Admin screens, and vendor SLA views. | Cannot render `service_credit_rule_json` or non-permitted party-scope policies to unauthorized roles. |
| 3 | **Workflow Designer (`2D-T48..T53`)** | Configures SLA Policy publishing approvals, priority override approvals, and SLA exemption sign-offs. | Cannot bypass `2F-T19` SoD or allow self-approval of breach waivers. |
| 4 | **Business Rules Engine (`2F-T29`)** | Configures Impact × Urgency × Asset Criticality priority derivation rules and default priority fallback rules. | Cannot alter deterministic calendar/DST math, mutate frozen historical PASS/FAIL outcomes, or suppress overdue breach marking. |
| 5 | **Automation Builder (`2F-T30`)** | Automates pre-breach warnings, escalation routing, vendor breach notifications, and weekly SLA digest dispatch. | Executes inside `account_id` boundary via `2F-T34`; does not replace core deterministic 4-stage clock evaluation. |
| 6 | **Custom Module / Entity Builder (`2F-T25..T28` + `2D-T56..T57`)** | Adds tenant custom attributes to SLA Policies (e.g., contract schedule clause ref, KPI weight). | Zero tenant DDL; cannot replace `2C-T30`/`2C-T45` or proposed normalized 4-stage SLA tables. |
| 7 | **Report & Dashboard Designer (`2D-T42..T44`, `2C-T02..T05`)** | Builds 4-stage compliance dashboards (Response/Attend/Contain/Resolution %), mean/median times, repeat-breach heatmaps, and vendor contract scorecards (`LEG-PLT-06`). | Reads strictly through RLS + party-scope filters; preserves pinned policy revision & exclusions for auditability. |
| 8 | **Permissions Configuration (`2F-T14..T19`)** | Governs who can manage Priorities, publish SLA Policies, override WO priority, or approve exemptions/corrections. | Cannot weaken `TPL-10` append-only immutability on `2C-T45` or cross-account isolation. |
| 9 | **Configuration Publishing (`2F-T02..T10`)** | Publishes Priority/SLA rule sets and escalations through Draft → Validate → Publish Change Sets. | Config rollback restores future rule/policy metadata only — **never** alters historical `2C-T45` events or past PASS/FAIL results. |
| 10 | **Multi-Tenant Configuration (`2A-T02`, `2F-T01`)** | Isolates Priority Levels, SLA policies, calendars, default timezones, and hold-pause rules per `account_id`. | Strict tenant isolation across Shared Cloud, Dedicated Cloud, and Customer On-Premise. |

*Two Supporting Builders (Outside Locked 10):* **Notification/Template Builder** (stage warning/breach email & push templates) and **Integration/Connector Builder** (webhook/API feed of SLA breach events to external client/vendor systems).

---

## 18. Stage 2 Database Reconciliation & Provisional Database Impact (`DB-0`–`DB-4`)

*Audit Scope: Verified directly against approved `Package 2C` (`2C-T30`, `2C-T36`, `2C-T45`), `Package 2A` (`2A-T26`, `2A-T29`), and `Package 2F` (`2F-T14..T34`). All `DB-2` items are **proposals only** for Workstream 5 formal change control; zero Stage 2 edits or SQL/DDL executed.*

| `LEG-*` ID(s) | Existing Stage 2 Table(s) & Verified Columns | Classification | Detailed Reconciliation & Provisional Impact |
|---|---|---|---|
| `LEG-SLA-01`, `LEG-SLA-02`, `LEG-SLA-05` | `2C-T30.priority`, `2C-T36.priority`, `2C-T33.priority` *(hardcoded 5-value CHECK)* | **`DB-2` Candidate** | Stage 2 lacks a dedicated configurable Priority register (`2C-T01 operational_core_lookups` lacks severity rank, visual badge, WO-type eligibility, default flag, override approval flag). **Proposed (`FD-DEC-019`):** `priority_levels` master table + nullable `priority_level_id` FKs on `2C-T30`, `2C-T36`, `2C-T33`. |
| `LEG-SLA-03`, `LEG-SLA-04`, `LEG-SLA-06` | `2C-T30 sla_policies` (`service_category`, `contract_id`, `coverage_scope_json`) | **`DB-2` Candidate** | `2C-T30` lacks `party_scope` (`internal_team`/`external_vendor`/`client_commitment`), `vendor_organisation_id`/`assigned_team_id` matchers, `precedence_rank`, immutable `sla_policy_revisions`, and normalized `sla_policy_conditions` for publish-time overlap detection (`OD-15`, `FD-DEC-020`). |
| `LEG-SLA-07..11` | `2C-T30` (`response_target_minutes`, `workaround_target_minutes`, `restore_target_minutes`, `resolution_target_minutes`); `2A-T26 availability_calendars` | **`DB-2` Candidate** | Stage 2 uses `workaround`/`restore` instead of `Attend`/`Contain` (`OD-15b`) and lacks per-stage D/H/M fields, per-stage start/stop events, and per-stage pause rules. **Proposed (`FD-DEC-019`):** `sla_policy_stage_targets` (`stage_code` IN `'response'`, `'attend'`, `'contain'`, `'resolution'`, `target_days`, `target_hours`, `target_minutes`, `normalized_target_minutes`, `start_event`, `stop_event`, `pause_reasons_json`). |
| `LEG-SLA-12..18` | `2C-T36` (`sla_policy_id`, `sla_response_due_at`, `sla_due_at` — only 2 deadlines); `2C-T45 work_order_sla_events` (`clock_type`: `response`/`workaround`/`restore`/`resolution`, `TPL-10`) | **`DB-2` Candidate** | `2C-T36` lacks Attend/Contain expected deadlines, actual crossing timestamps, per-stage PASS/FAIL, and dual internal+external SLA support (`OD-15`). `2C-T45` lacks `'attend'`/`'contain'` in `clock_type` CHECK and needs `sla_instance_id`/`policy_revision`. **Proposed (`FD-DEC-019`):** `work_order_sla_instances` + `work_order_sla_stage_results` + controlled `2C-T45.clock_type` BCR alignment. |

---

## 19. Cross-Domain Dependencies & Interface Contracts

*Full structured contracts are maintained in `FacilityFlow_Workstream3_Domain_Dependencies_and_Interfaces.md` (`v1.2`, Section `§4.5`, IDs `IF-3E-01`–`IF-3E-05`). Summary:*

- **`IF-3E-01` (`3E ↔ 3C` Work Orders):** `3C` supplies WO classification, priority, site, asset criticality, assignment/vendor, contract, and lifecycle crossing/hold/reopen events; `3E` returns resolved policy revision(s), 4 expected deadlines, live stage states, and independent PASS/FAIL outcomes.
- **`IF-3E-02` (`3E ↔ 3D` PPM):** Supports optional preventive SLA policy attachment (`2C-T48.sla_policy_id`, `2C-T49.priority_override`) on generated PPM WOs without conflating statutory `window_latest_at` (`3D`) with reactive 4-stage clocks (`3E`).
- **`IF-3E-03` (`3E ↔ 3Q` Customer Service Requests):** Shared priority & SLA resolution engine serving `2C-T33 service_requests` (`LEG-CS-05`) and preserving end-to-end SLA continuity or handoff when a Service Request converts to a `3C` WO (`2C-T36.request_id`).
- **`IF-3E-04` (`3E ↔ 3J` / `2A` Contracts, Teams, Vendors & Calendars):** Consumes `2A-T26 availability_calendars`, `2A-T29 contracts`, internal `teams`, and `vendor_organisation_id` without duplicating master records.
- **`IF-3E-05` (`3E ↔ 3K` Reporting & `3M` Governance):** Supplies immutable 4-stage SLA performance datasets to M13 dashboards (`LEG-PLT-06`) and consumes `3M` approval/SoD authority for policy publishing, priority overrides, and breach exemptions.

---

## 20. Data Migration, Bulk Import & Operational Readiness Requirements

1. **Pre-Go-Live Readiness:** Every account must publish its Priority Levels register, `2A-T26` business/holiday calendars (with explicit IANA timezones), and validated non-overlapping Internal and External SLA Policies before activating live reactive intake (`3C`/`3Q`).
2. **Historical SLA Migration (`3L`):** Imported closed legacy WOs carry historical stage deadlines and PASS/FAIL outcomes read-only into `work_order_sla_stage_results` (tagged `source_system`) without re-running live breach calculations or firing legacy breach alerts.

---

## 21. Performance, Scale & Operational Constraints

- **Policy Resolution Latency:** Priority-to-SLA resolution and 4-stage calendar calculation execute synchronously within `< 100 ms` p95 during WO creation/priority update using indexed policy conditions and cached `2A-T26` calendar schedules.
- **Breach-Sweep Throughput:** Indexed queries on `work_order_sla_stage_results (account_id, stage_state, expected_due_at) WHERE stage_state = 'running'` ensure sub-second overdue detection across `>= 50,000` concurrent running stage clocks.
- **Analytics Scale:** Pre-aggregated/indexed stage outcome tables support 4-stage compliance reporting across `>= 500,000` historical WOs without scanning raw `2C-T45` event logs.

---

## 22. Acceptance Criteria & Scenario Traceability

All `20` Domain `3E` acceptance scenarios (`AT-3E-01`–`AT-3E-20`) are defined in full single-line Given/When/Then format in `docs/requirements/FacilityFlow_Expanded_Operations_Acceptance_Catalogue.md` (`v1.2`), covering all `9` mandatory classes. Runtime execution status: **`0 / 20` Executed — `Not Verified`**.

| Scenario ID | Linked `LEG-*` & `FD-3E-*` | Mandatory Category | Key Verification Focus | Status |
|---|---|---|---|---|
| `AT-3E-01` | `LEG-SLA-01`, `FD-3E-01` | Positive Flow | Create, rank, activate, and deactivate account-configurable Priority Levels without hardcoded names/colours/durations (`FD-DEC-019`). | `Not Verified` |
| `AT-3E-02` | `LEG-SLA-03..06`, `FD-3E-03`, `FD-3E-04` | Positive Flow | Author separate Internal Team and External Vendor SLA policies with Priority association and multi-condition selectors (`OD-15`, `FD-DEC-020`). | `Not Verified` |
| `AT-3E-03` | `LEG-SLA-06`, `LEG-SLA-11`, `FD-3E-04`, `FD-3E-06` | Negative / Validation | Reject overlapping ambiguous active SLA policies at publish (`BR-3E-03`) and reject zero/negative/invalid D/H/M durations (`BR-3E-04`). | `Not Verified` |
| `AT-3E-04` | `LEG-SLA-07..11`, `FD-3E-05`, `FD-3E-06` | Positive Flow | Configure independent **Response**, **Attend**, **Contain**, and **Resolution** breach targets using Days, Hours, and Minutes (`OD-15b`). | `Not Verified` |
| `AT-3E-05` | `LEG-SLA-02`, `LEG-SLA-12`, `LEG-SLA-13`, `FD-3E-02`, `FD-3E-08` | Positive Flow | Selecting/assigning Priority on WO resolves winning policy revision and auto-calculates + stores/displays all 4 expected deadlines. | `Not Verified` |
| `AT-3E-06` | `LEG-SLA-14..16`, `FD-3E-09`, `FD-3E-10` | Positive Flow | Record actual crossing timestamps for Response, Attend, Contain, and Resolution, comparing each against expected deadline for PASS/FAIL. | `Not Verified` |
| `AT-3E-07` | `LEG-SLA-15`, `LEG-SLA-16`, `FD-3E-10` | Positive Flow | Prove stage independence: Response `PASS` + Attend `FAIL` + Contain `PASS` + Resolution `FAIL` each record accurately without masking one another. | `Not Verified` |
| `AT-3E-08` | `LEG-SLA-17`, `FD-3E-10` | Positive Flow | Incomplete running stage passing `expected_due_at` automatically flips to `breached` (`FAIL`), appends `2C-T45` breach event, and fires escalation. | `Not Verified` |
| `AT-3E-09` | `LEG-SLA-11`, `LEG-SLA-12`, `FD-3E-07` | Boundary / Scale | Working-hours calendar (`2A-T26`), weekends, public holidays, after-hours midnight creation, and DST transition produce exact deterministic deadlines (`FD-DEC-021`). | `Not Verified` |
| `AT-3E-10` | `LEG-SLA-14`, `LEG-SLA-15`, `FD-3E-09` | Positive Flow | Hold reasons (`awaiting_parts`, `awaiting_access`, `awaiting_client`, `awaiting_permit`) pause/resume only stages configured under `FD-DEC-021`, extending due dates cleanly. | `Not Verified` |
| `AT-3E-11` | `LEG-SLA-18`, `FD-3E-11` | Audit & Immutability | Editing an SLA policy (Rev 2) or changing WO priority mid-flight preserves frozen historical stages, original policy revision, and immutable `2C-T45` ledger (`FD-DEC-021`). | `Not Verified` |
| `AT-3E-12` | `LEG-SLA-03`, `LEG-SLA-04`, `LEG-SLA-18`, `FD-3E-03`, `FD-3E-11` | Data Integrity / Cross-Domain Sync | Dual internal+external SLA coexistence and Internal↔Vendor WO transfer execute deterministically per approved `OD-15` / `FD-DEC-020` option. | `Not Verified` |
| `AT-3E-13` | `LEG-SLA-14`, `LEG-SLA-18`, `FD-3E-09`, `FD-3E-11` | Audit & Immutability | Reopened WO and authorized late stage-timestamp correction behave deterministically per `FD-DEC-021` while preserving original `2C-T45` rows untouched (`TPL-10`). | `Not Verified` |
| `AT-3E-14` | `LEG-SLA-01`, `LEG-SLA-05`, `LEG-SLA-06`, `FD-3E-01`, `FD-3E-04` | Negative / Validation | No-match policy triggers explicit fallback or `unmatched_policy` alert (never false `PASS`); deactivating a priority referenced by active policies is guarded. | `Not Verified` |
| `AT-3E-15` | `LEG-SLA-01`, `LEG-SLA-02`, `LEG-SLA-04`, `FD-3E-02`, `FD-3E-12` | Permission / RBAC / FLS / SoD | `2F-T19` SoD blocks self-publishing an SLA policy or self-approving a breach waiver; `2F-T17` FLS hides `service_credit_rule_json` from technicians. | `Not Verified` |
| `AT-3E-16` | `LEG-SLA-03`, `LEG-SLA-04`, `FD-3E-12` | Cross-Account / Federation Isolation | Account B sees `0` Account A priorities/policies; external Vendor C views only its own `external_vendor` SLA targets/outcomes (never internal FM targets). | `Not Verified` |
| `AT-3E-17` | `LEG-SLA-14`, `LEG-SLA-15`, `FD-3E-09` | Duplicate / Retry / Idempotency | Duplicate stage-crossing webhook/mobile retry emits zero duplicate `2C-T45` stop events; concurrent priority change + completion resolves cleanly via lock/`version`. | `Not Verified` |
| `AT-3E-18` | `LEG-SLA-17`, `FD-3E-10`, `FD-3E-12` | Failure / Recovery | Breach-sweep worker recovery after outage marks exact overdue `breach_minutes` from `expected_due_at` and dead-letters/replays failed escalation alerts (`2F-T33`). | `Not Verified` |
| `AT-3E-19` | `LEG-SLA-16`, `LEG-SLA-18`, `FD-3E-12` *(Interfacing: `LEG-PLT-06`)* | Boundary / Scale | 4-stage compliance & contract performance dashboard aggregates `100,000` historical WOs independently by stage, priority, site, and vendor with drill-through & revision trace. | `Not Verified` |
| `AT-3E-20` | `LEG-SLA-02`, `LEG-SLA-12`, `FD-3E-12` *(Interfacing: `LEG-WO-15`, `LEG-CS-05`)* | Data Integrity / Cross-Domain Sync | Shared `3E` engine resolves consistent priority/SLA across `3Q` Service Request and converted `3C` Work Order; No-Code rules cannot tamper with clock math or `TPL-10` logs. | `Not Verified` |

---

## 23. Open Decisions & Recommended Options

| Decision ID | Linked `LEG-*` / `OD-*` | Open Question & Bounded Options | Recommended Provisional Baseline | Status |
|---|---|---|---|---|
| `OD-15` *(Phase 1)* | `LEG-SLA-03`, `LEG-SLA-04` | **Simultaneous Internal + External SLA Coexistence:** Can one WO simultaneously track an internal/client SLA AND an external vendor SLA (Option A), or only one active SLA at a time (Option B)? | Option A (allow simultaneous internal/client + external vendor SLA instances per WO, isolated by `party_scope`, expanded in `FD-DEC-020`). | **Open — Decision Required** |
| `OD-15b` *(Phase 1)* | `LEG-SLA-08`, `LEG-SLA-09`, `LEG-SLA-12..17` | **Stage 2 Clock-Name Reconciliation:** `2C-T30` / `2C-T45` currently model `response`, `workaround`, `restore`, `resolution` while legacy `P19` mandates **`Response`, `Attend`, `Contain`, `Resolution`**. Confirm exact semantic mapping & Stage 2 BCR scope. | Align Stage 2 cleanly to `Response`, `Attend`, `Contain`, `Resolution` via controlled Workstream 5 BCR (`FD-DEC-019`). | **Open — Decision Required** |
| `FD-DEC-019` *(New Batch 2)* | `LEG-SLA-01`, `LEG-SLA-07..18`, `OD-15b` | **Priority Master Register & Normalized Four-Stage SLA Schema (`DB-2` BCR):** `2C-T30` hardcodes 5 priorities and `workaround`/`restore`; `2C-T36` has only 2 deadline cols; `2C-T45` lacks `'attend'`/`'contain'` and per-stage outcome state. **Option A (`DB-2` BCR — Normalized Engine):** Introduce `priority_levels`, `sla_policy_revisions`, `sla_policy_conditions`, `sla_policy_stage_targets`, `work_order_sla_instances`, `work_order_sla_stage_results` + align `2C-T45.clock_type`. **Option B (`DB-1`):** Repurpose `workaround`=`Attend`, `restore`=`Contain` and pack stage outcomes into JSON (weak reporting, breaks `OD-15` dual SLA and `LEG-SLA-01`). | **Option A** (normalized Workstream 5 BCR cleanly satisfies all `18` `LEG-SLA-*` requirements, dual SLA, revision pinning, and fast 4-stage compliance reporting). | **Open — Provisional Baseline Proposed** |
| `FD-DEC-020` *(New Batch 2)* | `LEG-SLA-03..06`, `OD-15` | **Policy Precedence, Tie-Breaking & Provider Transfer Rules:** (1) Precedence model: explicit numeric `precedence_rank` (with publish-time overlap rejection) vs. fixed dimension hierarchy (`Contract > Site+Vendor > Site+Category > Account Default`); (2) When a WO transfers Internal → Vendor (or Vendor A → Vendor B), does prior SLA freeze as `superseded` (`Option 20A`) or continue alongside the new vendor SLA (`Option 20B` under `OD-15` Dual-SLA)? | Precedence: specificity score + explicit `precedence_rank` with publish-time ambiguity rejection; Provider transfer (`20A` vs. `20B`) **Open — Decision Required** alongside `OD-15`. | **Open — Decision Required** |
| `FD-DEC-021` *(New Batch 2)* | `LEG-SLA-11..18` | **SLA Calendar/DST, Per-Stage Hold-Pause Matrix, Priority-Change Recalculation, Reopen & Late Correction Policy:** Four unresolved operational/contractual rules: (1) Hold-pause defaults per stage for `awaiting_parts`/`awaiting_access`/`awaiting_client`/`awaiting_permit`/`force_majeure` (configured per policy — never hardcoded globally); (2) Priority change on open WO: `Option 21A` preserve original snapshot + append new instance vs. `Option 21B` recalculate remaining open stages from original start vs. `Option 21C` recalculate from change timestamp; (3) Reopened WO SLA: `resume_budget` vs. `new_reopen_cycle` vs. `rework_policy`; (4) Late/corrected stage timestamp tolerance window & approval authority. | Make all four explicitly configurable per account/policy in `sla_policy_revisions` while requiring Product Owner selection of default behaviour (**Open — Decision Required** — zero invented legal/contractual defaults). | **Open — Decision Required** |

---

## 24. Assumptions, Risks & Constraints

- **Key Assumptions:** `2A-T26 availability_calendars` holds authoritative working hours, holidays, and IANA timezones; `3C` and `3Q` emit reliable UTC lifecycle timestamps; external contracts (`2A-T29`) remain optional (`contract_id` nullable).
- **Key Risks:** (1) Force-fitting 4-stage outcomes and dual internal/external SLAs into `2C-T36`'s existing 2 deadline columns would break reporting and auditability (`mitigated by FD-DEC-019`); (2) Silent policy overlaps would cause nondeterministic deadline calculation (`mitigated by BR-3E-03`); (3) Unaudited manual backdating of stage timestamps could falsify vendor SLA compliance (`mitigated by BR-3E-07` & `TPL-10`).
- **Constraints:** Strict 14-module lock; zero Stage 2/3 edits, SQL/DDL, or `src/` modifications during Workstream 3.

---

## 25. Implementation Handoff Notes (Design-Only — No Code or SQL)

1. **Workstream 4 (Architecture):** Design deterministic business-hours calendar calculator (`2A-T26` + IANA TZ/DST), breach-sweep scheduler (`2F-T34`), Policy Overlap Simulator UI inside `/app/admin/slas`, and 4-stage WO header widget.
2. **Workstream 5 (Database Impact Reconciliation):** Execute formal Stage 2 BCR assessment for `FD-DEC-019` (`priority_levels`, `sla_policy_revisions`, `sla_policy_conditions`, `sla_policy_stage_targets`, `work_order_sla_instances`, `work_order_sla_stage_results`, and `2C-T45.clock_type` alignment to `Response`/`Attend`/`Contain`/`Resolution`).
3. **Workstream 6 (Security & RLS):** Define `TPL-07`/`TPL-10` RLS policies for proposed SLA tables, enforce `party_scope` isolation across vendor/client/internal callers, protect `service_credit_rule_json` via `2F-T17` FLS, and enforce `2F-T19` SoD on policy publishing and breach waivers.

---

## 26. Revision History & QA Sign-Off Record

| Version | Date | Authoring Checkpoint | Summary of Changes | Runtime Verification Status |
|---|---|---|---|---|
| `v1.0` | `2026-12-12` | Workstream 3 — Batch 2 Checkpoint 3 | Complete 26-section Domain `3E` functional specification mapping `18 / 18` `LEG-SLA-01..18`, `12` `FD-3E-*` capabilities, exact `Package 2C` (`2C-T30`, `T36`, `T45`) & `2A-T26` column reconciliation, `3` new decisions (`FD-DEC-019..021`), and `20` acceptance scenarios (`AT-3E-01..20`). | **`Not Verified`** *(Pre-database design only)* |

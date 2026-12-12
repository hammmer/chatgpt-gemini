# FacilityFlow — Workstream 3B Functional Specification: Asset Management, Information Depth, Transfer, Condition and Lifecycle

---

## 1. Document Control & Traceability Header

| Field | Value |
|---|---|
| **Document ID** | `FF-WS3B-SPEC-001` |
| **Document Version** | `v1.1` |
| **Document Status** | `Draft for Functional Review` |
| **Workstream / Domain** | Workstream 3 — **Domain `3B`**: Asset Management, Asset Information Depth, Transfer, Condition and Lifecycle (Batch 1) |
| **Primary FacilityFlow Module** | **Module 04 — Asset Management** *(Interfacing with Modules 02, 03, 05, 06, 07, 08, 10, 11, 12, 13, 14)* |
| **Authoritative Plan & Baselines** | `Plan v0.4` · `Register v1.0` (`169` IDs) · `Matrix v1.2` · `Package 2C` (`2C-T18..T28`) & `Package 2D` (Locked Stage 2 `213`-table baseline) · `Stage 3 v1.6` *(Draft for Technical Review — Not Yet Approved)* · `No-Code Assessment v3.0` |
| **Primary `LEG-*` IDs Owned** | `LEG-AST-01` through `LEG-AST-13` (`13` primary IDs) |
| **Secondary / Interfacing `LEG-*` IDs** | `LEG-OPS-02` (Fleet — `OD-02`), `LEG-OPS-03` (Furniture — `OD-03`), `LEG-WO-05`, `LEG-WO-06`, `LEG-PPM-04`, `LEG-PPM-15`, `LEG-PPM-23`, `LEG-CMP-01`, `LEG-CMP-02`, `LEG-BKG-04`, `LEG-BKG-05`, `LEG-BKG-06`, `LEG-BKG-07`, `LEG-UTL-02`, `LEG-QHSE-04`, `LEG-QHSE-05`, `LEG-CS-06` |
| **Related Open Decisions** | Phase 1: `OD-02`, `OD-03`, `OD-07`, `OD-10`, `OD-11`, `OD-17`, `OD-18`, `OD-19`, `OD-20` · New Workstream 3: `FD-DEC-006`, `FD-DEC-007`, `FD-DEC-008`, `FD-DEC-009`, `FD-DEC-010`, `FD-DEC-011`, `FD-DEC-012` |
| **Runtime Verification Status** | **`Not Verified`** *(Zero live asset register, transfer engine, condition survey, or lifecycle planner exists in `src/`; all **4 M04 Blueprint pages (`4.4.1`–`4.4.4`)** comprising **5 registered route patterns** — `/app/assets`, `/app/assets/:assetId`, `/app/assets/new`, `/app/assets/:assetId/edit`, `/app/assets/:assetId/meters`, where `4.4.3` is a dual-route page in `src/config/routes.ts` — render `PlannedFeaturePage.tsx`)* |
| **Date Created / Updated** | `2026-12-11` / `2026-12-12` |
| **Governance Boundary** | Pre-database functional specification only. Does **not** authorize Stage 2 schema changes, SQL/DDL execution, application code edits, Stage 3 approval, or Stage 4 start. |

---

## 2. Domain Purpose & Scope

### 2.1 Domain Purpose

Domain `3B` specifies FacilityFlow's **enterprise Asset Management, deep category-specific technical/commercial/regulatory asset register, hierarchical asset topology, controlled single and bulk Asset Transfers with physical custody acknowledgement, Asset Condition Surveys, and multi-year Asset Lifecycle & Replacement Planning**.

Every maintained physical asset in FacilityFlow — from major MEP plant (chillers, AHUs, switchgear, generators, lifts, fire panels) to portable equipment and (subject to `OD-02`/`OD-03`) specialist fleet/furniture assets — has **one authoritative record** in `2C-T19 assets` anchored to `account_id`, `site_id`, and `location_node_id`, serving as the operational hub for Work Orders (`3C`), PPM (`3D`), Inspections (`3H`), Meters (`3P`), Safety/PTW (`3R`), Capital Projects (`3I`), and Drawing pins (`3A`).

### 2.2 In-Scope Capabilities

1. **Authoritative Asset Register & Category-Specific Technical Depth (`LEG-AST-01`, `LEG-AST-02`):** Hierarchical asset categories (`2C-T18`), rich core identity (`2C-T19`), QR/barcode/RFID tagging (`tracking_identifier`), category-driven dynamic engineering specs (`2C-T22` + `2F-T22` dynamic forms + `2D-T56..T57` custom fields), and O&M/statutory document sets (`2D-T60..T64`).
2. **Asset Hierarchy & MEP Topology (`LEG-AST-03`):** Acyclic physical parent-child containment (`2C-T19.parent_asset_id`/`path_ids`/`depth`) plus proposed functional system relationships (`serves_location`, `fed_by_asset`, `backup_for_asset` per `FD-DEC-006`).
3. **Commissioning, Warranty, Insurance, Financial & Statutory Tracking (`LEG-AST-04`):** Commissioning milestones, warranty records (`2C-T23`), insurance policies (`2C-T27`), finance-restricted acquisition/depreciation/disposal records (`2C-T24` `TPL-07F`), vendor/contract bindings, and statutory examination cycles.
4. **Current Location, Append-Only History & Controlled Asset Transfers (`LEG-AST-05`, `LEG-AST-06`):** Strict architectural separation between (a) ordinary same-site location correction, (b) governed single & bulk Asset Transfers with maker-checker approval, in-transit state, and receiver physical receipt (`FD-DEC-007`), (c) cross-account ownership handover boundary (`OD-19`), (d) stock/spares movement (`3F`), (e) workplace employee desk moves (`3I`), and (f) temporary equipment bookings (`3N`).
5. **Cross-Module Operational Hub (`LEG-AST-07`, `LEG-AST-08`):** Bidirectional visibility and governed navigation from Asset Profile to WOs, PPMs, Meters, Inspections, Risks, Permits, Incidents, Service Requests, Capital Projects, Documents, and Floor Plan pins.
6. **Full Asset Lifecycle State Machine (`LEG-AST-09`):** Controlled transitions from `Proposed / Procured → Delivered → Installed → Commissioned / Active → Standby / Out of Service / Under Refurbishment → Decommissioned → Disposed / Archived` with append-only `2C-T20` history and maker-checker disposal controls (`FD-DEC-011`).
7. **Asset Condition Surveys & Follow-Up Action Spawning (`LEG-AST-10`, `LEG-AST-11`):** Structured condition assessments (coordinated with `3H` Building Condition Assessment `LEG-CMP-02` via `FD-DEC-009`), configurable condition scales, defect evidence, remaining-life impact, and governed spawning of WOs, CAPA, Risks, and Capital Project proposals.
8. **Asset Lifecycle Planner & Multi-Year Replacement Forecast (`LEG-AST-12`):** Multi-year engineering replacement/refurbishment forecasting (`FD-DEC-010`, `OD-18`) strictly separated from accounting depreciation (`2C-T24`), feeding Domain `3I` Capital Planning.
9. **Asset Governance, Audit, FLS & Cross-Account Access (`LEG-AST-13`):** Immutable history (`2C-T20`/`2C-T21` `TPL-10`), finance isolation (`2C-T24` `TPL-07F`), maker-checker SoD (`2F-T19`), `legal_hold` purge lock, and scoped federated contractor access (`2A-T35..T37`).

### 2.3 Explicit Out-of-Scope Boundaries

- **ERP General Ledger / Statutory Financial Accounting:** FacilityFlow stores asset financial reference records (`2C-T24`) for FM cost visibility and lifecycle context, but does **not** replace an ERP Fixed Asset General Ledger or prescribe jurisdiction-specific tax depreciation laws (`OD-18`).
- **Consumable Stock & Warehouse Inventory Management:** Non-serialized spare parts and consumables belong strictly to Domain `3F` (`2D-T09..T12`) until issued to a WO or formally capitalised/commissioned as a maintained asset in `2C-T19`.
- **Temporary Equipment Loans / Room Bookings:** Short-term user reservations belong strictly to Domain `3N` (`2C-T10..T13`) and never mutate `2C-T19` permanent home location or `2C-T21` transfer history.
- **Unresolved Specialist Sub-Domains (`OD-01`, `OD-02`, `OD-03`):** Domain `3B` defines clean native vs. Custom Entity (`2F-T25..T28`) hooks for Fleet (`LEG-OPS-02`) and Furniture/Workplace IT (`LEG-OPS-03`) (`FD-DEC-012`), but defers final specialist scope decisions to Workstream `3J` / Workstream 4 and never assumes the meaning of `CAI` (`OD-01`).

---

## 3. Legacy & User Requirements Covered

### 3.1 Primary Legacy Requirements (`Register v1.0`)

| `LEG-*` ID | Legacy Requirement Title | Source Provenance | Workstream 3 Status | Child Functional IDs |
|---|---|---|---|---|
| `LEG-AST-01` | Asset Register & Category-Specific Depth | `P03`, `P07`, `P11`, `v0.3` | `Specified — Complete` | `FD-3B-01`, `FD-3B-12` |
| `LEG-AST-02` | Asset Identity, Tags, QR & Technical Docs | `v0.3 §4B` | `Specified — Complete` | `FD-3B-02` |
| `LEG-AST-03` | Asset Parent/Child/System Hierarchy | `v0.3 §4B` | `Specified — Partial` (`FD-DEC-006`) | `FD-3B-03` |
| `LEG-AST-04` | Asset Commissioning, Life, Warranty & Custody | `v0.3 §4B` | `Specified — Complete` | `FD-3B-04`, `FD-3B-11` |
| `LEG-AST-05` | Asset Current Location & Location History | `v0.3 §4B` | `Specified — Complete` | `FD-3B-05` |
| `LEG-AST-06` | Controlled Asset Transfers & Custody | `v0.3 §4B` | `Specified — Partial` (`OD-19`, `OD-20`, `FD-DEC-007`) | `FD-3B-06` |
| `LEG-AST-07` | Asset Deep Links to WO & PPM | `v0.3 §4B` | `Specified — Complete` | `FD-3B-07` |
| `LEG-AST-08` | Cross-Module Asset Related-Record Navigation | `v0.3 §4B` | `Specified — Partial` (`FD-DEC-010`, `FD-DEC-011`) | `FD-3B-07`, `FD-3B-08` |
| `LEG-AST-09` | Full Asset Lifecycle Events | `P09`, `P11`, `v0.3` | `Specified — Complete` (`FD-DEC-011`) | `FD-3B-08` |
| `LEG-AST-10` | Asset Condition Survey & Assessment | `P03`, `P07`, `v0.3` | `Specified — Partial` (`FD-DEC-009`) | `FD-3B-09` |
| `LEG-AST-11` | Condition Findings to WO/Risk/Projects | `v0.3 §4B` | `Specified — Partial` (`FD-DEC-009`) | `FD-3B-09` |
| `LEG-AST-12` | Asset Lifecycle Planner & Replacement Forecast | `P03`, `P09`, `P11`, `v0.3` | `Specified — Partial` (`OD-18`, `FD-DEC-010`) | `FD-3B-10` |
| `LEG-AST-13` | Asset Audit Trail & Permissions | `v0.3 §4B` | `Specified — Complete` | `FD-3B-11` |

### 3.2 Child Functional Design Requirements (`FD-3B-01`–`FD-3B-12`)

| Child ID | Parent `LEG-*` | Functional Requirement Statement |
|---|---|---|
| `FD-3B-01` | `LEG-AST-01` | Maintain a governed hierarchical Asset Category taxonomy (`2C-T18`) driving category-specific technical attributes (`2C-T22`), dynamic intake forms (`2F-T22`), custom fields (`2D-T56..T57`), default criticality, and bulk CSV import validation (`2D-T58`). |
| `FD-3B-02` | `LEG-AST-02` | Enforce account-scoped case-insensitive uniqueness on `asset_tag` (`FD-DEC-008`), bind immutable QR/barcode/RFID deep-link tokens (`tracking_identifier`) with authenticated `RouteGuard` resolution, and attach versioned O&M/statutory/commissioning document sets (`2D-T60..T64`). |
| `FD-3B-03` | `LEG-AST-03` | Enforce acyclic multi-level physical parent-child asset hierarchies (`2C-T19.parent_asset_id`/`path_ids`/`depth`) with same-account/same-site validation, and support functional MEP system dependencies (`serves_location`, `fed_by_asset`, `backup_for_asset` per `FD-DEC-006`). |
| `FD-3B-04` | `LEG-AST-04` | Track commissioning/installation dates, expected/remaining useful life, owner team, custodian, vendor/contract bindings, statutory exam schedules (`last/next_statutory_exam_at`), warranties (`2C-T23`), insurance (`2C-T27`), and finance-restricted valuation/depreciation (`2C-T24` `TPL-07F`) with automated expiry alerts. |
| `FD-3B-05` | `LEG-AST-05` | Anchor every active asset to a validated `site_id` + `location_node_id`, recording every location, parent-asset, or custodian change atomically in append-only `2C-T21 asset_location_history` (`TPL-10`) and flagging `3A` floor-plan pins for repin. |
| `FD-3B-06` | `LEG-AST-06` | Execute governed single and bulk Asset Transfers (`Draft → Submitted → Approved → Dispatched / In Transit → Received & Condition-Verified` or `Rejected / Cancelled`) via proposed `asset_transfers`/`asset_transfer_items` (`FD-DEC-007`), enforcing SoD approval (`2F-T19`), safety/LOTO locks, in-transit conflict protection, receiver custody sign-off, atomic `2C-T19`+`2C-T21` posting, and strict same-account isolation (`OD-19`). |
| `FD-3B-07` | `LEG-AST-07`, `LEG-AST-08` | Deliver unified Asset Profile tabs & `RecordLink` deep links across Work Orders (`3C`), PPM Plans/Occurrences (`3D`), Meters (`3P`), Inspections/Condition (`3H`), Risks/PTW/Incidents (`3R`), Service Requests (`3Q`), Capital Projects (`3I`, `project_assets` candidate), Documents (`3K`), and Floor Plans (`3A`), respecting target-module RLS and FLS. |
| `FD-3B-08` | `LEG-AST-09` | Enforce a complete asset lifecycle state machine (`proposed → procured → installed → commissioned/active → standby/out_of_service/under_refurbishment → decommissioned → disposed/archived`) writing append-only `2C-T20` history, suspending active `2C-T50` PM targets on retirement, blocking new reactive WOs on disposed assets, enforcing maker-checker disposal (`FD-DEC-011`), and prohibiting hard deletion when historical records or `legal_hold` exist. |
| `FD-3B-09` | `LEG-AST-10`, `LEG-AST-11` | Execute structured Asset Condition Surveys (`FD-DEC-009`) with account-configurable rating scales, defect descriptions, photo evidence, remediation cost estimates, and remaining-life adjustments; upon approval, update `2C-T19.condition_code`, append `2C-T20`, and spawn idempotent linked Work Orders (`2C-T36`), CAPA (`2D-T07`), Risks (`2D-T29`), or Capital Project proposals (`2D-T23`). |
| `FD-3B-10` | `LEG-AST-12` | Provide an Asset Lifecycle Planner (`FD-DEC-010`, `OD-18`) modelling multi-year replacement/refurbishment scenarios (`Base`, `Deferred`, `Constrained Budget`) across sites/categories/criticalities, strictly separating engineering RUL/condition forecasts (`TPL-07`) from finance-restricted accounting NBV/depreciation (`2C-T24` `TPL-07F`), and handing approved renewal candidates to `3I` Capital Planning. |
| `FD-3B-11` | `LEG-AST-04`, `LEG-AST-13` | Enforce Stage 3 `v1.6` RLS (`TPL-07`, `TPL-07F`, `TPL-10`, `TPL-11`), field-level security (`2F-T17`), SoD (`2F-T19`), `legal_hold` protection, immutable `2D-T45 audit_logs`, and scoped cross-account federation (`2A-T35..T37`) stamping `executing_account_id` + `collaboration_grant_id`. |
| `FD-3B-12` | `LEG-AST-01`, `LEG-OPS-02`, `LEG-OPS-03` | Enforce No-Code governance for category dynamic forms (`2F-T22`), profile layouts (`2F-T23`), rules (`2F-T29`), automations (`2F-T30`), and specialist Fleet/Furniture Custom Entities (`2F-T25..T28`, `FD-DEC-012`) using `2F-T02..T10` draft/validate/publish/config-only rollback. |

---

## 4. Functional Capabilities & Sub-Capabilities

| Capability Group | Sub-Capabilities | Linked `LEG-*` |
|---|---|---|
| **4.1 Asset Master, Category Taxonomy & Technical Depth** | Multi-level `2C-T18` category tree (aligned to account-selected classification standard e.g. SFG20/Uniclass/OmniClass/NRM via `classification_standard`); dynamic category-specific technical spec capture (`2C-T22` + `2F-T22` + `2D-T56..T57`); QR/barcode/RFID label generation & scan resolution; O&M/statutory/warranty document sets. | `LEG-AST-01`, `LEG-AST-02` |
| **4.2 Asset Hierarchy & Commercial/Statutory Profile** | Acyclic physical parent-child tree (`2C-T19.parent_asset_id`) + MEP system dependency links (`FD-DEC-006`); commissioning dates, vendor/contract links, warranty (`2C-T23`), insurance (`2C-T27`), statutory exam tracking, and finance-restricted accounting records (`2C-T24`). | `LEG-AST-03`, `LEG-AST-04` |
| **4.3 Location History & Controlled Asset Transfers** | Atomic same-site location correction (`2C-T21`); controlled single & bulk Asset Transfer workflow (`FD-DEC-007`) with SoD approval, in-transit tracking, receiver condition verification, partial-receipt exception handling, and strict cross-account handover boundary (`OD-19`). | `LEG-AST-05`, `LEG-AST-06` |
| **4.4 Cross-Module Operational Hub & Lifecycle Governance** | Asset Profile 360° tabs (WO, PPM, Meters, Inspections, Safety, Service Requests, Projects, Floor Plan, Docs); full lifecycle state machine (`proposed → disposed/archived`); PM suspension & WO blocking on retirement; maker-checker disposal & soft-archive retention. | `LEG-AST-07`, `LEG-AST-08`, `LEG-AST-09` |
| **4.5 Condition Surveys & Multi-Year Lifecycle Planner** | Structured condition survey execution (desktop/mobile) with configurable grading scales, photos, defect costs, and RUL updates (`FD-DEC-009`); idempotent action spawning to WO/CAPA/Risk/Projects; multi-year replacement forecast & scenario planner (`FD-DEC-010`, `OD-18`) handing off to `3I`. | `LEG-AST-10`, `LEG-AST-11`, `LEG-AST-12` |
| **4.6 Asset Reliability, Failure Analytics & Audit** | Failure event logging (`2C-T25`), MTBF/MTTR/availability reliability profiles (`2C-T26`), immutable history ledgers (`2C-T20`/`2C-T21`), `TPL-07F` finance isolation, and cross-account contractor federation (`2A-T35..T37`). | `LEG-AST-07`, `LEG-AST-13` |

---

## 5. User Personas, Roles & External Parties

| Role / Persona | Primary Domain `3B` Activities | Permitted Actions | Key Restrictions |
|---|---|---|---|
| **Asset Manager / Engineering Lead** | Manage asset register, categories, technical specs, hierarchy, condition surveys, transfer requests, decommissioning, and lifecycle forecast scenarios. | Create/edit `2C-T19`/`2C-T22`/`2C-T23`/`2C-T27`; initiate transfers & disposals; approve condition surveys; author lifecycle plans. | Cannot self-approve own transfers/disposals (`2F-T19`); finance fields (`2C-T24`) read-only or hidden unless Finance role also granted. |
| **Finance Controller / Fixed Asset Accountant** | Maintain `2C-T24` acquisition cost, NBV, depreciation method, ERP sync reference, and disposal proceeds; review capital replacement budgets. | Read/write `2C-T24 asset_financial_records` (`TPL-07F`); co-approve asset write-offs/disposals (`FD-DEC-011`); view financial forecast totals. | Cannot mutate operational engineering specs, active PM plans, or physical maintenance statuses. |
| **Maintenance Planner / Supervisor** | Look up assets for WO/PPM planning, review reliability/failure trends (`2C-T25`/`2C-T26`), spawn follow-up WOs from condition findings, approve operational transfers. | Read assets/specs/meters/history across assigned sites; link assets to WOs/PPMs; approve transfers (as distinct approver). | Cannot read `2C-T24` financial values (`TPL-07F`) or dispose assets. |
| **Field Technician / Inspector** | Scan asset QR codes, view specs/O&M manuals/safety ratings, record meter readings, execute condition surveys, log failure events on WOs, confirm physical transfer receipt (if custodian). | Read assigned-site operational asset fields; submit draft condition surveys & failure events; acknowledge transfer receipt. | Zero access to `2C-T24` financials; cannot edit core identity, delete records, or self-approve condition grades. |
| **Asset Custodian (Site/Department Owner)** | Accountable for custody of assigned assets (`custodian_membership_id`); verifies physical arrival & condition during controlled Asset Transfers. | View custody register; confirm/reject incoming transfer receipt with condition notes. | Cannot unilaterally alter asset status to `Disposed` or bypass transfer approvals. |
| **External Maintenance Contractor (Federated `2A-T35..T37`)** | View and service only contracted assets within granted site/category scope. | Read granted `2C-T19`/`2C-T22` operational specs, linked WOs/PPMs, and O&M docs; log failure/meter readings with `executing_account_id` + `collaboration_grant_id` stamped. | Strictly blocked from `2C-T24` financials, `2C-T27` insurance, ungranted sites/categories, transfers, disposals, and bulk exports. |
| **Auditor / Compliance Officer** | Inspect immutable status/location ledgers (`2C-T20`/`2C-T21`), statutory exam registers (`regulatory_register_ref`, `next_statutory_exam_at`), and `2D-T45 audit_logs`. | Read-only access across permitted audit scope; place/verify `legal_hold` (`2D-T47`). | Strictly read-only on operational & financial asset mutations. |

---

## 6. Core Domain Entities, Objects & Relationships (Reconciled Against Stage 2)

| Logical Object | Authoritative Stage 2 Table(s) | Key Columns Verified in Stage 2 | Stage 2 Sufficiency Assessment |
|---|---|---|---|
| **Asset Category Taxonomy** | `2C-T18 asset_categories` (`20` cols, `TPL-11` Hybrid) | `parent_category_id`, `code`, `name`, `classification_standard`, `path_ids`, `depth`, `criticality_default`, `attributes_schema_json`, `is_system_default`. | **Sufficient (`DB-1`)** — supports platform defaults (`account_id IS NULL`) + account extensions. |
| **Core Asset Master** | `2C-T19 assets` (`62` cols, `TPL-07`) | `asset_tag`, `name`, `category_id`, `asset_class`, `parent_asset_id`, `path_ids`, `depth`, `site_id`, `location_node_id`, `installation_position`, `manufacturer`, `model`, `serial_number`, `tracking_identifier`, `criticality`, `criticality_score`, `condition_code`, `availability_state`, `status`, `commissioned_at`, `remaining_life_months`, `owner_team_id`, `custodian_membership_id`, `vendor_organisation_id`, `contract_id`, `regulatory_register_ref`, `last/next_statutory_exam_at`, `erp_reference`, `executing_account_id`, `collaboration_grant_id`, `legal_hold`. | **Sufficient (`DB-0`/`DB-1`)** for core register, identity, hierarchy tree, and statutory dates. |
| **Immutable Status & Condition History** | `2C-T20 asset_status_history` (`18` cols, `TPL-10` Append-Only) | `from_status`, `to_status`, `from_availability_state`, `to_availability_state`, `condition_code`, `condition_score`, `work_order_id`, `reason`, `changed_by_user_id`, `changed_at`, `executing_account_id`, `collaboration_grant_id`. | **Sufficient (`DB-0`)** as immutable audit ledger. |
| **Immutable Location & Custody History** | `2C-T21 asset_location_history` (`21` cols, `TPL-10` Append-Only) | `change_type`, `from/to_site_id`, `from/to_location_node_id`, `from/to_parent_asset_id`, `from/to_custodian_membership_id`, `move_request_id`, `work_order_id`, `effective_at`, `reason`, `changed_by_user_id`, `executing_account_id`, `collaboration_grant_id`. | **Sufficient as Ledger (`DB-0`), Insufficient Alone for Multi-Step Transfer Workflow (`DB-2` candidate `asset_transfers` needed per `FD-DEC-007`)**. |
| **Technical Specifications** | `2C-T22 asset_technical_specs` (`36` cols, `TPL-07`) | `technical_template_code`, `specification_revision`, `rated_capacity`, `design/operating_pressure`, `design_temperature_min/max`, `voltage_v`, `phase_count`, `frequency_hz`, `power_kw`, `current_a`, `refrigerant_type`, `refrigerant_charge_kg`, `ip_rating`, `hazardous_area_rating`, `manufacturer_data_json`, `bms_point_map_json`, `engineering_document_set_id`. | **Sufficient (`DB-1`)** combined with `2D-T56..T57` custom fields for non-MEP categories. |
| **Warranties & Insurance** | `2C-T23 asset_warranty_records` (`24` cols), `2C-T27 asset_insurance_records` (`21` cols) | `warranty_type`, `starts_on`, `ends_on`, `coverage_scope`, `claim_limit_amount`, `document_id`; `insurer_organisation_id`, `policy_reference`, `insured_value`, `expires_on`. | **Sufficient (`DB-0`)**. |
| **Financial & Disposal Record** | `2C-T24 asset_financial_records` (`38` cols, **`TPL-07F` Finance Restricted**) | `finance_asset_number`, `acquisition_cost`, `currency_code`, `base_acquisition_cost`, `capitalized_on`, `depreciation_method`, `useful_life_months`, `residual_value`, `net_book_value`, `impairment_amount`, `decommissioned_on`, `disposal_method`, `disposal_proceeds`, `erp_sync_state`. | **Sufficient (`DB-0`)** for accounting/disposal reference; strictly isolated from operational roles via `TPL-07F`. |
| **Failure Events & Reliability Profiles** | `2C-T25 asset_failure_events` (`28` cols), `2C-T26 asset_reliability_profiles` (`20` cols) | `failure_mode_code`, `cause_code`, `downtime_start/end`, `rca_document_id`; `mtbf_hours`, `mttr_hours`, `availability_pct`, `replacement_strategy`, `target_replacement_year`. | **Sufficient (`DB-0`)** for reliability metrics; insufficient alone for multi-year scenario planning. |
| **Meters** | `2C-T28 meters` (`51` cols, `TPL-07`) | `meter_code`, `site_id`, `location_node_id`, `asset_id`, `parent_meter_id`, `meter_type`, `commodity_code`, `reading_unit_code`, `calibration_due_on`. | **Sufficient (`DB-0`)** (jointly consumed with `3P`). |
| **Controlled Asset Transfers *(Proposed)*** | *Not in Stage 2 (`DB-2` candidate `asset_transfers` + `asset_transfer_items` per `FD-DEC-007`)* | Transfer header (transfer number, scope, requester, approver, source/target site/location/custodian, status, dispatch/receipt timestamps) + item rows (asset_id, pre-dispatch & receipt condition, exception notes) posting to `2C-T21`. | **Missing — `DB-2` Candidate (`LEG-AST-06`)**. |
| **Asset System Topology *(Proposed)*** | *Not in Stage 2 (`DB-2` candidate `asset_relationships` per `FD-DEC-006`)* | Typed non-parent relationships (`serves_location`, `fed_by_asset`, `backup_for_asset`, `part_of_system`) for MEP impact analysis. | **Missing — `DB-2` Candidate (`LEG-AST-03`)**. |
| **Asset Condition Assessments *(Proposed — Open Schema `FD-DEC-009`)*** | *Not in Stage 2 (`DB-2` candidate coordinated with `3H` per `FD-DEC-009`)* | **Single-owner boundary:** `3B` owns asset-specific condition assessments targeting `2C-T19 assets` (`3H` owns building/location condition assessments targeting `2B-T06`). Captures configurable scale code, grade, score, defect severity, remediation cost estimate, RUL delta, photos, approval, and spawned WO/Risk/Project links; shared-vs-separate physical table realization remains **Open** without unconstrained polymorphic FKs. | **Missing — `DB-2` Candidate (`LEG-AST-10`, `LEG-AST-11`, coordinated with `3H` `LEG-CMP-02`)**. |
| **Lifecycle Plans & Project Asset Links *(Proposed)*** | *Not in Stage 2 (`DB-2` candidate `asset_lifecycle_plans`, `asset_lifecycle_interventions`, `project_assets` per `FD-DEC-010`)* | Multi-year replacement/refurbishment scenario assumptions (`OD-18`), planned intervention years/costs, funding status, and M:N link to `2D-T23 projects`. | **Missing — `DB-2` Candidate (`LEG-AST-12`, `LEG-AST-08`, `LEG-CMP-01`)**. |

---

## 7. End-to-End Workflows & State Transitions

### 7.1 Asset Lifecycle State Machine (`2C-T19.status`)

```
[proposed] ──▶ [procured] ──▶ [delivered] ──▶ [installed] ──▶ [commissioned / active]
                                                                    │    ▲    │
                                             ┌──────────────────────┘    │    └───────────────────────┐
                                             ▼                           │                            ▼
                                 [standby / out_of_service /             │                      [decommissioned]
                                  under_refurbishment] ──────────────────┘                            │
                                                                                  (maker-checker disposal approval)
                                                                                                      ▼
                                                                                           [disposed] (terminal)
                                                                                                      │
                                                                                      (retention & no legal_hold)
                                                                                                      ▼
                                                                                           [archived] (read-only)
```

*Note:* `2C-T19.availability_state` tracks operational availability orthogonally (`available`, `in_maintenance`, `faulted`, `in_transit`, `isolated_loto`, `unavailable`) without conflating temporary operational downtime with permanent lifecycle retirement.

### 7.2 Controlled Asset Transfer Workflow (Single & Bulk — `FD-DEC-007`, `LEG-AST-06`)

1. **Draft & Selection:** Asset Manager selects `1..N` eligible assets (`status` in `active`/`standby`/`delivered`, NOT `disposed`, NOT `in_transit`, NOT locked by an active LOTO permit in `3R`). Specifies target `site_id`, `location_node_id`, target `custodian_membership_id` (and optional `owner_team_id` / `parent_asset_id`), planned transfer date, and mandatory transfer justification.
2. **Pre-Validation:** Server checks same-account invariant (`OD-19`), destination location active status, no active conflicting transfers, and active PM/booking conflict alerts (warning if an asset has an open WO, upcoming PPM, or active `3N` equipment booking).
3. **Submission & Maker-Checker Approval:** Status transitions `draft → submitted`. Approval routes via `2D-T51..T53` (and `3M` Governance Matrix rules). `2F-T19` SoD strictly blocks self-approval by requester.
4. **Dispatch (`In Transit`):** Upon approval (`approved → dispatched / in_transit`), server locks each item with `2C-T19.availability_state = 'in_transit'`, records pre-dispatch condition notes/photos, and notifies the receiving Custodian & Site FM Manager.
5. **Physical Receipt & Condition Verification:** Receiving Custodian inspects delivered asset(s) and confirms receipt per item (`received_ok`, `received_damaged`, or `missing_exception`).
   - On confirmed receipt, inside a single atomic transaction: updates `2C-T19` (`site_id`, `location_node_id`, `custodian_membership_id`, `owner_team_id`, `availability_state`), appends immutable `2C-T21 asset_location_history` rows (`change_type = 'controlled_transfer'`), flags prior `3A` floor-plan pin as `relocated_pending_repin`, and (if `received_damaged`) offers one-click corrective WO / incident creation.
   - If a transfer is rejected or cancelled before dispatch, assets remain untouched and audit trail preserves the cancelled request.
6. **Cross-Account Boundary (`OD-19`):** Under the provisional safe baseline, operational transfers **never cross `account_id`**. Transferring physical ownership to a different FacilityFlow account requires executing a formal `Disposed — Ownership Handover` export package in the source account and onboarding as a new asset record in the target account (retaining `external_reference` provenance without breaching tenant isolation).

### 7.3 Condition Survey & Action Spawning Workflow (`LEG-AST-10`, `LEG-AST-11`)

1. Inspector initiates a Condition Survey for one asset or a bulk site/building survey campaign (`draft → in_progress`).
2. Captures structured grade using the account's configured condition scale (`FD-DEC-009`), defect description, severity, priority, photo evidence (`2D-T60`), estimated remediation cost, and recommended engineering RUL adjustment.
3. Submits for review (`submitted → approved` or `returned_for_revision`).
4. On approval: server updates `2C-T19.condition_code` (and optionally `remaining_life_months` if configured), appends immutable `2C-T20` row with `condition_score`, and enables governed idempotent spawning of linked `2C-T36` Work Orders, `2D-T07` Corrective Actions, `2D-T29` Risks, or `2D-T23` Capital Project proposals.

---

## 8. Business Rules, Calculations, Validation & Invariants

| Rule ID | Category | Deterministic Rule / Invariant |
|---|---|---|
| `BR-3B-01` | Tag Uniqueness | `2C-T19.asset_tag` MUST be unique case-insensitively per `account_id` (`FD-DEC-008`), remaining stable across inter-site transfers. |
| `BR-3B-02` | Site & Location Consistency | `2C-T19.location_node_id` MUST reference an active `2B-T06` node whose `account_id == asset.account_id` AND `site_id == asset.site_id`. |
| `BR-3B-03` | Acyclic Physical Hierarchy | `2C-T19.parent_asset_id` MUST belong to the same `account_id`, MUST NOT form a cycle (`asset.id NOT IN parent.path_ids`), and MUST respect configured maximum depth (default `6` levels, configurable up to `10`). |
| `BR-3B-04` | Mandatory History Appends | Every change to `status`, `availability_state`, or `condition_code` MUST append an immutable `2C-T20` row; every change to `site_id`, `location_node_id`, `parent_asset_id`, or `custodian_membership_id` MUST append an immutable `2C-T21` row inside the exact same DB transaction. |
| `BR-3B-05` | Controlled vs. Direct Relocation | Cross-site movement or custodian handover MUST use the Controlled Asset Transfer workflow (`FD-DEC-007`) and cannot be bypassed via direct form edit on `2C-T19`. Same-site administrative location corrections require explicit `asset.location.correct` permission and mandatory `reason`. |
| `BR-3B-06` | Anti-Conflation Invariant | (a) Stock items (`3F`) never create `2C-T19` rows automatically unless explicitly commissioned; (b) Temporary equipment bookings (`3N`) never mutate `2C-T19.location_node_id`/`custodian_membership_id` or append `2C-T21`; (c) Workplace employee moves (`3I`) touching serialized assets must link to or invoke governed `3B` transfer controls. |
| `BR-3B-07` | Safety & Transit Locking | An asset with `availability_state = 'in_transit'` cannot enter a second transfer; an asset linked to an active Permit to Work / LOTO isolation (`3R`) cannot be transferred or decommissioned until LOTO is cleared. |
| `BR-3B-08` | Disposal & Non-Deletion Guard | An asset transitioning to `disposed` requires independent maker-checker approval (`FD-DEC-011`), suspends active `2C-T50` PM targets, and blocks new reactive WOs. Any asset with linked WOs, PPMs, Inspections, Incidents, Financial Records, or `legal_hold = TRUE` is **strictly non-deletable** (soft-archive only). |
| `BR-3B-09` | Engineering RUL vs. Accounting Depreciation Separation | Condition-adjusted engineering Remaining Useful Life (`2C-T19.remaining_life_months` & Lifecycle Planner `FD-DEC-010`) MUST be modelled and displayed independently from Finance accounting depreciation / Net Book Value (`2C-T24` `TPL-07F`). Exact RUL/escalation formulas remain parameterized per account pending `OD-18` (zero hardcoded legal/accounting rates). |
| `BR-3B-10` | Finance Isolation (`TPL-07F`) | Any role lacking explicit Finance Asset permission MUST receive zero `2C-T24` rows and zero redacted financial aggregates in UI, REST APIs, reports, or exports. |

---

## 9. Exceptions, Edge Cases, Failure Recovery & Idempotency

| Scenario | System Behaviour & Recovery Mechanism |
|---|---|
| **Partial Delivery / Missing or Damaged Item in Bulk Transfer** | Governed deterministically by the bulk partial-receipt policy approved under **`FD-DEC-007` (`Open — Decision Required`)**: under **Sub-Option 7A (All-or-Nothing)**, any missing/damaged/blocked item prevents transfer completion until resolved (`0` `2C-T19`/`2C-T21` updates committed); under **Sub-Option 7B (Per-Item Partial Receipt)**, verified `received_ok` items commit together in one atomic DB transaction (`2C-T19`+`2C-T21`) while missing/damaged items enter explicit `exception_held` / `transfer_exception` state (blocking silent loss and notifying Asset Manager + Security/FM Manager). |
| **Mid-Transaction Lock Failure on Bulk Transfer (`AT-3B-23`)** | If an asset acquires an active `3R` PTW/LOTO isolation lock (`LEG-QHSE-04`/`LEG-QHSE-05`) or concurrent edit between approval and receipt commit, deterministic execution follows the policy approved in **`FD-DEC-007`**: **(Sub-Option 7A — All-or-Nothing)** entire receipt confirmation rolls back cleanly (`0` assets moved, `0` `2C-T21` rows) returning conflicting asset ID & LOTO reason; **(Sub-Option 7B — Per-Item Partial Receipt)** passing items commit atomically together while the blocked item enters `exception_held` (never silently marked received and never half-updated per item). |
| **Asset with Attached Meters Relocated** | Transfer wizard detects linked `2C-T28 meters` (`asset_id`) and forces explicit choice per meter: `Move Meter with Asset` (updates meter `site_id`/`location_node_id`) or `Detach Meter at Source Location` (closes meter-asset link with `effective_to` preserving historical readings). |
| **Re-Tagging Physical Asset Labels** | Changing `asset_tag` logs old/new tag in `2D-T45 audit_logs` and keeps the immutable QR URI token (`tracking_identifier`) working seamlessly so existing physical labels do not silently 404 until replaced. |
| **Duplicate Submit / Network Retry** | Transfer submission, receipt confirmation, disposal approval, and condition-to-WO spawning require client `idempotency_key`; retries return the original result without duplicate `2C-T21` ledger entries or duplicate `2C-T36` WOs. |
| **Concurrent Asset Edits** | Optimistic concurrency (`2C-T19.version`, `2C-T22.version`, `2C-T24.version`) rejects stale overwrites with `409 OPTIMISTIC_LOCK_CONFLICT`. |
| **Orphaned Custodian / Terminated Vendor** | Deactivating a custodian user or expiring a vendor contract triggers an "Unassigned Asset Custody / Expiring Contract" exception queue rather than cascading nulling or record deletion. |

---

## 10. Screens, Views, Navigation & Cross-Module Entry/Exit Points

All **4 M04 Blueprint pages (`4.4.1`–`4.4.4`)** comprising **5 registered route patterns** below are verified directly against `src/config/routes.ts` (`4.4.3` is a dual-route page registering both `/app/assets/new` and `/app/assets/:assetId/edit`; all `5` currently render `PlannedFeaturePage.tsx`).

| Blueprint Page Code | Registered Route (`src/config/routes.ts`) | Role in Domain `3B` | Current App Status (`src/`) | Key Capabilities & Deep Links |
|---|---|---|---|---|
| `4.4.1` | `/app/assets` (`Asset Register`) | Master register + toggleable Asset Hierarchy tree view + quick filters (site, category, status, criticality, condition, statutory due) + bulk actions (Initiate Bulk Transfer, Launch Condition Campaign, Export, Import). | Placeholder (`PlannedFeaturePage.tsx`) | Opens `/app/assets/:assetId`, `/app/assets/new`, and `/app/locations/:locationId/floor-plan`. |
| `4.4.2` | `/app/assets/:assetId` (`Asset Profile`) | **Single Source of Truth 360° Asset Workspace** with role-gated tabs: Overview & Specs (`2C-T19`/`2C-T22`), Hierarchy & Systems (`2C-T19` + `FD-DEC-006`), Location & Floor Plan (`3A`), Transfers & History (`2C-T20`/`2C-T21`), Work Orders (`3C`), PPM (`3D`), Meters (`4.4.4`), Condition & Inspections (`3H`), Safety/PTW/Incidents (`3R`), Warranties/Insurance (`2C-T23`/`2C-T27`), Financials (`2C-T24` — `TPL-07F` hidden for non-Finance), Lifecycle & Projects (`3I`), Documents (`3K`), Audit (`2D-T45`). | Placeholder (`PlannedFeaturePage.tsx`) | Bidirectional `RecordLink` navigation to `/app/work-orders/:workOrderId`, `/app/maintenance/pm-plans`, `/app/assets/:assetId/meters`, `/app/inspections/:inspectionId`, `/app/projects/:projectId`, `/app/safety/permits`, `/app/locations/:locationId/floor-plan`. |
| `4.4.3` | `/app/assets/new` & `/app/assets/:assetId/edit` (`Create / Edit Asset`) | Category-driven dynamic multi-step wizard (`2F-T22`): Core Identity & Location → Category Technical Specs (`2C-T22` + Custom Fields) → Custody/Vendor/Warranty/Statutory → Optional Finance (`TPL-07F` gated). | Placeholder (`PlannedFeaturePage.tsx`) | Validates uniqueness & site-location alignment; links to `/app/assets/:assetId` on save. |
| `4.4.4` | `/app/assets/:assetId/meters` (`Meters & Readings`) | Asset meter sub-register showing runtime hours, cycles, energy submeters, calibration due dates, and readings trend. | Placeholder (`PlannedFeaturePage.tsx`) | Cross-links to M12 `/app/energy/meters` (`3P`) and M05 `/app/maintenance/pm-plans` (`3D`). |
| *Workstream 4 Navigation Proposals (No M15)* | *Sub-views inside M04 (`/app/assets/transfers`, `/app/assets/condition`, `/app/assets/lifecycle`)* | Dedicated operational workbenches for Controlled Transfers, Condition Survey Campaigns, and Asset Lifecycle Planner inside **Module 04** (preserving the locked 14-module structure). | Not yet registered in `src/config/routes.ts` (Workstream 4 route extension candidate) | Links seamlessly to `/app/assets/:assetId` and `/app/projects/:projectId`. |

---

## 11. Field-Level Functional Data Dictionary

### 11.1 Core Asset (`2C-T19 assets` — Selected Functional & Governance Fields)

| Field Group | Verified Stage 2 Columns (`2C-T19`) | Req? | Validation / Ownership | Sensitivity / FLS |
|---|---|---|---|---|
| **Identity & Tagging** | `asset_tag`, `name`, `description`, `manufacturer`, `model`, `manufacturer_part_number`, `serial_number`, `tracking_identifier` | `asset_tag`, `name` Req | `asset_tag` unique per `account_id` (`BR-3B-01`); `tracking_identifier` immutable QR token. | `TPL-07` |
| **Classification & Hierarchy** | `category_id`, `asset_class`, `subcategory_code`, `parent_asset_id`, `path_ids`, `depth` | `category_id` Req | Acyclic parent tree (`BR-3B-03`); `path_ids`/`depth` server-maintained. | `TPL-07` |
| **Location & Spatial** | `site_id`, `location_node_id`, `functional_location_code`, `installation_position` | `site_id`, `location_node_id` Req | Same-site invariant (`BR-3B-02`); changes post `2C-T21`. | `TPL-07` |
| **Lifecycle & Condition** | `status`, `availability_state`, `criticality`, `criticality_score`, `condition_code`, `manufactured_on`, `purchased_on`, `installed_at`, `commissioned_at`, `remaining_life_months` | `status`, `availability_state` Req | Governed state machine (`§7.1`); changes post `2C-T20`. | `TPL-07` |
| **Custody, Commercial & Statutory** | `ownership_type`, `owner_team_id`, `custodian_membership_id`, `vendor_organisation_id`, `contract_id`, `default_job_plan_id`, `regulatory_register_ref`, `last_statutory_exam_at`, `next_statutory_exam_at`, `erp_reference` | Optional / Policy-driven | Statutory dates drive compliance alerts (`3H`); `erp_reference` supports ERP sync. | `TPL-07` + FLS on `erp_reference` |
| **Federation & Governance** | `executing_account_id`, `collaboration_grant_id`, `record_classification`, `approval_state`, `retention_policy_code`, `legal_hold`, `archived_at`, `version` | System-managed | Server-stamped on federated writes; `legal_hold` blocks purge; `version` optimistic lock. | Server-controlled |

### 11.2 Technical Specs, Warranties, Insurance & Finance-Restricted Sub-Records

| Table | Key Verified Stage 2 Columns | Functional Rule | RLS / FLS Template |
|---|---|---|---|
| `2C-T22 asset_technical_specs` | `technical_template_code`, `rated_capacity`, `capacity_unit`, `design/operating_pressure`, `design_temperature_min/max`, `voltage_v`, `phase_count`, `frequency_hz`, `power_kw`, `current_a`, `refrigerant_type`, `refrigerant_charge_kg`, `ip_rating`, `hazardous_area_rating`, `bms_point_map_json`, `engineering_document_set_id` | Category-driven requiredness via `2C-T18.attributes_schema_json` / `2F-T22`; `refrigerant_type`/`charge_kg` feed F-Gas/sustainability reporting (`3P`); `hazardous_area_rating` alerts `3R` PTW. | `TPL-07` |
| `2C-T23 asset_warranty_records` | `warranty_type`, `warranty_provider_organisation_id`, `contract_id`, `warranty_reference`, `starts_on`, `ends_on`, `coverage_scope`, `claim_limit_amount`, `claim_currency`, `document_id` | `ends_on >= starts_on`; 60/30/7-day expiry alerts; WO screen highlights active warranty to avoid paying third parties for covered repairs. | `TPL-07` (FLS optional on `claim_limit_amount`) |
| `2C-T27 asset_insurance_records` | `insurer_organisation_id`, `policy_reference`, `coverage_type`, `insured_value`, `currency_code`, `starts_on`, `expires_on`, `exclusions`, `document_id` | `expires_on >= starts_on`; expiry alerts to Risk/Insurance Owner. | `TPL-07` (FLS restricted on `insured_value`) |
| `2C-T24 asset_financial_records` | `finance_asset_number`, `acquisition_cost`, `currency_code`, `base_acquisition_cost`, `capitalized_on`, `capital_cost_centre_id`, `purchase_order_id`, `depreciation_method`, `useful_life_months`, `residual_value`, `net_book_value`, `valuation_date`, `decommissioned_on`, `disposal_method`, `disposal_proceeds`, `erp_sync_state` | Multi-currency FX normalization via `2E-T01 iso_currencies`; completely separated from engineering condition/RUL (`BR-3B-09`). | **`TPL-07F` (Finance Restricted — zero exposure to non-Finance roles)** |

---

## 12. Search, Filtering, Saved Views, Sorting & Bulk Actions

- **Full-Text & Faceted Search:** Search across `asset_tag`, `name`, `serial_number`, `manufacturer`, `model`, `functional_location_code`, `regulatory_register_ref`, and indexed Custom Fields (`2D-T57` / `2F-T27`).
- **Faceted Filters:** Site, 5-level Location subtree, Asset Category subtree (`path_ids`), `asset_class`, `status`, `availability_state`, `criticality`, `condition_code`, `owner_team_id`, `custodian_membership_id`, `warranty_expiring_within`, `statutory_exam_overdue`, and `has_open_wo`.
- **Saved Views (`2C-T07..T08`):** Role-scoped saved asset registers (e.g., "Critical HVAC Assets — Condition Poor/Critical", "Statutory Exam Due <30 Days", "Assets In Transit").
- **Governed Bulk Actions:** (1) Initiate Bulk Controlled Transfer (`FD-DEC-007`); (2) Launch Bulk Condition Survey Campaign; (3) Batch Print QR/Barcode Labels; (4) Bulk Category/Owner-Team Reassignment (audited); (5) Role-filtered CSV/XLSX Export (strictly stripping `2C-T24` for non-Finance roles).

---

## 13. Mobile & Field-User Behaviour (`LEG-PLT-03`, `OD-17`)

- **Mobile-First QR Scanning (`LEG-AST-02`):** Smartphone camera scans physical QR/barcode label → resolves `tracking_identifier` → authenticates & checks `RouteGuard` → opens mobile-optimized Asset Profile card showing: Asset Name/Tag, Exact Location (+ "Locate on Floor Plan" button), Active Safety/PTW/Hazard Banner, Criticality/Condition badge, Quick Actions (`Raise WO`, `Log Meter Reading`, `Start Condition Survey`, `Confirm Transfer Receipt`, `View O&M Manual`).
- **Mobile Condition Survey Execution:** Guided single-column touch checklist with inline camera photo capture, condition grade selector, defect severity picker, and draft auto-save.
- **Offline Boundary (`OD-17`):** Online responsive web is baseline; if offline mobile execution is approved in Workstream `3G`, cached read-only asset summary cards for assigned site WOs and queued condition survey/photo drafts sync via idempotent background queue (`2F-T34`) with optimistic-lock conflict review on reconnect.

---

## 14. Integration, Import/Export, External Service & Portability Boundaries

- **ERP / Fixed Asset Register Sync (`OD-07`):** Bidirectional/inbound sync via `2D-T54..T55` (`integration_endpoints`/`integration_runs`) using `2C-T19.erp_reference` and `2C-T24.finance_asset_number` / `erp_sync_state`. FacilityFlow remains authoritative for operational location, condition, maintenance, and custody; ERP remains authoritative for statutory GL depreciation where integrated.
- **BMS / IoT / Telemetry Mapping:** `2C-T22.bms_point_map_json` and `2C-T28 meters` map physical plant to BMS/IoT points for runtime/alarm/energy ingestion (`3P`, `OD-07`).
- **COBie / BIM Asset Handover Import:** Structured import mapping (`2D-T58 data_import_jobs`) ingests COBie `Component` / `Type` / `Space` spreadsheets from capital handover (`3L` Mobilization) with dry-run validation.
- **Deployment Portability:** QR label generation, CSV/XLSX import/export, lifecycle forecast calculations, and document storage operate identically across Shared Cloud, Dedicated Cloud, and On-Premise.

---

## 15. Notifications, Reminders, Escalations & Audit Events

| Trigger Event | Recipients | Audit Record Written |
|---|---|---|
| Asset created / core identity edited / re-tagged | Asset Manager (on high-criticality edits) | `2D-T45 audit_logs` (`asset.created`, `asset.updated`, `asset.retagged`) |
| Status / availability / condition changed | Asset Manager, Planner (if `faulted`/`out_of_service`) | Immutable `2C-T20` (`TPL-10`) + `2D-T45` |
| Controlled Transfer submitted / approved / dispatched / received / exception | Requester, Approver, Receiving Custodian, Site FM Manager | `asset_transfers` audit + immutable `2C-T21` (`TPL-10`) on receipt + `2D-T45` |
| Warranty (`2C-T23`), Insurance (`2C-T27`), or Statutory Exam (`next_statutory_exam_at`) expiring | Asset Manager, Contract Manager, HSE/Compliance Officer | `2F-T30..T32` automation run event + notification |
| Disposal requested / approved / rejected | Asset Manager, Finance Controller, Independent Approver | `2D-T53 approval_decisions` + `2C-T20` + `2C-T24` + `2D-T45` |
| Unauthorized `2C-T24` access or SoD violation blocked | Security Admin | `2D-T45` security event |

---

## 16. Security, Tenant Isolation, RBAC, FLS, SoD & Stage 3 `v1.6` RLS Implications

- **Tenant Boundary Discipline:** Strictly **`account_id`** across all `2C-T18..T28` tables (`tenant_id` is never used as SaaS tenant boundary).
- **Stage 3 `v1.6` RLS Alignment (Protected Draft — Not Modified Here):**
  - `2C-T18 asset_categories`: **`TPL-11`** (Hybrid — platform defaults `account_id IS NULL` read-only + account-owned read/write).
  - `2C-T19 assets`, `2C-T22`, `2C-T23`, `2C-T25`, `2C-T26`, `2C-T27`, `2C-T28`: **`TPL-07`** (Hierarchy-Scoped — `account_id` + site scope + role/classification).
  - `2C-T24 asset_financial_records`: **`TPL-07F`** (Finance-Restricted — strictly blocks operational roles from reading/writing costs, NBV, depreciation, or disposal proceeds).
  - `2C-T20 asset_status_history` & `2C-T21 asset_location_history`: **`TPL-10`** (Append-Only Ledger — zero `UPDATE`/`DELETE` even for Account Admins).
- **Stage 3 `v1.6` Security Deltas to Review in Workstream 6:**
  1. **Proposed `DB-2` Tables RLS Templates:** `asset_transfers` & `asset_transfer_items` (`TPL-07` with source/destination site-scope & receiver-custodian verification), `asset_relationships` (`TPL-07`), `condition_assessments` & `condition_assessment_items` (`TPL-07`), `asset_lifecycle_plans` & `asset_lifecycle_interventions` (`TPL-07` for engineering fields + `TPL-07F` / `2F-T17` FLS gating for financial cost envelopes), `project_assets` (`TPL-07`).
  2. **Maker-Checker SoD (`2F-T19`):** Enforce non-self-approval on Controlled Asset Transfers (`FD-DEC-007`) and Asset Disposals/Write-Offs (`FD-DEC-011`).
  3. **Cross-Account Federation (`2A-T35..T37`):** Federated contractor access to `2C-T19`/`2C-T22` MUST explicitly deny `2C-T24`, transfers, and disposals, and stamp `executing_account_id` + `collaboration_grant_id` on every permitted write (`2C-T20`, `2C-T21`, `2C-T25`).
  4. **QR Deep-Link Protection:** Unauthenticated QR scan MUST never expose asset names, locations, or metadata prior to authentication and `TPL-07` authorization.

---

## 17. No-Code Capability Boundaries (Locked 10 Mandatory + 2 Supporting)

| No-Code Capability | Governed Use in Domain `3B` | Hard Guardrail (Non-Configurable Core) |
|---|---|---|
| **1. Visual Form Builder (`2F-T22`)** | Build category-specific Asset Intake & Technical Spec forms (e.g., HVAC Chiller vs. Lift vs. Fire Panel vs. Fleet Vehicle) with conditional visibility & validation. | Cannot remove mandatory `asset_tag`, `name`, `category_id`, `site_id`, `location_node_id`, or `status`. |
| **2. Page & Layout Builder (`2F-T23`)** | Configure role-specific Asset Profile layouts (Technician mobile card vs. Asset Manager workspace vs. Finance tab view). | Cannot render `2C-T24` (`TPL-07F`) financial widgets to unauthorized roles. |
| **3. Workflow Designer (`2D-T48..T53`)** | Configure multi-step approval chains for Asset Transfers (by criticality/inter-site), Condition Survey sign-off, and Asset Disposals (by NBV threshold). | Cannot bypass `2F-T19` SoD, LOTO lock checks, or immutable `2C-T20`/`2C-T21` appends. |
| **4. Business Rules Engine (`2F-T29`)** | Enforce category mandatory specs, criticality scoring formulas, condition-grade thresholds triggering mandatory risk review, and transfer eligibility rules. | Cannot disable `BR-3B-01` (tag uniqueness), `BR-3B-03` (acyclic tree), or `BR-3B-08` (non-deletion). |
| **5. Automation Builder (`2F-T30..T34`)** | Schedule warranty/insurance/statutory exam expiry notifications, auto-suspend `2C-T50` PM targets on asset disposal, and auto-flag `3A` pins on relocation. | Executes via portable `2F-T34` queue with causation depth limits and dead-letter handling (`2F-T33`). |
| **6. Custom Entity Builder (`2F-T25..T28`)** | Provisional baseline for specialist non-serialized Furniture inventories (`OD-03`), Fleet fuel/driver logs (`OD-02`), or Key registers (`OD-04`), linked to `2C-T19` via `2F-T28.target_asset_id`. | Never duplicates core maintained MEP assets (`2C-T19`); stays within 14 approved modules. |
| **7. Report & Dashboard Designer** | Build portfolio asset health, statutory compliance, condition backlog, reliability (MTBF/MTTR), and lifecycle capital demand dashboards. | Respects `TPL-07` & `TPL-07F` RLS on every query and export. |
| **8. Permissions Configuration (`2F-T14..T19`)** | Configure fine-grained asset actions (transfer initiation/approval, disposal approval, condition approval) and FLS (`2F-T17`) on financial/insurance fields. | Server-side RLS (`TPL-07F`, `TPL-10`) remains non-overridable. |
| **9. Configuration Publishing (`2F-T02..T10`)** | Draft, validate, publish, and roll back category forms, condition scales, and asset rules safely. | Config-only rollback preserves all captured operational asset data & history ledgers intact. |
| **10. Multi-Tenant Configuration (`2F-T11..T13`)** | Account-level asset category trees (`2C-T18` `TPL-11`), condition rating scales, and lifecycle escalation defaults with platform template inheritance. | Strict `account_id` isolation. |
| *Supporting: List & View / Document & Notification Templates* | Saved asset registers & QR label print templates (`2F-T35`); transfer dispatch notes, disposal certificates, and expiry reminder templates (`2F-T36`). | Templates cannot expose FLS-redacted fields to unprivileged recipients. |

---

## 18. Stage 2 Database Reconciliation & Provisional Database Impact (`DB-0`–`DB-4`)

*All proposals below are strictly pre-database candidates for Workstream 5 review. Zero SQL/DDL is authored or approved here.*

| Candidate ID | Provisional Class | Existing Stage 2 Table(s) Inspected | Gap / Rationale | Proposed Workstream 5 Action |
|---|---|---|---|---|
| `DB-3B-01` | **`DB-0` / `DB-1`** | `2C-T18..T28` (`11` tables), `2D-T45..T64`, `2F-T22..T30` | Core asset register, categories, technical specs, warranties, insurance, finance (`TPL-07F`), failures, reliability, meters, and immutable status/location ledgers (`TPL-10`) are already well-modelled in Stage 2. | Verify case-insensitive unique index on `(account_id, lower(asset_tag))` (`FD-DEC-008`) & lifecycle status check enums (`DB-1`). |
| `DB-3B-02` | **`DB-2` Candidate** | `2C-T21 asset_location_history` (ledger only) | `2C-T21` records completed moves but cannot orchestrate multi-step single/bulk **Controlled Asset Transfers** (`draft → approved → in_transit → received`, `LEG-AST-06`, `FD-DEC-007`). | Propose controlled Stage 2 BCR: `asset_transfers` + `asset_transfer_items` tables posting immutable rows to `2C-T21` (`transfer_id` FK link). |
| `DB-3B-03` | **`DB-2` Candidate** | `2C-T19.parent_asset_id` (single tree only) | Single physical parent tree cannot represent M:N MEP system topology (`serves_location`, `fed_by_asset`, `backup_for_asset`, `LEG-AST-03`, `FD-DEC-006`). | Propose controlled Stage 2 BCR: `asset_relationships` join table. |
| `DB-3B-04` | **`DB-2` Candidate (Coordinated `3B`/`3H` — Open `FD-DEC-009`)** | `2D-T02..T07` (generic inspections) + `2C-T19.condition_code` | Generic inspection responses lack structured condition grading scales, defect remediation cost estimates, RUL impact, and FCI/BCI trending. **Single-owner boundary:** `3B` owns asset-specific condition (`2C-T19 assets`); `3H` owns building/location condition (`2B-T06 location_nodes`). | Jointly evaluate with `3H` in Workstream 5 (`FD-DEC-009`): reusable rating-scale catalogue with either shared typed-FK tables (`asset_id` vs. `location_node_id` + mutual-exclusion CHECK — zero unconstrained polymorphic FK) or separate typed tables (`asset_condition_assessments` vs. `building_condition_assessments`). |
| `DB-3B-05` | **`DB-2` Candidate (Shared `3B`/`3I`)** | `2C-T24`, `2C-T26`, `2D-T23`, `2D-T26` | Zero Stage 2 tables exist for multi-year **Asset Lifecycle Plans / Replacement Forecast Scenarios** (`LEG-AST-12`, `LEG-CMP-01`, `OD-18`, `FD-DEC-010`) or M:N multi-asset capital projects (`LEG-AST-08`). | Jointly evaluate with `3I` in Workstream 5: `asset_lifecycle_plans`, `asset_lifecycle_interventions`, and `project_assets`. |
| `DB-3B-06` | **`DB-4` (Pending `OD-02`/`OD-03`)** | `2C-T19` + `2F-T25..T28` Custom Entities | Specialist Fleet (`LEG-OPS-02`) and Furniture (`LEG-OPS-03`) depth undecided (`FD-DEC-012`). | Resolve `OD-02`/`OD-03` in Workstream `3J` & 4 before proposing any specialist tables. |

---

## 19. Cross-Domain Dependencies & Interface Contracts

Domain `3B` implements the eight governed interface contracts catalogued in `docs/requirements/FacilityFlow_Workstream3_Domain_Dependencies_and_Interfaces.md` (`§4.2`):
- **`IF-3B-01` (`3B` ↔ `3C` Work Orders)** · **`IF-3B-02` (`3B` ↔ `3D` PPM)** · **`IF-3B-03` (`3B` ↔ `3H` Condition/Inspections)** · **`IF-3B-04` (`3B` ↔ `3I` Capital Planning/Projects)** · **`IF-3B-05` (`3B` ↔ `3P` Meters/Utilities)** · **`IF-3B-06` (`3B` ↔ `3N` Equipment Booking & `3F` Stock — strict anti-conflation)** · **`IF-3B-07` (`3B` ↔ `3R` Safety/PTW/Incidents, `3Q` Service Requests & `3K` Documents)** · **`IF-3B-08` (`3B` ↔ `3M` Governance, `3L` Mobilization & `3J` Vendors/Workforce)** · plus **`IF-3A-02` (`3B` ↔ `3A` Floor Plan spatial pins)**.

---

## 20. Data Migration, Bulk Import & Operational Readiness Requirements

1. **Governed Bulk Asset Onboarding (`2D-T58 data_import_jobs`):** Supports CSV/XLSX/COBie templates with mandatory dry-run validation checking `asset_tag` uniqueness, valid `category_id`, valid `site_id` + `location_node_id` pairing, acyclic `parent_asset_id` ordering (parents before children), and category technical spec schemas.
2. **Initial Baseline Ledgers:** Bulk import writes initial baseline `2C-T20` (`imported / active`) and `2C-T21` (`initial_registration`) rows with `data_import_job_id` provenance so audit lineage starts cleanly on Day 1.
3. **Finance Import Segregation:** Separate `TPL-07F`-protected import template for `2C-T24` financial valuations so operational onboarding teams never handle restricted accounting numbers.
4. **Mobilization Readiness (`3L`):** Publishes readiness KPIs (`% of critical assets tagged & verified`, `% with O&M docs linked`, `% with statutory exam dates populated`, `% pinned on published floor plans`).

---

## 21. Performance, Scale & Operational Constraints

- **Target Scale Envelope:** Support `500,000+` assets per enterprise account, `2,500+` rows per bulk import batch, `100+` assets per bulk Controlled Transfer, and `10-year` multi-scenario lifecycle forecasts across `50,000+` portfolio assets.
- **Query Patterns:** Index `2C-T19` by `(account_id, site_id, location_node_id)`, `(account_id, category_id)`, `path_ids` (hierarchy subtree queries), `(account_id, status, criticality)`, and `(account_id, next_statutory_exam_at)`.
- **Asynchronous Heavy Jobs:** Bulk imports (`2D-T58`), portfolio-wide 10-year lifecycle forecast scenario recalculations (`FD-DEC-010`), and batch QR label PDF generation execute asynchronously via `2F-T34 execution_job_queue`.

---

## 22. Acceptance Criteria & Scenario Traceability

Domain `3B` is verified by **`24` detailed Given/When/Then acceptance scenarios** (`AT-3B-01` through `AT-3B-24`) in `docs/requirements/FacilityFlow_Expanded_Operations_Acceptance_Catalogue.md` (`§3`), covering:
- **Asset Register, Technical Depth, QR & Hierarchy (`AT-3B-01`–`AT-3B-06`)**
- **Warranty/Custody, Location History & Controlled Transfers (`AT-3B-07`–`AT-3B-11`)**
- **Cross-Module Links, Lifecycle Disposal, Condition Surveys & Lifecycle Forecast (`AT-3B-12`–`AT-3B-15`)**
- **Security (`TPL-07F`), Unauthenticated QR, Cross-Account Federation & Immutability (`AT-3B-16`–`AT-3B-18`, `AT-3B-21`)**
- **Bulk Import, Idempotency/Retry, No-Code Publish/Rollback, Bulk Transfer LOTO Failure Recovery (`AT-3B-23`: `LEG-AST-06`/`FD-3B-06`, interfacing `LEG-QHSE-04`/`05`, parameterized by `FD-DEC-007`) & Equipment Booking Anti-Conflation (`AT-3B-24`: `LEG-AST-09`/`05`/`06`/`FD-3B-08`, interfacing `LEG-BKG-04`/`06`/`07`, `LEG-PPM-04`/`23`) (`AT-3B-19`, `AT-3B-20`, `AT-3B-22`, `AT-3B-23`, `AT-3B-24`)**
- **Current Runtime Execution Status:** **`0 / 24` Executed — `Not Verified`**.

---

## 23. Open Decisions & Recommended Options

Full decision definitions and statuses are tracked in `docs/requirements/FacilityFlow_Workstream3_Decision_Register.md`:
- **`OD-18` (`Open — Decision Required`):** RUL calculation, condition-driven replacement rules, multi-year scenario modelling, and depreciation boundaries.
- **`OD-19` (`Provisional Baseline Proposed`):** Cross-account asset transfers prohibited inside operational transfer engine; formal disposal/handover export + target onboarding required unless federation grant model is explicitly approved.
- **`OD-02`, `OD-03`, `FD-DEC-012` (`Open — Decision Required`):** Fleet & Furniture/Workplace IT modelling depth (native `2C-T19` vs. Custom Entity `2F-T25..T28` vs. external integration).
- **`FD-DEC-006` (`Provisional Baseline: Option B`):** Single physical parent tree on `2C-T19` + `asset_relationships` for MEP system topology.
- **`FD-DEC-007` (`Open — Decision Required`):** Table model provisional baseline **Option B** (`asset_transfers` + `asset_transfer_items` posting immutable rows to `2C-T21`); **Bulk Partial-Receipt Policy (`Sub-Option 7A` All-or-Nothing vs. `Sub-Option 7B` Per-Item Partial Receipt)** remains explicitly **`Open — Decision Required`** and governs deterministic execution of `AT-3B-23`.
- **`FD-DEC-008` (`Provisional Baseline: Option A`):** Account-scoped case-insensitive `asset_tag` uniqueness + immutable QR URI `tracking_identifier`.
- **`FD-DEC-009` (`Open — Decision Required`):** Single-owner condition boundary (`3B` owns asset condition targeting `2C-T19`; `3H` owns building/location condition targeting `2B-T06`) with reusable rating-scale catalogue; physical shared typed-FK vs. separate table schema realization remains Open for `3H` & Workstream 5 (zero unconstrained polymorphic FK).
- **`FD-DEC-010` (`Open — Decision Required`):** Joint `3B`/`3I` `asset_lifecycle_plans` + `asset_lifecycle_interventions` + `project_assets` schema.
- **`FD-DEC-011` (`Provisional Baseline: Option B`):** Strict soft-archive non-deletion + maker-checker disposal approval + automatic PM target suspension.

---

## 24. Assumptions, Risks & Constraints

- **Assumptions:** Canonical 5-level locations (`2B-T06`) and roles/organisations (`2A-T01..T26`) exist prior to asset commissioning; `2E-T01 iso_currencies` governs multi-currency financial records.
- **Key Risks:**
  1. *Finance Data Leakage Risk:* Failure to consistently enforce `TPL-07F` across Asset Profile APIs, Lifecycle Planner aggregations, and CSV exports would expose sensitive acquisition/NBV data to operational/contractor roles.
  2. *Transfer vs. Move vs. Booking Conflation:* Blurring `3B` Controlled Asset Transfers, `3I` Workplace Moves, `3F` Stock Transfers, and `3N` Equipment Bookings corrupts custody and financial audit trails.
  3. *Lifecycle Math Over-Assumption (`OD-18`):* Hardcoding fixed inflation rates or statutory depreciation rules before Product Owner confirmation of `OD-18` would invalidate multi-country/multi-account deployments.
- **Constraints:** Zero Module 15; zero SQL/DDL in Workstream 3; Stage 3 `v1.6` remains Draft until consolidated Workstream 6 review.

---

## 25. Implementation Handoff Notes (Design-Only — No Code or SQL)

1. **Milestone Alignment:** Target **Milestone 3** (Module 04 Asset Management — Pages `4.4.1`–`4.4.4`) for core register, technical depth, hierarchy, QR, location history, and controlled transfers; coordinate Condition Surveys (`3H` Milestone 4) and Lifecycle Planner (`3I` Milestone 7) with their respective modules without creating a 15th module.
2. **Pre-Implementation Gates Required:** (a) Resolve `OD-18`, `OD-19`, `FD-DEC-006..011`; (b) Approve consolidated Workstream 5 Stage 2 BCR (`asset_transfers`, `asset_relationships`, `condition_assessments`, `asset_lifecycle_plans`, `project_assets`); (c) Approve Workstream 6 Stage 3 RLS (`TPL-07F` + proposed tables) & SoD policy review; (d) Implement `buildRoute()` / `RecordLink` / `RouteGuard` (`NC-GAP-16`).
3. **Verification Gate:** All `24` `AT-3B-*` acceptance scenarios must pass automated API, RLS, FLS, SoD, cross-account federation, and transaction-rollback tests prior to production sign-off.

---

## 26. Revision History & QA Sign-Off Record

| Version | Date | Author | Summary of Changes | QA Verification Status |
|---|---|---|---|---|
| `v1.0` | `2026-12-11` | Workstream 3 Batch 1 Execution | Initial complete 26-section Functional Specification for Domain `3B` (`LEG-AST-01..13`, `12` `FD-3B-*` requirements, Stage 2 `2C-T18..T28` & Stage 3 `v1.6` reconciliation, `24` `AT-3B-*` scenarios). | GFM §4.10 structural table check, Stage 2 blueprint column verification, route check, and zero-SQL check executed in Batch 1 QA (recorded in `Working File v2.0`). |
| `v1.1` | `2026-12-12` | Workstream 3 Batch 1 Independent Review & Correction | Corrected M04 route-count wording (`§1`, `§10`) to exact `4` Blueprint pages (`4.4.1`–`4.4.4`) / `5` registered route patterns matching `src/config/routes.ts`; updated `§9` & `§23` `FD-DEC-007` with explicit unresolved bulk partial-receipt sub-decision (`Sub-Option 7A` vs. `7B`) governing `AT-3B-23`; clarified `§6`/`§18`/`§23` `FD-DEC-009` single-owner boundary (`3B` asset condition vs. `3H` building condition, zero unconstrained polymorphic FK); aligned `§1` & `§22` interfacing links (`LEG-QHSE-05`, `LEG-BKG-06`/`07`, `LEG-PPM-04`). | Re-verified in Batch 1 `v1.1` independent structural, semantic, blueprint, route, and baseline QA (recorded in `Working File v2.1`). |

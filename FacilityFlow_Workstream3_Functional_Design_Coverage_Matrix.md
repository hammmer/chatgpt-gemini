# FacilityFlow — Workstream 3 Functional Design Coverage Matrix

**Document Version:** `v1.1` *(Batch 0 Full 169-ID Allocation + Batch 1 Domains `3A` & `3B` Corrected & Independently Re-Reviewed)*  
**Status:** Draft for Functional Review — Supplemental Workstream 3 Traceability Matrix  
**Workstream Authority:** `docs/requirements/FacilityFlow_Pre_Database_Requirements_Reconciliation_and_Design_Plan_v0.4.md`  
**Protected Phase 1 Traceability Baseline:** `docs/requirements/FacilityFlow_Legacy_Requirements_vs_Application_Traceability_Matrix.md` (`v1.2` — Frozen, Unmodified)  
**Protected Requirement Register:** `docs/requirements/Legacy_CAFM_Requirements_Register.md` (`v1.0` — `169` unique `LEG-*` IDs, `18` families, `23` `OD-*` decisions — Frozen, Unmodified)  
**Date Created:** `2026-12-11` | **Last Updated:** `2026-12-12`  
**Governance Boundary:** Supplements (never overwrites) Phase 1 `Matrix v1.2`. Tracks functional specification depth across Workstream `3A–3R`. Live runtime / PostgreSQL / RLS / automated test execution remains **`169 / 169 Not Verified`**. Does **not** authorize Stage 2 schema changes, SQL/DDL, code edits, or Stage 4 start.

### Revision History

| Version | Date | Summary of Changes |
|---|---|---|
| `v1.0` | `2026-12-11` | Initial Batch 0 169-ID allocation across `3A–3R` and Batch 1 (`3A` & `3B`) detailed traceability. |
| `v1.1` | `2026-12-12` | Independent Review Corrections B, E, F.1–F.3: removed `AT-3B-23` from `LEG-AST-03` and mapped `AT-3B-23` to `LEG-AST-06` (interfacing `LEG-QHSE-04`/`LEG-QHSE-05`); aligned `AT-3B-24` across `LEG-AST-05`/`06`/`09` (interfacing `LEG-BKG-04`/`06`/`07`, `LEG-PPM-04`/`23`); added `§2.1` scope-alignment notes for `3I`/`3P`, `3K` vs. Package 2A/Stage 3, `3L` M08/M10, and `3B`/`3H` condition ownership without altering any `169` primary allocations or `Plan v0.4`. |

---

## 1. Workstream 3 Coverage Vocabulary

Workstream 3 tracks **Functional Specification Coverage** separately from Phase 1's Application/Architecture/Stage 2/Stage 3/Runtime evidence layers:

- **`Specified — Complete`**: All mandatory business rules, workflows, data contracts, security/No-Code boundaries, and acceptance scenarios are fully specified in the domain's 26-section specification, with no blocking functional ambiguity remaining (standard Workstream 5/6 engineering gates still apply).
- **`Specified — Partial`**: Core functional design is specified in detail in the domain specification, but specific behaviours, schemas, or deployment choices remain gated on documented open decisions (`OD-*` / `FD-DEC-*`) or cross-domain alignment in a later batch.
- **`Decision Required`**: Functional specification cannot be finalized until a blocking business-meaning or scope decision (e.g., `OD-01` `CAI Module`) is resolved by the Product Owner.
- **`Deferred to Workstream 4/5/6`**: Architectural, database BCR, or security-hardening realization is explicitly deferred to Workstream 4 (Architecture), Workstream 5 (Database Impact), or Workstream 6 (Security/RLS).
- **`Not Applicable (justified)`**: Requirement is confirmed out of functional deep-dive scope with explicit written justification (none currently; all `169` IDs are allocated to `3A–3R`).
- **`Pending (Batch N)`**: Requirement is allocated to its authoritative Workstream 3 domain and awaiting its scheduled batch (`Batch 2`–`Batch 7`).

---

## 2. Batch 0 Master Allocation Summary Across Domains `3A–3R` (`169 / 169` Unique `LEG-*` IDs)

| Domain | Domain Title | Batch | Primary `LEG-*` IDs | Primary Count | Secondary / Interfacing `LEG-*` IDs | Current Batch Status | Specification Coverage Summary |
|---|---|---|---:|---:|---|---|---|
| **`3A`** | Drawing-Centric CAFM, As-Builts & Spatial Information | **Batch 1** | `LEG-CAD-01..04` | `4` | `LEG-SPC-01`, `LEG-SPC-03`, `LEG-AST-05`, `LEG-OPS-03`, `LEG-CMP-03`, `LEG-CMP-04`, `LEG-UTL-02`, `LEG-PLT-02`, `LEG-PLT-03` | **COMPLETE (Batch 1)** | `4` `Specified — Partial` (gated on `OD-08`, `OD-03`, `FD-DEC-001..005`) |
| **`3B`** | Asset Management, Information Depth, Transfer, Condition & Lifecycle | **Batch 1** | `LEG-AST-01..13` | `13` | `LEG-OPS-02`, `LEG-OPS-03`, `LEG-WO-05`, `LEG-WO-06`, `LEG-PPM-04`, `LEG-PPM-15`, `LEG-PPM-23`, `LEG-CMP-01`, `LEG-CMP-02`, `LEG-BKG-04`, `LEG-BKG-05`, `LEG-BKG-06`, `LEG-BKG-07`, `LEG-UTL-02`, `LEG-QHSE-04`, `LEG-QHSE-05`, `LEG-CS-06` | **COMPLETE (Batch 1)** | `7` `Specified — Complete` · `6` `Specified — Partial` (gated on `OD-18`, `OD-19`, `FD-DEC-006..012`) |
| `3C` | Work Orders & Reactive Maintenance | Batch 2 | `LEG-WO-01..15` | `15` | `LEG-CAD-04`, `LEG-AST-07`, `LEG-SLA-01..18`, `LEG-STK-03..05`, `LEG-QHSE-04`, `LEG-CS-06` | Pending (Batch 2) | `15` `Pending (Batch 2)` |
| `3D` | PPM Scheduling, Triggers, Procedures & 52-Week Gantt | Batch 2 | `LEG-PPM-01..23` | `23` | `LEG-AST-07`, `LEG-WO-07`, `LEG-QHSE-04`, `LEG-BKG-06`, `LEG-UTL-02` | Pending (Batch 2) | `23` `Pending (Batch 2)` |
| `3E` | Priority & 4-Stage SLA Engine | Batch 2 | `LEG-SLA-01..18` | `18` | `LEG-WO-15`, `LEG-CS-05`, `LEG-PLT-06` | Pending (Batch 2) | `18` `Pending (Batch 2)` |
| `3F` | Stock Control, Inventory & Procurement | Batch 3 | `LEG-STK-01..07` | `7` | `LEG-WO-13`, `LEG-AST-09`, `LEG-MOB-05` | Pending (Batch 3) | `7` `Pending (Batch 3)` |
| `3G` | Mobile-First Field Execution & Offline Patterns | Batch 3 | `LEG-PLT-03` | `1` | `LEG-CAD-01`, `LEG-AST-02`, `LEG-AST-10`, `LEG-WO-07`, `LEG-PPM-18`, `LEG-PPM-19`, `LEG-QHSE-05`, `LEG-QHSE-09`, `LEG-UTL-03` | Pending (Batch 3) | `1` `Pending (Batch 3)` |
| `3H` | Inspections, Compliance, Building Condition & Fire/Life Safety | Batch 3 | `LEG-CMP-02`, `LEG-CMP-04` | `2` | `LEG-AST-10`, `LEG-AST-11`, `LEG-CAD-03`, `LEG-QHSE-01..12` | Pending (Batch 3) | `2` `Pending (Batch 3)` |
| `3I` | Portfolio, Real Property, Space, Capital Planning & Projects | Batch 4 | `LEG-SPC-01..05`, `LEG-CMP-01`, `LEG-CMP-05` | `7` | `LEG-CAD-02`, `LEG-CAD-04`, `LEG-AST-12`, `LEG-OPS-03`, `LEG-UTL-06..08` | Pending (Batch 4) | `7` `Pending (Batch 4)` |
| `3J` | Workforce, Clients, Contractors & Specialist Operations (`CAI`/Fleet/Furniture/Keys) | Batch 4 | `LEG-WF-01..07`, `LEG-OPS-01..04` | `11` | `LEG-CAD-04`, `LEG-AST-01`, `LEG-QHSE-13`, `LEG-GOV-06`, `LEG-VIS-04` | Pending (Batch 4) | `10` `Pending (Batch 4)` · `1` `Decision Required` (`LEG-OPS-01` `OD-01`) |
| `3K` | Platform Core, Documents, Reporting, Preferences, Admin & Web Services | Batch 4 | `LEG-PLT-01`, `LEG-PLT-02`, `LEG-PLT-04..08`, `LEG-CMP-03` | `8` | All `3A–3R` (shared services) | Pending (Batch 4) | `8` `Pending (Batch 4)` |
| `3L` | Mobilization & Demobilization Planner | Batch 5 | `LEG-MOB-01..07` | `7` | `LEG-CAD-02`, `LEG-AST-01`, `LEG-PPM-01`, `LEG-GOV-01`, `LEG-CMP-05` | Pending (Batch 5) | `7` `Pending (Batch 5)` |
| `3M` | Governance Matrix, RACI, Authority Thresholds & SoD | Batch 5 | `LEG-GOV-01..08` | `8` | `LEG-CAD-02`, `LEG-AST-06`, `LEG-AST-09`, `LEG-AST-13`, `LEG-WO-14`, `LEG-QHSE-05` | Pending (Batch 5) | `8` `Pending (Batch 5)` |
| `3N` | Facility/Space & Equipment Booking | Batch 6 | `LEG-BKG-01..07` | `7` | `LEG-SPC-03`, `LEG-SPC-04`, `LEG-AST-06`, `LEG-PPM-04`, `LEG-CS-06` | Pending (Batch 6) | `7` `Pending (Batch 6)` |
| `3O` | Visitor Management | Batch 6 | `LEG-VIS-01..07` | `7` | `LEG-SPC-01`, `LEG-WF-04`, `LEG-OPS-04`, `LEG-QHSE-09` | Pending (Batch 6) | `7` `Pending (Batch 6)` |
| `3P` | Utilities, Energy & Sustainability | Batch 6 | `LEG-UTL-01..09`, `LEG-CMP-06` | `10` | `LEG-CAD-04`, `LEG-AST-04`, `LEG-SPC-05`, `LEG-PPM-17` | Pending (Batch 6) | `10` `Pending (Batch 6)` |
| `3Q` | Customer Service & Sub-Links | Batch 7 | `LEG-CS-01..08` | `8` | `LEG-WO-03`, `LEG-AST-08`, `LEG-SLA-01..18`, `LEG-BKG-07`, `LEG-QHSE-11` | Pending (Batch 7) | `8` `Pending (Batch 7)` |
| `3R` | QHSE, PTW, RAMS, Incidents & Quality Audits | Batch 7 | `LEG-QHSE-01..13` | `13` | `LEG-CAD-03`, `LEG-AST-08`, `LEG-AST-11`, `LEG-WO-11`, `LEG-WF-05`, `LEG-CMP-04` | Pending (Batch 7) | `13` `Pending (Batch 7)` |
| **TOTAL** | **18 Workstream 3 Domains (`3A–3R`)** | **Batches 1–7** | **All `169` Unique `LEG-*` IDs** | **`169`** | **100% Cross-Domain Interfaces Mapped** | **Batch 1 Complete (`17 / 169` Primary)** | **`7` Complete · `10` Partial · `1` Decision Required (`3J`) · `151` Pending** |

### 2.1 Workstream 3 Scope & Ownership Clarification Notes *(Without Modifying Frozen `Plan v0.4`)*

1. **Domains `3I` & `3P` Scope Refinement (`Plan v0.4 §3I` Reconciliation):** `Plan v0.4 §3I` uses the heading *"Capital planning, energy and sustainability"*. Within Workstream 3's 169-ID allocation, **`3I`** owns portfolio, real-property, space, occupancy, workplace moves, and strategic capital-project planning (`LEG-SPC-01..05`, `LEG-CMP-01`, `LEG-CMP-05`), consuming the **approved Stage 2 Package 2B / Module 02 5-level canonical location hierarchy** as single source of truth (never creating a second location hierarchy), while **`3P`** owns operational utility accounts, supply points, meters, readings, tariffs, bills, and operational utility/emissions records (`LEG-UTL-01..09`, `LEG-CMP-06`). Strategic energy/sustainability capital initiatives (`3I`) vs. operational utility & emissions tracking (`3P`) remain explicitly separated as an open Workstream 3 interface boundary for Batches 4 & 6.
2. **Domain `3K` vs. Approved Stage 2 Package 2A & Stage 3 Security Architecture (`v1.6` Draft):** Domain `3K` specifies consuming platform/admin service interfaces, document management, reporting, preferences, and integrations only. Authoritative Account, Identity, Organisation, Role, and Collaboration Grant records remain governed by **approved Stage 2 Package 2A** and **Stage 3 Security Architecture (`v1.6` Draft)** — `3K` must never duplicate or redefine those master security/identity records, preserving strict `account_id` isolation.
3. **Domain `3L` Mobilization Module Alignment (`Plan v0.4 §3L` & `§9A`):** Operational contract mobilization (`LEG-MOB-01..07`) belongs primarily to **Module 08 Vendors, Contracts & Service Providers**, reusing **Module 10 Projects & Capital Works** project planning/Gantt foundations (never introducing Module 15).
4. **Domains `3B` & `3H` Condition Assessment Single-Owner Boundary (`FD-DEC-009`):** **Asset-specific condition assessments** (`LEG-AST-10/11`) are authoritatively owned by Domain **`3B`** (targeting `2C-T19 assets`), while **building/location/element condition assessments** (`LEG-CMP-02`) are authoritatively owned by Domain **`3H`** (targeting `2B-T06 location_nodes` / building profiles). A reusable rating-scale catalogue or assessment engine may be shared, while physical shared-vs-separate schema realization stays **Open** for Workstreams `3H` & 5 without unconstrained polymorphic FKs.

---

## 3. Batch 1 Detailed Functional Design Traceability (`3A` & `3B` — `17` Primary `LEG-*` IDs)

| `LEG-*` ID | Primary Domain | Secondary Domains | Detailed Specification File & Section(s) | Workstream 3 Coverage Status | Unresolved Decision(s) | Provisional Database Impact (Phase 1 → WS3 Refinement) | Stage 3 `v1.6` Security Impact | Acceptance Scenario ID(s) |
|---|---|---|---|---|---|---|---|---|
| `LEG-CAD-01` | `3A` | `3B`, `3C`, `3G`, `3I`, `3K` | `WS3A` `§1–§5`, `§7`, `§9–§10`, `§13–§14`, `§17`, `§22` | **`Specified — Partial`** | `OD-08`, `FD-DEC-002`, `FD-DEC-003`, `FD-DEC-004` | Phase 1 `DB-3` → Confirmed **`DB-3`** (portable server-side CAD/BIM-to-vector/tile pipeline, storage adapter, signed URLs; no raw DB schema change required solely for viewing) | `TPL-07` on `2B-T13..T14`, `2D-T60`; signed URL / tile-server authorization check; cross-account federation read grant (`2A-T35..T37`) | `AT-3A-01`, `AT-3A-07`, `AT-3A-12`, `AT-3A-14`, `AT-3A-15` |
| `LEG-CAD-02` | `3A` | `3I`, `3K`, `3L`, `3M` | `WS3A` `§4`, `§6`, `§7`, `§8`, `§11`, `§15–§16`, `§18`, `§22` | **`Specified — Partial`** | `OD-08`, `FD-DEC-001`, `FD-DEC-002` | Phase 1 `DB-3` → Refined **`DB-2` + `DB-3` candidate** (`2B-T13` lacks `discipline_code`, `drawing_purpose`, `sheet_number`, `base_floor_plan_id`; `2B-T14` lacks `alignment_review_status` for carry-forward) | `TPL-07` (`2B-T13`) + `TPL-10` immutable `2D-T61` versions; malware `scan_status` publish gate; `legal_hold` purge block; maker-checker publish approval (`3M`) | `AT-3A-02`, `AT-3A-03`, `AT-3A-04`, `AT-3A-11`, `AT-3A-16`, `AT-3A-17` |
| `LEG-CAD-03` | `3A` | `3B`, `3H`, `3I`, `3P`, `3R` | `WS3A` `§4`, `§6`, `§8`, `§10–§11`, `§14`, `§18`, `§22` | **`Specified — Partial`** | `OD-08`, `FD-DEC-001`, `FD-DEC-003` | Phase 1 `DB-4` → Refined **`DB-2` candidate** (`2B-T13` multi-discipline coupling columns + optional `floor_plan_layers` metadata table; conditional `floor_plan_markups` if `FD-DEC-003` Option B approved) | `TPL-07` on proposed layer/markup tables; discipline-level read/edit restrictions (e.g., Security/Fire plans restricted by `record_classification` / role) | `AT-3A-05`, `AT-3A-06`, `AT-3A-13`, `AT-3A-18` |
| `LEG-CAD-04` | `3A` | `3B`, `3C`, `3D`, `3I`, `3J`, `3N`, `3P` | `WS3A` `§4`, `§7–§10`, `§12`, `§18–§19`, `§22` | **`Specified — Partial`** | `OD-03`, `OD-08`, `FD-DEC-005` | Phase 1 `DB-4` → Refined **`DB-2` candidate** (`2B-T14` currently has typed FKs only to `location_node_id` & `asset_id`; candidate nullable `meter_id` & `custom_entity_record_id` FKs per `FD-DEC-005`; operational WO/PPM/PTW overlays dynamically projected = `DB-0`) | Every clickable pin/overlay enforces target-record RLS & FLS (`RouteGuard` + server-side query filter); zero cross-account or unauthorized-site leakage on map tiles or tooltips | `AT-3A-08`, `AT-3A-09`, `AT-3A-10`, `AT-3A-12`, `AT-3A-15` |
| `LEG-AST-01` | `3B` | `3A`, `3C`, `3D`, `3J`, `3L` | `WS3B` `§4`, `§6`, `§8`, `§10–§11`, `§17`, `§20`, `§22` | **`Specified — Complete`** | `FD-DEC-008`, `FD-DEC-012` *(non-blocking for core M04)* | Phase 1 `DB-1` → Confirmed **`DB-1`** (`2C-T18 asset_categories`, `2C-T19 assets` [62 cols], `2C-T22 asset_technical_specs` [36 cols] + `2D-T56..T57` custom fields & `2F-T22` dynamic forms) | `TPL-11` hybrid (`2C-T18`), `TPL-07` hierarchy-scoped (`2C-T19`, `2C-T22`), FLS via `2F-T17` | `AT-3B-01`, `AT-3B-02`, `AT-3B-19`, `AT-3B-22` |
| `LEG-AST-02` | `3B` | `3G`, `3K`, `3L` | `WS3B` `§4`, `§6`, `§8`, `§13`, `§15`, `§22` | **`Specified — Complete`** | `FD-DEC-008` *(provisional baseline proposed)* | Phase 1 `DB-1` → Confirmed **`DB-1`** (`2C-T19.asset_tag`/`serial_number`/`tracking_identifier`, `2C-T22.engineering_document_set_id`, `2D-T60..T64` documents/sets/links) | `TPL-07` (`2C-T19`, `2D-T60..T64`), `TPL-10` (`2D-T61`); QR resolver verifies authenticated session + `account_id` + site scope before exposing asset details | `AT-3B-03`, `AT-3B-04`, `AT-3B-17` |
| `LEG-AST-03` | `3B` | `3A`, `3C`, `3D`, `3R` | `WS3B` `§4`, `§6`, `§8`, `§11`, `§18`, `§22` | **`Specified — Partial`** | `FD-DEC-006` | Phase 1 `DB-4` → Refined **`DB-0` (single physical tree via `2C-T19.parent_asset_id`/`path_ids`/`depth`) + `DB-2` candidate (`asset_relationships` for MEP `serves`/`fed_by` system links)** | `TPL-07`; cycle prevention & same-account/same-site parent validation enforced server-side | `AT-3B-05`, `AT-3B-06` |
| `LEG-AST-04` | `3B` | `3J`, `3K`, `3P` | `WS3B` `§4`, `§6`, `§8`, `§11`, `§16`, `§22` | **`Specified — Complete`** | None blocking (`OD-18` governs forecast math in `LEG-AST-12`) | Phase 1 `DB-0` → Confirmed **`DB-0`** (`2C-T19` commissioning/life/custodian/vendor/contract cols, `2C-T23 asset_warranty_records`, `2C-T24 asset_financial_records`, `2C-T27 asset_insurance_records`) | `TPL-07` (`2C-T19`, `2C-T23`, `2C-T27`); **`TPL-07F` finance-restricted (`2C-T24`)** — non-finance operational roles cannot read/write acquisition cost, NBV, or disposal proceeds | `AT-3B-07`, `AT-3B-16` |
| `LEG-AST-05` | `3B` | `3A`, `3I`, `3N` | `WS3B` `§4`, `§6`, `§7`, `§11`, `§18–§19`, `§22` | **`Specified — Complete`** | None blocking | Phase 1 `DB-1` → Confirmed **`DB-1`** (`2C-T19.site_id`/`location_node_id`/`installation_position`, append-only `2C-T21 asset_location_history`, `2B-T14` spatial sync) | `TPL-07` (`2C-T19`) + **`TPL-10` append-only (`2C-T21`)** (no UPDATE/DELETE); site-scope check on both source and destination locations | `AT-3B-08`, `AT-3B-21`, `AT-3B-24` |
| `LEG-AST-06` | `3B` | `3A`, `3I`, `3L`, `3M`, `3N`, `3R` | `WS3B` `§4`, `§6–§9`, `§11`, `§15–§16`, `§18–§19`, `§22` | **`Specified — Partial`** | `OD-19`, `OD-20`, `FD-DEC-007` | Phase 1 `DB-2` → Confirmed **`DB-2` candidate** (`asset_transfers` + `asset_transfer_items` for single/bulk workflow, sender/manager approval, in-transit state, receiver receipt, posting immutable rows to `2C-T21`; bulk partial-receipt policy `7A` vs. `7B` Open under `FD-DEC-007`) | `TPL-07` on transfer request/items + `TPL-10` on `2C-T21` + `2F-T19` SoD (requester cannot self-approve) + active `3R` PTW/LOTO block (`LEG-QHSE-04`/`05`) + strict same-account boundary (`OD-19`) | `AT-3B-09`, `AT-3B-10`, `AT-3B-11`, `AT-3B-18`, `AT-3B-20`, `AT-3B-23`, `AT-3B-24` |
| `LEG-AST-07` | `3B` | `3C`, `3D` | `WS3B` `§4`, `§7`, `§10`, `§19`, `§22` | **`Specified — Complete`** | `OD-11` *(handled in `3D`; `3B` supports both modes)* | Phase 1 `DB-0` → Confirmed **`DB-0`** (`2C-T19`, `2C-T36 work_orders`, `2C-T48..T51` PM plans/targets/occurrences) | `TPL-07` filtered by caller's site & role; federated contractor sees only granted assets/WOs via `collaboration_grant_id` | `AT-3B-12`, `AT-3B-18` |
| `LEG-AST-08` | `3B` | `3A`, `3C`, `3D`, `3H`, `3I`, `3K`, `3P`, `3Q`, `3R` | `WS3B` `§4`, `§10`, `§18–§19`, `§22` | **`Specified — Partial`** | `FD-DEC-010`, `FD-DEC-011` | Phase 1 `DB-4` → Refined **`DB-0` (WO/PPM/Meters/Inspections/Incidents/Docs/SR links) + `DB-2` candidate (`project_assets` join table for M:N multi-asset capital projects)** | Target-module RLS & `RouteGuard` enforced on every Asset Profile tab (`2C-T24` tab hidden/redacted for non-finance roles; confidential incidents masked) | `AT-3B-12`, `AT-3B-16`, `AT-3B-18` |
| `LEG-AST-09` | `3B` | `3C`, `3D`, `3I`, `3M`, `3N` | `WS3B` `§4`, `§6–§8`, `§15–§16`, `§22` | **`Specified — Complete`** | `FD-DEC-011` *(provisional baseline proposed)* | Phase 1 `DB-4` → Refined **`DB-0` / `DB-1`** (`2C-T19.status`/`availability_state`/`commissioned_at`/`archived_at`, `2C-T20 asset_status_history` [`TPL-10`], `2C-T24.decommissioned_on`/`disposal_method`/`disposal_proceeds`; optional `disposal_approved_by`/`disposal_reason` metadata if confirmed in WS5) | `TPL-07` (`2C-T19`), `TPL-07F` (`2C-T24` disposal proceeds), `TPL-10` (`2C-T20`), `2F-T19` maker-checker disposal SoD, `2D-T47` `legal_hold` purge protection | `AT-3B-13`, `AT-3B-21`, `AT-3B-24` *(interfacing `LEG-BKG-04`/`06`/`07`, `LEG-PPM-04`/`23`)* |
| `LEG-AST-10` | `3B` | `3G`, `3H`, `3I` | `WS3B` `§4`, `§6–§8`, `§11`, `§13`, `§18–§19`, `§22` | **`Specified — Partial`** | `FD-DEC-009` | Phase 1 `DB-4` → Refined **`DB-2` candidate** (`3B` owns asset condition targeting `2C-T19`; `3H` owns building condition targeting `2B-T06`; shared-vs-separate schema realization Open under `FD-DEC-009` without unconstrained polymorphic FK; updates `2C-T19.condition_code` & appends `2C-T20`) | `TPL-07` on assessments + `TPL-10` append-only history on `2C-T20`; assessor approval separates draft field survey from published condition grade | `AT-3B-14`, `AT-3B-21` |
| `LEG-AST-11` | `3B` | `3C`, `3H`, `3I`, `3R` | `WS3B` `§4`, `§7`, `§11`, `§19`, `§22` | **`Specified — Partial`** | `FD-DEC-009` | Phase 1 `DB-4` → Refined **`DB-1` / `DB-2` candidate** (governed action spawning from condition findings to `2C-T36 work_orders`, `2D-T07 corrective_actions`, `2D-T29 risk_assessments`, and `2D-T23 projects` via source-link FKs) | Caller must hold create/propose privilege in target domain (or route via approval workflow); duplicate spawn guarded by idempotency key | `AT-3B-14`, `AT-3B-20` |
| `LEG-AST-12` | `3B` | `3H`, `3I`, `3K` | `WS3B` `§4`, `§6`, `§8`, `§11`, `§15`, `§18–§19`, `§22` | **`Specified — Partial`** | `OD-18`, `FD-DEC-010` | Phase 1 `DB-2` → Confirmed **`DB-2` candidate** (`asset_lifecycle_plans` + `asset_lifecycle_interventions` + `project_assets`, consuming `2C-T19`, `2C-T24`, `2C-T26` and feeding `3I` Capital Planning) | Strict separation between engineering RUL/condition planning (`TPL-07`) and accounting cost/depreciation (`2C-T24` `TPL-07F`); financial forecast exports restricted by role | `AT-3B-15`, `AT-3B-16` |
| `LEG-AST-13` | `3B` | `3K`, `3M` | `WS3B` `§4`, `§15–§16`, `§20`, `§22` | **`Specified — Complete`** | None blocking (`OD-20` refines approval authority view in `3M`) | Phase 1 `DB-0` → Confirmed **`DB-0`** (`2C-T20` & `2C-T21` `TPL-10`, `2D-T45 audit_logs`, `2F-T14..T19` permission sets/FLS/SoD, Stage 3 `v1.6` RLS templates) | `TPL-07`, `TPL-07F`, `TPL-10`, `TPL-11` + `2A-T34..T37` federation grants + `2F-T17` FLS + `2F-T19` SoD + `2D-T45` immutable audit trail | `AT-3B-16`, `AT-3B-17`, `AT-3B-18`, `AT-3B-21` |

---

## 4. Complete `169 / 169` `LEG-*` Allocation Register (`3A–3R` Master Lookup)

Every unique `LEG-*` ID from `Legacy_CAFM_Requirements_Register.md` (`v1.0`) is allocated below to **exactly one Primary Workstream 3 Domain** (`17` Batch 1 `3A`/`3B` rows completed above + `152` Batch 2–7 rows scheduled below = **`169 / 169`**).

| `LEG-*` ID | Family | Short Requirement Title | Primary Domain | Secondary Domain(s) | Batch | Phase 1 `DB-*` | Workstream 3 Status | Open Decision(s) |
|---|---|---|---|---|---|---|---|---|
| `LEG-WO-01` | `WO` | Work Order Type Selection | `3C` | `3D`, `3Q` | Batch 2 | `DB-1` | `Pending (Batch 2)` | None |
| `LEG-WO-02` | `WO` | Work Order Type-Specific Forms | `3C` | `3K` | Batch 2 | `DB-1` | `Pending (Batch 2)` | None |
| `LEG-WO-03` | `WO` | Reactive WO Requester Details | `3C` | `3Q` | Batch 2 | `DB-1` | `Pending (Batch 2)` | None |
| `LEG-WO-04` | `WO` | Reactive WO Hierarchical Location | `3C` | `3A`, `3I` | Batch 2 | `DB-0` | `Pending (Batch 2)` | None |
| `LEG-WO-05` | `WO` | Reactive WO Asset Lookup | `3C` | `3B`, `3A` | Batch 2 | `DB-0` | `Pending (Batch 2)` | None |
| `LEG-WO-06` | `WO` | Reactive WO Asset Linkage | `3C` | `3B` | Batch 2 | `DB-0` | `Pending (Batch 2)` | None |
| `LEG-WO-07` | `WO` | Before & After Photos (All WOs) | `3C` | `3G`, `3K` | Batch 2 | `DB-1` | `Pending (Batch 2)` | `OD-17` |
| `LEG-WO-08` | `WO` | Work Order Calendar View | `3C` | `3D`, `3E` | Batch 2 | `DB-0` | `Pending (Batch 2)` | `OD-16` |
| `LEG-WO-09` | `WO` | Expanded WO Data Model | `3C` | `3B`, `3E` | Batch 2 | `DB-1` | `Pending (Batch 2)` | None |
| `LEG-WO-10` | `WO` | WO Failure & Resolution Coding | `3C` | `3B` | Batch 2 | `DB-0` | `Pending (Batch 2)` | None |
| `LEG-WO-11` | `WO` | WO Safety/QHSE/Inspection Links | `3C` | `3H`, `3R` | Batch 2 | `DB-0` | `Pending (Batch 2)` | None |
| `LEG-WO-12` | `WO` | WO Team/Vendor & Handover Assignment | `3C` | `3J`, `3M` | Batch 2 | `DB-0` | `Pending (Batch 2)` | None |
| `LEG-WO-13` | `WO` | WO Dates, Downtime, Labour, Materials & Cost | `3C` | `3B`, `3F` | Batch 2 | `DB-0` | `Pending (Batch 2)` | None |
| `LEG-WO-14` | `WO` | WO Closure, Quality Review & Reopen Controls | `3C` | `3M`, `3Q` | Batch 2 | `DB-1` | `Pending (Batch 2)` | None |
| `LEG-WO-15` | `WO` | WO Status, Priority, SLA & Audit History | `3C` | `3E`, `3K` | Batch 2 | `DB-0` | `Pending (Batch 2)` | None |
| `LEG-PPM-01` | `PPM` | PPM Schedule Origin | `3D` | `3B`, `3C` | Batch 2 | `DB-0` | `Pending (Batch 2)` | None |
| `LEG-PPM-02` | `PPM` | PPM Schedule-to-Procedure Link | `3D` | `3C` | Batch 2 | `DB-0` | `Pending (Batch 2)` | None |
| `LEG-PPM-03` | `PPM` | PPM Procedure Tasks & Safety Checklist | `3D` | `3R` | Batch 2 | `DB-4` | `Pending (Batch 2)` | None |
| `LEG-PPM-04` | `PPM` | Automatic PPM Generation | `3D` | `3B`, `3C` | Batch 2 | `DB-1` | `Pending (Batch 2)` | `OD-11` |
| `LEG-PPM-05` | `PPM` | Generated PPM Location Hierarchy | `3D` | `3I`, `3C` | Batch 2 | `DB-0` | `Pending (Batch 2)` | None |
| `LEG-PPM-06` | `PPM` | Generated PPM Schedule & Procedure Snapshot | `3D` | `3C` | Batch 2 | `DB-1` | `Pending (Batch 2)` | None |
| `LEG-PPM-07` | `PPM` | PPM Trigger Settings Area | `3D` | `3K` | Batch 2 | `DB-4` | `Pending (Batch 2)` | `OD-12` |
| `LEG-PPM-08` | `PPM` | PPM Trigger Master Enable/Disable | `3D` | `3K` | Batch 2 | `DB-4` | `Pending (Batch 2)` | `OD-12` |
| `LEG-PPM-09` | `PPM` | PPM Trigger Frequency (D/W/M) | `3D` | `3K` | Batch 2 | `DB-4` | `Pending (Batch 2)` | `OD-12` |
| `LEG-PPM-10` | `PPM` | PPM Trigger Day Selection | `3D` | `3K` | Batch 2 | `DB-4` | `Pending (Batch 2)` | `OD-12` |
| `LEG-PPM-11` | `PPM` | PPM Trigger Time Selection | `3D` | `3K` | Batch 2 | `DB-4` | `Pending (Batch 2)` | `OD-12` |
| `LEG-PPM-12` | `PPM` | Manual Multi-Select PPM Generation | `3D` | `3C` | Batch 2 | `DB-1` | `Pending (Batch 2)` | `OD-11` |
| `LEG-PPM-13` | `PPM` | PPM Schedule Last Service Date | `3D` | `3B` | Batch 2 | `DB-4` | `Pending (Batch 2)` | None |
| `LEG-PPM-14` | `PPM` | PPM Schedule Next Service Date | `3D` | `3B` | Batch 2 | `DB-0` | `Pending (Batch 2)` | None |
| `LEG-PPM-15` | `PPM` | PPM Multi-Asset Selection | `3D` | `3B`, `3C` | Batch 2 | `DB-0` | `Pending (Batch 2)` | `OD-11` |
| `LEG-PPM-16` | `PPM` | PPM Predefined Procedure Selection | `3D` | `3C` | Batch 2 | `DB-0` | `Pending (Batch 2)` | None |
| `LEG-PPM-17` | `PPM` | Full PPM Recurrence Catalogue | `3D` | `3B`, `3P` | Batch 2 | `DB-1` | `Pending (Batch 2)` | `OD-13` |
| `LEG-PPM-18` | `PPM` | Mobile Task-Level Execution | `3D` | `3G`, `3C` | Batch 2 | `DB-0` | `Pending (Batch 2)` | `OD-17` |
| `LEG-PPM-19` | `PPM` | Mobile Task-Level Photo Evidence | `3D` | `3G`, `3K` | Batch 2 | `DB-1` | `Pending (Batch 2)` | `OD-17` |
| `LEG-PPM-20` | `PPM` | 52-Week PPM Gantt Planner | `3D` | `3B`, `3C` | Batch 2 | `DB-1` | `Pending (Batch 2)` | `OD-14` |
| `LEG-PPM-21` | `PPM` | Enriched PPM Schedule & Procedure Data | `3D` | `3C`, `3R` | Batch 2 | `DB-4` | `Pending (Batch 2)` | None |
| `LEG-PPM-22` | `PPM` | PPM Revision & Occurrence Lineage | `3D` | `3C` | Batch 2 | `DB-1` | `Pending (Batch 2)` | None |
| `LEG-PPM-23` | `PPM` | Bidirectional Asset & PPM History Visibility | `3D` | `3B` | Batch 2 | `DB-0` | `Pending (Batch 2)` | None |
| `LEG-SLA-01` | `SLA` | Priority Levels Master Register | `3E` | `3C`, `3Q` | Batch 2 | `DB-1` | `Pending (Batch 2)` | None |
| `LEG-SLA-02` | `SLA` | Priority Assignment Driving SLA Resolution | `3E` | `3C`, `3Q` | Batch 2 | `DB-1` | `Pending (Batch 2)` | None |
| `LEG-SLA-03` | `SLA` | Internal Team SLA Policies | `3E` | `3C`, `3J` | Batch 2 | `DB-4` | `Pending (Batch 2)` | `OD-15` |
| `LEG-SLA-04` | `SLA` | External Vendor/Contractor SLA Policies | `3E` | `3C`, `3J` | Batch 2 | `DB-4` | `Pending (Batch 2)` | `OD-15` |
| `LEG-SLA-05` | `SLA` | SLA Policy Priority Association | `3E` | `3C` | Batch 2 | `DB-1` | `Pending (Batch 2)` | None |
| `LEG-SLA-06` | `SLA` | SLA Multi-Condition Selector | `3E` | `3C`, `3I` | Batch 2 | `DB-1` | `Pending (Batch 2)` | None |
| `LEG-SLA-07` | `SLA` | SLA Breach Target — Response | `3E` | `3C` | Batch 2 | `DB-1` | `Pending (Batch 2)` | None |
| `LEG-SLA-08` | `SLA` | SLA Breach Target — Attend | `3E` | `3C` | Batch 2 | `DB-4` | `Pending (Batch 2)` | `OD-15b` |
| `LEG-SLA-09` | `SLA` | SLA Breach Target — Contain | `3E` | `3C` | Batch 2 | `DB-4` | `Pending (Batch 2)` | `OD-15b` |
| `LEG-SLA-10` | `SLA` | SLA Breach Target — Resolution | `3E` | `3C` | Batch 2 | `DB-1` | `Pending (Batch 2)` | None |
| `LEG-SLA-11` | `SLA` | SLA Duration in Days/Hours/Minutes | `3E` | `3C` | Batch 2 | `DB-1` | `Pending (Batch 2)` | None |
| `LEG-SLA-12` | `SLA` | Auto-Calculate 4 Expected Deadlines | `3E` | `3C` | Batch 2 | `DB-4` | `Pending (Batch 2)` | `OD-15b` |
| `LEG-SLA-13` | `SLA` | Store & Display Expected Deadlines on WO | `3E` | `3C` | Batch 2 | `DB-4` | `Pending (Batch 2)` | `OD-15b` |
| `LEG-SLA-14` | `SLA` | Record Actual Stage Crossing Timestamps | `3E` | `3C` | Batch 2 | `DB-4` | `Pending (Batch 2)` | `OD-15b` |
| `LEG-SLA-15` | `SLA` | Compare Actual vs. Expected Deadlines | `3E` | `3C` | Batch 2 | `DB-4` | `Pending (Batch 2)` | `OD-15b` |
| `LEG-SLA-16` | `SLA` | Independent Stage PASS/FAIL Marking | `3E` | `3C` | Batch 2 | `DB-4` | `Pending (Batch 2)` | `OD-15b` |
| `LEG-SLA-17` | `SLA` | Overdue Incomplete Stage Breach | `3E` | `3C` | Batch 2 | `DB-4` | `Pending (Batch 2)` | `OD-15b` |
| `LEG-SLA-18` | `SLA` | Preserve Historical SLA Stage Results | `3E` | `3C`, `3K` | Batch 2 | `DB-1` | `Pending (Batch 2)` | None |
| `LEG-STK-01` | `STK` | Stock Control — Items | `3F` | `3B`, `3C` | Batch 3 | `DB-1` | `Pending (Batch 3)` | None |
| `LEG-STK-02` | `STK` | Stock Control — Inventory Balances | `3F` | `3C` | Batch 3 | `DB-1` | `Pending (Batch 3)` | None |
| `LEG-STK-03` | `STK` | Stock Control — Inventory Request | `3F` | `3C` | Batch 3 | `DB-4` | `Pending (Batch 3)` | None |
| `LEG-STK-04` | `STK` | Stock Control — Material Issued | `3F` | `3C` | Batch 3 | `DB-1` | `Pending (Batch 3)` | None |
| `LEG-STK-05` | `STK` | Stock Control — Material Return | `3F` | `3C` | Batch 3 | `DB-1` | `Pending (Batch 3)` | None |
| `LEG-STK-06` | `STK` | Stock Control — Material Transfer | `3F` | `3B` | Batch 3 | `DB-4` | `Pending (Batch 3)` | None |
| `LEG-STK-07` | `STK` | Stock Control — Store/Warehouse | `3F` | `3I` | Batch 3 | `DB-0` | `Pending (Batch 3)` | None |
| `LEG-AST-01` | `AST` | Asset Register & Category-Specific Depth | **`3B`** | `3A`, `3C`, `3D`, `3J`, `3L` | **Batch 1** | `DB-1` | **`Specified — Complete`** | `FD-DEC-008`, `FD-DEC-012` |
| `LEG-AST-02` | `AST` | Asset Identity, Tags, QR & Technical Docs | **`3B`** | `3G`, `3K`, `3L` | **Batch 1** | `DB-1` | **`Specified — Complete`** | `FD-DEC-008` |
| `LEG-AST-03` | `AST` | Asset Parent/Child/System Hierarchy | **`3B`** | `3A`, `3C`, `3D`, `3R` | **Batch 1** | `DB-4` | **`Specified — Partial`** | `FD-DEC-006` |
| `LEG-AST-04` | `AST` | Asset Commissioning, Life, Warranty & Custody | **`3B`** | `3J`, `3K`, `3P` | **Batch 1** | `DB-0` | **`Specified — Complete`** | None |
| `LEG-AST-05` | `AST` | Asset Current Location & Location History | **`3B`** | `3A`, `3I`, `3N` | **Batch 1** | `DB-1` | **`Specified — Complete`** | None |
| `LEG-AST-06` | `AST` | Controlled Asset Transfers & Custody | **`3B`** | `3A`, `3I`, `3L`, `3M`, `3N` | **Batch 1** | `DB-2` | **`Specified — Partial`** | `OD-19`, `OD-20`, `FD-DEC-007` |
| `LEG-AST-07` | `AST` | Asset Deep Links to WO & PPM | **`3B`** | `3C`, `3D` | **Batch 1** | `DB-0` | **`Specified — Complete`** | `OD-11` |
| `LEG-AST-08` | `AST` | Cross-Module Asset Related-Record Navigation | **`3B`** | `3A`, `3C`, `3D`, `3H`, `3I`, `3K`, `3P`, `3Q`, `3R` | **Batch 1** | `DB-4` | **`Specified — Partial`** | `FD-DEC-010`, `FD-DEC-011` |
| `LEG-AST-09` | `AST` | Full Asset Lifecycle Events | **`3B`** | `3C`, `3D`, `3I`, `3M` | **Batch 1** | `DB-4` | **`Specified — Complete`** | `FD-DEC-011` |
| `LEG-AST-10` | `AST` | Asset Condition Survey & Assessment | **`3B`** | `3G`, `3H`, `3I` | **Batch 1** | `DB-4` | **`Specified — Partial`** | `FD-DEC-009` |
| `LEG-AST-11` | `AST` | Condition Findings to WO/Risk/Projects | **`3B`** | `3C`, `3H`, `3I`, `3R` | **Batch 1** | `DB-4` | **`Specified — Partial`** | `FD-DEC-009` |
| `LEG-AST-12` | `AST` | Asset Lifecycle Planner & Replacement Forecast | **`3B`** | `3H`, `3I`, `3K` | **Batch 1** | `DB-2` | **`Specified — Partial`** | `OD-18`, `FD-DEC-010` |
| `LEG-AST-13` | `AST` | Asset Audit Trail & Permissions | **`3B`** | `3K`, `3M` | **Batch 1** | `DB-0` | **`Specified — Complete`** | `OD-20` |
| `LEG-MOB-01` | `MOB` | Mobilization Planner Core | `3L` | `3I`, `3M` | Batch 5 | `DB-2` | `Pending (Batch 5)` | None |
| `LEG-MOB-02` | `MOB` | Mobilization Templates & Work Packages | `3L` | `3K` | Batch 5 | `DB-2` | `Pending (Batch 5)` | None |
| `LEG-MOB-03` | `MOB` | Mobilization Activities, Dependencies & Progress | `3L` | `3I` | Batch 5 | `DB-2` | `Pending (Batch 5)` | None |
| `LEG-MOB-04` | `MOB` | Mobilization Gantt Chart | `3L` | `3I` | Batch 5 | `DB-2` | `Pending (Batch 5)` | None |
| `LEG-MOB-05` | `MOB` | Mobilization Cross-Module Linkages | `3L` | `3A`, `3B`, `3D`, `3F`, `3H`, `3J` | Batch 5 | `DB-2` | `Pending (Batch 5)` | None |
| `LEG-MOB-06` | `MOB` | Mobilization Readiness Gates, Risks & Handover | `3L` | `3M`, `3R` | Batch 5 | `DB-2` | `Pending (Batch 5)` | None |
| `LEG-MOB-07` | `MOB` | Demobilization & Exit Planning | `3L` | `3B`, `3I`, `3K` | Batch 5 | `DB-2` | `Pending (Batch 5)` | None |
| `LEG-GOV-01` | `GOV` | Configurable Governance Matrix | `3M` | `3K` | Batch 5 | `DB-2` | `Pending (Batch 5)` | `OD-20` |
| `LEG-GOV-02` | `GOV` | RACI / Role-Activity Mapping | `3M` | `3J`, `3L` | Batch 5 | `DB-2` | `Pending (Batch 5)` | `OD-20` |
| `LEG-GOV-03` | `GOV` | Action-Level Decision Rights | `3M` | `3A`, `3B`, `3C`, `3F` | Batch 5 | `DB-2` | `Pending (Batch 5)` | `OD-20` |
| `LEG-GOV-04` | `GOV` | Delegated Authority, Thresholds & Substitutes | `3M` | `3F`, `3I` | Batch 5 | `DB-2` | `Pending (Batch 5)` | `OD-20` |
| `LEG-GOV-05` | `GOV` | SoD, Maker-Checker & Exception Approval | `3M` | `3A`, `3B`, `3F`, `3K` | Batch 5 | `DB-2` | `Pending (Batch 5)` | `OD-20` |
| `LEG-GOV-06` | `GOV` | Multi-Party Responsibility Boundaries | `3M` | `3J`, `3Q` | Batch 5 | `DB-2` | `Pending (Batch 5)` | `OD-20` |
| `LEG-GOV-07` | `GOV` | Governance Matrix Versioning, Publishing & Audit | `3M` | `3K` | Batch 5 | `DB-2` | `Pending (Batch 5)` | `OD-20` |
| `LEG-GOV-08` | `GOV` | Governance Integration with RBAC/Workflow/RLS | `3M` | `3K` | Batch 5 | `DB-1` | `Pending (Batch 5)` | `OD-20` |
| `LEG-QHSE-01` | `QHSE` | QHSE Integrated Processes | `3R` | `3H`, `3C` | Batch 7 | `DB-1` | `Pending (Batch 7)` | None |
| `LEG-QHSE-02` | `QHSE` | Trade-Specific PTW Templates (HVAC/Elec/Plumb) | `3R` | `3C`, `3D` | Batch 7 | `DB-4` | `Pending (Batch 7)` | None |
| `LEG-QHSE-03` | `QHSE` | Additional Hazardous Permit Types | `3R` | `3C`, `3H` | Batch 7 | `DB-4` | `Pending (Batch 7)` | None |
| `LEG-QHSE-04` | `QHSE` | PTW Links to WO, PPM, Location, Asset & Contractor | `3R` | `3A`, `3B`, `3C`, `3D`, `3J` | Batch 7 | `DB-1` | `Pending (Batch 7)` | None |
| `LEG-QHSE-05` | `QHSE` | PTW Hazards, Isolations/LOTO, PPE & Closure | `3R` | `3B`, `3G` | Batch 7 | `DB-4` | `Pending (Batch 7)` | None |
| `LEG-QHSE-06` | `QHSE` | Risk Assessment Templates & Residual Risk | `3R` | `3H` | Batch 7 | `DB-4` | `Pending (Batch 7)` | None |
| `LEG-QHSE-07` | `QHSE` | Method Statement Templates & Task Sequence | `3R` | `3C`, `3D` | Batch 7 | `DB-2` | `Pending (Batch 7)` | None |
| `LEG-QHSE-08` | `QHSE` | RAMS Package Linkage & Revision Preservation | `3R` | `3C`, `3D`, `3K` | Batch 7 | `DB-2` | `Pending (Batch 7)` | None |
| `LEG-QHSE-09` | `QHSE` | Incident & Near-Miss Reporting | `3R` | `3G`, `3Q` | Batch 7 | `DB-1` | `Pending (Batch 7)` | None |
| `LEG-QHSE-10` | `QHSE` | Incident Investigation, RCA, CAPA & Closure | `3R` | `3H` | Batch 7 | `DB-1` | `Pending (Batch 7)` | None |
| `LEG-QHSE-11` | `QHSE` | Incident Cross-Module Linkages | `3R` | `3A`, `3B`, `3C`, `3Q` | Batch 7 | `DB-1` | `Pending (Batch 7)` | None |
| `LEG-QHSE-12` | `QHSE` | Quality Audits, Observations, Non-Conformity & CAPA | `3R` | `3H` | Batch 7 | `DB-1` | `Pending (Batch 7)` | None |
| `LEG-QHSE-13` | `QHSE` | Contractor Worker Competency, Licence & Induction | `3R` | `3J`, `3O` | Batch 7 | `DB-2` | `Pending (Batch 7)` | None |
| `LEG-WF-01` | `WF` | Party Identity Distinction (User/Employee/Client/Contractor) | `3J` | `3K`, `3M` | Batch 4 | `DB-4` | `Pending (Batch 4)` | `OD-21` |
| `LEG-WF-02` | `WF` | Employee / Workforce Profile & Competencies | `3J` | `3C`, `3D`, `3R` | Batch 4 | `DB-4` | `Pending (Batch 4)` | `OD-21` |
| `LEG-WF-03` | `WF` | Client Organisations, Contacts & Entitlements | `3J` | `3I`, `3Q` | Batch 4 | `DB-1` | `Pending (Batch 4)` | None |
| `LEG-WF-04` | `WF` | Contractor & Subcontractor Organisations & Personnel | `3J` | `3C`, `3R` | Batch 4 | `DB-4` | `Pending (Batch 4)` | None |
| `LEG-WF-05` | `WF` | Contractor Insurance, Licences, Qualifications & Expiry | `3J` | `3R`, `3K` | Batch 4 | `DB-1` | `Pending (Batch 4)` | None |
| `LEG-WF-06` | `WF` | Workforce/Client/Subcontractor Cross-Module Links | `3J` | `3B`, `3C`, `3D`, `3M`, `3Q` | Batch 4 | `DB-1` | `Pending (Batch 4)` | None |
| `LEG-WF-07` | `WF` | Workforce Scheduling & HR Integration Boundary | `3J` | `3C`, `3D`, `3K` | Batch 4 | `DB-4` | `Pending (Batch 4)` | `OD-21` |
| `LEG-BKG-01` | `BKG` | Facility / Space Booking | `3N` | `3A`, `3I` | Batch 6 | `DB-1` | `Pending (Batch 6)` | None |
| `LEG-BKG-02` | `BKG` | Space Booking Availability, Blackouts & Conflict Prevention | `3N` | `3I`, `3C` | Batch 6 | `DB-4` | `Pending (Batch 6)` | None |
| `LEG-BKG-03` | `BKG` | Space Booking Approval, Check-In/Out & No-Show | `3N` | `3M`, `3Q` | Batch 6 | `DB-1` | `Pending (Batch 6)` | None |
| `LEG-BKG-04` | `BKG` | Equipment Booking & Eligibility | `3N` | `3B` | Batch 6 | `DB-2` | `Pending (Batch 6)` | None |
| `LEG-BKG-05` | `BKG` | Equipment Custody, Issue, Return & Damage Tracking | `3N` | `3B`, `3C` | Batch 6 | `DB-2` | `Pending (Batch 6)` | None |
| `LEG-BKG-06` | `BKG` | Booking Conflict Prevention vs. Maintenance/PPM | `3N` | `3B`, `3C`, `3D` | Batch 6 | `DB-1` | `Pending (Batch 6)` | None |
| `LEG-BKG-07` | `BKG` | Booking Cross-Module Linkages | `3N` | `3A`, `3B`, `3I`, `3Q` | Batch 6 | `DB-1` | `Pending (Batch 6)` | None |
| `LEG-VIS-01` | `VIS` | Visitor Pre-Registration & Walk-In | `3O` | `3I`, `3Q` | Batch 6 | `DB-1` | `Pending (Batch 6)` | None |
| `LEG-VIS-02` | `VIS` | Visitor Host, Organisation, Purpose & Window | `3O` | `3J` | Batch 6 | `DB-1` | `Pending (Batch 6)` | None |
| `LEG-VIS-03` | `VIS` | Visitor Approval, Check-In/Out, Badge & Notification | `3O` | `3K`, `3M` | Batch 6 | `DB-4` | `Pending (Batch 6)` | None |
| `LEG-VIS-04` | `VIS` | Group Visitors & Contractor/Vendor Visitors | `3O` | `3J`, `3R` | Batch 6 | `DB-4` | `Pending (Batch 6)` | None |
| `LEG-VIS-05` | `VIS` | Visitor Safety Induction & Emergency Muster | `3O` | `3H`, `3R` | Batch 6 | `DB-4` | `Pending (Batch 6)` | None |
| `LEG-VIS-06` | `VIS` | Visitor Audit History, Privacy & Retention | `3O` | `3K` | Batch 6 | `DB-1` | `Pending (Batch 6)` | None |
| `LEG-VIS-07` | `VIS` | Visitor Access-Control Integration & Evacuation Reports | `3O` | `3K`, `3H` | Batch 6 | `DB-3` | `Pending (Batch 6)` | `OD-07` |
| `LEG-UTL-01` | `UTL` | Utility Accounts, Suppliers & Supply Points | `3P` | `3I`, `3J` | Batch 6 | `DB-4` | `Pending (Batch 6)` | None |
| `LEG-UTL-02` | `UTL` | Meters & Submeters Spatial/Occupier/Asset Links | `3P` | `3A`, `3B`, `3I` | Batch 6 | `DB-1` | `Pending (Batch 6)` | None |
| `LEG-UTL-03` | `UTL` | Manual, Imported & Automated Meter Readings | `3P` | `3G`, `3K` | Batch 6 | `DB-1` | `Pending (Batch 6)` | None |
| `LEG-UTL-04` | `UTL` | Utility Tariffs, Rate Schedules & Billing Periods | `3P` | `3I` | Batch 6 | `DB-1` | `Pending (Batch 6)` | None |
| `LEG-UTL-05` | `UTL` | Utility Bills, Taxes, Variances & Reconciliation | `3P` | `3I` | Batch 6 | `DB-1` | `Pending (Batch 6)` | None |
| `LEG-UTL-06` | `UTL` | Consumption, Demand, Cost & Emissions Analytics | `3P` | `3I`, `3K` | Batch 6 | `DB-1` | `Pending (Batch 6)` | None |
| `LEG-UTL-07` | `UTL` | Utility Budgets, Targets, Anomalies & Alerts | `3P` | `3I`, `3K` | Batch 6 | `DB-4` | `Pending (Batch 6)` | None |
| `LEG-UTL-08` | `UTL` | Utility Cost Allocation Across Parties/Occupiers | `3P` | `3I`, `3J` | Batch 6 | `DB-2` | `Pending (Batch 6)` | None |
| `LEG-UTL-09` | `UTL` | BMS/IoT Utility Data Ingestion & Data Quality | `3P` | `3B`, `3K` | Batch 6 | `DB-3` | `Pending (Batch 6)` | `OD-07` |
| `LEG-CS-01` | `CS` | End-to-End Customer Service Intake & Fulfilment | `3Q` | `3C`, `3E` | Batch 7 | `DB-1` | `Pending (Batch 7)` | None |
| `LEG-CS-02` | `CS` | Customer Service Request Channels & Entitlements | `3Q` | `3J`, `3K` | Batch 7 | `DB-1` | `Pending (Batch 7)` | None |
| `LEG-CS-03` | `CS` | Governed Hierarchical Service Catalogue & Sub-Services | `3Q` | `3K` | Batch 7 | `DB-4` | `Pending (Batch 7)` | `OD-22` |
| `LEG-CS-04` | `CS` | Parent/Child & Related Service Requests ('Sub-Links') | `3Q` | `3C` | Batch 7 | `DB-2` | `Pending (Batch 7)` | `OD-22` |
| `LEG-CS-05` | `CS` | Request-Specific Forms, Routing, Approvals & SLA | `3Q` | `3E`, `3K`, `3M` | Batch 7 | `DB-1` | `Pending (Batch 7)` | None |
| `LEG-CS-06` | `CS` | Service Request Cross-Module Links (WO/Booking/Asset/etc.) | `3Q` | `3B`, `3C`, `3N`, `3R` | Batch 7 | `DB-4` | `Pending (Batch 7)` | None |
| `LEG-CS-07` | `CS` | Requester Comms, Feedback, Closure & Reopen Audit | `3Q` | `3K` | Batch 7 | `DB-1` | `Pending (Batch 7)` | None |
| `LEG-CS-08` | `CS` | Client-Visible vs. Internal Data Boundaries & Cross-Account | `3Q` | `3J`, `3K`, `3M` | Batch 7 | `DB-0` | `Pending (Batch 7)` | None |
| `LEG-PLT-01` | `PLT` | Platform Core Pillar — Integrated Workspace | `3K` | All `3A–3R` | Batch 4 | `DB-3` | `Pending (Batch 4)` | None |
| `LEG-PLT-02` | `PLT` | Platform Core Pillar — Ease of Use | `3K` | `3A`, `3B`, `3G` | Batch 4 | `DB-3` | `Pending (Batch 4)` | None |
| `LEG-PLT-03` | `PLT` | Platform Core Pillar — Mobile-First Smartphone | `3G` | `3A`, `3B`, `3C`, `3D`, `3H`, `3R` | Batch 3 | `DB-3` | `Pending (Batch 3)` | `OD-17` |
| `LEG-PLT-04` | `PLT` | Executive Summary | `3K` | `3I` | Batch 4 | `DB-1` | `Pending (Batch 4)` | `OD-05` |
| `LEG-PLT-05` | `PLT` | Preferences | `3K` | All `3A–3R` | Batch 4 | `DB-4` | `Pending (Batch 4)` | `OD-06` |
| `LEG-PLT-06` | `PLT` | Reporting | `3K` | All `3A–3R` | Batch 4 | `DB-1` | `Pending (Batch 4)` | None |
| `LEG-PLT-07` | `PLT` | Systems Administration | `3K` | `3M` | Batch 4 | `DB-0` | `Pending (Batch 4)` | None |
| `LEG-PLT-08` | `PLT` | Web Services | `3K` | `3A`, `3B`, `3J`, `3O`, `3P` | Batch 4 | `DB-3` | `Pending (Batch 4)` | `OD-07` |
| `LEG-CAD-01` | `CAD` | Drawing-Centric Exchange | **`3A`** | `3B`, `3C`, `3G`, `3I`, `3K` | **Batch 1** | `DB-3` | **`Specified — Partial`** | `OD-08`, `FD-DEC-002..004` |
| `LEG-CAD-02` | `CAD` | As-Builts Register & Floor Plans | **`3A`** | `3I`, `3K`, `3L`, `3M` | **Batch 1** | `DB-3` | **`Specified — Partial`** | `OD-08`, `FD-DEC-001`, `FD-DEC-002` |
| `LEG-CAD-03` | `CAD` | MEP & Infrastructure Drawing Coupling | **`3A`** | `3B`, `3H`, `3I`, `3P`, `3R` | **Batch 1** | `DB-4` | **`Specified — Partial`** | `OD-08`, `FD-DEC-001`, `FD-DEC-003` |
| `LEG-CAD-04` | `CAD` | Spatial Context for Equipment & Workplace Assets | **`3A`** | `3B`, `3C`, `3D`, `3I`, `3J`, `3N`, `3P` | **Batch 1** | `DB-4` | **`Specified — Partial`** | `OD-03`, `OD-08`, `FD-DEC-005` |
| `LEG-SPC-01` | `SPC` | Facility & Building Information | `3I` | `3A`, `3B` | Batch 4 | `DB-0` | `Pending (Batch 4)` | None |
| `LEG-SPC-02` | `SPC` | Real Property & Real Estate Portfolio | `3I` | `3K` | Batch 4 | `DB-4` | `Pending (Batch 4)` | `OD-09` |
| `LEG-SPC-03` | `SPC` | Integrated Space Management | `3I` | `3A`, `3N` | Batch 4 | `DB-0` | `Pending (Batch 4)` | None |
| `LEG-SPC-04` | `SPC` | Work Space Utilization Analytics | `3I` | `3N`, `3K` | Batch 4 | `DB-1` | `Pending (Batch 4)` | None |
| `LEG-SPC-05` | `SPC` | Portfolio & Facility Cost Effectiveness | `3I` | `3B`, `3C`, `3P`, `3K` | Batch 4 | `DB-1` | `Pending (Batch 4)` | None |
| `LEG-CMP-01` | `CMP` | Capital Planning | `3I` | `3B`, `3H` | Batch 4 | `DB-2` | `Pending (Batch 4)` | `OD-18`, `FD-DEC-010` |
| `LEG-CMP-02` | `CMP` | Building Condition Assessment | `3H` | `3B`, `3I` | Batch 3 | `DB-4` | `Pending (Batch 3)` | `FD-DEC-009` |
| `LEG-CMP-03` | `CMP` | Documents Management | `3K` | All `3A–3R` (`3A`, `3B` heavy) | Batch 4 | `DB-3` | `Pending (Batch 4)` | None |
| `LEG-CMP-04` | `CMP` | Fire and Life Safety | `3H` | `3A`, `3B`, `3R` | Batch 3 | `DB-4` | `Pending (Batch 3)` | `OD-10` |
| `LEG-CMP-05` | `CMP` | Projects Management | `3I` | `3B`, `3L` | Batch 4 | `DB-0` | `Pending (Batch 4)` | None |
| `LEG-CMP-06` | `CMP` | Sustainability Management | `3P` | `3I`, `3K` | Batch 6 | `DB-0` | `Pending (Batch 6)` | None |
| `LEG-OPS-01` | `OPS` | CAI Module (Ambiguous Term) | `3J` | `3B`, `3H`, `3I` *(TBD)* | Batch 4 | `DB-4` | **`Decision Required`** | `OD-01` |
| `LEG-OPS-02` | `OPS` | Fleet Management | `3J` | `3B`, `3D`, `3H`, `3P` | Batch 4 | `DB-4` | `Pending (Batch 4)` | `OD-02`, `FD-DEC-012` |
| `LEG-OPS-03` | `OPS` | Furniture Management | `3J` | `3A`, `3B`, `3I` | Batch 4 | `DB-4` | `Pending (Batch 4)` | `OD-03`, `FD-DEC-012` |
| `LEG-OPS-04` | `OPS` | Key Management | `3J` | `3O` | Batch 4 | `DB-4` | `Pending (Batch 4)` | `OD-04` |

---

## 5. Batch 1 Parity & Verification Notes

- **Total Unique `LEG-*` IDs Allocated:** **`169 / 169`** (exact 1:1 parity with `Register v1.0` and `Matrix v1.2`; `0` orphans, `0` duplicates).
- **Batch 1 (`3A` + `3B`) Primary Coverage:** **`17 / 169`** primary IDs (`3A`: `4`, `3B`: `13`) plus **`18`** documented secondary cross-domain interfaces.
- **Runtime Verification Honesty:** **`169 / 169 Not Verified`** — functional specifications do not constitute implementation, database creation, or runtime test proof.

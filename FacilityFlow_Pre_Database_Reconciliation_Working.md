# FacilityFlow — Pre-Database CAFM Requirements Reconciliation Persistent Working File

**Document Version:** `v2.1` *(Phase 1 Closed Record + Workstream 3 Batch 0 & Batch 1 [`3A` & `3B`] Corrected & Independently Re-Reviewed — Stopped Before Batch 2)*  
**Status:** Active Persistent Working Record (Separate from `FacilityFlow_No_Code_Assessment_Working.md`)  
**Workstream Authority:** `docs/requirements/FacilityFlow_Pre_Database_Requirements_Reconciliation_and_Design_Plan_v0.4.md`  
**Execution Prompts:** `FacilityFlow_Pre_Database_CAFM_Reconciliation_Phase1_Execution_Prompt_v1.1.md` · `FacilityFlow_Phase1_Published_Deliverable_Integrity_Correction_Prompt_v1.2.md` · `FacilityFlow_Phase1_Final_Publication_and_QA_Reconciliation_Prompt_v1.3.md` · `FacilityFlow_Phase1_GitHub_Publication_Ledger_Finalization_Prompt_v1.3.md` · `FacilityFlow_Workstream3A-3R_Functional_Deep_Dive_Execution_Prompt_v1.0.md` · **`FacilityFlow_Workstream3_Batch1_Independent_Review_and_Correction_Prompt_v1.1.md`**  
**Date Opened:** `2026-12-11` | **Last Updated:** `2026-12-12`  
**Governance Boundary:** Pre-database functional specification & governance tracking only (Workstream 3 Batch 1 [`3A` & `3B`] corrected and independently re-reviewed; Batch 2 [`3C–3E`] NOT started). Does **not** authorize schema changes, application code edits, SQL/DDL execution, Supabase provisioning, Stage 3 approval, or Stage 4 start.  
**Protected Baselines Guard:** All `20` protected `docs/` baseline files (`Packages 2A–2F`, `Stage 1`, `Business & Property`, `Deployment`, `Navigation`, `Roadmap`, `Stage 3 v1.6`, `No-Code Assessment v3.0`, `FacilityFlow_No_Code_Assessment_Working.md v3.0`, `docs/audit-reports/*`), all `3` frozen Phase 1 core deliverables (`Plan v0.4`, `Register v1.0`, `Matrix v1.2`), `WS3A v1.0` (unchanged in Batch 1 review), and all `52` files in `src/` remain strictly read-only and unmodified.

---

## 1. Checkpoint Execution Tracker

| Checkpoint | Description | Status | Timestamp (UTC) | Key Output / Evidence |
|---|---|---|---|---|
| **Checkpoint 0** | Workspace & External Source Inventory, `v0.3` Defect Check, GitHub Comparison | **COMPLETE** | 2026-12-11 | 20 workspace docs + 52 `src/` files + 0 test files inventoried; Pastebin (19L / 5,633B) & GitHub `v0.3` (850L / 87,763B) fetched & fully read; 5/5 GitHub reference URLs verified byte-identical at check time. |
| **Checkpoint 1** | Author Corrected Planning Revision `v0.4` & Update Working File | **COMPLETE** | 2026-12-11 | Created `docs/requirements/FacilityFlow_Pre_Database_Requirements_Reconciliation_and_Design_Plan_v0.4.md` (866L / 93,669B); fixed `v0.3` header defect; updated Stages 28–31 (`Stage 3 v1.6` Draft / Option C preserved / `Stage 4` Not Started); logged `S3-BKL-01/02`; verified 142/142 `LEG-*` IDs, 3A–3R, DB-0..DB-4, 17 deliverables intact. |
| **Checkpoint 2** | Legacy Source Completeness Audit (Pastebin P01–P19 vs. `v0.3` & Clarifications) | **COMPLETE** | 2026-12-11 | 100% of Pastebin lines (`P01, P03, P05, P07, P09, P11, P13, P14, P16, P18, P19`), 4/4 core pillars, and 26/26 `P03` terms reconciled; caught 3 textual variances (P01 duplicate `3)`, P14 `Room, space` & omitted `Space`, P19 `parked` typo) and 27 un-ID'd explicit Pastebin items. |
| **Checkpoint 3** | Author `Legacy_CAFM_Requirements_Register.md` (142 Existing + Justified Additions) | **COMPLETE** | 2026-12-11 | Created `docs/requirements/Legacy_CAFM_Requirements_Register.md` (415L / 109,284B): `142/142` existing `LEG-*` IDs preserved verbatim across 13 families + `27` justified new Pastebin-backed IDs across 5 new families (`PLT`: 8, `CAD`: 4, `SPC`: 5, `CMP`: 6, `OPS`: 4) = **`169` unique `LEG-*` IDs**; logged `23` open decisions (`OD-01`–`OD-22`, incl. `OD-15b`). |
| **Checkpoint 4** | Deep Evidence Audit & `FacilityFlow_Legacy_Requirements_vs_Application_Traceability_Matrix.md` | **COMPLETE** | 2026-12-11 | Created `docs/requirements/FacilityFlow_Legacy_Requirements_vs_Application_Traceability_Matrix.md` (514L / 367,194B): 1:1 primary-key mapping of all `169` unique `LEG-*` IDs across 6 separate status layers + runtime (`169/169 Not Verified`), all 14 modules (+1 `TBD` for `CAI`), all 10 mandatory No-Code capabilities (+2 supporting), exact Stage 2 table/column citations (153 distinct tables validated against 213-table register), exact `src/` route citations (65 distinct routes validated against 74 routes), provisional `DB-0`–`DB-4`, and all 25 Plan `§6` domain-specific evidence attributes (`§6A–6I`). |
| **Checkpoint 5** | Independent Programmatic QA, Protected Baseline SHA-256 Verification & Full Read-Back | **COMPLETE** | 2026-12-11 | Independent QA caught & fixed 10 note-only matrix cells mislabelled `Decision Required (None)` → `Open (Phase 1 Discovery)`. Re-verified: 20/20 protected `docs/` SHA-256 unchanged, 52/52 `src/` untouched, 0 SQL/DDL, 0 broken Markdown tables, 100% 1:1 ID parity (`169` Register == `169` Matrix §5 == `169` Matrix §6), 142/142 `v0.3` IDs preserved verbatim, and direct disk read-back completed across all 4 deliverables. |
| **Checkpoint 5B** | Corrective QA `v1.2` — GFM §4.10 Structural Parser, GitHub Full-Byte Reconciliation & `213 / 213` Stage 2 Blueprint Column Audit | **COMPLETE** | 2026-12-11 | Fetched all 4 published GitHub raw files with cache-busting: proved pre-correction `4 / 4 EXACT BYTE MATCH` and verified `0` GFM §4.10 structural defects across all 4 deliverables (reported multi-line splits & `720 / 408 / 1,058 / 124` counts were external web-reader soft-wrap/blank-line collapse artifacts). Parsed `213 / 213` Stage 2 source package blueprints (`2A–2F`), caught & fixed 4 blueprint column-name/count discrepancies (`2F-T22`, `2D-T34`, `2D-T65`), and refined `LEG-PPM-21` (`DB-1` → `DB-4`) & `LEG-PPM-22` in `Matrix v1.1`. Preserved `Plan v0.4` & `Register v1.0` unchanged; upgraded Working File to `v1.1`; verified `12 / 12` closure criteria PASS (`CLOSED — READY FOR WORKSTREAM 3`, manual GitHub re-publication required for `Matrix v1.1` & `Working v1.1`). |
| **Checkpoint 5C** | Final Publication & QA Reconciliation (`Prompt v1.3`) — Post-User-Upload GitHub Byte Verification & Matrix Table-Census Resolution | **COMPLETE** | 2026-12-11 | Freshly fetched all 4 GitHub raw URLs with cache-busting and proved **`4 / 4 EXACT BYTE MATCH`** for the user-published `v1.1` release (`Plan v0.4`, `Register v1.0`, `Matrix v1.1`, `Working v1.1`). Resolved the `14/381` vs. `15/383` table-census conflict deterministically (`v1.0` = `14/381`; `v1.1` added 2-row `T01` Revision History = `15/383`; metadata-only `Matrix v1.2` adds 3rd revision row = **`15/384`**, `0` structural errors, `0` changes to any of the `169` `LEG-*` rows). Preserved `Plan v0.4` & `Register v1.0` unchanged; updated Working File to `v1.2` with three-part final gate (**`CLOSED — READY FOR USER AUTHORIZATION TO BEGIN WORKSTREAM 3`**; manual GitHub copy noted for metadata-only `Matrix v1.2` & `Working v1.2`). |
| **Checkpoint 5D** | GitHub Publication Ledger Finalization (`Prompt v1.3`) — Snapshot D Full-Byte Verification of Published `v1.2` Release | **COMPLETE (Phase 1 Closed)** | 2026-12-11 | Freshly fetched all 4 GitHub raw URLs with cache-busting after user upload of `Matrix v1.2` & `Working v1.2`: proved **`4 / 4 EXACT BYTE MATCH`** (`Plan v0.4`, `Register v1.0`, `Matrix v1.2`, pre-edit `Working v1.2`). Preserved Plan `v0.4`, Register `v1.0`, and Matrix `v1.2` (`15` tables / `384` data rows / `169` IDs) strictly untouched; demoted stale Snapshot C pending-upload statements to historical context; created `Working File v1.3` with Snapshot D as current record (Phase 1 closed historical baseline). |
| **WS3 Batch 0** | Workstream 3 Baseline, `169`-ID Domain Allocation (`3A–3R`), Single-Owner Concept Map, Decision Register (`23` `OD-*` Carry-Forward) & Acceptance Framework | **COMPLETE** | 2026-12-11 | Verified all `20` protected `docs/` + `3` frozen Phase 1 baselines byte-identical (`Plan v0.4`, `Register v1.0`, `Matrix v1.2`); inspected Stage 2 `2B`/`2C`/`2D`/`2A`/`2F` column blueprints, Stage 3 `v1.6` RLS matrix, and `src/config/routes.ts` (`74` routes); created 4 master governance files allocating **`169 / 169`** unique `LEG-*` IDs across `3A–3R` (`0` gaps, `0` duplicates), preserving all **`23 / 23`** `OD-*` decisions verbatim, and establishing authoritative concept ownership across `3A–3R`. |
| **WS3 Batch 1** | Domains **`3A`** (Drawing/CAD/BIM/Spatial) & **`3B`** (Asset Management, Transfer, Condition & Lifecycle) Functional Specifications, Acceptance Scenarios & Independent QA | **COMPLETE (Superseded by `v1.1` / `v2.1` Review Below)** | 2026-12-11 | Created complete `26`-section specifications `WS3A v1.0` (`LEG-CAD-01..04`, `12` `FD-3A-*`, `18` `AT-3A-*`, `5` `FD-DEC-001..005`) and `WS3B v1.0` (`LEG-AST-01..13`, `12` `FD-3B-*`, `24` `AT-3B-*`, `7` `FD-DEC-006..012`); verified **`0`** GFM §4.10 structural errors across all `44` new tables / `572` rows, **`0`** bad Stage 2 table/column references, **`0`** SQL/DDL, **`20 / 20`** protected `docs/` + **`3 / 3`** frozen Phase 1 + **`52 / 52`** `src/` files unchanged; stopped cleanly before **Batch 2 (`3C–3E`)**. |
| **WS3 Batch 1 Review (`v1.1` / `v2.1`)** | Targeted Independent Review & Correction of Batch 1 (`Prompt v1.1`) — Acceptance Catalogue Row Integrity, `AT-3B-23/24` Traceability, `FD-DEC-007` Partial-Receipt Sub-Decision, M04 Route Count, `3L` Mobilization Ownership & `3I`/`3P`/`3K`/`3B`/`3H` Ownership Clarifications | **COMPLETE — CORRECTED & INDEPENDENTLY RE-REVIEWED (STOPPED BEFORE BATCH 2)** | 2026-12-12 | Freshly fetched all `7` published GitHub raw Batch 1 files (`7 / 7 EXACT BYTE MATCH` pre-correction; verified `0` physical split rows in GitHub/workspace `Acceptance Catalogue v1.0`); applied targeted Corrections `A–F` across `5` affected Batch 1 files (`v1.0` → `v1.1`) while preserving `WS3A v1.0` and all `23` protected/frozen baselines untouched; validated with separate **GFM §4.10 parser** (`0` err across `48` tables / `581` rows) AND **strict semantic scenario-row integrity validator** (`42 / 42` single-line 7-cell scenarios, `0` err); upgraded Working File to `v2.1`; stopped cleanly before **Batch 2 (`3C–3E`)**. |

---

## 2. Checkpoint 0 — Complete Workspace & External Source Inventory

### 2.1 AI Studio Workspace Documentation Inventory (`20` Files in `docs/`)

| # | Workspace File Path | Observed Version / Status | Lines / Bytes | SHA-256 (12-char) | Read Status | Evidence Role |
|---:|---|---|---:|---|---|---|
| 1 | `docs/FacilityFlow_Business_and_Property_Architecture.md` | Formally Approved (2026-12-03) | 112L / 5,236B | `21a598b78ad9` | **Fully Read** | 7-part structure, `account_id` vs `tenant_id`, optional BRM/CM, 5-level hierarchy |
| 2 | `docs/FacilityFlow_Deployment_and_Database_Architecture.md` | v1.0 — Pending Formal Review | 295L / 42,789B | `0fc0cd6537bb` | **Fully Read (Targeted + Structural)** | 3 deployment models, PostgreSQL parity, storage/auth portability |
| 3 | `docs/FacilityFlow_Development_Roadmap.md` | Version 1.0 — Approved Authoritative | 186L / 19,662B | `6244cfeecb68` | **Fully Read** | 14-module to 10-milestone mapping, M1A/M1B split, 74 routes |
| 4 | `docs/FacilityFlow_Navigation_and_Dynamic_Linking_Architecture.md` | Proposed Target — Pending Approval | 332L / 44,195B | `118d64fc7223` | **Fully Read (Targeted + Structural)** | `ROUTE_REGISTRY`, `buildRoute`, `RecordLink`, `NavigationResolver`, `RouteGuard` |
| 5 | `docs/FacilityFlow_Stage1_Business_Data_Model.md` | Formally Approved Stage 1 (2026-12-04) | 214L / 31,677B | `df47f06a9025` | **Fully Read** | 12 locked business/data decisions, ERDs A & B, entity catalogue |
| 6 | `docs/database/stage-2/Package_2A_Platform_Identity_Organisations_and_Commercial_Core.md` | Locked Stage 2 Baseline (Approved via 2E v1.5) | 1,885L / 244,041B | `3ee91f0418f1` | **Programmatically Parsed + Targeted Read** | 37 tables (`2A-T01`–`2A-T37`): accounts, identity, orgs, vendors, teams, BRM, contracts, federation |
| 7 | `docs/database/stage-2/Package_2B_Portfolios_Sites_Locations_Occupancy_and_Workplace.md` | Locked Stage 2 Baseline (Approved via 2E v1.5) | 1,678L / 264,050B | `af01b209d2ba` | **Programmatically Parsed + Targeted Read** | 20 tables (`2B-T01`–`2B-T20`): portfolios, sites, 5-level locations, floor plans, occupancy, occupants |
| 8 | `docs/database/stage-2/Package_2C_Modules_01_to_05_Operational_Core.md` | Locked Stage 2 Baseline (Approved via 2E v1.5) | 3,264L / 491,053B | `80486061800b` | **Programmatically Parsed + Targeted Read** | 54 tables (`2C-T01`–`2C-T54`): dashboards, reservations, moves, assets, meters, SLAs, service desk, WOs, PPM |
| 9 | `docs/database/stage-2/Package_2D_Modules_06_to_14_Enterprise_Modules.md` | Locked Stage 2 Baseline (Approved via 2E v1.5) | 3,806L / 545,052B | `f08cb3594727` | **Programmatically Parsed + Targeted Read** | 65 tables (`2D-T01`–`2D-T65`): inspections, inventory, procurement, visitors, projects, QHSE/PTW/incidents, utilities, reports, admin, docs |
| 10 | `docs/database/stage-2/Package_2E_Final_Schema_Consolidation_and_Cross_Package_Integration_Audit.md` | **v1.5 — APPROVED & CLOSED** | 1,297L / 240,832B | `693a9a854a2c` | **Programmatically Parsed (213/213) + Targeted Read** | Authoritative 213-table master register (`§14.3`), scope taxonomy, `2E-T01 iso_currencies` |
| 11 | `docs/database/stage-2/Package_2F_No_Code_Metadata_Governance_and_Runtime_Core.md` | **v1.7 — APPROVED Addendum** | 2,381L / 335,900B | `55d76ce3ff89` | **Programmatically Parsed (36/36) + Targeted Read** | 36 core No-Code tables (`2F-T01`–`2F-T36`) + 20 approved existing-table amendments |
| 12 | `docs/database/stage-3/FacilityFlow_Stage3_Security_Architecture_and_Permissions_Model.md` | **v1.6 — Draft for Technical Review — Not Yet Approved** | 859L / 280,970B | `380e27152dba` | **Targeted Read + Verified** | Security architecture, Model B, Stage 31 Option C, 62 acceptance scenarios |
| 13 | `docs/database/stage-3/FacilityFlow_Stage3_RLS_Policy_Matrix_213_Tables.md` | **v1.6 — Draft for Technical Review — Not Yet Approved** | 336L / 256,145B | `933c105f7e43` | **Programmatically Parsed (213/213) + Targeted Read** | Complete 213-table RLS template mapping (`TPL-01`–`TPL-15`) |
| 14 | `docs/architecture/FacilityFlow_No_Code_Architecture_and_Gap_Assessment.md` | **v3.0 — Stage 31 Synchronized** | 900L / 231,637B | `4b1504a9e055` | **Targeted Read (Capabilities, Scorecard, ADRs, Gaps)** | 3 foundational + 9 builders (reconciled with locked 10 mandatory capabilities), `NC-GAP-01..16` |
| 15 | `docs/architecture/_working/FacilityFlow_No_Code_Assessment_Working.md` | **v3.0 — Stage 31 Synchronized** | 1,351L / 315,645B | `fcb5e5754990` | **Inventory & Status Verified (Read-Only)** | Separate No-Code/Stage 31 working record (must remain unmodified) |
| 16 | `docs/audit-reports/Audit_Progress_and_Verification_Status.md` | 2026-12-01 (Read-only audit) | 69L / 9,367B | `bc6e8afff769` | **Targeted Read** | Batch 1–2 audit progress & workspace protection status |
| 17 | `docs/audit-reports/Batch_01_Architecture_and_Page_Register_Audit.md` | 2026-12-01 (Reconstructed) | 297L / 47,291B | `e5df6bea20d5` | **Targeted Read** | 68-page / 73-route Page Register & Blueprint audit |
| 18 | `docs/audit-reports/Batch_02_Database_Audit_Verified.md` | 2026-12-01 (Verified) | 186L / 25,882B | `dae536ddfcc7` | **Targeted Read** | Starter schema discrepancy verification |
| 19 | `docs/audit-reports/Master_Discrepancy_Register.md` | 2026-12-01 (43 discrepancies) | 91L / 29,131B | `c8a8dbcf7a66` | **Fully Read** | 41 verified + 2 pending Batch 3 discrepancies (`FF-B1-001`..`FF-B3-OBS-02`) |
| 20 | `docs/audit-reports/Navigation_Routing_and_Dynamic_Linking_Readiness.md` | 2026-12-03 (Inspection Complete) | 254L / 34,994B | `acff9ceb55ac` | **Targeted Read** | M1A frontend routing/linking readiness audit |

### 2.2 React/TypeScript Application Source Inventory (`src/`)

- **Total source files inspected:** `52` files in `src/`.
- **Automated tests found:** **`0`** (`0` unit/integration/e2e `.test.*` or `.spec.*` files in workspace).
- **Implemented vs. Placeholder Routes (Verified directly from `src/App.tsx` and `src/config/routes.ts`):**
  - Total registered routes: **`74`** (`68` Blueprint pages / `73` Blueprint route patterns [`71` Internal + `2` External Portals] + `1` Product Extension route `/app/preferences/appearance`).
  - **Active functional prototype routes (`2 / 74`):**
    1. `/app/dashboard` (`Page 4.1.1` Executive Dashboard) → `<ExecutiveDashboardHostPage />` (`ExecutiveDashboardPage` + `ExecutiveDashboardRefinedPage`, backed strictly by static in-memory `src/data/demoPortfolio.ts` and `localStorage` via `src/services/dashboardService.ts`; zero live backend/API/auth/RLS).
    2. `/app/preferences/appearance` (Product Extension) → `<AppearanceGalleryPage />` (6 themes × Light/Dark/System + local corporate lock demo backed strictly by browser `localStorage` via `src/services/preferencesService.ts`).
  - **Placeholder routes (`72 / 74`):** All remaining `70` Internal Blueprint routes across Modules 01–14 (including `4.1.2`, `4.1.3`, and every route in Modules 02–14) plus both External Portal routes (`/portal/vendor/work-orders` and `/portal/employee/home`) render `<PlannedFeaturePage entry={entry} />`.
  - **Shared Shell & Responsive Chrome:** `AppShell`, `PortalShell`, `SidebarNav`, `TopHeader`, `MobileBottomBar` (`<768px`, 5 shortcuts), `useViewportTier` (5 responsive tiers), `PortfolioScopeContext` (3 demo sites), `DemoPersonaContext` (demo persona switcher — not real authentication), `ThemeContext`, `ToastContext`.
  - **No-Code / Dynamic Navigation Gap (`NC-GAP-16`):** `src/config/routes.ts` still uses static `samplePath` fake IDs; `buildRoute()`, `RecordLink`, `NavigationResolver`, `RouteGuard`, `AccountSessionContext`, and all 10 No-Code builders are **not implemented** in `src/`.

### 2.3 External & Unavailable Sources + GitHub Comparison Check

| Source | Location / URL | Availability & Check Result | Exact Size / Hash | Read Status | Impact / Notes |
|---|---|---|---|---|---|
| **Original Legacy CAFM Requirements** | `https://pastebin.com/raw/G4TfnBiC` | **FOUND (Fetched externally)** | 19 lines / 5,633 bytes | **Fully Read Verbatim** | Primary legacy source; lines P01–P19 captured completely. |
| **Existing Planning Document `v0.3`** | Local AI Studio workspace: **NOT FOUND**. Fetched from GitHub raw: `https://raw.githubusercontent.com/hammmer/chatgpt-gemini/refs/heads/main/FacilityFlow_Pre_Database_Requirements_Reconciliation_and_Design_Plan_v0.3.md` | **NOT FOUND in AI Studio Workspace; FOUND on GitHub (`HTTP 200`)** | 850 lines / 87,763 bytes | **Fully Read Verbatim (Lines 1–850)** | **Confirmed Metadata Defect:** Filename says `v0.3`, header says `Document version: 0.2`, `Supersedes: v0.2`, change note says `Revision 0.2`. Historical input preserved untouched; corrected in new `v0.4` file. |
| **GitHub Ref 1:** Stage 3 RLS Matrix v1.6 | `.../FacilityFlow_Stage3_RLS_Policy_Matrix_213_Tables.md` | **Checked (`HTTP 200`) — Exact Match** | 256,145B (`933c105f7e43`) | Verified SHA-256 vs local | Point-in-time parity verified on 2026-12-11; no ongoing auto-sync assumed. |
| **GitHub Ref 2:** Stage 3 Security Arch v1.6 | `.../FacilityFlow_Stage3_Security_Architecture_and_Permissions_Model.md` | **Checked (`HTTP 200`) — Exact Match** | 280,970B (`380e27152dba`) | Verified SHA-256 vs local | Point-in-time parity verified on 2026-12-11. |
| **GitHub Ref 3:** No-Code Assessment v3.0 | `.../FacilityFlow_No_Code_Architecture_and_Gap_Assessment.md` | **Checked (`HTTP 200`) — Exact Match** | 231,637B (`4b1504a9e055`) | Verified SHA-256 vs local | Point-in-time parity verified on 2026-12-11. |
| **GitHub Ref 4:** No-Code Working File v3.0 | `.../FacilityFlow_No_Code_Assessment_Working.md` | **Checked (`HTTP 200`) — Exact Match** | 315,645B (`fcb5e5754990`) | Verified SHA-256 vs local | Point-in-time parity verified on 2026-12-11. |
| **GitHub Ref 5:** Package 2E v1.5 | `.../Package_2E_Final_Schema_Consolidation_and_Cross_Package_Integration_Audit.md` | **Checked (`HTTP 200`) — Exact Match** | 240,832B (`693a9a854a2c`) | Verified SHA-256 vs local | Point-in-time parity verified on 2026-12-11. |
| **Live PostgreSQL / Supabase / Runtime Tests** | N/A (Stage 4 Not Started / Not Authorized) | **NOT AVAILABLE / NOT EXECUTED** | — | `NOT VERIFIED` | Physical DB constraints, RLS enforcement, poolers, BI connectors, and live UI-to-DB flows remain `Not Verified`. |
| **Prior Batch 3 Raw Files (`Module_01`–`05` TXT / Spec JSON)** | `public/assets/aistudio/` (protected reference files) | **Not Audited in Batch 3 (`FF-B3-OBS-01/02`)** | — | `Not Verified` (per Master Discrepancy Register) | Recorded honestly where relevant; does not block Phase 1 legacy reconciliation. |

---

## 3. Working Notes & Decisions Log (Updated Progressively)

- **No-Code Capability Reconciliation (`Prompt §3.4`):**
  - Locked **10 mandatory No-Code capabilities**: (1) Visual Form Builder, (2) Page & Layout Builder, (3) Workflow Designer, (4) Business Rules Engine, (5) Automation Builder, (6) Custom Module / Entity Builder, (7) Report & Dashboard Designer, (8) Permissions Configuration (server-side/RLS), (9) Configuration Publishing (draft/preview/validate/publish/version/config-only rollback), (10) Multi-Tenant Configuration (independent account config/inheritance/overrides/governance).
  - Reconciliation with `No-Code Assessment v3.0` (`3 foundational + 9 additional builders`):
    - **3 Core Foundational** (`Permissions Configuration`, `Configuration Publishing & Rollback`, `Multi-Tenant Configuration & Portability`) = Locked Mandatory `#8`, `#9`, `#10`.
    - **7 of the 9 Builders** (`Visual Form Builder`, `Page & Layout Builder`, `Workflow & Approval Designer`, `Business Rules Builder`, `Automation Builder`, `Custom Entity & Module Extension Builder`, `Dashboard & Report Builder`) = Locked Mandatory `#1`–`#7`.
    - **2 Supporting / Extended Builders** retained in the wider design (outside the locked 10 mandatory count): `List & View Builder` and `Document & Notification Template Builder`.
- **Stage 3 Review Backlog (Carry Forward — Do Not Fix in Phase 1):**
  - **S3-BKL-01:** `FacilityFlow_Stage3_RLS_Policy_Matrix_213_Tables.md` v1.6 (`TPL-02` / detailed `2A-T03` row) states the zero-grant SQL privilege gate stops queries before RLS while also stating `RG-02` evaluates `FALSE`; align wording with Security Architecture v1.6 `SEC-07`, which clarifies `RG-02` is not executed when blocked at the SQL privilege gate and serves strictly as defense-in-depth if a query reaches RLS (e.g., via misconfiguration).
  - **S3-BKL-02:** `FacilityFlow_Stage3_Security_Architecture_and_Permissions_Model.md` v1.6 `§4.6.2` describes Option C as “100% technically coherent, secure and portable across all three deployment models”, while its QA boundary states live deployment/runtime checks and some managed-platform configurability remain unverified; add a design-level qualification during consolidated Stage 3 review so design assessment is never mistaken for runtime proof.
- **Exact Next Action (Phase 2 Handoff — Not Yet Authorized):** Await user/product-owner review of the four Phase 1 deliverables and triage of the `23` logged open decisions (`OD-01`–`OD-22`, including `OD-15b`, prioritizing `OD-01` `CAI Module`, `OD-08` CAD/BIM formats/licensing, `OD-11..15b` PPM/SLA rules, and `OD-20..22` Governance/HR/Customer Service sub-links). Once Phase 1 is accepted, execute **Workstream 3 domain deep dives (`3A–3R`)** followed sequentially by Workstreams 4, 5, 6, and 7 per `Plan v0.4`.

---

## 4. New `LEG-*` ID Allocation Log (`27` Justified Additions Beyond `142` Preserved `v0.3` IDs)

All `142` pre-existing `v0.3` IDs (`WO`: 15, `PPM`: 23, `SLA`: 18, `STK`: 7, `AST`: 13, `MOB`: 7, `GOV`: 8, `QHSE`: 13, `WF`: 7, `BKG`: 7, `VIS`: 7, `UTL`: 9, `CS`: 8) are preserved verbatim with zero renumbering, zero deletions, and zero `FF-REQ-*` replacements. Exactly `27` new IDs were allocated across `5` new families strictly to close verified omissions of explicit Pastebin `P01`–`P11` pillars, module terms, and spatial-coupling requirements:

| Family | Allocated IDs | Count | Pastebin Source Basis | Open Decisions Linked |
|---|---|---:|---|---|
| `PLT` | `LEG-PLT-01` .. `LEG-PLT-08` | 8 | `P01` (Pillars 1, 3a, 3b), `P03` (`Executive Summary`, `Preferences`, `Reporting`, `Systems Administration`, `Web Services`), `P11` | `OD-05`, `OD-06`, `OD-07`, `OD-17` |
| `CAD` | `LEG-CAD-01` .. `LEG-CAD-04` | 4 | `P01` (Pillar 2), `P03` (`As-Builts`), `P05` (MEP & spatial context), `P11` | `OD-03`, `OD-08` |
| `SPC` | `LEG-SPC-01` .. `LEG-SPC-05` | 5 | `P03` (`Facility`, `Building information`, `Real Property`), `P05`, `P07` (`Integrated Space Management`), `P09` (`Work Space Utilization`, `Real Estate Portfolio and Costs`) | `OD-09` |
| `CMP` | `LEG-CMP-01` .. `LEG-CMP-06` | 6 | `P03` (`Capital Planning`, `Condition Assessment`, `Documents`, `Fire and Life Safety`, `Projects`, `Sustainability`), `P07`, `P09`, `P11` | `OD-10`, `OD-18` |
| `OPS` | `LEG-OPS-01` .. `LEG-OPS-04` | 4 | `P03` (`CAI Module`, `Fleet Management`, `Furniture`, `Key Management`), `P05` (`furniture, computers`) | `OD-01`, `OD-02`, `OD-03`, `OD-04` |
| **Total New** | **5 New Families** | **27** | **100% backed by explicit Pastebin `P01`–`P11` text** | — |

---

## 5. Checkpoint 4 — Computed Cross-Layer Coverage Snapshot (`169` Unique `LEG-*` IDs)

- **Application (`src/`):** `0` `Implemented — Verified` · `5` `Implemented — Partial` (`LEG-PLT-01..05` shell/theme/static demo dashboard only) · `163` `Missing` · `1` `Decision Required` (`LEG-OPS-01` `CAI Module`).
- **Architecture:** `123` `Designed — Approved` · `40` `Designed — Draft` · `6` `Decision Required`.
- **Stage 2 Database (`2A–2F`, 213 Tables):** `116` `Designed — Approved` · `17` `Designed — Draft` · `35` `Missing` · `1` `Decision Required`.
- **No-Code Capability Layer (Locked 10 + 2 Supporting):** `168` `Designed — Approved` · `1` `Decision Required`.
- **Stage 3 Security / RLS (`v1.6` Draft):** `168` `Designed — Draft` · `1` `Decision Required`.
- **Roadmap (`v1.0`):** `162` `Planned` · `3` `Implemented — Partial` · `4` `Decision Required`.
- **Live Runtime / DB / RLS / Automated Tests:** **`169 / 169 Not Verified`** (`0` automated test files exist in workspace).
- **Provisional Database Impact (`DB-0`–`DB-4` — Proposals Only, Never Approved; updated in `Matrix v1.1` / Checkpoint 5B):** `DB-0`: **`20`** (`11.8%`) · `DB-1`: **`55`** (`32.5%`) · `DB-2`: **`26`** (`15.4%`, provisional BCR candidates only) · `DB-3`: **`9`** (`5.3%`) · `DB-4`: **`59`** (`34.9%`). *(Prior `v1.0` snapshot was `DB-1: 56 / DB-4: 58`; `LEG-PPM-21` reclassified `DB-1` → `DB-4` after column-level audit against `Package 2C` blueprints `2C-T46..T51`.)*

---

## 6. Checkpoint 5 — Independent Programmatic QA & Read-Back Verification Log

| Verification Check | Result | Evidence |
|---|---|---|
| **Protected Baselines SHA-256 (`20 / 20` `docs/` files)** | **PASS (`20 / 20` exact match)** | Every SHA-256 hash recorded in `§2.1` matched byte-for-byte after all Phase 1 edits. Total `docs/` files = `24` (`20` protected + `4` new in `docs/requirements/`). |
| **Application Code & Repo Protection (`src/`, `package.json`, `public/`)** | **PASS (`0` edits)** | `52 / 52` files in `src/` unmodified; zero SQL/DDL, zero Supabase provisioning, zero Stage 3 approval, zero Stage 4 start. |
| **Plan `v0.4` Preservation vs. `v0.3`** | **PASS (`142 / 142` exact ordered match)** | All `142` existing `LEG-*` IDs, `3A–3R`, `DB-0..DB-4`, 17 deliverables preserved; `v0.3` metadata defect documented; Stages 28–31 (`Stage 3 v1.6` Draft, Option C) and `S3-BKL-01/02` logged. |
| **Register ↔ Matrix 1:1 ID Parity** | **PASS (`169 == 169 == 169`)** | Exact set equality across Register (`169`), Matrix §5 (`169`), and Matrix §6 (`169`); zero duplicates; zero missing; zero `FF-REQ-*` replacements. |
| **Stage 2 Table ID & `src/` Route Validation** | **PASS (`0` invalid refs)** | All `153` distinct Stage 2 table IDs cited in Matrix validated against `213`-table `Package 2E v1.5` register; all `65` distinct backticked routes validated against `src/config/routes.ts`. |
| **No-Code 10 Mandatory Capabilities & 14-Module Bounds** | **PASS** | All 10 locked mandatory No-Code capabilities + 2 supporting builders explicitly mapped; zero Module 15 introduced; `account_id` vs. `tenant_id` preserved. |
| **SQL/DDL Prohibition & Markdown Table Integrity** | **PASS (`0` hits / `0` broken rows)** | `0` SQL code blocks or DDL statements across all 4 files; `0` malformed Markdown table rows across all 4 files. |
| **QA Defect Caught & Remediated Before Sign-Off** | **FIXED & RE-VERIFIED** | Independent QA detected `10` Matrix §5 cells mislabelled `Decision Required (None)` where an explanatory note existed without an open decision ID (`LEG-WO-04`, `PPM-05/13/14`, `SLA-06/16`, `GOV-08`, `PLT-06`, `SPC-01`, `CMP-02`); corrected to `Open (Phase 1 Discovery) · None (...)` and re-verified (`0` remaining). |
| **Direct Disk Read-Back Verification** | **PASS (`4 / 4` deliverables)** | Headers, governance boundaries, summary totals, and closing sections of all 4 files directly read back from disk via `view_file` after final edits. |

---

## 7. Checkpoint 5B — Corrective QA `v1.2` Report (`Prompt v1.2`)

### 7.1 Historical Pre-User-Republication Snapshot *(Superseded by `§8.2`)*

- **Historical Context (`Checkpoint 5B` — Pre-User-Republication Snapshot):** The table below is preserved strictly as historical audit evidence from before the user manually uploaded `Matrix v1.1` and `Working v1.1` to GitHub. **Current post-publication verification results are recorded in `§8.2` and the Final Manifest.**
- **Consistent Line-Counting Convention:** **Physical LF Line Count** (`data.count(b'\n') == len(text.splitlines())`, UTF-8, `0` CRLF bytes, trailing LF `\n` verified present on every file; final newline terminates the last line and does not create an extra empty line).
- **Pre-Correction GitHub Fetch Verification (`2026-12-11`, cache-busted `?cb=<ts>` + `Cache-Control: no-cache`):** All four initial GitHub raw files (`Plan v0.4`, `Register v1.0`, `Matrix v1.0`, `Working v1.0`) matched the pre-correction AI Studio workspace files **`4 / 4 EXACT BYTE MATCH`**.
- **Root-Cause Proof of Web-Reader Soft-Wrap Artifact (`720 / 408 / 1,058 / 124`):** Direct raw-byte inspection confirmed `0` `\r`, `0` `\u2028`/`\u2029`/`\x0b`/`\x0c`, and `0` physically split table rows (`Matrix` `LEG-WO-01` and `Register` `LEG-WO-04` are single physical LF lines; browser/web-reader presentation soft-wrapped wide lines).
- **Historical Snapshot A (Pre-User-Upload of `v1.1`, Superseded by `§8.2`):**

| Deliverable | Historical `v1.1` Workspace | Historical GitHub `v1.0` Snapshot | Historical Status *(Superseded)* | Historical GitHub `v1.0` SHA-256 | Historical Action *(Completed in `§8.2`)* |
|---|---|---|---|---|---|
| `FacilityFlow_Pre_Database_Requirements_Reconciliation_and_Design_Plan_v0.4.md` | `v0.4` | `v0.4` (`866` LF / `93,739` B) | `EXACT BYTE MATCH` | `5e376aacd474026895731bb85c3011a36d2c582ad9d86729370bc446feeabca2` | None required |
| `Legacy_CAFM_Requirements_Register.md` | `v1.0` | `v1.0` (`415` LF / `109,381` B) | `EXACT BYTE MATCH` | `8f8a3f00265da281a55087b7357cbda106971e3e797d121f125b6e9919b29f43` | None required |
| `FacilityFlow_Legacy_Requirements_vs_Application_Traceability_Matrix.md` | `v1.1` | `v1.0` (`513` LF / `367,214` B) | `CONTENT DIFFERENCE` *(historical)* | `271e89a513d0214c76e8ba282d2b8545ed38ff06e462b9bd8ec1b81c579f5503` | Completed by user (`v1.1` verified `EXACT BYTE MATCH` in `§8.2`) |
| `FacilityFlow_Pre_Database_Reconciliation_Working.md` | `v1.1` | `v1.0` (`147` LF / `24,051` B) | `CONTENT DIFFERENCE` *(historical)* | `c1ff1a78110142c1afa20160e1d6b7bca601a85b1f1f51fe4090b043bd76c65b` | Completed by user (`v1.1` verified `EXACT BYTE MATCH` in `§8.2`) |

### 7.2 Genuine GFM §4.10 Markdown-Aware Structural Validation Results

A deterministic GFM §4.10 structural parser checked every Markdown table in all four deliverables (detecting headers, separator rows, escaped pipes `\|`, pipes inside inline backtick code spans, unclosed backticks, missing outer pipes, orphan continuation rows, column-count mismatches, and blank-line table boundaries):

| Deliverable | Tables Checked | Data Rows Checked | Key Table Column Guarantees | Structural Errors Before | Structural Errors Remaining | Result |
|---|---:|---:|---|---:|---:|---|
| `Plan v0.4` | `3` | `24` | All summary/schedule/deliverable tables exact | `0` | `0` | **PASS** |
| `Register v1.0` | `23` | `258` | All `18` family tables (`§3.1–§3.18`) exact `10` cols (`169` single-line rows) + `5` summary/decision tables | `0` | `0` | **PASS** |
| `Matrix v1.1` | `15` | `383` | `§5` master table exact `19` cols (`169` single-line rows) + `§6A–§6I` evidence tables (`169` rows) + `5` summary/revision tables | `0` | `0` | **PASS** |
| `Working v1.1` | `10` | Verified post-save | All checkpoint, inventory, QA, closure & manifest tables validated post-save | `0` | `0` | **PASS** |

### 7.3 Stage 2 (`213 / 213`) Column Blueprint Audit & Focused Content Review (`Matrix v1.1`)

All `213 / 213` Stage 2 table column blueprints were parsed directly from `Packages 2A–2F` (not only the `Package 2E v1.5` master table-name register) and cross-checked against every `2X-TNN.column_name` and `(NN cols)` assertion in the Traceability Matrix, alongside the 12 focused review areas in Prompt `§5`:

| # | Defect / Refinement Area | Finding in `Matrix v1.0` | Correction Applied in `Matrix v1.1` | Post-Edit Verification |
|---:|---|---|---|---|
| 1 | `2F-T22` `form_definitions` (`LEG-WO-02`, §5 & §6A) | Cited nonexistent columns `entity_type`, `schema_json`. | Replaced with verified Package 2F columns: `target_entity_source`, `platform_entity_id`, `custom_entity_definition_id`, `form_mode`, `layout_schema_json`, `conditional_rules_ast_json`. | **PASS (`0` mismatches)** |
| 2 | `2D-T34` `incidents` (`LEG-QHSE-09..11`, §5) | Cited `22 cols`. | Corrected to verified Package 2D blueprint count: **`44 cols`**. | **PASS (`0` mismatches)** |
| 3 | `2D-T65` `comments` (`LEG-CS-07`, §5 & §6H) | Cited `26 cols`. | Corrected to verified Package 2D blueprint count: **`21 cols`**. | **PASS (`0` mismatches)** |
| 4 | `2D-T65` `comments` (`LEG-CS-08`, §5 & §6H) | Cited nonexistent column `visibility_scope`. | Replaced with verified Package 2D columns: `visibility`, `is_internal_note`. | **PASS (`0` mismatches)** |
| 5 | Focused Review: `LEG-PPM-21` & `LEG-PPM-22` (§5, §6B & §3.3) | Generic `2C-T46..T51` citation; `LEG-PPM-21` classified `DB-1`. | Replaced with exact blueprint columns (`2C-T46.revision`/`safety_requirements`, `2C-T47` lacks `is_safety_check`, `2C-T48.plan_revision`/`job_plan_revision`/`last_executed_at`, `2C-T49` lacks `last_executed_at`, `2C-T51.plan_revision_snapshot`, `2C-T37.source_job_plan_task_id`); reclassified `LEG-PPM-21` **`DB-1` → `DB-4`** (consistent with `LEG-PPM-03` & `LEG-PPM-13`), updating §3.3 totals to `DB-0: 20, DB-1: 55, DB-2: 26, DB-3: 9, DB-4: 59`. | **PASS (`sum = 169`)** |
| 6 | Remaining 11 Focused Review Areas (Prompt `§5`) | Verified `LEG-PPM-03/13/14/16/19`, `LEG-WO-03/07`, `LEG-SLA-08/09` (`OD-15b`), `LEG-STK-03/06`, `LEG-AST-06`, `LEG-BKG-04/05`, `LEG-WF-*`, `LEG-QHSE-13`, `LEG-VIS-*`, `LEG-UTL-*`, `LEG-CS-*`. | Confirmed all column-level citations and conservative `DB-2`/`DB-4` classifications align with `Packages 2A–2F` blueprints and open decisions (`OD-01`–`OD-22`). | **PASS (`0` mismatches across `213 / 213` blueprints & `25 / 25` column-count citations)** |

### 7.4 Phase 1 Closure Criteria Verification (`Prompt §8`) & Final Gate

| # | Prompt `§8` Closure Criterion | Status | Verification Evidence |
|---:|---|---|---|
| 1 | Register family tables have valid, consistent 10-column rows | **PASS** | `18 / 18` family tables (`§3.1–§3.18`) parsed cleanly with exact `10` columns across all `169` single-line rows (`0` errors). |
| 2 | Matrix `§5` has exactly 169 valid, consistent 19-column data rows | **PASS** | `169 / 169` single-line rows parsed cleanly with exact `19` columns (`0` errors). |
| 3 | Matrix `§6A–§6I` tables pass structural parsing and have exact 169-ID set parity | **PASS** | All `9` domain tables pass GFM §4.10 parser with exact `169` unique IDs (`0` errors). |
| 4 | All tables in all four deliverables pass a Markdown-aware structural validator | **PASS** | `0` structural defects across all tables in `Plan v0.4`, `Register v1.0`, `Matrix v1.1`, and `Working v1.1`. |
| 5 | Register, Matrix `§5` and Matrix `§6` IDs match exactly (`169 / 169 / 169`) | **PASS** | Exact set equality (`169 == 169 == 169`), `142 / 142` `v0.3` IDs preserved verbatim, `27` additions preserved, `0` duplicates, `0` orphans. |
| 6 | Source coverage and provenance reconciliation remains fully evidenced | **PASS** | Pastebin `P01–P19` (`100%` non-empty lines), `4 / 4` core pillars, `26 / 26` `P03` terms, `18` families (`sum = 169`), mutually exclusive provenance (`sum = 169`), `23` `OD-*` definitions with `0` dangling refs. |
| 7 | No-Code locked 10 mandatory + 2 supporting are accurately mapped | **PASS** | `3` foundational mandatory + `7` builder mandatory = `10` locked mandatory + `2` supporting/extended builders (`List & View`, `Document & Notification Template`) preserved without reclassification. |
| 8 | All cross-layer totals and `DB-0..DB-4` counts sum correctly to `169` | **PASS** | All `7` layer distributions sum to `169`; Runtime remains `169 / 169 Not Verified`; `DB-0: 20 + DB-1: 55 + DB-2: 26 + DB-3: 9 + DB-4: 59 = 169`. |
| 9 | All route and Stage 2 references pass source validation, including column-level checks | **PASS** | `153` distinct Stage 2 table IDs valid in `Package 2E v1.5`; `0` invalid `2X-TNN.col` citations across `213 / 213` `Packages 2A–2F` blueprints; `0 / 25` column-count mismatches; `65 / 65` cited routes valid in `src/config/routes.ts`. |
| 10 | Actual file line counts, byte sizes and hashes are recomputed consistently | **PASS** | Uniform programmatic physical LF line count, exact bytes, and full 64-char SHA-256 recorded for all deliverables. |
| 11 | GitHub vs. workspace parity verified byte-for-byte or honestly recorded with manual publication action | **PASS** | `Plan v0.4` & `Register v1.0` = `EXACT BYTE MATCH`; `Matrix v1.1` & `Working v1.1` = `CONTENT DIFFERENCE` with explicit manual user GitHub re-publication action documented. |
| 12 | Protected baselines are unchanged; no code, database, Stage 2, Stage 3 or infrastructure modification occurred | **PASS** | `20 / 20` protected `docs/` SHA-256 unchanged; `52 / 52` `src/` files unmodified; `0` SQL/DDL; Stage 3 remains `Draft for Technical Review — Not Yet Approved`; Stage 4 remains `NOT STARTED / NOT AUTHORIZED`. |

- **Phase 1 Final Gate:** **`CLOSED — READY FOR WORKSTREAM 3`** *(Workstream 3 remains **NOT STARTED** pending user manual re-publication of `Matrix v1.1` & `Working v1.1` to GitHub and explicit user authorization to begin Workstream 3).*

---

## 8. Checkpoint 5C — Final Publication & QA Reconciliation Report (`Prompt v1.3`)

### 8.1 Resolution of Matrix Table-Census Inconsistency (`14 / 381` vs. `15 / 383` → `15 / 384` in `v1.2`)

- **Documented Counting Convention:** Every GFM §4.10 pipe table consisting of a valid header row followed by a valid alignment/separator row counts as `1` table; **data rows** count every body row below the separator row (excluding header and separator rows; ignoring fenced code blocks; respecting `\|` escaped pipes and inline backtick code spans).
- **Exact Root Cause of the `14 / 381` vs. `15 / 383` Disagreement:**
  - `Matrix v1.0` contained **`14` tables / `381` data rows** (no Revision History table).
  - `Matrix v1.1` added `T01` (`### Revision History`, `3` columns, `2` data rows: `v1.0` and `v1.1`), bringing the true `Matrix v1.1` total to **`15` tables / `383` data rows** (`+1` table, `+2` rows). However, the text written inside the `v1.1` Revision History row erroneously cited the pre-edit `v1.0` total (`14` tables / `381` data rows) instead of the post-edit `v1.1` total (`15` tables / `383` data rows).
  - `Matrix v1.2` (metadata-only revision) reconciles the `v1.1` wording to state both pre-edit (`14 / 381`) and post-edit (`15 / 383`) accurately, and adds the 3rd Revision History row (`v1.2`), bringing **`Matrix v1.2`** to exactly **`15` tables / `384` data rows** (`0` structural defects; `0` edits to any of the `169` `LEG-*` requirement rows).

#### Itemized Deterministic Table Census of `Matrix v1.2` (`15` Tables / `384` Data Rows)

| Table # | Section Heading | Columns | Data Rows (`v1.0` / `v1.1` / `v1.2`) | Notes |
|---|---|---:|---:|---|
| `T01` | `### Revision History` | 3 | `0` / `2` / **`3`** | Added in `v1.1` (`+2` rows); `v1.2` adds 3rd row (`+1` row) |
| `T02` | `## 2. Reconciled No-Code Capability Reference` | 5 | `12` / `12` / **`12`** | 10 locked mandatory + 2 supporting builders |
| `T03` | `### 3.1 Coverage Totals by Approved 14 Modules` | 6 | `16` / `16` / **`16`** | 14 modules + 1 `TBD` (`CAI`) + 1 `TOTAL` row |
| `T04` | `### 3.2 Coverage Totals by Separate Evidence Layer` | 8 | `9` / `9` / **`9`** | 8 status rows + 1 `TOTAL` row |
| `T05` | `### 3.3 Provisional Database Impact Distribution` | 4 | `6` / `6` / **`6`** | `DB-0`–`DB-4` + 1 `TOTAL` row |
| `T06` | `## 5. Master Cross-Layer Traceability Matrix` | 19 | `169` / `169` / **`169`** | Exact 1:1 primary-key rows (`LEG-*`) |
| `T07`–`T15` | `### 6A` – `### 6I` Domain Evidence Tables (`9` tables) | 5–8 | `169` / `169` / **`169`** | `15 + 23 + 18 + 7 + 13 + 15 + 13 + 38 + 27 = 169` rows |
| **TOTAL** | **`15` Tables in `Matrix v1.2`** | — | **`381` / `383` / `384`** | **`0` structural errors before and after** |

#### Fresh Four-File GFM §4.10 Structural Validation Census (`Prompt §3.1 & §7.2`)

| Deliverable (Current Workspace) | Version | Tables Checked | Data Rows Checked | Key Column Guarantees | Errors Before / After |
|---|---|---:|---:|---|---:|
| `Plan v0.4` | `v0.4` *(unchanged)* | `3` | `24` | `T01` (`3` cols, `4` rows), `T02` (`2` cols, `8` rows), `T03` (`4` cols, `12` rows) | `0` / `0` |
| `Register v1.0` | `v1.0` *(unchanged)* | `23` | `258` | All `18` family tables (`§3.1–§3.18`) exact `10` cols (`169` single-line rows) + `5` summary/audit/OD tables (`89` rows) | `0` / `0` |
| `Matrix v1.2` | **`v1.2`** *(metadata-only)* | `15` | `384` | `§5` exact `19` cols (`169` single-line rows) + `§6A–§6I` (`169` rows) + `T01`–`T05` (`46` rows) | `0` / `0` |
| `Working v1.2` | **`v1.2`** *(ledger update)* | `14` | Verified post-save | All checkpoint, inventory, QA, census, ledger, closure & manifest tables validated post-save | `0` / `0` |

- **Parser Limitations Statement:** The deterministic Python GFM §4.10 parser validates physical LF line structure, outer pipes, header/separator alignment and column-count equality, escaped pipes `\|`, inline backtick code spans, unclosed backticks, orphan pipe lines, and blank-line table boundaries. It does not render visual browser layouts (where wide lines may soft-wrap without changing physical bytes), verify prose semantics beyond programmatic cross-file assertions, or execute live database/runtime tests.

### 8.2 Post-User-Publication GitHub Full-Byte Verification Ledger (`Prompt v1.3`)

*GitHub is manually updated by the user; there is **no automatic synchronization** between Google AI Studio and GitHub.*

- **Historical Snapshot B (`Checkpoint 5C` — Post-User-Upload of `v1.1` Release, `2026-12-11`):** Fresh cache-busted raw fetches confirmed **`4 / 4 EXACT BYTE MATCH`** for the user-uploaded `v1.1` set (`Plan v0.4`, `Register v1.0`, `Matrix v1.1`, `Working v1.1`).
- **Historical Snapshot C (`Checkpoint 5C` — Pre-User-Upload of `v1.2` Release, Superseded by Snapshot D Below):** Immediately after `Matrix v1.2` and `Working v1.2` were saved in the workspace, GitHub still held `Matrix v1.1` (`520` LF / `369,783` B / `5e301c62...abd`) and `Working v1.1` (`217` LF / `37,279` B / `cd7180be...c8`), producing a temporary `CONTENT DIFFERENCE` with a manual upload instruction. **That Snapshot C pending-upload instruction is now obsolete and retained strictly as historical context; the user has completed the upload as proven in Snapshot D below.**
- **Current Snapshot D (`Checkpoint 5D` — Fresh Post-User-Upload Full-Byte Verification of `v1.2` Release, `2026-12-11`):** Freshly fetching all four exact GitHub raw URLs with cache-busting (`?cb=<ts>`) and no-cache headers (`Cache-Control: no-cache, no-store, must-revalidate`) confirmed **`4 / 4 EXACT BYTE MATCH`** between GitHub and the `v1.2` workspace files (`Plan v0.4`, `Register v1.0`, `Matrix v1.2`, and pre-edit `Working v1.2`):

| Deliverable | Historical Snapshot C *(Superseded)* | Snapshot D — Fresh GitHub Raw Fetch (`2026-12-11`) | Snapshot D Comparison vs. Workspace (`v1.2` Release) | Current Status After Creating `Working v1.3` |
|---|---|---|---|---|
| `FacilityFlow_Pre_Database_Requirements_Reconciliation_and_Design_Plan_v0.4.md` | `EXACT BYTE MATCH` (`v0.4`) | `v0.4` · `866` LF / `93,739` B · `5e376aacd474026895731bb85c3011a36d2c582ad9d86729370bc446feeabca2` | **`EXACT BYTE MATCH`** | **`EXACT BYTE MATCH`** *(unchanged — no upload required)* |
| `Legacy_CAFM_Requirements_Register.md` | `EXACT BYTE MATCH` (`v1.0`) | `v1.0` · `415` LF / `109,381` B · `8f8a3f00265da281a55087b7357cbda106971e3e797d121f125b6e9919b29f43` | **`EXACT BYTE MATCH`** | **`EXACT BYTE MATCH`** *(unchanged — no upload required)* |
| `FacilityFlow_Legacy_Requirements_vs_Application_Traceability_Matrix.md` | `CONTENT DIFFERENCE` (`v1.1` GH vs. `v1.2` WS; *historical*) | **`v1.2`** · `521` LF / `370,601` B · `2004052e8644ded359a14a621b2e1388ef1ede4eeec8a08eb5c16383f4242c31` | **`EXACT BYTE MATCH`** | **`EXACT BYTE MATCH`** *(unchanged — no upload required)* |
| `FacilityFlow_Pre_Database_Reconciliation_Working.md` | `CONTENT DIFFERENCE` (`v1.1` GH vs. `v1.2` WS; *historical*) | **`v1.2`** · `282` LF / `47,091` B · `7e4dd0dae34406c36c14aa86935b42122275489a3ffd3b3a639277347325e312` | **`EXACT BYTE MATCH`** *(vs. pre-edit workspace `v1.2`)* | **`CONTENT DIFFERENCE`** *(this new `v1.3` ledger file itself requires user manual upload to GitHub; post-save hash reported externally)* |

### 8.3 Independent 12-Point Requirement, Blueprint & Protected-Baseline QA Summary (`Prompt §4 & §6`)

| Check | Result | Verified Evidence |
|---|---|---|
| `LEG-*` ID Parity & Preservation | **PASS** | `169` unique IDs in Register == `169` in Matrix `§5` == `169` in Matrix `§6A–§6I` (`0` duplicates, `0` orphans); `142 / 142` `v0.3` IDs preserved verbatim; `27` Pastebin-backed additions preserved. |
| Families, Provenance & Open Decisions | **PASS** | `18` families sum to `169`; `9` mutually exclusive provenance buckets sum to `169`; `23` `OD-*` definitions (including `OD-15b`) with `0` dangling references. |
| Seven Layers & `DB-0..DB-4` Totals | **PASS** | All `7` coverage layers sum to `169` (`App`: 0/5/163/1, `Arch`: 123/40/6, `Stage 2`: 116/17/35/1, `No-Code`: 168/1, `Stage 3`: 168/1, `Roadmap`: 162/3/4, `Runtime`: `169 / 169 Not Verified`); `DB-0: 20 + DB-1: 55 + DB-2: 26 + DB-3: 9 + DB-4: 59 = 169` (`DB-2` proposals only). |
| No-Code, 14 Modules & Terminology | **PASS** | Locked `10` mandatory No-Code capabilities (`3` foundational + `7` builders) + `2` supporting builders outside locked 10; `14` approved modules + `1` `TBD` (`CAI`, no Module 15); `account_id` vs. `tenant_id` preserved. |
| Stage 2 (`213 / 213`) Blueprints & Routes | **PASS** | `153` distinct Stage 2 table IDs valid in `Package 2E v1.5`; `213 / 213` source package blueprints parsed (`0` bad `2X-TNN.col` refs, `0 / 25` column-count mismatches); `65 / 65` cited routes valid in `src/config/routes.ts`. |
| Protected Baselines & Zero Code/SQL | **PASS** | `20 / 20` protected `docs/` SHA-256 unchanged (`Stage 1`, `Packages 2A–2F`, `Stage 3 v1.6` Draft with `S3-BKL-01/02` & Stage 31 Option C, `No-Code v3.0`, `audit-reports/*`); `52 / 52` `src/` untouched; `0` SQL/DDL; Stage 4 `NOT STARTED / NOT AUTHORIZED`. |

### 8.4 Three-Part Final Gate Distinction (`Prompt §5 & §7`)

1. **Phase 1 Documentation & Source-Analysis Completion:** **COMPLETE (`PASS`)** — `Plan v0.4`, `Register v1.0`, and `Matrix v1.2` (`15` tables / `384` data rows / `169` IDs) remain unchanged, structurally valid (`0` GFM §4.10 defects), and 100% consistent across all `169` requirements and `213` Stage 2 blueprints; `Working v1.3` finalizes the publication ledger. Live application/PostgreSQL/RLS/automated-test execution remains **`169 / 169 Not Verified`**.
2. **GitHub Publication Parity:** **Snapshot D (`2026-12-11`) freshly proved `4 / 4 EXACT BYTE MATCH` for the user-uploaded `v1.2` release (`Plan v0.4`, `Register v1.0`, `Matrix v1.2`, pre-edit `Working v1.2`).** All three core Phase 1 deliverables (`Plan v0.4`, `Register v1.0`, `Matrix v1.2`) are **`3 / 3 EXACT BYTE MATCH`** on GitHub with zero upload pending; only this ledger-finalization file **`Working File v1.3`** itself is `CONTENT DIFFERENCE` vs. GitHub `v1.2` and requires manual user upload to GitHub (`4 / 4` parity for `v1.3` is not claimed until uploaded and re-fetched).
3. **Formal Authorization to Begin Workstream 3:** **`NOT AUTHORIZED / NOT STARTED`** — Phase 1 is **`CLOSED — READY FOR USER AUTHORIZATION TO BEGIN WORKSTREAM 3`**. Workstream 3 (`3A–3R`), Stage 2 BCRs, SQL/DDL, code edits, Supabase provisioning, Stage 3 approval, and Stage 4 remain **NOT STARTED / NOT AUTHORIZED** until explicit user authorization in a subsequent instruction.

---

### Final Phase 1 Deliverable Manifest (`docs/requirements/`)

*Counting convention: Physical LF Line Count = `count(b'\n')` = `len(text.splitlines())`, UTF-8, `0` CRLF, trailing LF `\n` verified.*

| # | Deliverable Path | Current Workspace Version & Change Status | Physical LF Lines | Exact Bytes | Workspace Full SHA-256 | Historical Snapshot C *(Pre-`v1.2` Upload)* | Current Snapshot D (`v1.2` GH Fetch, `2026-12-11`) | Post-`v1.3` GitHub Publication Status |
|---:|---|---|---:|---:|---|---|---|---|
| 1 | `docs/requirements/FacilityFlow_Pre_Database_Requirements_Reconciliation_and_Design_Plan_v0.4.md` | `v0.4` *(unchanged)* | 866 | 93,739 | `5e376aacd474026895731bb85c3011a36d2c582ad9d86729370bc446feeabca2` | `EXACT BYTE MATCH` | **`EXACT BYTE MATCH`** (`v0.4`) | **`EXACT BYTE MATCH`** *(no upload required)* |
| 2 | `docs/requirements/Legacy_CAFM_Requirements_Register.md` | `v1.0` *(unchanged)* | 415 | 109,381 | `8f8a3f00265da281a55087b7357cbda106971e3e797d121f125b6e9919b29f43` | `EXACT BYTE MATCH` | **`EXACT BYTE MATCH`** (`v1.0`) | **`EXACT BYTE MATCH`** *(no upload required)* |
| 3 | `docs/requirements/FacilityFlow_Legacy_Requirements_vs_Application_Traceability_Matrix.md` | `v1.2` *(unchanged in 5D)* | 521 | 370,601 | `2004052e8644ded359a14a621b2e1388ef1ede4eeec8a08eb5c16383f4242c31` | `CONTENT DIFFERENCE` *(historical)* | **`EXACT BYTE MATCH`** (`v1.2`) | **`EXACT BYTE MATCH`** *(no upload required)* |
| 4 | `docs/requirements/FacilityFlow_Pre_Database_Reconciliation_Working.md` | `v1.3` *(historical Phase 1 close; superseded by `v2.0` below)* | 284 *(v1.3)* | 48,927 *(v1.3)* | `f7965b68684bd8792fbff7b3ea3c8971064812120dc2e6120edb5e2131a0d3d5` *(v1.3)* | `CONTENT DIFFERENCE` *(historical)* | **`EXACT BYTE MATCH`** *(vs. pre-edit `v1.2`)* | Superseded by **`Working File v2.0`** (`§9` below) |

---

## 9. Workstream 3 Execution Log (`v2.0` — Authorized Batch 0 & Batch 1: Domains `3A` & `3B`)

*Sections `§1`–`§8` above remain preserved verbatim as the closed Phase 1 historical record. Workstream 3 (`3A–3R`) was explicitly authorized by user prompt (`FacilityFlow_Workstream3A-3R_Functional_Deep_Dive_Execution_Prompt_v1.0.md`) strictly for **Batch 0** and **Batch 1 (`3A` & `3B` only)**.*

### 9.1 Batch 0 & Batch 1 Checkpoint Summary (`Prompt §11`)

| Checkpoint Field | Batch 0 — Baseline & Dependency Setup | Batch 1 — Domains `3A` & `3B` Functional Deep Dive |
|---|---|---|
| **Batch / Domain(s)** | Batch 0 (All `3A–3R` Allocation & Master Governance Setup) | **Batch 1: Domain `3A`** (Drawing/CAD/BIM/Spatial) & **Domain `3B`** (Asset Management, Transfer, Condition & Lifecycle) |
| **Execution Status** | **COMPLETE** (`2026-12-11`) | **COMPLETE — STOPPED BEFORE BATCH 2** (`2026-12-11`) |
| **Source Files Read & Verified** | `Plan v0.4`, `Register v1.0`, `Matrix v1.2`, `Working v1.3`, `Package 2E v1.5`, `Stage 3 v1.6` RLS Matrix, `src/config/routes.ts` (`74` routes), `20 / 20` protected `docs/` SHA-256 baseline check | Direct column blueprint inspection of `Package 2B` (`2B-T01..T14`), `Package 2C` (`2C-T18..T28`), `Package 2D` (`2D-T02..T07`, `T23/T26`, `T45..T64`), `Package 2A` (`2A-T27/29/34..37`), `Package 2F` (`2F-T01..T36`), and `Stage 3 v1.6` RLS templates (`TPL-07`, `TPL-07F`, `TPL-10`, `TPL-11`, `TPL-12`) |
| **Primary `LEG-*` IDs Covered** | All **`169 / 169`** unique `LEG-*` IDs allocated (`1:1`) across `3A–3R` (`18` families preserved) | **`17 / 169`** Primary (`3A`: `LEG-CAD-01..04` [`4`] · `3B`: `LEG-AST-01..13` [`13`]) + **`18`** documented secondary cross-domain interfaces (`LEG-OPS-02/03`, `LEG-SPC-01/03`, `LEG-CMP-01/02/03/04`, `LEG-WO-05/06`, `LEG-PPM-15/23`, `LEG-BKG-04/05`, `LEG-UTL-02`, `LEG-QHSE-04`, `LEG-CS-06`, `LEG-PLT-02/03`) |
| **Child Functional & Acceptance IDs** | Acceptance framework initialized (`9` test categories) | **`24`** child functional IDs (`FD-3A-01..12`, `FD-3B-01..12`) · **`42`** Given/When/Then acceptance scenarios (`AT-3A-01..18`, `AT-3B-01..24`; **`0 / 42` executed — `Not Verified`**) |
| **Provisional DB Impact (`DB-0`–`DB-4`)** | Preserves Phase 1 `Matrix v1.2` totals (`DB-0: 20, DB-1: 55, DB-2: 26, DB-3: 9, DB-4: 59`) untouched | **Batch 1 `3A` (`4` IDs):** `1` `DB-3` (`LEG-CAD-01`), `1` `DB-2+DB-3` candidate (`LEG-CAD-02`), `2` `DB-2` candidates (`LEG-CAD-03/04` — `2B-T13` discipline/overlay cols, `2B-T14` carry-forward & nullable `meter_id`/`custom_entity_record_id`, optional `floor_plan_layers`, conditional `floor_plan_markups`). **Batch 1 `3B` (`13` IDs):** `3` `DB-0` (`LEG-AST-04/07/13`), `3` `DB-1` (`LEG-AST-01/02/05`), `1` `DB-0/DB-1` (`LEG-AST-09`), `6` `DB-2` candidates (`LEG-AST-03`: `asset_relationships`; `LEG-AST-06`: `asset_transfers`+`asset_transfer_items`; `LEG-AST-08`: `project_assets`; `LEG-AST-10/11`: shared `condition_assessments`+`condition_assessment_items`; `LEG-AST-12`: `asset_lifecycle_plans`+`asset_lifecycle_interventions`). *All proposals strictly deferred to Workstream 5; zero SQL/DDL.* |
| **Stage 3 `v1.6` Security Deltas** | Preserves Stage 3 `v1.6` Draft (`S3-BKL-01/02`, Option C) unmodified | **Logged for Workstream 6 Review:** (1) Signed vector-tile & CAD source URL authorization preventing token replay (`3A`); (2) Discipline-level `record_classification` RLS on proposed `floor_plan_layers` / `2B-T13` discipline overlays (`3A`); (3) `TPL-07` RLS on proposed `asset_transfers`/`asset_transfer_items`, `asset_relationships`, `condition_assessments`, `project_assets`, and conditional `floor_plan_markups`; (4) Strict `TPL-07F` finance isolation on `2C-T24` and financial forecast envelopes in `asset_lifecycle_plans` (`3B`); (5) `2F-T19` maker-checker SoD on drawing publication (`3A`), controlled asset transfers, and asset disposals (`3B`); (6) Scoped `2A-T35..T37` federation grants explicitly denying `2C-T24`, transfers, disposals, and restricted Security drawings. |
| **Existing & New Open Decisions** | **`23 / 23`** Phase 1 `OD-01`–`OD-22` (incl. `OD-15b`) carried forward verbatim | **Phase 1 `OD-*` Impacting `3A`/`3B`:** `OD-08`, `OD-03`, `OD-02`, `OD-07`, `OD-10`, `OD-11`, `OD-17`, `OD-18`, `OD-19`, `OD-20`. **New Controlled Workstream 3 Decisions (`12`):** `FD-DEC-001`–`FD-DEC-005` (`3A`) and `FD-DEC-006`–`FD-DEC-012` (`3B`). Total tracked = **`35`** (`0` resolved, `26` `Decision Required`, `9` `Provisional Baseline Proposed`). |
| **Unresolved Risks & Limitations** | Manual GitHub publication required (no auto-sync); runtime remains `169 / 169 Not Verified` | (1) `OD-08` CAD/BIM converter & viewer licensing must maintain On-Premise parity; (2) `OD-18` RUL/escalation/depreciation formulas remain open; (3) `OD-19` cross-account asset transfer policy uses safe same-account provisional baseline pending approval; (4) `OD-02`/`OD-03` Fleet & Furniture depth deferred to `3J` / WS4; (5) `src/` remains `72 / 74` placeholder routes (`0` live DB/RLS/UI runtime verification). |
| **Exact Next Checkpoint** | Proceeded to Batch 1 (`3A` & `3B`) | **STOPPED AFTER BATCH 1.** Exact next checkpoint awaiting user review & authorization: **`Batch 2 — Domains 3C (Work Orders), 3D (PPM) and 3E (Priority & 4-Stage SLA Engine)`** *(NOT STARTED)*. |

### 9.2 Batch 0 & Batch 1 Independent QA Verification Log (`15-Point Checklist`)

| # | QA Verification Check | Result | Verified Evidence |
|---:|---|---|---|
| 1 | `169 / 169` `LEG-*` Allocation Parity (`Register v1.0` == `Coverage Matrix §4`) | **PASS** | `169` unique IDs allocated across `3A–3R` (`0` missing, `0` extra, `0` duplicates); `17` primary IDs detailed for Batch 1 (`3A`: `4`, `3B`: `13`); `152` Batch 2–7 IDs cleanly marked `Pending`. |
| 2 | `23 / 23` Phase 1 `OD-*` Carry-Forward + New `FD-DEC-*` Integrity | **PASS** | All `23` `OD-01`–`OD-22` (incl. `OD-15b`) preserved verbatim in `Decision Register v1.0`; `12` unique `FD-DEC-001`–`FD-DEC-012` logged with zero collisions. |
| 3 | Complete `26 / 26` Section Structure (`WS3A` & `WS3B`) | **PASS** | Both `WS3A v1.0` and `WS3B v1.0` programmatically verified to contain exact sections `## 1.` through `## 26.` in order (`Prompt §5`). |
| 4 | Deterministic GFM §4.10 Structural Table Validation | **PASS (`0` errors)** | All `6` new Workstream 3 files (`44` tables, `572` data rows, `0` CRLF) + `Working File v2.0` validated post-save with **`0`** structural defects. |
| 5 | Stage 2 (`213 / 213`) Table & Column Blueprint Audit | **PASS (`0` bad refs)** | Every `2X-TNN` table ID and `2X-TNN.column_name` citation across all `6` new files verified against `Packages 2A–2F` (`0` invalid table IDs; `1` proposed-column dot-notation wording refined in `WS3A §16` → **`0`** remaining mismatches). |
| 6 | Application Route Validation (`src/config/routes.ts`) | **PASS** | Every existing route cited matches `src/config/routes.ts` (`74` routes); `3` proposed Workstream 4 M04 sub-views (`/app/assets/transfers`, `/app/assets/condition`, `/app/assets/lifecycle`) explicitly marked as unregistered future route candidates (zero Module 15). |
| 7 | Zero SQL / DDL Prohibition | **PASS (`0` hits)** | `0` SQL fenced blocks, `0` `CREATE/ALTER/DROP TABLE`, `0` `CREATE POLICY` statements across all created/updated files. |
| 8 | Protected Baselines & Frozen Phase 1 SHA-256 Integrity | **PASS (`23 / 23` + `52 / 52`)** | Verified byte-identical after all edits: `20 / 20` protected `docs/` files, `3 / 3` frozen Phase 1 deliverables (`Plan v0.4`, `Register v1.0`, `Matrix v1.2`), and `52 / 52` `src/` files (`0` code edits, `0` DB changes, Stage 3 `v1.6` remains Draft, Stage 4 `NOT STARTED`). |
| 9 | Terminology, Architecture & No-Code Guardrails | **PASS** | `account_id` vs. `tenant_id` enforced; canonical 5-level location hierarchy enforced; `14` modules locked (`CAI` remains `TBD`); locked `10` mandatory No-Code capabilities + `2` supporting builders explicitly mapped in `WS3A §17` and `WS3B §17`. |
| 10 | Acceptance Catalogue & Runtime Honesty | **PASS** | `42` detailed scenarios (`18` `AT-3A-*` + `24` `AT-3B-*`) covering all `9` required test classes; runtime execution honestly reported as **`0 / 42` (`169 / 169 Not Verified`)**. |
| 11 | Direct Disk Read-Back Verification | **PASS** | Headers, key tables, and closing sections of all `7` Workstream 3 files (`6` new + `Working File v2.0`) directly read back from disk via `view_file` post-save. |

### 9.3 Workstream 3 Batch 0 & Batch 1 Deliverable Manifest (`docs/requirements/`)

*Counting convention: Physical LF Line Count = `count(b'\n')`, UTF-8, `0` CRLF, trailing LF `\n` verified. GitHub is manually updated by the user (no auto-sync); all `6` new Workstream 3 files + `Working File v2.0` require manual user upload to GitHub if publishing Batch 1.*

| # | Deliverable Path | Version | Physical LF Lines | Exact Bytes | Tables / Data Rows (GFM Err) | Workspace Full SHA-256 | GitHub Publication Status |
|---:|---|---|---:|---:|---|---|---|
| 1 | `docs/requirements/FacilityFlow_Workstream3_Functional_Design_Coverage_Matrix.md` | `v1.0` | 258 | 41,878 | `3` / `205` (`0` err) | `e8b4167b28d7236a989ec142dbe0b946209a332ef86b79029d53742e262e95d3` | `NEW IN WORKSPACE` *(manual upload pending)* |
| 2 | `docs/requirements/FacilityFlow_Workstream3_Decision_Register.md` | `v1.0` | 79 | 29,775 | `3` / `40` (`0` err) | `3503f45ed630886d3b0f31da2641f4ebd8063483940e26f1a1e4c2952b0c6b66` | `NEW IN WORKSPACE` *(manual upload pending)* |
| 3 | `docs/requirements/FacilityFlow_Workstream3_Domain_Dependencies_and_Interfaces.md` | `v1.0` | 93 | 24,032 | `5` / `48` (`0` err) | `9e7c543fd69f022c2aad6ba8d6ab9fcd99058dfbd8bc327b30840aab51e67f49` | `NEW IN WORKSPACE` *(manual upload pending)* |
| 4 | `docs/requirements/FacilityFlow_Expanded_Operations_Acceptance_Catalogue.md` | `v1.0` | 93 | 25,398 | `3` / `48` (`0` err) | `9e363933bf1fae6bdf023a3078a79f632eb5b7fa6e95cd4d7703a4653544973d` | `NEW IN WORKSPACE` *(manual upload pending)* |
| 5 | `docs/requirements/functional-specifications/FacilityFlow_WS3A_Drawing_CAD_BIM_and_Spatial_Functional_Specification.md` | `v1.0` | 402 | 53,649 | `15` / `112` (`0` err) | `ba747f70fb4f70ecbd9e5563416153e99c0fe6ca40455aea232183029a41a581` | `NEW IN WORKSPACE` *(manual upload pending)* |
| 6 | `docs/requirements/functional-specifications/FacilityFlow_WS3B_Asset_Management_and_Lifecycle_Functional_Specification.md` | `v1.0` | 412 | 62,642 | `15` / `119` (`0` err) | `148a0de7149b6b303dc8235107cd4fc878106ca65930e6a1c10a0f42c70742a3` | `NEW IN WORKSPACE` *(manual upload pending)* |
| 7 | `docs/requirements/FacilityFlow_Pre_Database_Reconciliation_Working.md` | **`v2.0`** | *Computed post-save* | *Computed post-save* | Validated post-save (`0` err) | *Computed post-save in Batch 1 Checkpoint Report (never self-embedded)* | `UPDATED IN WORKSPACE` *(manual upload pending)* |

- **Historical Batch 1 `v2.0` Closure Gate *(Superseded by `§10` Below)*:** Initial `v1.0`/`v2.0` Batch 1 release was subsequently verified byte-for-byte on GitHub and refined through targeted independent review in **`§10`** (`v1.1` / `v2.1`).

---

## 10. Workstream 3 Batch 1 Independent Review & Targeted Corrections (`v2.1` — `Prompt v1.1`)

*Sections `§1`–`§9` above are preserved intact as the Phase 1 (`v1.3`) and initial Workstream 3 Batch 0/1 (`v2.0`) historical records. This section records the targeted independent review and evidenced corrections executed under `FacilityFlow_Workstream3_Batch1_Independent_Review_and_Correction_Prompt_v1.1.md`.*

### 10.1 Pre-Correction GitHub Raw vs. Workspace Byte Comparison (`2026-12-12`)

*GitHub is manually updated by the user (no automatic sync). Fresh cache-busted raw fetches (`https://raw.githubusercontent.com/hammmer/chatgpt-gemini/refs/heads/main/<filename>?cb=<ts>`) were executed before any `v1.1` edits:*

- **Pre-Correction Parity Result:** **`7 / 7 EXACT BYTE MATCH`** across all seven Batch 1 `v1.0` / `v2.0` deliverables (`Acceptance Catalogue v1.0`, `Coverage Matrix v1.0`, `Decision Register v1.0`, `Domain Dependencies v1.0`, `WS3A v1.0`, `WS3B v1.0`, `Working File v2.0`).
- **Root-Cause Check on Reported Split Scenario Rows (`Correction A`):** Direct raw-byte inspection of BOTH the published GitHub raw copy (`93` LF lines, `25,398` bytes, `0` CRLF, SHA-256 `9e363933bf1f...`) and the local workspace copy confirmed **`0` physically split scenario rows** and **`0` continuation rows** (`AT-3A-01..18` occupied lines `32`–`49` and `AT-3B-01..24` occupied lines `57`–`80`, each as a single physical LF line with `7` logical cells). The apparent line splits observed during external review were visual soft-wrapping of long Markdown table rows in a web viewer/reader. Regardless, `Acceptance Catalogue v1.1` has been re-validated under both conventional GFM §4.10 parsing and a dedicated **strict semantic scenario-row integrity validator** (reported separately in `§10.3`).

### 10.2 Targeted Corrections Applied (`Corrections A–F`)

| Correction | Finding Verified | Resolution Applied (`v1.1`) | Updated File(s) |
|---|---|---|---|
| **A (`§4`)** | Acceptance Catalogue scenario-row integrity verification & strict semantic validation required alongside GFM §4.10. | Verified `0` physical split rows in pre-edit GitHub & workspace `v1.0` (`93` LF / `25,398` B); enforced strict single-line `7`-cell structure across all `42` scenarios (`18` `AT-3A-*` + `24` `AT-3B-*`) in `v1.1` and ran dedicated semantic scenario-row integrity validator separately from GFM §4.10. | `Acceptance Catalogue v1.1` |
| **B (`§5`)** | `AT-3B-23` (bulk transfer commit-time LOTO failure) was mislinked to `LEG-AST-03`/`FD-3B-03` (Asset Hierarchy) and listed under `LEG-AST-03` in `Coverage Matrix §3`; `AT-3B-24` lacked explicit `LEG-AST-05`/`06` and cross-domain interfacing links (`LEG-BKG-*`, `LEG-PPM-*`). | Remapped `AT-3B-23` to **`LEG-AST-06`, `FD-3B-06`** + explicit interfacing **`LEG-QHSE-04`, `LEG-QHSE-05`**; removed `AT-3B-23` from `LEG-AST-03` and added it to `LEG-AST-06` in `Coverage Matrix §3`. Retained `LEG-AST-09`/`FD-3B-08` on `AT-3B-24` and added `LEG-AST-05`, `LEG-AST-06` + explicit cross-domain interfacing links **`LEG-BKG-04`, `LEG-BKG-06`, `LEG-BKG-07`, `LEG-PPM-04`, `LEG-PPM-23`** (without reassigning primary ownership), aligned across `Coverage Matrix §2/§3`, `Domain Dependencies` (`IF-3B-06`), and `WS3B` (`§1`/`§22`). | `Acceptance Catalogue v1.1`, `Coverage Matrix v1.1`, `Domain Dependencies v1.1`, `WS3B v1.1` |
| **C (`§6`)** | `AT-3B-23` expected outcome had unconditional `A OR B` ambiguity between full rollback and partial receipt; `WS3B §9` left partial-receipt mode unspecified. | Expanded existing **`FD-DEC-007`** (without creating `FD-DEC-013`, which stays reserved for Batch 2) with explicit unresolved **`Bulk Transfer Partial-Receipt Policy` sub-decision (`Open — Decision Required`)**: **Sub-Option 7A (All-or-Nothing)** vs. **Sub-Option 7B (Per-Item Partial Receipt)**; updated `FD-DEC-007` status to `Open — Decision Required` (`Decision Register §4`: `27` Decision Required, `8` Provisional Baseline Proposed, `0` Resolved = `35` total); rewrote `AT-3B-23` and `WS3B §9`/`§23` with deterministic expected outcomes parameterized by the `FD-DEC-007` policy (keeping `42` scenarios, `Not Verified`). | `Decision Register v1.1`, `Acceptance Catalogue v1.1`, `WS3B v1.1` |
| **D (`§7`)** | `WS3B §1` stated `"all 4 M04 routes"` while listing `5` concrete route patterns. | Verified directly against `src/config/routes.ts` (`L385–449`): M04 comprises **`4` Blueprint pages (`4.4.1`–`4.4.4`)** and **`5` registered route patterns** (`/app/assets`, `/app/assets/:assetId`, `/app/assets/new`, `/app/assets/:assetId/edit`, `/app/assets/:assetId/meters`, where `4.4.3` is a dual-route page). Corrected `WS3B §1` and `§10` wording (runtime remains `Not Verified`). | `WS3B v1.1` |
| **E (`§8`)** | `Domain Dependencies v1.0 §1` Row 15 assigned `3L` Mobilization primarily to `M10 Projects & Capital Works`, conflicting with `Plan v0.4 §3L` & `§9A`. | Realigned `Domain Dependencies v1.1 §1` Row 15 (and `Coverage Matrix v1.1 §2.1`) to **`M08 Vendors, Contracts & Service Providers` (Primary)** reusing **`M10 Projects & Capital Works`** project planning/Gantt foundations (`2A-T29 contracts` + reused `2D-T23..T28`), matching `Plan v0.4 §3L` & `§9A` without modifying `Plan v0.4`. | `Domain Dependencies v1.1`, `Coverage Matrix v1.1` |
| **F.1 (`§9`)** | Scope wording needed reconciling `Plan v0.4 §3I` heading with the 169-ID allocation across `3I` and `3P` and canonical location hierarchy authority. | Added explicit Workstream 3 scope-refinement note (`Coverage Matrix v1.1 §2.1` & `Domain Dependencies v1.1 §1` Rows 2, 12, 19): approved Stage 2 Package 2B / M02 remains the single 5-level canonical location hierarchy; `3I` owns portfolio/space/capital-project planning (`LEG-SPC-01..05`, `LEG-CMP-01`, `LEG-CMP-05`); `3P` owns operational utility accounts, meters, readings, tariffs, bills, and operational emissions (`LEG-UTL-01..09`, `LEG-CMP-06`); strategic sustainability/energy capital initiatives (`3I`) vs. operational utility tracking (`3P`) remain separated for Batches 4 & 6 without altering `Plan v0.4`. | `Coverage Matrix v1.1`, `Domain Dependencies v1.1` |
| **F.2 (`§9`)** | `Domain Dependencies v1.0 §1` Row 1 risked implying `3K` redefines authoritative security/identity master records. | Clarified (`Domain Dependencies v1.1 §1` Rows 1 & 14; `Coverage Matrix v1.1 §2.1`): authoritative Account, Identity, Organisation, Role, and Collaboration Grant records remain governed by **approved Stage 2 Package 2A** and **Stage 3 Security Architecture (`v1.6` Draft)**; `3K` specifies consuming admin/platform service interfaces only (never duplicating or redefining them), preserving strict `account_id` isolation. | `Domain Dependencies v1.1`, `Coverage Matrix v1.1` |
| **F.3 (`§9`)** | Shared `3B`/`3H` condition assessment wording (`FD-DEC-009`) needed explicit single-owner boundary and anti-polymorphic-FK clarity. | Clarified across `Decision Register v1.1` (`FD-DEC-009`), `Domain Dependencies v1.1` (Rows 4 & 11, `IF-3B-03`), `Coverage Matrix v1.1` (`§2.1`, `LEG-AST-10`), and `WS3B v1.1` (`§6`, `§18`, `§23`): **`3B`** authoritatively owns **asset-specific condition assessments** (`2C-T19 assets`); **`3H`** authoritatively owns **building/location/element condition assessments** (`2B-T06 location_nodes`); a reusable rating-scale catalogue/engine may be shared while physical shared typed-FK vs. separate table realization remains **Open** for Workstreams `3H` & 5 without unconstrained polymorphic FKs. | `Decision Register v1.1`, `Domain Dependencies v1.1`, `Coverage Matrix v1.1`, `WS3B v1.1` |
| **Unchanged** | `WS3A v1.0` checked for any cross-reference impact from Corrections A–F. | Confirmed `0` affected references in `WS3A v1.0`; **`WS3A v1.0` kept strictly unchanged** (`402` LF / `53,649` B / SHA-256 `ba747f70fb4f...`, `EXACT BYTE MATCH` on GitHub). | None (`WS3A v1.0` untouched) |

### 10.3 Independent Re-Verification QA Results (`Prompt §11` — Separate Structural & Semantic Validators)

| # | Independent QA Check (`Prompt §11`) | Result | Verified Evidence |
|---:|---|---|---|
| 1 | **Conventional GFM §4.10 Structural Table Parser** *(Reported Separately)* | **PASS (`0` errors)** | All `6` Batch 1 spec/governance files (`48` tables / `581` data rows / `0` CRLF / trailing LF `True`) + `Working File v2.1` (validated post-save) passed GFM §4.10 structural parsing with **`0`** defects. |
| 2 | **Strict Semantic Scenario-Row Integrity Validator** *(Reported Separately)* | **PASS (`0` errors)** | `Acceptance Catalogue v1.1` `§2` (`18` unique `AT-3A-01..18`) + `§3` (`24` unique `AT-3B-01..24`) = **`42`** scenarios: every ID in strictly `1` single physical LF line, exact `7` logical cells, `0` continuation rows, `0` empty Given/When/Then/Status cells, `100%` valid `LEG-*`/`FD-3A/3B-*` IDs, `0 / 42 Executed — Not Verified`. |
| 3 | `169 / 169` `LEG-*` Preservation & `18` Families | **PASS** | `Coverage Matrix v1.1 §4` has exact `169` unique `LEG-*` IDs matching frozen `Register v1.0` (`0` duplicates, `0` orphans, `0` renumbering). |
| 4 | `23 / 23` `OD-*` Verbatim & `12 / 12` `FD-DEC-001..012` (No `FD-DEC-013`) | **PASS** | `Decision Register v1.1` preserves all `23` `OD-01`–`OD-22` (incl. `OD-15b`) verbatim and retains `FD-DEC-001..012` (`has_FD-DEC-013_row = False`; `35` tracked: `0` Resolved, `27` `Decision Required`, `8` `Provisional Baseline Proposed`). |
| 5 | `AT-3B-23` & `AT-3B-24` Reciprocal Traceability & Non-Ambiguity | **PASS** | `AT-3B-23` mapped to `LEG-AST-06`/`FD-3B-06` + interfacing `LEG-QHSE-04`/`05` (removed from `LEG-AST-03`, added to `LEG-AST-06` in `Coverage Matrix §3`); zero unconditional ` OR ` assertion (deterministic `FD-DEC-007` Sub-Option `7A` vs. `7B`). `AT-3B-24` mapped to `LEG-AST-09`/`05`/`06`/`FD-3B-08` + interfacing `LEG-BKG-04`/`06`/`07`, `LEG-PPM-04`/`23`, synchronized with `Coverage Matrix §3` & `IF-3B-06`. |
| 6 | Exact M04 Route Count (`src/config/routes.ts`) | **PASS** | `WS3B v1.1 §1` & `§10` accurately report `4` Blueprint pages (`4.4.1`–`4.4.4`) / `5` registered route patterns (`4.4.3` dual-route); runtime `Not Verified`. |
| 7 | `3L` Mobilization Alignment & `3I`/`3P`/`3K`/`3B`/`3H` Ownership Notes | **PASS** | `3L` maps primarily to `M08` reusing `M10` foundations (`Plan v0.4 §3L`/`§9A`); `3I`/`3P`, `3K` vs. Stage 2A/Stage 3, and `3B`/`3H` single-owner condition boundary (`FD-DEC-009`, zero unconstrained polymorphic FK) aligned consistently across affected files without altering `Plan v0.4`. |
| 8 | Stage 2 (`213 / 213`) Blueprint Table/Column Check & Zero SQL/DDL | **PASS (`0` bad refs / `0` SQL)** | Every `2X-TNN` and `2X-TNN.col` across all `6` Batch 1 files validated against `Packages 2A–2F` (`0` invalid table IDs, `0` invalid columns); `0` SQL/DDL statements. |
| 9 | Protected Baselines, `WS3A v1.0`, `src/` & Direct Disk Read-Back | **PASS (`24 / 24` + `52 / 52`)** | `20 / 20` protected `docs/`, `3 / 3` frozen Phase 1 deliverables (`Plan v0.4`, `Register v1.0`, `Matrix v1.2`), `WS3A v1.0`, and `52 / 52` `src/` files verified byte-identical; every updated file directly read back from disk via `view_file` post-save. |

### 10.4 Updated Workstream 3 Batch 1 Deliverable Manifest (`v1.1` / `v2.1`)

*Counting convention: Physical LF Line Count = `count(b'\n')`, UTF-8, `0` CRLF, trailing LF `\n` verified. GitHub is manually updated by the user (no auto-sync).*

| # | Deliverable Path | Current Version | Change Status in Review | Physical LF Lines | Exact Bytes | Tables / Data Rows (GFM Err) | Workspace Full SHA-256 | GitHub Publication Status *(Post-`v1.1` / `v2.1`)* |
|---:|---|---|---|---:|---:|---|---|---|
| 1 | `docs/requirements/FacilityFlow_Workstream3_Functional_Design_Coverage_Matrix.md` | **`v1.1`** | Updated (`B`, `E`, `F.1–F.3`) | 272 | 45,381 | `4` / `207` (`0` err) | `3abc8a539ea17114aedb94197c3ec62736f2914d704b61492cc274b605d13f31` | **`CONTENT DIFFERENCE`** *(manual copy to GitHub required)* |
| 2 | `docs/requirements/FacilityFlow_Workstream3_Decision_Register.md` | **`v1.1`** | Updated (`C`, `F.3`) | 86 | 32,127 | `4` / `42` (`0` err) | `122d082c7b9a01642cb1b1289422839f50dce7caf09c9e21718164734dce715d` | **`CONTENT DIFFERENCE`** *(manual copy to GitHub required)* |
| 3 | `docs/requirements/FacilityFlow_Workstream3_Domain_Dependencies_and_Interfaces.md` | **`v1.1`** | Updated (`B`, `E`, `F.1–F.3`) | 100 | 27,553 | `6` / `50` (`0` err) | `a4867c33f985eede080e6e904128d839751526c34d0774da04566dead98711e5` | **`CONTENT DIFFERENCE`** *(manual copy to GitHub required)* |
| 4 | `docs/requirements/FacilityFlow_Expanded_Operations_Acceptance_Catalogue.md` | **`v1.1`** | Updated (`A`, `B`, `C`) | 100 | 27,228 | `4` / `50` (`0` err; `42/42` semantic PASS) | `a57482039ad11cd656ee07fb87ff0e7a36d8ec61c6d5def0c18eae8da1e01112` | **`CONTENT DIFFERENCE`** *(manual copy to GitHub required)* |
| 5 | `docs/requirements/functional-specifications/FacilityFlow_WS3A_Drawing_CAD_BIM_and_Spatial_Functional_Specification.md` | `v1.0` | **Unchanged** *(verified `0` defects)* | 402 | 53,649 | `15` / `112` (`0` err) | `ba747f70fb4f70ecbd9e5563416153e99c0fe6ca40455aea232183029a41a581` | **`EXACT BYTE MATCH`** *(already matches GitHub — no upload needed)* |
| 6 | `docs/requirements/functional-specifications/FacilityFlow_WS3B_Asset_Management_and_Lifecycle_Functional_Specification.md` | **`v1.1`** | Updated (`B`, `C`, `D`, `F.3`) | 413 | 65,598 | `15` / `120` (`0` err) | `72fb87596e1ae0f2ba0b0d2fdc8eadfaf5be2d988d3044d2113ce74cc49f19e6` | **`CONTENT DIFFERENCE`** *(manual copy to GitHub required)* |
| 7 | `docs/requirements/FacilityFlow_Pre_Database_Reconciliation_Working.md` | **`v2.1`** | Updated *(this review ledger)* | *Computed post-save* | *Computed post-save* | Validated post-save (`0` err) | *Computed post-save in final review report (never self-embedded)* | **`CONTENT DIFFERENCE`** *(manual copy to GitHub required)* |

- **Batch 1 Closure Status:** **`Batch 1 Complete — corrected and independently re-reviewed (STOPPED BEFORE BATCH 2)`**. Next step is independent external review of the `6` updated files (`v1.1` / `v2.1`) after manual GitHub upload. **Batch 2 (`3C–3E`), Workstreams 4–7, Stage 2 BCR approval, Stage 3 approval, SQL/DDL, application code edits, and Stage 4 remain NOT STARTED / NOT AUTHORIZED.**



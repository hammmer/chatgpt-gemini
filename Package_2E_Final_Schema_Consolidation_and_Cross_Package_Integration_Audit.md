# FacilityFlow — Package 2E: Final Stage 2 Schema Consolidation and Cross-Package Integration Audit

**Document Path:** `docs/database/stage-2/Package_2E_Final_Schema_Consolidation_and_Cross_Package_Integration_Audit.md`  
**Stage:** Stage 2 — Relational Schema Design, Master Integration Register & Cross-Package Audit (Six Separate Stage 2 Documents: Packages 2A–2F)  
**Document Version:** `v1.5 — APPROVED — Final Stage 2 Master Schema Register & Cross-Package Integration Audit (2026-12-09)` *(Preserves complete `v1.3` 177-table baseline from `2026-12-08`)*  
**Date:** `2026-12-09` *(v1.3 Baseline: `2026-12-08`; v1.5 Formal Approval & Stage 2 Closure: `2026-12-09`)*  
**Status:** **APPROVED — Final Stage 2 Master Schema Register & Cross-Package Integration Audit** · **STAGE 2 — LOGICAL DATABASE DESIGN: FORMALLY APPROVED AND CLOSED (`2026-12-09`, Project Owner)** *(Six Separate Documents: Packages `2A`–`2D`, `2E v1.5`, `2F v1.7`; Logical Design Only — Stage 3 & Stage 4 Not Started / Not Authorized)*  
**Target Database Engine:** PostgreSQL 15+ (Single Logical Schema `facilityflow`, Optional PostGIS Extension — Logical Design Only; Zero Physical SQL/DDL, Zero Stage 3 RLS, Zero Stage 4 Triggers)  
**Authoring Roles:** Enterprise CAFM/IWMS Solution Architect · Senior PostgreSQL Database Architect · Enterprise Data Modelling Specialist · Multi-Tenant SaaS Database Security Architect · Financial Data Modelling Specialist · Database Integrity & Federation Architect · Technical Documentation & QA Specialist

---

## 0. Purpose, Scope, Authority & Source Document Reconciliation

### 0.1 Purpose and Scope

Package 2E is the **final consolidation, master schema register, integration index, dependency map, and design-level cross-package audit** for Stage 2 of the FacilityFlow PostgreSQL database architecture.

- **Preserved `v1.3` Historical Pre-No-Code Baseline (`§§1–11`):** Consolidates the four independently reviewed and formally approved Stage 2 core packages (**Packages 2A, 2B, 2C, and 2D** — **176** locked tables) together with the formally approved central ISO 4217 currency reference table (`2E-T01 facilityflow.iso_currencies`, **MC-03**) into the reconciled **177-table** pre-No-Code relational baseline (`4,670` columns, `1,473` PostgreSQL FKs, `2,239` FK column positions, `46` logical-only cross-account columns), integrating the two approved `account_configurations` parameters (`2A-T02`) and all nine `v1.2`/`v1.3` Change-Control decisions (`MC-01`, `MC-02 Option A`, `MC-03`, `MC-04 Deferred`, `FED-01`, `DAG-01`, `GOV-01`, `DOC-01`, `EXC-2E-06`). Sections `§1` through `§11` remain **100% preserved** as the immutable `v1.3` baseline record.
- **Added `v1.4` / Approved `v1.5` Package 2F Integration Register & Cross-Package Reconciliation (`§14`):** Following the user-authorized No-Code Architecture & Gap Assessment (`ADR-NC-01`–`ADR-NC-08`, `D-01`–`D-08` Option A) and standalone companion **Package 2F `v1.7`** (*APPROVED — Stage 2 Logical Database Design Addendum, `2026-12-09`*; `36` new core tables `2F-T01`–`2F-T36` + `20` traceable existing-table amendments = `19` core under `D-08` Option A + `1` selected `D-06` conditional amendment), **Package 2E `v1.5`** provides the independently audited and formally approved **213-table** integrated master logical design register (`177 + 36 = 213`), the six-package manifest (`2A`–`2F`), the dedicated Package 2F `v1.7` companion index, the 20-table existing-amendment overlay (`0` table-count increase), the independently recomputed integrated FK/dependency/scope-guard/acyclicity reconciliation (`1,773` FKs, `2,613` FK column positions), and the 16-point integrated cross-package review checklist.

### 0.2 Authoritative Boundary & Change-Control Rules

1. **Immutable Six-Package Separation Rule (`Packages 2A–2F`):** By explicit project-owner decision, **Packages 2A, 2B, 2C, 2D, 2E `v1.5`, and 2F `v1.7` remain six separate, independently maintainable Markdown documents**.
   - Packages `2A`, `2B`, `2C`, and `2D` remain locked, unmodified detailed blueprints for their `176` tables; Package `2E v1.5` retains the authoritative blueprint for `2E-T01 iso_currencies` (`§7.4`) plus all `v1.3` consolidation rules and the approved `v1.5` master integration register (`§14`); **Package `2F v1.7`** remains the separate, authoritative detailed blueprint for its `36` No-Code tables (`2F-T01`–`2F-T36`) and exact `20` existing-table amendments (`§11`).
   - Package `2E v1.5` **does not** absorb, merge, or reproduce full column-by-column blueprints from `2A`–`2D` or `2F`.
2. **Protected Baselines Unmodified:** Packages `2A`–`2D`, Stage 1, Stage 0, the Seven-Part Business & Property Architecture, and the Ten-Milestone Roadmap remain strictly read-only. Companion `Package 2F v1.7` remains unchanged (project-owner approval recorded `2026-12-09`).
3. **Complete Exception Resolution & Deferred Scope Discipline:** All nine `v1.2`/`v1.3` Package 2E exceptions carry final dispositions (`MC-04` explicitly deferred). Under Package `2F v1.7`, optional tables `O-1`, `O-2`, and `O-3` and the four deferred optional existing-table amendments (`2A-T36`, `2B-T01`, `2C-T01`, `2D-T01`) remain strictly excluded from the `213`-table core register.
4. **Stage 2 Closure & Strict Downstream Boundary:** Following the Stage 24 independent source-based integrated audit (`0` Critical / `0` Major findings; `15/15` Stage 2 logical-design criteria `PASS`), **Package `2E v1.5`** is formally **APPROVED** and **Stage 2 — Logical Database Design is FORMALLY APPROVED AND CLOSED (`2026-12-09`, Project Owner)** across the six-package document set (`2A`–`2D`, `2E v1.5`, `2F v1.7`).
   - Closure covers the **logical relational database design and integration baseline only** — it does **not** mean the physical database has been created, deployed, tested, or provisioned.
   - **Stage 3** (PostgreSQL RLS, Session Context, Permissions Enforcement & Cross-Account Access Control) and **Stage 4** (Physical PostgreSQL DDL, Triggers, Partitions & Migrations) remain **NOT STARTED; NOT AUTHORIZED**. Zero SQL/DDL, triggers, RLS policies, Supabase provisioning, or application code changes are included or executed here.

### 0.3 Verified Authoritative Source Documents

| # | Document | Repository Path | Version / Status on Disk | Verified Size | Schema Scope (Locked / Companion Source) |
|---|---|---|---|---:|---|
| 1 | **Seven-Part Business & Property Architecture** | `docs/FacilityFlow_Business_and_Property_Architecture.md` | Formally Approved (2026-12-03) | 112 lines · 5,236 B | Property governance, multi-role Organisations, optional BRM/CM, occupancy & handover overlap rules |
| 2 | **Stage 0 — Hybrid Deployment & Database Architecture** | `docs/FacilityFlow_Deployment_and_Database_Architecture.md` | v1.0 (2026-12-04) *(Header status acknowledged under `EXC-2E-06`)* | 295 lines · 42,789 B | Shared Cloud SaaS (initial target), Dedicated Cloud, Customer On-Premise; universal `account_id` + RLS; Control Plane; federation |
| 3 | **Stage 1 — Business Data Model** | `docs/FacilityFlow_Stage1_Business_Data_Model.md` | Formally Approved (2026-12-04) | 214 lines · 31,677 B | 12 locked architecture decisions; Domains A–J; 5 scope classifications + Hybrid variant |
| 4 | **Package 2A — Platform, Identity, Organisations & Commercial Core** | `docs/database/stage-2/Package_2A_Platform_Identity_Organisations_and_Commercial_Core.md` | Formally Approved Baseline (Locked — Unmodified) | 1,885 lines · 244,041 B | **37 tables** (`2A-T01`–`2A-T37`) · **780** locked cols *(782 `v1.3` / 796 `v1.5` eff.)* · **237** locked FKs *(243 `v1.3` / 251 `v1.5` eff.)* |
| 5 | **Package 2B — Portfolios, Sites, Locations, Occupancy & Workplace** | `docs/database/stage-2/Package_2B_Portfolios_Sites_Locations_Occupancy_and_Workplace.md` | Formally Approved Baseline (Locked — Unmodified) | 1,678 lines · 264,050 B | **20 tables** (`2B-T01`–`2B-T20`) · **615** cols · **179** locked FKs *(181 effective incl. `MC-03`)* |
| 6 | **Package 2C — Modules 01 to 05: Operational Core** | `docs/database/stage-2/Package_2C_Modules_01_to_05_Operational_Core.md` | Formally Approved Baseline (Locked — Unmodified) | 3,264 lines · 491,053 B | **54 tables** (`2C-T01`–`2C-T54`) · **1,543** cols *(1,556 `v1.5` eff.)* · **479** locked FKs *(493 `v1.3` / 501 `v1.5` eff.)* |
| 7 | **Package 2D — Modules 06 to 14: Enterprise Modules** | `docs/database/stage-2/Package_2D_Modules_06_to_14_Enterprise_Modules.md` | Formally Approved Baseline (Locked — Unmodified) | 3,806 lines · 545,052 B | **65 tables** (`2D-T01`–`2D-T65`) · **1,715** cols *(1,748 `v1.5` eff.)* · **539** locked FKs *(553 `v1.3` / 570 `v1.5` eff.)* |
| 8 | **Package 2E — Master Integration Register, Currency Table & Cross-Package Audit** | `docs/database/stage-2/Package_2E_Final_Schema_Consolidation_and_Cross_Package_Integration_Audit.md` | **`v1.5` — APPROVED — Final Stage 2 Master Schema Register & Cross-Package Integration Audit (`2026-12-09`)** *(Preserves `v1.3`)* | This document | **+1 table** (`2E-T01 iso_currencies`, **15** cols, **3** actor FKs) + `v1.3` baseline (`§§1–11`) + approved `v1.5` 213-table master register (`§14`) |
| 9 | **Package 2F — No-Code Metadata, Governance & Runtime Core** | `docs/database/stage-2/Package_2F_No_Code_Metadata_Governance_and_Runtime_Core.md` | **`v1.7` — APPROVED — Stage 2 Logical Database Design Addendum (`2026-12-09`)** *(Separate — Unmodified)* | 2,381 lines · 335,900 B | **+36 new core tables** (`2F-T01`–`2F-T36`, **753** cols, **267** FKs) + **20** existing-table amendments (`§11`: +60 cols, +33 FKs, 8 conversions) |
| 10 | **No-Code Enterprise Architecture & Gap Assessment** | `docs/architecture/FacilityFlow_No_Code_Architecture_and_Gap_Assessment.md` | `v2.3` (2026-12-09) — Design Baseline, Package 2F `v1.7` & Package 2E `v1.5` Approved; Stage 2 Closed | Synchronized companion | Authoritative design basis for approved Package `2F v1.7`, 6-package separation, and closed Stage 2 logical baseline |

---

## 1. Consolidated 177-Table Master Inventory & Package/Module Mapping

### 1.1 Executive Consolidation Summary & Independent Delta Reconciliation

Every metric below was independently recalculated from the locked Packages 2A–2D baselines plus all formally approved Package 2E decisions (`§4` configuration additions, `MC-01`, `MC-02 Option A`, `MC-03`, `FED-01`, `DAG-01`, `GOV-01`).

#### A. Original vs. Approved Changes vs. Final Consolidated Stage 2 Totals

| Consolidated Metric | Locked 2A–2D Baseline (Pre-2E) | §4 Config Additions | `FED-01` (Cross-DB FKs) | `MC-03` (`iso_currencies` + 42 FKs) | **Final Consolidated Stage 2 Total** |
|---|---:|---:|---:|---:|---:|
| **Target Tables** | 176 | 0 | 0 | **+1** (`2E-T01`) | **177** *(0 duplicates)* |
| **Total Columns** | 4,653 | **+2** (`2A-T02`) | 0 | **+15** (`2E-T01`) | **4,670** |
| **Original Starter Tables Reconciled** | 132 / 132 | 0 | 0 | 0 | **132 / 132 (100%)** |
| **Distinct PostgreSQL FK Constraints** | 1,434 | 0 | **-6** | **+45** (`42` curr + `3` actor) | **1,473** |
| **Single-Column FKs (`1-col`)** | 738 | 0 | **-3** | **+45** | **780** |
| **Composite 2-Column FKs (`2-col`)** | 623 | 0 | **-3** | 0 | **620** |
| **Composite 3-Column FKs (`3-col`)** | 73 | 0 | 0 | 0 | **73** |
| **Total Composite FKs (`2-col + 3-col`)** | 696 | 0 | **-3** | 0 | **693** |
| **Total FK Column Positions** | 2,203 | 0 | **-9** (`-3×1 - 3×2`) | **+45** (`+45×1`) | **2,239** |
| **Cross-Package FKs** | 987 | 0 | **-6** (`2D→2A`) | **+45** (`42→2E`, `3→2A`) | **1,026** |
| **Intra-Package FKs** | 447 | 0 | 0 | 0 | **447** |
| **Deletion Policy (`ON DELETE RESTRICT`)** | 1,434 / 1,434 | 0 | -6 | +45 | **1,473 / 1,473 (100%)** |
| **Logical-Only Cross-Account / Cross-DB Columns** | 40 | 0 | **+6** (`2D-T45/49/65`) | 0 | **46** |
| **Scope: `Platform-Global`** | 3 | 0 | 0 | **+1** (`2E-T01`) | **4** |
| **Lifecycle: `Controlled Master`** | 94 | 0 | 0 | **+1** (`2E-T01`) | **95** |
| **Legacy `tenant_id` Columns / Hardcoded `'USD'` Defaults** | 0 / 1 | 0 / 0 | 0 / 0 | 0 / **-1 (`MC-01`)** | **0 / 0 (100% eliminated)** |

#### B. Final Consolidated Breakdown by Package (`2A` through `2E`)

| Consolidated Metric | Package 2A *(Effective)* | Package 2B *(Effective)* | Package 2C *(Effective)* | Package 2D *(Effective)* | Package 2E *(New)* | **Stage 2 Final Total** |
|---|---:|---:|---:|---:|---:|---:|
| **Target Tables** | 37 | 20 | 54 | 65 | 1 | **177** *(0 duplicates)* |
| **Total Columns** | 782 *(780+2)* | 615 | 1,543 | 1,715 | 15 | **4,670** |
| **Original Starter Tables Reconciled** | 20 | 12 | 46 | 54 | 0 | **132 / 132 (100%)** |
| **Target Table Lineage (`Mod` / `Rep·Merge` / `New`)** | 17 / 8 / 12 | 12 / 0 / 8 | 46 / 0 / 8 | 54 / 0 / 11 | 0 / 0 / 1 | **129 / 8 / 40 = 177** |
| **Distinct PostgreSQL FK Constraints** | 243 *(237+6)* | 181 *(179+2)* | 493 *(479+14)* | 553 *(539-6+20)* | 3 | **1,473** |
| **Single-Col / Composite FKs (`2-col` + `3-col`)** | 159 / 84 (`84+0`) | 80 / 101 (`80+21`) | 247 / 246 (`218+28`) | 291 / 262 (`238+24`) | 3 / 0 (`0+0`) | **780 / 693 (`620+73`)** |
| **Total FK Column Positions** | 327 | 303 | 767 | 839 | 3 | **2,239** |
| **Deletion Policy (`ON DELETE RESTRICT`)** | 243 / 243 | 181 / 181 | 493 / 493 | 553 / 553 | 3 / 3 | **1,473 / 1,473 (100%)** |
| **Logical-Only Cross-Account / Cross-DB (`NO DB FK`)** | 5 | 2 | 29 | 10 *(4+6)* | 0 | **46** |
| **Scope: `Account-Root`** | 1 | 0 | 0 | 0 | 0 | **1** |
| **Scope: `Account-Scoped` (`Pure` + `Hybrid`)** | 28 (`26 + 2`) | 20 (`19 + 1`) | 53 (`46 + 7`) | 65 (`57 + 8`) | 0 | **166 (`148 + 18`)** |
| **Scope: `Account-Owned Extension`** | 4 | 0 | 1 | 0 | 0 | **5** |
| **Scope: `Platform-Global`** | 3 | 0 | 0 | 0 | 1 | **4** |
| **Scope: `Control-Plane`** | 1 | 0 | 0 | 0 | 0 | **1** |
| **Lifecycle (`Controlled` / `Mutable` / `Append-Only`)** | 21 / 16 / 0 | 13 / 6 / 1 | 24 / 23 / 7 | 36 / 22 / 7 | 1 / 0 / 0 | **95 / 67 / 15 = 177** |
| **Legacy `tenant_id` Columns** | 0 | 0 | 0 | 0 | 0 | **0 (100% eliminated)** |

---

### 1.2 Complete Consolidated 177-Table Master Register (`2A-T01` through `2E-T01`)

> **Legend:** `BRM` = Optional Business Relationship Management module (`account_configurations.business_relationships_enabled`). `CM` = Optional Contract Management module (`account_configurations.contract_management_enabled`). `Hybrid` = `Account-Scoped` table with `Scope Variant = Hybrid (Platform-Template / Account-Scoped)` permitting `account_id IS NULL` exclusively for immutable platform-seeded templates. Detailed column specifications remain authoritative in locked Packages 2A–2D (and in Package 2E §7.4 for `2E-T01 iso_currencies`); the **42** approved Stage 4 currency FKs wiring `2A–2D` currency columns to `2E-T01 iso_currencies(currency_code)` are catalogued in full in §7.4.

| Table ID | Table Name (`facilityflow.*`) | Source Package & Module | Primary Scope (+ Variant) | Lifecycle Class | Primary Key | Account Ownership Model | Key Relationships & Cross-Package Dependencies | Optional-Module Dependency |
|---|---|---|---|---|---|---|---|---|
| `2A-T01` | `accounts` | 2A · M14 Platform & Identity — Domain 1 | `Account-Root` | Controlled Master | `id` (`UUID`) | Account root (`id` = account) | Intra: `user_identities` | None (Core) |
| `2A-T02` | `account_configurations` | 2A · M14 Platform & Identity — Domain 1 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Intra: `user_identities` *(+2 §4 config columns)* | None (Core) |
| `2A-T03` | `account_environment_assignments` | 2A · Stage 0 Control Plane — Platform Operations | `Control-Plane` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` (control plane) | Intra: `user_identities` | None (Core) |
| `2A-T04` | `platform_permissions` | 2A · M14 Identity & RBAC — Domain 1 | `Platform-Global` | Controlled Master | `id` (`UUID`) | Global (no `account_id`) | Intra: `user_identities` | None (Core) |
| `2A-T05` | `roles` | 2A · M14 Identity & RBAC — Domain 1 | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) | `account_id` nullable (`NULL`=platform / `NOT NULL`=account) | Intra: `user_identities` | None (Core) |
| `2A-T06` | `role_permissions` | 2A · M14 Identity & RBAC — Domain 1 | `Account-Scoped` + `Hybrid` | Mutable Business | `id` (`UUID`) | `account_id` nullable (`NULL`=platform / `NOT NULL`=account) | Intra: `roles`, `platform_permissions`, `user_identities` | None (Core) |
| `2A-T07` | `user_identities` | 2A · M14 Identity & RBAC — Domain 1 | `Platform-Global` | Controlled Master | `id` (`UUID`) | Global (no `account_id`) | None (root/global) | None (Core) |
| `2A-T08` | `user_external_identities` | 2A · M14 Identity & Federation — Domain 1 | `Platform-Global` | Controlled Master | `id` (`UUID`) | Global (no `account_id`) | Intra: `user_identities` | None (Core) |
| `2A-T09` | `account_memberships` | 2A · M14 Identity & RBAC — Domain 1 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B]; Intra: `user_identities`, `organisations`, `business_units` (+1) | None (Core) |
| `2A-T10` | `user_role_assignments` | 2A · M14 Identity & RBAC — Domain 1 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `location_nodes` [2B]; Intra: `account_memberships`, `roles`, `teams` (+1) | None (Core) |
| `2A-T11` | `organisations` | 2A · Core Organisations / M08 Vendors & Contractors — Domain 1 & 5 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Intra: `business_units`, `account_memberships`, `user_identities` | None (Core) |
| `2A-T12` | `organisation_roles` | 2A · Core Organisations — Domain 1 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Intra: `organisations`, `user_identities` | None (Core) |
| `2A-T13` | `vendor_profiles` | 2A · M08 Vendors & Contractors — Domain 5 | `Account-Owned Extension` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` (private ext.) | Cross-pkg: `documents` [2D]; Intra: `organisations`, `user_identities` | None (Core) |
| `2A-T14` | `vendor_approved_sites` | 2A · M08 Vendors & Contractors — Domain 5 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B]; Intra: `vendor_profiles`, `user_identities` | None (Core) |
| `2A-T15` | `supplier_qualifications` | 2A · M08 Vendors & Contractors — Domain 5 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `documents` [2D]; Intra: `vendor_profiles`, `account_memberships`, `user_identities` | None (Core) |
| `2A-T16` | `supplier_insurance_records` | 2A · M08 Vendors & Contractors — Domain 5 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `documents` [2D]; Intra: `vendor_profiles`, `user_identities` | None (Core) |
| `2A-T17` | `supplier_performance_reviews` | 2A · M08 Vendors & Contractors — Domain 5 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Intra: `vendor_profiles`, `contracts`, `account_memberships` (+1) | Nullable FK → CM |
| `2A-T18` | `trusted_counterpart_links` | 2A · Cross-Account Core — Domain 1 & Federation | `Account-Owned Extension` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` (private ext.) | Intra: `organisations`, `collaboration_endpoints`, `user_identities` | None (Core) |
| `2A-T19` | `contacts` | 2A · Core Contacts / M03 Space & Workplace / M09 Visitors — Domain 1 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Intra: `user_identities` | None (Core) |
| `2A-T20` | `organisation_contacts` | 2A · Core Organisations — Domain 1 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Intra: `organisations`, `contacts`, `user_identities` | None (Core) |
| `2A-T21` | `business_units` | 2A · M14 Internal Structure — Domain 1 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Intra: `account_memberships`, `cost_centres`, `user_identities` | None (Core) |
| `2A-T22` | `departments` | 2A · M14 Internal Structure / M03 Workplace — Domain 1 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Intra: `business_units`, `account_memberships`, `cost_centres` (+1) | None (Core) |
| `2A-T23` | `cost_centres` | 2A · M14 Internal Structure / Financial Governance — Domain 1 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Intra: `business_units`, `departments`, `account_memberships` (+1) | None (Core) |
| `2A-T24` | `teams` | 2A · M05 Maintenance / M14 Operations — Domain 1 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B]; Intra: `account_memberships`, `user_identities` | None (Core) |
| `2A-T25` | `team_members` | 2A · M05 Maintenance / M14 Operations — Domain 1 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Intra: `teams`, `account_memberships`, `availability_calendars` (+1) | None (Core) |
| `2A-T26` | `availability_calendars` | 2A · M05 Maintenance / M14 Operations — Domain 1 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Intra: `user_identities` | None (Core) |
| `2A-T27` | `business_relationships` | 2A · Optional BRM (`Business Relationships`) — Domain 6 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Intra: `organisations`, `account_memberships`, `user_identities` | **Optional Module: BRM** |
| `2A-T28` | `business_relationship_scopes` | 2A · Optional BRM (`Business Relationships`) — Domain 6 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `property_portfolios` [2B], `sites` [2B]; Intra: `business_relationships`, `user_identities` | **Optional Module: BRM** |
| `2A-T29` | `contracts` | 2A · Optional Contract Management — Domain 6 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sla_policies` [2C], `document_sets` [2D]; Intra: `business_relationships`, `account_memberships`, `business_units` (+1) | **Optional Module: CM**; Nullable FK → BRM |
| `2A-T30` | `contract_parties` | 2A · Optional Contract Management — Domain 6 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Intra: `contracts`, `organisations`, `contacts` (+1) | **Optional Module: CM** |
| `2A-T31` | `contract_services` | 2A · Optional Contract Management — Domain 6 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `property_portfolios` [2B], `sites` [2B], `location_nodes` [2B], `assets` [2C]; Intra: `contracts`, `user_identities` | **Optional Module: CM** |
| `2A-T32` | `contract_milestones` | 2A · Optional Contract Management — Domain 6 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Intra: `contracts`, `account_memberships`, `user_identities` | **Optional Module: CM** |
| `2A-T33` | `contract_rate_cards` | 2A · Optional Contract Management — Domain 6 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Intra: `contracts`, `user_identities` | **Optional Module: CM** |
| `2A-T34` | `collaboration_endpoints` | 2A · Cross-Account Federation — Domain 6 / Platform | `Account-Owned Extension` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` (private ext.) | Intra: `user_identities` | None (Core) |
| `2A-T35` | `collaboration_grants` | 2A · Cross-Account Federation — Domain 6 / Security | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Intra: `trusted_counterpart_links`, `collaboration_endpoints`, `contracts` (+2) | Nullable FK → CM |
| `2A-T36` | `collaboration_grant_scopes` | 2A · Cross-Account Federation — Domain 6 / Security | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `property_portfolios` [2B], `sites` [2B], `work_orders` [2C]; Intra: `collaboration_grants`, `contracts`, `user_identities` | Nullable FK → CM |
| `2A-T37` | `collaboration_grant_mirrors` | 2A · Cross-Account Federation — Domain 6 / Security | `Account-Owned Extension` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` (private ext.) | Intra: `trusted_counterpart_links`, `collaboration_endpoints`, `user_identities` | None (Core) |
| `2B-T01` | `property_location_lookups` | 2B · M02 Portfolio & Location / M03 Space & Workplace — Domain 2 | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) | `account_id` nullable (`NULL`=platform / `NOT NULL`=account) | Cross-pkg: `user_identities` [2A] | None (Core) |
| `2B-T02` | `property_portfolios` | 2B · M02 Portfolio & Location Management — Domain 2 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `organisations` [2A], `account_memberships` [2A], `business_relationships` [2A], `business_units` [2A] (+1) | Nullable FK → BRM |
| `2B-T03` | `sites` | 2B · M02 Portfolio & Location Management — Domain 1 / 2 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `organisations` [2A], `availability_calendars` [2A], `account_memberships` [2A], `cost_centres` [2A] (+3) | None (Core) |
| `2B-T04` | `portfolio_site_memberships` | 2B · M02 Portfolio & Location Management — Domain 2 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `user_identities` [2A]; Intra: `property_portfolios`, `sites` | None (Core) |
| `2B-T05` | `property_role_assignments` | 2B · M02 Property Governance & Portfolio Management — Domain 2 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `organisations` [2A], `contacts` [2A], `contracts` [2A], `user_identities` [2A]; Intra: `property_portfolios`, `sites` | Nullable FK → CM |
| `2B-T06` | `location_nodes` | 2B · M02 Portfolio & Location / M03 Space & Workplace — Domain 2 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `teams` [2A], `account_memberships` [2A], `cost_centres` [2A], `availability_calendars` [2A] (+2); Intra: `sites` | None (Core) |
| `2B-T07` | `location_building_profiles` | 2B · M02 Portfolio & Location Management — Domain 2 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `user_identities` [2A]; Intra: `location_nodes` | None (Core) |
| `2B-T08` | `location_floor_profiles` | 2B · M02 Portfolio & Location Management — Domain 2 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `user_identities` [2A]; Intra: `location_nodes` | None (Core) |
| `2B-T09` | `location_zone_profiles` | 2B · M02 Portfolio & Location Management — Domain 2 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `teams` [2A], `user_identities` [2A]; Intra: `location_nodes` | None (Core) |
| `2B-T10` | `location_space_profiles` | 2B · M02 Portfolio & Location / M03 Space & Workplace — Domain 2 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `departments` [2A], `reservation_policies` [2C], `cost_centres` [2A], `cleaning_regimes` [2C] (+1); Intra: `location_nodes` | None (Core) |
| `2B-T11` | `location_room_profiles` | 2B · M02 Portfolio & Location / M03 Space & Workplace — Domain 2 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `departments` [2A], `documents` [2D], `user_identities` [2A]; Intra: `location_nodes` | None (Core) |
| `2B-T12` | `location_history` | 2B · M02 Portfolio & Location Management — Domain 2 | `Account-Scoped` | Append-Only Ledger | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `user_identities` [2A]; Intra: `sites`, `location_nodes` | None (Core) |
| `2B-T13` | `floor_plans` | 2B · M02 Portfolio & Location / M03 Space & Workplace — Domain 2 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `documents` [2D], `account_memberships` [2A], `user_identities` [2A]; Intra: `sites`, `location_nodes` | None (Core) |
| `2B-T14` | `spatial_map_features` | 2B · M02 Portfolio & Location / M03 Space & Workplace — Domain 2 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `assets` [2C], `user_identities` [2A]; Intra: `sites`, `floor_plans`, `location_nodes` | None (Core) |
| `2B-T15` | `occupancy_arrangements` | 2B · M02 Portfolio & Location / M03 Space & Workplace — Domain 2 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `organisations` [2A], `contacts` [2A], `contracts` [2A], `account_memberships` [2A] (+3); Intra: `sites` | Nullable FK → CM |
| `2B-T16` | `occupancy_premises_links` | 2B · M02 Portfolio & Location / M03 Space & Workplace — Domain 2 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `user_identities` [2A]; Intra: `sites`, `occupancy_arrangements`, `location_nodes` | None (Core) |
| `2B-T17` | `occupancy_termination_reviews` | 2B · M02 Portfolio & Location / M03 Space & Workplace — Domain 2 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `user_identities` [2A]; Intra: `sites`, `occupancy_arrangements` | None (Core) |
| `2B-T18` | `occupancy_overlap_exceptions` | 2B · M02 Portfolio & Location / M03 Space & Workplace — Domain 2 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `contacts` [2A], `user_identities` [2A]; Intra: `sites`, `location_nodes`, `occupancy_arrangements` | None (Core) |
| `2B-T19` | `occupants` | 2B · M03 Space & Workplace Management — Domain 2 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `contacts` [2A], `departments` [2A], `teams` [2A], `user_identities` [2A]; Intra: `occupancy_arrangements`, `sites` | None (Core) |
| `2B-T20` | `space_assignments` | 2B · M03 Space & Workplace Management — Domain 2 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `cost_centres` [2A], `user_identities` [2A]; Intra: `sites`, `location_nodes`, `occupants` (+1) | None (Core) |
| `2C-T01` | `operational_core_lookups` | 2C · M01–M05 Operational Core — Shared Lookups | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) | `account_id` nullable (`NULL`=platform / `NOT NULL`=account) | Cross-pkg: `user_identities` [2A] | None (Core) |
| `2C-T02` | `dashboard_profiles` | 2C · M01 Dashboard & Command Centre — Domain 6 | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) | `account_id` nullable (`NULL`=platform / `NOT NULL`=account) | Cross-pkg: `account_memberships` [2A], `roles` [2A], `property_portfolios` [2B], `sites` [2B] (+1); Intra: `saved_views` | None (Core) |
| `2C-T03` | `dashboard_widgets` | 2C · M01 Dashboard & Command Centre — Domain 6 | `Account-Scoped` + `Hybrid` | Mutable Business | `id` (`UUID`) | `account_id` nullable (`NULL`=platform / `NOT NULL`=account) | Cross-pkg: `platform_permissions` [2A], `user_identities` [2A]; Intra: `dashboard_profiles`, `metric_definitions`, `saved_views` | None (Core) |
| `2C-T04` | `metric_definitions` | 2C · M01 Dashboard & Command Centre / M13 Reports & Analytics — Domain 6 | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) | `account_id` nullable (`NULL`=platform / `NOT NULL`=account) | Cross-pkg: `account_memberships` [2A], `user_identities` [2A] | None (Core) |
| `2C-T05` | `metric_measurements` | 2C · M01 Dashboard & Command Centre / M13 Reports & Analytics — Domain 6 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `property_portfolios` [2B], `sites` [2B], `location_nodes` [2B], `teams` [2A] (+2); Intra: `metric_definitions` | None (Core) |
| `2C-T06` | `saved_views` | 2C · M01 Cross-Module Saved Filters & Views — Domain 6 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `property_portfolios` [2B], `sites` [2B], `roles` [2A] (+1) | None (Core) |
| `2C-T07` | `saved_view_shares` | 2C · M01 Cross-Module Saved Filters & Views — Domain 6 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `teams` [2A], `roles` [2A], `user_identities` [2A]; Intra: `saved_views` | None (Core) |
| `2C-T08` | `notifications` | 2C · M01 My Work / Role Home & Cross-Module Alerts — Domain 6 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `user_identities` [2A], `sites` [2B] | None (Core) |
| `2C-T09` | `reservation_policies` | 2C · M03 Space & Workplace Management — Domain 2 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `user_identities` [2A] | None (Core) |
| `2C-T10` | `reservations` | 2C · M03 Space & Workplace Management — Domain 2 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `location_nodes` [2B], `occupancy_arrangements` [2B], `account_memberships` [2A] (+3); Intra: `assets`, `reservation_policies` | None (Core) |
| `2C-T11` | `reservation_attendees` | 2C · M03 Space & Workplace Management — Domain 2 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `contacts` [2A], `user_identities` [2A]; Intra: `reservations` | None (Core) |
| `2C-T12` | `reservation_services` | 2C · M03 Space & Workplace Management — Domain 2 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `organisations` [2A], `teams` [2A], `user_identities` [2A]; Intra: `reservations`, `work_orders` | None (Core) |
| `2C-T13` | `reservation_checkin_events` | 2C · M03 Space & Workplace Management / M09 Workplace Services — Domain 2 | `Account-Scoped` | Append-Only Ledger | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `account_memberships` [2A], `visitors` [2D], `location_nodes` [2B] (+1); Intra: `reservations` | None (Core) |
| `2C-T14` | `move_requests` | 2C · M03 Space & Workplace Management / M10 Capital Projects — Domain 2 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `business_units` [2A], `sites` [2B], `location_nodes` [2B] (+3) | None (Core) |
| `2C-T15` | `move_tasks` | 2C · M03 Space & Workplace Management / M10 Capital Projects — Domain 2 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `teams` [2A], `account_memberships` [2A], `organisations` [2A], `user_identities` [2A]; Intra: `move_requests`, `work_orders` | None (Core) |
| `2C-T16` | `move_items` | 2C · M03 Space & Workplace Management / M10 Capital Projects — Domain 2 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `occupants` [2B], `sites` [2B], `location_nodes` [2B], `space_assignments` [2B] (+1); Intra: `move_requests`, `assets` | None (Core) |
| `2C-T17` | `cleaning_regimes` | 2C · M03 Space & Workplace Management — Domain 2 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `inspection_templates` [2D], `teams` [2A], `organisations` [2A] (+1) | None (Core) |
| `2C-T18` | `asset_categories` | 2C · M04 Asset Management — Domain 3 | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) | `account_id` nullable (`NULL`=platform / `NOT NULL`=account) | Cross-pkg: `user_identities` [2A] | None (Core) |
| `2C-T19` | `assets` | 2C · M04 Asset Management — Domain 3 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `location_nodes` [2B], `teams` [2A], `account_memberships` [2A] (+4); Intra: `asset_categories`, `job_plans` | Nullable FK → CM |
| `2C-T20` | `asset_status_history` | 2C · M04 Asset Management — Domain 3 | `Account-Scoped` | Append-Only Ledger | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `user_identities` [2A]; Intra: `assets`, `work_orders` | None (Core) |
| `2C-T21` | `asset_location_history` | 2C · M04 Asset Management — Domain 3 | `Account-Scoped` | Append-Only Ledger | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `location_nodes` [2B], `account_memberships` [2A], `user_identities` [2A]; Intra: `assets`, `move_requests`, `work_orders` | None (Core) |
| `2C-T22` | `asset_technical_specs` | 2C · M04 Asset Management — Domain 3 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `document_sets` [2D], `user_identities` [2A]; Intra: `assets` | None (Core) |
| `2C-T23` | `asset_warranty_records` | 2C · M04 Asset Management — Domain 3 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `organisations` [2A], `contracts` [2A], `documents` [2D], `user_identities` [2A]; Intra: `assets` | Nullable FK → CM |
| `2C-T24` | `asset_financial_records` | 2C · M04 Asset Management — Domain 3 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `cost_centres` [2A], `purchase_orders` [2D], `user_identities` [2A]; Intra: `assets` | None (Core) |
| `2C-T25` | `asset_failure_events` | 2C · M04 Asset Management / M05 Maintenance — Domain 3 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `documents` [2D], `user_identities` [2A]; Intra: `assets`, `work_orders` | None (Core) |
| `2C-T26` | `asset_reliability_profiles` | 2C · M04 Asset Management — Domain 3 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `user_identities` [2A]; Intra: `assets` | None (Core) |
| `2C-T27` | `asset_insurance_records` | 2C · M04 Asset Management — Domain 3 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `organisations` [2A], `documents` [2D], `user_identities` [2A]; Intra: `assets` | None (Core) |
| `2C-T28` | `meters` | 2C · M04 Asset Management / M12 Sustainability & Energy — Domain 3 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `location_nodes` [2B], `organisations` [2A], `business_units` [2A] (+2); Intra: `assets` | None (Core) |
| `2C-T29` | `meter_readings` | 2C · M04 Asset Management / M12 Sustainability & Energy — Domain 3 | `Account-Scoped` | Append-Only Ledger | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `user_identities` [2A]; Intra: `meters` | None (Core) |
| `2C-T30` | `sla_policies` | 2C · M05 Service Desk & Maintenance — Domain 6 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `availability_calendars` [2A], `contracts` [2A], `business_units` [2A], `account_memberships` [2A] (+1) | Nullable FK → CM |
| `2C-T31` | `service_catalogue_items` | 2C · M05 Service Desk & Maintenance / M09 Workplace Services — Domain 3 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `teams` [2A], `approval_policies` [2D], `cost_centres` [2A], `user_identities` [2A]; Intra: `sla_policies`, `job_plans` | None (Core) |
| `2C-T32` | `service_catalogue_item_sites` | 2C · M05 Service Desk & Maintenance / M09 Workplace Services — Domain 3 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `teams` [2A], `user_identities` [2A]; Intra: `service_catalogue_items`, `sla_policies` | None (Core) |
| `2C-T33` | `service_requests` | 2C · M05 Service Desk & Maintenance / M09 Workplace Services — Domain 3 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `contacts` [2A], `organisations` [2A], `sites` [2B] (+6); Intra: `service_catalogue_items`, `assets`, `sla_policies` | Nullable FK → CM |
| `2C-T34` | `service_request_status_history` | 2C · M05 Service Desk & Maintenance — Domain 3 | `Account-Scoped` | Append-Only Ledger | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `user_identities` [2A]; Intra: `service_requests` | None (Core) |
| `2C-T35` | `service_request_approvals` | 2C · M05 Service Desk & Maintenance — Domain 3 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `approval_steps` [2D], `account_memberships` [2A], `roles` [2A], `user_identities` [2A]; Intra: `service_requests` | None (Core) |
| `2C-T36` | `work_orders` | 2C · M05 Service Desk & Maintenance — Domain 3 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `location_nodes` [2B], `contracts` [2A], `organisations` [2A] (+6); Intra: `service_requests`, `pm_occurrences`, `assets` (+2) | Nullable FK → CM |
| `2C-T37` | `work_order_tasks` | 2C · M05 Service Desk & Maintenance — Domain 3 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `user_identities` [2A]; Intra: `work_orders`, `job_plan_tasks` | None (Core) |
| `2C-T38` | `work_order_assignments` | 2C · M05 Service Desk & Maintenance — Domain 3 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `teams` [2A], `organisations` [2A], `user_identities` [2A]; Intra: `work_orders` | None (Core) |
| `2C-T39` | `work_order_labor` | 2C · M05 Service Desk & Maintenance — Domain 3 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `user_identities` [2A]; Intra: `work_orders` | None (Core) |
| `2C-T40` | `work_order_materials` | 2C · M05 Service Desk & Maintenance / M07 Inventory & Procurement — Domain 3 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `inventory_items` [2D], `storerooms` [2D], `inventory_transactions` [2D], `user_identities` [2A]; Intra: `work_orders` | None (Core) |
| `2C-T41` | `work_order_cost_lines` | 2C · M05 Service Desk & Maintenance / M07 Procurement & Finance — Domain 3 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `contract_rate_cards` [2A], `cost_centres` [2A], `purchase_order_lines` [2D], `supplier_invoice_lines` [2D] (+1); Intra: `work_orders`, `work_order_labor`, `work_order_materials` | Nullable FK → CM |
| `2C-T42` | `work_order_failure_analysis` | 2C · M05 Service Desk & Maintenance / M04 Asset Reliability — Domain 3 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `documents` [2D], `user_identities` [2A]; Intra: `work_orders`, `asset_failure_events` | None (Core) |
| `2C-T43` | `work_order_quality_reviews` | 2C · M05 Service Desk & Maintenance — Domain 3 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `user_identities` [2A]; Intra: `work_orders` | None (Core) |
| `2C-T44` | `work_order_status_history` | 2C · M05 Service Desk & Maintenance — Domain 3 | `Account-Scoped` | Append-Only Ledger | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `user_identities` [2A]; Intra: `work_orders` | None (Core) |
| `2C-T45` | `work_order_sla_events` | 2C · M05 Service Desk & Maintenance — Domain 3 | `Account-Scoped` | Append-Only Ledger | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `user_identities` [2A]; Intra: `service_requests`, `work_orders`, `sla_policies` | None (Core) |
| `2C-T46` | `job_plans` | 2C · M05 Service Desk & Maintenance — Domain 3 | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) | `account_id` nullable (`NULL`=platform / `NOT NULL`=account) | Cross-pkg: `risk_assessments` [2D], `account_memberships` [2A], `user_identities` [2A]; Intra: `asset_categories` | None (Core) |
| `2C-T47` | `job_plan_tasks` | 2C · M05 Service Desk & Maintenance — Domain 3 | `Account-Scoped` + `Hybrid` | Mutable Business | `id` (`UUID`) | `account_id` nullable (`NULL`=platform / `NOT NULL`=account) | Cross-pkg: `user_identities` [2A]; Intra: `job_plans` | None (Core) |
| `2C-T48` | `pm_plans` | 2C · M05 Service Desk & Maintenance — Domain 3 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `teams` [2A], `organisations` [2A], `contracts` [2A] (+3); Intra: `job_plans`, `maintenance_routes`, `sla_policies` | Nullable FK → CM |
| `2C-T49` | `pm_schedules` | 2C · M05 Service Desk & Maintenance — Domain 3 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `user_identities` [2A]; Intra: `pm_plans`, `meters`, `job_plans` | None (Core) |
| `2C-T50` | `pm_plan_targets` | 2C · M05 Service Desk & Maintenance — Domain 3 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `location_nodes` [2B], `user_identities` [2A]; Intra: `pm_plans`, `assets`, `asset_categories` | None (Core) |
| `2C-T51` | `pm_occurrences` | 2C · M05 Service Desk & Maintenance — Domain 3 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `location_nodes` [2B], `account_memberships` [2A], `user_identities` [2A]; Intra: `pm_plans`, `pm_schedules`, `assets` (+1) | None (Core) |
| `2C-T52` | `maintenance_routes` | 2C · M05 Service Desk & Maintenance — Domain 3 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `teams` [2A], `user_identities` [2A]; Intra: `job_plans` | None (Core) |
| `2C-T53` | `maintenance_route_stops` | 2C · M05 Service Desk & Maintenance — Domain 3 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `location_nodes` [2B], `user_identities` [2A]; Intra: `maintenance_routes`, `assets`, `meters` | None (Core) |
| `2C-T54` | `fm_commercial_execution_extensions` | 2C · M05 Service Desk & Maintenance — Cross-Account FM Privacy Extension | `Account-Owned Extension` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` (private ext.) | Cross-pkg: `collaboration_grant_mirrors` [2A], `contracts` [2A], `cost_centres` [2A], `organisations` [2A] (+1); Intra: `work_orders` | Nullable FK → CM |
| `2D-T01` | `enterprise_module_lookups` | 2D · M06–M14 Enterprise Modules — Shared Lookups | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) | `account_id` nullable (`NULL`=platform / `NOT NULL`=account) | Cross-pkg: `user_identities` [2A] | None (Core) |
| `2D-T02` | `inspection_templates` | 2D · M06 Inspections & Compliance — Domain 4 | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) | `account_id` nullable (`NULL`=platform / `NOT NULL`=account) | Cross-pkg: `account_memberships` [2A], `business_units` [2A], `user_identities` [2A] | None (Core) |
| `2D-T03` | `inspection_template_items` | 2D · M06 Inspections & Compliance — Domain 4 | `Account-Scoped` + `Hybrid` | Mutable Business | `id` (`UUID`) | `account_id` nullable (`NULL`=platform / `NOT NULL`=account) | Cross-pkg: `user_identities` [2A]; Intra: `inspection_templates` | None (Core) |
| `2D-T04` | `inspection_schedules` | 2D · M06 Inspections & Compliance — Domain 4 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `location_nodes` [2B], `assets` [2C], `teams` [2A] (+3); Intra: `inspection_templates`, `compliance_obligations` | None (Core) |
| `2D-T05` | `inspections` | 2D · M06 Inspections & Compliance — Domain 4 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `work_orders` [2C], `sites` [2B], `location_nodes` [2B], `assets` [2C] (+4); Intra: `inspection_templates`, `inspection_schedules`, `compliance_obligations` | None (Core) |
| `2D-T06` | `inspection_responses` | 2D · M06 Inspections & Compliance — Domain 4 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `user_identities` [2A]; Intra: `inspections`, `inspection_template_items`, `documents` | None (Core) |
| `2D-T07` | `corrective_actions` | 2D · M06 Inspections & Compliance — Domain 4 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `work_orders` [2C], `sites` [2B], `location_nodes` [2B], `assets` [2C] (+3); Intra: `compliance_obligations`, `documents` | None (Core) |
| `2D-T08` | `compliance_obligations` | 2D · M06 Inspections & Compliance — Domain 4 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `property_portfolios` [2B], `sites` [2B], `location_nodes` [2B], `account_memberships` [2A] (+1); Intra: `document_sets` | None (Core) |
| `2D-T09` | `inventory_items` | 2D · M07 Inventory & Procurement — Domain 5 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `vendor_profiles` [2A], `business_units` [2A], `account_memberships` [2A], `user_identities` [2A]; Intra: `documents` | None (Core) |
| `2D-T10` | `storerooms` | 2D · M07 Inventory & Procurement — Domain 5 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `location_nodes` [2B], `account_memberships` [2A], `cost_centres` [2A] (+1) | None (Core) |
| `2D-T11` | `inventory_balances` | 2D · M07 Inventory & Procurement — Domain 5 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `user_identities` [2A]; Intra: `storerooms`, `inventory_items` | None (Core) |
| `2D-T12` | `inventory_transactions` | 2D · M07 Inventory & Procurement — Domain 5 | `Account-Scoped` | Append-Only Ledger | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `work_orders` [2C], `user_identities` [2A]; Intra: `inventory_items`, `storerooms`, `purchase_orders` (+1) | None (Core) |
| `2D-T13` | `purchase_requisitions` | 2D · M07 Inventory & Procurement — Domain 5 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `sites` [2B], `business_units` [2A], `cost_centres` [2A] (+1); Intra: `projects`, `approval_policies` | None (Core) |
| `2D-T14` | `requisition_lines` | 2D · M07 Inventory & Procurement — Domain 5 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `location_nodes` [2B], `work_orders` [2C], `cost_centres` [2A] (+1); Intra: `purchase_requisitions`, `inventory_items` | None (Core) |
| `2D-T15` | `purchase_orders` | 2D · M07 Inventory & Procurement — Domain 5 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `vendor_profiles` [2A], `contracts` [2A], `sites` [2B], `account_memberships` [2A] (+2); Intra: `purchase_requisitions`, `projects` | Nullable FK → CM |
| `2D-T16` | `purchase_order_lines` | 2D · M07 Inventory & Procurement — Domain 5 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `location_nodes` [2B], `work_orders` [2C], `cost_centres` [2A] (+1); Intra: `purchase_orders`, `requisition_lines`, `inventory_items` | None (Core) |
| `2D-T17` | `goods_receipts` | 2D · M07 Inventory & Procurement — Domain 5 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `account_memberships` [2A], `user_identities` [2A]; Intra: `purchase_orders`, `storerooms`, `documents` | None (Core) |
| `2D-T18` | `goods_receipt_lines` | 2D · M07 Inventory & Procurement — Domain 5 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `user_identities` [2A]; Intra: `goods_receipts`, `purchase_order_lines` | None (Core) |
| `2D-T19` | `supplier_invoices` | 2D · M08 Vendors, Contracts & Service Providers — Domain 5 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `vendor_profiles` [2A], `contracts` [2A], `sites` [2B], `account_memberships` [2A] (+1); Intra: `purchase_orders`, `documents` | Nullable FK → CM |
| `2D-T20` | `supplier_invoice_lines` | 2D · M08 Vendors, Contracts & Service Providers — Domain 5 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `work_orders` [2C], `cost_centres` [2A], `user_identities` [2A]; Intra: `supplier_invoices`, `purchase_order_lines`, `goods_receipt_lines` | None (Core) |
| `2D-T21` | `visitors` | 2D · M09 Workplace Services — Domain 2 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `contacts` [2A], `account_memberships` [2A], `sites` [2B], `location_nodes` [2B] (+2) | None (Core) |
| `2D-T22` | `visitor_events` | 2D · M09 Workplace Services — Domain 2 | `Account-Scoped` | Append-Only Ledger | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `user_identities` [2A]; Intra: `visitors` | None (Core) |
| `2D-T23` | `projects` | 2D · M10 Projects & Capital Works — Domain 6 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `property_portfolios` [2B], `sites` [2B], `contracts` [2A], `account_memberships` [2A] (+3) | Nullable FK → CM |
| `2D-T24` | `project_tasks` | 2D · M10 Projects & Capital Works — Domain 6 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `teams` [2A], `user_identities` [2A]; Intra: `projects` | None (Core) |
| `2D-T25` | `project_milestones` | 2D · M10 Projects & Capital Works — Domain 6 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `contract_milestones` [2A], `user_identities` [2A]; Intra: `projects`, `documents` | Nullable FK → CM |
| `2D-T26` | `project_budget_lines` | 2D · M10 Projects & Capital Works — Domain 6 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `cost_centres` [2A], `user_identities` [2A]; Intra: `projects`, `project_tasks` | None (Core) |
| `2D-T27` | `project_risks` | 2D · M10 Projects & Capital Works — Domain 6 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `user_identities` [2A]; Intra: `projects`, `risk_assessments` | None (Core) |
| `2D-T28` | `project_change_requests` | 2D · M10 Projects & Capital Works — Domain 6 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `user_identities` [2A]; Intra: `projects`, `documents` | None (Core) |
| `2D-T29` | `risk_assessments` | 2D · M11 Safety & Risk Management — Domain 4 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `location_nodes` [2B], `assets` [2C], `account_memberships` [2A] (+2) | None (Core) |
| `2D-T30` | `risk_controls` | 2D · M11 Safety & Risk Management — Domain 4 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `user_identities` [2A]; Intra: `risk_assessments`, `documents` | None (Core) |
| `2D-T31` | `permits_to_work` | 2D · M11 Safety & Risk Management — Domain 4 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `location_nodes` [2B], `assets` [2C], `vendor_profiles` [2A] (+3); Intra: `risk_assessments`, `documents` | None (Core) |
| `2D-T32` | `work_order_permits` | 2D · M11 Safety & Risk Management / M05 Maintenance — Domain 4 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `work_orders` [2C], `account_memberships` [2A], `user_identities` [2A]; Intra: `permits_to_work` | None (Core) |
| `2D-T33` | `emergency_plans` | 2D · M11 Safety & Risk Management — Domain 4 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `location_nodes` [2B], `account_memberships` [2A], `user_identities` [2A]; Intra: `documents` | None (Core) |
| `2D-T34` | `incidents` | 2D · M11 Safety & Risk Management — Domain 4 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `location_nodes` [2B], `assets` [2C], `account_memberships` [2A] (+2); Intra: `emergency_plans` | None (Core) |
| `2D-T35` | `incident_witnesses` | 2D · M11 Safety & Risk Management — Domain 4 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `contacts` [2A], `user_identities` [2A]; Intra: `incidents`, `documents` | None (Core) |
| `2D-T36` | `incident_actions` | 2D · M11 Safety & Risk Management — Domain 4 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `teams` [2A], `work_orders` [2C], `user_identities` [2A]; Intra: `incidents`, `corrective_actions` | None (Core) |
| `2D-T37` | `utility_tariffs` | 2D · M12 Energy & Sustainability — Domain 6 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `vendor_profiles` [2A], `sites` [2B], `user_identities` [2A]; Intra: `documents` | None (Core) |
| `2D-T38` | `utility_emission_factors` | 2D · M12 Energy & Sustainability — Domain 6 | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) | `account_id` nullable (`NULL`=platform / `NOT NULL`=account) | Cross-pkg: `user_identities` [2A] | None (Core) |
| `2D-T39` | `utility_bills` | 2D · M12 Energy & Sustainability — Domain 6 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `vendor_profiles` [2A], `sites` [2B], `meters` [2C], `business_units` [2A] (+2); Intra: `utility_tariffs`, `utility_emission_factors`, `documents` | None (Core) |
| `2D-T40` | `energy_interval_readings` | 2D · M12 Energy & Sustainability — Domain 6 | `Account-Scoped` | Append-Only Ledger | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `meters` [2C], `user_identities` [2A]; Intra: `integration_runs`, `data_import_jobs` | None (Core) |
| `2D-T41` | `sustainability_targets` | 2D · M12 Energy & Sustainability — Domain 6 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `property_portfolios` [2B], `sites` [2B], `account_memberships` [2A], `user_identities` [2A] | None (Core) |
| `2D-T42` | `report_definitions` | 2D · M13 Reports & Analytics — Domain 6 | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) | `account_id` nullable (`NULL`=platform / `NOT NULL`=account) | Cross-pkg: `business_units` [2A], `account_memberships` [2A], `user_identities` [2A] | None (Core) |
| `2D-T43` | `report_schedules` | 2D · M13 Reports & Analytics — Domain 6 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `account_memberships` [2A], `user_identities` [2A]; Intra: `report_definitions` | None (Core) |
| `2D-T44` | `report_export_runs` | 2D · M13 Reports & Analytics — Domain 6 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `sites` [2B], `user_identities` [2A]; Intra: `report_definitions`, `report_schedules`, `documents` | None (Core) |
| `2D-T45` | `audit_logs` | 2D · M14 Administration & Shared Governance — Domain 6 | `Account-Scoped` | Append-Only Ledger | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `user_identities` [2A], `account_memberships` [2A] *(cross-account attribution logical-only per `FED-01`)* | None (Core) |
| `2D-T46` | `retention_policies` | 2D · M14 Administration & Governance — Domain 6 | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) | `account_id` nullable (`NULL`=platform / `NOT NULL`=account) | Cross-pkg: `account_memberships` [2A], `user_identities` [2A] | None (Core) |
| `2D-T47` | `legal_holds` | 2D · M14 Administration & Governance — Domain 6 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `account_memberships` [2A], `user_identities` [2A]; Intra: `document_sets` | None (Core) |
| `2D-T48` | `workflow_definitions` | 2D · M14 Administration & Workflows — Domain 6 | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) | `account_id` nullable (`NULL`=platform / `NOT NULL`=account) | Cross-pkg: `user_identities` [2A] | None (Core) |
| `2D-T49` | `workflow_runs` | 2D · M14 Administration & Workflows — Domain 6 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `account_memberships` [2A], `user_identities` [2A]; Intra: `workflow_definitions` *(cross-account attribution logical-only per `FED-01`)* | None (Core) |
| `2D-T50` | `workflow_run_events` | 2D · M14 Administration & Workflows — Domain 6 | `Account-Scoped` | Append-Only Ledger | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `user_identities` [2A], `account_memberships` [2A]; Intra: `workflow_runs` | None (Core) |
| `2D-T51` | `approval_policies` | 2D · M14 Administration & Approvals — Domain 6 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `user_identities` [2A], `iso_currencies` [2E] (`MC-03`) | None (Core) |
| `2D-T52` | `approval_steps` | 2D · M14 Administration & Approvals — Domain 6 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `roles` [2A], `account_memberships` [2A], `teams` [2A], `user_identities` [2A]; Intra: `approval_policies`, `workflow_definitions` | None (Core) |
| `2D-T53` | `approval_decisions` | 2D · M14 Administration & Approvals — Domain 6 | `Account-Scoped` | Append-Only Ledger | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `account_memberships` [2A], `user_identities` [2A]; Intra: `approval_policies`, `approval_steps`, `workflow_runs` | None (Core) |
| `2D-T54` | `integration_endpoints` | 2D · M14 Administration & Integrations — Domain 6 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `user_identities` [2A] | None (Core) |
| `2D-T55` | `integration_runs` | 2D · M14 Administration & Integrations — Domain 6 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `user_identities` [2A]; Intra: `integration_endpoints` | None (Core) |
| `2D-T56` | `custom_field_definitions` | 2D · M14 Administration & Extensibility — Domain 6 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `user_identities` [2A] | None (Core) |
| `2D-T57` | `custom_field_values` | 2D · M14 Administration & Extensibility — Domain 6 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `user_identities` [2A]; Intra: `custom_field_definitions` | None (Core) |
| `2D-T58` | `data_import_jobs` | 2D · M14 Administration & Data Governance — Domain 6 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `account_memberships` [2A], `user_identities` [2A]; Intra: `documents` | None (Core) |
| `2D-T59` | `knowledge_articles` | 2D · M14 Administration & M09 Workplace Self-Service — Domain 6 | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) | `account_id` nullable (`NULL`=platform / `NOT NULL`=account) | Cross-pkg: `sites` [2B], `account_memberships` [2A], `user_identities` [2A] | None (Core) |
| `2D-T60` | `documents` | 2D · Cross-Cutting Documents & Records — Domain 6 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `account_memberships` [2A], `user_identities` [2A]; Intra: `retention_policies` | None (Core) |
| `2D-T61` | `document_versions` | 2D · Cross-Cutting Documents & Records — Domain 6 | `Account-Scoped` | Append-Only Ledger | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `user_identities` [2A]; Intra: `documents` | None (Core) |
| `2D-T62` | `document_sets` | 2D · Cross-Cutting Documents & Records — Domain 6 | `Account-Scoped` | Controlled Master | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `account_memberships` [2A], `user_identities` [2A]; Intra: `retention_policies` | None (Core) |
| `2D-T63` | `document_set_items` | 2D · Cross-Cutting Documents & Records — Domain 6 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `user_identities` [2A]; Intra: `document_sets`, `documents`, `document_versions` | None (Core) |
| `2D-T64` | `document_links` | 2D · Cross-Cutting Documents & Collaboration — Domain 6 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `user_identities` [2A]; Intra: `documents` | None (Core) |
| `2D-T65` | `comments` | 2D · Cross-Cutting Collaboration — Domain 6 | `Account-Scoped` | Mutable Business | `id` (`UUID`) | `account_id NOT NULL` + `UQ (account_id, id)` | Cross-pkg: `sites` [2B], `user_identities` [2A], `account_memberships` [2A] *(cross-account attribution logical-only per `FED-01`)* | None (Core) |
| `2E-T01` | `iso_currencies` | 2E · Platform Reference — Central ISO 4217 Currency Register (`MC-03`) | `Platform-Global` | Controlled Master | `id` (`UUID`) + `UQ (currency_code)` | Global (no `account_id`) | Cross-pkg: `user_identities` [2A] (3 actor FKs); Referenced by **42** `CHAR(3)` currency columns across `2A`–`2D` | None (Core) |

---

### 1.3 Module-to-Package Coverage & 132-Table Starter Reconciliation

| Functional Module / Cross-Cutting Capability | Primary Package(s) | Target Table Range(s) | Target Table Count | Original Starter Tables Reconciled |
|---|---|---|---:|---:|
| **Platform, Account Root, Control Plane, Identity & RBAC** | `2A` | `2A-T01`–`2A-T10` | 10 | 5 (`tenants`, `users`, `roles`, `permissions`, `user_roles`) |
| **Core Organisations, Contacts & Internal Structure** | `2A` | `2A-T11`–`2A-T12`, `2A-T18`–`2A-T26` | 11 | 7 (`organizations`, `contacts`, `business_units`, `departments`, `cost_centres`, `teams`, `team_members`, `availability_calendars` — merged/split accounting) |
| **M08 — Vendors, Suppliers & Commercial Core** | `2A`, `2D` | `2A-T13`–`2A-T17`, `2D-T19`–`2D-T20` | 7 | 7 (`suppliers`, `vendor_approved_sites`, `supplier_qualifications`, `supplier_insurance_records`, `supplier_performance_reviews`, `supplier_invoices`, `supplier_invoice_lines`) |
| **Optional Module: Business Relationship Management (BRM)** | `2A` | `2A-T27`–`2A-T28` | 2 | 0 *(Purely new Stage 1 optional module)* |
| **Optional Module: Contract Management (CM)** | `2A` | `2A-T29`–`2A-T33` | 5 | 4 (`contracts`, `contract_services`, `contract_milestones`, `contract_rate_cards` + new `contract_parties`) |
| **Cross-Account Federation & FM Execution Privacy** | `2A`, `2C` | `2A-T34`–`2A-T37`, `2C-T54` | 5 | 0 *(Purely new Stage 0/1 federation tables)* |
| **M01 — Dashboard, Command Centre & Notifications** | `2C` | `2C-T01`–`2C-T08` | 8 | 5 |
| **M02 — Property Portfolios, Sites, Locations & Governance** | `2B` | `2B-T01`–`2B-T14` | 14 | 10 *(incl. renamed `floorplans` → `floor_plans`, `map_features` → `spatial_map_features`)* |
| **M03 — Occupancy, Subleasing, Space & Workplace Operations** | `2B`, `2C` | `2B-T15`–`2B-T20`, `2C-T09`–`2C-T17` | 15 | 11 (`2` in `2B` + `9` in `2C`) |
| **M04 — Asset Management & Meters** | `2C` | `2C-T18`–`2C-T29` | 12 | 11 |
| **M05 — Service Desk, Maintenance, Work Orders & PPM** | `2C` | `2C-T30`–`2C-T53` | 24 | 21 |
| **M06 — Inspections & Compliance** | `2D` | `2D-T01`–`2D-T08` | 8 | 6 |
| **M07 — Inventory & Procurement** | `2D` | `2D-T09`–`2D-T18` | 10 | 10 |
| **M09 — Workplace Services (Visitors & Self-Service)** | `2D` *(+`2C`)* | `2D-T21`–`2D-T22` *(+`2D-T59` shared)* | 2 | 2 |
| **M10 — Projects & Capital Works** | `2D` | `2D-T23`–`2D-T28` | 6 | 6 |
| **M11 — Safety & Risk Management** | `2D` | `2D-T29`–`2D-T36` | 8 | 7 |
| **M12 — Energy & Sustainability** | `2D` | `2D-T37`–`2D-T41` | 5 | 5 |
| **M13 — Reports & Analytics** | `2D` | `2D-T42`–`2D-T44` | 3 | 1 |
| **M14 — Administration, Governance, Workflows & Extensibility** | `2D` | `2D-T45`–`2D-T59` | 15 | 11 |
| **Cross-Cutting Documents, Records & Collaboration** | `2D` | `2D-T60`–`2D-T65` | 6 | 4 |
| **Platform Central Reference — ISO 4217 Currency Register (`MC-03`)** | `2E` | `2E-T01` (`iso_currencies`) | 1 | 0 *(Approved Package 2E global reference table)* |
| **TOTAL (All Modules 01–14 + Platform/Property/Cross-Cutting)** | **2A–2E** | **`2A-T01`–`2E-T01`** | **177** | **132 / 132 (100% Reconciled)** |

---

## 2. Cross-Package Relationship and Dependency Audit

### 2.1 Cross-Package Foreign-Key Distribution Matrix (Final Consolidated 177-Table Baseline)

Across all **177** tables (after incorporating approved **`FED-01`** `-6` physical FKs on `2D→2A` and approved **`MC-03`** `+42` currency FKs `2A–2D→2E` plus `+3` actor FKs `2E→2A`), **1,026** of the **1,473** distinct PostgreSQL foreign-key constraints cross package boundaries (`447` are intra-package, including `26` self-references). Every single cross-package target table and target `UNIQUE` key (`(id)`, `(currency_code)`, `(account_id, id)`, or `(account_id, site_id, id)`) was verified with **0 unresolved targets and 0 missing target `UNIQUE` constraints**.

| Source Package ↓ \ Target Package → | `2A` | `2B` | `2C` | `2D` | `2E` (`iso_currencies`) | **Outgoing Cross-Pkg FKs** | **Upstream Forward FKs (`2A–2C → 2B–2D`)** |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Package 2A** | *(intra)* | 13 | 3 | 4 | 6 | **26** | **20** |
| **Package 2B** | 131 | *(intra)* | 3 | 3 | 2 | **139** | **6** |
| **Package 2C** | 313 | 53 | *(intra)* | 21 | 14 | **401** | **21** |
| **Package 2D** | 373 *(379-6)* | 48 | 16 | *(intra)* | 20 | **457** | **0** |
| **Package 2E** | 3 | 0 | 0 | 0 | *(intra)* | **3** | **0** |
| **Incoming Cross-Pkg FKs** | **820** | **114** | **22** | **28** | **42** | **1,026** | **47 / 47 Resolved** |

---

### 2.2 Complete Upstream Forward-FK Resolution Register (`47 / 47 Verified`)

Every upstream forward reference (`[Forward FK → 2B/2C/2D]`) declared in Packages 2A, 2B, and 2C resolves cleanly to an existing, matching composite `UNIQUE` target in downstream packages:

| # | Source Table & Column | Target Table & Package | Nullability | Stage 4 DDL Resolution |
|---:|---|---|---|---|
| 1 | `2A-T09 account_memberships.default_site_id` | `2B-T03 sites` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 2 | `2A-T10 user_role_assignments.site_id` | `2B-T03 sites` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 3 | `2A-T10 user_role_assignments.location_node_id` | `2B-T06 location_nodes` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 4 | `2A-T13 vendor_profiles.bcp_document_id` | `2D-T60 documents` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 5 | `2A-T14 vendor_approved_sites.site_id` | `2B-T03 sites` | **`NOT NULL`** | Order `sites` before `vendor_approved_sites` or Phase 2 FK |
| 6 | `2A-T15 supplier_qualifications.site_id` | `2B-T03 sites` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 7 | `2A-T15 supplier_qualifications.evidence_document_id` | `2D-T60 documents` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 8 | `2A-T16 supplier_insurance_records.evidence_document_id` | `2D-T60 documents` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 9 | `2A-T24 teams.site_id` | `2B-T03 sites` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 10 | `2A-T28 business_relationship_scopes.portfolio_id` | `2B-T02 property_portfolios` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 11 | `2A-T28 business_relationship_scopes.site_id` | `2B-T03 sites` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 12 | `2A-T29 contracts.sla_policy_id` | `2C-T30 sla_policies` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` *(SCC-2)* |
| 13 | `2A-T29 contracts.compliance_document_set_id` | `2D-T62 document_sets` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 14 | `2A-T31 contract_services.portfolio_id` | `2B-T02 property_portfolios` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 15 | `2A-T31 contract_services.site_id` | `2B-T03 sites` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 16 | `2A-T31 contract_services.location_node_id` | `2B-T06 location_nodes` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 17 | `2A-T31 contract_services.asset_id` | `2C-T19 assets` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 18 | `2A-T36 collaboration_grant_scopes.portfolio_id` | `2B-T02 property_portfolios` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 19 | `2A-T36 collaboration_grant_scopes.site_id` | `2B-T03 sites` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 20 | `2A-T36 collaboration_grant_scopes.work_order_id` | `2C-T36 work_orders` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 21 | `2B-T03 sites.site_document_set_id` | `2D-T62 document_sets` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` *(SCC-1)* |
| 22 | `2B-T10 location_space_profiles.reservation_policy_id` | `2C-T09 reservation_policies` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 23 | `2B-T10 location_space_profiles.cleaning_regime_id` | `2C-T17 cleaning_regimes` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 24 | `2B-T11 location_room_profiles.room_photo_document_id` | `2D-T60 documents` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 25 | `2B-T13 floor_plans.file_document_id` | `2D-T60 documents` | **`NOT NULL`** | Order `documents` before `floor_plans` or Phase 2 FK |
| 26 | `2B-T14 spatial_map_features.asset_id` | `2C-T19 assets` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 27 | `2C-T10 reservations.approval_policy_id` | `2D-T51 approval_policies` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 28 | `2C-T13 reservation_checkin_events.visitor_id` | `2D-T21 visitors` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 29 | `2C-T14 move_requests.project_id` | `2D-T23 projects` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 30 | `2C-T14 move_requests.continuity_plan_document_id` | `2D-T60 documents` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 31 | `2C-T17 cleaning_regimes.inspection_template_id` | `2D-T02 inspection_templates` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 32 | `2C-T22 asset_technical_specs.engineering_document_set_id` | `2D-T62 document_sets` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 33 | `2C-T23 asset_warranty_records.document_id` | `2D-T60 documents` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 34 | `2C-T24 asset_financial_records.purchase_order_id` | `2D-T15 purchase_orders` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 35 | `2C-T25 asset_failure_events.rca_document_id` | `2D-T60 documents` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 36 | `2C-T27 asset_insurance_records.document_id` | `2D-T60 documents` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 37 | `2C-T31 service_catalogue_items.approval_policy_id` | `2D-T51 approval_policies` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 38 | `2C-T35 service_request_approvals.approval_step_id` | `2D-T52 approval_steps` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 39 | `2C-T36 work_orders.risk_assessment_id` | `2D-T29 risk_assessments` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 40 | `2C-T36 work_orders.permit_id` | `2D-T31 permits_to_work` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 41 | `2C-T40 work_order_materials.inventory_item_id` | `2D-T09 inventory_items` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 42 | `2C-T40 work_order_materials.storeroom_id` | `2D-T10 storerooms` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 43 | `2C-T40 work_order_materials.transaction_id` | `2D-T12 inventory_transactions` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 44 | `2C-T41 work_order_cost_lines.purchase_order_line_id` | `2D-T16 purchase_order_lines` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 45 | `2C-T41 work_order_cost_lines.supplier_invoice_line_id` | `2D-T20 supplier_invoice_lines` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 46 | `2C-T42 work_order_failure_analysis.rca_document_id` | `2D-T60 documents` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` |
| 47 | `2C-T46 job_plans.default_risk_assessment_id` | `2D-T29 risk_assessments` | Nullable | Phase 2 `ALTER TABLE ADD CONSTRAINT` *(SCC-3)* |

> **DML Safety Note on the 2 `NOT NULL` Forward FKs (`#5` and `#25`):** Neither `vendor_approved_sites.site_id → sites` nor `floor_plans.file_document_id → documents` participates in any `NOT NULL` cycle (`sites` and `documents` do not depend on `vendor_approved_sites` or `floor_plans`), ensuring clean topological DML insertion order (`accounts → sites / documents → vendor_approved_sites / floor_plans`).

---

### 2.3 Fourteen-Seam Domain Integration Audit

| # | Cross-Package Domain Seam | Governing Tables Across 2A–2D | Audit Verdict & Integration Verification |
|---:|---|---|---|
| **1** | **Accounts & Organisations** | `accounts` (`2A-T01`), `account_configurations` (`2A-T02`), `organisations` (`2A-T11`), `organisation_roles` (`2A-T12`), `contacts` (`2A-T19`), `organisation_contacts` (`2A-T20`), `trusted_counterpart_links` (`2A-T18`) | **VERIFIED — PASS.** Clean separation between `Account` (the FacilityFlow SaaS tenant/security boundary) and `Organisation` (real-world legal/commercial entity inside an account). No conflation between customer accounts and commercial parties. |
| **2** | **Multi-Role Organisations** | `organisations` (`2A-T11`), `organisation_roles` (`2A-T12`), `vendor_profiles` (`2A-T13`), `property_role_assignments` (`2B-T05`), `occupancy_arrangements` (`2B-T15`), `contract_parties` (`2A-T30`) | **VERIFIED — PASS.** A single `organisations` record holds arbitrary concurrent roles (`client`, `property_owner`, `landlord`, `tenant_occupier`, `fm_provider`, `vendor`, `contractor`, `regulator`, etc.) via `organisation_roles`, with `0..1` `vendor_profiles` extension (`Account-Owned Extension`) only when supplier/contractor attributes apply. Zero duplicate party tables. |
| **3** | **Portfolios & Sites** | `property_portfolios` (`2B-T02`), `sites` (`2B-T03`), `portfolio_site_memberships` (`2B-T04`), `account_configurations` (`2A-T02`) | **VERIFIED — PASS (with §4 Integration).** M:N `portfolio_site_memberships` supports multi-portfolio classification, temporal validity, and single-primary portfolio rules. `sites` supports staged onboarding (`draft` → `active`) with Account-configurable `require_region_code_on_site_activation` integrated in Section 4. |
| **4** | **5-Level Location Hierarchy** | `location_nodes` (`2B-T06`), `location_building_profiles` (`2B-T07`), `location_floor_profiles` (`2B-T08`), `location_zone_profiles` (`2B-T09`), `location_space_profiles` (`2B-T10`), `location_room_profiles` (`2B-T11`), `location_history` (`2B-T12`) | **VERIFIED — PASS.** Canonical 5-level `Building → Floor → Zone → Space → Room` tree in `location_nodes` with composite `(account_id, site_id, id)` keys enforced across 73 three-column FKs in `2B–2D`, plus `0..1` level-specific profile tables (`2B-T07`–`T11`) and append-only `location_history`. |
| **5** | **Ownership & Property Role Assignments** | `property_role_assignments` (`2B-T05`), `property_portfolios` (`2B-T02`), `sites` (`2B-T03`), `organisations` (`2A-T11`), `contacts` (`2A-T19`), `contracts` (`2A-T29`) | **VERIFIED — PASS.** Ownership, landlord, asset manager, property manager, and FM provider roles are explicitly decoupled from `sites` master rows into temporal `property_role_assignments` with corporate-or-individual party support and optional nullable `contract_id`. |
| **6** | **Tenant/Occupier & Lease/Occupancy** | `occupancy_arrangements` (`2B-T15`), `occupancy_premises_links` (`2B-T16`), `occupancy_termination_reviews` (`2B-T17`), `occupancy_overlap_exceptions` (`2B-T18`), `occupants` (`2B-T19`), `space_assignments` (`2B-T20`) | **VERIFIED — PASS (with §4 Integration).** Supports corporate (`organisations`) XOR individual (`contacts`) occupiers, multi-premises links (`occupancy_premises_links`), strict no-silent-cascade termination reviews (`occupancy_termination_reviews`), bounded temporary handover overlaps (`occupancy_overlap_exceptions` + `max_handover_overlap_days`), and full functionality when Contract Management is disabled. |
| **7** | **Parent & Sublease Chains** | `occupancy_arrangements.parent_occupancy_id` (`2B-T15`), `account_configurations.max_sublease_depth` (`2A-T02`), `occupancy_termination_reviews` (`2B-T17`) | **VERIFIED — PASS.** Self-referencing `(account_id, site_id, parent_occupancy_id)` supports multi-tier head-lease → sublease → sub-sublease hierarchies bounded by `max_sublease_depth` (default `5`), Stage 4 cycle/containment triggers, and mandatory child impact review before parent termination. |
| **8** | **Assets, Locations & Maintenance** | `assets` (`2C-T19`), `asset_categories` (`2C-T18`), `asset_status_history` (`2C-T20`), `asset_location_history` (`2C-T21`), `meters` (`2C-T28`), `spatial_map_features` (`2B-T14`), `work_orders` (`2C-T36`) | **VERIFIED — PASS.** Assets bind to `(account_id, site_id)` and `(account_id, site_id, location_node_id)` ensuring cross-site drift is impossible; spatial pins (`spatial_map_features.asset_id`), move items (`move_items.asset_id`), and meters (`meters.asset_id`) link cleanly via composite FKs. |
| **9** | **Work Orders, PPM, Inspections & Corrective Actions** | `service_requests` (`2C-T33`), `work_orders` (`2C-T36`), `job_plans` (`2C-T46`), `pm_plans`/`pm_schedules`/`pm_occurrences` (`2C-T48`–`T51`), `inspection_templates` (`2D-T02`), `inspections` (`2D-T05`), `corrective_actions` (`2D-T07`), `compliance_obligations` (`2D-T08`) | **VERIFIED — PASS.** Seamless closed loop: `pm_occurrences` → `work_orders`; `cleaning_regimes` → `inspection_templates`; `inspections` ↔ `work_orders` ↔ `corrective_actions` ↔ `compliance_obligations`; `incident_actions` → `corrective_actions` / `work_orders`; `work_orders` → `risk_assessments` & `permits_to_work`. |
| **10** | **Inventory, Procurement & Costs** | `inventory_items` (`2D-T09`), `storerooms` (`2D-T10`), `inventory_balances` (`2D-T11`), `inventory_transactions` (`2D-T12`), `purchase_requisitions` (`2D-T13`), `purchase_orders` (`2D-T15`), `goods_receipts` (`2D-T17`), `supplier_invoices` (`2D-T19`), `work_order_materials` (`2C-T40`), `work_order_cost_lines` (`2C-T41`), `iso_currencies` (`2E-T01`) | **VERIFIED — PASS (Resolved via `MC-01`, `MC-02 Option A`, `MC-03`).** End-to-end 3-way match (`PO → GRN → Invoice`) and work-order material/cost linkage are referentially intact via composite account-scoped FKs. All `2C`/`2D` monetary columns use `NUMERIC(20,6)` + `NUMERIC(18,8)` FX; all 10 upstream `2A`/`2B` monetary columns are harmonized under range-preserving `MC-02 Option A`, and all 42 `CHAR(3)` currency columns wire to `2E-T01 iso_currencies(currency_code)`. |
| **11** | **Projects & Capital Planning** | `projects` (`2D-T23`), `project_tasks` (`2D-T24`), `project_milestones` (`2D-T25`), `project_budget_lines` (`2D-T26`), `project_risks` (`2D-T27`), `project_change_requests` (`2D-T28`), `move_requests.project_id` (`2C-T14`), `contract_milestones` (`2A-T32`) | **VERIFIED — PASS.** Projects anchor to `property_portfolios` / `sites`, tie optionally to `contracts` & `contract_milestones`, fund via `cost_centres`, integrate `move_requests`, `purchase_requisitions`, `purchase_orders`, and link `project_risks` → `risk_assessments`. |
| **12** | **Documents, Drawings & Links** | `documents` (`2D-T60`), `document_versions` (`2D-T61`), `document_sets` (`2D-T62`), `document_set_items` (`2D-T63`), `document_links` (`2D-T64`), `floor_plans` (`2B-T13`), `retention_policies` (`2D-T46`), `legal_holds` (`2D-T47`) | **VERIFIED — PASS (Resolved via `GOV-01`).** All upstream document/document-set FKs across `2A` (4), `2B` (3), and `2C` (6) resolve cleanly to `2D-T60`/`2D-T62`. Polymorphic `document_links` uses governed `(entity_type, entity_id)` checks. All 17 `VARCHAR(50)` `retention_policy_code` columns are harmonized to `VARCHAR(60)` under approved `GOV-01`. |
| **13** | **Energy, Sustainability & Compliance** | `meters` (`2C-T28`), `meter_readings` (`2C-T29`), `utility_tariffs` (`2D-T37`), `utility_emission_factors` (`2D-T38`), `utility_bills` (`2D-T39`), `energy_interval_readings` (`2D-T40`), `sustainability_targets` (`2D-T41`), `compliance_obligations` (`2D-T08`) | **VERIFIED — PASS.** Clean handoff from `2C` physical `meters` to `2D` `utility_bills` & `energy_interval_readings` via `(account_id, site_id, meter_id)` composite FKs, with Hybrid `utility_emission_factors` and append-only interval/meter reading ledgers. |
| **14** | **Cross-Account Collaboration & Attribution** | `trusted_counterpart_links` (`2A-T18`), `collaboration_endpoints` (`2A-T34`), `collaboration_grants` (`2A-T35`), `collaboration_grant_scopes` (`2A-T36`), `collaboration_grant_mirrors` (`2A-T37`), `fm_commercial_execution_extensions` (`2C-T54`), 19 cross-account operational/governance tables (`2B-T12`, `2C-T19`–`T45`, `2D-T05`, `2D-T07`, `2D-T45`, `2D-T49`, `2D-T65`) | **VERIFIED — PASS (Resolved via `FED-01`).** Fail-closed grant architecture, account-owned commercial privacy (`fm_commercial_execution_extensions`), and all **46** logical-only `NO DB FK` columns (40 baseline + 6 converted on `2D-T45`, `2D-T49`, `2D-T65` under approved `FED-01`) guarantee 100% Shared Cloud ↔ Dedicated Cloud cross-database federation compatibility. |

---

## 3. Account Ownership, Five-Scope Classification & Multi-Tenant Isolation Audit

### 3.1 Strict Five-Scope Classification Distribution (`177 / 177 Compliant`)

Every single table across Packages 2A–2E adheres strictly to the **five locked Stage 1 primary scope classifications** plus the **Hybrid variation** (zero non-standard or invented scope classes):

| Primary Scope Classification | Scope Variant | Count | `account_id` Rule Verified | Exact Tables |
|---|---|---:|---|---|
| **`Account-Root`** | `None` | **1** | No `account_id` (`id` IS account root) | `2A-T01 accounts` |
| **`Account-Scoped`** | `None` | **148** | **`account_id UUID NOT NULL`** + `UQ (account_id, id)` (`148/148` verified) | `26` in `2A`, `19` in `2B`, `46` in `2C`, `57` in `2D` |
| **`Account-Scoped`** | **`Hybrid`** (`Platform-Template / Account-Scoped`) | **18** | **`account_id UUID NULL`** (`NULL` = immutable platform seed; `NOT NULL` = account override; `18/18` verified) | `2A`: `roles` (`T05`), `role_permissions` (`T06`) · `2B`: `property_location_lookups` (`T01`) · `2C`: `operational_core_lookups` (`T01`), `dashboard_profiles` (`T02`), `dashboard_widgets` (`T03`), `metric_definitions` (`T04`), `asset_categories` (`T18`), `job_plans` (`T46`), `job_plan_tasks` (`T47`) · `2D`: `enterprise_module_lookups` (`T01`), `inspection_templates` (`T02`), `inspection_template_items` (`T03`), `utility_emission_factors` (`T38`), `report_definitions` (`T42`), `retention_policies` (`T46`), `workflow_definitions` (`T48`), `knowledge_articles` (`T59`) |
| **`Account-Owned Extension`** | `None` | **5** | **`account_id UUID NOT NULL`** (strictly private to owning account; zero cross-account grant exposure; `5/5` verified) | `2A-T13 vendor_profiles`, `2A-T18 trusted_counterpart_links`, `2A-T34 collaboration_endpoints`, `2A-T37 collaboration_grant_mirrors`, `2C-T54 fm_commercial_execution_extensions` |
| **`Platform-Global`** | `None` | **4** | No `account_id` (centrally maintained platform identity, permissions & ISO 4217 currency register; `4/4` verified) | `2A-T04 platform_permissions`, `2A-T07 user_identities`, `2A-T08 user_external_identities`, **`2E-T01 iso_currencies` (`MC-03`)** |
| **`Control-Plane`** | `None` | **1** | **`account_id UUID NOT NULL`** (platform routing & lifecycle; `1/1` verified) | `2A-T03 account_environment_assignments` |
| **TOTAL** | — | **177** | **177 / 177 (100% `account_id` nullability compliant; `0` `tenant_id` columns)** | `2A (37) + 2B (20) + 2C (54) + 2D (65) + 2E (1) = 177` |

### 3.2 Multi-Tenant Isolation & Cross-Account Boundary Integrity

1. **Zero `tenant_id` Terminology Leakage:** Programmatic scan of all **4,670** consolidated columns across all **177** tables confirms **`0`** columns named `tenant_id`. Every tenant boundary uses `account_id` referencing `facilityflow.accounts(id)`.
2. **Composite Same-Account FK Enforcement:** All **148** pure `Account-Scoped` tables carry `UQ (account_id, id)` (and site-bound trees additionally carry `UQ (account_id, site_id, id)`), preventing cross-account record linking even prior to Stage 3 RLS.
3. **Hybrid Parent-Child Scope Parity:** All **4** Hybrid parent-child pairs (`roles → role_permissions` `[2A]`, `dashboard_profiles → dashboard_widgets` `[2C]`, `job_plans → job_plan_tasks` `[2C]`, and `inspection_templates → inspection_template_items` `[2D]`) enforce Stage 4 `IS NOT DISTINCT FROM` parent-child `account_id` matching triggers, and `2D-T02 inspection_templates` includes `locked_by_user_id IS NULL` when `account_id IS NULL`.
4. **Fail-Closed Cross-Account Collaboration (`FED-01` Incorporated):**
   - **Authoritative Grant Ownership:** Grants reside exclusively in the grantor's `collaboration_grants` (`2A-T35`) and `collaboration_grant_scopes` (`2A-T36`). Grantees hold only non-authoritative operational pointers in `collaboration_grant_mirrors` (`2A-T37`).
   - **Attribution ≠ Access (`46` Logical-Only `NO DB FK` Columns):** All **46** cross-account / cross-database reference columns across `2A` (5), `2B` (2), `2C` (29), and `2D` (10 — including the 6 columns converted under approved **`FED-01`** on `2D-T45 audit_logs`, `2D-T49 workflow_runs`, and `2D-T65 comments`) store immutable logical UUID provenance without cross-database physical FKs. Revoking a grant immediately terminates read/write access at the Stage 3 RLS/API layer while preserving historical attribution across Shared Cloud and Dedicated Cloud boundaries.
   - **Private Commercial Extension Isolation:** `2C-T54 fm_commercial_execution_extensions` (`Account-Owned Extension`) holds the FM provider's private client-charge rates, subcontractor margins, and internal work-order links inside the FM provider's own `account_id`, linked to the client's work order strictly by logical UUIDs (`grantor_account_id`, `grantor_work_order_id`, `collaboration_grant_id`) — invisible to the client account.
   - **Audit Consolidation:** Stage 1 Domain J's logical `Cross-Account Access Audit` is consolidated into append-only `2D-T45 audit_logs` via logical-only `executing_account_id` + `collaboration_grant_id` (`FED-01` & `EXC-2E-06`).

---

## 4. Approved `account_configurations` (Package 2A Table 2) Additions

### 4.1 Resolution of Package 2B §5.1.1 Reference & Additive Consolidation

Package 2B (§5.1.1) registered two formally approved Account-level configuration columns for mandatory integration during Package 2E without modifying the frozen Package 2A file and without creating a second configuration table.

> **Documentation Reference Correction (`EXC-2E-05`):** Package 2B §5.1.1 inadvertently cited `account_configurations` as *"Package 2A Table 4"*. Verified against locked Package 2A, **`facilityflow.account_configurations` is Package 2A Table 2 (`2A-T02`)** (whereas `2A-T04` is `platform_permissions`). Package 2E authoritatively incorporates both columns into **`2A-T02 facilityflow.account_configurations`**, increasing its effective consolidated column count from **22** (locked 2A baseline) to **24** for Stage 4 DDL generation.

| Target Table | Added Column | PostgreSQL Type | Nullability | Default | Constraint Strategy | Stage 4 Governance & Runtime Behaviour |
|---|---|---|---|---|---|---|
| `facilityflow.account_configurations` (`2A-T02`) | `require_region_code_on_site_activation` | `BOOLEAN` | `NOT NULL` | `false` | Standard `BOOLEAN NOT NULL DEFAULT false` | When `false` (default), `sites.region_code` (`2B-T03`) remains optional during Site activation (`draft` → `active`). When `true`, Stage 4 `BEFORE INSERT OR UPDATE` activation trigger on `sites` requires non-blank `region_code` on activation and blocks clearing `region_code` while `status = 'active'` (never via an invalid cross-table `CHECK` constraint). |
| `facilityflow.account_configurations` (`2A-T02`) | `max_handover_overlap_days` | `SMALLINT` | `NOT NULL` | `30` | `CHECK (max_handover_overlap_days BETWEEN 1 AND 365)` | Caps the inclusive calendar-day duration `((overlap_end_on - overlap_start_on) + 1)` of any single temporary handover overlap exception in `occupancy_overlap_exceptions` (`2B-T18`), enforced via Stage 4 database trigger reading `account_configurations.max_handover_overlap_days`. |

### 4.2 Preservation of All Seven Mandatory Temporary Handover Overlap Governance Rules

Incorporating `max_handover_overlap_days` preserves **100%** of the Seven-Part Architecture and Package 2B temporary handover overlap rules across `occupancy_arrangements` (`2B-T15`), `occupancy_premises_links` (`2B-T16`), and `occupancy_overlap_exceptions` (`2B-T18`):

| # | Mandatory Handover Overlap Requirement | Enforcement Mechanism Preserved in Consolidated Schema |
|---:|---|---|
| 1 | **Default Exclusive Peer Overlap Rejection** | Active peer occupancies on the same `location_node_id` cannot overlap by default (`occupancy_premises_links` + Stage 4 overlap guard; no status bypass). |
| 2 | **Documented Business Reason** | `occupancy_overlap_exceptions.business_reason` (`TEXT NOT NULL` with non-blank `CHECK`). |
| 3 | **Formal Approval Gate** | Approval workflow fields (`approval_status`, `approved_by_membership_id`, `approved_at`, approval audit trail) required before an overlap exception permits concurrent premises occupancy. |
| 4 | **Defined Bounded Dates (No Indefinite Overlap)** | `overlap_start_on DATE NOT NULL`, `overlap_end_on DATE NOT NULL`, `CHECK (overlap_end_on >= overlap_start_on)`, plus Stage 4 trigger enforcing `((overlap_end_on - overlap_start_on) + 1) <= account_configurations.max_handover_overlap_days` (`1..365`, default `30`). Indefinite or open-ended overlap is structurally impossible. |
| 5 | **Explicit Responsible Parties** | Outgoing & incoming `occupancy_arrangement_id` plus designated handover responsible contacts/memberships (`outgoing_occupancy_id`, `incoming_occupancy_id`, responsible party columns) required on every exception record. |
| 6 | **Immutable Post-Approval History** | Stage 4 trigger blocks post-approval mutation of approved dates, reason, parties, or approver metadata on `occupancy_overlap_exceptions`, preserving an immutable historical compliance record. |
| 7 | **Extensions Require New Formally Approved Exceptions** | Because approved exceptions cannot be silently extended in place, any handover overrun requires a **new** follow-on `occupancy_overlap_exceptions` record linked to the prior exception and subject to fresh formal approval and `max_handover_overlap_days` enforcement. |

---

## 5. Referential Integrity, Deletion Policy & Graph Acyclicity Assessment

### 5.1 Consolidated 177-Table Foreign-Key Reconciliation (Final Post-Resolution Totals)

| Package | Distinct PostgreSQL FKs | Single-Column FKs | Composite 2-Column FKs | Composite 3-Column FKs | Total FK Column Positions | Self-Referencing FKs | Logical-Only `NO DB FK` Columns | Deletion Policy |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| **2A** *(37 tables · +6 `MC-03`)* | **243** | 159 | 84 | 0 | **327** | 6 | 5 | 100% `ON DELETE RESTRICT` |
| **2B** *(20 tables · +2 `MC-03`)* | **181** | 80 | 80 | 21 | **303** | 4 | 2 | 100% `ON DELETE RESTRICT` |
| **2C** *(54 tables · +14 `MC-03`)* | **493** | 247 | 218 | 28 | **767** | 8 | 29 | 100% `ON DELETE RESTRICT` |
| **2D** *(65 tables · -6 `FED-01`, +20 `MC-03`)* | **553** | 291 | 238 | 24 | **839** | 8 | 10 *(4+6)* | 100% `ON DELETE RESTRICT` |
| **2E** *(1 table `iso_currencies` · +3 actor FKs)* | **3** | 3 | 0 | 0 | **3** | 0 | 0 | 100% `ON DELETE RESTRICT` |
| **Consolidated Final Total (177 Tables)** | **1,473** | **780** | **620** | **73** | **2,239** | **26** | **46** | **1,473 / 1,473 `RESTRICT`** |

> **Arithmetic Verification Check:** `780 × 1 + 620 × 2 + 73 × 3 = 780 + 1,240 + 219 = 2,239` FK column positions (`1,434 - 6 [FED-01] + 45 [MC-03] = 1,473` distinct PostgreSQL FK constraints; `2,203 - 9 [FED-01] + 45 [MC-03] = 2,239` positions).
>
> **Reconciliation with Package-Level Historical Tallies (`DOC-01` — Acknowledged):**
> - **Package 2A** §7.1 originally cited `242` FK column references by bundling its **5** `Logical UUID (NO DB FK)` columns with its **237** locked PostgreSQL FKs (`237 + 5 = 242`; +`6` `MC-03` currency FKs = `243` effective).
> - **Package 2B** §3.2/§7.1 originally cited `174` FKs because its automated summary omitted the **5** `location_*_profiles.location_node_id` composite FKs (`2B-T07`–`T11`) whose column-table cells lacked an arrow token (`174 + 5 = 179` locked; +`2` `MC-03` currency FKs = `181` effective).
> - **Package 2C** (`479` locked + `14` `MC-03` = `493` effective) and **Package 2D** (`539` locked - `6` `FED-01` + `20` `MC-03` = `553` effective) reconcile 100% identically.

### 5.2 Deletion Policy & Polymorphic Reference Governance

- **100% `ON DELETE RESTRICT`:** All **1,473** PostgreSQL foreign keys across all **177** tables specify `ON DELETE RESTRICT` (`0` `ON DELETE CASCADE`, `0` `ON DELETE SET NULL`), eliminating accidental cascade data loss and enforcing controlled soft-archive (`status = 'archived'` + `archived_at` + `legal_hold` guards).
- **26 Self-Referencing Hierarchies:** All 26 self-FKs (including `location_nodes`, `occupancy_arrangements`, `organisations`, `business_units`, `departments`, `assets`, `asset_categories`, `work_orders`, `projects`, `project_tasks`, `documents`, `comments`, etc.) include `CHECK (parent_id <> id)` guards plus Stage 4 cycle-prevention triggers.
- **9 Governed Polymorphic Tables:** Polymorphic `(entity_type, entity_id)` relationships exist strictly in **9** intentionally cross-cutting tables (`2C-T08 notifications`, `2D-T07 corrective_actions`, `2D-T45 audit_logs`, `2D-T47 legal_holds`, `2D-T49 workflow_runs`, `2D-T53 approval_decisions`, `2D-T57 custom_field_values`, `2D-T64 document_links`, `2D-T65 comments`). Every one constrains `entity_type` via an explicit `CHECK` whitelist and specifies Stage 4 target-existence & same-account verification triggers.

### 5.3 Combined 177-Table Acyclicity & Approved Stage 4 Two-Phase DDL Strategy (`DAG-01` — Approved as a Design Rule)

Programmatic Tarjan Strongly Connected Component (SCC) analysis across the entire merged **177-table** FK graph (including `2E-T01 iso_currencies`, which depends solely on root `2A-T07 user_identities` and introduces **0** cycles) proves:

1. **`NOT NULL` Foreign-Key Subgraph: `0` Cycles (100% Acyclic DAG).** Every mandatory (`NOT NULL`) FK chain across all 177 tables forms a strict Directed Acyclic Graph. Zero circular `INSERT` deadlocks exist at runtime.
2. **Full Foreign-Key Graph (Including Nullable Edges): `3` Strongly Connected Components (12 Elementary Nullable Mutual-Reference Cycles across 13 Tables):**
   - **SCC-1 (`8` tables across `2A`, `2B`, `2D`):** `account_memberships [2A-T09]`, `organisations [2A-T11]`, `business_units [2A-T21]`, `departments [2A-T22]`, `cost_centres [2A-T23]`, `sites [2B-T03]`, `retention_policies [2D-T46]`, `document_sets [2D-T62]`:
     - `account_memberships.business_unit_id → business_units`, `account_memberships.linked_organisation_id → organisations`, `account_memberships.default_site_id → sites`
     - `business_units.head_membership_id → account_memberships`, `business_units.default_cost_centre_id → cost_centres`
     - `cost_centres.finance_owner_membership_id → account_memberships`, `cost_centres.business_unit_id → business_units`, `cost_centres.department_id → departments`
     - `departments.department_head_membership_id → account_memberships`, `departments.business_unit_id → business_units`, `departments.cost_centre_id → cost_centres`
     - `organisations.data_owner_user_id / locked_by_user_id → account_memberships`, `organisations.business_unit_id → business_units`
     - `sites.site_manager_membership_id / fm_lead_membership_id / data_owner_user_id / locked_by_user_id → account_memberships`, `sites.business_unit_id → business_units`, `sites.cost_centre_id → cost_centres`, `sites.data_authority_organisation_id → organisations`, `sites.site_document_set_id → document_sets`
     - `document_sets.owner_membership_id → account_memberships`, `document_sets.retention_policy_id → retention_policies`
     - `retention_policies.owner_membership_id → account_memberships`
   - **SCC-2 (`2` tables across `2A ↔ 2C`):** `contracts [2A-T29]` (`sla_policy_id`, nullable) ↔ `sla_policies [2C-T30]` (`contract_id`, nullable).
   - **SCC-3 (`3` tables across `2C ↔ 2D`):** `assets [2C-T19]` (`default_job_plan_id`, nullable) → `job_plans [2C-T46]` (`default_risk_assessment_id`, nullable) → `risk_assessments [2D-T29]` (`asset_id`, nullable) → `assets [2C-T19]`.
3. **Approved Stage 4 Two-Phase DDL Creation Order (`DAG-01`):** All approved nullable relationships and their intended nullability are strictly preserved (zero edges removed). Stage 4 DDL migrations must execute in two deterministic phases:
   - **Phase 1 — Table & Non-Circular Core DDL Creation:**
     1. *Tier 0 (Platform-Global Roots):* `user_identities [2A-T07]` → `user_external_identities [2A-T08]`, `platform_permissions [2A-T04]`, **`iso_currencies [2E-T01]`**.
     2. *Tier 1 (Account Root & Control Plane):* `accounts [2A-T01]` → `account_configurations [2A-T02]` (referencing `iso_currencies`), `account_environment_assignments [2A-T03]`.
     3. *Tier 2 (Remaining 170 Tables in Topological `NOT NULL` Order):* Create all remaining tables across `2A`, `2B`, `2C`, and `2D` with PKs, `UNIQUE` constraints, `CHECK` constraints, and strictly non-circular backward `NOT NULL` FKs (ensuring `sites [2B-T03]` precedes `vendor_approved_sites [2A-T14]` and `documents [2D-T60]` precedes `floor_plans [2B-T13]`, or deferring those 2 FKs to Phase 2). Create all 13 SCC tables without their nullable cycle FKs in Phase 1.
   - **Phase 2 — Deferred Forward & Mutual Nullable FK Attachment:**
     - Execute `ALTER TABLE ... ADD CONSTRAINT fk_... FOREIGN KEY (...) REFERENCES ... ON DELETE RESTRICT` for all **47** cross-package forward FKs (Section 2.2) and all **23** nullable intra-/cross-package mutual-reference FKs spanning SCC-1, SCC-2, and SCC-3 (plus any deferred `iso_currencies` FKs if applied uniformly in Phase 2).
   - *(Note: Clarifies Package 2D §3.4's "0 combined cross-package cycles" statement as `0 NOT NULL cycles`, with 3 nullable SCCs governed by this Two-Phase DDL rule.)*

---

## 6. Optional-Module Dependency Assessment

### 6.1 Independent Toggleability Proof (`BRM` & `Contract Management`)

Both optional commercial modules are controlled independently per account via `account_configurations.business_relationships_enabled` (`DEFAULT false`) and `account_configurations.contract_management_enabled` (`DEFAULT false`) (`2A-T02`). Programmatic audit of every FK targeting all 7 optional-module tables proves **0 mandatory (`NOT NULL`) incoming FKs from Core tables**:

| Optional Module | Owned Tables | External Incoming FKs from Outside Module | Nullable Count | Mandatory (`NOT NULL`) Count | Verification Verdict |
|---|---|---:|---:|---:|---|
| **Business Relationship Management (BRM)** | `2A-T27 business_relationships`, `2A-T28 business_relationship_scopes` | **2** (`2A-T29 contracts.business_relationship_id`, `2B-T02 property_portfolios.business_relationship_id`) | **2 / 2** | **0** | **VERIFIED — PASS** |
| **Contract Management (CM)** | `2A-T29 contracts`, `2A-T30 contract_parties`, `2A-T31 contract_services`, `2A-T32 contract_milestones`, `2A-T33 contract_rate_cards` | **17** (`2A-T17`, `2A-T35`, `2A-T36`, `2B-T05`, `2B-T15`, `2C-T19`, `2C-T23`, `2C-T30`, `2C-T33`, `2C-T36`, `2C-T41`, `2C-T48`, `2C-T54`, `2D-T15`, `2D-T19`, `2D-T23`, `2D-T25`) | **17 / 17** | **0** | **VERIFIED — PASS** |

### 6.2 Operational Continuity Proofs Across All Toggle Combinations

1. **Core Occupancy Continuity When Contract Management Is Disabled (`CM = false`):**
   - `occupancy_arrangements` (`2B-T15`) models tenants/occupiers, lease/licence/internal-allocation dates, premises links (`2B-T16`), sublease hierarchies, termination reviews (`2B-T17`), handover overlaps (`2B-T18`), occupants (`2B-T19`), and space assignments (`2B-T20`) natively as **Core** tables. Its `contract_id` column is nullable (`NULL` when CM is disabled).
2. **Contract Management Independence When BRM Is Disabled (`BRM = false, CM = true`):**
   - `contracts` (`2A-T29`) links directly to `organisations` via `contract_parties` (`2A-T30`) and keeps `business_relationship_id` nullable (`NULL` when BRM is disabled).
3. **Corporate XOR Individual Occupier Support:**
   - `occupancy_arrangements` (`2B-T15`) enforces a strict XOR `CHECK` between `occupier_organisation_id` (`2A-T11`) and `occupier_contact_id` (`2A-T19`), supporting both corporate tenants and individual residential/personal occupiers cleanly without fake placeholder organisations.
4. **Vendors & Contractors as Multi-Role Organisations:**
   - Vendors, contractors, and FM providers exist in canonical `organisations` (`2A-T11`) with role rows in `organisation_roles` (`2A-T12`) and optional `0..1` `vendor_profiles` (`2A-T13`), remaining 100% operational for work orders, procurement, utility tariffs, permits, and inspections regardless of whether BRM or CM is enabled.

---

## 7. Data Types, Lookup/Taxonomy, Lifecycle & Financial Precision Audit

### 7.1 Configurable Hybrid Lookup Catalogues (`53` Non-Overlapping Domains)

All extensible business dropdowns are consolidated into **3** `Hybrid` lookup tables (`account_id IS NULL` for platform defaults, `account_id NOT NULL` for account extensions) with **0 domain-name overlap**:

| Lookup Table | Package | Domain Count | Governed `lookup_domain` Values (Verified Disjoint) |
|---|---|---:|---|
| `property_location_lookups` | `2B-T01` | **11** | `portfolio_classification`, `site_subtype`, `building_class`, `zone_type`, `space_type`, `space_subtype`, `room_type`, `purpose_code`, `occupancy_purpose`, `accessibility_feature`, `area_basis` |
| `operational_core_lookups` | `2C-T01` | **22** | `work_class`, `trade_code`, `skill_code`, `problem_code`, `cause_code`, `remedy_code`, `failure_mode_code`, `service_category`, `service_subcategory`, `reservation_purpose`, `reservation_service_code`, `cancellation_reason`, `asset_condition_grade`, `cost_code`, `meter_type`, `commodity_code`, `reading_unit`, `triage_rejection_reason`, `replacement_strategy`, `disposal_method`, `depreciation_method`, `sla_pause_reason` |
| `enterprise_module_lookups` | `2D-T01` | **20** | `inspection_category`, `compliance_category`, `inventory_category`, `inventory_uom`, `inventory_reason_code`, `invoice_variance_reason`, `visitor_type`, `project_type`, `funding_source`, `procurement_strategy`, `milestone_gate_type`, `project_cost_category`, `hazard_category`, `hazard_code`, `permit_type`, `emergency_type`, `incident_type`, `document_type`, `document_relationship`, `knowledge_category` |
| **Consolidated Total** | `2B–2D` | **53** | **53 unique domains · `0` overlaps · `100%` Hybrid soft-archive governed** |

### 7.2 Lifecycle Class & Append-Only Ledger Purity

- **Controlled Master (`95` tables):** Standard audit columns, optimistic locking (`version`), controlled `status` + `archived_at` / `archived_by`, `legal_hold` where governed (includes `2E-T01 iso_currencies`).
- **Mutable Business (`67` tables):** Operational child/transaction/execution-log tables (`report_export_runs`, `workflow_runs`, `integration_runs`, `data_import_jobs`, etc.) legitimately tracking state transitions without claiming immutability.
- **Append-Only Ledgers (`15` tables — `15 / 15` Pure):** Programmatic inspection confirms **`0`** forbidden mutable columns (`updated_at`, `updated_by`, `archived_at`, `archived_by`, `version`) on all 15 append-only tables:
  - `2B` (1): `location_history` (`T12`)
  - `2C` (7): `reservation_checkin_events` (`T13`), `asset_status_history` (`T20`), `asset_location_history` (`T21`), `meter_readings` (`T29`), `service_request_status_history` (`T34`), `work_order_status_history` (`T44`), `work_order_sla_events` (`T45`)
  - `2D` (7): `inventory_transactions` (`T12`), `visitor_events` (`T22`), `energy_interval_readings` (`T40`), `audit_logs` (`T45`), `workflow_run_events` (`T50`), `approval_decisions` (`T53`), `document_versions` (`T61`)
- **Retention Policy Code Harmonization (`GOV-01` — Approved and Incorporated):** All **27** tables carrying `retention_policy_code` are now harmonized to **`VARCHAR(60)`** in the consolidated Stage 4 baseline (widening the **17** `VARCHAR(50)` columns in `2A-T09`, `2A-T11`, `2A-T29`, `2B-T02`, `2B-T03`, `2B-T06`, `2D-T02`, `2D-T05`, `2D-T08`, `2D-T09`, `2D-T15`, `2D-T21`, `2D-T23`, `2D-T29`, `2D-T31`, `2D-T34`, `2D-T39` to match the **10** existing `VARCHAR(60)` columns and `2D-T46 retention_policies.policy_code VARCHAR(60)` without renaming any column).

### 7.3 Financial & Multi-Currency Precision Consistency (All `MC-01..MC-04` Decisions Incorporated)

| Financial / Currency Dimension | Final Consolidated State Across 2A–2E (177 Tables) | Final Status |
|---|---|---|
| **Hardcoded `'USD'` Currency Defaults (`MC-01`)** | **0 hardcoded defaults** across all **42** ISO 4217 currency columns (`2A-T02 account_configurations.default_currency` `DEFAULT 'USD'` removed under approved **`MC-01`**; currency must be explicitly supplied or derived from authorised account/business configuration). | **VERIFIED — PASS (`MC-01` Approved & Incorporated)** |
| **Central ISO 4217 Currency Register (`MC-03`)** | New `Platform-Global` table **`2E-T01 facilityflow.iso_currencies`** (15 columns, 3 actor FKs) introduced as Table #177; all **42** `CHAR(3)` currency columns across `2A` (6), `2B` (2), `2C` (14), and `2D` (20) enforce `FK → iso_currencies(currency_code) ON DELETE RESTRICT` alongside regex `^[A-Z]{3}$`. Supports transaction-eligible ISO 4217 currency and fund codes with defined numeric minor-unit precision of **0, 2, 3, and 4 decimals** (e.g., `JPY` [`0`], `USD` [`2`], `KWD` [`3`], `CLF` / `UYW` [`4`]); codes with `N.A.` minor units are excluded from ordinary transaction-currency seeding (see §7.4 Seed-Data Policy). | **VERIFIED — PASS (`MC-03` Approved & Incorporated)** |
| **Monetary Precision Convention (`MC-02 Option A`)** | General monetary standard remains **`NUMERIC(20,6)`** across 100% of `2C` and `2D` monetary columns and all new monetary columns. Under approved **`MC-02 Option A`**, the **10** legacy `2A`/`2B` monetary columns upgrade strictly without range reduction: **8** `NUMERIC(18,2)` columns → **`NUMERIC(22,6)`** (preserving 16 integer digits + 6 decimals) and **2** `NUMERIC(18,4)` columns → **`NUMERIC(20,6)`** (preserving 14 integer digits + 6 decimals). | **VERIFIED — PASS (`MC-02 Option A` Approved & Incorporated)** |
| **FX Exchange-Rate Columns & Central FX Table (`MC-04`)** | All **9 / 9** transaction-level FX snapshot columns across `2C` (4) and `2D` (5) remain strictly typed **`NUMERIC(18,8)`** with positive `CHECK (> 0)`. Central `currency_exchange_rates` table is formally **Deferred (`MC-04`)** — not included in current Stage 2 baseline. | **VERIFIED — PASS (`MC-04` Explicitly Deferred)** |
| **ISO Minor-Unit Rounding & Aggregation Guard** | Every multi-currency transaction persists explicit transaction currency, reporting/base currency, and FX snapshot. Application/reporting layers round monetary display/settlement amounts using `iso_currencies.minor_unit_decimals` (**0, 2, 3, or 4 decimals**, matching ISO 4217 Maintenance Agency [SIX] published numeric minor units including four-decimal fund codes `CLF` and `UYW`) and strictly prohibit aggregating unlike currencies without explicit FX conversion. | **VERIFIED — PASS (Design Governance)** |

---

### 7.4 Authoritative Blueprint: Table `2E-T01` — `facilityflow.iso_currencies` (`MC-03` — Approved New Table #177)

- **Disposition & Source:** `Introduce New` (Approved under Package 2E Change-Control Decision **`MC-03`**; sole authoritative ISO 4217 currency reference register across FacilityFlow; zero duplicate currency registers).
- **Business Purpose:** Centrally maintained ISO 4217 reference register for transaction-eligible currency and fund codes with defined numeric minor-unit precision, supplying canonical alphabetic/numeric codes, official English names, display symbols, and minor-unit decimal precision (`0` for `JPY`/`KRW`/`VND`, `2` for `USD`/`GBP`/`EUR`, `3` for `KWD`/`BHD`/`OMR`/`JOD`, and `4` for ISO 4217 Maintenance Agency [SIX] four-minor-unit codes such as `CLF` — *Unidad de Fomento* and `UYW` — *Unidad Previsional*) for all 42 `CHAR(3)` currency columns across Packages 2A–2D.
- **Module & Domain:** Platform Reference — Financial & Multi-Currency Core | **Target Milestone:** M1 / Stage 4 Core Seed
- **Primary Scope Classification:** `Platform-Global` | **Scope Variant:** `None` *(no `account_id`; identical deterministic seed across Shared Cloud SaaS, Dedicated Cloud, and Customer On-Premise deployments)*
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None (Core)`

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_iso_currencies`) | Surrogate UUID primary key (preserves 177/177 universal UUID PK standard). |
| `currency_code` | `CHAR(3)` | `NOT NULL` | — | `UQ` (`uq_iso_currencies_code`); `CHECK (currency_code ~ '^[A-Z]{3}$')` | Canonical ISO 4217 alphabetic code for transaction-eligible currency/fund codes (`USD`, `GBP`, `EUR`, `JPY`, `KWD`, `CLF`, `UYW`, etc.); FK target for all 42 `CHAR(3)` currency columns. |
| `numeric_code` | `CHAR(3)` | `NOT NULL` | — | `UQ` (`uq_iso_currencies_numeric_code`); `CHECK (numeric_code ~ '^[0-9]{3}$')` | Canonical ISO 4217 3-digit numeric code (`840`, `826`, `978`, `392`, `414`, `990`, `927`, etc.). |
| `currency_name` | `VARCHAR(100)` | `NOT NULL` | — | `CHECK (length(trim(currency_name)) > 0)` | Official ISO 4217 English currency/fund name (e.g., `Japanese Yen`, `US Dollar`, `Kuwaiti Dinar`, `Unidad de Fomento`, `Unidad Previsional`). |
| `symbol` | `VARCHAR(10)` | `NULL` | `NULL` | — | Optional display currency symbol (e.g., `¥`, `$`, `£`, `€`, `KD`, `UF`). |
| `minor_unit_decimals` | `SMALLINT` | `NOT NULL` | — | `CHECK (minor_unit_decimals BETWEEN 0 AND 4)` | Authoritative ISO 4217 Maintenance Agency (SIX) numeric minor-unit decimal count: `0` (e.g., `JPY`), `2` (e.g., `USD`), `3` (e.g., `KWD`), or `4` (e.g., `CLF` — *Unidad de Fomento*, `UYW` — *Unidad Previsional*). |
| `is_active` | `BOOLEAN` | `NOT NULL` | `true` | — | Controls eligibility for newly created transactions/configs; deprecated currencies set `false` while preserving historical FK integrity. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'active'` | `CHECK (status IN ('active','deprecated','archived'))` | Controlled reference lifecycle status. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | `CHECK ((status = 'archived') = (archived_at IS NOT NULL))` | Controlled soft-archive timestamp (never hard-deleted). |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` (`ON DELETE RESTRICT`) | Platform admin archiving record. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Record creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` (`ON DELETE RESTRICT`) | Platform seeding/creating actor (`NULL` for deterministic system migration seed). |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Last update timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` (`ON DELETE RESTRICT`) | Platform admin updating record. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency counter. |

- **Keys, Constraints & Indexes (`2E-T01`):**
  - `PK`: `pk_iso_currencies (id)`.
  - `UQ`: `uq_iso_currencies_code (currency_code)`, `uq_iso_currencies_numeric_code (numeric_code)`.
  - `FKs` (**3** single-column FKs, `3` positions, `ON DELETE RESTRICT`): `created_by`, `updated_by`, `archived_by` → `user_identities(id)` `[2A]`.
  - `Performance Indexes`: `ix_iso_currencies_active` on `(is_active, currency_code) WHERE status = 'active'`.
- **Currency-Register Seed-Data Policy (`2E-T01 iso_currencies`):**
  - **Eligible Seed Scope:** `iso_currencies` seeds **transaction-eligible ISO 4217 currency and fund codes** published by the ISO 4217 Maintenance Agency (SIX) that have a defined numeric minor-unit precision of **`0`, `2`, `3`, or `4`** decimal places (e.g., `JPY` [`0`], `USD` [`2`], `KWD` [`3`], `CLF` — *Unidad de Fomento* [`4`], `UYW` — *Unidad Previsional* [`4`]).
  - **Exclusion of `N.A.` Minor-Unit Codes:** ISO 4217 entries whose minor unit is **not applicable (`N.A.`)** — such as precious-metal, supranational unit-of-account, bond-market, testing, or no-currency codes (`XAU`, `XAG`, `XDR`, `XTS`, `XXX`, etc.) — **must not** be seeded or treated as ordinary transaction currencies. Accordingly, this register deliberately scopes to transaction-eligible codes with defined numeric minor units and does **not** claim unrestricted coverage of non-transactional or `N.A.` ISO 4217 entries.
  - **Constraint & Precision Preservation:** Preserves `minor_unit_decimals SMALLINT NOT NULL CHECK (minor_unit_decimals BETWEEN 0 AND 4)` and all approved monetary precision rules (`NUMERIC(20,6)` general standard; `MC-02 Option A` `8 × NUMERIC(22,6)` + `2 × NUMERIC(20,6)`; `NUMERIC(18,8)` FX rates) with zero additional columns or tables introduced.
- **Complete 42-Column Currency FK Wiring Register (`2A–2D → 2E-T01 iso_currencies(currency_code) ON DELETE RESTRICT`):**
  - **Package 2A (6 FKs across 6 tables):** `2A-T02 account_configurations.default_currency` (`NOT NULL`, zero default per `MC-01`), `2A-T16 supplier_insurance_records.currency` (`NOT NULL`), `2A-T23 cost_centres.currency` (`NOT NULL`), `2A-T29 contracts.currency` (`NULL`), `2A-T32 contract_milestones.currency` (`NULL`), `2A-T33 contract_rate_cards.currency` (`NOT NULL`).
  - **Package 2B (2 FKs across 2 tables):** `2B-T02 property_portfolios.default_currency_code` (`NULL`), `2B-T03 sites.currency_code` (`NOT NULL`).
  - **Package 2C (14 FKs across 11 tables):** `2C-T10 reservations.currency_code` (`NULL`), `2C-T12 reservation_services.currency_code` (`NULL`), `2C-T14 move_requests.currency_code` (`NULL`), `2C-T23 asset_warranty_records.claim_currency` (`NULL`), `2C-T24 asset_financial_records.currency_code` (`NOT NULL`) & `base_currency_code` (`NOT NULL`), `2C-T27 asset_insurance_records.currency_code` (`NULL`), `2C-T36 work_orders.currency_code` (`NOT NULL`), `2C-T39 work_order_labor.currency_code` (`NULL`), `2C-T40 work_order_materials.currency_code` (`NULL`), `2C-T41 work_order_cost_lines.currency_code` (`NOT NULL`) & `reporting_currency_code` (`NOT NULL`), `2C-T54 fm_commercial_execution_extensions.currency_code` (`NOT NULL`) & `client_revenue_currency_code` (`NULL`). *(Note: `2C-T04 metric_definitions.currency_policy` is `VARCHAR(40)` policy metadata, not a currency code, and is correctly excluded.)*
  - **Package 2D (20 FKs across 15 tables):** `2D-T09 inventory_items.currency_code` (`NOT NULL`), `2D-T11 inventory_balances.currency_code` (`NOT NULL`), `2D-T12 inventory_transactions.currency_code` (`NOT NULL`) & `reporting_currency_code` (`NULL`), `2D-T13 purchase_requisitions.currency_code` (`NOT NULL`), `2D-T14 requisition_lines.currency_code` (`NOT NULL`), `2D-T15 purchase_orders.currency_code` (`NOT NULL`) & `reporting_currency_code` (`NULL`), `2D-T16 purchase_order_lines.currency_code` (`NOT NULL`), `2D-T19 supplier_invoices.currency_code` (`NOT NULL`) & `reporting_currency_code` (`NULL`), `2D-T20 supplier_invoice_lines.currency_code` (`NOT NULL`), `2D-T23 projects.currency_code` (`NOT NULL`), `2D-T26 project_budget_lines.currency_code` (`NOT NULL`) & `reporting_currency_code` (`NOT NULL`), `2D-T28 project_change_requests.currency_code` (`NOT NULL`), `2D-T37 utility_tariffs.currency_code` (`NOT NULL`), `2D-T39 utility_bills.currency_code` (`NOT NULL`) & `reporting_currency_code` (`NOT NULL`), `2D-T51 approval_policies.currency_code` (`NULL`).

---

## 8. Deployment Architecture Compatibility Assessment (Stage 0 Parity)

| Stage 0 Deployment Requirement | Consolidated 177-Table Compatibility Assessment | Status |
|---|---|---|
| **Shared Cloud SaaS (Initial Target Deployment)** | Single `facilityflow` schema with mandatory `account_id` on all 166 `Account-Scoped` + 5 `Account-Owned Extension` tables, composite `(account_id, id)` FKs, `4` `Platform-Global` tables (incl. `iso_currencies`), and Stage 3 RLS session context (`app.current_account_id`). | **VERIFIED — PASS** |
| **Dedicated Cloud (Single-Account DB)** | Identical 177-table schema, identical codebase, and identical `account_id` + RLS enforcement (zero code forks, zero schema stripping). Control-plane `2A-T03 account_environment_assignments` routes dedicated accounts cleanly. | **VERIFIED — PASS** |
| **Customer On-Premise (Disconnected / Self-Hosted)** | Identical 177-table schema, deterministic `iso_currencies` seed, and RLS parity. `account_configurations.cross_account_federation_enabled` defaults to `false`; all federation tables (`2A-T18`, `2A-T34`–`T37`, `2C-T54`) remain inert with zero external network calls or cloud dependencies. | **VERIFIED — PASS** |
| **Cross-Database Federation (Shared ↔ Dedicated Cloud)** | All **46** cross-account / cross-database reference columns across `2A` (5), `2B` (2), `2C` (29), and `2D` (10 — including the 6 FKs converted to logical UUIDs on `2D-T45 audit_logs`, `2D-T49 workflow_runs`, and `2D-T65 comments` under approved **`FED-01`**) avoid cross-DB physical FKs cleanly while preserving fail-closed grant verification. | **VERIFIED — PASS (`FED-01` Incorporated)** |
| **Shared Cloud ↔ Dedicated Cloud Logical Migration** | Every account's business data is cleanly extractable by `account_id` slice (plus referenced `Platform-Global` identity/permission/`iso_currencies` rows and `account_id IS NULL` Hybrid templates); `2A-T03 account_environment_assignments` tracks topology state. | **VERIFIED — PASS** |
| **Pure PostgreSQL Core + Optional PostGIS** | Core location coordinates, floor-plan JSONB polygons (`2B-T13`/`T14`), and all 177 tables operate on pure PostgreSQL 15+ without requiring PostGIS; optional PostGIS spatial columns/indexes remain additive in Stage 4. | **VERIFIED — PASS** |

---

## 9. Stage 1 Business Data Model & Seven-Part Architecture Alignment Matrix

| Stage 1 Domain / Locked Decision | Consolidated Schema Realisation (`2A–2E`) | Alignment Status |
|---|---|---|
| **Domain A — Platform, Account, Identity, RBAC & Global Reference** | `2A-T01`–`T10`, `2A-T21`–`T26`, **`2E-T01 iso_currencies`** (Account root, config + §4 additions, control plane, global identities, Hybrid roles, central ISO 4217 currency register) | **VERIFIED — PASS** |
| **Domain B — Organisations, Roles, Contacts & Vendors** | `2A-T11`–`T20` (Canonical multi-role `organisations`, `organisation_roles`, `0..1` `vendor_profiles`, `contacts`) | **VERIFIED — PASS** |
| **Domain C — Portfolios, Sites & Property Governance** | `2B-T01`–`T05`, `2A-T02` §4 (`property_portfolios`, `sites`, M:N memberships, `property_role_assignments`) | **VERIFIED — PASS** |
| **Domain D — 5-Level Locations, Spatial & Floor Plans** | `2B-T06`–`T14` (`location_nodes`, 5 profile tables, append-only `location_history`, `floor_plans`, `spatial_map_features`) | **VERIFIED — PASS** |
| **Domain E — Occupancy, Subleasing, Workplace & Moves** | `2B-T15`–`T20`, `2C-T09`–`T17`, `2D-T21`–`T22` (Arrangements, subleases, termination reviews, bounded handover overlaps, reservations, moves, visitors) | **VERIFIED — PASS** |
| **Domain F — Assets, Maintenance, PPM & Service Desk** | `2C-T18`–`T53` (Assets, specs, financial/warranty/reliability, meters, SLAs, service catalogue/requests, work orders, job plans, PM plans/routes) | **VERIFIED — PASS** |
| **Domain G — Inspections, Compliance, Safety & Risk** | `2D-T02`–`T08`, `2D-T29`–`T36` (Hybrid inspection templates, schedules, corrective actions, obligations, risk assessments, permits-to-work, incidents) | **VERIFIED — PASS** |
| **Domain H — Inventory, Procurement, Projects & Energy** | `2D-T09`–`T20`, `2D-T23`–`T28`, `2D-T37`–`T41` (Storerooms, append-only stock ledger, PR/PO/GRN/Invoices, capital projects, tariffs, Hybrid emissions, utility bills, interval readings) | **VERIFIED — PASS** |
| **Domain I — Optional BRM, Optional CM, Governance & Docs** | `2A-T27`–`T33`, `2C-T01`–`T08`, `2D-T42`–`T65` (Toggleable BRM & CM, dashboards, reports, append-only `audit_logs`, retention/legal holds, workflows, approvals, documents/sets/links, comments) | **VERIFIED — PASS** |
| **Domain J — Cross-Account Collaboration & Audit** | `2A-T18`, `2A-T34`–`T37`, `2C-T54`, plus `2D-T45 audit_logs` *(logical-only cross-account attribution per `FED-01`; Cross-Account Access Audit consolidation acknowledged under `EXC-2E-06`)* | **VERIFIED — PASS (`FED-01` Incorporated)** |

---

## 10. Structured 16-Point Final Stage 2 Integration Validation Matrix

> **Audit Integrity Rule:** Every criterion is strictly classified as **`VERIFIED — PASS`**, **`VERIFIED — PASS WITH EXCEPTIONS`**, or **`NOT VERIFIED (Deferred to Stages 3–4)`**. All 14 design-level Stage 2 criteria now pass following incorporation of the formal Package 2E exception decisions; Criteria 15 and 16 remain honestly deferred to Stages 3 and 4.

| # | Validation Criterion | Final Status | Verified Evidence & Incorporated Decision Reference |
|---:|---|---|---|
| **1** | **Complete 177-Table Inventory & Zero Duplicate Names** | **`VERIFIED — PASS`** | Exact `37 [2A] + 20 [2B] + 54 [2C] + 65 [2D] + 1 [2E iso_currencies] = 177` unique tables (**4,670** columns); `0` duplicates; `132 / 132` starter tables reconciled. |
| **2** | **Five Primary Scope Classifications + Hybrid Variant Compliance** | **`VERIFIED — PASS`** | `1` Account-Root + `166` Account-Scoped (`148` pure + `18` Hybrid) + `5` Account-Owned Extension + `4` Platform-Global (+`iso_currencies`) + `1` Control-Plane = `177 / 177`; `100%` `account_id` nullability compliance. |
| **3** | **Zero `tenant_id` Terminology Leakage** | **`VERIFIED — PASS`** | Programmatic check across all **4,670** columns confirms `0` `tenant_id` columns; universal `account_id` convention enforced. |
| **4** | **Primary Keys & Composite `UQ (account_id, id)` Completeness** | **`VERIFIED — PASS`** | `177 / 177` tables use `id UUID DEFAULT gen_random_uuid()` PK (`2E-T01` adds `UQ (currency_code)` & `UQ (numeric_code)`); `0` non-Hybrid `Account-Scoped` or `Account-Owned Extension` tables missing `UQ (account_id, id)`. |
| **5** | **Cross-Package Foreign-Key Target & Forward-FK Resolution** | **`VERIFIED — PASS`** | All **1,473** PostgreSQL FKs (**1,026** cross-package, **2,239** positions), all **47 / 47** upstream forward FKs, and all **42 / 42** `iso_currencies(currency_code)` FKs resolve cleanly (`0` missing targets or UQs). |
| **6** | **Deletion Policy Consistency (`ON DELETE RESTRICT`)** | **`VERIFIED — PASS`** | **1,473 / 1,473 (100%)** PostgreSQL FKs enforce `ON DELETE RESTRICT`; `0` `CASCADE` or `SET NULL`. |
| **7** | **FK Graph Acyclicity & Stage 4 Two-Phase DDL Strategy (`DAG-01`)** | **`VERIFIED — PASS`** | `0` `NOT NULL` cycles (`iso_currencies` adds `0` cycles). All `3` nullable SCCs (`12` elementary nullable cycles across 13 tables) are retained intentionally and governed by approved Two-Phase Stage 4 DDL (`DAG-01 — Approved as a Design Rule`). |
| **8** | **Optional-Module Independence (`BRM` & `Contract Management`)** | **`VERIFIED — PASS`** | `2 / 2` incoming BRM FKs and `17 / 17` incoming CM FKs are nullable (`0` mandatory core incoming FKs); basic occupancy and vendor operations work with both modules disabled. |
| **9** | **`account_configurations` Additive Integration & Handover Rules** | **`VERIFIED — PASS`** | Both approved columns (`require_region_code_on_site_activation`, `max_handover_overlap_days`) consolidated into `2A-T02` preserving all 7 handover rules; `2B §5.1.1` `Table 4` cross-reference reconciled under acknowledged `DOC-01`. |
| **10** | **Configurable Hybrid Lookup Taxonomy Disjointness** | **`VERIFIED — PASS`** | `53` lookup domains across `2B-T01` (11), `2C-T01` (22), and `2D-T01` (20) verified with `0` domain overlaps. |
| **11** | **Append-Only Ledger & Execution-Log Lifecycle Purity** | **`VERIFIED — PASS`** | All `15 / 15` Append-Only Ledgers contain `0` forbidden mutable columns (`updated_at`, `updated_by`, `archived_at`, `archived_by`, `version`); execution logs properly classified `Mutable Business`. |
| **12** | **Financial Precision & Multi-Currency Consistency (`MC-01..MC-04`)** | **`VERIFIED — PASS`** | `0` `'USD'` defaults (`MC-01`); `10` legacy `2A`/`2B` monetary cols harmonized via range-preserving **`MC-02 Option A`** (`8 × NUMERIC(22,6)` + `2 × NUMERIC(20,6)`) while retaining `NUMERIC(20,6)` standard; `2E-T01 iso_currencies` + 42 FKs incorporated (`MC-03`); `9/9` FX snapshots `NUMERIC(18,8)`; `MC-04` explicitly deferred. |
| **13** | **Cross-Account Collaboration & Cross-DB Federation Parity (`FED-01`)** | **`VERIFIED — PASS`** | Fail-closed grants, `fm_commercial_execution_extensions` privacy, and all **46** logical-only `NO DB FK` columns (incl. 6 converted on `2D-T45`, `2D-T49`, `2D-T65` under approved `FED-01`) guarantee 100% Shared ↔ Dedicated Cloud parity. |
| **14** | **Data-Type & Governance Column Consistency (`GOV-01`, `EXC-2E-06`)** | **`VERIFIED — PASS`** | All **17** `VARCHAR(50)` `retention_policy_code` columns widened to `VARCHAR(60)` under approved `GOV-01` (matching `2D-T46.policy_code` and all 27 tables); approved currency-column naming variance acknowledged (`EXC-2E-06`). |
| **15** | **Stage 3 Row-Level Security (RLS) & Session Context Execution** | **`NOT VERIFIED (Deferred to Stage 3)`** | Schema is structurally RLS-ready (`account_id`, composite UQs, 5 scope classes), but actual PostgreSQL RLS policies, roles, grants, and fail-closed SQL tests belong exclusively to Stage 3. |
| **16** | **Stage 4 Physical PostgreSQL DDL, Trigger & Migration Execution** | **`NOT VERIFIED (Deferred to Stage 4)`** | No DDL, triggers (`pgTAP` tests, overlap/activation/immutability/polymorphic guards), partitions, or migrations have been compiled or executed against PostgreSQL; all belong strictly to Stage 4. |

---

## 11. Resolved Change-Control Exception & Amendment Register

> **Immutability Compliance:** Approved Packages 2A, 2B, 2C, and 2D were **NOT** modified. Every approved amendment below is formally recorded in Package 2E as a binding Stage 4 consolidation directive over the locked upstream packages.

### 11.1 Master Exception & Amendment Disposition Summary

| Exception ID | Amendment Code | Scope Summary | Formal Decision | Final Disposition | Locked Packages Modified? |
|---|---|---|---|---|---|
| `EXC-2E-01` | **`MC-01`** | Remove hardcoded `DEFAULT 'USD'` from `2A-T02.default_currency` | **APPROVE** | **Approved and Incorporated** | No *(Stage 4 DDL directive)* |
| `EXC-2E-01` | **`MC-02`** | Harmonize 10 legacy `2A`/`2B` monetary cols (`8 × NUMERIC(22,6)` + `2 × NUMERIC(20,6)`) | **APPROVE OPTION A** | **Approved and Incorporated** | No *(Stage 4 DDL directive)* |
| `EXC-2E-01` | **`MC-03`** | Add `Platform-Global` `2E-T01 iso_currencies` (Table #177) + wire 42 currency FKs | **APPROVE** | **Approved and Incorporated** | No *(Defined in 2E; Stage 4 FKs)* |
| `EXC-2E-01` | **`MC-04`** | Central `currency_exchange_rates` table | **DEFER** | **Deferred — Not Included in Current Stage 2 Baseline** | No |
| `EXC-2E-02` | **`FED-01`** | Replace 6 physical FKs on `2D-T45`, `2D-T49`, `2D-T65` with logical UUID references | **APPROVE** | **Approved and Incorporated** | No *(Stage 4 DDL directive)* |
| `EXC-2E-03` | **`DAG-01`** | Retain 3 nullable SCCs (`12` nullable cycles) + enforce Two-Phase Stage 4 DDL | **APPROVE** | **Approved as a Design Rule** | No *(Stage 4 DDL ordering rule)* |
| `EXC-2E-04` | **`GOV-01`** | Widen 17 `retention_policy_code` columns from `VARCHAR(50)` to `VARCHAR(60)` | **APPROVE** | **Approved and Incorporated** | No *(Stage 4 DDL directive)* |
| `EXC-2E-05` | **`DOC-01`** | Reconcile `2B §5.1.1` (`2A-T02`) typo & historical `2A` (`237`) / `2B` (`179`) FK tallies | **ACKNOWLEDGE** | **Acknowledged** | No *(Reconciled in 2E)* |
| `EXC-2E-06` | **`EXC-2E-06`** | Informational notes (Stage 0 header, currency naming preservation, `audit_logs` consolidation) | **ACKNOWLEDGE** | **Acknowledged** | No |

---

### 11.2 Detailed Resolved Exception Specifications

#### `EXC-2E-01` — Financial Precision & Multi-Currency Harmonization (`MC-01`, `MC-02 Option A`, `MC-03`, `MC-04`)
- **Final Dispositions:**
  - **`MC-01` — Approved and Incorporated:** Removed `DEFAULT 'USD'` from `2A-T02 account_configurations.default_currency`. Full scan of all **42** ISO 4217 currency columns across all 177 tables confirms **`0`** hardcoded `'USD'` or other implicit currency defaults remain. Every currency must be explicitly provided or derived from authorised account/business configuration.
  - **`MC-02` — Approved and Incorporated (Option A — Strictly Range-Preserving):** Preserves the approved general **`NUMERIC(20,6)`** monetary standard across 100% of Packages 2C–2D and all future monetary columns while upgrading the **10** legacy `2A`/`2B` columns without reducing integer-digit range (`NUMERIC(p, s)` integer capacity = `p - s`):

    | # | Table & Column (Locked Upstream Source) | Locked Type (`Int`/`Frac`) | Approved Stage 4 Type (`Int`/`Frac`) | Numeric Range Effect |
    |---:|---|---|---|---|
    | 1 | `2A-T10 user_role_assignments.approval_limit` | `NUMERIC(18,2)` (`16`/`2`) | **`NUMERIC(22,6)`** (`16`/`6`) | **Preserves** int (`16`), **Increases** frac (`+4`) |
    | 2 | `2A-T16 supplier_insurance_records.coverage_limit` | `NUMERIC(18,2)` (`16`/`2`) | **`NUMERIC(22,6)`** (`16`/`6`) | **Preserves** int (`16`), **Increases** frac (`+4`) |
    | 3 | `2A-T16 supplier_insurance_records.deductible` | `NUMERIC(18,2)` (`16`/`2`) | **`NUMERIC(22,6)`** (`16`/`6`) | **Preserves** int (`16`), **Increases** frac (`+4`) |
    | 4 | `2A-T29 contracts.contract_value` | `NUMERIC(18,2)` (`16`/`2`) | **`NUMERIC(22,6)`** (`16`/`6`) | **Preserves** int (`16`), **Increases** frac (`+4`) |
    | 5 | `2A-T29 contracts.committed_amount` | `NUMERIC(18,2)` (`16`/`2`) | **`NUMERIC(22,6)`** (`16`/`6`) | **Preserves** int (`16`), **Increases** frac (`+4`) |
    | 6 | `2A-T29 contracts.forecast_final_cost` | `NUMERIC(18,2)` (`16`/`2`) | **`NUMERIC(22,6)`** (`16`/`6`) | **Preserves** int (`16`), **Increases** frac (`+4`) |
    | 7 | `2A-T32 contract_milestones.payment_amount` | `NUMERIC(18,2)` (`16`/`2`) | **`NUMERIC(22,6)`** (`16`/`6`) | **Preserves** int (`16`), **Increases** frac (`+4`) |
    | 8 | `2A-T33 contract_rate_cards.minimum_charge` | `NUMERIC(18,2)` (`16`/`2`) | **`NUMERIC(22,6)`** (`16`/`6`) | **Preserves** int (`16`), **Increases** frac (`+4`) |
    | 9 | `2A-T33 contract_rate_cards.unit_rate` | `NUMERIC(18,4)` (`14`/`4`) | **`NUMERIC(20,6)`** (`14`/`6`) | **Preserves** int (`14`), **Increases** frac (`+2`) |
    | 10 | `2B-T10 location_space_profiles.chargeback_rate` | `NUMERIC(18,4)` (`14`/`4`) | **`NUMERIC(20,6)`** (`14`/`6`) | **Preserves** int (`14`), **Increases** frac (`+2`) |

    *(Governance Note: All 9 FX columns remain `NUMERIC(18,8)`; ISO currency-aware minor-unit rounding and original currency/FX snapshots remain intact; schema-lint/DTO rules whitelist `NUMERIC(22,6)` strictly for the 8 listed `2A` columns.)*
  - **`MC-03` — Approved and Incorporated:** Added `Platform-Global` table **`2E-T01 facilityflow.iso_currencies`** (Section 7.4; Table #177; 15 columns; 3 actor FKs) and wired all **42** `CHAR(3)` currency columns across `2A` (6), `2B` (2), `2C` (14), and `2D` (20) to `iso_currencies(currency_code) ON DELETE RESTRICT`, supporting transaction-eligible ISO 4217 currency/fund codes with defined numeric minor-unit precision of **0, 2, 3, and 4 decimals** (e.g., `JPY` [`0`], `USD` [`2`], `KWD` [`3`], `CLF` — *Unidad de Fomento* [`4`], `UYW` — *Unidad Previsional* [`4`]) while excluding `N.A.` minor-unit codes from ordinary transaction-currency seeding (see §7.4 Seed-Data Policy).
  - **`MC-04` — Deferred — Not Included in Current Stage 2 Baseline:** No central `currency_exchange_rates` table or placeholder is added. All existing transaction-level FX snapshots (`9` `NUMERIC(18,8)` columns + currency pair metadata) remain fully preserved; future central rate-provider requirements will be assessed separately.

---

#### `EXC-2E-02` — Cross-Database Federation References (`FED-01`)
- **Final Disposition:** **Approved and Incorporated**
- **Exact 6 Replaced Physical Foreign-Key Constraints (Converted to Logical UUID `NO DB FK`):**

  | # | Source Table | Column(s) | Locked 2D Physical FK Replaced | Arity / Positions Removed | Stage 4 Consolidated Enforcement |
  |---:|---|---|---|---|---|
  | 1 | `2D-T45 audit_logs` | `executing_account_id` | `executing_account_id → accounts(id)` | 1-col / `-1` | Logical UUID (`NO DB FK`) + pairing `CHECK` + API/federation gateway validation |
  | 2 | `2D-T45 audit_logs` | `(account_id, collaboration_grant_id)` | `(account_id, collaboration_grant_id) → collaboration_grants(account_id, id)` | 2-col / `-2` | Logical UUID (`NO DB FK`) + fail-closed grant verification |
  | 3 | `2D-T49 workflow_runs` | `executing_account_id` | `executing_account_id → accounts(id)` | 1-col / `-1` | Logical UUID (`NO DB FK`) + pairing `CHECK` + API/federation gateway validation |
  | 4 | `2D-T49 workflow_runs` | `(account_id, collaboration_grant_id)` | `(account_id, collaboration_grant_id) → collaboration_grants(account_id, id)` | 2-col / `-2` | Logical UUID (`NO DB FK`) + fail-closed grant verification |
  | 5 | `2D-T65 comments` | `executing_account_id` | `executing_account_id → accounts(id)` | 1-col / `-1` | Logical UUID (`NO DB FK`) + pairing `CHECK` + API/federation gateway validation |
  | 6 | `2D-T65 comments` | `(account_id, collaboration_grant_id)` | `(account_id, collaboration_grant_id) → collaboration_grants(account_id, id)` | 2-col / `-2` | Logical UUID (`NO DB FK`) + fail-closed grant verification |

- **Verified Effect:** Preserves all UUID columns, indexes, pairing `CHECK` constraints, fail-closed cross-account access control, and account isolation; removes `-6` physical FKs (`-3` 1-col, `-3` 2-col; `-9` positions) and brings total logical-only cross-account columns to **46** (`2A`: 5, `2B`: 2, `2C`: 29, `2D`: 10) with zero cross-database FKs.

---

#### `EXC-2E-03` — Nullable FK Cycles & Two-Phase Stage 4 DDL Strategy (`DAG-01`)
- **Final Disposition:** **Approved as a Design Rule**
- **Summary:** Retains all approved nullable FK relationships intact (`0 NOT NULL` cycles; `3` nullable SCCs / `12` elementary cycles across `13` tables detailed in Section 5.3) and mandates Stage 4 Two-Phase DDL (Phase 1 table creation in topological `NOT NULL` order including `2E-T01 iso_currencies` in Tier 0; Phase 2 `ALTER TABLE ADD CONSTRAINT` for all 47 forward FKs and all nullable SCC edges).

---

#### `EXC-2E-04` — Retention-Code Length Harmonization (`GOV-01`)
- **Final Disposition:** **Approved and Incorporated**
- **Complete Verified List of 17 Widened Columns (`VARCHAR(50)` → `VARCHAR(60)`, Zero Column Renames):**
  - **Package 2A (3):** `2A-T09 account_memberships.retention_policy_code`, `2A-T11 organisations.retention_policy_code`, `2A-T29 contracts.retention_policy_code`
  - **Package 2B (3):** `2B-T02 property_portfolios.retention_policy_code`, `2B-T03 sites.retention_policy_code`, `2B-T06 location_nodes.retention_policy_code`
  - **Package 2D (11):** `2D-T02 inspection_templates.retention_policy_code`, `2D-T05 inspections.retention_policy_code`, `2D-T08 compliance_obligations.retention_policy_code`, `2D-T09 inventory_items.retention_policy_code`, `2D-T15 purchase_orders.retention_policy_code`, `2D-T21 visitors.retention_policy_code`, `2D-T23 projects.retention_policy_code`, `2D-T29 risk_assessments.retention_policy_code`, `2D-T31 permits_to_work.retention_policy_code`, `2D-T34 incidents.retention_policy_code`, `2D-T39 utility_bills.retention_policy_code`
- **Verified Consistency:** All **27** `retention_policy_code` columns across `2A` (3), `2B` (4), `2C` (7), and `2D` (13) now uniformly match `2D-T46 retention_policies.policy_code VARCHAR(60)` (`0` truncation risk).

---

#### `EXC-2E-05` — Documentation & Historical FK Count Reconciliation (`DOC-01`)
- **Final Disposition:** **Acknowledged**
- **Summary:** Authoritative reconciliation recorded in Package 2E §4.1 (`2B §5.1.1` targets `2A-T02 account_configurations`, not `2A-T04`) and §5.1 (historical `2A` `237` real FKs + `5` logical = `242`; historical `2B` `174` + `5` `location_*_profiles` FKs = `179`) without reopening locked Packages 2A–2D.

---

#### `EXC-2E-06` — Informational Governance Observations (`EXC-2E-06`)
- **Final Disposition:** **Acknowledged**
- **Summary:** (1) Stage 0 file header status noted without altering Stage 0; (2) Existing approved currency-related column names (`currency`, `default_currency`, `default_currency_code`, `currency_code`, `claim_currency`, `base_currency_code`, `reporting_currency_code`, `client_revenue_currency_code`) preserved without unnecessary renaming; (3) Stage 1 Domain J `Cross-Account Access Audit` consolidation into `2D-T45 audit_logs` confirmed.

---

## 12. Final Stage 2 Readiness Assessment & Formal Approval Stop Gate

> **Historical Governance Snapshot Notice (Added in `v1.5`):** Subsections **`§12.1` and `§12.2`** below are **preserved verbatim historical `v1.3` (`2026-12-08`) pre-No-Code gate snapshots** retained strictly for audit traceability (from the period before the No-Code Architecture & Gap Assessment and Package 2F `v1.7` were completed). **Current governance status, formal Package 2E `v1.5` approval, and formal Stage 2 logical-design closure are controlled exclusively by `§12.3` and `§14`.**

### 12.1 Final Stage 2 Consolidation Readiness Assessment

- **Package 2E Consolidation & Exception Resolution Status:** **PACKAGE 2E EXCEPTION BASELINE COMPLETE — READY FOR INDEPENDENT REVIEW (PRE-NO-CODE ASSESSMENT).**
  - All **14** current design-level validation criteria across the consolidated 177-table baseline (Section 10, Criteria 1–14) are **`VERIFIED — PASS`**.
  - All **9** Package 2E Change-Control items carry final dispositions (**5 Approved and Incorporated**, **1 Approved as a Design Rule**, **1 Explicitly Deferred [`MC-04`]**, **2 Acknowledged**). Zero unresolved Package 2E exception conflicts remain.
  - All consolidated totals have been independently recalculated from the authoritative definitions: **177 tables** · **4,670 columns** · **1,473 PostgreSQL FKs** (`780` single-col + `693` composite [`620` 2-col + `73` 3-col]) · **2,239 FK column positions** · **100% `ON DELETE RESTRICT`** · **46 logical-only cross-account columns** · **132 / 132 starter tables reconciled** · **0 `tenant_id` columns** · **0 hardcoded `'USD'` defaults**.
  - Locked baselines (Packages 2A, 2B, 2C, 2D, Stage 1, Stage 0, Seven-Part Architecture, Ten-Milestone Roadmap) remain **100% unmodified**.
- **Complete Stage 2 Final Approval Readiness Status:** **NOT YET READY FOR FINAL STAGE 2 CLOSURE APPROVAL.**
  - The project owner has formally confirmed that FacilityFlow must operate as a **fully functional No-Code enterprise CAFM/IWMS platform**, encompassing:
    - Permissions Configuration;
    - Configuration Publishing;
    - Multi-Tenant Configuration;
    - Visual form, page, and layout builders;
    - Workflow, business rules, and automation builders;
    - Dashboard and report builders;
    - Custom entities and governed customer extensions; and
    - Configuration versioning, validation, preview, approval, publishing, and rollback.
  - Because the No-Code platform capabilities may require governed database schema additions, **the complete Stage 2 baseline cannot be declared ready for formal final closure approval until the separate No-Code Architecture & Gap Assessment and any explicitly approved Stage 2 database additions have been addressed and independently re-validated.**
- **Agreed Stage 2 Closure & Downstream Execution Sequence:**
  1. **Complete Package 2E corrections and exception decisions** *(completed in Package 2E v1.3; awaiting independent review)*.
  2. **Perform the separate No-Code Architecture & Gap Assessment** *(next separate task — strictly not executed inside Package 2E)*.
  3. **Identify any required No-Code database changes** and incorporate **only explicitly approved additions** through a controlled **Stage 2 addendum** *(locked Packages 2A–2D remain unmodified)*.
  4. **Recalculate and independently validate** the complete consolidated Stage 2 schema *(tables, columns, FKs, acyclicity, scope/lifecycle, and integration checks)*.
  5. **Obtain formal user approval to close Stage 2**.
  6. **Proceed to Stage 3** (Row-Level Security, Session Context & Cross-Account Access Control Architecture — Validation Criterion 15) and then **Stage 4** (Physical PostgreSQL DDL, Triggers, Partitions & Migrations — Validation Criterion 16) **under separate authorisation**.
- **Explicitly Deferred / Out-of-Scope Work (Not Started):**
  - `MC-04` central `currency_exchange_rates` table (deferred outside current Stage 2 baseline).
  - Separate **No-Code Architecture & Gap Assessment** (next separate task prior to Stage 2 closure).
  - **Stage 3** RLS & Security Architecture and **Stage 4** Physical PostgreSQL DDL, Triggers, Partitions & Migrations (downstream stages following formal Stage 2 closure).

---

### 12.2 FORMAL STAGE 2 & PACKAGE 2E APPROVAL STOP GATE

> **STOP GATE — INDEPENDENT REVIEW & PRE-CLOSURE NO-CODE GATE REQUIRED**
>
> **Status:** **Draft for Final Stage 2 Review and Formal Approval**  
> **Stage 2 is NOT yet formally approved or closed.** Package 2E v1.3 completes all **9** Package 2E exception decisions (`MC-01`, `MC-02 Option A`, `MC-03`, `MC-04 Deferred`, `FED-01`, `DAG-01`, `GOV-01`, `DOC-01`, `EXC-2E-06`) and reconciles the current **177-table / 4,670-column / 1,473-FK** consolidated baseline without modifying locked Packages 2A–2D. However, formal Stage 2 closure must **not** occur until the separate **No-Code Architecture & Gap Assessment**, any explicitly approved controlled Stage 2 addendum, and full consolidated Stage 2 re-validation are complete. No No-Code assessment, Stage 3 RLS design, Stage 4 DDL/triggers/migrations, SQL generation, Supabase provisioning, or application code work has been started.
>
> **Required Next Sequence from Project Owner / Architecture Lead (`v1.3` Historical Record Preserved Above):**
> 1. Complete independent review of **Package 2E v1.3** (confirming all exception decisions, ISO 4217 minor-unit/seed-data documentation, and the reconciled **177-table / 4,670-column / 1,473-FK** baseline).
> 2. Authorise the separate **No-Code Architecture & Gap Assessment** as the next task.
> 3. Review any identified No-Code database gaps and explicitly approve any required additions for incorporation via a controlled **Stage 2 addendum**, followed by full recalculation and independent validation of the consolidated Stage 2 schema.
> 4. Issue formal user approval to close **Stage 2**, after which **Stage 3** (RLS & Security Design) and **Stage 4** (Physical DDL, Triggers & Migrations) may proceed under separate authorisation.

---

### 12.3 Package 2E v1.5 — Formal Approval & Stage 2 Logical Database Design Closure Record

> **FORMAL APPROVAL & STAGE 2 LOGICAL-DESIGN CLOSURE RECORD (`2026-12-09`)**
>
> **Package 2E Formal Approval:** **`Package 2E v1.5 — APPROVED — Final Stage 2 Master Schema Register & Cross-Package Integration Audit`**  
> **Approval Authority:** Project Owner · **Approval Date:** `2026-12-09` *(Supersedes prior `v1.4` Draft for Integrated Stage 2 Review following Stage 24 independent source-based integrated audit: `0` Critical, `0` Major, `2` Minor documentation clarifications resolved)*  
> **Approval Scope:** The complete **213-table** integrated logical design register (`§14.3`), six-package manifest (`§14.1`), companion `Package 2F v1.7` index (`§14.2`), **20-table** existing-schema amendment overlay (`§14.4`), scope/lifecycle reconciliation, recomputed FK arithmetic (`1,773` FKs / `2,613` positions), dependency graph & 4-SCC Two-Phase DDL ordering (`§14.5`), exception dispositions (`§11`), and integrated 16-point review checklist (`§14.7`).
>
> ---
>
> **STAGE 2 — LOGICAL DATABASE DESIGN: FORMALLY APPROVED AND CLOSED**  
> **Closure Date:** `2026-12-09`  
> **Approval Authority:** Project Owner  
> **Approved Six-Package Document Set (Six Separate Documents — Not Merged):**
> 1. `Package 2A` — Platform, Identity, Organisations & Commercial Core (`37` tables; Locked Baseline — Unmodified).
> 2. `Package 2B` — Portfolios, Sites, Locations, Occupancy & Workplace (`20` tables; Locked Baseline — Unmodified).
> 3. `Package 2C` — Modules 01 to 05: Operational Core (`54` tables; Locked Baseline — Unmodified).
> 4. `Package 2D` — Modules 06 to 14: Enterprise Modules (`65` tables; Locked Baseline — Unmodified).
> 5. `Package 2E v1.5` — Final Stage 2 Master Schema Register & Cross-Package Integration Audit (`+1` table `2E-T01 iso_currencies` + `213`-table master register & audit; **APPROVED `2026-12-09`**).
> 6. `Package 2F v1.7` — No-Code Metadata, Governance & Runtime Core (`+36` new core tables `2F-T01`–`2F-T36` + `20` existing-table amendments; **APPROVED `2026-12-09`** as Stage 2 Logical Database Design Addendum; Unmodified).
>
> **Closed Stage 2 Logical Baseline Totals:** **213** integrated logical schema register tables (`177 + 36`) · **5,483** effective columns (`4,670 + 753 + 60`) · **1,773** PostgreSQL foreign-key constraints (`1,008` 1-col + `691` 2-col + `73` 3-col + `1` 4-col) · **2,613** FK column positions · **546** intra-package / **1,227** cross-package FKs · **100% `ON DELETE RESTRICT`** · **20** approved existing-table amendments (`19` core `D-08` Option A + `1` selected `D-06` `2A-T09.preferences_json`; `0` tables added) · **72** Package-2F/`D-08` Hybrid scope-guard/parity obligations tracked separately · **58** non-FK logical UUID columns (`46` cross-account/cross-DB + `12` Package 2F/`§11` logical/correlation refs) · **0** `NOT NULL` cycles (`4` nullable SCCs) · **0** `tenant_id` columns · **0** hardcoded `'USD'` defaults · **4** deferred optional existing-table amendments (`2A-T36`, `2B-T01`, `2C-T01`, `2D-T01`), `MC-04`, and **3** optional tables (`O-1`/`O-2`/`O-3`) strictly excluded.
>
> **LOGICAL DESIGN BASELINE ONLY — DOWNSTREAM GATES REMAIN CLOSED:** Stage 2 closure approves the **logical relational database design and cross-package integration baseline only**. It does **not** mean the physical database has been created, deployed, tested, or provisioned, and it is **not** automatic authorization for Stage 3 or Stage 4:
> - **Stage 3 — PostgreSQL RLS, Session Context, Permissions Enforcement & Cross-Account Access Control:** **NOT STARTED; NOT AUTHORIZED.**
> - **Stage 4 — Physical PostgreSQL DDL, Triggers, Partitions, Migrations & Database Implementation:** **NOT STARTED; NOT AUTHORIZED.**
> - Zero SQL/DDL, trigger code, RLS policies, migrations, Supabase/cloud provisioning, or application-code edits were performed during Stage 2 closure.

---

## 13. Document Revision & Change History

| Version | Date | Summary of Changes Made |
|---|---|---|
| **v1.0** | 2026-12-08 | Initial Package 2E consolidation & 16-point integration audit across locked Packages 2A–2D (**176** tables, **4,653** locked / **4,655** effective columns, **1,434** FKs, **2,203** FK positions, **40** logical-only cross-account columns); integrated §4 `account_configurations` (`2A-T02`) additions; logged Change-Control Exceptions `EXC-2E-01` through `EXC-2E-06` as pending user rulings. |
| **v1.1** | 2026-12-08 | Reassessed PostgreSQL `NUMERIC(p, s)` integer-digit capacity (`precision - scale`) for `EXC-2E-01` (`2E-MC-02`) across all 10 legacy `2A`/`2B` monetary columns, identifying the `16 → 14` integer-digit reduction under uniform `NUMERIC(20,6)` and recommending **Option A (`8 × NUMERIC(22,6)` + `2 × NUMERIC(20,6)`)** across §7.3, §10 Criterion 12, §11 `EXC-2E-01`, and §12. |
| **v1.2** | 2026-12-08 | Incorporated all formal exception decisions without modifying locked Packages 2A–2D: **`MC-01`** (removed `'USD'` default on `2A-T02.default_currency`, verified `0` hardcoded defaults), **`MC-02 Option A`** (`8 × NUMERIC(22,6)` + `2 × NUMERIC(20,6)`), **`MC-03`** (added `Platform-Global` `2E-T01 iso_currencies` blueprint in §7.4 + wired all 42 `CHAR(3)` currency FKs), **`MC-04`** (marked explicitly **Deferred — Not Included in Current Stage 2 Baseline**), **`FED-01`** (converted 6 physical FKs on `2D-T45`, `2D-T49`, `2D-T65` to logical UUIDs), **`DAG-01`** (approved Two-Phase Stage 4 DDL ordering rule & full 3-SCC edge documentation), **`GOV-01`** (widened 17 `retention_policy_code` columns to `VARCHAR(60)`), **`DOC-01`** & **`EXC-2E-06`** (acknowledged). Independently recalculated all consolidated Stage 2 totals (**177** tables, **4,670** columns, **1,473** FKs [`780` 1-col + `693` composite (`620` 2-col + `73` 3-col)], **2,239** FK positions, **1,026** cross-package FKs, **46** logical-only columns); updated all sections (§0–§13) and set status to **Draft for Final Stage 2 Review and Formal Approval**. |
| **v1.3** | 2026-12-08 | Applied three targeted documentation corrections without altering the 177-table inventory, FK definitions, financial precision decisions, or locked Packages 2A–2D: (1) Confirmed §4.1 `2A-T02 account_configurations` carries strictly the two approved columns `require_region_code_on_site_activation` (`BOOLEAN NOT NULL DEFAULT false`) and `max_handover_overlap_days` (`SMALLINT NOT NULL DEFAULT 30`, range `1–365`) with zero third column or naming changes; (2) Updated §§7.3, 7.4, and 11.2 (`MC-03`) to explicitly document ISO 4217 Maintenance Agency (SIX) numeric minor-unit precision of **`0`, `2`, `3`, and `4` decimals** (including four-minor-unit examples **`CLF` — *Unidad de Fomento*** and **`UYW` — *Unidad Previsional***) and added the explicit `2E-T01 iso_currencies` **Seed-Data Policy** scoping seeding to transaction-eligible currency/fund codes with defined numeric minor units and excluding `N.A.` minor-unit codes while preserving `CHECK (minor_unit_decimals BETWEEN 0 AND 4)` and all approved monetary precision conventions; (3) Corrected §§0.1, 0.2, 12.1, and 12.2 so the separate **No-Code Architecture & Gap Assessment** (covering the confirmed enterprise No-Code CAFM/IWMS capabilities), any explicitly approved controlled Stage 2 addendum, and full consolidated Stage 2 recalculation/re-validation occur **before** formal Stage 2 closure approval, followed by Stage 3 and Stage 4 under separate authorisation. Retained status **`Draft for Final Stage 2 Review and Formal Approval`**. |
| **v1.4** | 2026-12-09 | **Stage 22 — Package 2F Integration Register & Cross-Package Reconciliation (`Draft for Integrated Stage 2 Review — Not Formally Approved`):** Preserved the complete `v1.3` 177-table baseline (`§§1–11`, `§12.1–§12.2`, `§13 v1.0–v1.3`) unmodified; enforced the immutable six-package separation rule (`2A`–`2F` remain six separate documents without copying detailed column blueprints); added **`§14`** containing the master six-package manifest (`§14.1`), dedicated **Package 2F `v1.7`** companion register (`§14.2`), complete integrated **213-table** master schema register (`§14.3`: `177` existing + `36` new `2F-T01`–`2F-T36` with amendment pointers on the 20 existing tables), 20-table existing-amendment overlay (`§14.4`: `19` core + `1` selected `D-06` = `20`; `0` table-count inflation; `4` deferred optional amendments and `O-1`/`O-2`/`O-3` excluded), independently recomputed integrated FK/arity/matrix/Hybrid-guard/logical-ref/acyclicity reconciliation (`§14.5`: `1,773` PostgreSQL FKs [`1,008` 1-col, `691` 2-col, `73` 3-col, `1` 4-col], `2,613` positions, `546` intra / `1,227` cross-pkg, `72` Package-2F/`D-08` Hybrid guards, `58` non-FK logical UUIDs, `0` `NOT NULL` cycles + `SCC-4`), standards compliance matrix (`§14.6`), and 16-point evidence-cited integrated review checklist (`§14.7`); added `§12.3` Draft Integrated Stop Gate. Packages `2A`–`2D` and `Package 2F v1.7` remained strictly read-only; Stage 2 remains open; Stage 3/4 not started. |
| **v1.4 (Companion Status Sync)** | 2026-12-09 | **Stage 23 — Companion Package 2F `v1.7` Formal Approval Governance Sync (`Package 2E v1.4` Remains `Draft for Integrated Stage 2 Review — Not Formally Approved`):** Updated current companion-status references to record that standalone **Package 2F `v1.7`** was formally approved by project-owner direction on `2026-12-09` as the **Stage 2 Logical Database Design Addendum** (synchronized with `Assessment v2.2` and `Working File v2.2`). **Zero changes** to `Package 2E`'s own draft/unapproved status, `213`-table inventory, `36/20` Package 2F scope, FK counts, table definitions, or preserved `v1.3` baseline (`§§1–11`). Independent integrated review of `Package 2E v1.4` remains the next governance gate; Stage 2 remains open; Stage 3/4 not started. |
| **v1.5** | 2026-12-09 | **Stage 24 — Independent Integrated Review, Formal Approval & Stage 2 Logical-Design Closure (`APPROVED — Final Stage 2 Master Schema Register & Cross-Package Integration Audit`):** Completed independent source-based audit of `Package 2E v1.4` against actual workspace `Packages 2A–2D`, approved companion `Package 2F v1.7`, and Stage 0/Stage 1/Business-Property/Roadmap baselines (`213` tables, `5,483` columns, `1,773` FKs, `2,613` FK positions, `20` existing-table amendments, `72` Hybrid guards, `58` logical UUIDs, `0` `NOT NULL` cycles / `4` nullable SCCs; `15/15` Stage 2 logical-design criteria `PASS`, `0` Critical, `0` Major). Resolved `2` Minor documentation items: (`M-01`) added explicit Historical Governance Snapshot Notice at the start of `§12` clarifying preserved `§§12.1–12.2` `v1.3` text; (`M-02`) corrected `§14.6` Row 7 wording to match `§7.4` verbatim (`213/213` UUID PKs `id`, with `2E-T01` additionally exposing `UQ (currency_code CHAR(3))` as the ISO 4217 FK target). Formally approved **`Package 2E v1.5`** and recorded **`STAGE 2 — LOGICAL DATABASE DESIGN: FORMALLY APPROVED AND CLOSED (2026-12-09, Project Owner)`** across the six separate documents (`2A–2D`, `2E v1.5`, `2F v1.7`; logical design only). Updated `§14.7` Criterion 16 to retain only post-Stage-2/external `NOT VERIFIED` items. Synchronized with `Assessment v2.3` and `Working File v2.3`; `Packages 2A–2D` and `Package 2F v1.7` remained unmodified; Stage 3 and Stage 4 remain **NOT STARTED; NOT AUTHORIZED**. |

---

## 14. Package 2E v1.5 — Approved Master 213-Table Integration Register, Package 2F v1.7 Companion Index & Cross-Package Reconciliation

> **Baseline Separation & Approval Notice:** Sections `§1` through `§11` preserve the locked **`v1.3` 177-table pre-No-Code consolidation baseline** verbatim. Section `§14` provides the independently audited and formally approved **`v1.5` Master Integrated Stage 2 Logical Design Register (`213` tables)** reconciling `Packages 2A–2E v1.3` (`177` tables) with separate approved companion **`Package 2F v1.7`** (*APPROVED — Stage 2 Logical Database Design Addendum, `2026-12-09`*; `36` new core tables + `20` traceable existing-table amendments; unchanged). **Package 2E `v1.5` is APPROVED (`2026-12-09`) and Stage 2 Logical Database Design is FORMALLY CLOSED across all six separate documents (`2A`–`2F`), without merging or replacing `2A`–`2D` or `2F v1.7`. Logical design only — Stage 3 and Stage 4 remain NOT STARTED and NOT AUTHORIZED.**

### 14.1 Master Six-Package Manifest & Immutable Document-Separation Policy (`Packages 2A–2F`)

| Package | Document Filename (`docs/database/stage-2/...`) | Current Revision & Governance Status | Table ID Range & Count | Main Functional Ownership / Purpose | Document Role | Separate Companion Reference |
|---|---|---|---:|---|---|---|
| **2A** | `Package_2A_Platform_Identity_Organisations_and_Commercial_Core.md` | Locked Baseline — Formally Approved *(Unmodified)* | `2A-T01`–`2A-T37` (**37**) | Platform accounts, config, RBAC, identities, Organisations, vendors, BUs/depts/cost centres, contracts, SLAs, cross-account grants | **Detailed Specification** | Preserved as separate detailed blueprint; indexed in `2E §1.2` & `§14.3` |
| **2B** | `Package_2B_Portfolios_Sites_Locations_Occupancy_and_Workplace.md` | Locked Baseline — Formally Approved *(Unmodified)* | `2B-T01`–`2B-T20` (**20**) | Portfolios, sites, 5-level location hierarchy, spatial/floor-plan profiles, occupancy arrangements, handover overlaps, spaces | **Detailed Specification** | Preserved as separate detailed blueprint; indexed in `2E §1.2` & `§14.3` |
| **2C** | `Package_2C_Modules_01_to_05_Operational_Core.md` | Locked Baseline — Formally Approved *(Unmodified)* | `2C-T01`–`2C-T54` (**54**) | M01 Dashboards/Views, M02 Reservations/Moves, M03 Assets/Meters, M04 Helpdesk/SLAs/Work Orders, M05 PPM/Cleaning/FM Extensions | **Detailed Specification** | Preserved as separate detailed blueprint; indexed in `2E §1.2` & `§14.3` |
| **2D** | `Package_2D_Modules_06_to_14_Enterprise_Modules.md` | Locked Baseline — Formally Approved *(Unmodified)* | `2D-T01`–`2D-T65` (**65**) | M06 Inspections/Compliance, M07 Inventory/Procurement, M08 Projects, M09 Safety/PTW, M10 Energy, M11 Reports, M12–M14 Governance/Workflows/Approvals/Docs | **Detailed Specification** | Preserved as separate detailed blueprint; indexed in `2E §1.2` & `§14.3` |
| **2E** | `Package_2E_Final_Schema_Consolidation_and_Cross_Package_Integration_Audit.md` | **`v1.5`** — **APPROVED — Final Stage 2 Master Schema Register & Audit (`2026-12-09`)** *(Preserves `v1.3`)* | `2E-T01` (**1**) + Master Index (**213**) | Authoritative `2E-T01 iso_currencies` (`MC-03`) + approved master 213-table design register, 20-table amendment overlay, FK/dependency map & audit | **Master Integration Register & Audit** *(+ `2E-T01` spec in `§7.4`)* | Master index referencing separate `2A`, `2B`, `2C`, `2D`, and `2F v1.7` |
| **2F** | `Package_2F_No_Code_Metadata_Governance_and_Runtime_Core.md` | **`v1.7`** — **APPROVED — Stage 2 Logical Database Design Addendum (`2026-12-09`)** *(Separate — Unmodified)* | `2F-T01`–`2F-T36` (**36**) | M14 No-Code Studio metadata, immutable publishing/releases, template packs, granular FLS/SoD permissions, forms/layouts, custom entities, AST rules/automations/queue, templates | **Detailed Specification (Approved Addendum)** | Preserved as separate companion blueprint; **not merged into `2E`** |
| **TOTAL** | **Six Separate Stage 2 Package Documents (`2A`–`2F`)** | **STAGE 2 — FORMALLY APPROVED & CLOSED (`2026-12-09`, Logical Design Only)** | **`2A-T01`–`2F-T36` (`213`)** | **177 Pre-2F Consolidated Baseline + 36 Package 2F New Core Tables = 213 Integrated Stage 2 Design Register Tables** | **5 Detailed Specs + 1 Master Register/Audit** | **20 existing-table amendments (`2F §11`) add `0` new tables** |

### 14.2 Dedicated Package 2F `v1.7` Companion Register

- **Exact Workspace Path & Filename:** `docs/database/stage-2/Package_2F_No_Code_Metadata_Governance_and_Runtime_Core.md`
- **Current Revision & Status:** **`v1.7 — APPROVED — Stage 2 Logical Database Design Addendum (Project-owner approval recorded 2026-12-09)`** (`2,381` lines, `335,900` bytes on disk; logical design specification only; unchanged).
- **Authoritative Detailed Definition Notice:** **Package 2E `v1.5` is strictly a master integration register and cross-package audit; it is NOT a substitute for Package 2F.** All 36 complete column-by-column blueprints, `CHECK` constraints, partial unique indexes, lifecycle/concurrency semantics, template-pack anchor protocols (`§10.1`–`§10.2`), queue lease-fencing contracts (`§10.5`), and exact surgical deltas for the 20 amended existing tables (`§11`) remain exclusively in the separate companion file **`Package 2F v1.7`**.
- **Ratified Design Basis:** `docs/architecture/FacilityFlow_No_Code_Architecture_and_Gap_Assessment.md` (`v2.3`), recording user-authorized design baseline directions **`ADR-NC-01`–`ADR-NC-08`** and **`D-01`–`D-08` (all Option A selected, `2026-12-09`)**, formal approval of `Package 2F v1.7` (`2026-12-09`), formal approval of `Package 2E v1.5` (`2026-12-09`), and formal Stage 2 logical-design closure (`2026-12-09`).
- **Direct Source-Verified Package 2F `v1.7` Footprint:**
  - **New Core Logical Tables (`36`):** `2F-T01` through `2F-T36` across Groups `G1` (`10`), `G2` (`3`), `G3` (`6`), `G4` (`5`), `G5` (`4`), `G6` (`6`), and `G7` (`2`), totalling **`753`** columns and **`267`** PostgreSQL FK constraints (`199` 1-col + `67` 2-col + `1` 4-col = `337` FK column positions; `100%` `ON DELETE RESTRICT`).
  - **Verified Five-Scope Breakdown (`36` Tables — Matching `2E §3.1`):** **`3` `Platform-Global`** (`2F-T01`, `2F-T20`, `2F-T21`) + **`33` `Account-Scoped`** partitioned cleanly into **`12` `Hybrid` Variant** (`2F-T11`, `2F-T12`, `2F-T14`, `2F-T15`, `2F-T19`, `2F-T22`, `2F-T23`, `2F-T25`, `2F-T29`, `2F-T30`, `2F-T35`, `2F-T36`), **`19` Pure `Account-Scoped` (Mutable / Controlled)** (`2F-T02`–`T09`, `T13`, `T16`–`T18`, `T24`, `T26`–`T28`, `T31`, `T33`, `T34`), and **`2` `Account-Scoped` `Append-Only Ledger`** (`2F-T10`, `2F-T32`).
  - **Traceable Existing-Table Amendments (`20` Distinct Existing Tables — `0` New Tables):** **`19` Core Amendments (`D-08` Option A, `Package 2F §11.1`)** + **`1` Selected `D-06` Conditional Amendment (`2A-T09 account_memberships.preferences_json`, `Package 2F §11.2`)** = **`20`** distinct existing tables affected (`+60` added columns, `+33` new FKs, `8` 2-col→1-col Hybrid FK conversions across `7` referencing tables).
  - **Explicitly Deferred / Excluded Optional Scope (`0` Included in `213`-Table Core Register):**
    - *Four Deferred Optional Existing-Table Amendments (`Package 2F §11.4`):* `collaboration_grant_scopes` (`2A-T36`), `property_location_lookups` (`2B-T01`), `operational_core_lookups` (`2C-T01`), and `enterprise_module_lookups` (`2D-T01`).
    - *Three Deferred / Not-Selected Optional Tables (`Package 2F §1.3`):* `O-1` `account_nocode_entitlements` (Deferred), `O-2` `custom_field_record_projections` (Deferred under `D-03` Option A), and `O-3` `user_preferences` (Not Selected under `D-06` Option A).

### 14.3 Complete Integrated 213-Table Master Schema Register (`2A-T01` through `2F-T36`)

> **Register Discipline:** Every row below is a concise index entry verified directly against the six separate Stage 2 files (`2A`: 37, `2B`: 20, `2C`: 54, `2D`: 65, `2E`: 1, `2F`: 36; **Total = 213**, `0` duplicate IDs, `0` duplicate names). For the **20** existing tables amended by Package 2F, the original package/table identity is preserved with a concise pointer to `Package 2F §11` (**never listed as new tables**). `Hybrid` is recorded as a scope variant of `Account-Scoped`, not a sixth primary class; `2D-T51`, `2D-T52`, and `2D-T56` reflect their `D-08` Option A Hybrid promotion.

| Table ID | Table Name (`facilityflow.*`) | Owning Package | Primary Scope (+ Effective Variant) | Short Functional Purpose / Module | Authoritative Source Ref | Package 2F §11 Status |
|---|---|---|---|---|---|---|
| `2A-T01` | `accounts` | `2A` | `Account-Root` | M14 Platform & Identity — Domain 1 | Package 2A §2 (Table 1) | — |
| `2A-T02` | `account_configurations` | `2A` | `Account-Scoped` | M14 Platform & Identity — Domain 1 | Package 2A §2 (Table 2) | Core #1 (`2F §11.1 #1`: config approval & dashboard toggle) |
| `2A-T03` | `account_environment_assignments` | `2A` | `Control-Plane` | Stage 0 Control Plane — Platform Operations | Package 2A §2 (Table 3) | — |
| `2A-T04` | `platform_permissions` | `2A` | `Platform-Global` | M14 Identity & RBAC — Domain 1 | Package 2A §2 (Table 4) | — |
| `2A-T05` | `roles` | `2A` | `Account-Scoped` + `Hybrid` | M14 Identity & RBAC — Domain 1 | Package 2A §2 (Table 5) | Core #2 (`2F §11.1 #2`: template lineage & release FK) |
| `2A-T06` | `role_permissions` | `2A` | `Account-Scoped` + `Hybrid` | M14 Identity & RBAC — Domain 1 | Package 2A §2 (Table 6) | Core #3 (`2F §11.1 #3`: override mode, pack & release FK) |
| `2A-T07` | `user_identities` | `2A` | `Platform-Global` | M14 Identity & RBAC — Domain 1 | Package 2A §2 (Table 7) | — |
| `2A-T08` | `user_external_identities` | `2A` | `Platform-Global` | M14 Identity & Federation — Domain 1 | Package 2A §2 (Table 8) | — |
| `2A-T09` | `account_memberships` | `2A` | `Account-Scoped` | M14 Identity & RBAC — Domain 1 | Package 2A §2 (Table 9) | Selected `D-06` #20 (`2F §11.2 #20`: `preferences_json`) |
| `2A-T10` | `user_role_assignments` | `2A` | `Account-Scoped` | M14 Identity & RBAC — Domain 1 | Package 2A §2 (Table 10) | Core #4 (`2F §11.1 #4`: portfolio/org FKs, `NUMERIC(22,6)` + currency FK) |
| `2A-T11` | `organisations` | `2A` | `Account-Scoped` | Core Organisations / M08 Vendors & Contractors — Domain 1 & 5 | Package 2A §2 (Table 11) | — |
| `2A-T12` | `organisation_roles` | `2A` | `Account-Scoped` | Core Organisations — Domain 1 | Package 2A §2 (Table 12) | — |
| `2A-T13` | `vendor_profiles` | `2A` | `Account-Owned Extension` | M08 Vendors & Contractors — Domain 5 | Package 2A §2 (Table 13) | — |
| `2A-T14` | `vendor_approved_sites` | `2A` | `Account-Scoped` | M08 Vendors & Contractors — Domain 5 | Package 2A §2 (Table 14) | — |
| `2A-T15` | `supplier_qualifications` | `2A` | `Account-Scoped` | M08 Vendors & Contractors — Domain 5 | Package 2A §2 (Table 15) | — |
| `2A-T16` | `supplier_insurance_records` | `2A` | `Account-Scoped` | M08 Vendors & Contractors — Domain 5 | Package 2A §2 (Table 16) | — |
| `2A-T17` | `supplier_performance_reviews` | `2A` | `Account-Scoped` | M08 Vendors & Contractors — Domain 5 | Package 2A §2 (Table 17) | — |
| `2A-T18` | `trusted_counterpart_links` | `2A` | `Account-Owned Extension` | Cross-Account Core — Domain 1 & Federation | Package 2A §2 (Table 18) | — |
| `2A-T19` | `contacts` | `2A` | `Account-Scoped` | Core Contacts / M03 Space & Workplace / M09 Visitors — Domain 1 | Package 2A §2 (Table 19) | — |
| `2A-T20` | `organisation_contacts` | `2A` | `Account-Scoped` | Core Organisations — Domain 1 | Package 2A §2 (Table 20) | — |
| `2A-T21` | `business_units` | `2A` | `Account-Scoped` | M14 Internal Structure — Domain 1 | Package 2A §2 (Table 21) | — |
| `2A-T22` | `departments` | `2A` | `Account-Scoped` | M14 Internal Structure / M03 Workplace — Domain 1 | Package 2A §2 (Table 22) | — |
| `2A-T23` | `cost_centres` | `2A` | `Account-Scoped` | M14 Internal Structure / Financial Governance — Domain 1 | Package 2A §2 (Table 23) | — |
| `2A-T24` | `teams` | `2A` | `Account-Scoped` | M05 Maintenance / M14 Operations — Domain 1 | Package 2A §2 (Table 24) | — |
| `2A-T25` | `team_members` | `2A` | `Account-Scoped` | M05 Maintenance / M14 Operations — Domain 1 | Package 2A §2 (Table 25) | — |
| `2A-T26` | `availability_calendars` | `2A` | `Account-Scoped` | M05 Maintenance / M14 Operations — Domain 1 | Package 2A §2 (Table 26) | — |
| `2A-T27` | `business_relationships` | `2A` | `Account-Scoped` | Optional BRM (`Business Relationships`) — Domain 6 | Package 2A §2 (Table 27) | — |
| `2A-T28` | `business_relationship_scopes` | `2A` | `Account-Scoped` | Optional BRM (`Business Relationships`) — Domain 6 | Package 2A §2 (Table 28) | — |
| `2A-T29` | `contracts` | `2A` | `Account-Scoped` | Optional Contract Management — Domain 6 | Package 2A §2 (Table 29) | — |
| `2A-T30` | `contract_parties` | `2A` | `Account-Scoped` | Optional Contract Management — Domain 6 | Package 2A §2 (Table 30) | — |
| `2A-T31` | `contract_services` | `2A` | `Account-Scoped` | Optional Contract Management — Domain 6 | Package 2A §2 (Table 31) | — |
| `2A-T32` | `contract_milestones` | `2A` | `Account-Scoped` | Optional Contract Management — Domain 6 | Package 2A §2 (Table 32) | — |
| `2A-T33` | `contract_rate_cards` | `2A` | `Account-Scoped` | Optional Contract Management — Domain 6 | Package 2A §2 (Table 33) | — |
| `2A-T34` | `collaboration_endpoints` | `2A` | `Account-Owned Extension` | Cross-Account Federation — Domain 6 / Platform | Package 2A §2 (Table 34) | — |
| `2A-T35` | `collaboration_grants` | `2A` | `Account-Scoped` | Cross-Account Federation — Domain 6 / Security | Package 2A §2 (Table 35) | — |
| `2A-T36` | `collaboration_grant_scopes` | `2A` | `Account-Scoped` | Cross-Account Federation — Domain 6 / Security | Package 2A §2 (Table 36) | — |
| `2A-T37` | `collaboration_grant_mirrors` | `2A` | `Account-Owned Extension` | Cross-Account Federation — Domain 6 / Security | Package 2A §2 (Table 37) | — |
| `2B-T01` | `property_location_lookups` | `2B` | `Account-Scoped` + `Hybrid` | M02 Portfolio & Location / M03 Space & Workplace — Domain 2 | Package 2B §2 (Table 1) | — |
| `2B-T02` | `property_portfolios` | `2B` | `Account-Scoped` | M02 Portfolio & Location Management — Domain 2 | Package 2B §2 (Table 2) | — |
| `2B-T03` | `sites` | `2B` | `Account-Scoped` | M02 Portfolio & Location Management — Domain 1 / 2 | Package 2B §2 (Table 3) | — |
| `2B-T04` | `portfolio_site_memberships` | `2B` | `Account-Scoped` | M02 Portfolio & Location Management — Domain 2 | Package 2B §2 (Table 4) | — |
| `2B-T05` | `property_role_assignments` | `2B` | `Account-Scoped` | M02 Property Governance & Portfolio Management — Domain 2 | Package 2B §2 (Table 5) | — |
| `2B-T06` | `location_nodes` | `2B` | `Account-Scoped` | M02 Portfolio & Location / M03 Space & Workplace — Domain 2 | Package 2B §2 (Table 6) | — |
| `2B-T07` | `location_building_profiles` | `2B` | `Account-Scoped` | M02 Portfolio & Location Management — Domain 2 | Package 2B §2 (Table 7) | — |
| `2B-T08` | `location_floor_profiles` | `2B` | `Account-Scoped` | M02 Portfolio & Location Management — Domain 2 | Package 2B §2 (Table 8) | — |
| `2B-T09` | `location_zone_profiles` | `2B` | `Account-Scoped` | M02 Portfolio & Location Management — Domain 2 | Package 2B §2 (Table 9) | — |
| `2B-T10` | `location_space_profiles` | `2B` | `Account-Scoped` | M02 Portfolio & Location / M03 Space & Workplace — Domain 2 | Package 2B §2 (Table 10) | — |
| `2B-T11` | `location_room_profiles` | `2B` | `Account-Scoped` | M02 Portfolio & Location / M03 Space & Workplace — Domain 2 | Package 2B §2 (Table 11) | — |
| `2B-T12` | `location_history` | `2B` | `Account-Scoped` | M02 Portfolio & Location Management — Domain 2 | Package 2B §2 (Table 12) | — |
| `2B-T13` | `floor_plans` | `2B` | `Account-Scoped` | M02 Portfolio & Location / M03 Space & Workplace — Domain 2 | Package 2B §2 (Table 13) | — |
| `2B-T14` | `spatial_map_features` | `2B` | `Account-Scoped` | M02 Portfolio & Location / M03 Space & Workplace — Domain 2 | Package 2B §2 (Table 14) | — |
| `2B-T15` | `occupancy_arrangements` | `2B` | `Account-Scoped` | M02 Portfolio & Location / M03 Space & Workplace — Domain 2 | Package 2B §2 (Table 15) | — |
| `2B-T16` | `occupancy_premises_links` | `2B` | `Account-Scoped` | M02 Portfolio & Location / M03 Space & Workplace — Domain 2 | Package 2B §2 (Table 16) | — |
| `2B-T17` | `occupancy_termination_reviews` | `2B` | `Account-Scoped` | M02 Portfolio & Location / M03 Space & Workplace — Domain 2 | Package 2B §2 (Table 17) | — |
| `2B-T18` | `occupancy_overlap_exceptions` | `2B` | `Account-Scoped` | M02 Portfolio & Location / M03 Space & Workplace — Domain 2 | Package 2B §2 (Table 18) | — |
| `2B-T19` | `occupants` | `2B` | `Account-Scoped` | M03 Space & Workplace Management — Domain 2 | Package 2B §2 (Table 19) | — |
| `2B-T20` | `space_assignments` | `2B` | `Account-Scoped` | M03 Space & Workplace Management — Domain 2 | Package 2B §2 (Table 20) | — |
| `2C-T01` | `operational_core_lookups` | `2C` | `Account-Scoped` + `Hybrid` | M01–M05 Operational Core — Shared Lookups | Package 2C §2 (Table 1) | — |
| `2C-T02` | `dashboard_profiles` | `2C` | `Account-Scoped` + `Hybrid` | M01 Dashboard & Command Centre — Domain 6 | Package 2C §2 (Table 2) | Core #5 (`2F §11.1 #5`: template lineage & release FK) |
| `2C-T03` | `dashboard_widgets` | `2C` | `Account-Scoped` + `Hybrid` | M01 Dashboard & Command Centre — Domain 6 | Package 2C §2 (Table 3) | — |
| `2C-T04` | `metric_definitions` | `2C` | `Account-Scoped` + `Hybrid` | M01 Dashboard & Command Centre / M13 Reports & Analytics — Domain 6 | Package 2C §2 (Table 4) | Core #6 (`2F §11.1 #6`: `formula_ast_json`, lineage & release FK) |
| `2C-T05` | `metric_measurements` | `2C` | `Account-Scoped` | M01 Dashboard & Command Centre / M13 Reports & Analytics — Domain 6 | Package 2C §2 (Table 5) | — |
| `2C-T06` | `saved_views` | `2C` | `Account-Scoped` | M01 Cross-Module Saved Filters & Views — Domain 6 | Package 2C §2 (Table 6) | Core #7 (`2F §11.1 #7`: `custom_entity_definition_id` & release FK) |
| `2C-T07` | `saved_view_shares` | `2C` | `Account-Scoped` | M01 Cross-Module Saved Filters & Views — Domain 6 | Package 2C §2 (Table 7) | — |
| `2C-T08` | `notifications` | `2C` | `Account-Scoped` | M01 My Work / Role Home & Cross-Module Alerts — Domain 6 | Package 2C §2 (Table 8) | — |
| `2C-T09` | `reservation_policies` | `2C` | `Account-Scoped` | M03 Space & Workplace Management — Domain 2 | Package 2C §2 (Table 9) | — |
| `2C-T10` | `reservations` | `2C` | `Account-Scoped` | M03 Space & Workplace Management — Domain 2 | Package 2C §2 (Table 10) | Core #15 (`2F §11.1 #15` / `§11.3 #1`: `D-08` Hybrid FK conversion) |
| `2C-T11` | `reservation_attendees` | `2C` | `Account-Scoped` | M03 Space & Workplace Management — Domain 2 | Package 2C §2 (Table 11) | — |
| `2C-T12` | `reservation_services` | `2C` | `Account-Scoped` | M03 Space & Workplace Management — Domain 2 | Package 2C §2 (Table 12) | — |
| `2C-T13` | `reservation_checkin_events` | `2C` | `Account-Scoped` | M03 Space & Workplace Management / M09 Workplace Services — Domain 2 | Package 2C §2 (Table 13) | — |
| `2C-T14` | `move_requests` | `2C` | `Account-Scoped` | M03 Space & Workplace Management / M10 Capital Projects — Domain 2 | Package 2C §2 (Table 14) | — |
| `2C-T15` | `move_tasks` | `2C` | `Account-Scoped` | M03 Space & Workplace Management / M10 Capital Projects — Domain 2 | Package 2C §2 (Table 15) | — |
| `2C-T16` | `move_items` | `2C` | `Account-Scoped` | M03 Space & Workplace Management / M10 Capital Projects — Domain 2 | Package 2C §2 (Table 16) | — |
| `2C-T17` | `cleaning_regimes` | `2C` | `Account-Scoped` | M03 Space & Workplace Management — Domain 2 | Package 2C §2 (Table 17) | — |
| `2C-T18` | `asset_categories` | `2C` | `Account-Scoped` + `Hybrid` | M04 Asset Management — Domain 3 | Package 2C §2 (Table 18) | — |
| `2C-T19` | `assets` | `2C` | `Account-Scoped` | M04 Asset Management — Domain 3 | Package 2C §2 (Table 19) | — |
| `2C-T20` | `asset_status_history` | `2C` | `Account-Scoped` | M04 Asset Management — Domain 3 | Package 2C §2 (Table 20) | — |
| `2C-T21` | `asset_location_history` | `2C` | `Account-Scoped` | M04 Asset Management — Domain 3 | Package 2C §2 (Table 21) | — |
| `2C-T22` | `asset_technical_specs` | `2C` | `Account-Scoped` | M04 Asset Management — Domain 3 | Package 2C §2 (Table 22) | — |
| `2C-T23` | `asset_warranty_records` | `2C` | `Account-Scoped` | M04 Asset Management — Domain 3 | Package 2C §2 (Table 23) | — |
| `2C-T24` | `asset_financial_records` | `2C` | `Account-Scoped` | M04 Asset Management — Domain 3 | Package 2C §2 (Table 24) | — |
| `2C-T25` | `asset_failure_events` | `2C` | `Account-Scoped` | M04 Asset Management / M05 Maintenance — Domain 3 | Package 2C §2 (Table 25) | — |
| `2C-T26` | `asset_reliability_profiles` | `2C` | `Account-Scoped` | M04 Asset Management — Domain 3 | Package 2C §2 (Table 26) | — |
| `2C-T27` | `asset_insurance_records` | `2C` | `Account-Scoped` | M04 Asset Management — Domain 3 | Package 2C §2 (Table 27) | — |
| `2C-T28` | `meters` | `2C` | `Account-Scoped` | M04 Asset Management / M12 Sustainability & Energy — Domain 3 | Package 2C §2 (Table 28) | — |
| `2C-T29` | `meter_readings` | `2C` | `Account-Scoped` | M04 Asset Management / M12 Sustainability & Energy — Domain 3 | Package 2C §2 (Table 29) | — |
| `2C-T30` | `sla_policies` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance — Domain 6 | Package 2C §2 (Table 30) | — |
| `2C-T31` | `service_catalogue_items` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance / M09 Workplace Services — Domain 3 | Package 2C §2 (Table 31) | Core #16 (`2F §11.1 #16` / `§11.3 #2`: `D-08` Hybrid FK conversion) |
| `2C-T32` | `service_catalogue_item_sites` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance / M09 Workplace Services — Domain 3 | Package 2C §2 (Table 32) | — |
| `2C-T33` | `service_requests` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance / M09 Workplace Services — Domain 3 | Package 2C §2 (Table 33) | — |
| `2C-T34` | `service_request_status_history` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance — Domain 3 | Package 2C §2 (Table 34) | — |
| `2C-T35` | `service_request_approvals` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance — Domain 3 | Package 2C §2 (Table 35) | Core #17 (`2F §11.1 #17` / `§11.3 #3`: `D-08` Hybrid FK conversion) |
| `2C-T36` | `work_orders` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance — Domain 3 | Package 2C §2 (Table 36) | — |
| `2C-T37` | `work_order_tasks` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance — Domain 3 | Package 2C §2 (Table 37) | — |
| `2C-T38` | `work_order_assignments` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance — Domain 3 | Package 2C §2 (Table 38) | — |
| `2C-T39` | `work_order_labor` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance — Domain 3 | Package 2C §2 (Table 39) | — |
| `2C-T40` | `work_order_materials` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance / M07 Inventory & Procurement — Domain 3 | Package 2C §2 (Table 40) | — |
| `2C-T41` | `work_order_cost_lines` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance / M07 Procurement & Finance — Domain 3 | Package 2C §2 (Table 41) | — |
| `2C-T42` | `work_order_failure_analysis` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance / M04 Asset Reliability — Domain 3 | Package 2C §2 (Table 42) | — |
| `2C-T43` | `work_order_quality_reviews` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance — Domain 3 | Package 2C §2 (Table 43) | — |
| `2C-T44` | `work_order_status_history` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance — Domain 3 | Package 2C §2 (Table 44) | — |
| `2C-T45` | `work_order_sla_events` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance — Domain 3 | Package 2C §2 (Table 45) | — |
| `2C-T46` | `job_plans` | `2C` | `Account-Scoped` + `Hybrid` | M05 Service Desk & Maintenance — Domain 3 | Package 2C §2 (Table 46) | — |
| `2C-T47` | `job_plan_tasks` | `2C` | `Account-Scoped` + `Hybrid` | M05 Service Desk & Maintenance — Domain 3 | Package 2C §2 (Table 47) | — |
| `2C-T48` | `pm_plans` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance — Domain 3 | Package 2C §2 (Table 48) | — |
| `2C-T49` | `pm_schedules` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance — Domain 3 | Package 2C §2 (Table 49) | — |
| `2C-T50` | `pm_plan_targets` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance — Domain 3 | Package 2C §2 (Table 50) | — |
| `2C-T51` | `pm_occurrences` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance — Domain 3 | Package 2C §2 (Table 51) | — |
| `2C-T52` | `maintenance_routes` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance — Domain 3 | Package 2C §2 (Table 52) | — |
| `2C-T53` | `maintenance_route_stops` | `2C` | `Account-Scoped` | M05 Service Desk & Maintenance — Domain 3 | Package 2C §2 (Table 53) | — |
| `2C-T54` | `fm_commercial_execution_extensions` | `2C` | `Account-Owned Extension` | M05 Service Desk & Maintenance — Cross-Account FM Privacy Extension | Package 2C §2 (Table 54) | — |
| `2D-T01` | `enterprise_module_lookups` | `2D` | `Account-Scoped` + `Hybrid` | M06–M14 Enterprise Modules — Shared Lookups | Package 2D §2 (Table 1) | — |
| `2D-T02` | `inspection_templates` | `2D` | `Account-Scoped` + `Hybrid` | M06 Inspections & Compliance — Domain 4 | Package 2D §2 (Table 2) | — |
| `2D-T03` | `inspection_template_items` | `2D` | `Account-Scoped` + `Hybrid` | M06 Inspections & Compliance — Domain 4 | Package 2D §2 (Table 3) | — |
| `2D-T04` | `inspection_schedules` | `2D` | `Account-Scoped` | M06 Inspections & Compliance — Domain 4 | Package 2D §2 (Table 4) | — |
| `2D-T05` | `inspections` | `2D` | `Account-Scoped` | M06 Inspections & Compliance — Domain 4 | Package 2D §2 (Table 5) | — |
| `2D-T06` | `inspection_responses` | `2D` | `Account-Scoped` | M06 Inspections & Compliance — Domain 4 | Package 2D §2 (Table 6) | — |
| `2D-T07` | `corrective_actions` | `2D` | `Account-Scoped` | M06 Inspections & Compliance — Domain 4 | Package 2D §2 (Table 7) | — |
| `2D-T08` | `compliance_obligations` | `2D` | `Account-Scoped` | M06 Inspections & Compliance — Domain 4 | Package 2D §2 (Table 8) | — |
| `2D-T09` | `inventory_items` | `2D` | `Account-Scoped` | M07 Inventory & Procurement — Domain 5 | Package 2D §2 (Table 9) | — |
| `2D-T10` | `storerooms` | `2D` | `Account-Scoped` | M07 Inventory & Procurement — Domain 5 | Package 2D §2 (Table 10) | — |
| `2D-T11` | `inventory_balances` | `2D` | `Account-Scoped` | M07 Inventory & Procurement — Domain 5 | Package 2D §2 (Table 11) | — |
| `2D-T12` | `inventory_transactions` | `2D` | `Account-Scoped` | M07 Inventory & Procurement — Domain 5 | Package 2D §2 (Table 12) | — |
| `2D-T13` | `purchase_requisitions` | `2D` | `Account-Scoped` | M07 Inventory & Procurement — Domain 5 | Package 2D §2 (Table 13) | Core #18 (`2F §11.1 #18` / `§11.3 #4`: `D-08` Hybrid FK conversion) |
| `2D-T14` | `requisition_lines` | `2D` | `Account-Scoped` | M07 Inventory & Procurement — Domain 5 | Package 2D §2 (Table 14) | — |
| `2D-T15` | `purchase_orders` | `2D` | `Account-Scoped` | M07 Inventory & Procurement — Domain 5 | Package 2D §2 (Table 15) | — |
| `2D-T16` | `purchase_order_lines` | `2D` | `Account-Scoped` | M07 Inventory & Procurement — Domain 5 | Package 2D §2 (Table 16) | — |
| `2D-T17` | `goods_receipts` | `2D` | `Account-Scoped` | M07 Inventory & Procurement — Domain 5 | Package 2D §2 (Table 17) | — |
| `2D-T18` | `goods_receipt_lines` | `2D` | `Account-Scoped` | M07 Inventory & Procurement — Domain 5 | Package 2D §2 (Table 18) | — |
| `2D-T19` | `supplier_invoices` | `2D` | `Account-Scoped` | M08 Vendors, Contracts & Service Providers — Domain 5 | Package 2D §2 (Table 19) | — |
| `2D-T20` | `supplier_invoice_lines` | `2D` | `Account-Scoped` | M08 Vendors, Contracts & Service Providers — Domain 5 | Package 2D §2 (Table 20) | — |
| `2D-T21` | `visitors` | `2D` | `Account-Scoped` | M09 Workplace Services — Domain 2 | Package 2D §2 (Table 21) | — |
| `2D-T22` | `visitor_events` | `2D` | `Account-Scoped` | M09 Workplace Services — Domain 2 | Package 2D §2 (Table 22) | — |
| `2D-T23` | `projects` | `2D` | `Account-Scoped` | M10 Projects & Capital Works — Domain 6 | Package 2D §2 (Table 23) | — |
| `2D-T24` | `project_tasks` | `2D` | `Account-Scoped` | M10 Projects & Capital Works — Domain 6 | Package 2D §2 (Table 24) | — |
| `2D-T25` | `project_milestones` | `2D` | `Account-Scoped` | M10 Projects & Capital Works — Domain 6 | Package 2D §2 (Table 25) | — |
| `2D-T26` | `project_budget_lines` | `2D` | `Account-Scoped` | M10 Projects & Capital Works — Domain 6 | Package 2D §2 (Table 26) | — |
| `2D-T27` | `project_risks` | `2D` | `Account-Scoped` | M10 Projects & Capital Works — Domain 6 | Package 2D §2 (Table 27) | — |
| `2D-T28` | `project_change_requests` | `2D` | `Account-Scoped` | M10 Projects & Capital Works — Domain 6 | Package 2D §2 (Table 28) | — |
| `2D-T29` | `risk_assessments` | `2D` | `Account-Scoped` | M11 Safety & Risk Management — Domain 4 | Package 2D §2 (Table 29) | — |
| `2D-T30` | `risk_controls` | `2D` | `Account-Scoped` | M11 Safety & Risk Management — Domain 4 | Package 2D §2 (Table 30) | — |
| `2D-T31` | `permits_to_work` | `2D` | `Account-Scoped` | M11 Safety & Risk Management — Domain 4 | Package 2D §2 (Table 31) | — |
| `2D-T32` | `work_order_permits` | `2D` | `Account-Scoped` | M11 Safety & Risk Management / M05 Maintenance — Domain 4 | Package 2D §2 (Table 32) | — |
| `2D-T33` | `emergency_plans` | `2D` | `Account-Scoped` | M11 Safety & Risk Management — Domain 4 | Package 2D §2 (Table 33) | — |
| `2D-T34` | `incidents` | `2D` | `Account-Scoped` | M11 Safety & Risk Management — Domain 4 | Package 2D §2 (Table 34) | — |
| `2D-T35` | `incident_witnesses` | `2D` | `Account-Scoped` | M11 Safety & Risk Management — Domain 4 | Package 2D §2 (Table 35) | — |
| `2D-T36` | `incident_actions` | `2D` | `Account-Scoped` | M11 Safety & Risk Management — Domain 4 | Package 2D §2 (Table 36) | — |
| `2D-T37` | `utility_tariffs` | `2D` | `Account-Scoped` | M12 Energy & Sustainability — Domain 6 | Package 2D §2 (Table 37) | — |
| `2D-T38` | `utility_emission_factors` | `2D` | `Account-Scoped` + `Hybrid` | M12 Energy & Sustainability — Domain 6 | Package 2D §2 (Table 38) | — |
| `2D-T39` | `utility_bills` | `2D` | `Account-Scoped` | M12 Energy & Sustainability — Domain 6 | Package 2D §2 (Table 39) | — |
| `2D-T40` | `energy_interval_readings` | `2D` | `Account-Scoped` | M12 Energy & Sustainability — Domain 6 | Package 2D §2 (Table 40) | — |
| `2D-T41` | `sustainability_targets` | `2D` | `Account-Scoped` | M12 Energy & Sustainability — Domain 6 | Package 2D §2 (Table 41) | — |
| `2D-T42` | `report_definitions` | `2D` | `Account-Scoped` + `Hybrid` | M13 Reports & Analytics — Domain 6 | Package 2D §2 (Table 42) | Core #8 (`2F §11.1 #8`: custom entity, FLS export, lineage & release FK) |
| `2D-T43` | `report_schedules` | `2D` | `Account-Scoped` | M13 Reports & Analytics — Domain 6 | Package 2D §2 (Table 43) | — |
| `2D-T44` | `report_export_runs` | `2D` | `Account-Scoped` | M13 Reports & Analytics — Domain 6 | Package 2D §2 (Table 44) | — |
| `2D-T45` | `audit_logs` | `2D` | `Account-Scoped` | M14 Administration & Shared Governance — Domain 6 | Package 2D §2 (Table 45) | — |
| `2D-T46` | `retention_policies` | `2D` | `Account-Scoped` + `Hybrid` | M14 Administration & Governance — Domain 6 | Package 2D §2 (Table 46) | — |
| `2D-T47` | `legal_holds` | `2D` | `Account-Scoped` | M14 Administration & Governance — Domain 6 | Package 2D §2 (Table 47) | — |
| `2D-T48` | `workflow_definitions` | `2D` | `Account-Scoped` + `Hybrid` | M14 Administration & Workflows — Domain 6 | Package 2D §2 (Table 48) | Core #9 (`2F §11.1 #9`: `in_flight_policy`, lineage & release FK) |
| `2D-T49` | `workflow_runs` | `2D` | `Account-Scoped` | M14 Administration & Workflows — Domain 6 | Package 2D §2 (Table 49) | Core #10 (`2F §11.1 #10`: `config_release_id` provenance FK) |
| `2D-T50` | `workflow_run_events` | `2D` | `Account-Scoped` | M14 Administration & Workflows — Domain 6 | Package 2D §2 (Table 50) | — |
| `2D-T51` | `approval_policies` | `2D` | `Account-Scoped` + `Hybrid` *(promoted via `D-08`)* | M14 Administration & Approvals — Domain 6 | Package 2D §2 (Table 51) | Core #11 (`2F §11.1 #11`: `D-08` Hybrid promotion, split rev UQs & lineage) |
| `2D-T52` | `approval_steps` | `2D` | `Account-Scoped` + `Hybrid` *(promoted via `D-08`)* | M14 Administration & Approvals — Domain 6 | Package 2D §2 (Table 52) | Core #12 (`2F §11.1 #12` / `§11.3 #7`: `D-08` Hybrid, escalation & guards) |
| `2D-T53` | `approval_decisions` | `2D` | `Account-Scoped` | M14 Administration & Approvals — Domain 6 | Package 2D §2 (Table 53) | Core #19 (`2F §11.1 #19` / `§11.3 #5–#6`: `D-08` 2 Hybrid FK conversions) |
| `2D-T54` | `integration_endpoints` | `2D` | `Account-Scoped` | M14 Administration & Integrations — Domain 6 | Package 2D §2 (Table 54) | — |
| `2D-T55` | `integration_runs` | `2D` | `Account-Scoped` | M14 Administration & Integrations — Domain 6 | Package 2D §2 (Table 55) | — |
| `2D-T56` | `custom_field_definitions` | `2D` | `Account-Scoped` + `Hybrid` *(promoted via `D-08`)* | M14 Administration & Extensibility — Domain 6 | Package 2D §2 (Table 56) | Core #13 (`2F §11.1 #13`: `D-08` Hybrid, 10 types, AST & lineage) |
| `2D-T57` | `custom_field_values` | `2D` | `Account-Scoped` | M14 Administration & Extensibility — Domain 6 | Package 2D §2 (Table 57) | Core #14 (`2F §11.1 #14` / `§11.3 #8`: `D-08` Hybrid FK + typed cols/indexes) |
| `2D-T58` | `data_import_jobs` | `2D` | `Account-Scoped` | M14 Administration & Data Governance — Domain 6 | Package 2D §2 (Table 58) | — |
| `2D-T59` | `knowledge_articles` | `2D` | `Account-Scoped` + `Hybrid` | M14 Administration & M09 Workplace Self-Service — Domain 6 | Package 2D §2 (Table 59) | — |
| `2D-T60` | `documents` | `2D` | `Account-Scoped` | Cross-Cutting Documents & Records — Domain 6 | Package 2D §2 (Table 60) | — |
| `2D-T61` | `document_versions` | `2D` | `Account-Scoped` | Cross-Cutting Documents & Records — Domain 6 | Package 2D §2 (Table 61) | — |
| `2D-T62` | `document_sets` | `2D` | `Account-Scoped` | Cross-Cutting Documents & Records — Domain 6 | Package 2D §2 (Table 62) | — |
| `2D-T63` | `document_set_items` | `2D` | `Account-Scoped` | Cross-Cutting Documents & Records — Domain 6 | Package 2D §2 (Table 63) | — |
| `2D-T64` | `document_links` | `2D` | `Account-Scoped` | Cross-Cutting Documents & Collaboration — Domain 6 | Package 2D §2 (Table 64) | — |
| `2D-T65` | `comments` | `2D` | `Account-Scoped` | Cross-Cutting Collaboration — Domain 6 | Package 2D §2 (Table 65) | — |
| `2E-T01` | `iso_currencies` | `2E` | `Platform-Global` | Platform Reference — Central ISO 4217 Currency Register (`MC-03`) | Package 2E §7.4 (`2E-T01`) | — |
| `2F-T01` | `config_schema_compatibility` | `2F` | `Platform-Global` | G1 · Artifact JSON schema & compatibility registry | Package 2F §3 (`2F-T01`) | New (`2F v1.7`) |
| `2F-T02` | `config_change_sets` | `2F` | `Account-Scoped` | G1 · Draft configuration change sets (branch/workspace) | Package 2F §3 (`2F-T02`) | New (`2F v1.7`) |
| `2F-T03` | `config_artifact_versions` | `2F` | `Account-Scoped` | G1 · Immutable account-scoped artifact snapshots & lineage | Package 2F §3 (`2F-T03`) | New (`2F v1.7`) |
| `2F-T04` | `config_releases` | `2F` | `Account-Scoped` | G1 · Immutable atomic configuration release headers | Package 2F §3 (`2F-T04`) | New (`2F v1.7`) |
| `2F-T05` | `config_release_items` | `2F` | `Account-Scoped` | G1 · Complete self-contained release manifest items | Package 2F §3 (`2F-T05`) | New (`2F v1.7`) |
| `2F-T06` | `config_dependencies` | `2F` | `Account-Scoped` | G1 · Cross-artifact dependency graph for publish/archive safety | Package 2F §3 (`2F-T06`) | New (`2F v1.7`) |
| `2F-T07` | `config_validation_runs` | `2F` | `Account-Scoped` | G1 · Pre-publish validation & simulation run records | Package 2F §3 (`2F-T07`) | New (`2F v1.7`) |
| `2F-T08` | `config_approvals` | `2F` | `Account-Scoped` | G1 · Dual-control SoD configuration approval records | Package 2F §3 (`2F-T08`) | New (`2F v1.7`) |
| `2F-T09` | `account_active_config_releases` | `2F` | `Account-Scoped` | G1 · Per-account atomic active configuration release pointer | Package 2F §3 (`2F-T09`) | New (`2F v1.7`) |
| `2F-T10` | `config_release_events` | `2F` | `Account-Scoped` *(Append-Only)* | G1 · Append-only configuration publish/rollback event ledger | Package 2F §3 (`2F-T10`) | New (`2F v1.7`) |
| `2F-T11` | `config_template_packs` | `2F` | `Account-Scoped` + `Hybrid` | G2 · Platform template packs & immutable account adoption snapshots | Package 2F §4 (`2F-T11`) | New (`2F v1.7`) |
| `2F-T12` | `config_template_pack_items` | `2F` | `Account-Scoped` + `Hybrid` | G2 · Template pack artifact item payloads (parent-scope parity) | Package 2F §4 (`2F-T12`) | New (`2F v1.7`) |
| `2F-T13` | `config_transfer_jobs` | `2F` | `Account-Scoped` | G2 · Signed secret-free `.ffconfig` export/import transfer jobs | Package 2F §4 (`2F-T13`) | New (`2F v1.7`) |
| `2F-T14` | `permission_sets` | `2F` | `Account-Scoped` + `Hybrid` | G3 · Reusable additive/composable permission sets | Package 2F §5 (`2F-T14`) | New (`2F v1.7`) |
| `2F-T15` | `permission_set_grants` | `2F` | `Account-Scoped` + `Hybrid` | G3 · Granular permission-set grants (allow/deny, parent-scope parity) | Package 2F §5 (`2F-T15`) | New (`2F v1.7`) |
| `2F-T16` | `user_permission_set_assignments` | `2F` | `Account-Scoped` | G3 · Scoped, delegated & temporary user permission-set assignments | Package 2F §5 (`2F-T16`) | New (`2F v1.7`) |
| `2F-T17` | `field_permission_policies` | `2F` | `Account-Scoped` | G3 · Server-enforced Field-Level Security & bounded masking policies | Package 2F §5 (`2F-T17`) | New (`2F v1.7`) |
| `2F-T18` | `screen_action_permissions` | `2F` | `Account-Scoped` | G3 · Screen route & discrete action allow/deny permission rules | Package 2F §5 (`2F-T18`) | New (`2F v1.7`) |
| `2F-T19` | `sod_conflict_rules` | `2F` | `Account-Scoped` + `Hybrid` | G3 · Enterprise Separation of Duties (SoD) conflict rules | Package 2F §5 (`2F-T19`) | New (`2F v1.7`) |
| `2F-T20` | `platform_entity_registry` | `2F` | `Platform-Global` | G4 · Platform registry of all 177 core CAFM/IWMS entities | Package 2F §6 (`2F-T20`) | New (`2F v1.7`) |
| `2F-T21` | `platform_widget_registry` | `2F` | `Platform-Global` | G4 · Platform registry of safe declarative UI widget types | Package 2F §6 (`2F-T21`) | New (`2F v1.7`) |
| `2F-T22` | `form_definitions` | `2F` | `Account-Scoped` + `Hybrid` | G4 · Metadata-driven form definitions & safe AST visibility rules | Package 2F §6 (`2F-T22`) | New (`2F v1.7`) |
| `2F-T23` | `page_layout_definitions` | `2F` | `Account-Scoped` + `Hybrid` | G4 · Role-aware page & workspace layout definitions | Package 2F §6 (`2F-T23`) | New (`2F v1.7`) |
| `2F-T24` | `navigation_config_overrides` | `2F` | `Account-Scoped` | G4 · Account navigation labels, ordering & visibility overrides | Package 2F §6 (`2F-T24`) | New (`2F v1.7`) |
| `2F-T25` | `custom_entity_definitions` | `2F` | `Account-Scoped` + `Hybrid` | G5 · Module-anchored (M01–M14) custom entity schema definitions | Package 2F §7 (`2F-T25`) | New (`2F v1.7`) |
| `2F-T26` | `custom_entity_records` | `2F` | `Account-Scoped` | G5 · Account-scoped custom entity data records (zero runtime DDL) | Package 2F §7 (`2F-T26`) | New (`2F v1.7`) |
| `2F-T27` | `custom_entity_field_indexes` | `2F` | `Account-Scoped` | G5 · Typed selective B-tree index projections for custom entities | Package 2F §7 (`2F-T27`) | New (`2F v1.7`) |
| `2F-T28` | `custom_entity_relationships` | `2F` | `Account-Scoped` | G5 · Governed 9-target typed composite-FK custom entity links (`D-07`) | Package 2F §7 (`2F-T28`) | New (`2F v1.7`) |
| `2F-T29` | `business_rule_definitions` | `2F` | `Account-Scoped` + `Hybrid` | G6 · Safe typed-AST business validation & defaulting rules | Package 2F §8 (`2F-T29`) | New (`2F v1.7`) |
| `2F-T30` | `automation_definitions` | `2F` | `Account-Scoped` + `Hybrid` | G6 · Event/schedule automation definitions & safe AST triggers | Package 2F §8 (`2F-T30`) | New (`2F v1.7`) |
| `2F-T31` | `automation_runs` | `2F` | `Account-Scoped` | G6 · Automation execution run state & causation-depth tracking | Package 2F §8 (`2F-T31`) | New (`2F v1.7`) |
| `2F-T32` | `automation_run_events` | `2F` | `Account-Scoped` *(Append-Only)* | G6 · Append-only step telemetry ledger for automation runs | Package 2F §8 (`2F-T32`) | New (`2F v1.7`) |
| `2F-T33` | `automation_dead_letters` | `2F` | `Account-Scoped` | G6 · Administrator-managed automation dead-letter queue & replay | Package 2F §8 (`2F-T33`) | New (`2F v1.7`) |
| `2F-T34` | `execution_job_queue` | `2F` | `Account-Scoped` | G6 · Portable PostgreSQL transactional outbox & lease-fenced queue | Package 2F §8 (`2F-T34`) | New (`2F v1.7`) |
| `2F-T35` | `document_templates` | `2F` | `Account-Scoped` + `Hybrid` | G7 · Logic-less versioned PDF/HTML document templates | Package 2F §9 (`2F-T35`) | New (`2F v1.7`) |
| `2F-T36` | `notification_templates` | `2F` | `Account-Scoped` + `Hybrid` | G7 · Logic-less multi-channel notification templates | Package 2F §9 (`2F-T36`) | New (`2F v1.7`) |

### 14.4 Existing-Table 20-Table Amendment Overlay (`19 Core + 1 Selected D-06 = 20`) & Deferred Exclusions

> **Exact Amendment Arithmetic:** **`19` Core Amendments (`D-08` Option A, `Package 2F §11.1`) + `1` Selected `D-06` Conditional Amendment (`2A-T09`, `Package 2F §11.2`) = `20` Distinct Existing Tables Affected.** Every row modifies an already-counted table in `Packages 2A`, `2C`, or `2D` and adds **`0`** tables to the 213-table register (`+60` columns, `+33` new FKs, `8` inbound 2-col→1-col Hybrid FK conversions).

#### A. Complete 20-Table Existing-Schema Amendment Index

| # | Original Package / Table ID & Name | Reason for Amendment | Type of Change | Authoritative Pointer (`Package 2F §11`) | Changes Table Count? |
|---:|---|---|---|---|---|
| 1 | `2A-T02` `account_configurations` | Dual-control config approval policy (`D-05` Option A) & user dashboard personalisation toggle | Field (`+2` cols, `CHECK`) · Governance | `Package 2F §11.1 #1` | **No** |
| 2 | `2A-T05` `roles` | Template lineage (`source_template_id`, `template_pack_id`), `override_mode`, & `published_release_id` | Field (`+5` cols) · FK (`+3`: 2 Hybrid, 1 comp) · Guards | `Package 2F §11.1 #2` | **No** |
| 3 | `2A-T06` `role_permissions` | Template pack provenance, `override_mode`, & release binding for governed role grants | Field (`+3` cols) · FK (`+2`: 1 Hybrid, 1 comp) · Guard | `Package 2F §11.1 #3` | **No** |
| 4 | `2A-T10` `user_role_assignments` | Hierarchical `portfolio_id`/`organisation_id` scoping + `approval_limit NUMERIC(22,6)` & `iso_currencies` FK (`MC-01/02A/03`) | Field (`+3` cols, `1` type upgrade) · FK (`+3`) · Permissions | `Package 2F §11.1 #4` | **No** |
| 5 | `2C-T02` `dashboard_profiles` | Template lineage, `override_mode`, & `published_release_id` (staged drafts in `2F-T03`) | Field (`+5` cols) · FK (`+3`: 2 Hybrid, 1 comp) · Guards | `Package 2F §11.1 #5` | **No** |
| 6 | `2C-T04` `metric_definitions` | Safe typed AST `formula_ast_json` (`ADR-NC-04`), template lineage & release binding (preserves rev UQs) | Field (`+6` cols) · FK (`+3`: 2 Hybrid, 1 comp) · Guards | `Package 2F §11.1 #6` | **No** |
| 7 | `2C-T06` `saved_views` | Custom-entity targeting (`2F-T25`) & release binding for Layer-2 governed role-default views | Field (`+2` cols) · FK (`+2`: 1 Hybrid, 1 comp) · Guard | `Package 2F §11.1 #7` | **No** |
| 8 | `2D-T42` `report_definitions` | Custom-entity dataset binding, FLS export enforcement flag, template lineage & release binding | Field (`+7` cols) · FK (`+4`: 3 Hybrid, 1 comp) · Guards | `Package 2F §11.1 #8` | **No** |
| 9 | `2D-T48` `workflow_definitions` | In-flight version transition policy (`in_flight_policy`), template lineage & release binding (preserves rev UQs) | Field (`+6` cols) · FK (`+3`: 2 Hybrid, 1 comp) · Lifecycle | `Package 2F §11.1 #9` | **No** |
| 10 | `2D-T49` `workflow_runs` | Immutable `config_release_id` provenance pinning at workflow run instantiation | Field (`+1` col) · FK (`+1` comp) · Lifecycle immutability | `Package 2F §11.1 #10` | **No** |
| 11 | `2D-T51` `approval_policies` | Promote to `Hybrid` (`D-08` Option A), split revision-aware UQs, template lineage & release binding | **Scope (`Pure→Hybrid`)** · Index/UQ · Field (`+5`) · FK (`+3`) · Guards | `Package 2F §11.1 #11` | **No** |
| 12 | `2D-T52` `approval_steps` | Promote to `Hybrid` (`D-08`), inbound Conv #7 (`2D-T51`), platform approver `CHECK`, SLA escalation & 4 null-safe guards | **Scope (`Pure→Hybrid`)** · Index/UQ · FK (`+2` new, `1` conv) · Guards | `Package 2F §11.1 #12` & `§11.3 #7` | **No** |
| 13 | `2D-T56` `custom_field_definitions` | Promote to `Hybrid` (`D-08`), split UQs, expand `+10` data types, `calculated_ast_json`, search/report flags & lineage | **Scope (`Pure→Hybrid`)** · Index/UQ · Field (`+8`) · FK (`+3`) · Lifecycle | `Package 2F §11.1 #13` | **No** |
| 14 | `2D-T57` `custom_field_values` | Inbound Conv #8 (`2D-T56`), typed value cols (`timestamptz`/`uuid`/`currency_code→2E-T01`), & selective B-tree indexes (`D-03`) | Field (`+3` cols) · FK (`+1` new, `1` conv) · Index · Guard | `Package 2F §11.1 #14` & `§11.3 #8` | **No** |
| 15 | `2C-T10` `reservations` | `D-08` Option A Hybrid FK Cascade: convert `(account_id, approval_policy_id)` → `approval_policies(id)` + Hybrid guard | FK (`1` conv: 2-col→1-col) · Stage 4 Hybrid Guard | `Package 2F §11.1 #15` & `§11.3 #1` | **No** |
| 16 | `2C-T31` `service_catalogue_items` | `D-08` Option A Hybrid FK Cascade: convert `(account_id, approval_policy_id)` → `approval_policies(id)` + Hybrid guard | FK (`1` conv: 2-col→1-col) · Stage 4 Hybrid Guard | `Package 2F §11.1 #16` & `§11.3 #2` | **No** |
| 17 | `2C-T35` `service_request_approvals` | `D-08` Option A Hybrid FK Cascade: convert `(account_id, approval_step_id)` → `approval_steps(id)` + Hybrid guard | FK (`1` conv: 2-col→1-col) · Stage 4 Hybrid Guard | `Package 2F §11.1 #17` & `§11.3 #3` | **No** |
| 18 | `2D-T13` `purchase_requisitions` | `D-08` Option A Hybrid FK Cascade: convert `(account_id, approval_policy_id)` → `approval_policies(id)` + Hybrid guard | FK (`1` conv: 2-col→1-col) · Stage 4 Hybrid Guard | `Package 2F §11.1 #18` & `§11.3 #4` | **No** |
| 19 | `2D-T53` `approval_decisions` | `D-08` Option A Hybrid FK Cascade: convert both `approval_policy_id` & `approval_step_id` + preserve same-policy & append-only | FK (`2` conv: 2-col→1-col) · Stage 4 Hybrid Guards | `Package 2F §11.1 #19` & `§11.3 #5–#6` | **No** |
| 20 | `2A-T09` `account_memberships` | **Selected `D-06` Option A Conditional Amendment:** add `preferences_json JSONB NOT NULL DEFAULT '{}'::jsonb` (replaces `O-3`) | Field (`+1` col) · Account-scoped UX prefs | `Package 2F §11.2 #20` | **No** |

#### B. Explicitly Excluded Deferred Optional Amendments (`4`) & Optional Tables (`3`)

| Category | Item / Existing Table ID | Disposition | Authoritative Source Ref | Included in 213-Table Core Register? |
|---|---|---|---|---|
| Deferred Optional Amendment #1 | `2A-T36` `collaboration_grant_scopes` | **Deferred (Excluded)** — optional partner custom-entity XOR & field-mask profile | `Package 2F §11.4 #1` | **No** *(table remains in 213 baseline unmodified)* |
| Deferred Optional Amendment #2 | `2B-T01` `property_location_lookups` | **Deferred (Excluded)** — optional lookup template lineage columns | `Package 2F §11.4 #2` | **No** *(table remains in 213 baseline unmodified)* |
| Deferred Optional Amendment #3 | `2C-T01` `operational_core_lookups` | **Deferred (Excluded)** — optional lookup template lineage columns | `Package 2F §11.4 #3` | **No** *(table remains in 213 baseline unmodified)* |
| Deferred Optional Amendment #4 | `2D-T01` `enterprise_module_lookups` | **Deferred (Excluded)** — optional lookup template lineage columns | `Package 2F §11.4 #4` | **No** *(table remains in 213 baseline unmodified)* |
| Deferred Optional Table `O-1` | `account_nocode_entitlements` (`Control-Plane`) | **Deferred (Excluded)** — pending separate Control-Plane expansion | `Package 2F §1.3` | **No (`0` added)** |
| Deferred Optional Table `O-2` | `custom_field_record_projections` (`Account-Scoped`) | **Deferred (Excluded)** under `D-03` Option A | `Package 2F §1.3` | **No (`0` added)** |
| Not-Selected Optional Table `O-3` | `user_preferences` (`Account-Scoped`) | **Not Selected (Excluded)** under `D-06` Option A (replaced by `2A-T09.preferences_json`) | `Package 2F §1.3` | **No (`0` added)** |

### 14.5 Recomputed Integrated 213-Table Scope, Column, Cross-Package FK & Dependency Reconciliation

All metrics below were **independently recomputed** directly from the locked `Package 2E v1.3` baseline (`§§1–5`), direct programmatic parsing of all `36` table blueprints in `Package 2F v1.7` (`0` column-table vs. FK-bullet discrepancies), and line-by-line enumeration of all `20` existing-table amendments in `Package 2F §11.1`–`§11.3` (accounting explicitly for both the `+33` newly added FKs and the `8` `D-08` Option A `2-col → 1-col` FK arity conversions across `7` referencing tables).

#### A. Integrated Delta Reconciliation (`v1.3` 177-Table Baseline → `v1.5` 213-Table Approved Integrated Register)

| Integrated Metric | `2E v1.3` Pre-2F Baseline (`177` Tables) | `Package 2F v1.7` (`36` New Tables) | `20` Existing-Table Amendments (`2F §11`) | **Integrated Stage 2 `v1.5` Total (`213` Tables)** | Audit Evidence Quality |
|---|---:|---:|---:|---:|---|
| **Target Logical Tables** | 177 | **+36** | **0** *(20 existing modified)* | **213** *(0 duplicates)* | Direct Source Count (`2A–2F`) |
| **Total Effective Columns** | 4,670 | **+753** | **+60** (`2A`: +14, `2C`: +13, `2D`: +33) | **5,483** | Recomputed Count (`2E v1.3` + `2F` direct parse) |
| **Distinct PostgreSQL FK Constraints** | 1,473 | **+267** | **+33** *(+0 net from 8 convs)* | **1,773** | Recomputed Count (`0` unresolved targets) |
| **Single-Column FKs (`1-col`)** | 780 | **+199** | **+29** (`+21` new + `8` convs `2→1`) | **1,008** | Recomputed Count |
| **Composite 2-Column FKs (`2-col`)** | 620 | **+67** | **+4** (`+12` new - `8` convs `2→1`) | **691** | Recomputed Count |
| **Composite 3-Column FKs (`3-col`)** | 73 | 0 | 0 | **73** | Recomputed Count |
| **Composite 4-Column FKs (`4-col`)** | 0 | **+1** (`2F-T03 fk_cav_parent_ver`) | 0 | **1** | Direct Source Count (`2F-T03`) |
| **Total Composite FKs (`2/3/4-col`)** | 693 | **+68** | **+4** | **765** | Recomputed Count (`691 + 73 + 1 = 765`) |
| **Total FK Column Positions** | 2,239 | **+337** (`199×1+67×2+1×4`) | **+37** (`+45` new - `8` convs) | **2,613** | Recomputed (`1,008×1+691×2+73×3+1×4 = 2,613`) |
| **Cross-Package FKs** | 1,026 | **+176** (`2F → 2A–2E`) | **+25** (`2A/2C/2D → 2A/2B/2E/2F`) | **1,227** | Recomputed Count |
| **Intra-Package FKs** | 447 | **+91** (`2F → 2F`) | **+8** (`2A`: +2, `2C`: +2, `2D`: +4) | **546** | Recomputed Count (`546 + 1,227 = 1,773`) |
| **Self-Referencing FKs** | 26 | **+14** | **+7** (`source_template_id`) | **47** | Recomputed Count |
| **Deletion Policy (`ON DELETE RESTRICT`)** | 1,473 / 1,473 | **267 / 267** | **33 / 33** *(+ 8 convs)* | **1,773 / 1,773 (100%)** | Direct Source Verification |
| **Non-FK Logical-Only UUID Columns** | 46 *(cross-account/DB)* | **+11** *(anchors/corr/ref)* | **+1** (`2D-T57.value_uuid`) | **58** *(46 + 12; tracked separately)* | Logical-Only Count (Excluded from FK Totals) |
| **Append-Only Ledger Tables** | 15 | **+2** (`2F-T10`, `2F-T32`) | 0 *(2D-T53 preserved)* | **17** | Direct Source Count |
| **Legacy `tenant_id` / `'USD'` Defaults** | 0 / 0 | **0 / 0** | **0 / 0** (`2A-T10` zero `'USD'`) | **0 / 0 (100% clean)** | Direct Source Verification |

#### B. Recomputed Integrated Five-Scope Classification Breakdown (`213 / 213 Tables`)

Per `Package 2E §3.1`, FacilityFlow retains **exactly five primary scope classes** (`Hybrid` is an `Account-Scoped` variant, not a sixth primary class). Under ratified **`D-08` Option A**, three existing `Package 2D` tables (`2D-T51 approval_policies`, `2D-T52 approval_steps`, `2D-T56 custom_field_definitions`) transition from Pure `Account-Scoped` to `Account-Scoped` + `Hybrid` (`-3` Pure, `+3` Hybrid):

| Primary Scope Class (`2E §3.1`) | Variant / Lifecycle Breakdown | Pre-2F (`177`) | `D-08` Shift | `2F v1.7` (`36`) | **Integrated `213` Total** | Owning Package Breakdown (`2A / 2B / 2C / 2D / 2E / 2F`) |
|---|---|---:|---:|---:|---:|---|
| **`Account-Root`** | `None` (`id` IS account root) | 1 | 0 | 0 | **1** | `1 / 0 / 0 / 0 / 0 / 0` (`2A-T01 accounts`) |
| **`Control-Plane`** | `None` (`account_id NOT NULL`; `O-1` deferred) | 1 | 0 | 0 | **1** | `1 / 0 / 0 / 0 / 0 / 0` (`2A-T03`) |
| **`Platform-Global`** | `None` (no `account_id`) | 4 | 0 | **+3** | **7** | `3 / 0 / 0 / 0 / 1 / 3` (`2A-T04/07/08`, `2E-T01`, `2F-T01/20/21`) |
| **`Account-Owned Extension`** | `None` (strictly private to owning account) | 5 | 0 | 0 | **5** | `4 / 0 / 1 / 0 / 0 / 0` (`2A-T13/18/34/37`, `2C-T54`) |
| **`Account-Scoped`** *(Total)* | Subtotal across Pure + Hybrid + Append-Only | 166 | 0 | **+33** | **199** | `28 / 20 / 53 / 65 / 0 / 33` |
| ↳ `Account-Scoped` (Pure) | `account_id NOT NULL` + `UQ (account_id, id)` *(incl. `2F-T10/T32` Append-Only)* | *(148)* | **(-3)** | *(+21: 19 pure + 2 AO)* | **(166)** | `26 / 19 / 46 / 54 / 0 / 21` |
| ↳ `Account-Scoped` + **`Hybrid`** | Nullable `account_id` (`NULL`=platform / `NOT NULL`=account) | *(18)* | **(+3)** | *(+12)* | **(33)** | `2 / 1 / 7 / 11 / 0 / 12` |
| **Grand Total** | **All Five Primary Scope Classes** | **177** | **0** | **+36** | **213** | **`37 / 20 / 54 / 65 / 1 / 36 = 213`** |

#### C. Recomputed Effective Foreign-Key Breakdown by Source Package (`2A`–`2F`, `213` Tables)

| Source Package | Tables | Effective Columns | Distinct PostgreSQL FKs | `1-col` | `2-col` | `3-col` | `4-col` | Total FK Positions | Intra-Pkg FKs | Cross-Pkg FKs | Self-Ref FKs | Deletion Policy |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **Package 2A** *(+`§11`)* | 37 | 796 *(782+14)* | **251** *(243+8)* | 163 | 88 | 0 | 0 | **339** | 219 | 32 | 7 | 100% `RESTRICT` |
| **Package 2B** *(unchanged)* | 20 | 615 | **181** | 80 | 80 | 21 | 0 | **303** | 42 | 139 | 4 | 100% `RESTRICT` |
| **Package 2C** *(+`§11`)* | 54 | 1,556 *(1,543+13)* | **501** *(493+8)* | 255 | 218 | 28 | 0 | **775** | 94 | 407 | 10 | 100% `RESTRICT` |
| **Package 2D** *(+`§11`)* | 65 | 1,748 *(1,715+33)* | **570** *(553+17)* | 308 | 238 | 24 | 0 | **856** | 100 | 470 | 12 | 100% `RESTRICT` |
| **Package 2E** (`2E-T01`) | 1 | 15 | **3** | 3 | 0 | 0 | 0 | **3** | 0 | 3 | 0 | 100% `RESTRICT` |
| **Package 2F** (`v1.7`) | 36 | 753 | **267** | 199 | 67 | 0 | 1 | **337** | 91 | 176 | 14 | 100% `RESTRICT` |
| **Integrated Total (`213`)** | **213** | **5,483** | **1,773** | **1,008** | **691** | **73** | **1** | **2,613** | **546** | **1,227** | **47** | **1,773 / 1,773** |

#### D. Recomputed `6 × 6` Cross-Package Foreign-Key Distribution Matrix (`Source Package → Target Package`)

| Source ↓ \ Target → | `2A` | `2B` | `2C` | `2D` | `2E` (`iso_currencies`) | `2F` (`v1.7`) | **Outgoing Cross-Pkg** | **Intra-Pkg** | **Total FKs** |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Package 2A** | *(219)* | 14 *(13+1)* | 3 | 4 | 7 *(6+1)* | **4** | **32** | 219 | **251** |
| **Package 2B** | 131 | *(42)* | 3 | 3 | 2 | **0** | **139** | 42 | **181** |
| **Package 2C** | 313 | 53 | *(94)* | 21 | 14 | **6** | **407** | 94 | **501** |
| **Package 2D** | 374 *(373+1)* | 48 | 16 | *(100)* | 21 *(20+1)* | **11** | **470** | 100 | **570** |
| **Package 2E** | 3 | 0 | 0 | 0 | *(0)* | **0** | **3** | 0 | **3** |
| **Package 2F** | **163** | **7** | **2** | **3** | **1** | *(91)* | **176** | 91 | **267** |
| **Incoming Cross-Pkg** | **984** | **122** | **24** | **31** | **45** *(42+3)* | **21** | **1,227** | **546** | **1,773** |

> **Target-Key Verification Summary:** All **267** Package 2F FKs (`176` cross-package + `91` intra-package) and all **33** newly added + **8** converted FKs from `Package 2F §11` were directly verified against locked `Packages 2A–2D`, `2E-T01`, and `2F v1.7`: **0** unresolved target tables, **0** missing target PK/`UNIQUE` constraints (`(id)`, `(currency_code)`, `(account_id, id)`, `(id, artifact_type)` on `2F-T01`, and `(account_id, id, artifact_type, logical_anchor_id)` on `2F-T03`). The `21` upstream→`2F` FKs (`2A`: 4, `2C`: 6, `2D`: 11) are all **nullable** and deploy cleanly in `DAG-01` Phase 2.

#### E. Hybrid Scope-Guard & Parent-Scope Parity Requirements (Tracked Separately from PostgreSQL FK Counts)

Because PostgreSQL composite FKs `(account_id, ref_id) → target(account_id, id)` cannot match platform-seeded Hybrid rows (`target.account_id IS NULL`), Hybrid target references use a single-column `ON DELETE RESTRICT` FK paired with a mandatory **Stage 4 Hybrid Scope-Guard or Parent-Scope Parity Trigger** (plus platform-row and `account_id` immutability triggers on all **33** Hybrid tables). These trigger guards are **logical integrity requirements separate from PostgreSQL FK constraint counts**:

| Hybrid Guard Category (Package 2F & `D-08` Option A Scope) | Count | Exact Source Tables & Scope-Guard Rules | Evidence Quality |
|---|---:|---|---|
| **1. Package 2F `v1.7` Hybrid-Target FKs (`2F-T11`–`T36`)** | **43** | `2` **Parent-Scope Parity** (`2F-T12→T11`, `2F-T15→T14`: `NEW.account_id IS NOT DISTINCT FROM parent.account_id`) + `41` **Hybrid Scope-Guard Triggers** (`5` cross-pkg to `2A-T05 roles` on `T17/18/19[×2]/23`; `36` intra-`2F` across `T11/14/16/17/18/19/22/23/24/25/26/27/29/30/31/35/36`) | Direct Source Count (`Package 2F §§4–9`) |
| **2. Newly Added Hybrid FKs on Existing Tables (`2F §11.1`)** | **19** | `7` self-template Hybrid FKs (`2A-T05`, `2C-T02/04`, `2D-T42/48/51/56`) + `8` `template_pack_id → 2F-T11` (`2A-T05/06`, `2C-T02/04`, `2D-T42/48/51/56`) + `2` `custom_entity_definition_id → 2F-T25` (`2C-T06`, `2D-T42`) + `2` `2D-T52` SLA escalation guards (`escalate_to_role_id → 2A-T05`, `notification_template_id → 2F-T36`) | Direct Source Count (`Package 2F §11.1`) |
| **3. `D-08` Option A Inbound FK Conversions (`2-col → 1-col`, `7` Tables)** | **8** | Conv #1 `2C-T10.approval_policy_id→2D-T51`; #2 `2C-T31.approval_policy_id→2D-T51`; #3 `2C-T35.approval_step_id→2D-T52`; #4 `2D-T13.approval_policy_id→2D-T51`; #5 & #6 `2D-T53.approval_policy_id→2D-T51` & `approval_step_id→2D-T52` *(+ preserved same-policy & append-only)*; #7 `2D-T52.approval_policy_id→2D-T51` *(**Parent-Scope Parity**)*; #8 `2D-T57.custom_field_definition_id→2D-T56` | Direct Source Count (`Package 2F §11.3`) |
| **4. `2D-T52` Upgraded Null-Safe Outbound Hybrid Guards** | **2** | Existing `2D-T52.workflow_definition_id → 2D-T48` and `2D-T52.approver_role_id → 2A-T05` upgraded to fail-closed null-safe `target.account_id IS NULL OR target.account_id IS NOT DISTINCT FROM NEW.account_id` (plus preserved at-least-one-approver `CHECK` & new platform-approver `CHECK`) | Direct Source Count (`Package 2F §11.1 #12` & `§11.3`) |
| **Subtotal — Package 2F / `D-08` Hybrid Guard Obligations** | **72** | All **72** new, converted, or upgraded Hybrid trigger obligations explicitly catalogued (`0` omitted); **33/33** Hybrid tables require platform-row & `account_id` immutability triggers in Stage 4 | Recomputed Count (`43 + 19 + 8 + 2 = 72`; **Stage 4 SQL NOT VERIFIED**) |
| **Pre-2F Baseline Hybrid Guards (`18` Pre-Existing Hybrid Tables)** | *Inherited* | Governed by locked `Packages 2A–2D` and `Package 2E v1.3 §3.2` (including `4` existing parent-child parity pairs: `2A-T05→T06`, `2C-T02→T03`, `2C-T46→T47`, `2D-T02→T03`; now `7` total parity pairs with `2D-T51→T52`, `2F-T11→T12`, `2F-T14→T15`) | Inherited Baseline *(exact aggregate count across `2A–2D` non-amended tables not re-enumerated here)* |

#### F. Logical-Only Non-FK Reference Inventory (`58` Columns — Strictly Excluded from PostgreSQL FK Totals)

| Group | Count | Tables & Columns | Reason Excluded from PostgreSQL FKs | Required Validation / Enforcement Mechanism |
|---|---:|---|---|---|
| **1. Pre-2F Cross-Account / Cross-DB Federation Columns (`2E v1.3`)** | **46** | `2A` (5), `2B` (2), `2C` (29), `2D` (10 incl. `6` `FED-01` conversions on `2D-T45`, `2D-T49`, `2D-T65`) | Cross-account & Shared-Cloud↔Dedicated-Cloud boundaries cannot use physical PostgreSQL FKs (`FED-01`) | Authoritative Grantor API Gateway, `collaboration_grants` (`2A-T35`), Stage 3 RLS, immutable provenance |
| **2. Governed Logical Artifact Anchors (`Package 2F G1`)** | **3** | `2F-T03.logical_anchor_id`, `2F-T05.logical_anchor_id`, `2F-T06.target_logical_anchor_id` | Discriminated 24-type configuration anchor mapping (`Package 2F §10.1(D)`) spanning `2A`, `2C`, `2D`, and `2F` tables without unsafe polymorphic FKs | Pre-publish validation (`2F-T07`) + mandatory Stage 4 static 24-branch type-specific resolver inside serialized `FOR UPDATE` publish transaction |
| **3. End-to-End Trace & Partitioned-Audit Correlation IDs (`2F`)** | **6** | `correlation_id` on `2F-T07`, `2F-T10`, `2F-T13`, `2F-T31`, `2F-T32`, `2F-T34` | Correlates configuration/automation telemetry with range-partitioned `audit_logs` (`2D-T45`) without an invalid FK into a partitioned table | Immutable post-insert UUID propagation enforced by backend runtime & Stage 4 envelope/append-only triggers |
| **4. Typed Custom-Field Reference UUIDs (`2F-T27` & `2D-T57`)** | **2** | `2F-T27.val_uuid`, `2D-T57.value_uuid` (`§11.1 #14`) | Stores typed `user_reference` / `location_reference` / `file_document` / `entity_reference` index values without generic polymorphic FKs | Application/API validation & Stage 4 `data_type` + same-account reference verification |
| **5. Automation Trigger-Source Record ID (`2F-T31`)** | **1** | `2F-T31.trigger_source_record_id` | Identifies the originating core or custom entity record across Modules `M01–M14` for run traceability | Application/worker dispatch verification + same-account entity scope check paired with `automation_definitions` (`2F-T30`) |
| **Total Non-FK Logical References** | **58** | **`46` (`2E v1.3`) + `12` (`11` in `2F` + `1` in `§11.1 #14`) = `58`** | **Strictly excluded from the `1,773` PostgreSQL FK total** | **Zero unsafe generic polymorphic FKs anywhere in the 213-table schema** |

#### G. Integrated 213-Table Acyclicity & Phase-2 DDL Reconciliation (`DAG-01` Extended)

Programmatic Tarjan Strongly Connected Component (SCC) verification over the integrated `213`-table FK graph (`Packages 2A–2F` + `§11` amendments) confirms:
1. **`NOT NULL` Foreign-Key Subgraph Across All `213` Tables: `0` Cycles (100% Acyclic DAG).** Package `2F v1.7` and its `20` existing-table amendments introduce **zero** `NOT NULL` dependency cycles (`§12.1` Tier 0→Tier 3 installation order holds cleanly after `Packages 2A–2E`).
2. **Full Foreign-Key Graph (Including Nullable Edges): `4` Nullable SCCs Total (`3` Pre-2F SCCs in `§5.3` + `1` New 2-Table Nullable SCC in `2F`):**
   - **SCC-4 (`2` tables in `2F`):** `config_change_sets` (`2F-T02`, nullable `base_release_id` → `2F-T04`) ↔ `config_releases` (`2F-T04`, `source_change_set_id` → `2F-T02`). Resolved cleanly in `DAG-01` Phase 2 by attaching `fk_ccs_base_release` after `2F-T04` exists (`Package 2F §12.1`).
   - **Zero New Cross-Package Cycles:** All `21` nullable `2A/2C/2D → 2F` FKs added by `§11.1` deploy cleanly in Phase 2 without forming any new cross-package SCC (`2F-T04` and `2F-T11` do not depend on `roles`, `dashboard_profiles`, `metric_definitions`, `report_definitions`, `workflow_definitions`, `approval_policies`, `approval_steps`, or `custom_field_definitions`).
3. **Unresolved Dependencies:** **`0`** unresolved FK targets, **`0`** missing target `UNIQUE` constraints, and **`0`** genuine design contradictions detected between `Package 2F v1.7` and `Packages 2A–2E v1.3`.

### 14.6 Architecture & Schema Standards Compliance Across Packages `2A–2F` (`213` Tables)

| # | Locked FacilityFlow Stage 2 Standard | Integrated `2A–2F` (`213`-Table) Compliance Evidence | Status |
|---:|---|---|---|
| 1 | **Single Logical Schema `facilityflow`** | All `213` tables (`177` in `2A–2E` + `36` in `2F`) reside in `facilityflow`. | **PASS** *(Logical Design)* |
| 2 | **Universal `account_id` SaaS Boundary (`0` `tenant_id`)** | `0` columns named `tenant_id` across all `5,483` effective columns (`4,670` in `2A–2E` + `753` in `2F` + `60` in `§11`). | **PASS** *(Direct Scan)* |
| 3 | **Five Primary Scope Classes (`Hybrid` = Variant)** | All `213` tables classify cleanly into the 5 classes (`1` Root, `1` Control-Plane, `7` Global, `5` Ext, `199` Account-Scoped [`166` Pure + `33` Hybrid]). | **PASS** *(Direct Count)* |
| 4 | **Account-Safe Composite FKs** | All `166` Pure `Account-Scoped` tables expose `UQ (account_id, id)`; `765` composite FKs (`691` 2-col, `73` 3-col, `1` 4-col on `2F-T03`). | **PASS** *(Recomputed)* |
| 5 | **Separate Hybrid Target Scope Guards** | All `72` Package-2F/`D-08` Hybrid guard/parity obligations tracked separately from FK totals; `33/33` Hybrid tables specify platform-row & `account_id` immutability. | **PASS** *(Stage 4 Req.)* |
| 6 | **`ON DELETE RESTRICT` Default Policy** | `1,773 / 1,773` (`100%`) PostgreSQL FKs specify `ON DELETE RESTRICT` (`0` `CASCADE`, `0` `SET NULL`). | **PASS** *(Direct Scan)* |
| 7 | **UUID Keys & Account-Safe Uniqueness** | `213 / 213` surrogate UUID primary keys (`id`), with `2E-T01 iso_currencies` additionally exposing `UQ (currency_code CHAR(3))` as the ISO 4217 FK target (`§7.4`); disjoint partial unique indexes on all `33` Hybrid tables. | **PASS** *(Direct Scan)* |
| 8 | **Fixed-State `CHECK`s & Lookup Tables** | Closed status/mode sets use explicit `CHECK`s (zero invalid defaults; `2F-T03.operation_type` default removed in `v1.6`); extensible taxonomies remain in lookup tables (`2B/2C/2D-T01`). | **PASS** *(Direct Scan)* |
| 9 | **Append-Only Ledger Immutability** | All `17` append-only ledgers (`15` in `2B–2D` + `2F-T10`, `2F-T32`) omit mutable/archive/version cols and specify Stage 4 `BEFORE UPDATE OR DELETE` guards. | **PASS** *(Stage 4 Req.)* |
| 10 | **Monetary Precision & ISO 4217 Currency Rules** | `MC-02 Option A` preserved; `2A-T10.approval_limit` upgraded to `NUMERIC(22,6)` + `approval_limit_currency_code → 2E-T01` (`§11.1 #4`); `2F-T27.val_currency_code` & `2D-T57.value_currency_code` → `2E-T01` (`45` total `iso_currencies` FKs). | **PASS** *(Direct Scan)* |
| 11 | **Zero Hardcoded `'USD'` Defaults** | `0` hardcoded `'USD'` defaults across all `213` tables and all `20` existing-table amendments (`MC-01` preserved). | **PASS** *(Direct Scan)* |
| 12 | **Zero Unsafe Generic Polymorphic FKs** | `2F-T28` strictly enforces `D-07` Option A (`9` typed composite FKs + XOR `CHECK`, zero overflow); `58` logical-only UUIDs explicitly governed without physical polymorphic FKs. | **PASS** *(Direct Scan)* |
| 13 | **Zero Runtime DDL & Zero Physical SQL Here** | Custom fields (`2D-T56/57`) and custom entities (`2F-T25`–`T28`) use zero runtime DDL; zero SQL/DDL, triggers, or Stage 3 RLS authored in Stage 2 docs. | **PASS** *(Direct Scan)* |

### 14.7 Integrated Stage 2 16-Point Cross-Package Review Checklist (`v1.5` — Independently Re-Verified & Approved)

| # | Review Criterion | Result | Exact Source Package, Table IDs & Section Evidence |
|---:|---|---|---|
| 1 | **Exact package inventory & 213-table arithmetic** | **PASS** | `2A` (`37`: `§2` T1–T37), `2B` (`20`: `§2` T1–T20), `2C` (`54`: `§2` T1–T54), `2D` (`65`: `§2` T1–T65), `2E` (`+1` `2E-T01` `§7.4` = `177` in `§1.2`), `2F v1.7` (`+36` `2F-T01`–`T36` `§§2–9`) → **`177 + 36 = 213`** (`§14.1`, `§14.3`). |
| 2 | **Unique stable table IDs & zero duplicates** | **PASS** | Programmatic verification over all `213` rows in `§14.3` vs. `2A–2F` source headings: `213` unique IDs (`2A-T01`–`2F-T36`), `213` unique table names, `0` collisions, `0` omissions. |
| 3 | **Complete 36-table Package 2F index** | **PASS** | All `36` tables (`2F-T01`–`T36`: `G1=10`, `G2=3`, `G3=6`, `G4=5`, `G5=4`, `G6=6`, `G7=2`; `3` Global, `12` Hybrid, `19` Pure, `2` Append-Only) indexed in `§14.2` & `§14.3` without copying detailed column blueprints. |
| 4 | **Correct 20-table amendment overlay without count inflation** | **PASS** | `Package 2F §11.1` (`19` core under `D-08` Option A) + `§11.2` (`1` selected `D-06` `2A-T09.preferences_json`) = `20` existing tables in `§14.4(A)`; every row confirms `Changes Table Count? = No` (`0` added to `213`). |
| 5 | **Cross-package FK targets & composite key integrity** | **PASS** | Recomputed in `§14.5(A,C,D)`: `1,773` PostgreSQL FKs (`1,008` 1-col, `691` 2-col, `73` 3-col, `1` 4-col `2F-T03 fk_cav_parent_ver`; `2,613` positions; `546` intra, `1,227` cross-pkg; `100%` `RESTRICT`); `0` unresolved targets or missing UQs across `2A–2F`; `0` `NOT NULL` cycles (`SCC-4` deferred to Phase 2). |
| 6 | **Account isolation & Hybrid scope-guard completeness** | **PASS** *(Stage 4 Req.)* | `0` `tenant_id` cols; all `166` Pure `Account-Scoped` tables carry `UQ (account_id, id)`; `72` Package-2F/`D-08` Hybrid guard obligations (`43` in `2F`, `19` new in `§11.1`, `8` `D-08` inbound conversions across `7` tables, `2` `2D-T52` upgraded outbound guards) catalogued separately in `§14.5(E)`. *Trigger execution untested.* |
| 7 | **Platform-global vs. account-owned configuration boundaries** | **PASS** | `7` `Platform-Global` tables (`2A-T04/07/08`, `2E-T01`, `2F-T01/20/21`), `33` `Hybrid` tables with disjoint platform/account partial unique indexes, and `Package 2F §10.1` 4-layer lifecycle matrix strictly isolate L0/L1 platform artifacts from L2 account releases (`2F-T02`–`T09`). |
| 8 | **Configuration versioning, immutable release publishing, rollback & template snapshot semantics** | **PASS** *(Stage 4 Req.)* | `Package 2F §§3–4`, `§10.1(D)` & `§10.2` (`v1.7`): `2F-T01` typed `(id, artifact_type)` FK, `2F-T03` 4-col `fk_cav_parent_ver` + `ck_cav_operation_lineage` + 24-type anchor allowlist, staged atomic `2F-T11`/`T12` snapshot materialization (`A_P1→A_P2`, rollback `R2→R3`, re-pin), and preserved revision indexes on `2C-T04`/`2D-T48`/`2D-T51`. *Stage 4 publish resolver untested.* |
| 9 | **Permission model & future Stage 3 RLS handoff** | **PASS** *(Stage 3 Pending)* | `Package 2A` (`2A-T04/05/06/09/10/36`) + `Package 2F G3` (`2F-T14`–`T19`, incl. bounded `2F-T17.mask_pattern` grammar) & `§10.3` cover all 9 authorization dimensions and hand off cleanly to future Stage 3 RLS (`0` RLS authored here). *Stage 3 RLS not yet designed or tested.* |
| 10 | **Transactional outbox, retry/lease fencing & automation payload integrity** | **PASS** *(Stage 4 Req.)* | `Package 2F G6` (`2F-T29`–`T34`) & `§10.5`: `execution_job_queue` (`2F-T34`) enforces monotonic-`version` CAS fencing, `clock_timestamp()` leases, reclaim `attempt_count` + DLQ at `max_attempts`, immutable post-insert envelope & `max_attempts` freeze, `ck_ejq_job_type_fk_pair`, typed payloads, and qualified at-least-once external delivery. *Worker/external execution untested.* |
| 11 | **Currency & financial precision rules** | **PASS** | `2E §7.3–§7.4` (`MC-01/02A/03`) + `2F §11.1 #4` (`2A-T10.approval_limit NUMERIC(22,6)` + `approval_limit_currency_code → 2E-T01`), `#14` (`2D-T57.value_currency_code → 2E-T01`), and `2F-T27.val_currency_code → 2E-T01` (`45` total `iso_currencies` FKs; `0` `'USD'` defaults). |
| 12 | **Append-only & immutable lifecycle semantics** | **PASS** *(Stage 4 Req.)* | All `17` append-only tables (`15` in `2B–2D` incl. `2D-T53` + `2F-T10`, `2F-T32`) omit mutable/archive/version cols; immutable published releases (`2F-T04`/`T05`), frozen snapshots (`2F-T11`/`T12`), and terminal-state freeze on `2F-T31`/`T34` specified. *Triggers untested.* |
| 13 | **Deferred optional tables & amendments excluded** | **PASS** | `O-1`, `O-2`, `O-3` (`Package 2F §1.3`), `D-07` polymorphic overflow (`2F-T28`), `MC-04` (`2E §11.2`), and the `4` deferred optional existing amendments (`2A-T36`, `2B-T01`, `2C-T01`, `2D-T01` in `2F §11.4`) are explicitly isolated in `§14.4(B)` and absent from the `213`-table core register. |
| 14 | **Separate-document references & revision alignment** | **PASS** | Six separate files (`2A`–`2F`) preserved (`2A–2D` locked unmodified; `2F v1.7` formally approved logical addendum `2026-12-09`, unmodified; `2E v1.5` formally approved master register & audit `2026-12-09`); `Package 2E v1.5`, `Assessment v2.3`, and `Working File v2.3` agree 100% on filenames, revisions, `213` design register tables, `20` amendments, deferred items, Stage 2 logical-design closure, and unauthorized Stage 3–4 gates. |
| 15 | **Markdown table & list structural integrity** | **PASS** | Automated structural Markdown QA verified across `Package 2E v1.5`, `Package 2F v1.7`, `Assessment v2.3`, and `Working File v2.3`: `0` malformed table rows, `0` pipe-in-code-span defects, `0` standalone numbered-list markers, `0` ordered-list lines `>= 480` chars. |
| 16 | **Post-Stage-2 implementation & external-verification items** | **`NOT VERIFIED — POST-STAGE-2 / EXTERNAL IMPLEMENTATION TESTS ONLY`** | **Zero** unresolved Stage 2 logical-design issues remain (`Package 2E v1.5` approved and Stage 2 formally closed `2026-12-09`). The following items are legitimately outside Stage 2 logical design and remain **explicitly NOT VERIFIED**: **(a)** Physical PostgreSQL DDL, constraint, index, and Stage 4 trigger execution (incl. all `72` Hybrid guards, `2F-T03` static 24-type resolver, `2F-T11`/`T12` publish freeze, `2F-T34` CAS/envelope guards); **(b)** Stage 3 PostgreSQL RLS policy design and cross-account enforcement testing; **(c)** Concurrency/lock-contention load testing; **(d)** External webhook/email/SMS receiver idempotency; **(e)** Cross-deployment `.ffconfig` round-trip portability testing across Shared/Dedicated/On-Premise; **(f)** Remote GitHub Raw publication parity (sandbox is local-only; manual publish & byte comparison required). |

---

*End of Package 2E (`v1.5 — APPROVED — Final Stage 2 Master Schema Register & Cross-Package Integration Audit`, `2026-12-09`). Preserves `v1.3` (`177`-table baseline) intact; keeps Packages `2A`–`2F` as six separate documents (`2A`–`2D` locked & unmodified; `2F v1.7` APPROVED `2026-12-09` & unmodified; `2E v1.5` APPROVED `2026-12-09`); **STAGE 2 — LOGICAL DATABASE DESIGN: FORMALLY APPROVED AND CLOSED (`2026-12-09`, Project Owner, logical design only)**; **Stage 3 and Stage 4 remain NOT STARTED and NOT AUTHORIZED.***

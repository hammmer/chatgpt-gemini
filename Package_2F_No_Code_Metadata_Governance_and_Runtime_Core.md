# FacilityFlow — Package 2F: No-Code Metadata, Governance & Runtime Core

**Document Type:** Stage 2 Logical Database Architecture Addendum (No-Code Metadata, Governance & Runtime Core)  
**Version:** `v1.7` *(Technical specification unchanged; formal approval recorded `2026-12-09`)*  
**Status:** **APPROVED — Stage 2 Logical Database Design Addendum (Project-owner approval recorded 2026-12-09).**  
**Date:** `2026-12-09`  
**Schema Namespace:** `facilityflow` (PostgreSQL Logical Schema — Zero SQL/DDL, Zero Stage 3 RLS Policies, Zero Stage 4 Trigger SQL)  
**Target Footprint:** **Exactly `36` New Core Logical Tables (`2F-T01`–`2F-T36`)** + **Traceable Existing-Table Amendment Register (`19` Core Amendments under `D-08` Option A + `1` Selected `D-06` Conditional Amendment = `20` Distinct Existing Tables Affected; `4` Optional Existing Amendments Explicitly Deferred)**  
**Authoritative Design Basis:** `docs/architecture/FacilityFlow_No_Code_Architecture_and_Gap_Assessment.md` (`v2.0` technical reconciliation; governance approval synchronized in `v2.2`, `2026-12-09`), ratifying `ADR-NC-01`–`ADR-NC-08` and `D-01`–`D-08` (all Option A selected by user direction on `2026-12-09`)  
**Protected Upstream Stage 2 Baseline (Read-Only — Unmodified; Verified 1:1 Against Package 2E v1.3 `§0.3`, `§1.1`, `§1.2`):**  
- `docs/database/stage-2/Package_2A_Platform_Identity_Organisations_and_Commercial_Core.md` (`37` tables: `2A-T01` `accounts` – `2A-T37` `collaboration_grant_mirrors`)  
- `docs/database/stage-2/Package_2B_Portfolios_Sites_Locations_Occupancy_and_Workplace.md` (`20` tables: `2B-T01` `property_location_lookups` – `2B-T20` `space_assignments`)  
- `docs/database/stage-2/Package_2C_Modules_01_to_05_Operational_Core.md` (`54` tables: `2C-T01` `operational_core_lookups` – `2C-T54` `fm_commercial_execution_extensions`)  
- `docs/database/stage-2/Package_2D_Modules_06_to_14_Enterprise_Modules.md` (`65` tables: `2D-T01` `enterprise_module_lookups` – `2D-T65` `comments`)  
- `docs/database/stage-2/Package_2E_Final_Schema_Consolidation_and_Cross_Package_Integration_Audit.md` (`v1.3` preserved baseline `+1` table `2E-T01` `iso_currencies` = `177` consolidated tables; companion master register `v1.4` remains **Draft for Integrated Stage 2 Review — Not Formally Approved**)  

### Revision History

| Revision | Date | Status | Summary of Changes |
|---|---|---|---|
| **v1.0** | `2026-12-09` | Draft for Technical Review | Initial complete Package 2F logical addendum (`36` core tables `2F-T01`–`2F-T36`, §10 architectural integrity rules, §11 traceable `19+1=20` existing-table amendment register, §12 acyclic creation DAG, §13 18-point audit). |
| **v1.1** | `2026-12-09` | Draft for Technical Review *(Not Formally Approved)* | Stage 15 Baseline Reconciliation & Markdown QA Correction: reconciled header upstream package counts/ranges (`36/22/55/63` → exact locked `37/20/54/65 + 1 = 177` verified 1:1 against workspace Packages 2A–2D and Package 2E v1.3 `§0.3`/`§1.1`/`§1.2`); eliminated cross-renderer pipe-in-code-span escapes in Markdown tables (`§1.1`, `2F-T17`); re-ran all 18 audit checks directly against locked source packages and added distinct **Check #19 (Source-Package Inventory Reconciliation)** (`19/19 PASS`). Zero changes to ratified decisions, 36-table baseline, or 20-table amendment scope. |
| **v1.2** | `2026-12-09` | Draft for Technical Review *(Not Formally Approved)* | Stage 16 Remote Markdown Table Integrity & Publication Reconciliation: re-verified all `47` Markdown tables (`880` data rows) in the local workspace copy (`0` malformed rows, `0` standalone status/`None` rows, `0` pipe-in-code-span defects); corrected stale `46` → `47` table count in `§13.1` and explicitly qualified that remote GitHub Raw verification & publication parity are **`NOT VERIFIED`** from this non-git workspace sandbox (zero remote zero-error claim made). Zero changes to schema, decisions, or table counts. |
| **v1.3** | `2026-12-09` | Draft for Technical Review *(Not Formally Approved)* | Stage 17 Technical Consistency Review & Targeted Corrections: (1) added explicit 4-layer configuration versioning/lifecycle boundary matrix and platform/template-pack/account release distinction in `§10.1`–`§10.2`, tightened `2F-T02`/`2F-T03` wording to account-scoped governed edits/versions, and specified `2F-T11`/`2F-T12` immutable account adoption snapshots and reconstructible pinning with zero new tables/columns; (2) added explicit monotonic-`version` worker lease-fencing and external-idempotency Stage 4 contract on `execution_job_queue` (`2F-T34`) and `§10.5` with zero new columns; (3) restricted `field_permission_policies.mask_pattern` (`2F-T17`) to a closed declarative allowlist plus bounded static `literal:` grammar (`ck_fpp_mask_mode_pair`, `ck_fpp_mask_grammar`, zero regex/scripts); (4) revalidated all 19 cross-package audit checks (`§13.2`) with exact workspace file, table ID, and line citations and separated direct-source vs. design-review vs. untested Stage 4 vs. not-verified items. Zero changes to 36-table baseline, 20 existing amendments, or ratified decisions. |
| **v1.4** | `2026-12-09` | Draft for Technical Review *(Not Formally Approved)* | Stage 18 Queue Semantics & Markdown QA Correction: (1) corrected `2F-T34`/`§10.5` expired-lease reclaim to consume `attempt_count` and dead-letter at `attempt_count >= max_attempts` (with `max_attempts = 3` lifecycle example); (2) switched lease-only checks/deadlines to `clock_timestamp()` (audit `now()` untouched); (3) qualified external side effects as at-least-once with per-effect keys (`NOT VERIFIED`); (4) hardened `§1.1`/`§1.2`/`§13.2` rows `<480` chars. Zero schema expansion. |
| **v1.5** | `2026-12-09` | Draft for Technical Review *(Not Formally Approved)* | Stage 19 Final State-Label & Markdown List Correction: synchronized with `Assessment v1.8` (`§13.1` `'pending'`/`'retrying'` claimable state fix) and `Working File v1.8`; formatted `2F-T34` ordered-list items `1.`–`6.` with continuous markers and indented `<450`-char sub-bullets to prevent detached markers; reiterated `'pending'`/`'retrying'` claimable states in `§10.5`. Zero schema or state-machine changes. |
| **v1.6** | `2026-12-09` | Draft for Technical Review *(Not Formally Approved)* | Stage 20 Schema Integrity & Final List QA Correction: removed invalid `2F-T03.operation_type` default (`'upsert'`); added `2F-T01` `uq_csc_id_artifact_type` + typed composite FKs on `2F-T03`/`T12`; added 24-type `logical_anchor_id` allowlist & operation checks (`§10.1(D)`); tightened `2F-T04`/`T05`/`T06` & `2F-T34` envelope/FK/payload rules; formatted all `>=480`-char ordered-list items (`0` new tables/columns). |
| **v1.7** | `2026-12-09` | Draft for Technical Review *(Not Formally Approved)* | Stage 21 Template-Pack Anchor & Publication Semantics Reconciliation: reconciled `§10.1(D)` & `§10.2` via staged atomic materialization of per-snapshot `2F-T11`/`2F-T12` anchors (`A_P1`→`A_P2`, rollback `R2`→`R3`); added `2F-T03` `uq_cav_account_id_type_anchor`, 4-col composite `fk_cav_parent_ver`, `ck_cav_operation_lineage`, and refined `ux_cav_anchor_rev` (`0` new tables/columns). |
| **v1.7 (Approval Record)** | `2026-12-09` | **APPROVED — Stage 2 Logical Database Design Addendum** | Stage 23 Formal Logical-Design Approval recorded by project-owner direction (`2026-12-09`): approved `Package 2F v1.7` logical design baseline unchanged (`36` new core tables + `20` existing-table amendments; `4` deferred optional amendments & `O-1`/`O-2`/`O-3` excluded; separate document not merged into Package 2E). Zero technical or schema modifications; companion `Package 2E v1.4` remains Draft for Integrated Stage 2 Review; Stage 2 remains open. |

---

## Formal Approval Record

- **Approved Document:** **Package 2F `v1.7` — No-Code Metadata, Governance & Runtime Core** (`docs/database/stage-2/Package_2F_No_Code_Metadata_Governance_and_Runtime_Core.md`).
- **Status:** **APPROVED — Stage 2 Logical Database Design Addendum (Project-owner approval recorded 2026-12-09).**
- **Approval Date:** `2026-12-09` (9 December 2026).
- **Approval Authority:** Project owner / user direction recorded in the project conversation on `2026-12-09`.
- **Approval Scope:** Covers the complete logical database design baseline documented in `Package 2F v1.7`: exactly **`36` new core logical tables (`2F-T01`–`2F-T36`)** and **`20` distinct existing Stage 2 tables affected** (`19` core amendments under `D-08` Option A plus `1` selected `D-06` conditional amendment on `account_memberships` `2A-T09`), including all agreed scope classifications, relationships, constraints, publishing/versioning model, configuration inheritance, permission model, custom-entity model, automation/outbox model, and document/notification template model. The `4` deferred optional existing-table amendments (`2A-T36`, `2B-T01`, `2C-T01`, `2D-T01`) and optional new tables `O-1`, `O-2`, and `O-3` remain deferred/not selected. `Package 2F v1.7` remains a separate Stage 2 document and is not merged into Package 2E.
- **Explicit Exclusions (Logical Design Only):** This approval does **not** approve `Package 2E v1.4`, does **not** close Stage 2, and does **not** include or authorize physical PostgreSQL SQL/DDL, Stage 3 RLS policies, Stage 4 trigger implementations, queue workers, application-code changes, Supabase/cloud provisioning, or runtime testing/implementation.
- **Next Governance Gate:** Independent integrated technical review and formal approval of companion **`Package 2E v1.4`** (`Draft for Integrated Stage 2 Review — Not Formally Approved`), followed by explicit Stage 2 closure approval prior to Stage 3 and Stage 4.

## Governance & Stage Gate Notice

1. **Approved Addendum Status & Open Stage 2 Gate:** This document (`Package 2F v1.7`) is **APPROVED — Stage 2 Logical Database Design Addendum (Project-owner approval recorded 2026-12-09)**.
   - Companion master register **`Package 2E v1.4`** (`177 + 36 = 213` integrated Stage 2 design register tables) remains **`Draft for Integrated Stage 2 Review — Not Formally Approved`**.
   - Integrated technical review of `Package 2E v1.4` and explicit formal Stage 2 closure remain separate future gated activities. **Stage 2 remains open.**
2. **Strict Read-Only Protection of Packages 2A–2D & Six-Package Separation:** Packages `2A`, `2B`, `2C`, and `2D` remain locked and unmodified, and all six Stage 2 packages (`2A`–`2F`) remain separate documents.
   - All surgical amendments to existing Stage 2 tables remain specified in **§11** and indexed (not merged) in companion **`Package 2E v1.4`** (`§14.4`).
3. **Zero Physical SQL/DDL & Zero Stage 3/4 Leakage:** This approved addendum expresses logical schema specifications only, matching Packages `2A`–`2E` notation. It contains zero physical DDL statements, zero Stage 3 RLS policy definitions, zero Stage 4 trigger implementations, and makes zero claims of runtime implementation, cross-deployment testing, or external repository parity.

---

## Inherited Stage 2 Logical Schema Conventions

All 36 tables in Package 2F strictly inherit the locked FacilityFlow Stage 2 standards established across Packages 2A–2E v1.3:

1. **Schema & Surrogate Keys:** All objects belong to logical schema `facilityflow`. Every table uses a single-column surrogate primary key `id UUID NOT NULL` with PostgreSQL logical default `gen_random_uuid()` (time-ordered UUIDv7 supplied by application/service layer where chronological sort locality benefits operational or ledger tables).
2. **Strict `account_id` SaaS Isolation Boundary:** Every account-owned table carries `account_id UUID NOT NULL` referencing `facilityflow.accounts(id)` (`2A-T01`) with `ON DELETE RESTRICT` and exposes a unique constraint `uq_<table>_account_id_id (account_id, id)` so child tables enforce composite account-safe foreign keys `(account_id, <parent_id>) -> <parent>(account_id, id) ON DELETE RESTRICT`. The column name `tenant_id` is strictly prohibited.
3. **Five Primary Scope Classifications (Package 2E §3.1 Preserved):**
   - `Platform-Global`: Shared platform reference/catalogue metadata (`account_id` absent).
   - `Account-Root`: Root tenant boundary (`2A-T01` `accounts` only — `0` tables in Package 2F).
   - `Account-Scoped`: Standard tenant-isolated operational or configuration table (`account_id NOT NULL` + `UQ (account_id, id)`).
   - `Account-Scoped` + **`Hybrid` Variant** *(not a sixth primary scope class)*: Nullable `account_id UUID NULL` where `NULL` designates a platform-seeded template/baseline record and `NOT NULL` designates an account-owned record. Platform vs. account uniqueness is split into disjoint partial unique indexes (`WHERE account_id IS NULL AND archived_at IS NULL` vs. `WHERE account_id IS NOT NULL AND archived_at IS NULL`).
   - `Account-Owned Extension` (`0` tables in Package 2F) and `Control-Plane` (`0` tables in Package 2F; optional `O-1` deferred).
4. **Hybrid Target Foreign-Key Convention (Inherited from Packages 2A, 2C, 2D & 2E):** Because PostgreSQL composite FKs `(account_id, ref_id) -> target(account_id, id)` cannot reference platform-seeded Hybrid rows (`target.account_id IS NULL`), every FK targeting a `Hybrid` table uses:
   - Single-column FK `ref_id -> facilityflow.<hybrid_target>(id) ON DELETE RESTRICT`, paired with
   - A mandatory **Stage 4 Hybrid Scope-Guard Trigger** (`BEFORE INSERT OR UPDATE`) enforcing:
     - For `Account-Scoped` (`account_id NOT NULL`) children: `target.account_id IS NULL OR target.account_id = NEW.account_id`.
     - For `Hybrid` (`account_id NULL`) children referencing another `Hybrid` target: fail-closed null-safe `target.account_id IS NULL OR target.account_id IS NOT DISTINCT FROM NEW.account_id` (platform rows may reference only platform targets; account rows may reference platform or same-account targets; never cross-account).
     - For `Hybrid` parent-child template pairs (`config_template_packs` → `config_template_pack_items`, `permission_sets` → `permission_set_grants`, `approval_policies` → `approval_steps`): strict **Parent-Scope Parity** `NEW.account_id IS NOT DISTINCT FROM parent.account_id`.
   - Every `Hybrid` table also requires Stage 4 **Platform-Row Immutability** (blocking account-admin mutation/archival of `account_id IS NULL` rows) and **`account_id` Immutability** (`BEFORE UPDATE OF account_id` rejecting post-creation scope transitions).
5. **Lifecycle & Audit Columns:**
   - **Controlled Master & Mutable Business tables:** Standard audit block (`created_at TIMESTAMPTZ NOT NULL DEFAULT now()`, `created_by UUID NULL` -> `user_identities(id) ON DELETE RESTRICT`, `updated_at TIMESTAMPTZ NOT NULL DEFAULT now()`, `updated_by UUID NULL` -> `user_identities(id) ON DELETE RESTRICT`, `archived_at TIMESTAMPTZ NULL`, `archived_by UUID NULL` -> `user_identities(id) ON DELETE RESTRICT`, `version INTEGER NOT NULL DEFAULT 1` with `CHECK (version >= 1)` for optimistic concurrency). Execution/run logs may be mutable while active/running and **must be frozen upon reaching any terminal state** via Stage 4 immutability triggers.
   - **Append-Only Ledger tables (`2F-T10`, `2F-T32`):** Strictly immutable event ledgers carrying `occurred_at TIMESTAMPTZ NOT NULL DEFAULT now()`, `created_at TIMESTAMPTZ NOT NULL DEFAULT now()`, `actor_user_id UUID NULL` -> `user_identities(id) ON DELETE RESTRICT`, and `correlation_id UUID NOT NULL` (correlating with partitioned `audit_logs` `2D-T45` without an invalid FK into a range-partitioned table). Append-only tables **strictly omit** `updated_at`, `updated_by`, `archived_at`, `archived_by`, and `version`, and require a Stage 4 `BEFORE UPDATE OR DELETE` immutability trigger.
6. **Monetary Precision & Currency Rules (`MC-01` / `MC-02 Option A` / `MC-03`):** Zero hardcoded `'USD'` operational defaults anywhere in Package 2F or its amendments.
   - All currency references target `facilityflow.iso_currencies(currency_code)` (`2E-T01`) with `ON DELETE RESTRICT` and `^[A-Z]{3}$` format checks.
   - Existing `NUMERIC(18,2)` monetary columns (`2A-T10.approval_limit`) upgrade to `NUMERIC(22,6)` (preserving 16 integer digits + 6 decimal places; never `NUMERIC(20,6)`).
7. **Referential Deletion Policy & Code Security:** `ON DELETE RESTRICT` is mandatory across all foreign keys unless an explicit approved exception exists (zero `CASCADE` deletes on business or configuration governance chains). Fixed state enumerations use explicit `CHECK` constraints. Zero runtime DDL, zero user-authored JavaScript/`eval`/raw SQL, zero generic polymorphic foreign keys.

---

## 1. Ratified Design Baseline & Scope Boundaries

### 1.1 Ratified Architectural Decision Records (`ADR-NC-01`–`ADR-NC-08`)

All eight Architectural Decision Records are recorded with exact status: **`Approved for FacilityFlow design baseline — user-authorized direction, 9 December 2026.`**

| ADR ID | Title | Architectural Effect Enforced in Package 2F | Ratified Status |
|---|---|---|---|
| `ADR-NC-01` | House No-Code Studio Strictly Inside Module 14 — Administration & Integrations (`/app/admin/studio/*`). No 15th module. | Modular metadata engines layered over FacilityFlow's 177-table core; strict preservation of Modules 01–14 (zero 15th module); zero core business logic degraded to raw JSON/EAV. | **Approved for FacilityFlow design baseline — user-authorized direction, 9 December 2026.** |
| `ADR-NC-02` | Unified Immutable Configuration Publishing & Release Control Plane (`2F-T02` → `2F-T04` → `2F-T09`) | Account-scoped Layer-2 artifacts publish via G1 (`2F-T01`–`2F-T10`: Draft → Validate → SoD Approve → Atomic Release → Active Pointer → Forward Rollback), separate from Layer-0 platform releases and Layer-1 pack publication (`2F-T11`/`T12`). | **Approved for FacilityFlow design baseline — user-authorized direction, 9 December 2026.** |
| `ADR-NC-03` | Hybrid Storage Architecture (Relational Core + Governed JSONB/Indexed Custom Fields & Entities + Typed-FK XOR; No Runtime DDL) | Core 177 tables stay strongly typed relational; custom fields upgraded on `2D-T56`/`T57` with typed B-tree indexes; custom entities modeled via G5 (`2F-T25`–`T28`) with zero runtime DDL. | **Approved for FacilityFlow design baseline — user-authorized direction, 9 December 2026.** |
| `ADR-NC-04` | Safe Typed AST Expression DSL & Logic-Less Templates (Zero `eval`, Arbitrary JS, or Raw SQL) | Rules (`2F-T29`), automations (`2F-T30`), form rules (`2F-T22`), metrics (`2C-T04`), and templates (`2F-T35`/`T36`) use validated typed AST JSON or logic-less Mustache-subset bindings; zero arbitrary JS/`eval`/raw SQL. | **Approved for FacilityFlow design baseline — user-authorized direction, 9 December 2026.** |
| `ADR-NC-05` | Six-Layer Server-Side Permission Architecture (PDP + FLS + RLS + SoD) | G3 (`2F-T14`–`T19`) adds Permission Sets, FLS (`hidden`, `read_only`, `masked`, `editable`), Screen/Action rights, and SoD rules enforced server-side & via future Stage 3 RLS (plus `2A-T10` hierarchy & `NUMERIC(22,6)` limits). | **Approved for FacilityFlow design baseline — user-authorized direction, 9 December 2026.** |
| `ADR-NC-06` | PostgreSQL Transactional Outbox (`execution_job_queue`) & Portable Node.js/TypeScript Workers | G6 (`2F-T31`–`T34`) uses PostgreSQL `SKIP LOCKED` queueing, monotonic-`version` lease fencing, `clock_timestamp()` lease checks, idempotency keys, loop guards, and DLQ targeting parity across Shared, Dedicated, and On-Premise. | **Approved for FacilityFlow design baseline — user-authorized direction, 9 December 2026.** |
| `ADR-NC-07` | Introduce No-Code Platform Runtime Foundations in M2 & Complete Package 2F Before Closing Stage 2 | `platform_entity_registry` (`2F-T20`) and `platform_widget_registry` (`2F-T21`) govern coexistence between native canvases and metadata-driven forms/layouts/lists (`2F-T22`–`T24`) from M2 without altering the approved roadmap. | **Approved for FacilityFlow design baseline — user-authorized direction, 9 December 2026.** |
| `ADR-NC-08` | Four-Layer Multi-Tenant Inheritance, `override_mode` & Signed `.ffconfig` Portability Bundles | Four-layer inheritance (`L0 Platform` → `L1 Packs` → `L2 Account` → `L3 Personal`) with `override_mode` (`inherit`, `extend`, `override`, `detached`), 3-way non-destructive upgrades, and secret-free `.ffconfig` jobs (`2F-T11`–`T13`). | **Approved for FacilityFlow design baseline — user-authorized direction, 9 December 2026.** |

### 1.2 Ratified Architectural Decisions (`D-01`–`D-08`)

All eight decisions have **Option A Selected** with exact status: **`Approved for design baseline by user direction on 2026-12-09.`**

| Decision | Selected Option | Binding Schema Impact in Package 2F | Ratified Status |
|---|---|---|---|
| `D-01` | **Option A** — Keep Stage 2 open; author and technically review standalone logical addendum **Package 2F** (`36` core tables) before Stage 2 closure | Author Package 2F as draft for technical review; keep Stage 2 open until formal approval and Package 2E v1.4 consolidation so Stage 3 RLS and Stage 4 DDL cover the complete approved schema. | **Approved for design baseline by user direction on 2026-12-09.** |
| `D-02` | **Option A** — Unified `config_artifact_versions` account-scoped snapshot plane + typed registry tables (`2F-T02`–`T09`) | Stage account drafts of non-revisioned tables (`2A-T05/06`, `2C-T02/06`, `2D-T42/56`) and `'template_pack'` pins in `2F-T03` with stable UUIDs; preserve `2C-T04`/`2D-T48`/`T51` indexes; keep L0/L1 outside `2F-T03`; zero per-builder `*_versions` tables. | **Approved for design baseline by user direction on 2026-12-09.** |
| `D-03` | **Option A** — Typed value columns + selective B-tree indexes on `2D-T57` & `2F-T27`; **defer `O-2`** | `custom_field_record_projections` (`O-2`) is strictly excluded from the 36-table baseline until measured telemetry justifies it; no `custom_attributes` JSONB added across core tables. | **Approved for design baseline by user direction on 2026-12-09.** |
| `D-04` | **Option A** — Bring forward basic visual Users/Roles/Permissions (`4.14.2` MVP) and Custom Fields (`4.14.6` MVP) into M2/M3; full Studio in M10 | Package 2F provides full metadata support (`2F-T14`–`T24`, `2D-T56/57`) for early M2/M3 admin MVP and M10 Studio without modifying `docs/FacilityFlow_Development_Roadmap.md`. | **Approved for design baseline by user direction on 2026-12-09.** |
| `D-05` | **Option A** — Default `dual_control_high_risk` policy for high-risk configuration changes, configurable per FacilityFlow Account | Implemented via `account_configurations.config_approval_policy` (`2A-T02` Core Amendment #1, default `'dual_control_high_risk'`) enforced by `config_approvals` (`2F-T08`) SoD triggers. | **Approved for design baseline by user direction on 2026-12-09.** |
| `D-06` | **Option A** — Add `preferences_json JSONB` to `account_memberships` (`2A-T09`); **do NOT create `user_preferences` (`O-3`)** | Tracked transparently as `1` selected conditional existing-table amendment (`19 core + 1 selected D-06 = 20 distinct existing tables affected`). | **Approved for design baseline by user direction on 2026-12-09.** |
| `D-07` | **Option A** — Restrict `custom_entity_relationships` (`2F-T28`) strictly to **9 declarative typed nullable composite FKs + single-target XOR `CHECK` (`ON DELETE RESTRICT`)** | Optional polymorphic overflow columns and overflow trigger guards are strictly excluded. | **Approved for design baseline by user direction on 2026-12-09.** |
| `D-08` | **Option A** — Promote `approval_policies` (`2D-T51`), `approval_steps` (`2D-T52`), and `custom_field_definitions` (`2D-T56`) to **`Hybrid`** with full Hybrid Target FK + Stage 4 Scope-Guard reconciliation | Establishes exact **`19` core existing-table amendments** including all **8 inbound FK conversions across 7 tables** + `2D-T52` null-safe outbound & escalation guards (§11). | **Approved for design baseline by user direction on 2026-12-09.** |

### 1.3 Explicitly Deferred / Excluded Optional Items (Zero Inclusion in Core Baseline)

- **Deferred / Not Selected Optional Tables (`0` included in the 36-table baseline):**
  - `O-1` `account_nocode_entitlements` (`Control-Plane`) — **Deferred** (entitlements/quotas currently governed via `account_configurations` `2A-T02` / commercial plan metadata until separate Control-Plane expansion is approved).
  - `O-2` `custom_field_record_projections` (`Account-Scoped`) — **Deferred** under `D-03` Option A.
  - `O-3` `user_preferences` (`Account-Scoped`) — **Not Selected** under `D-06` Option A (replaced by `account_memberships.preferences_json` on `2A-T09`).
- **Deferred Optional Existing-Table Amendments (`4` tables kept separate in §11.4):**
  - `collaboration_grant_scopes` (`2A-T36`), `property_location_lookups` (`2B-T01`), `operational_core_lookups` (`2C-T01`), and `enterprise_module_lookups` (`2D-T01`).

---

## 2. Master 36-Table Inventory & Scope Classification Reconciliation

### 2.1 Domain Group Totals (`G1`–`G7` = Exactly `36` Core New Tables)

| Group | Domain Name | Table ID Range | Exact Count | Scope Breakdown |
|---|---|---|---:|---|
| **G1** | Publishing, Versioning & Release Control Plane | `2F-T01`–`2F-T10` | **10** | `1` Global, `8` Account-Scoped (Pure), `1` Account-Scoped (Append-Only) |
| **G2** | Multi-Tenant Templates & Export/Import | `2F-T11`–`2F-T13` | **3** | `2` Account-Scoped (`Hybrid`), `1` Account-Scoped (Pure) |
| **G3** | Granular Permissions & SoD Governance | `2F-T14`–`2F-T19` | **6** | `3` Account-Scoped (`Hybrid`), `3` Account-Scoped (Pure) |
| **G4** | Forms, Page Layouts & Navigation | `2F-T20`–`2F-T24` | **5** | `2` Global, `2` Account-Scoped (`Hybrid`), `1` Account-Scoped (Pure) |
| **G5** | Custom Entities & Governed Relationships | `2F-T25`–`2F-T28` | **4** | `1` Account-Scoped (`Hybrid`), `3` Account-Scoped (Pure) |
| **G6** | Business Rules, Automations & Portable Queue | `2F-T29`–`2F-T34` | **6** | `2` Account-Scoped (`Hybrid`), `3` Account-Scoped (Pure), `1` Account-Scoped (Append-Only) |
| **G7** | Document & Notification Templates | `2F-T35`–`2F-T36` | **2** | `2` Account-Scoped (`Hybrid`) |
| **TOTAL** | **Package 2F Core Baseline** | **`2F-T01`–`2F-T36`** | **36** | **`3` Global + `12` Hybrid + `19` Pure Account-Scoped + `2` Append-Only = `36`** |

### 2.2 Reconciliation with Package 2E §3.1 Five Primary Scope Classes

Per Package 2E §3.1, FacilityFlow defines **exactly five primary scope classes**. `Hybrid` is an `Account-Scoped` scope variant (nullable `account_id`), and `Append-Only Ledger` is a lifecycle class applied to two `Account-Scoped` event tables (`2F-T10`, `2F-T32`):

| Primary Scope Class (Package 2E §3.1) | Variant / Lifecycle Breakdown | Package 2F Count | Exact Table IDs |
|---|---|---:|---|
| `Platform-Global` | Standard Global (`Controlled Master`) | **3** | `2F-T01`, `2F-T20`, `2F-T21` |
| `Account-Root` | — | **0** | *(None — root remains `2A-T01 accounts`)* |
| `Account-Owned Extension` | — | **0** | *(None)* |
| `Control-Plane` | — | **0** | *(None — `O-1` explicitly deferred)* |
| `Account-Scoped` | Subtotal = **33**, partitioned cleanly into: | **33** | `2F-T02`–`2F-T19`, `2F-T22`–`2F-T36` |
| ↳ `Account-Scoped` + `Hybrid` Variant | Platform (`account_id IS NULL`) + Account (`NOT NULL`) | *(12)* | `2F-T11`, `2F-T12`, `2F-T14`, `2F-T15`, `2F-T19`, `2F-T22`, `2F-T23`, `2F-T25`, `2F-T29`, `2F-T30`, `2F-T35`, `2F-T36` |
| ↳ `Account-Scoped` (Pure, Mutable / Controlled) | Strict `account_id NOT NULL` + `UQ (account_id, id)` | *(19)* | `2F-T02`, `2F-T03`, `2F-T04`, `2F-T05`, `2F-T06`, `2F-T07`, `2F-T08`, `2F-T09`, `2F-T13`, `2F-T16`, `2F-T17`, `2F-T18`, `2F-T24`, `2F-T26`, `2F-T27`, `2F-T28`, `2F-T31`, `2F-T33`, `2F-T34` |
| ↳ `Account-Scoped` + `Append-Only Ledger` | Strict `account_id NOT NULL` + immutable ledger | *(2)* | `2F-T10`, `2F-T32` |
| **Grand Total** | **All Five Primary Scope Classes** | **36** | **Reconciles 100% with Assessment (`3 Global / 12 Hybrid / 19 Account-Scoped / 2 Append-Only = 36`)** |

### 2.3 Master 36-Table Register (`2F-T01`–`2F-T36`)

| Table ID | Group | Exact Logical Table Name | Primary Scope + Variant | Lifecycle Class | Primary Key & Account Key |
|---|---|---|---|---|---|
| `2F-T01` | G1 | `config_schema_compatibility` | `Platform-Global` | Controlled Master | `id` (`UUID`) · Global |
| `2F-T02` | G1 | `config_change_sets` | `Account-Scoped` | Mutable Business | `id` (`UUID`) · `account_id NOT NULL` + `UQ (account_id, id)` |
| `2F-T03` | G1 | `config_artifact_versions` | `Account-Scoped` | Controlled Master | `id` (`UUID`) · `account_id NOT NULL` + `UQ (account_id, id)` |
| `2F-T04` | G1 | `config_releases` | `Account-Scoped` | Controlled Master | `id` (`UUID`) · `account_id NOT NULL` + `UQ (account_id, id)` |
| `2F-T05` | G1 | `config_release_items` | `Account-Scoped` | Controlled Master | `id` (`UUID`) · `account_id NOT NULL` + `UQ (account_id, id)` |
| `2F-T06` | G1 | `config_dependencies` | `Account-Scoped` | Mutable Business | `id` (`UUID`) · `account_id NOT NULL` + `UQ (account_id, id)` |
| `2F-T07` | G1 | `config_validation_runs` | `Account-Scoped` | Mutable Business | `id` (`UUID`) · `account_id NOT NULL` + `UQ (account_id, id)` |
| `2F-T08` | G1 | `config_approvals` | `Account-Scoped` | Mutable Business | `id` (`UUID`) · `account_id NOT NULL` + `UQ (account_id, id)` |
| `2F-T09` | G1 | `account_active_config_releases` | `Account-Scoped` | Controlled Master | `id` (`UUID`) · `account_id NOT NULL` + `UQ (account_id)` + `UQ (account_id, id)` |
| `2F-T10` | G1 | `config_release_events` | `Account-Scoped` | **Append-Only Ledger** | `id` (`UUID`) · `account_id NOT NULL` + `UQ (account_id, id)` |
| `2F-T11` | G2 | `config_template_packs` | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) · `account_id` nullable (`NULL`=platform / `NOT NULL`=account) |
| `2F-T12` | G2 | `config_template_pack_items` | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) · `account_id` nullable (parent-scope parity with `2F-T11`) |
| `2F-T13` | G2 | `config_transfer_jobs` | `Account-Scoped` | Mutable Business | `id` (`UUID`) · `account_id NOT NULL` + `UQ (account_id, id)` |
| `2F-T14` | G3 | `permission_sets` | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) · `account_id` nullable (`NULL`=platform / `NOT NULL`=account) |
| `2F-T15` | G3 | `permission_set_grants` | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) · `account_id` nullable (parent-scope parity with `2F-T14`) |
| `2F-T16` | G3 | `user_permission_set_assignments` | `Account-Scoped` | Mutable Business | `id` (`UUID`) · `account_id NOT NULL` + `UQ (account_id, id)` |
| `2F-T17` | G3 | `field_permission_policies` | `Account-Scoped` | Controlled Master | `id` (`UUID`) · `account_id NOT NULL` + `UQ (account_id, id)` |
| `2F-T18` | G3 | `screen_action_permissions` | `Account-Scoped` | Controlled Master | `id` (`UUID`) · `account_id NOT NULL` + `UQ (account_id, id)` |
| `2F-T19` | G3 | `sod_conflict_rules` | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) · `account_id` nullable (`NULL`=platform / `NOT NULL`=account) |
| `2F-T20` | G4 | `platform_entity_registry` | `Platform-Global` | Controlled Master | `id` (`UUID`) · Global |
| `2F-T21` | G4 | `platform_widget_registry` | `Platform-Global` | Controlled Master | `id` (`UUID`) · Global |
| `2F-T22` | G4 | `form_definitions` | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) · `account_id` nullable (`NULL`=platform / `NOT NULL`=account) |
| `2F-T23` | G4 | `page_layout_definitions` | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) · `account_id` nullable (`NULL`=platform / `NOT NULL`=account) |
| `2F-T24` | G4 | `navigation_config_overrides` | `Account-Scoped` | Controlled Master | `id` (`UUID`) · `account_id NOT NULL` + `UQ (account_id, id)` |
| `2F-T25` | G5 | `custom_entity_definitions` | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) · `account_id` nullable (`NULL`=platform / `NOT NULL`=account) |
| `2F-T26` | G5 | `custom_entity_records` | `Account-Scoped` | Mutable Business | `id` (`UUID`) · `account_id NOT NULL` + `UQ (account_id, id)` |
| `2F-T27` | G5 | `custom_entity_field_indexes` | `Account-Scoped` | Mutable Business | `id` (`UUID`) · `account_id NOT NULL` + `UQ (account_id, id)` |
| `2F-T28` | G5 | `custom_entity_relationships` | `Account-Scoped` | Mutable Business | `id` (`UUID`) · `account_id NOT NULL` + `UQ (account_id, id)` |
| `2F-T29` | G6 | `business_rule_definitions` | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) · `account_id` nullable (`NULL`=platform / `NOT NULL`=account) |
| `2F-T30` | G6 | `automation_definitions` | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) · `account_id` nullable (`NULL`=platform / `NOT NULL`=account) |
| `2F-T31` | G6 | `automation_runs` | `Account-Scoped` | Mutable Business | `id` (`UUID`) · `account_id NOT NULL` + `UQ (account_id, id)` |
| `2F-T32` | G6 | `automation_run_events` | `Account-Scoped` | **Append-Only Ledger** | `id` (`UUID`) · `account_id NOT NULL` + `UQ (account_id, id)` |
| `2F-T33` | G6 | `automation_dead_letters` | `Account-Scoped` | Mutable Business | `id` (`UUID`) · `account_id NOT NULL` + `UQ (account_id, id)` |
| `2F-T34` | G6 | `execution_job_queue` | `Account-Scoped` | Mutable Business | `id` (`UUID`) · `account_id NOT NULL` + `UQ (account_id, id)` |
| `2F-T35` | G7 | `document_templates` | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) · `account_id` nullable (`NULL`=platform / `NOT NULL`=account) |
| `2F-T36` | G7 | `notification_templates` | `Account-Scoped` + `Hybrid` | Controlled Master | `id` (`UUID`) · `account_id` nullable (`NULL`=platform / `NOT NULL`=account) |

---

## 3. Group G1 — Publishing, Versioning & Release Control Plane (`2F-T01`–`2F-T10`, 10 Tables)

### Table `2F-T01` — `facilityflow.config_schema_compatibility`
- **Group:** G1 — Publishing, Versioning & Release Control Plane
- **Purpose & Ownership:** Platform-global registry mapping every No-Code artifact family (`artifact_type`) and metadata JSON schema version (`schema_version`) to its supported FacilityFlow runtime version bounds, canonical JSON Schema digest, and breaking-change migration metadata. Used by the pre-publish validator, runtime bundle compiler, and `.ffconfig` importer across Shared Cloud, Dedicated Cloud, and Customer On-Premise. Owned by M14 Platform Administration.
- **Scope Classification & Account Isolation:** `Platform-Global` (no `account_id`; read-only for all accounts; maintained strictly by platform release engineering / migrations).
- **Lifecycle Class:** `Controlled Master` (soft-archivable via `archived_at`; published schema versions are retained historically for older `.ffconfig` compatibility verification).
- **Dependencies on Existing `2A–2E` Tables:** `user_identities` (`2A-T07`) for audit actors.

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_config_schema_compatibility` |
| `artifact_type` | `VARCHAR(48)` | `NOT NULL` | — | Allowed governable artifact family code (see `ck_csc_artifact_type`) |
| `schema_version` | `VARCHAR(24)` | `NOT NULL` | — | Semantic version string (`^[0-9]+\.[0-9]+\.[0-9]+$`) |
| `min_platform_version` | `VARCHAR(24)` | `NOT NULL` | — | Minimum FacilityFlow runtime release supporting this schema version |
| `max_platform_version` | `VARCHAR(24)` | `NULL` | — | Optional upper runtime release bound if deprecated/retired |
| `schema_sha256` | `CHAR(64)` | `NOT NULL` | — | Lowercase hex SHA-256 of canonical JSON Schema (`^[0-9a-f]{64}$`) |
| `json_schema_doc` | `JSONB` | `NOT NULL` | — | Canonical JSON Schema validating `payload_json` for this `(artifact_type, schema_version)` |
| `compatibility_status` | `VARCHAR(24)` | `NOT NULL` | `'active'` | `CHECK IN ('active','deprecated','retired')` |
| `migration_notes` | `TEXT` | `NULL` | — | Deterministic upgrade notes for cross-version `.ffconfig` imports |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_config_schema_compatibility (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_csc_id_artifact_type (id, artifact_type)` *(candidate unique key supporting type-safe composite foreign keys from `2F-T03` and `2F-T12`, preserving single-column `pk_config_schema_compatibility (id)`)*
  - `ux_csc_artifact_schema_ver` on `(artifact_type, schema_version) WHERE archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_csc_artifact_type`: `artifact_type IN ('role','role_permission','permission_set','permission_set_grant','field_permission_policy','screen_action_permission','sod_conflict_rule','custom_field_definition','custom_entity_definition','form_definition','page_layout_definition','navigation_config_override','saved_view_default','dashboard_profile','metric_definition','report_definition','workflow_definition','approval_policy','approval_step','business_rule_definition','automation_definition','document_template','notification_template','template_pack')`
  - `ck_csc_semver`: `schema_version ~ '^[0-9]+\.[0-9]+\.[0-9]+$'` and `min_platform_version ~ '^[0-9]+\.[0-9]+\.[0-9]+$'` and `(max_platform_version IS NULL OR max_platform_version ~ '^[0-9]+\.[0-9]+\.[0-9]+$')`
  - `ck_csc_sha256`: `schema_sha256 ~ '^[0-9a-f]{64}$'`
  - `ck_csc_status`: `compatibility_status IN ('active','deprecated','retired')`
  - `ck_csc_version`: `version >= 1`
- **Foreign Keys:** `created_by`, `updated_by`, `archived_by` → `facilityflow.user_identities(id) ON DELETE RESTRICT` (`2A-T07`).
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Not applicable (`Platform-Global`).
- **Indexes & Intended Query Use:** `ix_csc_type_status (artifact_type, compatibility_status) WHERE archived_at IS NULL` (validator & importer compatibility lookups).
- **Status, Revision, Concurrency & Immutability Rules:** Once `schema_version` is referenced by any published `config_artifact_versions` or `.ffconfig` manifest, `json_schema_doc` and `schema_sha256` must remain immutable (Stage 4 immutability trigger on non-status fields once active). `config_validation_runs` (`2F-T07`) MUST reject inactive, archived, `'deprecated'`, `'retired'`, or runtime-incompatible (`min_platform_version`/`max_platform_version`) schema versions for new draft artifacts and imported template/export packs, whereas already-published artifacts retain their historical `schema_compatibility_id` references so historical releases and `.ffconfig` packages remain reconstructible.

---

### Table `2F-T02` — `facilityflow.config_change_sets`
- **Group:** G1 — Publishing, Versioning & Release Control Plane
- **Purpose & Ownership:** Governed account-scoped draft workspace collecting one or more staged Layer-2 account configuration artifact changes (including Layer-1 template-pack adoptions/upgrades and `.ffconfig` imports) before validation, preview, approval, and atomic publication. Keeps all in-progress **account-level No-Code Studio edits** isolated from active production configuration. Explicitly excludes Layer-0 platform product/seed releases (governed by platform release migrations) and Layer-1 template-pack catalogue publication (`2F-T11`/`2F-T12`). Owned by M14 Configuration Studio.
- **Scope Classification & Account Isolation:** `Account-Scoped` (`account_id NOT NULL` + `UQ (account_id, id)`).
- **Lifecycle Class:** `Mutable Business` (mutable while in `'draft' | 'validating' | 'in_review' | 'approved'`; frozen once `'published' | 'cancelled'`).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`), `account_memberships` (`2A-T09`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_config_change_sets` |
| `account_id` | `UUID` | `NOT NULL` | — | FK → `accounts(id) ON DELETE RESTRICT` |
| `change_set_code` | `VARCHAR(64)` | `NOT NULL` | — | Human-readable account code (e.g., `CS-2026-0042`) |
| `title` | `VARCHAR(200)` | `NOT NULL` | — | Change set summary title |
| `description` | `TEXT` | `NULL` | — | Rationale / ticket reference |
| `change_category` | `VARCHAR(32)` | `NOT NULL` | `'standard'` | `CHECK IN ('standard','security_governance','template_upgrade','import','rollback')` |
| `risk_tier` | `VARCHAR(16)` | `NOT NULL` | `'medium'` | `CHECK IN ('low','medium','high','critical')` — drives dual-control SoD |
| `base_release_id` | `UUID` | `NULL` | — | Composite FK → `config_releases(account_id, id) ON DELETE RESTRICT`; active release at branch/open time for optimistic drift detection |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK IN ('draft','validating','in_review','approved','published','rejected','cancelled')` |
| `owner_membership_id` | `UUID` | `NOT NULL` | — | Composite FK → `account_memberships(account_id, id) ON DELETE RESTRICT` |
| `submitted_at` | `TIMESTAMPTZ` | `NULL` | — | Timestamp submitted for approval |
| `submitted_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `published_at` | `TIMESTAMPTZ` | `NULL` | — | Timestamp atomically published into `config_releases` |
| `last_validation_status` | `VARCHAR(24)` | `NOT NULL` | `'not_run'` | `CHECK IN ('not_run','passed','failed','stale')` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_config_change_sets (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_config_change_sets_account_id_id (account_id, id)`
  - `ux_ccs_account_code` on `(account_id, lower(change_set_code)) WHERE archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_ccs_category`, `ck_ccs_risk_tier`, `ck_ccs_status`, `ck_ccs_last_validation`, `ck_ccs_version`
  - `ck_ccs_published_ts`: `(status <> 'published' OR published_at IS NOT NULL)`
- **Foreign Keys:**
  - `fk_ccs_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_ccs_owner_membership`: `(account_id, owner_membership_id)` → `account_memberships(account_id, id) ON DELETE RESTRICT`
  - `fk_ccs_base_release`: `(account_id, base_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT` *(nullable; added in Phase 2 of Stage 4 creation DAG so `config_change_sets` ↔ `config_releases` has no creation-time deadlock; note `config_releases.change_set_id` owns the publication link rather than a circular `published_release_id` column here)*
  - `submitted_by`, `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** All intra-account FKs use composite `(account_id, <ref_id>)`. Zero Hybrid target FKs.
- **Indexes & Intended Query Use:**
  - `ix_ccs_account_status_updated (account_id, status, updated_at DESC) WHERE archived_at IS NULL` (Change-Set queue in Configuration Studio)
  - `ix_ccs_account_owner (account_id, owner_membership_id, status) WHERE archived_at IS NULL` (My Draft Change Sets)
- **Status, Revision, Concurrency & Immutability Rules:** Stage 4 trigger freezes all columns once `status IN ('published','cancelled')`. Any modification to child `config_artifact_versions` resets `last_validation_status = 'stale'` and invalidates prior pending/approved `config_approvals` for that change set. Publication verifies `base_release_id` against `account_active_config_releases.active_release_id` (or requires explicit rebase/conflict resolution if drifted).

---

### Table `2F-T03` — `facilityflow.config_artifact_versions`
- **Group:** G1 — Publishing, Versioning & Release Control Plane
- **Purpose & Ownership:** Unified immutable versioned store for **account-scoped governed configuration artifact payloads** (`account_id NOT NULL`) staged and published across all account-level governable artifact families (forms, page layouts, navigation overrides, custom entities, custom field definitions, roles, role permissions, permission sets, FLS policies, screen/action rights, SoD rules, workflows, approval policies/steps, business rules, automations, dashboards, metrics, reports, governed role-default saved views, document templates, notification templates, and pinned `'template_pack'` adoption references). Resolves Draft + Active coexistence for non-revisioned account rows (`2A-T05`, `2A-T06`, `2C-T02`, `2C-T06`, `2D-T42`, `2D-T56`) under ratified `D-02` Option A while preserving stable logical anchor UUIDs. **Explicit Scope Boundary:** Because `account_id` is `NOT NULL`, `2F-T03` does **not** store Layer-0 `Platform-Global` registries (`2F-T01`, `2F-T20`, `2F-T21`), Layer-0 platform-seeded Hybrid baseline rows (`account_id IS NULL`), Layer-1 platform pack publication manifests (`2F-T11`/`2F-T12`), or Layer-3 personal preferences (`2A-T09.preferences_json`, personal `2C-T06`). Owned by M14 Configuration Studio.
- **Scope Classification & Account Isolation:** `Account-Scoped` (`account_id NOT NULL` + `UQ (account_id, id)`).
- **Lifecycle Class:** `Controlled Master` (mutable only while `lifecycle_status = 'draft'`; strictly immutable once `lifecycle_status IN ('published','superseded','rolled_back')`).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_config_artifact_versions` |
| `account_id` | `UUID` | `NOT NULL` | — | FK → `accounts(id) ON DELETE RESTRICT` |
| `change_set_id` | `UUID` | `NOT NULL` | — | Composite FK → `config_change_sets(account_id, id) ON DELETE RESTRICT` |
| `artifact_type` | `VARCHAR(48)` | `NOT NULL` | — | Governable artifact family code matching `config_schema_compatibility` |
| `artifact_key` | `VARCHAR(160)` | `NOT NULL` | — | Stable logical business key within `(account_id, artifact_type)` (for `'template_pack'`: canonical `concat(lower(pack_code), '@', pack_version)`) |
| `logical_anchor_id` | `UUID` | `NOT NULL` | — | Stable logical UUID of the governed artifact (`<target_table>.id`) resolved strictly via the immutable 24-entry `artifact_type` → target-table allowlist (`§10.1(D)`); for `'template_pack'`, equals the exact `config_template_packs.id` (`2F-T11`) of the account adoption snapshot; never a generic polymorphic FK |
| `artifact_revision` | `INTEGER` | `NOT NULL` | — | Strictly monotonic positive integer per `(account_id, artifact_type, logical_anchor_id)` (`CHECK >= 1`; `= 1` for `'create'`, `>= 2` for `'update'/'archive'/'restore'`) |
| `operation_type` | `VARCHAR(16)` | `NOT NULL` | — | `CHECK IN ('create','update','archive','restore')` — explicit operation required from authoring/compiler service (no default) |
| `schema_compatibility_id` | `UUID` | `NOT NULL` | — | Type-safe composite FK `(schema_compatibility_id, artifact_type)` → `config_schema_compatibility(id, artifact_type) ON DELETE RESTRICT` (`Platform-Global`) |
| `payload_json` | `JSONB` | `NOT NULL` | — | Canonical validated artifact payload (zero secrets, zero raw executable code; for `'template_pack'`, stages the complete adoption-snapshot manifest & item digests materialized atomically on publish) |
| `payload_sha256` | `CHAR(64)` | `NOT NULL` | — | Lowercase hex SHA-256 of canonicalized `payload_json` (`^[0-9a-f]{64}$`) |
| `parent_artifact_version_id` | `UUID` | `NULL` | — | 4-column self composite FK `(account_id, parent_artifact_version_id, artifact_type, logical_anchor_id)` → `config_artifact_versions(account_id, id, artifact_type, logical_anchor_id) ON DELETE RESTRICT` (`NULL` for `'create'`; mandatory for `'update'/'archive'/'restore'`) |
| `lifecycle_status` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK IN ('draft','published','superseded','rolled_back','abandoned')` (strictly forward transitions only) |
| `published_at` | `TIMESTAMPTZ` | `NULL` | — | Populated atomically on release publication |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp (allowed only for `'abandoned'` drafts) |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_config_artifact_versions (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_config_artifact_versions_account_id_id (account_id, id)`
  - `uq_cav_account_id_type_anchor (account_id, id, artifact_type, logical_anchor_id)` *(candidate unique key supporting type- and anchor-safe parent-lineage FK `fk_cav_parent_ver` without adding columns)*
  - `ux_cav_anchor_rev` on `(account_id, artifact_type, logical_anchor_id, artifact_revision) WHERE lifecycle_status IN ('published','superseded','rolled_back')` *(guarantees strict uniqueness of every immutable revision while permitting concurrent open drafts in separate change sets to coexist cleanly until serialized publish rebase enforcement)*
  - `ux_cav_changeset_anchor` on `(account_id, change_set_id, artifact_type, logical_anchor_id) WHERE archived_at IS NULL` (at most one staged change per logical artifact inside a single change set)
- **CHECK Constraints:**
  - `ck_cav_artifact_type` (same controlled set as `2F-T01`), `ck_cav_rev_pos` (`artifact_revision >= 1`), `ck_cav_operation` (`operation_type IN ('create','update','archive','restore')`), `ck_cav_operation_lineage` (`(operation_type = 'create' AND parent_artifact_version_id IS NULL AND artifact_revision = 1) OR (operation_type IN ('update','archive','restore') AND parent_artifact_version_id IS NOT NULL AND artifact_revision >= 2)`), `ck_cav_sha256`, `ck_cav_lifecycle`, `ck_cav_pub_ts` (`lifecycle_status <> 'published' OR published_at IS NOT NULL`), `ck_cav_no_self_parent` (`parent_artifact_version_id IS NULL OR parent_artifact_version_id <> id`), `ck_cav_version` (`version >= 1`)
- **Foreign Keys:**
  - `fk_cav_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_cav_change_set`: `(account_id, change_set_id)` → `config_change_sets(account_id, id) ON DELETE RESTRICT`
  - `fk_cav_schema_compat`: `(schema_compatibility_id, artifact_type)` → `config_schema_compatibility(id, artifact_type) ON DELETE RESTRICT` *(prevents cross-type schema references declaratively)*
  - `fk_cav_parent_ver`: `(account_id, parent_artifact_version_id, artifact_type, logical_anchor_id)` → `config_artifact_versions(account_id, id, artifact_type, logical_anchor_id) ON DELETE RESTRICT` *(under PostgreSQL default `MATCH SIMPLE`, skipped cleanly when `parent_artifact_version_id IS NULL` for `'create'`; declaratively guarantees same-account, same-`artifact_type`, and same-`logical_anchor_id` lineage for `'update'`, `'archive'`, and `'restore'`)*
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Account-safe composite FKs on `change_set_id` and `parent_artifact_version_id` (type- and anchor-scoped); type-safe composite FK `(schema_compatibility_id, artifact_type)` targets `Platform-Global` `2F-T01(id, artifact_type)`. `logical_anchor_id` is explicitly NOT a generic polymorphic FK; it is verified via the fixed 24-entry `artifact_type` → target-table allowlist (`§10.1(D)`) and operation-specific ownership/lineage rules.
- **Indexes & Intended Query Use:**
  - `ix_cav_account_type_key_rev (account_id, artifact_type, lower(artifact_key), artifact_revision DESC) WHERE archived_at IS NULL` (artifact history & diff browser)
  - `ix_cav_account_changeset (account_id, change_set_id) WHERE archived_at IS NULL` (change-set manifest loader)
- **Status, Revision, Lineage, Concurrency & Immutability Rules:** Stage 4 trigger enforces strict immutability of `payload_json`, `payload_sha256`, `artifact_type`, `artifact_key`, `logical_anchor_id`, `artifact_revision`, `operation_type`, `parent_artifact_version_id`, and `schema_compatibility_id` once `lifecycle_status <> 'draft'`; `lifecycle_status` transitions strictly forward (`'draft' -> 'published' -> 'superseded' | 'rolled_back'`, or `'draft' -> 'abandoned'`), and published/superseded/rolled-back rows can never be archived, deleted, or transitioned backward (historical versions restored by `rollback_forward` remain in their valid immutable status and are activated via `2F-T05.inclusion_mode = 'restored_by_rollback'`). Authoring/compiler service MUST explicitly supply `operation_type` (`'create'`, `'update'`, `'archive'`, or `'restore'`; no default). Both `config_validation_runs` (`2F-T07`) and Stage 4 publish-time static type-specific resolver checks (zero dynamic SQL identifier concatenation, executed inside the same serialized `FOR UPDATE` publish transaction to eliminate TOCTOU gaps) enforce the complete operation-specific `logical_anchor_id`, `parent_artifact_version_id`, monotonic `artifact_revision` successor (handling both linear updates and post-rollback forward branches), concurrent-draft stale-branch rejection/rebase, and `template_pack` staged-materialization rules (`§10.1(D)` & `§10.2`), failing closed on unknown `artifact_type`, missing or wrong-account targets, mismatched keys, ineligible parent/target lifecycle state, or any attempt to edit/archive/restore platform-seeded (`account_id IS NULL`) rows through account releases.

---

### Table `2F-T04` — `facilityflow.config_releases`
- **Group:** G1 — Publishing, Versioning & Release Control Plane
- **Purpose & Ownership:** Immutable, cryptographically hashed account configuration release snapshots produced atomically when an approved `config_change_set` (or forward-recovery rollback) is published. Serves as the pinned provenance anchor for active runtime bundles, in-flight `workflow_runs` (`2D-T49`), and `automation_runs` (`2F-T31`). Owned by M14 Configuration Studio.
- **Scope Classification & Account Isolation:** `Account-Scoped` (`account_id NOT NULL` + `UQ (account_id, id)`).
- **Lifecycle Class:** `Controlled Master` (strictly immutable once `release_status IN ('published','superseded','rolled_back')`).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_config_releases` |
| `account_id` | `UUID` | `NOT NULL` | — | FK → `accounts(id) ON DELETE RESTRICT` |
| `release_number` | `INTEGER` | `NOT NULL` | — | Monotonically increasing integer per account (`1, 2, 3...`, `CHECK >= 1`) |
| `release_tag` | `VARCHAR(64)` | `NOT NULL` | — | Human-readable tag (e.g., `rel-2026.12.09-001`) |
| `release_type` | `VARCHAR(24)` | `NOT NULL` | `'standard'` | `CHECK IN ('initial_seed','standard','template_upgrade','import','rollback_forward')` |
| `change_set_id` | `UUID` | `NULL` | — | Composite FK → `config_change_sets(account_id, id) ON DELETE RESTRICT` (`NULL` permitted only for `'initial_seed'` or direct `'rollback_forward'`) |
| `previous_release_id` | `UUID` | `NULL` | — | Self composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` (linear release chain) |
| `rollback_of_release_id` | `UUID` | `NULL` | — | Self composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` (target historical release restored by forward recovery) |
| `manifest_sha256` | `CHAR(64)` | `NOT NULL` | — | Lowercase hex SHA-256 of sorted `(artifact_type, logical_anchor_id, artifact_revision, payload_sha256)` manifest |
| `artifact_count` | `INTEGER` | `NOT NULL` | `0` | Exact count of `config_release_items` rows (`CHECK >= 0`) |
| `release_status` | `VARCHAR(24)` | `NOT NULL` | `'published'` | `CHECK IN ('published','superseded','rolled_back')` |
| `release_notes` | `TEXT` | `NULL` | — | Summary of published changes or rollback reason |
| `published_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Atomic publication timestamp |
| `published_by` | `UUID` | `NOT NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Always `NULL` for published releases (retained permanently for audit/provenance) |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_config_releases (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_config_releases_account_id_id (account_id, id)`
  - `ux_cr_account_release_number` on `(account_id, release_number)`
  - `ux_cr_account_release_tag` on `(account_id, lower(release_tag))`
  - `ux_cr_account_changeset` on `(account_id, change_set_id) WHERE change_set_id IS NOT NULL` (each change set publishes at most one release)
- **CHECK Constraints:**
  - `ck_cr_release_number` (`release_number >= 1`), `ck_cr_release_type`, `ck_cr_sha256`, `ck_cr_artifact_count` (`artifact_count >= 0`), `ck_cr_status`, `ck_cr_rollback_ref` (`release_type <> 'rollback_forward' OR rollback_of_release_id IS NOT NULL`), `ck_cr_no_self_ref` (`(previous_release_id IS NULL OR previous_release_id <> id) AND (rollback_of_release_id IS NULL OR rollback_of_release_id <> id)`), `ck_cr_never_archived` (`archived_at IS NULL`), `ck_cr_version` (`version >= 1`)
- **Foreign Keys:**
  - `fk_cr_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_cr_change_set`: `(account_id, change_set_id)` → `config_change_sets(account_id, id) ON DELETE RESTRICT`
  - `fk_cr_prev_release`: `(account_id, previous_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `fk_cr_rollback_release`: `(account_id, rollback_of_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `published_by`, `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** All self and change-set references use composite `(account_id, id)`. Zero Hybrid target FKs.
- **Indexes & Intended Query Use:**
  - `ix_cr_account_published_desc (account_id, release_number DESC)` (release history timeline & rollback selector)
  - `ix_cr_account_status (account_id, release_status, published_at DESC)` (active/superseded release lookup)
- **Status, Revision, Concurrency & Immutability Rules:** Serialized per-account during publish or forward-recovery rollback by locking the account's row in `account_active_config_releases` (`2F-T09`). Inside that single atomic publication transaction (all committing or rolling back together): (a) any staged `'template_pack'` adoption/upgrade snapshot (`2F-T03`, `operation_type = 'create'`) is materialized first at lowest `apply_order` (`10`) into `config_template_packs` (`2F-T11`, transient `'draft'`) + cloned `config_template_pack_items` (`2F-T12`) and immediately transitioned to `'published'` (frozen) before Layer-2 projections reference `template_pack_id` (`§10.2`), (b) newly staged `config_artifact_versions` (`2F-T03`) transition out of `'draft'` to `'published'` while replaced active versions transition `'published' -> 'superseded'`, (c) `config_releases` (`2F-T04`) and its complete `config_release_items` (`2F-T05`) manifest are written with exact `artifact_count` parity (`COUNT(config_release_items)` for that release) and `manifest_sha256` verified against the canonical ordered item manifest, (d) live account projections are applied, and (e) `account_active_config_releases` (`2F-T09`) advances atomically. For forward-recovery rollbacks (`release_type = 'rollback_forward'`), `previous_release_id` records the superseded active release being rolled back and `rollback_of_release_id` records the target historical release being restored. Stage 4 trigger forbids any mutation of `release_number`, `release_tag`, `change_set_id`, `previous_release_id`, `rollback_of_release_id`, `manifest_sha256`, `artifact_count`, `published_at`, `published_by`, and forbids deletion/archival; only `release_status` may transition `'published' -> 'superseded' | 'rolled_back'` when a newer release takes effect.

---

### Table `2F-T05` — `facilityflow.config_release_items`
- **Group:** G1 — Publishing, Versioning & Release Control Plane
- **Purpose & Ownership:** Immutable join manifest binding a `config_releases` snapshot (`2F-T04`) to the exact set of `config_artifact_versions` (`2F-T03`) constituting that release (both newly changed items and carried-forward active snapshot pointers so every release is self-contained and reconstructible without walking arbitrary history). Owned by M14 Configuration Studio.
- **Scope Classification & Account Isolation:** `Account-Scoped` (`account_id NOT NULL` + `UQ (account_id, id)`).
- **Lifecycle Class:** `Controlled Master` (strictly immutable once inserted inside the atomic publish transaction).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_config_release_items` |
| `account_id` | `UUID` | `NOT NULL` | — | FK → `accounts(id) ON DELETE RESTRICT` |
| `config_release_id` | `UUID` | `NOT NULL` | — | Composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` |
| `artifact_version_id` | `UUID` | `NOT NULL` | — | Composite FK → `config_artifact_versions(account_id, id) ON DELETE RESTRICT` |
| `artifact_type` | `VARCHAR(48)` | `NOT NULL` | — | Denormalized from `2F-T03` for uniqueness & fast bundle compilation (verified by Stage 4 trigger) |
| `logical_anchor_id` | `UUID` | `NOT NULL` | — | Denormalized from `2F-T03` so each release contains at most one active version per logical artifact |
| `inclusion_mode` | `VARCHAR(24)` | `NOT NULL` | `'changed'` | `CHECK IN ('changed','carried_forward','removed_in_release','restored_by_rollback')` |
| `apply_order` | `INTEGER` | `NOT NULL` | `100` | Deterministic topological apply order (`CHECK >= 1`) |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Always `NULL` (immutable snapshot rows) |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_config_release_items (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_config_release_items_account_id_id (account_id, id)`
  - `ux_cri_release_anchor` on `(account_id, config_release_id, artifact_type, logical_anchor_id)` (guarantees zero duplicate logical artifacts in a single release)
  - `ux_cri_release_version` on `(account_id, config_release_id, artifact_version_id)`
- **CHECK Constraints:**
  - `ck_cri_artifact_type`, `ck_cri_inclusion_mode`, `ck_cri_apply_order` (`apply_order >= 1`), `ck_cri_never_archived` (`archived_at IS NULL`), `ck_cri_version` (`version >= 1`)
- **Foreign Keys:**
  - `fk_cri_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_cri_release`: `(account_id, config_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `fk_cri_artifact_version`: `(account_id, artifact_version_id)` → `config_artifact_versions(account_id, id) ON DELETE RESTRICT`
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** All FKs are account-safe composite FKs. Zero Hybrid target FKs.
- **Indexes & Intended Query Use:**
  - `ix_cri_release_type_order (account_id, config_release_id, artifact_type, apply_order)` (runtime bundle compilation & deterministic release application)
  - `ix_cri_artifact_version (account_id, artifact_version_id)` (reverse lookup: which releases included a given version)
- **Status, Revision, Concurrency & Immutability Rules (Stage 4 Publication Manifest Contract):** Same-account composite FKs (`fk_cri_release`, `fk_cri_artifact_version`) and `ux_cri_release_anchor` (at most one manifest item per `(account_id, config_release_id, artifact_type, logical_anchor_id)`) are paired with mandatory Stage 4 database enforcement verifying that: (1) denormalized `artifact_type` and `logical_anchor_id` exactly match the referenced `config_artifact_versions` (`2F-T03`) row; (2) zero `'draft'` or `'abandoned'` artifact versions may enter a published release manifest — newly staged versions MUST transition to `'published'` within the same publish transaction, while `carried_forward`, `restored_by_rollback`, and `removed_in_release` historical versions MUST remain in valid immutable states (`'published'`, `'superseded'`, or `'rolled_back'`); (3) parent `config_releases.artifact_count` equals the exact row count of `config_release_items` for that release and `config_releases.manifest_sha256` matches the canonical ordered item manifest digest; (4) within any single release manifest, for each `lower(pack_code)` at most ONE `artifact_type = 'template_pack'` item may carry an active `inclusion_mode IN ('changed','carried_forward','restored_by_rollback')`, while any replaced or rolled-back prior snapshot pin for that `pack_code` enters the transition release with `inclusion_mode = 'removed_in_release'` (leaving the underlying `2F-T11`/`2F-T12` snapshot rows `'published'`, unarchived, and untouched); (5) `2F-T11`/`2F-T12` adoption snapshot materialization/freeze (where applicable), `config_releases` (`2F-T04`), `config_release_items` (`2F-T05`), `config_artifact_versions` (`2F-T03`) lifecycle transitions, live projections, and `account_active_config_releases` (`2F-T09`) commit or roll back atomically in one transaction; and (6) any `UPDATE` or `DELETE` on `config_release_items` after insertion is unconditionally rejected.

---

### Table `2F-T06` — `facilityflow.config_dependencies`
- **Group:** G1 — Publishing, Versioning & Release Control Plane
- **Purpose & Ownership:** Directed dependency graph edges extracted deterministically during validation between a source `config_artifact_versions` record and its referenced configuration targets (e.g., Form → Custom Field, Automation → Notification Template, Screen Action → Custom Entity, Approval Step → Role). Prevents broken publishes, detects circular references, and powers impact-analysis warnings before archiving/removing artifacts. Owned by M14 Configuration Studio.
- **Scope Classification & Account Isolation:** `Account-Scoped` (`account_id NOT NULL` + `UQ (account_id, id)`).
- **Lifecycle Class:** `Mutable Business` (recomputed while source `config_artifact_versions` is `'draft'`; frozen once source artifact version is published).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_config_dependencies` |
| `account_id` | `UUID` | `NOT NULL` | — | FK → `accounts(id) ON DELETE RESTRICT` |
| `source_artifact_version_id` | `UUID` | `NOT NULL` | — | Composite FK → `config_artifact_versions(account_id, id) ON DELETE RESTRICT` |
| `dependency_kind` | `VARCHAR(32)` | `NOT NULL` | — | `CHECK IN ('requires_artifact','requires_platform_entity','requires_platform_widget','requires_permission_key','requires_lookup_code')` |
| `target_artifact_version_id` | `UUID` | `NULL` | — | Composite FK → `config_artifact_versions(account_id, id) ON DELETE RESTRICT` (populated when referencing another account artifact version) |
| `target_artifact_type` | `VARCHAR(48)` | `NULL` | — | Target family code when referencing an artifact or platform template |
| `target_logical_key` | `VARCHAR(160)` | `NOT NULL` | — | Stable target identifier (logical key, entity key, widget key, or permission key) |
| `target_logical_anchor_id` | `UUID` | `NULL` | — | Optional UUID of platform-seeded or account logical target |
| `is_hard_dependency` | `BOOLEAN` | `NOT NULL` | `true` | `true` blocks publish/archive if missing; `false` emits warning |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_config_dependencies (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_config_dependencies_account_id_id (account_id, id)`
  - `ux_cdep_edge` on `(account_id, source_artifact_version_id, dependency_kind, COALESCE(target_artifact_type, ''), lower(target_logical_key)) WHERE archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_cdep_kind`, `ck_cdep_no_self_edge` (`target_artifact_version_id IS NULL OR target_artifact_version_id <> source_artifact_version_id`), `ck_cdep_version` (`version >= 1`)
- **Foreign Keys:**
  - `fk_cdep_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_cdep_source_ver`: `(account_id, source_artifact_version_id)` → `config_artifact_versions(account_id, id) ON DELETE RESTRICT`
  - `fk_cdep_target_ver`: `(account_id, target_artifact_version_id)` → `config_artifact_versions(account_id, id) ON DELETE RESTRICT`
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Account-safe composite FKs on both `source_artifact_version_id` and `target_artifact_version_id`. Zero Hybrid target FKs. Target-resolution scope rules (logical integrity contract + mandatory Stage 4 validation/trigger enforcement):
  - When `target_artifact_version_id IS NOT NULL`: same-account composite FK `(account_id, target_artifact_version_id)` resolves the target in `2F-T03`, and denormalized `target_artifact_type`, `target_logical_key`, and `target_logical_anchor_id` MUST exactly match the referenced `2F-T03` row (requiring `dependency_kind = 'requires_artifact'`).
  - When `target_artifact_version_id IS NULL`: `(dependency_kind, target_artifact_type, target_logical_key, target_logical_anchor_id)` MUST resolve strictly through the fixed 24-entry `artifact_type` allowlist (`§10.1(D)`) or platform registries (`2F-T20` for `'requires_platform_entity'`, `2F-T21` for `'requires_platform_widget'`, `2A-T04` for `'requires_permission_key'`, `2B/2C/2D-T01` for `'requires_lookup_code'`) to an approved platform (`account_id IS NULL`) or same-account (`target.account_id = NEW.account_id`) target — **never** a cross-account target.
- **Indexes & Intended Query Use:**
  - `ix_cdep_source (account_id, source_artifact_version_id) WHERE archived_at IS NULL` (forward dependency resolution)
  - `ix_cdep_target_key (account_id, target_artifact_type, lower(target_logical_key)) WHERE archived_at IS NULL` (reverse "where used" impact analysis before archiving a field/entity/template)
- **Status, Revision, Concurrency & Immutability Rules:** Stage 4 trigger prevents modification/archival once the parent `source_artifact_version_id` transitions out of `'draft'`, and enforces `dependency_kind`-to-target consistency plus denormalized-field parity whenever `target_artifact_version_id IS NOT NULL`. Hard dependencies (`is_hard_dependency = true`) MUST block publication inside `config_validation_runs` (`2F-T07`) and the publish transaction whenever the resolved target is missing, archived, inactive, schema-incompatible, or outside platform/same-account scope.

---

### Table `2F-T07` — `facilityflow.config_validation_runs`
- **Group:** G1 — Publishing, Versioning & Release Control Plane
- **Purpose & Ownership:** Deterministic pre-publish, preview, and pre-import validation execution records capturing JSON Schema verification, AST safety checks, dependency/cycle analysis, SoD conflict detection, and compatibility checks against `config_schema_compatibility` (`2F-T01`). Owned by M14 Configuration Studio.
- **Scope Classification & Account Isolation:** `Account-Scoped` (`account_id NOT NULL` + `UQ (account_id, id)`).
- **Lifecycle Class:** `Mutable Business` (mutable while `'queued' | 'running'`; **frozen upon terminal states `'passed' | 'failed' | 'errored' | 'cancelled'`**).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_config_validation_runs` |
| `account_id` | `UUID` | `NOT NULL` | — | FK → `accounts(id) ON DELETE RESTRICT` |
| `change_set_id` | `UUID` | `NOT NULL` | — | Composite FK → `config_change_sets(account_id, id) ON DELETE RESTRICT` |
| `evaluated_against_release_id` | `UUID` | `NULL` | — | Composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` |
| `change_set_snapshot_sha256` | `CHAR(64)` | `NOT NULL` | — | SHA-256 of all staged artifact digests at validation start (detects post-validation drift) |
| `run_mode` | `VARCHAR(24)` | `NOT NULL` | `'pre_publish'` | `CHECK IN ('draft_check','preview_build','pre_publish','import_dry_run')` |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'queued'` | `CHECK IN ('queued','running','passed','failed','errored','cancelled')` |
| `error_count` | `INTEGER` | `NOT NULL` | `0` | Blocking error count (`CHECK >= 0`) |
| `warning_count` | `INTEGER` | `NOT NULL` | `0` | Non-blocking warning count (`CHECK >= 0`) |
| `findings_json` | `JSONB` | `NOT NULL` | `'[]'::jsonb` | Structured deterministic findings list (rule code, severity, artifact key, JSON pointer, message) |
| `started_at` | `TIMESTAMPTZ` | `NULL` | — | Execution start timestamp |
| `completed_at` | `TIMESTAMPTZ` | `NULL` | — | Execution completion timestamp |
| `triggered_by` | `UUID` | `NOT NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `correlation_id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Links to `config_release_events` (`2F-T10`) & `audit_logs` (`2D-T45`) |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_config_validation_runs (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_config_validation_runs_account_id_id (account_id, id)`
- **CHECK Constraints:**
  - `ck_cvr_sha256` (`change_set_snapshot_sha256 ~ '^[0-9a-f]{64}$'`), `ck_cvr_run_mode`, `ck_cvr_status`, `ck_cvr_counts` (`error_count >= 0 AND warning_count >= 0`), `ck_cvr_pass_zero_errors` (`status <> 'passed' OR error_count = 0`), `ck_cvr_time_order` (`completed_at IS NULL OR started_at IS NULL OR completed_at >= started_at`), `ck_cvr_version` (`version >= 1`)
- **Foreign Keys:**
  - `fk_cvr_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_cvr_change_set`: `(account_id, change_set_id)` → `config_change_sets(account_id, id) ON DELETE RESTRICT`
  - `fk_cvr_eval_release`: `(account_id, evaluated_against_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `triggered_by`, `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Account-safe composite FKs on `change_set_id` and `evaluated_against_release_id`. Zero Hybrid target FKs.
- **Indexes & Intended Query Use:**
  - `ix_cvr_account_changeset_created (account_id, change_set_id, created_at DESC) WHERE archived_at IS NULL` (latest validation gate check before approval/publish)
- **Status, Revision, Concurrency & Immutability Rules:** Stage 4 trigger freezes rows once `status IN ('passed','failed','errored','cancelled')`. Validation MUST reject any `config_schema_compatibility` (`2F-T01`) reference that is inactive, archived, `'deprecated'`, `'retired'`, or incompatible with the target platform runtime version for new draft artifacts and imported `.ffconfig` / template packs (without invalidating historical published release references), and MUST enforce operation-specific `logical_anchor_id` allowlist/ownership checks (`§10.1(D)`) and `config_dependencies` (`2F-T06`) hard-dependency reachability. Publishing strictly requires a `'passed'` validation run whose `change_set_snapshot_sha256` matches the current staged digest and whose `evaluated_against_release_id` equals `account_active_config_releases.active_release_id`.

---

### Table `2F-T08` — `facilityflow.config_approvals`
- **Group:** G1 — Publishing, Versioning & Release Control Plane
- **Purpose & Ownership:** Traceable governance approval decisions for `config_change_sets` (`2F-T02`), enforcing dual-control Separation of Duties (SoD) according to `account_configurations.config_approval_policy` (`2A-T02`) and `config_change_sets.risk_tier`. Owned by M14 Configuration Governance.
- **Scope Classification & Account Isolation:** `Account-Scoped` (`account_id NOT NULL` + `UQ (account_id, id)`).
- **Lifecycle Class:** `Mutable Business` (mutable only while `decision_status = 'pending'`; **frozen once `'approved' | 'rejected' | 'withdrawn' | 'invalidated'`**).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`), `account_memberships` (`2A-T09`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_config_approvals` |
| `account_id` | `UUID` | `NOT NULL` | — | FK → `accounts(id) ON DELETE RESTRICT` |
| `change_set_id` | `UUID` | `NOT NULL` | — | Composite FK → `config_change_sets(account_id, id) ON DELETE RESTRICT` |
| `validation_run_id` | `UUID` | `NOT NULL` | — | Composite FK → `config_validation_runs(account_id, id) ON DELETE RESTRICT` (exact validated snapshot approved) |
| `approval_sequence` | `SMALLINT` | `NOT NULL` | `1` | Ordered approval stage (`CHECK >= 1`) |
| `requested_by_user_id` | `UUID` | `NOT NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `approver_membership_id` | `UUID` | `NOT NULL` | — | Composite FK → `account_memberships(account_id, id) ON DELETE RESTRICT` |
| `approver_user_id` | `UUID` | `NOT NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` (verified to match `approver_membership_id.user_identity_id`) |
| `decision_status` | `VARCHAR(24)` | `NOT NULL` | `'pending'` | `CHECK IN ('pending','approved','rejected','withdrawn','invalidated')` |
| `decision_notes` | `TEXT` | `NULL` | — | Approver rationale / rejection remarks |
| `decided_at` | `TIMESTAMPTZ` | `NULL` | — | Timestamp of final decision |
| `sod_override_flag` | `BOOLEAN` | `NOT NULL` | `false` | Always `false` under dual-control policies (`true` only when account policy is `'single_admin'` and risk tier permits) |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp (disallowed for decided rows) |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_config_approvals (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_config_approvals_account_id_id (account_id, id)`
  - `ux_cappr_active_approver` on `(account_id, change_set_id, validation_run_id, approver_user_id) WHERE decision_status IN ('pending','approved') AND archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_cappr_seq` (`approval_sequence >= 1`), `ck_cappr_status`, `ck_cappr_decided_ts` (`decision_status = 'pending' OR decided_at IS NOT NULL`), `ck_cappr_sod_self_approval` (`sod_override_flag = true OR approver_user_id <> requested_by_user_id`), `ck_cappr_version` (`version >= 1`)
- **Foreign Keys:**
  - `fk_cappr_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_cappr_change_set`: `(account_id, change_set_id)` → `config_change_sets(account_id, id) ON DELETE RESTRICT`
  - `fk_cappr_validation_run`: `(account_id, validation_run_id)` → `config_validation_runs(account_id, id) ON DELETE RESTRICT`
  - `fk_cappr_approver_membership`: `(account_id, approver_membership_id)` → `account_memberships(account_id, id) ON DELETE RESTRICT`
  - `requested_by_user_id`, `approver_user_id`, `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** All intra-account FKs use composite `(account_id, id)`. Zero Hybrid target FKs.
- **Indexes & Intended Query Use:**
  - `ix_cappr_account_changeset (account_id, change_set_id, decision_status)` (publish gate check)
  - `ix_cappr_approver_inbox (account_id, approver_membership_id, decision_status) WHERE decision_status = 'pending'` (pending approval inbox)
- **Status, Revision, Concurrency & Immutability Rules:** Stage 4 triggers verify: (a) `approver_user_id` matches `account_memberships.user_identity_id`, (b) `validation_run_id` belongs to `change_set_id` and has `status = 'passed'`, (c) when `account_configurations.config_approval_policy` requires dual control (`dual_control_all`, or `dual_control_high_risk` with `risk_tier IN ('high','critical')` or `change_category = 'security_governance'`), `sod_override_flag` MUST be `false` AND `approver_user_id <> change_set.created_by` AND `approver_user_id <> requested_by_user_id`, and (d) once decided (`approved|rejected|withdrawn|invalidated`), rows are frozen permanently.

---

### Table `2F-T09` — `facilityflow.account_active_config_releases`
- **Group:** G1 — Publishing, Versioning & Release Control Plane
- **Purpose & Ownership:** Dedicated 1:1 per-account atomic active-release pointer and monotonic `config_etag` cache-invalidation coordinator. Deliberately separated from `account_configurations` (`2A-T02`) to eliminate hot-row lock contention while providing single-row serialization for atomic publish and forward-recovery rollback transactions. Owned by M14 Configuration Runtime.
- **Scope Classification & Account Isolation:** `Account-Scoped` (`account_id NOT NULL` + `UQ (account_id)` + `UQ (account_id, id)`).
- **Lifecycle Class:** `Controlled Master` (one active row per account; updated strictly inside atomic publish/rollback transactions).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_account_active_config_releases` |
| `account_id` | `UUID` | `NOT NULL` | — | FK → `accounts(id) ON DELETE RESTRICT`; strictly 1:1 per account |
| `active_release_id` | `UUID` | `NOT NULL` | — | Composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` |
| `previous_active_release_id` | `UUID` | `NULL` | — | Composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` |
| `config_etag` | `VARCHAR(80)` | `NOT NULL` | — | Deterministic ETag (`<release_number>:<manifest_sha256_prefix>`) returned on runtime-bundle responses |
| `bundle_compiled_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Timestamp active runtime bundle metadata was finalized |
| `activated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Atomic switchover timestamp |
| `activated_by` | `UUID` | `NOT NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp (only on account decommissioning) |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock incremented on every atomic switchover (`CHECK >= 1`) |

- **Primary Key:** `pk_account_active_config_releases (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_aacr_account_id (account_id)` (enforces exact 1:1 pointer per account)
  - `uq_aacr_account_id_id (account_id, id)`
- **CHECK Constraints:**
  - `ck_aacr_distinct_prev` (`previous_active_release_id IS NULL OR previous_active_release_id <> active_release_id`)
  - `ck_aacr_etag_nonempty` (`length(trim(config_etag)) > 0`)
  - `ck_aacr_version` (`version >= 1`)
- **Foreign Keys:**
  - `fk_aacr_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_aacr_active_release`: `(account_id, active_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `fk_aacr_prev_release`: `(account_id, previous_active_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `activated_by`, `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Account-safe composite FKs guarantee an account's active pointer can never reference another account's release. Zero Hybrid target FKs.
- **Indexes & Intended Query Use:** `uq_aacr_account_id (account_id)` serves every runtime bundle ETag check in O(1) index lookup.
- **Status, Revision, Concurrency & Immutability Rules:** Publish and rollback transactions acquire a row-level lock (`FOR UPDATE`) on this single account row before computing `release_number + 1`, inserting `config_releases`/`config_release_items`, applying live metadata projections, updating `active_release_id`/`config_etag`, and appending `config_release_events` (`2F-T10`), guaranteeing strictly linear, atomic release switchovers.

---

### Table `2F-T10` — `facilityflow.config_release_events` *(Append-Only Ledger)*
- **Group:** G1 — Publishing, Versioning & Release Control Plane
- **Purpose & Ownership:** Immutable cryptographic audit trail recording every configuration governance lifecycle event (change-set open/submit, validation pass/fail, approval grant/reject, atomic publish, active pointer switchover, forward-recovery rollback, template upgrade apply, `.ffconfig` export/import). Linked to partitioned `audit_logs` (`2D-T45`) via `correlation_id`. Owned by M14 Governance & Compliance Audit.
- **Scope Classification & Account Isolation:** `Account-Scoped` (`account_id NOT NULL` + `UQ (account_id, id)`).
- **Lifecycle Class:** **`Append-Only Ledger`** (strictly immutable; zero `updated_at`, `updated_by`, `archived_at`, `archived_by`, `version`).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`); correlates by `correlation_id` with `audit_logs` (`2D-T45`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_config_release_events` |
| `account_id` | `UUID` | `NOT NULL` | — | FK → `accounts(id) ON DELETE RESTRICT` |
| `event_type` | `VARCHAR(40)` | `NOT NULL` | — | `CHECK IN ('change_set_created','change_set_submitted','validation_completed','approval_granted','approval_rejected','release_published','active_pointer_switched','rollback_published','template_pack_adopted','template_upgrade_applied','export_completed','import_completed')` |
| `change_set_id` | `UUID` | `NULL` | — | Composite FK → `config_change_sets(account_id, id) ON DELETE RESTRICT` |
| `config_release_id` | `UUID` | `NULL` | — | Composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` |
| `actor_user_id` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` (`NULL` only for automated platform seed) |
| `correlation_id` | `UUID` | `NOT NULL` | — | Correlates with `audit_logs.correlation_id` (`2D-T45`; no FK into partitioned table) |
| `summary_text` | `VARCHAR(500)` | `NOT NULL` | — | Human-readable immutable event description |
| `event_metadata_json` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | Structured event snapshot (previous/new release numbers, digest hashes, approval IDs; zero secrets/PII) |
| `occurred_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Event occurrence timestamp |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Ledger insertion timestamp |

- **Primary Key:** `pk_config_release_events (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_config_release_events_account_id_id (account_id, id)`
- **CHECK Constraints:**
  - `ck_cre_event_type`
  - `ck_cre_target_present` (`change_set_id IS NOT NULL OR config_release_id IS NOT NULL`)
- **Foreign Keys:**
  - `fk_cre_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_cre_change_set`: `(account_id, change_set_id)` → `config_change_sets(account_id, id) ON DELETE RESTRICT`
  - `fk_cre_release`: `(account_id, config_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `fk_cre_actor`: `(actor_user_id)` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Account-safe composite FKs on `change_set_id` and `config_release_id`. Zero Hybrid target FKs.
- **Indexes & Intended Query Use:**
  - `ix_cre_account_occurred_desc (account_id, occurred_at DESC)` (governance audit log timeline)
  - `ix_cre_account_release (account_id, config_release_id, occurred_at DESC) WHERE config_release_id IS NOT NULL` (release audit drill-down)
  - `ix_cre_correlation (account_id, correlation_id)` (cross-ledger join with `audit_logs` `2D-T45`)
- **Append-Only & Immutability Rules:** Strictly omits `updated_at`, `updated_by`, `archived_at`, `archived_by`, and `version`. Mandatory Stage 4 `BEFORE UPDATE OR DELETE` trigger unconditionally raises an exception prohibiting any modification or deletion.

---

## 4. Group G2 — Multi-Tenant Templates & Export/Import (`2F-T11`–`2F-T13`, 3 Tables)

### Table `2F-T11` — `facilityflow.config_template_packs`
- **Group:** G2 — Multi-Tenant Templates & Export/Import
- **Purpose & Ownership:** Versioned vertical industry or enterprise configuration packs (e.g., Commercial Office Core, Healthcare Facilities, Industrial Manufacturing, Account Gold Baseline) bundling curated sets of forms, layouts, roles, permission sets, custom fields, custom entities, workflows, approval policies, business rules, automations, and templates for non-destructive Layer-1 adoption and three-way upgrades. Serves as the **Layer-1 version identity authority** via immutable `(pack_code, pack_version, manifest_sha256)` snapshots. Owned by M14 Platform & Account Configuration Studio.
- **Scope Classification & Account Isolation:** `Account-Scoped` + `Hybrid` Variant:
  - `account_id IS NULL` = **Platform-published template pack** (managed solely by platform release/catalogue governance; read-only to all accounts; publishing does **not** create an account `config_releases` row or mutate live account configuration).
  - `account_id NOT NULL` = **Account-owned template pack**, supporting two explicit roles using existing columns: (a) **Account Adoption / Fork Snapshot** where `source_template_pack_id` references the exact immutable published platform pack row (`account_id IS NULL`), pinning the adopted platform pack ID, `pack_version`, and `manifest_sha256` permanently for the account; or (b) **Account-Private Reusable Pack** (`source_template_pack_id IS NULL` or prior account pack) authored for internal standardization or `.ffconfig` export.
- **Lifecycle Class:** `Controlled Master` (published pack versions are immutable snapshots; upgrades publish a brand-new row with incremented `pack_version`; pack publication is catalogue-level and **never** activates live operational configuration until adopted and published through an account `config_change_sets` → `config_releases` transaction).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_config_template_packs` |
| `account_id` | `UUID` | `NULL` | — | FK → `accounts(id) ON DELETE RESTRICT`; `NULL` = platform template pack |
| `pack_code` | `VARCHAR(64)` | `NOT NULL` | — | Stable pack identifier (e.g., `FF-COMMERCIAL-OFFICE`) |
| `pack_version` | `VARCHAR(24)` | `NOT NULL` | — | Semantic version (`^[0-9]+\.[0-9]+\.[0-9]+$`) |
| `name` | `VARCHAR(160)` | `NOT NULL` | — | Display name |
| `description` | `TEXT` | `NULL` | — | Pack functional summary & upgrade changelog |
| `industry_vertical` | `VARCHAR(48)` | `NULL` | — | Optional vertical tag (e.g., `commercial_real_estate`, `healthcare`, `higher_ed`, `manufacturing`) |
| `min_platform_version` | `VARCHAR(24)` | `NOT NULL` | — | Minimum FacilityFlow runtime release (`^[0-9]+\.[0-9]+\.[0-9]+$`) |
| `source_template_pack_id` | `UUID` | `NULL` | — | Self Hybrid FK → `config_template_packs(id) ON DELETE RESTRICT` (previous pack version or platform pack lineage) |
| `manifest_sha256` | `CHAR(64)` | `NOT NULL` | — | SHA-256 digest of ordered pack item digests (`^[0-9a-f]{64}$`) |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK IN ('draft','published','deprecated','retired')` |
| `published_at` | `TIMESTAMPTZ` | `NULL` | — | Publication timestamp |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_config_template_packs (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `ux_ctp_platform_code_ver` on `(lower(pack_code), pack_version) WHERE account_id IS NULL AND archived_at IS NULL`
  - `ux_ctp_account_code_ver` on `(account_id, lower(pack_code), pack_version) WHERE account_id IS NOT NULL AND archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_ctp_semver` (`pack_version ~ '^[0-9]+\.[0-9]+\.[0-9]+$' AND min_platform_version ~ '^[0-9]+\.[0-9]+\.[0-9]+$'`)
  - `ck_ctp_sha256` (`manifest_sha256 ~ '^[0-9a-f]{64}$'`)
  - `ck_ctp_status` (`status IN ('draft','published','deprecated','retired')`)
  - `ck_ctp_pub_ts` (`status <> 'published' OR published_at IS NOT NULL`)
  - `ck_ctp_no_self_src` (`source_template_pack_id IS NULL OR source_template_pack_id <> id`)
  - `ck_ctp_version` (`version >= 1`)
- **Foreign Keys:**
  - `fk_ctp_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_ctp_source_pack`: `(source_template_pack_id)` → `config_template_packs(id) ON DELETE RESTRICT`
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Hybrid table (`account_id` nullable). Stage 4 triggers enforce: (a) platform-row immutability & `BEFORE UPDATE OF account_id` immutability, (b) null-safe Hybrid Scope-Guard on `source_template_pack_id`: `target.account_id IS NULL OR target.account_id IS NOT DISTINCT FROM NEW.account_id`.
- **Indexes & Intended Query Use:** `ix_ctp_status_vertical (status, industry_vertical) WHERE archived_at IS NULL` (Template Pack Catalogue & Upgrade Scanner).
- **Status, Revision, Concurrency & Immutability Rules:** Once `status = 'published'`, Stage 4 immutability trigger freezes `pack_code`, `pack_version`, `min_platform_version`, `source_template_pack_id`, `manifest_sha256`, and `published_at` permanently (only controlled forward lifecycle transitions `'published' -> 'deprecated' -> 'retired'` are permitted for catalogue packs, and deletion/archival is blocked for any pack referenced by account snapshots, `config_release_items`, or live metadata rows via `ON DELETE RESTRICT` + trigger). Stage 4 trigger also requires that whenever an account-owned pack (`NEW.account_id IS NOT NULL`) references a platform pack via `source_template_pack_id` (`target.account_id IS NULL`), the referenced platform pack MUST have `target.status IN ('published','deprecated')` (never `'draft'`). **Transactional Timing for Account Adoption Snapshots (`§10.2`):** Account Adoption Snapshots (`A_P1`, `A_P2`) are **never** pre-inserted into `2F-T11` during Draft authoring, Validation, Preview, or Approval; instead, they are staged inside `config_artifact_versions` (`2F-T03`, `artifact_type = 'template_pack'`, `operation_type = 'create'`) and materialized inside the single serialized release publish transaction (`FOR UPDATE` on `2F-T09`) at lowest `apply_order` (`10`): inserted with transient `status = 'draft'`, populated with exact cloned `2F-T12` items, and immediately updated to `status = 'published'` (`published_at = now()`) to freeze both `2F-T11` and `2F-T12` permanently before Layer-2 projections (`apply_order >= 100`) reference `template_pack_id`. Published adoption snapshots are never mutated, archived, or deleted during subsequent upgrades or forward-recovery rollbacks. Catalogue pack publication writes immutable audit evidence to `audit_logs` (`2D-T45`) and does **not** alter live operational configuration; live activation occurs solely via `config_change_sets` (`2F-T02`) → `config_releases` (`2F-T04`) → `account_active_config_releases` (`2F-T09`).

---

### Table `2F-T12` — `facilityflow.config_template_pack_items`
- **Group:** G2 — Multi-Tenant Templates & Export/Import
- **Purpose & Ownership:** Ordered member artifacts inside a `config_template_packs` version (`2F-T11`), storing the exact canonical baseline payload and default `override_mode` (`inherit|extend|override|detached`) used for initial account adoption and three-way non-destructive upgrade diffs (base template vs. new template vs. account override). Owned by M14 Platform & Account Configuration Studio.
- **Scope Classification & Account Isolation:** `Account-Scoped` + `Hybrid` Variant (strict parent-scope parity with `config_template_packs` `2F-T11`).
- **Lifecycle Class:** `Controlled Master` (frozen once parent `config_template_packs.status = 'published'`).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_config_template_pack_items` |
| `account_id` | `UUID` | `NULL` | — | FK → `accounts(id) ON DELETE RESTRICT`; MUST match parent `config_template_packs.account_id` |
| `template_pack_id` | `UUID` | `NOT NULL` | — | Single-column Hybrid FK → `config_template_packs(id) ON DELETE RESTRICT` |
| `artifact_type` | `VARCHAR(48)` | `NOT NULL` | — | Controlled governable artifact family code matching `2F-T01` |
| `artifact_key` | `VARCHAR(160)` | `NOT NULL` | — | Stable template key within `(template_pack_id, artifact_type)` |
| `schema_compatibility_id` | `UUID` | `NOT NULL` | — | Type-safe composite FK `(schema_compatibility_id, artifact_type)` → `config_schema_compatibility(id, artifact_type) ON DELETE RESTRICT` (`Platform-Global`) |
| `default_override_mode` | `VARCHAR(16)` | `NOT NULL` | `'inherit'` | `CHECK IN ('inherit','extend','override','detached')` |
| `allow_account_override` | `BOOLEAN` | `NOT NULL` | `true` | `false` locks regulated template items against account override |
| `apply_order` | `INTEGER` | `NOT NULL` | `100` | Deterministic topological adoption order (`CHECK >= 1`) |
| `template_payload_json` | `JSONB` | `NOT NULL` | — | Canonical secret-free baseline artifact payload |
| `payload_sha256` | `CHAR(64)` | `NOT NULL` | — | Lowercase hex SHA-256 of canonical `template_payload_json` (`^[0-9a-f]{64}$`) |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_config_template_pack_items (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `ux_ctpi_platform_pack_key` on `(template_pack_id, artifact_type, lower(artifact_key)) WHERE account_id IS NULL AND archived_at IS NULL`
  - `ux_ctpi_account_pack_key` on `(account_id, template_pack_id, artifact_type, lower(artifact_key)) WHERE account_id IS NOT NULL AND archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_ctpi_artifact_type`, `ck_ctpi_override_mode` (`default_override_mode IN ('inherit','extend','override','detached')`), `ck_ctpi_apply_order` (`apply_order >= 1`), `ck_ctpi_sha256`, `ck_ctpi_version` (`version >= 1`)
- **Foreign Keys:**
  - `fk_ctpi_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_ctpi_pack`: `(template_pack_id)` → `config_template_packs(id) ON DELETE RESTRICT`
  - `fk_ctpi_schema_compat`: `(schema_compatibility_id, artifact_type)` → `config_schema_compatibility(id, artifact_type) ON DELETE RESTRICT` *(prevents cross-type schema references declaratively)*
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Mandatory Stage 4 **Parent-Scope Parity Trigger** enforcing `NEW.account_id IS NOT DISTINCT FROM parent.account_id` against `config_template_packs` (`2F-T11`), plus platform-row and `account_id` immutability triggers.
- **Indexes & Intended Query Use:** `ix_ctpi_pack_order (template_pack_id, apply_order) WHERE archived_at IS NULL` (ordered pack materialization & 3-way diff).
- **Status, Revision, Concurrency & Immutability Rules:** Stage 4 trigger unconditionally blocks `INSERT`, `UPDATE`, and `DELETE` once parent `config_template_packs.status <> 'draft'` (ensuring tenant users can never edit a published platform or account adoption pack item to bypass the Layer-2 release control plane). For account adoption snapshots (`account_id NOT NULL` with platform `source_template_pack_id`), cloned item rows are inserted exclusively inside the single serialized release publish transaction while the new `2F-T11` snapshot holds transient `status = 'draft'`, retain exact `template_payload_json`, `payload_sha256`, and composite `(schema_compatibility_id, artifact_type)` parity with the source platform pack's frozen `2F-T12` items, and freeze permanently in the same transaction the instant the parent `2F-T11` row transitions to `status = 'published'` (rolling back completely with zero orphan rows if publication fails).

---

### Table `2F-T13` — `facilityflow.config_transfer_jobs`
- **Group:** G2 — Multi-Tenant Templates & Export/Import
- **Purpose & Ownership:** Governed account-scoped audit and state tracker for signed `.ffconfig` export packages and dry-run/staged import jobs across Shared Cloud, Dedicated Cloud, and Customer On-Premise environments. Enforces signature verification, schema compatibility checks, secret/PII redaction scans, and routing of all imports through a draft `config_change_sets` (`2F-T02`) rather than mutating live configuration directly. Owned by M14 Configuration Portability.
- **Scope Classification & Account Isolation:** `Account-Scoped` (`account_id NOT NULL` + `UQ (account_id, id)`).
- **Lifecycle Class:** `Mutable Business` (mutable while `'queued' | 'scanning' | 'running' | 'awaiting_conflict_resolution'`; **frozen upon terminal states `'completed' | 'failed' | 'rejected_security' | 'cancelled'`**).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`), `documents` (`2D-T60`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_config_transfer_jobs` |
| `account_id` | `UUID` | `NOT NULL` | — | FK → `accounts(id) ON DELETE RESTRICT` |
| `transfer_direction` | `VARCHAR(16)` | `NOT NULL` | — | `CHECK IN ('export','import_dry_run','import_stage')` |
| `package_format_version` | `VARCHAR(24)` | `NOT NULL` | `'1.0.0'` | `.ffconfig` envelope semver (`^[0-9]+\.[0-9]+\.[0-9]+$`) |
| `source_release_id` | `UUID` | `NULL` | — | Composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` (populated on `export`) |
| `target_change_set_id` | `UUID` | `NULL` | — | Composite FK → `config_change_sets(account_id, id) ON DELETE RESTRICT` (populated on `import_stage`) |
| `package_document_id` | `UUID` | `NULL` | — | Composite FK → `documents(account_id, id) ON DELETE RESTRICT` (`2D-T60` stored `.ffconfig` archive) |
| `package_sha256` | `CHAR(64)` | `NULL` | — | SHA-256 digest of signed `.ffconfig` package (`^[0-9a-f]{64}$`) |
| `signature_status` | `VARCHAR(24)` | `NOT NULL` | `'not_checked'` | `CHECK IN ('not_checked','signed_valid','signature_invalid','unsigned_rejected')` |
| `secret_scan_status` | `VARCHAR(24)` | `NOT NULL` | `'pending'` | `CHECK IN ('pending','clean','blocked_secrets_or_pii')` |
| `compatibility_status` | `VARCHAR(24)` | `NOT NULL` | `'pending'` | `CHECK IN ('pending','compatible','compatible_with_warnings','incompatible')` |
| `status` | `VARCHAR(32)` | `NOT NULL` | `'queued'` | `CHECK IN ('queued','scanning','running','awaiting_conflict_resolution','completed','failed','rejected_security','cancelled')` |
| `summary_report_json` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | Counts of exported/imported/conflicted/skipped artifacts (zero secrets/PII) |
| `started_at` | `TIMESTAMPTZ` | `NULL` | — | Execution start timestamp |
| `completed_at` | `TIMESTAMPTZ` | `NULL` | — | Execution completion timestamp |
| `initiated_by` | `UUID` | `NOT NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `correlation_id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Links to `config_release_events` (`2F-T10`) & `audit_logs` (`2D-T45`) |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_config_transfer_jobs (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_config_transfer_jobs_account_id_id (account_id, id)`
- **CHECK Constraints:**
  - `ck_ctj_direction`, `ck_ctj_semver`, `ck_ctj_sha256` (`package_sha256 IS NULL OR package_sha256 ~ '^[0-9a-f]{64}$'`), `ck_ctj_sig_status`, `ck_ctj_secret_scan`, `ck_ctj_compat`, `ck_ctj_status`
  - `ck_ctj_export_release` (`transfer_direction <> 'export' OR source_release_id IS NOT NULL`)
  - `ck_ctj_clean_completion` (`status <> 'completed' OR (signature_status = 'signed_valid' AND secret_scan_status = 'clean' AND compatibility_status IN ('compatible','compatible_with_warnings'))`)
  - `ck_ctj_time_order` (`completed_at IS NULL OR started_at IS NULL OR completed_at >= started_at`), `ck_ctj_version` (`version >= 1`)
- **Foreign Keys:**
  - `fk_ctj_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_ctj_source_release`: `(account_id, source_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `fk_ctj_target_cs`: `(account_id, target_change_set_id)` → `config_change_sets(account_id, id) ON DELETE RESTRICT`
  - `fk_ctj_document`: `(account_id, package_document_id)` → `documents(account_id, id) ON DELETE RESTRICT` (`2D-T60`)
  - `initiated_by`, `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** All intra-account FKs use composite `(account_id, id)`. Zero Hybrid target FKs.
- **Indexes & Intended Query Use:** `ix_ctj_account_created_desc (account_id, created_at DESC) WHERE archived_at IS NULL` (Export/Import Transfer History).
- **Status, Revision, Concurrency & Immutability Rules:** Stage 4 trigger freezes completed/failed/rejected/cancelled jobs. Failed secret/PII scans immediately transition the job to `'rejected_security'` and forbid staging into any `config_change_sets`.

---

## 5. Group G3 — Granular Permissions & SoD Governance (`2F-T14`–`2F-T19`, 6 Tables)

### Table `2F-T14` — `facilityflow.permission_sets`
- **Group:** G3 — Granular Permissions & SoD Governance
- **Purpose & Ownership:** Composable, reusable permission bundles assigned additively alongside primary `roles` (`2A-T05`) to avoid role explosion (e.g., `Export Financial Reports`, `Manage Custom Fields`, `Approve Emergency WOs`). Supports platform-seeded standard permission sets and account-owned custom permission sets with template lineage. Owned by M14 Identity & Access Governance.
- **Scope Classification & Account Isolation:** `Account-Scoped` + `Hybrid` Variant (`account_id IS NULL` = platform-seeded permission set; `account_id NOT NULL` = account-owned permission set).
- **Lifecycle Class:** `Controlled Master` (stable logical PK `id` across revisions; Draft edits staged via `config_artifact_versions` `2F-T03` and applied atomically on `config_releases` publish).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_permission_sets` (stable logical anchor) |
| `account_id` | `UUID` | `NULL` | — | FK → `accounts(id) ON DELETE RESTRICT`; `NULL` = platform template |
| `permission_set_key` | `VARCHAR(80)` | `NOT NULL` | — | Stable slug (`^[a-z][a-z0-9_.-]{1,79}$`) |
| `name` | `VARCHAR(140)` | `NOT NULL` | — | Human-readable label |
| `description` | `TEXT` | `NULL` | — | Functional purpose and governance notes |
| `permission_category` | `VARCHAR(32)` | `NOT NULL` | `'functional'` | `CHECK IN ('functional','delegated_admin','reporting','compliance','integration')` |
| `is_privileged` | `BOOLEAN` | `NOT NULL` | `false` | `true` triggers dual-control approval & elevated audit logging |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'active'` | `CHECK IN ('active','inactive','deprecated')` |
| `source_template_id` | `UUID` | `NULL` | — | Self Hybrid FK → `permission_sets(id) ON DELETE RESTRICT` |
| `source_template_version` | `VARCHAR(24)` | `NULL` | — | Platform template version adopted |
| `override_mode` | `VARCHAR(16)` | `NOT NULL` | `'override'` | `CHECK IN ('inherit','extend','override','detached')` |
| `template_pack_id` | `UUID` | `NULL` | — | Hybrid FK → `config_template_packs(id) ON DELETE RESTRICT` |
| `published_release_id` | `UUID` | `NULL` | — | Composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` (null for platform rows) |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_permission_sets (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `ux_ps_platform_key` on `(lower(permission_set_key)) WHERE account_id IS NULL AND archived_at IS NULL`
  - `ux_ps_account_key` on `(account_id, lower(permission_set_key)) WHERE account_id IS NOT NULL AND archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_ps_key_fmt`, `ck_ps_category`, `ck_ps_status`, `ck_ps_override_mode`, `ck_ps_no_self_src` (`source_template_id IS NULL OR source_template_id <> id`), `ck_ps_platform_no_release` (`account_id IS NOT NULL OR published_release_id IS NULL`), `ck_ps_version` (`version >= 1`)
- **Foreign Keys:**
  - `fk_ps_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_ps_source_template`: `(source_template_id)` → `permission_sets(id) ON DELETE RESTRICT`
  - `fk_ps_template_pack`: `(template_pack_id)` → `config_template_packs(id) ON DELETE RESTRICT`
  - `fk_ps_release`: `(account_id, published_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Stage 4 triggers enforce: (a) platform-row & `account_id` immutability, (b) `source_template_id` must reference a platform row (`target.account_id IS NULL`), (c) null-safe Hybrid Scope-Guard on `template_pack_id`: `target.account_id IS NULL OR target.account_id IS NOT DISTINCT FROM NEW.account_id`.
- **Indexes & Intended Query Use:** `ix_ps_account_status (account_id, status) WHERE archived_at IS NULL` (Access Studio permission set selector).
- **Status, Revision, Concurrency & Immutability Rules:** Live changes apply atomically through `config_releases` (`2F-T04`); `id` remains stable so `user_permission_set_assignments` (`2F-T16`) never orphan.

---

### Table `2F-T15` — `facilityflow.permission_set_grants`
- **Group:** G3 — Granular Permissions & SoD Governance
- **Purpose & Ownership:** Maps each `permission_sets` record (`2F-T14`) to one or more canonical platform permission capabilities in `platform_permissions` (`2A-T04`) with explicit `allow` or `deny` effect (`deny` always wins during server-side capability resolution). Mirrors `role_permissions` (`2A-T06`). Owned by M14 Identity & Access Governance.
- **Scope Classification & Account Isolation:** `Account-Scoped` + `Hybrid` Variant (strict parent-scope parity with `permission_sets` `2F-T14`).
- **Lifecycle Class:** `Controlled Master` (staged via `config_artifact_versions` and applied atomically on release publish).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `platform_permissions` (`2A-T04`), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_permission_set_grants` |
| `account_id` | `UUID` | `NULL` | — | FK → `accounts(id) ON DELETE RESTRICT`; MUST match parent `permission_sets.account_id` |
| `permission_set_id` | `UUID` | `NOT NULL` | — | Single-column Hybrid FK → `permission_sets(id) ON DELETE RESTRICT` |
| `platform_permission_id` | `UUID` | `NOT NULL` | — | FK → `platform_permissions(id) ON DELETE RESTRICT` (`2A-T04`, `Platform-Global`) |
| `grant_effect` | `VARCHAR(16)` | `NOT NULL` | `'allow'` | `CHECK IN ('allow','deny')` (`deny` overrides `allow` in conflict resolution) |
| `condition_ast_json` | `JSONB` | `NULL` | — | Optional safe typed AST condition (e.g., status/priority scope guard) |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_permission_set_grants (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `ux_psg_platform_pair` on `(permission_set_id, platform_permission_id) WHERE account_id IS NULL AND archived_at IS NULL`
  - `ux_psg_account_pair` on `(account_id, permission_set_id, platform_permission_id) WHERE account_id IS NOT NULL AND archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_psg_effect` (`grant_effect IN ('allow','deny')`), `ck_psg_version` (`version >= 1`)
- **Foreign Keys:**
  - `fk_psg_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_psg_permission_set`: `(permission_set_id)` → `permission_sets(id) ON DELETE RESTRICT`
  - `fk_psg_platform_perm`: `(platform_permission_id)` → `platform_permissions(id) ON DELETE RESTRICT` (`2A-T04`)
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Mandatory Stage 4 **Parent-Scope Parity Trigger** enforcing `NEW.account_id IS NOT DISTINCT FROM parent.account_id` against `permission_sets` (`2F-T14`), plus platform-row & `account_id` immutability triggers.
- **Indexes & Intended Query Use:** `ix_psg_set_active (permission_set_id) WHERE archived_at IS NULL` (effective capability resolution during auth token / session evaluation).
- **Status, Revision, Concurrency & Immutability Rules:** Evaluated by SoD Validator (`2F-T19`) and Access Simulator prior to publication.

---

### Table `2F-T16` — `facilityflow.user_permission_set_assignments`
- **Group:** G3 — Granular Permissions & SoD Governance
- **Purpose & Ownership:** Assigns platform or account `permission_sets` (`2F-T14`) to an `account_memberships` record (`2A-T09`) with optional hierarchical scope restriction (`portfolio_id`, `site_id`, `location_node_id`, `organisation_id`, `team_id`), time-bounded temporary access windows (`effective_from` / `effective_until`), delegation provenance, and SoD check enforcement. Complements `user_role_assignments` (`2A-T10`). Owned by M14 Identity & Access Governance.
- **Scope Classification & Account Isolation:** `Account-Scoped` (`account_id NOT NULL` + `UQ (account_id, id)`).
- **Lifecycle Class:** `Mutable Business` (operational assignment record; supports active/expired/revoked states).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`), `account_memberships` (`2A-T09`), `organisations` (`2A-T11`), `teams` (`2A-T24`), `property_portfolios` (`2B-T02`), `sites` (`2B-T03`), `location_nodes` (`2B-T06`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_user_permission_set_assignments` |
| `account_id` | `UUID` | `NOT NULL` | — | FK → `accounts(id) ON DELETE RESTRICT` |
| `account_membership_id` | `UUID` | `NOT NULL` | — | Composite FK → `account_memberships(account_id, id) ON DELETE RESTRICT` (`2A-T09`) |
| `permission_set_id` | `UUID` | `NOT NULL` | — | Single-column Hybrid FK → `permission_sets(id) ON DELETE RESTRICT` (`2F-T14`) |
| `portfolio_id` | `UUID` | `NULL` | — | Composite FK → `property_portfolios(account_id, id) ON DELETE RESTRICT` (`2B-T02`) |
| `site_id` | `UUID` | `NULL` | — | Composite FK → `sites(account_id, id) ON DELETE RESTRICT` (`2B-T03`) |
| `location_node_id` | `UUID` | `NULL` | — | Composite FK → `location_nodes(account_id, id) ON DELETE RESTRICT` (`2B-T06`) |
| `organisation_id` | `UUID` | `NULL` | — | Composite FK → `organisations(account_id, id) ON DELETE RESTRICT` (`2A-T11`) |
| `team_id` | `UUID` | `NULL` | — | Composite FK → `teams(account_id, id) ON DELETE RESTRICT` (`2A-T24`) |
| `assignment_status` | `VARCHAR(24)` | `NOT NULL` | `'active'` | `CHECK IN ('active','suspended','expired','revoked')` |
| `is_temporary` | `BOOLEAN` | `NOT NULL` | `false` | `true` requires `effective_until IS NOT NULL` |
| `effective_from` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Access start timestamp |
| `effective_until` | `TIMESTAMPTZ` | `NULL` | — | Mandatory when `is_temporary = true` |
| `delegated_from_membership_id` | `UUID` | `NULL` | — | Composite FK → `account_memberships(account_id, id) ON DELETE RESTRICT` (for temporary delegated authority) |
| `approved_by_membership_id` | `UUID` | `NULL` | — | Composite FK → `account_memberships(account_id, id) ON DELETE RESTRICT` |
| `assignment_reason` | `TEXT` | `NULL` | — | Business justification / SoD waiver reference |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_user_permission_set_assignments (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_upsa_account_id_id (account_id, id)`
  - `ux_upsa_active_scope` on `(account_id, account_membership_id, permission_set_id, COALESCE(portfolio_id, '00000000-0000-0000-0000-000000000000'::uuid), COALESCE(site_id, '00000000-0000-0000-0000-000000000000'::uuid), COALESCE(location_node_id, '00000000-0000-0000-0000-000000000000'::uuid), COALESCE(organisation_id, '00000000-0000-0000-0000-000000000000'::uuid), COALESCE(team_id, '00000000-0000-0000-0000-000000000000'::uuid)) WHERE assignment_status = 'active' AND archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_upsa_status`, `ck_upsa_temp_expiry` (`is_temporary = false OR effective_until IS NOT NULL`), `ck_upsa_window` (`effective_until IS NULL OR effective_until > effective_from`), `ck_upsa_no_self_delegation` (`delegated_from_membership_id IS NULL OR delegated_from_membership_id <> account_membership_id`), `ck_upsa_version` (`version >= 1`)
- **Foreign Keys:**
  - `fk_upsa_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_upsa_membership`: `(account_id, account_membership_id)` → `account_memberships(account_id, id) ON DELETE RESTRICT`
  - `fk_upsa_permission_set`: `(permission_set_id)` → `permission_sets(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_upsa_portfolio`: `(account_id, portfolio_id)` → `property_portfolios(account_id, id) ON DELETE RESTRICT`
  - `fk_upsa_site`: `(account_id, site_id)` → `sites(account_id, id) ON DELETE RESTRICT`
  - `fk_upsa_location`: `(account_id, location_node_id)` → `location_nodes(account_id, id) ON DELETE RESTRICT`
  - `fk_upsa_org`: `(account_id, organisation_id)` → `organisations(account_id, id) ON DELETE RESTRICT`
  - `fk_upsa_team`: `(account_id, team_id)` → `teams(account_id, id) ON DELETE RESTRICT` (`2A-T24`)
  - `fk_upsa_delegated_from`: `(account_id, delegated_from_membership_id)` → `account_memberships(account_id, id) ON DELETE RESTRICT`
  - `fk_upsa_approved_by`: `(account_id, approved_by_membership_id)` → `account_memberships(account_id, id) ON DELETE RESTRICT`
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** All seven account-owned FKs use composite `(account_id, id)`. Mandatory Stage 4 Hybrid Scope-Guard Trigger on `permission_set_id`: `target.account_id IS NULL OR target.account_id = NEW.account_id`.
- **Indexes & Intended Query Use:**
  - `ix_upsa_account_member_active (account_id, account_membership_id, effective_from, effective_until) WHERE assignment_status = 'active' AND archived_at IS NULL` (runtime capability evaluation)
  - `ix_upsa_expiring (account_id, effective_until) WHERE assignment_status = 'active' AND effective_until IS NOT NULL` (automated expiry sweep)
- **Status, Revision, Concurrency & Immutability Rules:** Assignment mutations evaluate active `sod_conflict_rules` (`2F-T19`) server-side and reject `'block'` conflicts before commit.

---

### Table `2F-T17` — `facilityflow.field_permission_policies`
- **Group:** G3 — Granular Permissions & SoD Governance
- **Purpose & Ownership:** Authoritative server-enforced Field-Level Security (FLS) rules controlling `hidden`, `read_only`, `masked`, or `editable` access per Role (`2A-T05`) or Permission Set (`2F-T14`) for any core entity field (`platform_entity_registry` `2F-T20`), custom field (`2D-T56`), or custom entity field (`2F-T25`). Enforced across API responses, write validators, Dynamic Form Renderer, and Module 13 report/CSV exports (never UI-only). Owned by M14 Identity & Access Governance.
- **Scope Classification & Account Isolation:** `Account-Scoped` (`account_id NOT NULL` + `UQ (account_id, id)`).
- **Lifecycle Class:** `Controlled Master` (staged in `config_artifact_versions` `2F-T03`; applied atomically on `config_releases` publish).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `roles` (`2A-T05`, Hybrid), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_field_permission_policies` |
| `account_id` | `UUID` | `NOT NULL` | — | FK → `accounts(id) ON DELETE RESTRICT` |
| `principal_type` | `VARCHAR(24)` | `NOT NULL` | — | `CHECK IN ('role','permission_set')` |
| `role_id` | `UUID` | `NULL` | — | Single-column Hybrid FK → `roles(id) ON DELETE RESTRICT` (`2A-T05`) |
| `permission_set_id` | `UUID` | `NULL` | — | Single-column Hybrid FK → `permission_sets(id) ON DELETE RESTRICT` (`2F-T14`) |
| `target_entity_source` | `VARCHAR(24)` | `NOT NULL` | `'core_entity'` | `CHECK IN ('core_entity','custom_entity')` |
| `platform_entity_id` | `UUID` | `NULL` | — | FK → `platform_entity_registry(id) ON DELETE RESTRICT` (`2F-T20`) |
| `custom_entity_definition_id` | `UUID` | `NULL` | — | Single-column Hybrid FK → `custom_entity_definitions(id) ON DELETE RESTRICT` (`2F-T25`) |
| `field_key` | `VARCHAR(120)` | `NOT NULL` | — | Core column key, `2D-T56.field_key`, or custom entity field key |
| `access_mode` | `VARCHAR(16)` | `NOT NULL` | — | `CHECK IN ('hidden','read_only','masked','editable')` |
| `mask_pattern` | `VARCHAR(48)` | `NULL` | — | Mandatory when `access_mode = 'masked'` and `NULL` otherwise; bounded declarative allowlist (`redacted_full`, `last4`, `first2_last2`, `email_partial`, `phone_last4`, `currency_band`, `date_year_only`) or static literal token `literal:<label>` (`<= 48` chars; zero regex, zero executable interpolation/scripts) |
| `apply_to_exports` | `BOOLEAN` | `NOT NULL` | `true` | Enforces identical hiding/masking in M13 reports & CSV/PDF exports |
| `condition_ast_json` | `JSONB` | `NULL` | — | Optional safe typed AST condition (e.g., lock cost fields once WO status is `'closed'`) |
| `priority_order` | `INTEGER` | `NOT NULL` | `100` | Deterministic tie-breaker after `hidden > masked > read_only > editable` precedence (`CHECK >= 1`) |
| `published_release_id` | `UUID` | `NULL` | — | Composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_field_permission_policies (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_fpp_account_id_id (account_id, id)`
  - `ux_fpp_role_core_field` on `(account_id, role_id, platform_entity_id, lower(field_key)) WHERE role_id IS NOT NULL AND platform_entity_id IS NOT NULL AND condition_ast_json IS NULL AND archived_at IS NULL`
  - `ux_fpp_ps_core_field` on `(account_id, permission_set_id, platform_entity_id, lower(field_key)) WHERE permission_set_id IS NOT NULL AND platform_entity_id IS NOT NULL AND condition_ast_json IS NULL AND archived_at IS NULL`
  - `ux_fpp_role_custom_field` on `(account_id, role_id, custom_entity_definition_id, lower(field_key)) WHERE role_id IS NOT NULL AND custom_entity_definition_id IS NOT NULL AND condition_ast_json IS NULL AND archived_at IS NULL`
  - `ux_fpp_ps_custom_field` on `(account_id, permission_set_id, custom_entity_definition_id, lower(field_key)) WHERE permission_set_id IS NOT NULL AND custom_entity_definition_id IS NOT NULL AND condition_ast_json IS NULL AND archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_fpp_principal_xor`: `(principal_type = 'role' AND role_id IS NOT NULL AND permission_set_id IS NULL) OR (principal_type = 'permission_set' AND permission_set_id IS NOT NULL AND role_id IS NULL)`
  - `ck_fpp_entity_xor`: `(target_entity_source = 'core_entity' AND platform_entity_id IS NOT NULL AND custom_entity_definition_id IS NULL) OR (target_entity_source = 'custom_entity' AND custom_entity_definition_id IS NOT NULL AND platform_entity_id IS NULL)`
  - `ck_fpp_access_mode` (`access_mode IN ('hidden','read_only','masked','editable')`)
  - `ck_fpp_mask_mode_pair`: `(access_mode = 'masked' AND mask_pattern IS NOT NULL) OR (access_mode <> 'masked' AND mask_pattern IS NULL)`
  - `ck_fpp_mask_grammar`: `mask_pattern IS NULL OR (length(mask_pattern) <= 48 AND (mask_pattern IN ('redacted_full','last4','first2_last2','email_partial','phone_last4','currency_band','date_year_only') OR mask_pattern ~ '^literal:[A-Za-z0-9 _\-\*\[\]\.#]{1,32}$'))` *(strict closed allowlist + bounded static replacement label; zero arbitrary regex, zero capture/template interpolation, zero executable code)*
  - `ck_fpp_priority` (`priority_order >= 1`), `ck_fpp_version` (`version >= 1`)
- **Foreign Keys:**
  - `fk_fpp_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_fpp_role`: `(role_id)` → `roles(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_fpp_perm_set`: `(permission_set_id)` → `permission_sets(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_fpp_platform_entity`: `(platform_entity_id)` → `platform_entity_registry(id) ON DELETE RESTRICT` (`Platform-Global`)
  - `fk_fpp_custom_entity`: `(custom_entity_definition_id)` → `custom_entity_definitions(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_fpp_release`: `(account_id, published_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Mandatory Stage 4 Hybrid Scope-Guard Triggers (`target.account_id IS NULL OR target.account_id = NEW.account_id`) on all three Hybrid FKs: `role_id` (`2A-T05`), `permission_set_id` (`2F-T14`), and `custom_entity_definition_id` (`2F-T25`).
- **Indexes & Intended Query Use:**
  - `ix_fpp_account_core_entity (account_id, platform_entity_id) WHERE platform_entity_id IS NOT NULL AND archived_at IS NULL` (API response serializer & write guard FLS lookup)
  - `ix_fpp_account_custom_entity (account_id, custom_entity_definition_id) WHERE custom_entity_definition_id IS NOT NULL AND archived_at IS NULL` (custom entity FLS lookup)
- **Status, Revision, Concurrency & Immutability Rules:** Conflict resolution across multiple roles/permission sets follows strict fail-closed security precedence (`hidden > masked > read_only > editable`) unless an explicit privileged permission set overrides with audited policy. **Safe Masking Validation & Runtime Enforcement (Stage 4 + Runtime Requirement):** (a) `config_validation_runs` (`2F-T07`) and Stage 4 `ck_fpp_mask_grammar` reject any unrecognized mode, over-length pattern (`> 48` chars), regex metacharacter, template interpolation token (`{{`, `${`), HTML tag, or script fragment before publish; (b) masking executes strictly **server-side** inside the API Field Projection & Masking Filter **after** PostgreSQL RLS and PDP authorization and **before** JSON/CSV/PDF serialization (including M13 exports when `apply_to_exports = true`), using deterministic O(n) built-in character-indexing formatters (zero user-supplied regex engine or `eval`); (c) short or incompatible field values (e.g., `<= 4` chars for `last4`, `< 8` chars for `first2_last2` or `phone_last4`, malformed email for `email_partial`) **fail closed to `redacted_full`** so raw plaintext is never leaked; (d) `literal:<label>` emits strictly the static label with zero input interpolation; and (e) server strips `hidden` fields before serialization and rejects writes to `hidden`/`read_only`/`masked` fields with HTTP `403`.

---

### Table `2F-T18` — `facilityflow.screen_action_permissions`
- **Group:** G3 — Granular Permissions & SoD Governance
- **Purpose & Ownership:** Granular screen-level and action-level authorization policies mapping a Role (`2A-T05`) or Permission Set (`2F-T14`) to specific Modules (`M01`–`M14`), application routes (`route_key`), custom entity workspaces (`2F-T25`), and discrete UI/API actions (`view_screen`, `create`, `edit`, `archive`, `export_csv`, `export_pdf`, `approve`, `bulk_update`, `reassign`, `publish_config`, etc.) with `allow` or `deny` effect. Enforced server-side on API endpoints and reflected in `RouteGuard` / `NavigationResolver` (UI hiding is strictly convenience, never authorization). Owned by M14 Identity & Access Governance.
- **Scope Classification & Account Isolation:** `Account-Scoped` (`account_id NOT NULL` + `UQ (account_id, id)`).
- **Lifecycle Class:** `Controlled Master` (staged in `config_artifact_versions` `2F-T03`; applied atomically on `config_releases` publish).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `roles` (`2A-T05`, Hybrid), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_screen_action_permissions` |
| `account_id` | `UUID` | `NOT NULL` | — | FK → `accounts(id) ON DELETE RESTRICT` |
| `principal_type` | `VARCHAR(24)` | `NOT NULL` | — | `CHECK IN ('role','permission_set')` |
| `role_id` | `UUID` | `NULL` | — | Single-column Hybrid FK → `roles(id) ON DELETE RESTRICT` (`2A-T05`) |
| `permission_set_id` | `UUID` | `NULL` | — | Single-column Hybrid FK → `permission_sets(id) ON DELETE RESTRICT` (`2F-T14`) |
| `module_code` | `VARCHAR(8)` | `NOT NULL` | — | Strictly `M01` through `M14` (zero 15th module) |
| `route_key` | `VARCHAR(120)` | `NOT NULL` | — | Canonical route key from `ROUTE_REGISTRY` or `/app/ext/:moduleSlug/:entityKey` |
| `custom_entity_definition_id` | `UUID` | `NULL` | — | Optional single-column Hybrid FK → `custom_entity_definitions(id) ON DELETE RESTRICT` (`2F-T25`) |
| `action_key` | `VARCHAR(64)` | `NOT NULL` | — | Canonical action code (`view_screen`, `create`, `edit`, `archive`, `export`, `approve`, `bulk_edit`, etc.) |
| `effect` | `VARCHAR(16)` | `NOT NULL` | `'allow'` | `CHECK IN ('allow','deny')` (`deny` always overrides `allow`) |
| `condition_ast_json` | `JSONB` | `NULL` | — | Optional safe typed AST condition |
| `published_release_id` | `UUID` | `NULL` | — | Composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_screen_action_permissions (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_sap_account_id_id (account_id, id)`
  - `ux_sap_role_action` on `(account_id, role_id, module_code, lower(route_key), COALESCE(custom_entity_definition_id, '00000000-0000-0000-0000-000000000000'::uuid), lower(action_key)) WHERE role_id IS NOT NULL AND archived_at IS NULL`
  - `ux_sap_ps_action` on `(account_id, permission_set_id, module_code, lower(route_key), COALESCE(custom_entity_definition_id, '00000000-0000-0000-0000-000000000000'::uuid), lower(action_key)) WHERE permission_set_id IS NOT NULL AND archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_sap_principal_xor` (same XOR rule as `2F-T17`), `ck_sap_module_code` (`module_code IN ('M01','M02','M03','M04','M05','M06','M07','M08','M09','M10','M11','M12','M13','M14')`), `ck_sap_effect` (`effect IN ('allow','deny')`), `ck_sap_version` (`version >= 1`)
- **Foreign Keys:**
  - `fk_sap_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_sap_role`: `(role_id)` → `roles(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_sap_perm_set`: `(permission_set_id)` → `permission_sets(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_sap_custom_entity`: `(custom_entity_definition_id)` → `custom_entity_definitions(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_sap_release`: `(account_id, published_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Mandatory Stage 4 Hybrid Scope-Guard Triggers (`target.account_id IS NULL OR target.account_id = NEW.account_id`) on `role_id`, `permission_set_id`, and `custom_entity_definition_id`.
- **Indexes & Intended Query Use:** `ix_sap_account_module_route (account_id, module_code, lower(route_key)) WHERE archived_at IS NULL` (API route/action middleware & NavigationResolver).
- **Status, Revision, Concurrency & Immutability Rules:** Explicit `deny` supersedes `allow` across all assigned roles and permission sets.

---

### Table `2F-T19` — `facilityflow.sod_conflict_rules`
- **Group:** G3 — Granular Permissions & SoD Governance
- **Purpose & Ownership:** Enterprise Separation of Duties (SoD) conflict matrix defining mutually exclusive combinations of two Roles, two Permission Sets, a Role + Permission Set, or two Platform Permissions (e.g., `create_purchase_requisition` vs. `approve_purchase_order`, `author_config_change_set` vs. `approve_config_change_set`). Evaluated automatically on user role/permission-set assignment (`2A-T10`, `2F-T16`), during configuration validation (`2F-T07`), and in compliance reporting. Owned by M14 Identity & Access Governance.
- **Scope Classification & Account Isolation:** `Account-Scoped` + `Hybrid` Variant (`account_id IS NULL` = platform-seeded SOX/ISO 27001 baseline SoD rules; `account_id NOT NULL` = account-owned SoD rules).
- **Lifecycle Class:** `Controlled Master` (staged in `config_artifact_versions` `2F-T03`; applied atomically on `config_releases` publish).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `platform_permissions` (`2A-T04`), `roles` (`2A-T05`, Hybrid), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_sod_conflict_rules` |
| `account_id` | `UUID` | `NULL` | — | FK → `accounts(id) ON DELETE RESTRICT`; `NULL` = platform baseline SoD rule |
| `rule_code` | `VARCHAR(64)` | `NOT NULL` | — | Unique SoD rule code (e.g., `SOD-PROC-001`) |
| `name` | `VARCHAR(160)` | `NOT NULL` | — | Rule display name |
| `description` | `TEXT` | `NULL` | — | Audit/regulatory rationale |
| `left_subject_type` | `VARCHAR(24)` | `NOT NULL` | — | `CHECK IN ('role','permission_set','platform_permission')` |
| `left_role_id` | `UUID` | `NULL` | — | Hybrid FK → `roles(id) ON DELETE RESTRICT` |
| `left_permission_set_id` | `UUID` | `NULL` | — | Hybrid FK → `permission_sets(id) ON DELETE RESTRICT` |
| `left_platform_permission_id` | `UUID` | `NULL` | — | Global FK → `platform_permissions(id) ON DELETE RESTRICT` (`2A-T04`) |
| `right_subject_type` | `VARCHAR(24)` | `NOT NULL` | — | `CHECK IN ('role','permission_set','platform_permission')` |
| `right_role_id` | `UUID` | `NULL` | — | Hybrid FK → `roles(id) ON DELETE RESTRICT` |
| `right_permission_set_id` | `UUID` | `NULL` | — | Hybrid FK → `permission_sets(id) ON DELETE RESTRICT` |
| `right_platform_permission_id` | `UUID` | `NULL` | — | Global FK → `platform_permissions(id) ON DELETE RESTRICT` (`2A-T04`) |
| `enforcement_mode` | `VARCHAR(24)` | `NOT NULL` | `'block'` | `CHECK IN ('block','warn_audit')` |
| `waiver_allowed` | `BOOLEAN` | `NOT NULL` | `false` | Whether dual-control temporary waiver is permitted |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'active'` | `CHECK IN ('active','inactive')` |
| `source_template_id` | `UUID` | `NULL` | — | Self Hybrid FK → `sod_conflict_rules(id) ON DELETE RESTRICT` |
| `source_template_version` | `VARCHAR(24)` | `NULL` | — | Template pack version adopted |
| `override_mode` | `VARCHAR(16)` | `NOT NULL` | `'override'` | `CHECK IN ('inherit','extend','override','detached')` |
| `template_pack_id` | `UUID` | `NULL` | — | Hybrid FK → `config_template_packs(id) ON DELETE RESTRICT` |
| `published_release_id` | `UUID` | `NULL` | — | Composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` (null for platform rows) |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_sod_conflict_rules (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `ux_sod_platform_code` on `(lower(rule_code)) WHERE account_id IS NULL AND archived_at IS NULL`
  - `ux_sod_account_code` on `(account_id, lower(rule_code)) WHERE account_id IS NOT NULL AND archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_sod_left_xor`: exact 1-of-3 match between `left_subject_type` and `left_role_id` / `left_permission_set_id` / `left_platform_permission_id`
  - `ck_sod_right_xor`: exact 1-of-3 match between `right_subject_type` and `right_role_id` / `right_permission_set_id` / `right_platform_permission_id`
  - `ck_sod_distinct_subjects`: forbids identical left and right subject UUIDs when `left_subject_type = right_subject_type`
  - `ck_sod_enforcement`, `ck_sod_status`, `ck_sod_override_mode`, `ck_sod_platform_no_release`, `ck_sod_no_self_src`, `ck_sod_version`
- **Foreign Keys:**
  - `fk_sod_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `left_role_id`, `right_role_id` → `roles(id) ON DELETE RESTRICT` *(Hybrid Target FKs)*
  - `left_permission_set_id`, `right_permission_set_id` → `permission_sets(id) ON DELETE RESTRICT` *(Hybrid Target FKs)*
  - `left_platform_permission_id`, `right_platform_permission_id` → `platform_permissions(id) ON DELETE RESTRICT` (`Platform-Global`)
  - `source_template_id` → `sod_conflict_rules(id) ON DELETE RESTRICT`, `template_pack_id` → `config_template_packs(id) ON DELETE RESTRICT`
  - `fk_sod_release`: `(account_id, published_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Because `sod_conflict_rules` is itself a `Hybrid` table, all six Hybrid FKs (`left_role_id`, `right_role_id`, `left_permission_set_id`, `right_permission_set_id`, `source_template_id`, `template_pack_id`) require fail-closed null-safe Stage 4 Hybrid Scope-Guard Triggers: `target.account_id IS NULL OR target.account_id IS NOT DISTINCT FROM NEW.account_id` (plus platform-row and `account_id` immutability triggers).
- **Indexes & Intended Query Use:** `ix_sod_active_scope (account_id, status) WHERE status = 'active' AND archived_at IS NULL` (SoD evaluator during assignment & publish validation).
- **Status, Revision, Concurrency & Immutability Rules:** Account admins may add stricter rules or warn/block account rules; platform-mandatory SoD rules with `allow_account_override = false` in their template pack cannot be weakened.

---

## 6. Group G4 — Forms, Page Layouts & Navigation (`2F-T20`–`2F-T24`, 5 Tables)

### Table `2F-T20` — `facilityflow.platform_entity_registry`
- **Group:** G4 — Forms, Page Layouts & Navigation
- **Purpose & Ownership:** Authoritative Platform-Global metadata catalogue describing all 177 core CAFM/IWMS relational entities (Packages 2A–2E), their owning module (`M01`–`M14`), logical table name, core field descriptors (names, data types, mandatory flags, PII/financial sensitivity tags), and No-Code extensibility capability flags (whether custom fields, dynamic forms, dynamic layouts, workflows, business rules, or automations may target the entity). Eliminates ad-hoc magic strings across Forms, FLS, Saved Views, Rules, and Custom Fields. Owned by M14 Platform Metadata Core.
- **Scope Classification & Account Isolation:** `Platform-Global` (no `account_id`; platform-managed reference catalogue).
- **Lifecycle Class:** `Controlled Master`.
- **Dependencies on Existing `2A–2E` Tables:** `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_platform_entity_registry` |
| `entity_key` | `VARCHAR(80)` | `NOT NULL` | — | Canonical logical entity key (e.g., `work_order`, `asset`, `site`, `location_node`, `contract`, `inspection`) |
| `package_table_id` | `VARCHAR(12)` | `NOT NULL` | — | Verified Stage 2 ID (e.g., `2C-T36`, `2B-T03`, `2D-T05`) |
| `physical_table_name` | `VARCHAR(80)` | `NOT NULL` | — | Exact table name inside `facilityflow` schema |
| `module_code` | `VARCHAR(8)` | `NOT NULL` | — | Strictly `M01` through `M14` |
| `display_name_singular` | `VARCHAR(120)` | `NOT NULL` | — | Default singular UI label |
| `display_name_plural` | `VARCHAR(120)` | `NOT NULL` | — | Default plural UI label |
| `supports_custom_fields` | `BOOLEAN` | `NOT NULL` | `false` | Allows `2D-T56` custom field definitions |
| `supports_dynamic_forms` | `BOOLEAN` | `NOT NULL` | `false` | Allows `2F-T22` form definitions |
| `supports_page_layouts` | `BOOLEAN` | `NOT NULL` | `false` | Allows `2F-T23` page layout definitions |
| `supports_fls` | `BOOLEAN` | `NOT NULL` | `true` | Allows `2F-T17` field permission policies |
| `supports_business_rules` | `BOOLEAN` | `NOT NULL` | `false` | Allows `2F-T29` business rule definitions |
| `supports_automations` | `BOOLEAN` | `NOT NULL` | `false` | Allows `2F-T30` automation triggers |
| `is_relationship_target_whitelisted` | `BOOLEAN` | `NOT NULL` | `false` | `true` strictly for the 8 core targets of `2F-T28` (`D-07` Option A: `site`, `location_node`, `asset`, `work_order`, `organisation`, `contract`, `project`, `inspection`) |
| `core_fields_schema_json` | `JSONB` | `NOT NULL` | `'[]'::jsonb` | Canonical core field metadata array (field key, logical type, sensitivity, immutable flag, filterable flag) |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'active'` | `CHECK IN ('active','deprecated')` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_platform_entity_registry (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `ux_per_entity_key` on `(lower(entity_key)) WHERE archived_at IS NULL`
  - `ux_per_package_table_id` on `(package_table_id) WHERE archived_at IS NULL`
  - `ux_per_physical_table` on `(lower(physical_table_name)) WHERE archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_per_module_code` (`module_code IN ('M01'..'M14')`), `ck_per_status`, `ck_per_version` (`version >= 1`)
- **Foreign Keys:** `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`.
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Not applicable (`Platform-Global`).
- **Indexes & Intended Query Use:** `ix_per_module_active (module_code) WHERE status = 'active' AND archived_at IS NULL` (Studio entity browser & validator).
- **Status, Revision, Concurrency & Immutability Rules:** Seeded and upgraded strictly via platform migrations; never editable by account administrators.

---

### Table `2F-T21` — `facilityflow.platform_widget_registry`
- **Group:** G4 — Forms, Page Layouts & Navigation
- **Purpose & Ownership:** Authoritative Platform-Global allowlist of registered native React workspace components and specialized CAFM/IWMS widgets (e.g., `floor_plan_studio`, `dispatch_scheduler_board`, `mobile_offline_workbench`, `kpi_strip`, `activity_timeline`, `document_panel`, `related_records_grid`) that may be embedded into `page_layout_definitions` (`2F-T23`). Prevents arbitrary untrusted script/component injection under `ADR-NC-07`. Owned by M14 Platform Runtime.
- **Scope Classification & Account Isolation:** `Platform-Global` (no `account_id`).
- **Lifecycle Class:** `Controlled Master`.
- **Dependencies on Existing `2A–2E` Tables:** `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_platform_widget_registry` |
| `widget_key` | `VARCHAR(80)` | `NOT NULL` | — | Canonical React registry key (e.g., `native.floor_plan_studio`, `core.related_list`, `core.kpi_strip`) |
| `name` | `VARCHAR(140)` | `NOT NULL` | — | Studio palette display name |
| `widget_category` | `VARCHAR(32)` | `NOT NULL` | — | `CHECK IN ('specialized_canvas','record_header','related_list','form_section','analytics_card','timeline','document_panel')` |
| `supported_entity_types_json` | `JSONB` | `NOT NULL` | `'["*"]'::jsonb` | Allowlisted `entity_key` array or `["*"]` |
| `config_json_schema` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | JSON Schema validating slot `widget_props_json` inside `page_layout_definitions` |
| `required_permission_key` | `VARCHAR(120)` | `NULL` | — | Optional `platform_permissions.permission_key` required to render/fetch widget data |
| `min_platform_version` | `VARCHAR(24)` | `NOT NULL` | `'1.0.0'` | Minimum frontend runtime version (`^[0-9]+\.[0-9]+\.[0-9]+$`) |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'active'` | `CHECK IN ('active','deprecated','retired')` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_platform_widget_registry (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `ux_pwr_widget_key` on `(lower(widget_key)) WHERE archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_pwr_category`, `ck_pwr_semver`, `ck_pwr_status`, `ck_pwr_version` (`version >= 1`)
- **Foreign Keys:** `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`.
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Not applicable (`Platform-Global`).
- **Indexes & Intended Query Use:** `ix_pwr_category_status (widget_category, status) WHERE archived_at IS NULL` (Layout Studio widget palette & validator).
- **Status, Revision, Concurrency & Immutability Rules:** Read-only for accounts; retired widgets trigger graceful Error Boundary fallback in `DynamicPageLayoutRenderer` without crashing the shell.

---

### Table `2F-T22` — `facilityflow.form_definitions`
- **Group:** G4 — Forms, Page Layouts & Navigation
- **Purpose & Ownership:** Metadata-driven form blueprints (`create`, `edit`, `quick_create`, `mobile_compact`, `portal_intake`) for core entities (`2F-T20`) and custom entities (`2F-T25`). Defines ordered tabs, sections, columns, core/custom field placements, and safe typed AST conditional visibility/requiredness/read-only rules rendered by `DynamicFormRenderer` and validated authoritatively server-side. Owned by M14 Experience Studio.
- **Scope Classification & Account Isolation:** `Account-Scoped` + `Hybrid` Variant (`account_id IS NULL` = platform default form; `account_id NOT NULL` = account form).
- **Lifecycle Class:** `Controlled Master` (multi-revision coexistence via `form_revision`; published revisions immutable; staged via `config_change_sets` & `config_releases`).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_form_definitions` |
| `account_id` | `UUID` | `NULL` | — | FK → `accounts(id) ON DELETE RESTRICT`; `NULL` = platform template |
| `form_key` | `VARCHAR(96)` | `NOT NULL` | — | Stable form identifier (e.g., `work_order.create.default`) |
| `form_revision` | `INTEGER` | `NOT NULL` | `1` | Monotonic revision (`CHECK >= 1`) |
| `name` | `VARCHAR(160)` | `NOT NULL` | — | Display label |
| `target_entity_source` | `VARCHAR(24)` | `NOT NULL` | `'core_entity'` | `CHECK IN ('core_entity','custom_entity')` |
| `platform_entity_id` | `UUID` | `NULL` | — | FK → `platform_entity_registry(id) ON DELETE RESTRICT` (`2F-T20`) |
| `custom_entity_definition_id` | `UUID` | `NULL` | — | Single-column Hybrid FK → `custom_entity_definitions(id) ON DELETE RESTRICT` (`2F-T25`) |
| `form_mode` | `VARCHAR(24)` | `NOT NULL` | `'create_edit'` | `CHECK IN ('create','edit','create_edit','quick_create','mobile','portal_intake')` |
| `is_default_for_mode` | `BOOLEAN` | `NOT NULL` | `false` | At most one published default per entity & `form_mode` |
| `layout_schema_json` | `JSONB` | `NOT NULL` | — | Validated tabs/sections/grid/field placements JSON |
| `conditional_rules_ast_json` | `JSONB` | `NOT NULL` | `'[]'::jsonb` | Safe typed AST array for dynamic visibility/requiredness/defaulting (zero JS/`eval`) |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK IN ('draft','published','superseded','retired')` |
| `source_template_id` | `UUID` | `NULL` | — | Self Hybrid FK → `form_definitions(id) ON DELETE RESTRICT` |
| `source_template_version` | `VARCHAR(24)` | `NULL` | — | Adopted template pack version |
| `override_mode` | `VARCHAR(16)` | `NOT NULL` | `'override'` | `CHECK IN ('inherit','extend','override','detached')` |
| `template_pack_id` | `UUID` | `NULL` | — | Hybrid FK → `config_template_packs(id) ON DELETE RESTRICT` |
| `published_release_id` | `UUID` | `NULL` | — | Composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` (null for platform rows) |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_form_definitions (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `ux_fd_platform_key_rev` on `(lower(form_key), form_revision) WHERE account_id IS NULL AND archived_at IS NULL`
  - `ux_fd_account_key_rev` on `(account_id, lower(form_key), form_revision) WHERE account_id IS NOT NULL AND archived_at IS NULL`
  - `ux_fd_platform_default_core` on `(platform_entity_id, form_mode) WHERE account_id IS NULL AND platform_entity_id IS NOT NULL AND is_default_for_mode = true AND status = 'published' AND archived_at IS NULL`
  - `ux_fd_account_default_core` on `(account_id, platform_entity_id, form_mode) WHERE account_id IS NOT NULL AND platform_entity_id IS NOT NULL AND is_default_for_mode = true AND status = 'published' AND archived_at IS NULL`
  - `ux_fd_account_default_custom` on `(account_id, custom_entity_definition_id, form_mode) WHERE account_id IS NOT NULL AND custom_entity_definition_id IS NOT NULL AND is_default_for_mode = true AND status = 'published' AND archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_fd_entity_xor` (same exact XOR rule as `2F-T17`), `ck_fd_rev` (`form_revision >= 1`), `ck_fd_mode`, `ck_fd_status`, `ck_fd_override_mode`, `ck_fd_no_self_src`, `ck_fd_platform_no_release`, `ck_fd_version`
- **Foreign Keys:**
  - `fk_fd_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_fd_platform_entity`: `(platform_entity_id)` → `platform_entity_registry(id) ON DELETE RESTRICT`
  - `fk_fd_custom_entity`: `(custom_entity_definition_id)` → `custom_entity_definitions(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_fd_source_template`: `(source_template_id)` → `form_definitions(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_fd_template_pack`: `(template_pack_id)` → `config_template_packs(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_fd_release`: `(account_id, published_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Mandatory Stage 4 null-safe Hybrid Scope-Guard Triggers (`target.account_id IS NULL OR target.account_id IS NOT DISTINCT FROM NEW.account_id`) on `custom_entity_definition_id`, `source_template_id`, and `template_pack_id`, plus platform-row & `account_id` immutability triggers.
- **Indexes & Intended Query Use:** `ix_fd_entity_published (account_id, platform_entity_id, custom_entity_definition_id, form_mode) WHERE status = 'published' AND archived_at IS NULL` (Runtime bundle compiler & form loader).
- **Status, Revision, Concurrency & Immutability Rules:** Published revisions are immutable (`layout_schema_json`, `conditional_rules_ast_json`, target entity locked by Stage 4 trigger); new edits create `form_revision + 1` inside a `config_change_set`.

---

### Table `2F-T23` — `facilityflow.page_layout_definitions`
- **Group:** G4 — Forms, Page Layouts & Navigation
- **Purpose & Ownership:** Metadata-driven record detail and workspace composition layouts defining header KPI strips, tabs, embedded `form_definitions` (`2F-T22`), related lists (including `custom_entity_relationships`), and allowlisted native widget slots referencing `platform_widget_registry` (`2F-T21`). Supports optional role-scoped layout assignments while keeping all specialized native canvases cleanly hosted under `ADR-NC-07`. Owned by M14 Experience Studio.
- **Scope Classification & Account Isolation:** `Account-Scoped` + `Hybrid` Variant (`account_id IS NULL` = platform layout; `account_id NOT NULL` = account layout).
- **Lifecycle Class:** `Controlled Master` (multi-revision coexistence via `layout_revision`; published revisions immutable).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `roles` (`2A-T05`, Hybrid), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_page_layout_definitions` |
| `account_id` | `UUID` | `NULL` | — | FK → `accounts(id) ON DELETE RESTRICT`; `NULL` = platform template |
| `layout_key` | `VARCHAR(96)` | `NOT NULL` | — | Stable layout identifier (e.g., `asset.detail.engineering`) |
| `layout_revision` | `INTEGER` | `NOT NULL` | `1` | Monotonic revision (`CHECK >= 1`) |
| `name` | `VARCHAR(160)` | `NOT NULL` | — | Display label |
| `page_type` | `VARCHAR(24)` | `NOT NULL` | `'record_detail'` | `CHECK IN ('record_detail','list_workspace','hub_overview','portal_home')` |
| `target_entity_source` | `VARCHAR(24)` | `NOT NULL` | `'core_entity'` | `CHECK IN ('core_entity','custom_entity','module_hub')` |
| `platform_entity_id` | `UUID` | `NULL` | — | FK → `platform_entity_registry(id) ON DELETE RESTRICT` (`2F-T20`) |
| `custom_entity_definition_id` | `UUID` | `NULL` | — | Single-column Hybrid FK → `custom_entity_definitions(id) ON DELETE RESTRICT` (`2F-T25`) |
| `assigned_role_id` | `UUID` | `NULL` | — | Optional single-column Hybrid FK → `roles(id) ON DELETE RESTRICT` (`2A-T05`; null = all roles fallback) |
| `is_default_layout` | `BOOLEAN` | `NOT NULL` | `false` | Default published layout for target entity / role |
| `composition_json` | `JSONB` | `NOT NULL` | — | Regions, tabs, embedded `form_key`s, related lists, and allowlisted `widget_key` slots (`2F-T21`) |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK IN ('draft','published','superseded','retired')` |
| `source_template_id` | `UUID` | `NULL` | — | Self Hybrid FK → `page_layout_definitions(id) ON DELETE RESTRICT` |
| `source_template_version` | `VARCHAR(24)` | `NULL` | — | Adopted template pack version |
| `override_mode` | `VARCHAR(16)` | `NOT NULL` | `'override'` | `CHECK IN ('inherit','extend','override','detached')` |
| `template_pack_id` | `UUID` | `NULL` | — | Hybrid FK → `config_template_packs(id) ON DELETE RESTRICT` |
| `published_release_id` | `UUID` | `NULL` | — | Composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_page_layout_definitions (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `ux_pld_platform_key_rev` on `(lower(layout_key), layout_revision) WHERE account_id IS NULL AND archived_at IS NULL`
  - `ux_pld_account_key_rev` on `(account_id, lower(layout_key), layout_revision) WHERE account_id IS NOT NULL AND archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_pld_entity_xor`: `(target_entity_source = 'core_entity' AND platform_entity_id IS NOT NULL AND custom_entity_definition_id IS NULL) OR (target_entity_source = 'custom_entity' AND custom_entity_definition_id IS NOT NULL AND platform_entity_id IS NULL) OR (target_entity_source = 'module_hub' AND platform_entity_id IS NULL AND custom_entity_definition_id IS NULL)`
  - `ck_pld_page_type`, `ck_pld_rev` (`layout_revision >= 1`), `ck_pld_status`, `ck_pld_override_mode`, `ck_pld_no_self_src`, `ck_pld_platform_no_release`, `ck_pld_version`
- **Foreign Keys:**
  - `fk_pld_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_pld_platform_entity`: `(platform_entity_id)` → `platform_entity_registry(id) ON DELETE RESTRICT`
  - `fk_pld_custom_entity`: `(custom_entity_definition_id)` → `custom_entity_definitions(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_pld_role`: `(assigned_role_id)` → `roles(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_pld_source_template`: `(source_template_id)` → `page_layout_definitions(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_pld_template_pack`: `(template_pack_id)` → `config_template_packs(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_pld_release`: `(account_id, published_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Mandatory Stage 4 null-safe Hybrid Scope-Guard Triggers (`target.account_id IS NULL OR target.account_id IS NOT DISTINCT FROM NEW.account_id`) on `custom_entity_definition_id`, `assigned_role_id`, `source_template_id`, and `template_pack_id`, plus platform-row & `account_id` immutability triggers.
- **Indexes & Intended Query Use:** `ix_pld_published_lookup (account_id, page_type, platform_entity_id, custom_entity_definition_id, assigned_role_id) WHERE status = 'published' AND archived_at IS NULL` (Runtime layout resolution).
- **Status, Revision, Concurrency & Immutability Rules:** Validator (`2F-T07`) checks every `widget_key` in `composition_json` against `platform_widget_registry` (`2F-T21`) and verifies widget props against `config_json_schema`. Published revisions are immutable.

---

### Table `2F-T24` — `facilityflow.navigation_config_overrides`
- **Group:** G4 — Forms, Page Layouts & Navigation
- **Purpose & Ownership:** Per-account navigation presentation overrides (custom sidebar labels, display ordering, icon overrides, and visibility toggles) anchored strictly within FacilityFlow's 14 canonical modules (`M01`–`M14`). Strictly prohibited from inventing a 15th top-level module and never used as a security boundary (authorization always resolved from `screen_action_permissions` `2F-T18` and server-side RBAC/RLS). Owned by M14 Experience Studio.
- **Scope Classification & Account Isolation:** `Account-Scoped` (`account_id NOT NULL` + `UQ (account_id, id)`).
- **Lifecycle Class:** `Controlled Master` (staged in `config_artifact_versions` `2F-T03`; applied atomically on `config_releases` publish).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_navigation_config_overrides` |
| `account_id` | `UUID` | `NOT NULL` | — | FK → `accounts(id) ON DELETE RESTRICT` |
| `module_code` | `VARCHAR(8)` | `NOT NULL` | — | Strictly `M01` through `M14` (zero 15th module) |
| `target_kind` | `VARCHAR(24)` | `NOT NULL` | `'core_route'` | `CHECK IN ('module_group','core_route','custom_entity_route')` |
| `route_key` | `VARCHAR(120)` | `NULL` | — | Canonical route key when `target_kind = 'core_route'` |
| `custom_entity_definition_id` | `UUID` | `NULL` | — | Single-column Hybrid FK → `custom_entity_definitions(id) ON DELETE RESTRICT` when `target_kind = 'custom_entity_route'` |
| `label_override` | `VARCHAR(120)` | `NULL` | — | Optional localized label override |
| `icon_key` | `VARCHAR(64)` | `NULL` | — | Allowlisted Lucide icon token |
| `display_order` | `INTEGER` | `NOT NULL` | `100` | Relative sort order within `module_code` (`CHECK >= 1`) |
| `is_visible_in_nav` | `BOOLEAN` | `NOT NULL` | `true` | Cosmetic sidebar toggle (never disables API route security) |
| `published_release_id` | `UUID` | `NULL` | — | Composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_navigation_config_overrides (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_nco_account_id_id (account_id, id)`
  - `ux_nco_module_group` on `(account_id, module_code) WHERE target_kind = 'module_group' AND archived_at IS NULL`
  - `ux_nco_core_route` on `(account_id, module_code, lower(route_key)) WHERE target_kind = 'core_route' AND archived_at IS NULL`
  - `ux_nco_custom_entity` on `(account_id, custom_entity_definition_id) WHERE target_kind = 'custom_entity_route' AND archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_nco_module_code` (`module_code IN ('M01'..'M14')`)
  - `ck_nco_target_xor`: `(target_kind = 'module_group' AND route_key IS NULL AND custom_entity_definition_id IS NULL) OR (target_kind = 'core_route' AND route_key IS NOT NULL AND custom_entity_definition_id IS NULL) OR (target_kind = 'custom_entity_route' AND custom_entity_definition_id IS NOT NULL AND route_key IS NULL)`
  - `ck_nco_order` (`display_order >= 1`), `ck_nco_version` (`version >= 1`)
- **Foreign Keys:**
  - `fk_nco_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_nco_custom_entity`: `(custom_entity_definition_id)` → `custom_entity_definitions(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_nco_release`: `(account_id, published_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Mandatory Stage 4 Hybrid Scope-Guard Trigger on `custom_entity_definition_id`: `target.account_id IS NULL OR target.account_id = NEW.account_id`.
- **Indexes & Intended Query Use:** `ix_nco_account_module_order (account_id, module_code, display_order) WHERE archived_at IS NULL` (`NavigationResolver` sidebar builder).
- **Status, Revision, Concurrency & Immutability Rules:** Cannot override protected M14 Administration / Security Studio routes to hidden for the account's last active admin role (enforced in `config_validation_runs` `2F-T07`).

---

## 7. Group G5 — Custom Entities & Governed Relationships (`2F-T25`–`2F-T28`, 4 Tables)

### Table `2F-T25` — `facilityflow.custom_entity_definitions`
- **Group:** G5 — Custom Entities & Governed Relationships
- **Purpose & Ownership:** Metadata definition for customer-defined or vertical-pack CAFM/IWMS domain entities (e.g., `Elevator Certificate`, `Key & Access Register`, `Hazardous Chemical Log`, `Tenant Fit-Out Permit`) mounted strictly beneath an existing canonical Module `M01`–`M14` (`parent_module_code`, enforcing zero 15th module). Stores logical field schema, lifecycle state definitions, auto-numbering prefix, and optional core-location binding flags. **Zero runtime DDL is ever executed.** Owned by M14 Data Model Studio.
- **Scope Classification & Account Isolation:** `Account-Scoped` + `Hybrid` Variant (`account_id IS NULL` = platform vertical template entity; `account_id NOT NULL` = account custom entity).
- **Lifecycle Class:** `Controlled Master` (stable logical PK `id` across revisions so `custom_entity_records` `2F-T26` never orphan; Draft edits staged via `config_artifact_versions` `2F-T03`; destructive field type changes blocked once records exist).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_custom_entity_definitions` (stable logical anchor) |
| `account_id` | `UUID` | `NULL` | — | FK → `accounts(id) ON DELETE RESTRICT`; `NULL` = platform template entity |
| `entity_key` | `VARCHAR(64)` | `NOT NULL` | — | Stable slug (`^[a-z][a-z0-9_]{2,63}$`, reserved core keys in `2F-T20` rejected) |
| `parent_module_code` | `VARCHAR(8)` | `NOT NULL` | — | Strictly `M01` through `M14` (mounted under `/app/ext/:moduleSlug/:entityKey`) |
| `display_name_singular` | `VARCHAR(120)` | `NOT NULL` | — | Singular label |
| `display_name_plural` | `VARCHAR(120)` | `NOT NULL` | — | Plural label |
| `description` | `TEXT` | `NULL` | — | Functional purpose |
| `icon_key` | `VARCHAR(64)` | `NOT NULL` | `'layers'` | Allowlisted Lucide icon key |
| `record_number_prefix` | `VARCHAR(16)` | `NOT NULL` | — | Auto-numbering prefix (`^[A-Z][A-Z0-9]{1,15}$`, e.g., `ELV`, `KEY`) |
| `supports_site_scope` | `BOOLEAN` | `NOT NULL` | `true` | Enables `site_id` binding & site-scoped RBAC filtering |
| `supports_location_scope` | `BOOLEAN` | `NOT NULL` | `false` | Enables `location_node_id` binding |
| `supports_attachments` | `BOOLEAN` | `NOT NULL` | `true` | Enables M14 `documents` linkage |
| `supports_workflows` | `BOOLEAN` | `NOT NULL` | `false` | Enables `workflow_definitions` (`2D-T48`) targeting |
| `fields_schema_json` | `JSONB` | `NOT NULL` | `'[]'::jsonb` | Governed typed field specifications (`field_key`, `data_type`, `required`, `searchable_flag`, `reportable_flag`, `validation_rules`) |
| `lifecycle_states_json` | `JSONB` | `NOT NULL` | `'["draft","active","closed"]'::jsonb` | Ordered allowed `status_code` list & terminal-state markers |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'active'` | `CHECK IN ('active','deprecated','retired')` |
| `source_template_id` | `UUID` | `NULL` | — | Self Hybrid FK → `custom_entity_definitions(id) ON DELETE RESTRICT` |
| `source_template_version` | `VARCHAR(24)` | `NULL` | — | Adopted template pack version |
| `override_mode` | `VARCHAR(16)` | `NOT NULL` | `'override'` | `CHECK IN ('inherit','extend','override','detached')` |
| `template_pack_id` | `UUID` | `NULL` | — | Hybrid FK → `config_template_packs(id) ON DELETE RESTRICT` |
| `published_release_id` | `UUID` | `NULL` | — | Composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_custom_entity_definitions (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `ux_ced_platform_key` on `(lower(entity_key)) WHERE account_id IS NULL AND archived_at IS NULL`
  - `ux_ced_account_key` on `(account_id, lower(entity_key)) WHERE account_id IS NOT NULL AND archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_ced_key_fmt` (`entity_key ~ '^[a-z][a-z0-9_]{2,63}$'`), `ck_ced_module` (`parent_module_code IN ('M01'..'M14')`), `ck_ced_prefix` (`record_number_prefix ~ '^[A-Z][A-Z0-9]{1,15}$'`), `ck_ced_status`, `ck_ced_override_mode`, `ck_ced_no_self_src`, `ck_ced_platform_no_release`, `ck_ced_version`
- **Foreign Keys:**
  - `fk_ced_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_ced_source_template`: `(source_template_id)` → `custom_entity_definitions(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_ced_template_pack`: `(template_pack_id)` → `config_template_packs(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_ced_release`: `(account_id, published_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Mandatory Stage 4 null-safe Hybrid Scope-Guard Triggers (`target.account_id IS NULL OR target.account_id IS NOT DISTINCT FROM NEW.account_id`) on `source_template_id` and `template_pack_id`, plus platform-row & `account_id` immutability triggers.
- **Indexes & Intended Query Use:** `ix_ced_module_status (account_id, parent_module_code, status) WHERE archived_at IS NULL` (`NavigationResolver` & M13 semantic model builder).
- **Status, Revision, Concurrency & Immutability Rules:** Validator (`2F-T07`) rejects any `entity_key` colliding with `platform_entity_registry.entity_key` (`2F-T20`) and blocks incompatible type narrowing of any field once `custom_entity_records` (`2F-T26`) exist for that definition.

---

### Table `2F-T26` — `facilityflow.custom_entity_records`
- **Group:** G5 — Custom Entities & Governed Relationships
- **Purpose & Ownership:** Operational runtime records instantiated from a published `custom_entity_definitions` (`2F-T25`). Combines strongly typed relational header columns (`record_number`, `title`, `status_code`, optional account-safe `site_id`, `location_node_id`, `owner_membership_id`, `config_release_id`) with schema-validated `attributes_json` and synchronized B-tree search entries in `custom_entity_field_indexes` (`2F-T27`). Owned by the operational Module `M01`–`M14` declared by its definition.
- **Scope Classification & Account Isolation:** `Account-Scoped` (`account_id NOT NULL` + `UQ (account_id, id)`).
- **Lifecycle Class:** `Mutable Business`.
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`), `account_memberships` (`2A-T09`), `sites` (`2B-T03`), `location_nodes` (`2B-T06`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_custom_entity_records` |
| `account_id` | `UUID` | `NOT NULL` | — | FK → `accounts(id) ON DELETE RESTRICT` |
| `custom_entity_definition_id` | `UUID` | `NOT NULL` | — | Single-column Hybrid FK → `custom_entity_definitions(id) ON DELETE RESTRICT` (`2F-T25`) |
| `record_number` | `VARCHAR(48)` | `NOT NULL` | — | Account-unique auto-numbered human code (e.g., `ELV-000124`) |
| `title` | `VARCHAR(240)` | `NOT NULL` | — | Primary record title |
| `status_code` | `VARCHAR(48)` | `NOT NULL` | `'draft'` | Validated against `custom_entity_definitions.lifecycle_states_json` |
| `site_id` | `UUID` | `NULL` | — | Composite FK → `sites(account_id, id) ON DELETE RESTRICT` (`2B-T03`) |
| `location_node_id` | `UUID` | `NULL` | — | Composite FK → `location_nodes(account_id, id) ON DELETE RESTRICT` (`2B-T06`) |
| `owner_membership_id` | `UUID` | `NULL` | — | Composite FK → `account_memberships(account_id, id) ON DELETE RESTRICT` (`2A-T09`) |
| `attributes_json` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | Schema-validated & AST-checked custom field values |
| `created_under_release_id` | `UUID` | `NULL` | — | Composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` (provenance) |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_custom_entity_records (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_cer_account_id_id (account_id, id)`
  - `ux_cer_account_def_number` on `(account_id, custom_entity_definition_id, lower(record_number)) WHERE archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_cer_title_nonempty` (`length(trim(title)) > 0`), `ck_cer_version` (`version >= 1`)
- **Foreign Keys:**
  - `fk_cer_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_cer_def`: `(custom_entity_definition_id)` → `custom_entity_definitions(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_cer_site`: `(account_id, site_id)` → `sites(account_id, id) ON DELETE RESTRICT`
  - `fk_cer_location`: `(account_id, location_node_id)` → `location_nodes(account_id, id) ON DELETE RESTRICT`
  - `fk_cer_owner`: `(account_id, owner_membership_id)` → `account_memberships(account_id, id) ON DELETE RESTRICT`
  - `fk_cer_release`: `(account_id, created_under_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** All intra-account FKs use composite `(account_id, id)`. Mandatory Stage 4 Hybrid Scope-Guard Trigger on `custom_entity_definition_id`: `target.account_id IS NULL OR target.account_id = NEW.account_id`. Additional Stage 4 trigger verifies `location_node.site_id = NEW.site_id` when both `site_id` and `location_node_id` are populated.
- **Indexes & Intended Query Use:**
  - `ix_cer_account_def_status_updated (account_id, custom_entity_definition_id, status_code, updated_at DESC) WHERE archived_at IS NULL` (DynamicListViewEngine default list query)
  - `ix_cer_account_site (account_id, site_id, custom_entity_definition_id) WHERE site_id IS NOT NULL AND archived_at IS NULL` (Site-scoped RBAC & site detail related lists)
- **Status, Revision, Concurrency & Immutability Rules:** Writes are validated server-side against the active definition's `fields_schema_json`, `field_permission_policies` (`2F-T17`), and active `business_rule_definitions` (`2F-T29`), and synchronously refresh `custom_entity_field_indexes` (`2F-T27`) inside the same database transaction.

---

### Table `2F-T27` — `facilityflow.custom_entity_field_indexes`
- **Group:** G5 — Custom Entities & Governed Relationships
- **Purpose & Ownership:** Typed, selective B-tree search and reporting index projection rows maintained transactionally for every `searchable_flag = true` or `reportable_flag = true` field on `custom_entity_records` (`2F-T26`). Delivers sub-50ms range filtering, sorting, and M13 analytics without dynamic DDL or costly JSONB full scans. Owned by M14 Data Runtime.
- **Scope Classification & Account Isolation:** `Account-Scoped` (`account_id NOT NULL` + `UQ (account_id, id)`).
- **Lifecycle Class:** `Mutable Business` (synchronized transactionally with `custom_entity_records` `2F-T26`).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`), `iso_currencies` (`2E-T01`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_custom_entity_field_indexes` |
| `account_id` | `UUID` | `NOT NULL` | — | FK → `accounts(id) ON DELETE RESTRICT` |
| `custom_entity_definition_id` | `UUID` | `NOT NULL` | — | Single-column Hybrid FK → `custom_entity_definitions(id) ON DELETE RESTRICT` (matches parent record's definition) |
| `custom_entity_record_id` | `UUID` | `NOT NULL` | — | Composite FK → `custom_entity_records(account_id, id) ON DELETE RESTRICT` |
| `field_key` | `VARCHAR(80)` | `NOT NULL` | — | Indexed field key from `custom_entity_definitions.fields_schema_json` |
| `value_type` | `VARCHAR(24)` | `NOT NULL` | — | `CHECK IN ('text','number','currency','date','timestamptz','boolean','uuid')` |
| `val_text` | `TEXT` | `NULL` | — | Normalized text/enum/email/phone/url value |
| `val_number` | `NUMERIC(22,6)` | `NULL` | — | High-precision numeric/currency value (6 decimal places, 16 integer digits per `MC-02 Option A`) |
| `val_currency_code` | `CHAR(3)` | `NULL` | — | FK → `iso_currencies(currency_code) ON DELETE RESTRICT` (`2E-T01`, zero `'USD'` default; mandatory iff `value_type = 'currency'`) |
| `val_date` | `DATE` | `NULL` | — | Calendar date value |
| `val_timestamptz` | `TIMESTAMPTZ` | `NULL` | — | Timestamp value |
| `val_boolean` | `BOOLEAN` | `NULL` | — | Boolean value |
| `val_uuid` | `UUID` | `NULL` | — | Reference UUID (`user_reference`, `location_reference`, `file_document`, etc.) |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp (mirrored when parent record archives) |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_custom_entity_field_indexes (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_cefi_account_id_id (account_id, id)`
  - `ux_cefi_record_field` on `(account_id, custom_entity_record_id, lower(field_key)) WHERE archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_cefi_value_type`
  - `ck_cefi_typed_column_match`: strictly populates only the column(s) matching `value_type` (for `'currency'`, requires both `val_number IS NOT NULL` and `val_currency_code IS NOT NULL`; for non-`'currency'`, requires `val_currency_code IS NULL`)
  - `ck_cefi_currency_fmt` (`val_currency_code IS NULL OR val_currency_code ~ '^[A-Z]{3}$'`), `ck_cefi_version` (`version >= 1`)
- **Foreign Keys:**
  - `fk_cefi_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_cefi_def`: `(custom_entity_definition_id)` → `custom_entity_definitions(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_cefi_record`: `(account_id, custom_entity_record_id)` → `custom_entity_records(account_id, id) ON DELETE RESTRICT`
  - `fk_cefi_currency`: `(val_currency_code)` → `iso_currencies(currency_code) ON DELETE RESTRICT` (`2E-T01`)
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Mandatory Stage 4 Hybrid Scope-Guard Trigger on `custom_entity_definition_id`: `target.account_id IS NULL OR target.account_id = NEW.account_id` AND equality check `NEW.custom_entity_definition_id = parent_record.custom_entity_definition_id`.
- **Indexes & Intended Query Use:**
  - `ix_cefi_text_lookup (account_id, custom_entity_definition_id, lower(field_key), lower(val_text)) WHERE val_text IS NOT NULL AND archived_at IS NULL`
  - `ix_cefi_number_range (account_id, custom_entity_definition_id, lower(field_key), val_number) WHERE val_number IS NOT NULL AND archived_at IS NULL`
  - `ix_cefi_date_range (account_id, custom_entity_definition_id, lower(field_key), val_date) WHERE val_date IS NOT NULL AND archived_at IS NULL`
  - `ix_cefi_ts_range (account_id, custom_entity_definition_id, lower(field_key), val_timestamptz) WHERE val_timestamptz IS NOT NULL AND archived_at IS NULL`
  - `ix_cefi_uuid_lookup (account_id, custom_entity_definition_id, lower(field_key), val_uuid) WHERE val_uuid IS NOT NULL AND archived_at IS NULL`
- **Status, Revision, Concurrency & Immutability Rules:** Maintained atomically in the same transaction as `custom_entity_records` writes; never directly mutated by end-user API payloads.

---

### Table `2F-T28` — `facilityflow.custom_entity_relationships` *(Ratified `D-07` Option A — 9 Declarative Typed Composite FKs Only)*
- **Group:** G5 — Custom Entities & Governed Relationships
- **Purpose & Ownership:** Governed, referentially intact directed links from a source `custom_entity_records` row (`2F-T26`) to **strictly one of the 9 ratified primary CAFM/IWMS target tables** under **`D-07` Option A** (`custom_entity_records`, `sites`, `location_nodes`, `assets`, `work_orders`, `organisations`, `contracts`, `projects`, `inspections`). Mirrors the approved `collaboration_grant_scopes` (`2A-T36`) declarative typed-FK XOR pattern so PostgreSQL natively enforces both `account_id` isolation and `ON DELETE RESTRICT`. **The deferred polymorphic overflow branch `(overflow_target_entity_type, overflow_target_entity_id)` is strictly excluded.** Owned by M14 Data Runtime.
- **Scope Classification & Account Isolation:** `Account-Scoped` (`account_id NOT NULL` + `UQ (account_id, id)`).
- **Lifecycle Class:** `Mutable Business`.
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`), `organisations` (`2A-T11`), `contracts` (`2A-T29`), `sites` (`2B-T03`), `location_nodes` (`2B-T06`), `assets` (`2C-T19`), `work_orders` (`2C-T36`), `inspections` (`2D-T05`), `projects` (`2D-T23`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_custom_entity_relationships` |
| `account_id` | `UUID` | `NOT NULL` | — | FK → `accounts(id) ON DELETE RESTRICT` |
| `source_custom_record_id` | `UUID` | `NOT NULL` | — | Composite FK → `custom_entity_records(account_id, id) ON DELETE RESTRICT` |
| `relationship_type` | `VARCHAR(48)` | `NOT NULL` | — | Relationship semantic label (e.g., `applies_to_asset`, `linked_work_order`, `parent_record`, `governed_by_contract`) |
| `target_entity_type` | `VARCHAR(32)` | `NOT NULL` | — | Strictly 9 values: `CHECK IN ('custom_record','site','location_node','asset','work_order','organisation','contract','project','inspection')` |
| `target_custom_record_id` | `UUID` | `NULL` | — | Target #1: Composite FK → `custom_entity_records(account_id, id) ON DELETE RESTRICT` (`2F-T26`) |
| `target_site_id` | `UUID` | `NULL` | — | Target #2: Composite FK → `sites(account_id, id) ON DELETE RESTRICT` (`2B-T03`) |
| `target_location_node_id` | `UUID` | `NULL` | — | Target #3: Composite FK → `location_nodes(account_id, id) ON DELETE RESTRICT` (`2B-T06`) |
| `target_asset_id` | `UUID` | `NULL` | — | Target #4: Composite FK → `assets(account_id, id) ON DELETE RESTRICT` (`2C-T19`) |
| `target_work_order_id` | `UUID` | `NULL` | — | Target #5: Composite FK → `work_orders(account_id, id) ON DELETE RESTRICT` (`2C-T36`) |
| `target_organisation_id` | `UUID` | `NULL` | — | Target #6: Composite FK → `organisations(account_id, id) ON DELETE RESTRICT` (`2A-T11`) |
| `target_contract_id` | `UUID` | `NULL` | — | Target #7: Composite FK → `contracts(account_id, id) ON DELETE RESTRICT` (`2A-T29`) |
| `target_project_id` | `UUID` | `NULL` | — | Target #8: Composite FK → `projects(account_id, id) ON DELETE RESTRICT` (`2D-T23`) |
| `target_inspection_id` | `UUID` | `NULL` | — | Target #9: Composite FK → `inspections(account_id, id) ON DELETE RESTRICT` (`2D-T05`) |
| `relationship_metadata_json` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | Optional link notes / display role metadata |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_custom_entity_relationships (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_cerel_account_id_id (account_id, id)`
  - `ux_cerel_unique_active_edge` on `(account_id, source_custom_record_id, lower(relationship_type), target_entity_type, COALESCE(target_custom_record_id, target_site_id, target_location_node_id, target_asset_id, target_work_order_id, target_organisation_id, target_contract_id, target_project_id, target_inspection_id)) WHERE archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_cerel_target_type`: `target_entity_type IN ('custom_record','site','location_node','asset','work_order','organisation','contract','project','inspection')`
  - `ck_cerel_single_target_xor`: exact count of non-null `target_*_id` columns equals `1`, AND the single populated column matches `target_entity_type` (e.g., `target_entity_type = 'asset'` iff `target_asset_id IS NOT NULL` and the other 8 target columns are `NULL`)
  - `ck_cerel_no_self_loop`: `target_custom_record_id IS NULL OR target_custom_record_id <> source_custom_record_id`
  - `ck_cerel_version` (`version >= 1`)
- **Foreign Keys (All 10 Operational FKs Are Declarative Composite `(account_id, id)` with `ON DELETE RESTRICT`):**
  - `fk_cerel_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_cerel_source`: `(account_id, source_custom_record_id)` → `custom_entity_records(account_id, id) ON DELETE RESTRICT`
  - `fk_cerel_target_custom`: `(account_id, target_custom_record_id)` → `custom_entity_records(account_id, id) ON DELETE RESTRICT`
  - `fk_cerel_target_site`: `(account_id, target_site_id)` → `sites(account_id, id) ON DELETE RESTRICT`
  - `fk_cerel_target_location`: `(account_id, target_location_node_id)` → `location_nodes(account_id, id) ON DELETE RESTRICT`
  - `fk_cerel_target_asset`: `(account_id, target_asset_id)` → `assets(account_id, id) ON DELETE RESTRICT`
  - `fk_cerel_target_wo`: `(account_id, target_work_order_id)` → `work_orders(account_id, id) ON DELETE RESTRICT`
  - `fk_cerel_target_org`: `(account_id, target_organisation_id)` → `organisations(account_id, id) ON DELETE RESTRICT`
  - `fk_cerel_target_contract`: `(account_id, target_contract_id)` → `contracts(account_id, id) ON DELETE RESTRICT`
  - `fk_cerel_target_project`: `(account_id, target_project_id)` → `projects(account_id, id) ON DELETE RESTRICT`
  - `fk_cerel_target_inspection`: `(account_id, target_inspection_id)` → `inspections(account_id, id) ON DELETE RESTRICT`
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** 100% declarative composite `(account_id, id)` FKs across source + all 9 targets; zero Hybrid target FKs; zero polymorphic overflow triggers required.
- **Indexes & Intended Query Use:**
  - `ix_cerel_source (account_id, source_custom_record_id) WHERE archived_at IS NULL` (Custom record detail related lists)
  - Selective partial reverse-lookup indexes per core target (e.g., `ix_cerel_target_asset (account_id, target_asset_id) WHERE target_asset_id IS NOT NULL AND archived_at IS NULL`, mirrored for `site`, `location_node`, `work_order`, `organisation`, `contract`, `project`, `inspection`, `custom_record`) for O(log N) related-list rendering on core detail pages.
- **Status, Revision, Concurrency & Immutability Rules:** Core entities linked here cannot be hard-deleted while active links exist (`ON DELETE RESTRICT`).

---

## 8. Group G6 — Business Rules, Automations & Portable Queue (`2F-T29`–`2F-T34`, 6 Tables)

### Table `2F-T29` — `facilityflow.business_rule_definitions`
- **Group:** G6 — Business Rules, Automations & Portable Queue
- **Purpose & Ownership:** Synchronous, deterministic declarative business rules (`before_validate`, `before_save`, `default_value`, `cross_field_check`, `sla_priority_matrix`, `field_lock`) evaluated by FacilityFlow's shared loop-free `SafeExpressionEvaluator` AST engine (`ADR-NC-04`). Strictly forbids arbitrary JavaScript, `eval`, or raw SQL. Owned by M14 Logic & Rules Studio.
- **Scope Classification & Account Isolation:** `Account-Scoped` + `Hybrid` Variant (`account_id IS NULL` = platform baseline rule; `account_id NOT NULL` = account rule).
- **Lifecycle Class:** `Controlled Master` (multi-revision coexistence via `rule_revision`; published revisions immutable).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_business_rule_definitions` |
| `account_id` | `UUID` | `NULL` | — | FK → `accounts(id) ON DELETE RESTRICT`; `NULL` = platform template rule |
| `rule_key` | `VARCHAR(96)` | `NOT NULL` | — | Stable rule slug |
| `rule_revision` | `INTEGER` | `NOT NULL` | `1` | Monotonic revision (`CHECK >= 1`) |
| `name` | `VARCHAR(160)` | `NOT NULL` | — | Display name |
| `description` | `TEXT` | `NULL` | — | Governance rationale |
| `target_entity_source` | `VARCHAR(24)` | `NOT NULL` | `'core_entity'` | `CHECK IN ('core_entity','custom_entity')` |
| `platform_entity_id` | `UUID` | `NULL` | — | FK → `platform_entity_registry(id) ON DELETE RESTRICT` (`2F-T20`) |
| `custom_entity_definition_id` | `UUID` | `NULL` | — | Single-column Hybrid FK → `custom_entity_definitions(id) ON DELETE RESTRICT` (`2F-T25`) |
| `rule_phase` | `VARCHAR(24)` | `NOT NULL` | `'before_validate'` | `CHECK IN ('on_load_default','before_validate','before_save','state_transition_guard')` |
| `execution_order` | `INTEGER` | `NOT NULL` | `100` | Deterministic evaluation sequence (`CHECK >= 1`) |
| `condition_ast_json` | `JSONB` | `NOT NULL` | — | Safe typed boolean AST expression (max depth/node budget validated in `2F-T07`) |
| `action_ast_json` | `JSONB` | `NOT NULL` | — | Allowlisted declarative actions (`set_field_value`, `require_field`, `reject_with_error`, `lock_field`, `compute_sla_priority`) |
| `stop_on_match` | `BOOLEAN` | `NOT NULL` | `false` | Optional short-circuit for deterministic decision tables |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK IN ('draft','published','superseded','retired')` |
| `source_template_id` | `UUID` | `NULL` | — | Self Hybrid FK → `business_rule_definitions(id) ON DELETE RESTRICT` |
| `source_template_version` | `VARCHAR(24)` | `NULL` | — | Adopted template pack version |
| `override_mode` | `VARCHAR(16)` | `NOT NULL` | `'override'` | `CHECK IN ('inherit','extend','override','detached')` |
| `template_pack_id` | `UUID` | `NULL` | — | Hybrid FK → `config_template_packs(id) ON DELETE RESTRICT` |
| `published_release_id` | `UUID` | `NULL` | — | Composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_business_rule_definitions (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `ux_brd_platform_key_rev` on `(lower(rule_key), rule_revision) WHERE account_id IS NULL AND archived_at IS NULL`
  - `ux_brd_account_key_rev` on `(account_id, lower(rule_key), rule_revision) WHERE account_id IS NOT NULL AND archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_brd_entity_xor`, `ck_brd_rev` (`rule_revision >= 1`), `ck_brd_phase`, `ck_brd_order` (`execution_order >= 1`), `ck_brd_status`, `ck_brd_override_mode`, `ck_brd_no_self_src`, `ck_brd_platform_no_release`, `ck_brd_version`
- **Foreign Keys:**
  - `fk_brd_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_brd_platform_entity`: `(platform_entity_id)` → `platform_entity_registry(id) ON DELETE RESTRICT`
  - `fk_brd_custom_entity`: `(custom_entity_definition_id)` → `custom_entity_definitions(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_brd_source_template`: `(source_template_id)` → `business_rule_definitions(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_brd_template_pack`: `(template_pack_id)` → `config_template_packs(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_brd_release`: `(account_id, published_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Mandatory Stage 4 null-safe Hybrid Scope-Guard Triggers (`target.account_id IS NULL OR target.account_id IS NOT DISTINCT FROM NEW.account_id`) on `custom_entity_definition_id`, `source_template_id`, and `template_pack_id`, plus platform-row & `account_id` immutability triggers.
- **Indexes & Intended Query Use:** `ix_brd_entity_phase_order (account_id, platform_entity_id, custom_entity_definition_id, rule_phase, execution_order) WHERE status = 'published' AND archived_at IS NULL` (Runtime rule evaluation pipeline).
- **Status, Revision, Concurrency & Immutability Rules:** Published revisions immutable; AST complexity limits (max depth `<= 10`, max nodes `<= 100`, zero loops/recursion) verified before publication.

---

### Table `2F-T30` — `facilityflow.automation_definitions`
- **Group:** G6 — Business Rules, Automations & Portable Queue
- **Purpose & Ownership:** Asynchronous event-driven, schedule-driven, or threshold-driven automation definitions executing strictly allowlisted safe actions (create/update record via service API, enqueue notification template `2F-T36`, generate document template `2F-T35`, trigger workflow `2D-T48`, emit governed outbound webhook) via the portable PostgreSQL transactional outbox (`execution_job_queue` `2F-T34`). Enforces bounded causation depth for infinite-loop prevention, bounded retry policy, and timeout budgets. Owned by M14 Automation Studio.
- **Scope Classification & Account Isolation:** `Account-Scoped` + `Hybrid` Variant (`account_id IS NULL` = platform automation template; `account_id NOT NULL` = account automation).
- **Lifecycle Class:** `Controlled Master` (multi-revision coexistence via `automation_revision`; published revisions immutable; in-flight `automation_runs` pinned to exact revision ID).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_automation_definitions` |
| `account_id` | `UUID` | `NULL` | — | FK → `accounts(id) ON DELETE RESTRICT`; `NULL` = platform template |
| `automation_key` | `VARCHAR(96)` | `NOT NULL` | — | Stable automation slug |
| `automation_revision` | `INTEGER` | `NOT NULL` | `1` | Monotonic revision (`CHECK >= 1`) |
| `name` | `VARCHAR(160)` | `NOT NULL` | — | Display name |
| `description` | `TEXT` | `NULL` | — | Operational description |
| `trigger_type` | `VARCHAR(24)` | `NOT NULL` | — | `CHECK IN ('domain_event','cron_schedule','sla_threshold','manual_action')` |
| `trigger_event_key` | `VARCHAR(96)` | `NULL` | — | Canonical domain event (e.g., `work_order.status_changed`, `inspection.failed`, `custom_record.created`) |
| `schedule_cron_expr` | `VARCHAR(64)` | `NULL` | — | Standard 5-field cron expression when `trigger_type = 'cron_schedule'` |
| `schedule_timezone` | `VARCHAR(64)` | `NULL` | — | IANA timezone (required when `trigger_type = 'cron_schedule'`) |
| `target_entity_source` | `VARCHAR(24)` | `NULL` | — | `CHECK IN ('core_entity','custom_entity')` |
| `platform_entity_id` | `UUID` | `NULL` | — | FK → `platform_entity_registry(id) ON DELETE RESTRICT` (`2F-T20`) |
| `custom_entity_definition_id` | `UUID` | `NULL` | — | Single-column Hybrid FK → `custom_entity_definitions(id) ON DELETE RESTRICT` (`2F-T25`) |
| `filter_condition_ast_json` | `JSONB` | `NOT NULL` | `'{"op":"always_true"}'::jsonb` | Safe typed AST trigger filter |
| `action_steps_json` | `JSONB` | `NOT NULL` | — | Ordered allowlisted action DAG (zero JS/`eval`/raw SQL) |
| `max_causation_depth` | `SMALLINT` | `NOT NULL` | `5` | Loop-prevention bound (`CHECK BETWEEN 1 AND 10`) |
| `max_retries` | `SMALLINT` | `NOT NULL` | `3` | Retry cap before dead-lettering (`CHECK BETWEEN 0 AND 10`) |
| `timeout_ms` | `INTEGER` | `NOT NULL` | `30000` | Execution timeout budget (`CHECK BETWEEN 1000 AND 300000`) |
| `is_enabled` | `BOOLEAN` | `NOT NULL` | `true` | Runtime pause/resume switch |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK IN ('draft','published','superseded','retired')` |
| `source_template_id` | `UUID` | `NULL` | — | Self Hybrid FK → `automation_definitions(id) ON DELETE RESTRICT` |
| `source_template_version` | `VARCHAR(24)` | `NULL` | — | Adopted template pack version |
| `override_mode` | `VARCHAR(16)` | `NOT NULL` | `'override'` | `CHECK IN ('inherit','extend','override','detached')` |
| `template_pack_id` | `UUID` | `NULL` | — | Hybrid FK → `config_template_packs(id) ON DELETE RESTRICT` |
| `published_release_id` | `UUID` | `NULL` | — | Composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_automation_definitions (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `ux_ad_platform_key_rev` on `(lower(automation_key), automation_revision) WHERE account_id IS NULL AND archived_at IS NULL`
  - `ux_ad_account_key_rev` on `(account_id, lower(automation_key), automation_revision) WHERE account_id IS NOT NULL AND archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_ad_trigger_match`: `trigger_type = 'domain_event'` requires `trigger_event_key IS NOT NULL`; `trigger_type = 'cron_schedule'` requires `schedule_cron_expr IS NOT NULL AND schedule_timezone IS NOT NULL`
  - `ck_ad_entity_xor` (when `target_entity_source IS NOT NULL`, exact match between `platform_entity_id` and `custom_entity_definition_id`)
  - `ck_ad_bounds`: `max_causation_depth BETWEEN 1 AND 10 AND max_retries BETWEEN 0 AND 10 AND timeout_ms BETWEEN 1000 AND 300000`
  - `ck_ad_rev`, `ck_ad_status`, `ck_ad_override_mode`, `ck_ad_no_self_src`, `ck_ad_platform_no_release`, `ck_ad_version`
- **Foreign Keys:**
  - `fk_ad_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_ad_platform_entity`: `(platform_entity_id)` → `platform_entity_registry(id) ON DELETE RESTRICT`
  - `fk_ad_custom_entity`: `(custom_entity_definition_id)` → `custom_entity_definitions(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_ad_source_template`: `(source_template_id)` → `automation_definitions(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_ad_template_pack`: `(template_pack_id)` → `config_template_packs(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_ad_release`: `(account_id, published_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Mandatory Stage 4 null-safe Hybrid Scope-Guard Triggers (`target.account_id IS NULL OR target.account_id IS NOT DISTINCT FROM NEW.account_id`) on `custom_entity_definition_id`, `source_template_id`, and `template_pack_id`, plus platform-row & `account_id` immutability triggers.
- **Indexes & Intended Query Use:** `ix_ad_event_dispatch (account_id, trigger_type, trigger_event_key) WHERE status = 'published' AND is_enabled = true AND archived_at IS NULL` (Transactional outbox trigger matcher).
- **Status, Revision, Concurrency & Immutability Rules:** Published revisions immutable (except `is_enabled` emergency circuit-breaker toggle logged to `audit_logs`); in-flight runs stay pinned to their exact `automation_definitions.id`.

---

### Table `2F-T31` — `facilityflow.automation_runs`
- **Group:** G6 — Business Rules, Automations & Portable Queue
- **Purpose & Ownership:** Operational execution header for each triggered automation invocation, pinned to the exact `automation_definitions` revision (`2F-T30`) and active `config_releases` (`2F-T04`) at enqueue time, carrying deterministic `idempotency_key`, `causation_depth` (loop-breaker), `root_correlation_id`, and retry state. Mutable while running; **frozen upon reaching any terminal state**. Owned by M14 Automation Runtime.
- **Scope Classification & Account Isolation:** `Account-Scoped` (`account_id NOT NULL` + `UQ (account_id, id)`).
- **Lifecycle Class:** `Mutable Business` (mutable while `'queued' | 'running' | 'retrying'`; **frozen once `'succeeded' | 'failed' | 'dead_lettered' | 'loop_blocked' | 'cancelled'`**).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_automation_runs` |
| `account_id` | `UUID` | `NOT NULL` | — | FK → `accounts(id) ON DELETE RESTRICT` |
| `automation_definition_id` | `UUID` | `NOT NULL` | — | Single-column Hybrid FK → `automation_definitions(id) ON DELETE RESTRICT` (pinned revision) |
| `config_release_id` | `UUID` | `NULL` | — | Composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` (pinned active release) |
| `idempotency_key` | `VARCHAR(160)` | `NOT NULL` | — | Deterministic deduplication key per `(account_id, automation_definition_id)` |
| `trigger_source_type` | `VARCHAR(48)` | `NOT NULL` | — | Event/entity/cron identifier (informational; no polymorphic FK) |
| `trigger_source_record_id` | `UUID` | `NULL` | — | Originating entity UUID for traceability |
| `parent_automation_run_id` | `UUID` | `NULL` | — | Self composite FK → `automation_runs(account_id, id) ON DELETE RESTRICT` (causation chain) |
| `causation_depth` | `SMALLINT` | `NOT NULL` | `0` | Incremented on cascading automations (`CHECK >= 0`; blocked when exceeding definition's `max_causation_depth`) |
| `correlation_id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | End-to-end trace ID matching `automation_run_events` (`2F-T32`) & `audit_logs` (`2D-T45`) |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'queued'` | `CHECK IN ('queued','running','retrying','succeeded','failed','dead_lettered','loop_blocked','cancelled')` |
| `attempt_count` | `SMALLINT` | `NOT NULL` | `0` | Completed execution attempts (`CHECK >= 0`) |
| `redacted_input_json` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | PII/secret-redacted trigger context snapshot |
| `result_summary_json` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | Structured step outcomes or sanitized error code |
| `started_at` | `TIMESTAMPTZ` | `NULL` | — | First worker claim timestamp |
| `completed_at` | `TIMESTAMPTZ` | `NULL` | — | Terminal completion timestamp |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_automation_runs (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_arun_account_id_id (account_id, id)`
  - `ux_arun_idempotency` on `(account_id, automation_definition_id, idempotency_key)` (guarantees at-most-once logical run per trigger event)
- **CHECK Constraints:**
  - `ck_arun_status`, `ck_arun_depth` (`causation_depth >= 0 AND causation_depth <= 20`), `ck_arun_attempts` (`attempt_count >= 0`), `ck_arun_no_self_parent` (`parent_automation_run_id IS NULL OR parent_automation_run_id <> id`), `ck_arun_time_order` (`completed_at IS NULL OR started_at IS NULL OR completed_at >= started_at`), `ck_arun_version` (`version >= 1`)
- **Foreign Keys:**
  - `fk_arun_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_arun_def`: `(automation_definition_id)` → `automation_definitions(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_arun_release`: `(account_id, config_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `fk_arun_parent`: `(account_id, parent_automation_run_id)` → `automation_runs(account_id, id) ON DELETE RESTRICT`
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Account-safe composite FKs on `config_release_id` and `parent_automation_run_id`. Mandatory Stage 4 Hybrid Scope-Guard Trigger on `automation_definition_id`: `target.account_id IS NULL OR target.account_id = NEW.account_id`.
- **Indexes & Intended Query Use:**
  - `ix_arun_account_status_created (account_id, status, created_at DESC) WHERE archived_at IS NULL` (Automation Run Monitor)
  - `ix_arun_account_def_created (account_id, automation_definition_id, created_at DESC)` (Per-automation execution history)
  - `ix_arun_correlation (account_id, correlation_id)` (End-to-end causation trace)
- **Status, Revision, Concurrency & Immutability Rules:** Stage 4 trigger freezes all columns once `status IN ('succeeded','failed','dead_lettered','loop_blocked','cancelled')`.

---

### Table `2F-T32` — `facilityflow.automation_run_events` *(Append-Only Ledger)*
- **Group:** G6 — Business Rules, Automations & Portable Queue
- **Purpose & Ownership:** Strictly immutable step-by-step execution ledger for every `automation_runs` invocation (`2F-T31`), capturing enqueue, worker claim, step execution, retries, loop-detection blocks, dead-letter transitions, and completions. Linked to partitioned `audit_logs` (`2D-T45`) via `correlation_id`. Owned by M14 Automation Runtime & Compliance Audit.
- **Scope Classification & Account Isolation:** `Account-Scoped` (`account_id NOT NULL` + `UQ (account_id, id)`).
- **Lifecycle Class:** **`Append-Only Ledger`** (strictly immutable; zero `updated_at`, `updated_by`, `archived_at`, `archived_by`, `version`).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`); correlates by `correlation_id` with `audit_logs` (`2D-T45`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_automation_run_events` |
| `account_id` | `UUID` | `NOT NULL` | — | FK → `accounts(id) ON DELETE RESTRICT` |
| `automation_run_id` | `UUID` | `NOT NULL` | — | Composite FK → `automation_runs(account_id, id) ON DELETE RESTRICT` |
| `sequence_no` | `INTEGER` | `NOT NULL` | — | Strictly monotonic step sequence within `automation_run_id` (`CHECK >= 1`) |
| `event_type` | `VARCHAR(32)` | `NOT NULL` | — | `CHECK IN ('enqueued','worker_claimed','step_started','step_succeeded','step_failed','retry_scheduled','loop_blocked','dead_lettered','run_succeeded','run_failed','replay_requested')` |
| `step_key` | `VARCHAR(80)` | `NULL` | — | Step identifier inside `action_steps_json` |
| `attempt_number` | `SMALLINT` | `NOT NULL` | `1` | Worker attempt number (`CHECK >= 1`) |
| `duration_ms` | `INTEGER` | `NULL` | — | Elapsed step execution duration (`CHECK IS NULL OR >= 0`) |
| `actor_user_id` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` (manual replay/trigger actor if applicable) |
| `correlation_id` | `UUID` | `NOT NULL` | — | End-to-end correlation ID matching `automation_runs` & `audit_logs` (`2D-T45`) |
| `detail_json` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | Redacted step telemetry / sanitized error code (zero raw secrets/PII) |
| `occurred_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Event occurrence timestamp |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Ledger insertion timestamp |

- **Primary Key:** `pk_automation_run_events (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_are_account_id_id (account_id, id)`
  - `ux_are_run_seq` on `(account_id, automation_run_id, sequence_no)`
- **CHECK Constraints:**
  - `ck_are_seq` (`sequence_no >= 1`), `ck_are_event_type`, `ck_are_attempt` (`attempt_number >= 1`), `ck_are_duration` (`duration_ms IS NULL OR duration_ms >= 0`)
- **Foreign Keys:**
  - `fk_are_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_are_run`: `(account_id, automation_run_id)` → `automation_runs(account_id, id) ON DELETE RESTRICT`
  - `fk_are_actor`: `(actor_user_id)` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Account-safe composite FK to `automation_runs`. Zero Hybrid target FKs.
- **Indexes & Intended Query Use:**
  - `ix_are_run_seq (account_id, automation_run_id, sequence_no)` (run step timeline view)
  - `ix_are_account_occurred_desc (account_id, occurred_at DESC)` (operational troubleshooting & compliance export)
  - `ix_are_correlation (account_id, correlation_id)` (cross-ledger join with `audit_logs` `2D-T45`)
- **Append-Only & Immutability Rules:** Strictly omits `updated_at`, `updated_by`, `archived_at`, `archived_by`, and `version`. Mandatory Stage 4 `BEFORE UPDATE OR DELETE` trigger unconditionally raises an exception prohibiting any mutation or deletion.

---

### Table `2F-T33` — `facilityflow.automation_dead_letters`
- **Group:** G6 — Business Rules, Automations & Portable Queue
- **Purpose & Ownership:** Governed quarantine queue holding exhausted, non-retryable, or loop-blocked automation jobs (`2F-T31` / `2F-T34`) for administrator inspection, root-cause classification, controlled replay (creating a new tracked `execution_job_queue` item with replay lineage), or audited dismissal. Owned by M14 Automation Operations.
- **Scope Classification & Account Isolation:** `Account-Scoped` (`account_id NOT NULL` + `UQ (account_id, id)`).
- **Lifecycle Class:** `Mutable Business` (mutable while `'open' | 'investigating'`; frozen once `'replayed' | 'dismissed'`).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_automation_dead_letters` |
| `account_id` | `UUID` | `NOT NULL` | — | FK → `accounts(id) ON DELETE RESTRICT` |
| `automation_run_id` | `UUID` | `NOT NULL` | — | Composite FK → `automation_runs(account_id, id) ON DELETE RESTRICT` |
| `execution_job_id` | `UUID` | `NULL` | — | Composite FK → `execution_job_queue(account_id, id) ON DELETE RESTRICT` |
| `failure_category` | `VARCHAR(32)` | `NOT NULL` | — | `CHECK IN ('retries_exhausted','non_retryable_validation','timeout_exceeded','loop_depth_exceeded','permission_denied','downstream_error')` |
| `error_code` | `VARCHAR(64)` | `NOT NULL` | — | Canonical sanitized error code |
| `error_summary` | `VARCHAR(500)` | `NOT NULL` | — | Sanitized failure message (zero credentials/tokens) |
| `redacted_payload_json` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | Redacted job payload snapshot for safe replay inspection |
| `resolution_status` | `VARCHAR(24)` | `NOT NULL` | `'open'` | `CHECK IN ('open','investigating','replayed','dismissed')` |
| `replayed_job_id` | `UUID` | `NULL` | — | Composite FK → `execution_job_queue(account_id, id) ON DELETE RESTRICT` (populated when replayed) |
| `resolved_at` | `TIMESTAMPTZ` | `NULL` | — | Resolution timestamp |
| `resolved_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `resolution_notes` | `TEXT` | `NULL` | — | Operator remediation remarks |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_automation_dead_letters (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_adl_account_id_id (account_id, id)`
  - `ux_adl_run` on `(account_id, automation_run_id) WHERE archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_adl_failure_cat`, `ck_adl_status`, `ck_adl_replayed_job` (`resolution_status <> 'replayed' OR replayed_job_id IS NOT NULL`), `ck_adl_resolved_ts` (`resolution_status IN ('open','investigating') OR resolved_at IS NOT NULL`), `ck_adl_version` (`version >= 1`)
- **Foreign Keys:**
  - `fk_adl_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_adl_run`: `(account_id, automation_run_id)` → `automation_runs(account_id, id) ON DELETE RESTRICT`
  - `fk_adl_job`: `(account_id, execution_job_id)` → `execution_job_queue(account_id, id) ON DELETE RESTRICT`
  - `fk_adl_replayed_job`: `(account_id, replayed_job_id)` → `execution_job_queue(account_id, id) ON DELETE RESTRICT`
  - `resolved_by`, `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** All intra-account FKs use composite `(account_id, id)`. Zero Hybrid target FKs.
- **Indexes & Intended Query Use:** `ix_adl_account_open (account_id, resolution_status, created_at DESC) WHERE resolution_status IN ('open','investigating') AND archived_at IS NULL` (Dead-Letter Operations Queue).
- **Status, Revision, Concurrency & Immutability Rules:** Stage 4 trigger freezes rows once `resolution_status IN ('replayed','dismissed')`.

---

### Table `2F-T34` — `facilityflow.execution_job_queue` *(Ratified `ADR-NC-06` — Portable PostgreSQL Transactional Outbox)*
- **Group:** G6 — Business Rules, Automations & Portable Queue
- **Purpose & Ownership:** Standard PostgreSQL transactional outbox and portable background worker queue powering asynchronous automations (`2F-T31`), logic-less document rendering (`2F-T35`), notification dispatch (`2F-T36`), `.ffconfig` transfer jobs (`2F-T13`), and scheduled maintenance sweeps across **Shared Cloud, Dedicated Cloud, and Customer On-Premise** with zero vendor-proprietary cloud queue lock-in (`ADR-NC-06`). Workers claim batches via standard `SELECT ... FOR UPDATE SKIP LOCKED` with lease expiry (`locked_until`), exponential backoff (`next_run_at`), idempotency keys, and bounded `causation_depth`. Owned by M14 Platform Execution Runtime.
- **Scope Classification & Account Isolation:** `Account-Scoped` (`account_id NOT NULL` + `UQ (account_id, id)`).
- **Lifecycle Class:** `Mutable Business` (mutable during queue lifecycle `'pending' | 'claimed' | 'retrying'`; frozen once `'completed' | 'dead_lettered' | 'cancelled'`).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_execution_job_queue` |
| `account_id` | `UUID` | `NOT NULL` | — | FK → `accounts(id) ON DELETE RESTRICT` |
| `job_type` | `VARCHAR(32)` | `NOT NULL` | — | `CHECK IN ('automation_run','document_render','notification_send','config_transfer','validation_run','scheduled_sweep')` |
| `queue_lane` | `VARCHAR(24)` | `NOT NULL` | `'default'` | `CHECK IN ('interactive_high','default','bulk_low','scheduled')` (prevents noisy-neighbor starvation) |
| `priority` | `SMALLINT` | `NOT NULL` | `100` | Lower number = higher priority (`CHECK BETWEEN 1 AND 1000`) |
| `idempotency_key` | `VARCHAR(160)` | `NOT NULL` | — | Account-unique deduplication key per `job_type` |
| `automation_run_id` | `UUID` | `NULL` | — | Optional composite FK → `automation_runs(account_id, id) ON DELETE RESTRICT` |
| `config_transfer_job_id` | `UUID` | `NULL` | — | Optional composite FK → `config_transfer_jobs(account_id, id) ON DELETE RESTRICT` |
| `causation_depth` | `SMALLINT` | `NOT NULL` | `0` | Propagated loop-prevention depth (`CHECK >= 0`) |
| `correlation_id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | End-to-end trace ID |
| `payload_json` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | Compact typed job instruction payload (references IDs rather than raw secrets/PII) |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'pending'` | `CHECK IN ('pending','claimed','retrying','completed','dead_lettered','cancelled')` |
| `attempt_count` | `SMALLINT` | `NOT NULL` | `0` | Worker execution attempts consumed (incremented atomically on each initial claim and expired-lease reclaim; never double-counted on failure/timeout/expiry; `CHECK >= 0`) |
| `max_attempts` | `SMALLINT` | `NOT NULL` | `3` | Maximum total worker execution attempts, NOT retry events after attempt 1 (`CHECK BETWEEN 1 AND 15`) |
| `next_run_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Earliest eligible worker claim timestamp (drives exponential backoff) |
| `locked_by` | `VARCHAR(120)` | `NULL` | — | Worker pod/instance ID currently holding the lease |
| `locked_until` | `TIMESTAMPTZ` | `NULL` | — | UTC lease deadline set and enforced against real wall-clock `clock_timestamp()` |
| `last_error_code` | `VARCHAR(64)` | `NULL` | — | Sanitized last failure code |
| `completed_at` | `TIMESTAMPTZ` | `NULL` | — | Terminal completion timestamp |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Monotonic optimistic CAS & **worker lease-fencing token** (`CHECK (version >= 1)`; strictly incremented by `+1` on every claim, reclaim, lease renewal, and state transition) |

- **Primary Key:** `pk_execution_job_queue (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `uq_ejq_account_id_id (account_id, id)`
  - `ux_ejq_idempotency` on `(account_id, job_type, idempotency_key)`
- **CHECK Constraints:**
  - `ck_ejq_job_type`, `ck_ejq_lane`, `ck_ejq_priority` (`priority BETWEEN 1 AND 1000`), `ck_ejq_depth` (`causation_depth >= 0`), `ck_ejq_status`, `ck_ejq_attempts` (`attempt_count >= 0 AND max_attempts BETWEEN 1 AND 15`), `ck_ejq_claimed_lease` (`status <> 'claimed' OR (locked_by IS NOT NULL AND locked_until IS NOT NULL)`), `ck_ejq_nonclaimed_no_lease` (`status = 'claimed' OR (locked_by IS NULL AND locked_until IS NULL)`), `ck_ejq_job_type_fk_pair` (`(job_type = 'automation_run' AND automation_run_id IS NOT NULL AND config_transfer_job_id IS NULL) OR (job_type = 'config_transfer' AND config_transfer_job_id IS NOT NULL AND automation_run_id IS NULL) OR (job_type IN ('document_render','notification_send','validation_run','scheduled_sweep') AND automation_run_id IS NULL AND config_transfer_job_id IS NULL)`), `ck_ejq_version` (`version >= 1`)
- **Foreign Keys:**
  - `fk_ejq_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_ejq_automation_run`: `(account_id, automation_run_id)` → `automation_runs(account_id, id) ON DELETE RESTRICT`
  - `fk_ejq_transfer_job`: `(account_id, config_transfer_job_id)` → `config_transfer_jobs(account_id, id) ON DELETE RESTRICT`
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** All intra-account FKs use composite `(account_id, id)`. Zero Hybrid target FKs.
- **Indexes & Intended Query Use:**
  - `ix_ejq_claim_ready (queue_lane, priority, next_run_at, id) WHERE status IN ('pending','retrying') AND archived_at IS NULL` (Worker `FOR UPDATE SKIP LOCKED` dequeue)
  - `ix_ejq_stale_leases (locked_until) WHERE status = 'claimed' AND locked_until IS NOT NULL` (Stale worker lease recovery)
  - `ix_ejq_account_status (account_id, status, created_at DESC) WHERE archived_at IS NULL` (Per-account job monitoring & fair-share quota enforcement)
- **Status, Revision, Concurrency & Immutability Rules (Stage 4 Worker Lease-Fencing, Attempt-Count, Wall-Clock & Job-Envelope Contract — Zero Schema Expansion Required):** Inserted in the exact same PostgreSQL transaction as the originating business mutation (true transactional outbox); workers enforce per-account concurrency quotas so one account cannot starve Shared Cloud workers. Because `version` (`INTEGER`) is strictly monotonic and never reused even if a restarted worker reuses the same `locked_by` pod identifier, existing `(account_id, id, status, attempt_count, max_attempts, locked_by, locked_until, version)` satisfy full stale-worker fencing, attempt-budget enforcement, and job-envelope integrity without adding columns:
  1. **Authoritative Real Wall-Clock (`clock_timestamp()`) for Lease Semantics Only:** All lease-specific comparisons and deadlines MUST evaluate PostgreSQL `clock_timestamp()` (UTC `TIMESTAMPTZ`) as close as possible to the database-enforced decision: live lease = `locked_until > clock_timestamp()`, expired lease = `locked_until <= clock_timestamp()`, new deadline = `clock_timestamp() + configured_lease_interval`.
     - *Why `now()` is unsuitable for leases:* PostgreSQL `now()` equals `transaction_timestamp()` and stays frozen at transaction start, so a waiting or long-running transaction would evaluate leases against a stale timestamp.
     - Normal audit column defaults (`created_at DEFAULT now()`, `updated_at DEFAULT now()`) remain unchanged; `clock_timestamp()` complements—and never replaces—atomic row locking (`FOR UPDATE SKIP LOCKED`) and CAS `(locked_by, version)` fencing.
  2. **Attempt-Count Consumption & Atomic Claim Capture:** `attempt_count` counts every worker execution attempt granted, including attempts ending in worker crash or lease expiry; `max_attempts` is the maximum total number of worker execution attempts (not retry events after attempt 1).
     - Workers claim eligible `'pending'` or `'retrying'` rows (`next_run_at <= clock_timestamp()` and `attempt_count < max_attempts`) via `FOR UPDATE SKIP LOCKED`, atomically setting `status = 'claimed'`, `locked_by = <worker_instance_id>`, `locked_until = clock_timestamp() + configured_lease_interval`, incrementing `attempt_count = attempt_count + 1` and `version = version + 1`, and returning `(account_id, id, locked_by, version, locked_until)` as the active lease handle.
     - Do **not** increment `attempt_count` again when recording failure, timeout, or lease-expiry outcomes for an already-claimed attempt.
  3. **Version-Checked CAS on Heartbeats & Attempt Outcomes:** Every heartbeat (setting `locked_until = clock_timestamp() + configured_lease_interval`), completion (`'completed'`), retry reschedule (`'retrying'`), or dead-letter transition (`'dead_lettered'`) MUST match `(account_id, id)`, `status = 'claimed'`, `locked_by = <captured_worker_id>`, `version = <captured_version>`, and live lease `locked_until > clock_timestamp()`.
     - Each matched write atomically increments `version = version + 1` and clears `(locked_by = NULL, locked_until = NULL)` whenever leaving `'claimed'`.
     - On explicit worker failure or timeout: if `attempt_count >= max_attempts`, transition directly to terminal `'dead_lettered'` (never exceeding `max_attempts`); otherwise transition to `'retrying'` with exponential-backoff `next_run_at` without incrementing `attempt_count` again. A zero-row update immediately aborts the worker's execution of that job.
  4. **Expired-Lease Reclaim Consumes an Attempt (No Retry-Limit Bypass):** Before granting an expired-lease reclaim on a `'claimed'` row where `OLD.locked_until <= clock_timestamp()`, the atomic reclaim guard checks `attempt_count`:
     - If `attempt_count >= max_attempts`, atomically transition the job to terminal `'dead_lettered'` (clearing `locked_by = NULL, locked_until = NULL`, incrementing `version = version + 1`); do **not** grant another lease and do **not** increment `attempt_count` beyond `max_attempts`.
     - Otherwise (`attempt_count < max_attempts`), atomically increment `attempt_count = attempt_count + 1`, increment `version = version + 1`, replace `locked_by = <new_worker_id>`, set `locked_until = clock_timestamp() + configured_lease_interval`, and grant the next attempt.
     - *Deterministic Lifecycle Example (`max_attempts = 3`):* Initial claim consumes **attempt 1** (`attempt_count = 1`); 1st lease expiry & atomic reclaim consumes **attempt 2** (`attempt_count = 2`); 2nd lease expiry & atomic reclaim consumes **attempt 3** (`attempt_count = 3`); 3rd/final lease expiry detects `attempt_count >= max_attempts` (`3 >= 3`) and transitions directly to `'dead_lettered'` with **no 4th claim**.
  5. **Stage 4 Database Enforcement & Terminal Freeze:** Stage 4 `BEFORE UPDATE` trigger enforces monotonic `NEW.version = OLD.version + 1` and rejects non-reclaim writes on expired leases (`OLD.locked_until <= clock_timestamp()`).
     - The same trigger restricts expired-lease reclaim strictly to `OLD.locked_until <= clock_timestamp()` with `attempt_count` boundary enforcement (`NEW.attempt_count <= NEW.max_attempts` on reclaim; dead-letter at ceiling) and unconditionally freezes terminal rows (`'completed'`, `'dead_lettered'`, `'cancelled'`).
  6. **Qualified At-Least-Once External Side-Effect Delivery:** Internal queue claiming and state transitions are protected by transactional row locking and CAS lease fencing, whereas delivery to external receivers (outbound webhooks, email, SMS, external APIs, object storage) is **at-least-once** unless the receiving service explicitly supports and honors idempotency and that behavior is verified (**`NOT VERIFIED`** for any external provider in this Stage 2 logical draft).
     - Workers verify remaining lease headroom (`locked_until > clock_timestamp()`) prior to dispatch. Where receiver-side idempotency is supported, transmit a stable idempotency key per distinct external side effect (reused identically across retries/replays of that effect); multi-effect jobs MUST derive a distinct stable idempotency identity per effect rather than conflating separate effects under one job-level key.
     - Where the receiver does not support idempotency, duplicates remain possible—do **not** promise exactly-once external delivery; apply reconciliation, receiver-side deduplication where feasible, compensation workflows, and append-only `automation_run_events` (`2F-T32`) operational visibility.
  7. **Immutable Job Envelope, `max_attempts` Freeze & Typed `job_type` FK/Payload Integrity (Stage 4 Contract):** Once a job row is inserted, its execution identity and envelope MUST remain immutable so retries and reclaims always execute the exact enqueued instruction.
     - Stage 4 `BEFORE UPDATE` trigger freezes `account_id`, `job_type`, `idempotency_key`, `payload_json`, `automation_run_id`, `config_transfer_job_id`, `causation_depth`, and `correlation_id` unconditionally after insert; only operational claim, retry, error, and completion fields (`status`, `attempt_count`, `next_run_at`, `locked_by`, `locked_until`, `last_error_code`, `completed_at`, `updated_at`, `updated_by`, `archived_at`, `archived_by`, `version`, plus `max_attempts` prior to first claim) may mutate under worker lifecycle checks.
     - Once the first execution attempt has been claimed (`OLD.attempt_count >= 1`), `max_attempts` MUST also freeze unconditionally so neither operators nor stale workers can expand attempt budgets mid-flight.
     - `ck_ejq_job_type_fk_pair` rejects mismatched FK presence/absence per `job_type`: `'automation_run'` requires `automation_run_id NOT NULL AND config_transfer_job_id IS NULL`; `'config_transfer'` requires `config_transfer_job_id NOT NULL AND automation_run_id IS NULL`; `'document_render'`, `'notification_send'`, `'validation_run'`, and `'scheduled_sweep'` require both FK columns `NULL`.
     - Every `job_type` requires strict typed payload-schema validation on enqueue and worker claim (zero unvalidated arbitrary JSON) with fail-closed same-account / platform-template scope resolution for referenced IDs (e.g., `document_template_id`/`notification_template_id`/`validation_run_id`/`sweep_target_id`).

---

## 9. Group G7 — Document & Notification Templates (`2F-T35`–`2F-T36`, 2 Tables)

### Table `2F-T35` — `facilityflow.document_templates`
- **Group:** G7 — Document & Notification Templates
- **Purpose & Ownership:** Versioned, governed logic-less document generation templates (Work Order Job Sheets, Compliance Certificates, Permit-to-Work Forms, Purchase Order PDFs, Inspection Reports, Custom Entity Certificates) rendered deterministically into PDF, DOCX, or sanitized HTML (`ADR-NC-04`). Uses strict Mustache-subset variable bindings validated against `platform_entity_registry` (`2F-T20`) / `custom_entity_definitions` (`2F-T25`), sanitizes all HTML/CSS (zero inline `<script>`, zero external SSRF URL fetches, zero server-side code evaluation), and supports multi-locale variants and template-pack inheritance. Owned by M14 Template Studio.
- **Scope Classification & Account Isolation:** `Account-Scoped` + `Hybrid` Variant (`account_id IS NULL` = platform baseline document template; `account_id NOT NULL` = account document template).
- **Lifecycle Class:** `Controlled Master` (multi-revision coexistence via `template_revision`; published revisions immutable).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_document_templates` |
| `account_id` | `UUID` | `NULL` | — | FK → `accounts(id) ON DELETE RESTRICT`; `NULL` = platform template |
| `template_key` | `VARCHAR(96)` | `NOT NULL` | — | Stable slug (e.g., `wo.job_sheet.standard`) |
| `locale_code` | `VARCHAR(16)` | `NOT NULL` | `'en-US'` | BCP-47 locale tag (`^[a-z]{2,3}(-[A-Za-z0-9]{2,8})*$`) |
| `template_revision` | `INTEGER` | `NOT NULL` | `1` | Monotonic revision per `(scope, template_key, locale_code)` (`CHECK >= 1`) |
| `name` | `VARCHAR(160)` | `NOT NULL` | — | Display name |
| `description` | `TEXT` | `NULL` | — | Template usage notes |
| `output_format` | `VARCHAR(16)` | `NOT NULL` | `'pdf'` | `CHECK IN ('pdf','docx','html')` |
| `target_entity_source` | `VARCHAR(24)` | `NOT NULL` | `'core_entity'` | `CHECK IN ('core_entity','custom_entity')` |
| `platform_entity_id` | `UUID` | `NULL` | — | FK → `platform_entity_registry(id) ON DELETE RESTRICT` (`2F-T20`) |
| `custom_entity_definition_id` | `UUID` | `NULL` | — | Single-column Hybrid FK → `custom_entity_definitions(id) ON DELETE RESTRICT` (`2F-T25`) |
| `variable_bindings_json` | `JSONB` | `NOT NULL` | `'[]'::jsonb` | Declared allowlisted schema-bound variable paths (checked against FLS & entity schema) |
| `body_template_markup` | `TEXT` | `NOT NULL` | — | Sanitized logic-less Mustache-subset HTML/XML template (zero `<script>`, zero `eval`) |
| `page_settings_json` | `JSONB` | `NOT NULL` | `'{"paper_size":"A4","orientation":"portrait"}'::jsonb` | Paper size, orientation, margins, header/footer options |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK IN ('draft','published','superseded','retired')` |
| `source_template_id` | `UUID` | `NULL` | — | Self Hybrid FK → `document_templates(id) ON DELETE RESTRICT` |
| `source_template_version` | `VARCHAR(24)` | `NULL` | — | Adopted template pack version |
| `override_mode` | `VARCHAR(16)` | `NOT NULL` | `'override'` | `CHECK IN ('inherit','extend','override','detached')` |
| `template_pack_id` | `UUID` | `NULL` | — | Hybrid FK → `config_template_packs(id) ON DELETE RESTRICT` |
| `published_release_id` | `UUID` | `NULL` | — | Composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_document_templates (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `ux_dt_platform_key_locale_rev` on `(lower(template_key), lower(locale_code), template_revision) WHERE account_id IS NULL AND archived_at IS NULL`
  - `ux_dt_account_key_locale_rev` on `(account_id, lower(template_key), lower(locale_code), template_revision) WHERE account_id IS NOT NULL AND archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_dt_locale`, `ck_dt_rev` (`template_revision >= 1`), `ck_dt_output_format`, `ck_dt_entity_xor`, `ck_dt_status`, `ck_dt_override_mode`, `ck_dt_no_self_src`, `ck_dt_platform_no_release`, `ck_dt_version`
- **Foreign Keys:**
  - `fk_dt_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_dt_platform_entity`: `(platform_entity_id)` → `platform_entity_registry(id) ON DELETE RESTRICT`
  - `fk_dt_custom_entity`: `(custom_entity_definition_id)` → `custom_entity_definitions(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_dt_source_template`: `(source_template_id)` → `document_templates(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_dt_template_pack`: `(template_pack_id)` → `config_template_packs(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_dt_release`: `(account_id, published_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Mandatory Stage 4 null-safe Hybrid Scope-Guard Triggers (`target.account_id IS NULL OR target.account_id IS NOT DISTINCT FROM NEW.account_id`) on `custom_entity_definition_id`, `source_template_id`, and `template_pack_id`, plus platform-row & `account_id` immutability triggers.
- **Indexes & Intended Query Use:** `ix_dt_lookup_published (account_id, lower(template_key), lower(locale_code)) WHERE status = 'published' AND archived_at IS NULL` (Document Renderer template resolution).
- **Status, Revision, Concurrency & Immutability Rules:** Published revisions immutable; pre-publish validator (`2F-T07`) runs HTML sanitizer, checks all `{{variable}}` tokens against `variable_bindings_json` and entity schema, and enforces PDF/DOCX render size/timeout caps.

---

### Table `2F-T36` — `facilityflow.notification_templates`
- **Group:** G7 — Document & Notification Templates
- **Purpose & Ownership:** Versioned, governed logic-less multi-channel notification templates (`email`, `in_app`, `sms`, `push`, `webhook_payload`) for SLA escalations, approval requests (`approval_steps.notification_template_id` on `2D-T52`), work order assignments, inspection reminders, and automation actions (`2F-T30`). Enforces strict Mustache-subset variable escaping, zero executable code/scripts, locale fallback, and template-pack inheritance (`ADR-NC-04`). Owned by M14 Template Studio.
- **Scope Classification & Account Isolation:** `Account-Scoped` + `Hybrid` Variant (`account_id IS NULL` = platform baseline notification template; `account_id NOT NULL` = account notification template). **Explicitly targeted by `approval_steps.notification_template_id` (`2D-T52`, promoted to `Hybrid` under `D-08` Option A).**
- **Lifecycle Class:** `Controlled Master` (multi-revision coexistence via `template_revision`; published revisions immutable).
- **Dependencies on Existing `2A–2E` Tables:** `accounts` (`2A-T01`), `user_identities` (`2A-T07`).

| Column Name | PostgreSQL Logical Type | Nullability | Default / Generated | Key / Validation / Notes |
|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | Primary Key `pk_notification_templates` |
| `account_id` | `UUID` | `NULL` | — | FK → `accounts(id) ON DELETE RESTRICT`; `NULL` = platform template |
| `template_key` | `VARCHAR(96)` | `NOT NULL` | — | Stable slug (e.g., `approval.sla_escalation.email`) |
| `channel_type` | `VARCHAR(24)` | `NOT NULL` | `'email'` | `CHECK IN ('email','in_app','sms','push','webhook_payload')` |
| `locale_code` | `VARCHAR(16)` | `NOT NULL` | `'en-US'` | BCP-47 locale tag (`^[a-z]{2,3}(-[A-Za-z0-9]{2,8})*$`) |
| `template_revision` | `INTEGER` | `NOT NULL` | `1` | Monotonic revision (`CHECK >= 1`) |
| `name` | `VARCHAR(160)` | `NOT NULL` | — | Display name |
| `description` | `TEXT` | `NULL` | — | Usage context |
| `target_entity_source` | `VARCHAR(24)` | `NULL` | — | Optional `CHECK IN ('core_entity','custom_entity')` |
| `platform_entity_id` | `UUID` | `NULL` | — | Optional FK → `platform_entity_registry(id) ON DELETE RESTRICT` (`2F-T20`) |
| `custom_entity_definition_id` | `UUID` | `NULL` | — | Optional single-column Hybrid FK → `custom_entity_definitions(id) ON DELETE RESTRICT` (`2F-T25`) |
| `subject_template` | `VARCHAR(300)` | `NULL` | — | Mandatory when `channel_type IN ('email','in_app','push')`; logic-less escaped placeholders |
| `body_text_template` | `TEXT` | `NOT NULL` | — | Plain-text logic-less Mustache-subset body (always required for accessibility & fallback) |
| `body_html_template` | `TEXT` | `NULL` | — | Optional sanitized HTML body for `'email'` (zero `<script>`, zero inline event handlers) |
| `variable_bindings_json` | `JSONB` | `NOT NULL` | `'[]'::jsonb` | Allowlisted variable bindings & PII-redaction policy per variable |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK IN ('draft','published','superseded','retired')` |
| `source_template_id` | `UUID` | `NULL` | — | Self Hybrid FK → `notification_templates(id) ON DELETE RESTRICT` |
| `source_template_version` | `VARCHAR(24)` | `NULL` | — | Adopted template pack version |
| `override_mode` | `VARCHAR(16)` | `NOT NULL` | `'override'` | `CHECK IN ('inherit','extend','override','detached')` |
| `template_pack_id` | `UUID` | `NULL` | — | Hybrid FK → `config_template_packs(id) ON DELETE RESTRICT` |
| `published_release_id` | `UUID` | `NULL` | — | Composite FK → `config_releases(account_id, id) ON DELETE RESTRICT` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `created_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Standard audit timestamp |
| `updated_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | — | Soft-archive timestamp |
| `archived_by` | `UUID` | `NULL` | — | FK → `user_identities(id) ON DELETE RESTRICT` |
| `version` | `INTEGER` | `NOT NULL` | `1` | Optimistic lock (`CHECK (version >= 1)`) |

- **Primary Key:** `pk_notification_templates (id)`
- **Unique Constraints / Partial Unique Indexes:**
  - `ux_nt_platform_key_chan_loc_rev` on `(lower(template_key), channel_type, lower(locale_code), template_revision) WHERE account_id IS NULL AND archived_at IS NULL`
  - `ux_nt_account_key_chan_loc_rev` on `(account_id, lower(template_key), channel_type, lower(locale_code), template_revision) WHERE account_id IS NOT NULL AND archived_at IS NULL`
- **CHECK Constraints:**
  - `ck_nt_channel`, `ck_nt_locale`, `ck_nt_rev` (`template_revision >= 1`), `ck_nt_subject_req` (`channel_type NOT IN ('email','in_app','push') OR subject_template IS NOT NULL`), `ck_nt_html_email_only` (`body_html_template IS NULL OR channel_type = 'email'`), `ck_nt_entity_xor`, `ck_nt_status`, `ck_nt_override_mode`, `ck_nt_no_self_src`, `ck_nt_platform_no_release`, `ck_nt_version`
- **Foreign Keys:**
  - `fk_nt_account`: `(account_id)` → `accounts(id) ON DELETE RESTRICT`
  - `fk_nt_platform_entity`: `(platform_entity_id)` → `platform_entity_registry(id) ON DELETE RESTRICT`
  - `fk_nt_custom_entity`: `(custom_entity_definition_id)` → `custom_entity_definitions(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_nt_source_template`: `(source_template_id)` → `notification_templates(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_nt_template_pack`: `(template_pack_id)` → `config_template_packs(id) ON DELETE RESTRICT` *(Hybrid Target FK)*
  - `fk_nt_release`: `(account_id, published_release_id)` → `config_releases(account_id, id) ON DELETE RESTRICT`
  - `created_by`, `updated_by`, `archived_by` → `user_identities(id) ON DELETE RESTRICT`
- **Composite Account-Safe FK & Hybrid Scope-Guard Behavior:** Mandatory Stage 4 null-safe Hybrid Scope-Guard Triggers (`target.account_id IS NULL OR target.account_id IS NOT DISTINCT FROM NEW.account_id`) on `custom_entity_definition_id`, `source_template_id`, and `template_pack_id`, plus platform-row & `account_id` immutability triggers. Inbound Hybrid references (such as `2D-T52.notification_template_id`) use single-column `ON DELETE RESTRICT` + fail-closed Stage 4 Hybrid Scope-Guard Trigger.
- **Indexes & Intended Query Use:** `ix_nt_lookup_published (account_id, lower(template_key), channel_type, lower(locale_code)) WHERE status = 'published' AND archived_at IS NULL` (Notification Dispatcher resolution).
- **Status, Revision, Concurrency & Immutability Rules:** Published revisions immutable; all variable interpolation escapes HTML entities automatically; raw unescaped triple-stache syntax is prohibited and rejected by `config_validation_runs` (`2F-T07`).

---

## 10. Architectural Integrity & Runtime Governance Specifications

### 10.1 Configuration Versioning Lifecycle Boundary & Account Publishing Integrity (`ADR-NC-02`, `D-02` Option A, `D-05` Option A)

#### A. Four-Layer Configuration Versioning & Lifecycle Boundary Matrix *(Verified Logical Design — Corrected in `v1.3`)*

To keep `ADR-NC-02` and `D-02` Option A unambiguous without adding tables or columns, FacilityFlow strictly separates **platform-managed product releases**, **Layer-1 template-pack catalogue publication**, **Layer-2 account configuration release governance**, and **Layer-3 personal user preferences**:

| Configuration Layer | What It Contains | Version & Lifecycle Authority | Tenant Account Release (`2F-T02`–`2F-T09`)? |
|---|---|---|---|
| **Layer 0 — Platform Core** | `Platform-Global` registries (`2F-T01`, `2F-T20`, `2F-T21`) and platform-seeded Hybrid baseline rows (`account_id IS NULL` across Packages `2A`–`2F`) | Controlled FacilityFlow platform product release / schema migration and immutable seed-version policy. Tenant admins **cannot** edit or archive `account_id IS NULL` rows (Stage 3 RLS + Stage 4 Platform-Row Immutability triggers). | **No.** Platform-managed; explicitly excluded from `config_change_sets` / `config_artifact_versions` / `config_releases`. |
| **Layer 1 — Template Packs** | Platform-published (`account_id IS NULL`) or account-owned (`account_id NOT NULL`) reusable packs (`2F-T11`) and exact frozen item payloads (`2F-T12`) | `config_template_packs.pack_version` + immutable `config_template_pack_items.template_payload_json`, per-item `payload_sha256`, and parent `manifest_sha256`. Each published version is an immutable version identity; upgrades publish a new `pack_version` row. | **Catalogue publication: No.** Account **adoption or upgrade** into live operational config **Yes** — staged inside `2F-T03` (`'template_pack'`) during draft and materialized/frozen atomically into `2F-T11`/`2F-T12` inside the account `config_releases` publish transaction (`§10.2`). |
| **Layer 2 — Account Overrides** | Account-owned governed configuration across all account-level artifact families (`account_id NOT NULL`), including adopted template items and role-default `saved_views` | Unified account release control plane: `config_change_sets` (`2F-T02`) → `config_artifact_versions` (`2F-T03`) → `config_validation_runs` (`2F-T07`) → `config_approvals` (`2F-T08`) → `config_releases` (`2F-T04`) + `config_release_items` (`2F-T05`) → `account_active_config_releases` (`2F-T09`). | **Yes.** Every row in `2F-T02`–`2F-T10` is strictly `account_id NOT NULL`. |
| **Layer 3 — Personal Preferences** | Membership-scoped appearance/theme preferences and personal user views | `account_memberships.preferences_json` (`2A-T09`, ratified `D-06` Option A) and personal `saved_views` (`2C-T06`, `default_for_role_id IS NULL`). | **No.** Personal UI preference changes bypass configuration release governance and can never override security, FLS, or corporate theme locks. |

#### B. Publication Authority vs. Live Activation Governance Distinction

| Governance Action | Authorized Role / Plane | Approval Gate | Immutable Audit Evidence | Rollback / Deprecation Behavior |
|---|---|---|---|---|
| **Platform Template-Pack Publication (`2F-T11` `account_id IS NULL`)** | Platform Release Engineering / Catalogue Governance | Platform product release & schema-compatibility verification (`2F-T01`) | `config_template_packs.manifest_sha256`, frozen `2F-T12` item hashes, `audit_logs` (`2D-T45`) | Never mutates existing published pack or live tenant accounts; remediated by publishing a new `pack_version` and marking old pack `'deprecated'` or `'retired'`. |
| **Account-Private Pack Publication (`2F-T11` `account_id NOT NULL`, Catalogue Only)** | Authorized Account Studio Admin | Pack schema/secret validation (`2F-T01`) prior to freezing `status = 'published'` | `config_template_packs.manifest_sha256`, frozen `2F-T12` items, `audit_logs` (`2D-T45`) | Freezing a private pack in `2F-T11` does **not** alter live operational configuration; deprecated/retired by publishing a successor `pack_version`. |
| **Account Live Configuration Activation & Adoption Snapshot Commit (`2F-T02` → `2F-T04` → `2F-T09`)** | Account Studio Admin + Independent Approver (per `2A-T02.config_approval_policy`) | Passing `config_validation_runs` (`2F-T07`) bound to snapshot SHA-256 + `config_approvals` (`2F-T08`) SoD enforcement (`D-05` Option A) | Atomically frozen `2F-T11`/`2F-T12` adoption snapshot (when adopted/upgraded), immutable `2F-T04`/`2F-T05`, append-only `2F-T10`, correlated `2D-T45` | Forward-recovery `config_releases` (`release_type = 'rollback_forward'`) restores prior immutable snapshot pin (`2F-T05`); neither `2F-T11`/`2F-T12` snapshots nor operational data are mutated. |

#### C. Account-Level Publishing Control-Plane Rules
1. **Strict Draft-to-Production Separation (Account-Level Studio Edits):** All **account-level No-Code Studio edits** across governable Layer-2 artifact families are written exclusively as draft rows in `config_artifact_versions` (`2F-T03`, `account_id NOT NULL`) inside an open `config_change_sets` (`2F-T02`) with an explicit `operation_type` (`'create'`, `'update'`, `'archive'`, or `'restore'`; no default).
   - Live account operational metadata rows (`roles`, `role_permissions`, `dashboard_profiles`, `report_definitions`, `custom_field_definitions`, `form_definitions`, `business_rule_definitions`, etc.) and Account Adoption Snapshots (`2F-T11`/`2F-T12`) are never mutated or materialized directly during draft authoring.
   - Layer-0 platform product/seed releases and Layer-1 template-pack catalogue publications operate strictly outside `2F-T02`/`2F-T03`.
2. **Pre-Approval Validation & Dependency Graph Verification:** Before submission for approval or publication, `config_validation_runs` (`2F-T07`) deterministically validates every staged payload against `config_schema_compatibility` (`2F-T01`, enforced type-safely via composite FK `(schema_compatibility_id, artifact_type)` and rejecting inactive, deprecated, retired, or runtime-incompatible versions for new drafts and imports).
   - Validation verifies AST complexity/safety budgets, `field_permission_policies.mask_pattern` grammar (`2F-T17`), operation-specific `logical_anchor_id` & `parent_artifact_version_id` lineage rules (`§10.1(D)`), `sod_conflict_rules` (`2F-T19`), and populates/cycle-checks `config_dependencies` (`2F-T06`, blocking publish on missing, archived, inactive, incompatible, or out-of-scope hard targets).
   - Passing results bind to `change_set_snapshot_sha256` and `account_active_config_releases.active_release_id`; any subsequent change-set edit immediately marks `last_validation_status = 'stale'` and invalidates prior approvals.
3. **Zero-Impact Preview & Simulation:** Studio preview mode compiles a read-only overlay bundle (`Active Release` + `Draft Change Set`) in memory via `X-FacilityFlow-Preview-Release` without writing to production tables, `2F-T11`/`2F-T12`, operational records, or `account_active_config_releases` (`2F-T09`).
4. **Traceable Approval & Separation of Duties (`D-05` Option A):** `config_approvals` (`2F-T08`) binds each approval decision to a specific `validation_run_id`.
   - Under `account_configurations.config_approval_policy` (`2A-T02`, defaulting to `'dual_control_high_risk'` per `D-05` Option A, configurable per FacilityFlow Account to `'single_admin'`, `'dual_control_high_risk'`, or `'dual_control_all'`), Stage 4 enforcement guarantees the approver cannot be the change-set author or requester when dual control applies.
5. **Atomic Release Switchover & Immutable Hash-Verifiable Snapshots:** Publishing acquires a per-account row lock (`FOR UPDATE`) on `account_active_config_releases` (`2F-T09`) and executes all release writes atomically inside one ACID transaction (committing or rolling back together).
   - Inside that transaction: (a) staged `'template_pack'` snapshots (`operation_type = 'create'`) materialize and freeze in `2F-T11`/`2F-T12` first at `apply_order = 10` (`§10.2`), (b) newly staged `2F-T03` rows transition `'draft' → 'published'` (zero `'draft'` or `'abandoned'` rows may enter a published manifest; replaced versions transition `'published' → 'superseded'`), (c) `config_releases` (`2F-T04`) and complete `config_release_items` (`2F-T05`) commit with exact `artifact_count` and canonical `manifest_sha256` parity, (d) live projections apply while preserving stable `logical_anchor_id` UUIDs (`§10.1(D)`), and (e) `active_release_id` + monotonic `config_etag` advance and `config_release_events` (`2F-T10`) appends.
6. **Forward-Recovery Rollback & In-Flight Pinning:** Rollback creates a **new** monotonic `config_releases` record (`release_type = 'rollback_forward'`, `previous_release_id` = replaced active release, `rollback_of_release_id` = restored historical release) referencing the exact immutable historical `2F-T03` versions (including the prior immutable `'template_pack'` pin via `inclusion_mode = 'restored_by_rollback'`).
   - Rollback **never** mutates, archives, deletes, or rewrites published `2F-T11`/`2F-T12` pack snapshots or historical operational business records (`work_orders`, `approval_decisions`, `custom_entity_records`, etc.).
   - In-flight `workflow_runs` (`2D-T49`) and `automation_runs` (`2F-T31`) remain pinned to their starting `workflow_revision` / `automation_definition_id` and `config_release_id` until completion (`workflow_definitions.in_flight_policy` governs drain vs. controlled migration).

#### D. Immutable 24-Type `artifact_type` → Target Table Allowlist, Lineage & Operation Rules

Every `config_artifact_versions` (`2F-T03`) and `config_dependencies` (`2F-T06`) artifact reference MUST resolve strictly through this closed 24-entry allowlist matching `ck_csc_artifact_type` (`2F-T01`) 1:1. For every entry — including `'template_pack'` — `logical_anchor_id` equals the exact surrogate primary key `id` of the account-owned row in the authoritative target table. Unknown `artifact_type` values fail closed unconditionally; zero dynamic SQL identifier concatenation is permitted.

| # | `artifact_type` (`ck_csc_artifact_type`) | Authoritative Target Table | Source Table ID | Target Scope Class |
|---:|---|---|---|---|
| 1 | `role` | `roles` | `2A-T05` | `Account-Scoped` + `Hybrid` |
| 2 | `role_permission` | `role_permissions` | `2A-T06` | `Account-Scoped` + `Hybrid` |
| 3 | `permission_set` | `permission_sets` | `2F-T14` | `Account-Scoped` + `Hybrid` |
| 4 | `permission_set_grant` | `permission_set_grants` | `2F-T15` | `Account-Scoped` + `Hybrid` |
| 5 | `field_permission_policy` | `field_permission_policies` | `2F-T17` | `Account-Scoped` |
| 6 | `screen_action_permission` | `screen_action_permissions` | `2F-T18` | `Account-Scoped` |
| 7 | `sod_conflict_rule` | `sod_conflict_rules` | `2F-T19` | `Account-Scoped` + `Hybrid` |
| 8 | `custom_field_definition` | `custom_field_definitions` | `2D-T56` | `Account-Scoped` + `Hybrid` |
| 9 | `custom_entity_definition` | `custom_entity_definitions` | `2F-T25` | `Account-Scoped` + `Hybrid` |
| 10 | `form_definition` | `form_definitions` | `2F-T22` | `Account-Scoped` + `Hybrid` |
| 11 | `page_layout_definition` | `page_layout_definitions` | `2F-T23` | `Account-Scoped` + `Hybrid` |
| 12 | `navigation_config_override` | `navigation_config_overrides` | `2F-T24` | `Account-Scoped` |
| 13 | `saved_view_default` | `saved_views` | `2C-T06` | `Account-Scoped` *(Layer-2 role defaults only)* |
| 14 | `dashboard_profile` | `dashboard_profiles` | `2C-T02` | `Account-Scoped` + `Hybrid` |
| 15 | `metric_definition` | `metric_definitions` | `2C-T04` | `Account-Scoped` + `Hybrid` |
| 16 | `report_definition` | `report_definitions` | `2D-T42` | `Account-Scoped` + `Hybrid` |
| 17 | `workflow_definition` | `workflow_definitions` | `2D-T48` | `Account-Scoped` + `Hybrid` |
| 18 | `approval_policy` | `approval_policies` | `2D-T51` | `Account-Scoped` + `Hybrid` |
| 19 | `approval_step` | `approval_steps` | `2D-T52` | `Account-Scoped` + `Hybrid` |
| 20 | `business_rule_definition` | `business_rule_definitions` | `2F-T29` | `Account-Scoped` + `Hybrid` |
| 21 | `automation_definition` | `automation_definitions` | `2F-T30` | `Account-Scoped` + `Hybrid` |
| 22 | `document_template` | `document_templates` | `2F-T35` | `Account-Scoped` + `Hybrid` |
| 23 | `notification_template` | `notification_templates` | `2F-T36` | `Account-Scoped` + `Hybrid` |
| 24 | `template_pack` | `config_template_packs` | `2F-T11` | `Account-Scoped` + `Hybrid` *(per-version immutable adoption snapshot `id`)* |

**Complete `parent_artifact_version_id`, `artifact_revision` & Operation-Specific Ownership Rules (`2F-T03`):**
- **Declarative Lineage Baseline (`2F-T03`):** `ck_cav_operation_lineage` requires `(operation_type = 'create' AND parent_artifact_version_id IS NULL AND artifact_revision = 1)` OR `(operation_type IN ('update','archive','restore') AND parent_artifact_version_id IS NOT NULL AND artifact_revision >= 2)`. Four-column composite `fk_cav_parent_ver` `(account_id, parent_artifact_version_id, artifact_type, logical_anchor_id)` → `2F-T03(account_id, id, artifact_type, logical_anchor_id)` (referencing `uq_cav_account_id_type_anchor`) declaratively prevents pointing `parent_artifact_version_id` at an unrelated artifact or another account whenever `parent_artifact_version_id IS NOT NULL`. There are **zero** unstated exceptions: existing seeded account artifacts establish their `rev 1` (`'create'`) baseline in the account's `'initial_seed'` release before any `'update'`, `'archive'`, or `'restore'` occurs.
- **Exact Revision Successor & Concurrent-Draft Rebase Rule (Stage 4):** For every `'update'`, `'archive'`, and `'restore'`, `parent` MUST be an eligible prior immutable version (`parent.lifecycle_status IN ('published','superseded','rolled_back')`; never `'draft'` or `'abandoned'`). In normal linear history, `NEW.artifact_revision = parent.artifact_revision + 1`; on a post-rollback forward branch (where `parent` is the active version restored by a prior `rollback_forward` while higher immutable `'rolled_back'` revisions exist for the same anchor), `NEW.artifact_revision = MAX(existing immutable artifact_revision for (account_id, artifact_type, logical_anchor_id)) + 1` (strictly `> parent.artifact_revision`, monotonic, zero collision with `ux_cav_anchor_rev`). Because `ux_cav_anchor_rev` is scoped to `WHERE lifecycle_status IN ('published','superseded','rolled_back')`, concurrent draft change sets based on the same `parent` can coexist cleanly while editing; inside the serialized `FOR UPDATE` publish transaction on `2F-T09`, Stage 4 verifies that `change_set.base_release_id = account_active_config_releases.active_release_id` AND `parent_artifact_version_id` matches the exact current active version (or latest archived version for `'restore'`) in that base release — any stale concurrent branch fails closed and MUST rebase, re-validate (`2F-T07`), and re-approve (`2F-T08`).
- **`operation_type = 'create'` (All 24 Types, Including `'template_pack'` First Adoption & Upgrade):** `logical_anchor_id` MUST NOT already exist in the mapped target table (for any account or platform scope) prior to atomic publication; `parent_artifact_version_id IS NULL` and `artifact_revision = 1`. Publication materializes the new account-owned (`account_id = NEW.account_id`) row under that exact `logical_anchor_id` (for `'template_pack'`, inserting `2F-T11` transient `'draft'`, cloning exact `2F-T12` items from immutable platform `source_template_pack_id`, and immediately freezing `2F-T11.status = 'published'` at `apply_order = 10` before Layer-2 projections).
- **`operation_type = 'update'` (Standard Artifacts vs. `'template_pack'` Immutability Guard):**
  - *Standard 23 artifact families:* `logical_anchor_id` MUST already exist in the mapped target table, belong strictly to `NEW.account_id` (NEVER `account_id IS NULL` platform-seeded rows), have `archived_at IS NULL`, match `artifact_key`, and reference the current active immutable `parent_artifact_version_id` in `base_release_id`.
  - *Specific `'template_pack'` rule:* Published `2F-T11` adoption snapshots and their `2F-T12` items are **permanently immutable** — `operation_type = 'update'` MUST NEVER mutate `2F-T11` or `2F-T12`, and upgrading to a new platform pack version (`P_v1 → P_v2`) ALWAYS uses `operation_type = 'create'` on a new snapshot anchor (`A_P2`). `operation_type = 'update'` is permitted on `'template_pack'` **solely in reference-only re-pin mode** to re-activate an already-materialized same-account immutable `'published'` snapshot (`archived_at IS NULL`, e.g., re-adopting `A_P2` after an earlier rollback without violating `ux_ctp_account_code_ver`), requiring `parent_artifact_version_id` = the latest prior immutable version of that exact `logical_anchor_id`, `artifact_revision = MAX(immutable rev) + 1`, and 1:1 `payload_json`/`manifest_sha256` parity with the frozen `2F-T11`/`2F-T12` rows (zero writes to `2F-T11`/`2F-T12`). Any payload/digest mismatch fails closed.
- **`operation_type = 'archive'`:** `logical_anchor_id` MUST exist in the mapped target table, belong strictly to `NEW.account_id` (never `account_id IS NULL`), have `archived_at IS NULL`, reference the current active immutable `parent_artifact_version_id` in `base_release_id`, and have zero blocking active hard reverse dependencies in `config_dependencies` (`2F-T06`) unless those dependents are archived/updated in the same change set. For standard 23 families, publication marks the live projection archived and writes `inclusion_mode = 'removed_in_release'` in `2F-T05`; for `'template_pack'`, publication requires zero active non-`'detached'` items referencing `template_pack_id = logical_anchor_id`, detaches the pin from the active release via `inclusion_mode = 'removed_in_release'`, and **does NOT archive, mutate, or delete** the underlying `2F-T11`/`2F-T12` rows.
- **`operation_type = 'restore'`:** For standard 23 families, `logical_anchor_id` MUST exist in the mapped target table, belong strictly to `NEW.account_id` (never `account_id IS NULL`), have `archived_at IS NOT NULL`, be currently absent from `base_release_id`, reference the latest immutable `'archive'` `parent_artifact_version_id` for that anchor, and satisfy uniqueness and schema/dependency checks before reactivation. **Explicitly prohibited (fail-closed) for `artifact_type = 'template_pack'`**, because published `2F-T11` snapshots are never archived (use `rollback_forward` or reference-only re-pin `'update'` instead).
- **Fail-Closed Static Stage 4 Enforcement (Zero TOCTOU Gap):** Pre-publish validation (`2F-T07`) checks all rules early for operator feedback, and mandatory **Stage 4 database enforcement** MUST re-verify them inside the same serialized `FOR UPDATE` publish transaction via static type-specific resolver branches (one explicit branch per allowlisted `artifact_type` — zero dynamic SQL identifier construction), failing closed on unknown type, missing target, wrong table/account, stale base release/parent lineage, archived/ineligible state, mismatched key/digest, or any attempted mutation/restore of platform-seeded (`account_id IS NULL`) rows.

### 10.2 Multi-Tenant Configuration Inheritance, Template-Pack Adoption Pinning & `.ffconfig` Portability (`ADR-NC-08`)
1. **Reconciled Account Template-Pack Adoption, Upgrade & Rollback Protocol (Zero New Tables or Columns Required):**
   Direct reconciliation of `config_template_packs` (`2F-T11`), `config_template_pack_items` (`2F-T12`), `config_artifact_versions` (`2F-T03`), `config_releases` (`2F-T04`), `config_release_items` (`2F-T05`), and `account_active_config_releases` (`2F-T09`) establishes one unambiguous per-snapshot model where `2F-T03.logical_anchor_id = 2F-T11.id` and `2F-T03.artifact_key = lower(pack_code) || '@' || pack_version`:
   1. **Scenario A — First Platform-Pack Adoption (`P_v1` → `A_P1` in Release `R1`):** Platform pack `P_v1` (`2F-T11`, `account_id IS NULL`, `id = uuid-P1`, `pack_code = 'FF-COMMERCIAL-OFFICE'`, `pack_version = '1.0.0'`, `manifest_sha256 = H1`, `status = 'published'`) and its frozen `2F-T12` items already exist.
      - *Pre-Publish (Draft `CS1`, Validation `2F-T07`, Preview, Approval `2F-T08`):* Neither `A_P1` (`2F-T11`) nor its cloned `2F-T12` items are inserted yet (zero orphan rows if `CS1` is abandoned; live runtime untouched). `CS1` stages `AV_P1` in `2F-T03` (`artifact_type = 'template_pack'`, `artifact_key = 'ff-commercial-office@1.0.0'`, `logical_anchor_id = uuid-AP1` [fresh UUID not in `2F-T11`], `artifact_revision = 1`, `operation_type = 'create'`, `parent_artifact_version_id = NULL`, `lifecycle_status = 'draft'`, `payload_json` capturing `source_template_pack_id = uuid-P1`, `pack_code`, `pack_version = '1.0.0'`, `min_platform_version`, `manifest_sha256 = H1`, and exact item digests) alongside adopted Layer-2 draft artifacts carrying `template_pack_id = uuid-AP1`, `source_template_version = '1.0.0'`, and `override_mode`.
      - *Validation & Resolver Pre-Check:* `2F-T07` and the static resolver verify `uuid-AP1` does **not** exist in `2F-T11`, `(account_id = A, lower(pack_code), '1.0.0')` is unused, `uuid-P1` is a platform pack (`account_id IS NULL`) in `status IN ('published','deprecated')`, and `payload_json` matches `P_v1`'s frozen `manifest_sha256` and `2F-T12` items 1:1 (including active `2F-T01` schemas).
      - *Atomic Publish Transaction (`R1`, `FOR UPDATE` lock on `2F-T09`):* (1) Re-verify `uuid-AP1` absent & `P_v1` unchanged (zero TOCTOU); (2) at lowest `apply_order = 10`, insert `A_P1` into `2F-T11` (`id = uuid-AP1`, `account_id = A`, `source_template_pack_id = uuid-P1`, `pack_version = '1.0.0'`, `manifest_sha256 = H1`, transient `status = 'draft'`), clone exact `2F-T12` items (`account_id = A`, `template_pack_id = uuid-AP1`), and immediately update `A_P1.status = 'published'`, `published_at = now()` (permanently freezing `A_P1` and all its `2F-T12` rows); (3) at `apply_order >= 100`, materialize adopted Layer-2 live projections referencing `template_pack_id = uuid-AP1`; (4) transition `AV_P1` and staged `2F-T03` rows `'draft' → 'published'`, commit `R1` (`2F-T04`) + `2F-T05` (`AV_P1` with `inclusion_mode = 'changed'`, `apply_order = 10`) with exact `artifact_count` & `manifest_sha256` parity, activate `R1` on `2F-T09`, and append `2F-T10` (`release_published` + `template_pack_adopted`). Any failure rolls back everything atomically.
   2. **Scenario B — Upgrade (`A_P1` / `P_v1` → `A_P2` / `P_v2` in Release `R2`):** When FacilityFlow later publishes Platform Pack `P_v2` (`id = uuid-P2`, `pack_version = '2.0.0'`, `manifest_sha256 = H2`, `status = 'published'`), live configuration for Account `A` and immutable `A_P1` remain **100% unchanged**.
      - *Pre-Publish (Draft `CS2`, `change_category = 'template_upgrade'`, `base_release_id = R1`):* Three-way diff compares Old Base (`A_P1` frozen `2F-T12`), New Base (`P_v2` frozen `2F-T12`), and Current Account State (`R1`). `A_P2` is NOT inserted into `2F-T11`/`2F-T12` during draft. `CS2` stages `AV_P2` in `2F-T03`: `artifact_type = 'template_pack'`, `artifact_key = 'ff-commercial-office@2.0.0'`, `logical_anchor_id = uuid-AP2` (brand-new UUID not in `2F-T11`), `artifact_revision = 1`, `operation_type = 'create'`, `parent_artifact_version_id = NULL`, `lifecycle_status = 'draft'`, with `payload_json` pinning `source_template_pack_id = uuid-P2`, `manifest_sha256 = H2`, cloned item digests, and `supersedes_pack_snapshot_id = uuid-AP1`. Updated Layer-2 account artifacts stage as `'update'` (or `'create'`/`'archive'`) rows in `2F-T03` pointing to `template_pack_id = uuid-AP2`, `source_template_version = '2.0.0'`.
      - *Atomic Publish Transaction (`R2`, `FOR UPDATE` lock on `2F-T09`):* (1) Re-verify `CS2.base_release_id = R1 = 2F-T09.active_release_id` AND `supersedes_pack_snapshot_id = uuid-AP1` matches the exact currently active `'template_pack'` pin for `'ff-commercial-office'` in `R1` (blocking concurrent/stale upgrades); (2) at `apply_order = 10`, insert `A_P2` (`id = uuid-AP2`, `status = 'draft'`), clone exact `P_v2` items into `2F-T12`, and immediately freeze `A_P2.status = 'published'` (`A_P1` and its `2F-T12` rows are NEVER touched, archived, or mutated); (3) apply Layer-2 live projections (`apply_order >= 100`) referencing `template_pack_id = uuid-AP2`; (4) transition `AV_P2` `'draft' → 'published'` and prior `AV_P1` `'published' → 'superseded'`; (5) commit `R2` (`2F-T04`, `release_type = 'template_upgrade'`, `previous_release_id = R1`) + self-contained `2F-T05` containing **`AV_P2` (`inclusion_mode = 'changed'`) as the sole active pin** for `'ff-commercial-office'` and **`AV_P1` (`inclusion_mode = 'removed_in_release'`)** explicitly deactivating the old pin without mutating `A_P1` (subsequent unrelated releases `R3+` carry forward `AV_P2` only and omit `AV_P1`); (6) mark `R1.release_status = 'superseded'`, advance `2F-T09` to `R2`, and append `2F-T10` (`template_upgrade_applied`).
   3. **Scenario C — Forward-Recovery Rollback (`R2` → `R3` Restoring `R1` / `A_P1`):** Rollback restores exact prior immutable pack snapshot `A_P1` (`P_v1`, `H1`) without mutating, archiving, deleting, or rewriting `A_P1`, `A_P2`, their `2F-T12` items, `AV_P1`, or operational business records.
      - *Atomic Rollback Transaction (`R3`, `FOR UPDATE` lock on `2F-T09`):* (1) Verify `R1` belongs to Account `A`, `R1.id <> R2.id`, `A_P1` and `2F-T12` digests still verify, and operational-data safety checks pass; (2) create NO new `2F-T03` versions and perform ZERO writes to `2F-T11`/`2F-T12`; (3) insert monotonic `R3` (`2F-T04`, `release_type = 'rollback_forward'`, `previous_release_id = R2`, `rollback_of_release_id = R1`); (4) write complete `R3` manifest in `2F-T05` restoring exact historical `AV_P1` (`logical_anchor_id = uuid-AP1`, **`inclusion_mode = 'restored_by_rollback'`**, `apply_order = 10` — sole active pin for `'ff-commercial-office'`), recording `AV_P2` (`logical_anchor_id = uuid-AP2`, **`inclusion_mode = 'removed_in_release'`**), and restoring all `R1` Layer-2 versions (`restored_by_rollback` / `carried_forward`; `R2`-only artifacts as `removed_in_release`); (5) re-synchronize Layer-2 live projections to `R1` (restoring `template_pack_id = uuid-AP1`, `source_template_version = '1.0.0'`, zero operational data touched); (6) transition `R2.release_status = 'rolled_back'` and `AV_P2.lifecycle_status = 'rolled_back'` (leaving `R1.release_status = 'superseded'` and `AV_P1` immutable), advance `2F-T09` (`previous_active_release_id = R2`, `active_release_id = R3`, monotonic `config_etag`), and append `2F-T10` (`rollback_published` + `active_pointer_switched`).
   4. **Controlled Re-Pin After Rollback (Forward Re-Adoption of Existing `A_P2`):** If Account `A` later re-upgrades to `P_v2` after rolling back to `R1` (`R3`), `A_P2` (`uuid-AP2`, `2.0.0`) already exists as an immutable `'published'` row in `2F-T11` (`ux_ctp_account_code_ver` prevents duplicating `(A, 'ff-commercial-office', '2.0.0')`).
      - The new change set `CS4` stages `AV_P2_rev2` in `2F-T03` using reference-only **`operation_type = 'update'`** (`logical_anchor_id = uuid-AP2`, `parent_artifact_version_id = AV_P2.id`, `artifact_revision = 2`, exact frozen `A_P2` digest/payload parity, `supersedes_pack_snapshot_id = uuid-AP1`), validates immutable `A_P2` in place with zero writes to `2F-T11`/`2F-T12`, marks `AV_P1` `removed_in_release`, and activates `AV_P2_rev2` as `inclusion_mode = 'changed'` in `R4`.
   5. **Exact Historical Release Reconstruction:** Every `config_releases` row (`R1`, `R2`, `R3`, `R4`) retains an immutable `config_release_items` (`2F-T05`) manifest with exact `artifact_count` and `manifest_sha256` parity, containing at most ONE active `'template_pack'` pin per `lower(pack_code)` plus every Layer-2 artifact version active in that release.
      - Because every adopted `2F-T11` snapshot (`A_P1`, `A_P2`) and its cloned `2F-T12` items remain permanently immutable and unarchived, reconstructing `R1`, `R2`, or `R3` at any future point deterministically reproduces the exact inherited and overridden state with zero drift.
   6. **Deterministic Behavior of `override_mode` During Staged Upgrades:**
      - `inherit`: Stays pinned to `A_P1` (`v1.0`) in live production until a `template_upgrade` change set is staged; inside that draft change set, clean `inherit` items auto-update to `P_v2` with zero conflict, subject to validation, approval, and atomic publish.
      - `extend`: Preserves Layer-1 base elements while re-applying additive account deltas beneath `P_v2` inside the draft change set; any key/path collision halts auto-merge and opens the 3-way conflict resolver before validation can pass.
      - `override`: Never overwritten automatically; surfaces a structured 3-way diff (`A_P1` old base vs. `P_v2` new base vs. account override) for selective opt-in merge inside the draft change set.
      - `detached`: Severed from upstream template upgrades; skipped automatically by the upgrade scanner unless the admin explicitly re-attaches or imports.
2. **Signed `.ffconfig` Export/Import & Deployment Portability:** `config_transfer_jobs` (`2F-T13`) governs cryptographic signing, schema compatibility checks (`2F-T01`), and mandatory secret/PII exclusion scans (rejecting credentials, API tokens, webhook secrets, user emails, or operational business rows with `status = 'rejected_security'`).
   - All imports stage into draft `config_change_sets` (`2F-T02`) and pass full validation/approval before activation.
   - The logical schema and `.ffconfig` envelope are designed for identical portability across **Shared Cloud**, **Dedicated Cloud**, and **Customer On-Premise** deployments. *(Governance note: cross-deployment round-trip implementation testing has not been performed — this document is a Stage 2 logical database design specification only.)*

### 10.3 Granular Permissions & Separation of Duties (`ADR-NC-05`)
Package 2F Group G3 (`2F-T14`–`2F-T19`) paired with existing Package 2A (`2A-T04`, `2A-T05`, `2A-T06`, `2A-T09`, `2A-T10`, `2A-T36`) explicitly separates nine authorization dimensions:
1. **Module Access:** Account entitlement flags (`2A-T02`) + module-level permissions (`2A-T04`).
2. **Screen Access:** Route-level allow/deny (`screen_action_permissions` `2F-T18`, `action_key = 'view_screen'`).
3. **Action-Level Access:** Discrete API/command actions (`create`, `edit`, `archive`, `approve`, `export`, `bulk_update`, `publish_config`) via `2A-T04`, `2F-T15`, and `2F-T18` (`deny` always overrides `allow`).
4. **Field Visibility / Read-Only / Masking (FLS):** Server-enforced per-field `hidden`, `masked`, `read_only`, `editable` policies (`field_permission_policies` `2F-T17`) applied identically to API payloads, write guards, Dynamic Forms, and M13 exports.
   - Masking patterns are strictly bounded by `ck_fpp_mask_mode_pair` and `ck_fpp_mask_grammar` (`<= 48` chars; closed allowlist `redacted_full`, `last4`, `first2_last2`, `email_partial`, `phone_last4`, `currency_band`, `date_year_only` or static `literal:<label>`).
   - Arbitrary regular expressions, template interpolation, and user-supplied scripts are strictly prohibited; masks apply strictly server-side after RLS/PDP authorization and before serialization with fail-closed fallback to `redacted_full`.
5. **Record-Level Access:** Ownership, assignment, and future Stage 3 PostgreSQL RLS predicates on operational tables.
6. **Hierarchical Scope:** Portfolio, Site, Location Node, Organisation, and Team scoping on both `user_role_assignments` (`2A-T10`, amended with `portfolio_id` & `organisation_id`) and `user_permission_set_assignments` (`2F-T16`).
7. **Delegated Authority & Approval Limits:** Delegated membership provenance (`2F-T16.delegated_from_membership_id`) and multi-currency `approval_limit NUMERIC(22,6)` + `approval_limit_currency_code` (`2A-T10`, §11.1).
8. **Temporary Access:** Mandatory `effective_until` expiration windows when `is_temporary = true` (`2F-T16`).
9. **Cross-Account Collaboration:** Governed externally via `collaboration_grant_scopes` (`2A-T36`), strictly separate from internal account roles.

**Security Enforcement Boundary:** Every permission rule must be enforced authoritatively in the backend API and through future Stage 3 PostgreSQL RLS policies. Hiding a menu item, button, or form field in the React UI is strictly UX convenience and is **never** an authorization mechanism. *(Zero Stage 3 RLS policies are authored in this document.)*

### 10.4 Custom Entities & Governed Relationships (`ADR-NC-03`, `D-03`, `D-07` Option A)
- All 177 core CAFM/IWMS tables remain strongly typed relational tables.
- Custom fields (`2D-T56`, `2D-T57`) and custom entities (`2F-T25`–`2F-T27`) execute **zero runtime DDL** (dynamic physical schema modifications at runtime are strictly prohibited).
- Custom entities anchor strictly to an existing Module `M01`–`M14` (`parent_module_code`), never creating a 15th module.
- Searchability and reporting use typed B-tree indexes on `2D-T57` and `custom_entity_field_indexes` (`2F-T27`); optional projection table `O-2` is deferred under `D-03` Option A.
- `custom_entity_relationships` (`2F-T28`) strictly enforces **`D-07` Option A**: 9 declarative typed nullable composite `(account_id, id)` FKs (`custom_entity_records`, `sites`, `location_nodes`, `assets`, `work_orders`, `organisations`, `contracts`, `projects`, `inspections`) with `ON DELETE RESTRICT`, exact single-target XOR `CHECK`, and self-loop prevention. The optional polymorphic overflow branch is excluded.

### 10.5 Safe Typed AST Rules, Automations & Portable Queue Lease Fencing (`ADR-NC-04`, `ADR-NC-06`)
- **Zero Arbitrary Code:** All form visibility rules (`2F-T22`), metric formulas (`2C-T04`), field/action conditions (`2F-T15`, `2F-T17`, `2F-T18`), business rules (`2F-T29`), and automation filters (`2F-T30`) use a closed, strongly typed, loop-free JSON AST evaluated deterministically by a shared TypeScript `SafeExpressionEvaluator`. Users can never inject arbitrary JavaScript, `eval`, `Function(...)`, shell commands, or raw SQL.
- **Deterministic Execution, Attempt-Count Semantics, Wall-Clock Lease Fencing & Job-Envelope Protection (Stage 4 Implementation Requirement):** Automations enqueue into `execution_job_queue` (`2F-T34`) inside the originating database transaction (PostgreSQL Transactional Outbox) with unique `idempotency_key`, bounded `causation_depth` (`1..10`) to prevent cascading infinite loops, bounded `max_attempts` (maximum total worker execution attempts, not retries after attempt 1), exponential backoff, immutable step telemetry (`automation_run_events` `2F-T32`), and administrator-managed `automation_dead_letters` (`2F-T33`). Worker ownership, attempt limits, envelope immutability, and stale-worker protection rely on `2F-T34`'s strictly monotonic `version` CAS fencing token combined with `(account_id, id, status = 'claimed', locked_by)` and real wall-clock PostgreSQL `clock_timestamp()` (UTC `TIMESTAMPTZ`):
  - *Why `clock_timestamp()` for Leases Only:* PostgreSQL `now()` equals `transaction_timestamp()` (fixed at transaction start) and does not advance during long-running transactions; therefore all lease-live checks (`locked_until > clock_timestamp()`), expiry/reclaim checks (`locked_until <= clock_timestamp()`), and new lease deadlines (`clock_timestamp() + configured_lease_interval`) use `clock_timestamp()` evaluated at enforcement time, while normal audit defaults (`created_at`/`updated_at DEFAULT now()`) remain unchanged. `clock_timestamp()` complements—never replaces—atomic `FOR UPDATE SKIP LOCKED` row locking and CAS `(locked_by, version)` checks.
  - *Atomic Claim & Attempt-Count Consumption:* Both initial claims from `'pending'` or `'retrying'` (`next_run_at <= clock_timestamp()`) and expired-lease reclaims (`locked_until <= clock_timestamp()`) atomically consume exactly one attempt (`attempt_count = attempt_count + 1`) and advance `version = version + 1` when `attempt_count < max_attempts`; failure, timeout, and expiry handlers never double-count an attempt already consumed at claim. If `attempt_count >= max_attempts` on failure, timeout, or lease-expiry detection, the job transitions directly to terminal `'dead_lettered'` without granting another lease or exceeding `max_attempts` (e.g., for `max_attempts = 3`: initial claim = attempt 1; 1st lease expiry & reclaim = attempt 2; 2nd lease expiry & reclaim = attempt 3; 3rd/final lease expiry = `'dead_lettered'`, no 4th claim).
  - *Version-Checked CAS & Terminal Freeze:* Every heartbeat, completion, retry reschedule, or dead-letter write matches `(account_id, id, status = 'claimed', locked_by, version)` and `locked_until > clock_timestamp()`, rejecting stale/superseded workers even if a restarted pod reuses `locked_by`; terminal states (`completed`, `dead_lettered`, `cancelled`) remain frozen by Stage 4 trigger.
  - *Immutable Job Envelope, `max_attempts` Freeze & Typed `job_type` FK/Payload Validation:* Stage 4 trigger freezes `account_id`, `job_type`, `idempotency_key`, `payload_json`, `automation_run_id`, `config_transfer_job_id`, `causation_depth`, and `correlation_id` unconditionally after insert, freezes `max_attempts` once `attempt_count >= 1`, enforces `ck_ejq_job_type_fk_pair` (rejecting mismatched `automation_run_id`/`config_transfer_job_id` presence/absence per `job_type`), and requires strict typed per-`job_type` payload schema validation with fail-closed same-account/ID scope resolution (zero unvalidated arbitrary JSON).
  - *Qualified At-Least-Once External Delivery:* Internal job transitions are transactionally fenced, whereas external side effects (webhooks, email, SMS, external APIs) are **at-least-once** unless receiver-side idempotency is explicitly supported and verified (**`NOT VERIFIED`** for any external provider in this Stage 2 draft). Where supported, each distinct external side effect sends its own stable idempotency identity (never conflating multiple independent effects in one job under a single shared key) reused across retries/replays; where unsupported, duplicates remain possible and require reconciliation, deduplication where feasible, compensation, and `2F-T32` operational visibility rather than an exactly-once guarantee.
- **Deployment Portability:** Workers are standard Node.js/TypeScript processes dequeuing via PostgreSQL `SELECT ... FOR UPDATE SKIP LOCKED`, designed for behavioral parity across Shared Cloud, Dedicated Cloud, and Customer On-Premise with zero Supabase-Edge-only dependency *(subject to future cross-environment implementation validation)*.

### 10.6 Document & Notification Templates (`ADR-NC-04`)
- `document_templates` (`2F-T35`) and `notification_templates` (`2F-T36`) store versioned, locale-aware, logic-less Mustache-subset templates with explicit `variable_bindings_json` validated against `platform_entity_registry` (`2F-T20`) or `custom_entity_definitions` (`2F-T25`) and subject to FLS (`2F-T17`).
- Rendering runs in sandboxed workers (`execution_job_queue` `2F-T34`) with strict HTML sanitization, automatic escaping (no raw unescaped interpolation), blocked external network/SSRF fetches, bounded render timeouts/sizes, and immutable publication through `config_releases` (`2F-T04`).

---

## 11. Complete Traceable Existing Stage 2 Table Amendment Register

> **Transparency & Protection Rule:** Packages `2A`–`2D` remain locked and **unmodified**, and all six Stage 2 packages (`2A`–`2F`) remain separate documents. This approved register specifies every surgical delta required on existing Stage 2 tables, indexed in companion master register **Package 2E v1.4** (`Draft for Integrated Stage 2 Review — Not Formally Approved`, `§14.4`).  
> **Exact Approved Count:** **`19` Core Amendments (`D-08` Option A) + `1` Selected `D-06` Conditional Amendment (`2A-T09`) = `20` Distinct Existing Tables Affected** (plus **`4` Deferred Optional Existing-Table Amendments** kept strictly separate in §11.4).

### 11.1 Core Existing Stage 2 Table Amendments (`19` Distinct Tables — Ratified under `D-08` Option A)

| # | Existing Table & Verified ID | Current Stage 2 Baseline (`2A–2E v1.3`) | Exact Proposed Package 2F Amendment (Delta Only) | Preserved Invariants & Stage 4 Guard Notes |
|---:|---|---|---|---|
| 1 | `account_configurations` (`2A-T02`) | `Account-Scoped`, `Controlled Master`; lacks publishing approval policy & user dashboard personalisation governance toggle. | Add `config_approval_policy VARCHAR(24) NOT NULL DEFAULT 'dual_control_high_risk'` (`CHECK IN ('single_admin','dual_control_high_risk','dual_control_all')`) and `allow_user_dashboard_personalisation BOOLEAN NOT NULL DEFAULT true`. | Preserve all existing columns/keys (including `MC-03` currency columns added in `2E v1.3`); active release pointer stays in dedicated `2F-T09` to avoid hot-row contention. |
| 2 | `roles` (`2A-T05`) | `Account-Scoped` + `Hybrid`; `ux_roles_platform_template_key` / `ux_roles_account_role_key` omit revision; lacks template lineage & release provenance. | Add nullable template lineage columns: `source_template_id UUID NULL` (self Hybrid FK → `roles(id) ON DELETE RESTRICT`), `source_template_version VARCHAR(24) NULL`, `override_mode VARCHAR(16) NOT NULL DEFAULT 'override'` (`CHECK IN ('inherit','extend','override','detached')`), `template_pack_id UUID NULL` (Hybrid FK → `config_template_packs(id) ON DELETE RESTRICT`), `published_release_id UUID NULL` (composite FK → `config_releases(account_id, id) ON DELETE RESTRICT`). | Preserve `pk_roles (id)` as stable logical UUID anchor for `2A-T09`/`2A-T10`/`2D-T52`; stage Draft edits in `2F-T03`; add Stage 4 null-safe Hybrid Scope-Guard Triggers on `source_template_id` & `template_pack_id` + `CHECK (account_id IS NOT NULL OR published_release_id IS NULL)`. |
| 3 | `role_permissions` (`2A-T06`) | `Account-Scoped` + `Hybrid`; lacks template lineage & release provenance; live edits currently bypass staging. | Add `override_mode VARCHAR(16) NOT NULL DEFAULT 'override'` (`CHECK IN ('inherit','extend','override','detached')`), `template_pack_id UUID NULL` (Hybrid FK → `config_template_packs(id) ON DELETE RESTRICT`), `published_release_id UUID NULL` (composite FK → `config_releases(account_id, id) ON DELETE RESTRICT`). | Preserve existing `ux_role_permissions_template_pair` / `ux_role_permissions_account_pair` and parent-scope parity trigger with `roles` (`2A-T05`); stage Draft changes in `2F-T03`; add null-safe Hybrid guard on `template_pack_id`. |
| 4 | `user_role_assignments` (`2A-T10`) | `Account-Scoped`; has `site_id`, `location_node_id`, `team_id` (`2A-T24`); **locked `Package 2A` defines `approval_limit NUMERIC(18,2)` with no currency column and no `portfolio_id`/`organisation_id` FKs.** | **1. Hierarchical Scope FKs:** Add `portfolio_id UUID NULL` (composite FK → `property_portfolios(account_id, id) ON DELETE RESTRICT`, `2B-T02`) and `organisation_id UUID NULL` (composite FK → `organisations(account_id, id) ON DELETE RESTRICT`, `2A-T11`).<br>**2. Critical Financial Precision Upgrade (`MC-01` / `MC-02 Option A` / `MC-03`):** Upgrade `approval_limit` from `NUMERIC(18,2)` to **`NUMERIC(22,6)`** (preserving all 16 integer digits + 6 decimal places; **never `NUMERIC(20,6)`**); add `approval_limit_currency_code CHAR(3) NULL` (**zero hardcoded `'USD'` default**) with FK → `facilityflow.iso_currencies(currency_code) ON DELETE RESTRICT` (`2E-T01`), format `CHECK (approval_limit_currency_code IS NULL OR approval_limit_currency_code ~ '^[A-Z]{3}$')`, and `CHECK (approval_limit IS NULL OR approval_limit_currency_code IS NOT NULL)`. | Preserve `account_id NOT NULL`, `uq_user_role_assignments_account_id_id`, `approval_limit >= 0`, and all existing relationships (`account_membership_id`, `role_id` + Hybrid guard, `site_id`, `location_node_id`, `team_id`, `approved_by_membership_id`). |
| 5 | `dashboard_profiles` (`2C-T02`) | `Account-Scoped` + `Hybrid`; has `revision` column, but `ux_dashboard_profiles_platform_code` / `ux_dashboard_profiles_account_code` omit `revision`; lacks template lineage & release binding. | Add template lineage (`source_template_id` self Hybrid FK, `source_template_version`, `override_mode`, `template_pack_id` → `2F-T11`) and `published_release_id` → `config_releases(account_id, id)`. | Keep `dashboard_profiles.id` stable for `dashboard_widgets` (`2C-T03`) FKs; resolve Draft + Active coexistence via `config_artifact_versions` (`2F-T03`) under `D-02` Option A; add Stage 4 null-safe Hybrid guards on `source_template_id` & `template_pack_id`. |
| 6 | `metric_definitions` (`2C-T04`) | `Account-Scoped` + `Hybrid`; **already revision-aware** (`ux_metric_defs_platform_code_rev` & `ux_metric_defs_account_code_rev` include `definition_revision`); lacks safe AST formula column, template lineage & release binding. | Add `formula_ast_json JSONB NULL` (safe typed AST per `ADR-NC-04`), template lineage (`source_template_id`, `source_template_version`, `override_mode`, `template_pack_id` → `2F-T11`), and `published_release_id` → `config_releases(account_id, id)`. | **Explicitly preserve `ux_metric_defs_platform_code_rev` and `ux_metric_defs_account_code_rev` unmodified.** Add Stage 4 null-safe Hybrid guards on `source_template_id` & `template_pack_id`. |
| 7 | `saved_views` (`2C-T06`) | `Account-Scoped`; `entity_type` checks core types only; `ux_saved_views_role_default` allows 1 unarchived role default per `(account_id, default_for_role_id, page_key, entity_type)` without draft staging. | Add `custom_entity_definition_id UUID NULL` (single-column Hybrid FK → `custom_entity_definitions(id) ON DELETE RESTRICT`) and `published_release_id UUID NULL` (composite FK → `config_releases(account_id, id) ON DELETE RESTRICT`, populated for Layer-2 governed role-default views). | Preserve Layer-3 personal views direct-save UX and `ux_saved_views_role_default`; stage Layer-2 governed role-default view changes in `2F-T03`; add Stage 4 Hybrid Scope-Guard Trigger on `custom_entity_definition_id` (`target.account_id IS NULL OR target.account_id = NEW.account_id`). |
| 8 | `report_definitions` (`2D-T42`) | `Account-Scoped` + `Hybrid`; `ux_report_definitions_platform_code` / `ux_report_definitions_account_code` lack business revision; lacks template lineage, semantic dataset binding, & FLS export enforcement metadata. | Add `custom_entity_definition_id UUID NULL` (Hybrid FK → `2F-T25`), `enforce_fls_on_export BOOLEAN NOT NULL DEFAULT true`, template lineage (`source_template_id`, `source_template_version`, `override_mode`, `template_pack_id` → `2F-T11`), and `published_release_id` → `config_releases(account_id, id)`. | Preserve `report_definitions.id` as stable anchor for `2D-T43`/`2D-T44` FKs; stage Draft edits in `2F-T03`; add Stage 4 null-safe Hybrid guards on `custom_entity_definition_id`, `source_template_id`, and `template_pack_id`. |
| 9 | `workflow_definitions` (`2D-T48`) | `Account-Scoped` + `Hybrid`; **already revision-aware** (`ux_workflow_definitions_platform_rev` & `ux_workflow_definitions_account_rev` include `workflow_revision`) + published-revision immutability trigger. | Add `in_flight_policy VARCHAR(24) NOT NULL DEFAULT 'drain_existing'` (`CHECK IN ('drain_existing','migrate_mapped','suspend_manual')`), template lineage (`source_template_id`, `source_template_version`, `override_mode`, `template_pack_id` → `2F-T11`), and `published_release_id` → `config_releases(account_id, id)`. | **Explicitly preserve `ux_workflow_definitions_platform_rev`, `ux_workflow_definitions_account_rev`, and published-revision immutability trigger completely unmodified.** Add Stage 4 null-safe Hybrid guards on `source_template_id` & `template_pack_id`. |
| 10 | `workflow_runs` (`2D-T49`) | `Account-Scoped`; pins `workflow_revision`, but lacks `config_release_id` for unified release provenance audit. | Add `config_release_id UUID NULL` (composite FK → `config_releases(account_id, id) ON DELETE RESTRICT`), pinned at workflow run instantiation. | Preserve `account_id NOT NULL`, existing `workflow_definition_id` Hybrid guard, and `workflow_revision` pinning; Stage 4 immutability protects `config_release_id` after run creation. |
| 11 | `approval_policies` (`2D-T51`) | `Account-Scoped` (`account_id NOT NULL`); **already revision-aware** via `ux_approval_policies_account_code_rev` (including `policy_revision`); cannot store platform-seeded approval templates. | **Promote to `Account-Scoped` + `Hybrid` Variant (`D-08` Option A):** Change `account_id` to `UUID NULL`; replace single index with revision-aware split indexes `ux_approval_policies_platform_code_rev` on `(lower(policy_code), policy_revision) WHERE account_id IS NULL AND archived_at IS NULL` and `ux_approval_policies_account_code_rev` on `(account_id, lower(policy_code), policy_revision) WHERE account_id IS NOT NULL AND archived_at IS NULL`; add template lineage (`source_template_id`, `source_template_version`, `override_mode`, `template_pack_id` → `2F-T11`) and `published_release_id` → `config_releases(account_id, id)`. | Preserve `pk_approval_policies (id)`, all existing account rows, and **`policy_revision` multi-revision coexistence**; add Stage 4 platform-row immutability, `BEFORE UPDATE OF account_id` immutability, and null-safe Hybrid guards on `source_template_id` & `template_pack_id`. Triggers inbound FK conversions on `2C-T10`, `2C-T31`, `2D-T13`, `2D-T52`, `2D-T53` (§11.3). |
| 12 | `approval_steps` (`2D-T52`) | `Account-Scoped` (`account_id NOT NULL`) with composite FK `(account_id, approval_policy_id)` → `2D-T51`; outbound Hybrid guards on `workflow_definition_id` (`2D-T48`) & `approver_role_id` (`2A-T05`) assume `account_id NOT NULL`; lacks SLA escalation routing columns. | **1. Promote to `Account-Scoped` + `Hybrid` Variant (`D-08` Option A):** Make `account_id UUID NULL`; convert `approval_policy_id` to single-column FK → `approval_policies(id) ON DELETE RESTRICT` (Inbound FK Conversion #7); split `step_code` & `sequence_no` unique indexes into platform (`WHERE account_id IS NULL AND archived_at IS NULL`) vs. account (`WHERE account_id IS NOT NULL AND archived_at IS NULL`) partial indexes.<br>**2. Platform Approver Guard:** Add `CHECK (account_id IS NOT NULL OR (approver_membership_id IS NULL AND approver_team_id IS NULL))`.<br>**3. SLA Escalation Columns:** Add `escalate_to_role_id UUID NULL` (Hybrid FK → `roles(id) ON DELETE RESTRICT`, `2A-T05`), `notification_template_id UUID NULL` (Hybrid FK → `notification_templates(id) ON DELETE RESTRICT`, `2F-T36`), `escalation_action VARCHAR(32) NULL` (`CHECK IN ('notify_only','reassign_role','auto_escalate_next_step','auto_reject')`), and `CHECK (escalation_action <> 'reassign_role' OR escalate_to_role_id IS NOT NULL)`. | **Preserve existing Package 2D `CHECK (approver_role_id IS NOT NULL OR approver_membership_id IS NOT NULL OR approver_team_id IS NOT NULL)` verbatim.** Stage 4 triggers: (a) **Parent-Scope Parity** `NEW.account_id IS NOT DISTINCT FROM parent.account_id` on `approval_policy_id`, (b) **2 upgraded null-safe outbound guards** (`workflow_definition_id`, `approver_role_id`) + **2 new null-safe escalation guards** (`escalate_to_role_id`, `notification_template_id`) all enforcing `target.account_id IS NULL OR target.account_id IS NOT DISTINCT FROM NEW.account_id`, (c) platform-row & `account_id` immutability. Triggers inbound FK conversions on `2C-T35` & `2D-T53` (§11.3). |
| 13 | `custom_field_definitions` (`2D-T56`) | `Account-Scoped` (`account_id NOT NULL`); `ux_custom_field_definitions_key` omits revision; only 7 `data_type` values; cannot hold platform-seeded fields. | **Promote to `Account-Scoped` + `Hybrid` Variant (`D-08` Option A):** Make `account_id UUID NULL`; split partial unique indexes into `ux_custom_field_definitions_platform_key` on `(entity_type, lower(field_key)) WHERE account_id IS NULL AND archived_at IS NULL` and `ux_custom_field_definitions_account_key` on `(account_id, entity_type, lower(field_key)) WHERE account_id IS NOT NULL AND archived_at IS NULL`; expand `data_type` `CHECK` to add `'datetime','currency','email','url','phone','file_document','entity_reference','user_reference','location_reference','calculated'`; add `calculated_ast_json JSONB NULL`, `searchable_flag BOOLEAN NOT NULL DEFAULT false`, `reportable_flag BOOLEAN NOT NULL DEFAULT false`, template lineage (`source_template_id`, `source_template_version`, `override_mode`, `template_pack_id` → `2F-T11`), and `published_release_id` → `config_releases(account_id, id)`. | **Preserve `pk_custom_field_definitions (id)` as the stable logical field anchor** across revisions; stage Draft edits in `2F-T03`; Stage 4 trigger locks `data_type` once `custom_field_values` (`2D-T57`) rows exist + enforces platform-row immutability, `account_id` immutability, and null-safe Hybrid guards on `source_template_id` & `template_pack_id`. Triggers inbound FK conversion #8 on `2D-T57` (§11.3). |
| 14 | `custom_field_values` (`2D-T57`) | `Account-Scoped`; holds composite FK `(account_id, custom_field_definition_id)` → `2D-T56(account_id, id)`; lacks `timestamptz`, `uuid`, & `currency_code` value columns and selective B-tree search indexes. | **1. Hybrid FK Conversion #8 (`D-08` Option A):** Convert `custom_field_definition_id` to single-column FK → `custom_field_definitions(id) ON DELETE RESTRICT`.<br>**2. Typed Value & Index Upgrade (`D-03` Option A):** Add `value_timestamptz TIMESTAMPTZ NULL`, `value_uuid UUID NULL`, `value_currency_code CHAR(3) NULL` (FK → `facilityflow.iso_currencies(currency_code) ON DELETE RESTRICT`, `2E-T01`, zero `'USD'` default, `^[A-Z]{3}$` format `CHECK`), and selective partial B-tree search indexes on `(account_id, custom_field_definition_id, <typed_value>) WHERE archived_at IS NULL`. | Preserve `account_id NOT NULL`, `uq_custom_field_values_account_id_id`, `ux_custom_field_values_active`, and existing `entity_type`/`data_type` validation triggers; add mandatory Stage 4 Hybrid Scope-Guard Trigger (`target.account_id IS NULL OR target.account_id = NEW.account_id`). **`O-2` projection table remains deferred.** |
| 15 | `reservations` (`2C-T10`) *(Hybrid FK Cascade)* | `Account-Scoped`; Package 2E Forward FK #27 defines composite `(account_id, approval_policy_id)` → `approval_policies(account_id, id)`. | **Hybrid FK Conversion #1 (`D-08` Option A):** Convert `approval_policy_id` (`NULL`) to single-column FK → `approval_policies(id) ON DELETE RESTRICT`. | Preserve `account_id NOT NULL` and all other `2C-T10` constraints; add mandatory Stage 4 Hybrid Scope-Guard Trigger (`target.account_id IS NULL OR target.account_id = NEW.account_id`). |
| 16 | `service_catalogue_items` (`2C-T31`) *(Hybrid FK Cascade)* | `Account-Scoped`; Package 2E Forward FK #37 defines composite `(account_id, approval_policy_id)` → `approval_policies(account_id, id)`. | **Hybrid FK Conversion #2 (`D-08` Option A):** Convert `approval_policy_id` (`NULL`) to single-column FK → `approval_policies(id) ON DELETE RESTRICT`. | Preserve `account_id NOT NULL` and all other `2C-T31` constraints; add mandatory Stage 4 Hybrid Scope-Guard Trigger (`target.account_id IS NULL OR target.account_id = NEW.account_id`). |
| 17 | `service_request_approvals` (`2C-T35`) *(Hybrid FK Cascade)* | `Account-Scoped`; Package 2E Forward FK #38 defines composite `(account_id, approval_step_id)` → `approval_steps(account_id, id)`. | **Hybrid FK Conversion #3 (`D-08` Option A):** Convert `approval_step_id` (`NULL`) to single-column FK → `approval_steps(id) ON DELETE RESTRICT`. | Preserve `account_id NOT NULL` and all other `2C-T35` constraints; add mandatory Stage 4 Hybrid Scope-Guard Trigger (`target.account_id IS NULL OR target.account_id = NEW.account_id`). |
| 18 | `purchase_requisitions` (`2D-T13`) *(Hybrid FK Cascade)* | `Account-Scoped`; defines composite `(account_id, approval_policy_id)` → `approval_policies(account_id, id)`. | **Hybrid FK Conversion #4 (`D-08` Option A):** Convert `approval_policy_id` (`NULL`) to single-column FK → `approval_policies(id) ON DELETE RESTRICT`. | Preserve `account_id NOT NULL` and all other `2D-T13` constraints; add mandatory Stage 4 Hybrid Scope-Guard Trigger (`target.account_id IS NULL OR target.account_id = NEW.account_id`). |
| 19 | `approval_decisions` (`2D-T53`) *(Hybrid FK Cascade)* | `Account-Scoped` (`Append-Only Ledger`); defines two composite FKs: `(account_id, approval_policy_id)` → `2D-T51` AND `(account_id, approval_step_id)` → `2D-T52`. | **Hybrid FK Conversions #5 & #6 (`D-08` Option A):** Convert **both** `approval_policy_id` (`NOT NULL`) → `approval_policies(id) ON DELETE RESTRICT` AND `approval_step_id` (`NOT NULL`) → `approval_steps(id) ON DELETE RESTRICT`. | Preserve `account_id NOT NULL`, existing Stage 4 same-policy integrity trigger (`approval_steps.approval_policy_id = NEW.approval_policy_id`), and append-only `BEFORE UPDATE OR DELETE` immutability trigger; add mandatory Stage 4 Hybrid Scope-Guard Triggers (`target.account_id IS NULL OR target.account_id = NEW.account_id`) on both FKs. |

### 11.2 Selected Conditional Existing-Table Amendment (`1` Additional Table — Ratified under `D-06` Option A)

**Transparent Combined Amendment Count:** **`19` Core Amendments + `1` Selected `D-06` Conditional Amendment = `20` Distinct Existing Tables Affected.**

| # | Existing Table & Verified ID | Ratified Decision | Exact Proposed Package 2F Amendment | Preserved Invariants |
|---:|---|---|---|---|
| 20 | `account_memberships` (`2A-T09`) | **`D-06` Option A Selected (`2026-12-09`)** | Add `preferences_json JSONB NOT NULL DEFAULT '{}'::jsonb` storing account-scoped personal appearance, sidebar density, table page-size, and theme preferences migrating off browser `localStorage`. | Preserve `account_id NOT NULL`, `uq_account_memberships_account_id_id`, and all existing identity/membership constraints. Do **not** create `user_preferences` (`O-3`). |

### 11.3 Consolidated Eight-Inbound-FK Conversion Matrix & `2D-T52` Three-Category Guard Reconciliation

| Conv # | Referencing Table (ID) | FK Column | Target Hybrid Parent | Stage 4 Scope-Guard Predicate | Category |
|---:|---|---|---|---|---|
| 1 | `reservations` (`2C-T10`) | `approval_policy_id` | `approval_policies` (`2D-T51`) | `target.account_id IS NULL OR target.account_id = NEW.account_id` | Cat. 1 — Inbound Conversion |
| 2 | `service_catalogue_items` (`2C-T31`) | `approval_policy_id` | `approval_policies` (`2D-T51`) | `target.account_id IS NULL OR target.account_id = NEW.account_id` | Cat. 1 — Inbound Conversion |
| 3 | `service_request_approvals` (`2C-T35`) | `approval_step_id` | `approval_steps` (`2D-T52`) | `target.account_id IS NULL OR target.account_id = NEW.account_id` | Cat. 1 — Inbound Conversion |
| 4 | `purchase_requisitions` (`2D-T13`) | `approval_policy_id` | `approval_policies` (`2D-T51`) | `target.account_id IS NULL OR target.account_id = NEW.account_id` | Cat. 1 — Inbound Conversion |
| 5 | `approval_decisions` (`2D-T53`) | `approval_policy_id` | `approval_policies` (`2D-T51`) | `target.account_id IS NULL OR target.account_id = NEW.account_id` | Cat. 1 — Inbound Conversion |
| 6 | `approval_decisions` (`2D-T53`) | `approval_step_id` | `approval_steps` (`2D-T52`) | `target.account_id IS NULL OR target.account_id = NEW.account_id` *(+ `step.approval_policy_id = NEW.approval_policy_id`)* | Cat. 1 — Inbound Conversion |
| 7 | `approval_steps` (`2D-T52`) | `approval_policy_id` | `approval_policies` (`2D-T51`) | **Parent-Scope Parity:** `NEW.account_id IS NOT DISTINCT FROM parent.account_id` | Cat. 1 — Inbound Conversion |
| 8 | `custom_field_values` (`2D-T57`) | `custom_field_definition_id` | `custom_field_definitions` (`2D-T56`) | `target.account_id IS NULL OR target.account_id = NEW.account_id` | Cat. 1 — Inbound Conversion |
| *—* | `approval_steps` (`2D-T52`) | `workflow_definition_id` *(existing)* | `workflow_definitions` (`2D-T48`) | **Null-Safe Fail-Closed:** `target.account_id IS NULL OR target.account_id IS NOT DISTINCT FROM NEW.account_id` | Cat. 2 — Existing Outbound Guard Upgrade |
| *—* | `approval_steps` (`2D-T52`) | `approver_role_id` *(existing)* | `roles` (`2A-T05`) | **Null-Safe Fail-Closed:** `target.account_id IS NULL OR target.account_id IS NOT DISTINCT FROM NEW.account_id` | Cat. 2 — Existing Outbound Guard Upgrade |
| *—* | `approval_steps` (`2D-T52`) | `escalate_to_role_id` *(new)* | `roles` (`2A-T05`) | **Null-Safe Fail-Closed:** `target.account_id IS NULL OR target.account_id IS NOT DISTINCT FROM NEW.account_id` | Cat. 3 — New Escalation Guard |
| *—* | `approval_steps` (`2D-T52`) | `notification_template_id` *(new)* | `notification_templates` (`2F-T36`) | **Null-Safe Fail-Closed:** `target.account_id IS NULL OR target.account_id IS NOT DISTINCT FROM NEW.account_id` | Cat. 3 — New Escalation Guard |

### 11.4 Deferred Optional Existing-Table Amendments (`4` Tables — Explicitly Excluded from Package 2F Baseline)

None of the following four optional amendments carry a mandatory dependency in the approved 36-table baseline; all four remain deferred outside the 20 selected existing-table amendments:

| # | Existing Table (ID) | Disposition | Deferred Scope |
|---:|---|---|---|
| 1 | `collaboration_grant_scopes` (`2A-T36`) | **Deferred (Excluded)** | Optional `custom_entity_definition_id` XOR branch & `field_mask_profile_id` for external partner custom-entity scoping. |
| 2 | `property_location_lookups` (`2B-T01`) | **Deferred (Excluded)** | Optional lookup template lineage columns (`source_template_id`, `override_mode`). |
| 3 | `operational_core_lookups` (`2C-T01`) | **Deferred (Excluded)** | Optional lookup template lineage columns (`source_template_id`, `override_mode`). |
| 4 | `enterprise_module_lookups` (`2D-T01`) | **Deferred (Excluded)** | Optional lookup template lineage columns (`source_template_id`, `override_mode`). |

---

## 12. Cross-Package Dependency Graph, Creation Ordering & Formal Gate Notice

### 12.1 Two-Phase Acyclic Creation Ordering (Future Stage 4 Blueprint — Zero Physical DDL Here)

Consistent with Package 2E's `DAG-01` two-phase foreign-key deployment pattern (`Phase 1`: base tables + intra-package acyclic FKs; `Phase 2`: deferred cross-package or mutual-reference FKs + Stage 4 triggers), Package 2F installs cleanly after Packages `2A`–`2E` (`177` tables) with zero circular creation deadlocks:

1. **Tier 0 — Platform-Global Registries (No Account FKs):** `2F-T01` (`config_schema_compatibility`), `2F-T20` (`platform_entity_registry`), `2F-T21` (`platform_widget_registry`).
2. **Tier 1 — G1 Core Release Plane & G2 Template Packs (Base Tables):**
   - G1 Release Plane: `2F-T02` (`config_change_sets`, without `fk_ccs_base_release` yet), `2F-T03` (`config_artifact_versions`, including self-referencing composite `fk_cav_parent_ver` referencing `uq_cav_account_id_type_anchor`), `2F-T04` (`config_releases`), `2F-T05` (`config_release_items`), `2F-T06` (`config_dependencies`), `2F-T07` (`config_validation_runs`), `2F-T08` (`config_approvals`), `2F-T09` (`account_active_config_releases`), `2F-T10` (`config_release_events`).
   - G2 Template Packs & Transfer: `2F-T11` (`config_template_packs`), `2F-T12` (`config_template_pack_items`), `2F-T13` (`config_transfer_jobs`).
3. **Tier 2 — G3 Permission Sets, G5 Custom Entities & G7 Templates (Referenced by Layouts, FLS, and `2D-T52`):**
   - G3 & G7: `2F-T14` (`permission_sets`), `2F-T15` (`permission_set_grants`), `2F-T16` (`user_permission_set_assignments`), `2F-T19` (`sod_conflict_rules`), `2F-T35` (`document_templates`), `2F-T36` (`notification_templates`).
   - G5 Custom Entities: `2F-T25` (`custom_entity_definitions`), `2F-T26` (`custom_entity_records`), `2F-T27` (`custom_entity_field_indexes`), `2F-T28` (`custom_entity_relationships`).
4. **Tier 3 — G3 Field/Screen Policies, G4 Forms/Layouts/Nav & G6 Rules/Automations/Queue:**
   - G3 Policies & G4 UI Metadata: `2F-T17` (`field_permission_policies`), `2F-T18` (`screen_action_permissions`), `2F-T22` (`form_definitions`), `2F-T23` (`page_layout_definitions`), `2F-T24` (`navigation_config_overrides`).
   - G6 Rules, Automations & Queue: `2F-T29` (`business_rule_definitions`), `2F-T30` (`automation_definitions`), `2F-T31` (`automation_runs`), `2F-T32` (`automation_run_events`), `2F-T34` (`execution_job_queue`), `2F-T33` (`automation_dead_letters`).
5. **Phase 2 — Deferred Mutual & Cross-Package FKs + Existing-Table Delta Reconciliation:**
   - Attach `fk_ccs_base_release` on `2F-T02` → `2F-T04(account_id, id)`.
   - Apply the 20 existing-table amendments (§11.1–§11.2), including cross-package FKs from `2D-T49.config_release_id` → `2F-T04`, `2D-T52.notification_template_id` → `2F-T36`, `2C-T06`/`2D-T42.custom_entity_definition_id` → `2F-T25`, template-pack FKs → `2F-T11`, and the 8 inbound Hybrid FK conversions (§11.3).
   - Register all Stage 4 Hybrid Scope-Guard, Parent-Scope Parity, Platform-Row Immutability, `account_id` Immutability, Static Anchor & Lineage Resolver, Staged Adoption-Snapshot Freeze, Release Manifest Atomicity, Queue Envelope/Lease, Terminal-State Freeze, and Append-Only Immutability triggers during Stage 4.

### 12.2 Formal Gate Status

- **Current Status:** **APPROVED — Stage 2 Logical Database Design Addendum (Project-owner approval recorded 2026-12-09).** *(Logical design specification only — zero SQL/DDL, triggers, RLS, or runtime implementation.)*
- **Companion Package 2E v1.4 Status:** **Draft for Integrated Stage 2 Review — Not Formally Approved.**
- **Stage 2 Status:** **Open.** Packages `2A`–`2D` remain locked and unmodified; Packages `2A`–`2F` remain six separate documents.
- **Next & Future Gated Activities (Not Started):** Independent integrated technical review & formal approval of **Package 2E v1.4** (`213`-table integrated design register) → Explicit formal user approval to close **Stage 2** → Stage 3 PostgreSQL RLS Matrix → Stage 4 Physical SQL/DDL & Trigger Migration Scripts.

---

## 13. Independent 19-Point Cross-Package Quality Audit Register (`v1.7` Direct-Source Re-Verified)

Re-executed independently on `2026-12-09` (**Stage 21 Template-Pack Anchor & Publication Semantics Reconciliation**) directly against the locked, read-only workspace source files for **Packages 2A–2D** (`37 / 20 / 54 / 65` tables) and **Package 2E v1.3** (`+1` table `2E-T01` `iso_currencies` = `177` consolidated tables), together with **`docs/architecture/FacilityFlow_No_Code_Architecture_and_Gap_Assessment.md` (`v2.0`)**.

### 13.1 Stage 13–21 Findings, Governance Status Separation & Corrections Applied

**Stage 13 (`v1.0`) – Stage 20 (`v1.6`) Prior Corrections Retained:**
- Stage 13–19: retained verbatim across `ADR-NC-05`–`08`/`D-04`/`D-05` alignment, `37/20/54/65 + 1 = 177` upstream inventory reconciliation (Check #19), 4-layer lifecycle boundary matrix (`§10.1`), `2F-T17.mask_pattern` bounded allowlist/grammar, `2F-T34` CAS `version` / `clock_timestamp()` / reclaim `attempt_count` / `'pending'`-or-`'retrying'` state-label & qualified at-least-once semantics, and Markdown table/list QA.
- Stage 20 (`v1.6`): removed invalid `2F-T03.operation_type` default (`'upsert'`, confirming `0` default-vs-CHECK conflicts across 36 tables), added `2F-T01` `uq_csc_id_artifact_type` + typed composite FKs on `2F-T03`/`T12`, added the 24-entry `logical_anchor_id` allowlist (`§10.1(D)`), tightened `2F-T04`/`T05`/`T06` & `2F-T34` (`ck_ejq_job_type_fk_pair`, post-insert envelope & `max_attempts` freeze, typed payloads), and formatted all `>= 480`-char ordered-list items across all three files.

**Stage 21 (`v1.6` → `v1.7` Template-Pack Anchor & Publication Semantics Reconciliation — Separated by Governance Evidence Category):**
- **Logical Reconciliation Applied (`v1.7` — Zero New Tables, Zero New Columns):**
  1. **Unified Per-Snapshot Anchor & Staged Transactional Materialization (`§10.1(D)`, `§10.2`, `2F-T04`/`T05`/`T11`/`T12`):** Defined `2F-T03.logical_anchor_id = 2F-T11.id` and `artifact_key = lower(pack_code) || '@' || pack_version` for `artifact_type = 'template_pack'`.
     - Account Adoption Snapshots (`A_P1`, `A_P2`) are staged purely in `2F-T03.payload_json` during Draft/Validation/Preview/Approval and materialized (`status = 'draft'` → cloned `2F-T12` items → frozen `status = 'published'`) at `apply_order = 10` inside the single serialized release publish transaction before Layer-2 projections (`apply_order >= 100`).
  2. **End-to-End First-Adoption, Upgrade, Rollback & Re-Pin Semantics (`§10.2`):** Traced all four account template-pack lifecycle transitions end-to-end without mutating published snapshots:
     - **Scenario A (First Adoption `P_v1 → A_P1` in `R1`):** `operation_type = 'create'` on `uuid-AP1`; **Scenario B (Upgrade `A_P1 → A_P2` in `R2`):** `operation_type = 'create'` on new `uuid-AP2` with `AV_P1` recorded `removed_in_release` in `R2`'s `2F-T05` (`A_P1` stays `'published'` and immutable in `2F-T11`/`2F-T12`).
     - **Scenario C (Rollback `R2 → R3`):** `rollback_forward` (`previous_release_id = R2`, `rollback_of_release_id = R1`) restores `AV_P1` via `restored_by_rollback` with zero mutation to `A_P1`/`A_P2` or operational data; **Controlled Re-Pin:** reference-only `operation_type = 'update'` re-activates an already-materialized immutable snapshot after rollback.
  3. **Explicit `2F-T03` Lineage Constraints & Concurrent-Draft Rebase Rules (`2F-T03`, `§10.1(D)`):** Added `uq_cav_account_id_type_anchor`, upgraded `fk_cav_parent_ver` to 4-column composite FK `(account_id, parent_artifact_version_id, artifact_type, logical_anchor_id)` (PostgreSQL `MATCH SIMPLE`), added `ck_cav_operation_lineage`, and refined `ux_cav_anchor_rev` to `WHERE lifecycle_status IN ('published','superseded','rolled_back')`.
     - Documented exact monotonic successor rules (linear `parent + 1` and post-rollback `MAX(immutable rev) + 1`), forward-only `lifecycle_status`, and serialized publish rebase rejection for stale concurrent drafts.
  4. **Cross-Document Synchronization:** Removed phantom `restored_from_release_id` in `Assessment §7.3 Stage 9` (aligning with `2F-T04` `previous_release_id` & `rollback_of_release_id`), synchronized `Assessment §8.2` (`v2.0`) & `Working File §5.22` (`v2.0`), and confirmed acyclic Tier 1 creation order (`§12.1`) and unchanged `36 / 20 / 177` counts.
- **Stage 4 Requirements Not Physically Tested:** All Stage 4 triggers (including `2F-T03` static 24-type anchor & lineage resolver, concurrent-draft serialized rebase check, staged `2F-T11`/`2F-T12` publish/freeze order, single-active-pack-pin-per-`pack_code` manifest guard, Hybrid Scope-Guards, `2F-T34` CAS/envelope guards, and append-only triggers), `ck_cav_operation_lineage` & `fk_cav_parent_ver` physical execution, and Stage 3 PostgreSQL RLS policies remain **logical specifications only** and have **not** been executed against PostgreSQL.
- **Not Verified:** Physical PostgreSQL DDL/trigger/constraint execution, concurrency/lock-contention testing, Stage 3 RLS enforcement, external provider idempotency, cross-deployment `.ffconfig` round-trips, and remote GitHub Raw parity (manual upload & independent byte comparison required) remain **`NOT VERIFIED`**.

### 13.2 Complete 19-Point Cross-Package Audit Register (`v1.7` Direct-Source Revalidated)

| # | Check Performed | Result | Exact Local Source File, Table ID & Line Evidence Verified | Correction Required |
|---:|---|---|---|---|
| 1 | All 36 core tables (`2F-T01`–`2F-T36`) present once and only once | **PASS** *(Verified Logical Design)* | `Package_2F` `§§3–9` (`2F-T01`–`2F-T36`) & `§2.3`: exact `36` unique blueprints, `0` duplicates, `0` omissions, `0` added in Stages 17–21. | None |
| 2 | Domain group totals G1–G7 match exact ratified breakdown | **PASS** *(Verified Logical Design)* | `Package_2F §2.1` vs. `§§3–9`: `G1=10`, `G2=3`, `G3=6`, `G4=5`, `G5=4`, `G6=6`, `G7=2` (`Total = 36`). | None |
| 3 | Scope totals match `2E §3.1` 5 scope classes & `Assessment v2.0` | **PASS** *(Verified Logical Design)* | `2E v1.3 §3.1` (`L411–425`) vs. `2F §2.2` & `Assessment v2.0 §9.3`: `3` Global (`T01/20/21`), `33` Account-Scoped (`12` Hybrid, `19` Pure, `2` Append-Only `T10/32`) = `36`. | None |
| 4 | All new FKs, defaults & `T03` lineage keys verified (`2A–2E`/`2F`) | **PASS** *(Confirmed + Fixed v1.7)* | All FK targets resolve to `2E v1.3` (`177`) + `2F` (`36`); `0` default-vs-CHECK conflicts; typed `(schema_compatibility_id, artifact_type)` FK on `T03`/`T12`; 4-col `fk_cav_parent_ver` + `ck_cav_operation_lineage` on `T03`. | Strengthened `v1.6`–`v1.7` (`T01`/`T03`/`T12`) |
| 5 | Account-scoped FKs, 24-type anchor map & manifest integrity | **PASS** *(Verified + Stage 4 Req.)* | All pure Account-Scoped FKs use `(account_id, id) ON DELETE RESTRICT`; `§10.1(D)` & `§10.2` reconcile `template_pack` staged snapshots (`A_P1`/`A_P2`), single active pin per `pack_code`, and `T04`/`T05` atomicity. | Reconciled `v1.7` (`T03`–`T05`, `T11`–`T12`) |
| 6 | Every Hybrid FK has Stage 4 Scope-Guard or Parent-Scope Parity | **PASS** *(Stage 4 Requirement)* | All `12` Hybrid tables (`T11/12/14/15/19/22/23/25/29/30/35/36`) & consumers (`T16/17/18/24/26/31`): `ON DELETE RESTRICT` + null-safe guard/parity + `2F-T11` non-draft source check & transactional freeze. | Reconciled `v1.7` (`T11`/`T12`) |
| 7 | All 8 inbound FK conversions under `D-08` Option A covered | **PASS** *(Confirmed Source Inspection)* | `2C-T10` (`L680/715`), `2C-T31` (`L1773`), `2C-T35` (`L1983/1997`), `2D-T13` (`L849`), `2D-T52` (`L2815/2827`), `2D-T53` (`L2859/2871–72`), `2D-T57` (`L3033`), `2E` Fwd `#27/#37/#38`: covered `§11.1/11.3`. | None |
| 8 | `approval_steps` (`2D-T52`) outbound & escalation guards complete | **PASS** *(Confirmed + Stage 4 Req.)* | `Package_2D` `2D-T52` (`L2815–2854`): `workflow_definition_id` (`L2828`) & `approver_role_id` (`L2832/2854`) upgraded null-safe; new `escalate_to_role_id` (`2A-T05`) & `notification_template_id` (`2F-T36`) in `§11.1/11.3`. | None |
| 9 | `2D-T52` parent-scope parity & `2D-T53` same-policy preserved | **PASS** *(Confirmed + Stage 4 Req.)* | `Package_2D` `2D-T52` (`L2815–2855`) & `2D-T53` (`L2859–2892`, append-only `42501` `L2892`): parent parity on `2D-T52` & same-policy/immutability on `2D-T53` preserved (`§11.1/11.3`). | None |
| 10 | Platform approver `CHECK`s on `approval_steps` (`2D-T52`) intact | **PASS** *(Confirmed Source Inspection)* | `Package_2D` `2D-T52` (`L2852`): at-least-one-approver `CHECK` preserved alongside platform guard (`account_id IS NOT NULL OR (approver_membership_id IS NULL AND approver_team_id IS NULL)`) in `§11.1 #12`. | None |
| 11 | Append-only (`T10/T32`) & queue (`T34`) fencing/envelope/FKs | **PASS** *(Stage 4 Requirement)* | `T10/T32` immutable; `T34` & `§10.5` enforce CAS `version`, `clock_timestamp()`, reclaim `attempt_count` + DLQ at `max_attempts`, post-insert envelope & `max_attempts` freeze, `ck_ejq_job_type_fk_pair`, and typed payloads. | Fixed `v1.3`–`v1.6` (`2F-T34`, `§10.5`) |
| 12 | Revision-aware indexes preserved & 4-layer versioning unambiguous | **PASS** *(Confirmed + Fixed v1.7)* | `2C-T04` (`L393–394`), `2D-T48` (`L2679–2680`), `2D-T51` (`L2807`) preserved in `§11.1`; `§10.1`–`§10.2` reconcile first-adoption, upgrade (`A_P1`→`A_P2`), rollback (`R2`→`R3`), and `ux_cav_anchor_rev` concurrency. | Reconciled `v1.7` (`§10.1`–`§10.2`) |
| 13 | Stable anchor UUIDs on `2D-T56`, `2A-T05`, `2A-T10` preserved | **PASS** *(Confirmed Source Inspection)* | `2A-T05` (`L277/309–310`), `2A-T10` (`L496`), `2D-T56` (`L2986/3025`), `2D-T57` (`L3033/3067`): `pk_custom_field_definitions`, `pk_roles`, `ux_custom_field_values_active` & `2A-T10` FKs preserved. | None |
| 14 | `2A-T10` `approval_limit NUMERIC(22,6)` + currency FK consistent | **PASS** *(Confirmed Source Inspection)* | `2A-T10` (`L518`: `NUMERIC(18,2)`) & `2E v1.3` (`2E-T01 L280/580`, `MC-01/02A/03 L573–574/700–719`): `§11.1 #4` upgrades to `NUMERIC(22,6)` + `iso_currencies` FK, non-null `CHECK`, `0` `'USD'` default. | None |
| 15 | Selected `2A-T09.preferences_json` amendment transparently counted | **PASS** *(Confirmed Source Inspection)* | `Package_2A` `2A-T09` (`L437`) & `2F §1.2` (`D-06`), `§10.1`, `§11.2 #20`: counted as `19 core + 1 D-06 = 20` existing tables affected; `O-3` (`user_preferences`) omitted. | None |
| 16 | Deferred tables (`O-1/2/3`), `D-07` overflow & 4 optional excluded | **PASS** *(Confirmed Source Inspection)* | `2F §§2–9` & `§11.4`: `0` `O-1/2/3` tables; `2F-T28` strictly 9 typed composite FKs (`0` overflow); `2A-T36` (`L1640`), `2B-T01` (`L103`), `2C-T01` (`L185`), `2D-T01` (`L209`) isolated in `§11.4`. | None |
| 17 | All 20 existing-table amendments traceable to verified `2A–2E` IDs | **PASS** *(Confirmed Source Inspection)* | Direct 1:1 check of all `20` amended + `4` deferred `(table_name, table_id)` pairs in `§11.1`–`§11.4` vs. `2A`–`2D` headings & `2E v1.3 §1.2` (`L104–280`): `24/24` exact match. | None |
| 18 | Zero DDL/RLS/`tenant_id`/`'USD'`, safe `mask_pattern`, clean QA | **PASS** *(Confirmed + Fixed v1.3–v1.7)* | `2F v1.7`: `0` DDL/RLS/`tenant_id`/`'USD'`; `2F-T17` bounded grammar; approved addendum (`2026-12-09`), Stage 2 open; `0` table/OL errors; DB/RLS/load/GitHub sync `NOT VERIFIED`. | Re-verified `v1.7` |
| 19 | **Source-Package Inventory Reconciliation** (`2A–2D` vs `2E v1.3`) | **PASS** *(Confirmed Source Inspection)* | `2A(37:L120–1683)`, `2B(20:L103–1238)`, `2C(54:L185–2911)`, `2D(65:L209–3380)`, `2E v1.3` (`§0.3 L33`, `§1.1 L50`, `§1.2 L104–280`, `2E-T01 L580`): `177/177` exact match (`0` diffs); `2F-T20=177`. | Resolved `v1.1`; re-verified `v1.7` |

---

*End of Package 2F (`v1.7` — **APPROVED — Stage 2 Logical Database Design Addendum**, project-owner approval recorded `2026-12-09`). Logical design only — zero SQL/DDL, RLS, triggers, or runtime implementation. Companion Package 2E `v1.4` remains Draft for Integrated Stage 2 Review — Not Formally Approved; Stage 2 remains open; Stage 3 and Stage 4 have not started.*

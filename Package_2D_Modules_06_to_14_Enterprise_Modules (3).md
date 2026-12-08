# FACILITYFLOW — DATABASE DESIGN STAGE 2: PACKAGE 2D
## Modules 06–14 Enterprise Modules & Cross-Cutting Platform Capabilities: Inspections & Compliance, Inventory & Procurement, Vendor Billing, Workplace Services, Projects & Capital Works, Safety & Risk Management, Energy & Sustainability, Reports & Analytics, Administration & Integrations, and Documents & Collaboration

**Status:** Draft for Formal Package 2D Review & Approval  
**Stage:** Database Design Stage 2 — Complete Relational Database Schema (Package 4 of 5: `2A [Approved] → 2B [Approved] → 2C [Approved] → 2D → 2E`)  
**PostgreSQL Schema Namespace:** `facilityflow` (`facilityflow.<table_name>`)  
**Storage Location:** `docs/database/stage-2/Package_2D_Modules_06_to_14_Enterprise_Modules.md`  
**Mandatory Authoritative References:**
- `docs/database/stage-2/Package_2A_Platform_Identity_Organisations_and_Commercial_Core.md` (Formally Approved Package 2A Baseline — 37 Target Tables; Immutable Upstream Baseline)
- `docs/database/stage-2/Package_2B_Portfolios_Sites_Locations_Occupancy_and_Workplace.md` (Formally Approved Package 2B Baseline — 20 Target Tables; Immutable Upstream Baseline)
- `docs/database/stage-2/Package_2C_Modules_01_to_05_Operational_Core.md` (Formally Approved Package 2C Baseline — 54 Target Tables; Immutable Upstream Baseline)
- `docs/FacilityFlow_Stage1_Business_Data_Model.md` (Formally Approved Stage 1 Conceptual & Logical Business Data Model)
- `docs/FacilityFlow_Business_and_Property_Architecture.md` (Formally Approved Seven-Part Business & Property Structure)
- `docs/FacilityFlow_Deployment_and_Database_Architecture.md` (Stage 0 Hybrid Deployment & Database Architecture — Shared Cloud, Dedicated Cloud & Customer On-Premise)
- `docs/FacilityFlow_Development_Roadmap.md` (Approved 10-Milestone Roadmap v1.0)
- `docs/FacilityFlow_Navigation_and_Dynamic_Linking_Architecture.md` (Navigation, Routing & Dynamic Record Linking Architecture)
- `docs/audit-reports/Batch_02_Database_Audit_Verified.md` & `docs/audit-reports/Master_Discrepancy_Register.md` (Verified Starter Schema Findings)
- Original Source Specifications (`public/assets/aistudio/`): `FacilityFlow_Database_Table_Column_Dictionary_bb0a6e81.txt`, `FacilityFlow_PostgreSQL_Starter_Schema_1a366eb5.txt`, `FacilityFlow_Complete_Enterprise_Field_Catalogue_All_Modules_775c4d7f.txt`, `FacilityFlow_Field_Catalogue_v2.1_Amendment_b2648426.pdf`, `FacilityFlow_Product_Specification_JSON_338d9045.txt`, `FacilityFlow_Application_Page_Register_dc819d24.txt`, `FacilityFlow_Enterprise_FM_Product_UIUX_Functional_and_Database_Blueprint_53bba5fd.pdf`.

> **Governance & Scope Boundary:** This deliverable is a relational schema design specification **only**. No executable SQL DDL, migrations, database creation, Supabase provisioning, or application source code changes are performed here. Approved **Stage 1**, **Package 2A**, **Package 2B**, **Package 2C**, the **Seven-Part Business & Property Architecture**, and the **10-Milestone Development Roadmap** remain strictly untouched as immutable upstream baselines. Detailed PostgreSQL Row Level Security (RLS) expressions belong to **Stage 3**, and executable DDL/trigger implementations, concurrency tests, and migration scripts belong to **Stage 4**. **Package 2E (Cross-Package Consolidation & Final Verification) MUST NOT begin until Package 2D receives formal user review and approval.**

---

## Package 2D Architectural & Modelling Conventions (Inherited from Approved Packages 2A, 2B & 2C)

1. **Five Approved Primary Scope Classifications + Explicit Hybrid Variant:** Every table declares strictly one primary classification (`Account-Root`, `Account-Scoped`, `Account-Owned Extension`, `Platform-Global`, or `Control-Plane`) plus `Scope Variant` (`None` or `Hybrid (Platform-Template / Account-Scoped)`).
2. **Primary Keys, Composite Account-Safe FKs & Hybrid Target Guards:**
   - Every table uses a single-column `id UUID NOT NULL` primary key (`pk_<table>`) with `DEFAULT gen_random_uuid()`.
   - Every non-Hybrid `Account-Scoped` table carries `account_id UUID NOT NULL` and `UNIQUE (account_id, id)` (`uq_<table>_account_id_id`), and 100% of intra-account FKs into non-Hybrid tables use composite `(account_id, <ref>_id) REFERENCES facilityflow.<target>(account_id, id)`. Where same-site integrity is structurally required (`location_nodes` `[2B]`, `assets` `[2C]`, `meters` `[2C]`), Package 2D enforces composite `(account_id, site_id, <ref>_id)` keys.
   - **Hybrid Target FK Convention (Inherited from Packages 2A–2C):** Because PostgreSQL composite FKs `(account_id, ref_id) -> target(account_id, id)` cannot match platform-seeded template rows where `target.account_id IS NULL`, foreign keys targeting `Hybrid` tables (`roles` `[2A]`, `inspection_templates`, `inspection_template_items`, `utility_emission_factors`, `report_definitions`, `retention_policies`, `workflow_definitions`, `knowledge_articles`) use single-column FK `ref_id REFERENCES facilityflow.<hybrid_target>(id) ON DELETE RESTRICT` paired with a **mandatory Stage 4 Hybrid Scope-Guard Trigger** asserting `target.account_id IS NULL OR target.account_id = NEW.account_id`.
3. **Actor Attribution vs. Operational User Ownership:**
   - System audit actor columns (`created_by`, `updated_by`, `archived_by`) and append-only event actor columns (`actor_user_id`, `posted_by_user_id`, `uploaded_by_user_id`, `decided_by_user_id`, `linked_by_user_id`, `recorded_by_user_id`) reference **`facilityflow.user_identities(id)`** `[2A]` (`Platform-Global`, nullable for automated/system/IoT/integration jobs) so both internal account members and API-authorised cross-account collaborators executing under a `Collaboration Grant` are cleanly attributed.
   - Intra-account operational user references (`owner_membership_id`, `requester_membership_id`, `approver_membership_id`, `inspector_membership_id`, `manager_membership_id`, `sponsor_membership_id`, `host_membership_id`, `received_by_membership_id`, `issuer_membership_id`, `receiver_membership_id`, `custodian_membership_id`, `data_owner_user_id`, `locked_by_user_id`, etc.) reference **`facilityflow.account_memberships(account_id, id)`** `[2A]` via composite account-safe FK.
4. **Contextual Foreign-Key Deletion Policy:** **`ON DELETE RESTRICT`** is enforced on **100%** of Package 2D's **539 distinct PostgreSQL foreign-key constraints** across all 65 tables (**274** single-column + **265** composite [`241` 2-column + `24` 3-column], spanning **828** total FK column positions across **539** unique participating source `(table, column)` pairs—comprising **463** single-FK pairs [`463` participations] and **76** multi-FK composite-prefix pairs [`365` total participations = `76` base + **`+289`** repeated participations, yielding `539 + 289 = 828` FK column positions]; **543** column-level `Key / Integrity Strategy` entries contain the `FK` token when including the **4** logical-only `Logical ref *(NO DB FK)*` columns on T5 and T7; `0` `CASCADE`, `0` `SET NULL`; see §3.3 for the full per-table reconciliation). Enterprise compliance, inventory, procurement, safety, energy, audit, workflow, and document history is governed strictly via soft-archiving (`status` + `archived_at` + `archived_by`), `retention_policies`, `legal_holds`, and append-only ledgers.
5. **Lifecycle Classes & Append-Only Purity (`FF-B2-014`):**
   - **Controlled Master (36 tables)** and **Mutable Business (22 tables)** carry constrained `status`, `archived_at TIMESTAMPTZ`, `archived_by UUID`, `created_at TIMESTAMPTZ NOT NULL DEFAULT now()`, `created_by UUID`, `updated_at TIMESTAMPTZ NOT NULL DEFAULT now()`, `updated_by UUID`, and `version INTEGER NOT NULL DEFAULT 1`. Controlled Master tables additionally preserve enterprise governance columns (`business_unit_id`, `external_reference`, `source_system`, `data_owner_user_id`, `record_classification`, `effective_from`, `effective_to`, `approval_state`, `change_reason`, `locked_by_user_id`, `locked_until`, `retention_policy_code`, `legal_hold`) where specified in the Field Catalogue / Dictionary.
   - **Append-Only Ledger (7 tables):** `inventory_transactions` (T12), `visitor_events` (T22), `energy_interval_readings` (T40), `audit_logs` (T45), `workflow_run_events` (T50), `approval_decisions` (T53), and `document_versions` (T61) explicitly **OMIT** `updated_at`, `updated_by`, `archived_at`, `archived_by`, and `version` (closing Batch 2 **FF-B2-014**) and require Stage 4 `BEFORE UPDATE OR DELETE` database immutability triggers.
   - **Post-Terminal Immutability on Execution Logs:** `report_export_runs` (T44), `workflow_runs` (T49), `integration_runs` (T55), and `data_import_jobs` (T58) are `Mutable Business` only during active lifecycle transitions (`queued` → `running` → terminal state), after which Stage 4 triggers freeze terminal outcome rows and emit `audit_logs` entries.
6. **Cross-Account Attribution Separation, Zero Mandatory Optional-Feature FKs & Strict Acyclicity:**
   - **Zero cross-account business-record DB FKs:** Package 2D never creates foreign keys pointing to another tenant's business records. Cross-account execution attribution and visibility follow three distinct, explicitly scoped table patterns:
     - *Logical UUID Attribution (NO DB FKs):* `inspections` (T5) and `corrective_actions` (T7) carry nullable `executing_account_id` and `collaboration_grant_id` as **logical UUID references with NO PostgreSQL FK constraints**, validated via fail-closed API-mediated signed Collaboration Grant Assertions and Stage 3 RLS.
     - *Same-Account Grant-Registry Attribution (Documented `[2A]` FKs):* `audit_logs` (T45), `workflow_runs` (T49), and `comments` (T65) carry nullable `executing_account_id` (`FK → accounts(id)` `[2A]`) and `collaboration_grant_id` (`FK (account_id, collaboration_grant_id) → collaboration_grants(account_id, id)` `[2A]`). These are **same-account grant-registry FKs** (validating that the grant belongs to the record's owning `account_id`) and **never** confer cross-account read access on their own (see §6.3).
     - *Visibility-Scoped Document Sharing (No Direct Grant Column):* `document_links` (T64) carries `visibility_scope` (no direct `collaboration_grant_id` or `executing_account_id` column) and enforces cross-account read access via `visibility_scope` paired with active Collaboration Grant Scopes / API assertions in Stage 3.
     - *Tables Without Direct Attribution Columns:* `permits_to_work` (T31), `incidents` (T34), and `documents` (T60) do **not** carry `executing_account_id` or `collaboration_grant_id` columns.
   - Zero Package 2D tables carry a `NOT NULL` FK into optional `business_relationships` `[2A]` or `contracts` `[2A]`.
   - **Zero circular foreign keys:** The starter circular FK between `work_orders` `[2C]` and `permits_to_work` (T31) is eliminated via acyclic bridge `work_order_permits` (T32). `document_versions` (T61) references `documents` (T60) strictly one-way without a back-FK from `documents` to `document_versions`. All 28 upstream forward FKs from Packages 2A, 2B, and 2C resolve cleanly into Package 2D with zero cross-package cycles.
7. **Multi-Currency Architecture (`NUMERIC(20,6)` & `NUMERIC(18,8)` — Inherited from Package 2C):**
   - Zero hardcoded `'USD'` defaults across all Package 2D financial tables (`inventory_items`, `inventory_balances`, `inventory_transactions`, `purchase_requisitions`, `requisition_lines`, `purchase_orders`, `purchase_order_lines`, `supplier_invoices`, `supplier_invoice_lines`, `projects`, `project_budget_lines`, `project_change_requests`, `utility_tariffs`, `utility_bills`, `approval_policies`).
   - All monetary amounts and unit rates use **`NUMERIC(20,6)`**; all exchange rates use **`NUMERIC(18,8)`**; all currency codes use ISO 4217 `CHAR(3) CHECK (currency_code ~ '^[A-Z]{3}$')` scheduled for `iso_currencies(code)` FK wiring in Package 2E (`2E-MC-04`).
   - Currency-aware rounding (`facilityflow.round_currency_amount(amount, currency_code)`) applies on posting/approval/settlement; zero unconverted cross-currency aggregation is permitted.
8. **Current Application vs. Future Milestone Delivery Transparency:**
   - Milestone 9 (`report_schedules`, `report_export_runs`) and Milestone 10 (`workflow_*`, `approval_*`, `integration_*`, `custom_field_*`, `knowledge_articles`) schemas define the **approved target PostgreSQL architecture** per the 10-Milestone Roadmap — they are **not** implemented in the current Milestone 1A frontend prototype.

---

## 1. Complete Package 2D Table Inventory & 54-Table Starter Disposition Matrix

### 1.1 Three-Inventory Summary (Package 2D Slice & Complete 132-Table Accounting)

| Inventory Metric | Count | Exact Breakdown |
|---|---:|---|
| **Original Starter Tables Evaluated in 2D** | **54** | `54 Modify` (`6` M06 + `10` M07 + `2` M08 + `2` M09 + `6` M10 + `7` M11 + `5` M12 + `1` M13 + `11` M14 + `4` Cross-Cutting Documents & Collaboration), `0 Retain (unmodified)`, `0 Replace`, `0 Merge`, `0 Deprecate` |
| **Purely New Target Tables Introduced in 2D** | **11** | `enterprise_module_lookups` (T1), `inspection_schedules` (T4), `work_order_permits` (T32), `report_schedules` (T43), `report_export_runs` (T44), `retention_policies` (T46), `legal_holds` (T47), `workflow_run_events` (T50), `approval_decisions` (T53), `document_versions` (T61), `document_set_items` (T63) |
| **Final Package 2D Target Tables** | **65** | `54 Modified Starter Tables` + `11 Purely New Enterprise & Governance Tables` *(Tables 1–65; zero duplicate names; zero numbering gaps)* |
| **Primary Scope Breakdown (65 Targets)** | **65** | `0 Account-Root` · **`65 Account-Scoped`** *(57 `None` + 8 `Hybrid (Platform-Template / Account-Scoped)`)* · `0 Account-Owned Extension` · `0 Platform-Global` · `0 Control-Plane` |
| **Lifecycle Class Breakdown (65 Targets)** | **65** | `36 Controlled Master` · `22 Mutable Business` · `7 Append-Only Ledger` |
| **Batch 2 Missing-`account_id` Child Backfills (`FF-B2-006`)** | **10 / 10** | Closes the final 10 of 23 starter child tables (`2 [2A] + 0 [2B] + 11 [2C] + 10 [2D] = 23 / 23`): **9 non-Hybrid tables** with `NOT NULL account_id` (`inspection_responses` `[2/10]`, `requisition_lines` `[3/10]`, `purchase_order_lines` `[4/10]`, `goods_receipt_lines` `[5/10]`, `visitor_events` `[6/10]`, `project_tasks` `[7/10]`, `workflow_runs` `[8/10]`, `integration_runs` `[9/10]`, `document_links` `[10/10]`) + **1 Hybrid table** (`inspection_template_items` T3 `[1/10]`) retaining nullable `account_id` to mirror platform-seeded Hybrid parent templates (`IS NOT DISTINCT FROM` Stage 4 parent-scope trigger) |
| **Cumulative 132-Table Starter Accounting (COMPLETE)** | **132** | `20` in `2A [Approved]` + `12` in `2B [Approved]` + `46` in `2C [Approved]` + **`54` in `2D`** = **`132 / 132`** (`0` overlaps, `0` omissions; cumulative Stage 2 target tables across `2A–2D`: `37 + 20 + 54 + 65 = 176`) |

> **Architectural Resolution of the Tables 1–22 Sequence (Preserving Tables 23–41):** Prior interrupted work preserved Tables 23–41 (Modules 10–12) intact with explicit cross-references to `enterprise_module_lookups` (Table 1), `corrective_actions` `[T7]`, `integration_runs` `[T55]`, `data_import_jobs` `[T58]`, and `documents` `[T60]`. Reconciling Modules 06–09 (20 original starter tables) + `enterprise_module_lookups` (Table 1) identifies **one genuinely justified introduced table** grounded directly in Approved Roadmap Milestone 4 (*"Inspection programmes and schedules, versioned inspection templates and checklists"*), Page `4.6.2` (*Inspection Schedule & Register*), and Workflow 5.4: **`facilityflow.inspection_schedules` (Table 4)**. Separating multi-site/multi-asset recurring inspection schedules from `Hybrid` immutable `inspection_templates` (Table 2) mirrors Package 2C's approved `pm_schedules` normalization (closing **FF-B2-036**), places `corrective_actions` at **exact Table 7 (`[T7]`)**, fills Tables 1–22 cleanly with zero speculative padding, and preserves Tables 23–41 completely unmodified.

### 1.2 Original 54 Starter Tables Evaluated in Package 2D — Disposition Matrix

| # | Original Starter Table | Dict Domain | Module | FC Cols | Disposition | Target Table(s) in Package 2D | Validation & Architectural Rationale |
|---:|---|---|---|---:|---|---|---|
| 1 | `inspection_templates` | 4. Inspection | M06 | 23 | **Modify** | `inspection_templates` (T2) (+ `inspection_schedules` T4) | Adds `Hybrid` scope variant for statutory/standard checklist libraries; replaces dangling `asset_class_ids UUID[]` & `required_skill_ids UUID[]` with structured scope/code arrays (`asset_category_codes TEXT[]`, `required_skill_codes TEXT[]`); normalizes multi-site recurring programmes into `inspection_schedules` (T4); satisfies `[2C]` `cleaning_regimes.inspection_template_id`; enforces published-revision immutability & soft-archive. |
| 2 | `inspection_template_items` | 4. Inspection | M06 | 7 | **Modify** | `inspection_template_items` (T3) | Backfills **Batch 2 missing `account_id`** (`[1/10]`, `Hybrid` mirroring parent `inspection_templates`) + audit/version/soft-archive (**FF-B2-023**); adds `path_ids`/`depth` & acyclic same-template `parent_item_id` guard; enforces unique `(template_id, sequence_no)`. |
| 3 | `inspections` | 4. Inspection | M06 | 4 | **Modify** | `inspections` (T5) | Removes duplicate unique index pair; binds `template_id` (Hybrid FK + trigger), optional `inspection_schedule_id` (T4), optional `compliance_obligation_id` (T8), same-site `(account_id, site_id, location_node_id)` `[2B]` & `(account_id, site_id, asset_id)` `[2C]`; adds `assigned_team_id` `[2A]`, `inspector_membership_id` `[2A]`, cross-account attribution, and soft-archive. |
| 4 | `inspection_responses` | 4. Inspection | M06 | 4 | **Modify** | `inspection_responses` (T6) | Backfills **Batch 2 missing `account_id`** (`[2/10]`) + audit/version/soft-archive (**FF-B2-023**); links `template_item_id` (Hybrid FK + trigger), `evidence_document_id` → `documents` `[T60]`, and `answered_by_user_id` → `user_identities(id)` `[2A]`; enforces unique active response per `(account_id, inspection_id, template_item_id)`. |
| 5 | `corrective_actions` | 4. Inspection | M06 | 3 | **Modify** | `corrective_actions` (T7) | Consolidates **FF-B2-024** semantic duplicates (`owner_user_id`/`action_owner_user_id` → `owner_membership_id`; `due_at`/`action_due_at` → `due_at`); removes duplicate unique index pair; adds optional `work_order_id` `[2C]`, `compliance_obligation_id` (T8), independent verifier segregation-of-duties (`verified_by_membership_id <> owner_membership_id`), cross-account attribution, and soft-archive. Referenced by preserved Table 36 (`incident_actions.corrective_action_id` `[T7]`). |
| 6 | `compliance_obligations` | 4. Inspection | M06 | 0 | **Modify** | `compliance_obligations` (T8) | Removes duplicate unique index pair; adds `portfolio_id` `[2B]`, optional `site_id`/`location_node_id` `[2B]`, `regulatory_authority`, `standard_reference`, `evidence_document_set_id` → `document_sets` (T62), `owner_membership_id` `[2A]`, `last_completed_at`, and soft-archive. |
| 7 | `inventory_items` | 5. Inventory | M07 | 45 | **Modify** | `inventory_items` (T9) | Satisfies `[2C]` `work_order_materials.inventory_item_id`; removes duplicate unique index pair; reconciles Batch 2 §2 #4 (`substitute_item_id` self-FK + `substitute_item_id <> id`); upgrades `preferred_supplier_id` → `preferred_vendor_profile_id` `[2A]` & `standard_cost` to `NUMERIC(20,6)` + ISO 4217 `currency_code`; links `sds_document_id` → `documents` `[T60]`; adds soft-archive. |
| 8 | `storerooms` | 5. Inventory | M07 | 0 | **Modify** | `storerooms` (T10) | Satisfies `[2C]` `work_order_materials.storeroom_id`; removes duplicate unique index pair; enforces same-site `(account_id, site_id, location_node_id)` `[2B]`; upgrades `manager_user_id` → `manager_membership_id` `[2A]`; adds `is_quarantine_store`, `is_mobile_van`, and soft-archive. |
| 9 | `inventory_balances` | 5. Inventory | M07 | 0 | **Modify** | `inventory_balances` (T11) | Atomic balance projection maintained strictly via `inventory_transactions` (T12); upgrades `average_unit_cost` to `NUMERIC(20,6)` + ISO 4217 `currency_code`; enforces `available = on_hand - reserved`, non-negative stock/cost checks, account-scoped `ux_inventory_balances_store_bin_item`, and soft-archive. |
| 10 | `inventory_transactions` | 5. Inventory | M07 | 0 | **Modify** | `inventory_transactions` (T12) | Satisfies `[2C]` `work_order_materials.transaction_id`; closes **FF-B2-014** by removing contradictory mutable columns (`updated_at`/`updated_by`/`version`) and enforcing true **Append-Only Ledger** with `BEFORE UPDATE OR DELETE` immutability trigger + `reversal_of_id` same-account self-FK; upgrades `unit_cost` & `total_cost` to `NUMERIC(20,6)` + ISO 4217 `currency_code` + FX snapshot; adds `goods_receipt_line_id` (T18). |
| 11 | `purchase_requisitions` | 5. Inventory | M07 | 0 | **Modify** | `purchase_requisitions` (T13) | Removes duplicate unique index pair; upgrades `requester_user_id` → `requester_membership_id` `[2A]`, `cost_centre` string → `cost_centre_id` `[2A]`, `currency`/`estimated_total` → ISO 4217 `currency_code` + `NUMERIC(20,6)` (zero `'USD'` default); links `site_id` `[2B]`, optional `project_id` `[T23]`, `approval_policy_id` (T51); adds soft-archive. |
| 12 | `requisition_lines` | 5. Inventory | M07 | 0 | **Modify** | `requisition_lines` (T14) | Backfills **Batch 2 missing `account_id`** (`[3/10]`) + audit/version/soft-archive (**FF-B2-023**); adds `site_id` for same-site `location_node_id` `[2B]`; upgrades `estimated_unit_price` & `line_estimated_total` to `NUMERIC(20,6)` + `currency_code`; links optional `inventory_item_id` (T9), `work_order_id` `[2C]`, `cost_centre_id` `[2A]`. |
| 13 | `purchase_orders` | 5. Inventory | M07 | 0 | **Modify** | `purchase_orders` (T15) | Satisfies `[2C]` `asset_financial_records.purchase_order_id`; removes duplicate unique index pair; re-keys `supplier_id` → `vendor_profile_id` `[2A]`; keeps `contract_id` `[2A]` nullable; upgrades all monetary amounts to `NUMERIC(20,6)` + ISO 4217 `currency_code` + reporting FX snapshot (`NUMERIC(18,8)`); adds `po_revision`, `buyer_membership_id`, `approved_by_membership_id` (SoD), optional `project_id` `[T23]`, and soft-archive. |
| 14 | `purchase_order_lines` | 5. Inventory | M07 | 0 | **Modify** | `purchase_order_lines` (T16) | Backfills **Batch 2 missing `account_id`** (`[4/10]`) + audit/version/soft-archive (**FF-B2-023**); satisfies `[2C]` `work_order_cost_lines.purchase_order_line_id`; upgrades `unit_price`, `tax_amount`, `line_total` to `NUMERIC(20,6)` + `currency_code`; links optional `requisition_line_id` (T14), `inventory_item_id` (T9), `work_order_id` `[2C]`, `cost_centre_id` `[2A]`. |
| 15 | `goods_receipts` | 5. Inventory | M07 | 0 | **Modify** | `goods_receipts` (T17) | Removes duplicate unique index pair; binds `(account_id, purchase_order_id)` (T15), `(account_id, storeroom_id)` (T10), `site_id` `[2B]`, `received_by_membership_id` `[2A]`, optional `delivery_note_document_id` → `documents` `[T60]`; adds soft-archive. |
| 16 | `goods_receipt_lines` | 5. Inventory | M07 | 0 | **Modify** | `goods_receipt_lines` (T18) | Backfills **Batch 2 missing `account_id`** (`[5/10]`) + audit/version/soft-archive (**FF-B2-023**); enforces `quantity_accepted + quantity_rejected <= quantity_received`, referenced one-way by `inventory_transactions.goods_receipt_line_id` (T12) for acyclic stock-posting lineage, lot/serial/expiry tracking, and QA `inspection_status` `CHECK`. |
| 17 | `supplier_invoices` | 5. Inventory | M08 | 0 | **Modify** | `supplier_invoices` (T19) | Re-keys `supplier_id` → `vendor_profile_id` `[2A]`; keeps `contract_id` `[2A]` nullable; upgrades all monetary columns to `NUMERIC(20,6)` + ISO 4217 `currency_code` + reporting FX snapshot (`NUMERIC(18,8)`); enforces `due_date >= invoice_date` and `gross_amount = net_amount + tax_amount`; links `invoice_document_id` → `documents` `[T60]`; adds vendor-portal submission metadata & soft-archive. |
| 18 | `supplier_invoice_lines` | 5. Inventory | M08 | 0 | **Modify** | `supplier_invoice_lines` (T20) | Satisfies `[2C]` `work_order_cost_lines.supplier_invoice_line_id`; upgrades monetary columns to `NUMERIC(20,6)` + `currency_code`; adds optional `goods_receipt_line_id` (T18) alongside `purchase_order_line_id` (T16) for complete 3-way PO/GRN/Invoice match traceability; upgrades `cost_centre` string → `cost_centre_id` `[2A]`; adds soft-archive. |
| 19 | `visitors` | 2. Location | M09 | 31 | **Modify** | `visitors` (T21) | Satisfies `[2C]` `reservation_checkin_events.visitor_id`; closes **FF-B2-017** (`visit_purpose VARCHAR(200)`) and **FF-B2-024** (consolidates `display_name`/`full_name`, `company`/`visitor_organization`, `expected_at`/`expected_departure_at`/`visit_window`, `actual_visit_window`); isolates PII/watchlist/ID-token controls (`identity_document_token` hashed/tokenized only — never plaintext gov ID); adds `host_membership_id` `[2A]`, `contact_id` `[2A]`, `retention_until`, and soft-archive. |
| 20 | `visitor_events` | 2. Location | M09 | 0 | **Modify** | `visitor_events` (T22) | Backfills **Batch 2 missing `account_id`** (`[6/10]`) + `site_id` `[2B]`; enforces true **Append-Only Ledger** (**FF-B2-014**, `BEFORE UPDATE OR DELETE` trigger) for tamper-evident visitor check-in, check-out, escort, badge issuance, and emergency muster events. |
| 21 | `projects` | 6. Platform | M10 | 37 | **Modify** | `projects` (T23) *(Preserved)* | Resolves **FF-B2-024** date-window overlap (`baseline_*`, `forecast_*`, `actual_*`); upgrades 6 monetary columns to `NUMERIC(20,6)` + ISO 4217 `currency_code`; satisfies `[2C]` `move_requests.project_id`. |
| 22 | `project_tasks` | 6. Platform | M10 | 0 | **Modify** | `project_tasks` (T24) *(Preserved)* | Backfills **Batch 2 missing `account_id`** (`[7/10]`) + audit/version/soft-archive (**FF-B2-023**); adds `path_ids`/`depth` and acyclic same-project `parent_task_id`/`predecessor_task_id` guards (**FF-B2-025**). |
| 23 | `project_milestones` | 6. Platform | M10 | 0 | **Modify** | `project_milestones` (T25) *(Preserved)* | Upgrades `approver_user_id` → `approver_membership_id` `[2A]`, adds `evidence_document_id` `[T60]`, optional `contract_milestone_id` `[2A]`, and soft-archive. |
| 24 | `project_budget_lines` | 6. Platform | M10 | 0 | **Modify** | `project_budget_lines` (T26) *(Preserved)* | Upgrades monetary lines to `NUMERIC(20,6)` + multi-currency FX snapshot (`NUMERIC(18,8)`), binds `cost_centre_id` `[2A]` & same-project `work_package_id` (T24), and adds soft-archive. |
| 25 | `project_risks` | 6. Platform | M10 | 0 | **Modify** | `project_risks` (T27) *(Preserved)* | Upgrades `owner_user_id` → `owner_membership_id` `[2A]`, adds optional `linked_risk_assessment_id` (T29), probability/impact scoring checks, and soft-archive. |
| 26 | `project_change_requests` | 6. Platform | M10 | 0 | **Modify** | `project_change_requests` (T28) *(Preserved)* | Upgrades cost impact to `NUMERIC(20,6)` + ISO 4217 `currency_code`, enforces requester/approver segregation of duties, links `supporting_document_id` `[T60]`, and adds soft-archive. |
| 27 | `risk_assessments` | 4. Inspection | M11 | 25 | **Modify** | `risk_assessments` (T29) *(Preserved)* | Satisfies `[2C]` `work_orders.risk_assessment_id` & `job_plans.default_risk_assessment_id`; reconciles Batch 2 §2 #12 (`risk_acceptance_membership_id`); consolidates **FF-B2-024** risk scoring pairs; adds soft-archive. |
| 28 | `risk_controls` | 4. Inspection | M11 | 0 | **Modify** | `risk_controls` (T30) *(Preserved)* | Upgrades `control_owner_id` → `control_owner_membership_id` `[2A]`, links `evidence_document_id` `[T60]`, hierarchy-of-controls `CHECK`, and soft-archive. |
| 29 | `permits_to_work` | 4. Inspection | M11 | 7 | **Modify** | `permits_to_work` (T31) (+ `work_order_permits` T32) *(Preserved)* | Satisfies `[2C]` `work_orders.permit_id`; **eliminates circular FK** by removing starter `work_order_id` in favor of `work_order_permits` (T32); closes **FF-B2-016** (`rescue_plan TEXT` + `rescue_plan_document_id` `[T60]`) & **FF-B2-017** (`permit_type VARCHAR(60)`). |
| 30 | `emergency_plans` | 4. Inspection | M11 | 0 | **Modify** | `emergency_plans` (T33) *(Preserved)* | Upgrades `incident_commander_user_id` → `incident_commander_membership_id` `[2A]`, links `document_id` `[T60]`, adds `is_current_revision`, enforces `review_due >= effective_from`, and adds soft-archive. |
| 31 | `incidents` | 4. Inspection | M11 | 8 | **Modify** | `incidents` (T34) *(Preserved)* | Closes **FF-B2-017** (`incident_type VARCHAR(50)`); enforces `reported_at >= occurred_at`, isolates `restricted_data_json` for GDPR/medical-PII projection, links `emergency_plan_id` (T33), and adds soft-archive. |
| 32 | `incident_witnesses` | 4. Inspection | M11 | 1 | **Modify** | `incident_witnesses` (T35) *(Preserved)* | Closes **FF-B2-024** by dropping redundant `witnesses JSONB` blob; adds optional `contact_id` `[2A]`, links `document_id` `[T60]`, and adds soft-archive. |
| 33 | `incident_actions` | 4. Inspection | M11 | 1 | **Modify** | `incident_actions` (T36) *(Preserved)* | Closes **FF-B2-024** by dropping redundant `actions JSONB` blob; upgrades actors to `account_memberships` `[2A]` with verifier SoD; links `corrective_action_id` `[T7]` & optional `work_order_id` `[2C]`; adds soft-archive. |
| 34 | `utility_tariffs` | 6. Platform | M12 | 1 | **Modify** | `utility_tariffs` (T37) *(Preserved)* | Upgrades `tariff_rate` to `NUMERIC(20,6)` + ISO 4217 `currency_code`, binds `utility_provider_vendor_id` `[2A]` & `source_document_id` `[T60]`, enforces `effective_to >= effective_from`, and adds soft-archive. |
| 35 | `utility_emission_factors` | 6. Platform | M12 | 1 | **Modify** | `utility_emission_factors` (T38) *(Preserved)* | Closes **FF-B2-028** (removes broken self-FK `emission_factor_id`); promotes to `Hybrid` scope variant for platform-seeded national grid factors (DEFRA/EPA/IEA) + account-custom supplier factors; adds soft-archive. |
| 36 | `utility_bills` | 6. Platform | M12 | 4 | **Modify** | `utility_bills` (T39) *(Preserved)* | Closes **FF-B2-024** (`account_number`/`utility_account_no`, `amount_total`/`bill_amount`); upgrades monetary fields to `NUMERIC(20,6)` + reporting FX `NUMERIC(18,8)`; binds `meter_id` `[2C]`, `utility_tariff_id` (T37), Hybrid `emission_factor_id` (T38), `bill_document_id` `[T60]`. |
| 37 | `energy_interval_readings` | 6. Platform | M12 | 0 | **Modify** | `energy_interval_readings` (T40) *(Preserved)* | Closes **FF-B2-014** (true **Append-Only Ledger**) & **FF-B2-028** (same-meter `original_reading_id` self-FK + `integration_run_id` `[T55]` / `data_import_job_id` `[T58]`); partitioning-ready. |
| 38 | `sustainability_targets` | 6. Platform | M12 | 0 | **Modify** | `sustainability_targets` (T41) *(Preserved)* | Adds `target_code`, `target_scope` (`account`/`portfolio`/`site`), `portfolio_id` `[2B]`, `ghg_scope`, `owner_membership_id` `[2A]`, `target_year >= baseline_year`, and soft-archive. |
| 39 | `report_definitions` | 6. Platform | M13 | 9 | **Modify** | `report_definitions` (T42) (+ `report_schedules` T43, `report_export_runs` T44) | Removes duplicate unique index pair; adds `Hybrid` scope variant for certified platform reports; consolidates **FF-B2-024** (`schedule_json`/`schedule_config`) by normalizing Milestone 9 delivery schedules into `report_schedules` (T43) and controlled export auditing into `report_export_runs` (T44); adds soft-archive. |
| 40 | `audit_logs` | 6. Platform | M14 / Shared | 3 | **Modify** | `audit_logs` (T45) | Closes **FF-B2-014** (removes contradictory `updated_at`/`updated_by`/`version`; true **Append-Only Ledger** with `BEFORE UPDATE OR DELETE` trigger) & **FF-B2-024** (consolidates `action`/`event_type` → `event_type` and `before_json`/`after_json`/`change_payload` → canonical `before_json`, `after_json`, `changed_fields TEXT[]`); adds `executing_account_id`, `collaboration_grant_id`, `site_id`, monthly partitioning readiness. |
| 41 | `workflow_definitions` | 6. Platform | M14 | 3 | **Modify** | `workflow_definitions` (T48) | Adds `Hybrid` scope variant for platform baseline workflows; closes **FF-B2-024** (separates business `workflow_revision` from optimistic concurrency `version`); enforces published-revision immutability & soft-archive. |
| 42 | `workflow_runs` | 6. Platform | M14 | 0 | **Modify** | `workflow_runs` (T49) (+ `workflow_run_events` T50) | Backfills **Batch 2 missing `account_id`** (`[8/10]`) + audit/version/soft-archive (**FF-B2-023**); binds `workflow_definition_id` (Hybrid FK + trigger) & `workflow_revision`; pairs with append-only `workflow_run_events` (T50) for tamper-evident transition history. |
| 43 | `approval_policies` | 6. Platform | M14 | 0 | **Modify** | `approval_policies` (T51) | Satisfies `[2C]` `reservations.approval_policy_id` & `service_catalogue_items.approval_policy_id`; replaces unnormalized JSON `approval_steps` blob with relational `approval_steps` (T52); upgrades threshold currency to ISO 4217 `currency_code` + `NUMERIC(20,6)`; enforces `effective_to >= effective_from` & soft-archive. |
| 44 | `approval_steps` | 6. Platform | M14 | 0 | **Modify** | `approval_steps` (T52) (+ `approval_decisions` T53) | Satisfies `[2C]` `service_request_approvals.approval_step_id`; cleanly separates configured approval step *templates* (`approval_steps` T52, linked to `approval_policies` T51 & optional `workflow_definitions` T48) from immutable runtime *decisions* (`approval_decisions` T53), eliminating template overwrite and enforcing SoD. |
| 45 | `integration_endpoints` | 6. Platform | M14 | 5 | **Modify** | `integration_endpoints` (T54) | Enforces zero plaintext credential storage (`auth_reference` secret-vault key only); adds `connector_type`, `base_url` validation, `secret_rotated_at`, `owner_membership_id` `[2A]`, scoped unique `(account_id, lower(system_key))`, and soft-archive. |
| 46 | `integration_runs` | 6. Platform | M14 | 0 | **Modify** | `integration_runs` (T55) | **Fixes FF-B2-003 (CRITICAL):** drops global `ux_integration_runs_idempotency_key` and enforces account+endpoint-scoped partial unique `(account_id, endpoint_id, idempotency_key) WHERE idempotency_key IS NOT NULL`; backfills **Batch 2 missing `account_id`** (`[9/10]`) + audit/version/soft-archive; satisfies preserved Table 40 `[T55]`. |
| 47 | `custom_field_definitions` | 6. Platform | M14 | 0 | **Modify** | `custom_field_definitions` (T56) | Enforces scoped unique `(account_id, entity_type, lower(field_key)) WHERE archived_at IS NULL`, strict `data_type`/`control_type`/`sensitivity_class` `CHECK` constraints, `effective_to >= effective_from`, and soft-archive. |
| 48 | `custom_field_values` | 6. Platform | M14 | 0 | **Modify** | `custom_field_values` (T57) | Enforces composite FK `(account_id, custom_field_definition_id)` + `entity_type` match trigger, unique active `(account_id, custom_field_definition_id, entity_type, entity_id)`, typed-value check (`>= 1` typed column populated), `recorded_by_user_id` `[2A]`, and soft-archive. |
| 49 | `data_import_jobs` | 6. Platform | M14 | 2 | **Modify** | `data_import_jobs` (T58) | Satisfies preserved Table 40 `[T58]`; binds `source_file_document_id` & optional `error_report_document_id` → `documents` `[T60]`, `started_by_membership_id` `[2A]`, non-negative row reconciliation (`accepted_count + rejected_count <= row_count`), and soft-archive. |
| 50 | `knowledge_articles` | 6. Platform | M14 / M09 | 0 | **Modify** | `knowledge_articles` (T59) | Adds `Hybrid` scope variant for platform help/SOP articles + account-custom knowledge bases; adds `audience` (`internal`, `employee_portal`, `vendor_portal`, `public_help`), `owner_membership_id` `[2A]`, `review_due_on`, and soft-archive. |
| 51 | `documents` | 6. Platform | Cross-Cutting | 9 | **Modify** | `documents` (T60) (+ `document_versions` T61) | Satisfies **10 upstream forward FKs** (`3 [2A]`, `2 [2B]`, `5 [2C]`) + preserved Tables 25, 28, 30, 31, 33, 35, 37, 39 `[T60]`; **closes FF-B2-028** by removing misplaced self-FK `bcp_document_id` (already relocated to `vendor_profiles` `[2A]`); consolidates `version_no`/`revision` & `validity_window`; links `retention_policy_id` (T46) & `legal_hold`; normalizes immutable binary revisions into `document_versions` (T61). |
| 52 | `document_sets` | 6. Platform | Cross-Cutting | 0 | **Modify** | `document_sets` (T62) (+ `document_set_items` T63) | Satisfies **3 upstream forward FKs** (`contracts.compliance_document_set_id` `[2A]` closing **FF-B2-011**, `sites.site_document_set_id` `[2B]`, `asset_technical_specs.engineering_document_set_id` `[2C]`); replaces dangling `document_ids UUID[]` array with normalized junction `document_set_items` (T63); adds `retention_policy_id` (T46) & soft-archive. |
| 53 | `document_links` | 6. Platform | Cross-Cutting | 0 | **Modify** | `document_links` (T64) | Backfills **Batch 2 missing `account_id`** (`[10/10]`) + audit/version/soft-archive (**FF-B2-023**); binds `(account_id, document_id)` → `documents` `[T60]`, optional `site_id` `[2B]`, `visibility_scope` for portal/cross-account governance, unique active `(account_id, document_id, entity_type, entity_id, relationship)`, and Stage 4 polymorphic target validation registry. |
| 54 | `comments` | 6. Platform | Cross-Cutting | 0 | **Modify** | `comments` (T65) | Adds threaded acyclic `parent_comment_id`, optional `site_id` `[2B]`, `author_user_id` → `user_identities(id)` `[2A]` + optional `author_membership_id` `[2A]`, `visibility` (`internal`, `requester_visible`, `vendor_visible`, `cross_account_shared`), cross-account attribution (`executing_account_id`, `collaboration_grant_id`), and soft-archive. |

### 1.3 Complete Package 2D Target Table Register (65 Tables)

| # | Target Table (`facilityflow.*`) | Disposition & Starter Source | Primary Scope Classification | Scope Variant | Lifecycle Class | Optional Gate | Module | Milestone |
|---:|---|---|---|---|---|---|---|---|
| 1 | `enterprise_module_lookups` | Introduce New | `Account-Scoped` | `Hybrid (Platform-Template / Account-Scoped)` | Controlled Master | None | M06–M14 Lookups | M4–M10 |
| 2 | `inspection_templates` | Modify (`inspection_templates`) | `Account-Scoped` | `Hybrid (Platform-Template / Account-Scoped)` | Controlled Master | None | M06 Inspections | M4 |
| 3 | `inspection_template_items` | Modify (`inspection_template_items`) | `Account-Scoped` | `Hybrid (Platform-Template / Account-Scoped)` | Mutable Business | None | M06 Inspections | M4 |
| 4 | `inspection_schedules` | Introduce New *(Roadmap M4 / P4.6.2)* | `Account-Scoped` | `None` | Controlled Master | None | M06 Inspections | M4 |
| 5 | `inspections` | Modify (`inspections`) | `Account-Scoped` | `None` | Controlled Master | None | M06 Inspections | M4 |
| 6 | `inspection_responses` | Modify (`inspection_responses`) | `Account-Scoped` | `None` | Mutable Business | None | M06 Inspections | M4 |
| 7 | `corrective_actions` | Modify (`corrective_actions`) | `Account-Scoped` | `None` | Controlled Master | None | M06 Compliance | M4 |
| 8 | `compliance_obligations` | Modify (`compliance_obligations`) | `Account-Scoped` | `None` | Controlled Master | None | M06 Compliance | M4 |
| 9 | `inventory_items` | Modify (`inventory_items`) | `Account-Scoped` | `None` | Controlled Master | None | M07 Inventory | M5 |
| 10 | `storerooms` | Modify (`storerooms`) | `Account-Scoped` | `None` | Controlled Master | None | M07 Inventory | M5 |
| 11 | `inventory_balances` | Modify (`inventory_balances`) | `Account-Scoped` | `None` | Mutable Business | None | M07 Inventory | M5 |
| 12 | `inventory_transactions` | Modify (`inventory_transactions`) | `Account-Scoped` | `None` | Append-Only Ledger | None | M07 Inventory | M5 |
| 13 | `purchase_requisitions` | Modify (`purchase_requisitions`) | `Account-Scoped` | `None` | Controlled Master | None | M07 Procurement | M5 |
| 14 | `requisition_lines` | Modify (`requisition_lines`) | `Account-Scoped` | `None` | Mutable Business | None | M07 Procurement | M5 |
| 15 | `purchase_orders` | Modify (`purchase_orders`) | `Account-Scoped` | `None` | Controlled Master | None *(opt. `contracts`)* | M07 Procurement | M5 |
| 16 | `purchase_order_lines` | Modify (`purchase_order_lines`) | `Account-Scoped` | `None` | Mutable Business | None | M07 Procurement | M5 |
| 17 | `goods_receipts` | Modify (`goods_receipts`) | `Account-Scoped` | `None` | Controlled Master | None | M07 Procurement | M5 |
| 18 | `goods_receipt_lines` | Modify (`goods_receipt_lines`) | `Account-Scoped` | `None` | Mutable Business | None | M07 Procurement | M5 |
| 19 | `supplier_invoices` | Modify (`supplier_invoices`) | `Account-Scoped` | `None` | Controlled Master | None *(opt. `contracts`)* | M08 Vendor Billing | M5 |
| 20 | `supplier_invoice_lines` | Modify (`supplier_invoice_lines`) | `Account-Scoped` | `None` | Mutable Business | None | M08 Vendor Billing | M5 |
| 21 | `visitors` | Modify (`visitors`) | `Account-Scoped` | `None` | Controlled Master | None | M09 Workplace Svcs | M6 |
| 22 | `visitor_events` | Modify (`visitor_events`) | `Account-Scoped` | `None` | Append-Only Ledger | None | M09 Workplace Svcs | M6 |
| 23 | `projects` | Modify (`projects`) *(Preserved)* | `Account-Scoped` | `None` | Controlled Master | None *(opt. `contracts`)* | M10 Projects | M7 |
| 24 | `project_tasks` | Modify (`project_tasks`) *(Preserved)* | `Account-Scoped` | `None` | Mutable Business | None | M10 Projects | M7 |
| 25 | `project_milestones` | Modify (`project_milestones`) *(Preserved)* | `Account-Scoped` | `None` | Controlled Master | None *(opt. `contract_milestones`)* | M10 Projects | M7 |
| 26 | `project_budget_lines` | Modify (`project_budget_lines`) *(Preserved)* | `Account-Scoped` | `None` | Mutable Business | None | M10 Projects | M7 |
| 27 | `project_risks` | Modify (`project_risks`) *(Preserved)* | `Account-Scoped` | `None` | Mutable Business | None | M10 Projects | M7 |
| 28 | `project_change_requests` | Modify (`project_change_requests`) *(Preserved)* | `Account-Scoped` | `None` | Controlled Master | None | M10 Projects | M7 |
| 29 | `risk_assessments` | Modify (`risk_assessments`) *(Preserved)* | `Account-Scoped` | `None` | Controlled Master | None | M11 Safety & Risk | M4 |
| 30 | `risk_controls` | Modify (`risk_controls`) *(Preserved)* | `Account-Scoped` | `None` | Mutable Business | None | M11 Safety & Risk | M4 |
| 31 | `permits_to_work` | Modify (`permits_to_work`) *(Preserved)* | `Account-Scoped` | `None` | Controlled Master | None | M11 Safety & Risk | M4 |
| 32 | `work_order_permits` | Introduce New *(Preserved — Acyclic Bridge)* | `Account-Scoped` | `None` | Mutable Business | None | M11 / M05 Safety | M4 |
| 33 | `emergency_plans` | Modify (`emergency_plans`) *(Preserved)* | `Account-Scoped` | `None` | Controlled Master | None | M11 Safety & Risk | M4 |
| 34 | `incidents` | Modify (`incidents`) *(Preserved)* | `Account-Scoped` | `None` | Controlled Master | None | M11 Safety & Risk | M4 |
| 35 | `incident_witnesses` | Modify (`incident_witnesses`) *(Preserved)* | `Account-Scoped` | `None` | Mutable Business | None | M11 Safety & Risk | M4 |
| 36 | `incident_actions` | Modify (`incident_actions`) *(Preserved)* | `Account-Scoped` | `None` | Mutable Business | None | M11 Safety & Risk | M4 |
| 37 | `utility_tariffs` | Modify (`utility_tariffs`) *(Preserved)* | `Account-Scoped` | `None` | Controlled Master | None | M12 Energy & ESG | M8 |
| 38 | `utility_emission_factors` | Modify (`utility_emission_factors`) *(Preserved)* | `Account-Scoped` | `Hybrid (Platform-Template / Account-Scoped)` | Controlled Master | None | M12 Energy & ESG | M8 |
| 39 | `utility_bills` | Modify (`utility_bills`) *(Preserved)* | `Account-Scoped` | `None` | Controlled Master | None | M12 Energy & ESG | M8 |
| 40 | `energy_interval_readings` | Modify (`energy_interval_readings`) *(Preserved)* | `Account-Scoped` | `None` | Append-Only Ledger | None | M12 Energy & ESG | M8 |
| 41 | `sustainability_targets` | Modify (`sustainability_targets`) *(Preserved)* | `Account-Scoped` | `None` | Controlled Master | None | M12 Energy & ESG | M8 |
| 42 | `report_definitions` | Modify (`report_definitions`) | `Account-Scoped` | `Hybrid (Platform-Template / Account-Scoped)` | Controlled Master | None | M13 Reports | M9 |
| 43 | `report_schedules` | Introduce New *(M9 Target Delivery)* | `Account-Scoped` | `None` | Controlled Master | None | M13 Reports | M9 |
| 44 | `report_export_runs` | Introduce New *(M9 Controlled Exports)* | `Account-Scoped` | `None` | Mutable Business | None | M13 Reports | M9 |
| 45 | `audit_logs` | Modify (`audit_logs`) | `Account-Scoped` | `None` | Append-Only Ledger | None | M14 Admin / Shared | M2 / M10 |
| 46 | `retention_policies` | Introduce New *(Enterprise Governance)* | `Account-Scoped` | `Hybrid (Platform-Template / Account-Scoped)` | Controlled Master | None | M14 Governance | M2 / M10 |
| 47 | `legal_holds` | Introduce New *(Enterprise Governance)* | `Account-Scoped` | `None` | Controlled Master | None | M14 Governance | M2 / M10 |
| 48 | `workflow_definitions` | Modify (`workflow_definitions`) | `Account-Scoped` | `Hybrid (Platform-Template / Account-Scoped)` | Controlled Master | None | M14 Workflows | M10 |
| 49 | `workflow_runs` | Modify (`workflow_runs`) | `Account-Scoped` | `None` | Mutable Business | None | M14 Workflows | M10 |
| 50 | `workflow_run_events` | Introduce New *(Workflow History)* | `Account-Scoped` | `None` | Append-Only Ledger | None | M14 Workflows | M10 |
| 51 | `approval_policies` | Modify (`approval_policies`) | `Account-Scoped` | `None` | Controlled Master | None | M14 Approvals | M10 |
| 52 | `approval_steps` | Modify (`approval_steps`) | `Account-Scoped` | `None` | Controlled Master | None | M14 Approvals | M10 |
| 53 | `approval_decisions` | Introduce New *(Approval History)* | `Account-Scoped` | `None` | Append-Only Ledger | None | M14 Approvals | M10 |
| 54 | `integration_endpoints` | Modify (`integration_endpoints`) | `Account-Scoped` | `None` | Controlled Master | None | M14 Integrations | M10 |
| 55 | `integration_runs` | Modify (`integration_runs`) | `Account-Scoped` | `None` | Mutable Business | None | M14 Integrations | M10 |
| 56 | `custom_field_definitions` | Modify (`custom_field_definitions`) | `Account-Scoped` | `None` | Controlled Master | None | M14 Extensibility | M10 |
| 57 | `custom_field_values` | Modify (`custom_field_values`) | `Account-Scoped` | `None` | Mutable Business | None | M14 Extensibility | M10 |
| 58 | `data_import_jobs` | Modify (`data_import_jobs`) | `Account-Scoped` | `None` | Mutable Business | None | M14 Data Imports | M2 / M10 |
| 59 | `knowledge_articles` | Modify (`knowledge_articles`) | `Account-Scoped` | `Hybrid (Platform-Template / Account-Scoped)` | Controlled Master | None | M14 Knowledge | M6 / M10 |
| 60 | `documents` | Modify (`documents`) | `Account-Scoped` | `None` | Controlled Master | None | Cross-Cutting Docs | M2–M10 |
| 61 | `document_versions` | Introduce New *(Document Versioning)* | `Account-Scoped` | `None` | Append-Only Ledger | None | Cross-Cutting Docs | M2–M10 |
| 62 | `document_sets` | Modify (`document_sets`) | `Account-Scoped` | `None` | Controlled Master | None | Cross-Cutting Docs | M2–M10 |
| 63 | `document_set_items` | Introduce New *(from `document_ids[]`)* | `Account-Scoped` | `None` | Mutable Business | None | Cross-Cutting Docs | M2–M10 |
| 64 | `document_links` | Modify (`document_links`) | `Account-Scoped` | `None` | Mutable Business | None | Cross-Cutting Docs | M2–M10 |
| 65 | `comments` | Modify (`comments`) | `Account-Scoped` | `None` | Mutable Business | None | Cross-Cutting Collab | M2–M10 |

---

## 2. Detailed Relational Table Specifications (16-Attribute Blueprint Cards)

### Group D0 — Shared Enterprise Modules Configurable Lookups (Table 1)

---

#### Table 1: `facilityflow.enterprise_module_lookups`
- **Disposition & Source:** `Introduce New` *(Stage 2 Lookup Standard — mirrors Package 2B `property_location_lookups` and Package 2C `operational_core_lookups` Hybrid catalogues for Modules 06–14 extensible taxonomies)*
- **Business Purpose:** Unified `Hybrid` configurable classification catalogue supplying immutable platform-seeded baseline codes (`account_id IS NULL`) and optional account-custom codes (`account_id IS NOT NULL`) for extensible Modules 06–14 domains (inspection categories, compliance categories, inventory item categories/units/reason codes, visitor types, project types/funding/procurement/cost categories/milestone gates, safety hazard/permit/emergency/incident taxonomies, document types, and knowledge categories). Fixed workflow state machines and structural discriminators remain enforced via PostgreSQL `CHECK` constraints.
- **Module & Domain:** M06–M14 Enterprise Modules — Shared Lookups | **Target Milestone:** M4–M10
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `Hybrid (Platform-Template / Account-Scoped)`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 2 Lookup Standard; Package 2B Table 1 (`property_location_lookups`); Package 2C Table 1 (`operational_core_lookups`); Batch 2 §8 #6; Preserved Package 2D Tables 23–41 lookup references.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_enterprise_module_lookups`) | Surrogate key. |
| `account_id` | `UUID` | `NULL` | `NULL` | `FK` → `accounts(id)` `[2A]`; Split Partial `UQ` | `NULL` = immutable platform baseline; `NOT NULL` = account-custom lookup value. |
| `lookup_domain` | `VARCHAR(50)` | `NOT NULL` | — | `CHECK` | `'inspection_category'`, `'compliance_category'`, `'inventory_category'`, `'inventory_uom'`, `'inventory_reason_code'`, `'invoice_variance_reason'`, `'visitor_type'`, `'project_type'`, `'funding_source'`, `'procurement_strategy'`, `'milestone_gate_type'`, `'project_cost_category'`, `'hazard_category'`, `'hazard_code'`, `'permit_type'`, `'emergency_type'`, `'incident_type'`, `'document_type'`, `'document_relationship'`, `'knowledge_category'`. |
| `lookup_code` | `VARCHAR(60)` | `NOT NULL` | — | Split Partial `UQ` | Stable lowercase snake_case lookup key (e.g., `fire_safety`, `hot_work`, `capital_works`, `certificate`). |
| `display_label` | `VARCHAR(140)` | `NOT NULL` | — | — | Human-readable label for UI pickers and reports. |
| `parent_lookup_code` | `VARCHAR(60)` | `NULL` | `NULL` | — | Optional parent code for 2-level taxonomies (e.g., `hazard_code` under `hazard_category`). |
| `description` | `TEXT` | `NULL` | `NULL` | — | Operational definition and classification guidance. |
| `sort_order` | `INTEGER` | `NOT NULL` | `100` | `CHECK (sort_order >= 0)` | Display ordering. |
| `is_system_default` | `BOOLEAN` | `NOT NULL` | `false` | `CHECK` | `true` only when `account_id IS NULL`. |
| `metadata_json` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | — | Optional regulatory code mapping, ISO/OSHA/RIDDOR mapping, colour token, or default expiry rules. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'active'` | `CHECK` | `'active'`, `'inactive'`, `'archived'`. |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Legal hold protection flag. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_enterprise_module_lookups (id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Split Partial Unique Indexes`:
    - `ux_ent_lookups_platform_code` on `(lookup_domain, lower(lookup_code)) WHERE account_id IS NULL AND archived_at IS NULL`.
    - `ux_ent_lookups_account_code` on `(account_id, lookup_domain, lower(lookup_code)) WHERE account_id IS NOT NULL AND archived_at IS NULL`.
  - `CHECK Constraints`: `lookup_domain`, `NOT is_system_default OR account_id IS NULL`, `status`, soft-archive pair, `sort_order >= 0`, `version >= 1`.
  - `Performance Indexes`: `ix_ent_lookups_domain_active` on `(lookup_domain, account_id, sort_order) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Protect `account_id IS NULL` platform rows from tenant mutation; prevent hard deletion and enforce controlled soft-archive (`status = 'inactive'`/`'archived'`, preserving historical readability while preventing new assignment); enforce reusable lookup-code validation function `facilityflow.fn_validate_enterprise_lookup_code(p_account_id UUID, p_domain VARCHAR, p_code VARCHAR)` attached to all **24 lookup-coded business columns** across **18 tables** (see §6.3.1 for full validation rules and 24-column registry: domain verification, active account-specific override precedence over platform-seeded rows, cross-tenant private-code blocking, new-assignment-only enforcement preserving historical readability); `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Authoritative configurable lookup catalogue governing all **24 lookup-coded business columns** across **18 Package 2D tables** (covering all 20 registered `lookup_domain` values, including all 10 domains referenced in preserved Tables 23–41) via Stage 4 validation triggers without introducing redundant FKs or duplicate lookup tables (see §6.3.1). **Stage 3 RLS Scope Class:** `Account-Scoped Hybrid (Global Read for account_id IS NULL + Account-Scoped Admin Write)`.

---

### Group D1 — Module 06: Inspections & Compliance (Tables 2–8)

> **Module 06 Scope Coverage:** Covers versioned `Hybrid` inspection checklist templates and hierarchical items, multi-site/multi-asset recurring inspection programmes (`inspection_schedules`, Table 4 — aligning with Approved Roadmap Milestone 4 & Page `4.6.2`), inspection execution and structured responses with evidence attachment, unified findings & corrective actions (`corrective_actions`, Table 7 — resolving preserved Table 36 `[T7]`), and statutory/corporate compliance obligation registers (`compliance_obligations`, Table 8). Satisfies Package 2C forward FK `cleaning_regimes.inspection_template_id` (Table 17 `[2C]`).

---

#### Table 2: `facilityflow.inspection_templates`
- **Disposition & Source:** `Modify` (`inspection_templates` — promotes to `Hybrid` scope variant for statutory/standard checklist libraries; replaces dangling `asset_class_ids UUID[]` & `required_skill_ids UUID[]` with structured `asset_category_codes TEXT[]` & `required_skill_codes TEXT[]`; separates multi-site recurrence programmes into `inspection_schedules` [T4]; satisfies Package 2C forward FK `cleaning_regimes.inspection_template_id`; enforces published-revision immutability & soft-archive)
- **Business Purpose:** Version-controlled inspection and audit checklist definition supporting statutory safety checks, soft-FM quality audits, fire/life-safety inspections, and asset condition surveys, with immutable published revisions and structured scoring rules.
- **Module & Domain:** M06 Inspections & Compliance — Domain 4 | **Target Milestone:** M4
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `Hybrid (Platform-Template / Account-Scoped)`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2G; Dictionary `inspection_templates`; Starter SQL `inspection_templates`; Package 2C `cleaning_regimes.inspection_template_id` (Table 17 `[2C]`); Page `4.6.1`; Workflow 5.4.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_inspection_templates`) | Surrogate key *(satisfies `[2C]` `cleaning_regimes.inspection_template_id` via Hybrid FK + trigger)*. |
| `account_id` | `UUID` | `NULL` | `NULL` | `FK` → `accounts(id)` `[2A]`; Split Partial `UQ` | `NULL` = platform-seeded statutory/standard template; `NOT NULL` = account-owned template. |
| `template_code` | `VARCHAR(60)` | `NOT NULL` | — | Split Partial `UQ` with `revision` | Stable template identifier (e.g., `INSP-FIRE-DOOR-01`). |
| `revision` | `INTEGER` | `NOT NULL` | `1` | `CHECK (revision >= 1)`; Split Partial `UQ` | Monotonic published revision number (immutable once `status = 'published'`). |
| `name` | `VARCHAR(200)` | `NOT NULL` | — | — | Descriptive template title. |
| `target_type` | `VARCHAR(30)` | `NOT NULL` | — | `CHECK` | `'site'`, `'location_node'`, `'asset'`, `'cleaning_regime'`, `'permit'`, `'general'`. |
| `category` | `VARCHAR(60)` | `NOT NULL` | — | Lookup `inspection_category` (`enterprise_module_lookups`) | Inspection class (`fire_safety`, `statutory_compliance`, `cleaning_qa`, `hse_audit`, `asset_condition`). |
| `scoring_json` | `JSONB` | `NULL` | `NULL` | — | Weighted scoring bands, pass/fail thresholds, and critical-fail override rules. |
| `asset_category_codes` | `TEXT[]` | `NOT NULL` | `'{}'::text[]` | — | Applicable asset category codes (replaces dangling starter `asset_class_ids UUID[]`). |
| `location_levels` | `TEXT[]` | `NOT NULL` | `'{}'::text[]` | `CHECK` | Valid subset of `{'building','floor','zone','space','room'}` when targeting physical locations. |
| `standard_reference` | `VARCHAR(160)` | `NULL` | `NULL` | — | Governing statutory or industry standard (e.g., `BS 5839-1`, `NFPA 25`, `ISO 41001`). |
| `risk_criticality` | `VARCHAR(20)` | `NOT NULL` | `'medium'` | `CHECK` | `'low'`, `'medium'`, `'high'`, `'critical'`. |
| `default_frequency_rule` | `TEXT` | `NULL` | `NULL` | — | Recommended default RFC 5545 / interval cadence (authoritative schedules live in `inspection_schedules` [T4]). |
| `required_skill_codes` | `TEXT[]` | `NOT NULL` | `'{}'::text[]` | — | Required inspector competency/skill codes (replaces dangling starter `required_skill_ids UUID[]`). |
| `approved_by_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, approved_by_membership_id)` → `account_memberships` `[2A]` | Approving QA/Compliance lead for account-scoped templates (replaces starter `approved_by`). |
| `published_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Timestamp when revision became immutable and active for execution. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK` | `'draft'`, `'in_review'`, `'published'`, `'superseded'`, `'retired'`, `'archived'`. |
| `business_unit_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, business_unit_id)` → `business_units` `[2A]` | Owning Business Unit (nullable for platform templates). |
| `external_reference` | `VARCHAR(160)` | `NULL` | `NULL` | — | External compliance/standard catalogue reference. |
| `source_system` | `VARCHAR(80)` | `NULL` | `NULL` | — | Originating authoring system. |
| `data_owner_user_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, data_owner_user_id)` → `account_memberships` `[2A]` | Data governance owner. |
| `record_classification` | `VARCHAR(40)` | `NULL` | `'internal'` | `CHECK` | `'public'`, `'internal'`, `'confidential'`, `'restricted'`. |
| `effective_from` | `DATE` | `NULL` | `NULL` | — | Template effective start date. |
| `effective_to` | `DATE` | `NULL` | `NULL` | `CHECK` | Template effective end date (`>= effective_from`). |
| `approval_state` | `VARCHAR(30)` | `NULL` | `'draft'` | `CHECK` | `'draft'`, `'pending_approval'`, `'approved'`, `'rejected'`, `'superseded'`. |
| `change_reason` | `TEXT` | `NULL` | `NULL` | — | Revision rationale. |
| `locked_by_user_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, locked_by_user_id)` → `account_memberships` `[2A]` | Active edit lock holder (must be `NULL` for platform templates where `account_id IS NULL`). |
| `locked_until` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Edit lock expiry. |
| `retention_policy_code` | `VARCHAR(50)` | `NULL` | `NULL` | — | Retention schedule code (`retention_policies` [T46]). |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Legal hold indicator. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_inspection_templates (id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, business_unit_id)` → `business_units(account_id, id)` `[2A]`; `(account_id, approved_by_membership_id)`, `(account_id, data_owner_user_id)`, `(account_id, locked_by_user_id)` → `account_memberships(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Split Partial Unique Indexes`:
    - `ux_insp_templates_platform_code_rev` on `(lower(template_code), revision) WHERE account_id IS NULL AND archived_at IS NULL`.
    - `ux_insp_templates_account_code_rev` on `(account_id, lower(template_code), revision) WHERE account_id IS NOT NULL AND archived_at IS NULL`.
  - `CHECK Constraints`: `revision >= 1`, `target_type`, `risk_criticality`, `location_levels <@ ARRAY['building','floor','zone','space','room']::text[]`, `status`, `record_classification`, `approval_state`, `effective_to >= effective_from`, `(account_id IS NOT NULL OR (business_unit_id IS NULL AND approved_by_membership_id IS NULL AND data_owner_user_id IS NULL AND locked_by_user_id IS NULL))` *(ensures platform-level templates cannot reference account-specific Business Units or Memberships, including as edit-lock holder)*, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_insp_templates_cat_status` on `(account_id, category, status) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: **Published revision immutability** (reject edits to `scoring_json`, `target_type`, or child `inspection_template_items` once `status = 'published'`; new edits require creating `revision + 1`); enforce Hybrid Scope-Guard on incoming FKs from `[2C]` `cleaning_regimes`, `inspection_schedules` (T4), and `inspections` (T5); `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Satisfies Package 2C forward FK `cleaning_regimes.inspection_template_id` (Table 17 `[2C]` — Hybrid FK + Stage 4 trigger). `1:N` to `inspection_template_items` (T3), `inspection_schedules` (T4), and `inspections` (T5). **Stage 3 RLS Scope Class:** `Account-Scoped Hybrid (Global Read for Platform Templates + Account-Scoped Write)`.

---

#### Table 3: `facilityflow.inspection_template_items`
- **Disposition & Source:** `Modify` (`inspection_template_items` — backfills **Batch 2 missing `account_id`** `[1/10]` with `Hybrid` variant mirroring parent `inspection_templates` + audit/version/soft-archive per **FF-B2-023**; adds `path_ids`/`depth` and acyclic same-template `parent_item_id` guard)
- **Business Purpose:** Ordered, hierarchical checklist sections and questions belonging to an `inspection_templates` revision, specifying response type, mandatory/critical-fail flags, evidence rules, and quantitative pass/fail acceptance thresholds.
- **Module & Domain:** M06 Inspections & Compliance — Domain 4 | **Target Milestone:** M4
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `Hybrid (Platform-Template / Account-Scoped)`
- **Lifecycle Class:** `Mutable Business` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2G; Dictionary `inspection_template_items`; Starter SQL `inspection_template_items`; Batch 2 FF-B2-006 & FF-B2-023.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_inspection_template_items`) | Surrogate key. |
| `account_id` | `UUID` | `NULL` | `NULL` | `FK` → `accounts(id)` `[2A]` | **Backfilled per FF-B2-006 (`[1/10]`).** Must match parent `inspection_templates.account_id` (`IS NOT DISTINCT FROM`, enforced by Stage 4 trigger). |
| `template_id` | `UUID` | `NOT NULL` | — | `FK` → `inspection_templates(id)` *(Hybrid FK + trigger)* | Parent template revision (Table 2). |
| `parent_item_id` | `UUID` | `NULL` | `NULL` | `FK` → `inspection_template_items(id)` *(same-template trigger)* | Optional section/parent item (`parent_item_id <> id`, acyclic). |
| `path_ids` | `UUID[]` | `NOT NULL` | `'{}'::uuid[]` | GIN index | Materialized ancestor chain maintained by Stage 4 trigger. |
| `depth` | `SMALLINT` | `NOT NULL` | `0` | `CHECK (depth BETWEEN 0 AND 6)` | Hierarchy depth within template (`0` = root section/item). |
| `sequence_no` | `INTEGER` | `NOT NULL` | — | `CHECK (sequence_no >= 1)`; Partial `UQ` | Deterministic display order within parent section/template. |
| `item_code` | `VARCHAR(60)` | `NULL` | `NULL` | Partial `UQ` when non-null | Optional stable question code across revisions for trend analysis. |
| `question_text` | `TEXT` | `NOT NULL` | — | — | Inspection prompt or section heading text. |
| `response_type` | `VARCHAR(30)` | `NOT NULL` | `'pass_fail'` | `CHECK` | `'section_header'`, `'pass_fail'`, `'yes_no_na'`, `'numeric'`, `'text'`, `'single_select'`, `'multi_select'`, `'date'`, `'photo_only'`, `'signature'`. |
| `options_json` | `JSONB` | `NULL` | `NULL` | — | Allowed option values, unit of measure, or scoring weights. |
| `acceptance_threshold_json` | `JSONB` | `NULL` | `NULL` | — | Structured numeric min/max or required-pass criteria (replaces starter `acceptance_threshold`). |
| `is_required` | `BOOLEAN` | `NOT NULL` | `true` | — | Mandatory answer before inspection submission. |
| `critical_fail` | `BOOLEAN` | `NOT NULL` | `false` | — | Failure automatically flags critical non-conformance and triggers corrective action per Workflow 5.4. |
| `evidence_required` | `VARCHAR(24)` | `NOT NULL` | `'optional'` | `CHECK` | `'none'`, `'optional'`, `'on_fail'`, `'always'` (upgrades starter boolean for nuanced compliance rules). |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'active'` | `CHECK` | `'active'`, `'inactive'`, `'archived'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_inspection_template_items (id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `template_id` → `inspection_templates(id)` *(Hybrid FK + trigger)*; `parent_item_id` → `inspection_template_items(id)` *(same-template trigger)*; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Indexes`:
    - `ux_insp_template_items_seq` on `(template_id, COALESCE(parent_item_id, '00000000-0000-0000-0000-000000000000'::uuid), sequence_no) WHERE archived_at IS NULL`.
    - `ux_insp_template_items_code` on `(template_id, lower(item_code)) WHERE item_code IS NOT NULL AND archived_at IS NULL`.
  - `CHECK Constraints`: `parent_item_id IS NULL OR parent_item_id <> id`, `depth BETWEEN 0 AND 6`, `sequence_no >= 1`, `response_type`, `evidence_required`, `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_insp_template_items_template` on `(template_id, sequence_no) WHERE archived_at IS NULL`; `ix_insp_template_items_path_gin` (`GIN` on `path_ids`).
  - `Stage 4 Trigger Specs`: Assert `NEW.account_id IS NOT DISTINCT FROM parent_template.account_id`; block mutation when parent `inspection_templates.status = 'published'`; maintain `path_ids`/`depth` and reject cycles; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Child of `inspection_templates` (T2); referenced by `inspection_responses.template_item_id` (T6). **Stage 3 RLS Scope Class:** `Account-Scoped Hybrid (Inherits Parent Template Visibility)`.

---

#### Table 4: `facilityflow.inspection_schedules`
- **Disposition & Source:** `Introduce New` *(Justified by Approved Roadmap Milestone 4 — "Inspection programmes and schedules, versioned inspection templates and checklists", Page `4.6.2` Inspection Schedule & Register, and Workflow 5.4; mirrors Package 2C `pm_schedules` normalization so one immutable `Hybrid` `inspection_templates` revision can drive multiple Site, Location, Asset, or Compliance Obligation schedules)*
- **Business Purpose:** Account-scoped recurring inspection programme master governing scheduled generation of `inspections` (T5) across specific Sites, Location Nodes, Assets, or Compliance Obligations with independent recurrence rules, lead times, team/inspector assignments, and optional external vendor/FM attribution.
- **Module & Domain:** M06 Inspections & Compliance — Domain 4 | **Target Milestone:** M4
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Approved Roadmap Milestone 4 (L80); Page `4.6.2` (`Inspection Schedule & Register`); Workflow 5.4; Package 2C `pm_schedules` pattern (Table 49 `[2C]`).

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_inspection_schedules`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `schedule_code` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, lower(schedule_code)) WHERE archived_at IS NULL` | Account-unique inspection programme code (e.g., `PROG-LON-FIRE-M`). |
| `name` | `VARCHAR(200)` | `NOT NULL` | — | — | Inspection programme title. |
| `template_id` | `UUID` | `NOT NULL` | — | `FK` → `inspection_templates(id)` *(Hybrid FK + trigger)* | Published checklist template revision (Table 2). |
| `compliance_obligation_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, compliance_obligation_id)` → `compliance_obligations` | Optional statutory obligation fulfilled by this programme (Table 8). |
| `site_id` | `UUID` | `NOT NULL` | — | `FK (account_id, site_id)` → `sites` `[2B]` | Target Site anchor. |
| `location_node_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id, location_node_id)` → `location_nodes` `[2B]` | Optional same-site Building/Floor/Zone/Space/Room target. |
| `asset_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id, asset_id)` → `assets` `[2C]` | Optional same-site Asset target. |
| `recurrence_rule` | `TEXT` | `NOT NULL` | — | — | RFC 5545 RRULE or cron/interval cadence specification. |
| `lead_time_days` | `INTEGER` | `NOT NULL` | `7` | `CHECK (lead_time_days BETWEEN 0 AND 365)` | Days prior to due date to generate scheduled `inspections`. |
| `grace_period_days` | `INTEGER` | `NOT NULL` | `0` | `CHECK (grace_period_days BETWEEN 0 AND 90)` | Allowed post-due tolerance before overdue escalation. |
| `assigned_team_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, assigned_team_id)` → `teams` `[2A]` | Default responsible inspection team. |
| `assigned_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, assigned_membership_id)` → `account_memberships` `[2A]` | Default assigned inspector. |
| `vendor_profile_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, vendor_profile_id)` → `vendor_profiles` `[2A]` | Optional third-party accredited inspection contractor. |
| `next_due_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Next computed scheduled inspection due timestamp. |
| `last_generated_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Timestamp of most recent generated `inspections` occurrence. |
| `effective_from` | `DATE` | `NOT NULL` | — | — | Programme start date. |
| `effective_to` | `DATE` | `NULL` | `NULL` | `CHECK (effective_to IS NULL OR effective_to >= effective_from)` | Optional programme end date. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK` | `'draft'`, `'active'`, `'paused'`, `'retired'`, `'archived'`. |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Legal hold indicator. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_inspection_schedules (id)`. `Account-Safe Unique Key`: `uq_inspection_schedules_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `template_id` → `inspection_templates(id)` *(Hybrid FK + trigger)*; `(account_id, compliance_obligation_id)` → `compliance_obligations(account_id, id)`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, site_id, location_node_id)` → `location_nodes(account_id, site_id, id)` `[2B]`; `(account_id, site_id, asset_id)` → `assets(account_id, site_id, id)` `[2C]`; `(account_id, assigned_team_id)` → `teams(account_id, id)` `[2A]`; `(account_id, assigned_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, vendor_profile_id)` → `vendor_profiles(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_inspection_schedules_account_code` on `(account_id, lower(schedule_code)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `lead_time_days`, `grace_period_days`, `effective_to >= effective_from`, `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_inspection_schedules_next_due` on `(account_id, site_id, next_due_at) WHERE status = 'active' AND archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Hybrid Scope-Guard on `template_id` verifying `status = 'published'` before activating schedule; emit `audit_logs` on pause/retire of statutory schedules; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** `1:N` generator parent to `inspections` (T5); cleanly reconciles the Tables 1–22 sequence while eliminating multi-site schedule overload on `inspection_templates`. **Stage 3 RLS Scope Class:** `Account-Scoped (Site Scope)`.

---

#### Table 5: `facilityflow.inspections`
- **Disposition & Source:** `Modify` (`inspections` — removes duplicate unique index pair; binds Hybrid `template_id` [T2] + `inspection_schedule_id` [T4] + optional `compliance_obligation_id` [T8] & `work_order_id` `[2C]`; enforces same-site `location_node_id`/`asset_id`; adds cross-account attribution & soft-archive)
- **Business Purpose:** Scheduled or ad-hoc inspection execution instance bound to a specific published `inspection_templates` revision, capturing target scope, inspector assignment, execution timestamps, computed score/result, inspector declaration, independent review decision, and cross-account execution provenance.
- **Module & Domain:** M06 Inspections & Compliance — Domain 4 | **Target Milestone:** M4
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2G; Dictionary `inspections`; Starter SQL `inspections`; Pages `4.6.2` & `4.6.3`; Workflow 5.4.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_inspections`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account (Designated Data-Authority Account). |
| `inspection_number` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, lower(inspection_number)) WHERE archived_at IS NULL` | Account-unique human-readable inspection identifier (e.g., `INSP-2026-00412`). |
| `template_id` | `UUID` | `NOT NULL` | — | `FK` → `inspection_templates(id)` *(Hybrid FK + trigger)* | Published checklist template executed (Table 2). |
| `template_revision` | `INTEGER` | `NOT NULL` | — | `CHECK (template_revision >= 1)` | Snapshot of `inspection_templates.revision` locked at creation. |
| `inspection_schedule_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, inspection_schedule_id)` → `inspection_schedules` | Optional originating recurring programme (Table 4). |
| `compliance_obligation_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, compliance_obligation_id)` → `compliance_obligations` | Optional statutory obligation evidenced by this inspection (Table 8). |
| `work_order_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, work_order_id)` → `work_orders` `[2C]` | Optional linked maintenance work order (Page `4.5.9` Technician Workbench). |
| `site_id` | `UUID` | `NOT NULL` | — | `FK (account_id, site_id)` → `sites` `[2B]` | Target Site anchor. |
| `location_node_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id, location_node_id)` → `location_nodes` `[2B]` | Optional same-site physical location inspected. |
| `asset_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id, asset_id)` → `assets` `[2C]` | Optional same-site asset inspected. |
| `assigned_team_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, assigned_team_id)` → `teams` `[2A]` | Assigned inspection team. |
| `assigned_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, assigned_membership_id)` → `account_memberships` `[2A]` | Assigned internal inspector (replaces starter `assigned_user_id`). |
| `reviewer_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, reviewer_membership_id)` → `account_memberships` `[2A]` | Independent QA/Compliance reviewer. |
| `due_at` | `TIMESTAMPTZ` | `NOT NULL` | — | — | Required completion deadline. |
| `started_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Actual execution start timestamp. |
| `completed_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | `CHECK (completed_at IS NULL OR started_at IS NULL OR completed_at >= started_at)` | Submission/completion timestamp. |
| `score` | `NUMERIC(8,2)` | `NULL` | `NULL` | `CHECK (score IS NULL OR score >= 0)` | Calculated inspection score. |
| `result` | `VARCHAR(24)` | `NULL` | `NULL` | `CHECK` | `'pass'`, `'pass_with_observations'`, `'fail'`, `'critical_fail'`, `'incomplete'`, `'na'`. |
| `inspector_declaration` | `TEXT` | `NULL` | `NULL` | — | Signed/attested inspector compliance declaration. |
| `review_decision` | `VARCHAR(24)` | `NULL` | `NULL` | `CHECK` | `'pending'`, `'approved'`, `'rework_required'`, `'rejected'`. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'scheduled'` | `CHECK` | `'scheduled'`, `'in_progress'`, `'submitted'`, `'in_review'`, `'closed'`, `'cancelled'`, `'archived'`. |
| `executing_account_id` | `UUID` | `NULL` | `NULL` | Logical ref *(NO DB FK)* | Executing FM/Contractor Account when performed under a `Collaboration Grant`. |
| `collaboration_grant_id` | `UUID` | `NULL` | `NULL` | Logical ref *(NO DB FK)* | Active `Collaboration Grant` authorising cross-account execution. |
| `business_unit_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, business_unit_id)` → `business_units` `[2A]` | Responsible Business Unit. |
| `external_reference` | `VARCHAR(160)` | `NULL` | `NULL` | — | External statutory certificate / auditor reference. |
| `source_system` | `VARCHAR(80)` | `NULL` | `NULL` | — | Originating inspection tool/app. |
| `data_owner_user_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, data_owner_user_id)` → `account_memberships` `[2A]` | Data governance owner. |
| `record_classification` | `VARCHAR(40)` | `NULL` | `'internal'` | `CHECK` | `'public'`, `'internal'`, `'confidential'`, `'restricted'`. |
| `effective_from` | `DATE` | `NULL` | `NULL` | — | Certificate/inspection validity start date. |
| `effective_to` | `DATE` | `NULL` | `NULL` | `CHECK` | Certificate/inspection validity end date (`>= effective_from`). |
| `approval_state` | `VARCHAR(30)` | `NULL` | `'draft'` | `CHECK` | `'draft'`, `'pending_approval'`, `'approved'`, `'rejected'`, `'superseded'`. |
| `change_reason` | `TEXT` | `NULL` | `NULL` | — | Governance change justification. |
| `locked_by_user_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, locked_by_user_id)` → `account_memberships` `[2A]` | Active edit lock holder. |
| `locked_until` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Edit lock expiry. |
| `retention_policy_code` | `VARCHAR(50)` | `NULL` | `NULL` | — | Retention schedule code (`retention_policies` [T46]). |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Legal hold indicator. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_inspections (id)`. `Account-Safe Unique Key`: `uq_inspections_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `template_id` → `inspection_templates(id)` *(Hybrid FK + trigger)*; `(account_id, inspection_schedule_id)` → `inspection_schedules(account_id, id)`; `(account_id, compliance_obligation_id)` → `compliance_obligations(account_id, id)`; `(account_id, work_order_id)` → `work_orders(account_id, id)` `[2C]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, site_id, location_node_id)` → `location_nodes(account_id, site_id, id)` `[2B]`; `(account_id, site_id, asset_id)` → `assets(account_id, site_id, id)` `[2C]`; `(account_id, assigned_team_id)` → `teams(account_id, id)` `[2A]`; `(account_id, assigned_membership_id)`, `(account_id, reviewer_membership_id)`, `(account_id, data_owner_user_id)`, `(account_id, locked_by_user_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, business_unit_id)` → `business_units(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_inspections_account_number` on `(account_id, lower(inspection_number)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `template_revision >= 1`, `completed_at >= started_at`, `score >= 0`, `result`, `review_decision`, `status`, `(executing_account_id IS NULL) = (collaboration_grant_id IS NULL)`, `record_classification`, `approval_state`, `effective_to >= effective_from`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_inspections_due` on `(account_id, site_id, status, due_at) WHERE archived_at IS NULL`; `ix_inspections_asset` on `(account_id, asset_id, completed_at DESC) WHERE asset_id IS NOT NULL AND archived_at IS NULL`; `ix_inspections_obligation` on `(account_id, compliance_obligation_id, completed_at DESC) WHERE compliance_obligation_id IS NOT NULL`.
  - `Stage 4 Trigger Specs`: Hybrid Scope-Guard on `template_id` confirming `template_revision = inspection_templates.revision`; Workflow 5.4 gate blocking submission while required `inspection_template_items` lack responses or required evidence; emit `audit_logs` on `submitted`/`closed` transitions; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** `1:N` parent to `inspection_responses` (T6); feeds `corrective_actions` (T7) via polymorphic `source_type = 'inspection'` / `'inspection_response'` and evidences `compliance_obligations` (T8). **Stage 3 RLS Scope Class:** `Account-Scoped (Site Scope + Fail-Closed Collaboration Grant Extension)`.

---

#### Table 6: `facilityflow.inspection_responses`
- **Disposition & Source:** `Modify` (`inspection_responses` — backfills **Batch 2 missing `account_id`** `[2/10]` + audit/version/soft-archive per **FF-B2-023**; binds `template_item_id` [T3] via Hybrid FK + trigger and `evidence_document_id` → `documents` `[T60]`; enforces unique active response per inspection item)
- **Business Purpose:** Per-question response, quantitative observation, pass/fail result, finding severity, immediate containment note, and photographic/documentary evidence captured during an `inspections` execution.
- **Module & Domain:** M06 Inspections & Compliance — Domain 4 | **Target Milestone:** M4
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Mutable Business` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2G; Dictionary `inspection_responses`; Starter SQL `inspection_responses`; Batch 2 FF-B2-006 & FF-B2-023; Page `4.6.3`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_inspection_responses`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | **Backfilled per FF-B2-006 (`[2/10]`).** Owning FacilityFlow Account. |
| `inspection_id` | `UUID` | `NOT NULL` | — | `FK (account_id, inspection_id)` → `inspections` | Parent inspection execution (Table 5). |
| `template_item_id` | `UUID` | `NOT NULL` | — | `FK` → `inspection_template_items(id)` *(Hybrid + same-template trigger)* | Answered checklist item (Table 3). |
| `response_json` | `JSONB` | `NULL` | `NULL` | — | Structured answer payload (boolean, selected options, multi-value, signature ref). |
| `observed_value` | `VARCHAR(160)` | `NULL` | `NULL` | — | Normalized scalar reading or observed value for reporting/threshold checks. |
| `result` | `VARCHAR(24)` | `NOT NULL` | `'pending'` | `CHECK` | `'pending'`, `'pass'`, `'fail'`, `'critical_fail'`, `'observation'`, `'na'`. |
| `finding_severity` | `VARCHAR(20)` | `NULL` | `NULL` | `CHECK` | `'low'`, `'medium'`, `'high'`, `'critical'` (populated on fail/observation). |
| `finding_description` | `TEXT` | `NULL` | `NULL` | — | Non-conformance or defect narrative. |
| `immediate_control` | `TEXT` | `NULL` | `NULL` | — | Immediate make-safe action taken on site. |
| `comment` | `TEXT` | `NULL` | `NULL` | — | Additional inspector note. |
| `evidence_document_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, evidence_document_id)` → `documents` `[T60]` | Primary photographic or certificate evidence (Table 60). |
| `answered_by_user_id` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Answering actor identity (internal or cross-account inspector; replaces starter `answered_by`). |
| `answered_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Response capture timestamp. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'active'` | `CHECK` | `'active'`, `'superseded'`, `'archived'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_inspection_responses (id)`. `Account-Safe Unique Key`: `uq_inspection_responses_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, inspection_id)` → `inspections(account_id, id)`; `template_item_id` → `inspection_template_items(id)` *(Hybrid FK + trigger)*; `(account_id, evidence_document_id)` → `documents(account_id, id)` `[T60]`; `answered_by_user_id` & audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_insp_responses_unique_item` on `(account_id, inspection_id, template_item_id) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `result`, `finding_severity`, `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_insp_responses_inspection` on `(account_id, inspection_id, result) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Assert `inspection_template_items.template_id = inspections.template_id`; freeze edits once parent `inspections.status = 'closed'`; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Child of `inspections` (T5); failed responses trigger `corrective_actions` (T7) per Workflow 5.4. **Stage 3 RLS Scope Class:** `Account-Scoped (Inherits Parent Inspection & Collaboration Grant Scope)`.

---

#### Table 7: `facilityflow.corrective_actions`
- **Disposition & Source:** `Modify` (`corrective_actions` — closes **FF-B2-024** consolidating `owner_user_id`/`action_owner_user_id` → `owner_membership_id` & `due_at`/`action_due_at` → `due_at`; removes duplicate unique index pair; adds optional `work_order_id` `[2C]`, `compliance_obligation_id` [T8], `evidence_document_id` `[T60]`, independent verifier SoD, cross-account attribution, and soft-archive; resolves preserved Table 36 `incident_actions.corrective_action_id` `[T7]`)
- **Business Purpose:** Unified Corrective and Preventive Action (CAPA) remediation tracker raised from inspections, compliance obligations, risk assessments, incidents, audits, or work orders, enforcing evidence-backed closure and independent verification for high/critical findings.
- **Module & Domain:** M06 Inspections & Compliance — Domain 4 | **Target Milestone:** M4
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2G; Dictionary `corrective_actions`; Starter SQL `corrective_actions`; Preserved Table 36 (`incident_actions.corrective_action_id` `[T7]`); Batch 2 FF-B2-024 & §4B; Page `4.6.4`; Workflow 5.4.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_corrective_actions`) | Surrogate key *(referenced by preserved Table 36 `incident_actions.corrective_action_id` `[T7]`)*. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `action_number` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, lower(action_number)) WHERE archived_at IS NULL` | Account-unique CAPA identifier (e.g., `CAPA-2026-00189`). |
| `source_type` | `VARCHAR(40)` | `NOT NULL` | — | `CHECK` | `'inspection'`, `'inspection_response'`, `'compliance_obligation'`, `'risk_assessment'`, `'incident'`, `'work_order'`, `'audit'`, `'ad_hoc'`. |
| `source_id` | `UUID` | `NULL` | `NULL` | Validated polymorphic ref *(Stage 4 registry)* | Source record UUID matching `source_type` (`NULL` permitted only when `source_type = 'ad_hoc'`). |
| `compliance_obligation_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, compliance_obligation_id)` → `compliance_obligations` | Optional statutory obligation impacted by this finding (Table 8). |
| `work_order_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, work_order_id)` → `work_orders` `[2C]` | Optional linked remediation work order. |
| `site_id` | `UUID` | `NOT NULL` | — | `FK (account_id, site_id)` → `sites` `[2B]` | Target Site anchor. |
| `location_node_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id, location_node_id)` → `location_nodes` `[2B]` | Optional same-site physical location. |
| `asset_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id, asset_id)` → `assets` `[2C]` | Optional same-site Asset. |
| `severity` | `VARCHAR(20)` | `NOT NULL` | `'medium'` | `CHECK` | `'low'`, `'medium'`, `'high'`, `'critical'`. |
| `title` | `VARCHAR(200)` | `NOT NULL` | — | — | Concise remediation summary. |
| `description` | `TEXT` | `NOT NULL` | — | — | Full finding root-cause and required corrective action details. |
| `owner_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, owner_membership_id)` → `account_memberships` `[2A]` | Accountable action owner (consolidates starter `owner_user_id` & `action_owner_user_id` per FF-B2-024). |
| `owner_team_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, owner_team_id)` → `teams` `[2A]` | Optional responsible remediation team. |
| `due_at` | `TIMESTAMPTZ` | `NOT NULL` | — | — | Authoritative remediation deadline (consolidates starter `due_at` & `action_due_at` per FF-B2-024). |
| `completed_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Action completion timestamp prior to verification. |
| `verification_required` | `BOOLEAN` | `NOT NULL` | `true` | — | Requires independent QA/HSE verification prior to closure (Workflow 5.4). |
| `verified_by_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, verified_by_membership_id)` → `account_memberships` `[2A]` | Independent verifier (`verified_by_membership_id <> owner_membership_id` when `verification_required = true`). |
| `verified_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Verification sign-off timestamp. |
| `evidence_document_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, evidence_document_id)` → `documents` `[T60]` | Closure evidence document (Table 60). |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'open'` | `CHECK` | `'open'`, `'assigned'`, `'in_progress'`, `'awaiting_verification'`, `'closed'`, `'reopened'`, `'cancelled'`, `'archived'`. |
| `executing_account_id` | `UUID` | `NULL` | `NULL` | Logical ref *(NO DB FK)* | Executing FM/Contractor Account when delegated under a `Collaboration Grant`. |
| `collaboration_grant_id` | `UUID` | `NULL` | `NULL` | Logical ref *(NO DB FK)* | Active `Collaboration Grant` authorising cross-account remediation. |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Legal hold indicator. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_corrective_actions (id)`. `Account-Safe Unique Key`: `uq_corrective_actions_account_id_id (account_id, id)` *(referenced by Table 36 `[T7]`)*.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, compliance_obligation_id)` → `compliance_obligations(account_id, id)`; `(account_id, work_order_id)` → `work_orders(account_id, id)` `[2C]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, site_id, location_node_id)` → `location_nodes(account_id, site_id, id)` `[2B]`; `(account_id, site_id, asset_id)` → `assets(account_id, site_id, id)` `[2C]`; `(account_id, owner_membership_id)`, `(account_id, verified_by_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, owner_team_id)` → `teams(account_id, id)` `[2A]`; `(account_id, evidence_document_id)` → `documents(account_id, id)` `[T60]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_corrective_actions_account_number` on `(account_id, lower(action_number)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `source_type`, `(source_type = 'ad_hoc' OR source_id IS NOT NULL)`, `severity`, `status`, `(NOT verification_required OR verified_by_membership_id IS NULL OR owner_membership_id IS NULL OR verified_by_membership_id <> owner_membership_id)`, `(status <> 'closed' OR NOT verification_required OR (verified_by_membership_id IS NOT NULL AND verified_at IS NOT NULL))`, `(executing_account_id IS NULL) = (collaboration_grant_id IS NULL)`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_corrective_actions_due` on `(account_id, site_id, status, due_at) WHERE archived_at IS NULL`; `ix_corrective_actions_source` on `(account_id, source_type, source_id) WHERE source_id IS NOT NULL`; `ix_corrective_actions_owner` on `(account_id, owner_membership_id, status) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Validate `(account_id, source_type, source_id)` existence against the polymorphic entity registry (closing Batch 2 §4B); require closure evidence (`evidence_document_id` or linked `document_links`) before `status = 'closed'`; emit `audit_logs` on severity/status/verification changes; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Referenced by preserved Table 36 (`incident_actions.corrective_action_id` `[T7]`). Consolidates all M06/M11 findings into a single governed CAPA register. **Stage 3 RLS Scope Class:** `Account-Scoped (Site Scope + Fail-Closed Collaboration Grant Extension)`.

---

#### Table 8: `facilityflow.compliance_obligations`
- **Disposition & Source:** `Modify` (`compliance_obligations` — removes duplicate unique index pair; adds optional `portfolio_id` `[2B]`, `regulatory_authority`, `standard_reference`, `evidence_document_set_id` → `document_sets` [T62], `last_completed_at`, upgrades `owner_user_id` → `owner_membership_id` `[2A]`, and adds soft-archive)
- **Business Purpose:** Authoritative statutory, regulatory, insurance, and corporate compliance obligation register tracking recurring certification and inspection obligations across Property Portfolios, Sites, or Physical Location Nodes with due-date tracking and evidence-pack linkage.
- **Module & Domain:** M06 Inspections & Compliance — Domain 4 | **Target Milestone:** M4
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2G; Dictionary `compliance_obligations`; Starter SQL `compliance_obligations`; Page `4.6.5`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_compliance_obligations`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `obligation_code` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, lower(obligation_code)) WHERE archived_at IS NULL` | Account-unique compliance register code (e.g., `COMP-UK-LOLER-LON01`). |
| `title` | `VARCHAR(200)` | `NOT NULL` | — | — | Obligation title. |
| `description` | `TEXT` | `NULL` | `NULL` | — | Detailed statutory scope and non-compliance consequences. |
| `jurisdiction` | `VARCHAR(100)` | `NOT NULL` | — | — | Country/state/municipality regulatory jurisdiction (e.g., `UK-ENG`, `US-CA`, `EU`). |
| `regulatory_authority` | `VARCHAR(160)` | `NULL` | `NULL` | — | Enforcing regulator or certifying body (e.g., `HSE`, `OSHA`, `Local Fire Authority`). |
| `standard_reference` | `VARCHAR(160)` | `NULL` | `NULL` | — | Citation/regulation identifier (e.g., `LOLER 1998`, `F-Gas Regulation`, `ADA`). |
| `category` | `VARCHAR(60)` | `NOT NULL` | — | Lookup `compliance_category` (`enterprise_module_lookups`) | Compliance domain (`fire_safety`, `legionella`, `lifting_equipment`, `electrical_testing`, `pressure_systems`, `environmental`, `accessibility`). |
| `risk_criticality` | `VARCHAR(20)` | `NOT NULL` | `'high'` | `CHECK` | `'low'`, `'medium'`, `'high'`, `'critical'`. |
| `portfolio_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, portfolio_id)` → `property_portfolios` `[2B]` | Optional Portfolio-wide statutory obligation anchor. |
| `site_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id)` → `sites` `[2B]` | Optional Site anchor (mandatory when `location_node_id IS NOT NULL`). |
| `location_node_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id, location_node_id)` → `location_nodes` `[2B]` | Optional same-site physical location scope. |
| `frequency_rule` | `TEXT` | `NOT NULL` | — | — | Statutory recurrence cadence (RFC 5545 / interval rule). |
| `last_completed_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Most recent verified compliance completion timestamp. |
| `next_due_at` | `TIMESTAMPTZ` | `NOT NULL` | — | — | Next statutory compliance due timestamp. |
| `owner_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, owner_membership_id)` → `account_memberships` `[2A]` | Accountable compliance owner (replaces starter `owner_user_id`). |
| `evidence_document_set_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, evidence_document_set_id)` → `document_sets` | Optional statutory compliance evidence pack (Table 62). |
| `compliance_state` | `VARCHAR(24)` | `NOT NULL` | `'pending'` | `CHECK` | `'compliant'`, `'due_soon'`, `'overdue'`, `'non_compliant'`, `'exempt'`, `'pending'`. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'active'` | `CHECK` | `'draft'`, `'active'`, `'suspended'`, `'retired'`, `'archived'`. |
| `retention_policy_code` | `VARCHAR(50)` | `NULL` | `NULL` | — | Retention schedule code (`retention_policies` [T46]). |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Legal hold indicator. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_compliance_obligations (id)`. `Account-Safe Unique Key`: `uq_compliance_obligations_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, portfolio_id)` → `property_portfolios(account_id, id)` `[2B]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, site_id, location_node_id)` → `location_nodes(account_id, site_id, id)` `[2B]`; `(account_id, owner_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, evidence_document_set_id)` → `document_sets(account_id, id)`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_compliance_obligations_account_code` on `(account_id, lower(obligation_code)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `risk_criticality`, `compliance_state`, `status`, `(location_node_id IS NULL OR site_id IS NOT NULL)`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_compliance_obligations_due` on `(account_id, site_id, compliance_state, next_due_at) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Emit `audit_logs` on `compliance_state` or `next_due_at` overrides and exemption grants; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Referenced optionally by `inspection_schedules` (T4), `inspections` (T5), and `corrective_actions` (T7). **Stage 3 RLS Scope Class:** `Account-Scoped (Portfolio/Site Scope)`.

---

### Group D2 — Module 07: Inventory & Procurement (Tables 9–18)

> **Module 07 Scope Coverage:** Covers spare parts and consumables item catalogue, site-anchored storerooms, atomic stock balance projections, append-only inventory movement ledger (`inventory_transactions`, Table 12), purchase requisitions and lines, purchase orders and lines with multi-currency FX snapshots and optional contract linkage, and goods receiving with QA inspection controls. Satisfies five Package 2C forward FKs (`work_order_materials.inventory_item_id`, `storeroom_id`, `transaction_id`; `asset_financial_records.purchase_order_id`; `work_order_cost_lines.purchase_order_line_id`).

---

#### Table 9: `facilityflow.inventory_items`
- **Disposition & Source:** `Modify` (`inventory_items` — satisfies Package 2C forward FK `work_order_materials.inventory_item_id`; removes duplicate unique index pair; reconciles Batch 2 §2 #4 `substitute_item_id` self-FK + `substitute_item_id <> id`; upgrades `preferred_supplier_id` → `preferred_vendor_profile_id` `[2A]` & `standard_cost` to `NUMERIC(20,6)` + ISO 4217 `currency_code` with zero `'USD'` default; links `sds_document_id` → `documents` `[T60]`; adds soft-archive)
- **Business Purpose:** Master spare-parts, tools, consumables, and hazardous-material catalogue governing stocking thresholds, unit-of-measure conversions, serialization/lot/expiry tracking, SDS safety linkage, preferred vendor sourcing, and standard valuation costing.
- **Module & Domain:** M07 Inventory & Procurement — Domain 5 | **Target Milestone:** M5
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2H; Dictionary `inventory_items`; Starter SQL `inventory_items`; Package 2C `work_order_materials.inventory_item_id` (Table 40 `[2C]`); Batch 2 §2 #4; Page `4.7.1`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_inventory_items`) | Surrogate key *(satisfies `[2C]` `work_order_materials.inventory_item_id`)*. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `item_code` | `VARCHAR(80)` | `NOT NULL` | — | Partial `UQ` `(account_id, lower(item_code)) WHERE archived_at IS NULL` | Account-unique SKU / part number (aligns `FF-B2-031` canonical `VARCHAR(80)`). |
| `description` | `VARCHAR(240)` | `NOT NULL` | — | — | Standard part description. |
| `item_type` | `VARCHAR(30)` | `NOT NULL` | `'spare_part'` | `CHECK` | `'spare_part'`, `'consumable'`, `'tool'`, `'ppe'`, `'chemical'`, `'service_item'`, `'non_stock'`. |
| `category` | `VARCHAR(80)` | `NOT NULL` | — | Lookup `inventory_category` (`enterprise_module_lookups`) | Extensible commodity/part category (`hvac_spares`, `electrical`, `plumbing`, `filters`, `cleaning_supplies`). |
| `commodity_code` | `VARCHAR(40)` | `NULL` | `NULL` | — | UNSPSC / ERP commodity classification code. |
| `unit_of_measure` | `VARCHAR(24)` | `NOT NULL` | — | Lookup `inventory_uom` (`enterprise_module_lookups`) | Base stocking unit (`each`, `box`, `metre`, `litre`, `kg`, `pack`). |
| `purchase_uom` | `VARCHAR(24)` | `NULL` | `NULL` | Lookup `inventory_uom` (`enterprise_module_lookups`) | Default purchasing UOM when different from stocking UOM. |
| `issue_uom` | `VARCHAR(24)` | `NULL` | `NULL` | Lookup `inventory_uom` (`enterprise_module_lookups`) | Default work-order issue UOM. |
| `manufacturer` | `VARCHAR(160)` | `NULL` | `NULL` | — | OEM / manufacturer name. |
| `manufacturer_part_no` | `VARCHAR(120)` | `NULL` | `NULL` | — | OEM part number. |
| `preferred_vendor_profile_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, preferred_vendor_profile_id)` → `vendor_profiles` `[2A]` | Default approved supplier (replaces starter `preferred_supplier_id`). |
| `substitute_item_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, substitute_item_id)` → `inventory_items` | Optional approved drop-in substitute (`substitute_item_id <> id`; Batch 2 §2 #4). |
| `interchangeable_group` | `VARCHAR(80)` | `NULL` | `NULL` | — | Equivalent parts grouping code. |
| `serial_tracked` | `BOOLEAN` | `NOT NULL` | `false` | — | Requires individual serial numbers on receipt and issue. |
| `lot_tracked` | `BOOLEAN` | `NOT NULL` | `false` | — | Requires batch/lot numbers on receipt and issue. |
| `expiry_tracked` | `BOOLEAN` | `NOT NULL` | `false` | — | Tracks shelf-life expiration dates on receipts/stock. |
| `critical_spare` | `BOOLEAN` | `NOT NULL` | `false` | — | Flags mission-critical spares supporting critical assets. |
| `hazardous_material` | `BOOLEAN` | `NOT NULL` | `false` | — | Flags COSHH / HazMat regulated stock item. |
| `storage_hazard_class` | `VARCHAR(40)` | `NULL` | `NULL` | — | GHS / UN hazard class when `hazardous_material = true`. |
| `storage_conditions` | `VARCHAR(160)` | `NULL` | `NULL` | — | Environmental handling constraints (temperature, humidity, bunding). |
| `sds_document_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, sds_document_id)` → `documents` `[T60]` | Safety Data Sheet PDF/document (Table 60). |
| `country_of_origin` | `CHAR(2)` | `NULL` | `NULL` | `CHECK (country_of_origin IS NULL OR country_of_origin ~ '^[A-Z]{2}$')` | ISO 3166-1 alpha-2 country of origin. |
| `reorder_point` | `NUMERIC(18,4)` | `NULL` | `NULL` | `CHECK (reorder_point IS NULL OR reorder_point >= 0)` | Default reorder trigger quantity. |
| `reorder_quantity` | `NUMERIC(18,4)` | `NULL` | `NULL` | `CHECK (reorder_quantity IS NULL OR reorder_quantity > 0)` | Default replenishment order quantity. |
| `safety_stock` | `NUMERIC(18,4)` | `NULL` | `NULL` | `CHECK (safety_stock IS NULL OR safety_stock >= 0)` | Buffer safety stock quantity. |
| `min_quantity` | `NUMERIC(18,4)` | `NULL` | `NULL` | `CHECK (min_quantity IS NULL OR min_quantity >= 0)` | Target minimum stock quantity. |
| `max_quantity` | `NUMERIC(18,4)` | `NULL` | `NULL` | `CHECK (max_quantity IS NULL OR (max_quantity >= 0 AND (min_quantity IS NULL OR max_quantity >= min_quantity)))` | Target maximum stock quantity. |
| `lead_time_days` | `INTEGER` | `NULL` | `NULL` | `CHECK (lead_time_days IS NULL OR lead_time_days >= 0)` | Standard supplier procurement lead time (days). |
| `lead_time_variability_days` | `INTEGER` | `NULL` | `NULL` | `CHECK (lead_time_variability_days IS NULL OR lead_time_variability_days >= 0)` | Expected lead-time variance (days). |
| `currency_code` | `CHAR(3)` | `NOT NULL` | — | `CHECK (currency_code ~ '^[A-Z]{3}$')` *(2E `2E-MC-04`)* | ISO 4217 currency for `standard_cost` (zero `'USD'` default). |
| `standard_cost` | `NUMERIC(20,6)` | `NULL` | `NULL` | `CHECK (standard_cost IS NULL OR standard_cost >= 0)` | Standard unit valuation cost. |
| `valuation_method` | `VARCHAR(24)` | `NOT NULL` | `'weighted_average'` | `CHECK` | `'weighted_average'`, `'standard_cost'`, `'fifo'`, `'specific_identification'`. |
| `abc_class` | `CHAR(1)` | `NULL` | `NULL` | `CHECK (abc_class IS NULL OR abc_class IN ('A','B','C'))` | Inventory Pareto value/criticality class. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'active'` | `CHECK` | `'draft'`, `'active'`, `'obsolete'`, `'suspended'`, `'archived'`. |
| `business_unit_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, business_unit_id)` → `business_units` `[2A]` | Owning Business Unit. |
| `external_reference` | `VARCHAR(160)` | `NULL` | `NULL` | — | ERP / material master code. |
| `source_system` | `VARCHAR(80)` | `NULL` | `NULL` | — | Originating ERP/catalogue system. |
| `data_owner_user_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, data_owner_user_id)` → `account_memberships` `[2A]` | Data governance owner. |
| `record_classification` | `VARCHAR(40)` | `NULL` | `'internal'` | `CHECK` | `'public'`, `'internal'`, `'confidential'`, `'restricted'`. |
| `effective_from` | `DATE` | `NULL` | `NULL` | — | Catalogue effective start date. |
| `effective_to` | `DATE` | `NULL` | `NULL` | `CHECK` | Catalogue effective end date (`>= effective_from`). |
| `approval_state` | `VARCHAR(30)` | `NULL` | `'draft'` | `CHECK` | `'draft'`, `'pending_approval'`, `'approved'`, `'rejected'`, `'superseded'`. |
| `change_reason` | `TEXT` | `NULL` | `NULL` | — | Governance change justification. |
| `locked_by_user_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, locked_by_user_id)` → `account_memberships` `[2A]` | Active edit lock holder. |
| `locked_until` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Edit lock expiry. |
| `retention_policy_code` | `VARCHAR(50)` | `NULL` | `NULL` | — | Retention schedule code (`retention_policies` [T46]). |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Legal hold indicator. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_inventory_items (id)`. `Account-Safe Unique Key`: `uq_inventory_items_account_id_id (account_id, id)` *(satisfies `[2C]` `work_order_materials.inventory_item_id`)*.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, preferred_vendor_profile_id)` → `vendor_profiles(account_id, id)` `[2A]`; `(account_id, substitute_item_id)` → `inventory_items(account_id, id)`; `(account_id, sds_document_id)` → `documents(account_id, id)` `[T60]`; `(account_id, business_unit_id)` → `business_units(account_id, id)` `[2A]`; `(account_id, data_owner_user_id)`, `(account_id, locked_by_user_id)` → `account_memberships(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_inventory_items_account_code` on `(account_id, lower(item_code)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `item_type`, `substitute_item_id IS NULL OR substitute_item_id <> id`, `currency_code ~ '^[A-Z]{3}$'`, `country_of_origin`, non-negative quantities/lead times/cost, `max_quantity >= min_quantity`, `valuation_method`, `abc_class`, `status`, `record_classification`, `approval_state`, `effective_to >= effective_from`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_inventory_items_cat_status` on `(account_id, category, status) WHERE archived_at IS NULL`; `ix_inventory_items_vendor` on `(account_id, preferred_vendor_profile_id) WHERE preferred_vendor_profile_id IS NOT NULL`.
  - `Stage 4 Trigger Specs`: Require `sds_document_id IS NOT NULL` when `hazardous_material = true` and `status = 'active'` (configurable account policy); reject archiving items with non-zero `inventory_balances.on_hand`; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Satisfies Package 2C forward FK `work_order_materials.inventory_item_id` (Table 40 `[2C]`). `1:N` to `inventory_balances` (T11), `inventory_transactions` (T12), `requisition_lines` (T14), `purchase_order_lines` (T16). **Stage 3 RLS Scope Class:** `Account-Scoped (Inventory/Procurement Role Controls)`.

---

#### Table 10: `facilityflow.storerooms`
- **Disposition & Source:** `Modify` (`storerooms` — satisfies Package 2C forward FK `work_order_materials.storeroom_id`; removes duplicate unique index pair; enforces same-site `(account_id, site_id, location_node_id)` `[2B]`; upgrades `manager_user_id` → `manager_membership_id` `[2A]`; adds `is_quarantine_store`, `is_mobile_van`, and soft-archive)
- **Business Purpose:** Physical or mobile stockroom facility anchored to a Site (and optional same-site Building/Floor/Zone/Space/Room) holding inventory stock balances and serving as source/destination for inventory transactions and goods receipts.
- **Module & Domain:** M07 Inventory & Procurement — Domain 5 | **Target Milestone:** M5
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2H; Dictionary `storerooms`; Starter SQL `storerooms`; Package 2C `work_order_materials.storeroom_id` (Table 40 `[2C]`); Page `4.7.2`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_storerooms`) | Surrogate key *(satisfies `[2C]` `work_order_materials.storeroom_id`)*. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `site_id` | `UUID` | `NOT NULL` | — | `FK (account_id, site_id)` → `sites` `[2B]` | Host Site anchor. |
| `location_node_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id, location_node_id)` → `location_nodes` `[2B]` | Optional exact same-site Room/Space hosting the storeroom. |
| `store_code` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, lower(store_code)) WHERE archived_at IS NULL` | Account-unique storeroom identifier (e.g., `STR-LON01-MAIN`). |
| `name` | `VARCHAR(160)` | `NOT NULL` | — | — | Descriptive storeroom title. |
| `manager_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, manager_membership_id)` → `account_memberships` `[2A]` | Responsible storekeeper/manager (replaces starter `manager_user_id`). |
| `cost_centre_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, cost_centre_id)` → `cost_centres` `[2A]` | Default inventory valuation cost centre. |
| `is_quarantine_store` | `BOOLEAN` | `NOT NULL` | `false` | — | Designates QA hold/quarantine stockroom blocked from direct WO issue. |
| `is_mobile_van` | `BOOLEAN` | `NOT NULL` | `false` | — | Designates mobile technician van stockroom. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'active'` | `CHECK` | `'active'`, `'inactive'`, `'closed'`, `'archived'`. |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Legal hold indicator. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_storerooms (id)`. `Account-Safe Unique Key`: `uq_storerooms_account_id_id (account_id, id)` *(satisfies `[2C]` `work_order_materials.storeroom_id`)*.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, site_id, location_node_id)` → `location_nodes(account_id, site_id, id)` `[2B]`; `(account_id, manager_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, cost_centre_id)` → `cost_centres(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_storerooms_account_code` on `(account_id, lower(store_code)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_storerooms_site_status` on `(account_id, site_id, status) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Prevent closing/archiving storerooms with non-zero `inventory_balances.on_hand` or `reserved > 0`; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Satisfies Package 2C forward FK `work_order_materials.storeroom_id` (Table 40 `[2C]`). `1:N` to `inventory_balances` (T11), `inventory_transactions` (T12), and `goods_receipts` (T17). **Stage 3 RLS Scope Class:** `Account-Scoped (Site Scope)`.

---

#### Table 11: `facilityflow.inventory_balances`
- **Disposition & Source:** `Modify` (`inventory_balances` — atomic materialized balance projection maintained strictly from append-only `inventory_transactions` [T12]; upgrades `average_unit_cost` to `NUMERIC(20,6)` + ISO 4217 `currency_code` with zero `'USD'` default; enforces `available = on_hand - reserved`, account-scoped bin/item uniqueness, and soft-archive)
- **Business Purpose:** Real-time transactional stock position per `(storeroom_id, bin_code, inventory_item_id)` tracking on-hand, reserved, available, on-order quantities, and weighted-average unit valuation cost — updated atomically only through posted `inventory_transactions` (T12) or reservation/PO workflow transactions.
- **Module & Domain:** M07 Inventory & Procurement — Domain 5 | **Target Milestone:** M5
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Mutable Business` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2H; Dictionary `inventory_balances`; Starter SQL `inventory_balances` (L4191 atomic projection note); Page `4.7.2`; Workflow 5.5.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_inventory_balances`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `storeroom_id` | `UUID` | `NOT NULL` | — | `FK (account_id, storeroom_id)` → `storerooms`; Partial `UQ` | Host storeroom (Table 10). |
| `bin_code` | `VARCHAR(60)` | `NOT NULL` | `''` | Partial `UQ` `(account_id, storeroom_id, lower(bin_code), inventory_item_id)` | Normalized bin/shelf location (`''` = storeroom default bin; eliminates `COALESCE` null-key pitfalls). |
| `inventory_item_id` | `UUID` | `NOT NULL` | — | `FK (account_id, inventory_item_id)` → `inventory_items`; Partial `UQ` | Stocked catalogue item (Table 9). |
| `on_hand` | `NUMERIC(18,4)` | `NOT NULL` | `0` | `CHECK (on_hand >= 0)` | Physical stock quantity currently on hand (updated atomically from T12). |
| `reserved` | `NUMERIC(18,4)` | `NOT NULL` | `0` | `CHECK (reserved >= 0 AND reserved <= on_hand)` | Quantity soft-reserved for approved work orders/transfers. |
| `available` | `NUMERIC(18,4)` | `NOT NULL` | `0` | `CHECK (available = on_hand - reserved AND available >= 0)` | Unencumbered quantity available for immediate issue/reservation. |
| `on_order` | `NUMERIC(18,4)` | `NOT NULL` | `0` | `CHECK (on_order >= 0)` | Open quantity on approved/issued Purchase Orders awaiting receipt. |
| `currency_code` | `CHAR(3)` | `NOT NULL` | — | `CHECK (currency_code ~ '^[A-Z]{3}$')` *(2E `2E-MC-04`)* | ISO 4217 stock valuation currency (zero `'USD'` default). |
| `average_unit_cost` | `NUMERIC(20,6)` | `NOT NULL` | `0` | `CHECK (average_unit_cost >= 0)` | Weighted-average unit cost per stocking UOM. |
| `last_counted_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Timestamp of most recent cycle count / stocktake reconciliation. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'active'` | `CHECK` | `'active'`, `'frozen_for_count'`, `'inactive'`, `'archived'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version (row-level `FOR UPDATE` locking during T12 posting). |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_inventory_balances (id)`. `Account-Safe Unique Key`: `uq_inventory_balances_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, storeroom_id)` → `storerooms(account_id, id)`; `(account_id, inventory_item_id)` → `inventory_items(account_id, id)`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_inventory_balances_store_bin_item` on `(account_id, storeroom_id, lower(bin_code), inventory_item_id) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `on_hand >= 0`, `reserved >= 0`, `reserved <= on_hand`, `available = on_hand - reserved`, `on_order >= 0`, `currency_code ~ '^[A-Z]{3}$'`, `average_unit_cost >= 0`, `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_inventory_balances_item` on `(account_id, inventory_item_id, storeroom_id) WHERE archived_at IS NULL`; `ix_inventory_balances_low_stock` on `(account_id, storeroom_id, available) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Block direct arbitrary mutations to `on_hand` outside the atomic `inventory_transactions` (T12) posting function; reject archiving rows where `on_hand > 0 OR reserved > 0 OR on_order > 0`; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Materialized operational stock balance derived strictly from append-only `inventory_transactions` (T12). **Stage 3 RLS Scope Class:** `Account-Scoped (Storeroom Site Scope)`.

---

#### Table 12: `facilityflow.inventory_transactions`
- **Disposition & Source:** `Modify` (`inventory_transactions` — satisfies Package 2C forward FK `work_order_materials.transaction_id`; closes **FF-B2-014** by removing contradictory mutable columns `updated_at`/`updated_by`/`version` and enforcing true **Append-Only Ledger** with `BEFORE UPDATE OR DELETE` immutability trigger; upgrades `unit_cost` & `total_cost` to `NUMERIC(20,6)` + ISO 4217 `currency_code` + reporting FX snapshot `NUMERIC(18,8)`; adds `bin_code`, `goods_receipt_line_id` [T18], and `expiry_date`)
- **Business Purpose:** Tamper-evident, strictly append-only stock movement ledger recording every receipt, work-order issue, return, inter-storeroom transfer, cycle-count adjustment, scrap, and posted reversal — serving as the single accounting source of truth for `inventory_balances` (T11) and maintenance material cost lineage.
- **Module & Domain:** M07 Inventory & Procurement — Domain 5 | **Target Milestone:** M5
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Append-Only Ledger` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2H; Dictionary `inventory_transactions`; Starter SQL `inventory_transactions`; Package 2C `work_order_materials.transaction_id` (Table 40 `[2C]`); Batch 2 FF-B2-014; Page `4.7.3`; Workflow 5.5.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_inventory_transactions`) | Immutable ledger entry UUID *(satisfies `[2C]` `work_order_materials.transaction_id`)*. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `transaction_number` | `VARCHAR(60)` | `NOT NULL` | — | `UQ` `(account_id, lower(transaction_number))` | Account-unique sequential stock movement reference (e.g., `INVTX-2026-00981`). |
| `transaction_type` | `VARCHAR(30)` | `NOT NULL` | — | `CHECK` | `'receipt'`, `'issue_to_wo'`, `'return_from_wo'`, `'transfer_out'`, `'transfer_in'`, `'adjustment_in'`, `'adjustment_out'`, `'scrap'`, `'reversal'`. |
| `inventory_item_id` | `UUID` | `NOT NULL` | — | `FK (account_id, inventory_item_id)` → `inventory_items` | Stock item moved (Table 9). |
| `from_storeroom_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, from_storeroom_id)` → `storerooms` | Source storeroom (Table 10; mandatory for issues/transfers-out/adjustments-out/scrap). |
| `from_bin_code` | `VARCHAR(60)` | `NULL` | `NULL` | — | Source bin code when `from_storeroom_id IS NOT NULL`. |
| `to_storeroom_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, to_storeroom_id)` → `storerooms` | Destination storeroom (Table 10; mandatory for receipts/returns/transfers-in/adjustments-in). |
| `to_bin_code` | `VARCHAR(60)` | `NULL` | `NULL` | — | Destination bin code when `to_storeroom_id IS NOT NULL`. |
| `quantity` | `NUMERIC(18,4)` | `NOT NULL` | — | `CHECK (quantity > 0)` | Strictly positive transaction quantity (direction governed by `transaction_type` and `from`/`to` storerooms). |
| `currency_code` | `CHAR(3)` | `NOT NULL` | — | `CHECK (currency_code ~ '^[A-Z]{3}$')` *(2E `2E-MC-04`)* | ISO 4217 transaction currency (zero `'USD'` default). |
| `unit_cost` | `NUMERIC(20,6)` | `NOT NULL` | — | `CHECK (unit_cost >= 0)` | Unit valuation cost at posting time. |
| `total_cost` | `NUMERIC(20,6)` | `NOT NULL` | — | `CHECK (total_cost >= 0)` | Total transaction valuation (`ROUND(quantity * unit_cost, minor_unit)` on posting). |
| `reporting_currency_code` | `CHAR(3)` | `NULL` | `NULL` | `CHECK (reporting_currency_code IS NULL OR reporting_currency_code ~ '^[A-Z]{3}$')` *(2E `2E-MC-04`)* | Optional Account base/reporting currency when transaction currency differs. |
| `exchange_rate` | `NUMERIC(18,8)` | `NULL` | `NULL` | `CHECK (exchange_rate IS NULL OR exchange_rate > 0)` | Immutable posting FX rate snapshot. |
| `reporting_total_cost` | `NUMERIC(20,6)` | `NULL` | `NULL` | `CHECK (reporting_total_cost IS NULL OR reporting_total_cost >= 0)` | Converted valuation in `reporting_currency_code`. |
| `work_order_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, work_order_id)` → `work_orders` `[2C]` | Optional linked maintenance work order (for issues/returns). |
| `purchase_order_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, purchase_order_id)` → `purchase_orders` | Optional linked Purchase Order (Table 15). |
| `goods_receipt_line_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, goods_receipt_line_id)` → `goods_receipt_lines` | Optional originating Goods Receipt line (Table 18 — single directional FK, zero cycle). |
| `lot_number` | `VARCHAR(80)` | `NULL` | `NULL` | — | Batch/lot identifier (mandatory when `inventory_items.lot_tracked = true`). |
| `serial_number` | `VARCHAR(120)` | `NULL` | `NULL` | — | Serial number (mandatory when `inventory_items.serial_tracked = true`). |
| `expiry_date` | `DATE` | `NULL` | `NULL` | — | Shelf-life expiry date (mandatory when `inventory_items.expiry_tracked = true`). |
| `reason_code` | `VARCHAR(60)` | `NULL` | `NULL` | Lookup `inventory_reason_code` (`enterprise_module_lookups`) | Adjustment/scrap/reversal justification code. |
| `reversal_of_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, reversal_of_id)` → `inventory_transactions` | Original transaction reversed (`reversal_of_id <> id`; mandatory when `transaction_type = 'reversal'`). |
| `notes` | `TEXT` | `NULL` | `NULL` | — | Operational posting note. |
| `posted_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Immutable accounting posting timestamp. |
| `posted_by_user_id` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Posting actor identity (replaces starter `posted_by`). |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Immutable insert timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. *(Append-Only: strictly OMITS `updated_at`, `updated_by`, `archived_at`, `archived_by`, `version`)* |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_inventory_transactions (id)`. `Account-Safe Unique Key`: `uq_inventory_transactions_account_id_id (account_id, id)` *(satisfies `[2C]` `work_order_materials.transaction_id`)*.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, inventory_item_id)` → `inventory_items(account_id, id)`; `(account_id, from_storeroom_id)`, `(account_id, to_storeroom_id)` → `storerooms(account_id, id)`; `(account_id, work_order_id)` → `work_orders(account_id, id)` `[2C]`; `(account_id, purchase_order_id)` → `purchase_orders(account_id, id)`; `(account_id, goods_receipt_line_id)` → `goods_receipt_lines(account_id, id)`; `(account_id, reversal_of_id)` → `inventory_transactions(account_id, id)`; `posted_by_user_id` & `created_by` → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Unique Indexes`: `ux_inv_tx_account_number` on `(account_id, lower(transaction_number))`; `ux_inv_tx_single_reversal` on `(account_id, reversal_of_id) WHERE reversal_of_id IS NOT NULL` *(prevents double-reversing the same posted movement)*.
  - `CHECK Constraints`: `transaction_type`, `quantity > 0`, `from_storeroom_id IS NOT NULL OR to_storeroom_id IS NOT NULL`, `from_storeroom_id IS DISTINCT FROM to_storeroom_id`, `currency_code ~ '^[A-Z]{3}$'`, non-negative costs, `(reporting_currency_code IS NULL) = (exchange_rate IS NULL) AND (reporting_currency_code IS NULL) = (reporting_total_cost IS NULL)`, `(transaction_type = 'reversal') = (reversal_of_id IS NOT NULL)`, `reversal_of_id IS NULL OR reversal_of_id <> id`.
  - `Performance Indexes`: `ix_inv_tx_item_time` on `(account_id, inventory_item_id, posted_at DESC)`; `ix_inv_tx_wo` on `(account_id, work_order_id) WHERE work_order_id IS NOT NULL`; `ix_inv_tx_grl` on `(account_id, goods_receipt_line_id) WHERE goods_receipt_line_id IS NOT NULL`.
  - `Stage 4 Trigger Specs`: **Strict `BEFORE UPDATE OR DELETE` immutability trigger (`RAISE EXCEPTION`)** closing **FF-B2-014**; atomic `AFTER INSERT` balance-projection function locking `inventory_balances` `FOR UPDATE`, updating `on_hand`/`available`/`average_unit_cost`, and rejecting negative stock; enforce lot/serial/expiry requirements from `inventory_items`; reject issues from `is_quarantine_store = true`.
- **Relationships & Audit Notes:** Satisfies Package 2C forward FK `work_order_materials.transaction_id` (Table 40 `[2C]`). Authoritative ledger feeding `inventory_balances` (T11). **Stage 3 RLS Scope Class:** `Account-Scoped Append-Only (INSERT + SELECT Only; Storeroom Site Scope)`.

---

#### Table 13: `facilityflow.purchase_requisitions`
- **Disposition & Source:** `Modify` (`purchase_requisitions` — removes duplicate unique index pair; upgrades `requester_user_id` → `requester_membership_id` `[2A]`, `cost_centre` string → `cost_centre_id` `[2A]`, `currency`/`estimated_total` → ISO 4217 `currency_code` + `NUMERIC(20,6)` with zero `'USD'` default; adds `approval_policy_id` [T51], optional `project_id` [T23], `approved_by_membership_id` with SoD, and soft-archive)
- **Business Purpose:** Internal procurement request raised from stock reorder thresholds, work-order material needs, or capital project scopes, routed through value/site/category approval policies before purchase order conversion.
- **Module & Domain:** M07 Inventory & Procurement — Domain 5 | **Target Milestone:** M5
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2H; Dictionary `purchase_requisitions`; Starter SQL `purchase_requisitions`; Page `4.7.4`; Workflow 5.5.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_purchase_requisitions`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `pr_number` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, lower(pr_number)) WHERE archived_at IS NULL` | Account-unique requisition number (e.g., `PR-2026-01402`). |
| `requester_membership_id` | `UUID` | `NOT NULL` | — | `FK (account_id, requester_membership_id)` → `account_memberships` `[2A]` | Internal requesting user (replaces starter `requester_user_id`). |
| `site_id` | `UUID` | `NOT NULL` | — | `FK (account_id, site_id)` → `sites` `[2B]` | Delivery / requesting Site anchor. |
| `business_unit_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, business_unit_id)` → `business_units` `[2A]` | Requesting Business Unit. |
| `cost_centre_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, cost_centre_id)` → `cost_centres` `[2A]` | Chargeable Cost Centre (replaces starter `cost_centre` text). |
| `project_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, project_id)` → `projects` | Optional capital project scope (Table 23). |
| `approval_policy_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, approval_policy_id)` → `approval_policies` | Governing procurement approval policy (Table 51). |
| `needed_by` | `DATE` | `NOT NULL` | — | — | Required delivery date. |
| `justification` | `TEXT` | `NOT NULL` | — | — | Business justification for expenditure. |
| `currency_code` | `CHAR(3)` | `NOT NULL` | — | `CHECK (currency_code ~ '^[A-Z]{3}$')` *(2E `2E-MC-04`)* | ISO 4217 requisition currency (zero `'USD'` default; replaces starter `currency`). |
| `estimated_total` | `NUMERIC(20,6)` | `NOT NULL` | `0` | `CHECK (estimated_total >= 0)` | Sum of `requisition_lines.line_estimated_total` in `currency_code`. |
| `submitted_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Formal submission timestamp for approval routing. |
| `approved_by_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, approved_by_membership_id)` → `account_memberships` `[2A]` | Final approver (`approved_by_membership_id <> requester_membership_id` SoD). |
| `approved_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Final approval timestamp. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK` | `'draft'`, `'submitted'`, `'in_approval'`, `'approved'`, `'rejected'`, `'converted_to_po'`, `'cancelled'`, `'archived'`. |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Legal hold indicator. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_purchase_requisitions (id)`. `Account-Safe Unique Key`: `uq_purchase_requisitions_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, requester_membership_id)`, `(account_id, approved_by_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, business_unit_id)` → `business_units(account_id, id)` `[2A]`; `(account_id, cost_centre_id)` → `cost_centres(account_id, id)` `[2A]`; `(account_id, project_id)` → `projects(account_id, id)`; `(account_id, approval_policy_id)` → `approval_policies(account_id, id)`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_purchase_requisitions_account_number` on `(account_id, lower(pr_number)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `currency_code ~ '^[A-Z]{3}$'`, `estimated_total >= 0`, `approved_by_membership_id IS NULL OR approved_by_membership_id <> requester_membership_id`, `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_purchase_requisitions_site_status` on `(account_id, site_id, status, needed_by) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Recompute `estimated_total` from active `requisition_lines` (T14); freeze lines/currency once `status IN ('submitted','in_approval','approved','converted_to_po')`; emit `audit_logs` on approval/rejection; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** `1:N` to `requisition_lines` (T14); referenced optionally by `purchase_orders.requisition_id` (T15). **Stage 3 RLS Scope Class:** `Account-Scoped (Site & Procurement Role Scope)`.

---

#### Table 14: `facilityflow.requisition_lines`
- **Disposition & Source:** `Modify` (`requisition_lines` — backfills **Batch 2 missing `account_id`** `[3/10]` + audit/version/soft-archive per **FF-B2-023**; adds `site_id` for same-site `location_node_id` `[2B]`; upgrades pricing to `NUMERIC(20,6)` + `currency_code`; links optional `inventory_item_id` [T9], `work_order_id` `[2C]`, and `cost_centre_id` `[2A]`)
- **Business Purpose:** Individual item or service demand line inside a `purchase_requisitions` header specifying requested quantity, UOM, estimated unit/extended cost, optional catalogue item, work order, delivery location, and GL/cost-centre coding.
- **Module & Domain:** M07 Inventory & Procurement — Domain 5 | **Target Milestone:** M5
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Mutable Business` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2H; Dictionary `requisition_lines`; Starter SQL `requisition_lines`; Batch 2 FF-B2-006 & FF-B2-023; Page `4.7.4`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_requisition_lines`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | **Backfilled per FF-B2-006 (`[3/10]`).** Owning FacilityFlow Account. |
| `requisition_id` | `UUID` | `NOT NULL` | — | `FK (account_id, requisition_id)` → `purchase_requisitions` | Parent Purchase Requisition (Table 13). |
| `line_no` | `INTEGER` | `NOT NULL` | — | `CHECK (line_no >= 1)`; Partial `UQ` `(account_id, requisition_id, line_no) WHERE archived_at IS NULL` | Sequential line number within requisition. |
| `inventory_item_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, inventory_item_id)` → `inventory_items` | Optional catalogue item (Table 9; `NULL` for free-text/service lines). |
| `description` | `VARCHAR(300)` | `NOT NULL` | — | — | Requested item or service description. |
| `quantity` | `NUMERIC(18,4)` | `NOT NULL` | — | `CHECK (quantity > 0)` | Requested quantity. |
| `unit_of_measure` | `VARCHAR(24)` | `NOT NULL` | — | Lookup `inventory_uom` (`enterprise_module_lookups`) | Ordering unit of measure. |
| `currency_code` | `CHAR(3)` | `NOT NULL` | — | `CHECK (currency_code ~ '^[A-Z]{3}$')` *(2E `2E-MC-04`)* | ISO 4217 currency (must match parent `purchase_requisitions.currency_code` via Stage 4 trigger). |
| `estimated_unit_price` | `NUMERIC(20,6)` | `NOT NULL` | `0` | `CHECK (estimated_unit_price >= 0)` | Estimated unit price. |
| `line_estimated_total` | `NUMERIC(20,6)` | `NOT NULL` | `0` | `CHECK (line_estimated_total >= 0)` | Extended estimated line amount. |
| `site_id` | `UUID` | `NOT NULL` | — | `FK (account_id, site_id)` → `sites` `[2B]` | Delivery Site anchor (matches parent PR site). |
| `location_node_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id, location_node_id)` → `location_nodes` `[2B]` | Optional same-site delivery location. |
| `work_order_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, work_order_id)` → `work_orders` `[2C]` | Optional linked maintenance work order. |
| `cost_centre_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, cost_centre_id)` → `cost_centres` `[2A]` | Line-level cost centre override. |
| `gl_account` | `VARCHAR(60)` | `NULL` | `NULL` | — | General Ledger account code for ERP sync. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'open'` | `CHECK` | `'open'`, `'ordered'`, `'cancelled'`, `'archived'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_requisition_lines (id)`. `Account-Safe Unique Key`: `uq_requisition_lines_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, requisition_id)` → `purchase_requisitions(account_id, id)`; `(account_id, inventory_item_id)` → `inventory_items(account_id, id)`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, site_id, location_node_id)` → `location_nodes(account_id, site_id, id)` `[2B]`; `(account_id, work_order_id)` → `work_orders(account_id, id)` `[2C]`; `(account_id, cost_centre_id)` → `cost_centres(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_requisition_lines_pr_line_no` on `(account_id, requisition_id, line_no) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `line_no >= 1`, `quantity > 0`, `currency_code ~ '^[A-Z]{3}$'`, non-negative amounts, `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_requisition_lines_wo` on `(account_id, work_order_id) WHERE work_order_id IS NOT NULL`; `ix_requisition_lines_item` on `(account_id, inventory_item_id) WHERE inventory_item_id IS NOT NULL`.
  - `Stage 4 Trigger Specs`: Enforce `currency_code = parent.currency_code`; recompute parent `purchase_requisitions.estimated_total`; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Child of `purchase_requisitions` (T13); referenced optionally by `purchase_order_lines.requisition_line_id` (T16). **Stage 3 RLS Scope Class:** `Account-Scoped (Inherits Parent Requisition Scope)`.

---

#### Table 15: `facilityflow.purchase_orders`
- **Disposition & Source:** `Modify` (`purchase_orders` — satisfies Package 2C forward FK `asset_financial_records.purchase_order_id`; removes duplicate unique index pair; re-keys `supplier_id` → `vendor_profile_id` `[2A]`; keeps `contract_id` `[2A]` nullable; upgrades all monetary columns to `NUMERIC(20,6)` + ISO 4217 `currency_code` + reporting FX snapshot `NUMERIC(18,8)` with zero `'USD'` default; adds `po_revision`, `buyer_membership_id`, `approved_by_membership_id` SoD, optional `project_id` [T23], and soft-archive)
- **Business Purpose:** Binding commercial commitment issued to a supplier (`vendor_profiles` `[2A]`) for goods or services, maintaining revision history, multi-currency financial totals with base-currency FX snapshots, optional contract/requisition/project linkage, and approval segregation of duties.
- **Module & Domain:** M07 Inventory & Procurement — Domain 5 | **Target Milestone:** M5
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None` *(optional nullable `contract_id` → `contracts` `[2A]`)*
- **Source References:** Stage 1 §2H; Dictionary `purchase_orders`; Starter SQL `purchase_orders`; Package 2C `asset_financial_records.purchase_order_id` (Table 24 `[2C]`); Page `4.7.5`; Workflow 5.5.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_purchase_orders`) | Surrogate key *(satisfies `[2C]` `asset_financial_records.purchase_order_id`)*. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `po_number` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, lower(po_number)) WHERE archived_at IS NULL` | Account-unique Purchase Order number (e.g., `PO-2026-00891`). |
| `po_revision` | `INTEGER` | `NOT NULL` | `1` | `CHECK (po_revision >= 1)` | Formal PO amendment revision counter (Workflow 5.5). |
| `vendor_profile_id` | `UUID` | `NOT NULL` | — | `FK (account_id, vendor_profile_id)` → `vendor_profiles` `[2A]` | Issuing vendor/supplier (replaces starter `supplier_id`). |
| `contract_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, contract_id)` → `contracts` `[2A]` | Optional governing supplier/framework contract (works when Contract Mgmt disabled). |
| `requisition_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, requisition_id)` → `purchase_requisitions` | Optional originating Purchase Requisition (Table 13). |
| `project_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, project_id)` → `projects` | Optional linked Capital Works Project (Table 23). |
| `site_id` | `UUID` | `NOT NULL` | — | `FK (account_id, site_id)` → `sites` `[2B]` | Primary delivery/billing Site anchor. |
| `buyer_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, buyer_membership_id)` → `account_memberships` `[2A]` | Accountable procurement buyer preparing the PO. |
| `approved_by_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, approved_by_membership_id)` → `account_memberships` `[2A]` | Final PO approver (`approved_by_membership_id <> buyer_membership_id` SoD; replaces starter `approved_by`). |
| `order_date` | `DATE` | `NOT NULL` | — | — | PO issue/order date. |
| `expected_date` | `DATE` | `NULL` | `NULL` | `CHECK (expected_date IS NULL OR expected_date >= order_date)` | Expected supplier delivery date. |
| `currency_code` | `CHAR(3)` | `NOT NULL` | — | `CHECK (currency_code ~ '^[A-Z]{3}$')` *(2E `2E-MC-04`)* | ISO 4217 PO transaction currency (zero `'USD'` default; replaces starter `currency`). |
| `subtotal` | `NUMERIC(20,6)` | `NOT NULL` | `0` | `CHECK (subtotal >= 0)` | Sum of active PO line net amounts. |
| `tax_total` | `NUMERIC(20,6)` | `NOT NULL` | `0` | `CHECK (tax_total >= 0)` | Sum of active PO line tax amounts. |
| `total` | `NUMERIC(20,6)` | `NOT NULL` | `0` | `CHECK (total >= 0 AND total = subtotal + tax_total)` | Gross PO commitment total in `currency_code`. |
| `reporting_currency_code` | `CHAR(3)` | `NULL` | `NULL` | `CHECK (reporting_currency_code IS NULL OR reporting_currency_code ~ '^[A-Z]{3}$')` *(2E `2E-MC-04`)* | Account base/reporting currency when PO currency differs. |
| `exchange_rate` | `NUMERIC(18,8)` | `NULL` | `NULL` | `CHECK (exchange_rate IS NULL OR exchange_rate > 0)` | Locked commitment FX rate snapshot on issuance. |
| `exchange_rate_date` | `DATE` | `NULL` | `NULL` | — | Effective date of FX snapshot. |
| `reporting_total` | `NUMERIC(20,6)` | `NULL` | `NULL` | `CHECK (reporting_total IS NULL OR reporting_total >= 0)` | Converted PO total in `reporting_currency_code`. |
| `issued_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Formal vendor dispatch timestamp. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK` | `'draft'`, `'pending_approval'`, `'approved'`, `'issued'`, `'partially_received'`, `'fully_received'`, `'closed'`, `'cancelled'`, `'archived'`. |
| `business_unit_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, business_unit_id)` → `business_units` `[2A]` | Owning Business Unit. |
| `external_reference` | `VARCHAR(160)` | `NULL` | `NULL` | — | External ERP PO number. |
| `source_system` | `VARCHAR(80)` | `NULL` | `NULL` | — | Originating ERP/procurement system. |
| `data_owner_user_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, data_owner_user_id)` → `account_memberships` `[2A]` | Data governance owner. |
| `record_classification` | `VARCHAR(40)` | `NULL` | `'confidential'` | `CHECK` | `'public'`, `'internal'`, `'confidential'`, `'restricted'`. |
| `effective_from` | `DATE` | `NULL` | `NULL` | — | Commercial commitment effective start date. |
| `effective_to` | `DATE` | `NULL` | `NULL` | `CHECK` | Commercial commitment effective end date (`>= effective_from`). |
| `approval_state` | `VARCHAR(30)` | `NULL` | `'draft'` | `CHECK` | `'draft'`, `'pending_approval'`, `'approved'`, `'rejected'`, `'superseded'`. |
| `change_reason` | `TEXT` | `NULL` | `NULL` | — | Revision/amendment justification. |
| `locked_by_user_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, locked_by_user_id)` → `account_memberships` `[2A]` | Active edit lock holder. |
| `locked_until` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Edit lock expiry. |
| `retention_policy_code` | `VARCHAR(50)` | `NULL` | `NULL` | — | Financial retention code (`retention_policies` [T46]). |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Legal hold indicator. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_purchase_orders (id)`. `Account-Safe Unique Key`: `uq_purchase_orders_account_id_id (account_id, id)` *(satisfies `[2C]` `asset_financial_records.purchase_order_id`)*.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, vendor_profile_id)` → `vendor_profiles(account_id, id)` `[2A]`; `(account_id, contract_id)` → `contracts(account_id, id)` `[2A]`; `(account_id, requisition_id)` → `purchase_requisitions(account_id, id)`; `(account_id, project_id)` → `projects(account_id, id)`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, buyer_membership_id)`, `(account_id, approved_by_membership_id)`, `(account_id, data_owner_user_id)`, `(account_id, locked_by_user_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, business_unit_id)` → `business_units(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_purchase_orders_account_number` on `(account_id, lower(po_number)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `po_revision >= 1`, `expected_date >= order_date`, `currency_code ~ '^[A-Z]{3}$'`, `subtotal >= 0`, `tax_total >= 0`, `total = subtotal + tax_total`, FX tuple completeness (`(reporting_currency_code IS NULL) = (exchange_rate IS NULL)`), `approved_by_membership_id IS NULL OR buyer_membership_id IS NULL OR approved_by_membership_id <> buyer_membership_id`, `status`, `record_classification`, `approval_state`, `effective_to >= effective_from`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_purchase_orders_vendor_status` on `(account_id, vendor_profile_id, status) WHERE archived_at IS NULL`; `ix_purchase_orders_site_date` on `(account_id, site_id, order_date DESC) WHERE archived_at IS NULL`; `ix_purchase_orders_project` on `(account_id, project_id) WHERE project_id IS NOT NULL`.
  - `Stage 4 Trigger Specs`: Enforce currency-aware `minor_unit` rounding on issuance; freeze `currency_code`/FX snapshot once `status IN ('issued','partially_received','fully_received','closed')`; verify vendor qualification/insurance policy if configured (Workflow 5.9); emit `audit_logs` on issuance/amendment (`po_revision` increment); `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Satisfies Package 2C forward FK `asset_financial_records.purchase_order_id` (Table 24 `[2C]`). `1:N` to `purchase_order_lines` (T16), `goods_receipts` (T17), `supplier_invoices` (T19), and optional `inventory_transactions` (T12). **Stage 3 RLS Scope Class:** `Account-Scoped (Site/Procurement Scope + Vendor Portal Own-Organisation Read-Only for Issued POs)`.

---

#### Table 16: `facilityflow.purchase_order_lines`
- **Disposition & Source:** `Modify` (`purchase_order_lines` — backfills **Batch 2 missing `account_id`** `[4/10]` + audit/version/soft-archive per **FF-B2-023**; satisfies Package 2C forward FK `work_order_cost_lines.purchase_order_line_id`; upgrades monetary columns to `NUMERIC(20,6)` + `currency_code`; links optional `requisition_line_id` [T14], `inventory_item_id` [T9], `work_order_id` `[2C]`, `cost_centre_id` `[2A]`)
- **Business Purpose:** Line-item commercial order detail within a `purchase_orders` header tracking ordered vs. received vs. invoiced quantities, contracted unit price, tax rate/amount, extended total, and operational work-order/location/cost-centre attribution.
- **Module & Domain:** M07 Inventory & Procurement — Domain 5 | **Target Milestone:** M5
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Mutable Business` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2H; Dictionary `purchase_order_lines`; Starter SQL `purchase_order_lines`; Package 2C `work_order_cost_lines.purchase_order_line_id` (Table 41 `[2C]`); Batch 2 FF-B2-006 & FF-B2-023; Page `4.7.5`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_purchase_order_lines`) | Surrogate key *(satisfies `[2C]` `work_order_cost_lines.purchase_order_line_id`)*. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | **Backfilled per FF-B2-006 (`[4/10]`).** Owning FacilityFlow Account. |
| `purchase_order_id` | `UUID` | `NOT NULL` | — | `FK (account_id, purchase_order_id)` → `purchase_orders` | Parent Purchase Order (Table 15). |
| `line_no` | `INTEGER` | `NOT NULL` | — | `CHECK (line_no >= 1)`; Partial `UQ` `(account_id, purchase_order_id, line_no) WHERE archived_at IS NULL` | Sequential line number within PO. |
| `requisition_line_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, requisition_line_id)` → `requisition_lines` | Optional originating requisition line (Table 14). |
| `inventory_item_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, inventory_item_id)` → `inventory_items` | Optional stock catalogue item (Table 9). |
| `description` | `VARCHAR(300)` | `NOT NULL` | — | — | Ordered item or service description. |
| `unit_of_measure` | `VARCHAR(24)` | `NOT NULL` | `'each'` | Lookup `inventory_uom` (`enterprise_module_lookups`) | Ordering UOM. |
| `quantity_ordered` | `NUMERIC(18,4)` | `NOT NULL` | — | `CHECK (quantity_ordered > 0)` | Contracted order quantity. |
| `quantity_received` | `NUMERIC(18,4)` | `NOT NULL` | `0` | `CHECK (quantity_received >= 0)` | Cumulative accepted receipt quantity from `goods_receipt_lines` (T18). |
| `quantity_invoiced` | `NUMERIC(18,4)` | `NOT NULL` | `0` | `CHECK (quantity_invoiced >= 0)` | Cumulative matched invoice quantity from `supplier_invoice_lines` (T20). |
| `currency_code` | `CHAR(3)` | `NOT NULL` | — | `CHECK (currency_code ~ '^[A-Z]{3}$')` *(2E `2E-MC-04`)* | ISO 4217 currency (matches parent `purchase_orders.currency_code`). |
| `unit_price` | `NUMERIC(20,6)` | `NOT NULL` | — | `CHECK (unit_price >= 0)` | Agreed unit price. |
| `tax_rate` | `NUMERIC(7,4)` | `NOT NULL` | `0` | `CHECK (tax_rate BETWEEN 0 AND 100)` | Applicable VAT/GST/sales tax percentage. |
| `net_amount` | `NUMERIC(20,6)` | `NOT NULL` | `0` | `CHECK (net_amount >= 0)` | Extended net line amount (`quantity_ordered * unit_price`). |
| `tax_amount` | `NUMERIC(20,6)` | `NOT NULL` | `0` | `CHECK (tax_amount >= 0)` | Computed line tax amount. |
| `line_total` | `NUMERIC(20,6)` | `NOT NULL` | `0` | `CHECK (line_total = net_amount + tax_amount)` | Gross line amount. |
| `site_id` | `UUID` | `NOT NULL` | — | `FK (account_id, site_id)` → `sites` `[2B]` | Delivery Site anchor. |
| `location_node_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id, location_node_id)` → `location_nodes` `[2B]` | Optional same-site delivery location. |
| `work_order_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, work_order_id)` → `work_orders` `[2C]` | Optional linked maintenance work order (acyclic diamond with `[2C]` `work_order_cost_lines`). |
| `cost_centre_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, cost_centre_id)` → `cost_centres` `[2A]` | Line-level cost centre coding. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'open'` | `CHECK` | `'open'`, `'partially_received'`, `'fully_received'`, `'closed'`, `'cancelled'`, `'archived'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_purchase_order_lines (id)`. `Account-Safe Unique Key`: `uq_purchase_order_lines_account_id_id (account_id, id)` *(satisfies `[2C]` `work_order_cost_lines.purchase_order_line_id`)*.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, purchase_order_id)` → `purchase_orders(account_id, id)`; `(account_id, requisition_line_id)` → `requisition_lines(account_id, id)`; `(account_id, inventory_item_id)` → `inventory_items(account_id, id)`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, site_id, location_node_id)` → `location_nodes(account_id, site_id, id)` `[2B]`; `(account_id, work_order_id)` → `work_orders(account_id, id)` `[2C]`; `(account_id, cost_centre_id)` → `cost_centres(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_po_lines_po_line_no` on `(account_id, purchase_order_id, line_no) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `line_no >= 1`, `quantity_ordered > 0`, `quantity_received >= 0`, `quantity_invoiced >= 0`, `currency_code ~ '^[A-Z]{3}$'`, `unit_price >= 0`, `tax_rate BETWEEN 0 AND 100`, `line_total = net_amount + tax_amount`, `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_po_lines_wo` on `(account_id, work_order_id) WHERE work_order_id IS NOT NULL`; `ix_po_lines_item` on `(account_id, inventory_item_id) WHERE inventory_item_id IS NOT NULL`.
  - `Stage 4 Trigger Specs`: Enforce `currency_code = parent.currency_code`; roll up `purchase_orders.(subtotal, tax_total, total)`; update `inventory_balances.on_order` when PO transitions to `'issued'`/`'cancelled'`; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Satisfies Package 2C forward FK `work_order_cost_lines.purchase_order_line_id` (Table 41 `[2C]`). Referenced by `goods_receipt_lines` (T18) and `supplier_invoice_lines` (T20). **Stage 3 RLS Scope Class:** `Account-Scoped (Inherits Parent PO Scope)`.

---

#### Table 17: `facilityflow.goods_receipts`
- **Disposition & Source:** `Modify` (`goods_receipts` — removes duplicate unique index pair; binds `(account_id, purchase_order_id)` [T15], `(account_id, storeroom_id)` [T10], `site_id` `[2B]`, `received_by_membership_id` `[2A]`, optional `delivery_note_document_id` → `documents` `[T60]`; adds soft-archive)
- **Business Purpose:** Physical goods receipt note (GRN) recording supplier delivery against an issued `purchase_orders` header into a receiving `storerooms` facility or direct-to-site staging location, supporting three-way invoice verification and atomic inventory receipt posting.
- **Module & Domain:** M07 Inventory & Procurement — Domain 5 | **Target Milestone:** M5
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2H; Dictionary `goods_receipts`; Starter SQL `goods_receipts`; Page `4.7.6`; Workflow 5.5.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_goods_receipts`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `receipt_number` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, lower(receipt_number)) WHERE archived_at IS NULL` | Account-unique GRN identifier (e.g., `GRN-2026-00544`). |
| `purchase_order_id` | `UUID` | `NOT NULL` | — | `FK (account_id, purchase_order_id)` → `purchase_orders` | Receiving against issued PO (Table 15). |
| `site_id` | `UUID` | `NOT NULL` | — | `FK (account_id, site_id)` → `sites` `[2B]` | Receiving Site anchor. |
| `storeroom_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, storeroom_id)` → `storerooms` | Receiving storeroom (Table 10; `NULL` permitted for direct-to-WO non-stock deliveries). |
| `supplier_delivery_no` | `VARCHAR(100)` | `NULL` | `NULL` | — | Carrier / supplier packing-slip reference. |
| `delivery_note_document_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, delivery_note_document_id)` → `documents` `[T60]` | Scanned signed delivery note / packing slip (Table 60). |
| `received_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Physical receipt timestamp. |
| `received_by_membership_id` | `UUID` | `NOT NULL` | — | `FK (account_id, received_by_membership_id)` → `account_memberships` `[2A]` | Receiving storekeeper/technician (replaces starter `received_by`). |
| `notes` | `TEXT` | `NULL` | `NULL` | — | Delivery condition or discrepancy remarks. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK` | `'draft'`, `'pending_qa'`, `'posted'`, `'quarantined'`, `'rejected'`, `'reversed'`, `'archived'`. |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Legal hold indicator. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_goods_receipts (id)`. `Account-Safe Unique Key`: `uq_goods_receipts_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, purchase_order_id)` → `purchase_orders(account_id, id)`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, storeroom_id)` → `storerooms(account_id, id)`; `(account_id, delivery_note_document_id)` → `documents(account_id, id)` `[T60]`; `(account_id, received_by_membership_id)` → `account_memberships(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_goods_receipts_account_number` on `(account_id, lower(receipt_number)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_goods_receipts_po` on `(account_id, purchase_order_id, received_at DESC) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Verify parent `purchase_orders.status IN ('issued','partially_received')` before posting; atomically append `inventory_transactions` (T12) rows for stocked `goods_receipt_lines` on transition to `'posted'`; freeze posted header; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** `1:N` parent to `goods_receipt_lines` (T18). **Stage 3 RLS Scope Class:** `Account-Scoped (Site/Storeroom Scope)`.

---

#### Table 18: `facilityflow.goods_receipt_lines`
- **Disposition & Source:** `Modify` (`goods_receipt_lines` — backfills **Batch 2 missing `account_id`** `[5/10]` + audit/version/soft-archive per **FF-B2-023**; enforces `quantity_accepted + quantity_rejected <= quantity_received`, QA `inspection_status` `CHECK`, lot/serial/expiry capture; keeps lineage strictly acyclic with `inventory_transactions.goods_receipt_line_id` [T12])
- **Business Purpose:** Line-level receiving quantities, quality-inspection acceptance/rejection split, bin placement, and batch/serial/expiry details linking each `goods_receipts` delivery to its corresponding `purchase_order_lines` row.
- **Module & Domain:** M07 Inventory & Procurement — Domain 5 | **Target Milestone:** M5
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Mutable Business` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2H; Dictionary `goods_receipt_lines`; Starter SQL `goods_receipt_lines`; Batch 2 FF-B2-006 & FF-B2-023; Page `4.7.6`; Workflow 5.5.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_goods_receipt_lines`) | Surrogate key *(referenced one-way by `inventory_transactions.goods_receipt_line_id` [T12] & `supplier_invoice_lines.goods_receipt_line_id` [T20])*. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | **Backfilled per FF-B2-006 (`[5/10]`).** Owning FacilityFlow Account. |
| `goods_receipt_id` | `UUID` | `NOT NULL` | — | `FK (account_id, goods_receipt_id)` → `goods_receipts` | Parent Goods Receipt (Table 17). |
| `purchase_order_line_id` | `UUID` | `NOT NULL` | — | `FK (account_id, purchase_order_line_id)` → `purchase_order_lines` | Matched Purchase Order line (Table 16). |
| `bin_code` | `VARCHAR(60)` | `NULL` | `NULL` | — | Put-away storeroom bin code. |
| `quantity_received` | `NUMERIC(18,4)` | `NOT NULL` | — | `CHECK (quantity_received > 0)` | Total physical quantity delivered on this line. |
| `quantity_accepted` | `NUMERIC(18,4)` | `NOT NULL` | `0` | `CHECK (quantity_accepted >= 0)` | Quantity accepted into stock / site receipt. |
| `quantity_rejected` | `NUMERIC(18,4)` | `NOT NULL` | `0` | `CHECK (quantity_rejected >= 0 AND quantity_accepted + quantity_rejected <= quantity_received)` | Quantity rejected/returned due to damage or spec failure. |
| `lot_number` | `VARCHAR(80)` | `NULL` | `NULL` | — | Received batch/lot identifier. |
| `serial_number` | `VARCHAR(120)` | `NULL` | `NULL` | — | Received unit serial number. |
| `expiry_date` | `DATE` | `NULL` | `NULL` | — | Received shelf-life expiry date. |
| `inspection_status` | `VARCHAR(24)` | `NOT NULL` | `'pending'` | `CHECK` | `'not_required'`, `'pending'`, `'accepted'`, `'quarantined'`, `'partially_accepted'`, `'rejected'`. |
| `rejection_reason` | `TEXT` | `NULL` | `NULL` | — | Mandatory defect description when `quantity_rejected > 0`. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'active'` | `CHECK` | `'active'`, `'posted'`, `'reversed'`, `'archived'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_goods_receipt_lines (id)`. `Account-Safe Unique Key`: `uq_goods_receipt_lines_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, goods_receipt_id)` → `goods_receipts(account_id, id)`; `(account_id, purchase_order_line_id)` → `purchase_order_lines(account_id, id)`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `CHECK Constraints`: `quantity_received > 0`, `quantity_accepted >= 0`, `quantity_rejected >= 0`, `quantity_accepted + quantity_rejected <= quantity_received`, `(quantity_rejected = 0 OR rejection_reason IS NOT NULL)`, `inspection_status`, `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_gr_lines_gr` on `(account_id, goods_receipt_id) WHERE archived_at IS NULL`; `ix_gr_lines_pol` on `(account_id, purchase_order_line_id) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Assert `purchase_order_lines.purchase_order_id = goods_receipts.purchase_order_id`; update `purchase_order_lines.quantity_received` and `purchase_orders.status` on posting; freeze posted line; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Child of `goods_receipts` (T17); referenced one-way by `inventory_transactions.goods_receipt_line_id` (T12) and `supplier_invoice_lines.goods_receipt_line_id` (T20) for acyclic 3-way matching. **Stage 3 RLS Scope Class:** `Account-Scoped (Inherits Parent Goods Receipt Scope)`.

---

### Group D3 — Module 08: Vendors, Contracts & Service Providers — Vendor Billing & Invoice Matching (Tables 19–20)

> **Module 08 Scope Coverage:** Core vendor directory (`organisations`, `vendor_profiles`, `vendor_approved_sites`, `supplier_qualifications`, `supplier_insurance_records`, `supplier_performance_reviews`) and Contract Management (`contracts`, `contract_parties`, `contract_services`, `contract_milestones`, `contract_rate_cards`) are already formally approved in **Package 2A**. Group D3 delivers the remaining **2** Module 08 billing & 3-way invoice matching tables (`supplier_invoices`, `supplier_invoice_lines`) completing Pages `4.8.2` & `4.8.3` (Vendor Portal) and satisfying Package 2C forward FK `work_order_cost_lines.supplier_invoice_line_id` (Table 41 `[2C]`).

---

#### Table 19: `facilityflow.supplier_invoices`
- **Disposition & Source:** `Modify` (`supplier_invoices` — re-keys `supplier_id` → `vendor_profile_id` `[2A]`; keeps `contract_id` `[2A]` nullable; upgrades all monetary columns to `NUMERIC(20,6)` + ISO 4217 `currency_code` + reporting FX snapshot `NUMERIC(18,8)` with zero `'USD'` default; enforces `due_date >= invoice_date` and `gross_amount = net_amount + tax_amount`; links `invoice_document_id` → `documents` `[T60]`; adds Vendor Portal submission attribution & soft-archive)
- **Business Purpose:** Accounts-payable supplier invoice header received via Vendor Portal, ERP/EDI integration, or AP entry, supporting 2-way/3-way PO and GRN matching, withholding tax tracking, multi-currency FX snapshots, approval gating, and payment settlement tracking.
- **Module & Domain:** M08 Vendors, Contracts & Service Providers — Domain 5 | **Target Milestone:** M5
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None` *(optional nullable `contract_id` → `contracts` `[2A]`)*
- **Source References:** Stage 1 §2H; Dictionary `supplier_invoices`; Starter SQL `supplier_invoices`; Pages `4.8.2` & `4.8.3` (Vendor Portal); Workflow 5.5.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_supplier_invoices`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `vendor_profile_id` | `UUID` | `NOT NULL` | — | `FK (account_id, vendor_profile_id)` → `vendor_profiles` `[2A]`; Partial `UQ` | Billing supplier (replaces starter `supplier_id`). |
| `invoice_number` | `VARCHAR(80)` | `NOT NULL` | — | Partial `UQ` `(account_id, vendor_profile_id, lower(invoice_number)) WHERE archived_at IS NULL` | Vendor-scoped unique invoice number (prevents duplicate invoice payment). |
| `invoice_type` | `VARCHAR(24)` | `NOT NULL` | `'standard'` | `CHECK` | `'standard'`, `'credit_note'`, `'debit_note'`, `'retainer'`, `'milestone'`. |
| `contract_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, contract_id)` → `contracts` `[2A]` | Optional governing contract (works when Contract Management disabled). |
| `purchase_order_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, purchase_order_id)` → `purchase_orders` | Optional matched Purchase Order (Table 15). |
| `site_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id)` → `sites` `[2B]` | Optional primary Site anchor (`NULL` permitted for multi-site consolidated invoices). |
| `invoice_date` | `DATE` | `NOT NULL` | — | — | Supplier invoice issue date. |
| `due_date` | `DATE` | `NOT NULL` | — | `CHECK (due_date >= invoice_date)` | Contractual payment due date. |
| `currency_code` | `CHAR(3)` | `NOT NULL` | — | `CHECK (currency_code ~ '^[A-Z]{3}$')` *(2E `2E-MC-04`)* | ISO 4217 invoice currency (zero `'USD'` default; replaces starter `invoice_currency`). |
| `net_amount` | `NUMERIC(20,6)` | `NOT NULL` | `0` | `CHECK (net_amount >= 0)` | Net pre-tax invoice total (absolute value; sign governed by `invoice_type`). |
| `tax_amount` | `NUMERIC(20,6)` | `NOT NULL` | `0` | `CHECK (tax_amount >= 0)` | Total VAT/GST/sales tax amount. |
| `gross_amount` | `NUMERIC(20,6)` | `NOT NULL` | `0` | `CHECK (gross_amount = net_amount + tax_amount)` | Gross invoice amount. |
| `withholding_amount` | `NUMERIC(20,6)` | `NOT NULL` | `0` | `CHECK (withholding_amount >= 0 AND withholding_amount <= gross_amount)` | Statutory withholding/retention amount deducted at payment. |
| `reporting_currency_code` | `CHAR(3)` | `NULL` | `NULL` | `CHECK (reporting_currency_code IS NULL OR reporting_currency_code ~ '^[A-Z]{3}$')` *(2E `2E-MC-04`)* | Account base/reporting currency when invoice currency differs. |
| `exchange_rate` | `NUMERIC(18,8)` | `NULL` | `NULL` | `CHECK (exchange_rate IS NULL OR exchange_rate > 0)` | Locked posting FX rate snapshot. |
| `exchange_rate_date` | `DATE` | `NULL` | `NULL` | — | Effective date of FX rate. |
| `reporting_gross_amount` | `NUMERIC(20,6)` | `NULL` | `NULL` | `CHECK (reporting_gross_amount IS NULL OR reporting_gross_amount >= 0)` | Converted gross amount in `reporting_currency_code`. |
| `match_state` | `VARCHAR(24)` | `NOT NULL` | `'unmatched'` | `CHECK` | `'unmatched'`, `'two_way_matched'`, `'three_way_matched'`, `'variance_hold'`, `'override_approved'`. |
| `approval_state` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK` | `'draft'`, `'submitted'`, `'in_approval'`, `'approved'`, `'rejected'`, `'disputed'`. |
| `payment_state` | `VARCHAR(24)` | `NOT NULL` | `'unpaid'` | `CHECK` | `'unpaid'`, `'scheduled'`, `'partially_paid'`, `'paid'`, `'cancelled'`. |
| `submitted_via_portal` | `BOOLEAN` | `NOT NULL` | `false` | — | True when submitted externally via Vendor Portal (`/portal/vendor/work-orders`). |
| `approved_by_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, approved_by_membership_id)` → `account_memberships` `[2A]` | Final AP approver. |
| `approved_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Final AP approval timestamp. |
| `paid_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Payment settlement timestamp. |
| `invoice_document_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, invoice_document_id)` → `documents` `[T60]` | Attached supplier invoice PDF/XML (Table 60). |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK` | `'draft'`, `'active'`, `'settled'`, `'disputed'`, `'void'`, `'archived'`. |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Legal hold indicator. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_supplier_invoices (id)`. `Account-Safe Unique Key`: `uq_supplier_invoices_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, vendor_profile_id)` → `vendor_profiles(account_id, id)` `[2A]`; `(account_id, contract_id)` → `contracts(account_id, id)` `[2A]`; `(account_id, purchase_order_id)` → `purchase_orders(account_id, id)`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, approved_by_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, invoice_document_id)` → `documents(account_id, id)` `[T60]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_supplier_invoices_vendor_number` on `(account_id, vendor_profile_id, lower(invoice_number)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `invoice_type`, `due_date >= invoice_date`, `currency_code ~ '^[A-Z]{3}$'`, `gross_amount = net_amount + tax_amount`, `withholding_amount <= gross_amount`, FX tuple completeness, `match_state`, `approval_state`, `payment_state`, `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_supplier_invoices_vendor_state` on `(account_id, vendor_profile_id, payment_state, due_date) WHERE archived_at IS NULL`; `ix_supplier_invoices_po` on `(account_id, purchase_order_id) WHERE purchase_order_id IS NOT NULL`.
  - `Stage 4 Trigger Specs`: Enforce currency-aware `minor_unit` rounding on AP approval; freeze financial amounts and FX snapshot once `approval_state = 'approved'` or `payment_state IN ('scheduled','partially_paid','paid')`; emit `audit_logs` on variance overrides & settlement; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** `1:N` parent to `supplier_invoice_lines` (T20). **Stage 3 RLS Scope Class:** `Account-Scoped (Finance/Procurement Scope + Vendor Portal Own-Organisation Scoped Access)`.

---

#### Table 20: `facilityflow.supplier_invoice_lines`
- **Disposition & Source:** `Modify` (`supplier_invoice_lines` — satisfies Package 2C forward FK `work_order_cost_lines.supplier_invoice_line_id`; adds optional `goods_receipt_line_id` [T18] alongside `purchase_order_line_id` [T16] for full 3-way match traceability; upgrades `cost_centre` string → `cost_centre_id` `[2A]` and monetary columns to `NUMERIC(20,6)` + `currency_code`; adds soft-archive)
- **Business Purpose:** Line-level supplier billing detail linking invoice charges to Purchase Order lines, Goods Receipt lines, Maintenance Work Orders, tax codes, cost centres, and 3-way match variance explanations.
- **Module & Domain:** M08 Vendors, Contracts & Service Providers — Domain 5 | **Target Milestone:** M5
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Mutable Business` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2H; Dictionary `supplier_invoice_lines`; Starter SQL `supplier_invoice_lines`; Package 2C `work_order_cost_lines.supplier_invoice_line_id` (Table 41 `[2C]`); Page `4.8.2` & `4.8.3`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_supplier_invoice_lines`) | Surrogate key *(satisfies `[2C]` `work_order_cost_lines.supplier_invoice_line_id`)*. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `supplier_invoice_id` | `UUID` | `NOT NULL` | — | `FK (account_id, supplier_invoice_id)` → `supplier_invoices` | Parent Supplier Invoice (Table 19). |
| `line_no` | `INTEGER` | `NOT NULL` | — | `CHECK (line_no >= 1)`; Partial `UQ` `(account_id, supplier_invoice_id, line_no) WHERE archived_at IS NULL` | Sequential invoice line number. |
| `purchase_order_line_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, purchase_order_line_id)` → `purchase_order_lines` | Optional matched Purchase Order line (Table 16). |
| `goods_receipt_line_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, goods_receipt_line_id)` → `goods_receipt_lines` | Optional matched Goods Receipt line (Table 18 — completes 3-way match). |
| `work_order_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, work_order_id)` → `work_orders` `[2C]` | Optional linked maintenance work order (acyclic diamond with `[2C]` `work_order_cost_lines`). |
| `description` | `VARCHAR(300)` | `NOT NULL` | — | — | Billed item or service description. |
| `quantity` | `NUMERIC(18,4)` | `NOT NULL` | — | `CHECK (quantity > 0)` | Billed quantity. |
| `currency_code` | `CHAR(3)` | `NOT NULL` | — | `CHECK (currency_code ~ '^[A-Z]{3}$')` *(2E `2E-MC-04`)* | ISO 4217 currency (matches parent `supplier_invoices.currency_code`). |
| `unit_rate` | `NUMERIC(20,6)` | `NOT NULL` | — | `CHECK (unit_rate >= 0)` | Billed unit price/rate. |
| `net_amount` | `NUMERIC(20,6)` | `NOT NULL` | — | `CHECK (net_amount >= 0)` | Extended line net amount. |
| `tax_code` | `VARCHAR(40)` | `NULL` | `NULL` | — | Tax classification code (e.g., `VAT20`, `ZERO`, `EXEMPT`). |
| `tax_amount` | `NUMERIC(20,6)` | `NOT NULL` | `0` | `CHECK (tax_amount >= 0)` | Line tax amount. |
| `cost_centre_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, cost_centre_id)` → `cost_centres` `[2A]` | Chargeable Cost Centre (replaces starter `cost_centre` string). |
| `variance_reason` | `VARCHAR(60)` | `NULL` | `NULL` | Lookup `invoice_variance_reason` (`enterprise_module_lookups`) | Match exception code (`price_variance`, `qty_variance`, `freight_surcharge`, `tax_rounding`). |
| `variance_notes` | `TEXT` | `NULL` | `NULL` | — | Explanation for 2-way/3-way match variance. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'active'` | `CHECK` | `'active'`, `'disputed'`, `'approved'`, `'archived'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_supplier_invoice_lines (id)`. `Account-Safe Unique Key`: `uq_supplier_invoice_lines_account_id_id (account_id, id)` *(satisfies `[2C]` `work_order_cost_lines.supplier_invoice_line_id`)*.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, supplier_invoice_id)` → `supplier_invoices(account_id, id)`; `(account_id, purchase_order_line_id)` → `purchase_order_lines(account_id, id)`; `(account_id, goods_receipt_line_id)` → `goods_receipt_lines(account_id, id)`; `(account_id, work_order_id)` → `work_orders(account_id, id)` `[2C]`; `(account_id, cost_centre_id)` → `cost_centres(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_supplier_invoice_lines_inv_line_no` on `(account_id, supplier_invoice_id, line_no) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `line_no >= 1`, `quantity > 0`, `currency_code ~ '^[A-Z]{3}$'`, non-negative amounts, `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_supplier_inv_lines_pol` on `(account_id, purchase_order_line_id) WHERE purchase_order_line_id IS NOT NULL`; `ix_supplier_inv_lines_wo` on `(account_id, work_order_id) WHERE work_order_id IS NOT NULL`.
  - `Stage 4 Trigger Specs`: Enforce `currency_code = parent.currency_code`; roll up `supplier_invoices.(net_amount, tax_amount, gross_amount)`; update `purchase_order_lines.quantity_invoiced` on approval; freeze once parent invoice approved/paid; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Satisfies Package 2C forward FK `work_order_cost_lines.supplier_invoice_line_id` (Table 41 `[2C]`). **Stage 3 RLS Scope Class:** `Account-Scoped (Inherits Parent Supplier Invoice Scope)`.

---

### Group D4 — Module 09: Workplace Services — Visitor Management (Tables 21–22)

> **Module 09 Scope Coverage:** Workplace Services Occupants (`occupants`, `space_assignments`) are approved in Package 2B, and Employee Portal self-service intake (`service_catalogue_items`, `service_requests`, `reservations`, `reservation_checkin_events`) is approved in Package 2C. Group D4 completes Module 09 (Page `4.9.1` Visitor Management & Page `4.9.3` Employee Portal visitor pre-registration) with privacy-governed `visitors` (Table 21) and append-only `visitor_events` (Table 22), satisfying Package 2C forward FK `reservation_checkin_events.visitor_id` (Table 13 `[2C]`).

---

#### Table 21: `facilityflow.visitors`
- **Disposition & Source:** `Modify` (`visitors` — satisfies Package 2C forward FK `reservation_checkin_events.visitor_id`; closes **FF-B2-017** `visit_purpose VARCHAR(200)` and **FF-B2-024** consolidating `display_name`/`full_name` → `full_name`, `company`/`visitor_organization` → `visitor_organisation_name`, and `expected_at`/`expected_departure_at`/`visit_window` & `actual_visit_window` into authoritative scalar timestamps; enforces PII minimization/tokenization on `identity_document_token` & GDPR retention controls per Batch 2 §4B; adds soft-archive)
- **Business Purpose:** Pre-registered and walk-in site visitor record capturing host sponsorship, visit timing, site/location access scope, security screening, induction/consent attestation, badge assignment, emergency muster state, and strict PII retention expiry.
- **Module & Domain:** M09 Workplace Services — Domain 2 | **Target Milestone:** M6
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2E; Dictionary `visitors`; Starter SQL `visitors`; Package 2C `reservation_checkin_events.visitor_id` (Table 13 `[2C]`); Batch 2 FF-B2-017, FF-B2-024 & §4B; Pages `4.9.1` & `4.9.3`; Workflow 5.6.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_visitors`) | Surrogate key *(satisfies `[2C]` `reservation_checkin_events.visitor_id`)*. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `visitor_number` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, lower(visitor_number)) WHERE archived_at IS NULL` | Account-unique visit registration identifier (e.g., `VIS-2026-04120`). |
| `visitor_type` | `VARCHAR(40)` | `NOT NULL` | `'guest'` | Lookup `visitor_type` (`enterprise_module_lookups`) | Visitor classification (`guest`, `contractor`, `auditor`, `delivery`, `vip`, `interview_candidate`). |
| `contact_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, contact_id)` → `contacts` `[2A]` | Optional linked directory Person/Contact for recurring visitors/contractors. |
| `full_name` | `VARCHAR(200)` | `NOT NULL` | — | — | Visitor full name (consolidates starter `display_name`/`full_name` per FF-B2-024; redacted on PII retention purge). |
| `visitor_organisation_name` | `VARCHAR(200)` | `NULL` | `NULL` | — | External company/organisation (consolidates starter `company`/`visitor_organization` per FF-B2-024). |
| `email` | `VARCHAR(255)` | `NULL` | `NULL` | — | Visitor contact email for pass delivery & notifications. |
| `phone` | `VARCHAR(40)` | `NULL` | `NULL` | — | Visitor contact mobile/phone. |
| `host_membership_id` | `UUID` | `NOT NULL` | — | `FK (account_id, host_membership_id)` → `account_memberships` `[2A]` | Accountable internal host (replaces starter `host_user_id`). |
| `site_id` | `UUID` | `NOT NULL` | — | `FK (account_id, site_id)` → `sites` `[2B]` | Visited Site anchor. |
| `location_node_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id, location_node_id)` → `location_nodes` `[2B]` | Optional primary same-site destination Building/Floor/Zone/Space/Room. |
| `visit_location_scope_json` | `JSONB` | `NULL` | `NULL` | — | Optional structured authorised access zones within the Site. |
| `visit_purpose` | `VARCHAR(200)` | `NOT NULL` | — | — | Reason for visit (closes **FF-B2-017** canonical `VARCHAR(200)`). |
| `expected_arrival_at` | `TIMESTAMPTZ` | `NOT NULL` | — | — | Scheduled arrival timestamp (consolidates starter `expected_at`/`visit_window` per FF-B2-024). |
| `expected_departure_at` | `TIMESTAMPTZ` | `NOT NULL` | — | `CHECK (expected_departure_at > expected_arrival_at)` | Scheduled departure timestamp. |
| `actual_arrival_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Actual check-in timestamp (consolidates starter `actual_visit_window` per FF-B2-024). |
| `actual_departure_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | `CHECK (actual_departure_at IS NULL OR actual_arrival_at IS NULL OR actual_departure_at >= actual_arrival_at)` | Actual check-out timestamp. |
| `qr_token_hash` | `VARCHAR(128)` | `NULL` | `NULL` | Partial `UQ` `(account_id, qr_token_hash) WHERE qr_token_hash IS NOT NULL AND archived_at IS NULL` | Salted SHA-256 hash of check-in QR pass (never plaintext). |
| `badge_identifier` | `VARCHAR(80)` | `NULL` | `NULL` | — | Physical/temporary access badge ID assigned at reception. |
| `escort_required` | `BOOLEAN` | `NOT NULL` | `true` | — | Requires host or security escort inside controlled zones. |
| `identity_document_type` | `VARCHAR(40)` | `NULL` | `NULL` | `CHECK` | `'passport'`, `'national_id'`, `'drivers_licence'`, `'corporate_id'`, `'other'` (optional per site policy). |
| `identity_document_token` | `VARCHAR(128)` | `NULL` | `NULL` | — | Opaque vault/hash reference only — **never** stores raw government ID numbers (Batch 2 §4B PII rule). |
| `screening_status` | `VARCHAR(24)` | `NOT NULL` | `'not_required'` | `CHECK` | `'not_required'`, `'pending'`, `'cleared'`, `'flagged'`, `'denied'`. |
| `induction_state` | `VARCHAR(24)` | `NOT NULL` | `'not_required'` | `CHECK` | `'not_required'`, `'pending'`, `'completed'`, `'expired'`. |
| `consent_state` | `VARCHAR(24)` | `NOT NULL` | `'pending'` | `CHECK` | `'pending'`, `'granted'`, `'withdrawn'`. |
| `muster_state` | `VARCHAR(24)` | `NOT NULL` | `'not_on_site'` | `CHECK` | `'not_on_site'`, `'on_site'`, `'accounted_for'`, `'missing'`. |
| `retention_until` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Scheduled GDPR/privacy PII anonymization deadline. |
| `pii_anonymized_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Timestamp when personal identifiers were scrubbed while preserving anonymized security statistics. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'invited'` | `CHECK` | `'invited'`, `'approved'`, `'expected'`, `'checked_in'`, `'checked_out'`, `'denied'`, `'revoked'`, `'no_show'`, `'cancelled'`, `'archived'`. |
| `business_unit_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, business_unit_id)` → `business_units` `[2A]` | Host Business Unit. |
| `external_reference` | `VARCHAR(160)` | `NULL` | `NULL` | — | External access-control / PACS visitor ID. |
| `source_system` | `VARCHAR(80)` | `NULL` | `NULL` | — | Originating visitor kiosk / calendar integration. |
| `data_owner_user_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, data_owner_user_id)` → `account_memberships` `[2A]` | Data privacy/security owner. |
| `record_classification` | `VARCHAR(40)` | `NULL` | `'restricted'` | `CHECK` | `'public'`, `'internal'`, `'confidential'`, `'restricted'` *(defaults `'restricted'` for PII protection)*. |
| `effective_from` | `DATE` | `NULL` | `NULL` | — | Multi-day pass validity start date. |
| `effective_to` | `DATE` | `NULL` | `NULL` | `CHECK` | Multi-day pass validity end date (`>= effective_from`). |
| `approval_state` | `VARCHAR(30)` | `NULL` | `'draft'` | `CHECK` | `'draft'`, `'pending_approval'`, `'approved'`, `'rejected'`, `'superseded'`. |
| `change_reason` | `TEXT` | `NULL` | `NULL` | — | Security override / revocation rationale. |
| `locked_by_user_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, locked_by_user_id)` → `account_memberships` `[2A]` | Active edit lock holder. |
| `locked_until` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Edit lock expiry. |
| `retention_policy_code` | `VARCHAR(50)` | `NULL` | `NULL` | — | Visitor PII retention policy (`retention_policies` [T46]). |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Legal hold indicator blocking PII purge/archival. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_visitors (id)`. `Account-Safe Unique Key`: `uq_visitors_account_id_id (account_id, id)` *(satisfies `[2C]` `reservation_checkin_events.visitor_id`)*.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, contact_id)` → `contacts(account_id, id)` `[2A]`; `(account_id, host_membership_id)`, `(account_id, data_owner_user_id)`, `(account_id, locked_by_user_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, site_id, location_node_id)` → `location_nodes(account_id, site_id, id)` `[2B]`; `(account_id, business_unit_id)` → `business_units(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Indexes`: `ux_visitors_account_number` on `(account_id, lower(visitor_number)) WHERE archived_at IS NULL`; `ux_visitors_qr_token_hash` on `(account_id, qr_token_hash) WHERE qr_token_hash IS NOT NULL AND archived_at IS NULL`.
  - `CHECK Constraints`: `expected_departure_at > expected_arrival_at`, `actual_departure_at >= actual_arrival_at`, `identity_document_type`, `screening_status`, `induction_state`, `consent_state`, `muster_state`, `status`, `record_classification`, `approval_state`, `effective_to >= effective_from`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_visitors_site_expected` on `(account_id, site_id, status, expected_arrival_at) WHERE archived_at IS NULL`; `ix_visitors_muster` on `(account_id, site_id, muster_state) WHERE muster_state IN ('on_site','missing') AND archived_at IS NULL`; `ix_visitors_retention` on `(account_id, retention_until) WHERE pii_anonymized_at IS NULL AND legal_hold = false`.
  - `Stage 4 Trigger Specs`: Block check-in (`status = 'checked_in'`) when `screening_status = 'denied'`; append `visitor_events` (T22) and sync `muster_state` on check-in/out; emit `audit_logs` on `screening_status = 'flagged'`/`'denied'` overrides and PII anonymization; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Satisfies Package 2C forward FK `reservation_checkin_events.visitor_id` (Table 13 `[2C]`). `1:N` parent to append-only `visitor_events` (T22). **Stage 3 RLS Scope Class:** `Account-Scoped (Site Reception/Security Scope + Host Own-Visitors + Strict PII/Screening Role Isolation)`.

---

#### Table 22: `facilityflow.visitor_events`
- **Disposition & Source:** `Modify` (`visitor_events` — backfills **Batch 2 missing `account_id`** `[6/10]` + `site_id` `[2B]`; closes **FF-B2-014** by enforcing true **Append-Only Ledger** with `BEFORE UPDATE OR DELETE` immutability trigger)
- **Business Purpose:** Immutable physical security and life-safety event log capturing visitor check-in, check-out, badge issuance/return, escort handoff, access denial, and emergency evacuation muster roll-calls.
- **Module & Domain:** M09 Workplace Services — Domain 2 | **Target Milestone:** M6
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Append-Only Ledger` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2E; Dictionary `visitor_events`; Starter SQL `visitor_events`; Batch 2 FF-B2-006 & FF-B2-014; Page `4.9.1`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_visitor_events`) | Immutable security event UUID. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | **Backfilled per FF-B2-006 (`[6/10]`).** Owning FacilityFlow Account. |
| `site_id` | `UUID` | `NOT NULL` | — | `FK (account_id, site_id)` → `sites` `[2B]` | Site where the visitor event occurred (must match `visitors.site_id`). |
| `visitor_id` | `UUID` | `NOT NULL` | — | `FK (account_id, visitor_id)` → `visitors` | Parent Visitor record (Table 21). |
| `event_type` | `VARCHAR(30)` | `NOT NULL` | — | `CHECK` | `'pre_registered'`, `'approved'`, `'checked_in'`, `'badge_issued'`, `'escort_assigned'`, `'checked_out'`, `'badge_returned'`, `'denied_entry'`, `'revoked'`, `'muster_accounted'`, `'muster_missing'`. |
| `event_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Immutable event occurrence timestamp. |
| `actor_user_id` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Receptionist, security officer, host, or kiosk service actor. |
| `badge_number` | `VARCHAR(80)` | `NULL` | `NULL` | — | Issued/returned physical badge identifier. |
| `vehicle_registration` | `VARCHAR(40)` | `NULL` | `NULL` | — | Optional gatehouse vehicle plate (subject to site privacy policy). |
| `notes` | `TEXT` | `NULL` | `NULL` | — | Operational security remark. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Immutable insert timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. *(Append-Only: strictly OMITS `updated_at`, `updated_by`, `archived_at`, `archived_by`, `version`)* |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_visitor_events (id)`. `Account-Safe Unique Key`: `uq_visitor_events_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, visitor_id)` → `visitors(account_id, id)`; `actor_user_id` & `created_by` → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `CHECK Constraints`: `event_type`.
  - `Performance Indexes`: `ix_visitor_events_visitor_time` on `(account_id, visitor_id, event_at DESC)`; `ix_visitor_events_site_time` on `(account_id, site_id, event_at DESC)`.
  - `Stage 4 Trigger Specs`: **Strict `BEFORE UPDATE OR DELETE` immutability trigger (`RAISE EXCEPTION`)** closing **FF-B2-014**; assert `NEW.site_id = visitors.site_id`.
- **Relationships & Audit Notes:** Append-only child event log of `visitors` (T21). **Stage 3 RLS Scope Class:** `Account-Scoped Append-Only (INSERT + SELECT Only; Site Reception/Security Scope)`.

---

### Group D5 — Module 10: Projects & Capital Works (Tables 23–28)

> **Module 10 Scope Coverage:** Covers capital and minor works project portfolios, hierarchical Work Breakdown Structure (WBS) tasks with predecessor sequencing, stage-gate milestones with optional commercial contract milestone linkage, multi-version / multi-currency project budget lines with FX snapshot, project risk registers with optional M11 Safety risk-assessment linkage, and formal project change requests with segregation-of-duties approval controls. Resolves Package 2C forward FK `move_requests.project_id` (Table 14 `[2C]`).

---

#### Table 23: `facilityflow.projects`
- **Disposition & Source:** `Modify` (`projects` — resolves **FF-B2-024** date-window overlap by making `baseline_start_on`/`baseline_end_on`, `forecast_start_on`/`forecast_end_on`, and `actual_start_on`/`actual_end_on` authoritative scalar bounds; upgrades all 6 monetary amounts to `NUMERIC(20,6)` with ISO 4217 `currency_code` and zero hardcoded `'USD'` defaults; satisfies Package 2C forward FK `move_requests.project_id`)
- **Business Purpose:** Authoritative capital works, refurbishment, fit-out, compliance upgrade, and major maintenance project master capturing strategic governance, sponsorship, multi-site/portfolio scope, schedule baselines, multi-currency financial controls, handover status, and benefits realization plans.
- **Module & Domain:** M10 Projects & Capital Works — Domain 6 | **Target Milestone:** M7
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None` *(optional nullable `contract_id` → `contracts` `[2A]`)*
- **Source References:** Stage 1 §2G; Dictionary `projects`; Starter SQL `projects`; Package 2C `move_requests.project_id`; Field Catalogue Module 10; Batch 2 FF-B2-024.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_projects`) | Surrogate key *(satisfies `[2C]` `move_requests.project_id`)*. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `project_code` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, lower(project_code)) WHERE archived_at IS NULL` | Account-unique project identifier (e.g., `CAP-2026-014`). |
| `name` | `VARCHAR(200)` | `NOT NULL` | — | — | Project title. |
| `project_type` | `VARCHAR(40)` | `NOT NULL` | — | Lookup `project_type` (`enterprise_module_lookups`) | Extensible classification (`capital_works`, `fit_out`, `decarbonisation`, `statutory_upgrade`, `major_refresh`, `relocation`). |
| `portfolio_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, portfolio_id)` → `property_portfolios` `[2B]` | Optional Property Portfolio for multi-site capital programmes. |
| `site_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id)` → `sites` `[2B]` | Primary Site anchor (`NULL` permitted for multi-site portfolio programmes scoped via `project_location_scope_json`). |
| `contract_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, contract_id)` → `contracts` `[2A]` | Optional governing construction/delivery contract (Feature-independent). |
| `sponsor_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, sponsor_membership_id)` → `account_memberships` `[2A]` | Executive project sponsor (replaces starter `sponsor_user_id`). |
| `manager_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, manager_membership_id)` → `account_memberships` `[2A]` | Accountable project manager (replaces starter `manager_user_id`). |
| `scope_statement` | `TEXT` | `NOT NULL` | — | — | Approved statement of works and boundaries. |
| `project_location_scope_json` | `JSONB` | `NULL` | `NULL` | — | Structured multi-site / building / zone scope list (replaces starter `project_location_scope`). |
| `business_case_ref` | `VARCHAR(120)` | `NULL` | `NULL` | — | Capital approval / investment committee reference. |
| `strategic_objective` | `VARCHAR(120)` | `NULL` | `NULL` | — | Linked strategic or ESG programme objective. |
| `governance_board_json` | `JSONB` | `NULL` | `NULL` | — | Steering committee members and escalation thresholds (replaces starter `governance_board`). |
| `baseline_start_on` | `DATE` | `NULL` | `NULL` | — | Authoritative baseline start date (consolidates starter `starts_on` / `baseline_window` per FF-B2-024). |
| `baseline_end_on` | `DATE` | `NULL` | `NULL` | `CHECK (baseline_end_on IS NULL OR baseline_start_on IS NULL OR baseline_end_on >= baseline_start_on)` | Authoritative baseline finish date (consolidates starter `ends_on` / `baseline_window`). |
| `forecast_start_on` | `DATE` | `NULL` | `NULL` | — | Current forecast start date (consolidates starter `forecast_window`). |
| `forecast_end_on` | `DATE` | `NULL` | `NULL` | `CHECK (forecast_end_on IS NULL OR forecast_start_on IS NULL OR forecast_end_on >= forecast_start_on)` | Current forecast finish date. |
| `actual_start_on` | `DATE` | `NULL` | `NULL` | — | Actual mobilisation start date (consolidates starter `actual_window`). |
| `actual_end_on` | `DATE` | `NULL` | `NULL` | `CHECK (actual_end_on IS NULL OR actual_start_on IS NULL OR actual_end_on >= actual_start_on)` | Actual practical completion date. |
| `currency_code` | `CHAR(3)` | `NOT NULL` | — | `CHECK (currency_code ~ '^[A-Z]{3}$')` *(2E `2E-MC-04`)* | ISO 4217 project control currency (zero `'USD'` default; replaces starter `currency`). |
| `approved_budget` | `NUMERIC(20,6)` | `NULL` | `NULL` | `CHECK (approved_budget IS NULL OR approved_budget >= 0)` | Approved baseline capital/revenue budget. |
| `contingency_amount` | `NUMERIC(20,6)` | `NULL` | `NULL` | `CHECK (contingency_amount IS NULL OR contingency_amount >= 0)` | Approved contingency reserve. |
| `committed_cost` | `NUMERIC(20,6)` | `NULL` | `NULL` | `CHECK (committed_cost IS NULL OR committed_cost >= 0)` | Sum of committed POs and contracted obligations. |
| `actual_cost` | `NUMERIC(20,6)` | `NULL` | `NULL` | `CHECK (actual_cost IS NULL OR actual_cost >= 0)` | Cumulative posted actual expenditure. |
| `forecast_cost` | `NUMERIC(20,6)` | `NULL` | `NULL` | `CHECK (forecast_cost IS NULL OR forecast_cost >= 0)` | Remaining forecast expenditure. |
| `estimate_at_completion` | `NUMERIC(20,6)` | `NULL` | `NULL` | `CHECK (estimate_at_completion IS NULL OR estimate_at_completion >= 0)` | Current EAC financial projection. |
| `funding_source_code` | `VARCHAR(60)` | `NULL` | `NULL` | Lookup `funding_source` (`enterprise_module_lookups`) | Capital/OPEX/grant/tenant-contribution funding source code. |
| `procurement_strategy` | `VARCHAR(60)` | `NULL` | `NULL` | Lookup `procurement_strategy` (`enterprise_module_lookups`) | Delivery route (`design_and_build`, `traditional_tender`, `framework_call_off`, `in_house`). |
| `project_risk_rating` | `VARCHAR(20)` | `NOT NULL` | `'medium'` | `CHECK` | `'low'`, `'medium'`, `'high'`, `'critical'`. |
| `change_control_state` | `VARCHAR(30)` | `NOT NULL` | `'baselined'` | `CHECK` | `'unbaselined'`, `'baselined'`, `'change_pending'`, `'rebaselined'`, `'frozen'`. |
| `handover_status` | `VARCHAR(24)` | `NOT NULL` | `'not_started'` | `CHECK` | `'not_started'`, `'commissioning'`, `'snagging'`, `'partial_handover'`, `'handed_over'`, `'defects_liability'`, `'closed'`. |
| `benefits_plan_json` | `JSONB` | `NULL` | `NULL` | — | Quantified operational, energy, and financial benefits tracking (replaces starter `benefits_plan`). |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'proposed'` | `CHECK` | `'proposed'`, `'initiation'`, `'planning'`, `'approved'`, `'in_delivery'`, `'on_hold'`, `'practical_completion'`, `'closed'`, `'cancelled'`. |
| `business_unit_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, business_unit_id)` → `business_units` `[2A]` | Sponsoring Business Unit. |
| `cost_centre_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, cost_centre_id)` → `cost_centres` `[2A]` | Primary capital/project Cost Centre. |
| `external_reference` | `VARCHAR(160)` | `NULL` | `NULL` | — | External ERP/PPM/WBS project reference. |
| `source_system` | `VARCHAR(80)` | `NULL` | `NULL` | — | Originating PPM/ERP system identifier. |
| `data_owner_user_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, data_owner_user_id)` → `account_memberships` `[2A]` | Data governance owner. |
| `record_classification` | `VARCHAR(40)` | `NULL` | `'internal'` | `CHECK` | `'public'`, `'internal'`, `'confidential'`, `'restricted'`. |
| `effective_from` | `DATE` | `NULL` | `NULL` | — | Governance effective start date. |
| `effective_to` | `DATE` | `NULL` | `NULL` | `CHECK` | Governance effective end date (`>= effective_from`). |
| `approval_state` | `VARCHAR(30)` | `NULL` | `'draft'` | `CHECK` | `'draft'`, `'pending_approval'`, `'approved'`, `'rejected'`, `'superseded'`. |
| `change_reason` | `TEXT` | `NULL` | `NULL` | — | Governance change justification. |
| `locked_by_user_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, locked_by_user_id)` → `account_memberships` `[2A]` | Active edit lock holder. |
| `locked_until` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Edit lock expiry. |
| `retention_policy_code` | `VARCHAR(50)` | `NULL` | `NULL` | — | Retention classification code. |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Legal hold indicator blocking archival/purge. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_projects (id)`. `Account-Safe Unique Key`: `uq_projects_account_id_id (account_id, id)` *(satisfies `[2C]` `move_requests.project_id`)*.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, portfolio_id)` → `property_portfolios(account_id, id)` `[2B]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, contract_id)` → `contracts(account_id, id)` `[2A]`; `(account_id, sponsor_membership_id)`, `(account_id, manager_membership_id)`, `(account_id, data_owner_user_id)`, `(account_id, locked_by_user_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, business_unit_id)` → `business_units(account_id, id)` `[2A]`; `(account_id, cost_centre_id)` → `cost_centres(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_projects_account_code` on `(account_id, lower(project_code)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `currency_code ~ '^[A-Z]{3}$'`, all 6 non-negative monetary checks, 3 date-window pairs (`baseline`, `forecast`, `actual`), `project_risk_rating`, `change_control_state`, `handover_status`, `status`, `record_classification`, `approval_state`, effective dates, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_projects_site_status` on `(account_id, site_id, status) WHERE archived_at IS NULL`; `ix_projects_portfolio_status` on `(account_id, portfolio_id, status) WHERE archived_at IS NULL`; `ix_projects_manager` on `(account_id, manager_membership_id, status) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Emit `audit_logs` on budget baseline / status / handover transitions; prevent archiving while active `project_change_requests` or unclosed POs exist; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Satisfies Package 2C forward FK `move_requests.project_id` (Table 14 `[2C]`). `1:N` to `project_tasks`, `project_milestones`, `project_budget_lines`, `project_risks`, `project_change_requests`. **Stage 3 RLS Scope Class:** `Account-Scoped (Portfolio/Site & Capital Programme Role Scope)`.

---

#### Table 24: `facilityflow.project_tasks`
- **Disposition & Source:** `Modify` (`project_tasks` — backfills **Batch 2 missing `account_id`** [`7/10`] + audit/version/soft-archive; adds materialized hierarchy `path_ids`/`depth` and acyclic same-project checks on `parent_task_id` and `predecessor_task_id`)
- **Business Purpose:** Hierarchical Work Breakdown Structure (WBS) work packages and deliverable tasks inside a project, supporting parent-child roll-up, finish-to-start predecessor sequencing, assignment, and percentage completion tracking.
- **Module & Domain:** M10 Projects & Capital Works — Domain 6 | **Target Milestone:** M7
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Mutable Business` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2G; Dictionary `project_tasks`; Starter SQL `project_tasks`; Batch 2 FF-B2-006 & FF-B2-025.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_project_tasks`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)`; `UQ (account_id, project_id, id)` | **Backfilled per FF-B2-006.** Owning FacilityFlow Account. |
| `project_id` | `UUID` | `NOT NULL` | — | `FK (account_id, project_id)` → `projects`; `UQ (account_id, project_id, id)` | Parent project. |
| `parent_task_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, project_id, parent_task_id)` → `project_tasks` | Optional same-project parent WBS task (`parent_task_id <> id`; Stage 4 acyclic guard). |
| `predecessor_task_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, project_id, predecessor_task_id)` → `project_tasks` | Optional same-project predecessor dependency (`predecessor_task_id <> id`; Stage 4 acyclic guard). |
| `path_ids` | `UUID[]` | `NOT NULL` | `'{}'::uuid[]` | GIN index | Materialized WBS ancestry array maintained by Stage 4 trigger (**FF-B2-025** cycle protection). |
| `depth` | `SMALLINT` | `NOT NULL` | `0` | `CHECK (depth >= 0 AND depth <= 10)` | WBS nesting depth (`0` = root work package). |
| `task_code` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, project_id, lower(task_code)) WHERE archived_at IS NULL` | Project-unique WBS code (e.g., `WBS-1.2.1`). |
| `name` | `VARCHAR(200)` | `NOT NULL` | — | — | Task or work-package title. |
| `description` | `TEXT` | `NULL` | `NULL` | — | Deliverable specification. |
| `assigned_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, assigned_membership_id)` → `account_memberships` `[2A]` | Assigned individual task lead (replaces starter `assigned_user_id`). |
| `assigned_team_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, assigned_team_id)` → `teams` `[2A]` | Optional assigned delivery team. |
| `starts_on` | `DATE` | `NULL` | `NULL` | — | Planned or actual start date. |
| `ends_on` | `DATE` | `NULL` | `NULL` | `CHECK (ends_on IS NULL OR starts_on IS NULL OR ends_on >= starts_on)` | Planned or actual end date. |
| `progress_pct` | `NUMERIC(5,2)` | `NOT NULL` | `0.00` | `CHECK (progress_pct >= 0 AND progress_pct <= 100)` | Percentage completion (`0.00`–`100.00`). |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'not_started'` | `CHECK` | `'not_started'`, `'in_progress'`, `'blocked'`, `'completed'`, `'cancelled'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_project_tasks (id)`. `Account-Safe Unique Keys`: `uq_project_tasks_account_id_id (account_id, id)` and `uq_project_tasks_account_proj_id (account_id, project_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, project_id)` → `projects(account_id, id)`; `(account_id, project_id, parent_task_id)` & `(account_id, project_id, predecessor_task_id)` → `project_tasks(account_id, project_id, id)`; `(account_id, assigned_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, assigned_team_id)` → `teams(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_project_tasks_project_code` on `(account_id, project_id, lower(task_code)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `parent_task_id IS NULL OR parent_task_id <> id`, `predecessor_task_id IS NULL OR predecessor_task_id <> id`, `depth BETWEEN 0 AND 10`, `ends_on >= starts_on`, `progress_pct BETWEEN 0 AND 100`, `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_project_tasks_project_status` on `(account_id, project_id, status) WHERE archived_at IS NULL`; `ix_project_tasks_path_gin` (GIN on `path_ids`); `ix_project_tasks_assigned` on `(account_id, assigned_membership_id, status) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Maintain `path_ids` and `depth` and reject cycles on `parent_task_id` and `predecessor_task_id`; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Child WBS table of `projects` (Table 23); optionally referenced by `project_budget_lines.work_package_id` (Table 26). **Stage 3 RLS Scope Class:** `Account-Scoped (Inherits Project Visibility)`.

---

#### Table 25: `facilityflow.project_milestones`
- **Disposition & Source:** `Modify` (`project_milestones` — upgrades `approver_user_id` → `approver_membership_id` `[2A]`, links `evidence_document_id` → `documents` [T60], adds optional nullable `contract_milestone_id` → `contract_milestones` `[2A]` without coupling M10 to M08, adds soft-archive)
- **Business Purpose:** Stage-gate governance and delivery milestones tracking baseline vs. forecast vs. actual achievement dates, formal acceptance criteria, evidence documentation, and sign-off state.
- **Module & Domain:** M10 Projects & Capital Works — Domain 6 | **Target Milestone:** M7
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None` *(optional nullable `contract_milestone_id` → `contract_milestones` `[2A]`)*
- **Source References:** Stage 1 §2G; Dictionary `project_milestones`; Starter SQL `project_milestones`; Package 2A `contract_milestones`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_project_milestones`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `project_id` | `UUID` | `NOT NULL` | — | `FK (account_id, project_id)` → `projects` | Parent project. |
| `milestone_code` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, project_id, lower(milestone_code)) WHERE archived_at IS NULL` | Project-unique milestone code (e.g., `G3-DESIGN-FREEZE`). |
| `name` | `VARCHAR(200)` | `NOT NULL` | — | — | Milestone title. |
| `gate_type` | `VARCHAR(40)` | `NULL` | `NULL` | Lookup `milestone_gate_type` (`enterprise_module_lookups`) | Stage-gate class (`business_case`, `design_freeze`, `mobilisation`, `practical_completion`, `handover`, `payment_gate`). |
| `baseline_date` | `DATE` | `NULL` | `NULL` | — | Approved baseline target date. |
| `forecast_date` | `DATE` | `NULL` | `NULL` | — | Current forecast date. |
| `actual_date` | `DATE` | `NULL` | `NULL` | — | Actual achievement date. |
| `acceptance_criteria` | `TEXT` | `NULL` | `NULL` | — | Verifiable gate exit criteria. |
| `approver_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, approver_membership_id)` → `account_memberships` `[2A]` | Gate approver (replaces starter `approver_user_id`). |
| `approval_state` | `VARCHAR(24)` | `NOT NULL` | `'pending'` | `CHECK` | `'pending'`, `'submitted'`, `'approved'`, `'rejected'`, `'waived'`. |
| `approved_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Formal sign-off timestamp. |
| `evidence_document_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, evidence_document_id)` → `documents` | Handover/gate completion certificate or evidence pack. |
| `contract_milestone_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, contract_milestone_id)` → `contract_milestones` `[2A]` | Optional linkage to commercial contract payment/delivery milestone (Feature-independent). |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_project_milestones (id)`. `Account-Safe Unique Key`: `uq_project_milestones_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, project_id)` → `projects(account_id, id)`; `(account_id, approver_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, evidence_document_id)` → `documents(account_id, id)`; `(account_id, contract_milestone_id)` → `contract_milestones(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_project_milestones_project_code` on `(account_id, project_id, lower(milestone_code)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `approval_state`, `approved_at IS NULL OR approval_state = 'approved'`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_project_milestones_project_date` on `(account_id, project_id, forecast_date) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Emit `audit_logs` on gate approval/rejection; require `actual_date IS NOT NULL` when `approval_state = 'approved'`; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Child milestone gate register of `projects` (Table 23) with optional commercial bridge to `contract_milestones` `[2A]`. **Stage 3 RLS Scope Class:** `Account-Scoped (Inherits Project Visibility)`.

---

#### Table 26: `facilityflow.project_budget_lines`
- **Disposition & Source:** `Modify` (`project_budget_lines` — upgrades all monetary amounts to `NUMERIC(20,6)` + reporting-currency FX snapshot `NUMERIC(18,8)`, wires `work_package_id` → same-project `project_tasks` [T24], adds optional `cost_centre_id` → `cost_centres` `[2A]`, enforces period order, adds soft-archive)
- **Business Purpose:** Versioned project cost-plan breakdown lines tracking budgeted, committed, actual, and forecast expenditure by WBS work package, cost code, cost category, and fiscal period in both transaction and reporting currencies.
- **Module & Domain:** M10 Projects & Capital Works — Domain 6 | **Target Milestone:** M7
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Mutable Business` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2G; Dictionary `project_budget_lines`; Starter SQL `project_budget_lines`; Package 2C Multi-Currency Standard.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_project_budget_lines`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `project_id` | `UUID` | `NOT NULL` | — | `FK (account_id, project_id)` → `projects` | Parent project. |
| `budget_version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (budget_version >= 1)` | Baseline/re-baseline budget revision number (`1`, `2`, ...). |
| `cost_code` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, project_id, budget_version, lower(cost_code), COALESCE(period_start, DATE '1900-01-01')) WHERE archived_at IS NULL` | Project/GL cost element code. |
| `cost_category` | `VARCHAR(40)` | `NOT NULL` | — | Lookup `project_cost_category` (`enterprise_module_lookups`) | Cost bucket (`construction`, `design_fees`, `equipment`, `contingency`, `internal_labour`, `statutory_fees`). |
| `work_package_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, project_id, work_package_id)` → `project_tasks` | Optional same-project WBS work package linkage. |
| `cost_centre_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, cost_centre_id)` → `cost_centres` `[2A]` | Structured Cost Centre FK (supplements starter `cost_centre` code). |
| `cost_centre_code` | `VARCHAR(60)` | `NULL` | `NULL` | — | Optional external ERP cost-centre code snapshot (preserves starter `cost_centre`). |
| `period_start` | `DATE` | `NULL` | `NULL` | — | Fiscal/phasing period start date. |
| `period_end` | `DATE` | `NULL` | `NULL` | `CHECK (period_end IS NULL OR period_start IS NULL OR period_end >= period_start)` | Fiscal/phasing period end date. |
| `currency_code` | `CHAR(3)` | `NOT NULL` | — | `CHECK (currency_code ~ '^[A-Z]{3}$')` *(2E `2E-MC-04`)* | ISO 4217 line currency (replaces starter `currency`). |
| `budget_amount` | `NUMERIC(20,6)` | `NOT NULL` | — | `CHECK (budget_amount >= 0)` | Approved budget allocation in `currency_code`. |
| `committed_amount` | `NUMERIC(20,6)` | `NOT NULL` | `0` | `CHECK (committed_amount >= 0)` | Committed spend in `currency_code`. |
| `actual_amount` | `NUMERIC(20,6)` | `NOT NULL` | `0` | `CHECK (actual_amount >= 0)` | Posted actual spend in `currency_code`. |
| `forecast_amount` | `NUMERIC(20,6)` | `NOT NULL` | `0` | `CHECK (forecast_amount >= 0)` | Forecast remaining spend in `currency_code`. |
| `reporting_currency_code` | `CHAR(3)` | `NOT NULL` | — | `CHECK (reporting_currency_code ~ '^[A-Z]{3}$')` *(2E `2E-MC-04`)* | ISO 4217 account/project reporting currency. |
| `exchange_rate` | `NUMERIC(18,8)` | `NOT NULL` | `1.00000000` | `CHECK (exchange_rate > 0)` | FX conversion multiplier (`currency_code` → `reporting_currency_code`). |
| `budget_amount_reporting` | `NUMERIC(20,6)` | `NOT NULL` | — | `CHECK (budget_amount_reporting >= 0)` | Budget allocation converted to `reporting_currency_code`. |
| `committed_amount_reporting` | `NUMERIC(20,6)` | `NOT NULL` | `0` | `CHECK (committed_amount_reporting >= 0)` | Committed spend in `reporting_currency_code`. |
| `actual_amount_reporting` | `NUMERIC(20,6)` | `NOT NULL` | `0` | `CHECK (actual_amount_reporting >= 0)` | Actual spend in `reporting_currency_code`. |
| `forecast_amount_reporting` | `NUMERIC(20,6)` | `NOT NULL` | `0` | `CHECK (forecast_amount_reporting >= 0)` | Forecast spend in `reporting_currency_code`. |
| `notes` | `TEXT` | `NULL` | `NULL` | — | Variance or phasing commentary. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_project_budget_lines (id)`. `Account-Safe Unique Key`: `uq_project_budget_lines_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, project_id)` → `projects(account_id, id)`; `(account_id, project_id, work_package_id)` → `project_tasks(account_id, project_id, id)`; `(account_id, cost_centre_id)` → `cost_centres(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_project_budget_lines_ver_code_period` on `(account_id, project_id, budget_version, lower(cost_code), COALESCE(period_start, DATE '1900-01-01')) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `budget_version >= 1`, `period_end >= period_start`, both ISO 4217 checks, `exchange_rate > 0`, `currency_code <> reporting_currency_code OR exchange_rate = 1`, all 8 non-negative amount checks, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_project_budget_lines_project_ver` on `(account_id, project_id, budget_version) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Compute/validate `*_reporting` amounts from `exchange_rate` within rounding tolerance; prevent editing frozen prior `budget_version` lines; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Financial breakdown child of `projects` (Table 23) and optional `project_tasks` (Table 24). **Stage 3 RLS Scope Class:** `Account-Scoped (Finance & Project Controls Role Scope)`.

---

#### Table 27: `facilityflow.project_risks`
- **Disposition & Source:** `Modify` (`project_risks` — upgrades `owner_user_id` → `owner_membership_id` `[2A]`, adds optional `linked_risk_assessment_id` → `risk_assessments` [T29], bounds `probability`/`impact` 1–5, adds soft-archive)
- **Business Purpose:** Project RAID risk and issue log capturing schedule, cost, commercial, technical, and safety delivery risks, quantitative scores, mitigation/contingency plans, and optional linkage to operational H&S risk assessments.
- **Module & Domain:** M10 Projects & Capital Works — Domain 6 | **Target Milestone:** M7
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Mutable Business` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2G; Dictionary `project_risks`; Starter SQL `project_risks`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_project_risks`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `project_id` | `UUID` | `NOT NULL` | — | `FK (account_id, project_id)` → `projects` | Parent project. |
| `risk_number` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, project_id, lower(risk_number)) WHERE archived_at IS NULL` | Project-unique RAID risk/issue code (e.g., `RSK-004`). |
| `risk_type` | `VARCHAR(24)` | `NOT NULL` | `'risk'` | `CHECK` | `'risk'`, `'issue'`, `'assumption'`, `'dependency'`, `'opportunity'`. |
| `description` | `TEXT` | `NOT NULL` | — | — | Risk/issue statement and potential consequence. |
| `probability` | `SMALLINT` | `NULL` | `NULL` | `CHECK (probability IS NULL OR (probability BETWEEN 1 AND 5))` | Likelihood score (`1`–`5`). |
| `impact` | `SMALLINT` | `NULL` | `NULL` | `CHECK (impact IS NULL OR (impact BETWEEN 1 AND 5))` | Severity/impact score (`1`–`5`). |
| `risk_score` | `NUMERIC(8,2)` | `NULL` | `NULL` | `CHECK (risk_score IS NULL OR risk_score >= 0)` | Calculated risk score (`probability * impact` or weighted matrix score). |
| `owner_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, owner_membership_id)` → `account_memberships` `[2A]` | Risk action owner (replaces starter `owner_user_id`). |
| `linked_risk_assessment_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, linked_risk_assessment_id)` → `risk_assessments` | Optional cross-module link to formal M11 H&S `risk_assessments` (Table 29). |
| `mitigation_plan` | `TEXT` | `NULL` | `NULL` | — | Preventive mitigation actions. |
| `contingency_plan` | `TEXT` | `NULL` | `NULL` | — | Fallback plan if the risk materialises. |
| `due_date` | `DATE` | `NULL` | `NULL` | — | Target mitigation review/completion date. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'open'` | `CHECK` | `'open'`, `'mitigating'`, `'escalated'`, `'materialised'`, `'closed'`, `'accepted'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_project_risks (id)`. `Account-Safe Unique Key`: `uq_project_risks_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, project_id)` → `projects(account_id, id)`; `(account_id, owner_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, linked_risk_assessment_id)` → `risk_assessments(account_id, id)`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_project_risks_project_number` on `(account_id, project_id, lower(risk_number)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `risk_type`, `probability BETWEEN 1 AND 5`, `impact BETWEEN 1 AND 5`, `risk_score >= 0`, `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_project_risks_project_status` on `(account_id, project_id, status, risk_score DESC) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Auto-derive `risk_score = probability * impact` when both inputs provided and score omitted; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Project RAID register child of `projects` (Table 23), optionally linked to `risk_assessments` (Table 29). **Stage 3 RLS Scope Class:** `Account-Scoped (Inherits Project Visibility)`.

---

#### Table 28: `facilityflow.project_change_requests`
- **Disposition & Source:** `Modify` (`project_change_requests` — upgrades signed `cost_impact` to `NUMERIC(20,6)` + ISO 4217 `currency_code`, upgrades `requested_by`/`approved_by` → `account_memberships` `[2A]`, enforces segregation-of-duties `approved_by_membership_id <> requested_by_membership_id`, adds `supporting_document_id`, adds soft-archive)
- **Business Purpose:** Formal project scope, cost, schedule, and design variation control register enforcing justification, impact quantification, segregation of duties, and auditable governance approval before re-baselining.
- **Module & Domain:** M10 Projects & Capital Works — Domain 6 | **Target Milestone:** M7
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2G; Dictionary `project_change_requests`; Starter SQL `project_change_requests`; Package 2C Multi-Currency Standard.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_project_change_requests`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `project_id` | `UUID` | `NOT NULL` | — | `FK (account_id, project_id)` → `projects` | Parent project. |
| `change_number` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, project_id, lower(change_number)) WHERE archived_at IS NULL` | Project-unique variation/change request identifier (e.g., `CR-007`). |
| `change_type` | `VARCHAR(40)` | `NOT NULL` | — | `CHECK` | `'scope'`, `'budget'`, `'schedule'`, `'design'`, `'regulatory'`, `'combined'`. |
| `description` | `TEXT` | `NOT NULL` | — | — | Detailed description of proposed variation. |
| `business_justification` | `TEXT` | `NOT NULL` | — | — | Commercial, statutory, or operational rationale. |
| `currency_code` | `CHAR(3)` | `NOT NULL` | — | `CHECK (currency_code ~ '^[A-Z]{3}$')` *(2E `2E-MC-04`)* | ISO 4217 currency of `cost_impact` (inherits parent `projects.currency_code` by default). |
| `cost_impact` | `NUMERIC(20,6)` | `NULL` | `NULL` | — | Signed financial delta (positive = increase, negative = value-engineering saving). |
| `schedule_impact_days` | `INTEGER` | `NULL` | `NULL` | — | Signed schedule delta in calendar days (negative = acceleration). |
| `risk_impact_json` | `JSONB` | `NULL` | `NULL` | — | Structured risk/benefit impact summary (replaces starter `risk_impact`). |
| `supporting_document_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, supporting_document_id)` → `documents` | Optional variation quotation or technical justification pack. |
| `requested_by_membership_id` | `UUID` | `NOT NULL` | — | `FK (account_id, requested_by_membership_id)` → `account_memberships` `[2A]` | Change requester (replaces starter `requested_by`). |
| `approved_by_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, approved_by_membership_id)` → `account_memberships` `[2A]` | Change approver (replaces starter `approved_by`; SoD enforced). |
| `decision` | `VARCHAR(24)` | `NOT NULL` | `'pending'` | `CHECK` | `'draft'`, `'pending'`, `'under_review'`, `'approved'`, `'rejected'`, `'deferred'`, `'withdrawn'`. |
| `decision_reason` | `TEXT` | `NULL` | `NULL` | — | Governance decision rationale. |
| `approved_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Approval/decision timestamp. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_project_change_requests (id)`. `Account-Safe Unique Key`: `uq_project_change_requests_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, project_id)` → `projects(account_id, id)`; `(account_id, supporting_document_id)` → `documents(account_id, id)`; `(account_id, requested_by_membership_id)`, `(account_id, approved_by_membership_id)` → `account_memberships(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_project_cr_project_number` on `(account_id, project_id, lower(change_number)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `change_type`, `currency_code ~ '^[A-Z]{3}$'`, `decision`, `approved_by_membership_id IS NULL OR approved_by_membership_id <> requested_by_membership_id` *(SoD)*, `(decision = 'approved' AND approved_by_membership_id IS NOT NULL AND approved_at IS NOT NULL) OR decision <> 'approved'`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_project_cr_project_decision` on `(account_id, project_id, decision) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Emit `audit_logs` on decision change; lock `cost_impact`/`schedule_impact_days`/`description` once `decision IN ('approved','rejected')`; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Formal variation control child of `projects` (Table 23). **Stage 3 RLS Scope Class:** `Account-Scoped (Project Governance & Approver Scope)`.

---

### Group D6 — Module 11: Safety & Risk Management (Tables 29–36)

> **Module 11 Scope Coverage:** Covers H&S risk assessments and layered risk controls, Permits to Work (PTW) with gas-testing and rescue plans, the new `work_order_permits` bridge eliminating the circular `work_orders ↔ permits_to_work` FK while supporting multi-permit operations, site emergency plans, incident/near-miss/environmental-release reporting with restricted PII isolation, confidential witness statements, and incident corrective/preventive actions. Resolves Package 2C forward FKs `work_orders.risk_assessment_id`, `work_orders.permit_id`, and `job_plans.default_risk_assessment_id`.

---

#### Table 29: `facilityflow.risk_assessments`
- **Disposition & Source:** `Modify` (`risk_assessments` — closes **FF-B2-024** consolidating `initial_likelihood`/`likelihood_inherent`, `initial_severity`/`severity_inherent`, `review_due`/`next_review_at`, and `controls_json`/`existing_controls`; reconciles **Batch 2 §2 #12** `risk_acceptance_membership_id` FK; satisfies `[2C]` `work_orders.risk_assessment_id` & `job_plans.default_risk_assessment_id`)
- **Business Purpose:** Formal health, safety, and environmental hazard & risk assessment master defining exposure scenarios, affected persons, inherent vs. residual risk scoring, control summaries, risk-acceptance sign-off, and mandatory periodic review schedules.
- **Module & Domain:** M11 Safety & Risk Management — Domain 4 | **Target Milestone:** M4
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2H; Dictionary `risk_assessments`; Starter SQL `risk_assessments`; Package 2C `work_orders.risk_assessment_id` & `job_plans.default_risk_assessment_id`; Batch 2 §2 #12 & FF-B2-024.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_risk_assessments`) | Surrogate key *(satisfies `[2C]` `work_orders.risk_assessment_id` & `job_plans.default_risk_assessment_id`)*. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `risk_code` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, lower(risk_code)) WHERE archived_at IS NULL` | Account-unique risk assessment reference (e.g., `RA-HV-012`). |
| `title` | `VARCHAR(200)` | `NOT NULL` | — | — | Risk assessment title. |
| `hazard_code` | `VARCHAR(60)` | `NULL` | `NULL` | Lookup `hazard_code` (`enterprise_module_lookups`) | Standardised hazard taxonomy code. |
| `hazard_category` | `VARCHAR(60)` | `NOT NULL` | — | Lookup `hazard_category` (`enterprise_module_lookups`) | Hazard class (`electrical`, `working_at_height`, `confined_space`, `asbestos`, `legionella`, `chemical`, `fire`). |
| `hazard` | `TEXT` | `NOT NULL` | — | — | Specific hazard description. |
| `exposure_scenario` | `TEXT` | `NOT NULL` | — | — | How harm or exposure could occur. |
| `persons_at_risk` | `TEXT[]` | `NOT NULL` | `'{}'::text[]` | — | Affected groups (`['technicians','contractors','building_occupants','visitors']`). |
| `site_id` | `UUID` | `NOT NULL` | — | `FK (account_id, site_id)` → `sites` `[2B]` | Mandatory Site anchor. |
| `location_node_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id, location_node_id)` → `location_nodes` `[2B]` | Optional same-site Location Node. |
| `asset_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id, asset_id)` → `assets` `[2C]` | Optional same-site target Asset. |
| `likelihood_inherent` | `SMALLINT` | `NOT NULL` | — | `CHECK (likelihood_inherent BETWEEN 1 AND 5)` | Inherent likelihood prior to controls (consolidates starter `initial_likelihood` per FF-B2-024). |
| `severity_inherent` | `SMALLINT` | `NOT NULL` | — | `CHECK (severity_inherent BETWEEN 1 AND 5)` | Inherent severity prior to controls (consolidates starter `initial_severity` per FF-B2-024). |
| `inherent_risk_score` | `NUMERIC(8,2)` | `NOT NULL` | — | `CHECK (inherent_risk_score >= 1)` | Calculated inherent score (consolidates starter `initial_risk_score`). |
| `existing_controls_json` | `JSONB` | `NOT NULL` | `'[]'::jsonb` | — | Summary control baseline JSON (consolidates starter `controls_json` & `existing_controls` per FF-B2-024; detailed controls live in Table 30 `risk_controls`). |
| `control_effectiveness` | `VARCHAR(24)` | `NULL` | `NULL` | `CHECK` | `'effective'`, `'partially_effective'`, `'ineffective'`, `'unverified'`. |
| `likelihood_residual` | `SMALLINT` | `NULL` | `NULL` | `CHECK (likelihood_residual IS NULL OR (likelihood_residual BETWEEN 1 AND 5))` | Residual likelihood after controls. |
| `severity_residual` | `SMALLINT` | `NULL` | `NULL` | `CHECK (severity_residual IS NULL OR (severity_residual BETWEEN 1 AND 5))` | Residual severity after controls. |
| `residual_risk_score` | `NUMERIC(8,2)` | `NULL` | `NULL` | `CHECK (residual_risk_score IS NULL OR residual_risk_score >= 1)` | Calculated residual risk score (replaces untyped `residual_risk JSONB` alongside `residual_risk_notes`). |
| `residual_risk_notes` | `TEXT` | `NULL` | `NULL` | — | Qualitative justification of residual risk acceptability. |
| `owner_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, owner_membership_id)` → `account_memberships` `[2A]` | Responsible safety/risk owner (replaces starter `owner_user_id`). |
| `risk_acceptance_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, risk_acceptance_membership_id)` → `account_memberships` `[2A]` | Formal residual-risk acceptor (reconciles **Batch 2 §2 #12** `risk_acceptance_user_id`). |
| `accepted_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Residual risk acceptance timestamp. |
| `next_review_due` | `DATE` | `NULL` | `NULL` | — | Next mandatory periodic review date (consolidates starter `review_due` & `next_review_at` per FF-B2-024). |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK` | `'draft'`, `'under_review'`, `'approved'`, `'review_overdue'`, `'superseded'`, `'retired'`. |
| `business_unit_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, business_unit_id)` → `business_units` `[2A]` | Owning Business Unit. |
| `external_reference` | `VARCHAR(160)` | `NULL` | `NULL` | — | External EHS register reference. |
| `source_system` | `VARCHAR(80)` | `NULL` | `NULL` | — | Originating EHS system. |
| `data_owner_user_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, data_owner_user_id)` → `account_memberships` `[2A]` | Data governance owner. |
| `record_classification` | `VARCHAR(40)` | `NULL` | `'internal'` | `CHECK` | `'public'`, `'internal'`, `'confidential'`, `'restricted'`. |
| `effective_from` | `DATE` | `NULL` | `NULL` | — | Validity start date. |
| `effective_to` | `DATE` | `NULL` | `NULL` | `CHECK` | Validity end date (`>= effective_from`). |
| `approval_state` | `VARCHAR(30)` | `NULL` | `'draft'` | `CHECK` | `'draft'`, `'pending_approval'`, `'approved'`, `'rejected'`, `'superseded'`. |
| `change_reason` | `TEXT` | `NULL` | `NULL` | — | Governance change justification. |
| `locked_by_user_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, locked_by_user_id)` → `account_memberships` `[2A]` | Active edit lock holder. |
| `locked_until` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Edit lock expiry. |
| `retention_policy_code` | `VARCHAR(50)` | `NULL` | `NULL` | — | Statutory EHS retention code. |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Legal hold flag blocking archival/purge. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_risk_assessments (id)`. `Account-Safe Unique Key`: `uq_risk_assessments_account_id_id (account_id, id)` *(satisfies `[2C]` `work_orders.risk_assessment_id` & `job_plans.default_risk_assessment_id`)*.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, site_id, location_node_id)` → `location_nodes(account_id, site_id, id)` `[2B]`; `(account_id, site_id, asset_id)` → `assets(account_id, site_id, id)` `[2C]`; `(account_id, owner_membership_id)`, `(account_id, risk_acceptance_membership_id)`, `(account_id, data_owner_user_id)`, `(account_id, locked_by_user_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, business_unit_id)` → `business_units(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_risk_assessments_account_code` on `(account_id, lower(risk_code)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `likelihood_inherent`, `severity_inherent`, `inherent_risk_score >= 1`, `likelihood_residual`, `severity_residual`, `residual_risk_score >= 1`, `control_effectiveness`, `status`, `record_classification`, `approval_state`, effective date order, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_risk_assessments_site_status` on `(account_id, site_id, status, next_review_due) WHERE archived_at IS NULL`; `ix_risk_assessments_asset` on `(account_id, asset_id) WHERE asset_id IS NOT NULL AND archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Compute `inherent_risk_score` / `residual_risk_score` if omitted; emit `audit_logs` on risk-acceptance or approval state change; block archiving while referenced by active `permits_to_work`; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Satisfies Package 2C forward FKs `work_orders.risk_assessment_id` (Table 36 `[2C]`) and `job_plans.default_risk_assessment_id` (Table 46 `[2C]`). `1:N` to `risk_controls` (Table 30); optionally referenced by `permits_to_work` (Table 31) and `project_risks` (Table 27). **Stage 3 RLS Scope Class:** `Account-Scoped (Site Scope + EHS Role Controls)`.

---

#### Table 30: `facilityflow.risk_controls`
- **Disposition & Source:** `Modify` (`risk_controls` — upgrades `control_owner_id` → `control_owner_membership_id` `[2A]`, links `evidence_document_id` → `documents` [T60], enforces hierarchy-of-controls taxonomy, adds soft-archive)
- **Business Purpose:** Structured hierarchy-of-controls register attached to a Risk Assessment detailing elimination, substitution, engineering, administrative, and PPE controls along with verification methods, schedules, and effectiveness evidence.
- **Module & Domain:** M11 Safety & Risk Management — Domain 4 | **Target Milestone:** M4
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Mutable Business` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2H; Dictionary `risk_controls`; Starter SQL `risk_controls`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_risk_controls`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `risk_assessment_id` | `UUID` | `NOT NULL` | — | `FK (account_id, risk_assessment_id)` → `risk_assessments` | Parent Risk Assessment. |
| `control_code` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, risk_assessment_id, lower(control_code)) WHERE archived_at IS NULL` | Unique control identifier within the assessment. |
| `control_type` | `VARCHAR(30)` | `NOT NULL` | — | `CHECK` | Hierarchy of controls: `'elimination'`, `'substitution'`, `'engineering'`, `'administrative'`, `'ppe'`, `'emergency_response'`. |
| `control_description` | `TEXT` | `NOT NULL` | — | — | Specific control measure specification. |
| `control_owner_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, control_owner_membership_id)` → `account_memberships` `[2A]` | Accountable control owner (replaces starter `control_owner_id`). |
| `verification_method` | `TEXT` | `NULL` | `NULL` | — | How compliance/effectiveness is verified. |
| `verification_frequency_json` | `JSONB` | `NULL` | `NULL` | — | Structured verification recurrence rule (replaces starter `verification_frequency`). |
| `last_verified_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Timestamp of most recent control verification. |
| `effectiveness` | `VARCHAR(24)` | `NULL` | `NULL` | `CHECK` | `'effective'`, `'partially_effective'`, `'ineffective'`, `'unverified'`. |
| `evidence_document_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, evidence_document_id)` → `documents` | Verification photo, certificate, or test report. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'active'` | `CHECK` | `'planned'`, `'active'`, `'degraded'`, `'retired'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_risk_controls (id)`. `Account-Safe Unique Key`: `uq_risk_controls_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, risk_assessment_id)` → `risk_assessments(account_id, id)`; `(account_id, control_owner_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, evidence_document_id)` → `documents(account_id, id)`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_risk_controls_ra_code` on `(account_id, risk_assessment_id, lower(control_code)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `control_type`, `effectiveness`, `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_risk_controls_ra_status` on `(account_id, risk_assessment_id, status) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Normalized child controls of `risk_assessments` (Table 29). **Stage 3 RLS Scope Class:** `Account-Scoped (Inherits Risk Assessment Site Scope)`.

---

#### Table 31: `facilityflow.permits_to_work`
- **Disposition & Source:** `Modify` (`permits_to_work` — **eliminates circular FK** by removing starter `work_order_id` and replacing with bridge `work_order_permits` [T32]; closes **FF-B2-016** splitting `rescue_plan` text + `rescue_plan_document_id`; closes **FF-B2-017** `permit_type VARCHAR(60)`; closes **FF-B2-024** consolidating `scope`/`work_scope`, `isolation_json`/`isolation_points`, `issued_by`/`issuer_user_id`, and generated `permit_window`; satisfies `[2C]` `work_orders.permit_id`)
- **Business Purpose:** High-risk Permit-to-Work (PTW) authorization master governing hot work, confined space entry, high-voltage/LOTO electrical isolation, excavation, roof/working-at-height, and pressure-system interventions with strict issuer/receiver segregation, gas testing, and rescue planning.
- **Module & Domain:** M11 Safety & Risk Management — Domain 4 | **Target Milestone:** M4
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2H; Dictionary `permits_to_work`; Starter SQL `permits_to_work`; Package 2C `work_orders.permit_id`; Batch 2 FF-B2-016, FF-B2-017 & FF-B2-024.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_permits_to_work`) | Surrogate key *(satisfies `[2C]` `work_orders.permit_id`)*. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `permit_number` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, lower(permit_number)) WHERE archived_at IS NULL` | Account-unique PTW number (e.g., `PTW-2026-00419`). |
| `permit_type` | `VARCHAR(60)` | `NOT NULL` | — | Lookup `permit_type` (`enterprise_module_lookups`) | Closes **FF-B2-017** (`VARCHAR(60)`): `hot_work`, `confined_space`, `electrical_loto`, `working_at_height`, `excavation`, `radiation`, `general_hazardous`. |
| `site_id` | `UUID` | `NOT NULL` | — | `FK (account_id, site_id)` → `sites` `[2B]` | Mandatory Site anchor. |
| `location_node_id` | `UUID` | `NOT NULL` | — | `FK (account_id, site_id, location_node_id)` → `location_nodes` `[2B]` | Mandatory same-site physical work zone. |
| `asset_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id, asset_id)` → `assets` `[2C]` | Optional same-site isolated Asset. |
| `contractor_vendor_profile_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, contractor_vendor_profile_id)` → `vendor_profiles` `[2A]` | Executing contractor Vendor Profile (replaces starter `contractor_supplier_id`). |
| `risk_assessment_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, risk_assessment_id)` → `risk_assessments` | Linked pre-work Risk Assessment (Table 29). |
| `work_scope` | `TEXT` | `NOT NULL` | — | — | Authoritative authorised scope of hazardous work (consolidates starter `scope` & `work_scope` per FF-B2-024). |
| `valid_from` | `TIMESTAMPTZ` | `NOT NULL` | — | — | Permit authorization start timestamp. |
| `valid_to` | `TIMESTAMPTZ` | `NOT NULL` | — | `CHECK (valid_to > valid_from)` | Permit authorization expiry timestamp. |
| `permit_window` | `TSTZRANGE` | `NOT NULL` | `GENERATED ALWAYS AS (tstzrange(valid_from, valid_to, '[)')) STORED` | GiST index | Stored generated range derived strictly from `valid_from`/`valid_to` (eliminates drift per FF-B2-024). |
| `isolation_points_json` | `JSONB` | `NULL` | `NULL` | — | LOTO isolation points, lock numbers, and verification sign-off (consolidates starter `isolation_json` & `isolation_points` per FF-B2-024). |
| `gas_test_results_json` | `JSONB` | `NULL` | `NULL` | — | Pre-entry and periodic atmospheric/LEL/O2/CO/H2S test readings (replaces starter `gas_test_results`). |
| `rescue_plan` | `TEXT` | `NULL` | `NULL` | — | Narrative rescue procedure (closes **FF-B2-016** alongside `rescue_plan_document_id`). |
| `rescue_plan_document_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, rescue_plan_document_id)` → `documents` | Attached formal rescue plan drawing/document (closes **FF-B2-016**). |
| `issuer_membership_id` | `UUID` | `NOT NULL` | — | `FK (account_id, issuer_membership_id)` → `account_memberships` `[2A]` | Authorised Permit Issuer (consolidates starter `issued_by` & `issuer_user_id` per FF-B2-024). |
| `receiver_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, receiver_membership_id)` → `account_memberships` `[2A]` | Permit Receiver / Person-in-Charge (replaces starter `received_by`; SoD `<> issuer_membership_id`). |
| `issued_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Formal live issuance timestamp. |
| `handback_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Permit surrender / safe handback timestamp. |
| `closed_by_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, closed_by_membership_id)` → `account_memberships` `[2A]` | Authorising person confirming de-isolation and safe closure. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK` | `'draft'`, `'pending_approval'`, `'approved'`, `'issued_live'`, `'suspended'`, `'handed_back'`, `'closed'`, `'expired'`, `'cancelled'`, `'revoked'`. |
| `business_unit_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, business_unit_id)` → `business_units` `[2A]` | Owning Business Unit. |
| `external_reference` | `VARCHAR(160)` | `NULL` | `NULL` | — | External ePTW system reference. |
| `source_system` | `VARCHAR(80)` | `NULL` | `NULL` | — | Originating ePTW system. |
| `data_owner_user_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, data_owner_user_id)` → `account_memberships` `[2A]` | Data governance owner. |
| `record_classification` | `VARCHAR(40)` | `NULL` | `'internal'` | `CHECK` | `'public'`, `'internal'`, `'confidential'`, `'restricted'`. |
| `effective_from` | `DATE` | `NULL` | `NULL` | — | Governance effective start date. |
| `effective_to` | `DATE` | `NULL` | `NULL` | `CHECK` | Governance effective end date (`>= effective_from`). |
| `approval_state` | `VARCHAR(30)` | `NULL` | `'draft'` | `CHECK` | `'draft'`, `'pending_approval'`, `'approved'`, `'rejected'`, `'revoked'`. |
| `change_reason` | `TEXT` | `NULL` | `NULL` | — | Governance change or revocation justification. |
| `locked_by_user_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, locked_by_user_id)` → `account_memberships` `[2A]` | Active edit lock holder. |
| `locked_until` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Edit lock expiry. |
| `retention_policy_code` | `VARCHAR(50)` | `NULL` | `NULL` | — | Statutory EHS retention code. |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Legal hold indicator (e.g., following safety incident). |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_permits_to_work (id)`. `Account-Safe Unique Key`: `uq_permits_to_work_account_id_id (account_id, id)` *(satisfies `[2C]` `work_orders.permit_id`)*.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, site_id, location_node_id)` → `location_nodes(account_id, site_id, id)` `[2B]`; `(account_id, site_id, asset_id)` → `assets(account_id, site_id, id)` `[2C]`; `(account_id, contractor_vendor_profile_id)` → `vendor_profiles(account_id, id)` `[2A]`; `(account_id, risk_assessment_id)` → `risk_assessments(account_id, id)`; `(account_id, rescue_plan_document_id)` → `documents(account_id, id)`; `(account_id, issuer_membership_id)`, `(account_id, receiver_membership_id)`, `(account_id, closed_by_membership_id)`, `(account_id, data_owner_user_id)`, `(account_id, locked_by_user_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, business_unit_id)` → `business_units(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_permits_to_work_account_number` on `(account_id, lower(permit_number)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `valid_to > valid_from`, `receiver_membership_id IS NULL OR receiver_membership_id <> issuer_membership_id` *(SoD)*, `handback_at IS NULL OR issued_at IS NULL OR handback_at >= issued_at`, `status`, `record_classification`, `approval_state`, effective date order, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_permits_site_window_gist` (GiST on `(site_id, permit_window) WHERE status IN ('approved','issued_live') AND archived_at IS NULL` — powers live SIMOPS conflict detection); `ix_permits_site_status` on `(account_id, site_id, status, valid_to) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Emit `audit_logs` on issuance, suspension, revocation, and closure; prevent editing `work_scope`/`isolation_points_json`/`valid_from` once `status = 'issued_live'`; detect SIMOPS spatial/temporal overlap alerts; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** **Strictly omits starter `work_order_id`** to guarantee `0` circular FK references with Package 2C `work_orders.permit_id`; full M:N work-order linkage is provided by `work_order_permits` (Table 32) and Stage 4 view `v_permits_with_work_orders` (§5.4). Satisfies Package 2C forward FK `work_orders.permit_id` (Table 36 `[2C]`). **Stage 3 RLS Scope Class:** `Account-Scoped (Site Scope + Authorised Permit Issuer/Receiver Controls)`.

---

#### Table 32: `facilityflow.work_order_permits`
- **Disposition & Source:** `Introduce New` *(Architectural Resolution — breaks the direct 2-table circular FK between Package 2C `work_orders.permit_id` and starter `permits_to_work.work_order_id`, while natively enabling multi-permit Work Orders such as simultaneous Electrical LOTO + Hot Work + Confined Space)*
- **Business Purpose:** Many-to-many association table binding Work Orders (`[2C]`) to one or more Permits to Work (Table 31), with primary-permit designation synchronised with `work_orders.permit_id` `[2C]`.
- **Module & Domain:** M11 Safety & Risk Management / M05 Maintenance — Domain 4 | **Target Milestone:** M4
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Mutable Business` | **Optional Feature Gate:** `None`
- **Source References:** Stage 2 Acyclicity Standard; Package 2C `work_orders.permit_id` (Table 36 `[2C]`); Starter SQL `permits_to_work.work_order_id`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_work_order_permits`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `work_order_id` | `UUID` | `NOT NULL` | — | `FK (account_id, work_order_id)` → `work_orders` `[2C]` | Target Work Order. |
| `permit_id` | `UUID` | `NOT NULL` | — | `FK (account_id, permit_id)` → `permits_to_work` | Linked Permit to Work (Table 31). |
| `link_role` | `VARCHAR(30)` | `NOT NULL` | `'execution'` | `CHECK` | `'execution'`, `'isolation_prerequisite'`, `'simops_coordination'`, `'entry_clearance'`. |
| `is_primary` | `BOOLEAN` | `NOT NULL` | `false` | Partial `UQ` `(account_id, work_order_id) WHERE is_primary = true AND archived_at IS NULL` | At most one active primary permit per Work Order (synced with `work_orders.permit_id` `[2C]`). |
| `linked_by_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, linked_by_membership_id)` → `account_memberships` `[2A]` | Actor establishing the permit binding. |
| `linked_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Binding timestamp. |
| `notes` | `TEXT` | `NULL` | `NULL` | — | Coordination or prerequisite note. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_work_order_permits (id)`. `Account-Safe Unique Key`: `uq_work_order_permits_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, work_order_id)` → `work_orders(account_id, id)` `[2C]`; `(account_id, permit_id)` → `permits_to_work(account_id, id)`; `(account_id, linked_by_membership_id)` → `account_memberships(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Indexes`: `ux_wo_permits_unique_pair` on `(account_id, work_order_id, permit_id) WHERE archived_at IS NULL`; `ux_wo_permits_one_primary` on `(account_id, work_order_id) WHERE is_primary = true AND archived_at IS NULL`.
  - `CHECK Constraints`: `link_role`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_wo_permits_permit` on `(account_id, permit_id) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Assert `work_orders.site_id = permits_to_work.site_id`; synchronise `is_primary = true` with `work_orders.permit_id` `[2C]`; emit `audit_logs` on link/unlink; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Directed acyclic bridge (`work_order_permits` → `work_orders` `[2C]` and `work_order_permits` → `permits_to_work` [T31]). Exposed via Stage 4 view `v_permits_with_work_orders` (§5.4). **Stage 3 RLS Scope Class:** `Account-Scoped (Inherits Work Order & Permit Site Scope)`.

---

#### Table 33: `facilityflow.emergency_plans`
- **Disposition & Source:** `Modify` (`emergency_plans` — upgrades `incident_commander_user_id` → `incident_commander_membership_id` `[2A]`, links `document_id` → `documents` [T60], adds `is_current_revision`, enforces `review_due >= effective_from`, adds soft-archive)
- **Business Purpose:** Site and building emergency response and evacuation plan master defining emergency scenarios (fire, chemical spill, bomb threat, severe weather, medical, power loss), assembly points, evacuation routes, incident commanders, and periodic drill/review cycles.
- **Module & Domain:** M11 Safety & Risk Management — Domain 4 | **Target Milestone:** M4
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2H; Dictionary `emergency_plans`; Starter SQL `emergency_plans`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_emergency_plans`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `plan_code` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, lower(plan_code), revision) WHERE archived_at IS NULL` | Account-unique emergency plan code (e.g., `ERP-SITE01-FIRE`). |
| `revision` | `INTEGER` | `NOT NULL` | `1` | `CHECK (revision >= 1)` | Controlled document revision number. |
| `is_current_revision` | `BOOLEAN` | `NOT NULL` | `true` | Partial `UQ` `(account_id, lower(plan_code)) WHERE is_current_revision = true AND archived_at IS NULL` | Sole live revision per `plan_code`. |
| `name` | `VARCHAR(200)` | `NOT NULL` | — | — | Emergency plan title. |
| `site_id` | `UUID` | `NOT NULL` | — | `FK (account_id, site_id)` → `sites` `[2B]` | Mandatory Site anchor. |
| `location_node_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id, location_node_id)` → `location_nodes` `[2B]` | Optional same-site Building/Zone scope. |
| `emergency_type` | `VARCHAR(40)` | `NOT NULL` | — | Lookup `emergency_type` (`enterprise_module_lookups`) | Scenario class (`fire`, `chemical_spill`, `gas_leak`, `medical`, `security_lockdown`, `flood`, `power_outage`). |
| `effective_from` | `DATE` | `NOT NULL` | — | — | Plan activation date. |
| `review_due` | `DATE` | `NOT NULL` | — | `CHECK (review_due >= effective_from)` | Next mandatory annual/statutory review date. |
| `incident_commander_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, incident_commander_membership_id)` → `account_memberships` `[2A]` | Designated Site Incident Commander (replaces starter `incident_commander_user_id`). |
| `assembly_points_json` | `JSONB` | `NULL` | `NULL` | — | Muster/assembly coordinates and capacities (replaces starter `assembly_points`). |
| `evacuation_routes_json` | `JSONB` | `NULL` | `NULL` | — | Primary/secondary evacuation route definitions (replaces starter `evacuation_routes`). |
| `contacts_json` | `JSONB` | `NULL` | `NULL` | — | Emergency services, wardens, and escalation contact tree (replaces starter `contacts`). |
| `resource_plan_json` | `JSONB` | `NULL` | `NULL` | — | Spill kits, AEDs, fire panels, and emergency equipment staging (replaces starter `resource_plan`). |
| `document_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, document_id)` → `documents` | Authoritative published PDF/diagram emergency plan document. |
| `approval_state` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK` | `'draft'`, `'pending_approval'`, `'approved'`, `'superseded'`, `'retired'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_emergency_plans (id)`. `Account-Safe Unique Key`: `uq_emergency_plans_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, site_id, location_node_id)` → `location_nodes(account_id, site_id, id)` `[2B]`; `(account_id, incident_commander_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, document_id)` → `documents(account_id, id)`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Indexes`: `ux_emergency_plans_code_rev` on `(account_id, lower(plan_code), revision) WHERE archived_at IS NULL`; `ux_emergency_plans_current` on `(account_id, lower(plan_code)) WHERE is_current_revision = true AND archived_at IS NULL`.
  - `CHECK Constraints`: `revision >= 1`, `review_due >= effective_from`, `approval_state`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_emergency_plans_site_type` on `(account_id, site_id, emergency_type) WHERE is_current_revision = true AND archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Emit `audit_logs` on plan approval/revision activation; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Referenced optionally by `incidents.emergency_plan_id` (Table 34) when an emergency plan is activated during an incident. **Stage 3 RLS Scope Class:** `Account-Scoped (Site-Wide Read for Approved Current Plans; EHS Admin Write)`.

---

#### Table 34: `facilityflow.incidents`
- **Disposition & Source:** `Modify` (`incidents` — closes **FF-B2-017** `incident_type VARCHAR(50)`; enforces `reported_at >= occurred_at`, upgrades `reporter_user_id` → `reporter_membership_id` `[2A]`, isolates `restricted_data_json` for GDPR/medical-PII column/view projection, links `emergency_plan_id` → `emergency_plans` [T33], adds soft-archive)
- **Business Purpose:** Authoritative Health, Safety, Security, and Environmental (HSSE) incident, injury, near-miss, property-damage, and hazardous-release master supporting statutory regulator notification (RIDDOR/OSHA), root-cause investigation, and legal-hold preservation.
- **Module & Domain:** M11 Safety & Risk Management — Domain 4 | **Target Milestone:** M4
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2H; Dictionary `incidents`; Starter SQL `incidents`; Batch 2 FF-B2-017.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_incidents`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `incident_number` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, lower(incident_number)) WHERE archived_at IS NULL` | Account-unique incident reference (e.g., `INC-2026-00083`). |
| `incident_type` | `VARCHAR(50)` | `NOT NULL` | — | Lookup `incident_type` (`enterprise_module_lookups`) | Closes **FF-B2-017** (`VARCHAR(50)`): `injury`, `near_miss`, `environmental_release`, `fire`, `security_breach`, `property_damage`, `dangerous_occurrence`. |
| `occurred_at` | `TIMESTAMPTZ` | `NOT NULL` | — | — | Timestamp when the incident occurred. |
| `reported_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | `CHECK (reported_at >= occurred_at)` | Timestamp when the incident was formally logged. |
| `site_id` | `UUID` | `NOT NULL` | — | `FK (account_id, site_id)` → `sites` `[2B]` | Mandatory Site anchor. |
| `location_node_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id, location_node_id)` → `location_nodes` `[2B]` | Optional same-site Location Node. |
| `asset_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id, asset_id)` → `assets` `[2C]` | Optional same-site Asset involved. |
| `emergency_plan_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, emergency_plan_id)` → `emergency_plans` | Optional Emergency Plan activated during response (Table 33). |
| `reporter_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, reporter_membership_id)` → `account_memberships` `[2A]` | Reporting staff member (replaces starter `reporter_user_id`; `NULL` permitted for anonymous/external portal reports). |
| `investigator_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, investigator_membership_id)` → `account_memberships` `[2A]` | Assigned lead EHS investigator. |
| `severity` | `VARCHAR(20)` | `NOT NULL` | — | `CHECK` | `'minor'`, `'moderate'`, `'major'`, `'critical'`, `'catastrophic'`. |
| `injury_severity` | `VARCHAR(40)` | `NULL` | `NULL` | `CHECK` | `'none'`, `'first_aid'`, `'medical_treatment'`, `'restricted_work'`, `'lost_time'`, `'permanent_disability'`, `'fatality'`. |
| `lost_time_days` | `INTEGER` | `NULL` | `NULL` | `CHECK (lost_time_days IS NULL OR lost_time_days >= 0)` | Recorded lost workdays for LTI/LTIR KPI calculations. |
| `release_quantity` | `NUMERIC(18,4)` | `NULL` | `NULL` | `CHECK (release_quantity IS NULL OR release_quantity >= 0)` | Environmental spill/release volume or mass. |
| `release_unit_code` | `VARCHAR(24)` | `NULL` | `NULL` | — | Unit of `release_quantity` (`L`, `kg`, `m3`). |
| `regulator_notification_state` | `VARCHAR(30)` | `NOT NULL` | `'not_required'` | `CHECK` | `'not_required'`, `'assessment_pending'`, `'required_unsubmitted'`, `'submitted'`, `'acknowledged'`, `'closed'`. |
| `description` | `TEXT` | `NOT NULL` | — | — | Factual description of the event (non-PII operational narrative). |
| `immediate_actions` | `TEXT` | `NULL` | `NULL` | — | Containment and make-safe actions taken immediately. |
| `root_cause_method` | `VARCHAR(40)` | `NULL` | `NULL` | `CHECK` | `'five_whys'`, `'fishbone'`, `'fault_tree'`, `'taproot'`, `'bow_tie'`, `'icams'`, `'other'`. |
| `root_cause` | `TEXT` | `NULL` | `NULL` | — | Formal investigation root-cause conclusion. |
| `restricted_data_json` | `JSONB` | `NULL` | `NULL` | Column/view restricted in Stage 3 RLS | Highly restricted medical/injured-person PII JSON (replaces starter `restricted_data`; exposed ONLY to EHS/HR-authorised roles). |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'reported'` | `CHECK` | `'reported'`, `'triaged'`, `'under_investigation'`, `'actions_in_progress'`, `'pending_closure'`, `'closed'`, `'reopened'`. |
| `business_unit_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, business_unit_id)` → `business_units` `[2A]` | Affected Business Unit. |
| `external_reference` | `VARCHAR(160)` | `NULL` | `NULL` | — | Regulator/insurer claim or case reference. |
| `source_system` | `VARCHAR(80)` | `NULL` | `NULL` | — | Originating reporting channel/system. |
| `data_owner_user_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, data_owner_user_id)` → `account_memberships` `[2A]` | Data governance owner. |
| `record_classification` | `VARCHAR(40)` | `NULL` | `'confidential'` | `CHECK` | `'public'`, `'internal'`, `'confidential'`, `'restricted'`. |
| `effective_from` | `DATE` | `NULL` | `NULL` | — | Governance effective start date. |
| `effective_to` | `DATE` | `NULL` | `NULL` | `CHECK` | Governance effective end date (`>= effective_from`). |
| `approval_state` | `VARCHAR(30)` | `NULL` | `'draft'` | `CHECK` | `'draft'`, `'pending_approval'`, `'approved'`, `'rejected'`. |
| `change_reason` | `TEXT` | `NULL` | `NULL` | — | Governance/reopening justification. |
| `locked_by_user_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, locked_by_user_id)` → `account_memberships` `[2A]` | Active edit lock holder. |
| `locked_until` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Edit lock expiry. |
| `retention_policy_code` | `VARCHAR(50)` | `NULL` | `NULL` | — | Statutory EHS retention code (often 10–40 years). |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Legal hold indicator blocking purge/archival. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_incidents (id)`. `Account-Safe Unique Key`: `uq_incidents_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, site_id, location_node_id)` → `location_nodes(account_id, site_id, id)` `[2B]`; `(account_id, site_id, asset_id)` → `assets(account_id, site_id, id)` `[2C]`; `(account_id, emergency_plan_id)` → `emergency_plans(account_id, id)`; `(account_id, reporter_membership_id)`, `(account_id, investigator_membership_id)`, `(account_id, data_owner_user_id)`, `(account_id, locked_by_user_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, business_unit_id)` → `business_units(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_incidents_account_number` on `(account_id, lower(incident_number)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `reported_at >= occurred_at`, `severity`, `injury_severity`, `lost_time_days >= 0`, `release_quantity >= 0`, `regulator_notification_state`, `root_cause_method`, `status`, `record_classification`, `approval_state`, effective date order, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_incidents_site_occurred` on `(account_id, site_id, occurred_at DESC) WHERE archived_at IS NULL`; `ix_incidents_status_sev` on `(account_id, status, severity) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Emit `audit_logs` on severity/regulator/status changes and every read/update of `restricted_data_json` (via security-definer access function); block archiving while `legal_hold = true`; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** `1:N` to `incident_witnesses` (Table 35) and `incident_actions` (Table 36). **Stage 3 RLS Scope Class:** `Account-Scoped (Site Scope + Strict EHS/HR Projection for restricted_data_json)`.

---

#### Table 35: `facilityflow.incident_witnesses`
- **Disposition & Source:** `Modify` (`incident_witnesses` — closes **FF-B2-024** by dropping redundant self-contradictory `witnesses JSONB` blob; adds optional `contact_id` → `contacts` `[2A]`, links `document_id` → `documents` [T60], adds soft-archive)
- **Business Purpose:** Confidential witness statement register attached to an HSSE Incident recording witness classification, consent status, signed statement evidence, and strict confidentiality controls.
- **Module & Domain:** M11 Safety & Risk Management — Domain 4 | **Target Milestone:** M4
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Mutable Business` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2H; Dictionary `incident_witnesses`; Starter SQL `incident_witnesses`; Batch 2 FF-B2-024.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_incident_witnesses`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `incident_id` | `UUID` | `NOT NULL` | — | `FK (account_id, incident_id)` → `incidents` | Parent HSSE Incident (Table 34). |
| `contact_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, contact_id)` → `contacts` `[2A]` | Optional linked directory Contact record. |
| `witness_name` | `VARCHAR(160)` | `NOT NULL` | — | — | Witness full name snapshot (PII). |
| `witness_type` | `VARCHAR(30)` | `NOT NULL` | — | `CHECK` | `'employee'`, `'contractor'`, `'visitor'`, `'tenant_occupant'`, `'public'`, `'emergency_responder'`. |
| `contact_details_json` | `JSONB` | `NULL` | `NULL` | — | Restricted witness phone/email/address snapshot (replaces starter `contact_details`). |
| `statement` | `TEXT` | `NULL` | `NULL` | — | Witness narrative statement. |
| `statement_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Timestamp statement was captured. |
| `consent_state` | `VARCHAR(24)` | `NOT NULL` | `'pending'` | `CHECK` | `'pending'`, `'granted'`, `'declined'`, `'withdrawn'`. |
| `document_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, document_id)` → `documents` | Signed witness statement PDF or audio transcript. |
| `confidentiality_class` | `VARCHAR(30)` | `NOT NULL` | `'restricted'` | `CHECK` | `'internal'`, `'confidential'`, `'restricted'`, `'legal_privilege'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_incident_witnesses (id)`. `Account-Safe Unique Key`: `uq_incident_witnesses_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, incident_id)` → `incidents(account_id, id)`; `(account_id, contact_id)` → `contacts(account_id, id)` `[2A]`; `(account_id, document_id)` → `documents(account_id, id)`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `CHECK Constraints`: `witness_type`, `consent_state`, `confidentiality_class`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_incident_witnesses_incident` on `(account_id, incident_id) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Emit `audit_logs` on statement modification or legal-privilege classification change; block archive if parent `incidents.legal_hold = true`; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Starter redundant `witnesses JSONB` removed (**FF-B2-024**). Strictly child of `incidents` (Table 34). **Stage 3 RLS Scope Class:** `Account-Scoped (Restricted EHS Investigator & Legal Counsel Roles Only)`.

---

#### Table 36: `facilityflow.incident_actions`
- **Disposition & Source:** `Modify` (`incident_actions` — closes **FF-B2-024** by dropping redundant `actions JSONB` blob; upgrades `owner_user_id`/`verified_by` → `account_memberships` `[2A]`, enforces verifier SoD, adds optional `corrective_action_id` [T7] & `work_order_id` `[2C]` links, adds soft-archive)
- **Business Purpose:** Immediate containment, corrective, and preventive actions originating from an HSSE Incident investigation, tracking accountable ownership, due dates, independent effectiveness verification, and operational work-order execution.
- **Module & Domain:** M11 Safety & Risk Management — Domain 4 | **Target Milestone:** M4
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Mutable Business` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2H; Dictionary `incident_actions`; Starter SQL `incident_actions`; Batch 2 FF-B2-024.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_incident_actions`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `incident_id` | `UUID` | `NOT NULL` | — | `FK (account_id, incident_id)` → `incidents` | Parent HSSE Incident (Table 34). |
| `action_number` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, incident_id, lower(action_number)) WHERE archived_at IS NULL` | Incident-unique action identifier (e.g., `IA-01`). |
| `action_type` | `VARCHAR(30)` | `NOT NULL` | — | `CHECK` | `'containment'`, `'corrective'`, `'preventive'`, `'training'`, `'engineering_change'`, `'policy_update'`. |
| `action_description` | `TEXT` | `NOT NULL` | — | — | Required action specification. |
| `owner_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, owner_membership_id)` → `account_memberships` `[2A]` | Accountable action owner (replaces starter `owner_user_id`). |
| `owner_team_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, owner_team_id)` → `teams` `[2A]` | Optional responsible team. |
| `corrective_action_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, corrective_action_id)` → `corrective_actions` | Optional link to unified M06 CAPA tracker (Table 7). |
| `work_order_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, work_order_id)` → `work_orders` `[2C]` | Optional linked physical remediation Work Order. |
| `due_at` | `TIMESTAMPTZ` | `NOT NULL` | — | — | Action completion deadline. |
| `completed_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Actual completion timestamp (replaces starter `completion_at`). |
| `verification_required` | `BOOLEAN` | `NOT NULL` | `true` | — | Requires independent EHS effectiveness verification prior to closure. |
| `verified_by_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, verified_by_membership_id)` → `account_memberships` `[2A]` | Independent verifier (replaces starter `verified_by`; SoD `<> owner_membership_id`). |
| `verified_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Verification timestamp. |
| `effectiveness_result` | `VARCHAR(24)` | `NULL` | `NULL` | `CHECK` | `'effective'`, `'partially_effective'`, `'ineffective'`. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'open'` | `CHECK` | `'open'`, `'in_progress'`, `'pending_verification'`, `'verified_closed'`, `'reopened'`, `'cancelled'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_incident_actions (id)`. `Account-Safe Unique Key`: `uq_incident_actions_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, incident_id)` → `incidents(account_id, id)`; `(account_id, owner_membership_id)`, `(account_id, verified_by_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, owner_team_id)` → `teams(account_id, id)` `[2A]`; `(account_id, corrective_action_id)` → `corrective_actions(account_id, id)`; `(account_id, work_order_id)` → `work_orders(account_id, id)` `[2C]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_incident_actions_inc_number` on `(account_id, incident_id, lower(action_number)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `action_type`, `effectiveness_result`, `status`, `verified_by_membership_id IS NULL OR owner_membership_id IS NULL OR verified_by_membership_id <> owner_membership_id` *(SoD)*, `(status = 'verified_closed' AND verification_required = true AND verified_by_membership_id IS NOT NULL) OR NOT (status = 'verified_closed' AND verification_required = true)`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_incident_actions_owner_due` on `(account_id, owner_membership_id, status, due_at) WHERE archived_at IS NULL`; `ix_incident_actions_incident` on `(account_id, incident_id, status) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Emit `audit_logs` on verification/closure; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Starter redundant `actions JSONB` removed (**FF-B2-024**). Bridges M11 Incidents to M06 `corrective_actions` and M05 `work_orders` `[2C]`. **Stage 3 RLS Scope Class:** `Account-Scoped (Site Scope + Action Owner Visibility)`.

---

### Group D7 — Module 12: Energy & Sustainability (Tables 37–41)

> **Module 12 Scope Coverage:** Covers utility rate tariffs, platform/account `Hybrid` GHG emission factors, multi-currency utility billing reconciliation, high-volume immutable `Append-Only` interval meter telemetry (reusing Package 2C `meters`), and portfolio/site sustainability & decarbonisation targets.

---

#### Table 37: `facilityflow.utility_tariffs`
- **Disposition & Source:** `Modify` (`utility_tariffs` — upgrades `tariff_rate` to `NUMERIC(20,6)` + ISO 4217 `currency_code`, binds `utility_provider_vendor_id` → `vendor_profiles` `[2A]` & `source_document_id` → `documents` [T60], enforces `effective_to >= effective_from`, adds soft-archive)
- **Business Purpose:** Site-level utility supply tariff schedules (electricity, gas, chilled water, district heating, water, steam) capturing time-of-use rate structures, demand charges, and tax treatments for bill validation and energy cost modelling.
- **Module & Domain:** M12 Energy & Sustainability — Domain 6 | **Target Milestone:** M8
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2I; Dictionary `utility_tariffs`; Starter SQL `utility_tariffs`; Package 2C Multi-Currency Standard.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_utility_tariffs`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `utility_provider_vendor_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, utility_provider_vendor_id)` → `vendor_profiles` `[2A]` | Utility retail/distribution supplier (replaces starter `utility_provider_id`). |
| `site_id` | `UUID` | `NOT NULL` | — | `FK (account_id, site_id)` → `sites` `[2B]` | Mandatory Site anchor. |
| `commodity_code` | `VARCHAR(30)` | `NOT NULL` | — | `CHECK` | `'electricity'`, `'natural_gas'`, `'water'`, `'wastewater'`, `'district_heating'`, `'district_cooling'`, `'steam'`, `'fuel_oil'`, `'lpg'`, `'solar_export'`. |
| `tariff_code` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, site_id, lower(tariff_code), effective_from) WHERE archived_at IS NULL` | Site-unique tariff schedule code per effective date. |
| `rate_structure_json` | `JSONB` | `NOT NULL` | — | — | Time-of-use tiers, standing charges, and seasonal blocks (replaces starter `rate_structure`). |
| `currency_code` | `CHAR(3)` | `NOT NULL` | — | `CHECK (currency_code ~ '^[A-Z]{3}$')` *(2E `2E-MC-04`)* | ISO 4217 tariff currency (replaces starter `currency`). |
| `tariff_rate` | `NUMERIC(20,6)` | `NULL` | `NULL` | `CHECK (tariff_rate IS NULL OR tariff_rate >= 0)` | Representative flat/blended unit rate in `currency_code`. |
| `unit_code` | `VARCHAR(24)` | `NOT NULL` | `'kWh'` | — | Energy/volume billing unit (`kWh`, `therm`, `m3`, `GJ`). |
| `effective_from` | `DATE` | `NOT NULL` | — | — | Tariff effective start date. |
| `effective_to` | `DATE` | `NULL` | `NULL` | `CHECK (effective_to IS NULL OR effective_to >= effective_from)` | Tariff expiry date. |
| `tax_treatment` | `VARCHAR(40)` | `NULL` | `NULL` | — | Applicable climate levy / VAT / energy tax treatment. |
| `demand_charge_rule_json` | `JSONB` | `NULL` | `NULL` | — | Peak kW/kVA ratchet and power-factor penalty rules (replaces starter `demand_charge_rule`). |
| `source_document_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, source_document_id)` → `documents` | Utility rate card / supply contract schedule PDF. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'active'` | `CHECK` | `'draft'`, `'active'`, `'expired'`, `'superseded'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_utility_tariffs (id)`. `Account-Safe Unique Key`: `uq_utility_tariffs_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, utility_provider_vendor_id)` → `vendor_profiles(account_id, id)` `[2A]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, source_document_id)` → `documents(account_id, id)`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_utility_tariffs_site_code_eff` on `(account_id, site_id, lower(tariff_code), effective_from) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `commodity_code`, `currency_code ~ '^[A-Z]{3}$'`, `tariff_rate >= 0`, `effective_to >= effective_from`, `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_utility_tariffs_site_commodity` on `(account_id, site_id, commodity_code, effective_from DESC) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Referenced optionally by `utility_bills.utility_tariff_id` (Table 39). **Stage 3 RLS Scope Class:** `Account-Scoped (Site Scope)`.

---

#### Table 38: `facilityflow.utility_emission_factors`
- **Disposition & Source:** `Modify` (`utility_emission_factors` — closes **FF-B2-028** by removing broken self-referential column `emission_factor_id`; promotes to `Hybrid` scope variant so official national grid factors [DEFRA/EPA/IEA] are platform-seeded [`account_id IS NULL`] while accounts may publish bespoke supplier market-based factors [`account_id IS NOT NULL`]; adds soft-archive)
- **Business Purpose:** Authoritative greenhouse gas (GHG) Scope 1, Scope 2 (location-based & market-based), and Scope 3 conversion factor registry by country, grid region, commodity, and validity period.
- **Module & Domain:** M12 Energy & Sustainability — Domain 6 | **Target Milestone:** M8
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `Hybrid (Platform-Template / Account-Scoped)`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2I; Dictionary `utility_emission_factors`; Starter SQL `utility_emission_factors`; Batch 2 FF-B2-028.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_utility_emission_factors`) | Surrogate key. |
| `account_id` | `UUID` | `NULL` | `NULL` | `FK` → `accounts(id)` `[2A]`; Split Partial `UQ` | `NULL` = platform-seeded official grid factor (DEFRA/EPA/IEA); `NOT NULL` = account-custom supplier/PPA factor. |
| `factor_code` | `VARCHAR(60)` | `NOT NULL` | — | Split Partial `UQ` | Stable emission factor code (e.g., `UK-DEFRA-ELEC-2026`). |
| `country_code` | `CHAR(2)` | `NOT NULL` | — | `CHECK (country_code ~ '^[A-Z]{2}$')` | ISO 3166-1 alpha-2 country code. |
| `region_code` | `VARCHAR(60)` | `NULL` | `NULL` | — | Optional sub-national grid region (e.g., `US-eGRID-CAMX`, `AU-NSW`). |
| `commodity_code` | `VARCHAR(30)` | `NOT NULL` | — | `CHECK` | `'electricity'`, `'natural_gas'`, `'water'`, `'wastewater'`, `'district_heating'`, `'district_cooling'`, `'steam'`, `'fuel_oil'`, `'lpg'`, `'refrigerant'`. |
| `ghg_scope` | `VARCHAR(24)` | `NOT NULL` | — | `CHECK` | `'scope_1'`, `'scope_2_location'`, `'scope_2_market'`, `'scope_3'`. |
| `factor_value` | `NUMERIC(20,10)` | `NOT NULL` | — | `CHECK (factor_value >= 0)` | High-precision CO2e emission multiplier. |
| `factor_unit` | `VARCHAR(30)` | `NOT NULL` | — | — | Factor ratio unit (`kgCO2e/kWh`, `kgCO2e/m3`, `kgCO2e/therm`). |
| `valid_from` | `DATE` | `NOT NULL` | — | — | Factor validity start date. |
| `valid_to` | `DATE` | `NULL` | `NULL` | `CHECK (valid_to IS NULL OR valid_to >= valid_from)` | Factor validity end date. |
| `source_name` | `VARCHAR(160)` | `NOT NULL` | — | — | Publishing authority (`UK DESNZ/DEFRA`, `US EPA eGRID`, `IEA`). |
| `source_version` | `VARCHAR(80)` | `NOT NULL` | — | — | Publication edition/year. |
| `evidence_url` | `TEXT` | `NULL` | `NULL` | — | Public authority publication URL *(account-custom evidence PDFs attach via `document_links`)*. |
| `is_platform_seeded` | `BOOLEAN` | `NOT NULL` | `false` | `CHECK ((account_id IS NULL AND is_platform_seeded = true) OR (account_id IS NOT NULL AND is_platform_seeded = false))` | Enforces Hybrid provenance invariant. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_utility_emission_factors (id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**. *(Starter broken `emission_factor_id` self-FK removed per **FF-B2-028**.)*
  - `Split Partial Unique Indexes`: `ux_emission_factors_platform` on `(lower(factor_code), valid_from) WHERE account_id IS NULL AND archived_at IS NULL`; `ux_emission_factors_account` on `(account_id, lower(factor_code), valid_from) WHERE account_id IS NOT NULL AND archived_at IS NULL`.
  - `CHECK Constraints`: `country_code ~ '^[A-Z]{2}$'`, `commodity_code`, `ghg_scope`, `factor_value >= 0`, `valid_to >= valid_from`, Hybrid `is_platform_seeded` consistency, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_emission_factors_lookup` on `(country_code, commodity_code, ghg_scope, valid_from DESC) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Protect `account_id IS NULL` rows from account-level mutations; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Hybrid emission factor registry referenced by carbon accounting views and optionally by `utility_bills.emission_factor_id` (Table 39, Hybrid FK + trigger). **Stage 3 RLS Scope Class:** `Hybrid (Global Read for Platform Factors + Account-Scoped Custom Factors)`.

---

#### Table 39: `facilityflow.utility_bills`
- **Disposition & Source:** `Modify` (`utility_bills` — closes **FF-B2-024** consolidating `account_number`/`utility_account_no`, `amount_total`/`bill_amount`, and generated `billing_period`; upgrades all monetary amounts to `NUMERIC(20,6)` + reporting-currency FX snapshot `NUMERIC(18,8)`; links optional same-site `meter_id` → `meters` `[2C]`, `utility_tariff_id` [T37], Hybrid `emission_factor_id` [T38], and `bill_document_id` [T60]; adds soft-archive)
- **Business Purpose:** Authoritative utility consumption and financial invoice register supporting tariff validation, accruals, carbon emissions calculation, and financial ERP reconciliation per site and meter.
- **Module & Domain:** M12 Energy & Sustainability — Domain 6 | **Target Milestone:** M8
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2I; Dictionary `utility_bills`; Starter SQL `utility_bills`; Package 2C `meters` (Table 28 `[2C]`); Batch 2 FF-B2-024.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_utility_bills`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `vendor_profile_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, vendor_profile_id)` → `vendor_profiles` `[2A]` | Utility vendor (replaces starter `supplier_id`). |
| `site_id` | `UUID` | `NOT NULL` | — | `FK (account_id, site_id)` → `sites` `[2B]` | Mandatory Site anchor. |
| `meter_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id, meter_id)` → `meters` `[2C]` | Optional same-site utility meter (Package 2C Table 28). |
| `utility_tariff_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, utility_tariff_id)` → `utility_tariffs` | Optional tariff schedule used for bill verification (Table 37). |
| `emission_factor_id` | `UUID` | `NULL` | `NULL` | `FK (emission_factor_id)` → `utility_emission_factors(id)` *(Hybrid FK + trigger)* | Optional emission factor snapshot for bill CO2e calculation (Table 38). |
| `commodity_code` | `VARCHAR(30)` | `NOT NULL` | — | `CHECK` | `'electricity'`, `'natural_gas'`, `'water'`, `'wastewater'`, `'district_heating'`, `'district_cooling'`, `'steam'`, `'fuel_oil'`, `'lpg'`, `'solar_export'`. |
| `utility_account_no` | `VARCHAR(120)` | `NULL` | `NULL` | — | Utility supplier account/MPAN/MPRN identifier (consolidates starter `account_number` & `utility_account_no` per FF-B2-024). |
| `invoice_number` | `VARCHAR(100)` | `NOT NULL` | — | Partial `UQ` `(account_id, COALESCE(vendor_profile_id, '00000000-0000-0000-0000-000000000000'::uuid), lower(invoice_number)) WHERE archived_at IS NULL` | Supplier-unique utility invoice number. |
| `period_start` | `DATE` | `NOT NULL` | — | — | Billing period start date (inclusive). |
| `period_end` | `DATE` | `NOT NULL` | — | `CHECK (period_end >= period_start)` | Billing period end date (inclusive). |
| `billing_period` | `DATERANGE` | `NOT NULL` | `GENERATED ALWAYS AS (daterange(period_start, period_end, '[]')) STORED` | GiST index | Stored generated range derived strictly from `period_start`/`period_end` (eliminates drift per FF-B2-024). |
| `issued_on` | `DATE` | `NULL` | `NULL` | — | Utility bill issue date. |
| `due_on` | `DATE` | `NULL` | `NULL` | `CHECK (due_on IS NULL OR issued_on IS NULL OR due_on >= issued_on)` | Payment due date. |
| `invoiced_consumption` | `NUMERIC(20,6)` | `NULL` | `NULL` | `CHECK (invoiced_consumption IS NULL OR invoiced_consumption >= 0)` | Billed energy/water consumption volume. |
| `consumption_unit_code` | `VARCHAR(24)` | `NULL` | `NULL` | — | Unit of `invoiced_consumption` (`kWh`, `m3`, `therm`). |
| `calculated_co2e_kg` | `NUMERIC(20,6)` | `NULL` | `NULL` | `CHECK (calculated_co2e_kg IS NULL OR calculated_co2e_kg >= 0)` | Computed GHG emissions (`kgCO2e`) for this bill. |
| `currency_code` | `CHAR(3)` | `NOT NULL` | — | `CHECK (currency_code ~ '^[A-Z]{3}$')` *(2E `2E-MC-04`)* | ISO 4217 billing currency (replaces starter `currency`). |
| `amount_net` | `NUMERIC(20,6)` | `NOT NULL` | — | — | Net utility charges (signed to permit utility credit notes). |
| `tax_amount` | `NUMERIC(20,6)` | `NOT NULL` | `0` | — | Tax/levy amount in `currency_code`. |
| `amount_total` | `NUMERIC(20,6)` | `NOT NULL` | — | `CHECK (amount_total = amount_net + tax_amount)` | Gross bill total (consolidates starter `amount_total` & `bill_amount` per FF-B2-024). |
| `reporting_currency_code` | `CHAR(3)` | `NOT NULL` | — | `CHECK (reporting_currency_code ~ '^[A-Z]{3}$')` *(2E `2E-MC-04`)* | ISO 4217 account reporting currency. |
| `exchange_rate` | `NUMERIC(18,8)` | `NOT NULL` | `1.00000000` | `CHECK (exchange_rate > 0)` | FX conversion multiplier (`currency_code` → `reporting_currency_code`). |
| `amount_total_reporting` | `NUMERIC(20,6)` | `NOT NULL` | — | — | Gross bill total in `reporting_currency_code`. |
| `bill_document_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, bill_document_id)` → `documents` | Scanned PDF/EDI utility bill attachment. |
| `status` | `VARCHAR(20)` | `NOT NULL` | `'draft'` | `CHECK` | `'draft'`, `'imported'`, `'validated'`, `'disputed'`, `'approved'`, `'posted'`, `'paid'`, `'void'`. |
| `business_unit_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, business_unit_id)` → `business_units` `[2A]` | Charged Business Unit. |
| `external_reference` | `VARCHAR(160)` | `NULL` | `NULL` | — | External AP/EDI bill reference. |
| `source_system` | `VARCHAR(80)` | `NULL` | `NULL` | — | Ingestion source (`edi_810`, `utility_api`, `manual`). |
| `data_owner_user_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, data_owner_user_id)` → `account_memberships` `[2A]` | Data governance owner. |
| `record_classification` | `VARCHAR(40)` | `NULL` | `'internal'` | `CHECK` | `'public'`, `'internal'`, `'confidential'`, `'restricted'`. |
| `effective_from` | `DATE` | `NULL` | `NULL` | — | Governance effective start date. |
| `effective_to` | `DATE` | `NULL` | `NULL` | `CHECK` | Governance effective end date (`>= effective_from`). |
| `approval_state` | `VARCHAR(30)` | `NULL` | `'draft'` | `CHECK` | `'draft'`, `'pending_approval'`, `'approved'`, `'rejected'`. |
| `change_reason` | `TEXT` | `NULL` | `NULL` | — | Governance/dispute justification. |
| `locked_by_user_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, locked_by_user_id)` → `account_memberships` `[2A]` | Active edit lock holder. |
| `locked_until` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Edit lock expiry. |
| `retention_policy_code` | `VARCHAR(50)` | `NULL` | `NULL` | — | Financial/ESG retention code. |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Legal hold indicator. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_utility_bills (id)`. `Account-Safe Unique Key`: `uq_utility_bills_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, vendor_profile_id)` → `vendor_profiles(account_id, id)` `[2A]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, site_id, meter_id)` → `meters(account_id, site_id, id)` `[2C]`; `(account_id, utility_tariff_id)` → `utility_tariffs(account_id, id)`; `emission_factor_id` → `utility_emission_factors(id)` *(Hybrid FK + trigger)*; `(account_id, bill_document_id)` → `documents(account_id, id)`; `(account_id, business_unit_id)` → `business_units(account_id, id)` `[2A]`; `(account_id, data_owner_user_id)`, `(account_id, locked_by_user_id)` → `account_memberships(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_utility_bills_vendor_invoice` on `(account_id, COALESCE(vendor_profile_id, '00000000-0000-0000-0000-000000000000'::uuid), lower(invoice_number)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `commodity_code`, `period_end >= period_start`, `due_on >= issued_on`, `invoiced_consumption >= 0`, `calculated_co2e_kg >= 0`, both ISO 4217 checks, `exchange_rate > 0`, `currency_code <> reporting_currency_code OR exchange_rate = 1`, `amount_total = amount_net + tax_amount`, `status`, `record_classification`, `approval_state`, effective dates, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_utility_bills_site_period` on `(account_id, site_id, commodity_code, period_start DESC) WHERE archived_at IS NULL`; `ix_utility_bills_period_gist` (GiST on `(site_id, billing_period)` for overlap checks).
  - `Stage 4 Trigger Specs`: Hybrid scope-guard trigger on `emission_factor_id`; freeze monetary/consumption fields once `status IN ('posted','paid')`; emit `audit_logs` on approval/posting; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Links M12 utility billing cleanly to `[2C]` `meters`, `utility_tariffs` (Table 37), and `utility_emission_factors` (Table 38). **Stage 3 RLS Scope Class:** `Account-Scoped (Site Scope + Energy/Finance Role Controls)`.

---

#### Table 40: `facilityflow.energy_interval_readings`
- **Disposition & Source:** `Modify` (`energy_interval_readings` — closes **FF-B2-014**: enforces true **Append-Only Ledger** removing contradictory mutable columns + `BEFORE UPDATE OR DELETE` immutability trigger; closes **FF-B2-028**: wires `original_reading_id` as composite same-meter self-FK and wires `integration_run_id` [T55] / `data_import_job_id` [T58] replacing unreferenced `ingestion_batch_id`; adds `site_id` for same-site `(account_id, site_id, meter_id)` → `meters` `[2C]`; partitioning-ready)
- **Business Purpose:** High-volume immutable time-series ledger storing 15-minute/30-minute/hourly BMS, AMR, and IoT utility interval consumption and peak demand telemetry, with append-only superseding corrections via `original_reading_id`.
- **Module & Domain:** M12 Energy & Sustainability — Domain 6 | **Target Milestone:** M8
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Append-Only Ledger` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2I; Dictionary `energy_interval_readings`; Starter SQL `energy_interval_readings`; Package 2C `meters` (Table 28 `[2C]`); Batch 2 FF-B2-014 & FF-B2-028.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_energy_interval_readings`) | Immutable reading UUID *(Stage 4 monthly partitioning candidate on `interval_start`)*. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)`; `UQ (account_id, meter_id, id)` | Owning FacilityFlow Account. |
| `site_id` | `UUID` | `NOT NULL` | — | `FK (account_id, site_id)` → `sites` `[2B]` | Site hosting the meter (enables fast Site-level RLS and aggregation). |
| `meter_id` | `UUID` | `NOT NULL` | — | `FK (account_id, site_id, meter_id)` → `meters` `[2C]`; `UQ (account_id, meter_id, id)` | Same-site parent meter (Package 2C Table 28). |
| `interval_start` | `TIMESTAMPTZ` | `NOT NULL` | — | — | Interval start timestamp (inclusive). |
| `interval_end` | `TIMESTAMPTZ` | `NOT NULL` | — | `CHECK (interval_end > interval_start)` | Interval end timestamp (exclusive). |
| `reading_value` | `NUMERIC(20,6)` | `NOT NULL` | — | — | Interval consumption/generation quantity (signed to allow solar export/reverse flow). |
| `demand_value` | `NUMERIC(20,6)` | `NULL` | `NULL` | `CHECK (demand_value IS NULL OR demand_value >= 0)` | Optional peak demand during the interval (kW/kVA). |
| `unit_code` | `VARCHAR(24)` | `NOT NULL` | — | — | Reading unit (replaces starter `unit`, e.g., `kWh`, `kW`, `m3`). |
| `quality_code` | `VARCHAR(24)` | `NOT NULL` | `'actual'` | `CHECK` | `'actual'`, `'estimated'`, `'validated'`, `'corrected'`, `'missing'`, `'suspect'`. |
| `source_system` | `VARCHAR(80)` | `NOT NULL` | — | — | BMS, SCADA, AMR, or utility feed identifier. |
| `integration_run_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, integration_run_id)` → `integration_runs` | Optional API/BMS ingestion run provenance (closes **FF-B2-028** replacing unreferenced `ingestion_batch_id`). |
| `data_import_job_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, data_import_job_id)` → `data_import_jobs` | Optional CSV/batch import job provenance (closes **FF-B2-028**). |
| `original_reading_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, meter_id, original_reading_id)` → `energy_interval_readings` | Same-meter append-only correction pointer (`original_reading_id <> id`; closes **FF-B2-028**). |
| `correction_reason` | `TEXT` | `NULL` | `NULL` | `CHECK (original_reading_id IS NULL OR correction_reason IS NOT NULL)` | Mandatory explanation when appending a superseding correction reading. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Immutable ingestion timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Ingesting actor or service identity. *(Append-Only: strictly OMITS `updated_at`, `updated_by`, `archived_at`, `archived_by`, `version`)* |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_energy_interval_readings (id)`. `Account-Safe Unique Keys`: `uq_energy_readings_account_id_id (account_id, id)` and `uq_energy_readings_account_meter_id (account_id, meter_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, site_id, meter_id)` → `meters(account_id, site_id, id)` `[2C]`; `(account_id, integration_run_id)` → `integration_runs(account_id, id)`; `(account_id, data_import_job_id)` → `data_import_jobs(account_id, id)`; `(account_id, meter_id, original_reading_id)` → `energy_interval_readings(account_id, meter_id, id)`; `created_by` → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_energy_readings_original_slot` on `(account_id, meter_id, interval_start, interval_end) WHERE original_reading_id IS NULL` *(prevents duplicate raw interval ingestions while permitting append-only corrections)*.
  - `CHECK Constraints`: `interval_end > interval_start`, `demand_value >= 0`, `quality_code`, `original_reading_id IS NULL OR original_reading_id <> id`, `original_reading_id IS NULL OR correction_reason IS NOT NULL`, `NOT (integration_run_id IS NOT NULL AND data_import_job_id IS NOT NULL)`.
  - `Performance Indexes`: `ix_energy_readings_meter_time` on `(account_id, meter_id, interval_start DESC)`; `ix_energy_readings_site_time` on `(account_id, site_id, interval_start DESC)`; Stage 4 BRIN candidate on `interval_start` when partitioned monthly.
  - `Stage 4 Trigger Specs`: **Strict `BEFORE UPDATE OR DELETE` immutability trigger (`RAISE EXCEPTION`)** closing **FF-B2-014**; verify correction row matches parent `interval_start`/`interval_end`; Stage 4 range-partitioning note (`PARTITION BY RANGE (interval_start)`).
- **Relationships & Audit Notes:** Complements Package 2C `meter_readings` (periodic/manual cumulative register readings) with high-frequency BMS/AMR interval telemetry. **Stage 3 RLS Scope Class:** `Account-Scoped Append-Only (INSERT + SELECT Only; Site Scope)`.

---

#### Table 41: `facilityflow.sustainability_targets`
- **Disposition & Source:** `Modify` (`sustainability_targets` — adds `target_code`, `target_scope` [`account`/`portfolio`/`site`], optional `portfolio_id` `[2B]`, `ghg_scope`, upgrades `owner_user_id` → `owner_membership_id` `[2A]`, enforces `target_year >= baseline_year`, adds soft-archive)
- **Business Purpose:** Strategic decarbonisation, energy-intensity, water-reduction, waste-diversion, and net-zero ESG target register tracked against baseline performance at account, property-portfolio, or site granularity.
- **Module & Domain:** M12 Energy & Sustainability — Domain 6 | **Target Milestone:** M8
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2I; Dictionary `sustainability_targets`; Starter SQL `sustainability_targets`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_sustainability_targets`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning FacilityFlow Account. |
| `target_code` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` `(account_id, lower(target_code)) WHERE archived_at IS NULL` | Account-unique ESG target code (e.g., `SBTI-SCOPE12-2030`). |
| `name` | `VARCHAR(200)` | `NOT NULL` | — | — | Descriptive sustainability target title. |
| `target_scope` | `VARCHAR(20)` | `NOT NULL` | `'account'` | `CHECK` | `'account'`, `'portfolio'`, `'site'`. |
| `portfolio_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, portfolio_id)` → `property_portfolios` `[2B]` | Mandatory when `target_scope = 'portfolio'`; `NULL` otherwise. |
| `site_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id)` → `sites` `[2B]` | Mandatory when `target_scope = 'site'`; `NULL` otherwise. |
| `target_type` | `VARCHAR(40)` | `NOT NULL` | — | `CHECK` | `'ghg_absolute'`, `'ghg_intensity'`, `'energy_reduction'`, `'eui_intensity'`, `'renewable_share'`, `'water_reduction'`, `'waste_diversion'`, `'net_zero'`. |
| `ghg_scope` | `VARCHAR(24)` | `NULL` | `NULL` | `CHECK` | `'scope_1'`, `'scope_2_location'`, `'scope_2_market'`, `'scope_1_and_2'`, `'scope_3'`, `'all_scopes'`. |
| `baseline_year` | `SMALLINT` | `NOT NULL` | — | `CHECK (baseline_year BETWEEN 1990 AND 2100)` | Reference baseline calendar/fiscal year. |
| `baseline_value` | `NUMERIC(20,6)` | `NOT NULL` | — | `CHECK (baseline_value >= 0)` | Verified baseline quantity. |
| `target_year` | `SMALLINT` | `NOT NULL` | — | `CHECK (target_year >= baseline_year AND target_year <= 2100)` | Target achievement year. |
| `target_value` | `NUMERIC(20,6)` | `NOT NULL` | — | `CHECK (target_value >= 0)` | Target metric value at `target_year`. |
| `unit_code` | `VARCHAR(24)` | `NOT NULL` | — | — | Unit (`tCO2e`, `kWh/m2/yr`, `pct`, `m3`). |
| `methodology` | `TEXT` | `NULL` | `NULL` | — | SBTi / GHG Protocol / CRREM calculation methodology and boundaries. |
| `owner_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, owner_membership_id)` → `account_memberships` `[2A]` | Accountable ESG lead (replaces starter `owner_user_id`). |
| `status` | `VARCHAR(20)` | `NOT NULL` | `'draft'` | `CHECK` | `'draft'`, `'approved'`, `'active'`, `'achieved'`, `'revised'`, `'retired'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_sustainability_targets (id)`. `Account-Safe Unique Key`: `uq_sustainability_targets_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, portfolio_id)` → `property_portfolios(account_id, id)` `[2B]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, owner_membership_id)` → `account_memberships(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_sustainability_targets_account_code` on `(account_id, lower(target_code)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `target_scope` exclusivity (`(target_scope = 'account' AND portfolio_id IS NULL AND site_id IS NULL) OR (target_scope = 'portfolio' AND portfolio_id IS NOT NULL AND site_id IS NULL) OR (target_scope = 'site' AND site_id IS NOT NULL AND portfolio_id IS NULL)`), `target_type`, `ghg_scope`, `baseline_year`, `target_year >= baseline_year`, non-negative baseline/target values, `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_sustainability_targets_scope` on `(account_id, target_scope, status, target_year) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Emit `audit_logs` on baseline/target value modification; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Supports executive ESG scorecard reporting alongside Package 2C `metric_definitions`/`metric_measurements` and Module 12 utility bills/readings. **Stage 3 RLS Scope Class:** `Account-Scoped (Account/Portfolio/Site Scope)`.

---

### Group D8 — Module 13: Reports & Analytics (Tables 42–44)

> **Module 13 Scope & Implementation-Status Governance:** `report_definitions` (Table 42) is the single original starter table for Module 13 and consolidates the starter schema's `schedule_json`/`schedule_config` duplicate (**FF-B2-024**). Because the approved Product Specification (Pages `4.13.1`–`4.13.4`) and Development Roadmap (**Milestone 9**) explicitly require scheduled report delivery and controlled auditable report exports, two normalized target entities are introduced: `report_schedules` (Table 43) and `report_export_runs` (Table 44). **Authoritative Status Boundary:** Automated scheduled report delivery (`report_schedules`) and background export orchestration (`report_export_runs`) are **Milestone 9 target-architecture tables** and are **not implemented in the current M1A prototype**; no UI or documentation may represent them as currently active runtime features.

---

#### Table 42: `facilityflow.report_definitions`
- **Disposition & Source:** `Modify` (`report_definitions` — promotes to `Hybrid` scope variant for certified platform reports + account-custom reports; removes duplicate unique index pair; consolidates **FF-B2-024** `schedule_json`/`schedule_config` by normalizing scheduled delivery into `report_schedules` [T43]; converts overly rigid starter `NOT NULL` `period` into optional `default_period_window` / `comparison_period_window`; upgrades `owner_user_id` & `data_owner_user_id` → `account_memberships` `[2A]`; adds soft-archive)
- **Business Purpose:** Master catalogue of certified operational, financial, compliance, ESG, and executive analytics report specifications, dataset queries, visibility controls, export policies, and drill-through configurations.
- **Module & Domain:** M13 Reports & Analytics — Domain 6 | **Target Milestone:** M9
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `Hybrid (Platform-Template / Account-Scoped)`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2I; Dictionary `report_definitions`; Starter SQL `report_definitions`; Batch 2 §8 #8 (**FF-B2-024**); Field Catalogue (9 fields); Pages `4.13.1`–`4.13.4`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_report_definitions`) | Surrogate key. |
| `account_id` | `UUID` | `NULL` | `NULL` | `FK` → `accounts(id)` `[2A]`; Split Partial `UQ` | `NULL` = certified platform report template; `NOT NULL` = account-owned report definition. |
| `report_code` | `VARCHAR(80)` | `NOT NULL` | — | Split Partial `UQ` | Unique report identifier (e.g., `RPT-WO-SLA-01`). |
| `name` | `VARCHAR(200)` | `NOT NULL` | — | — | Report display title. |
| `dataset_key` | `VARCHAR(100)` | `NOT NULL` | — | — | Authoritative semantic view / dataset key (`vw_work_order_sla`, `vw_energy_esg`). |
| `definition_json` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | — | Parameterized filters, groupings, columns, chart layout, and aggregation specification. |
| `export_policy` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | — | Allowed formats (`pdf`, `xlsx`, `csv`, `json`), row limits, PII masking rules, and watermark flags. |
| `business_unit_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, business_unit_id)` → `business_units` `[2A]` | Optional owning business unit (`NULL` when `account_id IS NULL`). |
| `owner_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, owner_membership_id)` → `account_memberships` `[2A]` | Report author/owner (`NULL` when `account_id IS NULL`; replaces starter `owner_user_id`). |
| `data_owner_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, data_owner_membership_id)` → `account_memberships` `[2A]` | Data steward accountable for metric accuracy (`NULL` when `account_id IS NULL`; replaces starter `data_owner_user_id`). |
| `visibility` | `VARCHAR(24)` | `NOT NULL` | `'account_private'` | `CHECK` | `'platform_template'`, `'owner_only'`, `'role_scoped'`, `'account_shared'`, `'account_private'`, `'executive'`. |
| `certification_state` | `VARCHAR(24)` | `NOT NULL` | `'uncertified'` | `CHECK` | `'uncertified'`, `'in_review'`, `'certified'`, `'deprecated'`. |
| `default_period_window` | `DATERANGE` | `NULL` | `NULL` | — | Optional default reporting date window (replaces rigid `NOT NULL` starter `period`). |
| `comparison_period_window` | `DATERANGE` | `NULL` | `NULL` | — | Optional baseline/prior-period comparison date window. |
| `drill_through_route` | `TEXT` | `NULL` | `NULL` | — | Validated relative in-app drill-through route template. |
| `record_classification` | `VARCHAR(40)` | `NOT NULL` | `'internal'` | `CHECK` | `'public'`, `'internal'`, `'confidential'`, `'restricted'`. |
| `approval_state` | `VARCHAR(30)` | `NOT NULL` | `'draft'` | `CHECK` | `'draft'`, `'pending_approval'`, `'approved'`, `'rejected'`. |
| `change_reason` | `TEXT` | `NULL` | `NULL` | — | Governance justification for definition updates. |
| `effective_from` | `DATE` | `NULL` | `NULL` | — | Optional effective start date. |
| `effective_to` | `DATE` | `NULL` | `NULL` | `CHECK (effective_to IS NULL OR effective_from IS NULL OR effective_to >= effective_from)` | Optional effective end date. |
| `locked_by_user_id` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Optimistic edit-lock actor. |
| `locked_until` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Edit-lock expiry timestamp. |
| `retention_policy_code` | `VARCHAR(60)` | `NULL` | `NULL` | — | Reference code to `retention_policies.policy_code` (T46) for exported outputs. |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Prevents archival/purge when under regulatory hold. |
| `external_reference` | `VARCHAR(160)` | `NULL` | `NULL` | — | External BI / warehouse report identifier. |
| `source_system` | `VARCHAR(80)` | `NULL` | `NULL` | — | Originating BI or migration source system. |
| `status` | `VARCHAR(20)` | `NOT NULL` | `'draft'` | `CHECK` | `'draft'`, `'active'`, `'deprecated'`, `'archived'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_report_definitions (id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, business_unit_id)` → `business_units(account_id, id)` `[2A]`; `(account_id, owner_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, data_owner_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `locked_by_user_id` & audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Split Partial Unique Indexes`:
    - `ux_report_definitions_platform_code` on `(lower(report_code)) WHERE account_id IS NULL AND archived_at IS NULL`.
    - `ux_report_definitions_account_code` on `(account_id, lower(report_code)) WHERE account_id IS NOT NULL AND archived_at IS NULL`.
  - `CHECK Constraints`: `visibility`, `certification_state`, `record_classification`, `approval_state`, `status`, `(account_id IS NOT NULL OR (business_unit_id IS NULL AND owner_membership_id IS NULL AND data_owner_membership_id IS NULL AND visibility = 'platform_template'))`, `effective_to >= effective_from`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_report_definitions_dataset` on `(account_id, dataset_key, status) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Protect `account_id IS NULL` platform reports from tenant mutation; block soft-archive when `legal_hold = true`; emit `audit_logs` on certification or export-policy changes; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Referenced by `report_schedules` (T43) and `report_export_runs` (T44). Starter `schedule_json` and `schedule_config` duplicate JSON blobs are retired in favour of `report_schedules` (T43). **Stage 3 RLS Scope Class:** `Account-Scoped Hybrid (Global Read for account_id IS NULL + Account-Scoped Write)`.

---

#### Table 43: `facilityflow.report_schedules`
- **Disposition & Source:** `Introduce New` *(Milestone 9 Target Architecture — normalizes starter `report_definitions.schedule_json`/`schedule_config` duplicate [**FF-B2-024**] into a structured recurring report-delivery schedule; explicitly NOT implemented in the current M1A prototype)*
- **Business Purpose:** Configures recurring automated report execution and distribution schedules (cron cadence, timezone, format, parameter overrides, recipient allowlists, and delivery channel) bound to either a certified platform report template or an account-custom report definition.
- **Module & Domain:** M13 Reports & Analytics — Domain 6 | **Target Milestone:** M9 *(Target Architecture — not yet implemented in M1A)*
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Approved Roadmap Milestone 9; Product Specification Pages `4.13.1`, `4.13.4`; Starter SQL `report_definitions.schedule_json`/`schedule_config`; Batch 2 **FF-B2-024**.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_report_schedules`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning account boundary. |
| `report_definition_id` | `UUID` | `NOT NULL` | — | `FK` → `report_definitions(id)` (T42 — Hybrid FK + trigger) | Parent report definition (platform template or same-account custom report). |
| `schedule_code` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ (account_id, lower(schedule_code))` | Human-readable schedule code (e.g., `RSCH-EXEC-MON`). |
| `name` | `VARCHAR(180)` | `NOT NULL` | — | — | Schedule display name. |
| `site_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id)` → `sites` `[2B]` | Optional site filter scope (`NULL` = portfolio/account-wide report). |
| `cron_expression` | `VARCHAR(100)` | `NOT NULL` | — | — | Standard 5-field cron schedule expression validated by application/worker. |
| `timezone` | `VARCHAR(64)` | `NOT NULL` | `'UTC'` | — | IANA timezone identifier for schedule evaluation. |
| `output_format` | `VARCHAR(16)` | `NOT NULL` | `'pdf'` | `CHECK` | `'pdf'`, `'xlsx'`, `'csv'`, `'json'`. |
| `parameter_overrides_json` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | — | Runtime filter/date-offset overrides applied on each scheduled run. |
| `recipient_config_json` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | — | Governed recipient membership IDs, role targets, or approved distribution addresses. |
| `delivery_channel` | `VARCHAR(24)` | `NOT NULL` | `'in_app'` | `CHECK` | `'in_app'`, `'email'`, `'webhook'`, `'object_storage'`. |
| `is_enabled` | `BOOLEAN` | `NOT NULL` | `true` | — | Master enable/pause switch. |
| `next_run_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Pre-computed next scheduled execution timestamp. |
| `last_run_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Most recent execution timestamp. |
| `owner_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, owner_membership_id)` → `account_memberships` `[2A]` | Schedule owner responsible for recipient governance. |
| `status` | `VARCHAR(20)` | `NOT NULL` | `'active'` | `CHECK` | `'draft'`, `'active'`, `'paused'`, `'retired'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_report_schedules (id)`. `Account-Safe Unique Key`: `uq_report_schedules_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `report_definition_id` → `report_definitions(id)` (T42 — Hybrid FK); `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, owner_membership_id)` → `account_memberships(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_report_schedules_account_code` on `(account_id, lower(schedule_code)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `output_format`, `delivery_channel`, `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_report_schedules_due` on `(account_id, is_enabled, next_run_at) WHERE archived_at IS NULL AND status = 'active'`.
  - `Stage 4 Trigger Specs`: Hybrid tenant-match guard verifying `report_definitions.account_id IS NULL OR report_definitions.account_id = NEW.account_id`; validate `output_format` against parent `report_definitions.export_policy`; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Referenced by `report_export_runs` (T44). Strictly scoped to Milestone 9 implementation; does not alter current M1A runtime behaviour. **Stage 3 RLS Scope Class:** `Account-Scoped (Account/Site Scope)`.

---

#### Table 44: `facilityflow.report_export_runs`
- **Disposition & Source:** `Introduce New` *(Milestone 9 Target Architecture — auditable report execution and controlled export ledger linking generated binaries to `documents` [T60]; explicitly NOT implemented in the current M1A prototype)*
- **Business Purpose:** Tracks every on-demand, scheduled, or API-triggered report execution and file export, recording requester attribution, parameter snapshot, row count, output document reference, SHA-256 checksum, expiry, and failure diagnostics for data-exfiltration and compliance auditing.
- **Module & Domain:** M13 Reports & Analytics — Domain 6 | **Target Milestone:** M9 *(Target Architecture — not yet implemented in M1A)*
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Mutable Business` *(with Stage 4 post-terminal immutability trigger once `status IN ('completed','failed','cancelled','expired')`)* | **Optional Feature Gate:** `None`
- **Source References:** Approved Roadmap Milestone 9; Product Specification Pages `4.13.2`, `4.13.4`; Enterprise Governance — Import/Export History.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_report_export_runs`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning account boundary. |
| `run_number` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ (account_id, lower(run_number))` | Human-readable export job number (`EXP-2026-00042`). |
| `report_definition_id` | `UUID` | `NOT NULL` | — | `FK` → `report_definitions(id)` (T42 — Hybrid FK + trigger) | Executed report definition (platform template or same-account). |
| `report_schedule_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, report_schedule_id)` → `report_schedules` (T43) | Triggering schedule (`NULL` for on-demand/API runs). |
| `trigger_mode` | `VARCHAR(20)` | `NOT NULL` | `'on_demand'` | `CHECK` | `'on_demand'`, `'scheduled'`, `'api'`. |
| `requested_by_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, requested_by_membership_id)` → `account_memberships` `[2A]` | Requesting user membership (`NULL` for system scheduler). |
| `site_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id)` → `sites` `[2B]` | Optional site filter boundary applied at execution time. |
| `output_format` | `VARCHAR(16)` | `NOT NULL` | — | `CHECK` | `'pdf'`, `'xlsx'`, `'csv'`, `'json'`. |
| `parameters_json` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | — | Resolved filter/period parameter snapshot used for reproducibility. |
| `status` | `VARCHAR(20)` | `NOT NULL` | `'queued'` | `CHECK` | `'queued'`, `'running'`, `'completed'`, `'failed'`, `'cancelled'`, `'expired'`. |
| `started_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Worker execution start timestamp. |
| `finished_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | `CHECK (finished_at IS NULL OR started_at IS NULL OR finished_at >= started_at)` | Worker completion/failure timestamp. |
| `row_count` | `BIGINT` | `NULL` | `NULL` | `CHECK (row_count IS NULL OR row_count >= 0)` | Number of records exported. |
| `output_document_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, output_document_id)` → `documents` `[T60]` | Generated export file stored in controlled document repository (`NULL` until completed). |
| `checksum_sha256` | `CHAR(64)` | `NULL` | `NULL` | `CHECK (checksum_sha256 IS NULL OR checksum_sha256 ~ '^[0-9a-f]{64}$')` | SHA-256 integrity hash of generated export binary. |
| `error_code` | `VARCHAR(80)` | `NULL` | `NULL` | — | Structured failure code when `status = 'failed'`. |
| `error_message` | `TEXT` | `NULL` | `NULL` | — | Redacted diagnostic error message (zero PII/SQL leakage). |
| `expires_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Scheduled retention expiry for temporary export binary. |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Blocks expiry/cleanup when export is preserved as audit evidence. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_report_export_runs (id)`. `Account-Safe Unique Key`: `uq_report_export_runs_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `report_definition_id` → `report_definitions(id)` (T42 — Hybrid FK); `(account_id, report_schedule_id)` → `report_schedules(account_id, id)` (T43); `(account_id, requested_by_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, output_document_id)` → `documents(account_id, id)` `[T60]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_report_export_runs_account_number` on `(account_id, lower(run_number)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `trigger_mode`, `output_format`, `status`, `(trigger_mode <> 'scheduled' OR report_schedule_id IS NOT NULL)`, `finished_at >= started_at`, `row_count >= 0`, `checksum_sha256` regex, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_report_export_runs_def_date` on `(account_id, report_definition_id, created_at DESC)`; `ix_report_export_runs_requester` on `(account_id, requested_by_membership_id, created_at DESC)`.
  - `Stage 4 Trigger Specs`: Hybrid tenant-match guard on `report_definition_id`; **post-terminal immutability trigger** preventing mutation of execution payload/counts/document once `status IN ('completed','failed','cancelled','expired')` (except controlled `completed → expired` transition when `legal_hold = false`); emit `audit_logs` entry on every export completion.
- **Relationships & Audit Notes:** Acyclic one-way link to `documents` `[T60]` (`documents` has no FK back to `report_export_runs`). Pair with `data_import_jobs` `[T58]` to deliver complete enterprise import/export history. **Stage 3 RLS Scope Class:** `Account-Scoped (Account/Site Scope)`.

---

### Group D9 — Module 14: Administration, Governance, Workflows & Integrations (Tables 45–59)

> **Module 14 Scope Coverage:** Covers enterprise append-only audit history (`audit_logs` T45), data retention policies (`retention_policies` T46) and formal legal holds (`legal_holds` T47), workflow definitions/runs/transition history (`workflow_definitions` T48, `workflow_runs` T49, `workflow_run_events` T50), normalized approval governance (`approval_policies` T51, `approval_steps` T52, `approval_decisions` T53), integration endpoints & idempotent execution tracking (`integration_endpoints` T54, `integration_runs` `[T55]` — fixing **CRITICAL FF-B2-003**), custom field extensibility (`custom_field_definitions` T56, `custom_field_values` T57), bulk data import orchestration (`data_import_jobs` `[T58]`), and hybrid knowledge base (`knowledge_articles` T59). Satisfies Package 2C forward FKs to `approval_policies` (T51) and `approval_steps` (T52) and preserved Table 40 references `[T55]` and `[T58]`.

---

#### Table 45: `facilityflow.audit_logs`
- **Disposition & Source:** `Modify` (`audit_logs` — closes **FF-B2-014** by removing contradictory mutable columns `updated_at`/`updated_by`/`version` and enforcing true **Append-Only Ledger** with `BEFORE UPDATE OR DELETE` trigger; closes **FF-B2-024** by consolidating `action`/`event_type` → `event_type` and `before_json`/`after_json`/`change_payload` → canonical `before_json`, `after_json`, `changed_fields TEXT[]`; adds `site_id`, `actor_membership_id`, cross-account attribution `executing_account_id` + `collaboration_grant_id`, and Stage 4 monthly partitioning readiness)
- **Business Purpose:** Tamper-evident, append-only enterprise audit ledger capturing security events, governance changes, data mutations, workflow/approval transitions, exports, and cross-account actions across all FacilityFlow modules.
- **Module & Domain:** M14 Administration & Shared Governance — Domain 6 | **Target Milestone:** M2 / M10
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Append-Only Ledger` *(strictly omits `updated_at`, `updated_by`, `archived_at`, `archived_by`, `version`; Stage 4 `BEFORE UPDATE OR DELETE` immutability trigger)* | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2I; Dictionary `audit_logs`; Starter SQL `audit_logs`; Batch 2 §8 #3 (**FF-B2-014**), §8 #8 (**FF-B2-024**); Field Catalogue (3 fields); Page `4.14.3`; Stage 1 Append-Only Audit Architecture.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_audit_logs`) | Surrogate event ID *(Stage 4 monthly RANGE partitioning extends physical PK to `(id, occurred_at)`)*. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]` | Owning account boundary of the audited resource. |
| `site_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id)` → `sites` `[2B]` | Optional site context for site-scoped audit queries. |
| `actor_user_id` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Authenticated user identity (`NULL` for automated system/worker processes). |
| `actor_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, actor_membership_id)` → `account_memberships` `[2A]` | Owning-account membership when acting inside own tenant (`NULL` for cross-account partner or system job). |
| `executing_account_id` | `UUID` | `NULL` | `NULL` | `FK` → `accounts(id)` `[2A]` | Partner/vendor account executing an authorised cross-account action (`NULL` when same-account). |
| `collaboration_grant_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, collaboration_grant_id)` → `collaboration_grants` `[2A]` | Active cross-account grant authorising partner action. |
| `entity_type` | `VARCHAR(60)` | `NOT NULL` | — | — | Canonical target table/entity key (e.g., `work_orders`, `purchase_orders`, `documents`). |
| `entity_id` | `UUID` | `NOT NULL` | — | — | Primary key of the audited record. |
| `event_type` | `VARCHAR(80)` | `NOT NULL` | — | — | Canonical action/event verb (e.g., `record.created`, `status.transitioned`, `approval.signed`, `export.downloaded`; consolidates starter `action` & `event_type`). |
| `event_category` | `VARCHAR(24)` | `NOT NULL` | `'data_mutation'` | `CHECK` | `'security'`, `'data_mutation'`, `'workflow'`, `'approval'`, `'export'`, `'integration'`, `'governance'`. |
| `before_json` | `JSONB` | `NULL` | `NULL` | — | Redacted pre-change attribute snapshot (secrets/tokens/raw PII stripped). |
| `after_json` | `JSONB` | `NULL` | `NULL` | — | Redacted post-change attribute snapshot. |
| `changed_fields` | `TEXT[]` | `NOT NULL` | `'{}'::text[]` | — | Deterministic sorted list of modified column names (replaces ambiguous starter `change_payload`). |
| `reason` | `TEXT` | `NULL` | `NULL` | — | Business or compliance justification for the audited action. |
| `ip_address` | `INET` | `NULL` | `NULL` | — | Source client IP address. |
| `user_agent` | `VARCHAR(500)` | `NULL` | `NULL` | — | Truncated client user-agent string. |
| `correlation_id` | `UUID` | `NULL` | `NULL` | — | Distributed request / transaction trace correlation ID. |
| `occurred_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | Partition key (Stage 4) | Business event occurrence timestamp. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Immutable ledger ingestion timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Ledger writer identity (`NULL` for trigger/system writes). |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_audit_logs (id)` *(Stage 4 RANGE partition DDL on `occurred_at` uses composite PK `(id, occurred_at)`)*.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `actor_user_id` & `created_by` → `user_identities(id)` `[2A]`; `(account_id, actor_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `executing_account_id` → `accounts(id)` `[2A]`; `(account_id, collaboration_grant_id)` → `collaboration_grants(account_id, id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `CHECK Constraints`: `event_category`, `(executing_account_id IS NULL OR executing_account_id <> account_id)` or `collaboration_grant_id` pairing check (`collaboration_grant_id IS NULL OR executing_account_id IS NOT NULL`).
  - `Performance Indexes`: `ix_audit_logs_account_time` on `(account_id, occurred_at DESC)`; `ix_audit_logs_entity` on `(account_id, entity_type, entity_id, occurred_at DESC)`; `ix_audit_logs_actor` on `(account_id, actor_user_id, occurred_at DESC) WHERE actor_user_id IS NOT NULL`; `ix_audit_logs_correlation` on `(account_id, correlation_id) WHERE correlation_id IS NOT NULL`.
  - `Stage 4 Trigger & Partitioning Specs`: **Mandatory `BEFORE UPDATE OR DELETE` immutability trigger** raising `ERRCODE = '42501'` (only partitioned retention drops via DBA/retention-policy job after `legal_holds` verification are permitted); monthly RANGE partitioning on `occurred_at` with automated partition maintenance; payload-redaction enforcement preventing secret/token storage.
- **Relationships & Audit Notes:** Authoritative account-scoped audit ledger paired with Package 2A `security_audit_events` (control-plane/auth security events). **Stage 3 RLS Scope Class:** `Account-Scoped (Insert-Only via Server/Trigger + Account Admin Read-Only; Zero Tenant Update/Delete)`.

---

#### Table 46: `facilityflow.retention_policies`
- **Disposition & Source:** `Introduce New` *(Enterprise Governance — authoritative backing catalogue for `retention_policy_code` references across Packages 2A–2D and `documents.retention_policy_id` [T60] / `document_sets.retention_policy_id` [T62])*
- **Business Purpose:** Defines statutory and corporate data-retention schedules, minimum retention durations, grace periods, and post-expiry disposition actions (archive-only, PII anonymisation, binary purge retaining metadata, or governance review) across documents, audit logs, visitor records, incidents, and financial records.
- **Module & Domain:** M14 Administration & Governance — Domain 6 | **Target Milestone:** M2 / M10
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `Hybrid (Platform-Template / Account-Scoped)`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Enterprise Governance — Data Retention & Legal Holds; Package 2A/2B/2C `retention_policy_code` attributes; Starter SQL `document_sets.retention_policy_code`, `report_definitions.retention_policy_code`; Stage 1 Governance Rules.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_retention_policies`) | Surrogate key. |
| `account_id` | `UUID` | `NULL` | `NULL` | `FK` → `accounts(id)` `[2A]`; Split Partial `UQ` | `NULL` = platform statutory baseline policy (e.g., UK HSE 40-yr asbestos, GDPR visitor 90-day); `NOT NULL` = account-custom policy. |
| `policy_code` | `VARCHAR(60)` | `NOT NULL` | — | Split Partial `UQ` | Stable lookup code referenced by `retention_policy_code` across Packages 2A–2D (e.g., `RET-STAT-HSE-40Y`, `RET-VISITOR-90D`). |
| `name` | `VARCHAR(180)` | `NOT NULL` | — | — | Policy title. |
| `entity_scope` | `VARCHAR(30)` | `NOT NULL` | — | `CHECK` | `'document'`, `'audit_log'`, `'visitor'`, `'incident'`, `'financial'`, `'inspection'`, `'all_records'`. |
| `jurisdiction_code` | `VARCHAR(24)` | `NULL` | `NULL` | — | ISO 3166-1/2 or regulatory jurisdiction code (`GB`, `EU`, `US-CA`, `GLOBAL`). |
| `retention_days` | `INTEGER` | `NOT NULL` | — | `CHECK (retention_days > 0)` | Mandatory minimum retention window in days. |
| `disposition_action` | `VARCHAR(32)` | `NOT NULL` | `'review_before_disposition'` | `CHECK` | `'archive_only'`, `'anonymise_pii'`, `'purge_binary_keep_metadata'`, `'review_before_disposition'`. |
| `grace_period_days` | `INTEGER` | `NOT NULL` | `30` | `CHECK (grace_period_days >= 0)` | Review/notification buffer after `retention_days` elapses before automated disposition. |
| `legal_basis` | `TEXT` | `NULL` | `NULL` | — | Statutory citation or corporate compliance rationale (e.g., GDPR Art. 5(1)(e), UK Companies Act, OSHA 1904). |
| `effective_from` | `DATE` | `NOT NULL` | — | — | Policy effective start date. |
| `effective_to` | `DATE` | `NULL` | `NULL` | `CHECK (effective_to IS NULL OR effective_to >= effective_from)` | Optional sunset date. |
| `owner_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, owner_membership_id)` → `account_memberships` `[2A]` | Account Data Protection / Compliance Officer (`NULL` when `account_id IS NULL`). |
| `status` | `VARCHAR(20)` | `NOT NULL` | `'active'` | `CHECK` | `'draft'`, `'active'`, `'superseded'`, `'retired'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_retention_policies (id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, owner_membership_id)` → `account_memberships(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Split Partial Unique Indexes`:
    - `ux_retention_policies_platform_code` on `(lower(policy_code)) WHERE account_id IS NULL AND archived_at IS NULL`.
    - `ux_retention_policies_account_code` on `(account_id, lower(policy_code)) WHERE account_id IS NOT NULL AND archived_at IS NULL`.
  - `CHECK Constraints`: `entity_scope`, `disposition_action`, `retention_days > 0`, `grace_period_days >= 0`, `effective_to >= effective_from`, `(account_id IS NOT NULL OR owner_membership_id IS NULL)`, `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_retention_policies_scope` on `(account_id, entity_scope, status) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Protect `account_id IS NULL` platform statutory policies from tenant edits; block archiving a policy referenced by active `documents` (T60) or `document_sets` (T62); emit `audit_logs` on any `retention_days` reduction; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Referenced by `documents` `[T60]` and `document_sets` (T62), and provides authoritative code resolution for `retention_policy_code` across Packages 2A–2D. **Stage 3 RLS Scope Class:** `Account-Scoped Hybrid (Global Read for account_id IS NULL + Account Admin Write)`.

---

#### Table 47: `facilityflow.legal_holds`
- **Disposition & Source:** `Introduce New` *(Enterprise Governance — authoritative legal/regulatory hold register governing `legal_hold = true` locks and overriding automated retention disposition across all FacilityFlow modules)*
- **Business Purpose:** Registers formal litigation, regulatory investigation, insurance claim, or statutory preservation holds, defining scope (account, site, specific entity, document set, or custodian), issuing authority, release justification, and audit trail so records under hold cannot be purged or archived.
- **Module & Domain:** M14 Administration & Governance — Domain 6 | **Target Milestone:** M2 / M10
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Enterprise Governance — Data Retention & Legal Holds; `legal_hold BOOLEAN` columns across Packages 2A–2D; Stage 1 Compliance Governance.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_legal_holds`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning account boundary. |
| `hold_code` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ (account_id, lower(hold_code))` | Human-readable legal hold identifier (e.g., `LH-2026-004`). |
| `matter_reference` | `VARCHAR(120)` | `NOT NULL` | — | — | Legal counsel, regulator, or insurer case/matter reference. |
| `title` | `VARCHAR(200)` | `NOT NULL` | — | — | Concise hold summary title. |
| `description` | `TEXT` | `NULL` | `NULL` | — | Preservation notice scope and legal instructions. |
| `scope_type` | `VARCHAR(24)` | `NOT NULL` | — | `CHECK` | `'account'`, `'site'`, `'entity_record'`, `'document_set'`, `'custodian'`. |
| `site_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id)` → `sites` `[2B]` | Required when `scope_type = 'site'`. |
| `target_entity_type` | `VARCHAR(60)` | `NULL` | `NULL` | — | Canonical entity key required when `scope_type = 'entity_record'`. |
| `target_entity_id` | `UUID` | `NULL` | `NULL` | — | Target record UUID required when `scope_type = 'entity_record'`. |
| `document_set_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, document_set_id)` → `document_sets` (T62) | Required when `scope_type = 'document_set'`. |
| `custodian_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, custodian_membership_id)` → `account_memberships` `[2A]` | Required when `scope_type = 'custodian'`. |
| `issued_by_membership_id` | `UUID` | `NOT NULL` | — | `FK (account_id, issued_by_membership_id)` → `account_memberships` `[2A]` | Authorised legal/compliance officer placing the hold. |
| `effective_from` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Hold activation timestamp. |
| `released_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | `CHECK (released_at IS NULL OR released_at >= effective_from)` | Formal hold release timestamp. |
| `released_by_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, released_by_membership_id)` → `account_memberships` `[2A]` | Authorised officer releasing the hold. |
| `release_reason` | `TEXT` | `NULL` | `NULL` | — | Mandatory legal sign-off rationale when `status = 'released'`. |
| `status` | `VARCHAR(20)` | `NOT NULL` | `'active'` | `CHECK` | `'active'`, `'released'`, `'expired'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp (permitted only after `status IN ('released','expired')`). |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_legal_holds (id)`. `Account-Safe Unique Key`: `uq_legal_holds_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, document_set_id)` → `document_sets(account_id, id)` (T62); `(account_id, custodian_membership_id)`, `(account_id, issued_by_membership_id)`, `(account_id, released_by_membership_id)` → `account_memberships(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_legal_holds_account_code` on `(account_id, lower(hold_code)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `scope_type` discriminator (`site → site_id IS NOT NULL`; `entity_record → target_entity_type IS NOT NULL AND target_entity_id IS NOT NULL`; `document_set → document_set_id IS NOT NULL`; `custodian → custodian_membership_id IS NOT NULL`), `status`, release-field completeness (`status <> 'released' OR (released_at IS NOT NULL AND released_by_membership_id IS NOT NULL AND release_reason IS NOT NULL)`), `(archived_at IS NULL OR status <> 'active')`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_legal_holds_active_scope` on `(account_id, scope_type, status) WHERE status = 'active'`; `ix_legal_holds_entity` on `(account_id, target_entity_type, target_entity_id) WHERE target_entity_id IS NOT NULL AND status = 'active'`.
  - `Stage 4 Trigger Specs`: Mandatory `audit_logs` entry on hold placement and hold release; retention-disposition jobs must check `legal_holds` before any purge/anonymisation; block archiving while `status = 'active'`; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Acyclic one-way reference to `document_sets` (T62); `documents`/`document_sets` hold no back-FK to `legal_holds` (instead maintaining a synchronised `legal_hold BOOLEAN` guard evaluated alongside active `legal_holds`). **Stage 3 RLS Scope Class:** `Account-Scoped (Legal/Compliance Admin Restricted)`.

---

#### Table 48: `facilityflow.workflow_definitions`
- **Disposition & Source:** `Modify` (`workflow_definitions` — promotes to `Hybrid` scope variant for platform baseline workflows + account-custom workflows; closes **FF-B2-024** by cleanly separating business `workflow_revision` from optimistic concurrency `version`; adds `workflow_code`, published-revision immutability, and soft-archive)
- **Business Purpose:** Versioned state-machine and automation rule definitions specifying triggers, allowed state transitions, approval hooks, escalations, and outbound actions for FacilityFlow business entities.
- **Module & Domain:** M14 Administration & Workflows — Domain 6 | **Target Milestone:** M10
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `Hybrid (Platform-Template / Account-Scoped)`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2I; Dictionary `workflow_definitions`; Starter SQL `workflow_definitions`; Batch 2 **FF-B2-024**; Field Catalogue (3 fields); Page `4.14.4`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_workflow_definitions`) | Surrogate key. |
| `account_id` | `UUID` | `NULL` | `NULL` | `FK` → `accounts(id)` `[2A]`; Split Partial `UQ` | `NULL` = platform baseline workflow template; `NOT NULL` = account-custom workflow definition. |
| `workflow_code` | `VARCHAR(60)` | `NOT NULL` | — | Split Partial `UQ` | Stable workflow identifier (e.g., `WF-PO-APPROVAL`, `WF-PTW-HIGHRISK`). |
| `entity_type` | `VARCHAR(60)` | `NOT NULL` | — | — | Canonical target entity governed by this workflow (e.g., `work_orders`, `purchase_orders`, `permits_to_work`). |
| `name` | `VARCHAR(160)` | `NOT NULL` | — | — | Workflow display name. |
| `workflow_revision` | `INTEGER` | `NOT NULL` | `1` | `CHECK (workflow_revision >= 1)`; Split Partial `UQ` | Business revision number (replaces colliding starter `version`/`workflow_version` pair). |
| `trigger_definition` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | — | Trigger events, filter predicates, and schedule hooks. |
| `definition_json` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | — | Declarative state graph, transition guards, and SLA timers. |
| `action_definition` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | — | Automated side-effect actions (notifications, webhooks, field updates, approval requests). |
| `status` | `VARCHAR(20)` | `NOT NULL` | `'draft'` | `CHECK` | `'draft'`, `'published'`, `'deprecated'`, `'retired'`. |
| `published_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Timestamp when this revision was frozen and published. |
| `published_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | User identity who published this revision. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version (strictly distinct from `workflow_revision`). |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_workflow_definitions (id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `published_by` & audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Split Partial Unique Indexes`:
    - `ux_workflow_definitions_platform_rev` on `(lower(workflow_code), workflow_revision) WHERE account_id IS NULL AND archived_at IS NULL`.
    - `ux_workflow_definitions_account_rev` on `(account_id, lower(workflow_code), workflow_revision) WHERE account_id IS NOT NULL AND archived_at IS NULL`.
  - `CHECK Constraints`: `status`, `workflow_revision >= 1`, `(status <> 'published' OR published_at IS NOT NULL)`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_workflow_definitions_entity_pub` on `(account_id, entity_type, status) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Protect `account_id IS NULL` platform workflows from tenant edits; **published-revision immutability trigger** blocking changes to `trigger_definition`/`definition_json`/`action_definition` once `status = 'published'` (requiring a new `workflow_revision`); `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Referenced by `workflow_runs` (T49) and optionally by `approval_steps` (T52). **Stage 3 RLS Scope Class:** `Account-Scoped Hybrid (Global Read for account_id IS NULL + Account Admin Write)`.

---

#### Table 49: `facilityflow.workflow_runs`
- **Disposition & Source:** `Modify` (`workflow_runs` — backfills **Batch 2 missing `account_id` `[8/10]`** [**FF-B2-006**] + audit/version/soft-archive [**FF-B2-023**]; adds `run_number`, `workflow_revision`, `site_id`, explicit `status`, `started_by_membership_id`, cross-account attribution, and post-terminal immutability guard; paired with append-only `workflow_run_events` [T50])
- **Business Purpose:** Tracks active and completed executions of published workflow definitions against specific FacilityFlow business records, recording current state, execution context, actor attribution, and terminal outcome.
- **Module & Domain:** M14 Administration & Workflows — Domain 6 | **Target Milestone:** M10
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Mutable Business` *(with Stage 4 post-terminal immutability trigger once `status IN ('completed','failed','cancelled','timed_out')`)* | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2I; Dictionary `workflow_runs`; Starter SQL `workflow_runs`; Batch 2 §4A #9 (**FF-B2-006**), **FF-B2-023**; Page `4.14.4`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_workflow_runs`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | **Backfilled Batch 2 `[8/10]`** — owning account boundary. |
| `run_number` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ (account_id, lower(run_number))` | Human-readable run reference (`WFR-2026-00912`). |
| `workflow_definition_id` | `UUID` | `NOT NULL` | — | `FK` → `workflow_definitions(id)` (T48 — Hybrid FK + trigger) | Published workflow definition executed (platform baseline or same-account). |
| `workflow_revision` | `INTEGER` | `NOT NULL` | — | `CHECK (workflow_revision >= 1)` | Immutable revision snapshot pinned at workflow start. |
| `site_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id)` → `sites` `[2B]` | Optional site context of the target business record. |
| `entity_type` | `VARCHAR(60)` | `NOT NULL` | — | — | Canonical target entity type (validated against `workflow_definitions.entity_type`). |
| `entity_id` | `UUID` | `NOT NULL` | — | — | Primary key of the target entity instance. |
| `current_state` | `VARCHAR(60)` | `NOT NULL` | — | — | Current state-machine node key. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'running'` | `CHECK` | `'running'`, `'waiting_approval'`, `'suspended'`, `'completed'`, `'failed'`, `'cancelled'`, `'timed_out'`. |
| `started_by_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, started_by_membership_id)` → `account_memberships` `[2A]` | Initiating membership (`NULL` for automated triggers). |
| `executing_account_id` | `UUID` | `NULL` | `NULL` | `FK` → `accounts(id)` `[2A]` | Cross-account partner triggering workflow when applicable. |
| `collaboration_grant_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, collaboration_grant_id)` → `collaboration_grants` `[2A]` | Active grant authorising cross-account trigger. |
| `started_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Workflow start timestamp. |
| `completed_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | `CHECK (completed_at IS NULL OR completed_at >= started_at)` | Terminal completion/cancellation timestamp. |
| `context_json` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | — | Runtime state variables and evaluated condition outputs (zero plaintext secrets). |
| `error_summary` | `TEXT` | `NULL` | `NULL` | — | Structured failure summary when `status = 'failed'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_workflow_runs (id)`. `Account-Safe Unique Key`: `uq_workflow_runs_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `workflow_definition_id` → `workflow_definitions(id)` (T48 — Hybrid FK); `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, started_by_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `executing_account_id` → `accounts(id)` `[2A]`; `(account_id, collaboration_grant_id)` → `collaboration_grants(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_workflow_runs_account_number` on `(account_id, lower(run_number)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `status`, `workflow_revision >= 1`, `completed_at >= started_at`, `(status NOT IN ('completed','failed','cancelled','timed_out') OR completed_at IS NOT NULL)`, `(collaboration_grant_id IS NULL OR executing_account_id IS NOT NULL)`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_workflow_runs_entity` on `(account_id, entity_type, entity_id, started_at DESC)`; `ix_workflow_runs_active` on `(account_id, status, started_at) WHERE status IN ('running','waiting_approval','suspended')`.
  - `Stage 4 Trigger Specs`: Hybrid tenant-match guard verifying `workflow_definitions.account_id IS NULL OR workflow_definitions.account_id = NEW.account_id` and `entity_type` match; polymorphic target existence check against Stage 4 registry; **post-terminal immutability trigger** freezing execution columns once terminal; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Parent of append-only `workflow_run_events` (T50) and optionally referenced by `approval_decisions` (T53). **Stage 3 RLS Scope Class:** `Account-Scoped (Account/Site Scope)`.

---

#### Table 50: `facilityflow.workflow_run_events`
- **Disposition & Source:** `Introduce New` *(Enterprise Workflow History — immutable state-transition ledger capturing every state change, action execution, escalation, and error inside `workflow_runs` [T49])*
- **Business Purpose:** Provides an append-only, ordered execution transcript for every workflow run so auditors and operators can reconstruct exact state transitions, timing, actors, and automated actions without relying on mutable `workflow_runs.context_json`.
- **Module & Domain:** M14 Administration & Workflows — Domain 6 | **Target Milestone:** M10
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Append-Only Ledger` *(strictly omits `updated_at`, `updated_by`, `archived_at`, `archived_by`, `version`; Stage 4 `BEFORE UPDATE OR DELETE` immutability trigger)* | **Optional Feature Gate:** `None`
- **Source References:** Enterprise Shared Governance — Approval and Workflow History; `workflow_runs` (T49); Stage 1 Append-Only Audit Architecture.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_workflow_run_events`) | Surrogate event key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]` | Owning account boundary. |
| `workflow_run_id` | `UUID` | `NOT NULL` | — | `FK (account_id, workflow_run_id)` → `workflow_runs` (T49); `UQ` | Parent workflow execution instance. |
| `sequence_no` | `INTEGER` | `NOT NULL` | — | `CHECK (sequence_no >= 1)`; `UQ (account_id, workflow_run_id, sequence_no)` | Monotonic event sequence within the workflow run. |
| `event_type` | `VARCHAR(30)` | `NOT NULL` | — | `CHECK` | `'started'`, `'state_entered'`, `'action_executed'`, `'approval_requested'`, `'approval_resolved'`, `'escalated'`, `'suspended'`, `'resumed'`, `'completed'`, `'failed'`, `'cancelled'`, `'timed_out'`. |
| `from_state` | `VARCHAR(60)` | `NULL` | `NULL` | — | Prior workflow state key (`NULL` on `'started'`). |
| `to_state` | `VARCHAR(60)` | `NULL` | `NULL` | — | Resulting workflow state key. |
| `actor_user_id` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Acting user identity (`NULL` for automated workflow worker). |
| `actor_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, actor_membership_id)` → `account_memberships` `[2A]` | Acting account membership when applicable. |
| `payload_json` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | — | Redacted transition metadata, rule evaluation result, or action output. |
| `error_code` | `VARCHAR(80)` | `NULL` | `NULL` | — | Structured failure code when `event_type = 'failed'`. |
| `occurred_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Event occurrence timestamp. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Immutable insertion timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Event writer identity. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_workflow_run_events (id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, workflow_run_id)` → `workflow_runs(account_id, id)` (T49); `actor_user_id` & `created_by` → `user_identities(id)` `[2A]`; `(account_id, actor_membership_id)` → `account_memberships(account_id, id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Unique Constraint`: `uq_workflow_run_events_seq` on `(account_id, workflow_run_id, sequence_no)`.
  - `CHECK Constraints`: `event_type`, `sequence_no >= 1`.
  - `Performance Indexes`: `ix_workflow_run_events_run_time` on `(account_id, workflow_run_id, occurred_at ASC)`.
  - `Stage 4 Trigger Specs`: **Mandatory `BEFORE UPDATE OR DELETE` immutability trigger** raising `ERRCODE = '42501'`.
- **Relationships & Audit Notes:** Strict append-only child of `workflow_runs` (T49). **Stage 3 RLS Scope Class:** `Account-Scoped (Insert-Only + Account Read-Only)`.

---

#### Table 51: `facilityflow.approval_policies`
- **Disposition & Source:** `Modify` (`approval_policies` — satisfies Package 2C forward FKs `reservations.approval_policy_id` [T34] & `service_catalogue_items.approval_policy_id` [T4]; replaces unnormalized starter `approval_steps JSONB` blob with relational `approval_steps` [T52]; upgrades threshold amounts to ISO 4217 `currency_code` + `NUMERIC(20,6)` with zero `'USD'` default; separates `policy_revision` from optimistic `version`; adds soft-archive)
- **Business Purpose:** Governs account-scoped multi-tier approval matrices, monetary and risk thresholds, delegation boundaries, and Segregation of Duties (SoD) rules across reservations, service catalogue items, purchase requisitions, purchase orders, change requests, permits, and invoices.
- **Module & Domain:** M14 Administration & Approvals — Domain 6 | **Target Milestone:** M10 *(referenced from M2–M7)*
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2I; Dictionary `approval_policies`; Starter SQL `approval_policies`; Package 2C `service_catalogue_items.approval_policy_id` (T4 `[2C]`) & `reservations.approval_policy_id` (T34 `[2C]`); Package 2D `purchase_requisitions.approval_policy_id` (T13); Page `4.14.4`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_approval_policies`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning account boundary. |
| `policy_code` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ (account_id, lower(policy_code), policy_revision)` | Human-readable policy key (e.g., `APOL-PO-CAPEX`). |
| `name` | `VARCHAR(180)` | `NOT NULL` | — | — | Policy title. |
| `entity_type` | `VARCHAR(80)` | `NOT NULL` | — | — | Governed entity type (`purchase_requisitions`, `purchase_orders`, `reservations`, `service_requests`, `project_change_requests`, `permits_to_work`). |
| `scope_rule` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | — | Declarative applicability predicates (site, cost centre, asset criticality, permit risk level). |
| `currency_code` | `CHAR(3)` | `NULL` | `NULL` | `CHECK (currency_code IS NULL OR currency_code ~ '^[A-Z]{3}$')` | ISO 4217 currency for monetary threshold columns (`NULL` for non-monetary policies; zero `'USD'` default). |
| `min_threshold_amount` | `NUMERIC(20,6)` | `NULL` | `NULL` | `CHECK (min_threshold_amount IS NULL OR min_threshold_amount >= 0)` | Optional lower monetary band threshold (inclusive). |
| `max_threshold_amount` | `NUMERIC(20,6)` | `NULL` | `NULL` | `CHECK (max_threshold_amount IS NULL OR max_threshold_amount >= 0)` | Optional upper monetary band threshold (inclusive). |
| `thresholds_json` | `JSONB` | `NULL` | `NULL` | — | Optional supplementary non-monetary or multi-tier threshold rules. |
| `delegation_rule` | `JSONB` | `NULL` | `NULL` | — | Out-of-office delegation constraints, max delegation depth, and excluded roles. |
| `segregation_rule` | `JSONB` | `NOT NULL` | `'{"block_self_approval": true}'::jsonb` | — | Enforced Segregation of Duties (SoD) policy parameters. |
| `effective_from` | `DATE` | `NOT NULL` | — | — | Policy effective start date. |
| `effective_to` | `DATE` | `NULL` | `NULL` | `CHECK (effective_to IS NULL OR effective_to >= effective_from)` | Optional policy sunset date. |
| `policy_revision` | `INTEGER` | `NOT NULL` | `1` | `CHECK (policy_revision >= 1)` | Business revision number (renamed from starter `revision` to avoid ambiguity). |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK` | `'draft'`, `'active'`, `'superseded'`, `'retired'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_approval_policies (id)`. `Account-Safe Unique Key`: `uq_approval_policies_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_approval_policies_account_code_rev` on `(account_id, lower(policy_code), policy_revision) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `currency_code` ISO 4217 regex, `((min_threshold_amount IS NULL AND max_threshold_amount IS NULL) OR currency_code IS NOT NULL)`, `(min_threshold_amount IS NULL OR max_threshold_amount IS NULL OR max_threshold_amount >= min_threshold_amount)`, `effective_to >= effective_from`, `policy_revision >= 1`, `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_approval_policies_entity_active` on `(account_id, entity_type, status, effective_from) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Emit `audit_logs` on any threshold or SoD rule update; prevent editing `active` policy bands referenced by in-flight approvals (require new `policy_revision`); `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Satisfies **2 Package 2C forward FKs** (`service_catalogue_items.approval_policy_id` T4 `[2C]` and `reservations.approval_policy_id` T34 `[2C]`), plus Package 2D `purchase_requisitions.approval_policy_id` (T13), `approval_steps` (T52), and `approval_decisions` (T53). **Stage 3 RLS Scope Class:** `Account-Scoped (Account Admin Write / Operational Read)`.

---

#### Table 52: `facilityflow.approval_steps`
- **Disposition & Source:** `Modify` (`approval_steps` — satisfies Package 2C forward FK `service_request_approvals.approval_step_id` [T7]; resolves starter design conflation by restricting `approval_steps` strictly to configured approval step *templates* bound to `approval_policies` [T51] & optional `workflow_definitions` [T48], moving immutable runtime decisions into `approval_decisions` [T53]; upgrades `approver_user_id` → `approver_membership_id` `[2A]`; adds soft-archive)
- **Business Purpose:** Defines ordered approval step templates within an approval policy (required role, named membership, or team, approval quorum, SLA window, and delegation eligibility) without mutating template definitions when runtime approval decisions occur.
- **Module & Domain:** M14 Administration & Approvals — Domain 6 | **Target Milestone:** M10 *(referenced from M2)*
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2I; Dictionary `approval_steps`; Starter SQL `approval_steps`; Package 2C `service_request_approvals.approval_step_id` (T7 `[2C]`); Page `4.14.4`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_approval_steps`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning account boundary. |
| `approval_policy_id` | `UUID` | `NOT NULL` | — | `FK (account_id, approval_policy_id)` → `approval_policies` (T51) | Parent approval policy. |
| `workflow_definition_id` | `UUID` | `NULL` | `NULL` | `FK` → `workflow_definitions(id)` (T48 — Hybrid FK + trigger) | Optional bound workflow definition (platform baseline or same-account). |
| `step_code` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ (account_id, approval_policy_id, lower(step_code))` | Stable step identifier (e.g., `STEP-01-FM-MGR`, `STEP-02-FIN-DIR`). |
| `name` | `VARCHAR(160)` | `NOT NULL` | — | — | Human-readable step label. |
| `sequence_no` | `INTEGER` | `NOT NULL` | — | `CHECK (sequence_no >= 1)`; Partial `UQ` | Step execution order within `approval_policy_id`. |
| `approver_role_id` | `UUID` | `NULL` | `NULL` | `FK` → `roles(id)` `[2A]` *(Hybrid FK + trigger)* | Optional RBAC role eligible to approve this step (platform or same-account role). |
| `approver_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, approver_membership_id)` → `account_memberships` `[2A]` | Optional named approving membership (replaces starter `approver_user_id`). |
| `approver_team_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, approver_team_id)` → `teams` `[2A]` | Optional approving governance/finance team. |
| `approval_scope` | `JSONB` | `NULL` | `NULL` | — | Optional step-level applicability filters (site/cost-centre/threshold override). |
| `quorum_count` | `INTEGER` | `NOT NULL` | `1` | `CHECK (quorum_count >= 1)` | Number of distinct approvals required to satisfy this step. |
| `sla_hours` | `INTEGER` | `NULL` | `NULL` | `CHECK (sla_hours IS NULL OR sla_hours > 0)` | Escalation SLA target in hours. |
| `allow_delegation` | `BOOLEAN` | `NOT NULL` | `true` | — | Whether approvers may delegate this step under parent policy rules. |
| `status` | `VARCHAR(20)` | `NOT NULL` | `'active'` | `CHECK` | `'active'`, `'inactive'`, `'retired'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_approval_steps (id)`. `Account-Safe Unique Key`: `uq_approval_steps_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, approval_policy_id)` → `approval_policies(account_id, id)` (T51); `workflow_definition_id` → `workflow_definitions(id)` (T48 — Hybrid FK); `approver_role_id` → `roles(id)` `[2A]` (Hybrid FK); `(account_id, approver_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `(account_id, approver_team_id)` → `teams(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Indexes`: `ux_approval_steps_policy_code` on `(account_id, approval_policy_id, lower(step_code)) WHERE archived_at IS NULL`; `ux_approval_steps_policy_seq` on `(account_id, approval_policy_id, sequence_no) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `(approver_role_id IS NOT NULL OR approver_membership_id IS NOT NULL OR approver_team_id IS NOT NULL)` (at least one approver target configured), `sequence_no >= 1`, `quorum_count >= 1`, `sla_hours > 0`, `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_approval_steps_policy_order` on `(account_id, approval_policy_id, sequence_no) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Hybrid tenant-match guards on `workflow_definition_id` and `approver_role_id`; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Satisfies Package 2C forward FK `service_request_approvals.approval_step_id` (T7 `[2C]`) and is referenced by immutable `approval_decisions` (T53). **Stage 3 RLS Scope Class:** `Account-Scoped (Account Admin Write / Operational Read)`.

---

#### Table 53: `facilityflow.approval_decisions`
- **Disposition & Source:** `Introduce New` *(Enterprise Approval History — cleanly separates immutable runtime approval/rejection/delegation decisions previously conflated inside starter `approval_steps` [`workflow_run_id`, `decision`, `decision_at`, `decision_comment`, `delegated_from_user_id`, `due_at`])*
- **Business Purpose:** Tamper-evident append-only ledger recording every approval, rejection, return, escalation, and delegation decision across all governed FacilityFlow records, with database-enforced requester/approver Segregation of Duties (SoD).
- **Module & Domain:** M14 Administration & Approvals — Domain 6 | **Target Milestone:** M10
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Append-Only Ledger` *(strictly omits `updated_at`, `updated_by`, `archived_at`, `archived_by`, `version`; Stage 4 `BEFORE UPDATE OR DELETE` immutability trigger)* | **Optional Feature Gate:** `None`
- **Source References:** Starter SQL `approval_steps` (runtime decision columns normalized out); Enterprise Shared Governance — Approval and Workflow History; Stage 1 SoD Rules.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_approval_decisions`) | Surrogate decision ID. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]` | Owning account boundary. |
| `approval_policy_id` | `UUID` | `NOT NULL` | — | `FK (account_id, approval_policy_id)` → `approval_policies` (T51) | Governing approval policy at decision time. |
| `approval_step_id` | `UUID` | `NOT NULL` | — | `FK (account_id, approval_step_id)` → `approval_steps` (T52) | Step template being decided (verified same policy via Stage 4 trigger). |
| `workflow_run_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, workflow_run_id)` → `workflow_runs` (T49) | Optional orchestrating workflow execution. |
| `entity_type` | `VARCHAR(60)` | `NOT NULL` | — | — | Canonical governed target entity key. |
| `entity_id` | `UUID` | `NOT NULL` | — | — | Primary key of the record being approved/rejected. |
| `site_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id)` → `sites` `[2B]` | Optional site context for site-scoped approval queues. |
| `requester_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, requester_membership_id)` → `account_memberships` `[2A]` | Submitting requester membership (for SoD check). |
| `approver_membership_id` | `UUID` | `NOT NULL` | — | `FK (account_id, approver_membership_id)` → `account_memberships` `[2A]` | Executing approver membership. |
| `delegated_from_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, delegated_from_membership_id)` → `account_memberships` `[2A]` | Original approver when acting under authorised delegation (replaces starter `delegated_from_user_id`). |
| `decision` | `VARCHAR(24)` | `NOT NULL` | — | `CHECK` | `'approved'`, `'rejected'`, `'returned_for_revision'`, `'delegated'`, `'escalated'`, `'abstained'`, `'expired'`. |
| `decision_comment` | `TEXT` | `NULL` | `NULL` | — | Rationale, conditions, or rejection explanation (mandatory on `'rejected'` / `'returned_for_revision'`). |
| `due_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Step SLA deadline timestamp. |
| `decided_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Immutable decision timestamp. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Ledger insertion timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Recording actor identity. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_approval_decisions (id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, approval_policy_id)` → `approval_policies(account_id, id)` (T51); `(account_id, approval_step_id)` → `approval_steps(account_id, id)` (T52); `(account_id, workflow_run_id)` → `workflow_runs(account_id, id)` (T49); `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, requester_membership_id)`, `(account_id, approver_membership_id)`, `(account_id, delegated_from_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `created_by` → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `CHECK Constraints`: `decision`, `(requester_membership_id IS NULL OR approver_membership_id <> requester_membership_id)` (Segregation of Duties), `(delegated_from_membership_id IS NULL OR delegated_from_membership_id <> approver_membership_id)`, `(decision NOT IN ('rejected','returned_for_revision') OR decision_comment IS NOT NULL)`.
  - `Performance Indexes`: `ix_approval_decisions_entity` on `(account_id, entity_type, entity_id, decided_at DESC)`; `ix_approval_decisions_approver` on `(account_id, approver_membership_id, decided_at DESC)`.
  - `Stage 4 Trigger Specs`: **Mandatory `BEFORE UPDATE OR DELETE` immutability trigger** raising `ERRCODE = '42501'`; verify `approval_steps.approval_policy_id = NEW.approval_policy_id`; verify `approver_membership_id` satisfies role/team/delegation authority on `approval_steps`; mirror entry into `audit_logs` (T45).
- **Relationships & Audit Notes:** Complements Package 2C `service_request_approvals` (service-desk operational workflow) with a unified enterprise-wide immutable approval decision ledger for procurement, capital works, permits, and governance workflows. **Stage 3 RLS Scope Class:** `Account-Scoped (Insert-Only via Authorised Approver + Account Read-Only)`.

---

#### Table 54: `facilityflow.integration_endpoints`
- **Disposition & Source:** `Modify` (`integration_endpoints` — enforces zero plaintext credential storage via `auth_reference` secret-vault pointer only; adds `connector_type`, `owner_membership_id` `[2A]`, scoped unique `(account_id, lower(system_key))`, HTTPS URL hygiene check, and soft-archive)
- **Business Purpose:** Master registry of external ERP, BMS/IoT, HRIS/SSO, GIS/CAD, procurement, and webhook integration endpoints configured per account, storing connector metadata, OAuth/API vault references, event subscriptions, and secret rotation telemetry.
- **Module & Domain:** M14 Administration & Integrations — Domain 6 | **Target Milestone:** M10
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2I; Dictionary `integration_endpoints`; Starter SQL `integration_endpoints`; Field Catalogue (5 fields); Page `4.14.5`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_integration_endpoints`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning account boundary. |
| `system_key` | `VARCHAR(80)` | `NOT NULL` | — | Partial `UQ (account_id, lower(system_key))` | Unique external system key within account (e.g., `sap_s4_finance`, `siemens_desigo_bms`). |
| `display_name` | `VARCHAR(160)` | `NOT NULL` | — | — | Human-readable integration display name. |
| `connector_type` | `VARCHAR(32)` | `NOT NULL` | `'custom_api'` | `CHECK` | `'erp_finance'`, `'bms_iot'`, `'hris_sso'`, `'gis_cad'`, `'ticketing'`, `'procurement'`, `'webhook'`, `'custom_api'`. |
| `base_url` | `VARCHAR(500)` | `NULL` | `NULL` | `CHECK (base_url IS NULL OR base_url ~* '^https://')` | External API base URL (HTTPS enforced). |
| `auth_reference` | `VARCHAR(200)` | `NULL` | `NULL` | — | Secret-manager / KMS vault pointer ONLY — **plaintext secrets, API keys, passwords, and OAuth tokens are strictly prohibited**. |
| `direction` | `VARCHAR(20)` | `NOT NULL` | — | `CHECK` | `'inbound'`, `'outbound'`, `'bidirectional'`. |
| `mapping_version` | `VARCHAR(40)` | `NULL` | `NULL` | — | Semantic version of payload transformation schema. |
| `client_id` | `VARCHAR(120)` | `NULL` | `NULL` | — | Non-secret OAuth/API client identifier. |
| `scopes` | `TEXT[]` | `NOT NULL` | `'{}'::text[]` | — | Authorised OAuth/API permission scopes. |
| `secret_rotated_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Timestamp of most recent credential rotation in external vault. |
| `webhook_url` | `TEXT` | `NULL` | `NULL` | `CHECK (webhook_url IS NULL OR webhook_url ~* '^https://')` | Outbound webhook delivery endpoint (HTTPS enforced). |
| `subscription_events` | `TEXT[]` | `NOT NULL` | `'{}'::text[]` | — | Subscribed domain event keys (e.g., `work_order.completed`, `invoice.approved`). |
| `owner_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, owner_membership_id)` → `account_memberships` `[2A]` | Accountable integration administrator. |
| `status` | `VARCHAR(20)` | `NOT NULL` | `'draft'` | `CHECK` | `'draft'`, `'active'`, `'paused'`, `'error'`, `'retired'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_integration_endpoints (id)`. `Account-Safe Unique Key`: `uq_integration_endpoints_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, owner_membership_id)` → `account_memberships(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_integration_endpoints_account_key` on `(account_id, lower(system_key)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `connector_type`, `direction`, `status`, HTTPS regex checks on `base_url` and `webhook_url`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_integration_endpoints_status` on `(account_id, status, connector_type) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Emit `audit_logs` on `auth_reference`, `webhook_url`, `scopes`, or `status` changes; block archiving while queued/running `integration_runs` exist; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Parent of `integration_runs` `[T55]`. Enforces FacilityFlow's zero-secret-in-database security invariant. **Stage 3 RLS Scope Class:** `Account-Scoped (Integration Admin Restricted)`.

---

#### Table 55: `facilityflow.integration_runs`
- **Disposition & Source:** `Modify` (`integration_runs` — **fixes CRITICAL Batch 2 defect FF-B2-003** by dropping global `ux_integration_runs_idempotency_key` and enforcing account+endpoint-scoped partial unique `(account_id, endpoint_id, idempotency_key) WHERE idempotency_key IS NOT NULL`; backfills **Batch 2 missing `account_id` `[9/10]`** [**FF-B2-006**] + audit/version/soft-archive [**FF-B2-023**]; satisfies preserved Table 40 reference `energy_interval_readings.integration_run_id` `[T55]`)
- **Business Purpose:** Operational execution, retry, idempotency, and dead-letter tracking ledger for every inbound and outbound integration event processed across configured `integration_endpoints` (T54), providing lineage for BMS/IoT meter ingestion (`energy_interval_readings` T40) and ERP/webhook synchronisation.
- **Module & Domain:** M14 Administration & Integrations — Domain 6 | **Target Milestone:** M10 *(referenced by M8 Energy ingestion)*
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Mutable Business` *(with Stage 4 post-terminal immutability trigger once `status IN ('succeeded','partial_success','dead_lettered','cancelled')`)* | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2I; Dictionary `integration_runs`; Starter SQL `integration_runs`; **Batch 2 CRITICAL FF-B2-003** (§1 & §3), §4A #10 (**FF-B2-006**), **FF-B2-023**; Preserved Package 2D Table 40 `[T55]`; Page `4.14.5`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_integration_runs`) | Surrogate run ID. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | **Backfilled Batch 2 `[9/10]`** — owning account boundary. |
| `endpoint_id` | `UUID` | `NOT NULL` | — | `FK (account_id, endpoint_id)` → `integration_endpoints` (T54) | Parent configured integration endpoint. |
| `event_key` | `VARCHAR(120)` | `NOT NULL` | — | — | Event or sync job key (e.g., `meter.interval.batch`, `po.export.erp`). |
| `external_id` | `VARCHAR(160)` | `NULL` | `NULL` | — | External system message, batch, or transaction identifier. |
| `idempotency_key` | `VARCHAR(180)` | `NULL` | `NULL` | Partial `UQ (account_id, endpoint_id, idempotency_key)` | Deduplication key — **strictly scoped by `(account_id, endpoint_id)`** to eliminate cross-tenant DoS / information-leak collision (**FF-B2-003**). |
| `correlation_id` | `UUID` | `NULL` | `NULL` | — | Distributed trace ID correlating with `audit_logs` (T45). |
| `direction` | `VARCHAR(20)` | `NOT NULL` | — | `CHECK` | `'inbound'`, `'outbound'`. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'queued'` | `CHECK` | `'queued'`, `'running'`, `'succeeded'`, `'partial_success'`, `'failed'`, `'dead_lettered'`, `'cancelled'`. |
| `attempt_count` | `INTEGER` | `NOT NULL` | `1` | `CHECK (attempt_count >= 1)` | Number of delivery/processing attempts executed. |
| `http_status_code` | `SMALLINT` | `NULL` | `NULL` | `CHECK (http_status_code IS NULL OR http_status_code BETWEEN 100 AND 599)` | External HTTP response status code when applicable. |
| `error_code` | `VARCHAR(80)` | `NULL` | `NULL` | — | Structured failure or timeout code. |
| `redacted_payload` | `JSONB` | `NULL` | `NULL` | — | Sanitised diagnostic payload excerpt (credentials, auth headers, and sensitive PII stripped prior to persistence). |
| `started_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Execution start timestamp. |
| `finished_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | `CHECK (finished_at IS NULL OR started_at IS NULL OR finished_at >= started_at)` | Completion or failure timestamp. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_integration_runs (id)`. `Account-Safe Unique Key`: `uq_integration_runs_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, endpoint_id)` → `integration_endpoints(account_id, id)` (T54); audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index (FF-B2-003 Closure)`: `ux_integration_runs_account_endpoint_idempotency` on `(account_id, endpoint_id, idempotency_key) WHERE idempotency_key IS NOT NULL`. *(Replaces and retires the defective starter global unique index `ux_integration_runs_idempotency_key` on `(idempotency_key)`.)*
  - `CHECK Constraints`: `direction`, `status`, `attempt_count >= 1`, `http_status_code BETWEEN 100 AND 599`, `finished_at >= started_at`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_integration_runs_endpoint_time` on `(account_id, endpoint_id, created_at DESC)`; `ix_integration_runs_retry_queue` on `(account_id, status, started_at) WHERE status IN ('queued','failed')`; `ix_integration_runs_correlation` on `(account_id, correlation_id) WHERE correlation_id IS NOT NULL`.
  - `Stage 4 Trigger Specs`: **Post-terminal immutability trigger** freezing payload, counts, timestamps, and error metadata once `status IN ('succeeded','partial_success','dead_lettered','cancelled')`; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** **Exact `[T55]` target** referenced by preserved Table 40 (`energy_interval_readings.integration_run_id`). Closes **CRITICAL FF-B2-003** cross-tenant idempotency collision vulnerability. **Stage 3 RLS Scope Class:** `Account-Scoped (Integration Admin / System Worker)`.

---

#### Table 56: `facilityflow.custom_field_definitions`
- **Disposition & Source:** `Modify` (`custom_field_definitions` — enforces account+entity scoped unique `(account_id, entity_type, lower(field_key))`, strict `data_type`/`control_type`/`sensitivity_class` `CHECK` constraints, `field_revision` separation from optimistic `version`, `effective_to >= effective_from`, and soft-archive)
- **Business Purpose:** Enables tenants to declare governed, typed custom metadata fields on supported FacilityFlow entities (sites, spaces, assets, work orders, projects, vendors, inspections) with validation schemas, visibility rules, PII/sensitivity classification, and reporting eligibility.
- **Module & Domain:** M14 Administration & Extensibility — Domain 6 | **Target Milestone:** M10
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2I; Dictionary `custom_field_definitions`; Starter SQL `custom_field_definitions`; Page `4.14.6`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_custom_field_definitions`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning account boundary. |
| `entity_type` | `VARCHAR(80)` | `NOT NULL` | — | Partial `UQ` | Canonical target entity key (`sites`, `assets`, `work_orders`, `projects`, `vendor_profiles`, etc.). |
| `field_key` | `VARCHAR(80)` | `NOT NULL` | — | Partial `UQ (account_id, entity_type, lower(field_key))` | Stable snake_case API/column key (`^[a-z][a-z0-9_]{1,79}$`). |
| `label` | `VARCHAR(160)` | `NOT NULL` | — | — | UI display label. |
| `data_type` | `VARCHAR(30)` | `NOT NULL` | — | `CHECK` | `'text'`, `'number'`, `'date'`, `'boolean'`, `'single_select'`, `'multi_select'`, `'json'`. |
| `control_type` | `VARCHAR(30)` | `NOT NULL` | — | `CHECK` | `'text_input'`, `'textarea'`, `'numeric_input'`, `'date_picker'`, `'toggle'`, `'dropdown'`, `'multi_select'`, `'json_editor'`. |
| `options_schema` | `JSONB` | `NULL` | `NULL` | — | Allowed enum options for `single_select` / `multi_select` fields. |
| `validation_schema` | `JSONB` | `NULL` | `NULL` | — | Min/max bounds, regex pattern, precision, or JSON Schema rules. |
| `requiredness_rule` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | — | Conditional or unconditional mandatory field expression. |
| `visibility_rule` | `JSONB` | `NULL` | `NULL` | — | Role/status conditional visibility rules. |
| `sensitivity_class` | `VARCHAR(30)` | `NOT NULL` | `'internal'` | `CHECK` | `'public'`, `'internal'`, `'confidential'`, `'pii'`, `'restricted'`. |
| `searchable_flag` | `BOOLEAN` | `NOT NULL` | `false` | — | Whether field values are indexed for search. |
| `reportable_flag` | `BOOLEAN` | `NOT NULL` | `true` | — | Whether field is exposed to M13 reporting datasets. |
| `effective_from` | `DATE` | `NOT NULL` | — | — | Field active start date. |
| `effective_to` | `DATE` | `NULL` | `NULL` | `CHECK (effective_to IS NULL OR effective_to >= effective_from)` | Optional deprecation end date. |
| `field_revision` | `INTEGER` | `NOT NULL` | `1` | `CHECK (field_revision >= 1)` | Definition revision (renamed from starter `revision`). |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK` | `'draft'`, `'active'`, `'deprecated'`, `'retired'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_custom_field_definitions (id)`. `Account-Safe Unique Key`: `uq_custom_field_definitions_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_custom_field_definitions_key` on `(account_id, entity_type, lower(field_key)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `field_key ~ '^[a-z][a-z0-9_]{1,79}$'`, `data_type`, `control_type`, `sensitivity_class`, `effective_to >= effective_from`, `field_revision >= 1`, `status`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_custom_field_definitions_entity` on `(account_id, entity_type, status) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Block `data_type` mutation once `custom_field_values` rows exist for the definition; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Parent of `custom_field_values` (T57). **Stage 3 RLS Scope Class:** `Account-Scoped (Account Admin Write / Operational Read)`.

---

#### Table 57: `facilityflow.custom_field_values`
- **Disposition & Source:** `Modify` (`custom_field_values` — enforces composite FK `(account_id, custom_field_definition_id)`, unique active `(account_id, custom_field_definition_id, entity_type, entity_id)`, typed-column population `CHECK`, upgrades `recorded_by` → `recorded_by_user_id` `[2A]`, and adds soft-archive)
- **Business Purpose:** Persists strongly typed tenant-defined custom field values bound to individual FacilityFlow entity records, supporting effective dating and sensitivity-governed reporting.
- **Module & Domain:** M14 Administration & Extensibility — Domain 6 | **Target Milestone:** M10
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Mutable Business` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2I; Dictionary `custom_field_values`; Starter SQL `custom_field_values`; Page `4.14.6`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_custom_field_values`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning account boundary. |
| `custom_field_definition_id` | `UUID` | `NOT NULL` | — | `FK (account_id, custom_field_definition_id)` → `custom_field_definitions` (T56) | Governing field definition. |
| `entity_type` | `VARCHAR(80)` | `NOT NULL` | — | Partial `UQ` | Canonical target entity type (must match `custom_field_definitions.entity_type`). |
| `entity_id` | `UUID` | `NOT NULL` | — | Partial `UQ` | Target record primary key. |
| `value_text` | `TEXT` | `NULL` | `NULL` | — | Value storage for `text` and `single_select` fields. |
| `value_number` | `NUMERIC(24,8)` | `NULL` | `NULL` | — | High-precision numeric storage for `number` fields. |
| `value_date` | `DATE` | `NULL` | `NULL` | — | Date storage for `date` fields. |
| `value_boolean` | `BOOLEAN` | `NULL` | `NULL` | — | Boolean storage for `boolean` fields. |
| `value_json` | `JSONB` | `NULL` | `NULL` | — | Structured storage for `multi_select` and `json` fields. |
| `effective_from` | `DATE` | `NULL` | `NULL` | — | Optional effective start date for time-bounded custom attributes. |
| `effective_to` | `DATE` | `NULL` | `NULL` | `CHECK (effective_to IS NULL OR effective_from IS NULL OR effective_to >= effective_from)` | Optional effective end date. |
| `recorded_by_user_id` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | User identity recording the value (replaces starter `recorded_by`). |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_custom_field_values (id)`. `Account-Safe Unique Key`: `uq_custom_field_values_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, custom_field_definition_id)` → `custom_field_definitions(account_id, id)` (T56); `recorded_by_user_id` & audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_custom_field_values_active` on `(account_id, custom_field_definition_id, entity_type, entity_id) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `(value_text IS NOT NULL OR value_number IS NOT NULL OR value_date IS NOT NULL OR value_boolean IS NOT NULL OR value_json IS NOT NULL)` (at least one typed value present), `effective_to >= effective_from`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_custom_field_values_entity` on `(account_id, entity_type, entity_id) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Validate `entity_type = custom_field_definitions.entity_type`; enforce exact typed-column alignment with parent `data_type`; validate polymorphic `(entity_type, entity_id)` existence in Stage 4 entity registry; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Child of `custom_field_definitions` (T56). **Stage 3 RLS Scope Class:** `Account-Scoped (Sensitivity-Aware Account Scope)`.

---

#### Table 58: `facilityflow.data_import_jobs`
- **Disposition & Source:** `Modify` (`data_import_jobs` — satisfies preserved Table 40 reference `energy_interval_readings.data_import_job_id` `[T58]`; binds `source_file_document_id` & optional `error_report_document_id` → `documents` `[T60]`; upgrades `started_by` → `started_by_membership_id` `[2A]`; adds optional `site_id` `[2B]`, non-negative row reconciliation checks, post-terminal immutability trigger, and soft-archive)
- **Business Purpose:** Orchestrates and audits controlled bulk data migrations and recurring file imports (assets, spaces, inventory, utility interval readings, compliance registers), capturing source files, mapping schemas, row acceptance/rejection reconciliation, and downloadable validation error reports.
- **Module & Domain:** M14 Administration & Data Governance — Domain 6 | **Target Milestone:** M2 / M10 *(referenced by M8 Energy ingestion)*
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Mutable Business` *(with Stage 4 post-terminal immutability trigger once `status IN ('completed','completed_with_errors','failed','rolled_back','cancelled')`)* | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2I; Dictionary `data_import_jobs`; Starter SQL `data_import_jobs`; Field Catalogue (2 fields); Preserved Package 2D Table 40 `[T58]`; Enterprise Governance — Import/Export History; Page `4.14.6`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_data_import_jobs`) | Surrogate job ID. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning account boundary. |
| `job_number` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ (account_id, lower(job_number))` | Human-readable import batch reference (`IMP-2026-00105`). |
| `source_system` | `VARCHAR(80)` | `NOT NULL` | — | — | Originating legacy CAFM/ERP/spreadsheet source name. |
| `entity_type` | `VARCHAR(80)` | `NOT NULL` | — | — | Target FacilityFlow entity type (`assets`, `locations`, `energy_interval_readings`, `inventory_items`, etc.). |
| `site_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id)` → `sites` `[2B]` | Optional site target boundary for site-scoped imports. |
| `mapping_definition` | `JSONB` | `NOT NULL` | `'{}'::jsonb` | — | Column mapping, transformation rules, and upsert/deduplication configuration. |
| `source_file_document_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, source_file_document_id)` → `documents` `[T60]` | Uploaded CSV/XLSX/JSON source file preserved in controlled document store. |
| `error_report_document_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, error_report_document_id)` → `documents` `[T60]` | Generated rejected-rows error report stored in `documents` `[T60]`. |
| `started_by_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, started_by_membership_id)` → `account_memberships` `[2A]` | Initiating operator membership (replaces starter `started_by`). |
| `started_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Job processing start timestamp. |
| `completed_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | `CHECK (completed_at IS NULL OR started_at IS NULL OR completed_at >= started_at)` | Job terminal timestamp. |
| `row_count` | `BIGINT` | `NULL` | `NULL` | `CHECK (row_count IS NULL OR row_count >= 0)` | Total source rows parsed. |
| `accepted_count` | `BIGINT` | `NULL` | `NULL` | `CHECK (accepted_count IS NULL OR accepted_count >= 0)` | Successfully committed rows. |
| `rejected_count` | `BIGINT` | `NULL` | `NULL` | `CHECK (rejected_count IS NULL OR rejected_count >= 0)` | Rejected validation-error rows. |
| `validation_report` | `JSONB` | `NULL` | `NULL` | — | Structured summary of schema/reference validation errors. |
| `reconciliation_report` | `JSONB` | `NULL` | `NULL` | — | Post-commit totals, insert/update counts, and checksum reconciliation. |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'queued'` | `CHECK` | `'queued'`, `'validating'`, `'running'`, `'completed'`, `'completed_with_errors'`, `'failed'`, `'rolled_back'`, `'cancelled'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_data_import_jobs (id)`. `Account-Safe Unique Key`: `uq_data_import_jobs_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, source_file_document_id)` & `(account_id, error_report_document_id)` → `documents(account_id, id)` `[T60]`; `(account_id, started_by_membership_id)` → `account_memberships(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_data_import_jobs_account_number` on `(account_id, lower(job_number)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `status`, `completed_at >= started_at`, non-negative counts, `(row_count IS NULL OR accepted_count IS NULL OR rejected_count IS NULL OR (accepted_count + rejected_count) <= row_count)`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_data_import_jobs_entity_status` on `(account_id, entity_type, status, created_at DESC)`.
  - `Stage 4 Trigger Specs`: **Post-terminal immutability trigger** freezing mapping, file links, and reconciliation counts once terminal; emit `audit_logs` on import completion or rollback; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** **Exact `[T58]` target** referenced by preserved Table 40 (`energy_interval_readings.data_import_job_id`). Acyclic one-way link to `documents` `[T60]`. Pairs with `report_export_runs` (T44) to provide complete enterprise import/export lineage. **Stage 3 RLS Scope Class:** `Account-Scoped (Account Admin / Data Steward)`.

---

#### Table 59: `facilityflow.knowledge_articles`
- **Disposition & Source:** `Modify` (`knowledge_articles` — promotes to `Hybrid` scope variant for platform baseline SOP/help library + account-custom knowledge bases; maps `category` → `category_code` referencing `enterprise_module_lookups`; upgrades `owner_user_id` → `owner_membership_id` `[2A]`; adds `summary`, optional `site_id` `[2B]`, `review_due_on`, and soft-archive)
- **Business Purpose:** Controlled knowledge base of operational SOPs, workplace self-service help articles, vendor onboarding guides, and troubleshooting playbooks published to internal staff, employee portals, or vendor portals.
- **Module & Domain:** M14 Administration & M09 Workplace Self-Service — Domain 6 | **Target Milestone:** M6 / M10
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `Hybrid (Platform-Template / Account-Scoped)`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2I; Dictionary `knowledge_articles`; Starter SQL `knowledge_articles`; Pages `4.9.3`, `4.14.7`.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_knowledge_articles`) | Surrogate key. |
| `account_id` | `UUID` | `NULL` | `NULL` | `FK` → `accounts(id)` `[2A]`; Split Partial `UQ` | `NULL` = platform help/SOP library; `NOT NULL` = account-custom article. |
| `article_code` | `VARCHAR(60)` | `NOT NULL` | — | Split Partial `UQ` | Stable article reference (`KB-HVAC-004`). |
| `title` | `VARCHAR(200)` | `NOT NULL` | — | — | Article headline. |
| `category_code` | `VARCHAR(60)` | `NOT NULL` | — | Lookup (`enterprise_module_lookups`: `'knowledge_category'`) | Configurable knowledge category (replaces starter free-text `category`). |
| `audience` | `VARCHAR(30)` | `NOT NULL` | `'internal'` | `CHECK` | `'internal'`, `'employee_portal'`, `'vendor_portal'`, `'public_help'`. |
| `summary` | `VARCHAR(400)` | `NULL` | `NULL` | — | Short search-result preview excerpt. |
| `body` | `TEXT` | `NOT NULL` | — | — | Structured Markdown/safe-rich-text article body (sanitised on render). |
| `site_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id)` → `sites` `[2B]` | Optional site-specific SOP scope (`NULL` when `account_id IS NULL` or account-wide). |
| `owner_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, owner_membership_id)` → `account_memberships` `[2A]` | Content owner (`NULL` when `account_id IS NULL`; replaces starter `owner_user_id`). |
| `review_due_on` | `DATE` | `NULL` | `NULL` | — | Scheduled periodic content review date (renamed from starter `review_due`). |
| `published_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | First/latest publication timestamp. |
| `status` | `VARCHAR(20)` | `NOT NULL` | `'draft'` | `CHECK` | `'draft'`, `'in_review'`, `'published'`, `'archived'`, `'retired'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_knowledge_articles (id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, owner_membership_id)` → `account_memberships(account_id, id)` `[2A]`; audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Split Partial Unique Indexes`:
    - `ux_knowledge_articles_platform_code` on `(lower(article_code)) WHERE account_id IS NULL AND archived_at IS NULL`.
    - `ux_knowledge_articles_account_code` on `(account_id, lower(article_code)) WHERE account_id IS NOT NULL AND archived_at IS NULL`.
  - `CHECK Constraints`: `audience`, `status`, `(account_id IS NOT NULL OR (site_id IS NULL AND owner_membership_id IS NULL))`, `(status <> 'published' OR published_at IS NOT NULL)`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_knowledge_articles_audience_pub` on `(account_id, audience, category_code) WHERE status = 'published' AND archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Protect `account_id IS NULL` platform articles from tenant edits; validate `category_code` against `enterprise_module_lookups`; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Supports attachments via `document_links` (T64) (`entity_type = 'knowledge_articles'`). **Stage 3 RLS Scope Class:** `Account-Scoped Hybrid (Audience-Filtered Read + Account Admin Write)`.

---

### Group D10 — Cross-Cutting Platform Capabilities: Documents, Versioning & Collaboration (Tables 60–65)

> **Cross-Cutting Documents & Collaboration Coverage:** Provides the platform-wide controlled document repository (`documents` `[T60]` — satisfying **10 upstream forward FKs** across Packages 2A–2C plus **14 internal Package 2D FKs**), immutable binary version history (`document_versions` T61 — strictly acyclic with zero circular FK from `documents`), governed compliance/engineering packs (`document_sets` T62 — satisfying **3 upstream forward FKs** across Packages 2A–2C and closing **FF-B2-011**), normalized pack membership (`document_set_items` T63 — replacing dangling starter `document_ids UUID[]`), account-isolated polymorphic document links (`document_links` T64 — completing `[10/10]` Batch 2 `account_id` backfills), and threaded cross-account-aware collaboration (`comments` T65).

---

#### Table 60: `facilityflow.documents`
- **Disposition & Source:** `Modify` (`documents` — **exact `[T60]` target** satisfying **10 upstream forward FKs** [`3 [2A]`, `2 [2B]`, `5 [2C]`] + preserved Tables 25, 28, 30, 31, 33, 35, 37, 39 + new Tables 6, 9, 17, 19, 44, 58; **closes FF-B2-028** by removing misplaced self-FK `bcp_document_id` [relocated to `vendor_profiles.bcp_document_id` `[2A]`]; consolidates `version_no`/`revision` & `validity_window` → `current_version_no`, `revision_label`, `valid_from`, `valid_until`; links `retention_policy_id` [T46] & `legal_hold`; normalizes immutable binary history into `document_versions` [T61] with **zero circular FK**)
- **Business Purpose:** Authoritative controlled document metadata registry for drawings, floor plans, compliance certificates, O&M manuals, permits, rescue plans, supplier invoices, safety data sheets, inspection photos, and report exports, enforcing checksum integrity, malware-scan state, classification, validity windows, retention policies, and legal holds.
- **Module & Domain:** Cross-Cutting Documents & Records — Domain 6 | **Target Milestone:** M2–M10
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2I; Dictionary `documents`; Starter SQL `documents`; **Batch 2 FF-B2-028**; Field Catalogue (9 fields); Upstream Forward FKs (`3 [2A]`, `2 [2B]`, `5 [2C]`); Preserved Package 2D `[T60]` references.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_documents`) | Surrogate document ID. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning account boundary. |
| `document_number` | `VARCHAR(80)` | `NOT NULL` | — | Partial `UQ (account_id, lower(document_number))` | Controlled document identifier (`DOC-SITE01-FIRE-004`). |
| `title` | `VARCHAR(240)` | `NOT NULL` | — | — | Controlled document title. |
| `document_type_code` | `VARCHAR(60)` | `NOT NULL` | — | Lookup (`enterprise_module_lookups`: `'document_type'`) | Configurable document taxonomy (replaces starter `document_type`). |
| `site_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id)` → `sites` `[2B]` | Optional primary site scope (`NULL` for account/corporate documents). |
| `owner_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, owner_membership_id)` → `account_memberships` `[2A]` | Accountable document custodian. |
| `file_name` | `VARCHAR(255)` | `NOT NULL` | — | — | Latest active version original filename. |
| `object_key` | `VARCHAR(500)` | `NOT NULL` | — | — | Latest active version private object-storage key (never public unauthenticated URL). |
| `mime_type` | `VARCHAR(160)` | `NOT NULL` | — | — | Validated MIME type of latest binary. |
| `size_bytes` | `BIGINT` | `NOT NULL` | — | `CHECK (size_bytes >= 0)` | Byte size of latest binary. |
| `checksum_sha256` | `CHAR(64)` | `NOT NULL` | — | `CHECK (checksum_sha256 ~ '^[0-9a-f]{64}$')` | SHA-256 content hash of latest binary. |
| `current_version_no` | `INTEGER` | `NOT NULL` | `1` | `CHECK (current_version_no >= 1)` | Latest integer version number synchronised from `document_versions` (T61) — **no circular FK back to T61** (consolidates starter `version_no`). |
| `revision_label` | `VARCHAR(40)` | `NOT NULL` | `'Rev 1'` | — | Controlled engineering/statutory revision label (e.g., `Rev A`, `v2.1`; consolidates starter `revision`). |
| `classification` | `VARCHAR(30)` | `NOT NULL` | `'internal'` | `CHECK` | `'public'`, `'internal'`, `'confidential'`, `'restricted'`. |
| `scan_status` | `VARCHAR(20)` | `NOT NULL` | `'pending'` | `CHECK` | `'pending'`, `'clean'`, `'infected'`, `'error'`. Downloads blocked unless `'clean'`. |
| `uploaded_by_user_id` | `UUID` | `NOT NULL` | — | `FK` → `user_identities(id)` `[2A]` | Uploading actor identity (replaces starter `uploaded_by`). |
| `valid_from` | `DATE` | `NULL` | `NULL` | — | Certificate/policy validity start date (replaces starter `validity_window` lower bound). |
| `valid_until` | `DATE` | `NULL` | `NULL` | `CHECK (valid_until IS NULL OR valid_from IS NULL OR valid_until >= valid_from)` | Certificate/policy expiry date (replaces starter `validity_window` upper bound). |
| `retention_policy_id` | `UUID` | `NULL` | `NULL` | `FK` → `retention_policies(id)` (T46 — Hybrid FK + trigger) | Governing statutory/corporate retention policy (replaces free-text `retention_category`). |
| `retention_until` | `DATE` | `NULL` | `NULL` | — | Computed earliest eligible disposition date. |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Blocks archival, binary purge, and retention disposition while under active `legal_holds` (T47). |
| `document_status` | `VARCHAR(24)` | `NOT NULL` | `'active'` | `CHECK` | `'draft'`, `'active'`, `'superseded'`, `'expired'`, `'quarantined'`, `'archived'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_documents (id)`. `Account-Safe Unique Key`: `uq_documents_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, owner_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `retention_policy_id` → `retention_policies(id)` (T46 — Hybrid FK); `uploaded_by_user_id` & audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_documents_account_number` on `(account_id, lower(document_number)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `size_bytes >= 0`, `checksum_sha256` regex, `current_version_no >= 1`, `classification`, `scan_status`, `document_status`, `valid_until >= valid_from`, `(archived_at IS NULL OR legal_hold = false)`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_documents_site_type_status` on `(account_id, site_id, document_type_code, document_status) WHERE archived_at IS NULL`; `ix_documents_expiry` on `(account_id, valid_until) WHERE valid_until IS NOT NULL AND document_status = 'active'`; `ix_documents_retention` on `(account_id, retention_until) WHERE retention_until IS NOT NULL AND legal_hold = false`.
  - `Stage 4 Trigger Specs`: Hybrid tenant-match guard on `retention_policy_id`; validate `document_type_code` against `enterprise_module_lookups`; automatically synchronise `file_name`/`object_key`/`mime_type`/`size_bytes`/`checksum_sha256`/`scan_status`/`current_version_no` upon `INSERT` into `document_versions` (T61); block soft-archive or disposition when `legal_hold = true` or covered by active `legal_holds` (T47); `updated_at`/`version` increment.
- **Relationships & Audit Notes:** **Exact `[T60]` target** resolving **10 upstream forward FKs** (`vendor_profiles.bcp_document_id`, `supplier_qualifications.evidence_document_id`, `supplier_insurance_records.evidence_document_id` `[2A]`; `location_room_profiles.room_photo_document_id`, `floor_plans.file_document_id` `[2B]`; `service_request_attachments.document_id`, `asset_warranties.document_id`, `work_order_attachments.document_id`, `asset_lifecycle_events.document_id`, `move_requests.floor_plan_document_id` `[2C]`) plus **14 internal Package 2D FKs** (Tables 6, 9, 17, 19, 25, 28, 30, 31, 33, 35, 37, 39, 44, 58) and children `document_versions` (T61), `document_set_items` (T63), and `document_links` (T64). Closes **FF-B2-028** by permanently removing misplaced `documents.bcp_document_id`. **Stage 3 RLS Scope Class:** `Account-Scoped (Classification & Site-Scoped + Grant-Scoped Cross-Account Read)`.

---

#### Table 61: `facilityflow.document_versions`
- **Disposition & Source:** `Introduce New` *(Enterprise Document Versioning — immutable append-only binary version history for `documents` [T60], maintaining strict acyclicity with zero back-FK from `documents`)*
- **Business Purpose:** Preserves every historical binary revision uploaded for a controlled document (`object_key`, `checksum_sha256`, `size_bytes`, `mime_type`, malware scan outcome, revision label, change summary, and uploader) so statutory/compliance evidence can never be silently overwritten.
- **Module & Domain:** Cross-Cutting Documents & Records — Domain 6 | **Target Milestone:** M2–M10
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Append-Only Ledger` *(strictly omits `updated_at`, `updated_by`, `archived_at`, `archived_by`, `version`; Stage 4 `BEFORE UPDATE OR DELETE` immutability trigger — malware scan completes in quarantine staging prior to committing the immutable version record)* | **Optional Feature Gate:** `None`
- **Source References:** Enterprise Shared Capabilities — Document Versioning and Retention; `documents` `[T60]`; Stage 1 Append-Only Audit Architecture.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_document_versions`) | Surrogate version ID. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning account boundary. |
| `document_id` | `UUID` | `NOT NULL` | — | `FK (account_id, document_id)` → `documents` `[T60]`; `UQ` | Parent controlled document header. |
| `version_number` | `INTEGER` | `NOT NULL` | — | `CHECK (version_number >= 1)`; `UQ (account_id, document_id, version_number)` | Strictly monotonic revision sequence (`1, 2, 3...`). Latest version resolved via `ORDER BY version_number DESC LIMIT 1`. |
| `revision_label` | `VARCHAR(40)` | `NOT NULL` | — | — | Engineering/compliance revision tag (`Rev A`, `Rev B`, `v2.0`). |
| `file_name` | `VARCHAR(255)` | `NOT NULL` | — | — | Original filename for this specific revision. |
| `object_key` | `VARCHAR(500)` | `NOT NULL` | — | `UQ (account_id, object_key)` | Immutable private object-storage key (versioned bucket path). |
| `mime_type` | `VARCHAR(160)` | `NOT NULL` | — | — | Verified MIME type of this binary revision. |
| `size_bytes` | `BIGINT` | `NOT NULL` | — | `CHECK (size_bytes >= 0)` | Exact byte length of this binary revision. |
| `checksum_sha256` | `CHAR(64)` | `NOT NULL` | — | `CHECK (checksum_sha256 ~ '^[0-9a-f]{64}$')` | Cryptographic SHA-256 hash proving tamper-evidence. |
| `scan_status` | `VARCHAR(20)` | `NOT NULL` | `'clean'` | `CHECK` | `'clean'`, `'quarantined_infected'`, `'scan_bypassed_admin'` (malware scanning executes in staging before immutable commit). |
| `change_summary` | `TEXT` | `NULL` | `NULL` | — | Author summary of changes introduced in this revision. |
| `uploaded_by_user_id` | `UUID` | `NOT NULL` | — | `FK` → `user_identities(id)` `[2A]` | Uploading actor identity. |
| `uploaded_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Revision upload timestamp. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Immutable ledger creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Recording actor identity. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_document_versions (id)`. `Account-Safe Unique Key`: `uq_document_versions_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, document_id)` → `documents(account_id, id)` `[T60]`; `uploaded_by_user_id` & `created_by` → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Unique Constraints`: `uq_document_versions_doc_ver` on `(account_id, document_id, version_number)`; `uq_document_versions_object_key` on `(account_id, object_key)`.
  - `CHECK Constraints`: `version_number >= 1`, `size_bytes >= 0`, `checksum_sha256` regex, `scan_status`.
  - `Performance Indexes`: `ix_document_versions_doc_latest` on `(account_id, document_id, version_number DESC)`.
  - `Stage 4 Trigger Specs`: **Mandatory `BEFORE UPDATE OR DELETE` immutability trigger** raising `ERRCODE = '42501'`; `AFTER INSERT` trigger synchronising parent `documents` `[T60]` current-version metadata (`current_version_no`, `revision_label`, `file_name`, `object_key`, `mime_type`, `size_bytes`, `checksum_sha256`, `scan_status`) and emitting `audit_logs` (T45).
- **Relationships & Audit Notes:** Strictly one-way child of `documents` `[T60]` (eliminating any circular `documents ↔ document_versions` FK); optionally pinned by `document_set_items.pinned_document_version_id` (T63) for frozen statutory/tender evidence packs. **Stage 3 RLS Scope Class:** `Account-Scoped (Insert-Only + Classification-Aligned Read-Only)`.

---

#### Table 62: `facilityflow.document_sets`
- **Disposition & Source:** `Modify` (`document_sets` — satisfies **3 upstream forward FKs**: `contracts.compliance_document_set_id` `[2A]` closing **FF-B2-011**, `sites.site_document_set_id` `[2B]`, and `asset_technical_specs.engineering_document_set_id` `[2C]`; retires dangling unnormalized starter `document_ids UUID[]` array in favour of `document_set_items` [T63]; links `retention_policy_id` [T46] & `legal_hold`; upgrades `owner_user_id` → `owner_membership_id` `[2A]`; adds soft-archive)
- **Business Purpose:** Groups curated sets of controlled documents into governed compliance packs, site handover packs, O&M engineering packs, contract compliance binders, and legal discovery bundles with pack-level revisioning, classification, and retention governance.
- **Module & Domain:** Cross-Cutting Documents & Records — Domain 6 | **Target Milestone:** M2–M10
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Controlled Master` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2I; Dictionary `document_sets`; Starter SQL `document_sets`; **Batch 2 FF-B2-011**; Upstream Forward FKs (`contracts.compliance_document_set_id` `[2A]`, `sites.site_document_set_id` `[2B]`, `asset_technical_specs.engineering_document_set_id` `[2C]`).

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_document_sets`) | Surrogate document-set ID. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning account boundary. |
| `document_set_code` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ (account_id, lower(document_set_code))` | Human-readable pack code (`DSET-SITE01-OM`, `DSET-CON-2026-04`). |
| `name` | `VARCHAR(180)` | `NOT NULL` | — | — | Document pack display title. |
| `purpose` | `VARCHAR(120)` | `NULL` | `NULL` | — | Operational or regulatory purpose (e.g., `site_handover`, `contract_compliance`, `asset_om_pack`). |
| `owner_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, owner_membership_id)` → `account_memberships` `[2A]` | Custodian membership (replaces starter `owner_user_id`). |
| `classification` | `VARCHAR(30)` | `NOT NULL` | `'internal'` | `CHECK` | `'public'`, `'internal'`, `'confidential'`, `'restricted'`. |
| `retention_policy_id` | `UUID` | `NULL` | `NULL` | `FK` → `retention_policies(id)` (T46 — Hybrid FK + trigger) | Governing retention policy for the pack. |
| `retention_policy_code` | `VARCHAR(60)` | `NULL` | `NULL` | — | Optional legacy/display code aligned with `retention_policies.policy_code`. |
| `legal_hold` | `BOOLEAN` | `NOT NULL` | `false` | — | Blocks archival or item removal while pack is under legal hold. |
| `set_revision` | `INTEGER` | `NOT NULL` | `1` | `CHECK (set_revision >= 1)` | Business revision number (renamed from starter `revision`). |
| `status` | `VARCHAR(24)` | `NOT NULL` | `'draft'` | `CHECK` | `'draft'`, `'active'`, `'frozen'`, `'superseded'`, `'archived'`. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp. |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_document_sets (id)`. `Account-Safe Unique Key`: `uq_document_sets_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, owner_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `retention_policy_id` → `retention_policies(id)` (T46 — Hybrid FK); audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_document_sets_account_code` on `(account_id, lower(document_set_code)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `classification`, `set_revision >= 1`, `status`, `(archived_at IS NULL OR legal_hold = false)`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_document_sets_account_status` on `(account_id, status, classification) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Hybrid tenant-match guard on `retention_policy_id`; block archiving when `legal_hold = true`; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Satisfies **3 upstream forward FKs** (`contracts.compliance_document_set_id` `[2A]` closing **FF-B2-011**, `sites.site_document_set_id` `[2B]`, `asset_technical_specs.engineering_document_set_id` `[2C]`) plus Package 2D `compliance_obligations.evidence_document_set_id` (T8), `legal_holds.document_set_id` (T47), and child `document_set_items` (T63). Deliberately omits a `site_id` FK back to `sites` `[2B]` to guarantee strict acyclicity against Package 2B `sites.site_document_set_id → document_sets` (site association flows one-way from `sites` `[2B]` or via `document_links` T64). **Stage 3 RLS Scope Class:** `Account-Scoped (Classification-Scoped Account Access)`.

---

#### Table 63: `facilityflow.document_set_items`
- **Disposition & Source:** `Introduce New` *(replaces unnormalized, referentially uncheckable starter `document_sets.document_ids UUID[]` array with a first-class account-safe M:N junction table supporting sequence ordering, mandatory flags, and optional version pinning)*
- **Business Purpose:** Links individual controlled documents (and optionally specific frozen `document_versions`) into governed `document_sets` with referential integrity, display ordering, and compliance completeness flags.
- **Module & Domain:** Cross-Cutting Documents & Records — Domain 6 | **Target Milestone:** M2–M10
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Mutable Business` | **Optional Feature Gate:** `None`
- **Source References:** Starter SQL `document_sets.document_ids UUID[]` normalization; Batch 2 §7 Array Anti-Pattern Remediation.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_document_set_items`) | Surrogate key. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning account boundary. |
| `document_set_id` | `UUID` | `NOT NULL` | — | `FK (account_id, document_set_id)` → `document_sets` (T62) | Parent document set. |
| `document_id` | `UUID` | `NOT NULL` | — | `FK (account_id, document_id)` → `documents` `[T60]` | Included controlled document. |
| `pinned_document_version_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, pinned_document_version_id)` → `document_versions` (T61) | Optional pinned immutable revision (`NULL` = tracks latest active version of `document_id`). |
| `sequence_no` | `INTEGER` | `NOT NULL` | `100` | `CHECK (sequence_no >= 0)` | Display/binder order within the document set. |
| `is_mandatory` | `BOOLEAN` | `NOT NULL` | `false` | — | Indicates required document for pack completeness validation. |
| `notes` | `TEXT` | `NULL` | `NULL` | — | Context or reviewer annotations for this pack entry. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp (removal from pack while preserving audit trail). |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_document_set_items (id)`. `Account-Safe Unique Key`: `uq_document_set_items_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, document_set_id)` → `document_sets(account_id, id)` (T62); `(account_id, document_id)` → `documents(account_id, id)` `[T60]`; `(account_id, pinned_document_version_id)` → `document_versions(account_id, id)` (T61); audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_document_set_items_active` on `(account_id, document_set_id, document_id) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `sequence_no >= 0`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_document_set_items_set_order` on `(account_id, document_set_id, sequence_no) WHERE archived_at IS NULL`; `ix_document_set_items_doc` on `(account_id, document_id) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Verify `pinned_document_version_id` belongs to `document_id` when populated; block membership edits/removal when parent `document_sets.status = 'frozen'` or `legal_hold = true`; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Acyclic junction linking `document_sets` (T62), `documents` `[T60]`, and optionally `document_versions` (T61). **Stage 3 RLS Scope Class:** `Account-Scoped (Inherits Parent Document Set Scope)`.

---

#### Table 64: `facilityflow.document_links`
- **Disposition & Source:** `Modify` (`document_links` — **backfills Batch 2 missing `account_id` `[10/10]`** [**FF-B2-006** — completing 100% of Package 2D tenant-isolation backfills!] + audit/version/soft-archive [**FF-B2-023**]; binds `(account_id, document_id)` → `documents` `[T60]`; adds `site_id` `[2B]`, `relationship_code` lookup, `visibility_scope` for portal/cross-account governance, and Stage 4 polymorphic target validation registry)
- **Business Purpose:** Polymorphic attachment bridge linking controlled `documents` `[T60]` to any FacilityFlow record (assets, spaces, sites, inspections, compliance obligations, projects, purchase orders, incidents, vendors, knowledge articles) without requiring duplicate file uploads.
- **Module & Domain:** Cross-Cutting Documents & Collaboration — Domain 6 | **Target Milestone:** M2–M10
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Mutable Business` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2I; Dictionary `document_links`; Starter SQL `document_links`; **Batch 2 §4A #11 (`[10/10]` FF-B2-006)**, §4B Polymorphic Target Registry, **FF-B2-023**.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_document_links`) | Surrogate link ID. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | **Backfilled Batch 2 `[10/10]`** — owning account boundary. |
| `document_id` | `UUID` | `NOT NULL` | — | `FK (account_id, document_id)` → `documents` `[T60]` | Linked controlled document. |
| `site_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id)` → `sites` `[2B]` | Optional site context for site-scoped RLS filtering. |
| `entity_type` | `VARCHAR(60)` | `NOT NULL` | — | Partial `UQ` | Canonical target entity table key validated against Stage 4 polymorphic registry. |
| `entity_id` | `UUID` | `NOT NULL` | — | Partial `UQ` | Primary key of the target entity within the same `account_id`. |
| `relationship_code` | `VARCHAR(60)` | `NOT NULL` | `'attachment'` | Lookup (`enterprise_module_lookups`: `'document_relationship'`); Partial `UQ` | Role of document on target (e.g., `attachment`, `certificate`, `as_built_drawing`, `evidence_photo`, `invoice_copy`; replaces starter `relationship`). |
| `is_primary` | `BOOLEAN` | `NOT NULL` | `false` | — | Marks primary/cover document for the `(entity_type, entity_id, relationship_code)`. |
| `visibility_scope` | `VARCHAR(24)` | `NOT NULL` | `'internal'` | `CHECK` | `'internal'`, `'requester_visible'`, `'vendor_visible'`, `'cross_account_shared'`. |
| `linked_by_user_id` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | User identity creating the link (replaces starter `linked_by`). |
| `linked_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Link creation timestamp. |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp (unlinking while preserving audit history). |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_document_links (id)`. `Account-Safe Unique Key`: `uq_document_links_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, document_id)` → `documents(account_id, id)` `[T60]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `linked_by_user_id` & audit actor FKs → `user_identities(id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `Partial Unique Index`: `ux_document_links_active` on `(account_id, document_id, entity_type, entity_id, lower(relationship_code)) WHERE archived_at IS NULL`.
  - `CHECK Constraints`: `visibility_scope`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_document_links_entity` on `(account_id, entity_type, entity_id) WHERE archived_at IS NULL`; `ix_document_links_doc` on `(account_id, document_id) WHERE archived_at IS NULL`.
  - `Stage 4 Trigger Specs`: Validate `relationship_code` against `enterprise_module_lookups`; enforce Stage 4 polymorphic `(account_id, entity_type, entity_id)` existence registry check (Batch 2 §4B); block unlinking if parent `documents.legal_hold = true`; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Completes `[10/10]` Batch 2 `account_id` tenant-isolation backfills in Package 2D. Provides visibility-controlled document sharing across portals and cross-account collaboration grants. **Stage 3 RLS Scope Class:** `Account-Scoped (Visibility & Grant-Scoped Cross-Account Read)`.

---

#### Table 65: `facilityflow.comments`
- **Disposition & Source:** `Modify` (`comments` — adds threaded acyclic `parent_comment_id` with same-account/same-entity guard, optional `site_id` `[2B]`, `author_membership_id` `[2A]` alongside `author_user_id` `[2A]`, governed `visibility` values supporting internal/requester/vendor/cross-account collaboration, cross-account attribution `executing_account_id` + `collaboration_grant_id`, `is_internal_note`, and soft-archive)
- **Business Purpose:** Platform-wide threaded collaboration and activity-feed discussion log attached to FacilityFlow operational records (service requests, work orders, inspections, corrective actions, projects, purchase orders, invoices, permits, incidents), enforcing strict internal-vs-external visibility isolation and cross-account partner attribution.
- **Module & Domain:** Cross-Cutting Collaboration — Domain 6 | **Target Milestone:** M2–M10
- **Primary Scope Classification:** `Account-Scoped` | **Scope Variant:** `None`
- **Lifecycle Class:** `Mutable Business` | **Optional Feature Gate:** `None`
- **Source References:** Stage 1 §2I; Dictionary `comments`; Starter SQL `comments`; Stage 1 Cross-Account Collaboration & Visibility Rules; Batch 2 §4B Polymorphic Target Registry.

| Column | PostgreSQL Type | Nullability | Default | Key / Integrity Strategy | Business Purpose & Validation Rule |
|---|---|---|---|---|---|
| `id` | `UUID` | `NOT NULL` | `gen_random_uuid()` | `PK` (`pk_comments`) | Surrogate comment ID. |
| `account_id` | `UUID` | `NOT NULL` | — | `FK` → `accounts(id)` `[2A]`; `UQ (account_id, id)` | Owning account boundary of the parent business record. |
| `site_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, site_id)` → `sites` `[2B]` | Optional site context of the parent business record. |
| `entity_type` | `VARCHAR(60)` | `NOT NULL` | — | — | Canonical target entity table key validated against Stage 4 polymorphic registry. |
| `entity_id` | `UUID` | `NOT NULL` | — | — | Primary key of the target business record. |
| `parent_comment_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, parent_comment_id)` → `comments` (T65); `CHECK (parent_comment_id <> id)` | Optional parent comment for threaded replies (same entity + cycle-free via Stage 4 trigger). |
| `author_user_id` | `UUID` | `NOT NULL` | — | `FK` → `user_identities(id)` `[2A]` | Global authenticated user identity of comment author (supports both own-account and cross-account partner users). |
| `author_membership_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, author_membership_id)` → `account_memberships` `[2A]` | Author's owning-account membership (`NULL` when authored by cross-account partner user). |
| `executing_account_id` | `UUID` | `NULL` | `NULL` | `FK` → `accounts(id)` `[2A]` | Cross-account partner organisation authoring a shared comment (`NULL` when same-account). |
| `collaboration_grant_id` | `UUID` | `NULL` | `NULL` | `FK (account_id, collaboration_grant_id)` → `collaboration_grants` `[2A]` | Active cross-account grant authorising partner participation. |
| `body` | `TEXT` | `NOT NULL` | — | `CHECK (length(trim(body)) > 0)` | Comment text content (sanitised on render; zero raw HTML execution). |
| `visibility` | `VARCHAR(24)` | `NOT NULL` | `'internal'` | `CHECK` | `'internal'`, `'requester_visible'`, `'vendor_visible'`, `'cross_account_shared'`. |
| `is_internal_note` | `BOOLEAN` | `NOT NULL` | `true` | — | Explicit defence-in-depth flag (`true` whenever `visibility = 'internal'`) preventing accidental leakage to portals/partners. |
| `edited_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | `CHECK (edited_at IS NULL OR edited_at >= created_at)` | Timestamp of most recent body edit (previous versions captured in `audit_logs` T45). |
| `archived_at` | `TIMESTAMPTZ` | `NULL` | `NULL` | — | Soft-archive timestamp (moderation/retraction while preserving audit trail). |
| `archived_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Archiving actor identity. |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Creation timestamp. |
| `created_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Creating actor identity. |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | `now()` | — | Updated timestamp. |
| `updated_by` | `UUID` | `NULL` | `NULL` | `FK` → `user_identities(id)` `[2A]` | Updating actor identity. |
| `version` | `INTEGER` | `NOT NULL` | `1` | `CHECK (version >= 1)` | Optimistic concurrency version. |

- **Keys, Constraints & Indexes:**
  - `PK`: `pk_comments (id)`. `Account-Safe Unique Key`: `uq_comments_account_id_id (account_id, id)`.
  - `FKs`: `account_id` → `accounts(id)` `[2A]`; `(account_id, site_id)` → `sites(account_id, id)` `[2B]`; `(account_id, parent_comment_id)` → `comments(account_id, id)` (T65); `author_user_id` & audit actor FKs → `user_identities(id)` `[2A]`; `(account_id, author_membership_id)` → `account_memberships(account_id, id)` `[2A]`; `executing_account_id` → `accounts(id)` `[2A]`; `(account_id, collaboration_grant_id)` → `collaboration_grants(account_id, id)` `[2A]` — all **`ON DELETE RESTRICT`**.
  - `CHECK Constraints`: `visibility`, `length(trim(body)) > 0`, `(parent_comment_id IS NULL OR parent_comment_id <> id)`, `(is_internal_note = (visibility = 'internal'))`, `(collaboration_grant_id IS NULL OR executing_account_id IS NOT NULL)`, `(executing_account_id IS NULL OR visibility IN ('vendor_visible','cross_account_shared'))` (partner users cannot post or view `'internal'` notes), `edited_at >= created_at`, soft-archive pair, `version >= 1`.
  - `Performance Indexes`: `ix_comments_entity_thread` on `(account_id, entity_type, entity_id, created_at ASC) WHERE archived_at IS NULL`; `ix_comments_parent` on `(account_id, parent_comment_id) WHERE parent_comment_id IS NOT NULL`.
  - `Stage 4 Trigger Specs`: Validate parent comment shares identical `(account_id, entity_type, entity_id)` and reject thread cycles; validate polymorphic `(account_id, entity_type, entity_id)` in Stage 4 entity registry; emit `audit_logs` (T45) on comment body edits or moderation archival; `updated_at`/`version` increment.
- **Relationships & Audit Notes:** Authoritative cross-module collaboration feed enforcing Stage 1 tenant isolation and cross-account partner access control (partners see only `vendor_visible` / `cross_account_shared` comments within their active `collaboration_grant_id`). **Stage 3 RLS Scope Class:** `Account-Scoped (Visibility & Grant-Scoped Cross-Account Read/Write)`.

---

## 3. Relational ERDs, Cardinality Matrix, FK Deletion Policy & Acyclicity Audit

### 3.1 Conceptual & Relational ERDs (Groups D0–D10)

#### Diagram 3A — Modules 06–09: Inspections, Inventory, Procurement, Supplier Invoices & Visitors (Tables 1–22)

```text
                       [2A] accounts / account_memberships / vendor_profiles / contracts (opt)
                       [2B] property_portfolios / sites / locations
                       [2C] assets / work_orders / cleaning_regimes / reservation_checkin_events
                                                      │
         ┌────────────────────────────────────────────┼───────────────────────────────────────────┐
         ▼                                            ▼                                           ▼
  (T2) inspection_templates [Hybrid]       (T9) inventory_items ◄─── [2C] work_order_materials  (T21) visitors
    │ 1:N                   │ 1:N            │ 1:N        │ 1:N              │                    │ 1:N
    ▼                       ▼                │            ▼                  ▼                    ▼
  (T3) inspection_template_items [Hybrid]    │    (T11) inventory_balances  (T10) storerooms    (T22) visitor_events
    │ 1:N                                    │       ▲ (derived)             │ 1:N               [Append-Only]
    │        (T4) inspection_schedules       │       │                       ▼
    │           │ 0..1:N                     │    (T12) inventory_transactions [Append-Only]
    │           ▼                            │       │ N:0..1 (acyclic one-way)
    │        (T5) inspections ◄──────────────┼───────┼──────────────────────────────────────┐
    │           │ 1:N       │ N:0..1         │       ▼                                      │
    ▼           ▼           ▼                │    (T18) goods_receipt_lines ◄── 1:N (T17) goods_receipts
  (T6) inspection_responses (T8) compliance_ │       ▲ N:0..1                               │ N:1
                │                obligations │       │                                      ▼
                │ 0..1:N            ▲        │    (T20) supplier_invoice_lines ◄── 1:N (T19) supplier_invoices
                ▼                   │        │       │ N:0..1                               │ N:0..1
             (T7) corrective_actions┘        │       ▼                                      ▼
                ▲ (referenced by T36)        └─► (T16) purchase_order_lines ◄── 1:N (T15) purchase_orders
                                                     │ N:0..1
                                                     ▼
                                                 (T14) requisition_lines ◄────── 1:N (T13) purchase_requisitions
```

#### Diagram 3B — Modules 10–12: Projects, Safety/Risk & Energy/Sustainability (Preserved Tables 23–41)

```text
  [2C] move_requests ──N:0..1──► (T23) projects ──1:N──► (T24) project_tasks (acyclic WBS/pred)
                                   │ 1:N   │ 1:N   │ 1:N   │ 1:N
                                   ▼       ▼       ▼       ▼
                                 (T25)   (T26)   (T27)   (T28)
                              milestones budget  risks  change_requests
                                                   │ N:0..1
                                                   ▼
  [2C] job_plans / work_orders ────N:0..1────► (T29) risk_assessments ──1:N──► (T30) risk_controls
  [2C] work_orders ◄──N:1── (T32) work_order_permits ──N:1──► (T31) permits_to_work ◄──N:0..1── [2C] work_orders
                                                                                    (Acyclic bridge breaks cycle)
  (T33) emergency_plans ◄──N:0..1── (T34) incidents ──1:N──► (T35) incident_witnesses
                                        │ 1:N
                                        ▼
                                    (T36) incident_actions ──N:0..1──► (T7) corrective_actions

  [2C] meters ◄──N:1── (T39) utility_bills ──N:0..1──► (T37) utility_tariffs
       ▲                  │ N:0..1
       │                  ▼
       │               (T38) utility_emission_factors [Hybrid]
       │
       └──N:1── (T40) energy_interval_readings [Append-Only] ──N:0..1──► (T55) integration_runs / (T58) data_import_jobs
  (T41) sustainability_targets ──N:0..1──► [2B] property_portfolios / sites
```

#### Diagram 3C — Modules 13–14 & Cross-Cutting Documents/Collaboration (Tables 42–65)

```text
  (T42) report_definitions [Hybrid] ──1:N──► (T43) report_schedules ──0..1:N──► (T44) report_export_runs ──N:0..1──► (T60) documents
  (T45) audit_logs [Append-Only]             (T46) retention_policies [Hybrid] ◄──N:0..1── (T60) documents / (T62) document_sets
                                             (T47) legal_holds ──N:0..1──► (T62) document_sets (acyclic)

  (T48) workflow_definitions [Hybrid] ──1:N──► (T49) workflow_runs ──1:N──► (T50) workflow_run_events [Append-Only]
                │ 0..1:N                                    │ 0..1:N
                ▼                                           ▼
  (T51) approval_policies ──1:N──► (T52) approval_steps ──1:N──► (T53) approval_decisions [Append-Only]
       ▲ [2C] reservations /             ▲ [2C] service_request_approvals
              service_catalogue_items

  (T54) integration_endpoints ──1:N──► (T55) integration_runs ◄──N:0..1── (T40) energy_interval_readings
  (T56) custom_field_definitions ──1:N──► (T57) custom_field_values
  (T58) data_import_jobs ──N:0..1──► (T60) documents    (T59) knowledge_articles [Hybrid]

  [2A/2B/2C] (10 upstream FKs) ──► (T60) documents ──1:N──► (T61) document_versions [Append-Only] (zero back-FK)
                                      │ 1:N                    ▲ N:0..1 (optional version pin)
                                      ├──► (T64) document_links │
                                      └──► (T63) document_set_items ◄──1:N── (T62) document_sets ◄── [2A/2B/2C] (3 upstream FKs)
  (T65) comments (acyclic parent_comment_id self-FK; polymorphic entity_type/entity_id)
```

### 3.2 Key Cardinality Matrix (Representative Package 2D Relationships)

| Parent Entity | Child / Referencing Entity | Cardinality | Optionality | Integrity Mechanism |
|---|---|---|---|---|
| `inspection_templates` (T2) | `inspection_template_items` (T3), `inspection_schedules` (T4), `inspections` (T5) | `1 : N` | Mandatory child | Hybrid FK `(template_id)` + Stage 4 tenant-match trigger |
| `inspections` (T5) | `inspection_responses` (T6) | `1 : N` | Mandatory child | Composite FK `(account_id, inspection_id)` |
| `inventory_items` (T9) & `storerooms` (T10) | `inventory_balances` (T11), `inventory_transactions` (T12) | `1 : N` | Mandatory child | Composite FKs `(account_id, inventory_item_id)`, `(account_id, storeroom_id)` |
| `purchase_requisitions` (T13) → `purchase_orders` (T15) → `goods_receipts` (T17) → `supplier_invoices` (T19) | Corresponding line tables (T14, T16, T18, T20) | `1 : N` | Mandatory child | Composite FKs `(account_id, <parent_id>)` + 3-way match lineage |
| `goods_receipt_lines` (T18) | `inventory_transactions` (T12) | `1 : 0..N` | Optional on T12 | One-way composite FK `(account_id, goods_receipt_line_id)` (acyclic) |
| `visitors` (T21) | `visitor_events` (T22) | `1 : N` | Mandatory child | Composite FK `(account_id, visitor_id)` |
| `projects` (T23) | `project_tasks` (T24), `project_milestones` (T25), `project_budget_lines` (T26), `project_risks` (T27), `project_change_requests` (T28) | `1 : N` | Mandatory child | Composite FKs `(account_id, project_id)` |
| `work_orders` `[2C]` & `permits_to_work` (T31) | `work_order_permits` (T32) | `M : N` | Bridge rows | Composite FKs to both parents; eliminates circular FK |
| `incidents` (T34) | `incident_witnesses` (T35), `incident_actions` (T36) | `1 : N` | Mandatory child | Composite FKs `(account_id, incident_id)` |
| `report_definitions` (T42) | `report_schedules` (T43), `report_export_runs` (T44) | `1 : 0..N` | Mandatory child | Hybrid FK `(report_definition_id)` + Stage 4 tenant-match trigger |
| `workflow_definitions` (T48) | `workflow_runs` (T49) → `workflow_run_events` (T50) | `1 : N` → `1 : N` | Mandatory chain | Hybrid FK on T49; composite FK `(account_id, workflow_run_id)` on T50 |
| `approval_policies` (T51) | `approval_steps` (T52) → `approval_decisions` (T53) | `1 : N` → `1 : 0..N` | Mandatory chain | Composite FKs + Stage 4 same-policy & SoD triggers |
| `integration_endpoints` (T54) | `integration_runs` `[T55]` | `1 : N` | Mandatory child | Composite FK `(account_id, endpoint_id)` + scoped idempotency UQ |
| `documents` `[T60]` | `document_versions` (T61), `document_links` (T64) | `1 : N` | Mandatory child | One-way composite FKs `(account_id, document_id)` (zero circular FK) |
| `document_sets` (T62) & `documents` `[T60]` | `document_set_items` (T63) | `M : N` | Bridge rows | Composite FKs + optional pinned `document_versions` (T61) |

### 3.3 Foreign Key Distribution & Deletion Policy

Programmatic static reconciliation across all **65** Package 2D table blueprint specifications (**1,715** columns) and all **65** per-table `- FKs:` constraint clauses (`0` table-level or column-level discrepancies) establishes four explicitly separated foreign-key metrics (treating each composite FK as **one** PostgreSQL `FOREIGN KEY` constraint object regardless of how many columns it references):

| FK Target Scope | Distinct PostgreSQL FK Constraints | Single-Column FKs (`1-col`) | Composite FKs (`Total`: `2-col` + `3-col`) | Total FK Column References (`Positions`) | Enforcement Pattern | Deletion Policy *(Per Distinct Constraint)* |
|---|---:|---:|---|---:|---|---|
| **Package 2A** (`accounts`, `user_identities`, `account_memberships`, `business_units`, `cost_centres`, `teams`, `roles`, `contacts`, `vendor_profiles`, `contracts`, `contract_milestones`, `collaboration_grants`) | **379** | `262` | **`117`** (`117` 2-col + `0` 3-col) | **496** | Composite `(account_id, fk)` for account-scoped targets; single-column FK for `accounts(id)`, `user_identities(id)`, and Hybrid `roles(id)` (`1`) | **379 / 379 `ON DELETE RESTRICT`** |
| **Package 2B** (`property_portfolios`, `sites`, `location_nodes`) | **48** | `0` | **`48`** (`36` 2-col + `12` 3-col) | **108** | Composite `(account_id, site_id)` / `(account_id, portfolio_id)` and same-site `(account_id, site_id, location_node_id)` | **48 / 48 `ON DELETE RESTRICT`** |
| **Package 2C** (`assets`, `work_orders`, `meters`) | **16** | `0` | **`16`** (`8` 2-col + `8` 3-col) | **40** | Composite `(account_id, <fk>)` and same-site `(account_id, site_id, asset_id)` / `(account_id, site_id, meter_id)` | **16 / 16 `ON DELETE RESTRICT`** |
| **Package 2D Internal** (within Tables 1–65) | **96** *(incl. 7 acyclic self-FKs & 12 internal Hybrid-target FKs)* | `12` | **`84`** (`80` 2-col + `4` 3-col) | **184** | Composite `(account_id, <fk>)` & 3-col same-project/same-meter FKs for tenant targets; single-column Hybrid FK + Stage 4 tenant-match trigger for Hybrid targets (incl. T3 `parent_item_id`) | **96 / 96 `ON DELETE RESTRICT`** |
| **Total Package 2D PostgreSQL FKs** | **539** *(incl. 13 Hybrid-target FKs total)* | **`274`** | **`265`** (`241` 2-col + `24` 3-col) | **828** | **539** distinct PostgreSQL FK constraints (**274** single-column + **265** composite) spanning **828** total FK column positions (`274×1 + 241×2 + 24×3`) across **539** unique participating source `(table, column)` pairs (**463** single-FK [`463` participations] + **76** multi-FK [`365` total participations = `76` base + **`+289`** repeated]); **543** `Key / Integrity Strategy` entries contain `\bFK\b` when including the `4` logical-only `Logical ref *(NO DB FK)*` columns on T5 & T7 | **539 / 539 `ON DELETE RESTRICT`** (`0 CASCADE` / `0 SET NULL`) |

> **FK Count Reconciliation & Deletion Policy Notes:**
> - **Distinct PostgreSQL FK Constraint Objects (`539`):** Independently reconciled 1:1 across all 65 table blueprints and all 65 per-table `- FKs:` declarations (`0` duplicate constraints, `0` multi-FK blueprint cells, `0` undeclared constraints, `0` column-vs-clause discrepancies): **274** single-column FK constraints + **265** composite FK constraints (**241** 2-column composite FKs `(account_id, <fk>)` + **24** 3-column composite FKs `(account_id, site_id|project_id|meter_id, <fk>)`, `0` constraints with arity `> 3`) = **539** distinct PostgreSQL `FOREIGN KEY` constraint objects.
> - **Reproducible Source-Column Participation & Position Reconciliation (Distinguishing Unique Source-Column Pairs, Total FK Participations, and Total FK Column Positions):**
>   - **Total FK column positions across all 539 constraints (`828`):** `274 × 1 + 241 × 2 + 24 × 3 = 274 + 482 + 72 = 828` column positions across all actual PostgreSQL FK constraints.
>   - **Unique participating source `(table, column)` pairs (`539`):** Deduplicating every `(table, column)` appearing in any position of the 539 actual PostgreSQL FK constraints yields **539** unique source-column pairs—composed of **463** single-FK source-column pairs (`463` total participations) plus **76** multi-FK shared-prefix source-column pairs (`365` total participations = `76` base participations + **`+289`** repeated participations; each multi-FK pair is counted once as a unique source column, never double-counted):
>     - **`account_id` (`65` unique pairs across all 65 tables = `330` total `account_id` FK participations):**
>       - *59 multi-FK `account_id` source-column pairs (`324` total participations = `59` base + **`+265`** repeated composite-prefix participations):* `T02 (5), T04 (8), T05 (13), T06 (3), T07 (10), T08 (6), T09 (7), T10 (5), T11 (3), T12 (8), T13 (8), T14 (7), T15 (11), T16 (8), T17 (6), T18 (3), T19 (7), T20 (6), T21 (8), T22 (3), T23 (10), T24 (6), T25 (5), T26 (4), T27 (4), T28 (5), T29 (9), T30 (4), T31 (13), T32 (4), T33 (5), T34 (10), T35 (4), T36 (7), T37 (4), T39 (9), T40 (6), T41 (4), T42 (4), T43 (3), T44 (5), T45 (4), T46 (2), T47 (6), T49 (4), T50 (3), T52 (4), T53 (8), T54 (2), T55 (2), T57 (2), T58 (5), T59 (3), T60 (3), T61 (2), T62 (2), T63 (4), T64 (3), T65 (5)` *(sum = `324`; including `T40 energy_interval_readings` with `6` constraints containing `account_id`: `account_id`, `site_id`, `meter_id`, `integration_run_id`, `data_import_job_id`, `original_reading_id`)*.
>       - *6 single-FK `account_id` source-column pairs (`6` participations, `0` repeated):* `T01 (1), T03 (1), T38 (1), T48 (1), T51 (1), T56 (1)`.
>       - *All-table `account_id` total:* `59 + 6 = 65` unique `(table, account_id)` pairs; `324 + 6 = 330` total `account_id` FK participations.
>     - **`site_id` (`14` multi-FK pairs = `34` total participations = `14` base + **`+20`** repeated 3-col composite-prefix participations):** `T04 (3), T05 (3), T07 (3), T08 (2), T10 (2), T14 (2), T16 (2), T21 (2), T29 (3), T31 (3), T33 (2), T34 (3), T39 (2), T40 (2)` *(plus `19` single-FK `site_id` pairs = `33` unique `(table, site_id)` pairs and `53` total `site_id` participations)*.
>     - **`project_id` (`2` multi-FK pairs = `5` total participations = `2` base + **`+3`** repeated 3-col composite-prefix participations):** `T24 (3), T26 (2)` *(plus `5` single-FK `project_id` pairs = `7` unique `(table, project_id)` pairs and `10` total `project_id` participations)*.
>     - **`meter_id` (`1` multi-FK pair = `2` total participations = `1` base + **`+1`** repeated 3-col composite-prefix participation):** `T40 (2)` *(plus `1` single-FK `meter_id` pair on `T39` = `2` unique `(table, meter_id)` pairs and `3` total `meter_id` participations)*.
>     - **Exact reconciliation identity:** `539` unique participating source-column pairs (`463` single-FK + `76` multi-FK) `+ 289` repeated participations by those `76` multi-FK prefix pairs (`265 + 20 + 3 + 1 = 289`, identically matching `241 × 1` from 2-col composites `+ 24 × 2` from 3-col composites `= 289`) **`= 828` total FK column positions** *(equivalently: `463` participations from single-FK pairs `+ 365` participations from multi-FK pairs `= 828`)*. The unique participating source-column pair count (`539`) matches the distinct constraint count (`539`) **not** because each source column participates in only one FK (`76` pairs participate in `2`–`13` FKs), but because every FK constraint has one unique terminal/leaf referencing column (`539` distinct leaf columns) and every reused composite-prefix column (`76` pairs) is already the terminal column of its own FK constraint on that table (`account_id → accounts`, `(account_id, site_id) → sites`, `(account_id, project_id) → projects`, `(account_id, site_id, meter_id) → meters`).
>   - **Distinct column-level entries containing the `\bFK\b` token (`543`, including logical-only references):** Scanning all 1,715 `Key / Integrity Strategy` cells for `\bFK\b` yields **`543`** distinct `(table, column)` entries: the **`539`** actual PostgreSQL FK-participating source-column pairs **plus the `4` logical-only cross-account references** explicitly annotated `Logical ref *(NO DB FK)*` (`T5 inspections.executing_account_id`, `T5 inspections.collaboration_grant_id`, `T7 corrective_actions.executing_account_id`, `T7 corrective_actions.collaboration_grant_id`). Those `4` logical-only references create **no** PostgreSQL FK constraints and are strictly excluded from the `539` constraint count, `828` FK column-position count, and `539` unique PostgreSQL FK participating source-column count.
> - **Deletion Policy Verification (Per Distinct Constraint):** Verified against all **65 / 65** table `- FKs:` constraint clauses (`0` `CASCADE`, `0` `SET NULL`): all **539 / 539 (100%)** distinct PostgreSQL FK constraints enforce **`ON DELETE RESTRICT`**. FacilityFlow is an audited enterprise CAFM/IWMS platform with statutory compliance, financial three-way match, safety/incident, and legal-hold obligations; hard deletion of referenced parents is prohibited in favour of soft-archiving (`archived_at`, `archived_by`) and governed retention disposition (`retention_policies` T46 + `legal_holds` T47).

### 3.4 Directed Graph Acyclicity Audit (Internal & Cross-Package)

Automated depth-first search (DFS) cycle verification across the **65-table Package 2D graph** and the **combined 176-table `Package 2A + 2B + 2C + 2D` dependency graph** (including all **28 upstream forward FKs** from Packages 2A–2C) confirms:

- **Internal Package 2D cross-table cycles:** **`0`** (Strict DAG).
- **Combined Cross-Package (`2A + 2B + 2C + 2D`) cycles:** **`0`** (Strict DAG).
- **Self-Referential FKs (`7`, all cycle-guarded):**
  1. `inspection_template_items.parent_item_id` (T3) — `CHECK (parent_item_id <> id)` + `path_ids`/`depth` trigger.
  2. `inventory_items.substitute_item_id` (T9) — `CHECK (substitute_item_id <> id)`.
  3. `inventory_transactions.reversal_of_id` (T12) — `CHECK (reversal_of_id <> id)` + append-only reversal check.
  4. `project_tasks.parent_task_id` (T24) — `CHECK (parent_task_id <> id)` + `path_ids`/`depth` trigger.
  5. `project_tasks.predecessor_task_id` (T24) — `CHECK (predecessor_task_id <> id)` + same-project DAG trigger.
  6. `energy_interval_readings.original_reading_id` (T40) — `CHECK (original_reading_id <> id)` + same-meter check.
  7. `comments.parent_comment_id` (T65) — `CHECK (parent_comment_id <> id)` + same-entity thread DAG trigger.
- **Four Potential Cycles Deliberately Eliminated by Design:**
  1. **`work_orders [2C] ↔ permits_to_work [T31]`:** Broken by removing starter `permits_to_work.work_order_id` and introducing acyclic bridge `work_order_permits` (T32).
  2. **`inventory_transactions [T12] ↔ goods_receipt_lines [T18]`:** Stock-posting lineage flows strictly one-way from `inventory_transactions.goods_receipt_line_id` → `goods_receipt_lines` (no back-FK on T18).
  3. **`documents [T60] ↔ document_versions [T61]`:** Binary version lineage flows strictly one-way from `document_versions.document_id` → `documents`; `documents` stores scalar `current_version_no` synced by trigger (no `current_version_id` FK).
  4. **`sites [2B] ↔ document_sets [T62]`:** Site handover packs flow strictly one-way via Package 2B `sites.site_document_set_id` → `document_sets` (Table 62 intentionally omits a `site_id` FK back to `sites`; multi-site or secondary links use `document_links` T64).

---

## 4. Source-Field Reconciliation, Semantic Duplicate Consolidation & Batch 2 Defect Closures

### 4.1 Batch 2 Database Audit Defect Closure Register (Package 2D Scope)

| Audit Finding ID | Severity | Defect Summary (Batch 2 Verified Audit) | Package 2D Closure & Target Table(s) | Status |
|---|---|---|---|---|
| **FF-B2-003** | **CRITICAL** | Global `ux_integration_runs_idempotency_key` on `(idempotency_key)` allowed cross-tenant collision / DoS / information leak | Dropped global unique index; replaced with account+endpoint-scoped `ux_integration_runs_account_endpoint_idempotency` on `(account_id, endpoint_id, idempotency_key) WHERE idempotency_key IS NOT NULL` on **`integration_runs` `[T55]`** | **Closed** |
| **FF-B2-006** | **HIGH** | 10 Package 2D child/operational starter tables lacked `account_id` / `organization_id` tenant isolation | Added/backfilled `account_id` on all **10/10** affected tables: **9 non-Hybrid tables** enforce **`NOT NULL account_id`** + composite FKs (`[2]` `inspection_responses` T6, `[3]` `requisition_lines` T14, `[4]` `purchase_order_lines` T16, `[5]` `goods_receipt_lines` T18, `[6]` `visitor_events` T22, `[7]` `project_tasks` T24, `[8]` `workflow_runs` T49, `[9]` `integration_runs` `[T55]`, `[10]` `document_links` T64); **`[1]` `inspection_template_items` (T3)** deliberately retains **nullable `account_id`** to support platform-seeded rows where Hybrid parent `inspection_templates` (T2) has `account_id IS NULL`, with parent-child tenant parity enforced by the Stage 4 `IS NOT DISTINCT FROM` parent-scope trigger | **Closed (10/10)** |
| **FF-B2-011** | **HIGH** | `contracts.compliance_document_set_id` `[2A]` pointed to `document_sets` whose starter `document_ids UUID[]` lacked referential integrity | Target **`document_sets` (T62)** finalized with composite PK/UQ `(account_id, id)` and normalized M:N junction **`document_set_items` (T63)** replacing `document_ids UUID[]` | **Closed** |
| **FF-B2-014** | **HIGH** | Append-only ledger tables carried mutable `updated_at`/`updated_by`/`version` columns contradicting immutability | All **7** Package 2D Append-Only Ledgers (`inventory_transactions` T12, `visitor_events` T22, `energy_interval_readings` T40, `audit_logs` T45, `workflow_run_events` T50, `approval_decisions` T53, `document_versions` T61) strictly omit `updated_at`, `updated_by`, `archived_at`, `archived_by`, `version` and mandate Stage 4 `BEFORE UPDATE OR DELETE` immutability triggers | **Closed (7/7)** |
| **FF-B2-016** | **MEDIUM** | `permits_to_work.rescue_plan` lacked structured evidence link alongside text plan | Preserved Table 31 (`permits_to_work`) retains `rescue_plan TEXT` + `rescue_plan_document_id` → `documents` `[T60]` | **Closed** |
| **FF-B2-017** | **MEDIUM** | Starter `VARCHAR` length/domain gaps on `visitors.visit_purpose`, `permits_to_work.permit_type`, `incidents.incident_type` | Upgraded `visitors.visit_purpose` (`VARCHAR(200)`, T21), `permits_to_work.permit_type` (`VARCHAR(60)` T1 lookup, T31), `incidents.incident_type` (`VARCHAR(50)` T1 lookup, T34) | **Closed** |
| **FF-B2-022** | **MEDIUM** | Hardcoded `'USD'` defaults and `NUMERIC(14,2)` monetary precision insufficient for multi-currency enterprise procurement/projects | Upgraded all **52** monetary/quantity columns to `NUMERIC(20,6)`, standardized **20** ISO 4217 `CHAR(3)` currency columns with **zero `'USD'` defaults**, and added `NUMERIC(18,8)` FX snapshots | **Closed** |
| **FF-B2-023** | **MEDIUM** | Missing audit (`created_at`/`updated_at`/`created_by`/`updated_by`), `version`, and soft-archive columns on child/transactional tables | Standardized audit, optimistic `version`, and `archived_at`/`archived_by` across all 58 mutable/master tables; strictly omitted on all 7 Append-Only Ledgers | **Closed** |
| **FF-B2-024** | **HIGH** | Semantic duplicate columns across starter schema (`corrective_actions`, `visitors`, `projects`, `risk_assessments`, `incident_witnesses`, `incident_actions`, `utility_bills`, `report_definitions`, `audit_logs`, `workflow_definitions`, `documents`) | Consolidated 100% of Package 2D semantic duplicates (see §4.2 register below) | **Closed** |
| **FF-B2-025** | **MEDIUM** | Self-referencing hierarchical/predecessor tables lacked cycle protection | Added `path_ids`/`depth` + `<> id` `CHECK` + Stage 4 DAG cycle triggers across T3, T24, T65 | **Closed** |
| **FF-B2-026** | **MEDIUM** | Duplicate unique index pairs on starter tables (`inspections`, `corrective_actions`, `compliance_obligations`, `inventory_items`, `storerooms`, `purchase_requisitions`, `purchase_orders`, `goods_receipts`, `report_definitions`) | Consolidated into single canonical case-insensitive partial unique indexes `WHERE archived_at IS NULL` per natural code | **Closed** |
| **FF-B2-027** | **MEDIUM** | Unnormalized `UUID[]` array columns (`inspection_templates.asset_class_ids`/`required_skill_ids`, `document_sets.document_ids`) broke referential integrity | Replaced `document_sets.document_ids` with **`document_set_items` (T63)**; replaced template UUID arrays with validated code arrays (`asset_category_codes TEXT[]`, `required_skill_codes TEXT[]`) | **Closed** |
| **FF-B2-028** | **HIGH** | Broken/misplaced self-FKs (`utility_emission_factors.emission_factor_id`, `energy_interval_readings` lineage, `documents.bcp_document_id`) | Removed broken `utility_emission_factors.emission_factor_id` (T38); added valid same-meter `original_reading_id` on `energy_interval_readings` (T40); removed misplaced `documents.bcp_document_id` (T60 — properly owned by `vendor_profiles.bcp_document_id` `[2A]`) | **Closed** |
| **FF-B2-029** | **MEDIUM** | Free-text strings (`cost_centre`, `supplier_id`, `owner_user_id`, `retention_category`) bypassed relational integrity | Upgraded to composite FKs: `cost_centre_id` `[2A]`, `vendor_profile_id` `[2A]`, `*_membership_id` `[2A]`, `retention_policy_id` (T46) | **Closed** |
| **FF-B2-031** | **MEDIUM** | Lack of requester/approver Segregation of Duties (SoD) and verifier independence | Enforced database-level `CHECK` SoD guards on `corrective_actions` (T7), `purchase_orders` (T15), `project_change_requests` (T28), `incident_actions` (T36), and `approval_decisions` (T53) | **Closed** |
| **FF-B2-034** | **MEDIUM** | Missing cross-account collaboration attribution and internal-vs-external visibility isolation | Added logical-reference `executing_account_id` + `collaboration_grant_id` (NO DB FKs) on **T5** (`inspections`) & **T7** (`corrective_actions`); added `executing_account_id` + `collaboration_grant_id` with documented same-account `[2A]` FKs on **T45** (`audit_logs`), **T49** (`workflow_runs`) & **T65** (`comments`); added `visibility` + `is_internal_note` on **T65** and `visibility_scope` (no direct grant column) on **T64** (`document_links`) — with Stage 3 grant/visibility rules in §6.3 | **Closed** |

### 4.2 Semantic Duplicate Consolidation Register (**FF-B2-024**)

| Starter Table | Redundant / Colliding Starter Columns | Canonical Package 2D Resolution |
|---|---|---|
| `corrective_actions` (T7) | `owner_user_id` vs. `action_owner_user_id`; `due_at` vs. `action_due_at` | Consolidated into `owner_membership_id` `[2A]` and `due_at` |
| `visitors` (T21) | `display_name` vs. `full_name`; `company` vs. `visitor_organization`; `expected_at`/`expected_departure_at` vs. `visit_window`/`actual_visit_window` | Consolidated into `full_name`, `visitor_organization`, `expected_arrival_at`, `expected_departure_at`, `actual_arrival_at`, `actual_departure_at` |
| `projects` (T23) | Overlapping schedule/date windows | Normalized cleanly into `baseline_start_on`/`baseline_end_on`, `forecast_start_on`/`forecast_end_on`, `actual_start_on`/`actual_end_on` |
| `risk_assessments` (T29) | Duplicate inherent/residual scoring pairs | Normalized into single canonical inherent (`likelihood`, `consequence`, `score`) and residual (`likelihood`, `consequence`, `score`) columns |
| `incident_witnesses` (T35) / `incident_actions` (T36) | Redundant `witnesses JSONB` / `actions JSONB` blobs on child tables | Dropped JSONB blobs; normalized relational rows are authoritative |
| `utility_bills` (T39) | `account_number` vs. `utility_account_no`; `amount_total` vs. `bill_amount` | Consolidated into `utility_account_no` and `total_amount` (`NUMERIC(20,6)`) |
| `report_definitions` (T42) | `schedule_json` vs. `schedule_config`; rigid `NOT NULL` `period` | Retired both JSON blobs into normalized **`report_schedules` (T43)**; replaced `period` with nullable `default_period_window` & `comparison_period_window` |
| `audit_logs` (T45) | `action` vs. `event_type`; `before_json`/`after_json` vs. `change_payload` | Consolidated into canonical `event_type`, `before_json`, `after_json`, and `changed_fields TEXT[]` |
| `workflow_definitions` (T48) | `version` vs. `workflow_version` collision | Separated business `workflow_revision` from optimistic concurrency `version` |
| `approval_policies` (T51) / `approval_steps` (T52) | `approval_policies.approval_steps JSONB` blob; runtime decision columns conflated in `approval_steps` | Retired JSON blob into relational **`approval_steps` (T52)** templates; extracted immutable runtime decisions into **`approval_decisions` (T53)** |
| `documents` `[T60]` | `version_no` vs. `revision`; `validity_window` vs. discrete expiry checks | Standardized `current_version_no` + `revision_label` + `valid_from` / `valid_until`, backed by append-only **`document_versions` (T61)** |

### 4.3 Cumulative 132-Table Starter Schema Reconciliation (Stage 2 Packages 2A–2D)

Programmatic set-reconciliation against `FacilityFlow_PostgreSQL_Starter_Schema_1a366eb5.txt` (`132` starter `CREATE TABLE` definitions) confirms exact partition completeness:

- **Package 2A:** `20` starter tables → `37` target tables
- **Package 2B:** `12` starter tables → `20` target tables
- **Package 2C:** `46` starter tables → `54` target tables
- **Package 2D:** `54` starter tables → `65` target tables (`54 Modified + 11 Introduced New`)
- **Cumulative Total:** `20 + 12 + 46 + 54 = 132 / 132` starter tables accounted for (**`0` omissions, `0` duplicates/overlaps across packages**) → **`176` cumulative Stage 2 target tables** (`132` modified starter + `44` introduced new).

---

## 5. Cross-Package Dependency Resolution & Optional-Feature Governance

### 5.1 Complete Resolution Matrix — 28 Upstream Reserved Forward FKs (Packages 2A, 2B, 2C → Package 2D)

Every single reserved forward FK deferred from Packages 2A, 2B, and 2C is **CONFIRMED** against a defined Package 2D target table carrying the required `PK (id)` and account-safe `UQ (account_id, id)` (or Hybrid tenant-match trigger for `inspection_templates` T2):

| # | Upstream Package | Upstream Table & Column | Confirmed Package 2D Target | Target # | Integrity Pattern | Resolution Status |
|---:|---|---|---|---:|---|---|
| 1 | Package 2A | `vendor_profiles.bcp_document_id` (T13 `[2A]`) | `facilityflow.documents` | **T60** | Composite `(account_id, bcp_document_id)` → `(account_id, id)` *(closes FF-B2-028)* | **CONFIRMED** |
| 2 | Package 2A | `supplier_qualifications.evidence_document_id` (T15 `[2A]`) | `facilityflow.documents` | **T60** | Composite `(account_id, evidence_document_id)` → `(account_id, id)` | **CONFIRMED** |
| 3 | Package 2A | `supplier_insurance_records.evidence_document_id` (T16 `[2A]`) | `facilityflow.documents` | **T60** | Composite `(account_id, evidence_document_id)` → `(account_id, id)` | **CONFIRMED** |
| 4 | Package 2A | `contracts.compliance_document_set_id` (T29 `[2A]`) | `facilityflow.document_sets` | **T62** | Composite `(account_id, compliance_document_set_id)` → `(account_id, id)` *(closes FF-B2-011)* | **CONFIRMED** |
| 5 | Package 2B | `sites.site_document_set_id` (T3 `[2B]`) | `facilityflow.document_sets` | **T62** | Composite `(account_id, site_document_set_id)` → `(account_id, id)` *(acyclic — T62 omits `site_id`)* | **CONFIRMED** |
| 6 | Package 2B | `location_room_profiles.room_photo_document_id` (T11 `[2B]`) | `facilityflow.documents` | **T60** | Composite `(account_id, room_photo_document_id)` → `(account_id, id)` | **CONFIRMED** |
| 7 | Package 2B | `floor_plans.file_document_id` (T13 `[2B]`) | `facilityflow.documents` | **T60** | Composite `(account_id, file_document_id)` → `(account_id, id)` | **CONFIRMED** |
| 8 | Package 2C | `service_catalogue_items.approval_policy_id` (T4 `[2C]`) | `facilityflow.approval_policies` | **T51** | Composite `(account_id, approval_policy_id)` → `(account_id, id)` | **CONFIRMED** |
| 9 | Package 2C | `service_request_approvals.approval_step_id` (T7 `[2C]`) | `facilityflow.approval_steps` | **T52** | Composite `(account_id, approval_step_id)` → `(account_id, id)` | **CONFIRMED** |
| 10 | Package 2C | `service_request_attachments.document_id` (T9 `[2C]`) | `facilityflow.documents` | **T60** | Composite `(account_id, document_id)` → `(account_id, id)` | **CONFIRMED** |
| 11 | Package 2C | `cleaning_regimes.inspection_template_id` (T17 `[2C]`) | `facilityflow.inspection_templates` | **T2** | Hybrid FK `inspection_template_id` → `(id)` + Stage 4 tenant-match trigger | **CONFIRMED** |
| 12 | Package 2C | `reservation_checkin_events.visitor_id` (T36 `[2C]`) | `facilityflow.visitors` | **T21** | Composite `(account_id, visitor_id)` → `(account_id, id)` | **CONFIRMED** |
| 13 | Package 2C | `reservations.approval_policy_id` (T34 `[2C]`) | `facilityflow.approval_policies` | **T51** | Composite `(account_id, approval_policy_id)` → `(account_id, id)` | **CONFIRMED** |
| 14 | Package 2C | `asset_technical_specs.engineering_document_set_id` (T41 `[2C]`) | `facilityflow.document_sets` | **T62** | Composite `(account_id, engineering_document_set_id)` → `(account_id, id)` | **CONFIRMED** |
| 15 | Package 2C | `asset_warranties.document_id` (T42 `[2C]`) | `facilityflow.documents` | **T60** | Composite `(account_id, document_id)` → `(account_id, id)` | **CONFIRMED** |
| 16 | Package 2C | `asset_financial_records.purchase_order_id` (T43 `[2C]`) | `facilityflow.purchase_orders` | **T15** | Composite `(account_id, purchase_order_id)` → `(account_id, id)` | **CONFIRMED** |
| 17 | Package 2C | `asset_lifecycle_events.document_id` (T46 `[2C]`) | `facilityflow.documents` | **T60** | Composite `(account_id, document_id)` → `(account_id, id)` | **CONFIRMED** |
| 18 | Package 2C | `job_plans.default_risk_assessment_id` (T48 `[2C]`) | `facilityflow.risk_assessments` | **T29** | Composite `(account_id, default_risk_assessment_id)` → `(account_id, id)` | **CONFIRMED** |
| 19 | Package 2C | `work_orders.permit_id` (T50 `[2C]`) | `facilityflow.permits_to_work` | **T31** | Composite `(account_id, permit_id)` → `(account_id, id)` *(acyclic via T32)* | **CONFIRMED** |
| 20 | Package 2C | `work_orders.risk_assessment_id` (T50 `[2C]`) | `facilityflow.risk_assessments` | **T29** | Composite `(account_id, risk_assessment_id)` → `(account_id, id)` | **CONFIRMED** |
| 21 | Package 2C | `work_order_materials.inventory_item_id` (T52 `[2C]`) | `facilityflow.inventory_items` | **T9** | Composite `(account_id, inventory_item_id)` → `(account_id, id)` | **CONFIRMED** |
| 22 | Package 2C | `work_order_materials.storeroom_id` (T52 `[2C]`) | `facilityflow.storerooms` | **T10** | Composite `(account_id, storeroom_id)` → `(account_id, id)` | **CONFIRMED** |
| 23 | Package 2C | `work_order_materials.transaction_id` (T52 `[2C]`) | `facilityflow.inventory_transactions` | **T12** | Composite `(account_id, transaction_id)` → `(account_id, id)` | **CONFIRMED** |
| 24 | Package 2C | `work_order_cost_lines.purchase_order_line_id` (T53 `[2C]`) | `facilityflow.purchase_order_lines` | **T16** | Composite `(account_id, purchase_order_line_id)` → `(account_id, id)` | **CONFIRMED** |
| 25 | Package 2C | `work_order_cost_lines.supplier_invoice_line_id` (T53 `[2C]`) | `facilityflow.supplier_invoice_lines` | **T20** | Composite `(account_id, supplier_invoice_line_id)` → `(account_id, id)` | **CONFIRMED** |
| 26 | Package 2C | `work_order_attachments.document_id` (T54 `[2C]`) | `facilityflow.documents` | **T60** | Composite `(account_id, document_id)` → `(account_id, id)` | **CONFIRMED** |
| 27 | Package 2C | `move_requests.project_id` (T38 `[2C]`) | `facilityflow.projects` | **T23** | Composite `(account_id, project_id)` → `(account_id, id)` | **CONFIRMED** |
| 28 | Package 2C | `move_requests.floor_plan_document_id` (T38 `[2C]`) | `facilityflow.documents` | **T60** | Composite `(account_id, floor_plan_document_id)` → `(account_id, id)` | **CONFIRMED** |

- **Summary:** **28 / 28** upstream forward FKs (`4 [2A]` + `3 [2B]` + `21 [2C]` across **15** distinct Package 2D target tables) **CONFIRMED**; **`0` unresolved cross-package references**.
- **Preserved Internal Reference Verification (Tables 23–41):**
  - `[T7]` → `corrective_actions` (referenced by Table 36 `incident_actions.corrective_action_id`) — **CONFIRMED**.
  - `[T55]` → `integration_runs` (referenced by Table 40 `energy_interval_readings.integration_run_id`) — **CONFIRMED**.
  - `[T58]` → `data_import_jobs` (referenced by Table 40 `energy_interval_readings.data_import_job_id`) — **CONFIRMED**.
  - `[T60]` → `documents` (referenced by Tables 25, 28, 30, 31, 33, 35, 37, 39) — **CONFIRMED**.

### 5.2 Optional-Feature Governance (`contracts` & `business_relationships`)

Consistent with Stage 1 & Package 2A optional-feature governance, **no Package 2D table requires** commercial `contracts`, `contract_milestones`, or cross-account `business_relationships` / `collaboration_grants` to operate for standalone single-account tenants:

| Package 2D Table | Optional Feature Column(s) | Target / Binding Pattern | Nullability / Default | Standalone Behaviour When Feature Unused |
|---|---|---|---:|---|
| `purchase_orders` (T15) | `contract_id` | Composite FK → `contracts` `[2A]` | `NULL` | Ad-hoc / non-contract purchase orders execute normally |
| `supplier_invoices` (T19) | `contract_id` | Composite FK → `contracts` `[2A]` | `NULL` | Standalone PO-backed or non-contract invoices process normally |
| `projects` (T23) | `contract_id` | Composite FK → `contracts` `[2A]` | `NULL` | Internal capital/refurbishment projects execute without commercial contract |
| `project_milestones` (T25) | `contract_milestone_id` | Composite FK → `contract_milestones` `[2A]` | `NULL` | Internal delivery milestones operate independently |
| `inspections` (T5), `corrective_actions` (T7) | `executing_account_id`, `collaboration_grant_id` | **Logical UUID refs (NO DB FK)** — validated via Stage 3 RLS & signed Grant Assertions | `NULL` | Both remain `NULL` for internal same-account operations |
| `audit_logs` (T45), `workflow_runs` (T49), `comments` (T65) | `executing_account_id`, `collaboration_grant_id` | Documented same-account `[2A]` FKs (`accounts(id)` & `(account_id, collaboration_grant_id) → collaboration_grants`) | `NULL` | Both remain `NULL` for internal same-account operations; same-account grant FKs never confer external read access automatically |
| `document_links` (T64) | `visibility_scope` *(no direct grant column)* | Governed `CHECK` (`'internal'`, `'requester_visible'`, `'vendor_visible'`, `'cross_account_shared'`) + Stage 3 active Collaboration Grant Scope evaluation | `'internal'` | Defaults to `'internal'` for standalone single-account tenants |

### 5.3 Stage 4 Polymorphic Entity Target Registry (Batch 2 §4B)

Eight Package 2D tables store governed `(entity_type, entity_id)` polymorphic references: `corrective_actions` (T7, via `source_type`/`source_id`), `audit_logs` (T45), `legal_holds` (T47), `workflow_runs` (T49), `approval_decisions` (T53), `custom_field_values` (T57), `document_links` (T64), and `comments` (T65). In Stage 4 DDL, all eight bind to a shared validation function checking: (1) `entity_type` is registered in an authoritative allowlist of FacilityFlow table keys, and (2) `entity_id` exists within the identical `account_id` (excluding `audit_logs` historical post-archive reads), preventing cross-tenant polymorphic reference spoofing.

---

## 6. Resolved Architectural Decisions, Package 2E Consolidation Amendments & Stage 3–4 Dependencies

### 6.1 Resolved Architectural Decisions

1. **Resolution of the Tables 1–22 Sequence (Preserving Tables 23–41 Verbatim):** The 20 original starter tables for Modules 06–09 plus shared `enterprise_module_lookups` (T1) yielded 21 tables while preserved Module 10 began at Table 23. Rather than renumbering Tables 23–41 or padding an unjustified entity, source verification against Approved Roadmap Milestone 4, Page `4.6.2`, and Workflow 5.4 confirmed that **`inspection_schedules` (Table 4)** — mirroring Package 2C `pm_schedules` (T49 `[2C]`) — is required to separate multi-site/multi-asset recurrence programmes from `Hybrid` checklist templates (`inspection_templates` T2). This naturally anchors `corrective_actions` at exact **`[T7]`** and preserves Tables 23–41 verbatim without modification.
2. **Module 13 Target Architecture vs. Current M1A Prototype Boundary:** `report_schedules` (T43) and `report_export_runs` (T44) are justified by Approved Roadmap **Milestone 9**, Pages `4.13.1`–`4.13.4`, and starter `report_definitions.schedule_json`/`schedule_config` normalization (**FF-B2-024**). Both are explicitly governed as **Milestone 9 target-architecture tables** and are **not implemented in the current M1A prototype**.
3. **Strict Separation of Pure Append-Only Ledgers vs. Post-Terminal Immutable Execution Logs:** Pure event/financial/audit/version streams (`T12 inventory_transactions`, `T22 visitor_events`, `T40 energy_interval_readings`, `T45 audit_logs`, `T50 workflow_run_events`, `T53 approval_decisions`, `T61 document_versions`) are classified **`Append-Only Ledger`** (zero `updated_at`/`updated_by`/`archived_at`/`archived_by`/`version`, strict `BEFORE UPDATE OR DELETE` trigger). State-transitioning job/run headers (`T44 report_export_runs`, `T49 workflow_runs`, `T55 integration_runs`, `T58 data_import_jobs`) are classified **`Mutable Business`** with Stage 4 **post-terminal immutability triggers**, avoiding impossible `UPDATE` contradictions during `queued → running → completed` transitions.
4. **Acyclic Document Versioning (`documents` [T60] + `document_versions` [T61]):** To eliminate circular FKs and preserve pure append-only immutability on `document_versions`, `documents` stores scalar `current_version_no` + denormalized latest-binary metadata synchronized via Stage 4 `AFTER INSERT` trigger on `document_versions`, and malware scanning completes in staging before immutable version commit.
5. **Template vs. Runtime Decision Separation in Approvals:** Starter `approval_steps` conflated reusable step templates with runtime decision timestamps/comments. Package 2D restricts `approval_steps` (T52) strictly to configured policy step templates (satisfying `[2C]` `service_request_approvals.approval_step_id`) and introduces append-only `approval_decisions` (T53) with database-enforced SoD.

### 6.2 Package 2E Consolidation & Multi-Currency Amendments

Package 2E (Schema Consolidation & Cross-Package Integration Audit) shall incorporate the following verified Package 2D inputs:

1. **Amendment `2E-MC-04` — Package 2D ISO 4217 Multi-Currency Register (`20` columns across `15` distinct tables, `0` `'USD'` defaults):**
   - `inventory_items.currency_code` (T9), `inventory_balances.currency_code` (T11), `inventory_transactions.currency_code` & `reporting_currency_code` (T12), `purchase_requisitions.currency_code` (T13), `requisition_lines.currency_code` (T14), `purchase_orders.currency_code` & `reporting_currency_code` (T15), `purchase_order_lines.currency_code` (T16), `supplier_invoices.currency_code` & `reporting_currency_code` (T19), `supplier_invoice_lines.currency_code` (T20), `projects.currency_code` (T23), `project_budget_lines.currency_code` & `reporting_currency_code` (T26), `project_change_requests.currency_code` (T28), `utility_tariffs.currency_code` (T37), `utility_bills.currency_code` & `reporting_currency_code` (T39), `approval_policies.currency_code` (T51).
   - Package 2E will cross-check all `20` Package 2D currency columns alongside Packages 2A, 2B, and 2C currency columns against the canonical `currency_codes` / `fx_rates` reference standard.
2. **Amendment `2E-GOV-01` — Cross-Package `retention_policy_code` Binding:** Package 2E will reconcile all `retention_policy_code VARCHAR` columns defined in Packages 2A–2D against `retention_policies.policy_code` (T46) and confirm consistent Stage 4 retention-job lookup rules.
3. **Amendment `2E-DAG-01` — Full 176-Table Integrated Schema Graph:** Package 2E will consolidate all `37 [2A] + 20 [2B] + 54 [2C] + 65 [2D] = 176` target tables into the unified Stage 2 Master Entity & Dependency Register, confirming zero cycles and 100% forward-FK resolution across all four packages.

### 6.3 Stage 3 (RLS & Security) & Stage 4 (Physical DDL, Triggers & Partitioning) Dependencies

- **Stage 3 (Security & RLS Architecture) Must Specify:**
  - Exact RLS policies for all **8 `Hybrid` tables** (`account_id IS NULL` platform-read + `account_id = current_account_id()` tenant write, zero tenant mutation of `NULL` rows).
  - Insert-only / admin-read RLS policies for all **7 `Append-Only Ledger` tables** (`T12, T22, T40, T45, T50, T53, T61`).
  - Restricted PII/medical/legal projection policies on `visitors` (T21, hashed `identity_document_token` only), `incidents` (T34, `restricted_data_json`), `legal_holds` (T47), `integration_endpoints` (T54, `auth_reference` vault key only), and `documents` `[T60]` (`classification` + `scan_status = 'clean'` download gate).
  - **Table-Specific Cross-Account Attribution & Grant-Scoped Access Rules (preserving the distinction between same-account grant-registry FKs and cross-account business-record access):**
    - **`inspections` (T5) & `corrective_actions` (T7) — Logical-Reference Grant Validation:** Because `executing_account_id` and `collaboration_grant_id` on T5 and T7 are logical UUID references with no DB FKs, Stage 3 RLS and API middleware must enforce fail-closed validation against active, non-expired `collaboration_grants` (`[2A]`) matching the owning `account_id`, `site_id`, and entity scope whenever a partner account reads or updates delegated inspections/actions.
    - **`audit_logs` (T45) & `workflow_runs` (T49) — Attribution & Owning-Account-Only Visibility:** Although T45 and T49 store `executing_account_id` and `collaboration_grant_id` with documented same-account `[2A]` FKs for forensic attribution, **external execution attribution MUST NOT automatically grant external read access** to `audit_logs` or `workflow_runs`. Both tables remain strictly owning-account-only under Stage 3 RLS (partner accounts never query the client's audit ledger or internal workflow engine runs).
    - **`comments` (T65) — Grant-Scoped Comment Visibility:** Stage 3 RLS must combine `collaboration_grant_id` (same-account grant-registry FK) with `visibility` and `is_internal_note` so external partners operating under an active grant can read/post strictly `'vendor_visible'` or `'cross_account_shared'` comments within their granted entity scope and are unconditionally blocked from `'internal'` notes.
    - **`document_links` (T64) & `documents` `[T60]` — Visibility-Scope & Grant-Scope Authorisation (No Direct `collaboration_grant_id` Column):** `document_links` (T64) governs sharing via `visibility_scope` (and carries no direct `collaboration_grant_id` column), and `documents` `[T60]` carries no direct attribution columns. Stage 3 RLS and API assertions must authorise cross-account document reads exclusively when `document_links.visibility_scope IN ('vendor_visible', 'cross_account_shared')`, an active Collaboration Grant Scope covers the linked `(account_id, site_id, entity_type, entity_id)`, and `documents.classification` + `scan_status = 'clean'` permit download.
    - **Architectural Separation Preserved:** Direct composite FKs `(account_id, collaboration_grant_id) → collaboration_grants(account_id, id)` on T45, T49, and T65 validate same-account grant-registry integrity only; cross-account business-record access never relies on cross-account DB FKs and is always enforced fail-closed by Stage 3 RLS and signed API Collaboration Grant Assertions.
- **Stage 4 (Physical DDL & Trigger Implementation) Must Implement:**
  - `BEFORE UPDATE OR DELETE` immutability triggers on all **7 Append-Only Ledgers** and post-terminal immutability triggers on **4 execution logs** (`T44, T49, T55, T58`).
  - Hybrid tenant-match triggers on all **13 Hybrid-target single-column FK constraints** (`T3.template_id`, `T3.parent_item_id`, `T4.template_id`, `T5.template_id`, `T6.template_item_id`, `T39.emission_factor_id`, `T43.report_definition_id`, `T44.report_definition_id`, `T49.workflow_definition_id`, `T52.workflow_definition_id`, `T52.approver_role_id`, `T60.retention_policy_id`, `T62.retention_policy_id`), including the **`IS NOT DISTINCT FROM` parent-scope trigger on `inspection_template_items` (T3)** enforcing `NEW.account_id IS NOT DISTINCT FROM parent.account_id` for both platform-seeded (`NULL`) and account-custom (`NOT NULL`) checklists.
  - Reusable Stage 4 enterprise lookup validation trigger function (`facilityflow.fn_validate_enterprise_lookup_code`) attached to all **24 lookup-coded business columns** registered in §6.3.1 below.
  - Monthly RANGE partitioning DDL for high-volume ledgers `energy_interval_readings` (T40) and `audit_logs` (T45) using composite partition PK `(id, reading_timestamp)` / `(id, occurred_at)`.
  - Atomic stock-posting trigger (`inventory_transactions` T12 → `inventory_balances` T11) and `document_versions` (T61) → `documents` `[T60]` current-metadata sync trigger.
  - Shared polymorphic `(account_id, entity_type, entity_id)` existence validation registry (Batch 2 §4B).

#### 6.3.1 Reusable Stage 4 Enterprise Lookup Validation Mechanism & 24-Column Registry (`enterprise_module_lookups` T1)

To preserve extensibility without adding 24 redundant single-purpose lookup tables or rigid foreign keys that break platform-template overrides, Stage 4 implements a single reusable validation trigger helper `facilityflow.fn_validate_enterprise_lookup_code(p_account_id UUID, p_domain VARCHAR, p_code VARCHAR)` wired via `BEFORE INSERT OR UPDATE` triggers across all **24 lookup-coded business columns** (18 tables, 20 `lookup_domain` values):

1. **Exact Domain Match:** Resolves only against rows in `facilityflow.enterprise_module_lookups` (T1) where `lookup_domain = p_domain` and `lower(lookup_code) = lower(p_code)`.
2. **Account-Specific Override Precedence & Active-State Check:**
   - When `p_account_id IS NOT NULL`, check for a tenant-specific row matching `(account_id = p_account_id, lookup_domain = p_domain, lower(lookup_code) = lower(p_code))` first. If an account-specific row exists, it takes strict precedence: the write succeeds **only if** that account-specific row has `status = 'active' AND archived_at IS NULL` (an account marking its override `inactive`/`archived` blocks new assignment even if a platform baseline code exists).
   - If no account-specific override exists for `(p_account_id, p_domain, lower(p_code))`, fall back to the platform-seeded baseline row (`account_id IS NULL`), succeeding **only if** `status = 'active' AND archived_at IS NULL`.
   - When `p_account_id IS NULL` (platform-seeded template rows on Hybrid tables `T2 inspection_templates` and `T59 knowledge_articles`), validate **strictly** against active platform-seeded lookup rows (`account_id IS NULL AND status = 'active' AND archived_at IS NULL`).
3. **Cross-Tenant Private-Code Isolation:** Lookup rows belonging to any other tenant (`account_id IS NOT NULL AND account_id <> p_account_id`) are never matched or assignable.
4. **New-Assignment Enforcement & Historical Readability:** Validation fires on `INSERT` (whenever `NEW.<col> IS NOT NULL`) and on `UPDATE` **only when `NEW.<col> IS DISTINCT FROM OLD.<col>`** (and `NEW.<col> IS NOT NULL`). Inactive or archived codes cannot be newly assigned, while existing historical records referencing subsequently deactivated/archived codes remain fully readable and updatable on unrelated columns.

| # | Table # | Target Table (`facilityflow.*`) | Lookup-Coded Column | Column Type & Nullability | Table Scope Mode | Registered `lookup_domain` (T1) |
|---:|---:|---|---|---|---|---|
| 1 | T2 | `inspection_templates` | `category` | `VARCHAR(60) NOT NULL` | `Hybrid` | `'inspection_category'` |
| 2 | T8 | `compliance_obligations` | `category` | `VARCHAR(60) NOT NULL` | `Account-Scoped` | `'compliance_category'` |
| 3 | T9 | `inventory_items` | `category` | `VARCHAR(80) NOT NULL` | `Account-Scoped` | `'inventory_category'` |
| 4 | T9 | `inventory_items` | `unit_of_measure` | `VARCHAR(24) NOT NULL` | `Account-Scoped` | `'inventory_uom'` |
| 5 | T9 | `inventory_items` | `purchase_uom` | `VARCHAR(24) NULL` | `Account-Scoped` | `'inventory_uom'` |
| 6 | T9 | `inventory_items` | `issue_uom` | `VARCHAR(24) NULL` | `Account-Scoped` | `'inventory_uom'` |
| 7 | T12 | `inventory_transactions` | `reason_code` | `VARCHAR(60) NULL` | `Account-Scoped` *(Append-Only)* | `'inventory_reason_code'` |
| 8 | T14 | `requisition_lines` | `unit_of_measure` | `VARCHAR(24) NOT NULL` | `Account-Scoped` | `'inventory_uom'` |
| 9 | T16 | `purchase_order_lines` | `unit_of_measure` | `VARCHAR(24) NOT NULL` | `Account-Scoped` | `'inventory_uom'` |
| 10 | T20 | `supplier_invoice_lines` | `variance_reason` | `VARCHAR(60) NULL` | `Account-Scoped` | `'invoice_variance_reason'` |
| 11 | T21 | `visitors` | `visitor_type` | `VARCHAR(40) NOT NULL` | `Account-Scoped` | `'visitor_type'` |
| 12 | T23 | `projects` | `project_type` | `VARCHAR(40) NOT NULL` | `Account-Scoped` *(Preserved)* | `'project_type'` |
| 13 | T23 | `projects` | `funding_source_code` | `VARCHAR(60) NULL` | `Account-Scoped` *(Preserved)* | `'funding_source'` |
| 14 | T23 | `projects` | `procurement_strategy` | `VARCHAR(60) NULL` | `Account-Scoped` *(Preserved)* | `'procurement_strategy'` |
| 15 | T25 | `project_milestones` | `gate_type` | `VARCHAR(40) NULL` | `Account-Scoped` *(Preserved)* | `'milestone_gate_type'` |
| 16 | T26 | `project_budget_lines` | `cost_category` | `VARCHAR(40) NOT NULL` | `Account-Scoped` *(Preserved)* | `'project_cost_category'` |
| 17 | T29 | `risk_assessments` | `hazard_category` | `VARCHAR(60) NOT NULL` | `Account-Scoped` *(Preserved)* | `'hazard_category'` |
| 18 | T29 | `risk_assessments` | `hazard_code` | `VARCHAR(60) NULL` | `Account-Scoped` *(Preserved)* | `'hazard_code'` |
| 19 | T31 | `permits_to_work` | `permit_type` | `VARCHAR(60) NOT NULL` | `Account-Scoped` *(Preserved)* | `'permit_type'` |
| 20 | T33 | `emergency_plans` | `emergency_type` | `VARCHAR(40) NOT NULL` | `Account-Scoped` *(Preserved)* | `'emergency_type'` |
| 21 | T34 | `incidents` | `incident_type` | `VARCHAR(50) NOT NULL` | `Account-Scoped` *(Preserved)* | `'incident_type'` |
| 22 | T59 | `knowledge_articles` | `category_code` | `VARCHAR(60) NOT NULL` | `Hybrid` | `'knowledge_category'` |
| 23 | T60 | `documents` | `document_type_code` | `VARCHAR(60) NOT NULL` | `Account-Scoped` | `'document_type'` |
| 24 | T64 | `document_links` | `relationship_code` | `VARCHAR(60) NOT NULL` | `Account-Scoped` | `'document_relationship'` |

*(Coverage verification: `24 / 24` lookup-coded columns across `18` tables cover `20 / 20` `lookup_domain` values declared in Table 1 `enterprise_module_lookups` with zero unused or unregistered domains.)*

---

## 7. Design-Level Static Verification Audit & Formal User-Review Approval Stop Gate

### 7.1 Design-Level Static Verification Summary

> **Verification Boundary Disclaimer:** All checks below are **design-level static specification verifications** executed against the Package 2D schema blueprint document and approved Stage 1 / Packages 2A–2C / Batch 2 Audit specifications. **No physical PostgreSQL DDL has been executed, and no physical database constraint, RLS policy penetration test, or trigger execution test has been performed in Stage 2**; physical execution testing is formally deferred to **Stage 3 (RLS/Security)** and **Stage 4 (DDL, Migrations & Automated Verification)**.

| Check # | Static Verification Criterion | Verified Result | Status |
|---:|---|---|---|
| 1 | Preserved Tables 23–41 continuity & numbering | Tables 23–41 (Groups D5–D7: Modules 10, 11, 12) retained intact verbatim with exact original numbering | **PASS** |
| 2 | Target table inventory & blueprint card 1:1 parity | **65 / 65** rows in §1.3 match `#### Table 1:` through `#### Table 65:` (`0` gaps, `0` duplicates, **1,715** columns) | **PASS** |
| 3 | Original 132-table starter schema partition | `20 [2A] + 12 [2B] + 46 [2C] + 54 [2D] = 132 / 132` (`0` omissions, `0` cross-package overlaps; `11` purely new in 2D) | **PASS** |
| 4 | Five primary scope classifications + Hybrid variant | `65 Account-Scoped` (`57 None` + `8 Hybrid`); `0` Account-Root / Extension / Platform-Global / Control-Plane | **PASS** |
| 5 | Lifecycle class & append-only hygiene | `36 Controlled Master`, `22 Mutable Business`, `7 Append-Only Ledger` (`0` mutable/soft-archive columns on all 7 ledgers) | **PASS** |
| 6 | Preserved internal cross-references (`[T7]`, `[T55]`, `[T58]`, `[T60]`) | `T7 = corrective_actions`, `T55 = integration_runs`, `T58 = data_import_jobs`, `T60 = documents` — 100% exact match | **PASS** |
| 7 | Upstream reserved forward FK resolution (`2A + 2B + 2C → 2D`) | **28 / 28** forward FKs (`4 [2A]` + `3 [2B]` + `21 [2C]` across `15` targets) CONFIRMED; `0` unresolved | **PASS** |
| 8 | FK deletion policy & multi-currency standard | **539 / 539 (100%)** distinct PostgreSQL FK constraints (**274** single-column + **265** composite [`241` 2-col + `24` 3-col]; **828** total FK column positions; **539** unique participating source `(table, column)` pairs [`463` single-FK pairs (`463` participations) + `76` multi-FK prefix pairs (`365` total participations = `76` base + `+289` repeated, including `330` total `account_id` participations = `324` across 59 multi-FK pairs incl. `T40 (6)` + `6` across 6 single-FK pairs); `539 + 289 = 828`]; **543** `Key / Integrity Strategy` entries contain `\bFK\b` once the `4` logical-only `Logical ref *(NO DB FK)*` columns on T5 & T7 are included) enforce `ON DELETE RESTRICT` across all `65 / 65` table `- FKs:` clauses (`0 CASCADE`, `0 SET NULL`); `20` ISO 4217 currency columns across `15` distinct tables, `0` `'USD'` defaults | **PASS** |
| 9 | Graph acyclicity (internal `[2D]` & combined `[2A–2D]`) | Automated DFS confirms **`0` internal cycles** and **`0` combined cross-package cycles** (`7` self-FKs cycle-guarded) | **PASS** |
| 10 | Batch 2 defect closures, lookup registry & optional-feature governance | **FF-B2-003** closed (`T55`), **10/10 FF-B2-006** `account_id` backfills (`9` non-Hybrid `NOT NULL` + `1` Hybrid nullable `T3` with `IS NOT DISTINCT FROM` parent trigger), **FF-B2-011/014/024/028/034** closed, **24/24** T1 lookup columns registered (§6.3.1), `4/4` contract FKs nullable | **PASS** |

### 7.2 Formal User-Review & Approval Stop Gate

- **Current Status:** **Package 2D COMPLETE — Awaiting Formal User Review and Approval.**
- **Authoritative Stop Rule:** Work **STOPS HERE**. Do **not** begin **Package 2E** (Stage 2 Consolidation & Integrated Audit), do **not** proceed to Stage 3 (RLS/Security) or Stage 4 (Physical SQL/Migrations), and do **not** provision Supabase or modify application code until the user formally reviews and approves this completed Package 2D specification.
- **Sign-Off Checklist for Reviewer:**
  - [ ] Confirm **65-table Package 2D target inventory** (`54 Modified Starter + 11 Purely New`) and exact `132/132` cumulative starter reconciliation.
  - [ ] Confirm `inspection_schedules` (Table 4) resolution preserving existing Tables 23–41 verbatim.
  - [ ] Confirm Module 13 Milestone 9 target-architecture boundary (`report_schedules` T43, `report_export_runs` T44 — not active in M1A prototype).
  - [ ] Confirm closure of **CRITICAL FF-B2-003** (`integration_runs` `[T55]`), **10/10 FF-B2-006** backfills, **FF-B2-011/014/024/028**, and **28/28** upstream forward FKs.
  - [ ] Authorise progression to **Package 2E (Stage 2 Schema Consolidation & Cross-Package Verification)**.


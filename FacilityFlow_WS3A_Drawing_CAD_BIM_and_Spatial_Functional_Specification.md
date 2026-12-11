# FacilityFlow — Workstream 3A Functional Specification: Drawing-Centric CAFM, As-Builts and Spatial Information

---

## 1. Document Control & Traceability Header

| Field | Value |
|---|---|
| **Document ID** | `FF-WS3A-SPEC-001` |
| **Document Version** | `v1.0` |
| **Document Status** | `Draft for Functional Review` |
| **Workstream / Domain** | Workstream 3 — **Domain `3A`**: Drawing-Centric CAFM, As-Builts and Spatial Information (Batch 1) |
| **Primary FacilityFlow Module** | **Module 02 — Portfolio & Location Management** *(Shared Cross-Module Spatial Viewer & Drawing Service serving Modules 02, 03, 04, 05, 06, 10, 11, 12)* |
| **Authoritative Plan & Baselines** | `Plan v0.4` · `Register v1.0` (`169` IDs) · `Matrix v1.2` · `Package 2B` & `Package 2D` (Locked Stage 2 `213`-table baseline) · `Stage 3 v1.6` *(Draft for Technical Review — Not Yet Approved)* · `No-Code Assessment v3.0` |
| **Primary `LEG-*` IDs Owned** | `LEG-CAD-01`, `LEG-CAD-02`, `LEG-CAD-03`, `LEG-CAD-04` (`4` primary IDs) |
| **Secondary / Interfacing `LEG-*` IDs** | `LEG-SPC-01`, `LEG-SPC-03`, `LEG-AST-05`, `LEG-OPS-03`, `LEG-CMP-03`, `LEG-CMP-04`, `LEG-UTL-02`, `LEG-PLT-02`, `LEG-PLT-03` |
| **Related Open Decisions** | Phase 1: `OD-08`, `OD-03`, `OD-07`, `OD-10`, `OD-17`, `OD-20` · New Workstream 3: `FD-DEC-001`, `FD-DEC-002`, `FD-DEC-003`, `FD-DEC-004`, `FD-DEC-005` |
| **Runtime Verification Status** | **`Not Verified`** *(Zero CAD/BIM viewer, floor-plan editor, tile pipeline, or backend spatial API exists in `src/`; `/app/locations/:locationId/floor-plan` renders `PlannedFeaturePage.tsx`)* |
| **Date Created / Updated** | `2026-12-11` |
| **Governance Boundary** | Pre-database functional specification only. Does **not** authorize Stage 2 schema changes, SQL/DDL execution, application code edits, commercial viewer procurement, Stage 3 approval, or Stage 4 start. |

---

## 2. Domain Purpose & Scope

### 2.1 Domain Purpose

Domain `3A` specifies FacilityFlow's **drawing-centric CAFM, As-Built drawing register, multi-discipline MEP coupling, and interactive spatial information service**. Rather than treating floor plans as static PDF attachments buried in a file folder, Domain `3A` anchors facility drawings directly to FacilityFlow's canonical 5-level location hierarchy (`Building → Floor → Zone → Space → Room`) and links spatial geometry (`2B-T14 spatial_map_features`) to operational database records — spaces, rooms, MEP plant/equipment assets, meters, work orders, preventive maintenance schedules, permits to work, inspections, incidents, and (subject to `OD-03`) workplace furniture/equipment.

A core legacy pillar (`LEG-CAD-01`, `LEG-PLT-02`) is **ease of use without CAD expertise**: FM managers, technicians, space planners, safety officers, and authorized client users must view, search, toggle layers, inspect asset/space context, and initiate operational actions directly from a web or mobile browser without installing desktop CAD/BIM software.

### 2.2 In-Scope Capabilities

1. **As-Built Drawing Register & Revision Governance (`LEG-CAD-02`):** Uploading, classifying, versioning, reviewing, publishing, superseding, and archiving floor plans and discipline drawings tied to `2B-T03 sites` and `2B-T06 location_nodes` via `2D-T60..T61` document storage.
2. **Coordinate Calibration & Multi-Discipline Coupling (`LEG-CAD-03`):** Referencing MEP and life-safety discipline sheets (Architectural As-Built base, HVAC, Electrical, Plumbing, Fire & Life Safety, Security/Access, IT/ELV, Structural) to a common floor coordinate origin, unit, and scale so layers align cleanly and toggle interactively.
3. **Interactive Drawing-Centric Viewer & Spatial Explorer (`LEG-CAD-01`):** Browser-based pan/zoom, layer/discipline visibility controls, room/asset search and focus, hover/click attribute drawers, side-by-side revision comparison, and print/export of governed drawing snapshots.
4. **Spatial Feature Mapping & Equipment/Workplace Context (`LEG-CAD-04`):** Creating, editing, carrying forward, and validating polygons (zones, spaces, rooms, fire compartments) and point/polyline pins (equipment assets, meters, emergency devices, and optional furniture/workplace assets per `OD-03`) in `2B-T14 spatial_map_features`.
5. **Dynamic Operational Overlays & Spatial Action Launch (`LEG-CAD-01`, `LEG-CAD-04`):** Projecting real-time read-only status indicators (open Work Orders, overdue PPMs, active Permits to Work / LOTO zones, open Incidents, Space Reservations, Condition Grades) onto floor plans and launching context-aware create/detail flows.
6. **Non-Destructive Field Redline / Markup Proposal (`FD-DEC-003` — Conditional):** Allowing field staff to flag physical discrepancies on a separate draft markup overlay without modifying the published As-Built master drawing.

### 2.3 Explicit Out-of-Scope Boundaries

- **Native Authoritative CAD/BIM Authoring:** FacilityFlow is **not** a replacement for AutoCAD, Revit, or Bentley MicroStation authoring suites. Native source drafting continues in specialist CAD/BIM tools; FacilityFlow ingests, converts, registers, couples, views, and links drawings to CAFM records.
- **Parallel Location or Asset Master Ownership:** Domain `3A` **never** creates or owns an independent building/floor hierarchy (owned by `3I` in `2B-T02..T12`) or an independent asset register (owned by `3B` in `2C-T18..T27`).
- **Silent Asset Relocation Bypass:** Moving an asset pin across rooms or floors in the Floor Plan Studio **never** silently bypasses Domain `3B` controlled Asset Transfer approvals (`LEG-AST-06`).
- **Unapproved Commercial Viewer Procurement:** Specific proprietary viewer SDKs or cloud-only conversion vendors are **not** selected in this specification; vendor/format options remain governed by `OD-08` and must preserve three-deployment-model portability (Shared Cloud, Dedicated Cloud, On-Premise).

---

## 3. Legacy & User Requirements Covered

### 3.1 Primary Legacy Requirements (`Register v1.0`)

| `LEG-*` ID | Legacy Requirement Title | Source Provenance | Workstream 3 Status | Child Functional IDs |
|---|---|---|---|---|
| `LEG-CAD-01` | Drawing-Centric Exchange | Pastebin `P01` (Pillar 2), `P11` | `Specified — Partial` (`OD-08`, `FD-DEC-002..004`) | `FD-3A-01`, `FD-3A-05`, `FD-3A-08`, `FD-3A-10`, `FD-3A-11` |
| `LEG-CAD-02` | As-Builts Register & Floor Plans | Pastebin `P03` (`As-Builts`), `P05` | `Specified — Partial` (`OD-08`, `FD-DEC-001`, `FD-DEC-002`) | `FD-3A-02`, `FD-3A-03` |
| `LEG-CAD-03` | MEP & Infrastructure Drawing Coupling | Pastebin `P05` | `Specified — Partial` (`OD-08`, `FD-DEC-001`, `FD-DEC-003`) | `FD-3A-04`, `FD-3A-09`, `FD-3A-12` |
| `LEG-CAD-04` | Spatial Context for Equipment & Workplace Assets | Pastebin `P05` (`space, furniture, computers`, equipment) | `Specified — Partial` (`OD-03`, `OD-08`, `FD-DEC-005`) | `FD-3A-06`, `FD-3A-07`, `FD-3A-08`, `FD-3A-11` |

### 3.2 Child Functional Design Requirements (`FD-3A-01`–`FD-3A-12`)

| Child ID | Parent `LEG-*` | Functional Requirement Statement |
|---|---|---|
| `FD-3A-01` | `LEG-CAD-01` | Render published floor plans and linked spatial features interactively in standard web and mobile browsers with zero client-side CAD software dependency, delivering pan, zoom, coordinate readout, measurement, search, and selection drawers. |
| `FD-3A-02` | `LEG-CAD-02` | Maintain a governed As-Built Drawing Register linked to `2B-T03 sites`, `2B-T06 location_nodes`, and `2D-T60..T61 documents/document_versions` with malware scan gate (`scan_status = 'clean'`), conversion validation, maker-checker publication review, and `legal_hold` retention protection. |
| `FD-3A-03` | `LEG-CAD-02` | Enforce atomic revision supersession (`draft → under_review → published → superseded → archived`) guaranteeing at most one `is_current_published = TRUE` drawing per `(location_node_id, discipline)` while preserving historical revision snapshots and carrying forward mapped `2B-T14` features with explicit alignment review status (`FD-DEC-002`). |
| `FD-3A-04` | `LEG-CAD-03` | Couple multi-discipline MEP and life-safety drawings (Architectural As-Built base + HVAC, Electrical, Plumbing, Fire & Life Safety, Security, ELV/IT) to the authoritative floor base plan using shared coordinate origin, unit, scale, and registration transform (`FD-DEC-001`), enabling independent layer/discipline toggling and opacity control. |
| `FD-3A-05` | `LEG-CAD-01` | Project live, permission-filtered operational overlays dynamically onto drawings (Open Work Orders, Overdue PPMs, Active Permits to Work/LOTO zones, Open Incidents, Condition Grades, Space Occupancy/Reservations) without duplicating transient operational state into `2B-T14`. |
| `FD-3A-06` | `LEG-CAD-04` | Bind spatial polygons and point/polyline markers (`2B-T14`) to canonical `location_nodes`, `assets`, and (pending `FD-DEC-005`/`OD-03`) meters and workplace/furniture records, enabling direct context-aware actions from any selected feature (View Profile, Raise WO, Log Service Request, View Asset History, Inspect Meter). |
| `FD-3A-07` | `LEG-CAD-04` | Synchronize spatial pins bidirectionally with Domain `3B` asset relocations/disposals and Domain `3I` location hierarchy changes so moved assets trigger `relocated_pending_repin` alerts and disposed/archived entities drop from active operational views without corrupting historical revisions. |
| `FD-3A-08` | `LEG-CAD-01`, `LEG-CAD-04` | Enforce server-side `account_id` isolation, site scope, role permissions, short-lived signed tile/download URLs, and scoped cross-account `collaboration_grants` (`2A-T35..T37`) across every drawing metadata query, vector tile fetch, spatial feature list, and hover tooltip. |
| `FD-3A-09` | `LEG-CAD-03` | Enforce discipline-level `record_classification` access controls so sensitive overlays (e.g., Security/CCTV/Access Control, restricted plantrooms) are invisible in layer lists, APIs, and exports to unprivileged users while the base architectural floor plan remains accessible. |
| `FD-3A-10` | `LEG-CAD-01` | Enforce optimistic concurrency (`version`) on spatial geometry edits and idempotency keys on drawing publication and bulk feature import/carry-forward operations. |
| `FD-3A-11` | `LEG-CAD-01`, `LEG-CAD-04` | Support viewport bounding-box (`bbox_min_x/y..bbox_max_x/y`) progressive feature loading, marker clustering, and mobile touch navigation on dense floor plans (500+ spaces, 1,200+ assets). |
| `FD-3A-12` | `LEG-CAD-03` | *(Conditional on `FD-DEC-003`)* Provide a non-destructive field redline/markup workflow (`draft → submitted → reviewed → incorporated / rejected`) that captures field-discovered As-Built discrepancies separately from authoritative `2B-T13`/`2B-T14` records. |

---

## 4. Functional Capabilities & Sub-Capabilities

| Capability Group | Sub-Capabilities | Linked `LEG-*` |
|---|---|---|
| **4.1 As-Built Drawing Lifecycle & Register** | Drawing upload & metadata intake; malware scan & format validation; server-side conversion to portable 2D tiles/vector layers; revision numbering & approval workflow; atomic supersession & historical read-only archive; `legal_hold` & retention lock. | `LEG-CAD-02` |
| **4.2 Coordinate Calibration & MEP Discipline Coupling** | Base Architectural plan designation; scale/origin/bounds/georeference calibration; multi-discipline overlay registration (`HVAC`, `Electrical`, `Plumbing`, `Fire & Life Safety`, `Security`, `IT/ELV`, `Structural`); per-discipline layer tree visibility & opacity; revision diff slider/overlay. | `LEG-CAD-03` |
| **4.3 Spatial Feature Authoring (`Floor Plan & Map Studio`)** | Polygon drawing/editing for Zones, Spaces, Rooms, Fire Compartments; point/polyline placement for Assets, Meters, Safety Equipment, and optional Furniture (`OD-03`); automatic centroid & bounding-box computation; unpinned-asset / unmapped-space reconciliation queue; revision carry-forward & alignment sign-off. | `LEG-CAD-02`, `LEG-CAD-04` |
| **4.4 Interactive Drawing-Centric Operations & Navigation** | Zero-CAD browser viewer (pan, zoom, measure distance/area, search & zoom-to-feature); dynamic operational status layers (WO, PPM, PTW/LOTO, Incidents, Space Utilization, Condition Heatmaps); side-drawer entity inspector; one-click pre-populated operational actions (`Raise WO`, `Log Request`, `Open Asset`, `Open Space`). | `LEG-CAD-01`, `LEG-CAD-04` |
| **4.5 Governed Field Redlines & Print/Snapshot Export** | Conditional field markup/redline submission & GIS review (`FD-DEC-003`); watermarked PDF/PNG snapshot export including active layers, legend, revision stamp, timestamp, and security classification footer. | `LEG-CAD-01`, `LEG-CAD-03` |

---

## 5. User Personas, Roles & External Parties

| Role / Persona | Primary Spatial Activities | Permitted Actions | Key Restrictions |
|---|---|---|---|
| **GIS / BIM / CAD Specialist** | Upload As-Built & MEP drawings, calibrate coordinates, author/adjust `2B-T14` polygons & pins, review carry-forward alignment & field redlines. | Create/edit draft `2B-T13` & `2B-T14`; submit for publication; manage discipline layers. | Cannot self-approve publication if maker-checker SoD (`2F-T19`) is active; cannot edit financial or HR data. |
| **Location Admin / Space Manager** | Approve & publish floor plans, map spaces/rooms (`2B-T06`), reconcile area discrepancies, inspect utilization overlays. | Approve/publish drawings (when distinct from uploader); map `location_node_id` polygons; view space & move layers. | Cannot modify `2C-T19` asset master lifecycle or view `TPL-07F` finance data. |
| **FM Manager / Supervisor / Planner** | Navigate portfolio/building/floor drawings, inspect MEP layers, view open WO/PPM/PTW/Condition overlays, dispatch work spatially. | Read published drawings across assigned sites; toggle operational layers; launch WO/PPM/Inspection creation; export watermarked snapshots. | Read-only on master drawing geometry; restricted overlays governed by `record_classification`. |
| **Field Technician (Internal)** | Locate rooms, isolation valves, electrical panels, and plant on smartphone/tablet; view asset specs; submit optional redlines (`FD-DEC-003`). | Read published plans for assigned sites; focus asset/room pins; open linked O&M docs; create draft redlines (if enabled). | Cannot edit master `2B-T13`/`2B-T14`; cannot view Restricted Security overlays unless explicitly granted. |
| **HSE / Fire & Compliance Officer** | Inspect Fire & Life Safety compartmentation, assembly points, fire-asset pins, active PTW/LOTO isolation zones, and incident locations. | Read Fire/Life Safety & Safety overlays; view PTW/Incident spatial heatmaps; place/audit compliance flags via `3H`/`3R`. | Cannot alter published Architectural base geometry. |
| **Employee / Workplace Occupant (Portal)** | Locate meeting rooms, desks, amenities, and report faults by clicking a space on the simplified architectural floor plan (`LEG-PLT-02`). | Read simplified public/internal Architectural layer only (`record_classification = 'internal'`/`'public'`). | Strictly blocked from MEP plant overlays, Security overlays, internal WO cost/technician notes, and non-public zones. |
| **External Contractor / Vendor (Federated via `2A-T35..T37`)** | View specific site/floor MEP drawings required to execute contracted maintenance or capital works. | Read-only access strictly scoped by `collaboration_grant_scopes` (`2A-T36`) to authorized sites & disciplines; short-lived signed tile URLs. | Zero access to ungranted sites, Security drawings, other vendors' WOs, or commercial/financial fields; all access stamped with `executing_account_id` + `collaboration_grant_id`. |

---

## 6. Core Domain Entities, Objects & Relationships (Reconciled Against Stage 2)

| Logical Object | Authoritative Stage 2 Table(s) | Key Relationships & Cardinality | Stage 2 Sufficiency Assessment |
|---|---|---|---|
| **Site Spatial Envelope** | `2B-T03 sites` (`67` cols) | `1` Site : `N` Location Nodes (`2B-T06`), `N` Floor Plans (`2B-T13`). Uses `latitude`, `longitude`, `geofence_radius_m`, `site_boundary_geojson`, `measurement_system`. | **Sufficient (`DB-0`)** for site-level geographic context. |
| **Canonical Location Node** | `2B-T06 location_nodes` (`59` cols) + `2B-T07..T11` level profiles | `5`-level hierarchy (`Building → Floor → Zone → Space → Room`). Uses `fire_compartment_code`, `hvac_zone_ref`, `security_zone_ref`, `elevation_m`, `qr_identifier`. | **Sufficient (`DB-0`)** as single authoritative spatial hierarchy anchor. |
| **Drawing / Floor Plan Revision** | `2B-T13 floor_plans` (`26` cols) | `N` Floor Plans : `1` `location_node_id` (typically Floor or Building); `1` `file_document_id` (`2D-T60`). Stores `revision`, `source_format`, `coordinate_system`, `coordinate_unit`, `drawing_origin_json`, `scale_ratio`, `bounds_json`, `georeference_transform_json`, `is_current_published`, `status`, `published_at`, `published_by_membership_id`, `legal_hold`. | **Partial — `DB-2` Candidate (`FD-DEC-001`)**: Lacks explicit `discipline_code` (Arch/HVAC/Elec/Plumb/Fire/Security), `drawing_purpose` (As-Built/Record/Redline), `sheet_number`, `base_floor_plan_id` (coupling MEP overlays to base As-Built), and `conversion_status` / `render_artifact_document_id`. |
| **Drawing Binary & Immutable Version** | `2D-T60 documents` (`30` cols), `2D-T61 document_versions` (`16` cols, `TPL-10`) | `1` `2B-T13` revision references `2D-T60`/`2D-T61` (`storage_key`, `checksum_sha256`, `mime_type`, `file_size_bytes`, `scan_status`). | **Sufficient (`DB-0` + `DB-3` storage/conversion adapter)** for source files and derived tile bundles. |
| **Spatial Map Feature (Polygon/Pin/Polyline)** | `2B-T14 spatial_map_features` (`26` cols) | `N` Features : `1` `floor_plan_id` (`2B-T13`); optional `location_node_id` (`is_primary_for_location`), optional `asset_id` (`2C-T19`). Stores `feature_type`, `layer_key`, `label`, `planar_geometry_json`, `bbox_min_x/y`, `bbox_max_x/y`, `centroid_x/y`, `properties_json`, `status`. | **Partial — `DB-2` Candidate (`FD-DEC-002`, `FD-DEC-005`)**: Lacks `alignment_review_status` / `carried_from_feature_id` for revision carry-forward, and lacks nullable typed FKs `meter_id` / `custom_entity_record_id` if direct meter/furniture pins are confirmed. |
| **Drawing Layer Configuration *(Proposed)*** | *Not in Stage 2 (`DB-2` candidate `floor_plan_layers` per `FD-DEC-001`)* | `N` Layers : `1` `floor_plan_id` — stores CAD layer name, discipline tag, default visibility, colour/opacity, and `record_classification` override. | **Missing — `DB-2` Candidate** (evaluated in Workstream 5). |
| **Field Redline / Markup *(Conditional)*** | *Not in Stage 2 (`DB-2` candidate `floor_plan_markups` per `FD-DEC-003`)* | `N` Markups : `1` `floor_plan_id` — stores non-destructive geometry annotation, note, photo `document_id`, reporter, review status, and linked WO/Project ID. | **Conditional — `DB-2` Candidate** (only if `FD-DEC-003` Option B approved). |

---

## 7. End-to-End Workflows & State Transitions

### 7.1 As-Built & Discipline Drawing Lifecycle (`2B-T13.status`)

```
[draft] ──(upload clean file + conversion succeeded + calibrated)──▶ [under_review]
   │                                                                      │
   ├──(discarded before publication)──▶ [archived]                        ├──(rejected w/ comments)──▶ [draft]
   │                                                                      │
   └──(conversion failed: diagnostic state held inside draft)             ▼
                                                                    [published] (is_current_published = TRUE)
                                                                          │
                                                    (newer revision published for same floor+discipline)
                                                                          ▼
                                                                    [superseded] (is_current_published = FALSE, read-only)
                                                                          │
                                                      (retention elapsed & legal_hold = FALSE)
                                                                          ▼
                                                                    [archived] (read-only historical record)
```

**Workflow Steps:**
1. **Intake & Upload:** GIS Specialist selects target `site_id` + `location_node_id` (Floor/Building), selects discipline (`FD-DEC-001`), enters revision label (`Rev A`, `Rev B`, etc.), and uploads source drawing to `2D-T60`/`2D-T61`.
2. **Malware Scan & Server-Side Conversion (`DB-3`):** Asynchronous worker (`2F-T34 execution_job_queue`) scans binary (`2D-T60.scan_status`) and converts source CAD/BIM/PDF into portable browser vector/tile artifacts + extracted layer list.
3. **Coordinate Calibration & Feature Mapping:** Specialist defines `coordinate_system`, `coordinate_unit`, `scale_ratio`, `drawing_origin_json`, and `bounds_json` (or registers MEP overlay against the published base Architectural plan). For superseding revisions, system executes automatic feature carry-forward (`FD-DEC-002`) flagging polygons/pins as `Carried Forward — Unverified` until reviewed.
4. **Submission & Maker-Checker Review:** Specialist submits revision (`draft → under_review`). Reviewer (distinct user if `2F-T19` SoD active) inspects visual overlay diff against prior revision and checks area/unmapped warnings.
5. **Atomic Publication:** On approval, server executes a single atomic transaction: sets prior published revision for `(location_node_id, discipline)` to `superseded` (`is_current_published = FALSE`), promotes new revision to `published` (`is_current_published = TRUE`, `published_at`, `published_by_membership_id`), updates active spatial links, and writes immutable `2D-T45 audit_logs`.

### 7.2 Interactive Spatial Operation Flow (Browse → Select → Act)

1. User opens `/app/locations/:locationId/floor-plan` (or navigates from Location Explorer `4.2.3`, Space Profile `4.3.2`, or Asset Profile `4.4.2`).
2. Viewer fetches published base plan + permitted discipline overlays via RLS-checked API and renders vector tiles via short-lived signed URLs.
3. User searches a room/asset or clicks a polygon/pin; side drawer loads live authoritative metadata from `2B-T06`, `2B-T10..T11`, or `2C-T19` plus permission-filtered open operational counts (`3C`, `3D`, `3H`, `3R`).
4. User selects an action (`Raise Work Order`, `Log Service Request`, `View Asset Profile`, `Inspect Meters`, or optional `Submit Redline`), launching the target module route pre-populated with exact `site_id`, `location_node_id`, and `asset_id`.

---

## 8. Business Rules, Calculations, Validation & Invariants

| Rule ID | Category | Deterministic Rule / Invariant |
|---|---|---|
| `BR-3A-01` | Hierarchy Anchor | Every `2B-T13 floor_plans` record MUST reference an active `site_id` (`2B-T03`) and `location_node_id` (`2B-T06`) belonging to the exact same `account_id` and `site_id`. |
| `BR-3A-02` | Single Published Active Plan | At most **one** `2B-T13` revision may hold `is_current_published = TRUE` per `(account_id, location_node_id, discipline)` at any instant. Supersession MUST be atomic. |
| `BR-3A-03` | Malware & Conversion Publish Gate | Transition `draft → under_review` and `under_review → published` is strictly blocked unless `2D-T60.scan_status = 'clean'` AND server-side conversion succeeded cleanly. |
| `BR-3A-04` | Published Immutability | Once `2B-T13.status` reaches `published` or `superseded`, `file_document_id`, `revision`, and `scale_ratio` are immutable; updates require creating a new revision. |
| `BR-3A-05` | Spatial Feature Same-Site Integrity | Any `2B-T14 spatial_map_features` row referencing `location_node_id` or `asset_id` MUST verify `target.account_id == floor_plan.account_id` AND `target.site_id == floor_plan.site_id`. Cross-site pinning is strictly prohibited. |
| `BR-3A-06` | Primary Location Polygon Uniqueness | For a given `floor_plan_id` and `location_node_id`, at most one active `2B-T14` polygon may have `is_primary_for_location = TRUE`. |
| `BR-3A-07` | Geometry & Bounding-Box Calculation | Server validates planar GeoJSON/polygon closure (non-self-intersecting closed ring for polygons, valid coordinates within `bounds_json`) and deterministically computes `bbox_min_x`, `bbox_min_y`, `bbox_max_x`, `bbox_max_y`, `centroid_x`, and `centroid_y` on save. |
| `BR-3A-08` | Area Variance Advisory | When a primary room/space polygon is saved on a calibrated floor plan (`scale_ratio` + `coordinate_unit` set), system calculates geometric polygon area and compares it against `2B-T10.usable_area_m2` / `2B-T11.usable_area_m2`, surfacing a non-blocking variance warning if discrepancy exceeds the account-configured tolerance (e.g., `5%`) without silently overwriting commercial lease areas. |
| `BR-3A-09` | MEP Overlay Registration | A non-Architectural discipline sheet (`HVAC`, `Electrical`, `Plumbing`, `Fire`, etc.) cannot be published as an interactive overlay until aligned to an active published Architectural base plan for the same `location_node_id` (`FD-DEC-001`). |
| `BR-3A-10` | No Silent Asset Transfer | Dragging an asset pin onto a different Room polygon inside Floor Plan Studio MUST NOT silently overwrite `2C-T19.location_node_id`; if the destination room differs from the asset's registered location, UI prompts either an authorized same-floor location correction (`3B` with mandatory `reason` → `2C-T21`) or launches a controlled Asset Transfer (`LEG-AST-06`). |
| `BR-3A-11` | Legal Hold & Retention | No `2B-T13` floor plan or underlying `2D-T60`/`2D-T61` document version with `legal_hold = TRUE` may be deleted or purged by automated retention jobs. |

---

## 9. Exceptions, Edge Cases, Failure Recovery & Idempotency

| Scenario | System Behaviour & Recovery Mechanism |
|---|---|
| **Infected / Unscanned CAD Upload** | File is quarantined (`2D-T60.scan_status = 'infected'`); signed URL generation is blocked; conversion worker skips job; Admin receives clear alert and must upload a clean file. |
| **Corrupt DWG/IFC or Conversion Timeout** | `2F-T34 execution_job_queue` retries up to `max_attempts` with exponential backoff; on terminal failure writes `2F-T33 automation_dead_letters`, marks draft `conversion_failed` with structured diagnostics, leaves prior published revision untouched, and supports idempotent retry. |
| **Oversized CAD Files / Unpurged XREFs** | Upload enforces account/deployment-tier max file size and warns if external CAD references (XREFs) are unresolved during conversion so missing geometry is detected before publication. |
| **Partial Geometry Shift on `Rev B` Supersession** | Carry-forward flags every polygon/pin as `Carried Forward — Unverified`; if a room was demolished or split in `Rev B`, orphan features appear in an explicit "Unresolved Carry-Forward Queue" rather than silently disappearing. |
| **Multi-Floor / Mezzanine / External Site Plant** | Mezzanines map to their own `Floor` node in `2B-T06`; external site plant/utilities (transformers, underground tanks, car parks) map to a Site-level or Building-level site-plan `2B-T13` record using `2B-T03.site_boundary_geojson` / `georeference_transform_json`. |
| **Concurrent Geometry Editing** | Every `2B-T13` and `2B-T14` update requires optimistic lock `version`; stale commits fail with `409 OPTIMISTIC_LOCK_CONFLICT` and preserve the earlier saved change. |
| **Idempotent Publish & Bulk Feature Import** | Publication endpoints and bulk CAD-layer-to-space import jobs require client `idempotency_key` so retries never create duplicate `published` flags or duplicate `2B-T14` polygons. |

---

## 10. Screens, Views, Navigation & Cross-Module Entry/Exit Points

All routes below are verified directly against `src/config/routes.ts` (`74` registered routes). Currently **100%** of M02/M03/M04 routes render `PlannedFeaturePage.tsx`.

| Blueprint Page Code | Registered Route (`src/config/routes.ts`) | Role in Domain `3A` | Current App Status (`src/`) | Key Entry / Exit Deep Links (`buildRoute` / `RecordLink`) |
|---|---|---|---|---|
| `4.2.3` | `/app/locations` (`Location Explorer`) | Tree + workspace explorer; displays embedded interactive Floor Plan preview pane whenever a Building/Floor/Space node is selected. | Placeholder (`PlannedFeaturePage.tsx`) | Opens `/app/locations/:locationId/floor-plan` in full studio mode. |
| `4.2.4` | `/app/locations/:locationId` (`Location Profile`) | Location detail tabs include **Drawings & As-Builts** tab listing published & historical `2B-T13` revisions and discipline overlays for the node. | Placeholder (`PlannedFeaturePage.tsx`) | Launches `/app/locations/:locationId/floor-plan` and downloads signed source files. |
| `4.2.6` | `/app/locations/:locationId/floor-plan` (`Floor Plan & Map Studio`) | **Primary Domain `3A` Workspace:** Full-screen interactive viewer + authoring studio (upload/revision drawer, discipline/layer switcher, operational overlay toggles, polygon/pin tools, entity inspector, revision compare). | Placeholder (`PlannedFeaturePage.tsx`) | Deep-links out to `/app/spaces/:spaceId`, `/app/assets/:assetId`, `/app/work-orders/new`, `/app/work-orders/:workOrderId`, `/app/requests/new`, `/app/safety/permits`, `/app/energy/meters`. |
| `4.3.2` | `/app/spaces/:spaceId` (`Space Profile`) | Displays mini-map zoomed to the Space's primary `2B-T14` polygon (`is_primary_for_location = TRUE`). | Placeholder (`PlannedFeaturePage.tsx`) | Clicking "Open on Floor Plan" routes to `/app/locations/:locationId/floor-plan` focused on `:spaceId`. |
| `4.4.2` | `/app/assets/:assetId` (`Asset Profile`) | Displays Asset's spatial pin on its floor plan in Location & Spatial tab; flags `relocated_pending_repin` if asset moved in `3B`. | Placeholder (`PlannedFeaturePage.tsx`) | Clicking "Locate on Drawing" opens `/app/locations/:locationId/floor-plan` focused on `:assetId`. |
| `4.5.7` | `/app/work-orders/:workOrderId` (`WO Detail`) | Displays contextual read-only floor-plan locator showing affected Room/Asset and nearby isolation valves/fire equipment. | Placeholder (`PlannedFeaturePage.tsx`) | Read-only spatial drawer; launches full viewer if user holds M02 view privilege. |

---

## 11. Field-Level Functional Data Dictionary

### 11.1 Drawing / Floor Plan Revision (`2B-T13 floor_plans` + Proposed `FD-DEC-001` Extensions)

| Attribute | Stage 2 Status | Type / Domain | Req? | Validation / Business Rule | Sensitivity / FLS |
|---|---|---|---|---|---|
| `id`, `account_id`, `site_id`, `location_node_id` | Existing (`2B-T13`) | UUID FKs | Yes | Same-account & same-site hierarchy invariant (`BR-3A-01`). | `TPL-07` RLS |
| `file_document_id` | Existing (`2B-T13`) | UUID FK → `2D-T60` | Yes | Must point to clean (`scan_status = 'clean'`) document version before publish. | `TPL-07` + signed URL |
| `revision` | Existing (`2B-T13`) | Text (e.g. `Rev A`, `2.0`) | Yes | Unique per `(account_id, location_node_id, discipline, revision)`; immutable once published. | Standard |
| `title` | Existing (`2B-T13`) | Text | Yes | Human-readable sheet title (e.g., `Tower A — Level 03 Architectural As-Built`). | Standard |
| `source_format` | Existing (`2B-T13`) | Enum/Code | Yes | Governed format list pending `OD-08` (`DWG`, `DXF`, `RVT`, `IFC`, `SVG`, `PDF`, `PNG`). | Standard |
| `coordinate_system`, `coordinate_unit` | Existing (`2B-T13`) | Code (`planar`, `EPSG:*`, `mm`/`m`/`ft`) | Yes | Required before calibrated area/distance calculation or MEP alignment. | Standard |
| `drawing_origin_json`, `scale_ratio`, `bounds_json`, `georeference_transform_json` | Existing (`2B-T13`) | JSONB / Numeric | Cond. | `scale_ratio > 0`; `bounds_json` defines valid min/max extents; required before publish. | Standard |
| `is_current_published`, `status`, `published_at`, `published_by_membership_id` | Existing (`2B-T13`) | Boolean / Enum / Timestamp / UUID | Yes | Atomic single active published plan per floor+discipline (`BR-3A-02`). | Server-controlled |
| `legal_hold`, `archived_at`, `version` | Existing (`2B-T13`) | Boolean / Timestamp / Int | Yes | Retention hold blocks deletion; `version` enforces optimistic locking. | Governance |
| `discipline_code`, `drawing_purpose`, `sheet_number`, `base_floor_plan_id`, `conversion_status` | **Proposed `DB-2` (`FD-DEC-001`)** | Code / Text / UUID FK | Cond. | Enables multi-discipline MEP coupling (`Arch`, `HVAC`, `Elec`, `Plumb`, `Fire`, `Sec`, `IT`) to base As-Built plan; not yet in locked Stage 2. | `record_classification` gates sensitive disciplines |

### 11.2 Spatial Map Feature (`2B-T14 spatial_map_features` + Proposed `FD-DEC-002`/`FD-DEC-005` Extensions)

| Attribute | Stage 2 Status | Type / Domain | Req? | Validation / Business Rule | Sensitivity / FLS |
|---|---|---|---|---|---|
| `id`, `account_id`, `site_id`, `floor_plan_id` | Existing (`2B-T14`) | UUID FKs | Yes | Must match parent `floor_plan`'s `account_id` and `site_id`. | `TPL-07` RLS |
| `location_node_id`, `is_primary_for_location` | Existing (`2B-T14`) | UUID FK / Boolean | Cond. | Max 1 primary polygon per `(floor_plan_id, location_node_id)` (`BR-3A-06`). | `TPL-07` |
| `asset_id` | Existing (`2B-T14`) | UUID FK → `2C-T19` | Cond. | Must belong to same `account_id` & `site_id` (`BR-3A-05`). | `TPL-07` |
| `feature_type`, `layer_key`, `label` | Existing (`2B-T14`) | Enum / Text | Yes | `polygon`, `point`, `polyline`, `zone_boundary`; `layer_key` ties feature to toggleable discipline layer. | Standard |
| `planar_geometry_json`, `bbox_min_x/y`, `bbox_max_x/y`, `centroid_x/y` | Existing (`2B-T14`) | JSONB / Numeric | Yes | Validated geometry; server-calculated bounding box & centroid for spatial queries. | Standard |
| `properties_json`, `status`, `version` | Existing (`2B-T14`) | JSONB / Enum / Int | Yes | Visual styling overrides & status (`active`, `relocated_pending_repin`, `inactive`). | Standard |
| `alignment_review_status`, `carried_from_feature_id` | **Proposed `DB-2` (`FD-DEC-002`)** | Enum / UUID FK | Cond. | Tracks revision carry-forward verification (`unverified`, `verified`, `orphaned`). | Standard |
| `meter_id`, `custom_entity_record_id` | **Proposed `DB-2` (`FD-DEC-005`)** | Nullable UUID FKs | Cond. | Typed spatial links for meters (`2C-T28`) and furniture/specialist Custom Entities (`2F-T26`). | `TPL-07` |

---

## 12. Search, Filtering, Saved Views, Sorting & Bulk Actions

- **Drawing Register Search & Filters:** Search by `title`, `revision`, `sheet_number`, `site_id`, Building/Floor hierarchy, `discipline_code`, `status` (`draft`, `under_review`, `published`, `superseded`, `archived`), and `is_current_published`.
- **In-Viewer Spatial Search:** Instant search across mapped rooms, spaces, assets (`asset_tag`, `name`), and meters on the current floor (or cross-floor within the building), automatically panning, zooming, and pulsing the target feature.
- **Saved Spatial Views:** Users may save preferred filter/layer combinations (e.g., "Electrical + Active PTW + Open WOs") via `saved_views` / `saved_view_shares` (`2C-T07..T08`) scoped strictly within their `account_id` and role permissions.
- **Bulk Operations:** (a) Bulk CAD-layer-to-Space polygon import with dry-run name/code matching preview against `2B-T06 location_nodes`; (b) Bulk carry-forward verification sign-off on `Rev B` supersession; (c) Bulk unpinned-asset placement queue filtered by Floor/Room.

---

## 13. Mobile & Field-User Behaviour (`LEG-PLT-03`, `OD-17`)

- **Responsive Breakpoints (`useViewportTier`):**
  - **Desktop (`>=1024px`):** Split workspace — collapsible left tree/layer switcher, central interactive canvas, right contextual entity/action drawer.
  - **Tablet (`768px–1023px`):** Full-bleed touch canvas with floating layer toolbar and slide-over bottom/right inspector drawer (supports stylus for optional redline markup).
  - **Smartphone (`<768px`):** Mobile-first simplified touch viewer (`pinch-to-zoom`, two-finger pan, single-tap pin selection, sticky search bar, bottom sheet for room/asset details and "Raise WO" / "View Asset" quick buttons). Full CAD polygon authoring is desktop/tablet only (`read + focus + optional redline` on smartphone).
- **Offline Caching Boundary (`OD-17`):** Initial responsive web mode requires live connectivity for signed tile fetches and real-time operational overlays. If offline mobile field execution is approved under `OD-17` (Workstream `3G`), pre-fetched encrypted read-only floor-plan vector tiles for a technician's assigned work-order sites may cache locally with explicit TTL expiry, immediate purge on sign-out/revocation, and queued redline sync upon reconnect.

---

## 14. Integration, Import/Export, External Service & Portability Boundaries

- **Three-Deployment-Model Portability (`Deployment Architecture v1.0`):** Every CAD/BIM conversion worker, tile renderer, and object storage adapter MUST run identically across **Shared Cloud**, **Dedicated Cloud**, and **On-Premise** (including air-gapped networks) with **zero mandatory reliance on a cloud-only proprietary SaaS viewer**.
- **Format & Conversion Options (`OD-08` — No Vendor Hardcoded):**
  - *Tier 1 (Portable 2D Vector/Raster Baseline):* `SVG`, vector `PDF`, `DXF`, `PNG/JPEG` via self-hostable conversion pipeline (`2F-T34 execution_job_queue` worker) outputting standard vector tiles / GeoJSON overlays.
  - *Tier 2 (AutoCAD `DWG` / BIM `IFC` / `RVT`):* Requires explicit `OD-08` decision on self-hosted open-source/commercial converter licensing (e.g., ODA/IFC processing service vs. commercial SDK) before implementation.
- **Document & Binary Storage Boundary:** Source drawings and derived tiles persist through the enterprise Storage Adapter backed by `2D-T60`/`2D-T61` metadata (`checksum_sha256`, `scan_status`). Direct public bucket URLs are strictly prohibited.
- **External Integrations (`OD-07`):** Optional inbound webhook/API ingestion from Enterprise EDMS / BIM Common Data Environments (CDEs) pushes new As-Built revisions strictly into `draft` status (never auto-publishing without FacilityFlow malware scan, calibration, and approval).

---

## 15. Notifications, Reminders, Escalations & Audit Events

| Trigger Event | Recipients | Audit Record Written |
|---|---|---|
| Drawing revision uploaded / conversion failed | Uploader, GIS Specialist | `2D-T45 audit_logs` (`drawing.uploaded`, `drawing.conversion_failed`) |
| Drawing submitted for publication review | Assigned Approver(s) (`2D-T52`) | `2D-T45` + `2D-T53 approval_decisions` |
| Drawing published / superseded | Site FM Manager, Space Manager, GIS Team | `2D-T45` (`drawing.published`, `drawing.superseded`) + immutable `published_at`/`published_by_membership_id` |
| Asset relocated in `3B` invalidating active floor-plan pin | GIS Specialist / Location Admin | `2D-T45` (`spatial.pin_flagged_relocated`) |
| Unverified carry-forward features overdue after publication | GIS Specialist | Reminder notification via `2F-T36` |
| Restricted drawing viewed/exported or SoD violation blocked | Security Admin (on violation) | `2D-T45` (`drawing.restricted_access`, `drawing.sod_blocked`) |

---

## 16. Security, Tenant Isolation, RBAC, FLS, SoD & Stage 3 `v1.6` RLS Implications

- **Account vs. Real-Property Tenant Discipline:** All drawings and spatial features are isolated strictly by **`account_id`** (SaaS account boundary). Occupier/lessee organisations (`tenant_id` in `2B-T15`) never define database tenant isolation; occupier-facing portal views expose only spaces leased/allocated to that occupier with `record_classification = 'internal'/'public'`.
- **Stage 3 `v1.6` RLS Alignment (Protected Draft — Not Modified Here):**
  - `2B-T13 floor_plans` & `2B-T14 spatial_map_features`: **`TPL-07`** (Hierarchy-Scoped — enforces `account_id`, site scope, role permission, and `record_classification`).
  - `2D-T60 documents`, `2D-T62..T64`: **`TPL-07`**; `2D-T61 document_versions`: **`TPL-10`** (Append-Only Ledger — zero UPDATE/DELETE).
- **Stage 3 `v1.6` Security Deltas to Review in Workstream 6:**
  1. **Signed Tile & Source Drawing URL Security:** Vector tile endpoints and source CAD download endpoints MUST enforce server-side session + `account_id` + site + `record_classification` + `collaboration_grant` validation before minting short-lived signed URLs (preventing leaked-URL replay across accounts or revoked users).
  2. **Discipline Classification Gating:** Any proposed `floor_plan_layers` table or proposed `discipline_code` column on `2B-T13` requires RLS/policy predicates on `record_classification` so Security/Fire-restricted overlays cannot leak via tile APIs or feature search.
  3. **Conditional `floor_plan_markups` RLS:** If `FD-DEC-003` Option B is approved, `floor_plan_markups` requires `TPL-07` + author-draft-edit / reviewer-transition guards.
  4. **Cross-Account Federation (`2A-T35..T37`):** Federated contractors accessing drawings MUST have `collaboration_grant_scopes` (`2A-T36`) explicitly checked per site and discipline, with `executing_account_id` + `collaboration_grant_id` logged on access.
  5. **Maker-Checker SoD (`2F-T19`):** Drawing publication reviewer MUST NOT be the same `user_id` who uploaded or modified the draft revision when SoD is enabled for the account.

---

## 17. No-Code Capability Boundaries (Locked 10 Mandatory + 2 Supporting)

| No-Code Capability | Governed Use in Domain `3A` | Hard Guardrail (Non-Configurable Core) |
|---|---|---|
| **1. Visual Form Builder (`2F-T22`)** | Customize drawing intake metadata fields (e.g., consultant name, drawing pack ref, BIM LOD) and optional redline form fields. | Cannot remove mandatory `site_id`, `location_node_id`, `file_document_id`, `revision`, or `scan_status` gates. |
| **2. Page & Layout Builder (`2F-T23`)** | Configure role-specific Floor Plan Studio side-drawer tabs and Location Profile summary cards. | Cannot disable `RouteGuard` or expose restricted overlays to unauthorized roles. |
| **3. Workflow Designer (`2D-T48..T53`)** | Configure drawing publication approval chains (single-stage vs. multi-stage engineering/HSE sign-off) and redline triage flows. | Cannot bypass malware scan gate, coordinate calibration check, or `2F-T19` SoD rules. |
| **4. Business Rules Engine (`2F-T29`)** | Define area variance warning thresholds (`BR-3A-08`), mandatory discipline tags by building class, or auto-routing of redlines by discipline. | Cannot override `BR-3A-02` (single active published plan) or `BR-3A-05` (same-site pin invariant). |
| **5. Automation Builder (`2F-T30..T34`)** | Trigger notifications on As-Built supersession, create drawing-update tasks when a capital project closes (`3I`), or alert GIS when assets relocate (`3B`). | Runs asynchronously through portable `2F-T34` queue with causation depth & retry limits. |
| **6. Custom Entity Builder (`2F-T25..T28`)** | Support specialist spatial registers (e.g., Furniture inventory or Key/Lock cylinders pending `OD-03`/`OD-04`) pinned via `FD-DEC-005`. | Custom Entities never replace canonical `2B-T06 location_nodes` or `2B-T13 floor_plans`. |
| **7. Report & Dashboard Designer** | Build drawing completeness dashboards (% of floors with published As-Builts, unmapped spaces, unpinned critical assets, overdue redlines). | Enforces `TPL-07` RLS and classification filters on every dataset. |
| **8. Permissions Configuration (`2F-T14..T19`)** | Assign drawing upload, calibration, publication approval, and restricted-discipline view rights per role/permission set. | Server-side RLS & privilege gates remain authoritative. |
| **9. Configuration Publishing (`2F-T02..T10`)** | Draft, validate, publish, and roll back drawing metadata forms, rules, and layer templates safely. | Config-only rollback never deletes or alters published `2B-T13` drawings or `2B-T14` geometry. |
| **10. Multi-Tenant Configuration (`2F-T11..T13`)** | Account-specific drawing discipline catalogues and area tolerances inherited from platform templates with controlled overrides. | Zero cross-account metadata or drawing leakage. |
| *Supporting: List & View / Document & Notification Templates* | Saved drawing registers/layer presets; watermarked PDF snapshot headers/footers & review alert templates (`2F-T35..T36`). | Watermark classification & revision stamps remain enforced on restricted exports. |

---

## 18. Stage 2 Database Reconciliation & Provisional Database Impact (`DB-0`–`DB-4`)

*All proposals below are strictly pre-database candidates for Workstream 5 review. Zero SQL/DDL is authored or approved here.*

| Candidate ID | Provisional Class | Existing Stage 2 Table(s) Inspected | Gap / Rationale | Proposed Workstream 5 Action |
|---|---|---|---|---|
| `DB-3A-01` | **`DB-0`** | `2B-T03 sites`, `2B-T06..T12`, `2D-T60..T64`, `2D-T45..T47` | Canonical 5-level location hierarchy, immutable document versioning, audit logs, and legal holds already satisfy `3A` structural needs. | No schema change. |
| `DB-3A-02` | **`DB-2` Candidate** | `2B-T13 floor_plans` (`26` cols) | Lacks `discipline_code`, `drawing_purpose`, `sheet_number`, `base_floor_plan_id`, `conversion_status`, and `render_artifact_document_id` required for `LEG-CAD-02` / `LEG-CAD-03` multi-discipline MEP coupling (`FD-DEC-001`). | Evaluate controlled Stage 2 BCR adding columns + partial unique index per `(account_id, location_node_id, discipline_code) WHERE is_current_published = TRUE` + optional `floor_plan_layers` child table. |
| `DB-3A-03` | **`DB-2` Candidate** | `2B-T14 spatial_map_features` (`26` cols) | Lacks `alignment_review_status` / `carried_from_feature_id` for `Rev A → Rev B` carry-forward (`FD-DEC-002`) and nullable typed FKs `meter_id` / `custom_entity_record_id` (`FD-DEC-005`, `OD-03`). | Evaluate controlled Stage 2 BCR on `2B-T14`. |
| `DB-3A-04` | **`DB-2` Conditional** | None (`floor_plan_markups` proposed) | Needed **only** if `FD-DEC-003` Option B (non-destructive field redline/markup workflow) is approved. | Gate on `FD-DEC-003` decision prior to Workstream 5 BCR. |
| `DB-3A-05` | **`DB-3` (Infra/App)** | N/A (Storage, Conversion Pipeline, Viewer) | Portable CAD/BIM conversion worker, tile generation, signed URL service, and interactive browser viewer (`LEG-CAD-01`, `OD-08`, `FD-DEC-004`). | Design in Workstreams 4 & 6; no DB schema workaround. |

---

## 19. Cross-Domain Dependencies & Interface Contracts

Domain `3A` implements the five governed interface contracts catalogued in `docs/requirements/FacilityFlow_Workstream3_Domain_Dependencies_and_Interfaces.md` (`§4.1`):
- **`IF-3A-01` (`3I` Location Master ↔ `3A`):** `2B-T03`/`2B-T06` anchor all `2B-T13` drawings and `2B-T14` polygons.
- **`IF-3A-02` (`3B` Assets ↔ `3A`):** `2C-T19` asset moves/disposals flag `2B-T14` pins; `3A` never bypasses `3B` transfer controls.
- **`IF-3A-03` (`3K` Documents ↔ `3A`):** `2D-T60..T61` provides malware scanning, SHA-256 integrity, versioning, and legal holds.
- **`IF-3A-04` (`3C`/`3D`/`3H`/`3Q`/`3R` Operations → `3A`):** Dynamic read-only operational overlay projections & pre-populated action launch.
- **`IF-3A-05` (`3P` Meters & `3J` Furniture/Specialist `OD-03` ↔ `3A`):** Spatial markers for utility meters and workplace assets.

---

## 20. Data Migration, Bulk Import & Operational Readiness Requirements

1. **Legacy Drawing Onboarding:** Bulk onboarding utility (`2D-T58 data_import_jobs`) maps incoming drawing packages (ZIP/folder + CSV metadata manifest containing `site_code`, `location_code`, `discipline_code`, `revision`, `filename`) into `draft` `2B-T13` records with row-level validation, malware scan queuing, and conversion health reporting.
2. **Coordinate & Polygon Seeding:** Supports CAD polyline/room-tag extraction mapped against `2B-T06.code` / `2B-T11.room_number` with dry-run conflict preview before writing `2B-T14` records.
3. **Mobilization Readiness Integration (`3L`):** Exposes readiness metrics (`% of active floors with published Architectural As-Built`, `% of spaces mapped`, `% of critical assets pinned`) to Domain `3L` Mobilization Gates.

---

## 21. Performance, Scale & Operational Constraints

- **Target Scale Envelope:** Support portfolios with `1,000+` sites, `10,000+` floor plan revisions (published + historical), `500+` space polygons and `1,500+` asset pins per dense floor plan without browser freeze.
- **Spatial Indexing & Progressive Fetch:** Queries MUST filter by `floor_plan_id` + viewport bounding box (`bbox_min_x/y`, `bbox_max_x/y`) and active `layer_key` set, returning lightweight feature payloads for map rendering and lazy-loading full entity details only on click/selection.
- **Asynchronous Heavy Processing:** Malware scanning, CAD/BIM conversion, tile pyramids, and high-resolution snapshot PDF exports MUST run asynchronously via `2F-T34 execution_job_queue` (never blocking web request threads).

---

## 22. Acceptance Criteria & Scenario Traceability

Domain `3A` is verified by **`18` detailed Given/When/Then acceptance scenarios** (`AT-3A-01` through `AT-3A-18`) in `docs/requirements/FacilityFlow_Expanded_Operations_Acceptance_Catalogue.md` (`§2`), covering:
- **Positive & Functional (`AT-3A-01`, `AT-3A-02`, `AT-3A-05`, `AT-3A-07`, `AT-3A-08`, `AT-3A-18`)**
- **Negative & Validation (`AT-3A-03`, `AT-3A-06`, `AT-3A-09`)**
- **Data Integrity & Supersession (`AT-3A-04`, `AT-3A-10`)**
- **Security, SoD, Classification & Cross-Account Isolation (`AT-3A-11`, `AT-3A-12`, `AT-3A-13`)**
- **Concurrency, Performance, Legal Hold & Conversion Recovery (`AT-3A-14`, `AT-3A-15`, `AT-3A-16`, `AT-3A-17`)**
- **Current Runtime Execution Status:** **`0 / 18` Executed — `Not Verified`**.

---

## 23. Open Decisions & Recommended Options

Full decision definitions and statuses are tracked in `docs/requirements/FacilityFlow_Workstream3_Decision_Register.md`:
- **`OD-08` (`Open — Decision Required`):** CAD/BIM source formats (`DWG`/`DXF`/`RVT`/`IFC`/`SVG`/`PDF`), portable self-hostable conversion pipeline, and viewer licensing across all 3 deployment models.
- **`OD-03` (`Open — Decision Required`):** Furniture and employee-use computer depth (serialized `2C-T19` vs. Custom Entity `2F-T26` vs. room-level `furniture_layout_ref`).
- **`OD-17` (`Open — Decision Required`):** Offline mobile floor-plan tile caching scope.
- **`FD-DEC-001` (`Provisional Baseline: Option B`):** Extend `2B-T13` with `discipline_code`, `drawing_purpose`, `sheet_number`, `base_floor_plan_id` + optional `floor_plan_layers`.
- **`FD-DEC-002` (`Provisional Baseline: Option B`):** Clone-and-carry-forward `2B-T14` features on revision supersession with explicit `alignment_review_status`.
- **`FD-DEC-003` (`Open — Decision Required`):** Optional non-destructive field redline/markup workflow (`floor_plan_markups`).
- **`FD-DEC-004` (`Provisional Baseline: Option A`):** Portable server-side vector/tile conversion + standard browser canvas/SVG overlay (zero cloud-only lock-in).
- **`FD-DEC-005` (`Provisional Baseline: Option B`):** Add nullable `meter_id` & `custom_entity_record_id` FKs to `2B-T14` while keeping operational overlays dynamically projected.

---

## 24. Assumptions, Risks & Constraints

- **Assumptions:** `2B-T03 sites` and `2B-T06 location_nodes` exist prior to floor-plan registration; enterprise malware scanning and portable object storage are provisioned in Stage 4+.
- **Key Risks:**
  1. *Proprietary CAD/BIM Licensing Risk (`OD-08`):* Selecting a cloud-only commercial viewer SDK would break FacilityFlow's locked On-Premise parity requirement.
  2. *Drawing Drift vs. Physical Reality:* Without governed revision carry-forward (`FD-DEC-002`) and optional field redlines (`FD-DEC-003`), As-Builts rapidly go stale.
  3. *Spatial Tile Data Leakage:* Unauthenticated or long-lived tile URLs could bypass PostgreSQL RLS unless short-lived server-signed access tokens are enforced on every tile request.
- **Constraints:** Zero Module 15; zero SQL/DDL in Workstream 3; Stage 3 `v1.6` remains Draft until consolidated Workstream 6 review.

---

## 25. Implementation Handoff Notes (Design-Only — No Code or SQL)

1. **Milestone Alignment:** Target **Milestone 2** (Module 02 Portfolio & Location Management — `Page 4.2.6` `/app/locations/:locationId/floor-plan`) with cross-module spatial hooks activated progressively in Milestone 3 (M04/M05) and Milestone 4 (M06/M11).
2. **Pre-Implementation Gates Required:** (a) Resolve `OD-08` and `FD-DEC-001..005`; (b) Approve consolidated Workstream 5 Stage 2 BCR for `2B-T13`/`2B-T14`; (c) Approve Workstream 6 Stage 3 security/signed-URL policy review; (d) Build `buildRoute()` / `RecordLink` / `NavigationResolver` (`NC-GAP-16`) so spatial pins navigate cleanly without fake IDs.
3. **Verification Gate:** All `18` `AT-3A-*` acceptance scenarios must pass automated integration, RLS, and cross-account isolation tests prior to production sign-off.

---

## 26. Revision History & QA Sign-Off Record

| Version | Date | Author | Summary of Changes | QA Verification Status |
|---|---|---|---|---|
| `v1.0` | `2026-12-11` | Workstream 3 Batch 1 Execution | Initial complete 26-section Functional Specification for Domain `3A` (`LEG-CAD-01..04`, `12` `FD-3A-*` requirements, Stage 2 `2B-T13`/`2B-T14` & Stage 3 `v1.6` reconciliation, `18` `AT-3A-*` scenarios). | GFM §4.10 structural table check, Stage 2 blueprint column verification, route check, and zero-SQL check executed in Batch 1 QA (recorded in `Working File v2.0`). |

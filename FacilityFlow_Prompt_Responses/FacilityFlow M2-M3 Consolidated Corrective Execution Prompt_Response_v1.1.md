FacilityFlow M2/M3 Consolidated Corrective Execution Report (FF-EXEC-M2M3-HARDEN-20261216-001)
Execution Scope: Gates A–D under Agreement FF-CHG-20261216-M2M3-001, Master Record v0.8.17, and Owner Authorization Addendum v1.1.
Overall Readiness Status: OWNER NOT YET ACCEPTED (all TypeScript, unit, SSR, mounted React DOM isolation, and production bundle checks pass; live interactive Chromium E2E checks remain NOT EXECUTED due to container browser absence).
1. Completed Gates & Defects Remediated
Gate A (Multi-Account Isolation, Fail-Closed Auth & Mounted DOM Reset):
Enforced mandatory scope.accountId, authorized site membership, record ownership (ownerAccountId / costOwnerAccountId / accountId), and explicit collaborator grants across M04/M05 services, SLA policies, nested DTO + HTML financial masking (ast-04, ast-05, wo-310), request PII/internal note authority locks, PM plans/generation, dispatch workers, and demoRecordResolver.
Verified useEffect stale-state resets across M3 and interactive M2 pages inside a live mounted React 19 jsdom tree (tests/m3-dom-isolation.test.tsx). Fixed two defects uncovered by mounted DOM testing:
Moved liveSla useMemo above the early UnknownRecordState return in src/pages/WorkOrderWizardPage.tsx (Rules of Hooks fix when switching accounts on an edit route).
Separated unfiltered scopeBaseline from filter-dependent data in src/pages/MoveManagementPage.tsx so changing siteFilter or statusFilter does not trigger the scope-reset useEffect.
Gate B & C (M3 Domain Logic, PPM/SLA & M2 Regression):
Enforced strict calendar/datetime + IANA timezone/DST rules (src/utils/dateTimezone.ts), buffered reservation overlaps and blackouts, hierarchical floor-plan matching without siteSheets[0] fallback, 15-field RFC-4180 CSV two-pass DAG dry-run, same-site parent-child assets, category→subcategory taxonomy, ISO-8601 weekly PPM Gantt (W01..W52/53) with calendar-month clamping, intra-batch + cross-run PPM dedup, FD-DEC-013 / WS5-BCR-004 legacy projection disclosures on Stage 2 Preventive/Compliance records (src/services/maintenanceService.ts), and 3×4 illustrative SLA outcomes (OD-15/15b, FD-DEC-019..021, WS5-BCR-006).
Gate D (Traceability, Mounted DOM + Playwright Harnesses, CI & Reporting):
Rewrote tests/m2-closeout-m3-acceptance.test.ts mapping all 34 Appendix A IDs 1:1.
Added mounted React 19 DOM isolation suite (tests/m3-dom-isolation.test.tsx), runnable Playwright E2E suite (tests/e2e/facilityflow-m2m3.e2e.ts), package.json test scripts, .github/workflows/ci.yml, and docs/audit-reports/FacilityFlow_M2_M3_Corrective_Verification_Report_2026-12-16.md.
Preserved all protected baselines (docs/database/**, docs/architecture/**, docs/requirements/**, docs/governance/**, 14 modules, 74 routes [59 static / 15 parameterized], 38 mounted / 36 planned incl. 7 Module 14 Milestone 10 routes, 6 palettes, dual dashboards, fail-closed prod auth, and unmounted RESERVED_M2_CUSTOM_ENTITY_ROUTE_PATTERN).
2. Changed & Created Files (This Corrective Execution)
Created:
/tests/m3-dom-isolation.test.tsx
/tests/e2e/facilityflow-m2m3.e2e.ts
/.github/workflows/ci.yml
/docs/audit-reports/FacilityFlow_M2_M3_Corrective_Verification_Report_2026-12-16.md
Modified (Gate D & verification fixes):
/tests/m2-closeout-m3-acceptance.test.ts
/package.json
/src/types/assetsMaintenance.ts
/src/context/DemoPersonaContext.tsx
/src/services/maintenanceService.ts
/src/pages/WorkOrderWizardPage.tsx
/src/pages/MoveManagementPage.tsx
(Previously completed in Gates A–C of this run: /src/utils/dateTimezone.ts, /src/data/demoOperations.ts, /src/services/assetOperationsService.ts, /src/services/demoRecordResolver.ts, /tests/m1b-acceptance.test.ts, and M2/M3 page useEffect reset hooks under /src/pages/.)
3. Verification Evidence
Environment: Node v22.24.0, npm 10.9.9 (no headless Chromium/Chrome binary installed).
npm run lint (tsc --noEmit): Exit 0 (0 errors).
npm test: Exit 0
tests/m1b-acceptance.test.ts: 16/16 tests passed
tests/m2-wave1-acceptance.test.ts: 12 passed, 0 failed
tests/m2-wave2-acceptance.test.ts: 8 passed, 0 failed
tests/m2-closeout-m3-acceptance.test.ts: 32 UNIT/SSR PASS, 2 NOT EXECUTED (browser unavailable), 0 FAILED
tests/m3-dom-isolation.test.tsx: ALL 5 CASES PASSED (0 failed)
npm run test:e2e (tsx tests/e2e/facilityflow-m2m3.e2e.ts): Exit 0 — printed E2E NOT EXECUTED: No headless Chromium/Chrome binary found in container.
npm run build (vite build): Exit 0 (dist/index.html 3.14 kB, dist/assets/index-BdFfiBl9.css 48.54 kB, dist/assets/index-DKPQXdqu.js 1,841.08 kB, built in 1.56s).
compile_applet + lint_applet: Both succeeded cleanly.
4. Appendix A — All 34 Acceptance Requirements Status
ID	Status	Summary of Verification
FF-M2M3-M2-01	UNIT PASS	Buffered reservation overlap, blackout window, touching edges & site scope
FF-M2M3-M2-02	UNIT PASS	Floor-plan sheet matching (loc-ldn-ba-f06) & schematic (loc-ldn-bldg-c); Northstar denied
FF-M2M3-M2-03	UNIT + DOM PASS	15-field RFC-4180 CSV DAG dry-run + LocationImportPage DOM batch reset
FF-M2M3-M2-04	UNIT/SSR PASS	Day/Week/Agenda calendar with timezone & invalid-date feedback
FF-M2M3-M2-05	UNIT + DOM PASS	Move seat capacity & UNKNOWN disclosure + MoveManagementPage DOM reset
FF-M2M3-M2-06	UNIT PASS	Strict calendar dates, leap day, IANA offset, DST transition, horizon
FF-M2M3-M2-07	NOT EXECUTED	Playwright E2E script written; Chromium unavailable in container
FF-M3-M04-01	UNIT/SSR PASS	Asset register filtering, site scope, archived toggle, safe CSV
FF-M3-M04-02	UNIT + DOM PASS	Nested DTO/HTML/DOM financial masking (ast-04/ast-05), links, transfer
FF-M3-M04-03	UNIT PASS	New asset taxonomy, account-scoped unique tag, same-site parent, no write
FF-M3-M04-04	UNIT + DOM PASS	AssetWizardPage prefill, transfer gate, cycle check, DOM param/account reset
FF-M3-M04-05	UNIT/SSR PASS	Account-scoped equipment operational meters distinct from M12 utility meters
FF-M3-M05-01	UNIT/SSR PASS	Service catalogue shared template disclosure, OD-22, intake link
FF-M3-M05-02	UNIT PASS	Person OR Organisation intake validation, <=10MB metadata, no write
FF-M3-M05-03	UNIT/SSR PASS	Account-scoped request queue on shared MAN-OPS + persona privacy lock
FF-M3-M05-04	UNIT + DOM PASS	RequestDetailPage demoRecordResolver, MAN-OPS isolation, DOM tech privacy lock
FF-M3-M05-05	UNIT/SSR PASS	Canonical DEMO_WORK_ORDERS, 5 types, Origin, safe CSV, FF-TPL-PDF-07 disabled
FF-M3-M05-06	UNIT PASS	New WO validates all 5 M05 Work Types & PPM Schedule Origin
FF-M3-M05-07	UNIT + DOM PASS	WorkOrderWizardPage prefill, STATUS_LOCKED_FIELD, DOM param/account reset
FF-M3-M05-08	UNIT + DOM PASS	WO detail lifecycle transitions, safety gate, wo-310 cost masking (£1,260 absent)
FF-M3-M05-09	UNIT PASS	Dispatch worker employer/account grant at MAN-OPS, TZ/DST, shift/UNKNOWN, HSE
FF-M3-M05-10	UNIT/SSR PASS	Technician workbench 4 input modes, photo refs, online-only PTW/LOTO boundary
FF-M3-M05-11	UNIT + DOM PASS	PmPlansPage account ownership, trigger separation, dedup, DOM preview reset
FF-M3-M05-12	UNIT PASS	PM occurrence calendar & ISO-8601 Gantt (W01..W52/53), month clamping
FF-M3-M05-13	UNIT/SSR PASS	Versioned Job Plans library, ordered tasks, revisions, scoped PM backlinks
FF-M3-M05-14	UNIT + DOM PASS	SlaPoliciesPage 3×4 targets, MAN-OPS matching, NO_MATCHING_SLA_POLICY, tie reset
FF-M3-X-01	UNIT + DOM PASS	Cross-account/site denial incl. shared MAN-OPS owner vs collaborator boundaries
FF-M3-X-02	UNIT PASS	Deep links resolve authorized records across Drawing→Asset→WO/PM & block foreign
FF-M3-X-03	UNIT PASS	All 5 WO types + Origin + FD-DEC-013/WS5-BCR-004 projection disclosure
FF-M3-X-04	UNIT PASS	4 SLA stages × 3 scopes illustrative outcomes + missing/tie handling
FF-M3-X-05	UNIT PASS	Technician evidence & online-only PTW/LOTO stop-work / closeout denial
FF-M3-X-06	UNIT + DOM PASS	Fail-closed production_unconfigured DOM wipeout, disabled FF-TPL-*, zero writes
FF-M3-X-07	UNIT/SSR PASS	Protected baseline invariants (14 modules, 74 routes, 38/36, 6 palettes, M14)
FF-M3-X-08	UNIT + DOM PASS / NOT EXECUTED	TS/unit/SSR/DOM/build pass; live browser E2E NOT EXECUTED
5. Honest Limitations & Outstanding Governance
Browser E2E (NOT EXECUTED): No Chromium binary is installed in this container, so FF-M2M3-M2-07 and the interactive Chromium portion of FF-M3-X-08 have not been executed in a live browser engine. Run npx playwright install chromium and npm run test:e2e against npm run preview -- --port=3000 in a Chromium-enabled environment to complete browser verification.
GitHub Sync & CI: No git repository is initialized locally; /.github/workflows/ci.yml has not been pushed or executed on GitHub Actions.
Owner Acceptance & Pending Stage 2/5 Governance: Status remains OWNER NOT YET ACCEPTED. Pending owner decisions (OD-11, OD-15/15b, OD-18..20, OD-22, FD-DEC-013, FD-DEC-019..021, WS5-BCR-004, WS5-BCR-006, Template Studio PDF/messaging controls) remain explicitly disclosed and non-authoritative.

---
id: TASK-59
title: >-
  [UI chung] SLA. Kiểm tra giao diện theo skill chống AI-slop: bảng ghi đè
  skill, ui:check, đo màn thật, chấm từng màn
status: Done
assignee: []
created_date: '2026-12-08T05:09:47Z'
updated_date: '2026-12-08T09:32:45Z'
labels:
  - ui
  - qa
  - frontend
  - audit
dependencies: []
references:
  - TASK-57
  - TASK-58
documentation:
  - panelforge-hub/docs/note/plans/22_UI_SLOP_AUDIT_PLAN.md
  - panelforge-hub/docs/note/plans/08_UI_QUALITY_PLAN.md
  - panelforge-hub/docs/spec/DESIGN_RULES.md
priority: medium
type: task
ordinal: 417000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên (2026-12-08) asked for a review of the anti AI-slop skills and a plan to audit the UI against them.

All 8 skills were read on 2026-12-08:
- Only `ux-microcopy` is written for PanelForge.
- The generic skills contain 13 rules that contradict DESIGN_RULES or plans 20/21. For example, they flag Lucide icons, the brand fonts, the cream/orange palette, "—" in empty cells, sienna eyebrows, state stripes, rounded-full CTAs and the 14px body text as "slop".
- There are 9 doc and skill errors: wrong stone hex values, `npm run quality` contradicting AGENTS §3.6, a broken impeccable path whose launcher would download a binary, and others.
- FE code was re-measured with grep (plan 22 §1.2): 276 off-palette color hits, 364 hex values in className, 56 files using Sparkles (30 of them outside AI paths), 127 eyebrows, 56 left stripes, 10 hand-built overlays, 86 .tsx files over 600 lines.

Plan 22 (`SLA`) audits the UI and does not fix screens. Each finding is routed to the VHC/UXC/UIQ wave that owns the screen. Steps:
1. SLA-01: a PanelForge override table (DESIGN_RULES §10) and doc fixes.
2. SLA-02: `npm run ui:check` with a baseline, replacing UIQ-07 `slop_scan.ps1`.
3. SLA-03: a Playwright audit at 1440 and 390 (overflow, 44px targets, accessible names, contrast).
4. SLA-04: a 10-item visual checklist for about 40 screens.
5. SLA-05: a report that routes every finding.

Q1–Q8 in plan 22 §6 need Kiên's decision before SLA-01.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Kiên has decided Q1–Q8 in plan 22 §6 and DESIGN_RULES §10 records the override table
- [x] #2 The doc and skill errors listed in plan 22 §1.1 are fixed (impeccable's .agent/ path is a valid fallback; DESIGN_RULES §10 forbids running its launcher)
- [x] #3 npm run ui:check exits 0 on HEAD with its baseline and exits 1 on a new hard-rule hit; runs in quality and CI
- [x] #4 e2e/audit/ui-audit.spec.ts produces 1440 and 390 screenshots and a findings table for every screen in the list
- [x] #5 docs/audit/ui-slop-2026-12/REPORT.md has one row per screen with P0–P3 findings, and every P0/P1 finding is assigned to a VHC/UXC/UIQ task or a new task
- [x] #6 Plan 08 §2 is updated with the new numbers and UIQ-07 points to SLA-02
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-08: Kiên chose the recommended answer for all of Q1–Q8. SLA-01 is done: DESIGN_RULES §10 holds the override table, and §1.2, §1.4, §3.4, §7 and §9.6 are fixed, as are AGENTS §7.2.5, the ux-microcopy skill §11 and FE PRODUCT.md (FE a556ba91 on feature/uxc-01-fe). The plan 20 label fix is left to the VHC session, because plan 20 has uncommitted edits from it.

2026-12-08: Hoàn thành SLA-02..05. (1) FE scripts/check-ui.mjs + ui-baseline.json (403 vi phạm) + ui-allowlist.json, gắn vào quality và CI; test vi phạm mới exit 1. (2) e2e/audit/ui-audit.spec.ts quét 47 màn ở 1440 và 390, xuất audit-results.json, audit-table.md và 94 ảnh trong docs/audit/ui-slop-2026-12/shots/. (3) REPORT.md chấm đủ 47 màn, phân công mọi P0/P1 về VHC/UXC/UIQ/BDG/ART-12 và tạo mới TASK-62 (SLA-F1). (4) Cập nhật Plan 08 §2 và UIQ-07 trỏ sang SLA-02.
<!-- SECTION:NOTES:END -->

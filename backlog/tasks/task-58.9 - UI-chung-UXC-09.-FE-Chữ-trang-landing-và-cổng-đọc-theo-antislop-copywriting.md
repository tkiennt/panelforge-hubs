---
id: TASK-58.9
title: >-
  [UI chung] UXC-09. [FE] Chữ trang landing và cổng đọc theo
  antislop-copywriting
status: Done
assignee: []
created_date: '2026-12-08T04:50:16Z'
updated_date: '2026-12-08T07:08:37Z'
labels:
  - ui
  - copy
  - frontend
  - reader
dependencies:
  - TASK-58.2
documentation:
  - panelforge-hub/docs/note/plans/21_UI_COPY_SKILL_REFACTOR_PLAN.md
  - panelforge-hub/.agents/skills/antislop-copywriting/SKILL.md
parent_task_id: TASK-58
priority: low
type: enhancement
ordinal: 415000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The landing pages (`landing`, `landingReader`) are marketing copy, not workbench UI. The ux-microcopy length limits do not fit them, so they follow antislop-copywriting instead. They have about 15 sentences over 25 words. Mobile has no l10n yet: 22 `.dart` files contain hardcoded Vietnamese. Whether mobile joins this wave depends on plan 21 Q5.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Landing and reader landing copy passed antislop-copywriting with before/after screenshots and rows in plan 21 §3.3
- [ ] #2 No sentence over 25 words remains in landing namespaces unless allowlisted with a reason
- [ ] #3 Mobile scope follows Kiên's Q5 decision and is recorded in plan 21
- [ ] #4 i18n:check, typecheck, copy:check pass
<!-- AC:END -->

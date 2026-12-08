---
id: TASK-58.4
title: >-
  [UI chung] UXC-04. [FE] Chữ và skill pass cho tổng quan Producer, Editor,
  Publisher và màn nhân sự, lịch, cài đặt (đi cùng VHC-05)
status: To Do
assignee: []
created_date: '2026-12-08T04:50:10Z'
labels:
  - ui
  - copy
  - frontend
  - producer
dependencies:
  - TASK-58.2
  - TASK-58.3
references:
  - TASK-57.5
documentation:
  - panelforge-hub/docs/note/plans/21_UI_COPY_SKILL_REFACTOR_PLAN.md
parent_task_id: TASK-58
priority: medium
type: enhancement
ordinal: 410000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The Producer, Editor and Publisher overviews, plus the studio members, schedule and settings screens, are the VHC-05 wave (TASK-57.5). They use the `production` (producer part), `publisher`, `members` and `workspace` namespaces, which together carry about 120 flagged strings. Do this in the same commit as VHC-05. It starts only after Kiên approves the VHC-04/UXC-03 pilot screenshots.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Every screen in the VHC-05 list passed the skill pass with before/after screenshots and a row in plan 21 §3.3
- [ ] #2 Titles, table headers, buttons and empty states follow ux-microcopy; actions use canonical label keys
- [ ] #3 copy:check shows no hard-rule hits in the touched namespaces
- [ ] #4 Text-based tests updated; i18n:check, typecheck, copy:check pass
<!-- AC:END -->

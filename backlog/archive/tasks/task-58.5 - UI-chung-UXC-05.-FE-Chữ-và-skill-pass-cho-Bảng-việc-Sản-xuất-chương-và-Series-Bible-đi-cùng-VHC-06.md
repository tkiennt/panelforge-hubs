---
id: TASK-58.5
title: >-
  [UI chung] UXC-05. [FE] Chữ và skill pass cho Bảng việc, Sản xuất chương và
  Series Bible (đi cùng VHC-06)
status: To Do
assignee: []
created_date: '2026-12-08T04:50:11Z'
labels:
  - ui
  - copy
  - frontend
  - bible
dependencies:
  - TASK-58.2
references:
  - TASK-57.6
documentation:
  - panelforge-hub/docs/note/plans/21_UI_COPY_SKILL_REFACTOR_PLAN.md
parent_task_id: TASK-58
priority: medium
type: enhancement
ordinal: 411000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
`pipeline`, `production` and `bible` are the namespaces with the most " / " joins and long titles: about 300 flagged strings. The Bible role overviews have long empty-state paragraphs, for example "Hiện không có Concept Art nào cần bạn nộp. Bạn có thể mở thư viện…". These screens make up the VHC-06 wave (TASK-57.6) and are done in the same commit as it.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Task board, chapter production and Series Bible screens passed the skill pass with before/after screenshots and rows in plan 21 §3.3
- [ ] #2 Bible empty states are a short title plus one action, with a secondary line only when the reason is not obvious
- [ ] #3 Pipeline column headers are 1–2 words and the 'Kịch bản: …' style header strings are shortened to status badges
- [ ] #4 Text-based tests updated; i18n:check, typecheck, copy:check pass
<!-- AC:END -->

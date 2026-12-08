---
id: TASK-58.6
title: >-
  [UI chung] UXC-06. [FE] Chữ và skill pass cho các màn duyệt của Editor (đi
  cùng VHC-07)
status: To Do
assignee: []
created_date: '2026-12-08T04:50:12Z'
labels:
  - ui
  - copy
  - frontend
  - editor
dependencies:
  - TASK-58.2
references:
  - TASK-57.7
documentation:
  - panelforge-hub/docs/note/plans/21_UI_COPY_SKILL_REFACTOR_PLAN.md
parent_task_id: TASK-58
priority: medium
type: enhancement
ordinal: 412000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The review screens (`ChapterReviewView`, `ReviewView`, `ScriptReviewView`, namespace `review`) use no shared Card/Panel and have about 70 flagged strings. They are the VHC-07 wave (TASK-57.7). The current screenshots were not taken because the sample account is not an Editor, so this wave captures them with an Editor account.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The three review screens passed the skill pass with before/after screenshots taken with an Editor account and rows in plan 21 §3.3
- [ ] #2 Review actions (approve, request changes, lock) use canonical label keys and confirmations name the action
- [ ] #3 No internal codes remain in review strings
- [ ] #4 Text-based tests updated; i18n:check, typecheck, copy:check pass
<!-- AC:END -->

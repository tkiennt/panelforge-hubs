---
id: TASK-58.2
title: >-
  [UI chung] UXC-02. [FE] Chuỗi dùng chung: toast, lỗi, xác nhận, lỗi giao diện
  theo mẫu skill và bỏ mã nội bộ
status: Done
assignee: []
created_date: '2026-12-08T04:50:08Z'
updated_date: '2026-12-08T05:36:51Z'
labels:
  - ui
  - copy
  - i18n
  - frontend
dependencies:
  - TASK-58.1
documentation:
  - panelforge-hub/docs/note/plans/21_UI_COPY_SKILL_REFACTOR_PLAN.md
  - panelforge-hub/.agents/skills/ux-microcopy/SKILL.md
parent_task_id: TASK-58
priority: medium
type: enhancement
ordinal: 408000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Toasts, errors and confirmations appear on every screen. The shared namespaces (`common`, `errors`, `navigation`, `notifications`, `shared`, `collaboration`) are where they are worded inconsistently:
- 10 vague errors such as "Lỗi không xác định" and "An error occurred";
- "… thành công!" / "successfully";
- "Bạn có chắc không?" with OK/Huỷ.

32 strings across namespaces show internal codes (BR-xx, Q-nn) to users. Fixing the shared layer first gives every screen correct feedback before the per-screen waves. Depends on UXC-01, which provides the canonical label keys and copy:check.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Success toasts use the past-tense 'Đã …' / short en form, with no 'thành công' or 'successfully'
- [x] #2 Error strings follow '[what failed]. [why]. [what to do]' and none of the vague errors remain
- [x] #3 Confirmation dialogs ask a specific question and buttons name the action (no OK/Huỷ pairs); ConfirmDialog and ErrorBoundary defaults updated
- [x] #4 No user-facing string in any namespace contains BR-/Q-/TASK- codes (admin audit log detail excepted)
- [x] #5 Text-based tests for touched strings updated in the same commit; i18n:check, typecheck, copy:check pass
<!-- AC:END -->

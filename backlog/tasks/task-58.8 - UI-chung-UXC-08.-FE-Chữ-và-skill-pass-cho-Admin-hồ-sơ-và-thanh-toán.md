---
id: TASK-58.8
title: '[UI chung] UXC-08. [FE] Chữ và skill pass cho Admin, hồ sơ và thanh toán'
status: Done
assignee: []
created_date: '2026-12-08T04:50:15Z'
updated_date: '2026-12-08T07:08:36Z'
labels:
  - ui
  - copy
  - frontend
  - admin
dependencies:
  - TASK-58.2
documentation:
  - panelforge-hub/docs/note/plans/21_UI_COPY_SKILL_REFACTOR_PLAN.md
parent_task_id: TASK-58
priority: low
type: enhancement
ordinal: 414000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The `admin`, `profile` and `payments` namespaces have about 90 flagged strings. Audit action labels show raw enum codes, for example "Thu hồi phiên (REVOKE_SESSION)". Validation messages start with "Vui lòng …" / "Please …". Title Case is common in en ("System Audit Logs").
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Admin, profile and payments screens passed the skill pass with before/after screenshots and rows in plan 21 §3.3
- [ ] #2 Audit action labels are plain words; enum codes appear only in the audit detail column
- [ ] #3 Validation messages use '[Field] + requirement' without filler phrases
- [ ] #4 Text-based tests updated; i18n:check, typecheck, copy:check pass
<!-- AC:END -->

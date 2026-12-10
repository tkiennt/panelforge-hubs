---
id: TASK-76.15
title: '[Admin] ADM-16. [QA] Kiểm tra cuối cổng Admin mới'
status: To Do
assignee: []
created_date: '2026-12-10T08:16:42Z'
updated_date: '2026-12-10T08:46:51Z'
labels:
  - admin
  - qa
dependencies:
  - TASK-76.9
  - TASK-76.10
  - TASK-76.11
  - TASK-76.12
  - TASK-76.13
  - TASK-76.14
  - TASK-76.16
  - TASK-76.17
  - TASK-76.18
  - TASK-76.19
documentation:
  - docs/note/plans/26_ADMIN_CONSOLE_PLAN.md
  - docs/standards/MODULE_TEST_EXECUTION_MATRIX.md
parent_task_id: TASK-76
priority: medium
type: task
ordinal: 464000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Sau khi các màn Admin được làm lại, cần một lượt kiểm tra chung trước khi đóng TASK-76: test module liên quan, i18n, kiểm giao diện, và đối chiếu từng biểu đồ với luật Hallmark ở plan 26 §4, vì từng task chỉ kiểm phần của nó.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Test module payments và admin/auth ở BE xanh; ApiSecurityRatchet và ControllerAuthorizationCoverage xanh
- [ ] #2 FE typecheck, i18n:check, ui:check và test các view Admin xanh
- [ ] #3 Ảnh chụp mọi màn /admin* ở 1440 và 390, sáng và tối, không tràn ngang
- [ ] #4 Mỗi biểu đồ được đối chiếu bảng plan 26 §4; chỗ lệch ghi thành task mới hoặc sửa
- [ ] #5 Plan 26 cập nhật trạng thái và changelog
- [ ] #6 Soát từng màn và diff theo plan 26 §9a (chống AI slop); chỗ vi phạm sửa trước khi đóng
<!-- AC:END -->

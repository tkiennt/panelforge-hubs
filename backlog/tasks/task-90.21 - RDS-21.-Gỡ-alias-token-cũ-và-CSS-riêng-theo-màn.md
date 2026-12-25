---
id: TASK-90.21
title: RDS-21. Gỡ alias token cũ và CSS riêng theo màn
status: To Do
assignee: []
created_date: '2026-12-14T07:14:22Z'
updated_date: '2026-12-25T07:44:57Z'
labels:
  - v3
  - RDS
  - fe
  - hold
milestone: m-0
dependencies:
  - TASK-90.9
  - TASK-90.11
  - TASK-90.12
  - TASK-90.13
  - TASK-90.14
  - TASK-90.15
  - TASK-90.16
  - TASK-90.17
  - TASK-90.18
  - TASK-90.19
  - TASK-90.20
  - TASK-90.32
  - TASK-90.34
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: medium
type: chore
ordinal: 545000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Khi mọi nhóm màn đã chuyển, alias token cũ và CSS riêng theo màn chỉ còn là chỗ để code mới bám nhầm. Gỡ hết để chốt chặn về 0. Giữ bộ v2 vì trang độc giả và trang vào cửa đang dùng. CSS Lucian đã gỡ xong ở TASK-96.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Không còn alias token cũ và CSS riêng theo màn đã thay; bộ v2 và v3 vẫn chạy
- [ ] #2 Baseline chốt chặn về 0, không còn chú thích RDS-REVIEW
- [ ] #3 Build, typecheck và test các module liên quan xanh
<!-- AC:END -->

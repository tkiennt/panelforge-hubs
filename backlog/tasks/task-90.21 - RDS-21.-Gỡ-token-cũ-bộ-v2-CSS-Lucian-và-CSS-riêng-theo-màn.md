---
id: TASK-90.21
title: RDS-21. Gỡ token cũ, bộ v2, CSS Lucian và CSS riêng theo màn
status: To Do
assignee: []
created_date: '2026-12-14T07:14:22Z'
updated_date: '2026-12-16T05:52:54Z'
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
Khi mọi nhóm màn đã chuyển, các lớp cũ (alias token, bộ v2, 36 module CSS Lucian khoảng 5.400 dòng, CSS riêng theo màn) chỉ còn là chỗ để code mới bám nhầm. Gỡ hết để chốt chặn về 0.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Không còn alias token cũ, bộ v2, module CSS Lucian và CSS riêng theo màn đã thay
- [ ] #2 Baseline chốt chặn về 0, không còn chú thích RDS-REVIEW
- [ ] #3 Build, typecheck và test các module liên quan xanh
<!-- AC:END -->

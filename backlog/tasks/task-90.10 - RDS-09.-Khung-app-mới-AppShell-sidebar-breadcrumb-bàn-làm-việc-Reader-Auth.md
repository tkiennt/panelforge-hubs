---
id: TASK-90.10
title: >-
  RDS-09. Khung app mới: AppShell, sidebar, breadcrumb, bàn làm việc, Reader,
  Auth
status: To Do
assignee: []
created_date: '2026-12-14T07:12:43Z'
updated_date: '2026-12-25T07:43:43Z'
labels:
  - v3
  - RDS
  - fe
  - hold
milestone: m-0
dependencies:
  - TASK-90.5
  - TASK-91
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: high
type: feature
ordinal: 534000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Khung là thứ hiện trên mọi màn. Hiện Admin dựng nav riêng trong AppShell, có ba bộ breadcrumb riêng theo vai, sidebar có 4 theme và nền tranh. Đổi khung trước giúp mọi màn nhận bản sắc mới ở mức cơ bản ngay. Giữ cấu trúc 4 cấp điều hướng (gợi ý RDS-Q4) và số phận 4 theme sidebar theo RDS-Q2.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 AppShell, sidebar, header, breadcrumb theo DESIGN_RULES, dùng primitive chung
- [ ] #2 Nav của Admin đi qua cùng bộ dựng nav với các vai khác
- [ ] #3 Ba bộ breadcrumb gộp thành một
- [ ] #4 Khung bàn làm việc toàn màn, khung chương, khung Reader và Auth theo DESIGN_RULES
- [ ] #5 Theme sidebar xử lý theo RDS-Q2
- [ ] #6 E2E kiểm 4 cấp điều hướng và test AppShell, FocusWorkspaceLayout xanh
<!-- AC:END -->

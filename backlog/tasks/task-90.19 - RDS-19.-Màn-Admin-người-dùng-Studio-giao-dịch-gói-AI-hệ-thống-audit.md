---
id: TASK-90.19
title: 'RDS-19. Màn Admin: người dùng, Studio, giao dịch, gói, AI, hệ thống, audit'
status: To Do
assignee: []
created_date: '2026-12-14T07:14:20Z'
updated_date: '2026-12-25T07:44:42Z'
labels:
  - v3
  - RDS
  - fe
  - admin
  - hold
milestone: m-0
dependencies:
  - TASK-90.10
  - TASK-90.6
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: medium
type: feature
ordinal: 543000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Admin đã dùng primitive chung và 95,8% màu đi qua token (đo 2026-12-25). Rà bố cục theo DESIGN_RULES.

Gộp các biểu đồ riêng của Admin (SalesCharts, AdminStudioRevenueView) vào shared/ui/charts, vì gộp sẽ đổi hình biểu đồ nên đi cùng đợt này (chuyển từ RDS-06 ngày 2026-12-14).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Các màn Admin theo DESIGN_RULES, sáng và tối
- [ ] #2 Hai hệ biểu đồ (Recharts và SVG tự vẽ) gộp thành một trong shared/ui/charts, màu từ token
- [ ] #3 Hành vi và data-testid không đổi; test Admin xanh
- [ ] #4 Kiên duyệt bằng ảnh chụp
<!-- AC:END -->

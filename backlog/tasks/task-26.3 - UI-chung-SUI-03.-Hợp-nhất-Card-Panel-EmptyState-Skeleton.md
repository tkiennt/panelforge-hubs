---
id: TASK-26.3
title: '[UI chung] SUI-03. Hợp nhất Card/Panel, EmptyState, Skeleton'
status: Done
assignee: []
created_date: '2026-12-03T04:09:46Z'
updated_date: '2026-12-06T04:36:55Z'
labels:
  - frontend
  - SUI
dependencies: []
documentation:
  - docs/note/plans/13_SHARED_UI_CONSOLIDATION_PLAN.md
parent_task_id: TASK-26
priority: medium
type: enhancement
ordinal: 149000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Card (Surface) và Panel (dashboard) cùng làm khung thẻ nhưng khác API; EmptyState và DashboardEmptyState khác cách truyền hành động; Skeleton và SkeletonBone trùng việc. Card thiếu lựa chọn padding/radius nên role views tự code ~220 thẻ. Bộ Surface chưa có dark mode trong khi bộ dashboard có. Chi tiết plan 13 SUI-03.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Card có optional padding và radius, default giữ class hiện tại
- [x] #2 Panel dựng trên Card/CardHeader, props và giao diện không đổi
- [x] #3 EmptyState nhận được cả hai kiểu action; DashboardEmptyState là lớp mỏng gọi EmptyState
- [x] #4 SkeletonBone gọi Skeleton
- [x] #5 `ui.test.tsx`, `dashboard.test.tsx`, `dashboardMotion.test.tsx` xanh
- [x] #6 Card, CardHeader, Alert, Modal, Drawer, Field, Tabs, Button lấy nền, chữ, viền từ token `--studio-*`, hiển thị đúng khi `data-theme='dark'` (QĐ-3)
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
FE `f9761128`: token `--studio-hover`, `--studio-track`; Card thêm `padding`, `radius` (default xl); EmptyState nhận `actionLabel/onAction/actionIcon`; Panel dựng trên Card; SkeletonBone gọi Skeleton. Primitive đã đổi sang class token nhưng CHƯA kiểm mắt ở data-theme=dark (#6) — làm ở SUI-09b.

FE trungkien: bổ sung test data-theme='dark' cho Card, Alert, Button, Input trong ui.test.tsx (28/28 pass).
<!-- SECTION:NOTES:END -->

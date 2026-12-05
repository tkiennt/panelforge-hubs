---
id: TASK-18.3
title: >-
  [Producer] Chuyển động Lucian cho dashboard, sidebar, rail chương và tab sản
  xuất
status: Done
assignee:
  - '@claude'
created_date: '2026-12-02T19:03:10Z'
updated_date: '2026-12-05T08:59:44Z'
labels:
  - producer
  - fe
  - ui
  - motion
dependencies: []
references:
  - panelforge-fe@0701a691
  - panelforge-fe@709faad7
  - panelforge-fe@56b02659
  - panelforge-fe@35479dcc
  - panelforge-fe@6c449c9c
  - panelforge-fe@56786a7f
  - panelforge-fe@f61e4d47
  - panelforge-fe@5b7d4ddb
parent_task_id: TASK-18
priority: medium
type: enhancement
ordinal: 190000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Thêm chuyển động Lucian có mục đích (không trang trí) cho component dashboard dùng chung, sidebar, rail chương và tab Sản xuất chương; mọi chuyển động tắt khi prefers-reduced-motion.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Component dashboard dùng chung: Odometer, Skeleton, empty/error state, StudioUsageChips (#299, #426, #472, #439, #440, #090)
- [x] #2 Rail chương thu/mở mượt, nhóm đã phát hành dạng accordion (#040, #044)
- [x] #3 Sidebar: đổi tab tức thì với pill trượt (#417), menu chuyển series chung (#037), bước studio↔series (#286), pill đặt đúng khi đang animate
- [x] #4 Tab Sản xuất chương không xô ngang khi đậm, nội dung trượt theo hướng chọn (#047, #416)
- [x] #5 prefers-reduced-motion tắt mọi chuyển động mới
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Trên trungkien, chưa push. Bản đầu của Odometer, Skeleton, DashboardEmptyState, StudioUsageChips và CSS lucian nằm trong merge 0701a691; KpiCard/Panel/PhaseBar/StageStackBar, DashboardErrorState và test dashboardMotion bị cuốn vào 709faad7 (commit merge của phiên khác) vì hai phiên dùng chung checkout. Các commit riêng: 56b02659 (rail chương), 35479dcc (pill sidebar, bỏ startViewTransition gây đơ), 6c449c9c (menu chuyển series chung mọi vai), 56786a7f + f61e4d47 (bước studio↔series), 5b7d4ddb (SegTabs/SegTabPanel). Tách lại lịch sử chưa push cần Kiên đồng ý.
<!-- SECTION:FINAL_SUMMARY:END -->

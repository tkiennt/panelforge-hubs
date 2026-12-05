---
id: TASK-26.8
title: '[UI chung] SUI-08. Chốt chặn lint và tài liệu primitive'
status: To Do
assignee: []
created_date: '2026-12-03T04:10:14Z'
updated_date: '2026-12-05T09:03:08Z'
labels:
  - frontend
  - SUI
dependencies:
  - TASK-26.7
documentation:
  - docs/note/plans/13_SHARED_UI_CONSOLIDATION_PLAN.md
parent_task_id: TASK-26
priority: low
type: chore
ordinal: 154000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Sau khi gom, cần ngăn markup tự dựng quay lại và có tài liệu cho người mới. Đồng thời còn 6 chỗ chữ dưới 12px: nhãn trục `text-[11px]` ở dashboard LineChart, BarChart (2), StackedBarChart và ReaderChapterView dòng 723, 824 (vi phạm DESIGN_RULES).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Lint chặn import `shared/components/ui` và cảnh báo `<table>`, spinner tự dựng, `<h1>` ngoài PageHeader trong roles/*
- [ ] #2 Lint cảnh báo `bg-white` và class màu hex cứng trong roles/* và shared/* (không chặn build)
- [ ] #3 Không còn chữ dưới text-xs trong chart dashboard và ReaderChapterView
- [ ] #4 `src/shared/ui/README.md` liệt kê primitive, prop chuẩn, cách mở rộng OCP, luật chọn Tabs/SegTabs, luật chọn bộ chart (charts/ cho thời gian và doanh thu, dashboard/ cho công đoạn) và luật màu theo token
<!-- AC:END -->

---
id: TASK-26.2
title: SUI-02. Một hệ tone trạng thái cho Badge và các pill
status: To Do
assignee: []
created_date: '2026-12-03T04:09:45Z'
updated_date: '2026-12-03T04:18:31Z'
labels:
  - frontend
  - SUI
dependencies: []
documentation:
  - docs/note/plans/13_SHARED_UI_CONSOLIDATION_PLAN.md
parent_task_id: TASK-26
priority: high
type: enhancement
ordinal: 148000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Màu trạng thái đang đến từ ba nguồn (`SurfaceTone`, `shared/lib/statusTone.ts`, `dashboard/statusTokens.ts`) và bốn component pill (Badge, StatusBadge, StatusPill, PhasePill) nên cùng một trạng thái hiện màu khác nhau giữa các màn. Badge chưa có dạng solid và chưa có dark mode, khiến role views tự dựng 67 pill. Mở rộng không breaking theo plan 13 SUI-02.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Một nguồn token trạng thái duy nhất; các export cũ vẫn hoạt động như alias
- [ ] #2 Badge có optional prop cho dạng solid, kích thước và chấm, default giữ giao diện hiện tại
- [ ] #3 StatusPill, PhasePill, StatusBadge hiển thị qua Badge, props không đổi
- [ ] #4 `ui.test.tsx` và `dashboard.test.tsx` xanh
- [ ] #5 Màu Badge lấy từ token CSS và hiển thị đúng khi `data-theme='dark'` (QĐ-3)
<!-- AC:END -->

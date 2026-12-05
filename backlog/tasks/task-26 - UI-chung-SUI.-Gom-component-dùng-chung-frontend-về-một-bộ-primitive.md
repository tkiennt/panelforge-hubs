---
id: TASK-26
title: '[UI chung] SUI. Gom component dùng chung frontend về một bộ primitive'
status: To Do
assignee: []
created_date: '2026-12-03T04:08:57Z'
updated_date: '2026-12-05T09:02:52Z'
labels:
  - frontend
  - ui
  - SUI
dependencies: []
documentation:
  - docs/note/plans/13_SHARED_UI_CONSOLIDATION_PLAN.md
  - docs/spec/DESIGN_RULES.md
  - docs/standards/SYSTEM_DEFINITIONS_AND_COMPONENT_IMMUTABILITY.md
priority: medium
type: enhancement
ordinal: 146000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiểm định 2026-12-03 (fe `ab1915d7`) cho thấy FE có ba bộ primitive song song (`shared/ui`, `shared/ui/dashboard`, `shared/components/ui` — bộ cuối không còn ai import), ~25 component chết, ba hệ tone trạng thái, và markup tự dựng lặp nhiều trong `roles/*` (1077 `<button>` thô so với 287 `<Button>`, ~220 card tự code, 179 spinner, ~60 empty state, 46 bảng). Màn hình lệch nhau và AGENTS.md §8 (bất biến component dùng chung) không được giữ. Kế hoạch chia 8 đợt SUI-01..08 trong docs/note/plans/13_SHARED_UI_CONSOLIDATION_PLAN.md; mỗi sub-task là một đợt làm và merge độc lập. Ràng buộc: mở rộng theo OCP (optional prop có default), không đổi hành vi, không đè theme sidebar `--sb-*`, chỉ chạy test hẹp.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Các sub-task SUI-01..SUI-09 đều Done
- [ ] #2 Chỉ còn một bộ primitive (`src/shared/ui`) và một hệ tone trạng thái
- [ ] #3 Người dùng bật được dark mode và mọi màn hiển thị đúng (QĐ-3)
- [ ] #4 Plan 13 cập nhật trạng thái và changelog khi mỗi đợt xong
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-03 Lead chốt QĐ-1..4 (plan 13 §4): xoá 9 Lucian chết; giữ Tabs + SegTabs theo luật dùng; cho phép dark mode (thêm SUI-09 = TASK-26.9); giữ charts/ cho thời gian/doanh thu và dashboard/ cho công đoạn, xoá dashboard/LineChart.
<!-- SECTION:NOTES:END -->

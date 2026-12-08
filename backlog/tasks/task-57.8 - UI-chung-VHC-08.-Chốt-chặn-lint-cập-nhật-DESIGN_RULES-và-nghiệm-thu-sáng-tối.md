---
id: TASK-57.8
title: >-
  [UI chung] VHC-08. Chốt chặn lint, cập nhật DESIGN_RULES và nghiệm thu
  sáng/tối
status: Done
assignee: []
created_date: '2026-12-08T04:37:38Z'
updated_date: '2026-12-08T05:58:25Z'
labels:
  - frontend
  - ui
  - VHC
  - docs
dependencies:
  - TASK-57.4
  - TASK-57.5
  - TASK-57.6
  - TASK-57.7
documentation:
  - docs/note/plans/20_VISUAL_HIERARCHY_CONTRAST_PLAN.md
  - docs/spec/DESIGN_RULES.md
  - docs/note/screenshots/sui-09
parent_task_id: TASK-57
priority: medium
type: chore
ordinal: 405000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Không có quy ước viết thành luật thì màn mới sẽ lại dựng nền trắng phẳng, dùng `ink-faint` làm chữ hoặc `<table>` thô. DESIGN_RULES hiện mô tả nền trang `#FAF9F5` và một cấp thẻ, chưa có tầng vùng phụ, vùng "tới lượt bạn", viền điều khiển hay thang khoảng cách. Đợt này ghi định nghĩa của plan 20 vào DESIGN_RULES, thêm chốt chặn lint cạnh gate SUI-08 và nghiệm thu toàn bộ role cùng 4 theme sidebar ở cả hai theme.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 DESIGN_RULES có bảng tầng nền, ba loại viền, thang tiêu đề và khoảng cách, cách nhấn việc chính và bảng đo tương phản theo plan 20
- [x] #2 ESLint báo lỗi khi dùng ink-faint cho chữ đọc hoặc paper-warm làm nền trang, và cảnh báo bảng thô ngoài DataTable
- [ ] #3 Ảnh nghiệm thu 9 role và 4 theme sidebar ở sáng/tối trong docs/note/screenshots/vhc/after/, đối chiếu được với sui-09
- [x] #4 Plan 20 đánh dấu trạng thái từng đợt và ghi changelog
<!-- AC:END -->

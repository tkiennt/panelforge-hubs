---
id: TASK-14.1
title: >-
  [SFX] SFXT-F1. [FE] Chế độ xem Gốc/Dịch/Song song cho SFX ở bàn dịch và
  Editor, đổi thứ tự lớp SFX
status: To Do
assignee: []
created_date: '2026-12-03T04:14:58Z'
updated_date: '2026-12-05T09:02:26Z'
labels:
  - letterer
  - translation
  - sfx
  - fe
dependencies: []
references:
  - panelforge-hub/docs/note/plans/14_SFX_TOOL_PLAN.md
parent_task_id: TASK-14
priority: medium
type: feature
ordinal: 155000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Khi dịch, không xem được SFX gốc nằm dưới bản dịch nên khó đặt cùng hướng và cỡ; Editor cũng không có cách xem này khi duyệt. Phần thư viện kiểu SFX trước đây thuộc task này đã chuyển sang kho SFX hệ thống (TASK-14.4, TASK-14.11, TASK-14.8) theo quyết định của Kiên ngày 2026-12-03. Plan: panelforge-hub/docs/note/plans/14_SFX_TOOL_PLAN.md §3.3 mục 3, 4. Không cần BE mới.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Bàn dịch L12 và tab Bản dịch E12 có thanh chế độ xem Gốc / Dịch / Song song (Song song: SFX gốc mờ dưới bản dịch); Editor chỉ đọc
- [ ] #2 SFX có nút Lên trên / Xuống dưới đổi thứ tự lớp so với bóng khác
- [ ] #3 Mọi chuỗi mới có đủ vi và en; dùng primitive src/shared/ui
- [ ] #4 Có Vitest cho chuyển chế độ xem và đổi thứ tự lớp
<!-- AC:END -->

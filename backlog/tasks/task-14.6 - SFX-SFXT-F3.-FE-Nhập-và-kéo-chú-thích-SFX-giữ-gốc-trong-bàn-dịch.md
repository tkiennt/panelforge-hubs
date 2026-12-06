---
id: TASK-14.6
title: '[SFX] SFXT-F3. [FE] Nhập và kéo chú thích SFX giữ gốc trong bàn dịch'
status: Done
assignee: []
created_date: '2026-12-03T04:15:51Z'
updated_date: '2026-12-06T05:54:57Z'
labels:
  - translation
  - sfx
  - fe
dependencies:
  - TASK-14.3
references:
  - panelforge-hub/docs/note/plans/14_SFX_TOOL_PLAN.md
parent_task_id: TASK-14
priority: high
type: feature
ordinal: 160000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Khi Letterer chọn Giữ SFX gốc, bàn dịch chưa có chỗ nhập nghĩa cho độc giả. Cần TASK-14.3 cung cấp trường Gloss, GlossX, GlossY trên bóng dịch. Plan 14_SFX_TOOL_PLAN.md §3.3 mục 3.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Ô dịch SFX ở trạng thái Giữ gốc có ô Chú thích tối đa 40 ký tự và lưu cùng bóng dịch
- [x] #2 Chế độ xem Dịch và Song song hiện chú thích ở đúng vị trí; kéo tay nắm thì lưu GlossX/GlossY khi thả
- [x] #3 Đổi sang Thay thế hoặc Không áp dụng thì ẩn ô chú thích
- [x] #4 Vitest cho lưu và ẩn chú thích; chuỗi mới có đủ vi và en
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-06: đối chiếu FE trungkien 9de27b8c (nhập và kéo Gloss SFX giữ gốc ở bàn dịch). Đóng theo yêu cầu Long Thần.
<!-- SECTION:NOTES:END -->

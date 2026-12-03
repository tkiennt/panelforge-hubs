---
id: TASK-14.2
title: >-
  SFXT-B1. [BE] TextStyle có dáng cong, nghiêng chữ, viền ngoài, chữ rỗng ruột
  và ảnh xuất vẽ đúng
status: To Do
assignee: []
created_date: '2026-12-03T04:14:59Z'
updated_date: '2026-12-03T04:16:04Z'
labels:
  - letterer
  - sfx
  - be
dependencies:
  - TASK-14.10
references:
  - panelforge-hub/docs/note/plans/14_SFX_TOOL_PLAN.md
parent_task_id: TASK-14
priority: medium
type: feature
ordinal: 156000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SFX manga thường uốn theo đường chuyển động, nghiêng kiểu lao tới, có viền kép hoặc rỗng ruột. TextStyle hiện chỉ có viền đơn, nên SFX luôn thẳng hàng. Warp phải là tham số (7 dáng + độ cong), không phải mesh, để overlay FE, ảnh xuất FE và ảnh xuất BE vẽ ra cùng một kết quả và chữ vẫn sửa, dịch được. Hợp đồng trường và công thức: plan 14_SFX_TOOL_PLAN.md §3.1, §3.2. Chờ Kiên chốt Q-T3 (làm warp) và Q-T4 (viền kép, rỗng ruột).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 TextStyle nhận Warp, WarpAmount, Skew, OuterStrokeColor, OuterStrokeWidth, TextOpacity đều nullable; Validated() chặn giá trị ngoài miền ở §3.1
- [ ] #2 Event cũ không có các trường này vẫn đọc được và ảnh xuất không đổi
- [ ] #3 SkiaPageLetteringCompositor vẽ từng grapheme theo công thức §3.2, có ảnh golden cho 7 dáng
- [ ] #4 Kiểm TEXT_OVERFLOW dùng hộp bao sau biến đổi
- [ ] #5 Bộ test vector dùng chung (chữ, kiểu → toạ độ và góc từng grapheme) nằm ở chỗ FE dùng lại được và xUnit chạy qua
<!-- AC:END -->

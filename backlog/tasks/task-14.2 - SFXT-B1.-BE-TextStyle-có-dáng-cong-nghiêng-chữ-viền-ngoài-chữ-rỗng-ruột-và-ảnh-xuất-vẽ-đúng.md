---
id: TASK-14.2
title: >-
  SFXT-B1. [BE] TextStyle có dáng cong, nghiêng chữ, viền ngoài, chữ rỗng ruột
  và ảnh xuất vẽ đúng
status: To Do
assignee: []
created_date: '2026-12-03T04:14:59Z'
updated_date: '2026-12-03T04:30:13Z'
labels:
  - letterer
  - sfx
  - be
dependencies: []
references:
  - panelforge-hub/docs/note/plans/14_SFX_TOOL_PLAN.md
parent_task_id: TASK-14
priority: medium
type: feature
ordinal: 156000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SFX manga thường uốn theo đường chuyển động, nghiêng kiểu lao tới, có viền kép hoặc rỗng ruột, cỡ to dần. TextStyle hiện chỉ có viền đơn, nên SFX luôn thẳng hàng. Warp phải là tham số (7 dáng + độ cong), không phải mesh, để overlay FE, ảnh xuất FE và ảnh xuất BE vẽ ra cùng một kết quả và chữ vẫn sửa, dịch được. Kiên đã chốt ngày 2026-12-03: làm warp (Q-T3), viền kép và rỗng ruột (Q-T4), giãn chữ (Q-T10); bóng đổ vẫn không làm. Hợp đồng trường và công thức: plan 14_SFX_TOOL_PLAN.md §3.1, §3.2 (công thức ở §3.2 là chuẩn, hub không có LETTERER_SPEC.md).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 TextStyle nhận Warp, WarpAmount, Skew, OuterStrokeColor, OuterStrokeWidth, TextOpacity, LetterSpacing, Taper đều nullable; Validated() chặn giá trị ngoài miền ở plan 14 §3.1
- [ ] #2 Event cũ không có các trường này vẫn đọc được và ảnh xuất không đổi
- [ ] #3 SkiaPageLetteringCompositor vẽ từng grapheme theo công thức §3.2, có ảnh golden cho 7 dáng
- [ ] #4 Kiểm TEXT_OVERFLOW dùng hộp bao sau biến đổi
- [ ] #5 Bộ test vector dùng chung (chữ, kiểu → toạ độ và góc từng grapheme) là file JSON trong repo BE mà FE chép sang được, xUnit chạy qua
<!-- AC:END -->

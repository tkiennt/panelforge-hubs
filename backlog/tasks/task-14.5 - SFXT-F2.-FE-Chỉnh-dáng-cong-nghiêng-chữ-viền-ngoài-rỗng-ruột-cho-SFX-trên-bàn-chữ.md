---
id: TASK-14.5
title: >-
  SFXT-F2. [FE] Chỉnh dáng cong, nghiêng chữ, viền ngoài, rỗng ruột cho SFX trên
  bàn chữ
status: To Do
assignee: []
created_date: '2026-12-03T04:15:50Z'
updated_date: '2026-12-03T04:30:14Z'
labels:
  - letterer
  - sfx
  - fe
dependencies:
  - TASK-14.2
references:
  - panelforge-hub/docs/note/plans/14_SFX_TOOL_PLAN.md
parent_task_id: TASK-14
priority: medium
type: feature
ordinal: 159000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Phần FE của warp tham số. Overlay (SVG) và ảnh xuất FE (Canvas 2D) phải vẽ giống ảnh xuất BE, nếu không bàn chữ và ảnh độc giả sẽ khác nhau. Làm theo hợp đồng ở plan 14_SFX_TOOL_PLAN.md §3.1, §3.2 và §3.3 mục 1, mục 3 (Lấy dáng từ bản gốc). Có thể code với mock trước, nhưng chỉ merge sau TASK-14.2 (cung cấp các trường TextStyle mới và bộ test vector dùng chung).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Khối SfxStyleControls có Dáng chữ (7 dáng), Độ cong −1..1, Nghiêng chữ −30..30°, To dần/Nhỏ dần, Giãn chữ, Viền ngoài, Rỗng ruột; chỉ lưu khi thả tay
- [ ] #2 Overlay và compositePageRenderer vẽ từng grapheme theo công thức §3.2 khi Warp khác none; Warp none giữ cách vẽ cũ
- [ ] #3 Vitest chạy cùng bộ test vector với BE, sai số ≤ 0.5px
- [ ] #4 Bàn dịch có nút Lấy dáng từ bản gốc chép Warp, WarpAmount, Skew, Taper, Rotation sang bóng dịch
- [ ] #5 Chuỗi mới có đủ vi và en
<!-- AC:END -->

---
id: TASK-14.1
title: >-
  SFXT-F1. [FE] Thư viện kiểu SFX và chế độ xem Gốc/Dịch/Song song ở bàn dịch và
  Editor
status: To Do
assignee: []
created_date: '2026-12-03T04:14:58Z'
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
Letterer đang phải chỉnh tay màu/cỡ cho từng SFX: preset FE chỉ có một kiểu `sfx`, và preset Series loại SoundEffect (TypographyPreset) do Producer tạo không xuất hiện ở bàn chữ. Khi dịch, không xem được SFX gốc nằm dưới bản dịch nên khó đặt cùng hướng và cỡ, Editor cũng không có cách xem này khi duyệt. Plan: panelforge-hub/docs/note/plans/14_SFX_TOOL_PLAN.md §3.3 (mục 2 tab Kiểu, mục 3, mục 4) và §4 SFXT-F1. Không cần BE mới. Preset Series chỉ đọc qua API TypographyPresets hiện có.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Ngăn Thư viện SFX (tab Kiểu) liệt kê kiểu có sẵn của FE và preset Series UsageType=SoundEffect
- [ ] #2 Áp kiểu cho SFX đang chọn, cho mọi SFX của trang và của chương; mỗi element lưu bằng version riêng, gặp 409 thì dừng và báo số SFX đã áp
- [ ] #3 Bàn dịch L12 và tab Bản dịch E12 có thanh chế độ xem Gốc / Dịch / Song song (Song song: SFX gốc mờ dưới bản dịch); Editor chỉ đọc
- [ ] #4 SFX có nút Lên trên / Xuống dưới đổi thứ tự lớp so với bóng khác
- [ ] #5 Mọi chuỗi mới có đủ vi và en; dùng primitive src/shared/ui
- [ ] #6 Có Vitest cho áp kiểu hàng loạt dừng ở 409 và cho chuyển chế độ xem
<!-- AC:END -->

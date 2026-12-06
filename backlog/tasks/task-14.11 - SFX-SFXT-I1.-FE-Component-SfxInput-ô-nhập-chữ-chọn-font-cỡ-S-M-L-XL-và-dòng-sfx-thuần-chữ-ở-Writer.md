---
id: TASK-14.11
title: >-
  [SFX] SFXT-I1. [FE] Component SfxInput (ô nhập chữ, chọn font, cỡ S/M/L/XL) và
  dòng sfx thuần chữ ở Writer
status: Done
assignee: []
created_date: '2026-12-03T04:27:00Z'
updated_date: '2026-12-06T04:06:50Z'
labels:
  - sfx
  - fe
  - writer
dependencies:
  - TASK-14.4
references:
  - panelforge-hub/docs/note/plans/14_SFX_TOOL_PLAN.md
parent_task_id: TASK-14
priority: high
type: feature
ordinal: 166000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Theo Q-T16 và Q-T17: dòng sfx trong bàn viết kịch bản (Writer) chỉ nhập chữ thuần, không gắn font/cỡ hay gợi ý kho (f09c1085). Tạo component SfxInput dùng chung ở bàn chữ và bàn dịch: ô nhập chữ, chọn font SFX lọc theo hệ chữ (xem trước bằng chính font), chỉnh cỡ S/M/L/XL và phím tắt Enter, Ctrl+[, Ctrl+].
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Dòng sfx của kịch bản trên màn Writer chỉ nhập chữ thuần; kịch bản đóng băng thì chỉ đọc
- [x] #2 Ô chọn font trong SfxInput lọc theo hệ chữ ngôn ngữ đang nhập, mỗi dòng hiển thị bằng chính font đó và chữ đang gõ
- [x] #3 Có 4 nút cỡ S/M/L/XL; phím tắt Enter và Ctrl+[ / Ctrl+] hoạt động
- [x] #4 Vitest cho SfxInput (lọc font theo hệ chữ, phím tắt, chỉnh cỡ); chuỗi mới có đủ vi và en
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-06: Hoàn tất theo phạm vi thu hẹp (Q-T16 f09c1085 + Q-T17 9511f57a). SfxInput.test.tsx pass (2/2).
<!-- SECTION:NOTES:END -->

---
id: TASK-14.11
title: >-
  [SFX] SFXT-I1. [FE] Ô nhập SFX có gợi ý kho, chọn font và cỡ trong bàn viết
  kịch bản
status: To Do
assignee: []
created_date: '2026-12-03T04:27:00Z'
updated_date: '2026-12-05T09:02:44Z'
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
Kiên muốn trọng tâm là khi nhập SFX chọn được font và chỉnh được cỡ, kèm kho SFX hay dùng. Hiện dòng sfx trong bàn viết kịch bản (ScreenplayFlowEditor, TipTap) chỉ là chữ trơn màu cam, không có font, cỡ hay gợi ý. Việc này tạo component SfxInput dùng lại được (bàn chữ, bàn dịch, màn Admin dùng ở TASK-14.8) và gắn vào dòng sfx. Có thể dựng bằng dữ liệu giả theo hợp đồng ở plan 14_SFX_TOOL_PLAN.md §3.0 và §3.7, nhưng chỉ merge sau TASK-14.4 (API kho, danh mục font, trường ScriptLine).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 SfxInput gợi ý tối đa 8 mục kho khi gõ (khớp chữ, phiên âm, nghĩa), mỗi mục xem trước bằng đúng font của biến thể
- [ ] #2 Ô chọn font chỉ liệt kê font SFX có hệ chữ của ngôn ngữ đang nhập, mỗi dòng hiển thị bằng chính font đó và chữ đang gõ
- [ ] #3 Có 4 nút cỡ S/M/L/XL; phím tắt ↑/↓, Enter, Esc, Ctrl+[ và Ctrl+] hoạt động
- [ ] #4 Dòng sfx của kịch bản lưu SfxEntryId, SfxFontFamily, SfxSizeLevel và hiển thị chữ bằng font, cỡ tương đối đã chọn; chip Kho chuyển sang đã chỉnh khi sửa chữ
- [ ] #5 Kịch bản đóng băng thì ô nhập chỉ đọc
- [ ] #6 Font chỉ nạp khi mở danh sách; Vitest cho gợi ý, lọc font theo hệ chữ và phím tắt; chuỗi mới có đủ vi và en
<!-- AC:END -->

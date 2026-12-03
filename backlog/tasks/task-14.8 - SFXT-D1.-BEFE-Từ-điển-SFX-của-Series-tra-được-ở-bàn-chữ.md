---
id: TASK-14.8
title: SFXT-D1. [BE+FE] Từ điển SFX của Series tra được ở bàn chữ
status: To Do
assignee: []
created_date: '2026-12-03T04:15:53Z'
updated_date: '2026-12-03T04:16:06Z'
labels:
  - letterer
  - bible
  - sfx
dependencies:
  - TASK-14.1
  - TASK-14.10
references:
  - panelforge-hub/docs/note/plans/14_SFX_TOOL_PLAN.md
  - https://www.comicbookfx.com/
  - https://www.thejadednetwork.com/sfx/
parent_task_id: TASK-14
priority: low
type: feature
ordinal: 162000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Người dịch phải tự nghĩ từ tượng thanh tương đương mỗi lần, nên cùng một âm ở các chương được dịch khác nhau. Từ điển của Series gồm chữ gốc, phiên âm, nghĩa, thẻ loại và chữ tương đương theo ngôn ngữ. Ý tưởng tổ chức theo thẻ và biến thể học từ comicbookfx.com, cách giải nghĩa theo ngữ cảnh học từ từ điển JADED (không lấy dữ liệu). Đề xuất lưu thành mục Bible loại Thuật ngữ thẻ sfx; chờ Kiên chốt Q-T2. Plan 14_SFX_TOOL_PLAN.md §3.1, §3.3 mục 2 tab Từ điển, §3.4.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mục từ điển SFX có chữ gốc, phiên âm, nghĩa, thẻ loại và chữ tương đương theo ngôn ngữ kèm preset gợi ý
- [ ] #2 Tab Từ điển trong Thư viện SFX tìm được theo chữ, phiên âm, nghĩa, thẻ; bấm mục thì đặt SFX mới hoặc thay chữ SFX đang chọn
- [ ] #3 Letterer chỉ đề xuất mục mới (nháp); chỉ mục đã duyệt mới hiện cho người khác
- [ ] #4 Có xUnit và Vitest cho tìm kiếm và quyền đề xuất
<!-- AC:END -->

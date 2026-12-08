---
id: TASK-1.4
title: '[Producer] A4. Sửa mục sidebar "Tiền sản xuất" sáng sai'
status: Done
assignee: []
created_date: '2026-11-29T06:47:24Z'
updated_date: '2026-12-05T08:49:35Z'
labels:
  - producer
  - fe
dependencies: []
references:
  - handoff/producer-artist-agy-prompt.md
parent_task_id: TASK-1
priority: medium
ordinal: 308000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
isActive dùng pathname.includes(/script) nên sáng sai. Chỉ active khi khớp /chapters/:id/script/review; chưa chọn chương thì ẩn Tiền sản xuất, Sản xuất, Kiểm duyệt & Bàn giao (đề xuất).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 isActive chỉ khi path là /chapters/:id/script/review
- [ ] #2 AppShell.test: series chưa chọn chương chỉ còn 1 mục cấp chương
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đạt (a2c2dc4): mục cấp chương chỉ hiện khi đã chọn chương, isActive khớp đúng path.
<!-- SECTION:NOTES:END -->

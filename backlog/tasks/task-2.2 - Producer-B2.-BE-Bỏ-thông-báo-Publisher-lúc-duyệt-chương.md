---
id: TASK-2.2
title: '[Producer] B2. [BE] Bỏ thông báo Publisher lúc duyệt chương'
status: Done
assignee: []
created_date: '2026-11-29T06:47:29Z'
updated_date: '2026-12-05T08:50:14Z'
labels:
  - producer
  - be
  - chapter-handoff
  - notification
dependencies: []
references:
  - handoff/producer-artist-agy-prompt.md
parent_task_id: TASK-2
priority: high
ordinal: 305000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
ApproveChapterCommand gửi ChapterReadyForPublication cho Publisher trước khi bàn giao, nên Publisher nhận 2 thông báo. Xoá khối này, báo đội sản xuất thay (xem C7). Không đổi enum.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Duyệt chương không tạo thông báo cho Publisher
- [ ] #2 Bàn giao vẫn tạo ChapterHandedOff
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đạt (5f2e38a): bỏ báo Publisher lúc duyệt, báo đội sản xuất 'Chương N đã được duyệt'.
<!-- SECTION:NOTES:END -->

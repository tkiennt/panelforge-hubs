---
id: TASK-1.6
title: '[Producer] A6. Chuyển chuỗi cứng ở Tổng quan chương sang i18n'
status: Done
assignee: []
created_date: '2026-11-29T06:47:25Z'
updated_date: '2026-12-05T08:49:54Z'
labels:
  - producer
  - fe
  - i18n
dependencies: []
references:
  - handoff/producer-artist-agy-prompt.md
parent_task_id: TASK-1
priority: medium
ordinal: 307000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
ProducerChapterManagementView.tsx, ProducerSharedHeader.tsx và khối "Chờ Producer chốt chương" trong SeriesWorkBoardView còn chuỗi tiếng Việt hardcode. Chuyển sang producer.chapterManagement.* (vi + en), không đổi nội dung.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Không còn chuỗi hardcode trong các file nêu
- [ ] #2 npm run i18n:check xanh
- [ ] #3 ProducerChapterManagementView.test xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đạt (be002af): chuỗi cứng chuyển sang i18n, parity 100%.
<!-- SECTION:NOTES:END -->

---
id: TASK-2.1
title: '[Producer] B1. [BE] Publisher chỉ thấy chương đã bàn giao'
status: Done
assignee: []
created_date: '2026-11-29T06:47:27Z'
updated_date: '2026-12-05T08:50:02Z'
labels:
  - producer
  - publisher
  - be
  - chapter-handoff
dependencies: []
references:
  - handoff/producer-artist-agy-prompt.md
parent_task_id: TASK-2
priority: high
ordinal: 306000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
GetPublisherWorkspacesQuery, GetPublisherSeriesQuery, GetPublisherSeriesDetailQuery lọc/đếm ChapterApproved mà không xét IsHandedOff, nên Publisher thấy chương chưa bàn giao và bấm Phát hành bị lỗi.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mọi chỗ lọc/đếm ChapterApproved trong 3 query có thêm c.IsHandedOff
- [ ] #2 Test: chương chưa bàn giao không hiện/không được đếm; sau HandOff thì có
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đạt (817c2a8): thêm IsHandedOff ở 3 query + PublisherHandoffVisibilityTests.
<!-- SECTION:NOTES:END -->

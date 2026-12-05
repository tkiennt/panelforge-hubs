---
id: TASK-1.3
title: '[Producer] A3. Dọn hàm dựng URL trùng trong routePaths'
status: Done
assignee: []
created_date: '2026-11-29T06:47:23Z'
updated_date: '2026-12-05T08:49:31Z'
labels:
  - producer
  - fe
dependencies: []
references:
  - handoff/producer-artist-agy-prompt.md
parent_task_id: TASK-1
priority: low
ordinal: 310000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
buildExportUrl trùng buildSeriesExportUrl, buildPublishingUrl trỏ route chỉ là redirect. Đổi người dùng sang buildSeriesExportUrl rồi xoá 2 hàm.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 buildExportUrl và buildPublishingUrl đã xoá
- [ ] #2 routePaths.test.ts cập nhật và xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đạt (110e30d).
<!-- SECTION:NOTES:END -->

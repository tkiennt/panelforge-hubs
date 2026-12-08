---
id: TASK-4.2
title: '[Editor] Sửa chữ "Chờ {stage}" hiện sai cho ô đang vẽ'
status: Done
assignee: []
created_date: '2026-11-29T06:47:41Z'
updated_date: '2026-12-05T08:51:30Z'
labels:
  - editor
  - be
dependencies: []
references:
  - handoff/editor-phases-fix-prompt.md
parent_task_id: TASK-4
priority: medium
ordinal: 294000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
GetSeriesActiveTasksQuery tính AwaitingSiblingBranch cho mọi ô nên ô InProgress cũng hiện "Chờ Lettering". Chỉ tính khi Submitted hoặc UnderReview.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Ô InProgress có AwaitingStageName == null
- [ ] #2 SeriesActiveTasksTests có assert mới và xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
01/12 phân loại: GIAO AGY (việc đơn giản), Claude nghiệm thu.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
01/12 kiểm trên trungkien (BE): GetSeriesActiveTasksQuery chỉ tính AwaitingSiblingBranch khi ô Submitted/UnderReview; SeriesActiveTasksTests.cs:119 đã assert ô InProgress có AwaitingStageName == null. Đã xong từ trước.
<!-- SECTION:FINAL_SUMMARY:END -->

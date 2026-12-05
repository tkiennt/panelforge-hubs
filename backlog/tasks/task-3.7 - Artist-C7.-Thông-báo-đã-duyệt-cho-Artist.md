---
id: TASK-3.7
title: '[Artist] C7. Thông báo "đã duyệt" cho Artist'
status: Done
assignee: []
created_date: '2026-11-29T06:47:38Z'
updated_date: '2026-12-05T08:51:14Z'
labels:
  - artist
  - be
  - fe
  - notification
dependencies: []
references:
  - handoff/producer-artist-agy-prompt.md
parent_task_id: TASK-3
priority: medium
ordinal: 296000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Thông báo duyệt ô chỉ có tên công đoạn, không có số trang và không mở thẳng trang; duyệt cả chương không báo đội sản xuất. Thêm số trang, báo assignee khi duyệt chương, link mở đúng desk.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Duyệt 1 ô: thông báo có số trang
- [x] #2 Duyệt chương: mỗi assignee nhận 1 thông báo, người duyệt không nhận
- [x] #3 Link AssignmentApproved mở desk đúng chương
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
BE đạt (dc64096). FE (c88f9c2) đổi link AssignmentApproved sang bàn vẽ làm vỡ test NotificationBell 'VIỆC 2'; cần sửa test hoặc logic (Producer/Editor nhận AssignmentApproved cũng bị đưa vào bàn vẽ Artist).

Đã hoàn thành qua BE dc64096 (kèm page number), FE c88f9c2 và fix a9fd13f (fallback to grid khi assignmentId null, 32/32 tests pass).
<!-- SECTION:NOTES:END -->

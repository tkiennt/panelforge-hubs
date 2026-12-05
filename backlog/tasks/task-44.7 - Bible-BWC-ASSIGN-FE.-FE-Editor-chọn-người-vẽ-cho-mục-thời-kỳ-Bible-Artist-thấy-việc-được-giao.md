---
id: TASK-44.7
title: >-
  [Bible] BWC-ASSIGN-FE. [FE] Editor chọn người vẽ cho mục/thời kỳ Bible, Artist
  thấy việc được giao
status: To Do
assignee: []
created_date: '2026-12-05T09:30:17Z'
labels:
  - bible
  - frontend
dependencies: []
parent_task_id: TASK-44
priority: medium
type: feature
ordinal: 355000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Làm sau khi xong TASK-42, TASK-26 và CTR. API đã có ở task BE BWC-ASSIGN-BE, nằm cạnh task này dưới TASK-44: xem phần tóm tắt cuối của task đó để có hợp đồng API đầy đủ.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Trong màn Bible hoặc tiền sản xuất, Editor có ô chọn Artist (danh sách thành viên Series vai Artist) và ngày hạn, cho cả mục và cho từng thời kỳ
- [ ] #2 Editor chọn nhiều mục rồi giao một lần qua POST /bible/assignments
- [ ] #3 Thẻ mục và thời kỳ hiện tên người được giao và hạn; thời kỳ không có người giao riêng thì hiện người giao của cả mục
- [ ] #4 Artist không phải người được giao thấy nút nộp concept bị khoá kèm lý do; BE vẫn trả 403 nếu cố nộp
- [ ] #5 Map NotificationType BibleDesignAssigned trong notificationBadge.ts; chuỗi có đủ vi và en
<!-- AC:END -->

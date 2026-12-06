---
id: TASK-44.7
title: >-
  [Bible] BWC-ASSIGN-FE. [FE] Editor chọn người vẽ cho mục/thời kỳ Bible, Artist
  thấy việc được giao
status: Done
assignee: []
created_date: '2026-12-05T09:30:17Z'
updated_date: '2026-12-06T06:56:36Z'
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
- [x] #1 Trong màn Bible hoặc tiền sản xuất, Editor có ô chọn Artist (danh sách thành viên Series vai Artist) và ngày hạn, cho cả mục và cho từng thời kỳ
- [x] #2 Editor chọn nhiều mục rồi giao một lần qua POST /bible/assignments
- [x] #3 Thẻ mục và thời kỳ hiện tên người được giao và hạn; thời kỳ không có người giao riêng thì hiện người giao của cả mục
- [x] #4 Artist không phải người được giao thấy nút nộp concept bị khoá kèm lý do; BE vẫn trả 403 nếu cố nộp
- [x] #5 Map NotificationType BibleDesignAssigned trong notificationBadge.ts; chuỗi có đủ vi và en
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-06 FE `b507386c` feat(bible): let editor assign bible design artists from the bible. bibleService.assignDesign (1 dòng → PUT entries/{eid}/assignee hoặc .../revisions/{rid}/assignee; nhiều dòng → POST /bible/assignments). Workbench (BibleEntityDetailModal): Editor có 2 dòng chọn Artist + hạn (cả mục, thời kỳ đang xem), chỉ liệt kê thành viên Series vai Artist; hiện người vẽ thật (thời kỳ, không có thì theo cả mục). Hàng đợi thiết kế (ArtistBibleOverview, vai editor): nút 'Giao người vẽ' mở BibleAssignDesignModal chọn nhiều thời kỳ, tuỳ chọn giao cả mục; chip hiện người vẽ và hạn. Artist không phải người được giao: nút nộp concept/nộp lại/tải ảnh bị khoá kèm lý do (BE vẫn 403). Thông báo BibleDesignAssigned map trong notificationBadge, NotificationBell, NotificationCenterView. Vitest: BibleDesignAssignment.test, BibleEntityDetailModal (giao thời kỳ + Artist bị chặn), bible.service (3 nhánh route). i18n:check 100%.
<!-- SECTION:NOTES:END -->

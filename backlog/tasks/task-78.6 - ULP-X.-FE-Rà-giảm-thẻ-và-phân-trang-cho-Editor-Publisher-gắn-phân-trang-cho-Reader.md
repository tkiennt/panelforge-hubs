---
id: TASK-78.6
title: >-
  ULP-X. [FE] Rà giảm thẻ và phân trang cho Editor/Publisher, gắn phân trang cho
  Reader
status: To Do
assignee: []
created_date: '2026-12-10T18:21:43Z'
labels:
  - ui-loop
  - reader
  - publisher
dependencies: []
parent_task_id: TASK-78
priority: low
type: task
ordinal: 486000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Phần còn lại khi dừng hai làn:
- Editor/Publisher chưa rà màn nhiều thẻ, chưa lập bảng phân trang.
- Reader chưa gắn phân trang: lịch sử Ví, danh sách chương, Thư viện, catalog.
- Gắn phân trang phải dùng `src/shared/ui/Pagination.tsx` và `useClientPagination` do làn Admin đang làm. Chỉ bắt đầu sau khi hai thứ đó đã merge.

Ngoài làn, giao cho Main:
- Hồ sơ (`UserProfileView` dùng chung): thu ảnh bìa, bỏ dòng mô tả.
- P2 `ChapterFrame` dùng chung: tab và chip ở 375 px.
- Route guard báo "Vai trò USER" ngay sau khi đăng nhập.
<!-- SECTION:DESCRIPTION:END -->

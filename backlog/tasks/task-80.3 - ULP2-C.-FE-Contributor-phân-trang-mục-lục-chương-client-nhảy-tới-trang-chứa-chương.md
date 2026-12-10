---
id: TASK-80.3
title: >-
  ULP2-C. [FE] Contributor: phân trang mục lục chương (client, nhảy tới trang
  chứa chương)
status: To Do
assignee: []
created_date: '2026-12-10T18:53:53Z'
labels:
  - ui-loop
  - contributor
dependencies: []
parent_task_id: TASK-80
priority: low
type: enhancement
ordinal: 491000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Đã merge (lần cuối `07a8e6fa`):
- skeleton khi đang chờ tải vai trò;
- `/my-work` dạng danh sách dòng, số thẻ giảm từ 26 xuống 7;
- Đọc bộ truyện dạng phẳng;
- thông báo phân trang phía server.

Còn lại:
- Mục lục chương ở màn Đọc bộ truyện đang lọc chương đã duyệt ở client và có link sâu `?chapterId=`. Phân trang phía server sẽ làm hỏng link tới chương nằm ở trang khác. Đề xuất (chờ Kiên chốt): dùng `useClientPagination`, và khi có `chapterId` thì tự nhảy tới trang chứa chương đó. Chi tiết ở báo cáo của làn, mục 3b.
- BE `GET /api/me/work` chưa có phân trang. Chỉ cần làm khi một người có trên khoảng 200 việc.
<!-- SECTION:DESCRIPTION:END -->

---
id: TASK-54.3
title: >-
  [Real-time] RT-03. [BE] Phát ChapterChanged cho mọi thay đổi trang, panel,
  bóng thoại và job nền
status: To Do
assignee: []
created_date: '2026-12-07T04:22:39Z'
labels:
  - signalr
  - be
  - chapter
dependencies: []
parent_task_id: TASK-54
priority: high
type: bug
ordinal: 372000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
ChapterChangeBroadcastFilter chỉ phát ChapterChanged khi route có tham số chapterId. Các thay đổi qua route api/pages/{pageId}/* (sắp xếp, xoá, tách ảnh, khôi phục phiên bản, canvas settings, keep-out zones), toàn bộ PanelsController, ElementsController (bóng thoại), callback /internal/ai và job nền đều không phát, dù chú thích trong filter ghi là có hỗ trợ bóng thoại. Ví dụ: Producer xoá một trang khi Editor đang mở lưới giao việc, lưới của Editor không tự tải lại. Filter còn gửi sự kiện kèm RequestAborted, nên client ngắt ngay sau khi nhận response có thể làm huỷ việc phát sự kiện. Rà soát mới đối chiếu Pages, Panels, Elements, Assignments; các controller khác chưa đối chiếu hết.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Thay đổi trang, panel, bóng thoại (element) và ô lưới việc đều phát ChapterChanged tới đúng nhóm chương, dù route không có chapterId
- [ ] #2 Thay đổi do callback AI nội bộ và job nền cũng phát ChapterChanged
- [ ] #3 Sự kiện chỉ phát sau khi thay đổi đã commit, và không bị huỷ khi client ngắt request sớm
- [ ] #4 Request thất bại hoặc bị rollback không phát sự kiện
- [ ] #5 Danh sách đầy đủ các controller/handler làm đổi dữ liệu chương được đối chiếu và ghi vào ghi chú task
- [ ] #6 Test tự động phủ ít nhất: xoá trang, sửa panel, sửa bóng thoại đều phát sự kiện cho đúng chương
<!-- AC:END -->

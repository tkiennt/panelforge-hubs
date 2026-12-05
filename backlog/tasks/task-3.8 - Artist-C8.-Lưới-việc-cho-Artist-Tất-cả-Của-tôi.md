---
id: TASK-3.8
title: '[Artist] C8. Lưới việc cho Artist (Tất cả / Của tôi)'
status: Done
assignee: []
created_date: '2026-11-29T06:47:39Z'
updated_date: '2026-12-05T08:51:18Z'
labels:
  - artist
  - fe
dependencies: []
references:
  - handoff/producer-artist-agy-prompt.md
parent_task_id: TASK-3
priority: medium
ordinal: 295000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Artist không có lối vào TaskGridBoard. Thêm prop assigneeFilter (mặc định all), bộ chuyển Tất cả/Của tôi, chế độ chỉ đọc cho Artist/Letterer, mục sidebar "Lưới việc".
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 TaskGridBoard.test: filter mine chỉ còn hàng có ô của user, all hiện đủ
- [x] #2 AppShell.test: Artist trong series thấy mục Lưới việc
- [x] #3 Artist/Letterer không thấy thao tác giao việc/duyệt
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Bộ lọc + mục sidebar đạt (30cbe05). Thiếu: mặc định 'Của tôi' cho Artist/Letterer. Ngoài phạm vi: commit đổi 'Yêu cầu sửa' gửi phiếu cho mọi khung của trang (rải phiếu, trái quyết định review-loop) và làm vỡ 2 test TaskGridBoard.

Đã hoàn thành qua commit 30cbe05d (bộ lọc Tất cả / Của tôi trên task grid và điều hướng sidebar cho Artist).
<!-- SECTION:NOTES:END -->

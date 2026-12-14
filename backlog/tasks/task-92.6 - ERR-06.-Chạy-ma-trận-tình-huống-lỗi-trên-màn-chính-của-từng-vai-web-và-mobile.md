---
id: TASK-92.6
title: ERR-06. Chạy ma trận tình huống lỗi trên màn chính của từng vai, web và mobile
status: To Do
assignee: []
created_date: '2026-12-14T08:12:09Z'
labels:
  - v3
  - ERR
  - audit
  - qa
milestone: m-0
dependencies: []
parent_task_id: TASK-92
priority: medium
type: task
ordinal: 560000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Chỉ kiểm tra, chưa sửa. Gom các phép thử của ERR-01..05 thành một ma trận chạy lại được, để sau khi sửa so được trước và sau. Chạy ở local hoặc VM test (cổng 8443), không chạy trên production.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Ma trận tình huống: BE tắt, BE chậm, mất mạng giữa chừng, hết phiên 401, 403, 404, 409, 413, 429, 500
- [ ] #2 Màn thử: mỗi vai một màn đọc và một thao tác lưu (Producer, Writer, Artist, Letterer, Editor, Publisher, Admin, Reader) và đọc truyện trên mobile
- [ ] #3 Mỗi ô ghi: người dùng thấy gì, có thử lại được không, dữ liệu có mất không; kèm ảnh
- [ ] #4 Cách tạo từng tình huống được ghi lại để chạy lại (ví dụ Playwright route mock hoặc throttling)
- [ ] #5 Không sửa code
<!-- AC:END -->

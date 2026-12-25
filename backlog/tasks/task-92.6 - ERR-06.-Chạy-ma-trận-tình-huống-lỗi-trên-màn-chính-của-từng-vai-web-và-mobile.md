---
id: TASK-92.6
title: ERR-06. Chạy ma trận tình huống lỗi trên màn chính của từng vai, web và mobile
status: In Progress
assignee: []
created_date: '2026-12-14T08:12:09Z'
updated_date: '2026-12-25T08:12:28Z'
labels:
  - v3
  - ERR
  - audit
  - qa
milestone: m-0
dependencies: []
documentation:
  - docs/audit/err-2026-12/REPORT.md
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
- [x] #1 Ma trận tình huống: BE tắt, BE chậm, mất mạng giữa chừng, hết phiên 401, 403, 404, 409, 413, 429, 500
- [ ] #2 Màn thử: mỗi vai một màn đọc và một thao tác lưu (Producer, Writer, Artist, Letterer, Editor, Publisher, Admin, Reader) và đọc truyện trên mobile
- [ ] #3 Mỗi ô ghi: người dùng thấy gì, có thử lại được không, dữ liệu có mất không; kèm ảnh
- [x] #4 Cách tạo từng tình huống được ghi lại để chạy lại (ví dụ Playwright route mock hoặc throttling)
- [x] #5 Không sửa code
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Dựng ma trận tình huống từ mã, chọn màn thử cho từng vai và ghi cách tạo lại. Chưa chạy. Ghi vào REPORT.md §7.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-25: ma trận ở REPORT.md §7.1 là dự đoán từ mã, chưa chạy ô nào và chưa có ảnh. Màn thử từng vai ở §7.2, cách tạo tình huống ở §7.3 (đoạn Playwright chưa chạy thử). Còn thiếu: #2 và #3 cần một lượt chạy thật ở local hoặc VM test 8443. Bốn điểm nên thử trước nằm ở §8.

2026-12-25, đã chạy bốn điểm nặng ở local, cả bốn đều xảy ra (REPORT.md §8.1): N1 lưu kịch bản khi tải lỗi gửi đi bản thiếu; F2 refresh 429 làm văng đăng nhập web; M1 và M2 mobile văng phiên và treo hàng đợi; B2 mất CORS khi 500 (app mô phỏng). Lệnh ghi bị chặn ở trình duyệt nên dữ liệu không đổi. #2 và #3 vẫn trống: mới thử màn Writer, còn các vai khác và ảnh tiếng Anh.
<!-- SECTION:NOTES:END -->

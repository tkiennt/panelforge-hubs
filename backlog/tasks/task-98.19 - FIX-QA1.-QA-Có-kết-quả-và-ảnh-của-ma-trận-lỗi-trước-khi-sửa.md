---
id: TASK-98.19
title: FIX-QA1. [QA] Có kết quả và ảnh của ma trận lỗi trước khi sửa
status: To Do
assignee: []
created_date: '2026-12-25T08:32:01Z'
labels:
  - v3
  - ERR
  - qa
milestone: m-0
dependencies: []
documentation:
  - docs/audit/err-2026-12/REPORT.md
parent_task_id: TASK-98
priority: medium
type: task
ordinal: 627000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Phần lớn ma trận lỗi mới là dự đoán từ mã. Cần kết quả chạy thật trước khi sửa để so sánh về sau và bắt những lỗi đọc mã không thấy. Bốn điểm nặng và màn soạn của Writer đã thử một phần (REPORT.md §8.1).

Chạy ở local hoặc VM test 8443, không chạy production. Màn thử ở §7.2, cách tạo tình huống ở §7.3. Kết quả cũng dùng để đóng TASK-92.4 #3 và TASK-92.6 #2, #3.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mỗi vai web có kết quả cho một màn đọc và một thao tác lưu; mobile có kết quả cho luồng đọc truyện
- [ ] #2 Mỗi ô ghi người dùng thấy gì, thử lại được không, dữ liệu có mất không
- [ ] #3 Có ảnh vi và en cho màn chính của mỗi vai web
- [ ] #4 Ô nào không chạy được ghi rõ lý do
- [ ] #5 Khác biệt với dự đoán được cập nhật vào REPORT.md §7
<!-- AC:END -->

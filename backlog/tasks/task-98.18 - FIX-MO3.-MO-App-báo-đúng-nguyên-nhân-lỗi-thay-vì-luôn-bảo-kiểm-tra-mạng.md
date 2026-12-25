---
id: TASK-98.18
title: FIX-MO3. [MO] App báo đúng nguyên nhân lỗi thay vì luôn bảo kiểm tra mạng
status: To Do
assignee: []
created_date: '2026-12-25T08:31:48Z'
updated_date: '2026-12-25T08:34:41Z'
labels:
  - v3
  - ERR
  - mobile
milestone: m-0
dependencies:
  - TASK-98.1
documentation:
  - docs/audit/err-2026-12/REPORT.md
parent_task_id: TASK-98
priority: medium
type: bug
ordinal: 626000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Trang truyện và trang đọc coi 404, 403, 500 như mất kết nối. 429 luôn báo đợi 1 phút kể cả khi hết lượt AI. Màn nạp xu nối câu lỗi kỹ thuật của thư viện vào thông báo, và lưu tuỳ chọn thông báo lỗi mà không báo gì.

Phát hiện M3, M4, M5, M6. Cần code lỗi ổn định từ FIX-BE1.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Không tìm thấy, không có quyền, lỗi máy chủ và mất mạng có câu khác nhau ở trang truyện và trang đọc
- [ ] #2 Lỗi có code được dịch theo code; hết lượt AI khác với gửi quá nhanh
- [ ] #3 Không màn nào hiện câu exception thô hay tiêu đề ProblemDetails tiếng Anh
- [ ] #4 Lưu tuỳ chọn thông báo lỗi thì công tắc về trạng thái cũ và có báo lỗi
- [ ] #5 Có test cho việc chọn câu theo code và theo mã HTTP
<!-- AC:END -->

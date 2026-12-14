---
id: TASK-92.3
title: 'ERR-03. Kiểm tra định dạng lỗi chung của API: mã lỗi, body, lỗi chưa bắt'
status: To Do
assignee: []
created_date: '2026-12-14T08:12:05Z'
labels:
  - v3
  - ERR
  - audit
  - be
milestone: m-0
dependencies: []
parent_task_id: TASK-92
priority: high
type: spike
ordinal: 557000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Chỉ kiểm tra, chưa sửa. BE không có global exception handler; chỉ có ConcurrencyConflictFilter (API/Common) cho 409. FE getApiErrorMessage đọc data.code, data.error, data.message, nên mọi lỗi cần cùng một khuôn để FE dịch được. Cần biết controller nào trả khuôn nào.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Bảng body trả về cho 400, 401, 403, 404, 409, 413, 422, 429, 500 ở các controller chính (Chapters, Pages, Assignments, Bible, Catalog, Wallet, Admin, Auth)
- [ ] #2 Xác định lỗi chưa bắt (exception ngoài DomainException) trả gì ở Development và Production, có lộ stack trace không
- [ ] #3 Liệt kê các code lỗi BE đang trả và code nào chưa có bản dịch errors.* ở FE (vi và en)
- [ ] #4 Kiểm tra 429 của rate limiter và lỗi validation model binding có cùng khuôn không
- [ ] #5 Đề xuất một khuôn lỗi chung (ví dụ ProblemDetails kèm code) và ảnh hưởng tới FE, mobile; ghi vào báo cáo ERR, không sửa code
<!-- AC:END -->

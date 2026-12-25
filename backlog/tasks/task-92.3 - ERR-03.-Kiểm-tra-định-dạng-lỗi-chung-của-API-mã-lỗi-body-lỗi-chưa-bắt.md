---
id: TASK-92.3
title: 'ERR-03. Kiểm tra định dạng lỗi chung của API: mã lỗi, body, lỗi chưa bắt'
status: In Progress
assignee: []
created_date: '2026-12-14T08:12:05Z'
updated_date: '2026-12-25T08:12:26Z'
labels:
  - v3
  - ERR
  - audit
  - be
milestone: m-0
dependencies: []
documentation:
  - docs/audit/err-2026-12/REPORT.md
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
- [x] #1 Bảng body trả về cho 400, 401, 403, 404, 409, 413, 422, 429, 500 ở các controller chính (Chapters, Pages, Assignments, Bible, Catalog, Wallet, Admin, Auth)
- [x] #2 Xác định lỗi chưa bắt (exception ngoài DomainException) trả gì ở Development và Production, có lộ stack trace không
- [x] #3 Liệt kê các code lỗi BE đang trả và code nào chưa có bản dịch errors.* ở FE (vi và en)
- [x] #4 Kiểm tra 429 của rate limiter và lỗi validation model binding có cùng khuôn không
- [x] #5 Đề xuất một khuôn lỗi chung (ví dụ ProblemDetails kèm code) và ảnh hưởng tới FE, mobile; ghi vào báo cáo ERR, không sửa code
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Đọc tĩnh controller, Program.cs và đối chiếu ResultErrorCodes với errors.* vi/en ở FE. Ghi vào docs/audit/err-2026-12/REPORT.md §3.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-25, chỉ đọc tĩnh. Bảng body theo controller ở REPORT.md §3.1, mã thiếu câu ở §3.4, khuôn đề xuất ở §3.5. 429 của rate limiter có body rỗng, model binding trả ProblemDetails không có code: cả hai khác khuôn chung. Còn thiếu: #2 mới suy từ cấu hình (Development hiện stack trace, Staging và Production body rỗng); cần gọi thử, nhất là nghi ngờ mất header CORS khi 500 (B2).

2026-12-25, chạy thử #2 trên app ASP.NET Core 9 mô phỏng cùng thứ tự middleware, không phải API thật: Development trả 500 kèm chi tiết lỗi và có header CORS; Staging và Production trả 500 body rỗng, không lộ stack, nhưng mất header CORS. Thêm UseExceptionHandler thì header có lại. Chi tiết ở REPORT.md §8.1.
<!-- SECTION:NOTES:END -->

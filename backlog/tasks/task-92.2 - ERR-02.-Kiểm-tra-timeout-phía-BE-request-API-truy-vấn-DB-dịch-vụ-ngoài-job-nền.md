---
id: TASK-92.2
title: >-
  ERR-02. Kiểm tra timeout phía BE: request API, truy vấn DB, dịch vụ ngoài, job
  nền
status: In Progress
assignee: []
created_date: '2026-12-14T08:12:04Z'
updated_date: '2026-12-25T07:58:45Z'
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
ordinal: 556000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Chỉ kiểm tra, chưa sửa. API chưa dùng request timeout của ASP.NET Core. HttpClient ra ngoài đã có timeout trong Infrastructure/DependencyInjection.cs (Google Play 15s, kiểm AI provider 10s, AI service theo ServiceTimeoutSeconds kèm circuit breaker, Copilot, ảnh AI, email 30s, health probe 5s). Cần biết khi các giới hạn này chạm thì client nhận mã gì, thông điệp gì, và có request nào có thể treo lâu (xuất file, quét, truy vấn nặng).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Bảng mọi timeout đang có ở BE: nơi đặt, giá trị, lấy từ cấu hình hay ghi cứng
- [ ] #2 Xác định command timeout của EF Core và các truy vấn hoặc handler có thể chạy quá 30s
- [x] #3 Ghi mã HTTP và body client nhận khi dịch vụ ngoài hết giờ hoặc circuit breaker mở (AI, email, thanh toán)
- [x] #4 Kiểm tra job nền và xuất file: có giới hạn thời gian và trạng thái lỗi cho người dùng không
- [x] #5 Kết quả ghi vào báo cáo ERR trong hub, không sửa code
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Đọc tĩnh mã đã commit (BE 8efd29c1), không build, không chạy. Ghi vào docs/audit/err-2026-12/REPORT.md §2.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-25, chỉ đọc tĩnh. Bảng ở REPORT.md §2.1, chỗ lệch ở §2.2, mã client nhận ở §2.4. EF không đặt CommandTimeout nên theo mặc định Npgsql 30 s, thử lại tối đa 5 lần. Job xuất file không có giới hạn thời gian và kẹt nếu API tắt giữa chừng (T5). Còn thiếu: #2 mới có danh sách truy vấn cần đo, chưa đo thời gian thật.
<!-- SECTION:NOTES:END -->

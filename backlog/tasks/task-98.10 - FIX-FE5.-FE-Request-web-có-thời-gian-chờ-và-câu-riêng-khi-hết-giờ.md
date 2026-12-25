---
id: TASK-98.10
title: FIX-FE5. [FE] Request web có thời gian chờ và câu riêng khi hết giờ
status: To Do
assignee: []
created_date: '2026-12-25T08:30:10Z'
updated_date: '2026-12-25T08:33:38Z'
labels:
  - v3
  - ERR
  - fe
milestone: m-0
dependencies:
  - TASK-98.9
  - TASK-98.4
documentation:
  - docs/audit/err-2026-12/REPORT.md
parent_task_id: TASK-98
priority: high
type: bug
ordinal: 618000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Web không đặt thời gian chờ cho request. Máy chủ treo thì vòng xoay quay mãi và nút lưu khoá mãi, chỉ còn cách tải lại trang và mất chữ chưa lưu. Chỗ duy nhất có giới hạn (sinh thumbnail AI) lại báo "Kiểm tra mạng" khi hết giờ. Chú thích về hạn token cũng lệch với cấu hình.

Phát hiện T1, T7. Mức theo nhóm ở REPORT.md §2.3, lấy theo mức chốt ở FIX-BE4.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Request thường, upload, xuất file và AI có mức chờ riêng, không thấp hơn mức của máy chủ
- [ ] #2 Hết giờ hiện câu riêng (vi, en), khác câu mất mạng
- [ ] #3 Hết giờ khi lưu thì nút dùng lại được và dữ liệu đang nhập còn nguyên
- [ ] #4 Với thao tác ghi, câu báo nhắc kiểm tra kết quả trước khi gửi lại
- [ ] #5 Chú thích hạn token khớp cấu hình
- [ ] #6 Có test cho hết giờ ở từng nhóm
<!-- AC:END -->

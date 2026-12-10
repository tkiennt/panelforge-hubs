---
id: TASK-76.11
title: '[Admin] ADM-11. [FE] Màn Giao dịch: sổ nền tảng, cơ cấu tiền và việc cần xử lý'
status: To Do
assignee: []
created_date: '2026-12-10T08:15:46Z'
updated_date: '2026-12-10T08:44:12Z'
labels:
  - admin
  - frontend
  - payments
dependencies:
  - TASK-76.4
  - TASK-76.5
  - TASK-76.7
  - TASK-76.8
  - TASK-76.19
documentation:
  - docs/note/plans/26_ADMIN_CONSOLE_PLAN.md
parent_task_id: TASK-76
priority: high
type: feature
ordinal: 460000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Màn Thanh toán hiện chỉ có giao dịch gói và nút duyệt/từ chối gói không còn việc (gói duyệt ngay khi trừ Ví). Admin cần thấy mọi tiền vào tài khoản nền tảng, cơ cấu theo loại, và một chỗ xử lý tiền vào không cộng được Ví và báo lỗi giao dịch của độc giả, kèm hoàn vào Ví. Cấu trúc màn ở plan 26 §7.7; biểu đồ theo §4.1 (StackedBarChart cơ cấu, StatLineChart tiền theo ngày).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Đầu màn có ba ô số kỳ: Nạp Ví, Bán gói, Doanh thu chương (kèm lượt mua); một thanh ngang xếp chồng cơ cấu và một đường tiền theo ngày, theo bảng plan 26 §4
- [ ] #2 Bảng giao dịch lọc theo loại, trạng thái, kỳ, mã đơn hoặc email; không còn nút duyệt/từ chối gói
- [ ] #3 Tab Cần xử lý liệt kê tiền vào không cộng được Ví và báo lỗi giao dịch; hành động Hoàn vào Ví (số tiền, lý do bắt buộc) và Đánh dấu đã xử lý
- [ ] #4 Kỳ không có dữ liệu hiện ô chữ thay vì đường 0 giả
- [ ] #5 Chữ song ngữ; typecheck, i18n:check và test view xanh
- [ ] #6 Nút Xuất CSV tải đúng các dòng của bộ lọc đang xem
- [ ] #7 Tab Đối soát SePay hiện kết quả theo ngày của ADM-19
<!-- AC:END -->

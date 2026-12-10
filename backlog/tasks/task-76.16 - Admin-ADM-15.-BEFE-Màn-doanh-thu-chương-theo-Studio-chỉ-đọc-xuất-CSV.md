---
id: TASK-76.16
title: '[Admin] ADM-15. [BE+FE] Màn doanh thu chương theo Studio (chỉ đọc, xuất CSV)'
status: To Do
assignee: []
created_date: '2026-12-10T08:16:41Z'
updated_date: '2026-12-10T08:36:09Z'
labels:
  - admin
  - backend
  - frontend
  - payments
dependencies:
  - TASK-76.4
  - TASK-76.7
  - TASK-76.8
documentation:
  - docs/note/plans/26_ADMIN_CONSOLE_PLAN.md
parent_task_id: TASK-76
priority: medium
type: feature
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Theo Q57, tiền độc giả mở khoá chương nằm ở tài khoản nền tảng nhưng được ghi là doanh thu của từng Studio. Admin chưa có chỗ nào xem số này để đối chiếu hay trả cho Studio. Kiên chốt Q57(4) = B ngày 2026-12-10: màn doanh thu theo Studio chỉ đọc, xuất CSV; không làm sổ chi trả trong hệ thống.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Admin chọn tháng, lọc theo chủ Studio (Producer) và xem bảng Studio: chủ Studio, lượt mua chương, doanh thu chương, theo ngôn ngữ ấn bản, thanh trong ô theo plan 26 §4
- [ ] #2 Xuất được CSV của tháng và bộ lọc đang xem
- [ ] #3 Số tổng khớp ô Doanh thu chương của màn Giao dịch cùng kỳ
- [ ] #4 Hợp đồng API ghi vào plan 26 §8; test query, typecheck, i18n:check xanh
<!-- AC:END -->

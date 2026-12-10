---
id: DRAFT-9
title: >-
  [Admin] ADM-15. [BE+FE] Màn doanh thu mở khoá chương theo Studio (chờ chốt
  Q57(4))
status: Draft
assignee: []
created_date: '2026-12-10T08:16:41Z'
labels:
  - admin
  - backend
  - frontend
  - payments
dependencies:
  - TASK-76.7
documentation:
  - docs/note/plans/26_ADMIN_CONSOLE_PLAN.md
parent_task_id: TASK-76
priority: low
type: feature
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Theo Q57, tiền độc giả mở khoá chương nằm ở tài khoản nền tảng nhưng được ghi là doanh thu của từng Studio. Admin chưa có chỗ nào xem số này. Kiên chưa chốt cách xử lý (Q57(4)): A không làm gì; B màn doanh thu theo Studio chỉ đọc, xuất CSV (đề xuất); C sổ chi trả có đánh dấu đã trả. Task để Draft cho tới khi chốt; nếu chọn C thì phải viết lại tiêu chí.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 (Phương án B) Admin chọn tháng và xem bảng Studio: lượt mở khoá, doanh thu, theo ngôn ngữ ấn bản, thanh trong ô theo plan 26 §4
- [ ] #2 Xuất được CSV của tháng đang xem
- [ ] #3 Số tổng khớp tổng mở khoá chương của màn Giao dịch cùng kỳ
- [ ] #4 Hợp đồng API ghi vào plan 26 §8; test query, typecheck, i18n:check xanh
<!-- AC:END -->

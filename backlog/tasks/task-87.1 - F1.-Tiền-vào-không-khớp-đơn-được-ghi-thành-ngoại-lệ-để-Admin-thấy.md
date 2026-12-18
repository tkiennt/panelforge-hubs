---
id: TASK-87.1
title: F1. Tiền vào không khớp đơn được ghi thành ngoại lệ để Admin thấy
status: Done
assignee: []
created_date: '2026-12-14T07:08:22Z'
updated_date: '2026-12-18T11:09:17Z'
labels:
  - v3
  - v3-fix
  - payments
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/31_V3_UNHAPPY_CASE_PLAN.md
parent_task_id: TASK-87
priority: high
type: bug
ordinal: 504000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Khi SePay báo có tiền vào mà nội dung chuyển khoản không có mã đơn PF hoặc mã không khớp đơn nào, BE chỉ ghi log (ProcessSePayWebhookCommand, nhánh IgnoredNoOrderCode / IgnoredOrderNotFound). Tiền thật đã vào nhưng Admin không có chỗ nào để thấy và xử lý. Tương ứng UHC-M1 ở plan 31.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Webhook có tiền vào nhưng không có mã đơn tạo một ngoại lệ tiền vào, giữ dữ liệu webhook gốc
- [x] #2 Webhook có mã đơn không tồn tại cũng tạo ngoại lệ
- [x] #3 Ngoại lệ hiện ở màn Ngoại lệ tiền vào của Admin và Admin xử lý được bằng hoàn Ví
- [x] #4 Gửi lại cùng webhook không tạo ngoại lệ trùng
- [x] #5 Có unit test cho cả hai nhánh
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
2026-12-18 merged into BE trungkien (780de09c, Codex 3952c65e + enum pin 72bb0e91). Webhook without order code or with unknown code records PaymentException(Unmatched) with the raw payload, idempotent per SePay transaction reference; shown in the existing Admin exceptions list, settled with wallet refund. Tests in SePayWebhookTests.
<!-- SECTION:FINAL_SUMMARY:END -->

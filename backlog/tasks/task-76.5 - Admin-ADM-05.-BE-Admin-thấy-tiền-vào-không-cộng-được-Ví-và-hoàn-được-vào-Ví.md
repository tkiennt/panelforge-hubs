---
id: TASK-76.5
title: >-
  [Admin] ADM-05. [BE] Admin thấy tiền vào không cộng được Ví và hoàn được vào
  Ví
status: Done
assignee: []
created_date: '2026-12-10T08:14:22Z'
updated_date: '2026-12-10T09:20:49Z'
labels:
  - admin
  - backend
  - payments
dependencies:
  - TASK-76.2
documentation:
  - docs/note/plans/26_ADMIN_CONSOLE_PLAN.md
parent_task_id: TASK-76
priority: high
type: feature
ordinal: 454000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
SePay khoá cứng nội dung chuyển khoản nên không có đơn sai mã, nhưng webhook vẫn bỏ qua ba ca có tiền thật: độc giả trả hai lần cho một đơn, tiền vào tài khoản cũ sau khi Admin đổi tài khoản, chuyển thiếu tiền. Ba ca này hiện chỉ ghi log server. Độc giả bấm "báo lỗi giao dịch" chỉ ghi một dòng audit. Lệnh hoàn tiền vào Ví đã có handler nhưng không có API. Kết quả: tiền thật của độc giả nằm ở tài khoản nền tảng mà không ai biết để trả lại.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Ba ca webhook bỏ qua có tiền (trả hai lần, sai tài khoản, thiếu tiền) được lưu lại kèm mã đơn, số tiền, mã giao dịch ngân hàng; webhook gửi lại không tạo dòng trùng
- [ ] #2 Admin xem được danh sách ngoại lệ tiền vào và báo lỗi giao dịch của độc giả, lọc theo trạng thái mở/đã xử lý
- [ ] #3 Admin hoàn được tiền vào Ví một người dùng với số tiền và lý do bắt buộc; ghi giao dịch Refund và audit; ngoại lệ liên quan chuyển sang đã xử lý
- [ ] #4 Admin đánh dấu được một ngoại lệ hoặc báo lỗi là đã xử lý kèm ghi chú
- [ ] #5 Hoàn tiền hai lần cho cùng ngoại lệ bị chặn (409)
- [ ] #6 Hợp đồng API ghi vào plan 26 §8; test webhook và hoàn tiền xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented PaymentException entity, webhook capture, reader dispute capture, resolve endpoint, and admin wallet-refund endpoint.
<!-- SECTION:NOTES:END -->

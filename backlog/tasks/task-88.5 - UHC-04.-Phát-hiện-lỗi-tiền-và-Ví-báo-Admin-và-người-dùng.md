---
id: TASK-88.5
title: UHC-04. Phát hiện lỗi tiền và Ví, báo Admin và người dùng
status: To Do
assignee: []
created_date: '2026-12-14T07:09:37Z'
labels:
  - v3
  - UHC
  - be
  - fe
  - mobile
  - payments
milestone: m-0
dependencies:
  - TASK-88.1
  - TASK-87.1
  - TASK-87.2
documentation:
  - docs/note/plans/31_V3_UNHAPPY_CASE_PLAN.md
parent_task_id: TASK-88
priority: high
type: feature
ordinal: 515000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Ngoài F1–F3 (TASK-87), module thanh toán còn thiếu: đối soát chạy theo lịch, ghi chuyển dư tiền, hết hạn đơn nạp Pending, thông báo cho người dùng (hiện module Payments không tạo thông báo nào), duyệt tay đơn nạp kẹt không cấp gì, mở khoá chương không bắt buộc gửi giá đã thấy, không kiểm số dư Ví so với tổng giao dịch, không xử lý huỷ/hoàn phía Google Play. Tình huống M2–M10, plan 31 §6.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Đối soát SePay chạy hằng ngày, lệch thì tạo tình huống cho Admin
- [ ] #2 Chuyển dư tiền được ghi thành ngoại lệ
- [ ] #3 Đơn nạp Pending quá hạn được xử lý theo quyết định UHC-Q3 và người dùng được báo
- [ ] #4 Người dùng nhận thông báo khi nạp được duyệt, có ngoại lệ, hết hạn
- [ ] #5 Duyệt tay đơn nạp kẹt cộng đúng Ví
- [ ] #6 Mở khoá ấn bản trả phí bắt buộc gửi giá đã thấy, trên cả web và mobile
- [ ] #7 Số dư Ví lệch tổng giao dịch được báo Admin, không tự sửa
- [ ] #8 Giao dịch Google Play bị huỷ phía Google được ghi thành ngoại lệ
- [ ] #9 Test module reader và các test thanh toán liên quan xanh
<!-- AC:END -->

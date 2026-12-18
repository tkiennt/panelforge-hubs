---
id: TASK-88.5
title: UHC-04. Phát hiện lỗi tiền và Ví, báo Admin và người dùng
status: In Progress
assignee: []
created_date: '2026-12-14T07:09:37Z'
updated_date: '2026-12-18T11:09:41Z'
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
- [x] #2 Chuyển dư tiền được ghi thành ngoại lệ
- [ ] #3 Đơn nạp Pending quá hạn được xử lý theo quyết định UHC-Q3 và người dùng được báo
- [ ] #4 Người dùng nhận thông báo khi nạp được duyệt, có ngoại lệ, hết hạn
- [x] #5 Duyệt tay đơn nạp kẹt cộng đúng Ví
- [x] #6 Mở khoá ấn bản trả phí bắt buộc gửi giá đã thấy, trên cả web và mobile
- [ ] #7 Số dư Ví lệch tổng giao dịch được báo Admin, không tự sửa
- [x] #8 Giao dịch Google Play bị huỷ phía Google được ghi thành ngoại lệ
- [ ] #9 Test module reader và các test thanh toán liên quan xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-18 merged BE trungkien 780de09c: M3 overpaid exception, M6 user notifications (top-up credited, exception, refund), M7 manual approval credits wallet via shared fulfilment, M8 ExpectedPriceVnd required for paid editions (web UnlockEditionModal and mobile unlock sheet already send it), M10 Google Play voided recorded. M4 expiry not done (Kiên: ask later), so AC#3 and the expiry part of AC#4 stay open. M2 daily schedule + M9 wallet drift running (Codex uhc-05-be).
<!-- SECTION:NOTES:END -->

---
id: TASK-68
title: >-
  [Thanh toán] SPY. Mua chương chuyển thẳng vào tài khoản Studio, tự mở khoá qua
  webhook SePay của Studio
status: Done
assignee: []
created_date: '2026-12-09T04:26:32Z'
updated_date: '2026-12-11T08:44:46Z'
labels:
  - be
  - fe
  - payments
  - sepay
dependencies: []
references:
  - TASK-67
  - TASK-64
  - https://developer.sepay.vn/en/sepay-webhooks
documentation:
  - docs/note/plans/10_PLATFORM_OPS_PLAN.md
  - docs/tracking/PRE_DEPLOY_CHECKLIST_2026-12-09.md
priority: high
type: feature
ordinal: 430000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên chốt 09/12: có 2 dòng tiền tách biệt. Tiền mua gói Studio vào tài khoản Admin (nạp Ví qua VietQR, webhook SePay của nền tảng, rồi mua gói bằng Ví). Tiền mua chương trả phí chuyển thẳng vào tài khoản ngân hàng Studio đã cấu hình (Q52), không còn trừ Ví, và tự mở khoá không cần Producer xác nhận. Trước đây chương mua bằng Ví (tiền về nền tảng), còn đơn QR vào tài khoản Studio chỉ được Producer duyệt tay vì SePay của nền tảng không thấy tài khoản Studio. Cách đã chọn (Cách 1): mỗi Studio dùng tài khoản SePay riêng, cấu hình webhook trỏ về PanelForge với khoá riêng của Studio.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Ấn bản trả phí không mở khoá được bằng Ví; ấn bản miễn phí vẫn mở khoá bình thường
- [ ] #2 Tạo đơn mua chương khi Studio chưa khai tài khoản ngân hàng bị từ chối với mã lỗi rõ ràng
- [ ] #3 Producer tạo được khoá webhook SePay riêng của Studio, khoá chỉ hiện một lần và BE không lưu bản rõ
- [ ] #4 Webhook Studio đúng khoá, đúng tài khoản, đủ tiền thì tự mở khoá chương; sai khoá 401, trùng giao dịch không cấp hai lần, thiếu tiền hoặc sai mã đơn giữ Pending
- [ ] #5 Webhook nền tảng không duyệt đơn chuyển vào tài khoản Studio và webhook Studio không duyệt đơn của Studio khác
- [ ] #6 Web: độc giả mua chương bằng QR tài khoản Studio và màn tự cập nhật khi đơn được duyệt
- [ ] #7 Test BE webhook và test FE màn sửa xanh; dotnet build, typecheck, i18n:check xanh
- [ ] #8 Spec, plan 10 và checklist deploy ghi lại quyết định
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Replaced by Q57 and Q58 (2026-12-10): platform bank account only, chapter unlock deducts Wallet only.

2026-12-11 (gom nhánh, chỉ đọc): worktree `panelforge-agent-sepay` còn BE `feature/sepay-be` với 12 file sửa CHƯA commit, gồm entity `StudioSePayWebhookKey`, lệnh `RotateStudioSePayWebhookKey` (2FA, khoá chỉ hiện một lần, chỉ lưu bản băm), route `POST /api/payments/sepay/studios/{workspaceId}/webhook` và mã lỗi `PAY_BY_TRANSFER`/`STUDIO_BANK_NOT_CONFIGURED`. Chưa có migration. Đây chính là Cách 1 của TASK-68 nhưng làm dở. Hướng này đã bị Q57/Q58 thay thế: trungkien `3eac3db3` đã gỡ tài khoản ngân hàng Studio. Không merge. Kiên quyết định bỏ hẳn hay giữ worktree. Nhánh không có commit nào ngoài trungkien.

2026-12-11 Kiên chốt bỏ phần SePay BE dở. Đã xoá worktree `panelforge-agent-sepay` và nhánh `feature/sepay-be`. Bản patch dự phòng nằm trong scratchpad của phiên gom nhánh (`sepay-be-wip.patch`), không commit.
<!-- SECTION:NOTES:END -->

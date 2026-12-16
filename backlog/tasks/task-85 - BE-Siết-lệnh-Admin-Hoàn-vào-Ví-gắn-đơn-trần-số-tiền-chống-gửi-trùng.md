---
id: TASK-85
title: '[BE] Siết lệnh Admin "Hoàn vào Ví": gắn đơn, trần số tiền, chống gửi trùng'
status: Done
assignee: []
created_date: '2026-12-11T07:19:51Z'
updated_date: '2026-12-16T07:13:18Z'
labels:
  - be
  - wallet
  - admin
  - security
  - after-deploy
dependencies: []
references:
  - TASK-80.1
  - TASK-67
priority: high
type: bug
ordinal: 497000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Làn Admin rà logic `AdminRefundWalletCommand` ngày 2026-12-11 và thấy 5 vấn đề:

1. Ở màn Chi tiết User, nút "Hoàn vào Ví" cho Admin cộng tiền tuỳ ý: không gắn với đơn nào và không có trần số tiền.
2. Mã đơn tham chiếu không được kiểm tra.
3. Khi hoàn từ một ngoại lệ, BE không kiểm tra ngoại lệ đó có thuộc đúng user và đúng số tiền không.
4. Không có idempotency nên bấm hai lần sẽ cộng hai lần.
5. Lỗi concurrency không được bắt, nên request có thể trả về 500.

Chỉ Admin gọi được lệnh này, nên rủi ro bị giới hạn ở người có quyền Admin. Tuy vậy, đây là luồng tiền và chưa có audit đối chiếu. Kiên cần quyết làm trước hay sau deploy.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Hoàn tiền phải gắn với một đơn hoặc ngoại lệ có thật, thuộc đúng user; số tiền không được vượt số tiền của đơn đó
- [x] #2 Gửi lặp cùng một yêu cầu (idempotency key) chỉ cộng tiền một lần
- [x] #3 Xung đột concurrency trả 409, không trả 500
- [x] #4 Có test cho 3 trường hợp trên
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-11: Kiên chốt sửa SAU deploy.

2026-12-16: Làm ở worktree `panelforge-agent-task-85`, nhánh BE `feature/task-85-be`, commit `0fca8f9f` (chưa merge, chưa push; chờ Orchestrator duyệt).
- Bắt buộc có `ReferenceOrderCode` hoặc `PaymentExceptionId`. Đơn phải tồn tại, không phải đơn Refund, đã Approved, đúng user; trần = số tiền đơn − tổng các lần Admin đã hoàn (`bank_bin = ADMIN_REFUND`, `bank_account_no = mã đơn`). Ngoại lệ phải Open, `UserId` trùng user (null thì cho phép: SePayMissingInSystem, Admin xác định chủ tiền), số tiền ≤ số của ngoại lệ; hoàn theo ngoại lệ ghi `bank_account_no = EXC:<id>` để không ăn vào trần của đơn trùng mã.
- Chống gửi lặp KHÔNG cần migration: mã hoàn = `REF` + SHA-256(user | khoá) dài 23 ký tự, nằm trên unique `ix_payment_transactions_order_code`. Khoá = `IdempotencyKey` (field tùy chọn mới trong body) hoặc, nếu bỏ trống, nội dung (ngoại lệ, mã đơn, số tiền, lý do). Gửi lại → trả Success với mã cũ, Ví không cộng thêm. Hệ quả: hai lần hoàn một phần cùng đơn, cùng số tiền, cùng lý do bị coi là một; đổi lý do hoặc gửi khoá khác để hoàn tiếp.
- Concurrency: handler bắt `DbUpdateConcurrencyException` (token updated_at của Ví) và unique violation → `CONFLICT` (409).
- Test: `test/PanelForge.UnitTests/Application/Payments/AdminRefundWalletTests.cs` (4 test). Lệnh: `dotnet test test/PanelForge.UnitTests --no-build --filter "FullyQualifiedName~AdminRefundWalletTests|FullyQualifiedName~AdminConsoleNewApisTests"` → 9/9 pass. `dotnet build PanelForge.slnx` xanh.
- Việc còn lại phía FE (không làm ở đây): màn Chi tiết User phải luôn gửi mã đơn hoặc ngoại lệ (giờ BE trả 400 nếu thiếu), nên sinh `idempotencyKey` mỗi lần mở form và gửi kèm.

2026-12-16 Orchestrator: merged into BE trungkien ba1a276d (0fca8f9f, da9da82f). Combined build green with TASK-84/86. Follow-up: AdminUserDetailView refund form sends no order code, so it now gets 400; Kien to decide add field or hide button.
<!-- SECTION:NOTES:END -->

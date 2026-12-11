---
id: TASK-85
title: '[BE] Siết lệnh Admin "Hoàn vào Ví": gắn đơn, trần số tiền, chống gửi trùng'
status: To Do
assignee: []
created_date: '2026-12-11T07:19:51Z'
updated_date: '2026-12-11T07:32:28Z'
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
- [ ] #1 Hoàn tiền phải gắn với một đơn hoặc ngoại lệ có thật, thuộc đúng user; số tiền không được vượt số tiền của đơn đó
- [ ] #2 Gửi lặp cùng một yêu cầu (idempotency key) chỉ cộng tiền một lần
- [ ] #3 Xung đột concurrency trả 409, không trả 500
- [ ] #4 Có test cho 3 trường hợp trên
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-11: Kiên chốt sửa SAU deploy.
<!-- SECTION:NOTES:END -->

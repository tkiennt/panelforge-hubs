---
id: TASK-87.3
title: F3. Hoàn tiền Ví không bị cộng hai lần khi bấm lặp
status: To Do
assignee: []
created_date: '2026-12-14T07:08:24Z'
updated_date: '2026-12-16T06:55:14Z'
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
ordinal: 506000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Lệnh Admin hoàn tiền vào Ví không có khoá chống lặp khi không gắn với một ngoại lệ tiền vào: bấm hai lần là hoàn hai lần. Lệnh cũng không đối chiếu đơn gốc và không báo người dùng. Tương ứng UHC-M5 ở plan 31.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Gửi lại cùng yêu cầu hoàn tiền chỉ cộng Ví một lần
- [ ] #2 Hoàn tiền theo mã đơn không tồn tại bị từ chối
- [ ] #3 Số tiền hoàn theo đơn không vượt số tiền của đơn đó
- [ ] #4 Người dùng nhận thông báo khi được hoàn
- [ ] #5 Có unit test cho trường hợp bấm lặp
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16 (từ TASK-85, nhánh BE `feature/task-85-be`, commit `0fca8f9f`, chưa merge): đạt AC #1 (gửi lặp chỉ cộng Ví một lần, mã hoàn suy từ khoá chống lặp trên unique order_code), #2 (mã đơn không tồn tại → 404), #3 (số tiền không vượt số còn hoàn được của đơn), #5 (unit test bấm lặp: `AdminRefundWalletTests.Refund_SentTwice_CreditsWalletOnce`). CHƯA làm AC #4 (thông báo người dùng khi được hoàn). Không tick AC ở đây vì code chưa merge vào trungkien.
<!-- SECTION:NOTES:END -->

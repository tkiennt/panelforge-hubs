---
id: TASK-76.4
title: '[Admin] ADM-04. [BE] Sổ giao dịch nền tảng đủ mọi loại, có tóm tắt theo kỳ'
status: Done
assignee: []
created_date: '2026-12-10T08:14:07Z'
updated_date: '2026-12-10T09:20:47Z'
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
ordinal: 453000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
API sổ giao dịch nền tảng của Admin chỉ trả hai loại gói, và tổng tiền nạp Ví ghi cứng 0, nên Admin không biết bao nhiêu tiền thật đã vào tài khoản nền tảng và dashboard không có ô tiền nạp Ví. Màn Giao dịch mới (plan 26 §7.7) và dashboard (§6) cần sổ đủ loại, tóm tắt kỳ và chuỗi theo ngày.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Admin lọc được giao dịch nền tảng theo loại (nạp Ví, mở khoá chương, gói mở Studio, gói mua thêm, hoàn tiền), trạng thái, kỳ, mã đơn hoặc email
- [ ] #2 Tóm tắt kỳ trả tổng nạp Ví, bán gói, mở khoá chương (chỉ giao dịch Approved) và chuỗi theo ngày
- [ ] #3 Người không phải Admin gọi nhận 403
- [ ] #4 Hợp đồng API ghi vào plan 26 §8 trước khi FE nối
- [ ] #5 Test handler có ca lọc loại, kỳ rỗng và tổng theo kỳ; dotnet build xanh
- [ ] #6 Có tổng theo tháng cho 12 tháng gần nhất: nạp Ví, bán gói, mở khoá chương (chỉ Approved); tháng hiện tại tính đến hôm nay, tháng không có giao dịch trả 0
- [ ] #7 Xuất được CSV sổ giao dịch theo cùng bộ lọc (loại, trạng thái, kỳ, tìm kiếm); chỉ Admin gọi được
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented all-types platform ledger, monthly 12m endpoint, and CSV export.
<!-- SECTION:NOTES:END -->

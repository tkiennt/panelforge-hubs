---
id: TASK-76.12
title: >-
  [Admin] ADM-12. [FE] Màn Gói Studio và gỡ mua lẻ tài nguyên ở Admin và
  Producer
status: Done
assignee: []
created_date: '2026-12-10T08:15:58Z'
updated_date: '2026-12-10T09:40:15Z'
labels:
  - admin
  - frontend
  - producer
dependencies:
  - TASK-76.2
  - TASK-76.7
documentation:
  - docs/note/plans/26_ADMIN_CONSOLE_PLAN.md
parent_task_id: TASK-76
priority: medium
type: enhancement
ordinal: 461000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên chốt 2026-12-10 chỉ bán gói mua thêm, bỏ bán lẻ theo đơn giá. Màn Gói của Admin còn thẻ đặt đơn giá tài nguyên, và màn Tài nguyên của Producer còn khối mua lẻ gọi API sẽ bị gỡ ở ADM-02. Gói mở Studio và gói mua thêm đang chung một danh sách, khó so sánh, và Admin không thấy gói nào bán được. Cấu trúc màn ở plan 26 §7.6.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Màn Gói có hai bảng: Gói mở Studio và Gói mua thêm, mỗi bảng có cột đã bán và hiện/ẩn; tạo/sửa trong modal, loại gói không đổi sau khi tạo
- [ ] #2 Có thanh ngang lượt mua theo gói trong 30 ngày theo plan 26 §4
- [ ] #3 Không còn thẻ đơn giá tài nguyên ở Admin và khối mua lẻ ở màn Tài nguyên của Producer; Producer được dẫn sang mua gói mua thêm
- [ ] #4 Không còn chỗ nào trong FE gọi API mua lẻ hoặc đơn giá tài nguyên
- [ ] #5 Chữ song ngữ; typecheck, i18n:check và test view xanh
<!-- AC:END -->

---
id: TASK-98.15
title: FIX-FE10. [FE] Bỏ hàng đợi ngoại tuyến không còn dùng
status: To Do
assignee: []
created_date: '2026-12-25T08:31:06Z'
labels:
  - v3
  - ERR
  - fe
milestone: m-0
dependencies: []
documentation:
  - docs/audit/err-2026-12/REPORT.md
parent_task_id: TASK-98
priority: low
type: chore
ordinal: 623000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
offlineQueue.service.ts không có nơi nào đưa việc vào hàng đợi; App chỉ gọi xoá hàng đợi. Nếu ai đó dùng lại, nó bỏ thao tác sau 3 lần lỗi máy chủ mà không báo.

Phát hiện N13.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Xác nhận lại không có nơi nào đưa việc vào hàng đợi
- [ ] #2 Service, lời gọi ở App và test riêng của nó đã xoá
- [ ] #3 Dữ liệu hàng đợi cũ trên trình duyệt được dọn khi đăng xuất hoặc ghi rõ lý do bỏ qua
- [ ] #4 typecheck đạt
<!-- AC:END -->

---
id: TASK-76.10
title: '[Admin] ADM-10. [FE] Màn Studio: danh sách và chi tiết, hạn mức chỉ đọc'
status: To Do
assignee: []
created_date: '2026-12-10T08:15:33Z'
updated_date: '2026-12-10T08:34:31Z'
labels:
  - admin
  - frontend
dependencies:
  - TASK-76.7
  - TASK-76.8
documentation:
  - docs/note/plans/26_ADMIN_CONSOLE_PLAN.md
parent_task_id: TASK-76
priority: medium
type: feature
ordinal: 459000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Danh sách Studio cần thấy ngay Studio nào sắp hết hạn mức. Theo Q8 (2026-12-10) hạn mức chỉ đến từ gói đã mua, Admin không sửa tay, nên chi tiết Studio chỉ hiện hạn mức, mức dùng và gói tạo ra mức đó. Chính sách phiên của Studio đang nằm ở tab riêng xa Studio đó. Cấu trúc ở plan 26 §7.3–§7.4.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Danh sách Studio lọc theo sức khoẻ và chủ, cột dung lượng và token tháng hiển thị bằng BulletBar (dùng so với hạn mức)
- [ ] #2 Chi tiết Studio hiện hạn mức chỉ đọc (token AI chữ, lượt AI/tháng, ký tự dịch, dung lượng), mỗi dòng có BulletBar và gói tạo ra mức đó; không có ô sửa hạn mức
- [ ] #3 Chi tiết có khối thành viên và vai, chính sách phiên của Studio, gói đã mua
- [ ] #4 Chữ song ngữ; typecheck, i18n:check và test view xanh
<!-- AC:END -->

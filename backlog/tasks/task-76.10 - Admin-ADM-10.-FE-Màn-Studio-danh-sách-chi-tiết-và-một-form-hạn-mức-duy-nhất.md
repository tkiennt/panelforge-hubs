---
id: TASK-76.10
title: >-
  [Admin] ADM-10. [FE] Màn Studio: danh sách, chi tiết và một form hạn mức duy
  nhất
status: To Do
assignee: []
created_date: '2026-12-10T08:15:33Z'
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
Hạn mức của một Studio đang sửa được ở ba chỗ (Cấu hình AI theo Studio, modal Tài nguyên, duyệt yêu cầu tăng hạn mức), dễ ghi đè nhau và Admin không biết chỗ nào đúng. Chính sách phiên của Studio nằm ở một tab riêng xa Studio đó. Danh sách Studio cần thấy ngay Studio nào sắp hết. Cấu trúc màn ở plan 26 §7.3–§7.5.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Danh sách Studio lọc theo sức khoẻ và chủ, cột dung lượng và token tháng hiển thị bằng BulletBar (dùng so với hạn mức)
- [ ] #2 Chi tiết Studio có một form hạn mức duy nhất (token AI chữ, lượt AI/tháng, ký tự dịch, dung lượng); màn Cấu hình AI không còn sửa hạn mức theo Studio
- [ ] #3 Chi tiết có khối thành viên và vai, chính sách phiên của Studio, lịch sử thay đổi hạn mức
- [ ] #4 Màn Yêu cầu tăng hạn mức có tab Chờ / Đã xử lý; duyệt mở sẵn giá trị hiện tại của Studio
- [ ] #5 Chữ song ngữ; typecheck, i18n:check và test view xanh
<!-- AC:END -->

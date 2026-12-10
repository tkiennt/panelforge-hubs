---
id: TASK-76.9
title: >-
  [Admin] ADM-09. [FE] Màn Người dùng: lọc, chi tiết, khoá và cấp quyền tạo
  Studio
status: To Do
assignee: []
created_date: '2026-12-10T08:15:20Z'
labels:
  - admin
  - frontend
dependencies:
  - TASK-76.6
  - TASK-76.7
  - TASK-76.8
documentation:
  - docs/note/plans/26_ADMIN_CONSOLE_PLAN.md
parent_task_id: TASK-76
priority: high
type: feature
ordinal: 458000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
BE đã có API khoá/mở khoá tài khoản và cấp/thu quyền tạo Studio (BR-22, Kiên chốt 2026-12-10 cho Admin cấp tay, không cộng tài nguyên) nhưng không màn nào gọi. Danh sách người dùng chưa lọc được theo trạng thái hay quyền tạo Studio. Admin xử lý ngoại lệ tiền cần thấy Ví của người dùng ngay ở chi tiết. Cấu trúc màn ở plan 26 §7.1, §7.2.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Danh sách lọc được theo email/tên, vai hệ thống, trạng thái (hoạt động, khoá, chưa xác minh), có quyền tạo Studio; bộ lọc giữ khi quay lại từ chi tiết
- [ ] #2 Chi tiết có hành động Khoá/Mở khoá và Cấp/Thu quyền tạo Studio; thu quyền phải gõ lại email; mỗi hành động có toast và hiện trạng thái mới
- [ ] #3 Chi tiết có khối Studio tham gia, Kho tài nguyên (StorageMeter), Ví (số dư, 10 giao dịch), audit gần nhất
- [ ] #4 Admin không tự khoá hay hạ vai chính mình được (nút ẩn hoặc lỗi rõ)
- [ ] #5 Chữ song ngữ; typecheck, i18n:check và test view xanh
<!-- AC:END -->

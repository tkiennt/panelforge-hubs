---
id: TASK-76.19
title: '[Admin] ADM-19. [BE+FE] Đối soát tiền nạp Ví với SePay mỗi ngày'
status: Done
assignee: []
created_date: '2026-12-10T08:43:34Z'
updated_date: '2026-12-10T09:40:30Z'
labels:
  - admin
  - backend
  - frontend
  - payments
dependencies:
  - TASK-76.5
  - TASK-76.7
documentation:
  - docs/note/plans/26_ADMIN_CONSOLE_PLAN.md
parent_task_id: TASK-76
priority: medium
type: feature
ordinal: 467000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Tiền nạp Ví chỉ vào hệ thống qua webhook SePay. Nếu một webhook không tới hoặc bị bỏ qua mà không lưu ngoại lệ, tiền thật đã vào tài khoản nhưng hệ thống không biết. Kiên chọn 2026-12-10 thêm đối soát mỗi ngày: so tổng nạp Ví trong hệ thống với tổng SePay báo về, ngày lệch thành việc chờ của Admin. Cấu trúc ở plan 26 §7.7, hợp đồng ở §8.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Job chạy mỗi ngày lấy danh sách giao dịch tiền vào từ SePay của ngày trước, so với giao dịch nạp Ví trong hệ thống theo mã giao dịch ngân hàng, lưu kết quả theo ngày
- [ ] #2 Admin xem được theo ngày: tổng hệ thống, tổng SePay, chênh lệch, giao dịch chỉ có ở một bên; giao dịch chỉ có ở SePay mở được luồng hoàn Ví của ADM-05
- [ ] #3 Ngày lệch tính vào tín hiệu System Health và hiện ở Việc chờ bạn trên dashboard
- [ ] #4 SePay lỗi hoặc khoá API sai thì ngày đó ghi trạng thái không đối soát được, không coi là khớp
- [ ] #5 Chạy lại job cho cùng ngày không tạo dòng trùng
- [ ] #6 Hợp đồng API ghi vào plan 26 §8; test so khớp/lệch/lỗi SePay, dotnet build, typecheck, i18n:check xanh
<!-- AC:END -->

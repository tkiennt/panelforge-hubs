---
id: TASK-76.6
title: >-
  [Admin] ADM-06. [BE] Tín hiệu vận hành mới, số tiền theo tuần và Ví trong chi
  tiết người dùng
status: To Do
assignee: []
created_date: '2026-12-10T08:14:35Z'
labels:
  - admin
  - backend
dependencies:
  - TASK-76.5
documentation:
  - docs/note/plans/26_ADMIN_CONSOLE_PLAN.md
  - docs/note/plans/24_AI_PROVIDER_CONFIG_PLAN.md
parent_task_id: TASK-76
priority: high
type: feature
ordinal: 455000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Dashboard mới (plan 26 §6) và màn Tình trạng hệ thống cần biết việc nào đang chờ Admin và việc tự động nào hỏng, nhưng System Health chưa có tín hiệu cho ngoại lệ tiền vào, báo lỗi giao dịch, chức năng AI chưa có tuyến, API AI lỗi xác thực, lượt dùng dự phòng 24 giờ (Q50.6 hiện chỉ có ở màn Tuyến). Sparkline 8 tuần cần tiền nạp Ví, bán gói và dung lượng theo tuần. Chi tiết người dùng cần số dư và giao dịch Ví để Admin xử lý ngoại lệ mà không phải sang màn khác.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 System Health trả tín hiệu: ngoại lệ tiền vào mở, báo lỗi giao dịch mở, số chức năng AI chưa có tuyến, API AI đang lỗi xác thực, lượt dùng dự phòng 24 giờ; mỗi tín hiệu có số, cờ cảnh báo và mốc cũ nhất
- [ ] #2 System stats theo tuần có thêm tiền nạp Ví, tiền bán gói và dung lượng lưu trữ cuối tuần
- [ ] #3 Chi tiết người dùng có số dư Ví và 10 giao dịch gần nhất
- [ ] #4 DB hỏng thì System Health vẫn trả kết quả phụ thuộc, không ném lỗi
- [ ] #5 Hợp đồng API ghi vào plan 26 §8; test query xanh
<!-- AC:END -->

---
id: TASK-76.6
title: '[Admin] ADM-06. [BE] Tín hiệu vận hành mới và Ví trong chi tiết người dùng'
status: Done
assignee: []
created_date: '2026-12-10T08:14:35Z'
updated_date: '2026-12-10T09:20:50Z'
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
Dashboard mới (plan 26 §6) và màn Tình trạng hệ thống cần biết việc nào đang chờ Admin và việc tự động nào hỏng, nhưng System Health chưa có tín hiệu cho ngoại lệ tiền vào, báo lỗi giao dịch, chức năng AI chưa có tuyến, API AI lỗi xác thực, lượt dùng dự phòng 24 giờ (Q50.6 hiện chỉ có ở màn Tuyến). Chi tiết người dùng cần số dư và giao dịch Ví để Admin xử lý ngoại lệ mà không phải sang màn khác.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 System Health trả tín hiệu: ngoại lệ tiền vào mở, báo lỗi giao dịch mở, số chức năng AI chưa có tuyến, API AI đang lỗi xác thực, lượt dùng dự phòng 24 giờ; mỗi tín hiệu có số, cờ cảnh báo và mốc cũ nhất
- [ ] #2 Chi tiết người dùng có số dư Ví và 10 giao dịch gần nhất
- [ ] #3 DB hỏng thì System Health vẫn trả kết quả phụ thuộc, không ném lỗi
- [ ] #4 Hợp đồng API ghi vào plan 26 §8; test query xanh
- [ ] #5 Chi tiết người dùng trả kho của chủ: tổng từ gói và phần chia cho từng Studio (đã chia, đã dùng) theo dung lượng, token AI, ký tự dịch; tổng các phần chia cộng phần chưa chia bằng tổng kho
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Added new operational signals to GetSystemHealthQuery and Wallet + ResourcePool breakdown to GetAdminUserDetailQuery.
<!-- SECTION:NOTES:END -->

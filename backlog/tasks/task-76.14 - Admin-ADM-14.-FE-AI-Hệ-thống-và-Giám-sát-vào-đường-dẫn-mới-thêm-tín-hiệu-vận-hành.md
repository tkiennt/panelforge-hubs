---
id: TASK-76.14
title: >-
  [Admin] ADM-14. [FE] AI, Hệ thống và Giám sát vào đường dẫn mới, thêm tín hiệu
  vận hành
status: To Do
assignee: []
created_date: '2026-12-10T08:16:40Z'
labels:
  - admin
  - frontend
dependencies:
  - TASK-76.6
  - TASK-76.7
documentation:
  - docs/note/plans/26_ADMIN_CONSOLE_PLAN.md
  - docs/note/plans/24_AI_PROVIDER_CONFIG_PLAN.md
parent_task_id: TASK-76
priority: medium
type: enhancement
ordinal: 463000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Các màn AI (API, Tuyến, Báo cáo), Email, Lưu trữ R2, Tình trạng hệ thống, Nhật ký email và Audit vẫn dùng được nhưng nằm trong tab cũ. Cần chuyển vào đường dẫn mới, gom thành ba nhóm AI, Hệ thống, Giám sát (plan 26 §7.10–§7.12). Màn Báo cáo AI đang vẽ token, ảnh, ký tự dịch chung một trục, sai luật Hallmark. Tình trạng hệ thống cần hiện các tín hiệu mới từ ADM-06. Thành phần OperationsInsights còn ghi cứng chuỗi vi/en.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mọi màn AI, Hệ thống, Giám sát mở được ở đường dẫn của plan 26 §7 và giữ chức năng hiện có
- [ ] #2 Báo cáo AI vẽ token chữ, số ảnh, ký tự dịch thành ba biểu đồ nhỏ riêng trục, kèm ô chi phí USD
- [ ] #3 Màn Tuyến có băng cảnh báo khi một chức năng AI chưa có tuyến
- [ ] #4 Tình trạng hệ thống hiện các tín hiệu mới, không còn tín hiệu gói chờ đối soát
- [ ] #5 Chính sách mặc định gom hạn mức mặc định, giới hạn upload và phiên mặc định; xoá file mồ côi R2 phải gõ chữ xác nhận
- [ ] #6 Không còn chuỗi ghi cứng trong OperationsInsights; typecheck, i18n:check và test view xanh
<!-- AC:END -->

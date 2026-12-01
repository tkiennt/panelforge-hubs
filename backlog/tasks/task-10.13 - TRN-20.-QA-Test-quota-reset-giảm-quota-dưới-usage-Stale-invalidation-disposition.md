---
id: TASK-10.13
title: >-
  TRN-20. [QA] Test quota reset, giảm quota dưới usage, Stale invalidation,
  disposition
status: To Do
assignee: []
created_date: '2026-11-30T06:51:06Z'
labels:
  - translation
  - qa
dependencies:
  - TASK-10.3
  - TASK-10.5
  - TASK-10.6
parent_task_id: TASK-10
priority: medium
type: task
ordinal: 70000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Theo TASK-10.1 (2, 3, 5, 6). Test BE theo module (run_module_tests.ps1, không chạy full):
- Reset quota 00:00 ngày 01 giờ VN (biên 23:59 cuối tháng UTC+7 vs UTC).
- Giảm limit dưới usage → Exhausted, Remaining 0, chặn request mới; tăng lại → dùng tiếp; request đang chạy settle đúng.
- Quota mặc định chỉ áp Workspace mới.
- Gemini chỉ trừ token, Azure/Libre chỉ trừ ký tự; không trừ cả hai.
- Source đổi → bóng dịch Stale, trang Approved mất Approved, chặn Submit/Approve.
- Disposition: Pending chặn nộp; KeepOriginal/NotApplicable thiếu lý do bị từ chối; Translated thiếu chữ bị từ chối.
- Hard overflow chặn, near-limit chỉ cảnh báo.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Có test cho từng trường hợp trên và đều xanh
- [ ] #2 Chạy bằng run_module_tests.ps1 theo module liên quan
<!-- AC:END -->

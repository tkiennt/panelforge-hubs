---
id: TASK-10.13
title: >-
  TRN-20. [QA] Test quota reset, giảm quota dưới usage, Stale invalidation,
  disposition
status: To Do
assignee: []
created_date: '2026-11-30T06:51:06Z'
updated_date: '2026-12-01T05:52:56Z'
labels:
  - translation
  - qa
dependencies:
  - TASK-10.3
  - TASK-10.5
  - TASK-10.6
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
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

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
IMP-5.2/5.4/9.1. Thay kỳ vọng stale 30/11 bằng baseline 01/12: nguồn đổi chỉ cảnh báo; sửa lớp dịch đã duyệt làm hạ duyệt. Đổi kỳ vọng chỉ sau TASK-16.1; ca tính phí/lỗi theo TASK-16.2.
<!-- SECTION:NOTES:END -->

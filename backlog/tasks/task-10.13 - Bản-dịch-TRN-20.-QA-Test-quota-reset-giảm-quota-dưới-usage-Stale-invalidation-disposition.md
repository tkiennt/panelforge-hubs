---
id: TASK-10.13
title: >-
  [Bản dịch] TRN-20. [QA] Test quota reset, giảm quota dưới usage, Stale
  invalidation, disposition
status: Done
assignee: []
created_date: '2026-11-30T06:51:06Z'
updated_date: '2026-12-05T08:54:46Z'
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
ordinal: 254000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiểm thử theo module translation. Kiểm tra reset quota ở 00:00 ngày 01 giờ Việt Nam, hạn mức mới chưa được cấp, giảm/tăng quota, quyết toán lượt đang chạy và tính đúng một loại quota (Azure ký tự, Gemini/OpenAI token). Kiểm tra nguồn thay đổi vẫn cho nộp bản dịch theo BC-01, còn sửa lớp dịch sau khi duyệt buộc duyệt lại. Kiểm tra disposition tương thích dữ liệu cũ, yêu cầu lý do khi giữ nguyên/bỏ qua, chặn nộp khi còn Pending hoặc tràn chữ cứng, cho nộp khi chữ vừa bóng dù có cảnh báo bố cục.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Có test cho từng trường hợp trên và đều xanh
- [x] #2 Chạy bằng run_module_tests.ps1 theo module liên quan
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Thêm module translation cho trình chạy test hiện có; phủ reset theo giờ VN, giảm/tăng quota và quyết toán giữ chỗ, một meter theo provider. Dùng nghiệp vụ hiện hành: nguồn đổi chỉ cảnh báo, sửa lớp dịch mới hạ duyệt. Không còn LibreTranslate.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
IMP-5.2/5.4/9.1. Thay kỳ vọng stale 30/11 bằng baseline 01/12: nguồn đổi chỉ cảnh báo; sửa lớp dịch đã duyệt làm hạ duyệt. Đổi kỳ vọng chỉ sau TASK-16.1; ca tính phí/lỗi theo TASK-16.2.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
195 backend tests theo run_module_tests.ps1 -Module translation -Target backend -IncludeRelated:$true -NoRestore, gồm kiểm thử quota trên PostgreSQL thật. Tăng hạn mức cho phép nhận lại request; hạ hạn mức sau khi giữ chỗ không làm mất lượt đã hoàn thành.
<!-- SECTION:FINAL_SUMMARY:END -->

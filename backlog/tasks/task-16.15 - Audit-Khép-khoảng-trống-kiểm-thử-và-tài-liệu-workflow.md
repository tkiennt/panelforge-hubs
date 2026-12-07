---
id: TASK-16.15
title: '[Audit] Khép khoảng trống kiểm thử và tài liệu workflow'
status: Done
assignee:
  - codex
created_date: '2026-12-01T05:51:33Z'
updated_date: '2026-12-07T04:31:43Z'
labels:
  - workflow-audit
dependencies: []
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
parent_task_id: TASK-16
priority: medium
type: task
ordinal: 106000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
IMP-3.1/9.1/9.2; 9.3 tùy chọn theo môi trường. TASK-10.11/10.13 sở hữu QA dịch; TASK-2.4 sở hữu kiểm tra đầu-cuối bàn giao chương. Ưu tiên SEC/HP, rồi các ca thiếu khác.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Phân loại nguyên nhân test thông báo nhóm; có kiểm thử theo module cho phần thiếu; cập nhật Codebase Map, glossary và nhật ký BR-34 sau khi các quyết định được chốt.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Đối chiếu nguyên nhân AR-06 với lịch sử test. Kiểm lại nhóm SEC, HP, TR theo module và bổ sung hồi quy nếu thiếu. Cập nhật ma trận, Codebase Map, glossary và phần triển khai BR-34.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 kiểm code: IMP-3.1 xong (a263c0d3 sửa test thông báo nhóm). IMP-9.1 chưa làm: TEST_COVERAGE_MATRIX còn thiếu TR-02/05/08/09/11/12, HP-03..06, SEC-02..05. IMP-9.2 làm một phần: nhật ký quyết định 02/12 và 03/12 đã vào Master Spec (hub c23ce7c); Codebase Map còn `ProjectDetailView.tsx` cũ, glossary chưa có bảng tên trạng thái. IMP-8.9 (thuộc 16.6/16.7) còn: `NewPageCardModal`, `chapterEditionService.publishEdition`, route ReviewView và route cài đặt ngân hàng trùng.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
AR-06 là assertion còn dùng văn bản thông báo cũ, đã được sửa ở BE b81e9c07. Đã chạy kiểm thử theo module SEC, HP, TR và PP, bổ sung hồi quy HP-06 cho ấn bản dịch chưa bàn giao. Cập nhật ma trận kiểm thử, Codebase Map, glossary theo Q44 và nhật ký BR-34. Backend Release đạt 269 ca. Kiểm tra E2E bàn giao vẫn theo TASK-2.4 và tích hợp Postgres IMP-9.3 tùy chọn.
<!-- SECTION:FINAL_SUMMARY:END -->

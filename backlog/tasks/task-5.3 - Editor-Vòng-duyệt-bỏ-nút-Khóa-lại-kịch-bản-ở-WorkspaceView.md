---
id: TASK-5.3
title: '[Editor] Vòng duyệt: bỏ nút "Khóa lại kịch bản" ở WorkspaceView'
status: Done
assignee: []
created_date: '2026-11-29T06:47:47Z'
updated_date: '2026-12-05T08:52:00Z'
labels:
  - review
  - producer
  - fe
dependencies: []
references:
  - handoff/review-loop-followup-prompt.md
parent_task_id: TASK-5
priority: low
ordinal: 289000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kịch bản đã khoá không mở lại (BR-36, Q32) nên canRefreezeScript và nút "Khóa lại kịch bản" (chuỗi cứng) là code thừa.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 canRefreezeScript và nút đã xoá, nhánh nút còn lại giữ nguyên
- [ ] #2 typecheck, lint, i18n:check xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
01/12 phân loại: GIAO AGY (việc đơn giản), Claude nghiệm thu.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
01/12 kiểm trên trungkien: canRefreezeScript và nút "Khóa lại kịch bản" không còn trong src. Đã xong từ trước.
<!-- SECTION:FINAL_SUMMARY:END -->

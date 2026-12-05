---
id: TASK-4.4
title: '[Editor] Sửa 2 test hỏng BibleReviewView và AssignmentWorkCard'
status: Done
assignee: []
created_date: '2026-11-29T06:47:43Z'
updated_date: '2026-12-05T08:51:38Z'
labels:
  - editor
  - fe
  - test
dependencies: []
references:
  - handoff/editor-phases-fix-prompt.md
parent_task_id: TASK-4
priority: medium
ordinal: 291000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Hỏng từ commit review-loop 6ab1183: confirmRevision giờ nhận phiên bản concept (BR-06); đóng phiếu Rejected chỉ cho Editor tạo phiếu hoặc Producer (BR-39.3). Chỉ sửa test, không đổi component.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 BibleReviewView.test xanh với tham số confirmRevision mới
- [ ] #2 AssignmentWorkCard test "Editor chấp nhận phản đối" xanh theo BR-39.3
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
01/12 phân loại: GIAO AGY; nếu test hỏng do lỗi code (không phải test cũ) thì chuyển Claude.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
01/12 Claude chạy trên trungkien: BibleReviewView.test.tsx và AssignmentWorkCard.test.tsx 39/39 xanh. Đã được sửa từ trước.
<!-- SECTION:FINAL_SUMMARY:END -->

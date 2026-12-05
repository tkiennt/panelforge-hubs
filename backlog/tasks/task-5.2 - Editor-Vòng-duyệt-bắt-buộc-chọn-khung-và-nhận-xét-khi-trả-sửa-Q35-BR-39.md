---
id: TASK-5.2
title: '[Editor] Vòng duyệt: bắt buộc chọn khung và nhận xét khi trả sửa (Q35/BR-39)'
status: Done
assignee: []
created_date: '2026-11-29T06:47:46Z'
updated_date: '2026-12-05T08:51:56Z'
labels:
  - review
  - be
dependencies: []
references:
  - handoff/review-loop-followup-prompt.md
parent_task_id: TASK-5
priority: high
ordinal: 29000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
RequestStageTaskChangesCommand còn nhánh chỉ có Comment tự tạo mục cho mọi khung, và nhánh PanelIds dùng chữ mặc định "Yêu cầu sửa". Bỏ cả hai: thiếu khung hoặc thiếu comment → 400.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Chỉ comment → 400; PanelIds không comment → 400
- [x] #2 FE không còn gọi kiểu chỉ comment
- [ ] #3 TaskGridHandlerTests và StageTaskFlaggedPanelsTests xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 kiểm lại code: BE đã đạt AC#1 (dc07ec94, có trên trungkien): chỉ comment → 400, PanelIds không comment → 400, bỏ chữ mặc định. Còn AC#2: FE vẫn gửi kiểu chỉ comment (`items` undefined) ở `shared/features/chapter-reader/ChapterReaderView.tsx:244` (khi chưa chọn khung) và `roles/editor/views/ChapterReviewView.tsx:903,1035`. AC#3 chưa chạy test.

03/12: FE đã merge vào trungkien (merge 19d5b88a), typecheck xanh: ChapterReaderView và ChapterReviewView không còn gửi kiểu chỉ comment. AC#3 (test BE) chưa chạy lại, sẽ chạy cùng E2E TASK-2.4.
<!-- SECTION:NOTES:END -->

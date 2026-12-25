---
id: TASK-90.16
title: 'RDS-16. Màn Editor: hàng duyệt, duyệt chương, duyệt trang'
status: To Do
assignee: []
created_date: '2026-12-14T07:14:15Z'
updated_date: '2026-12-25T07:44:21Z'
labels:
  - v3
  - RDS
  - fe
  - editor
  - hold
milestone: m-0
dependencies:
  - TASK-90.10
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: medium
type: feature
ordinal: 540000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Editor có các màn duyệt lớn (ChapterReviewView 3.378 dòng, ChapterReviewTab 1.843, PageReviewPanel). Rà theo DESIGN_RULES, đồng thời dọn chữ ghi cứng sang i18n. PLR-3 (TASK-97.3) đang gộp ChapterReviewView vào ChapterReviewTab, nên làm sau task đó.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Các màn trong nhóm theo DESIGN_RULES, sáng và tối
- [ ] #2 Màu trạng thái duyệt lấy từ token status-*
- [ ] #3 Không còn chữ tiếng Việt ghi cứng trong các file của nhóm
- [ ] #4 File trên 1.000 dòng được tách thành component nhỏ
- [ ] #5 Hành vi và data-testid không đổi; test của nhóm xanh
- [ ] #6 Kiên duyệt bằng ảnh chụp
<!-- AC:END -->

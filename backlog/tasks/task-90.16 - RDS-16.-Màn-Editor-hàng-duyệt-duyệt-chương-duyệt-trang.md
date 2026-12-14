---
id: TASK-90.16
title: 'RDS-16. Màn Editor: hàng duyệt, duyệt chương, duyệt trang'
status: To Do
assignee: []
created_date: '2026-12-14T07:14:15Z'
updated_date: '2026-12-14T07:35:37Z'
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
Editor có các màn duyệt lớn và dùng nhiều màu trạng thái thô nhất (ChapterReviewView 3290 dòng, 104 lần palette thô; ChapterReviewTab 1835; PageReviewPanel 1546, 98 dòng chữ ghi cứng). Làm lại theo Figma, đồng thời dọn chữ ghi cứng sang i18n.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Các màn trong nhóm khớp thiết kế Figma, sáng và tối
- [ ] #2 Màu trạng thái duyệt lấy từ token status-*
- [ ] #3 Không còn chữ tiếng Việt ghi cứng trong các file của nhóm
- [ ] #4 File trên 1.000 dòng được tách thành component nhỏ
- [ ] #5 Hành vi và data-testid không đổi; test của nhóm xanh
- [ ] #6 Kiên duyệt bằng ảnh chụp
<!-- AC:END -->

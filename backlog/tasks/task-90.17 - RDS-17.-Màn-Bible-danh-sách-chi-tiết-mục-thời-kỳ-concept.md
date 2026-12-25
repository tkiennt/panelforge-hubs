---
id: TASK-90.17
title: 'RDS-17. Màn Bible: danh sách, chi tiết mục, thời kỳ, concept'
status: To Do
assignee: []
created_date: '2026-12-14T07:14:17Z'
updated_date: '2026-12-25T07:44:27Z'
labels:
  - v3
  - RDS
  - fe
  - bible
  - hold
milestone: m-0
dependencies:
  - TASK-90.10
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: medium
type: feature
ordinal: 541000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Bible có hai file rất lớn (BibleEntityDetailModal 3.420 dòng, SeriesBibleView 2.709) và nhiều chữ ghi cứng. Rà theo DESIGN_RULES, dọn chữ sang i18n, tách file.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Các màn trong nhóm theo DESIGN_RULES, sáng và tối
- [ ] #2 Không còn chữ tiếng Việt ghi cứng trong các file của nhóm
- [ ] #3 File trên 1.000 dòng được tách thành component nhỏ
- [ ] #4 Hành vi và data-testid không đổi; test Bible xanh
- [ ] #5 Kiên duyệt bằng ảnh chụp
<!-- AC:END -->

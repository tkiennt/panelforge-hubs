---
id: TASK-90.13
title: 'RDS-13. Màn Writer: soạn kịch bản'
status: To Do
assignee: []
created_date: '2026-12-14T07:14:11Z'
updated_date: '2026-12-14T07:35:31Z'
labels:
  - v3
  - RDS
  - fe
  - writer
  - hold
milestone: m-0
dependencies:
  - TASK-90.10
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
  - docs/note/plans/32_V3_STORYLINE_PLAN.md
parent_task_id: TASK-90
priority: medium
type: feature
ordinal: 537000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Màn soạn kịch bản là file lớn thứ hai của FE (ScriptEditorView 3626 dòng, ScreenplayFlowEditor 1412, 35 mã hex). Plan 32 sẽ thêm cột bối cảnh cốt truyện vào màn này, nên làm lại cùng đợt để không dựng hai lần.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Màn khớp thiết kế Figma, sáng và tối
- [ ] #2 Không còn màu thô, giá trị tuỳ ý hay phần tử thô trong các file của nhóm
- [ ] #3 File trên 1.000 dòng được tách thành component nhỏ
- [ ] #4 Gõ tiếng Việt bằng bộ gõ (IME) vẫn đúng
- [ ] #5 Hành vi và data-testid không đổi; test của nhóm xanh
- [ ] #6 Kiên duyệt bằng ảnh chụp
<!-- AC:END -->

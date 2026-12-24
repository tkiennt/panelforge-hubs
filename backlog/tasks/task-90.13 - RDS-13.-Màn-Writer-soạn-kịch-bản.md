---
id: TASK-90.13
title: 'RDS-13. Màn Writer: soạn kịch bản'
status: To Do
assignee: []
created_date: '2026-12-14T07:14:11Z'
updated_date: '2026-12-16T07:59:55Z'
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
  - docs/note/plans/34_V3_MIGRATION_PLAN.md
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

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16: trước khi đổi hình, màn này nhận thêm việc luồng V3 trên bộ v2: plan 33 RDS-V20, V21, V23, V43 và plan 34 MIG-11 (chế độ Theo khung, cột Liên kết khung; Sửa khung chuyển sang trình soạn văn bản, MIG-Q3). AC #5 "hành vi không đổi" tính từ sau các việc đó.
<!-- SECTION:NOTES:END -->

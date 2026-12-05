---
id: TASK-4.1
title: '[Editor] Bỏ bảng "Việc đang làm" trùng ở màn tổng quan'
status: Done
assignee: []
created_date: '2026-11-29T06:47:41Z'
updated_date: '2026-12-05T08:51:25Z'
labels:
  - editor
  - producer
  - fe
dependencies: []
references:
  - handoff/editor-phases-fix-prompt.md
parent_task_id: TASK-4
priority: medium
ordinal: 293000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
PhaseWorkBoard nhúng trong EditorSeriesDashboardView và SeriesDashboardView trùng với màn SeriesWorkBoardView. Bỏ PhaseWorkBoard, thay bằng link nhỏ tới buildSeriesWorkBoardUrl; xoá PhaseWorkBoard.tsx, phaseOf.ts và key i18n thừa.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Hai màn tổng quan không còn PhaseWorkBoard, có link Việc đang làm trong actions
- [ ] #2 PhaseWorkBoard.tsx/phaseOf.ts đã xoá nếu không còn ai dùng
- [ ] #3 typecheck, i18n:check, vitest editor/producer/work-board xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
01/12 phân loại: GIAO AGY (việc đơn giản), Claude nghiệm thu.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
01/12 kiểm trên trungkien: PhaseWorkBoard không còn trong src (đã bỏ khi làm lại màn Editor/Producer, TASK-7/8). Không cần làm thêm.
<!-- SECTION:FINAL_SUMMARY:END -->

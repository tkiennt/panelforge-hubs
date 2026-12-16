---
id: TASK-87.7
title: F7. Gỡ thư viện Konva không còn dùng khỏi FE
status: Done
assignee: []
created_date: '2026-12-14T07:08:29Z'
updated_date: '2026-12-16T08:43:52Z'
labels:
  - v3
  - v3-fix
  - fe
milestone: m-1
dependencies: []
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-87
priority: low
type: chore
ordinal: 510000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
package.json còn khai báo konva và react-konva, vite.config còn tách chunk vendor-konva, nhưng không file nào import. Canvas thực tế là DOM, SVG và HTML canvas. Gỡ để giảm cài đặt và tránh hiểu nhầm. Tương ứng RDS-00 ở plan 33.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Không còn konva, react-konva trong package.json và lockfile
- [x] #2 vite.config không còn chunk vendor-konva
- [x] #3 typecheck và build FE xanh
- [x] #4 UI_CURRENT_SCREENS_REPORT không còn ghi canvas dùng Konva
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16 đối chiếu với trungkien 8ccb0db7 (RDS-S6 AC#5): không còn konva trong package.json, package-lock.json, vite.config.ts; tsc sạch; UI_CURRENT_SCREENS_REPORT.md không còn nhắc Konva.
<!-- SECTION:NOTES:END -->

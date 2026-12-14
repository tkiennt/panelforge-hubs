---
id: TASK-87.7
title: F7. Gỡ thư viện Konva không còn dùng khỏi FE
status: To Do
assignee: []
created_date: '2026-12-14T07:08:29Z'
updated_date: '2026-12-14T07:34:55Z'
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
- [ ] #1 Không còn konva, react-konva trong package.json và lockfile
- [ ] #2 vite.config không còn chunk vendor-konva
- [ ] #3 typecheck và build FE xanh
- [ ] #4 UI_CURRENT_SCREENS_REPORT không còn ghi canvas dùng Konva
<!-- AC:END -->

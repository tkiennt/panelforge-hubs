---
id: TASK-26.1
title: SUI-01. Xoá component dùng chung không còn nơi dùng
status: To Do
assignee: []
created_date: '2026-12-03T04:09:43Z'
labels:
  - frontend
  - SUI
dependencies: []
documentation:
  - docs/note/plans/13_SHARED_UI_CONSOLIDATION_PLAN.md
parent_task_id: TASK-26
priority: high
type: chore
ordinal: 147000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Bộ `src/shared/components/ui/` (Button, Badge, Card, Input, Permission*, AtmosphericOrbBackground) không còn file nào import nhưng có Button `primary` khác nghĩa với bộ chuẩn, dễ bị import nhầm. Thêm nhiều primitive 0 nơi render (Metric, StatKpiCard, ProgressRing, WaitChip, motion/border-trail, text-effect, transition-panel) và import thừa (OfflineStatusBanner ở ScriptEditorView, EmptyFolderState ở SeriesBibleView). Danh sách đầy đủ ở plan 13 §1.2. 9 component Lucian chết chờ Lead quyết giữ/xoá (plan 13 §4).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 `src/shared/components/ui/` không còn tồn tại
- [ ] #2 Các component 0 nơi dùng liệt kê ở plan 13 §1.2 đã xoá cùng test và export barrel, trừ phần Lead quyết giữ
- [ ] #3 Không còn import không dùng tới component đã xoá
- [ ] #4 `npm run typecheck` xanh
<!-- AC:END -->

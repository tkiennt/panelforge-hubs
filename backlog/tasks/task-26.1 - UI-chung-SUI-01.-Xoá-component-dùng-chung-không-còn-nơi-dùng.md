---
id: TASK-26.1
title: '[UI chung] SUI-01. Xoá component dùng chung không còn nơi dùng'
status: Done
assignee: []
created_date: '2026-12-03T04:09:43Z'
updated_date: '2026-12-05T09:02:54Z'
labels:
  - frontend
  - SUI
dependencies: []
documentation:
  - docs/note/plans/13_SHARED_UI_CONSOLIDATION_PLAN.md
parent_task_id: TASK-26
priority: high
type: chore
ordinal: 185000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Bộ `src/shared/components/ui/` (Button, Badge, Card, Input, Permission*, AtmosphericOrbBackground) không còn file nào import nhưng có Button `primary` khác nghĩa với bộ chuẩn, dễ bị import nhầm. Thêm nhiều primitive 0 nơi render (Metric, StatKpiCard, ProgressRing, WaitChip, motion/border-trail, text-effect, transition-panel, IdentityBanner) và import thừa (OfflineStatusBanner ở ScriptEditorView, EmptyFolderState ở SeriesBibleView). Lead chốt 2026-12-03 (plan 13 §4): QĐ-1 xoá 9 component Lucian không dùng (CanvasMinimap, CollapsibleNavRail, GutterSpacingRuler, LayerStackingOrder, LucianConfirmModal, NotificationBellDropdown, PasswordStrengthMeter, TeamInviteAcceptance, UnsavedChangesBar); QĐ-4 xoá `dashboard/LineChart` (0 dùng). Danh sách đầy đủ ở plan 13 §1.2.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 `src/shared/components/ui/` không còn tồn tại
- [x] #2 Các component 0 nơi dùng liệt kê ở plan 13 §1.2 đã xoá cùng test và export barrel
- [x] #3 9 component Lucian không dùng đã xoá cùng test và export trong `lucian/index.ts`
- [x] #4 `dashboard/LineChart` đã xoá; `SeriesOverviewView` dùng `StatBarChart` hoặc giữ `BarChart` có ghi lý do (cần màu theo công đoạn)
- [x] #5 Không còn import không dùng tới component đã xoá
- [x] #6 `npm run typecheck` xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
FE `bec95b2e` (sandbox panelforge-agent-sui, nhánh feature/sui-fe, chưa merge vào trungkien). Lucian: xoá 7 cái ở commit này, LucianConfirmModal xoá ở SUI-05 `9ab700c5`; CollapsibleNavRail GIỮ vì đang dùng qua alias AppShellRail. `SeriesOverviewView` giữ `dashboard/BarChart` vì cần tone theo từng cột (tuần cuối brand) và vạch goal, StatBarChart không có.
<!-- SECTION:NOTES:END -->

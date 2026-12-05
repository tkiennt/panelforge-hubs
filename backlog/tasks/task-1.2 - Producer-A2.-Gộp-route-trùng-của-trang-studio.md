---
id: TASK-1.2
title: '[Producer] A2. Gộp route trùng của trang studio'
status: Done
assignee: []
created_date: '2026-11-29T06:47:22Z'
updated_date: '2026-12-05T08:49:26Z'
labels:
  - producer
  - fe
dependencies: []
references:
  - handoff/producer-artist-agy-prompt.md
parent_task_id: TASK-1
priority: low
ordinal: 311000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
routes.tsx: index, overview, series cùng render StudioOverviewView. Giữ index, overview/series thành Navigate về index; sửa điều hướng tới /overview trong AppShell.tsx và notificationBadge.ts.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 overview và series redirect về index, link cũ không vỡ
- [ ] #2 Không còn chỗ điều hướng tới /overview
- [ ] #3 isStudioHome vẫn đúng
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đạt (4c9fe37): overview/series redirect về index, sửa 2 link /overview.
<!-- SECTION:NOTES:END -->

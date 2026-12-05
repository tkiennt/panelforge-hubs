---
id: TASK-1.1
title: '[Producer] A1. Xoá menu Producer tĩnh toàn link chết'
status: Done
assignee: []
created_date: '2026-11-29T06:47:21Z'
updated_date: '2026-12-05T08:49:22Z'
labels:
  - producer
  - fe
dependencies: []
references:
  - handoff/producer-artist-agy-prompt.md
parent_task_id: TASK-1
priority: medium
ordinal: 312000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Khối PRODUCER cũ trong getRoleNavConfig (AppShell.tsx) trỏ tới /calendar, /specs, /sha... không có route; chỉ lộ ra khi vai trò không có trong bảng. Xoá khối, fallback thành [], xoá key i18n chỉ khối đó dùng.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Không còn khối PRODUCER trong getRoleNavConfig, fallback là []
- [ ] #2 AppShell.test: vai trò lạ (MEMBER) không thấy link /calendar hay /specs
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đạt (6bb47525): xoá menu Producer tĩnh, fallback [].
<!-- SECTION:NOTES:END -->

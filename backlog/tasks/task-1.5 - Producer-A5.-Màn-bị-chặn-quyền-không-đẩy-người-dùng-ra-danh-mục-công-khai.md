---
id: TASK-1.5
title: '[Producer] A5. Màn bị chặn quyền không đẩy người dùng ra danh mục công khai'
status: Done
assignee: []
created_date: '2026-11-29T06:47:24Z'
updated_date: '2026-12-05T08:49:43Z'
labels:
  - producer
  - fe
dependencies: []
references:
  - handoff/producer-artist-agy-prompt.md
parent_task_id: TASK-1
priority: low
ordinal: 309000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
WorkspaceView màn restricted gọi navigate(/catalog). Đổi về /workspaces/{workspaceId}, nhãn "Về danh sách series" qua i18n.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Nút ở màn restricted về danh sách series của studio
- [ ] #2 Nhãn dùng key i18n vi + en
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đạt (8390a2b).
<!-- SECTION:NOTES:END -->

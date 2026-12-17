---
id: TASK-94.1
title: COL-01. [BE] Workspace cá nhân (Kind=Personal) và lệnh Viết riêng
status: Done
assignee: []
created_date: '2026-12-17T07:22:46Z'
updated_date: '2026-12-17T07:49:29Z'
labels: []
milestone: m-0
dependencies: []
parent_task_id: TASK-94
priority: high
type: feature
ordinal: 583000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
StudioWorkspace.Kind (Studio, Personal). Lệnh Viết riêng tạo workspace Personal, không cần CanCreateStudio, mỗi người tối đa 1, chủ có vai Writer. Chủ workspace Personal được tạo Series. Gate 1, ê-kíp và tải ảnh bị chặn trong workspace Personal (COL-01).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Migration thêm Kind, dữ liệu cũ là Studio
- [x] #2 Viết riêng lần hai trả 409
- [x] #3 Chủ workspace Personal tạo được Series và được thêm làm Writer của Series
- [x] #4 Mời thành viên, Gate 1 và tải ảnh trong workspace Personal bị từ chối
- [x] #5 Test handler cho từng luật
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-17: worker started in panelforge-agent-p1-col-a (feature/p1-col-a-be) together with COL-03.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Merged into trungkien BE 84c6e93c (dc3e6893, migration AddPersonalWorkspaceAndSeriesCollaboration).
- Adds Kind=Personal. The owner is a Writer member, and the Studio owner's Producer shortcut now applies only to Studio-kind workspaces.
- One personal workspace per user: 409 plus a unique index.
- CreateSeries lets the personal owner in and adds them as Writer.
- Invites, Gate 1 and every image upload are blocked in a personal workspace.
- Arcs, threads, Bible, chapters and script save/restore already worked through the owner's Writer role.
- UpdateSeries and other Producer-only settings return 403 in a personal workspace.
<!-- SECTION:FINAL_SUMMARY:END -->

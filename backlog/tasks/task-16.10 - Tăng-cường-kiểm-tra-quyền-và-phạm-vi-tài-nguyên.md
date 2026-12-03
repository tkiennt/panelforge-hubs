---
id: TASK-16.10
title: Tăng cường kiểm tra quyền và phạm vi tài nguyên
status: To Do
assignee: []
created_date: '2026-12-01T05:51:21Z'
updated_date: '2026-12-03T08:38:32Z'
labels:
  - workflow-audit
dependencies: []
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
parent_task_id: TASK-16
priority: high
type: task
ordinal: 101000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
IMP-0.1/0.2/0.4/0.5 và phần SEC của 9.1. Triển khai theo từng luồng phòng thủ; quyền Publisher đợi BC-11, các kiểm tra phạm vi khác có thể làm trước. IMP-0.3 thuộc TASK-10.5.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Quyền theo vai và tài nguyên được xác thực ở server; thao tác sai phạm vi bị từ chối; có test kiểm tra policy và không phát sinh ghi dữ liệu.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 kiểm code, cả 4 mục chưa làm. IMP-0.1: `WorkspaceAuthorizationService.cs:186` vẫn cho Owner/Producer qua mọi danh sách vai. IMP-0.2: `AddBibleEntryRevisionCommand.cs:365-377` không kiểm series và Frozen của ChapterId. IMP-0.4: `RequireWorkspaceRoleAttribute.cs:175-188` cho mọi Publisher hệ thống, chưa kiểm phạm vi Studio (BC-11 đã chốt, hết chờ). IMP-0.5: `UploadArtworkCommand.cs:101-108` còn fallback lấy stage bất kỳ.
<!-- SECTION:NOTES:END -->

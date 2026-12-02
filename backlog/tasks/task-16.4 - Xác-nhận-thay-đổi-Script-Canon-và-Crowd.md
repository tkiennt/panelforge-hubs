---
id: TASK-16.4
title: Xác nhận thay đổi Script, Canon và Crowd
status: To Do
assignee: []
created_date: '2026-12-01T05:51:05Z'
updated_date: '2026-12-01T17:27:49Z'
labels:
  - workflow-audit
  - needs-business-confirmation
dependencies: []
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
parent_task_id: TASK-16
priority: medium
type: spike
ordinal: 95000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
BC-04, BC-05, BC-06. Giữ script Frozen và Crowd exemption hiện hành trong lúc chờ chốt.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Chốt script amendment sau Gate 1, yêu cầu lock cho nhóm text, và phạm vi/role quản lý Crowd.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Chốt 2026-12-02 · BC-04: không cho sửa kịch bản sau Gate 1; giữ Frozen, không mở luồng tu chỉnh. BC-05: Terminology, StyleRule và PlotFact chỉ cần được định nghĩa cho Gate 1; giữ các yêu cầu Canon Locked hiện hành cho nhóm khác. BC-06: Crowd gắn với mục/đối tượng, không phải thuộc tính của Era. Cùng đối tượng đã là Crowd thì vẫn là Crowd ở mọi Era. Quyền bật/tắt Crowd chưa được xác nhận riêng.
<!-- SECTION:NOTES:END -->

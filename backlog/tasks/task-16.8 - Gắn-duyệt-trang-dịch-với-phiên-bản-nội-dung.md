---
id: TASK-16.8
title: Gắn duyệt trang dịch với phiên bản nội dung
status: To Do
assignee: []
created_date: '2026-12-01T05:51:15Z'
labels:
  - workflow-audit
dependencies:
  - TASK-16.1
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
parent_task_id: TASK-16
priority: high
type: task
ordinal: 99000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
IMP-4.1/4.2; 4.3/4.4 tùy chọn sau khi kiểm kê consumer. TASK-10.6 sở hữu quy trình duyệt cuốn chiếu; task này chỉ sở hữu tính nhất quán phiên bản. Chờ BC-01 trước khi áp dụng chính sách stale mới.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Kiểm tra phiên bản nguồn/lớp dịch khi duyệt nội dung; phủ TR-05–07, HP-03; dữ liệu cũ vẫn đọc được.
<!-- AC:END -->

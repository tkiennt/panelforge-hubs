---
id: TASK-16.11
title: '[Audit] Củng cố readiness và phiên bản Start Production'
status: To Do
assignee: []
created_date: '2026-12-01T05:51:23Z'
updated_date: '2026-12-05T08:47:52Z'
labels:
  - workflow-audit
dependencies: []
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
parent_task_id: TASK-16
priority: medium
type: task
ordinal: 102000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
IMP-1.1/1.3/1.5; 1.2/1.4 tùy chọn. BC-04/05/06 chi phối thay đổi nghiệp vụ Script, Canon và Crowd. Phần UI Producer phối hợp task hợp nhất màn chương.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Chỉ bắt đầu với phiên bản script dự kiến; giải thích chặn Era/Crowd bằng dữ liệu server; phủ PP-04/06/07/08.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 kiểm code: IMP-1.1 chưa làm (`ChapterCastGate.cs:168-177,213` vẫn lùi về revision khoá mới nhất của mọi biến thể khi chưa gắn). IMP-1.3 chưa làm (`StartChapterProductionCommand.cs:30,91` vẫn cho `ExpectedSubmittedVersionId` null). IMP-1.5 làm dở: quyền Crowd tách sang TASK-39 (`BibleController.cs:516` cho Writer, Producer, Editor). Phần giải thích chặn biến thể phụ thuộc TASK-28.
<!-- SECTION:NOTES:END -->

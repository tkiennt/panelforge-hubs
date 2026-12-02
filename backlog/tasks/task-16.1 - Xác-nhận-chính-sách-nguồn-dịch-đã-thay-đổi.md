---
id: TASK-16.1
title: Xác nhận chính sách nguồn dịch đã thay đổi
status: To Do
assignee: []
created_date: '2026-12-01T05:50:54Z'
updated_date: '2026-12-01T17:27:41Z'
labels:
  - workflow-audit
  - needs-business-confirmation
dependencies: []
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
parent_task_id: TASK-16
priority: high
type: spike
ordinal: 92000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
BC-01. TASK-10.1 ngày 01/12: stale chỉ cảnh báo. Audit đề xuất chặn duyệt/bàn giao. Mốc mở edition theo Pencil vẫn là baseline đã chốt.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Ghi quyết định stale áp dụng cho nộp, duyệt và bàn giao vào nhật ký BR-34, rồi đồng bộ các task TRN.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Chốt 2026-12-02 · BC-01: Đổi bóng thoại Original thông thường chỉ cảnh báo, không chặn nộp/duyệt/bàn giao bản dịch. ReopenChapter đánh dấu ấn bản cần soát thì vẫn cho sửa/nộp, nhưng phải soát và duyệt lại trước bàn giao. Nếu sửa chính nội dung bản dịch, phiên bản mới phải được duyệt lại.
<!-- SECTION:NOTES:END -->

---
id: TASK-16.12
title: Bảo toàn phiên bản artwork và snapshot khi duyệt đồng thời
status: To Do
assignee: []
created_date: '2026-12-01T05:51:26Z'
updated_date: '2026-12-03T08:38:34Z'
labels:
  - workflow-audit
dependencies: []
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
  - docs/audit/workflow-2026-12/WORKFLOW_AUDIT.md
parent_task_id: TASK-16
priority: medium
type: task
ordinal: 103000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
IMP-2.2/2.3 và phần Postgres của 9.1. IMP-2.4/9.3 tùy chọn khi đủ điều kiện chuyển hết V2 và có DB thử nghiệm.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Phiên bản artwork không trùng; duyệt đồng thời có kết quả xác định; lỗi tạo snapshot hiển thị rõ; phủ AR-07, HP-07 và RV-09.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 kiểm code, chưa làm. IMP-2.2: `AssetConfigurations.cs:52-53` cố ý dùng `AreNullsDistinct()` (ghi chú nói để giữ artwork cấp trang cũ), chưa map 23505 → 409; cần chốt trước khi đổi. IMP-2.3: `ApproveChapterCommand` chưa khoá chương, `ChapterSnapshotBuilder.cs:69,98` còn catch rỗng, chưa có xmin cho ChapterEdition. Liên quan TASK-38 (giữ bản cũ khi nộp lại).
<!-- SECTION:NOTES:END -->

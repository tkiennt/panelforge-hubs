---
id: TASK-16.12
title: Bảo toàn phiên bản artwork và snapshot khi duyệt đồng thời
status: Done
assignee: []
created_date: '2026-12-01T05:51:26Z'
updated_date: '2026-12-06T05:54:58Z'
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
- [x] #1 Phiên bản artwork không trùng; duyệt đồng thời có kết quả xác định; lỗi tạo snapshot hiển thị rõ; phủ AR-07, HP-07 và RV-09.
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
03/12 kiểm code, chưa làm. IMP-2.2: `AssetConfigurations.cs:52-53` cố ý dùng `AreNullsDistinct()` (ghi chú nói để giữ artwork cấp trang cũ), chưa map 23505 → 409; cần chốt trước khi đổi. IMP-2.3: `ApproveChapterCommand` chưa khoá chương, `ChapterSnapshotBuilder.cs:69,98` còn catch rỗng, chưa có xmin cho ChapterEdition. Liên quan TASK-38 (giữ bản cũ khi nộp lại).

03/12: merged BE trungkien ae1cabf8 (Codex + Claude review). Migration `20261203131323_UniquePageArtworkVersion`: unique index riêng cho artwork cấp trang (panel_id NULL, NULLS NOT DISTINCT) chỉ áp cho bản tạo từ 2026-12-04, bản trùng cũ giữ nguyên. Upload vẫn trả 409 cho mọi xung đột lưu. ApproveChapter: ITransactionalCommand + LockChapterAsync, Chapter.Approve tăng VersionVector. ChapterSnapshotBuilder bỏ catch rỗng. 183 test liên quan pass. Chưa làm: xmin cho ChapterEdition (IMP-2.3, khu vực bản dịch); chưa chạy lại has-pending-model-changes sau merge (API đang khoá file build), chạy khi E2E.

2026-12-06: đối chiếu BE trungkien ae1cabf8: ApproveChapterCommand khoá chương (ITransactionalCommand + LockChapterAsync), xmin trên ChapterEdition, unique artwork cấp trang; test ChapterApprovalConcurrencyPostgresTests (AR-07) và ChapterEditionConcurrencyPostgresTests (HP-07). Đóng theo yêu cầu Long Thần.
<!-- SECTION:NOTES:END -->

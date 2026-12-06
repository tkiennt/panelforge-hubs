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

05/12: commit d9f3c1da trên `feature/task-16-12-be` (sandbox panelforge-agent-task-16-12, đã merge trungkien `522be5e4`). IMP-2.3 phần còn lại: `ChapterEdition.RowVersion` map `xmin` (IsConcurrencyToken), migration `20261205040823_ChapterEditionXminConcurrency` chỉ đụng chapter_editions. Xung đột → DbUpdateConcurrencyException → 409 qua `ConcurrencyConflictFilter` (không handler ấn bản nào nuốt lỗi; EditionMetadata/UnlockChapter đã trả Conflict). `has-pending-model-changes`: sạch. Test mới `Integration/ChapterEditionConcurrencyPostgresTests` (3 test: reject cũ thua approve, approve‖reject song song đúng 1 thắng, publish‖reopen song song đúng 1 thắng = HP-07) — build OK nhưng CHƯA CHẠY: máy không có PANELFORGE_TEST_POSTGRES, mật khẩu mặc định CI bị từ chối. 292 test InMemory nhóm Edition/Translation/Publisher/Monetization/HandOff/ApproveChapter/Snapshot pass.

Đối chiếu AC #1: HP-07 (publish đồng thời) có test Postgres mới, chờ chạy. AR-07: unique index đã có (ae1cabf8) nhưng test ArtworkUploadTests chạy InMemory, InMemory không thực thi unique index → chưa có bằng chứng Postgres. RV-09: ApproveChapter khoá chương nhưng ChapterPublishFlowTests là InMemory (bỏ qua FOR UPDATE) → chưa có test Postgres hai lần duyệt chương đồng thời. Mục 'Grid handlers re-read the chapter status after taking the lock' của IMP-2.3 chưa thấy bằng chứng. Chưa đề xuất đóng: cần (1) chạy 3 test Postgres mới trên DB có thông tin đăng nhập, (2) thêm test Postgres cho AR-07 và RV-09.

05/12 (lần 2): commit d10c277e trên `feature/task-16-12-be` (đã merge trungkien). (1) IMP-2.3 grid: `TaskGridRules.LockEditableChapterAsync` khoá chương rồi đọc lại trạng thái, trả 409 nếu chương không còn sửa được; 14 handler task-grid dùng nó (AssignStageTaskLots chỉ khi không DryRun). Test InMemory `GridCommands_RecheckChapterAfterLock_WhenApprovedWhileWaiting` (mock LockChapterAsync duyệt chương giữa chừng → Start trả Conflict). (2) `Integration/ChapterApprovalConcurrencyPostgresTests`: AR-07 (hai bản version 1 cấp trang lưu song song → 1 dòng, bản kia 23505 mà UploadArtworkCommand map 409) và RV-09 (ApproveChapter thứ hai chờ khoá, nhận Conflict; 1 snapshot, 1 ProducerApproved, VersionVector +1). 426 test InMemory TaskGrid/Chapters/Assets/Assignment pass.

CHỜ CHẠY với `PANELFORGE_TEST_POSTGRES`: 5 test Postgres của task (ChapterEditionConcurrencyPostgresTests ×3, ChapterApprovalConcurrencyPostgresTests ×2) chỉ mới build được. Lưu ý AR-07: index lọc `created_at >= 2026-12-04`, CreatedAt = giờ máy lúc lưu, nên máy chạy test cần đồng hồ từ ngày đó trở đi. Khi 5 test này pass thì AC #1 đủ (AR-07, HP-07, RV-09 đều có test Postgres) và có thể đóng task.

2026-12-06: đối chiếu BE trungkien ae1cabf8, 522be5e4, d10c277e: ApproveChapterCommand khoá chương (ITransactionalCommand + LockChapterAsync), xmin trên ChapterEdition, unique artwork cấp trang; test ChapterApprovalConcurrencyPostgresTests (AR-07, RV-09) và ChapterEditionConcurrencyPostgresTests (HP-07). Đóng theo yêu cầu Long Thần.
<!-- SECTION:NOTES:END -->

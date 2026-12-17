---
id: TASK-93.9
title: MIG-P0-6a. Góp ý kịch bản phía BE theo GY-1..7, tách controller kịch bản
status: Done
assignee:
  - '@claude-mig-p0'
created_date: '2026-12-16T08:08:25Z'
updated_date: '2026-12-16T17:39:59Z'
labels:
  - v3
  - MIG
  - P0
  - be
  - db
  - editor
  - refactor
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/34_V3_MIGRATION_PLAN.md
  - docs/note/plans/32_V3_STORYLINE_PLAN.md
  - docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md
parent_task_id: TASK-93
priority: high
type: feature
ordinal: 577000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Spec V3 §5.7 chốt GY-1..7 và phần chi tiết thêm 2026-12-16: người góp ý chỉ đọc bản gửi gần nhất (LastSubmittedVersionId), góp ý gắn ScriptVersionId và ResolvedInVersionId, báo người góp ý khi Writer đóng, mở lại một lần, Gate 1 chuyển góp ý mở sang UnresolvedAtFreeze. Hiện mỗi endpoint kiểm quyền một kiểu (FE và BE lệch, GY-5), AddScriptComment không chặn Frozen. ChaptersController.cs có 45 route gom vòng đời chương và kịch bản; route góp ý mới thêm vào đó sẽ khó giữ. Gồm plan 32 STY-17; plan 34 R-BE1 (tách ChapterScriptController, giữ URL), R-BE3 (một luật quyền đọc và góp ý). Refactor commit riêng trước.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Route kịch bản, dòng, phiên bản, bản làm việc, góp ý nằm ở controller riêng; URL không đổi, test API cũ xanh
- [x] #2 Một luật quyền dùng chung cho đọc bản gửi và mọi lệnh góp ý: thành viên Series vai Editor hoặc Producer, chưa Frozen
- [x] #3 LastSubmittedVersionId rỗng thì đọc bản gửi và tạo góp ý trả 409; không API nào trả bản Writer đang sửa cho vai khác
- [x] #4 ScriptComment có ScriptVersionId, ResolvedInVersionId, trạng thái UnresolvedAtFreeze kèm migration
- [x] #5 Đóng góp ý báo người góp ý và người đã trả lời trong thẻ, kèm câu phản hồi
- [x] #6 ReopenScriptComment cho người góp ý mở lại một lần, bắt lý do, báo Writer; lần thứ hai trả 409
- [x] #7 Gate 1 chuyển góp ý mở sang UnresolvedAtFreeze trong cùng transaction với Frozen; tạo, đóng, mở lại, rút trả 409 khi Frozen
- [x] #8 Ghi Hợp đồng API vào task; test module script xanh
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Claude subagent in panelforge-agent-mig-p0-6 (feature/mig-p0-6-be). Commits: 1) R-BE1 move script/lines/versions/working-copy/comment routes to ChapterScriptController, URLs unchanged; 2) R-BE3 one ScriptReviewAccess rule (Editor/Producer series member, not Frozen, LastSubmittedVersionId set; 409 otherwise); 3) STY-17 ScriptVersionId, ResolvedInVersionId, reopen once, UnresolvedAtFreeze at Gate 1 in same transaction, notifications GY-3/GY-4; migration AddScriptCommentVersioning. DTO fields only added, not renamed (FE switches in 93.10). Brief: _scratch/.agy-runs/tasks/mig-p0-6-be.md.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16 merged BE trungkien c30e12bb (commits 16e15e36 refactor ChapterScriptController, 1a32e735 ScriptReviewAccess, 2017941a comment versioning, 9bee5a90 tests; migration 20261216163936_AddScriptCommentVersioning). Build 0 errors; 200 targeted tests green; ef migrations add after merge = empty.

## API contract (FE: TASK-93.10)
Access rule `Features/Chapters/Common/ScriptReviewAccess.cs`: order 404 chapter → 403 not series member → 403 wrong role → 409 Frozen (comment commands) → 409 no LastSubmittedVersionId. Reviewer = series Editor or Producer (studio Producer counts). Error body unchanged {error, code, details}.
- GET /api/chapters/{id}/script-versions: Writer all; others only submitted (SubmittedAt set or last submitted/frozen id); reviewer w/o submission → 409.
- GET /api/chapters/{id}/script-versions/{versionId}: same; non-Writer on unsubmitted → 403.
- GET script-versions/working-copy, GET script-lines, GET script/working-copy: Writer only before Frozen (others 403); after Frozen all members read.
- GET /api/chapters/{id}/script-comments: any series member.
- POST /api/chapters/{id}/script-comments {scriptLineId?, quotedText?, body}: reviewer only; stores ScriptVersionId = LastSubmittedVersionId; notifies Writers ScriptCommentAdded.
- POST .../script-comments/{commentId}/close {resolution: Fixed|Kept, reply? ≤500}: Writer only; 409 Frozen/closed/withdrawn; sets ResolvedInVersionId; notification ScriptCommentClosed (=49) to author + previous closer.
- POST .../script-comments/{commentId}/reopen {reason ≤500 required} (NEW): comment author (Editor/Producer) only; once; only when Resolved; 409 second time/Frozen; notification ScriptCommentReopened (=50) to series Writers.
- POST .../script-comments/{commentId}/withdraw: author; 409 Frozen/closed/UnresolvedAtFreeze.
ScriptCommentDto adds: scriptVersionId, scriptVersionNumber, resolvedInVersionId, resolvedInVersionNumber, status (Open|Reopened|Resolved|Withdrawn|UnresolvedAtFreeze, derived), reopenCount, reopenReason, reopenedAt, previousResolution, previousResolutionReply. canReopen = caller is author && status Resolved && reopenCount 0 && not Frozen.
Gate 1: StartChapterProductionCommand marks Open/Reopened comments UnresolvedAtFreeze in the freeze transaction; readiness no longer counts them.

Decisions: status derived from timestamps (no stored column, no backfill); 'repliers' = previous closer since script comments have no reply thread; ScriptVersionId required, no FK (like ScriptLineId); Artist/Letterer/Publisher keep reading submitted/frozen versions. KNOWN GAP until TASK-93.10: EditorChapterProductionView, ScriptEditorView in review role and ReadTab read the live script and now get 403 before Frozen (intended by GY-1).

2026-12-17 run_module_tests -Module script -Target backend on trungkien 93646981 (after P0-4, 93.11, storyboard merges): 246/246 passed.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Script routes moved to ChapterScriptController (URLs unchanged); one ScriptReviewAccess rule for reading the submitted version and every comment command (series Editor/Producer, not Frozen, submitted at least once); comments pinned to ScriptVersionId/ResolvedInVersionId, reopen once with reason, close/reopen notifications, UnresolvedAtFreeze at Gate 1 in the freeze transaction; live script readable only by Writer before Frozen (GY-1). Merged BE trungkien c30e12bb; migration AddScriptCommentVersioning; script module tests 246/246. FE follow-up in TASK-93.10.
<!-- SECTION:FINAL_SUMMARY:END -->

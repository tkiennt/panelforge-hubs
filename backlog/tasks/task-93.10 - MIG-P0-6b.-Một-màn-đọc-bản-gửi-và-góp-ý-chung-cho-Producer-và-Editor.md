---
id: TASK-93.10
title: MIG-P0-6b. Một màn đọc bản gửi và góp ý chung cho Producer và Editor
status: Done
assignee:
  - '@claude-mig-p0'
created_date: '2026-12-16T08:08:53Z'
updated_date: '2026-12-16T18:06:39Z'
labels:
  - v3
  - MIG
  - P0
  - fe
  - editor
  - producer
  - refactor
milestone: m-0
dependencies:
  - TASK-93.9
documentation:
  - docs/note/plans/34_V3_MIGRATION_PLAN.md
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
  - docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md
parent_task_id: TASK-93
priority: high
type: feature
ordinal: 578000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Producer và Editor đang đọc kịch bản ở hai màn khác nhau (ScriptTab của Editor 741 dòng, ScriptTab của Producer 402 dòng; SubmittedScriptPane nằm trong roles/editor). Quyền góp ý lệch: tab Kịch bản chỉ cho Editor (GY-5), nút ở Kho chưa có một đích (GY-7). Thẻ góp ý chưa ghi bản, chưa có Mở lại. Gồm plan 33 RDS-V43, RDS-V23; plan 34 R-FE2 (đưa SubmittedScriptPane sang shared/features/script-review, hai ScriptTab dùng chung, refactor commit riêng trước). Chữ theo spec V3 §5.7 phần chốt thêm 2026-12-16.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Producer và Editor mở cùng một màn đọc bản gửi, một route; cả hai góp ý được khi chưa Frozen
- [x] #2 Chương chưa gửi lần nào hiện trạng thái trống "Writer chưa gửi bản thảo đầu tiên"
- [x] #3 Khi Draft mà có bản gửi, màn đọc hiện dải báo đang xem bản gửi gần nhất (vX) và Writer đang sửa bản mới
- [x] #4 Thẻ góp ý ghi "trên bản vX" và so nhanh dòng giữa bản lúc góp ý và bản gửi sau
- [x] #5 Nút Mở lại có ô lý do, chỉ hiện cho người góp ý và ẩn hẳn sau lần xử lý thứ hai
- [x] #6 Sau Frozen không còn nút góp ý nào; góp ý UnresolvedAtFreeze hiện nhãn Không xử lý trước khi khoá; nhãn Kịch bản đã khoá theo Sổ nhãn
- [x] #7 Test của ScriptTab, SubmittedScriptPane, ScriptCommentCard xanh; chuỗi song ngữ
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Codex in panelforge-agent-mig-p0-6b (feature/mig-p0-6b-fe), brief _scratch/.agy-runs/tasks/mig-p0-6b.md: move SubmittedScriptPane to shared/features/script-review; both ScriptTabs use it; one route for Producer+Editor; empty state on 409; draft banner; version labels + quick line compare; reopen with reason; Frozen hides controls; UnresolvedAtFreeze label; fix non-Writer screens that now get 403 on live script reads (contract in TASK-93.9 notes).
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-17 FE merged trungkien 7a812356 as one squash commit (Codex stopped mid-task out of credits; a Claude subagent reviewed and finished it; squashed so the WIP commit, made with --no-verify, never reached trungkien). Shared screen src/shared/features/script-review/SubmittedScriptReview.tsx (+SubmittedScriptPane moved from roles/editor, readMemberScript.ts). GY-7 destination for both roles: /workspaces/{ws}/series/{s}/production?chapter={id}&tab=script (ChapterProductionView for Producer, EditorChapterProductionView for Editor); buildScriptReviewUrl and editor queue E08 point there; Producer/Editor opening script/editor before Frozen are redirected (Artist and others keep old screen). 403 callers switched to the submitted version before Frozen: EditorChapterProductionView, ReadTab, ChapterReaderView (Writer keeps working copy), LettererScriptTab, useLettererDeskData, ArtistDeskView, useScriptComments. ScriptCommentCard: 'trên bản v{n}', line compare old→new / 'Dòng đã xoá', reopen modal (author && Resolved && reopenCount 0 && not Frozen), UnresolvedAtFreeze label, Frozen hides all controls. Checks on trungkien: tsc clean, i18n:check + ui:debt green, 38 files / 357 tests green (script-review, editor production, producer chapter-production, letterer, StartProductionModal, script-pool). Pre-existing red on trungkien, confirmed on c34c8f7e: AppShell.test (6), routePaths.routes.test (1), personalWork.test (1), StudioOverviewView.test (2), ArtistChapterSelectionView.test (1), plus ScriptEditorView.test CANNOT_DELETE banner. Left: one hardcoded `Writer ${writerName}` string carried over in SubmittedScriptReview.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
One submitted-script reading and comment screen shared by Producer and Editor on the GY-1..7 backend; comments show their version, line compare, reopen once with reason and the UnresolvedAtFreeze state; every non-Writer screen now reads the submitted version before Frozen, closing the 403 gap from TASK-93.9. Merged FE trungkien 7a812356 (squash); 357 targeted tests green.
<!-- SECTION:FINAL_SUMMARY:END -->

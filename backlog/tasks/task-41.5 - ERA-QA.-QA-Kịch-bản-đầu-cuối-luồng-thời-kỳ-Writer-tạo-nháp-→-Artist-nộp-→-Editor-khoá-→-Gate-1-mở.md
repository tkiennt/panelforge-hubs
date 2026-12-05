---
id: TASK-41.5
title: >-
  ERA-QA. [QA] Kịch bản đầu-cuối luồng thời kỳ: Writer tạo nháp → Artist nộp →
  Editor khoá → Gate 1 mở
status: Done
assignee: []
created_date: '2026-12-04T05:09:55Z'
updated_date: '2026-12-05T08:00:34Z'
labels:
  - qa
  - bible
  - era
  - executor:claude
dependencies:
  - TASK-41.1
  - TASK-41.2
  - TASK-41.3
  - TASK-41.4
documentation:
  - panelforge-hub/docs/note/plans/15_CHARACTER_ERA_PLAN.md
  - D:/FPT-STUDY/10_FALL-2026/SEP490/.agy-briefs/era-qa.md
  - panelforge-hub/docs/standards/MODULE_TEST_EXECUTION_MATRIX.md
parent_task_id: TASK-41
priority: medium
type: task
ordinal: 331000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Executor: Claude session (xuyên BE + FE, kèm rà kết quả của agy/Codex). Làm sau khi 4 subtask kia đã merge vào trungkien.

Vì sao: mỗi subtask có test riêng, nhưng chưa test nào đi trọn luồng qua 4 vai và qua Gate 1 với cả bản của chương lẫn bản theo Panel. Đây là chỗ hay vỡ khi ghép (kế thừa chương sau, `panel_bible_variants` lưu cùng kịch bản, Gate 1 không tự rơi về bản cũ — Q23).

Kịch bản chính: Ch2 đã có Naruto "Mặc định" v1 khoá. Writer tạo "Lúc nhỏ" cho Panel 2.3 (bindTo=panel) và "Timeskip" cho cả chương (bindTo=chapter) → Artist series nhận 2 thông báo, design queue có 2 mục (một mục có panelUsages 2.3) → Gate 1 chặn với 2 blocker → Artist nộp concept cả hai → Editor (khác Artist) khoá cả hai → Gate 1 mở, Producer bắt đầu sản xuất → Ch3 chưa chốt kế thừa "Timeskip", không kế thừa "Lúc nhỏ" → sau Gate 1, tạo thời kỳ với chapterId Ch2 bị 409 (Q32).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Có một test kịch bản BE (unit/in-memory, không cần Postgres) đi trọn kịch bản chính và pass
- [x] #2 Gate 1 chặn đúng 2 blocker trước khi khoá và mở sau khi khoá cả hai bản
- [x] #3 Chương sau kế thừa bản của chương nhưng không kế thừa bản theo Panel
- [x] #4 Tạo thời kỳ cho chương đã qua Gate 1 trả 409
- [x] #5 Chạy vitest của các file FE đã sửa trong ERA-FE-W/A/P và test module bible BE; ghi kết quả vào Implementation Notes
- [x] #6 Rà diện mạo 4 vai trên máy local (Writer, Artist, Editor, Producer) và ghi lại lỗi còn lại thành subtask mới nếu có
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-04 era-qa (Claude session). Sandbox `panelforge-agent-era-qa`; branches `feature/era-qa-be` (commit 8132c0a8) and `feature/era-qa-fe` (no changes); not merged, not pushed.

- BE `EraFlowScenarioTests` (1 test, real handlers, in-memory): Writer drafts "Lúc nhỏ" (bindTo=panel, set on Panel 2.3 through the script save payload) and "Timeskip" (bindTo=chapter) on Ch2 → 2 BibleVariantCreated notifications to the Artist only → design queue has 2 items, "Lúc nhỏ" with panelUsages (2,2,3) → panel Bible marks Panel 2.3 as per-panel → SubmitScript, Gate 1 has exactly 2 blockers, Freeze 409 → Artist submits both concepts, Editor locks both ("Mặc định" is not superseded) → GetChapterCast for the Producer shows both locked, Gate open, Freeze OK → Ch3 inherits Timeskip and has no panel variant → new era with chapterId Ch2 (chapter or panel) returns SCRIPT_FROZEN (409) with no orphan revision. Pass.
- `dotnet test --filter FullyQualifiedName~Application.Bible`: 155/155 pass.
- FE vitest (chapterEraRows, PanelModelSheetBlock, ChapterCastEntityCard, PanelStageModal, chapterCastStage, scriptFlowAdapter, ScriptEditorView, bible.service): 8 files, 95/95 pass. `npm run typecheck` green.
- Review of c3d01afe/47adee3f (BE) and 8ebd797e, aca29d5e, 2ce13028 + merges (FE): no clear bugs. Notes: (1) Gate 1 also fails if the Writer creates a chapter era after the last submit, because the cast choices change the snapshot hash, so the Writer must submit again (expected behaviour, but the FE could explain it); (2) `buildFallbackScriptTree` in ScriptEditorView.tsx still drops `castRevisions: []`, but it is only used when the flow editor is not mounted (the main path in scriptFlowAdapter.ts sends []).
- AC #6 (manual check of 4 roles) not done: the sandbox API has no `appsettings.Development.json` (connection string, git-ignored), and copying it would mean handling DB credentials. Needs the main API running with a seeded series.

2026-12-05 AC #6 (Claude session, main API :5044 on trungkien + FE :3000, Dragonball series, Ch2):
- Writer (UI): created era "Thiếu niên QA" (age 15, notes) for GOKU, bound to Ch2, in the script. The unlocked banner went from 4 to 5. Cast LÍNH 1 and NARRATION marked as crowd.
- Artist: My Work showed "Yêu cầu thiết kế 3". The 3 concepts (GOKU era, YAMCHA, KRILLIN) were submitted through the API because the browser pane cannot upload files.
- Editor (UI): locked all 3 with toast "Đã xác nhận canon"; queue went to 0. Notifications both ways verified (Artist, Editor, Writer).
- Producer (UI) Tiền sản xuất: "Thời kỳ chương cần (đã khoá 4/4)", GOKU Thiếu niên QA v1 "Writer chọn" "Đã khoá". Start stayed blocked by SCRIPT_DRAFT_AHEAD (the Writer changed the cast after submitting, D2), but the FE showed "Mọi điều kiện đã đạt". Fixed in PreProductionTab, which now lists the API blockers.
- Writer withdrew and resubmitted (UI). Readiness canStartProduction=true, Gate 1 shows "Series Bible sẵn sàng (Canon đã khóa)". Producer started production. Ch2 is InProduction and isScriptFrozen=true.
- Remaining issues are recorded in TASK-41.6.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Era flow verified end to end: the BE scenario test EraFlowScenarioTests (Gate 1 has 2 blockers, opens after locking, Ch3 inherits the chapter era but not the panel era, 409 after Gate 1), the FE vitest of the ERA files, and a manual run with 4 roles on local (Writer creates an era in the script, Artist sees the design queue, Editor locks Canon, Producer sees 4/4 locked and starts production for Ch2). The manual run turned up a UX bug (PreProductionTab said everything was met while the API still blocked on D2), which was fixed in FE on trungkien. Remaining deviations are in TASK-41.6.
<!-- SECTION:FINAL_SUMMARY:END -->

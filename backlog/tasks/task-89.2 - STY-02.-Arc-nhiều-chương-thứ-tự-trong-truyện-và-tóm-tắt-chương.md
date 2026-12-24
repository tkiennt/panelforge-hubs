---
id: TASK-89.2
title: STY-02. Arc nhiều chương, thứ tự trong truyện và tóm tắt chương
status: Done
assignee:
  - '@claude-mig-p0'
created_date: '2026-12-14T07:10:43Z'
updated_date: '2026-12-18T04:53:21Z'
labels:
  - v3
  - STY
  - be
  - db
  - fe
  - P0
milestone: m-0
dependencies:
  - TASK-93.3
documentation:
  - docs/note/plans/32_V3_STORYLINE_PLAN.md
  - docs/note/plans/34_V3_MIGRATION_PLAN.md
parent_task_id: TASK-89
priority: high
type: feature
ordinal: 518000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Series chỉ có một chuỗi StoryArc, không chia được thành nhiều arc gắn với chương; thứ tự phát hành và thứ tự thời gian trong truyện là một (chương hồi tưởng không thể hiện được); không có tóm tắt chương sau khi chốt, trong khi AI và người mới vào nhóm cần nó để nắm mạch truyện. Mô hình đề xuất ở plan 32 §3 (StoryArc, StoryArcChapter, InStoryOrder, ChapterSummary). Writer sở hữu, vai khác sửa theo Q61.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Writer tạo, sắp xếp, đóng arc và gắn chương vào một hoặc nhiều arc
- [x] #2 Chương có thứ tự trong truyện và nhãn thời gian riêng, tách khỏi số chương phát hành
- [x] #3 Chương đã chốt kịch bản có tóm tắt gắn với bản kịch bản đã chốt
- [x] #4 AI nháp tóm tắt dưới dạng đề xuất; chỉ ghi khi người có quyền chấp nhận
- [x] #5 Mọi thay đổi có token phiên bản, xung đột trả 409
- [x] #6 Quyền kiểm ở BE đúng Q61; test module script xanh
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
P0 part (AC #1,#2,#5,#6). BE by Claude subagent in panelforge-agent-mig-p0-3 (feature/mig-p0-3-be): Story context Domain/Entities/Story (StoryArc, StoryArcChapter), Chapter.InStoryOrder/StoryTimeLabel, Features/Story commands+GetStoryOutline, StoryController api/series/{seriesId}/story/..., migration AddStoryArcs. Brief: _scratch/.agy-runs/tasks/mig-p0-3-be.md. Then API contract here, then FE (Codex): services/story.service.ts + shared/features/story arc screen in Series tab Cốt truyện.
Decisions 2026-12-16 (orchestrator): A1 (arc Planned→Active at Gate 1) implemented in TASK-93.11 with the other Gate 1 rules, to avoid two workers editing StartChapterProductionCommand. L13 on arc close added in TASK-89.3 with plot threads. StoryRevision/StoryComment stay P1 (only Writer writes in P0).
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16: bỏ phụ thuộc TASK-91 vì Q61 đã chốt 2026-12-15 (Master Spec V3 §2, §7). Dữ liệu theo spec V3 §7.2. Thứ tự làm: plan 34 P1 (nguồn dữ liệu cho bảng Liên kết, MIG-13).

2026-12-16: vào P0 của plan 34 (đợt P0-3, task cha TASK-93) theo MIG-Q5. P0 cần AC #1, #2, #5, #6; AC #3, #4 (tóm tắt chương) làm ở P1 sau Gate 1. Đặt trong ngữ cảnh Story mới: Domain/Entities/Story, Application/Features/Story, StoryController route api/series/{seriesId}/story/... (plan 34 R-BE2); FE ở shared/features/story và services/story.service.ts (R-FE4). Ở P0 chỉ Writer ghi; Editor, Producer đọc (quyền sửa có StoryRevision ở STY-05, P1). Phụ thuộc TASK-93.3 vì Writer cần tạo được chương để gắn arc.

2026-12-16 BE merged trungkien 59e60b76 (188b4703, migration 20261216162918_AddStoryArcs). Build 0 errors, 123 targeted tests green, ef migrations add = empty.

## API contract (FE)
Routes under api/series/{seriesId}/story; camelCase; enums as strings; rowVersion = uint (Postgres xmin). Error body {error, code: FORBIDDEN|CONFLICT|NOT_FOUND|VALIDATION_FAILED}. Common: 401, 403, 404 series.
StoryArcDto {id, title, order, goal|null, status: Planned|Active|Closed, reopenReason|null, rowVersion, chapterIds[] (by chapterNumber, no Archived)}.
StoryChapterDto {id, chapterNumber, title|null, status, scriptStatus: Draft|InReview|Frozen, inStoryOrder|null, storyTimeLabel|null, arcIds[] (by arc order), rowVersion}.
- GET outline (any series role, studio Producer/Publisher) → {seriesId, arcs: StoryArcDto[], chapters: StoryChapterDto[]}.
- POST arcs {title ≤150, goal? ≤500} (series Writer) → StoryArcDto (Planned, appended). 400.
- PUT arcs/order {arcs:[{arcId,rowVersion}]} all arcs in new order (Writer) → StoryArcDto[]. 409 set mismatch/stale.
- PUT arcs/{arcId} {title, goal|null, rowVersion} (Writer) → StoryArcDto. 400/404/409.
- POST arcs/{arcId}/close {rowVersion} (Writer) → StoryArcDto Closed. 409 stale/already closed/no chapters/chapter not Frozen (message lists numbers).
- POST arcs/{arcId}/reopen {reason ≤500, rowVersion} (Writer) → Active + reopenReason. 400/409.
- PUT chapters/{chapterId}/arcs {arcIds[], rowVersion = chapter token} (series Producer or Writer) → StoryChapterDto. 400 arc not in series, 404 chapter/Archived, 409 stale or Closed arc touched.
- PUT chapters/{chapterId}/story-time {inStoryOrder|null, storyTimeLabel ≤100|null, rowVersion} (Writer) → StoryChapterDto.

Decisions: chapter token is read-only xmin (story handlers compare themselves; other chapter flows get no new 409); close allowed from Planned too (A1 not wired yet); Archived chapters excluded; Closed arc chapter list frozen until reopen; only last reopen reason kept (history P1); Writer-only commands need series Writer role even for Owner/Producer; column sort_order; outline = 3 queries.

2026-12-17 FE merged trungkien a04d771e (Codex 22226339 + orchestrator test fix 43e0dda0): services/story.service.ts, shared/features/story/ (StoryOutlineView, ChapterRows, StoryDialog, 5 tests), story tab route in routes.tsx, vi/en features.story.*. Writer: create/edit/close/reopen/reorder arcs, story time; Producer or Writer: assign chapter arcs (multi-select, Closed arcs locked); 409 refetches and shows server message. Script module BE tests 246/246 after merges. P0 part (AC #1, #2, #5, #6) done; AC #3, #4 (chapter summary) stay P1, so the task stays In Progress.

2026-12-18: AC #3, #4 BE started by Codex (Orca) in panelforge-agent-sty-02-summary (feature/sty-02-summary-be), brief _scratch/.agy-runs/tasks/sty-02-summary-be.md: ChapterSummary entity + migration AddChapterSummaries, PUT .../story/chapters/{id}/summary (Writer only until TASK-89.5), summary in outline with isStale, AiSuggestionKind.ChapterRecap=11 draft following the BibleStub pattern (accept never writes).

2026-12-18 BE merged trungkien dde5c412 (Codex 7bbe4146, migration 20261218042252_AddChapterSummaries). Contract under api/series/{seriesId}/story: PUT chapters/{chapterId}/summary {text 1–2000, source?: Manual|AiAccepted, suggestionId?, rowVersion? (absent on create, required on update)} (series Writer, Frozen script) → ChapterSummaryDto {chapterId, scriptVersionId, text, source, isStale, updatedBy, updatedAt, rowVersion}; 400/403/404/409. POST chapters/{chapterId}/summary/draft → pending AiSuggestionDto kind ChapterRecap payload {text}; Accept records the decision only. GET outline chapters[].summary. 122 filtered tests green.

2026-12-18 FE merged trungkien 550605cf (Codex cdd3317f): summary text + Stale/AI badges in ChapterRows, SummaryDialog (Writer, Frozen only) with AI draft accept/reject, rowVersion and 409 refetch. 22 story tests green.
<!-- SECTION:NOTES:END -->

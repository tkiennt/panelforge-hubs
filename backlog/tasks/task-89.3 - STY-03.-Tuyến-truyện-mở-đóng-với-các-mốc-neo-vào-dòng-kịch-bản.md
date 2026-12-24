---
id: TASK-89.3
title: STY-03. Tuyến truyện mở/đóng với các mốc neo vào dòng kịch bản
status: Done
assignee:
  - '@claude-mig-p0'
created_date: '2026-12-14T07:10:45Z'
updated_date: '2026-12-17T04:46:16Z'
labels:
  - v3
  - STY
  - be
  - db
  - fe
  - P0
milestone: m-0
dependencies:
  - TASK-89.2
documentation:
  - docs/note/plans/32_V3_STORYLINE_PLAN.md
  - docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md
  - docs/note/plans/34_V3_MIGRATION_PLAN.md
parent_task_id: TASK-89
priority: high
type: feature
ordinal: 519000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Không có chỗ theo dõi các nút thắt, chi tiết cài cắm, lời hứa với người đọc: mở ở chương nào, đã giải quyết chưa, có bị bỏ quên không. Writer phải tự nhớ. Mô hình đề xuất ở plan 32 §3 (PlotThread, PlotThreadBeat, PlotThreadEntryLink). Mốc neo vào dòng kịch bản kèm trích nguyên văn, để vẫn đúng khi chương đã chốt.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Writer tạo tuyến truyện với loại, chương mở và chương dự kiến giải quyết
- [x] #2 Bôi đen dòng kịch bản để gắn dấu mốc S, H, E, P, R (Thiết lập, Gợi ý, Leo thang, Trả tuyến, Đánh lạc hướng; spec V3 §7.4) vào tuyến
- [x] #3 Mốc là append-only và giữ trích nguyên văn
- [x] #4 Tuyến liên kết được với mục Bible
- [x] #5 Chỉ Writer đóng, bỏ hoặc mở lại tuyến (STY-Q2 đã chốt); vai khác góp ý đề nghị đóng
- [x] #6 Test module script xanh
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
BE: Claude subagent (same one as P0-3) in panelforge-agent-mig-p0-4 (feature/mig-p0-4-be), brief _scratch/.agy-runs/tasks/mig-p0-4-be.md: PlotThread, PlotThreadBeat (append-only, retract with reason), PlotThreadEntryLink; grammar S(H|E|R)*P?, L1-L13, B1-B4 in entities; P resolves, retract P reopens; L13 on CloseStoryArc with 3 resolutions and 409 + current due list; migration AddPlotThreads. Then FE (Codex): thread management in story tab.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-16: bỏ phụ thuộc TASK-91 vì Q61, STY-Q2 đã chốt (Master Spec V3 §2, §7.4–§7.8). Thêm phụ thuộc TASK-89.2 theo plan 34 §5.2 (STY-03 sau STY-02). Gắn dấu mốc từ khung trong màn soạn là MIG-12 của plan 34.

2026-12-16: vào P0 của plan 34 (đợt P0-4 "Tuyến truyện và Series Bible", task cha TASK-93). Series Bible dùng luồng V2.6 có sẵn; việc mới phần Bible của P0 là AC #4 (nối mục Bible vào tuyến). Cùng ngữ cảnh Story với STY-02. Thao tác gắn dấu mốc trên khung là TASK-93.6; task này cung cấp lệnh AddThreadBeat, RetractThreadBeat và màn quản lý tuyến.

2026-12-17 BE merged trungkien ec6d3fa4 (8ac916e3, migration 20261216171459_AddPlotThreads). Build 0 errors; 156 targeted tests green; ef migrations add = empty.

## API contract (base api/series/{seriesId}/story; rowVersion = thread xmin; error {error, code, details?})
PlotThreadDto {id, title, kind: Foreshadowing|Mystery|Promise|Subplot|Relationship, status: Open|Resolved|Abandoned, openedInChapterId, plannedPayoffChapter|null, resolvedInChapterId|null, ownerUserId, abandonReason, reopenReason, rowVersion, beats:[{id, beatKind: Setup|Hint|Escalate|Payoff|RedHerring, chapterId, chapterNumber, scriptLineId|null, lineOrder, narrationMode|null, quotedText, isLineDeleted, isRetracted, createdBy, createdAt, retractedAt, retractedBy, retractedReason}] (reading order), entries:[{bibleEntryId, name, category}]}.
Every write returns PlotThreadChangeDto {thread, warnings:[{code: L1|L9|L10, message}]}.
- GET threads (readers as outline) → PlotThreadDto[].
- POST threads {title, kind, setup:{chapterId, scriptLineId?, quotedText?}, plannedPayoffChapter?} (Writer).
- PUT threads/{id} {title, kind, rowVersion}.
- POST threads/{id}/beats {beatKind, chapterId, scriptLineId?, quotedText?, rowVersion}: 400 L6/L7/B2/quote w/o line/line unsaved; 409 L4/L5/B3/Abandoned/stale. P → Resolved.
- POST threads/{id}/beats/{beatId}/retract {reason, rowVersion}: retracting the resolving P → Open.
- POST threads/{id}/abandon {reason, rowVersion}; POST threads/{id}/reopen {reason, rowVersion} (Resolved only; Abandoned is final → 409).
- PUT threads/{id}/planned-payoff {plannedPayoffChapter|null, rowVersion} (B4 → 400).
- PUT|DELETE threads/{id}/entries/{bibleEntryId} (idempotent, no token).
- POST arcs/{arcId}/close {rowVersion, resolutions:[{threadId, action: attachPayoff, payoff:{chapterId, scriptLineId?, quotedText?}} | {threadId, action: movePayoff, newPlannedPayoffChapter} | {threadId, action: abandon, reason}]} → StoryArcDto + warnings[{threadId, code, message}]. L13 409: details.dueThreads[{threadId, title, kind, plannedPayoffChapter, rowVersion}]. All-or-nothing.

Decisions: attachPayoff carries the P inline (accepted by orchestrator; a thread with a live P is never due); Abandoned final; no separate Resolve command (P resolves, ResolvedByBeatId); L5 on live beats; L9 warns when a live R sits after P; anchors must be saved script_lines rows (working-copy-only line → 400 'save first'); quotes stored normalised; every thread write bumps the thread token. Skipped (P1/P2): StoryRevision, StoryComment, L2, L12.

2026-12-17 FE merged trungkien e5452e29 (3efa8aa2): threads section in story outline (ThreadList, ThreadDialog, DueThreadsDialog). Writer: create (title, kind, setup chapter, planned payoff), edit, add beat H/E/R/P, retract with reason, abandon, reopen Resolved, planned payoff, link/unlink Bible entry; every write sends rowVersion, 409 refetches without retry; L1/L9/L10 warnings shown from i18n. Arc close 409 with dueThreads opens a dialog to pick attachPayoff / movePayoff / abandon per thread and resends with resolutions. Threads section hidden from Publisher (BE GET threads does allow Publisher; harmless, can be shown later). AC #2 (select a script line to anchor a beat) is TASK-93.6, not done yet, so the task stays In Progress. Script module BE tests 246/246.

2026-12-17 AC #2 done via TASK-93.6 (FE c4727729): beats anchored to a selected script line from the panel links column.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Plot threads with S/H/E/P/R beats anchored to script lines (append-only, retract with reason), Bible entry links, Writer-only close/abandon/reopen, L13 due-thread resolution on arc close. BE ec6d3fa4 (migration AddPlotThreads), FE e5452e29 (thread management) and c4727729 (beats from panels). Script module BE tests 246/246.
<!-- SECTION:FINAL_SUMMARY:END -->

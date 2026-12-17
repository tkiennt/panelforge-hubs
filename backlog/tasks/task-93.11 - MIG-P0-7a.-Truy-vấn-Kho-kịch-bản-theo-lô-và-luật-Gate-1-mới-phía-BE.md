---
id: TASK-93.11
title: MIG-P0-7a. Truy vấn Kho kịch bản theo lô và luật Gate 1 mới phía BE
status: Done
assignee:
  - '@claude-mig-p0'
created_date: '2026-12-16T08:08:57Z'
updated_date: '2026-12-16T17:27:25Z'
labels:
  - v3
  - MIG
  - P0
  - be
  - db
  - producer
milestone: m-0
dependencies:
  - TASK-93.9
documentation:
  - docs/note/plans/34_V3_MIGRATION_PLAN.md
  - docs/note/plans/32_V3_STORYLINE_PLAN.md
  - docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md
parent_task_id: TASK-93
priority: high
type: feature
ordinal: 579000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kho kịch bản (spec V3 §5.3) cần biết trạng thái sẵn sàng của mọi chương trong Series cùng lúc; hiện truy vấn sẵn sàng chỉ chạy theo từng chương và chỉ Producer gọi được. Gate 1 (§5.4) thêm luật: chọn chương lệch thứ tự (so số chương thập phân) phải nhập lý do (MK-8), cảnh báo Ê-kíp thiếu Artist hoặc Letterer (MK-9), chữ báo khi Writer gửi lại. Gồm plan 32 STY-12, STY-13. Việc chuyển góp ý mở sang UnresolvedAtFreeze thuộc MIG-P0-6a.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Một truy vấn trả trạng thái sẵn sàng và lý do trượt của mọi chương trong Series, xếp vào Sẵn sàng, Chờ Bible, Cần Writer theo §5.3; có MANIFEST_IN_SYNC
- [x] #2 Producer, Writer, Editor là thành viên Series gọi được; vai khác 403
- [x] #3 Gate 1 với chương lệch thứ tự mà thiếu lý do trả 409; có lý do thì ghi AuditLog
- [x] #4 Gate 1 trả cảnh báo Ê-kíp thiếu Artist, Letterer và số góp ý mở, không chặn
- [x] #5 Ghi Hợp đồng API vào task; test module script xanh
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Claude subagent in panelforge-agent-mig-p0-7 (feature/mig-p0-7-be), brief _scratch/.agy-runs/tasks/mig-p0-7-be.md: GET api/series/{sid}/script-pool batch readiness with MANIFEST_IN_SYNC and tiers Ready/WaitingBible/NeedsWriter, row warnings (MK-8 out-of-order decimal, open comments, PG-4), series crew warning MK-9, Writer outsidePool; Gate 1 reason for out-of-order + AuditLog; arc Planned→Active (A1/WQ2, moved here from TASK-89.2); Series.ScriptPoolReminderDays (MK-3) + PUT Producer only.
Decision 2026-12-16: missing out-of-order reason returns 400 per spec §5.4 last line ("Thiếu lý do khi lệch thứ tự thì trả 400"), not 409 as AC #3 says; spec wins.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-17 merged BE trungkien e2baf130 (2bdc2c53 refactor manifest drift check, ddccb3da pool + reminder days, f688878f gate 1 reason + arc activation; migration 20261216171737_AddScriptPoolReminderDays). Build 0 errors; 182 targeted tests green; ef migrations add = empty.

## API contract (FE: TASK-93.12)
1. GET api/series/{seriesId}/script-pool (series Producer incl. studio Producer, Writer, Editor; else 403) → {seriesId, reminderDays, crewMissingArtist, crewMissingLetterer, chapters:[{chapterId, chapterNumber, title, arcs:[{id,title}], submittedAt, lastSubmittedVersionId, lastSubmittedVersionNumber, openCommentCount, bibleLocked, bibleTotal, tier: Ready|WaitingBible|NeedsWriter, failedChecks:[{code: SCRIPT_HASH_SYNCED|MANIFEST_IN_SYNC|CHAPTER_PAGES_READY|BIBLE_CANON_LOCKED, reason}], outOfOrderChapterNumbers:[5.5], pageCount, targetPageCount, pageCountOffTarget, gate1Warnings:[{code: CREW_MISSING_ARTIST_OR_LETTERER|OPEN_SCRIPT_COMMENTS|PAGE_COUNT_OFF_TARGET, message}]}], outsidePool: [{chapterId, chapterNumber, title, scriptStatus}] for Writer, null otherwise}. Rows by chapter number. Messages are Vietnamese only: FE localises by code.
2. POST api/chapters/{chapterId}/start-production (Producer) {expectedSubmittedVersionId (= row.lastSubmittedVersionId), reason? ≤500} → 200 {chapter: ChapterDetailDto, warnings: Gate1WarningDto[]}. 400 VALIDATION_FAILED when out of order and reason blank (details {outOfOrderChapterNumbers}) or reason >500. 409 SCRIPT_VERSION_OUTDATED ('Có phiên bản mới v{n}...'), SCRIPT_MANIFEST_OUTDATED, CONFLICT+blockers (Bible). Audit changesJson adds OutOfOrderChapterNumbers, OutOfOrderReason, ActivatedArcIds. Planned arcs containing the chapter → Active in same transaction.
3. PUT api/series/{seriesId}/script-pool/reminder-days {days 0..365} (Producer only) → {days}.

Decisions: missing reason = 400 per spec §5.4 (AC said 409); field Series.ScriptPoolReminderDays (spec §5.5 says PoolReminderDays: align spec wording later), migration default 7; per-chapter Bible gate + hash evaluated per row (fixed queries otherwise); PIPELINE_STAGE_READY not listed (always passes, Q56); out of order = smaller decimal number, not Archived, not Frozen. Not done: reminder job (MIG-02, P2), MANIFEST_IN_SYNC on per-chapter GET readiness.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Batch script-pool query (GET api/series/{id}/script-pool) with tiers Ready/WaitingBible/NeedsWriter, new MANIFEST_IN_SYNC check, per-row Gate 1 warnings (out-of-order decimal MK-8, open comments WQ4, PG-4, crew MK-9) and Writer's outsidePool block; Gate 1 requires a reason when out of order (400, audited) and activates Planned arcs (A1/WQ2); Producer-only reminder days setting. Merged BE trungkien e2baf130; 182 targeted tests green, migration snapshot clean. Contract in notes.
<!-- SECTION:FINAL_SUMMARY:END -->

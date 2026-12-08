---
id: TASK-58.11
title: '[UI chung] UCA. [FE] Luồng kiểm tra chữ chống AI-slop theo vai và 2 đợt sửa'
status: In Progress
assignee: []
created_date: '2026-12-08T12:37:25Z'
updated_date: '2026-12-08T15:48:29Z'
labels:
  - ui
  - copy
  - i18n
  - frontend
dependencies: []
documentation:
  - panelforge-hub/docs/note/plans/25_UI_COPY_ANTISLOP_FLOW_PLAN.md
parent_task_id: TASK-58
priority: medium
type: enhancement
ordinal: 423000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên (2026-12-08) asked for a re-runnable UI copy check across all roles (Guest, Reader, Producer, Writer, Artist, Letterer, Editor, Publisher, Admin): a static part on locales and JSX, and a live part on the dev app with seed accounts. Plan 25 (`UCA`) holds the runbook, per-screen findings, waves and the "AI word → studio word" dictionary.

Work lives on FE branch `feature/ui-copy-fe` (cbc147a8, 35b56b28), a fast-forward from `trungkien` ec92bf64. It is not merged yet because the main FE checkout has another session's uncommitted edits in 19 of the same files.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 copy:check has hard rules aiVocab, techLeak, missingKey, a soft exclaim rule and a --jsx listing mode
- [x] #2 Wave 1 and wave 2 fixes pass typecheck, i18n:check and the tests of touched screens
- [x] #3 Branch feature/ui-copy-fe is merged into FE trungkien (no push)
- [ ] #4 UCA-04..06 in plan 25 are done or moved into UXC-03..07
- [ ] #5 Same business action or status uses one label from copy-labels.json on every screen (labelAlias at 0)
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-08:
- UCA-01/02 (cbc147a8): new copy:check rules; ~80 strings rewritten (HTTP codes, enum names, AI clichés); 66 missing keys added; hardcoded JSX moved to locales; removed fake-metric modals VectorStatusModal and ProvenanceModals.
- UCA-03 (35b56b28): live-sweep fixes. Editor queue showed raw "Color" stage, the 403 page showed "403 -" and the raw role, series settings stage names and the admin overview used English labels. Also fixed Title Case labels.
- Verified: typecheck OK; i18n:check OK (no new hard-rule hits). Touched-screen tests: 32 files, all green except pre-existing failures.
- Pre-existing failures, not caused by this work: ChapterReviewView.test 2 fails (expects 'Cũ – cần kiểm ảnh lại', locale is 'Ảnh cũ' since 543028921; plus one 5s timeout); StudioOverviewView.test 8 fails at ec92bf64; ui:check red on TaskCard.tsx text-[11px] (TASK-26).
- Seed data: a chapter title already contains "Chuong 1:", so the UI shows "Chương 1: Chuong 1: …". Fix the seed, not the UI.

2026-12-08 (later): merged into FE trungkien (361278c5, keeps the trungkien notification subtitle). UCA-07 f8ad66b6: label book extended (waitingReview, rejected, completed, active and old variants); 100 drifting labels moved to canonical wording; enum names in parentheses removed and caught by techLeak; 158 Vietnamese Title Case labels lowered to sentence case; new viTitleCase warning rule. Verified with typecheck, i18n:check and 15 touched test files. Compared with a clean HEAD run of the same files: 0 new failures; 23 pre-existing failures remain (App.test, i18n tests expecting old strings, StudioOverviewView, auditLogUtils, ContributorChapterFrame).
<!-- SECTION:NOTES:END -->

---
id: TASK-58.11
title: '[UI chung] UCA. [FE] Luồng kiểm tra chữ chống AI-slop theo vai và 2 đợt sửa'
status: Done
assignee: []
created_date: '2026-12-08T12:37:25Z'
updated_date: '2026-12-08T16:10:50Z'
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
Kiên (2026-12-08) asked for a re-runnable UI copy check across all roles (Guest, Reader, Producer, Writer, Artist, Letterer, Editor, Publisher, Admin): a static part on locales and JSX, and a live part on the dev app with seed accounts. Kiên then asked that copy, statuses and buttons with the same function use one label. Plan 25 (`UCA`) holds the runbook, per-screen findings, waves and the "AI word → studio word" and "same function → one label" dictionaries.

Work is merged into FE `trungkien` (361278c5, f8ad66b6), not pushed.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 copy:check has hard rules aiVocab, techLeak, missingKey, a soft exclaim rule and a --jsx listing mode
- [x] #2 Wave 1 and wave 2 fixes pass typecheck, i18n:check and the tests of touched screens
- [x] #3 Branch feature/ui-copy-fe is merged into FE trungkien (no push)
- [x] #4 UCA-04..06 in plan 25 are done or moved into UXC-03..07
- [x] #5 Same business action or status uses one label from copy-labels.json on every screen (labelAlias at 0)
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

2026-12-08 ~23:00 — PAUSED on Kiên's request ("Tạm đừng"). UCA-04/05/06 were handed to agy, run one after another in worktree `D:\FPT-STUDY\10_FALL-2026\SEP490\.worktrees\panelforge-fe-uca` (branch `trungkien-uca` from trungkien f8ad66b6, node_modules is a junction to panelforge-fe/node_modules). Briefs: `.agy-briefs/agy-uca-04.md`, `agy-uca-05.md`, `agy-uca-06.md`. Input lists: `.agy-runs/uca-lists/` (jsx.txt, slashJoin.txt, longTitle.txt). Chain script: `.agy-runs/uca-chain.ps1`. Stopped during UCA-04 while agy was running tsc: uncommitted edits in that worktree (StageStackBar.tsx, dashboard.test.tsx, ContributorStudioOverview.tsx, vi/en workspace.json, vi production.json), not reviewed, nothing committed or merged. UCA-05 and UCA-06 not started. To resume: review the UCA-04 diff, then rerun the chain from uca-04 (or uca-05 if UCA-04 is accepted). Cleanup: `cmd /c rmdir` the node_modules junction first, check it is gone, and only then run `git worktree remove` in a separate step.

2026-12-08: agy làm UCA-04..06 trong FE b86f5b03 (Kiên commit). Claude đã rà toàn bộ diff: logic không đổi, thuộc tính value của option giữ nguyên, typecheck và i18n:check xanh, test của các file bị đụng đều pass. Sửa ở 1707e48e: nhãn trường subtitle lệch nghĩa (vi "Bí danh" trong khi en là "Subtitle"), nay cả hai là Vai trò/Role; regex test ContributorStudioOverview nhận cả Hoạ sĩ/Họa sĩ. Số liệu: --jsx 53→30 (số còn lại là báo nhầm), slashJoin vi 207→173, longTitle vi 74→72. Đã gỡ worktree trungkien-uca. Chưa push.
<!-- SECTION:NOTES:END -->

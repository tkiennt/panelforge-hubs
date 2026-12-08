---
id: TASK-42.4
title: >-
  [Màn 4 cấp] CTR-04. [FE] Cấp 3 Tổng quan series theo vai cho Writer, Artist,
  Letterer
status: Done
assignee:
  - '@claude-ctr-04'
created_date: '2026-12-05T08:01:44Z'
updated_date: '2026-12-05T10:41:29Z'
labels:
  - fe
  - ui
  - writer
  - artist
  - letterer
dependencies:
  - TASK-42.2
documentation:
  - docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
modified_files:
  - >-
    panelforge-fe/src/shared/features/contributor-series/ContributorSeriesOverview.tsx
  - >-
    panelforge-fe/src/shared/features/contributor-series/contributorSeriesModel.ts
  - >-
    panelforge-fe/src/shared/features/contributor-series/ContributorSeriesOverview.test.tsx
  - >-
    panelforge-fe/src/shared/features/contributor-series/contributorSeriesModel.test.ts
  - panelforge-fe/src/app/routes.tsx
  - panelforge-fe/src/app/routes.producer.test.tsx
  - panelforge-fe/src/app/legacyRedirectTargets.ts
  - panelforge-fe/src/app/legacyRedirectTargets.test.ts
  - panelforge-fe/src/roles/roles.ts
  - panelforge-fe/src/shared/features/series-reader/SeriesReaderView.tsx
  - panelforge-fe/src/shared/features/series-reader/SeriesReaderView.test.tsx
  - panelforge-fe/src/locales/vi/workspace.json
  - panelforge-fe/src/locales/en/workspace.json
parent_task_id: TASK-42
priority: high
type: feature
ordinal: 337000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Vào một series, ba vai hiện rơi thẳng vào danh sách việc: không thấy chương nào đang ở giai đoạn nào, đang chờ ai, phần của mình so với cả series. Producer và Editor đã có tổng quan series; ba vai sáng tác chưa có. Màn mới dùng chung một khung cho cả ba vai, chỉ khác một khối đặc thù: Writer "Kịch bản cần viết / nộp", Artist "Tạo hình cần vẽ" (suy từ trạng thái Bible, không phải việc được giao), Letterer "Trang cần chữ / dịch". Plan 17 §3.4, §5.3. Chờ Kiên chốt Q2, Q4.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 series/:sid/overview mở được cho Writer, Artist, Letterer với việc của tôi trong series ở trên cùng
- [x] #2 Bảng chương hiện giai đoạn, thanh phần của tôi, đang chờ công đoạn nào / ai (chỉ xem) và hạn; bấm dòng mở khung chương đúng chương
- [x] #3 Mỗi vai thấy đúng một khối đặc thù của vai mình; khối Artist không tạo hoặc đòi phân công Bible
- [x] #4 Tiến độ series theo công đoạn hiển ở chế độ chỉ xem, ẩn khi không có dữ liệu
- [x] #5 Vào series/:sid đưa ba vai tới trang theo kết quả Q2
- [x] #6 Màn Việc của tôi cấp series vẫn giữ chế độ góp ý của Writer
- [x] #7 Có test cho ba vai; chuỗi vi và en; theo DESIGN_RULES
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Sandbox panelforge-agent-ctr-04 (feature/ctr-04-fe from trungkien).

1. New `src/shared/features/contributor-series/`:
   - `contributorSeriesModel.ts` (pure): chapter rows from chapter list + series board tasks (my part StageCounts, waiting-on stage + holder names from `awaitingStageName`/current open stage, my earliest due else chapter target date); series progress by pipeline stage (grid tasks only); others' open tasks.
   - `ContributorSeriesOverview.tsx`: header (title, my role chip), "Việc của tôi trong series" via `todosFromMyWork`/`todosFromEditions` + `filterTodos({seriesId})` + `MyTodoList` (same `['me','work']` query as sidebar), role block, chapter table (row → `buildChapterProductionUrl`), "Việc của người khác" = `TaskBoardList` read-only fed by `useTaskBoardData(..., {creator:true})` (Q4, same data as series Bảng việc) + link to `work`, series progress `StageStackBar` hidden when empty.
   - Role blocks: Writer = script todos + rework count linking `my-work?view=feedback`; Artist = Bible design queue Draft/ReworkRequired (read-only, link to bible?entry=); Letterer = my lettering pages + translation pages (locked ones show the stage they wait on).
2. Routes (series level only): `overview` adds WRITER/ARTIST/LETTERER cases; `my-work` redirects W/A/L to overview keeping query, except Writer `?view=feedback` which keeps MyWorkView (buildNav href unchanged); Editor keeps MyWorkView. `read` opens for ARTIST/LETTERER with `SeriesReaderView approvedOnly`.
3. `ROLE_MANIFEST` W/A/L defaultRoute → overview; `fromChapterReader` sends A/L to `read`.
4. i18n vi+en under `workspace.contributorSeries`.
5. Tests: model unit test + view test for 3 roles + route/redirect cases. typecheck + narrow vitest only.
6. Browser check 1440 with seed writer/artist/letterer; merge into FE trungkien; report URLs to Share UI.

Adjusted during work: reader comment tools (pin button, comment column, C shortcut) are now shown only to roles PageCommentsController allows (Producer/Editor/Writer), since Q6 opens the reader to Artist/Letterer and their comment calls would 403.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Browser check 1440x900 against local API (trungkien BE), seed writer@/artist@/letterer@ on Toei / Dragonball: `series/:sid` lands on `overview` for all three; Writer block lists Ch.8 (Đã nộp, chờ duyệt) + Yêu cầu chỉnh sửa link; Artist block empty state (no Draft/Rework Bible entries in seed); Letterer block lists 7 groups (Đặt chữ / Dịch EN, locked page shows Phác thảo). `my-work?chapterId=x` → `overview?chapterId=x`; `my-work?view=feedback` keeps the Writer feedback view. Artist `read` shows only Ch.5, Ch.10 (approved), no comment tools.

Known gap for Share UI (AppShell, not edited here): the series-level sidebar badge for Việc của tôi still comes from `useLettererTodos` (letterer lots + Draft editions, one row per page state), so it reads 7 for the seed Letterer while the overview shows 11, and it ignores Artist lots. The overview uses `filterTodos(todosFromMyWork(['me','work']) + todosFromEditions(['letterer-edition-tasks']), {seriesId})`; using the same in AppShell makes the counts match.

Series overview loads others' work and progress through `useTaskBoardData(..., {creator:true})`, which also fetches translation pages per chapter; on the seed it took ~3-4 s before the 'Phần của tôi' / 'Đang chờ' columns filled (skeleton/… meanwhile).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
CTR-04 done: Cấp 3 Tổng quan series for Writer, Artist and Letterer (plan 17 §3.4, §5.3; Kiên's Q2, Q4, Q6).

What changed (FE `trungkien`, merge 6dff69dd; feat 19e04160, fix 3a21a3e4; not pushed):
- New `src/shared/features/contributor-series/ContributorSeriesOverview.tsx` + pure `contributorSeriesModel.ts`. One frame for three roles:
  - Việc của tôi trong series on top: `todosFromMyWork(['me','work'])` (+ `todosFromEditions` for Letterer) → `filterTodos({seriesId})` → `MyTodoList`.
  - One role block: Writer "Kịch bản cần viết / nộp" (script todos + Yêu cầu chỉnh sửa count linking `my-work?view=feedback`); Artist "Tạo hình cần vẽ" from Bible design-queue status Draft/ReworkRequired, read-only, links to `bible?entry=`, no assignment; Letterer "Trang cần chữ / dịch" (my Letter and translation pages per chapter, locked pages show the stage they wait on).
  - Chapter table: phase pill, my-part bar (StageMiniBar), read-only "Đang chờ" (upstream stage + holder, my turn, awaiting review, or script approval), due (my earliest, else release date); a row opens `production?chapter=`.
  - Q4: Việc của người khác reuses `TaskBoardList`, fed by `useTaskBoardData(..., {creator:true})` (same data as the series Bảng việc), read-only, plus a link to `work`. Series progress by stage (`StageStackBar`) is hidden when there are no grid cells.
  - Loading, error (retry) and empty states on every block; vi+en strings under `workspace.contributorSeries`.
- Routes (series level only): `overview` serves W/A/L; `my-work` redirects W/A/L to `overview` keeping the query, except Writer `?view=feedback`, which still renders MyWorkView (buildNav href unchanged); Editor keeps MyWorkView. `ROLE_MANIFEST` W/A/L `defaultRoute` → `overview`, so `series/:sid` lands there. `read` opens for Artist/Letterer with `SeriesReaderView approvedOnly` (ChapterApproved + published); `fromChapterReader` sends A/L to `read`. Comment tools in the reader show only for roles the API allows.

Verification: `npm run typecheck` clean. Narrow vitest: contributorSeriesModel (5), ContributorSeriesOverview (5, all three roles), routes.producer (overview for W/A/L, my-work redirect with query, Writer feedback, Editor my-work, read approvedOnly), legacyRedirectTargets, SeriesReaderView (Artist approved-only, no comments), plus buildNav/AppShell/FocusWorkspaceLayout after syncing trungkien: 150 passed. Browser at 1440 with seed writer/artist/letterer on Dragonball (notes above).

Follow-ups / risks: the sidebar series badge (AppShell, Share UI) still counts via `useLettererTodos` and does not match the overview (7 vs 11 for the seed Letterer; Artist lots not counted). The overview's task data includes per-chapter translation fetches, so the chapter columns fill after a few seconds on larger series.
<!-- SECTION:FINAL_SUMMARY:END -->

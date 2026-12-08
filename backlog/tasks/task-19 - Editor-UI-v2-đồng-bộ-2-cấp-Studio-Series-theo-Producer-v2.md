---
id: TASK-19
title: '[Editor] UI v2: đồng bộ 2 cấp Studio/Series theo Producer v2'
status: Done
assignee: []
created_date: '2026-12-02T07:05:50Z'
updated_date: '2026-12-05T08:59:49Z'
labels:
  - editor
  - fe
  - ui
dependencies:
  - TASK-18
ordinal: 119000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên 02/12: lên kế hoạch cải thiện Editor theo Producer v2. Kế hoạch: .agy-runs/editor-ref/EDITOR_UI_V2.md (vấn đề A–K đã xác minh trong code; cấu trúc 2 cấp; gom thành phần dùng chung NeedsYouPanel/SeriesCompactList/ChapterPicker/PipelineTab; 8 lượt, phân agy/Claude). Phụ thuộc: merge TASK-18 (Producer UI v2) vào trungkien trước.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
05/12 (phiên editor-final-gate nhận lượt 2–3 + note 03/12), sandbox `panelforge-agent-task-19` nhánh `feature/task-19-fe` từ trungkien 5ec57ddf. Rà code: §0-A (thanh trái trang chủ) và §0-B (tab bar trên) đã xong ở trungkien — bỏ qua.
Lượt 2 (cấp Studio, `roles/editor/views/studio/*`): (a) KPI có hình: Chờ bạn duyệt kèm vòng tròn theo loại việc (countsByKind, token editorQueueKindTokens); Thời gian duyệt TB kèm MiniBars 7 ngày (processedByDay); ô số liệu null → ẩn thay vì '—'. (b) 'Làm ngay' → NeedsYouPanel (lg 8/12, mức rose = tranh luận/chờ >48h, amber = chờ duyệt; tối đa 8 + 'Xem tất cả' → Cần duyệt); 'Tình trạng theo series' lg 4/12. (c) Thẻ series có bìa → SeriesCompactList. (d) Lịch hạn: GanttTimeline collapseUndated + highlightOverdue (đã đọc ?series=). (e) §0-I badge nhẹ: để sau nếu đụng AppShell rủi ro.
Lượt 3 (cấp Series, `roles/editor/views/series/*`, `production/*`): panel Việc chờ bạn ở series, KPI có hình, tiến độ công đoạn dùng pipelineSummary dùng chung; Nhân sự bảng tải → HBarList; Sản xuất chương ChapterCardList → ChapterPicker.
Note 03/12: chọn ScriptReviewView (`chapters/:id/script/review`) làm màn duyệt kịch bản chuẩn; tab Kịch bản ở sản xuất chương và link tổng quan series cùng dẫn về đó (hoặc ngược lại sau khi so 2 màn).
Mỗi lượt: test file liên quan + typecheck + i18n:check, commit riêng trong sandbox, không merge/push.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
02/12: Lượt 1 (gom dùng chung §4: NeedsYouPanel, InlineRetry, SeriesCompactList, ChapterPicker, PipelineTab thống nhất, StageMiniBar/pipelineSummary) merged — d6ea4c80, đã sửa theo review (stage click giữ ?stage, summary bỏ công đoạn tắt + ô huỷ, gate theo vai, copy chỉ xem). Badge sidebar nhẹ chưa làm. Kế tiếp: lượt 2 (khung + cấp Studio) và 3 (cấp Series).

03/12 (kiểm note chung #15): Editor có 2 màn kịch bản tuỳ lối vào. Hàng đợi "Việc của tôi" (`EditorStudioOverview.tsx:433`, `targetToHref` E08) mở `chapters/:id/script/review` = `ScriptReviewView`; sidebar/tổng quan series (`EditorSeriesOverview.tsx:437`) mở `production?tab=script` = `roles/editor/views/production/ScriptTab.tsx` (chỉ có link "Mở màn duyệt đầy đủ"). Cần chọn một màn chuẩn và cho hai lối vào cùng dẫn về đó (sửa `targetToHref.ts:35-39` hoặc link sidebar).

Pass 2 (shell + Studio level) committed in sandbox panelforge-agent-task-19, branch feature/task-19-fe: 2f1e4f43 feat(editor): align studio overview with producer v2 layout. The overview has KPIs with charts (QueueKindRing, MiniBars), and cards with no data are hidden. It uses the shared NeedsYouPanel 'Làm ngay' (rose when disputed or waiting more than 48h) and SeriesCompactList with an Editor attention slot (OCP prop). The schedule now has collapseUndated and highlightOverdue. Shell items A/B were already in trungkien; the lighter sidebar badge (§0-I) is deferred. Checks: typecheck, i18n:check 100%, and vitest roles/editor/views/studio + series-list all pass. NOT merged, NOT pushed; waiting for Kiên to approve.

Pass 3 (Series level), sandbox feature/task-19-fe: bc755397 feat(editor): align series overview and crew with producer v2. Series overview: compact NeedsYouPanel 'Việc chờ bạn ở series', kind ring on the waiting KPI, cards with no data hidden; stage progress comes from the task grid via buildPipelineSummary plus StageGateMarker (moved to shared, Producer uses it too), and stage names open tab=grid&stage=; overdue due dates are rose. Crew: workload is an HBarList. §3.3 ChapterPicker was already done (ChapterRail). Queue→NeedsYou mapping is shared in utils/queueNeedsYou.ts.

Note 03/12: 57d9197d fix(editor): route series pre-production links to script review. Decision: ScriptReviewView is the standard screen (it reads LastSubmittedVersion; the queue and notifications already land there). The production Script tab stays as a quick view with a link to the full review.

Checks for passes 2–3: typecheck clean, i18n:check 100%, eslint clean, vitest roles/editor/views/series + studio + producer SeriesOverviewView: 43/43. No browser check (API/FE not running; the brief only asked for tests + typecheck + i18n). NOT merged, NOT pushed. Waiting for Kiên to approve 3 commits: 2f1e4f43, bc755397, 57d9197d. Remaining: pass 4 (Review queue → agy), pass 5 (cleanup §0-K), pass 6 (Editor task board, follows Producer Kanban), §0-I lighter sidebar badge.

05/12 (Kiên: 'làm xong hết task rồi merge'). Pass 5: d7bc42cf refactor(editor): remove dead editor automation path and fill bible header (the unreachable EDITOR Automation branch in StudioOverviewView and the portal button are removed; read-only tests now use a non-Producer admin; adds the 3 missing review.scriptReview keys; Bible header shows 'N mục chờ duyệt'). Pass 4: 27f33186 feat(editor): add url filters and series lanes to review queue (Series ▸ Chương ▸ Loại selects on ?series=&chapter=&kind=, changing series clears chapter, 'Xoá lọc'; columns with several series split into collapsible lanes; wait chip amber >24h, rose >48h). Pass 6 (Editor task board) was already in trungkien: TaskBoard has viewerRole EDITOR, and the drawer has 'Mở duyệt trang'/'Mở duyệt chương'. §3.3 ChapterPicker was already done (ChapterRail).

Merged into trungkien: passes 2–3 + 57d9197d were already merged by 0f1a2f2e; passes 4–5 merged by 57dbf61f (--no-ff). Post-merge checks: typecheck clean, i18n:check 100%, vitest editor studio/series/ScriptReview + StudioOverviewView + MemberSeriesPortal + producer SeriesOverviewView 80/80. Not pushed. Worktree panelforge-agent-task-19 removed (junction rmdir first) and feature/task-19-fe deleted; the generated note/ copy is left in that folder.

Not done: §0-I lighter sidebar badge. AppShell needs translation and change-request items so the badge matches the 'Cần duyệt' screen; a lighter FE query would make the counts disagree. Those queries share cache keys with the Editor screens, so there is no duplicate fetch on those pages. A real fix needs a BE count endpoint for the editor dashboard; until then, keep it as is.

Pass 7 (single test run) on trungkien 57dbf61f: src/roles/editor (all) + producer SeriesOverviewView/ProducerStudioOverview + shared needs-you, series-list, production, task-board, StudioOverviewView, studio-overview: 47 files, 389/389 pass, no fixes needed. The plan has no pass 8 (the table ends at 7). TASK-19 closed; ReviewView/TaskGridBoard (TASK-16.13) untouched.
<!-- SECTION:NOTES:END -->

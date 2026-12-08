---
id: TASK-14.7
title: '[SFX] SFXT-R1. [BE+FE] Kiểm SFX khi nộp trang và lọc Chỉ SFX cho Editor'
status: Done
assignee: []
created_date: '2026-12-03T04:15:52Z'
updated_date: '2026-12-05T09:22:55Z'
labels:
  - letterer
  - editor
  - sfx
dependencies:
  - TASK-14.2
  - TASK-14.3
references:
  - panelforge-hub/docs/note/plans/14_SFX_TOOL_PLAN.md
parent_task_id: TASK-14
priority: medium
type: feature
ordinal: 161000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Lỗi hình thức của SFX (chạm sát mép khung mà không đè, chú thích đè vùng cấm) hiện lọt qua duyệt. Editor cũng khó soát riêng SFX trên trang dày chữ. Không thêm trạng thái mới: luật gắn vào cổng nộp trang chữ và nộp trang dịch đang có. Plan 14_SFX_TOOL_PLAN.md §3.4.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Nộp trang chữ trả cảnh báo (không chặn) khi hộp bao SFX cách mép khung 0 < d < 6px
- [x] #2 Nộp trang dịch bị chặn khi chú thích đè vùng cấm hoặc quá 40 ký tự
- [x] #3 Màn duyệt trang của Editor có bộ lọc Chỉ SFX làm nổi các SFX trên trang
- [x] #4 Không đổi state machine nào; có xUnit cho luật và Vitest cho bộ lọc
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-05 verify. Code delivered on 2026-12-03, never logged here.
- #1 BE done: 643ad9fa adds SFX_NEAR_PANEL_EDGE (LetteringWarningRules, 0 < gap < 6px, SOUND_EFFECT only, panel rects from LetteringPageAnalysis); it is a warning, not in SubmissionBlockReason, so it does not block. Test SfxNearPanelEdgeTests. LEFT OPEN: the original-language lettering desk (LetteringWorkspace / shared/features/lettering) does not render snapshot warnings at all, and the lettering submit does not return warnings, so the letterer never sees this warning. Only TranslationDeskView lists per-element warnings (translated pages). Remaining work is FE: show the SFX_NEAR_PANEL_EDGE message on the lettering desk (per element or before submitting).
- #2 done: EditionWorkGuard blocks page-translation submit when a gloss is longer than Page.MaxGlossLength (40) or overlaps a keep-out zone (SubmitPageTranslationCommand passes SfxGloss.ZonesAsync); 808d2e2f, tests SfxGlossTests (Gloss_LongerThan40_IsRejected, Submission_IsBlocked_WhenGlossOverlapsKeepOutZone).
- #3 done: FE ecb20565 'Chỉ SFX' filter + SfxHighlightOverlay in editor ChapterReviewTab, vi/en key; on trungkien-ui-fix-0512.
- #4: no state machine changed; xUnit SfxNearPanelEdge|SfxGloss 13/13 pass, Vitest SfxHighlightOverlay 1/1 pass.

2026-12-05 #1 FE done: 3d8d0389 feat(letterer): warn when an SFX sits just inside a panel edge, merged into trungkien-ui-fix-0512 as 6f8072cf (not into trungkien, Kien reviews first). New src/shared/lib/lettering/sfxEdge.ts mirrors BE NearEdgeGap (0 < gap < 6px from the panel in element.panelId, SOUND_EFFECT only). The letterer property panel shows an amber note (sfx-edge-callout) for the selected SFX. Submitting a page with such SFX still succeeds, but the success toast becomes a warning with the count (useLetterCellActions noticeAfterSubmit). New vi/en keys production.lettererProps.sfxNearEdge and sfxNearEdgeAfterSubmit. Checks: typecheck OK, eslint on changed files OK, vitest sfxEdge + LettererPropertyPanel 10/10 and LettererDeskView 14/14. Not checked by hand in the browser.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
SFX review checks are done without any new state. BE: SFX_NEAR_PANEL_EDGE warns when an SFX sits 0 < d < 6px inside a panel edge (643ad9fa, SfxNearPanelEdgeTests). Page-translation submit is blocked when a gloss is over 40 characters or overlaps a keep-out zone (808d2e2f, SfxGlossTests). FE: the lettering desk shows the near-edge warning for the selected SFX, and submitting still succeeds but warns with a count (3d8d0389, merged into trungkien-ui-fix-0512 as 6f8072cf). The Editor gets a "Chỉ SFX" filter on the review screen (ecb20565). Tests: xUnit 13/13, Vitest 1/1 + 10/10 + 14/14 (2026-12-05).
<!-- SECTION:FINAL_SUMMARY:END -->

---
id: TASK-58.3
title: >-
  [UI chung] UXC-03. [FE] Chữ và khối trùng ở Tổng quan của người đóng góp (đi
  cùng VHC-04)
status: Done
assignee:
  - '@codex'
created_date: '2026-12-08T04:50:09Z'
updated_date: '2026-12-10T09:20:54Z'
labels:
  - ui
  - copy
  - frontend
dependencies:
  - TASK-58.1
references:
  - TASK-57.4
documentation:
  - panelforge-hub/docs/note/plans/21_UI_COPY_SKILL_REFACTOR_PLAN.md
  - panelforge-hub/docs/note/plans/20_VISUAL_HIERARCHY_CONTRAST_PLAN.md
parent_task_id: TASK-58
priority: medium
type: enhancement
ordinal: 409000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kiên's screenshot of the Writer's series overview shows the problem. The same task appears in three blocks, with three labels for one action ("Mở trình soạn kịch bản" as an underlined link, "Làm tiếp", "Viết"). Titles read "Việc của tôi trong series" and "Kịch bản cần viết / nộp". A note, "chỉ xem, hạn gần trước", sits inside a title, and every row says "Chưa có hạn".

These screens are the VHC-04 pilot (TASK-57.4): the contributor studio overview, the series overview for Writer/Artist/Letterer, and My Work. The VHC-04 owner does this copy work in the same commit, so the files are edited once, and Kiên reviews the screenshots together.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Each task shows in one block only (with plan 20 Q3, which merges them into a 'Tới lượt bạn' card)
- [x] #2 One action uses one canonical label key on all three screens, and the main action is a button
- [x] #3 Section titles and table headers follow the ux-microcopy rules (no repeated context, no '/', no notes in titles, counts in Badge, empty cells '—')
- [x] #4 Skill pass done (plan 21 §2.3) with before/after screenshots at 1440 and 390, shared with VHC-04, and a row in plan 21 §3.3
- [x] #5 Text-based tests updated; i18n:check, typecheck, copy:check pass
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Đợt 2: dùng cùng danh sách việc theo phạm vi ở tài khoản, Studio và Series. Đưa danh sách trước thống kê ở 390 px, gộp việc dịch và Bible vào danh sách chính, giữ đường xem chương/feedback cho mục tham chiếu và tránh CTA trùng. So số theo cùng bộ lọc, kiểm tên và đích của CTA bằng Chromium cho Writer, Artist và Letterer. Chạy các suite frontend trực tiếp liên quan.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đợt 2 đã xác minh 9 màn Chromium 390×844: Writer 2 kịch bản (phản hồi QA), Artist 2 mục Bible từ PostgreSQL QA, Letterer 1 lô chữ + 1 ấn bản EN (phản hồi QA). Mỗi vai 2→2→2, một CTA chính cho mỗi mục, nút đầu ở y≤489 px. Đã kiểm đích bàn viết, workbench theo revision và bàn dịch EN. Hạng mục ảnh 1440/390 trước–sau và rà lời văn toàn bộ của task vẫn mở.

Hoan tat kiem tra: typecheck, i18n:check (16623 keys), copy:check (0 loi cung) va 29/29 vitest (ContributorSeriesOverview, MyWorkHubView, ContributorStudioOverview) dat. Da cap nhat bang §3.3 trong plan 21 dung anh 1440/390 chung voi VHC-04.
<!-- SECTION:NOTES:END -->

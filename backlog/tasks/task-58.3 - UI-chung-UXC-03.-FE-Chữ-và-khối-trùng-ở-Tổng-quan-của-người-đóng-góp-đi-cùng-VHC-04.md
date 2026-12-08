---
id: TASK-58.3
title: >-
  [UI chung] UXC-03. [FE] Chữ và khối trùng ở Tổng quan của người đóng góp (đi
  cùng VHC-04)
status: To Do
assignee: []
created_date: '2026-12-08T04:50:09Z'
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
- [ ] #1 Each task shows in one block only (with plan 20 Q3, which merges them into a 'Tới lượt bạn' card)
- [ ] #2 One action uses one canonical label key on all three screens, and the main action is a button
- [ ] #3 Section titles and table headers follow the ux-microcopy rules (no repeated context, no '/', no notes in titles, counts in Badge, empty cells '—')
- [ ] #4 Skill pass done (plan 21 §2.3) with before/after screenshots at 1440 and 390, shared with VHC-04, and a row in plan 21 §3.3
- [ ] #5 Text-based tests updated; i18n:check, typecheck, copy:check pass
<!-- AC:END -->

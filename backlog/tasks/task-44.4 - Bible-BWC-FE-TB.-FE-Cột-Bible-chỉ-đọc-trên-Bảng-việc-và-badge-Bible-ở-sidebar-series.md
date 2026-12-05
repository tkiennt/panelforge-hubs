---
id: TASK-44.4
title: >-
  [Bible] BWC-FE-TB. [FE] Cột Bible chỉ đọc trên Bảng việc và badge Bible ở
  sidebar series
status: To Do
assignee: []
created_date: '2026-12-05T08:05:12Z'
updated_date: '2026-12-05T09:04:01Z'
labels:
  - bible
  - fe
  - task-board
dependencies:
  - TASK-44.1
documentation:
  - panelforge-hub/docs/note/plans/18_BIBLE_WORK_CELLS_PLAN.md
parent_task_id: TASK-44
priority: medium
type: feature
ordinal: 347000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The task board only shows V3 grid cells and edition translation pages, so before Gate 1 the board is nearly empty even though the Bible is what is blocking. Add a read-only Bible column fed by the BWC-BE work cells (plan 18 §5):
- Lanes by state: Draft → todo, Rework → fix, ConceptSubmitted → review, GateBlock → waiting.
- No assign actions.
- Clicking a card opens the Bible entry or the chapter's Pre-production tab.

The Bible badge in the series sidebar uses the same source. Depends on BWC-BE.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The task board has a Bible column, and its cards land in the right lane for their Bible state
- [ ] #2 Bible cards have no assign/reassign action, and the assign rules never treat them as grid cells
- [ ] #3 The who=me and who=others filters and the series filter work for Bible cards
- [ ] #4 The Bible badge in the series sidebar matches the number of the caller's own Bible cards
- [ ] #5 Vitest for taskBoardModel, useTaskBoardData and the assign rules covers Bible cards
<!-- AC:END -->

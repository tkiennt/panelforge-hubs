---
id: TASK-44.2
title: BWC-BE-MW. [BE] Việc của tôi xuyên studio trả kèm ô việc Bible
status: To Do
assignee: []
created_date: '2026-12-05T08:05:10Z'
labels:
  - bible
  - be
  - my-work
dependencies:
  - TASK-44.1
documentation:
  - panelforge-hub/docs/note/plans/18_BIBLE_WORK_CELLS_PLAN.md
parent_task_id: TASK-44
priority: medium
type: feature
ordinal: 345000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
`GET /api/me/work` currently returns only V3 grid lots, the Editor's review queue, and the Writer's script chapters. People whose only work is Bible work (an Artist drawing concepts before Gate 1) see an empty screen. Add the optional field `bibleCells` (only cells that are "mine") to each studio, using the BWC-BE query once for all of the user's series. Adding it must not break existing clients. Depends on BWC-BE (query and DTO).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Each studio in /api/me/work has bibleCells with the caller's own cells; old clients that do not read this field keep working
- [ ] #2 A studio where the user has only Bible work is still returned
- [ ] #3 The number of DB queries does not grow with the number of series (one batch call for all series)
- [ ] #4 Narrow unit test for GetMyWork covering the Artist with only Bible work and the Editor who drew the concept
<!-- AC:END -->

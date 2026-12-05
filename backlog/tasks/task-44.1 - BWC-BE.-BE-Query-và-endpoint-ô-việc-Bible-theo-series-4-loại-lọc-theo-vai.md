---
id: TASK-44.1
title: BWC-BE. [BE] Query và endpoint ô việc Bible theo series (4 loại, lọc theo vai)
status: To Do
assignee: []
created_date: '2026-12-05T08:05:06Z'
labels:
  - bible
  - be
dependencies: []
documentation:
  - panelforge-hub/docs/note/plans/18_BIBLE_WORK_CELLS_PLAN.md
parent_task_id: TASK-44
priority: medium
type: feature
ordinal: 344000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Every work surface needs one source of Bible work cells, so the counts on every screen match. Plan 18 §3 defines 4 kinds (ArtistDesign, EditorLock, WriterComplete, GateBlock), and §4 proposes the DTO and the endpoint `GET /api/series/{seriesId}/bible/work-cells?mine=`. The query must take a list of series so that BWC-BE-MW can call it once for the cross-studio My Work. The artist desk (TASK-41.3) still uses `design-queue`, so its contract must stay the same. Wait for Kiên's decision on Q-a (the "người phụ trách" field) before writing the "mine" rule for ArtistDesign. When done, write the API contract (route, DTO, sample JSON) into the implementation notes for the FE.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 The endpoint returns cells of all 4 kinds following the rules in plan 18 §3, for Character/Location/Prop entries
- [ ] #2 Crowd entries and chapters already frozen produce no cells
- [ ] #3 An Editor who drew the concept does not get EditorLock as their own work, unless the series allows solo creator review
- [ ] #4 mine=true returns only cells the caller's series role can act on; a non-member of the series gets 403/404
- [ ] #5 The existing design-queue response is unchanged (regression test)
- [ ] #6 Narrow unit tests for each kind and each edge case above pass; the API contract is written in the task notes
<!-- AC:END -->

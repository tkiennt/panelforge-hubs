---
id: TASK-44
title: >-
  [Bible] BWC. Ô việc Series Bible suy ra từ trạng thái cho Artist, Editor,
  Writer, Producer
status: To Do
assignee: []
created_date: '2026-12-05T08:04:36Z'
updated_date: '2026-12-06T06:56:37Z'
labels:
  - bible
  - my-work
  - task-board
dependencies: []
references:
  - TASK-41
documentation:
  - panelforge-hub/docs/note/plans/18_BIBLE_WORK_CELLS_PLAN.md
  - panelforge-hub/docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
  - panelforge-hub/docs/note/plans/15_CHARACTER_ERA_PLAN.md
  - panelforge-hub/docs/V2.6/PANELFORGE_MASTER_SPECIFICATION_V2_6.md
priority: medium
type: feature
ordinal: 342000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Bible work only shows up when someone opens the Series Bible screen or gets a notification:
- An Artist has no Bible items in cross-studio "Việc của tôi" or on the task board.
- An Editor has no "Chờ khoá Canon" queue anywhere.
- Draft entries auto-created from the script, which the Writer must complete, appear nowhere except the Gate.
- The Producer can only see Gate 1 blocked by the Bible one chapter at a time.

So Bible work gets overlooked, and Gate 1 stalls without anyone knowing whose turn it is.

Direction approved by Kiên (2026-12-05):
- No formal Bible assignment, no new assignment entity, no state-machine change. The V3 grid stays for production after Gate 1 only.
- Work cells are derived from Bible state, for every entry (Character / Location / Prop), not only eras.
- 4 kinds:
  - Artist "Cần vẽ concept" (Draft / ReworkRequired).
  - Editor "Chờ khoá Canon" (ConceptSubmitted; the person who drew it does not see it, Q20).
  - Writer "Hoàn thiện mục nháp" (IsStub, not crowd).
  - Producer "Bible chặn Gate 1" per chapter.
- One source feeds "Việc của tôi" (series and cross-studio), the task board, and the sidebar badge, so counts match.
- Reuse the design queue from TASK-41.3 and the Pre-production era list from TASK-41.4.

Plan, proposed API/DTO, waves, risks and open questions (Q-a…Q-e, including the display-only "người phụ trách" field): plan 18.

Related: the plan 17 / CTR work, run in a separate session, is changing MyWorkView and MyWorkHubView at the same time, so the FE part must coordinate with it.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Kiên has decided Q-a…Q-e in plan 18 and the decisions are recorded in the plan
- [x] #2 Artist, Editor, Writer and Producer each see their Bible work (by the 4 kinds in plan 18) in "Việc của tôi" at series and cross-studio level
- [x] #3 Bible cards on the task board are read-only, cannot be assigned, and open the right Bible entry or chapter
- [x] #4 The Bible count matches across the sidebar badge, Việc của tôi, the task board, and Pre-production for the same series
- [ ] #5 No new assignment entity, no new state or role; the design-queue API used by the artist desk keeps its contract
- [ ] #6 Subtasks BWC-BE, BWC-BE-MW, BWC-FE-MW, BWC-FE-TB and BWC-QA are Done
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-06 FE xong 44.3 (`55c08550`), 44.4 (`f9e25a3b`), 44.7 (`b507386c`); 44.5 có test đối chiếu tự động (`ec519da6`), còn chạy tay 4 vai trên local.
<!-- SECTION:NOTES:END -->

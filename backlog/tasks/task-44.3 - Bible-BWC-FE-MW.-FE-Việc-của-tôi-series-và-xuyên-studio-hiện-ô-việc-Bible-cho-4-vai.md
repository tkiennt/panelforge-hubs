---
id: TASK-44.3
title: >-
  [Bible] BWC-FE-MW. [FE] Việc của tôi (series và xuyên studio) hiện ô việc
  Bible cho 4 vai
status: To Do
assignee: []
created_date: '2026-12-05T08:05:11Z'
updated_date: '2026-12-05T09:03:58Z'
labels:
  - bible
  - fe
  - my-work
dependencies:
  - TASK-44.1
  - TASK-44.2
documentation:
  - panelforge-hub/docs/note/plans/18_BIBLE_WORK_CELLS_PLAN.md
  - panelforge-hub/docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
parent_task_id: TASK-44
priority: medium
type: feature
ordinal: 346000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Series-level "Việc của tôi" today calls design-queue itself and filters on the client. It has no "Chờ khoá Canon" block for the Editor, and does not show the draft entries the Writer must complete. The cross-studio page has no Bible items at all. Switch both screens to the work cells from BWC-BE / BWC-BE-MW, following plan 18 §5.

Coordinate with plan 17 (CTR), which is shrinking MyWorkView and building a shared `myTodos` normalizer. Do not work in parallel on the same files: either plug into `myTodos` after CTR lands, or agree with the CTR session.

New strings need both vi and en.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Artist sees "Cần vẽ concept" (rework first, with the reason); Editor sees "Chờ khoá Canon"; Writer sees "Hoàn thiện mục nháp", at both series and cross-studio level
- [ ] #2 Each Bible row has a "Bible" chip, has no assignee or due date of its own, and opens the right entry/revision in the Bible
- [ ] #3 The list refreshes after concept submit, lock, rework request, and draft creation
- [ ] #4 Vitest for MyWorkView and MyWorkHubView covers the 3 roles; new strings have both vi and en
<!-- AC:END -->

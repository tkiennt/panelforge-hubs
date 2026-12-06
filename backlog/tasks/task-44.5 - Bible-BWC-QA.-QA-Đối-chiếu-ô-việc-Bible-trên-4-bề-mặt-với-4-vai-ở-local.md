---
id: TASK-44.5
title: '[Bible] BWC-QA. [QA] Đối chiếu ô việc Bible trên 4 bề mặt với 4 vai ở local'
status: In Progress
assignee: []
created_date: '2026-12-05T08:05:14Z'
updated_date: '2026-12-06T06:56:37Z'
labels:
  - bible
  - qa
dependencies:
  - TASK-44.3
  - TASK-44.4
documentation:
  - panelforge-hub/docs/note/plans/18_BIBLE_WORK_CELLS_PLAN.md
parent_task_id: TASK-44
priority: medium
type: task
ordinal: 348000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Each subtask has its own tests, but the value of the feature is that counts and click targets agree across surfaces and across roles. Run by hand on local with the seed accounts (DevUserSeeder) on a series that has a chapter in Pre-production. Move one entry through the whole cycle: Writer creates a draft → Artist submits a concept → Editor requests rework → Artist resubmits → Editor locks. Compare surfaces after each step. Depends on BWC-FE-MW and BWC-FE-TB.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 After each step of the cycle, the sidebar badge, Việc của tôi (series and cross-studio), the task board and Pre-production show the same number for the right role
- [ ] #2 Clicking a cell from each surface opens the right entry/revision or chapter
- [ ] #3 An Editor who drew the concept does not see it as their own work; a Producer has view-only access
- [x] #4 Results and any defects are recorded in the task notes; defects become new subtasks
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-06 FE `ec519da6` test(bible): bảng test src/shared/lib/bibleCountConsistency.test.ts đi qua vòng nháp → nộp → trả sửa → nộp lại → khoá cho Writer/Artist/Editor/Producer, so số đếm badge sidebar = Việc của tôi = bộ lọc 'Của tôi' trên Bảng việc, so href bấm từ Việc của tôi và Bảng việc, kiểm tra Producer không gán được thẻ Bible và Editor tự vẽ concept không thấy là việc của mình (theo isMine BE trả). Lỗi tìm được và đã sửa: Bảng việc tính GateBlock là 'của tôi' còn badge/Việc của tôi thì không → dùng chung isMyBibleTodoCell. Còn lại: chạy tay trên local với tài khoản DevUserSeeder (AC #1–#3) và đối chiếu Tiền kỳ; phiên cloud không có DB nên chưa chạy được.
<!-- SECTION:NOTES:END -->

---
id: TASK-87.6
title: F6. Bỏ nhánh "Gỡ khoá duyệt" không bao giờ hiện trên thẻ việc
status: To Do
assignee: []
created_date: '2026-12-14T07:08:28Z'
labels:
  - v3
  - v3-fix
  - fe
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/31_V3_UNHAPPY_CASE_PLAN.md
parent_task_id: TASK-87
priority: low
type: chore
ordinal: 509000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Trong TaskGridWorkCards của FE có một nhánh thứ hai hiện nút "Gỡ khoá duyệt" với điều kiện tự mâu thuẫn, nên nút không bao giờ hiện. Nút gỡ khoá thật cho Producer vẫn hoạt động ở nhánh thứ nhất. Đây là code chết gây hiểu nhầm khi đọc.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Nhánh điều kiện tự mâu thuẫn được gỡ
- [ ] #2 Producer vẫn thấy và dùng được nút Gỡ khoá duyệt khi ô đang do Editor khác duyệt
- [ ] #3 Test của TaskGridWorkCards xanh
<!-- AC:END -->

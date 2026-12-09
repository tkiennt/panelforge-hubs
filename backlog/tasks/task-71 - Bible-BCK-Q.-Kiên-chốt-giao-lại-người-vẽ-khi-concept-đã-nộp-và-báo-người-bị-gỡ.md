---
id: TASK-71
title: >-
  [Bible] BCK-Q. Kiên chốt: giao lại người vẽ khi concept đã nộp và báo người bị
  gỡ
status: To Do
assignee: []
created_date: '2026-12-09T06:08:05Z'
labels:
  - bible
  - decision
dependencies: []
references:
  - TASK-70
  - TASK-44
documentation:
  - panelforge-hub/docs/note/plans/18_BIBLE_WORK_CELLS_PLAN.md
priority: low
type: task
ordinal: 435000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Rà soát TASK-70 thấy vài chỗ giao người vẽ Bible (Q-a) chưa có quy tắc, cần Kiên chốt trước khi sửa vì đổi hành vi giao việc:
(a) Editor giao lại cả mục cho Artist B trong khi thời kỳ đang ConceptSubmitted do Artist A nộp. Nếu sau đó có yêu cầu vẽ lại, thông báo vẽ lại gửi A (người nộp), còn ô việc "Cần vẽ lại" thuộc B (người được giao) và A nộp lại sẽ bị 403. Đề xuất: thông báo vẽ lại gửi người đang được giao nếu có, không thì người nộp.
(b) Giao lại hoặc bỏ giao không báo người bị gỡ; lịch sử chỉ nằm ở AuditLog, giao diện không hiện. Đề xuất: báo người bị gỡ, lịch sử để ở AuditLog như hiện tại.
(c) Artist được giao rời Series thì không ai nộp được tới khi Editor giao lại, ô việc vẫn đứng tên người đó. Đề xuất: coi như chưa giao khi người được giao không còn là Artist của Series.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Kiên chốt (a), (b), (c) và quyết định được ghi vào plan 18 §8
- [ ] #2 Code theo quyết định, có test hẹp cho từng mục
- [ ] #3 Ô việc, thông báo và quyền nộp concept khớp nhau cho người được giao sau mỗi lần giao lại
<!-- AC:END -->

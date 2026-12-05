---
id: TASK-2
title: '[Producer] Duyệt và bàn giao chương'
status: In Progress
assignee: []
created_date: '2026-11-29T06:47:26Z'
updated_date: '2026-12-05T08:46:08Z'
labels:
  - producer
  - chapter-handoff
dependencies: []
references:
  - handoff/producer-artist-agy-prompt.md
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
priority: high
ordinal: 8000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Chương hiện không tới được bước bàn giao: FE mất nút Duyệt chương, Publisher thấy chương chưa bàn giao, thông báo gửi sớm (B1–B4).
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
B1–B3 đạt (BE 343a9319, FE 634dbb72). Còn B4: chưa có kết quả chạy tay đầu-cuối.

IMP-6.1/6.2 mở rộng bàn giao edition thuộc TASK-16 và chờ TASK-16.3. TASK-2 và TASK-2.4 giữ phạm vi bàn giao chương hiện tại.
<!-- SECTION:NOTES:END -->

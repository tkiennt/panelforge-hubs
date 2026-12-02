---
id: TASK-22.2
title: ASG-07. Chặn giao việc sản xuất trước Gate 1 trên lưới V3
status: To Do
assignee: []
created_date: '2026-12-02T17:50:50Z'
labels:
  - assignment
dependencies: []
documentation:
  - docs/note/plans/03_ASSIGNMENT_PLAN.md
parent_task_id: TASK-22
priority: high
type: bug
ordinal: 133000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Plan ASG-07 yêu cầu chặn việc sản xuất trước Gate 1 nhưng lưới V3 vẫn giao được lô trên chương chưa bắt đầu sản xuất. Quyết định A10 (2026-12-03): chặn, và không có kế hoạch nháp. Gate 1 là cửa duy nhất để giao việc lần đầu, nên mọi quy tắc chia việc chỉ cần kiểm ở một chỗ.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Giao lô trên chương chưa qua Gate 1 trả 409 với lý do chương chưa bắt đầu sản xuất (kể cả dryRun)
- [ ] #2 Lưới và bảng Phân công của chương chưa qua Gate 1 chỉ xem, ẩn thao tác giao và hiện gợi ý chờ Bắt đầu sản xuất
- [ ] #3 Sau Gate 1 giao lô bình thường
- [ ] #4 Có test BE cho cả hai trường hợp
<!-- AC:END -->

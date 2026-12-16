---
id: TASK-90.23
title: RDS-22a. Diễn tập đổi bộ UI chỉ bằng file token
status: To Do
assignee: []
created_date: '2026-12-14T07:14:26Z'
updated_date: '2026-12-16T05:52:56Z'
labels:
  - v3
  - RDS
  - fe
  - qa
  - hold
milestone: m-0
dependencies:
  - TASK-90.21
  - TASK-90.22
  - TASK-90.35
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: medium
type: task
ordinal: 547000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Mục tiêu của RDS là lần đổi bộ UI sau chỉ cần thay file token và ruột primitive. Cần một lần diễn tập để chứng minh điều đó trước khi đóng v3, thay vì tin vào kiến trúc trên giấy.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Thêm một bộ token thử (ví dụ tương phản cao) chỉ bằng file trong styles/themes
- [ ] #2 Không phải sửa file màn nào
- [ ] #3 Test so ảnh với bộ thử chỉ khác màu, không khác bố cục
- [ ] #4 contrast.test xanh trên bộ thử
- [ ] #5 Ghi kết quả và thời gian làm vào plan 33
<!-- AC:END -->

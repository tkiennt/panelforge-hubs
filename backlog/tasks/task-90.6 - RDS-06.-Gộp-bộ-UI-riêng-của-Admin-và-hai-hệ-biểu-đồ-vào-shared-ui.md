---
id: TASK-90.6
title: RDS-06. Gộp bộ UI riêng của Admin và hai hệ biểu đồ vào shared/ui
status: To Do
assignee: []
created_date: '2026-12-14T07:12:36Z'
labels:
  - v3
  - RDS
  - fe
milestone: m-0
dependencies:
  - TASK-90.5
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: medium
type: chore
ordinal: 530000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Admin có bộ primitive và token riêng (AdminUi 406 dòng, DetailUi, ResourceUi, --color-admin-*), và app có hai hệ biểu đồ song song (Recharts và SVG tự vẽ). Mỗi bộ riêng là một chỗ phải đổi thêm khi đổi bản sắc.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Màn Admin chỉ dùng primitive của shared/ui; không còn AdminUi, DetailUi, ResourceUi
- [ ] #2 Không còn token --color-admin-*
- [ ] #3 Biểu đồ dùng một hệ duy nhất, màu lấy từ token
- [ ] #4 Test Admin xanh
<!-- AC:END -->

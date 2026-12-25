---
id: TASK-97.5
title: PLR-5. [QA] Dữ liệu demo và nghiệm thu từng vai theo luồng V3
status: To Do
assignee: []
created_date: '2026-12-25T07:35:26Z'
labels:
  - v3
  - PLR
  - qa
dependencies:
  - TASK-97.1
  - TASK-97.2
  - TASK-97.3
  - TASK-97.4
documentation:
  - docs/note/plans/29_DEMO_DASHBOARD_SEED_PLAN.md
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-97
priority: medium
type: task
ordinal: 605000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Phần còn lại của plan 29 và các mục RDS-V có mã nhưng chưa ai nghiệm thu theo vai (V30–V32, V41, V42, V50). Làm sau khi PLR-1 tới PLR-4 đã gộp, để không nghiệm thu hai lần. Chỉ bù dữ liệu ở chỗ nhìn thấy trống khi mở màn.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Có bảng đạt/lỗi cho dashboard của từng vai, kèm chỗ còn trống (DSD-13)
- [ ] #2 Dữ liệu bù chỉ nằm trong công cụ DemoSeed; chạy hai lần không đổi sổ Ví, có một test (DSD-12)
- [ ] #3 RDS-V30, V31, V32, V41, V42, V50 có kết luận đạt hoặc lỗi theo từng vai
- [ ] #4 Số việc của cùng một người khớp giữa Việc của tôi, Tổng quan Studio và Tổng quan Series
<!-- AC:END -->

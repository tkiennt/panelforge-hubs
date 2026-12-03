---
id: TASK-26.6
title: SUI-06. Thay markup lặp nhỏ trong role views bằng primitive
status: To Do
assignee: []
created_date: '2026-12-03T04:10:09Z'
labels:
  - frontend
  - SUI
dependencies:
  - TASK-26.2
  - TASK-26.3
  - TASK-26.4
documentation:
  - docs/note/plans/13_SHARED_UI_CONSOLIDATION_PLAN.md
parent_task_id: TASK-26
priority: medium
type: enhancement
ordinal: 152000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Role views tự dựng lại các mẩu nhỏ đã có primitive: 18 chỗ tự tính chữ cái đầu (có AvatarInitials/extractInitials), ~12 thanh tiến độ (có ProgressBar), 15 ô tìm kiếm (có SearchInput), 179 spinner, 42 skeleton, ~60 empty state, 67 pill + 5 badge cục bộ. Vị trí cụ thể ở plan 13 §2 (P3–P6, P11–P13). Làm theo role, mỗi commit ≤10 file; ô tìm kiếm trên sidebar Artist phải dùng token `--sb-*`, không đè class lên `.pf-sidebar`. Cần SUI-02 (Badge), SUI-03 (EmptyState/Skeleton), SUI-04 (Spinner) xong trước.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Không còn chỗ tự tính chữ cái đầu ngoài extractInitials
- [ ] #2 Thanh tiến độ, ô tìm kiếm, spinner, skeleton, empty state, pill trạng thái trong roles/* và shared/features dùng primitive tương ứng
- [ ] #3 Giao diện và hành vi màn hình không đổi ngoài chuẩn hoá cỡ/màu
- [ ] #4 Theme sidebar (paper, ink, ocean, plum) vẫn đúng ở thanh Artist
- [ ] #5 Test của từng view bị sửa và typecheck xanh
<!-- AC:END -->

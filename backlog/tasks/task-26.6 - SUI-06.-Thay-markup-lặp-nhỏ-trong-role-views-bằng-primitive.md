---
id: TASK-26.6
title: SUI-06. Thay markup lặp nhỏ trong role views bằng primitive
status: In Progress
assignee: []
created_date: '2026-12-03T04:10:09Z'
updated_date: '2026-12-05T07:46:27Z'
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

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Đối chiếu code trungkien 2026-12-05 (session khác làm, đã merge, chưa push). Role đã thay spinner/skeleton/progress/search/badge/avatar bằng primitive: producer `14f8676c`, editor `a9e19a27`, writer `3922d56e`, artist `dfbc1695`, admin `23238f46`, reader `b356264f`, publisher `6b00e146` + `33637dc7` (merge `bd619897`). `<Spinner>` đang dùng 68 chỗ.

Còn lại (đếm Loader2 animate-spin ngoài shared/ui, không tính test): shared/features 89, guest 6, shared/views 4, shared/components 4, editor 3, writer 3, app 3, artist 2; letterer, admin, producer, publisher, reader = 0. Phần lớn còn lại nằm ở shared/features → làm theo feature (task-board, collaboration, series-bible, production...). AC chưa tick: cần kiểm từng mục (initials, empty state, pill) trên phần còn lại.
<!-- SECTION:NOTES:END -->

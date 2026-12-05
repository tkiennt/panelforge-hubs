---
id: TASK-42.5
title: >-
  [Màn 4 cấp] CTR-05. [FE] Cấp 4 khung chương chung cho ba vai, có đường về từ
  mọi bàn
status: To Do
assignee: []
created_date: '2026-12-05T08:01:45Z'
updated_date: '2026-12-05T09:03:25Z'
labels:
  - fe
  - ui
  - writer
  - artist
  - letterer
dependencies:
  - TASK-42.2
documentation:
  - docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
parent_task_id: TASK-42
priority: medium
type: enhancement
ordinal: 338000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Cấp chương đang có hai khuôn khác nhau (một cho Writer/Artist, một cho Letterer) và một khuôn thứ ba nghi là mã chết, nên cùng một thao tác hiện khác nhau giữa các vai và sửa một chỗ phải sửa ba chỗ. Bàn làm việc mở từ thông báo không có đường về đúng chương. Plan 17 §3.5, §5.4: một khung với tab Việc của tôi (theo vai), Bản dịch (Letterer), Lưới chương (ô người khác chỉ xem), Kịch bản, Tiến độ, Đọc.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Writer, Artist, Letterer dùng cùng một khung chương; khác biệt giữa vai nằm ở cấu hình vai
- [ ] #2 Tab Việc của tôi chỉ có hành động trên ô của mình; tab Lưới chương hiện ô người khác ở chế độ chỉ xem
- [ ] #3 Letterer có tab Bản dịch với lý do khoá trang (chờ Pencil, chờ Letter gốc)
- [ ] #4 Bàn viết, bàn vẽ, bàn chữ, bàn dịch có nút quay về đúng chương và tab, kể cả khi mở thẳng từ thông báo
- [ ] #5 Test hiện có của khung chương Letterer vẫn đạt sau khi chuyển sang khung chung
- [ ] #6 Khuôn không còn nơi dùng được xác minh và gỡ cùng test của nó
- [ ] #7 Chuỗi vi và en; theo DESIGN_RULES
<!-- AC:END -->

---
id: TASK-97.2
title: PLR-2. [FE] Producer lưu trữ và khôi phục chương, cảnh báo số trang ở Gate 3
status: To Do
assignee: []
created_date: '2026-12-25T07:35:15Z'
labels:
  - v3
  - PLR
  - fe
  - producer
dependencies: []
documentation:
  - docs/note/plans/06_RELEASE_PLAN.md
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-97
priority: high
type: feature
ordinal: 602000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
API lưu trữ, khôi phục chương đã có nhưng không màn nào gọi, nên Producer không dọn được chương bỏ (REL-11). API cũng trả cảnh báo số trang lệch quá 20% mục tiêu ở Gate 3 nhưng màn khoá chương không hiện (RDS-V15).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Producer lưu trữ được chương, xem danh sách đã lưu trữ và khôi phục được
- [ ] #2 Chỉ Producer thấy các nút này; hộp xác nhận nói đúng hậu quả lấy từ xử lý của API
- [ ] #3 Khi số trang ngoài khoảng 20% mục tiêu, màn khoá chương hiện cảnh báo và vẫn cho khoá
- [ ] #4 typecheck, i18n:check, ui:check đạt; test các file đã sửa xanh; đã xem trên trình duyệt
<!-- AC:END -->

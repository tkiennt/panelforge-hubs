---
id: TASK-22.1
title: ASG-08. Người nhận đúng vai trò Series và giữ yêu cầu sửa khi đổi người
status: To Do
assignee: []
created_date: '2026-12-02T17:50:49Z'
labels:
  - assignment
  - bug
dependencies: []
documentation:
  - docs/note/plans/03_ASSIGNMENT_PLAN.md
parent_task_id: TASK-22
priority: high
type: bug
ordinal: 132000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Rà soát 2026-12-03: modal Bắt đầu sản xuất và TaskGridBoard lấy người nhận theo vai trò Workspace nên hiện người không thuộc Series hoặc sai vai trò (bảng Phân công đã đúng nhờ seriesAssignableMembers). Bảng Phân công đổi người cho ô đang làm mà không hỏi lại. Đổi người cho ô Cần sửa thì yêu cầu sửa vẫn đứng tên người cũ (người mới bấm Đã sửa bị 403) và danh sách panel cần sửa bị xoá. Quyết định C1: yêu cầu sửa và panel cần sửa đi theo người mới.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Modal Bắt đầu sản xuất và TaskGridBoard chỉ liệt kê người giữ vai trò của Series cho công đoạn đó và Producer của studio
- [ ] #2 Chọn nhiều cột khác vai trò trên TaskGridBoard không hiện người không đủ điều kiện cho mọi cột
- [ ] #3 Bảng Phân công hỏi xác nhận (nêu tên người đang làm) trước khi đổi người cho ô Đang làm hoặc Cần sửa
- [ ] #4 Đổi người cho ô Cần sửa: yêu cầu sửa còn mở chuyển sang người mới, ô giữ trạng thái Cần sửa và danh sách panel cần sửa
- [ ] #5 Người mới đóng được yêu cầu sửa đã chuyển; người cũ không còn đóng được
- [ ] #6 Có test BE cho chuyển yêu cầu sửa và test FE cho danh sách người nhận
<!-- AC:END -->

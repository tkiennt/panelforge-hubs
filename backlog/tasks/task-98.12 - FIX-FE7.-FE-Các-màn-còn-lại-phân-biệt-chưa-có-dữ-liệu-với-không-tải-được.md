---
id: TASK-98.12
title: FIX-FE7. [FE] Các màn còn lại phân biệt "chưa có dữ liệu" với "không tải được"
status: To Do
assignee: []
created_date: '2026-12-25T08:30:31Z'
updated_date: '2026-12-25T08:34:03Z'
labels:
  - v3
  - ERR
  - fe
milestone: m-0
dependencies:
  - TASK-98.9
documentation:
  - docs/audit/err-2026-12/REPORT.md
parent_task_id: TASK-98
priority: medium
type: bug
ordinal: 620000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Nhiều màn biến lỗi tải thành danh sách rỗng hoặc số 0: đọc chương, bóng thoại, bàn vẽ, trung tâm thông báo, tổng quan Admin và Studio, bàn Publisher. Người dùng tưởng không có việc, không có dữ liệu, hoặc mất vai khi mất mạng lúc mở Studio.

Phát hiện N5 đến N12, đọc từ mã. Vị trí ở REPORT.md §4.4, quy tắc hiển thị ở §5. DashboardErrorState đang dùng tốt, có thể làm mẫu.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mỗi màn ở N5 đến N12 hiện lỗi kèm Thử lại tại đúng khối tải lỗi, không hiện 0 hay danh sách rỗng
- [ ] #2 Không nộp chữ được khi bóng thoại chưa tải đủ
- [ ] #3 Mất mạng lúc mở Studio không làm mất vai đang có; 403 và 404 vẫn xử lý như cũ
- [ ] #4 Thao tác lỗi ở N12 có thông báo
- [ ] #5 Có test cho lỗi tải ở từng màn đã sửa
<!-- AC:END -->

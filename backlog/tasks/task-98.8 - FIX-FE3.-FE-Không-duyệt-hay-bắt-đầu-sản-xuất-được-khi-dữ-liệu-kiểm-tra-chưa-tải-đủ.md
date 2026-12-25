---
id: TASK-98.8
title: >-
  FIX-FE3. [FE] Không duyệt hay bắt đầu sản xuất được khi dữ liệu kiểm tra chưa
  tải đủ
status: To Do
assignee: []
created_date: '2026-12-25T08:29:45Z'
labels:
  - v3
  - ERR
  - fe
  - editor
  - producer
milestone: m-0
dependencies: []
documentation:
  - docs/audit/err-2026-12/REPORT.md
parent_task_id: TASK-98
priority: high
type: bug
ordinal: 616000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Ở màn duyệt, yêu cầu sửa, cảnh báo và khung tải lỗi hiện như không có mục nào, nên Editor có thể duyệt nhầm. Hộp bắt đầu sản xuất cũng hiện 0 góp ý chưa xử lý và danh sách nhân vật rỗng khi tải lỗi, ngay trước thao tác khoá kịch bản.

Phát hiện N2, N4, đọc từ mã, chưa chạy thử. TASK-97.3 đang gộp hai màn duyệt làm một; làm trên màn còn lại sau khi gộp.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Phần nào của màn duyệt tải lỗi thì hiện lỗi tại đúng phần đó kèm Thử lại
- [ ] #2 Nút duyệt khoá và nêu lý do khi dữ liệu kiểm tra chưa tải đủ
- [ ] #3 Hộp bắt đầu sản xuất báo lỗi và khoá nút xác nhận khi góp ý hoặc danh sách nhân vật tải lỗi
- [ ] #4 Không có mục nào thật thì vẫn duyệt được như hiện nay
- [ ] #5 Có test cho từng lời gọi lỗi
<!-- AC:END -->

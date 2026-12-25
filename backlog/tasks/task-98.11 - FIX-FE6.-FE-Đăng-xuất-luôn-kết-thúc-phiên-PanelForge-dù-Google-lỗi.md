---
id: TASK-98.11
title: FIX-FE6. [FE] Đăng xuất luôn kết thúc phiên PanelForge dù Google lỗi
status: To Do
assignee: []
created_date: '2026-12-25T08:30:20Z'
labels:
  - v3
  - ERR
  - fe
milestone: m-0
dependencies: []
documentation:
  - docs/audit/err-2026-12/REPORT.md
parent_task_id: TASK-98
priority: high
type: bug
ordinal: 619000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Ở trang hồ sơ, bước đăng xuất Google lỗi thì người dùng vẫn còn đăng nhập mà không được báo. Trên máy dùng chung, người sau có thể vào tài khoản đó.

Phát hiện N3, đọc từ mã, chưa chạy thử.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Đăng xuất Google lỗi thì phiên PanelForge vẫn kết thúc và về trang đăng nhập
- [ ] #2 Nếu chính PanelForge không kết thúc được phiên ở máy chủ thì người dùng được báo
- [ ] #3 Có test cho cả hai trường hợp
<!-- AC:END -->

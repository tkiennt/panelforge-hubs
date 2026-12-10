---
id: TASK-76.7
title: '[Admin] ADM-07. [FE] Đường dẫn /admin/* và menu Admin 6 nhóm'
status: Done
assignee: []
created_date: '2026-12-10T08:14:47Z'
updated_date: '2026-12-10T09:22:51Z'
labels:
  - admin
  - frontend
dependencies: []
documentation:
  - docs/note/plans/26_ADMIN_CONSOLE_PLAN.md
  - docs/spec/DESIGN_RULES.md
parent_task_id: TASK-76
priority: high
type: enhancement
ordinal: 456000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Cổng Admin dồn 12 tab vào một route `/admin?tab=`, chi tiết người dùng/Studio là tham số phụ của tab danh sách. Không mở tab mới hay gửi link chi tiết được, nút Back đi lạc, và mọi màn mới phải chen vào một file. Mỗi màn cần đường dẫn riêng theo cấu trúc plan 26 §7, menu theo 6 nhóm: Tổng quan; Người dùng & Studio; Kinh doanh; AI; Hệ thống; Giám sát.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Mỗi màn trong plan 26 §7 có đường dẫn riêng dưới /admin, chi tiết người dùng và Studio theo id
- [ ] #2 Menu Admin trong AppShell có 6 nhóm theo plan 26, mục đang mở sáng đúng kể cả ở trang chi tiết
- [ ] #3 Đường cũ /admin?tab=... và ?tab=users&user=... chuyển hướng một bước tới đường mới
- [ ] #4 Người không phải Admin vào mọi đường /admin/* bị chuyển đi như hiện nay
- [ ] #5 Nhãn menu song ngữ vi/en; npm run typecheck, i18n:check và test route/AppShell liên quan xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Implemented /admin/* routes, 6-group AppShell sidebar, and 1-step ?tab= redirects.
<!-- SECTION:NOTES:END -->

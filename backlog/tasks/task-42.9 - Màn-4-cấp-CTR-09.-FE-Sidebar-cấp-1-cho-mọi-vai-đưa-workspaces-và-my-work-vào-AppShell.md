---
id: TASK-42.9
title: >-
  [Màn 4 cấp] CTR-09. [FE] Sidebar cấp 1 cho mọi vai: đưa /workspaces và
  /my-work vào AppShell
status: To Do
assignee: []
created_date: '2026-12-05T08:28:21Z'
updated_date: '2026-12-05T09:03:32Z'
labels:
  - fe
  - ui
  - navigation
  - shared-ui
dependencies:
  - TASK-42.8
references:
  - panelforge-hub/docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
parent_task_id: TASK-42
priority: high
type: enhancement
ordinal: 350000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Plan 17 §3.7 cấp 1. `/workspaces` (WorkspaceListView) và `/my-work` (MyWorkHubView) đang nằm ngoài AppShell, chỉ có StudioDirectoryHeader, không sidebar; `/profile`, `/notifications` mượn sidebar của studio đang chọn (trống với vai không có cấu hình tĩnh). Đưa cả bốn route vào AppShell với sidebar cấp 1 (CỦA TÔI: Việc của tôi · Thông báo; STUDIO: các studio kèm số việc mở; TÀI KHOẢN: Hồ sơ), dựng bằng buildNav (CTR-08). Áp cho mọi vai trong studio, kể cả Producer, Editor, Publisher (studio đã cấp quyền, K4).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 /workspaces, /my-work, /notifications, /profile có sidebar cấp 1 cho mọi vai trong studio
- [ ] #2 MyWorkHubView và WorkspaceListView chạy trong khung, bỏ StudioDirectoryHeader; menu tài khoản và đăng xuất nằm trên header AppShell
- [ ] #3 Người chưa thuộc studio nào thấy nhóm STUDIO rỗng kèm lối Mở Studio / Xem gói
- [ ] #4 Reader và Admin không đổi (catalog, /admin)
- [ ] #5 Test route và AppShell cập nhật; kiểm trình duyệt 1440 với các tài khoản seed
<!-- AC:END -->

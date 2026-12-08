---
id: TASK-42.9
title: >-
  [Màn 4 cấp] CTR-09. [FE] Sidebar cấp 1 cho mọi vai: đưa /workspaces và
  /my-work vào AppShell
status: Done
assignee: []
created_date: '2026-12-05T08:28:21Z'
updated_date: '2026-12-05T10:05:11Z'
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
- [x] #1 /workspaces, /my-work, /notifications, /profile có sidebar cấp 1 cho mọi vai trong studio
- [x] #2 MyWorkHubView và WorkspaceListView chạy trong khung, bỏ StudioDirectoryHeader; menu tài khoản và đăng xuất nằm trên header AppShell
- [x] #3 Người chưa thuộc studio nào thấy nhóm STUDIO rỗng kèm lối Mở Studio / Xem gói
- [x] #4 Reader và Admin không đổi (catalog, /admin)
- [x] #5 Test route và AppShell cập nhật; kiểm trình duyệt 1440 với các tài khoản seed
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE e5f84b16, merged into `trungkien-ui-fix-0512` as ae5b3f37 (not pushed, not in `trungkien`).

- buildNav gains level `account`: CỦA TÔI (Việc của tôi · Thông báo, with counts) · STUDIO (Tất cả studio + each studio with open work count from `GET /api/me/work`; no studio → "Mở studio" when canCreateStudio, else "Xem gói Mở Studio" → /catalog/pricing) · TÀI KHOẢN (Hồ sơ).
- AppShell: `/workspaces`, `/my-work`, `/notifications`, `/profile` without :workspaceId use the account sidebar and no longer borrow the last-selected studio; sidebar header shows the logo instead of the back button. Admin (system role) and the old `/publisher/*` portal unchanged.
- routes: /workspaces and /my-work moved inside the AppShell layout route; the /workspaces PUBLISHER redirect dropped (follows CTR-12, Publisher is a studio role).
- StudioDirectoryHeader deleted; MyWorkHubView/WorkspaceListView render inside the shell; logout/account menu stay in the AppShell header.
- i18n vi+en: nav.groups.account, nav.items.{notifications, profile, allStudios, openStudio, viewPlans}.

Tests: buildNav (+3), AppShell (+5), MyWorkHubView, WorkspaceListView (removed 2 header-avatar tests) — 141 related tests green on merged ui-fix. Browser 1440 with seed Artist/Producer/Editor/Letterer: all 4 routes show the account sidebar; open-work counts match /my-work (Artist 18, Editor 9, Letterer 6).
Known, not from this change: App.test "chuyển đổi giữa 2 Workspace" already fails on ui-fix before the merge.
<!-- SECTION:FINAL_SUMMARY:END -->

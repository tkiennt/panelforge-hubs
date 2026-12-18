---
id: TASK-93.2
title: MIG-P0-1b. Thanh tiêu đề Series 3 tab và popup Ê-kíp đọc một nguồn thành viên
status: Done
assignee:
  - claude-mig-p0-1
created_date: '2026-12-16T08:07:23Z'
updated_date: '2026-12-18T17:52:18Z'
labels:
  - v3
  - MIG
  - P0
  - be
  - fe
  - producer
milestone: m-0
dependencies: []
documentation:
  - docs/note/plans/34_V3_MIGRATION_PLAN.md
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
  - docs/V3/PANELFORGE_MASTER_SPECIFICATION_V3.md
parent_task_id: TASK-93
priority: high
type: feature
ordinal: 570000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Spec V3 §13 và UIP-1 chốt thanh tiêu đề Series chỉ 3 tab: Tổng quan, Kho kịch bản, Cốt truyện; Series Bible và Doanh thu ở sidebar; Ê-kíp thành popup thay mục crew. Hiện điều hướng 4 cấp dựng ở app/nav/buildNav.ts có mục crew, và thành viên Series được đọc từ hai endpoint khác nhau (popup và màn Thiết lập cũ). Tab Kho và Cốt truyện ở task này chỉ là route và khung trống theo vai; nội dung làm ở các task sau. Gồm plan 34 MIG-01 và R-BE4, R-FE5; plan 33 RDS-V01, RDS-V02.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Series có thanh tiêu đề 3 tab Tổng quan · Kho kịch bản · Cốt truyện; tab hiện theo vai đúng spec V3 §13
- [x] #2 Sidebar không còn mục crew; nút Ê-kíp trên thanh tiêu đề mở popup thêm, gỡ, đổi vai thành viên
- [x] #3 Thành viên Series đọc và ghi qua một endpoint; endpoint trùng bị gỡ, mọi chỗ gọi chuyển sang endpoint chung
- [x] #4 Ghi Hợp đồng API vào task trước khi FE nối
- [x] #5 Route cũ /series/:id/crew chuyển hướng, không 404
- [x] #6 Test đơn vị của buildNav, route và popup xanh; chuỗi song ngữ
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Sandbox: panelforge-agent-mig-p0-1, không merge/push.
Khảo sát: BE chỉ có MỘT tài nguyên thành viên Series (SeriesMembersController, api/series/{seriesId}/members + /candidates). 'Nguồn thứ hai' nằm ở FE: SeriesMembersModal và SeriesCrewView đọc thêm GET /Workspaces/{id}/members (SĐT, nhận diện Producer, Publisher cấp Studio, ứng viên dự phòng). Không có endpoint BE trùng để gỡ.
1. MIG-01/R-BE4: không đổi BE. FE: popup Ê-kíp chỉ đọc /series/{id}/members (danh sách, vai) và /series/{id}/members/candidates (ứng viên, Publisher cấp Studio); bỏ workspaceService.getMembers khỏi popup. Ba màn crew cũ (SeriesCrewView, EditorSeriesCrewView, SeriesMembersView) xoá.
2. R-FE5 (commit refactor riêng): bỏ mục crew khỏi buildNav.ts; route /series/:id/crew (mọi vai) chuyển về tổng quan Series ?crew=1.
3. RDS-V01: SeriesHeader (shared/features/series-header) = PageHeader + Tabs: Tổng quan · Kho kịch bản (Producer, Writer, Editor) · Cốt truyện (mọi vai). Route con /script-pool, /story là khung trống; mục Tổng quan Series sáng ở cả ba tab.
4. RDS-V02: SeriesCrewDialog (shared/features/series-crew): Producer dùng popup quản lý; vai khác Modal chỉ xem SeriesCrewList. Nút Users + Badge số thành viên trên SeriesHeader; ?crew=1 mở popup; focus trả về nút khi đóng.
5. Test: buildNav, routes producer/contributor, producerBreadcrumb, SeriesCrewDialog; typecheck, i18n:check.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Hợp đồng API (không đổi BE, ghi trước khi nối FE): GET /api/series/{seriesId}/members → SeriesMemberDto[] {id, seriesId, userId, fullName, email, avatarUrl, role (WorkspaceRole), assignedAt}; Producer/Owner Studio luôn đứng đầu. GET /api/series/{seriesId}/members/candidates → SeriesCandidateDto[] {userId, fullName, email, avatarUrl, workspaceRole, isAlreadyMember, currentSeriesRole}, chỉ thành viên Studio Active. POST /api/series/{seriesId}/members {userId, role} → 201 (vai riêng theo D10, đã nhận). PUT /api/series/{seriesId}/members/{userId} {role} → 200. DELETE /api/series/{seriesId}/members/{userId} → 204. Quyền: đọc = thành viên Series hoặc Producer/Owner; ghi = Producer.

FE xong (feature/mig-p0-1-fe): d0dd9a12 feat (SeriesHeader route layout + SeriesCrewDialog + route script-pool/story khung trống + popup đọc một nguồn), b8030bb6 refactor (bỏ mục crew ở buildNav mọi vai; /series/:id/crew và workspace?tab=crew → overview?crew=1; xoá SeriesCrewView, EditorSeriesCrewView, SeriesMembersView và test; dọn routePrefetch, producerBreadcrumb, navSwitchTargets, AppShellSidebar).

AC#3: BE không có endpoint thành viên trùng; nguồn thứ hai là FE gọi GET /Workspaces/{id}/members trong popup và màn crew cũ. Đã gỡ: popup chỉ gọi /series/{id}/members và /members/candidates (Publisher cấp Studio lấy từ candidates.workspaceRole). Màn crew cũ (đọc thêm SĐT từ Studio) bị xoá cùng bảng khối lượng theo người.

Tiêu đề Series chuyển lên SeriesHeader: SeriesOverviewView bỏ h1 sr-only; EditorSeriesOverview bỏ PageHeader, giữ dòng phụ. Publisher không dùng SeriesHeader (màn Series riêng). Khoá i18n producer.crew.* ở production.json chưa xoá để tránh đụng P0-2; dọn sau.

Kiểm: tsc xanh; vitest 13 file đụng tới 173/173 xanh; routes.producer/contributor 7 ca hỏng có sẵn trên trungkien (task-board, desk Writer), giống hệt trên base. i18n:check xanh. Chưa merge, chưa push.

Đã merge vào trungkien (chưa push): BE 92d1f622, FE a9c27af9 (FE có thêm f1f3026a của P0-2 đặt lên trên). Sau merge: tsc, i18n:check xanh; test đụng tới xanh trừ 6 ca task-board có sẵn; BE build xanh, SeriesCommandTests 23/24 (ca hỏng có sẵn).
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Đã merge vào trungkien (BE 92d1f622, FE a9c27af9). Đối chiếu AC với code ngày 2026-12-19: buildNav không còn mục crew, popup Ê-kíp không gọi endpoint thành viên Studio, các màn crew cũ đã xoá. Test SeriesCrewDialog và buildNav xanh.
<!-- SECTION:FINAL_SUMMARY:END -->

---
id: TASK-42.6
title: >-
  [Màn 4 cấp] CTR-06. [FE] Điều hướng 4 cấp: sidebar, breadcrumb, deep link
  thông báo, gỡ màn chọn chương V2
status: Done
assignee:
  - '@claude-ctr-06'
created_date: '2026-12-05T08:02:14Z'
updated_date: '2026-12-05T16:14:59Z'
labels:
  - fe
  - ui
  - writer
  - artist
  - letterer
dependencies:
  - TASK-42.3
  - TASK-42.4
  - TASK-42.5
documentation:
  - docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
  - docs/note/SIDEBAR_CONVENTION.md
modified_files:
  - panelforge-fe/src/app/nav/buildNav.ts
  - panelforge-fe/src/app/nav/buildNav.test.ts
  - panelforge-fe/src/app/navSwitchTargets.ts
  - panelforge-fe/src/app/navSwitchTargets.test.ts
  - panelforge-fe/src/app/SeriesSwitcher.tsx
  - panelforge-fe/src/app/SeriesSwitcher.test.tsx
  - panelforge-fe/src/app/AppShell.tsx
  - panelforge-fe/src/app/AppShell.test.tsx
  - panelforge-fe/src/app/lettererBreadcrumb.tsx
  - panelforge-fe/src/app/routes.tsx
  - panelforge-fe/src/app/routes.contributor.test.tsx
  - panelforge-fe/src/shared/features/collaboration/notificationBadge.ts
  - panelforge-fe/src/shared/features/collaboration/NotificationBell.tsx
  - panelforge-fe/src/shared/features/collaboration/NotificationBell.test.tsx
  - panelforge-fe/src/shared/views/NotificationCenterView.tsx
  - panelforge-fe/src/shared/views/NotificationCenterView.test.tsx
  - panelforge-fe/src/locales/vi/navigation.json
  - panelforge-fe/src/locales/en/navigation.json
parent_task_id: TASK-42
priority: medium
type: enhancement
ordinal: 339000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Sau khi có màn mới ở 4 cấp, đường đi giữa các cấp phải thống nhất: sidebar có mục Tổng quan ở studio và series, breadcrumb đổi studio/series giữ đúng cấp, thông báo mở đúng studio và đúng vai series (hiện có chỗ suy studio từ ngữ cảnh đang đứng và vai từ localStorage). Các màn chọn chương đời V2 (script, artist, letterer, workspace) còn sót cho ba vai. Gom mọi chỉnh route vào task này vì routes.tsx và AppShell là file nhiều phiên cùng sửa. Plan 17 §4, §4.3. Chờ Kiên chốt Q6, Q7.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Sidebar studio và series của ba vai có mục Tổng quan đứng đầu, các mục còn lại theo plan 17 §3.3, §3.4
- [x] #2 Breadcrumb đổi studio giữ cấp hiện tại; đổi series giữ trang con nếu vai ở series mới có trang đó, không thì về tổng quan series; có lối về /my-work
- [x] #3 Thông báo của studio B bấm khi đang ở studio A mở đúng studio B và đúng màn của vai series, có test hai studio
- [x] #4 Các route chọn chương V2 chuyển hướng một bước về khung chương cho Writer, Artist, Letterer theo kết quả Q7, giữ tham số chương/trang; Editor không đổi
- [x] #5 Mỗi đích có một route, không có chuỗi chuyển hướng hai bước
- [x] #6 Có test route và sidebar cho ba vai
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
2026-12-05 CTR-06 (trừ #4) đã merge vào FE `trungkien` = c2d544c5 (không push). Commit: 3e2d7135 sidebar (agy), 87fac15c thông báo, aacddad9 breadcrumb, ce67a187 test route.

#1 `buildNav.ts`: Writer/Artist/Letterer ở cấp series có `seriesOverview` (Tổng quan series) đứng đầu nhóm CỦA TÔI, mang badge việc của tôi, thay mục `myWork` cùng đích (Q2: `series/:sid/my-work` chỉ còn chuyển hướng về overview); thứ tự nhóm CỦA TÔI → SẢN XUẤT → TÀI NGUYÊN theo §3.4. Cấp studio đã có Tổng quan đứng đầu từ CTR-03. Editor/Member/Producer/Publisher không đổi.

#2 `src/app/navSwitchTargets.ts` + `SeriesSwitcher.tsx` (Popover API, dữ liệu `getMySeries(workspaceId)` kèm vai từng series): đổi series giữ trang con (overview, production, work, bible, crew, read, Writer thêm my-work?view=feedback) nếu vai ở series mới có, không thì về overview; chương/bộ lọc cũ không mang sang; Lịch hạn ?series= giữ lịch, đổi bộ lọc. Đổi studio giữ my-work/schedule/board, trong series thì về tổng quan studio B. Lối về /my-work có sẵn trong menu studio. Letterer: bỏ link `/workspaces/:ws/overview` (1 bước chuyển hướng) và mắt xích series nay mở overview thay vì production. 3 khoá i18n mới vi/en: `navigation.header.switchSeries`, `mySeriesInStudio`, `noSeriesInStudio`.

#3 `resolveNotificationTargetPath(n)` bỏ tham số ngữ cảnh: series lấy từ `n.seriesId` hoặc chương (`GET /chapters/{id}`), studio + vai từ `GET /series/{id}` (`workspaceId`, `currentUserRole`); không đọc studio đang đứng hay `localStorage.workspaceRole`/`activeWorkspace`. W/A/L: có chương → `production?chapter=&tab=mine`, không chương → overview; Bible → `bible?entry=`; BibleChangeAffectsChapters theo vai series. Không tra được series → `/my-work`. Producer/Editor/Publisher giữ đường dẫn điều phối cũ. Payload BE `NotificationDto` có SeriesId/ChapterId/BibleEntryId, không có WorkspaceId (đủ cho deep link). Lưu ý cho BE: `AiImageQuotaWarning` không có series/workspace nên giờ mở `/my-work` thay vì cài đặt studio đang đứng; nếu muốn mở đúng cài đặt studio cần BE thêm WorkspaceId vào Notification.

#5 Rà resolver chuyển hướng: không còn chuỗi 2 bước cho W/A/L (seriesHome = overview). Còn link trỏ vào đường chuyển hướng 1 bước ở file thuộc CTR-05: `LettererChapterProductionView.tsx:226` (`/workspaces/:ws/overview`), `RoleChapterProductionView.tsx:321` (`series/my-work`); và `CommandPaletteModal.tsx:256` (`series/:id/dashboard`) — chưa sửa, đề nghị CTR-05/CTR-07 xử lý.

#6 Test: `routes.contributor.test.tsx` (40 ca, ghi lịch sử location nên chuỗi 2 bước sẽ fail), `navSwitchTargets.test.ts`, `SeriesSwitcher.test.tsx`, `NotificationBell.test.tsx` thêm describe hai studio (ws-A đứng, thông báo ws-B, vai lấy từ series B dù localStorage là EDITOR/WRITER), `buildNav.test.ts`, `AppShell.test.tsx` cập nhật. Kết quả: 8 file 225/225 pass trong sandbox; `npm run typecheck` sạch trên trungkien sau merge; `PublisherLegacyRedirect.test.tsx` 16/16. Không chạy cả bộ test, không chạy i18n:check (theo brief).

Codex (ctr06-routes-test) lỗi model `gpt-6.2-sol` không dùng được với tài khoản ChatGPT → Claude tự viết test #6.

#4 CHƯA LÀM: chờ CTR-05 (khung chương chung) merge, Main giao sau. `series/:sid/artist|script|letterer|workspace` và `fromChapterManagement` (Artist → `workspace?chapterId=`) vẫn trỏ màn chọn chương V2. Giữ task In Progress.

2026-12-05 #4 xong, merge FE `trungkien` = 04c60f21 (không push). Commit: 0ec55eb6 route, 3143cfb2 nút về bàn vẽ, a47bc792 link lưới; merge 4bfc5495 (ctr-06b), 04c60f21 (ctr-06c).

#4 (Q7): `series/:sid/script|artist|letterer|workspace` của Writer/Artist/Letterer → `production` một bước qua `toContributorChapter(tab)` (`legacyRedirectTargets.ts`), giữ `chapter` (cả `chapterId` cũ), `page`, `pageId`: script → `tab=script`; artist, letterer → tab Việc của tôi của vai (`work` / `letter`); workspace → `tab=grid` (`?tab=crew` → `crew`) cho cả 5 vai sản xuất. Editor giữ các màn chọn chương ở script/artist/letterer. Route `production` trỏ thẳng `ContributorChapterFrame`; đã xoá `AuthorChapterProductionView.tsx` và `LettererChapterProductionView.tsx`; test của lớp bọc Letterer chuyển thành `ContributorChapterFrame.letterer.test.tsx`. `WorkspaceView` không còn route nào dùng (file vẫn còn, đề nghị dọn).

#5: `buildArtistTaskGridUrl` giờ dựng `production?chapter=&tab=grid`, nên `chapters?chapterId=` của Artist, series review và link thông báo lưới không còn đi 2 bước qua `workspace`.

Việc TASK-42.5 để lại: nút đầu header `FocusWorkspaceLayout` ghi "‹ Ch.N" (khoá `navigation.focus.backToChapter`, `backToChapterTooltip` vi/en) và mở khung chương khi biết số chương, tên series vào tooltip; link chương mặc định và `chapterPath` của `ArtistDeskView` dùng `buildChapterProductionUrl` (Artist `tab=work`, Letterer `tab=letter`).

Test: `routes.contributor.test.tsx` thêm 18 ca chọn chương V2 (agy, Claude đọc diff; mỗi ca kiểm đúng 2 mục lịch sử và đích đứng yên), `routes.producer.test.tsx`, `FocusWorkspaceLayout.test.tsx` (sửa thêm ca sidebar Letterer hỏng từ #1), `ArtistDeskView.test.tsx`, `routePaths`, `legacyRedirectTargets`, `NotificationBell`, `NotificationCenterView`. Tất cả pass; typecheck sạch trên trungkien.

Còn link trỏ vào route chuyển hướng 1 bước (không phải chuỗi): `MyWorkView.tsx` 756/765/1106, `ScriptEditorView.tsx` 1719/2676 (`series/:sid/script`), `ArtistDeskView.tsx` 1584 (vai khác Artist → `/artist`), `FocusWorkspaceLayout.handleBackToProject` (không ai gọi). Đề nghị CTR-07 hoặc plan Editor xử lý.
<!-- SECTION:NOTES:END -->

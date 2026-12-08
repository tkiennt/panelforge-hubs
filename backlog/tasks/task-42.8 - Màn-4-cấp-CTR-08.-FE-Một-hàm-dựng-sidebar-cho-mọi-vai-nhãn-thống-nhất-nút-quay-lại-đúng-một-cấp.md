---
id: TASK-42.8
title: >-
  [Màn 4 cấp] CTR-08. [FE] Một hàm dựng sidebar cho mọi vai, nhãn thống nhất,
  nút quay lại đúng một cấp
status: Done
assignee: []
created_date: '2026-12-05T08:27:19Z'
updated_date: '2026-12-05T09:21:04Z'
labels:
  - fe
  - ui
  - navigation
  - shared-ui
dependencies: []
references:
  - panelforge-hub/docs/note/plans/17_CONTRIBUTOR_SCREENS_PLAN.md
  - TASK-21.11
  - TASK-43
modified_files:
  - panelforge-fe/src/app/nav/buildNav.ts
  - panelforge-fe/src/app/nav/buildNav.test.ts
  - panelforge-fe/src/app/AppShell.tsx
  - panelforge-fe/src/app/AppShellSidebar.tsx
  - panelforge-fe/src/app/FocusWorkspaceLayout.tsx
  - panelforge-fe/src/app/contributorWorkNav.ts
  - panelforge-fe/src/locales/vi/navigation.json
  - panelforge-fe/src/locales/en/navigation.json
parent_task_id: TASK-42
priority: high
type: enhancement
ordinal: 349000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Plan 17 §3.7 (K1). Hiện mục sidebar dựng rải trong `AppShell.tsx` (`roleNavConfig` tĩnh + nhánh if theo vai), lặp một phần ở `FocusWorkspaceLayout.tsx` và `contributorWorkNav.ts`; nút quay lại ở `AppShellSidebar.tsx` (`backToStudioHref`, `backLabel`) mỗi vai một đích/nhãn (vai sáng tác trong series về `my-work` của chính series; cấp studio trỏ `/series`, Editor trỏ `/overview` cũ). Gom thành một hàm thuần `buildNav({ level, role, workspaceId, seriesId, chapterId, pathname, counts })` ở `src/app/nav/` + bảng cấu hình theo vai; AppShell và FocusWorkspaceLayout cùng gọi. Không đổi route; Producer/Editor giữ mục hiện có nhưng theo khuôn vị trí §3.7.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 AppShell và FocusWorkspaceLayout lấy mục sidebar từ cùng một hàm buildNav; roleNavConfig tĩnh của WRITER/ARTIST bị xoá
- [x] #2 Editor: mục thứ hai cấp studio ghi "Việc của tôi" và mở màn Cần duyệt (K1); không có Bảng việc riêng
- [x] #3 Tên nhóm và nhãn dùng chung khoá i18n vi+en; "Nhân sự" cho mục thành viên series ở mọi vai
- [x] #4 Nút quay lại đầu sidebar: trong series là "‹ Tổng quan studio" (mở tổng quan studio), trong studio là "‹ Tất cả studio", cho mọi vai; không còn đích /series hay /overview cũ
- [x] #5 Test thuần cho buildNav theo từng cặp cấp × vai (mục, đích, mục đang sáng); test AppShell hiện có vẫn đạt
- [x] #6 Kiểm trình duyệt 1440 với producer@, editor@, writer@, artist@, letterer@ seed
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE trungkien: 50a2adde (refactor), merge ee8b0235. Không push.

- `src/app/nav/buildNav.ts`: `buildNav({ level, role, workspaceId, seriesId, chapterId, pathname, search, t, series, counts, bible, productionHref })` dựng sidebar cho PRODUCER, EDITOR, WRITER, ARTIST, LETTERER, MEMBER; `buildBackLink` cho nút quay lại; `markActiveNavItem` chọn mục đang sáng (dùng chung AppShell và FocusWorkspaceLayout).
- AppShell bỏ các nhánh theo vai và cấu hình tĩnh WRITER/ARTIST; FocusWorkspaceLayout dùng cùng hàm (Editor ở bàn duyệt giờ thấy cùng menu series như khung studio). Xoá `contributorWorkNav.ts`.
- Cấp studio: STUDIO (Tổng quan · Việc của tôi · [Bảng việc cho vai sáng tác] · Lịch) · QUẢN TRỊ (Producer: Nhân sự · Doanh thu · Cài đặt studio) · SERIES. Mục ② luôn "Việc của tôi": Producer → board, Editor → review-queue (K1), Letterer → overview (L01, còn chờ quyết định), vai khác → my-work.
- Cấp series: CỦA TÔI (trừ Producer) · TÀI NGUYÊN SERIES · SẢN XUẤT; "Nhân sự" cho mọi vai.
- Nút quay lại: series → "Tổng quan studio" (studio home), studio → "Tất cả studio" (/workspaces), mọi vai kể cả Producer.
- Khoá i18n mới `navigation.nav.*` (vi + en).
- Test: buildNav 20, AppShell + Focus + routes.producer 70 đạt; typecheck sạch. Trình duyệt 1440 (dev server sandbox :5174) với producer/editor/writer/artist/letterer seed, cấp studio và series, đúng khuôn §3.7.

Còn lại: Publisher vẫn dựng riêng ở AppShell tới CTR-12; nhóm SERIES ở cấp studio của Editor/vai sáng tác vẫn lấy từ nguồn dữ liệu cũ (rỗng khi không có việc mở).
<!-- SECTION:FINAL_SUMMARY:END -->

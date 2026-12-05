---
id: TASK-42.8
title: >-
  [Màn 4 cấp] CTR-08. [FE] Một hàm dựng sidebar cho mọi vai, nhãn thống nhất,
  nút quay lại đúng một cấp
status: To Do
assignee: []
created_date: '2026-12-05T08:27:19Z'
updated_date: '2026-12-05T09:03:30Z'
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
- [ ] #1 AppShell và FocusWorkspaceLayout lấy mục sidebar từ cùng một hàm buildNav; roleNavConfig tĩnh của WRITER/ARTIST bị xoá
- [ ] #2 Editor: mục thứ hai cấp studio ghi "Việc của tôi" và mở màn Cần duyệt (K1); không có Bảng việc riêng
- [ ] #3 Tên nhóm và nhãn dùng chung khoá i18n vi+en; "Nhân sự" cho mục thành viên series ở mọi vai
- [ ] #4 Nút quay lại đầu sidebar: trong series là "‹ Tổng quan studio" (mở tổng quan studio), trong studio là "‹ Tất cả studio", cho mọi vai; không còn đích /series hay /overview cũ
- [ ] #5 Test thuần cho buildNav theo từng cặp cấp × vai (mục, đích, mục đang sáng); test AppShell hiện có vẫn đạt
- [ ] #6 Kiểm trình duyệt 1440 với producer@, editor@, writer@, artist@, letterer@ seed
<!-- AC:END -->

---
id: TASK-42.6
title: >-
  [Màn 4 cấp] CTR-06. [FE] Điều hướng 4 cấp: sidebar, breadcrumb, deep link
  thông báo, gỡ màn chọn chương V2
status: To Do
assignee: []
created_date: '2026-12-05T08:02:14Z'
updated_date: '2026-12-05T09:03:26Z'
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
- [ ] #1 Sidebar studio và series của ba vai có mục Tổng quan đứng đầu, các mục còn lại theo plan 17 §3.3, §3.4
- [ ] #2 Breadcrumb đổi studio giữ cấp hiện tại; đổi series giữ trang con nếu vai ở series mới có trang đó, không thì về tổng quan series; có lối về /my-work
- [ ] #3 Thông báo của studio B bấm khi đang ở studio A mở đúng studio B và đúng màn của vai series, có test hai studio
- [ ] #4 Các route chọn chương V2 chuyển hướng một bước về khung chương cho Writer, Artist, Letterer theo kết quả Q7, giữ tham số chương/trang; Editor không đổi
- [ ] #5 Mỗi đích có một route, không có chuỗi chuyển hướng hai bước
- [ ] #6 Có test route và sidebar cho ba vai
<!-- AC:END -->

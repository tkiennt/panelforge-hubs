---
id: TASK-90.14
title: 'RDS-14. Bàn vẽ Artist: làm lại phần giao diện quanh canvas'
status: To Do
assignee: []
created_date: '2026-12-14T07:14:12Z'
updated_date: '2026-12-14T07:35:33Z'
labels:
  - v3
  - RDS
  - fe
  - artist
  - hold
milestone: m-0
dependencies:
  - TASK-90.10
documentation:
  - docs/note/plans/33_V3_UI_REDESIGN_PLAN.md
parent_task_id: TASK-90
priority: medium
type: feature
ordinal: 538000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Bàn vẽ là file lớn nhất FE (ArtistDeskView 4092 dòng, ArtistCanvaSidebar 1994 với 50 class text-[, ArtistPageSidebar 58 mã hex). Chỉ đổi phần giao diện quanh canvas và màu handle, khung chọn, overlay. Nền trang truyện giữ trắng; code render, phát hiện khung và cắt ảnh không đổi.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Giao diện quanh canvas khớp thiết kế Figma, sáng và tối
- [ ] #2 Overlay và handle lấy màu từ token; toạ độ và kích thước không đổi
- [ ] #3 Nền trang truyện vẫn trắng, ảnh xuất không đổi
- [ ] #4 File trên 1.000 dòng được tách thành component nhỏ
- [ ] #5 Hành vi và data-testid không đổi; test bàn vẽ xanh
- [ ] #6 Kiên duyệt bằng ảnh chụp
<!-- AC:END -->

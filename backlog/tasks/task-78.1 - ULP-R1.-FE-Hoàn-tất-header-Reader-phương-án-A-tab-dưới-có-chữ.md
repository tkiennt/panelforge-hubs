---
id: TASK-78.1
title: ULP-R1. [FE] Hoàn tất header Reader phương án A (tab dưới có chữ)
status: To Do
assignee: []
created_date: '2026-12-10T18:21:32Z'
labels:
  - ui-loop
  - agy
  - reader
dependencies: []
parent_task_id: TASK-78
priority: high
type: enhancement
ordinal: 481000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Làm tiếp phần dở trong worktree `panelforge-agent-ui-reader-header`, mockup ở `layout-html/reader-header.html`, phương án A. Tất cả trang Reader dùng chung một header. Ở bề ngang ≤768 px có thanh tab dưới, mỗi tab có chữ: Truyện / Thư viện / Ví / Hồ sơ. Header trên chỉ còn logo và ô tìm kiếm. Ở 1440 px các nút đều có chữ.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Trang chủ, catalog, series, Ví, Bảng giá, Thư viện và Hồ sơ dùng chung một header
- [ ] #2 Ở 375 px có tab dưới có chữ, cao ít nhất 44 px, có safe-area-inset-bottom, không che nội dung
- [ ] #3 Logo và tab Truyện dùng hai icon khác nhau; ở 1440 px không có nút chỉ có icon
- [ ] #4 Chuỗi mới có đủ vi/en; tsc và eslint các file đã đổi sạch
<!-- AC:END -->

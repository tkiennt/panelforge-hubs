---
id: TASK-35
title: Writer, Artist, Letterer xem được thành viên series (chỉ đọc)
status: To Do
assignee: []
created_date: '2026-12-03T07:59:38Z'
labels:
  - fe
  - members
dependencies: []
references:
  - panelforge-fe/src/roles/editor/views/series/EditorSeriesCrewView.tsx
  - panelforge-fe/src/app/routes.tsx
priority: low
type: feature
ordinal: 323000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Chỉ Producer sửa thành viên, nhưng mọi vai cần biết ai làm cùng series (hỏi ai, giao lại cho ai). Hiện Producer có màn crew, Editor có màn crew chỉ đọc; Writer, Artist, Letterer không có trang nào. Nguồn: note chung #7.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Writer, Artist, Letterer có mục xem thành viên series, liệt kê tên và vai
- [ ] #2 Ba vai này không thấy thao tác thêm, sửa, xoá thành viên và API từ chối nếu họ gọi trực tiếp
- [ ] #3 Chuỗi giao diện có đủ vi/en; có test cho hiển thị chỉ đọc
<!-- AC:END -->

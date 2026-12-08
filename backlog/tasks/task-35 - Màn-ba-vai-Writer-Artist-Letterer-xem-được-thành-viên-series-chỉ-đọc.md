---
id: TASK-35
title: '[Màn ba vai] Writer, Artist, Letterer xem được thành viên series (chỉ đọc)'
status: Done
assignee: []
created_date: '2026-12-03T07:59:38Z'
updated_date: '2026-12-05T09:01:21Z'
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
- [x] #1 Writer, Artist, Letterer có mục xem thành viên series, liệt kê tên và vai
- [x] #2 Ba vai này không thấy thao tác thêm, sửa, xoá thành viên và API từ chối nếu họ gọi trực tiếp
- [x] #3 Chuỗi giao diện có đủ vi/en; có test cho hiển thị chỉ đọc
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
FE trungkien 0f5b5a07 (agy + Claude): shared read-only SeriesCrewList (name + role, no edit buttons) used by the Editor crew view and a new SeriesMembersView; the series `crew` route now serves Writer/Artist/Letterer, with a "Thành viên"/"Members" nav entry. BE already lets series members read the list and only Owner/Producer add, update or remove members. Tests 6/6, typecheck pass.
<!-- SECTION:FINAL_SUMMARY:END -->

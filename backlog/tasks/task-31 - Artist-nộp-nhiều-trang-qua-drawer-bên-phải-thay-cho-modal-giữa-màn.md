---
id: TASK-31
title: '[Artist] Nộp nhiều trang qua drawer bên phải thay cho modal giữa màn'
status: To Do
assignee: []
created_date: '2026-12-03T07:59:34Z'
updated_date: '2026-12-05T08:48:01Z'
labels:
  - artist
  - fe
dependencies: []
references:
  - panelforge-fe/src/roles/artist/views/ArtistDeskView.tsx
  - TASK-3.4
priority: low
type: enhancement
ordinal: 319000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Nộp nhiều trang hiện mở Modal giữa màn (từ 6084a2b8, TASK-3.4), che canvas và danh sách trang. Note chung #26 yêu cầu chọn trang trong drawer bên phải để vẫn nhìn được trang khi chọn. Kiểm thiếu panel khi nộp đã có và cần giữ.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Bấm nộp nhiều trang mở drawer bên phải, canvas và dải trang vẫn nhìn thấy
- [ ] #2 Drawer giữ đủ chức năng của modal hiện tại: chọn trang, cảnh báo thiếu panel, nộp
- [ ] #3 Đóng drawer không nộp gì; chuỗi giao diện có đủ vi/en; test cũ của nộp nhiều trang được cập nhật và xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
05/12 tái cấu trúc backlog: mảng bàn vẽ Artist (TASK-3 đã Done, không đổi cha được qua MCP). Xem docs/note/BACKLOG_RESTRUCTURE_2026-12-05.md.
<!-- SECTION:NOTES:END -->

---
id: TASK-31
title: '[Artist] Nộp nhiều trang qua drawer bên phải thay cho modal giữa màn'
status: To Do
assignee: []
created_date: '2026-12-03T07:59:34Z'
updated_date: '2026-12-07T05:17:17Z'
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
Nộp nhiều trang hiện mở Modal giữa màn (từ 6084a2b8, TASK-3.4), che canvas và danh sách trang. Note chung #26 yêu cầu chọn trang trong drawer bên phải để vẫn nhìn được trang khi chọn. Rà soát 2026-12-07: modal nộp nhiều trang hiện chỉ có danh sách chọn trang, badge trạng thái và nút nộp (`ArtistDeskView.tsx` ~4295-4363); kiểm thiếu panel chỉ có ở luồng nộp một trang (~1239-1262), luồng nộp nhiều trang bỏ qua nên Artist có thể nộp trang thiếu panel mà không được báo.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Bấm nộp nhiều trang mở drawer bên phải, canvas và dải trang vẫn nhìn thấy
- [ ] #2 Drawer giữ chọn trang và nộp như modal hiện tại, và thêm kiểm thiếu panel cho từng trang được chọn như luồng nộp một trang (hiện luồng nộp nhiều trang chưa có)
- [ ] #3 Đóng drawer không nộp gì; chuỗi giao diện có đủ vi/en; test cũ của nộp nhiều trang được cập nhật và xanh
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
05/12 tái cấu trúc backlog: mảng bàn vẽ Artist (TASK-3 đã Done, không đổi cha được qua MCP). Xem docs/note/BACKLOG_RESTRUCTURE_2026-12-05.md.
<!-- SECTION:NOTES:END -->

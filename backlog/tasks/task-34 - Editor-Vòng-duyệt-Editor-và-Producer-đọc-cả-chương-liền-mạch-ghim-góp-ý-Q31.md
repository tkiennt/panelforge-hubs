---
id: TASK-34
title: >-
  [Editor] Vòng duyệt: Editor và Producer đọc cả chương liền mạch, ghim góp ý
  (Q31)
status: To Do
assignee: []
created_date: '2026-12-03T07:59:37Z'
updated_date: '2026-12-07T05:09:23Z'
labels:
  - editor
  - review
  - fe
dependencies: []
references:
  - panelforge-fe/src/shared/features/series-reader/SeriesReaderView.tsx
  - panelforge-fe/src/shared/features/production/ReadTab.tsx
  - panelforge-fe/src/app/routes.tsx
  - TASK-5.2
priority: medium
type: feature
ordinal: 322000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Note chung #12: Editor muốn đọc cả chương liền mạch như người đọc thật rồi đánh dấu chỗ cần sửa. Spec Q31 (bảng quyền dòng "Góp ý ghim trên trang khi đọc chương") đã quy định cách làm: Producer, Editor, Writer tạo góp ý ghim theo vị trí trên ảnh trang; Producer và Editor đánh dấu giải quyết/mở lại; chỉ Producer chuyển góp ý thành phiếu sửa. Yêu cầu sửa chính thức của Editor vẫn đi qua duyệt trang (BR-39: khung + lớp + nhận xét).

Hiện trạng: màn đọc cuộn nhiều chương có chế độ ghim (`SeriesReaderView`, UIQ-11r) nhưng route `series/:id/read` chỉ cho Writer; Producer và Editor bị chuyển về tab "Đọc chương" (`ReadTab`) xem từng trang, ghi chú cấp trang không có vị trí. Tab duyệt `ChapterReviewTab` cũng đi từng trang.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Editor và Producer mở được chế độ đọc cuộn liền mạch cả chương từ màn sản xuất chương
- [ ] #2 Trong chế độ này Editor và Producer tạo góp ý ghim tại vị trí trên ảnh trang; góp ý hiện lại đúng chỗ ở tab duyệt trang
- [ ] #3 Chỉ Producer thấy và dùng được thao tác chuyển góp ý thành phiếu sửa; API từ chối Editor
- [ ] #4 Chuỗi giao diện có đủ vi/en; có test cho ghim góp ý của Editor và quyền chuyển phiếu sửa
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
05/12 tái cấu trúc backlog: thuộc TASK-5 (vòng duyệt), không đổi cha được qua MCP. Xem docs/note/BACKLOG_RESTRUCTURE_2026-12-05.md.

2026-12-07 Kiên chốt: comment → rework do Editor làm (Q27 áp dụng, Editor chính, Producer dự phòng). BE hiện cho Editor gọi convert-to-rework (`PageCommentsController.cs:103-104`) là đúng; AC #3 cần sửa theo hướng này thay vì 'chỉ Producer' của Q31. Cần ghi quyết định vào Nhật ký quyết định của Master Spec cạnh Q31. Rà soát cùng ngày: AC #1 (đọc liền cả chương ở ReadTab cho Producer/Editor) đã có trong code; AC #2 (ghim góp ý ở chế độ đọc liền) chưa có.
<!-- SECTION:NOTES:END -->

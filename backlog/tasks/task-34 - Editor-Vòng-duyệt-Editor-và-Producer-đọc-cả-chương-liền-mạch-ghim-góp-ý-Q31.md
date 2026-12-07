---
id: TASK-34
title: >-
  [Editor] Vòng duyệt: Editor và Producer đọc cả chương liền mạch, ghim góp ý
  (Q31)
status: Done
assignee:
  - '@claude'
created_date: '2026-12-03T07:59:37Z'
updated_date: '2026-12-07T06:28:56Z'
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
Note chung #12: Editor muốn đọc cả chương liền mạch như người đọc thật rồi đánh dấu chỗ cần sửa. Spec Q31 (bảng quyền dòng "Góp ý ghim trên trang khi đọc chương"): Producer, Editor, Writer tạo góp ý ghim theo vị trí trên ảnh trang; Producer và Editor đánh dấu giải quyết/mở lại. Kiên chốt 2026-12-07: chuyển góp ý thành phiếu sửa do Editor làm (Q27, Editor chính, Producer dự phòng), không phải "chỉ Producer" như Q31; BE đã cho Editor (`PageCommentsController.cs:103-104`). Yêu cầu sửa chính thức của Editor vẫn đi qua duyệt trang (BR-39: khung + lớp + nhận xét).

Hiện trạng (rà soát 2026-12-07): `ReadTab` đã có chế độ đọc liền cả chương cho Producer và Editor (`ReadTab.tsx` ~96, 640-690; dùng ở `ChapterProductionView`, `EditorChapterProductionView`). Chế độ này chưa có ghim: ghi chú gửi không kèm toạ độ và chỉ Producer gửi được (`canSendNote = role === 'producer'`). Chế độ ghim chỉ có ở `SeriesReaderView`; route `series/:id/read` cho Writer, Artist, Letterer nhưng vẫn chuyển Producer và Editor đi. BE `PageComment` đã hỗ trợ toạ độ ghim.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Editor và Producer mở được chế độ đọc cuộn liền mạch cả chương từ màn sản xuất chương
- [x] #2 Trong chế độ này Editor và Producer tạo góp ý ghim tại vị trí trên ảnh trang; góp ý hiện lại đúng chỗ ở tab duyệt trang
- [x] #3 Editor (và Producer dự phòng) thấy và dùng được thao tác chuyển góp ý thành phiếu sửa; vai khác không thấy và API từ chối (Q27, Kiên chốt 2026-12-07)
- [x] #4 Chuỗi giao diện có đủ vi/en; có test cho ghim góp ý của Editor và quyền chuyển phiếu sửa
- [x] #5 Nhật ký quyết định của Master Spec ghi Q27 áp dụng cho chuyển góp ý thành phiếu sửa, sửa dòng Q31 cho khớp
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. ReadTab chế độ đọc cả chương: nút Ghim góp ý (Producer/Editor), bấm lên ảnh trang lấy toạ độ 0..1 như SeriesReaderView, gửi pageCommentService.create kèm pinX/pinY.
2. Component chung PageCommentPins vẽ ghim ở ReadTab (từng trang, cả chương) và tab Duyệt trang (ChapterReviewTab overlay).
3. Đưa PageNotesSection sang shared/features/page-comments; Producer dùng ở ReadTab (Q27 dự phòng), viewer không có. BE đã giới hạn ConvertToRework cho Editor+Producer.
4. i18n vi/en, test vitest cho ghim và quyền nút chuyển phiếu sửa; chạy test BE PageComment.
5. Ghi Q48 vào Nhật ký quyết định Master Spec, sửa dòng Q31 và bảng quyền.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
05/12 tái cấu trúc backlog: thuộc TASK-5 (vòng duyệt), không đổi cha được qua MCP. Xem docs/note/BACKLOG_RESTRUCTURE_2026-12-05.md.

2026-12-07 Kiên chốt: comment → rework do Editor làm (Q27 áp dụng, Editor chính, Producer dự phòng). BE hiện cho Editor gọi convert-to-rework (`PageCommentsController.cs:103-104`) là đúng; AC #3 cần sửa theo hướng này thay vì 'chỉ Producer' của Q31. Cần ghi quyết định vào Nhật ký quyết định của Master Spec cạnh Q31. Rà soát cùng ngày: AC #1 (đọc liền cả chương ở ReadTab cho Producer/Editor) đã có trong code; AC #2 (ghim góp ý ở chế độ đọc liền) chưa có.

2026-12-07 (Claude): FE b1b67820 (panelforge-fe trungkien): ReadTab thêm chế độ ghim ở đọc cả chương; PageCommentPins mới hiện ghim ở ReadTab và ChapterReviewTab; PageNotesSection chuyển sang shared và gắn vào ReadTab của Producer. BE không đổi: PageCommentsController.ConvertToRework đã [RequireWorkspaceRole(Editor, Producer)], PageCommentsControllerPermissionTests có test. Hubs: Q48 trong Nhật ký quyết định (Q47 đã bị TASK-44 dùng), sửa Q31 và bảng quyền (merge 0518868). Kiểm tra: tsc ok, i18n:check 100%, eslint ok, vitest 60 file/560 test (producer, editor production, shared production/page-comments/series-reader) qua, dotnet test PageComment 29/29 qua (build vào artifacts-path riêng vì PanelForge.API đang chạy giữ DLL). Chưa thử tay trên trình duyệt.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Editor và Producer ghim góp ý theo vị trí trên ảnh trang khi đọc liền cả chương ở ReadTab; ghim hiện lại đúng chỗ ở chế độ từng trang và tab Duyệt trang của Editor. Chuyển góp ý thành phiếu sửa theo Q27: Editor chính, Producer dự phòng (PageNotesSection dùng chung, giờ cũng có ở ReadTab của Producer); vai chỉ đọc không thấy, API chỉ cho Editor/Producer. Đủ chuỗi vi/en, test vitest mới (ReadTab.pin.test, PageNotesSection.test) và test quyền BE qua. Master Spec ghi Q48 và sửa Q31. Rủi ro: ảnh trang hiển thị object-contain (thiếu kích thước trang) có thể lệch ghim; chưa kiểm thử tay trên trình duyệt.
<!-- SECTION:FINAL_SUMMARY:END -->

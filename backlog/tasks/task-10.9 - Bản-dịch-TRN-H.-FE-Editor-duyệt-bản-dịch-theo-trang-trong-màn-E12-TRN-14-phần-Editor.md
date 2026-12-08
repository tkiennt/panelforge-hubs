---
id: TASK-10.9
title: >-
  [Bản dịch] TRN-H. [FE] Editor duyệt bản dịch theo trang trong màn E12 (TRN-14
  phần Editor)
status: Done
assignee: []
created_date: '2026-11-30T06:41:38Z'
updated_date: '2026-12-05T08:54:33Z'
labels:
  - translation
  - frontend
  - editor
dependencies:
  - TASK-10.6
  - TASK-7.7
documentation:
  - docs/audit/workflow-2026-12/IMPLEMENTATION_PLAN.md
parent_task_id: TASK-10
priority: high
type: feature
ordinal: 259000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
TASK-7.7 (editor-e5 Bản dịch E12) dựng màn; task này chỉ nối luồng duyệt mới vào E12, không làm màn "Translation Review Queue" riêng.
- Hàng đợi: ấn bản/trang đang chờ duyệt (series, chương, ngôn ngữ, trang, người nộp, cảnh báo).
- Xem gốc | dịch cạnh nhau (dùng lại PageStage của TranslationDeskView ở chế độ chỉ xem), nút Duyệt / Trả sửa (note bắt buộc).
- Ẩn/khóa nút khi Editor là người nộp.
- Bỏ phần duyệt ấn bản đang nằm trong ReviewView nếu E12 thay thế (tránh 2 chỗ duyệt).
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Editor duyệt/trả sửa được, trả sửa bắt buộc note
- [x] #2 Không có hai chỗ duyệt bản dịch song song
- [x] #3 typecheck + i18n:check pass
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
Theo TASK-10.1 (6, 9): tách rõ duyệt TRANG (Editor, màn này) và duyệt EDITION (Producer, TASK-10.8). Hàng đợi theo trang đã nộp; Duyệt bị khoá khi trang còn Stale/tràn chữ cứng, hoặc Editor chính là người nộp. Trả sửa bắt buộc note. Hiện cảnh báo không chặn (gần giới hạn, fallback, sửa tay) dạng badge nhỏ.

Dùng E12 hiện có, hiển thị trạng thái từng trang và chỉ gửi review của trang đang xem. Chặn tự duyệt và yêu cầu lý do khi trả sửa. Chuyển các đường dẫn Editor cũ về E12 và làm mới cùng query trang với Producer.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
IMP-8.5/8.8. Giữ E12 là nơi duyệt/trả sửa trang; phối hợp hợp đồng vùng đánh dấu với task review thuộc TASK-16. Cảnh báo stale chỉ thông tin theo TASK-10.1 ngày 01/12, thay dòng kế hoạch cũ; chờ TASK-16.1.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
E12 đối chiếu gốc/dịch và duyệt/trả sửa từng trang, bắt lý do, khóa tự duyệt và làm mới cache tiến độ. Đường duyệt Editor cũ mở E12. Test các màn liên quan, typecheck và i18n đạt.
<!-- SECTION:FINAL_SUMMARY:END -->

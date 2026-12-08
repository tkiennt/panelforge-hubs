---
id: TASK-7.4
title: '[Editor] editor-e2. Màn series E04 Tổng quan, E05 Bible, E06 Nhân sự'
status: Done
assignee: []
created_date: '2026-11-29T10:18:34Z'
updated_date: '2026-12-05T08:52:35Z'
labels:
  - agy
dependencies: []
parent_task_id: TASK-7
ordinal: 283000
---

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Chưa làm. Thứ tự: sau E07–E09.

Claude tự code (agy hết hạn mức), commit 37ffa5fa: E04 EditorSeriesOverview (KPI chờ bạn từ useEditorQueue; yêu cầu sửa mở/tranh luận/vòng sửa TB/throughput qua adapter pending seriesDashboard, mặc định '—'/rỗng; tiến độ công đoạn chương SX hoặc điều kiện Tiền SX từ readiness; bảng chương mở Production), E05 EditorSeriesBibleView (6 loại, ?cat=&entry=, xác nhận/làm lại dùng chung BibleEntryReviewPanel), E06 EditorSeriesCrewView (chỉ xem, phân công từ lots của task grid, việc mở/trễ, cảnh báo SETUP). Route series overview/crew chỉ Editor; bible chọn view theo vai; sidebar series thêm Quay về studio, Tổng quan series, Nhân sự; defaultRoute Editor = overview. tsc 0 lỗi, eslint 0 lỗi. Test để lượt cuối.
<!-- SECTION:NOTES:END -->

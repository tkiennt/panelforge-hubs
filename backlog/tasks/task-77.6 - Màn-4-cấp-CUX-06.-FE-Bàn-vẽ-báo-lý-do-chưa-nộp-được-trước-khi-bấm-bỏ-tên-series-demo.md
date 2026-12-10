---
id: TASK-77.6
title: >-
  [Màn 4 cấp] CUX-06. [FE] Bàn vẽ báo lý do chưa nộp được trước khi bấm, bỏ tên
  series demo
status: Done
assignee: []
created_date: '2026-12-10T09:10:20Z'
updated_date: '2026-12-10T09:56:40Z'
labels:
  - artist
  - fe
  - bug
dependencies: []
parent_task_id: TASK-77
priority: medium
type: bug
ordinal: 474000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Bàn chữ Letterer nói trước vì sao chưa nộp được ("Còn N lời chưa đặt", "Còn N bóng lệch kịch bản"). Bàn vẽ Artist chỉ báo bằng toast sau khi bấm Nộp, dù hai bàn cùng luồng nộp ô lưới (CF2 bước 5). Ngoài ra thanh bên bàn vẽ có tên series mặc định "Huyết Thống Viễn Cổ" (`roles/artist/components/desk/ArtistCanvaSidebar.tsx`), hiện ra trong lúc tải hoặc khi tải series lỗi. Ở Khung chương, ô Artist trên Lưới chương không bấm được khi kịch bản chưa khoá mà không có lý do.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Nút Nộp của bàn vẽ hiện bị khoá kèm lý do khi biết trước trang chưa nộp được (thiếu ảnh khung, công đoạn trước chưa duyệt, chưa được giao), theo cách bàn chữ đang làm
- [x] #2 Không còn tên series giả nào hiện trên bàn vẽ; lúc tải hiện skeleton, lỗi hiện thông báo lỗi
- [x] #3 Ô Artist không mở được trên Lưới chương có tooltip lý do
- [x] #4 Test cho trạng thái nút Nộp bị khoá có lý do
<!-- AC:END -->

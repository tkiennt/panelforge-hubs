---
id: TASK-17.2
title: >-
  SPL-02. [FE] Tối ưu định dạng nén ảnh cắt, giới hạn Canvas song song và kiểm
  tra trần dung lượng sớm
status: Done
assignee: []
created_date: '2026-12-02T03:41:13Z'
updated_date: '2026-12-02T05:09:45Z'
labels:
  - artist
  - fe
  - panel-split
  - performance
dependencies: []
references:
  - panelforge-fe/src/roles/artist/lib/panelDetection.ts
  - panelforge-fe/src/roles/artist/utils/cropPanelArtwork.ts
  - panelforge-fe/src/services/uploadLimit.service.ts
parent_task_id: TASK-17
priority: high
type: enhancement
ordinal: 230000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Khắc phục rủi ro phình dung lượng PNG vượt trần upload (`25MB`) và tràn bộ nhớ Canvas trên trình duyệt khi cắt trang độ phân giải cao (300–600 DPI):
- Trong `cropLoadedImage` (`panelDetection.ts`) và `cropPanelArtwork.ts`: chỉ bắt buộc xuất định dạng có kênh alpha (`image/webp` hoặc `image/png`) khi khung có đa giác cắt xéo (`corners.length >= 3`) hoặc ảnh gốc có alpha; với khung chữ nhật từ ảnh nguồn JPEG/WebP hoặc khi blob PNG vượt ngưỡng dung lượng cho phép, tự động xuất `image/webp` (quality ~0.92) hoặc `image/jpeg` để giữ chất lượng nét vẽ mà không phình gấp nhiều lần ảnh gốc.
- Kiểm tra ngay kích thước mỗi mảnh cắt với giới hạn upload artwork hiện hành (`uploadLimit` / `MAX_ARTWORK_IMAGE_BYTES`) ngay lúc cắt xong để cảnh báo tức thì cho Họa sĩ thay vì đợi tới bước bấm Lưu mới bị `413`.
- Thay `Promise.all` không giới hạn trong `cropImagesByBoundingBoxes` bằng hàng đợi giới hạn độ song song (concurrency 2–3 canvas cùng lúc) và giải phóng kích thước `canvas.width = 0; canvas.height = 0` ngay sau `toBlob` để tránh cạn bộ nhớ Canvas trên Safari/iPadOS.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Khung cắt xéo có corners vẫn giữ nền ngoài trong suốt; khung chữ nhật từ ảnh màu/screentone lớn không bị phình vượt giới hạn 25MB
- [ ] #2 cropImagesByBoundingBoxes giới hạn số canvas chạy đồng thời và thu hồi bộ nhớ canvas ngay sau khi tạo Blob
- [ ] #3 Mảnh cắt vượt giới hạn dung lượng (nếu vẫn xảy ra) được cảnh báo ngay sau khi tách khung kèm số hiệu khung cụ thể
- [ ] #4 Có unit test kiểm tra định dạng xuất, thu hồi canvas và cảnh báo vượt dung lượng
<!-- AC:END -->

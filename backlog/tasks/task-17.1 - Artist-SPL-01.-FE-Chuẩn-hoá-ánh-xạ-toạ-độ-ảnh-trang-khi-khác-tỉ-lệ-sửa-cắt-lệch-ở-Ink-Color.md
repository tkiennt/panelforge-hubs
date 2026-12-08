---
id: TASK-17.1
title: >-
  [Artist] SPL-01. [FE] Chuẩn hoá ánh xạ toạ độ ảnh - trang khi khác tỉ lệ, sửa
  cắt lệch ở Ink/Color
status: Done
assignee: []
created_date: '2026-12-02T03:41:11Z'
updated_date: '2026-12-05T08:59:02Z'
labels:
  - artist
  - fe
  - panel-split
dependencies: []
references:
  - panelforge-fe/src/roles/artist/views/ArtistDeskView.tsx
  - panelforge-fe/src/roles/artist/utils/splitDraft.ts
  - panelforge-fe/src/shared/utils/panelBoundingBox.ts
parent_task_id: TASK-17
priority: high
type: bug
ordinal: 231000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Sửa lệch hệ quy chiếu giữa kích thước ảnh tải lên (`naturalW x naturalH`) và khổ trang (`pageWidthPx x pageHeightPx`) tại `ArtistDeskView.tsx` và các hàm cắt:
- Khi nhận diện ở `Pencil`, quy đổi hộp khung từ không gian ảnh sang không gian trang nhất quán (hoặc đồng bộ tỉ lệ khung trang theo ảnh gốc khi trang mới khởi tạo chưa khoá kích thước) để mảnh ảnh cắt ra khớp khít tỉ lệ khung trên trang, không để `SkiaPageLetteringCompositor.ComposePanels` tạo viền trắng thừa bên trong khung.
- Ở bước `Ink` / `Color` (`handleAutoDetectPanels`), tính ngược hộp cắt từ không gian trang về không gian ảnh tải lên theo đúng quy ước `contain`/căn lề thay vì nhân thẳng `percentX * naturalW`; nếu tỉ lệ lệch vượt ngưỡng an toàn (vd > 5%), hiển thị hộp thoại xác nhận cho Artist chọn cách căn khớp thay vì chỉ hiện `toast.warning` rồi cắt lệch.
- Sửa đoạn tải ảnh kiểm tra kích thước ở `Ink`/`Color`: không dùng `img.onerror = () => resolve()` nuốt lỗi và tránh nạp `Image` trùng lặp 2 lần liên tiếp.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Ảnh Pencil và Ink/Color có tỉ lệ khác khổ trang mặc định 1200x1800 vẫn cắt đúng vùng khung, không bị xén lệch
- [ ] #2 Mảnh ảnh cắt ra khớp tỉ lệ với boundingBox của Panel để khi Backend ComposePanels không bị hở dải trắng trong khung
- [ ] #3 Khi ảnh nguồn lỗi hoặc blob URL không đọc được ở Ink/Color, hệ thống báo lỗi rõ ràng ngay từ lần nạp đầu tiên, không nuốt lỗi trong onerror
- [ ] #4 Có unit test cho hàm quy đổi hai chiều ảnh <-> trang ở cả trường hợp cùng tỉ lệ, ảnh rộng hơn và ảnh cao hơn trang
<!-- AC:END -->

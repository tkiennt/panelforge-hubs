---
id: TASK-17
title: >-
  Cải thiện luồng tách và cắt ảnh trang (SPL): chuẩn hoá toạ độ, nén ảnh cắt,
  thuật toán rãnh khó và an toàn tài nguyên
status: Done
assignee: []
created_date: '2026-12-02T03:41:09Z'
updated_date: '2026-12-02T05:42:32Z'
labels:
  - artist
  - fe
  - be
  - panel-split
dependencies: []
references:
  - panelforge-fe/src/roles/artist/lib/panelDetection.ts
  - panelforge-fe/src/roles/artist/utils/cropPanelArtwork.ts
  - panelforge-fe/src/roles/artist/views/ArtistDeskView.tsx
  - >-
    PanelForge_FA26SE251/src/PanelForge.Infrastructure/ExternalServices/OpenCvPanelSplitter.cs
  - >-
    PanelForge_FA26SE251/src/PanelForge.Infrastructure/Exports/SkiaChapterExportRenderer.cs
documentation:
  - docs/note/plans/04_ARTWORK_PLAN.md
priority: high
type: enhancement
ordinal: 232000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kế hoạch cải thiện toàn diện luồng nhận diện, tách khung và cắt ảnh (tiền tố `SPL`, tiếp nối `TASK-6` đã đóng và phối hợp `ART-13` trong `04_ARTWORK_PLAN.md`).

## Hiện trạng & Điểm hở đã xác định từ mã nguồn
1. **Lệch hệ quy chiếu toạ độ ảnh ↔ trang (`SPL-01`):** `ArtistDeskView.tsx` lưu thẳng toạ độ chuẩn hoá 0..1 của ảnh gốc vào trang `1200x1800` không qua `imageRectToPage`. Khi ảnh Pencil/Ink/Color có tỉ lệ khác trang (vd khổ B4 `~1:1.414` so với `1:1.5`), bước cắt ở Ink/Color bị xén lệch vị trí, còn bước ghép trang `SkiaPageLetteringCompositor.ComposePanels` (`contain`) bị hở viền trắng trong khung. Ngoài ra `img.onerror = () => resolve()` đang nuốt lỗi tải ảnh.
2. **Phình dung lượng PNG & tràn bộ nhớ Canvas (`SPL-02`):** `cropLoadedImage` và `cropPanelArtwork` ép cứng xuất `image/png` lossless cho mọi khung (kể cả ảnh nguồn JPEG/WebP màu 15–20MB), làm mảnh splash panel dễ vượt trần `MaxArtworkBytes = 25MB` và chỉ nổ lỗi `413` ở bước Lưu. Đồng thời `Promise.all` tạo đồng thời N thẻ `<canvas>` độ phân giải gốc dễ gây tràn RAM/Canvas backing store trên Safari/iPad.
3. **Lưu phi nguyên tử, ghi đè ngược khi tách lại & chia đôi khung thủ công (`SPL-03`):** `handleSaveLayout` xoá/thay bố cục trên server trước rồi mới upload tuần tự từng mảnh ảnh (rớt giữa chừng làm mất bố cục cũ và để khung rỗng); `mergeResplitArtworks` giữ ảnh cũ `source !== 'auto-split'` đè lên ảnh mới vừa cắt khi tách lại; `splitPanelWithRollback` chia đôi hộp khung nhưng không cắt đôi file ảnh đang gắn.
4. **Giới hạn thuật toán `panelDetection.ts` (`SPL-04`):** Bẫy `innerOfBox` huỷ sạch kết quả tách cả trang nếu giấy vẽ có khung bao ngoài nhưng bên trong có >= 1 khung xéo/hở viền; chưa tách được rãnh đen (flashback black gutters); góc cắt chéo bị chặn ở `SLANT_MAX_SHIFT = 0.6` (~31°) và tắt `allowLoose` sau nhát cắt chéo đầu; góc khử nghiêng chỉ `±4°`; chưa hỗ trợ hướng đọc `Vertical` (Webtoon).
5. **Thiếu công cụ chỉnh khung/đỉnh cắt cục bộ & thừa code chết (`SPL-05`):** Bố cục chữ T đan chéo (pinwheel), khung inset lồng nhau hoặc nhân vật phá khung đè kín >25% rãnh không thể giải bằng XY-cut thuần mà cần cho Artist chỉnh hộp/đỉnh `corners` rồi cắt lại riêng khung đó trên `ArtistDeskView`; `PageArtworkWorkflow.tsx` hiện không còn được mount vào màn nào.
6. **An toàn tài nguyên Backend OpenCV (`SPL-06`):** `PagesController.SplitArtwork` chỉ kiểm `ContentType` header chưa kiểm magic bytes; `OpenCvPanelSplitter` giải mã thẳng ảnh gốc không chặn Pixel/Decompression Bomb (ảnh nén nhỏ nhưng phân giải cực lớn gây OOM container) và chưa hoàn tất kiểm chứng `ART-13` trên Docker Linux + hướng đọc `Vertical`.
7. **Giới hạn chiều cao dải Webtoon xuất bản (`SPL-07`):** `SkiaChapterExportRenderer.Webtoon` ghép cả chương vào 1 ảnh JPEG duy nhất nên chương dài quá `65,000px` bị ném lỗi không xuất được.

## Thứ tự triển khai & Phân rã
- **Giai đoạn P0 (Đúng đắn dữ liệu & tài nguyên FE):** `SPL-01` (toạ độ), `SPL-02` (nén & bộ nhớ Canvas) → `SPL-03` (lưu an toàn, tách lại & chia đôi khung). Lưu ý: `SPL-01`, `SPL-02`, `SPL-04` cùng chạm `panelDetection.ts` nên tránh giao song song trên cùng file nếu chưa tách helper riêng.
- **Giai đoạn P1 (Thuật toán & UX rà soát FE):** `SPL-04` (thuật toán rãnh khó & Vertical) → `SPL-05` (chỉnh khung/đỉnh cắt cục bộ & dọn code chết).
- **Giai đoạn P2 (Backend độc lập):** `SPL-06` (`OpenCvPanelSplitter` hardening + `ART-13`) và `SPL-07` (cắt nhiều dải `WEBTOON` khi export) chạy song song độc lập với FE.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Các lỗi cắt lệch tỉ lệ ở Ink/Color, phình file PNG vượt 25MB và tràn bộ nhớ Canvas được xử lý triệt để kèm unit test
- [ ] #2 Thuật toán tách khung xử lý được giấy có khung bao ngoài chứa khung xéo, rãnh đen cơ bản, góc chéo tới 50 độ và hướng đọc Vertical
- [ ] #3 Backend chặn được Pixel Bomb/sai magic bytes ở split-artwork và xuất được chương Webtoon dài quá 65000px bằng cách cắt nhiều dải
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
02/12 chốt luồng phối hợp 2 tầng & microcopy trên ArtistDeskView:
- Nhận diện ở Pencil chạy Tầng 1 trên trình duyệt (`panelDetection.ts`); nếu trả về 0–1 khung thì tự động fallback sang Tầng 2 `POST /api/pages/{pageId}/split-artwork` (`OpenCvPanelSplitter.cs`, chỉ đọc RAM không lưu ảnh cả trang vào DB).
- Nhãn nút trên giao diện Họa sĩ dùng thống nhất **"Cắt lại"** (EN: **"Re-cut"**), tuyệt đối không dùng thuật ngữ kỹ thuật như *"Quét sâu viền kín"*:
  + Khi Họa sĩ đã tự chỉnh sửa bố cục/đỉnh `corners` trên bàn vẽ, bấm **"Cắt lại"** sẽ xén lại ảnh từ `currentSketch` theo đúng các khung hiện tại.
  + Khi Họa sĩ chưa chỉnh tay mà muốn tách lại sau lượt trình duyệt chưa đạt, bấm **"Cắt lại"** gọi sang `/split-artwork` (OpenCV) rồi cắt qua cùng lõi Canvas hợp nhất.
<!-- SECTION:NOTES:END -->
